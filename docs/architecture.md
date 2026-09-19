# 아키텍처

정부 R&D 과제 의 본 담당 조직 담당분 (WEB/APP 플랫폼) 아키텍처 문서.
실 개발 저장소는 별도 사설. 이 문서는 협업기관·개인정보·인프라 좌표를 마스킹한 공개본.

---

## 1. 시스템 지형도

```
┌────────────────┐    ┌────────────────┐    ┌────────────────┐
│  Mobile (Expo) │    │ Web Admin      │    │ External LMS   │
│  · 촬영·라이브  │    │ (SvelteKit)    │    │ (2차년도 연동)  │
│  · AR 오버레이  │    │ · 이력·룰셋 관리│    │                │
└───────┬────────┘    └───────┬────────┘    └───────┬────────┘
        │                     │                     │
        │             HTTPS (Cloudflare Tunnel)     │
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              ▼
                    ┌──────────────────┐
                    │  API (NestJS 11) │
                    │  · JWT · RBAC    │
                    │  · Prisma 6      │
                    │  · Rule Engine   │
                    │  · Risk Score    │
                    └────────┬─────────┘
                             │
                ┌────────────┼────────────┐
                ▼            ▼            ▼
        ┌──────────┐  ┌──────────┐  ┌─────────────────┐
        │ PostgreSQL│  │ Object   │  │ AI Server       │
        │ +pgvector │  │ Storage  │  │ (FastAPI)       │
        │           │  │ (사진)    │  │ · YOLOv11       │
        │ · Evidence│  │           │  │ · MobileNetV3   │
        │ · Item    │  │           │  │ · EasyOCR       │
        │ · RuleSet │  └──────────┘  └─────────────────┘
        │ · Recall  │
        │ · Standard│
        └──────────┘
```

## 2. 3계층 스키마 — Evidence · Item · Attribute

계획서가 요구한 표준 입출력 구조를 Prisma 스키마에 반영.

```prisma
model Evidence {
  id          String  @id @default(cuid())
  sessionId   String
  capturedAt  DateTime
  imageUrl    String
  imageWidth  Int
  imageHeight Int
  items       Item[]        // 한 사진에 여러 품목
  reports     RiskReport[]  // 재평가 시 여러 리포트 누적 가능
}

model Item {
  id                 String @id @default(cuid())
  evidenceId         String
  categoryId         String        // → ProductCategory (gpc-* slug, 협업 시험연구원 체계)
  categoryConfidence Float
  bboxX  Float; bboxY  Float; bboxW  Float; bboxH  Float
  attributes         Attribute[]   // 탐지기·OCR 결과
  appliedStandards   String[]      // 이 품목에 매칭된 안전기준 코드
}

model Attribute {
  id        String @id @default(cuid())
  itemId    String
  kind      AttributeKind  // enum: hazard | safety_mark | ocr_kc | ocr_age | ocr_safety
  detection Json           // { class, confidence, bbox, ocr?, spatial }
  violation Json?          // 룰엔진이 채운 위반 정보 (nullable)
}

model RiskReport {
  id                        String   @id @default(cuid())
  evidenceId                String
  score                     Float
  grade                     RiskGrade  // enum: low | mid | high | unknown
  contributingAttributeIds  String[]
  ruleVersion               String
  violations                Json       // [{ruleId, standardCode, severity}]
  injuries                  Json       // [{ruleId, symptom, bodyPart?, severity?}]
  guides                    Json       // [{ruleId, text}]
  narrative                 String?
  pdfUrl                    String?
  computedAt                DateTime   @default(now())
}
```

계층별 역할:
- **Evidence** — 사진 한 장 단위 (사용자 캡처 이벤트, 원본 이미지 URL·크기)
- **Item** — 사진 안의 품목 개별 (분류기 출력. 한 사진에 여러 품목 가능)
- **Attribute** — 품목 안의 개별 속성 (탐지기 · OCR 원 결과 · 룰엔진 판정)
- **RiskReport** — 사진 전체의 종합 판정 (점수·등급·발화 룰 목록·안전 가이드).
  **재평가** 시 새 리포트 추가 (룰셋 버전별 이력 보존)

Risk Score 는 **Evidence 단위 종합** 이고 `RiskReport.violations` **Json 필드**에 발화한
룰의 안전기준 코드 목록이 담김. 별도 `Violation` 테이블은 없음 — 조회 성능 · 재평가
이력 관리 관점에서 Json 필드로 유지가 실용적.

## 3. Rule Engine 흐름

Forward-chaining 룰엔진. AI 출력을 안전기준의 언어로 옮기는 층.

```
AI 출력 (분류 + 탐지 + OCR)
        │
        ▼
   fact 정규화
   · product_type: "car_seat"
   · detected: ["opening_gap", "long_cord"]
   · ocr: { kc_mark: false, age_label: "3+", safety_text: "..." }
        │
        ▼
   활성 RuleSet 순회
   · KOTITI-Sheet3-013 (when: product_type=car_seat AND (detected has opening_gap OR long_cord))
     → violation=high, add_score=6, standard_code=KOTITI-Sheet3-013
   · KOTITI-Sheet3-042 (when: ocr.kc_mark = false)
     → violation=mid, add_score=3
   ...
        │
        ▼
   Risk Score 누적
   · 매칭된 룰 add_score 합
   · × EU RAPEX RAG SEVERITY_MATRIX 가중치
   · → grade (low: 1~6, mid: 6~12, high: ≥12)
        │
        ▼
   Response
   · score, grade
   · violations: [{ rule_id, standard_code, severity, message }]
   · guides: [ ... 안전 가이드 텍스트 ]
   · similar_recalls: [ ... GIN 인덱스 매칭 ]
```

### 3.1 RuleSet DSL

안전기준 raw xlsx (외부 시험연구원 협업 산출) 를 스크립트로 자동 변환한 JSON 룰셋.

```json
{
  "id": "KOTITI-Sheet3-013",
  "category": "gpc-77011400",
  "when": {
    "all": [
      { "fact": "product_type", "eq": "car_seat" },
      { "any": [
        { "detected": "opening_gap" },
        { "detected": "long_cord" }
      ]}
    ]
  },
  "then": {
    "violation": "high",
    "add_score": 6,
    "standard_code": "KOTITI-Sheet3-013",
    "message": "하네스 이탈 위험"
  },
  "enabled": true,
  "meta": { "kotiti_row": 13, "kotiti_element": "하네스 이탈" }
}
```

### 3.2 RuleSet 버전 진화

| 버전 | 활성 룰 | 도입 배경 |
|---|---|---|
| v0.3 | 6 (수기 시드) | 초기 e2e 검증용 |
| v0.4 | 29 | 시험연구원 raw 도입 |
| v0.5 | 35 | 예시판 룰셋 (2 품목) |
| **v0.6** | **260** | 본편 룰셋 (17 품목) — 7.4배 격상 |

v0.5 → v0.6 격상 시 **soft drop** 설계 (외부 시험연구원 안내로 학습 제외 요청된 3
품목은 `enabled=false` 강제, 데이터·메타는 보존).

## 4. Risk Score — EU RAPEX RAG SEVERITY_MATRIX

24 증상 × 11 부위 매트릭스로 위해요소의 severity 계산. 계획서 명시 알고리즘.

```typescript
// 24 rows × 11 cols
export const SEVERITY_MATRIX: number[][] = [
  // 손·팔 머리 얼굴 가슴 복부 등 다리·발 전신 피부 호흡기 기타
  [ 0,    0,   2,   0,   3,   0,  0,     3,   0,   4,     0 ],  // 삼킴
  [ 3,    4,   4,   3,   3,   3,  3,     3,   3,   0,     0 ],  // 베임
  [ 3,    5,   5,   4,   4,   4,  3,     4,   3,   0,     0 ],  // 찔림
  // ... 24 증상
];
```

매칭 체인:
1. YOLO 클래스 → 위해요소 → lexicon 으로 증상 매핑
2. 증상 × 부위 (룰엔진 fact) → SEVERITY_MATRIX 조회
3. × RuleSet add_score → 누적
4. 임계값 대비 grade 산출

### 4.1 스케일 정합 교훈 (v0.6 → v0.7 이월)

리허설 단계에서 발견된 인지 갭 케이스 — **로직은 정상이나 UI 표기가 사용자
직관과 어긋난** 사례.

**증상**: 위반 9건 검출 → `score=27`, `grade=high`. 사용자 반응은 "27/100 인데
왜 높은 위험?" — 낮아 보이는 숫자와 심각 등급의 부조화.

**원인 진단** (룰셋 v0.6 기준):
- `add_score` 액션 145건 중 143건이 3점, 평균 2.99 → **위반 1건 ≈ 3점** 스케일
- 실질 `__score` 범위 0~30 (위반 10건 이상은 극히 드뭄)
- 하지만 UI 는 `Math.min(100, ...)` 로 0~100 정규화 표시
- Grade 임계값 (low<6 · mid<12 · high≥12) 자체는 위반 4건 이상 = high 로 안전성
  관점 타당 → **표기법이 인지 갭의 원인, 로직은 정상**

**해결 옵션 비교**:

| 안 | 방법 | 판정 |
|---|---|---|
| A | 임계값 상향 (예: high≥40) | ❌ 위반 8건도 low → 안전성 저하 |
| B | `add_score` 3→10 배수, 임계값 40/80 | ❌ 룰셋 145건 대량 수정 리스크 |
| **C** | UI 재구성 — 등급 라벨 크게, 점수 sub 축소 | ✅ 룰엔진 무수정 · 리그레션 없음 |

**단기 조치 (옵션 C 종합)**:

| 항목 | Before | After |
|---|---|---|
| 상단 카드 | 큰 숫자 `27 / 100` | **`높은 위험 · 위반 9건 · 점수 27`** |
| **그라디언트 마커 위치** | `score / 100` 매핑 → 27% (초록 지대) | **등급 임계값 3구간 균등 분할** → ~72% (빨간 지대) |
| 하단 라벨 | `낮은/중간/높은 위험` | **`낮음(~5점) · 중간(6~11점) · 높음(12점+)`** |

*교훈*: 등급 라벨 강조 (옵션 C 초판) 만으로는 부족. 그라디언트 바 마커 위치가
점수 값을 그대로 사용하면 등급 라벨과 시각적으로 정반대일 수 있음. UI 상 등급
표시 요소가 여러 겹 (라벨 · 마커 · 색상 · 하단 텍스트) 이면 **모두 같은 축 (등급
임계값 기준) 으로 정렬** 되어야 함.

### 4.2 위반 유형 세분화 — hazard vs label (patch3)

patch2 배포 후 리허설 재발견: "위해 탐지 없음인데 위반 9건" 케이스에서 사용자
가 두 지표를 별개로 인지하지 못함. 실제로는 완전히 다른 원천:

| 지표 | 정의 | 원천 |
|---|---|---|
| **위해 탐지** | YOLO 물리 위해요소 bbox 수 | AI 모델 |
| **위반** | 룰엔진이 발화한 안전기준 룰 (표시사항·경고문구 포함) | 룰엔진 |

**위반 룰 자체가 두 종**:
- **hazard 룰**: 물리 특성 조건 (`날카로운-끝` `작은-부품` `돌출부`)
- **label 룰**: 문서 표기 조건 (`표시사항` `경고문구` `사용상-주의사항` `적용범위`)

**분류 함수** (`classifyViolation`): `ruleId` · `standardCode` 문자열에 label
계열 키워드 (`표시` `경고` `주의` `적용범위` 등) 포함 → `label`, 그 외 →
`hazard`.

**UI 반영**:
- 원본 이미지 아래: 위해요소 0건이면 초록 chip `위해요소 탐지 없음`, >0이면
  빨강 chip `⚠ 위해요소 N건`
- 상단 카드: 위반 건수 옆에 breakdown sub-note (`위해요소 0건 · 표시/문구 9건`)
- 위반 리스트 각 항목: 유형 배지 (⚠ hazard / 📋 label)

**부수 효과**: label 룰 발화 다수 (표시/문구 위반) 는 OCR·safety_text 모델의
판독 실패로 인한 False positive 성격도 있음을 UI 상 명확히 구분해 표시.
실제 물리 위해 (hazard 룰) 와 문서 표기 미부합 (label 룰) 을 사용자·평가자가
혼동하지 않도록 함.

**근본 재설계 이월 (v0.7)**: score 스케일 재정의 — `add_score` 스케일 확장 or
임계값 스케일 매칭 or 표시 전용 정규화 함수 분리. 셋 중 하나로 스케일 정합.
임계값 상향 방식은 안전성 저하 (위반 9건도 mid 판정) 로 기각 후보.

### 4.3 정량 통계 레이어 — 시험연구원 사고 통계 (품목 지수)

3차 시연 준비 과정(2026-08)에서 점수의 근거 축이 하나 더 생겼다. 협업 시험연구원이
소비자 위해감시 시스템(CISS) 사고 기록을 품목별로 정제해 보내온 **"품목별 Risk Score
산출" xlsx** 를 파싱해, 증상별 `사고비율 × 심각도 비율`의 가중합 = **품목 지수**(0~1,
100점 환산 표기)로 시드했다:

| 품목 | 산출 모집단 (사고 기록 행) | 품목 지수 |
|---|---:|---:|
| 유모차 | 1,007 | 51.1 / 100 |
| 유아용 침대 | 605 | 50.6 / 100 |
| 요람 | 47 | 58.5 / 100 |

- **원값 보존 원칙**: 외부 기관 수치는 가공 없이 표시하고, 결합(산식)은 협의 후에만.
- 요람은 침대와 분류 슬러그를 공유(비전이 구분 불가) — 사용자 확인 질문으로 하위
  유형을 받아 통계 표본을 전환한다. 모집단 정의(점퍼류 제외)가 협의로 바뀌자
  재산출본을 받아 지수·증상 분포를 교체했다 — 증상 lineage 필드로 어느 수령본
  기준인지 데이터에 남긴다.

### 4.4 산식 확정 — 가중형 단일 점수 (2026-09)

품목 지수(잠재 위험)와 룰 점수(탐지 확인)를 어떻게 결합할지가 협의의 마지막 쟁점이었다.
분리형(두 점수 병기)과 가중형(단일 점수) 중 **가중형을 채택**:

```
최종 점수 = 품목 지수(100점 환산) + AI 탐지 가중
가중      = 발화한 물리 위해 룰 점수 합 ÷ 10 (%p) · 상한 +5.0
등급      = 4구간 균등 (0-25 낮음 / 25-50 보통 / 50-75 높음 / 75-100 매우 높음)
           + 연속형 점수 병기
```

- 근거가 명확한 사고 통계를 기본값으로 삼아 방어력을 확보하고, AI 탐지는 조정
  요인으로만 쓴다는 취지 (시험연구원 제안을 그대로 구현).
- **카드 단일화**: 통계 카드와 점수 카드를 별개로 두던 화면을 "품목 지수 + 가중 =
  최종 점수·등급 + 탐지 위해요소별 사고 유형 근거"가 담긴 **한 카드**로 통합.
  legacy 룰 등급 카드는 가중 점수가 없는 과거 리포트의 폴백으로만 남는다.
- **표시류(label) 위반의 재정의**: 사진에서 표시사항을 못 읽은 것은 "누락"이 아니라
  "확인 불가"다 — 위반이 아닌 참고로 분리 표기하고(§4.2), 가중 산입에서도 제외했다.
- **추락 계열 = 잠재 위험 층**: 난간 높이·벨트 체결 같은 기준 충족 여부는 사진으로
  판정할 수 없음을 상호 확인 — 점수에 넣지 않는 대신, 품목 사고의 **85~96%가
  추락·낙상 계열**(CISS 기전 분포)이라는 통계로 '주의 안내' 정보 카드를 항상 띄운다
  (점수 미관여 명시).

트레이드오프도 기록해 둔다: 세 품목의 지수가 전부 50~59라 정상 제품도 '높음' 구간
근처에서 출발하고, 제품 간 변별은 가중 상한 ±5%p 안에서만 생긴다. "사고 데이터
기준 출발"의 방어력과 맞바꾼 것이며, 알고 선택한 트레이드오프다.

### 4.5 룰 점수의 통계 재도출 — 키워드에서 통계 + 기전 하한으로

v0.7 의 룰 점수(치명 10·중대 5·표시 2)는 "치명 키워드 포함 여부"라는 휴리스틱으로
배정돼 있었다. 가중형 채택으로 룰 점수가 최종 점수의 유일한 제품 간 변별 요인이
되자, 배정 근거를 다음 도출 규칙으로 교체했다 (스크립트가 단일 출처):

1. **통계 배정** — 클래스별 연관 증상의 (사고 비중, 평균/최대 심각도)로 tier 결정:
   최대 심각도 4(생명 위협) 또는 평균 ≥3 → 10 · 비중 ≥20% 또는 평균 ≥2 → 5 · 그 외 2
2. **기전 하한** — 삼킴·질식·장천공·식도화상 계열(작은 부품·긴 끈·전지·자석)은
   하한 10. 사고 표본 부재는 '저위험'이 아니라 희귀-치명(rare-but-catastrophic) 특성.

결과: **현행 배정 전수가 그대로 재확인됐다 (변경 0건)** — 잠정치가 우연이 아니라
통계와 정합했다는 검증이 됐고, "왜 10점인가"의 답이 키워드에서 도출표로 바뀌었다.

### 4.6 근거 추적 (provenance) — 화면 표기의 실물 원천

결과 화면의 모든 표기가 "어느 실물 파일의 몇 행에서 왔는가"에 답하도록 추적 사슬을
데이터로 만들었다:

| 표기 | 원천 필드 | 예 |
|---|---|---|
| 품목 지수·증상 분포 | `riskStats.source` (시드 json 의 원천 파일명·수령일) | "…요람(수정).xlsx — 수령일(모집단 47)" |
| 룰 발화 행 | `rule.sourceRef` (스키마 정식 필드: 원천 문서·시트·행·아카이브 경로) | "시험연구원 안전기준 xlsx · Sheet3 474행" |
| 탐지 박스 | `detection.model_version` (추론 가중치 버전) | "hazard_v3" |
| 유사 리콜 | 계보 라벨 (id 접두·URL 도메인에서 도출 — 스키마 무변경, 전 행 소급) | "시험연구원 2024 리콜 xlsx" vs "CPSC 수집분(meta.txt)" |
| 시점 | 리포트가 산출 내역·산식 상수를 스냅샷 저장 + 룰셋 버전 병기 | 재평가에도 과거 근거 보존 |

수령 원본은 전부 아카이브 규칙(원본명 + 수령일 접미, 삭제 금지, 매니페스트 등재)로
보관되므로, 화면 → 필드 → 파일 → 아카이브까지 감사(audit) 경로가 끊기지 않는다.

## 5. 데이터 파이프라인

### 5.1 3층 구분 (핵심 개념)

| 층 | 형태 | 규모 스냅샷 | 용도 |
|---|---|---|---|
| **RecallCase** (DB) | 텍스트 메타 (recall_reason 등) | 3,324건 | 유사 리콜 매칭 · fact 자동 분류 |
| **raw 저장소** (이미지) | 폴더 + meta.txt + 사진 | 918 폴더 | 학습 후보 · UI 썸네일 |
| **Label Studio 태스크** | bbox 라벨링 대상 | 525 태스크 | 재학습 입력 |

한 소스가 세 층 모두에 있지 않을 수 있음. 예: 외부 시험연구원이 준 raw xlsx 는
텍스트 corpus 로만 들어감 (사진 없음). 그래서 corpus 3,324 중 이미지 학습 가능한 것은
918 폴더에 제한됨.

### 5.2 소스별 이관 흐름

```
외부 시험연구원 raw xlsx  ─▶ 파싱 스크립트 ─▶ RecallCase 시드 (텍스트만)
                              (~2,400건)

학생/대학원생 수집 zip     ─▶ ingest 스크립트 ─▶ data/raw/{도메인}/ (이미지+meta)
                              ↓                    ↓
                         audit CSV        import-recalls.ts ─▶ RecallCase upsert
                              ↓                    ↓
                    (recall_id 정규화)      hazardClasses 자동 분류
                              ↓
                    refresh-data.sh ─▶ rsync ─▶ Label Studio storage sync
                                      ↓                     ↓
                                (_low_res 제외)       recursive_scan
                                                            ↓
                                                    enrich-tasks.py
                                                    (meta.txt → task.data)
```

### 5.3 recall_id 정규화 규칙

이관 스크립트 `decide_target()` 가 `source_url` 도메인으로 분기하며 recall_id 도
동시에 정규화:

- EU (`ec.europa.eu`): `A11/1222/17` · `A11.1222.17` · `A11 1222 17` → `A11-1222-17`
- 한국 (`isafe.go.kr`): 숫자 그대로 (`122`, `130`, ...)
- CPSC (`cpsc.gov`): `14-236` 형식 그대로
- 국내 인증 (`safetykorea.kr`): 대문자·공백 제거 (`CB061R1221-6001B`)

**핵심**: 정규화 규칙을 코드에 상수로 못박음. 규칙이 스크립트마다 다르면 소스 간
중복 검사가 뚫린다.

### 5.4 low-res 격리 정책

짧은 변 500px 미만은 이관 시 `_low_res/` 서브폴더로 격리. `refresh-data.sh` 의 rsync
`--exclude='_low_res/'` 로 서버·Label Studio 에 안 올라감. 학습만 격리, 텍스트 매칭
corpus 에는 여전히 기여.

## 6. AI 파이프라인

### 6.1 3 모델 분리

한 모델(예: YOLOv11-seg) 로 통합 가능하지만 분리:

| 모델 | 역할 | 왜 분리 |
|---|---|---|
| YOLOv11s | 위해 6 + KC 인증마크 = **7 클래스** bbox (R5-O 축소 — 아래 §6.4) | 좁은 bbox 다수, 별도 학습 스케줄 |
| MobileNetV3-small | 협업 시험연구원 35 슬러그 카테고리 분류 | 온디바이스 이관용 경량 |
| EasyOCR | KC 마크 crop OCR + **전체 이미지에서 사용연령·주의문구 검출** (R5-O: 텍스트류는 YOLO 클래스에서 제거) | 텍스트는 검출기가 아니라 OCR 의 일 — 인스턴스 4·7개로 YOLO 학습 불가했던 클래스가 OCR 로 즉시 커버 |

### 6.2 학습 데이터 규모 스냅샷

| 모델 | 학습 데이터 | 결과 |
|---|---|---|
| `hazard_v1.pt` | 79장 | mAP50 0.53 (sharp_edge 편중) |
| **`hazard_v2.pt`** | **2985장 / 9 클래스** | **kc_mark mAP 0.905 · opening_gap 0.800 · small_part 0.465 · long_cord 0.453 · sharp_edge 0.436** |
| `category_v3.pt` | 177장 / 8 슬러그 | val_acc 85.7% (완구 카테고리 편중 — v4 재학습 시 균형화 필요) |

`hazard_v2` 는 어노테이터 라벨링 (2985/2987 완료) 기반.

> ⚠ **위 v1·v2 수치는 이후 무효 판정** — R5-O 진단에서 이미지 단위 train/val
> split 이 같은 리콜 케이스의 사진 (3~5장) 을 양쪽에 흘리는 **case leakage** 로
> 확인됨. 케이스 그룹 단위 clean 재측정 결과와 v3 세대는 §6.4 참조.

| 모델 (R5-O/P 세대) | 학습 데이터 | clean 지표 (양쪽 미학습 세트) |
|---|---|---|
| **`hazard_v3.pt`** | 1,045장 / 7 클래스 (케이스 그룹 split) | v2 대비 mAP50 0.499 → **0.576**, precision 0.474 → **0.816** |
| **`category_v4_1.pt`** | **3,279장 / 14 슬러그** (리콜 메타 자동 라벨 — 사람 라벨링 0) | v4 대비 acc 0.396 → **0.491** + OOD abstain |

### 6.3 Threshold 이중 관리 → 단일 진실원 (R5-N-2 교훈)

리허설 중 KC 마크 실 촬영 → bbox 미검출 사례에서 발견된 아키텍처 이슈.

**증상**: AI 서버 pipeline `conf` 를 0.25 → 0.15 로 낮췄으나 여전히 미검출.

**원인**: 두 계층에 threshold 가 이중 존재.
- AI 서버 (FastAPI): `yolo.predict(conf=0.25)` — YOLO 예측 단계 필터
- API 서버 (NestJS): `HAZARD_CONFIDENCE_MIN=0.3` 환경변수로 재필터
- 실효 threshold = **max(AI conf, API MIN) = 0.3** → AI 만 조정해도 무효

**해결**:
- AI 서버는 **후보 최대 개방** (`conf=0.05`) — 필터 역할 폐지
- API 서버가 **단일 진실원** (`HAZARD_CONFIDENCE_MIN=0.15`) — 조정 지점 일원화
- 향후 threshold 조정은 API 서버 환경변수 한 곳에서만

**교훈**: 하위 서비스가 상위 서비스와 같은 종류의 필터를 중복 적용하면 조정
지점이 다층화되어 재현성 저하. 필터는 **엣지 한 계층에만** 두거나, 두 계층
모두에 있다면 어느 쪽이 실효인지 명문화 필요.

### 6.4 R5-O/P — 성능 부진의 근본 원인은 모델이 아니었다 (2026-08 교훈 3제)

실사용 conf 가 검증치 대비 절반 이하로 나오는 문제를 바닥부터 재진단한 라운드.
"모델·데이터를 더 키우자" 방향이 아니라 **측정과 파이프라인의 결함**이 본체였다.

**① 채널 규약 버그 — 전 추론이 R/B 반전 상태였다**

ultralytics 는 numpy 배열 입력을 OpenCV 규약 (BGR) 으로 해석한다. 추론 서버는
`np.array(PIL 이미지)` — 즉 RGB — 를 그대로 넘기고 있었고, 학습 (내부 로더가
BGR 처리) 과 추론의 채널이 어긋난 채 수개월 운영됐다. 동일 이미지 실측:
스왑 상태 conf 0.594 + 유령 검출 2건 → 수정 후 **0.946 단일 검출**.
교훈: 라이브러리의 입력 규약 (특히 채널 순서) 은 "동작하니까 맞겠지" 로 넘어가면
반쯤 동작하는 최악의 버그가 된다. PIL 객체를 직접 넘기면 라이브러리가 변환을
책임진다 — 손수 ndarray 로 바꾸는 순간 규약 책임도 넘어온다.

**② case leakage — 지표 인프라 전체가 오염**

리콜 케이스당 사진 3~5장인데 이미지 단위로 train/val 을 나눠, 재-split 기준으로
val 의 84% 가 train 케이스와 중복. 낙관·비관이 뒤섞인 무의미한 수치 위에서
튜닝 라운드가 반복됐다. 케이스 (폴더) 그룹 단위 stratified split 로 재설계하고,
"양쪽 모델이 모두 학습하지 않은 세트" 에서만 모델 비교를 하도록 프로토콜 확립.
rare 클래스는 bbox 인스턴스 수 기준으로 배정해 train 3 / val 20 같은 왜곡도 제거.

**③ 배포 판정 지표는 mAP 가 아니라 운영점 P/R**

pseudo-labeling 으로 v3.1 을 만들자 mAP50 은 v3 보다 +10% 올랐지만, 앱이 실제로
사용하는 운영점 (conf ≥ 0.25) 에서는 precision 0.388 → 0.291 로 오히려 열세.
mAP 우위가 전부 "어차피 필터링되는 저신뢰 구간" 에서 나온 것. v3.1 은 미배포.
부수 교훈: 모델이 아예 못 잡는 클래스는 pseudo-label 로 부트스트랩되지 않는다 —
그 클래스의 근본 해결은 사람 라벨뿐이다.

**카테고리 분류기 재설계 (closed-set softmax 의 함정)**

35 슬러그 중 8개만 학습된 분류기는 학습 외 카테고리 (아기 침대 등) 를 다수
클래스 (완구) 로 **conf 0.998** 확신 오분류했다. softmax 는 학습 클래스끼리만
경쟁하므로 threshold 로는 원리적으로 검출 불가. 3중 대응:
- **리콜 메타 자동 라벨**: 수집된 리콜 케이스의 meta (category · product_name)
  를 슬러그로 매핑 → 사람 라벨링 0 으로 177장/8슬러그 → 3,279장/14슬러그
- **temperature scaling + energy 기반 OOD abstain**: 학습 분포 밖 입력은
  'uncategorized' 폴백 → 룰엔진은 전 품목 공통 룰만 발화 (우아한 강등)
- **위해요소 → 카테고리 역추론 힌트**: abstain 시 검출된 위해요소 (opening_gap
  → 침대·가구 계열) 로 후보를 보강해 사용자 선택 UI 에 노출

### 6.5 추론 경로 최적화 — 같은 머신인데 인터넷 왕복 (2026-09)

촬영→결과 3~6초의 병목을 분해하니 서버 추론(웜 ~255ms)이 아니라 낭비 세 곳이었다:

1. 단말이 치수 확인용으로 12MP 원본을 무손실 재인코딩 — 1차 패스를 "방향 정규화 +
   1280px 축소" 겸용으로 바꿔 제거. (치수 API 는 Android 에서 EXIF 회전 미적용
   값을 줘 크롭이 어긋나므로 못 쓴다 — 주석으로 박제)
2. 후속 화면이 이미 1280px 인 파일을 1920px 로 **업스케일 재인코딩** — 리팩터링
   잔재. 통과 처리로 업로드 페이로드가 절반 이하로.
3. AI 서버가 같은 머신의 이미지를 **공개 도메인 경유(엣지 왕복)로 다운로드** —
   추론용 URL 만 localhost 로 치환하니 추론 전체가 255ms → **53ms**. 부수 효과로
   검사 파이프라인이 외부망 장애와 무관해졌다.

체감 3~6초 → 1.5~3초. "병목은 대개 모델이 아니다"(§6.4)의 재현이었다.

## 7. 모바일 아키텍처

Expo SDK 52 + React Native 0.76 + react-native-vision-camera v4.

- **단발 검사 모드**: 촬영 → 서버 분석 → 결과 화면
- **라이브 비전 모드**: 카메라 open + 2초 sampling → 서버 → AR 오버레이

### 7.1 배포 채널

- **개발**: Expo Dev Client (USB 직결 or QR)
- **배포**: EAS Build (Cloud) + EAS OTA (production channel)
  - 자바스크립트 번들 교체는 앱 재심사 없이 즉시 반영
  - 네이티브 변경(카메라 권한 등) 은 새 빌드 필요

### 7.2 iOS

1차년도 보류. Apple Developer Program 예산 미확보. 안드로이드에서 성능 확인 후
2차년도 판단.

## 8. 라벨링 파이프라인 (Label Studio)

### 8.1 4-소스 통합

한 프로젝트(`kc-safety-objects`, id=1) 에 소스별 storage 4개 붙임:

| storage id | title | 실 경로 |
|---|---|---|
| 1 | safetykorea raw | /data-source/raw/safetykorea |
| 2 | isafe raw | /data-source/raw/isafe |
| 3 | eu-safety-gate raw | /data-source/raw/eu-safety-gate |
| 4 | cpsc raw | /data-source/raw/cpsc |

**설계 원칙**: 소스별 특수 로직은 코드가 아니라 데이터 상수 (`DEFAULT_STORAGES` dict)
에. 다음 소스가 붙을 때 손봐야 할 곳이 3개 이하가 되도록 유지.

### 8.2 task enrich

Storage sync 는 image URL 만 task 에 넣음. 학생이 "왜 이 사진이 리콜됐는지" 를
보려면 meta.txt 파싱 → task.data 주입 필요. `enrich-tasks.py` 가 컨테이너 안에서
실행:

```python
IMG_SOURCE_RE = re.compile(r"raw/(safetykorea|isafe|eu-safety-gate|cpsc)/([^/]+)/")

for task in all_tasks:
    img = task['data']['image']
    m = IMG_SOURCE_RE.search(img)
    source, recall_id = m.group(1), m.group(2)
    meta = parse_meta(DATA_ROOT / source / recall_id / "meta.txt")
    task.data.update({
        "source_name": source,      # 'source' 는 LS 예약어라 충돌 → source_name
        "recall_id": recall_id,
        "product_name": meta['product_name'],
        "recall_reason": meta['recall_reason'],
        ...
    })
```

주의: `source` 필드명은 Label Studio 코어 예약어와 충돌 (Image 컴포넌트 storage
backend 등). 라벨 화면에 task 전체 JSON 이 dump 되는 이슈 발생. **`source_name`
으로 우회**.

## 9. 배포 인프라

- **개발/추론 머신**: Ubuntu Server 24.04 LTS (RTX 5060 Ti / RAM 32GB / CUDA 12.8+ / PyTorch 2.6+)
- **외부 노출**: Cloudflare Tunnel (무료, CGNAT 우회)
- **DB 백업**: Oracle Cloud Always Free (standby PG)

## 10. 참여 기관 인터페이스

과제 구조상 본 담당 조직 담당분은 다른 기관과 다음 지점에서 만남:

- **AI 추론 서버 (외부 대학)** — JSON 스키마 (Evidence·Item·Attribute) 로 결과 수신
- **안전기준·리콜 raw (외부 시험연구원)** — xlsx 파싱 스크립트로 우리 DB 시드
- **통관 실증 (외부 관리원)** — 2차년도 실증 단계 인터페이스

각 인터페이스는 우리쪽 스키마 (Evidence·Item·Attribute) 로 정규화되어 들어옴. 이
스키마가 사실상 프로젝트 전체의 공통어.

## 11. 참고 문서

- [../README.md](../README.md) — 프로젝트 개요
- [datasets.md](./datasets.md) — 데이터 소스 카탈로그
- [../blog-post.md](../blog-post.md) — 블로그 발행본
- [../tools/data-import/README.md](../tools/data-import/README.md) — 이관 스크립트 설계
- [../tools/labeling/README.md](../tools/labeling/README.md) — Label Studio 파이프라인
