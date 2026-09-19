# 데이터 소스 카탈로그

프로젝트가 활용하는 데이터 출처와 각 소스가 우리 시스템의 어디에 반영되는지.
raw 데이터 자체는 이 저장소에 포함되지 않음 (`.gitignore`).

## 계획서 명시 3개 공급원

정부 R&D 과제 협약 문서에 명시된 공급원:

1. **제품안전정보센터 (safetykorea.kr)** — 리콜 사례, 안전인증 대상 품목, 위해요소
2. **소비자위해감시시스템 CISS (ciss.go.kr)** — 위해정보 게시판
3. **EU Safety Gate** — 국제 리콜 (부상부위·위해증상 분류, 심각도 부합화)

+ 계획서에 명시된 확장 출처:

- **미국 CPSC (cpsc.gov)** — 이커머스 플랫폼 리콜, AI 도구 도입 (협약 문서)
- **OECD Global Recall Portal** — 회원국 통합 (협약 문서)

## 실제 우리 시스템에 도착하는 형태 (3축)

| 축 | 형태 | 예시 | 이관 방식 |
|---|---|---|---|
| **A. 협업기관 raw xlsx** | 텍스트 위주 (사진 거의 없음) | 안전기준·리콜·사고사례 xlsx | 스크립트로 파싱 → RecallCase·SafetyStandard 시드 |
| **B. 학생 수집** | 폴더 + meta.txt + 사진 | 위 3~5 개 사이트 | ingest 스크립트가 source_url 도메인으로 자동 분기 |
| **C. 자체 크롤 (예정)** | API/JSON | CPSC API, OECD | 2차년도 Open API 연동 |

## 통합 폴더 규약

```
data/raw/<source>/<recall_id>/
  ├─ photo_01.jpg
  ├─ photo_02.jpg
  ├─ meta.txt
  └─ _low_res/         (짧은 변 <500px, 학습 격리)
     └─ photo_NN.jpg
```

meta.txt 포맷 (KEY: VALUE 라인):

```
source_url:    https://...
recall_id:     <원본 ID>
product_name:  <제품명>
category:      <자유 텍스트>
recall_reason: <위해 사유 원문>
notes:         <선택>
```

이 규약 덕분에 학생이 어떤 사이트에서 수집하든 같은 파이프라인이 처리.

## 현재 스냅샷 (블로그 발행 시점)

### 저장소 raw (data/raw/)

| 소스 | 폴더 | 성격 |
|---|---|---|
| safetykorea | 36 | 학생 수집 (국내 인증·리콜) |
| isafe | 201 | 협업 시험연구원 2차 + 학생 |
| eu-safety-gate (수집 종료) | 510 | 학생 수집 완료 |
| cpsc | 575 | 학생 수집 (magnet·battery 특화 포함) |
| oecd | 287 | 협약 문서 명시 소스 |
| nite | 44 | 일본 사고사례 (SEVERITY_MATRIX 보정 근거) |
| **self-captured** (신설) | **60** | 팀·학생 자체 촬영 (KC 마크·안전마크 확보 목적) |
| **합계** | **1,713** | 7-소스 |

이관 정책: 짧은 변 <500px 는 `_low_res/` 서브폴더 기록. 라벨링에는 노출되되 학습
export 단계 dim 안전망 (`--min-side-px 400`) 으로 자동 skip. EU/CPSC/OECD 원본이
대부분 웹 리사이즈판이라 이 안전망이 결정적.

### RecallCase DB (텍스트 매칭 corpus)

7-소스 통합 이후 총 **4,019건**. 도메인 상위 (요약):

- ec.europa.eu **1,430** (학생 510 종료 + xlsx 시드 920)
- (url없음) 460 (xlsx 원본 url 필드 없는 케이스)
- **cpsc.gov 575** (학생 이미지 대량 · magnet·battery 특화 포함)
- **globalrecalls.oecd.org 287** (신설, 협약 문서 명시)
- samrdprc.org.cn 270 · isafe.go.kr 201 · gov.uk 168 · dpac.org.cn 137
- recalls-rappels.canada.ca 86 · 그 외 국제 331 · safetykorea.kr 35
- **nite (recall.caa.go.jp + meti.go.jp + safe-lite) 44** (일본 사고사례 통합)
- self-captured 60

**중요 — 3층 구분**: RecallCase 4,019건은 텍스트 매칭 corpus. 이미지가 있는 것은
1,713 폴더에 국한. 텍스트 매칭에는 기여하지만 이미지 학습에는 못 쓰는 케이스 다수.

## 부족 클래스 진전 · 최종 학습 데이터 (bbox)

R4-C 학생 수집분은 `sharp_edge` 78% 편중이었음. 이후 라운드로 채워, **9 클래스 모두
실 학습 데이터 균형 확보**.

라운드별 recall_reason 텍스트 매칭 카운트 → 최종 학생 실 라벨 (bbox) 로 진화:

| 위해 클래스 | R4-C 라벨 | R5-K 매칭 | **최종 학습 bbox** |
|---|---|---|---|
| `small_part` (삼킴) | 12 | 306 | **356** |
| `long_cord` (끈·drawstring) | 0 | 124 | **102** |
| `opening_gap` (끼임·fall) | 0 | 169 | **133** |
| `sharp_edge` | 46 | 28 | 59 |
| **`magnet`** | 0 | 48 | **85** ⭐⭐ |
| **`button_battery`** | 1 | 4 | 23 |
| **`kc_mark`** | 0 | 0 | **55** ⭐⭐ (self-captured 배치) |
| `age_label` | 0 | 0 | 4 |
| `safety_text` | 0 | 0 | 7 |

**협약 문서 명시 4대 위해요소** (소형부품·자석·버튼형 배터리·날카로운 모서리) 커버
완성. **안전마크 3 클래스** (kc_mark/age/safety) 중 kc_mark 대량 확보.

### 학습 결과 (hazard_v2)

820+ bbox 로 재학습한 YOLOv11s 결과 (val 268):

- **kc_mark mAP50 0.905** ⭐⭐ (P 0.887 · R 0.909) — KC 인증마크 검출 확립
- **opening_gap mAP50 0.800** ⭐⭐ — 유모차·유아용가구 결함
- small_part 0.465 · long_cord 0.453 · sharp_edge 0.436 — 안정
- magnet 0.212 (recall 0.154) — 학습 85 있으나 어려운 클래스
- button_battery/age_label/safety_text — 데이터 부족 (다음 iteration 대상)

hazard_v1 (mAP50 0.53, sharp_edge 78% 편중) → hazard_v2 (9 클래스 실 데이터 균형
+ KC 마크 검출 최초 확립) → **hazard_v3** (7 클래스 재설계 · 케이스 그룹 split ·
채널 버그 수정 후 clean 재측정 — [architecture.md §6.4](./architecture.md) 참조.
v2 세대까지의 수치는 case leakage 로 사후 무효 판정).

카테고리 분류기는 리콜 메타 자동 라벨로 177장/8슬러그 → 3,279장/14슬러그
(category_v4.1). 글로벌 리콜 포털 추가 배치 294 케이스 이관 포함, 라벨링
task 총 3,518.

## 유사 리콜 매칭 코퍼스 — 계보 (2026-09 기준)

결과 화면의 "유사 리콜 사례" 카드가 조회하는 RecallCase 는 **두 계보의 합류점** — 총 4,019건:

| 계보 | 건수 | 경로 |
|---|---:|---|
| 시험연구원 2024 리콜 xlsx (국외) | 1,947 | 초기 수령 패키지 → 어린이제품 필터 → 파싱 시드 |
| 시험연구원 2024 리콜 xlsx (국내) | 460 | 같은 패키지 (원문 행 기반, URL 없음) |
| 수집 데이터셋 meta.txt | 1,612 | 케이스 폴더의 recall_id·사유·URL → 업서트 |

두 계보 모두 리콜 사유 텍스트를 같은 키워드 lexicon 으로 위해 클래스에 자동 분류해
탐지 클래스와 교집합 매칭. 카드에는 계보 출처("시험연구원 2024 리콜 xlsx" vs
"CPSC 수집분(meta.txt)")를 표기한다 — 별도 컬럼 없이 id 접두·URL 도메인에서
결정적으로 도출하므로 과거 행 전부에 소급 적용된다.

## 정량 통계 레이어 (2026-08~09 추가)

리콜·안전기준과 별도로, 시험연구원이 CISS 사고 기록을 품목별로 정제한 **"품목별
Risk Score 산출" xlsx** 가 세 번째 축으로 들어왔다 — 품목 지수(유모차 51.1 · 침대
50.6 · 요람 58.5 / 100)와 증상별 분포로 시드되어, 확정 산식(가중형 단일 점수)의
기본값이 된다. 상세: [architecture.md §4.3~4.4](./architecture.md).

## 라이선스·저작권 유의

- 학습·연구 목적 사용은 대체로 허용 (한국 저작권법 §35-5 공공저작물 자유이용)
- 상업적 재배포는 각 사이트 이용약관 개별 확인 필요
- 사진 EXIF 는 이관 전 `exiftool -all=` 로 메타 제거 권장
- 협업기관에서 받은 raw 데이터는 별도 협약 조건 준수

## 관련 문서

- [architecture.md](./architecture.md) — 시스템 아키텍처
- [../blog-post.md](../blog-post.md) — 블로그 §4 (데이터 3축), §11 (부족 클래스 채우기)
- [../tools/data-import/README.md](../tools/data-import/README.md) — 이관 스크립트 설계
