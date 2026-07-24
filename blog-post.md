---
title: "AI 로 어린이제품 KC 안전기준 위반을 잡아내는 앱을 만들며"
description: "정부 R&D 과제로 시작해서, 리콜 corpus·안전기준 룰엔진·YOLO 탐지기·실시간 카메라 오버레이·다국적 라벨링 파이프라인까지 쌓아 올린 9개월의 기록. 무엇을 골랐고 왜 골랐는지, 무엇에 발이 걸렸는지."
pubDate: 2026-07-24
tags: ["ai", "computer-vision", "yolo", "react-native", "nestjs", "prisma", "label-studio", "kc-safety"]
draft: false
---

> 정부 R&D 과제 의 본 담당 조직 담당분 — 어린이제품 KC 안전기준을
> AI 가 사진 한 장에서 판별하는 웹·앱 플랫폼을 맨땅부터 쌓아 올린 기록.
> **무엇을 왜 골랐고**, **무엇에 발이 걸렸는지**, 그리고 표준·협업기관이 그어놓은
> 선 안에서 어떻게 편의를 얻었는지.

---

## 목차

1. [들어가며 — 왜 이 앱이 필요한가](#1-들어가며--왜-이-앱이-필요한가)
2. [계획서가 요구한 것 — 1차년도 핵심 6기능](#2-계획서가-요구한-것--1차년도-핵심-6기능)
3. [맨땅부터 스택 쌓기 — 무엇을 어떤 순서로 골랐나](#3-맨땅부터-스택-쌓기--무엇을-어떤-순서로-골랐나)
4. [데이터의 세 축 — raw xlsx · 크롤 · 학생 수집](#4-데이터의-세-축--raw-xlsx--크롤--학생-수집)
5. [RuleSet DSL — 협업 시험연구원 안전기준을 코드로](#5-ruleset-dsl--kotiti-안전기준을-코드로)
6. [Risk Score — EU RAPEX RAG 를 우리 도메인에 이식](#6-risk-score--eu-rapex-rag-를-우리-도메인에-이식)
7. [AI 파이프라인 — 탐지 · 분류 · OCR 세 모델 합주](#7-ai-파이프라인--탐지--분류--ocr-세-모델-합주)
8. [모바일 UX — vision-camera 실시간 오버레이의 함정](#8-모바일-ux--vision-camera-실시간-오버레이의-함정)
9. [Label Studio 파이프라인의 진화 — 1-소스에서 4-소스로](#9-label-studio-파이프라인의-진화--1-소스에서-4-소스로)
10. [데이터 이관 스크립트의 실전](#10-데이터-이관-스크립트의-실전)
11. [부족 클래스 채우기 — 편중을 이기는 데이터 라운드](#11-부족-클래스-채우기--편중을-이기는-데이터-라운드)
12. [삽질 로그 — 프로토콜과 상관없이 시간을 잡아먹은 것들](#12-삽질-로그--프로토콜과-상관없이-시간을-잡아먹은-것들)
13. [계획서가 그어놓은 선 — 무엇이 위임됐는가](#13-계획서가-그어놓은-선--무엇이-위임됐는가)
14. [정리 — 이 프로젝트에서 얻은 것](#14-정리--이-프로젝트에서-얻은-것)

---

## 1. 들어가며 — 왜 이 앱이 필요한가

부모가 마트에서 어린이제품 하나를 든다. "이거 안전한가?" 궁금해서 상자를 뒤집어 봐도
KC 인증 마크·안전확인·연령표시가 어디에 있는지, 있어야 할 게 없는 건지 아닌지, 이
제품이 최근 리콜된 제품인지 —  **일반 소비자가 서 있는 그 자리에서 확인할 방법이
없다.** 관련 정보는 있지만 safetykorea.kr, isafe.go.kr, EU Safety Gate, CPSC 등
**여러 공공 사이트에 흩어져** 있고, 대부분은 리콜이 이미 결정된 뒤의 사후 정보다.

이 프로젝트의 목표는 그 간극을 앱 하나로 좁히는 것이다.

- 폰으로 어린이제품을 찍는다
- AI 가 **품목 자동 분류** (인형·유모차·카시트·…)
- **KC 마크·안전확인·연령표시** OCR
- **위해요소 자동 탐지** (작은 부품·자석·단추전지·날카로운 모서리·긴 끈·틈새 등)
- 위해요소 × 협업 시험연구원 안전기준 × 유사 리콜 사례를 종합해 **Risk Score** 산출
- **AR 오버레이**로 화면 위에 실시간 표시 + 안전가이드 + PDF 리포트

정부 R&D 과제 의 1차년도 산출물이 위 6기능. 이 글은 그것을
**맨땅에서 쌓아 올린** 9개월(2026-04~12) 의 기록이다. 결론부터 말하면:

> 1차년도 골격(촬영→분류→탐지→AR→Risk→리포트) 은 e2e 로 가동 중. 활성 룰셋 260 룰,
> 리콜 corpus 3,324건, 라벨링 태스크 525 건. 남은 것은 데이터 라운드를 계속 돌리며
> 부족 클래스를 채우는 일과, 2차년도 확장(교육 콘텐츠·공공데이터 Open API 연동) 을
> 위한 뼈대 마감.

---

## 2. 계획서가 요구한 것 — 1차년도 핵심 6기능

혼자 판단해서 만든 프로젝트가 아니라 협약 문서가 스펙을 못 박아 놓은 프로젝트다.
스택 결정도 데이터 출처도 여기부터 시작한다.

| 기능 | 계획서 인용 (요약) |
|---|---|
| ① 촬영·분류 | 카메라 영상 수집 → HSV-ROI 전처리 → 품목 자동 분류 |
| ② 안전표시 OCR | KC 마크·안전확인·연령표시·주의문구 텍스트 인식 |
| ③ 위해 탐지 | 9 클래스 (소형부품·자석·단추전지·날카로운 모서리·긴 끈·틈새 + 안전마크 3종) |
| ④ AR 오버레이 | 카메라 화면 위 bbox·클래스 라벨·신뢰도 실시간 |
| ⑤ Risk Score | 낮음·중간·높음·불확실 4단계 |
| ⑥ 리포트 | PDF 다운로드 + 이력 관리 |

**분업 구조**:

- **협력 대학**: AI 추론 서버 (YOLOv11 + EasyOCR), Rule Engine 설계
- **협업 시험연구원**: 안전기준·리콜·사고사례 raw 데이터 공급, 검증
- **공동연구개발기관**: 위해정보 원시데이터, 통관 실증
- **본 담당 조직 (본 담당)**: 모바일 앱, 웹 관리자, API 서버, DB, 파이프라인·인프라

각 기관이 **자기 손에 있는 걸 우리 쪽 스키마로 어떻게 흘려보낼지**가 사실상 이 프로젝트의
설계 대부분이다.

---

## 3. 맨땅부터 스택 쌓기 — 무엇을 어떤 순서로 골랐나

### 3.1 시작점 — 아무것도 없다

2026-04 시점 상태: 빈 폴더 하나. 협력 대학의 AI 서버도 그때는 아직 없었고, 협업 시험연구원 가
줄 데이터의 포맷도 확정 전이었다. **확정된 건 계획서 6기능 뿐**.

이 상황에서 만든 첫 결정은 두 가지:
- **모노레포로 간다.** 백엔드·프론트엔드·모바일·AI 서버 인터페이스가 서로 계속 스키마를
  바꿔가며 진화할 것이고, 별도 저장소로 나누면 매번 버전 pin 지옥이 열린다.
- **가능한 한 typescript + python 두 언어로 좁힌다.** 학교·타 기관과 협업하니
  누구든 열어서 수정 가능해야 하고, 계약직·인턴이 붙어도 러닝 커브가 낮아야 한다.

### 3.2 결정 순서

| 순서 | 결정 | 대안 | 왜 이걸 골랐나 |
|---|---|---|---|
| 1 | **pnpm workspaces + Turborepo** | yarn v4, nx, lerna | pnpm hard link 로 디스크 절약 + 학습 곡선 완만. Turborepo 는 캐시 훅이 단순 |
| 2 | **TypeScript 전역** | JavaScript · Kotlin · Swift | 프론트·백·모바일 스키마 공유가 결국 이득. `packages/shared-types` 하나로 모두 참조 |
| 3 | **PostgreSQL + Prisma** | MySQL, MongoDB, TypeORM | Prisma 6 은 migration DSL 이 명료. 나중에 pgvector (RAG) 확장 계획이 있었음 → PG 확정 |
| 4 | **NestJS 11** | Express, Fastify, Hono | RBAC · JWT · Swagger · DI 가 built-in. 정부 R&D 과제 감사에 대비해 **명세를 코드가 아니라 데코레이터로 강제**할 수 있는 게 큼 |
| 5 | **Expo SDK 52 + React Native 0.76** | Flutter, native iOS/Android 분리 | 단독 개발자 부담·모바일 팀 없음. **EAS OTA** 로 재심사 없이 배포 가능한 게 결정적 |
| 6 | **react-native-vision-camera v4** | Expo Camera | Expo Camera 는 실시간 프레임 processor 지원이 약함. AR 오버레이 · 2초 sampling 라이브 모드에는 vision-camera 가 필수 |
| 7 | **FastAPI + Ultralytics YOLOv11** | TorchServe · TF Serving · ONNX Runtime | 협력 대학측 요청. python 생태계라 학생 인계 편하고, Ultralytics 는 predict → JSON 이 원-라이너 |
| 8 | **MobileNetV3-small (분류기) + YOLOv11 (탐지기) 분리** | 통합 YOLO 세그멘테이션 모델 | 분류 정확도 vs bbox 정밀도가 다른 훈련 스케줄이 필요. 두 모델 병렬 학습이 데이터 부족 시점에 안전 |
| 9 | **EasyOCR** | Tesseract, Google Vision | 한글+영문 mix 처리. KC 인증마크 아래 작은 국문 라벨이 주 대상 |
| 10 | **Label Studio (self-host)** | Roboflow, CVAT, labelbox | 개인정보·라이센스 이슈로 클라우드 배제. Docker 한 컨테이너로 뜨고 REST API 로 자동화 가능 |
| 11 | **pgvector + Anthropic/OpenAI 미결정** | Pinecone, Weaviate | 어차피 corpus 규모 만~십만 청크. 별도 벡터 DB 부담 대비 pgvector 로 충분. LLM provider 는 아직 미결정 (2차년도 확장에 걸림) |
| 12 | **Cloudflare Tunnel + Oracle Cloud Always Free** | AWS, ngrok, 자체 IP | 학교·과제 예산으로 무료 티어만 가능. CGNAT 우회 필요 (기관 랜) |

### 3.3 인프라 결정 (2026-05)

부품이 도착한 뒤 확정:

- **개발/추론 머신**: 신규 조립 Ubuntu Server 24.04 LTS 워크스테이션
  (Ryzen 9950X / RTX 5060 Ti 16GB / RAM 32GB)
  → **26.04 LTS 를 고르지 않은 이유**: 출시 직후 CUDA/PyTorch 대응 지연 위험
- **GPU 결정**: RTX 5060 Ti 16GB (Blackwell, sm_120). CUDA 12.8+ / PyTorch 2.6+ 강제
- **iOS**: 1차년도 보류. Apple Developer Program $99/yr 예산이 안 잡혔고,
  안드로이드에서 성능 확인 먼저
- **접속 방식**: 사용자는 Windows 데스크탑 → 서버 SSH. 모바일 디버깅은 Windows 에 폰
  USB 직결 + `adb`

### 3.4 모노레포 최종 구조

```
projects/
├── apps/
│   ├── api/           # NestJS 11 + Prisma 6 + PostgreSQL
│   ├── web/           # SvelteKit 관리자 대시보드
│   ├── mobile/        # Expo SDK 52 + RN 0.76 + vision-camera
│   └── ai/            # FastAPI + Ultralytics + EasyOCR
├── packages/
│   ├── shared-types/  # TS 스키마 공유 (Evidence, Item, Attribute)
│   ├── shared-ui/     # 공용 컴포넌트
│   └── config/        # eslint / tsconfig / prettier 공용
├── tools/
│   ├── data-import/   # 협업 시험연구원 xlsx / recall 이관 스크립트
│   ├── labeling/      # Label Studio setup / refresh / enrich
│   ├── training/      # YOLO / MobileNet 학습
│   └── scripts/       # 인프라 헬퍼
├── data/
│   └── raw/           # .gitignore — 대용량 raw 데이터
└── docs/              # 라운드 이력 · 데이터셋 카탈로그 · 계획서
```

**대전제**: `data/raw/` 는 `.gitignore` — 개인정보·저작권·용량 이슈 모두 여기서 차단.
그 대신 **이관 스크립트가 audit CSV 를 남긴다** — 무엇이 언제 어디서 왔는지가 코드로
재현 가능.

---

## 4. 데이터의 세 축 — raw xlsx · 크롤 · 학생 수집

계획서에는 데이터 출처가 3곳(safetykorea·CISS·EU Safety Gate) 로 적혀 있지만
**실제 우리에게 도착하는 형태**는 세 축이다.

| 축 | 형태 | 출처 예시 | 이관 방식 |
|---|---|---|---|
| **A. 협업기관 raw xlsx** | 텍스트 위주 (사진 거의 없음) | 협업 시험연구원, 관세청 (예정) | 스크립트로 파싱 → `RecallCase`·`SafetyStandard` 시드 |
| **B. 학생 수집** | 폴더 + `meta.txt` + 사진 | safetykorea.kr, isafe.go.kr, EU, CPSC | ingest 스크립트가 소스 분기 |
| **C. 자체 크롤 (예정)** | JSON/API | CPSC API, OECD Global Recall Portal | 2차년도 Open API 연동 범위 |

### 4.1 축 A — 협업 시험연구원 4축 raw

협업 시험연구원 가 2026-06-02 에 넘긴 4개 xlsx:

| 축 | 원본 파일 | 행 수 | 시스템 대응 |
|---|---|---|---|
| 0. 제품 분류 | `종합_표준제품분류체계.xlsx` | 4,854 → **35** (어린이 필터) | `ProductCategory` (`gpc-*` slug) |
| 1. 안전기준 (예시) | `안전기준 데이터(AI비전 학습용 예시).xlsx` | 101 | RuleSet **v0.5** |
| 2. 사고사례 | CISS 5년 + 일본 NITE 1996~2021 | 19만 + 3만 | `SEVERITY_MATRIX` 보정 권장안 |
| 3. 리콜 | 국내 964 + 국외 4,233 | → **2,407** (어린이 필터) | `RecallCase` 시드 |

그 후 2026-06-17 에 **본편(17 품목)** 이 별도로 왔다:

- 예시판: 2 품목 · 101 룰 → **v0.5**
- 본편: 17 품목 · 627 룰 → **v0.6** (활성 룰 35 → **260**, 7.4배)

### 4.2 축 B — 학생·대학원생 수집

폴더 규약을 미리 정해두면 이관 파이프라인이 그대로 재사용된다.

```
1건당 폴더 1개:
  └ <recall_id>/
     ├ photo_01.jpg
     ├ photo_02.jpg
     └ meta.txt

meta.txt (KEY: VALUE 라인):
  source_url:    https://...
  recall_id:     <원본 ID>
  product_name:  <제품명>
  category:      <자유 텍스트 카테고리>
  recall_reason: <위해 사유 원문>
  notes:         <선택>
```

이 규약 덕분에 학생이 어떤 사이트에서 수집하든 (safetykorea·isafe·EU·CPSC)
**같은 파이프라인이 처리**한다. 실제로 R5-F(3파일 473케이스) 와 R5-G(CPSC 296케이스)
때 스크립트를 도메인만 추가하면 끝났다.

### 4.3 이관 결과 (2026-07-24 현재)

| 소스 | 저장소 폴더 | RecallCase (DB) | 성격 |
|---|---|---|---|
| safetykorea | 35 | 34 | R4-C 학생 수집 |
| isafe.go.kr | 201 | 201 | 협업 시험연구원 2차 114 + 대학원생 87 |
| ec.europa.eu | 386 | 1,306 | 대학원생 3차 386 + 협업 시험연구원 xlsx 시드 920 |
| **cpsc.gov** | **296** | 83 | 대학원생 4차 신규 (도메인 신설) |
| 협업 시험연구원 xlsx 국제 시드 (텍스트만) | — | 1,704 | 중국 · 영국 · 캐나다 · 호주 · 프랑스 · 독일 · 뉴질랜드 · 일본 |
| **총 corpus** | 918 | **3,324** | |

> **주의 — 3층 구분**: `RecallCase` (텍스트 매칭 corpus) 는 3,324 건이지만, **이미지가
> 있는 케이스는 918 폴더**, **라벨링 대상 태스크는 525 장**. 세 층이 개념적으로 다르다.
> — CPSC/캐나다 리콜은 corpus 는 있지만 이미지는 없어 유사 리콜 매칭 기여는 하되
> 학습엔 못 씀 → **이미지 학습을 원하면 별도 크롤 필요**.

---

## 5. RuleSet DSL — 협업 시험연구원 안전기준을 코드로

### 5.1 왜 룰엔진이 필요한가

YOLO 가 "sharp_edge 3개, small_part 2개, kc_mark 미검출" 이라고 알려주는 것과, "이
제품은 협업 시험연구원 안전기준 KOTITI-Sheet3-013 을 위반해서 mid 등급" 이라고 알려주는 건
다른 문제다. **AI 출력을 안전기준의 언어로 옮기는 층** 이 필요하다.

우리 답은 **forward-chaining 룰엔진** + 협업 시험연구원 raw xlsx 를 자동 변환한 **RuleSet DSL**.

### 5.2 DSL 예시

```json
{
  "id": "KOTITI-Sheet3-013",
  "category": "gpc-77011400",
  "name": "카시트 하네스 스트랩 이탈 방지",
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
    "message": "하네스 이탈 위험 — 협업 시험연구원 Sheet3-013 위반",
    "standard_code": "KOTITI-Sheet3-013"
  },
  "enabled": true,
  "meta": {
    "kotiti_row": 13,
    "kotiti_element": "하네스 이탈"
  }
}
```

- **`when`**: fact (분류기 출력 + OCR 결과) + detected (YOLO 클래스) 조합 조건
- **`then`**: 점수 가산 · 위반 등급 · 사용자 메시지 · 표준 코드
- **`enabled: false`**: soft drop — 데이터·메타는 보존, 발화만 잠금

### 5.3 예시판 v0.5 → 본편 v0.6 격상

R4-C 시점에 협업 시험연구원 가 보낸 게 "AI비전 학습용 예시" 라 1 품목만 있었다. 얼마 뒤 본편이
왔다.

| 항목 | 예시판 v0.5 | 본편 v0.6 |
|---|---|---|
| 파일 | `안전기준 데이터(AI비전 학습용 예시).xlsx` | `260617_안전기준 데이터(AI비전 학습용)_KOTITI.xlsx` |
| 행 수 | 101 | 627 |
| 품목 | 2 (공통 + 물놀이) | 17 (안전인증 3 + 안전확인 14) + 잔여 |
| **활성 룰** | **35** | **260** (7.4배) |
| AI비전 판별 요소 | 61종 | 155종 |

### 5.4 잔여 3품목의 soft drop

협업 시험연구원이 본편을 보내면서 명시적으로 안내한 것:

> 어린이 놀이기구, 완구, 학용품 3품목은 AI 학습에 제한이 있어 제외됩니다.
> - 어린이 놀이기구: 시설물 성격 + 구조가 제조사별 다양
> - 완구·학용품: 형태 다양성 (기존 협의 사항)

잔여 xlsx 행이 그대로 들어있으니 스크립트가 이걸 어떻게 다룰 것인가가 문제. 세 옵션:

| 옵션 | 판정 |
|---|---|
| 완전 삭제 | ❌ KOTITI가 나중에 학습 가능해지면 복구 불가 |
| enabled=true 강제 진입 | ❌ 협업기관 명시 안내 위반 |
| **soft drop — 데이터 보존 + enabled=false 강제** | ✅ 채택 |

```python
# tools/data-import/extract-kotiti-rules.py
EXCLUDED_CATEGORIES = {"어린이 놀이기구", "완구", "학용품"}

for row in kotiti_rows:
    if row.category in EXCLUDED_CATEGORIES:
        rule.enabled = False
        rule.meta["soft_dropped_reason"] = "협업 시험연구원 협업기관 학습 제외 안내"
    output.append(rule)
```

결과: 활성 260 + **비활성(보존) 370**. 나중에 협업 시험연구원 에서 "이제 학습 가능하다" 하면
스크립트 상수 한 줄 삭제로 활성화.

### 5.5 fact 매핑되지만 symptom 없는 145 룰

본편에 "안전기준 위반" 같은 추상 표현이 145행 있는데, 이건 YOLO 의 특정 클래스로 매핑
불가. 그렇다고 버리면 협업 시험연구원 표준의 정량 반영이 안 됨. 해법:

```python
# 매칭되는 fact 는 있지만 symptom(YOLO 클래스) 매핑이 없는 경우
if rule.has_fact and not rule.has_symptom:
    if "안전인증" in rule.kotiti_element or "확인" in rule.kotiti_element:
        rule.then.add_score = 3   # 인증 표시 관련
    else:
        rule.then.add_score = 2   # 일반 안전기준 위반
```

EU RAG 임계값(low 1~6 / mid 6~12 / high ≥12) 대비 누적 위반이 정량 반영되게.

---

## 6. Risk Score — EU RAPEX RAG 를 우리 도메인에 이식

### 6.1 계획서 명시 알고리즘

협약 문서 관련 조항:

> EU RAPEX RAG (Risk Assessment Guideline) 기반 위해성 평가 모델 설계를 위해
> 한국소비자원 소비자위해감시시스템(CISS) 정보 매칭 및 부합화

즉 **EU 의 위험도 산식을 그대로 쓰고, 한국 CISS 데이터를 매핑**한다. 매핑 축은 두 개:

1. **위해요인 매칭** — CISS 위해요인 텍스트 ↔ EU RAG 24 증상 카테고리
2. **부상부위·위해증상 매칭** — 부상부위(11) × 위해증상(24) 매트릭스

### 6.2 SEVERITY_MATRIX

```typescript
// packages/shared-types/src/risk.ts
export const SEVERITY_MATRIX: number[][] = [
  //         손·팔  머리  얼굴  가슴  복부  등  다리·발  전신  피부  호흡기  기타
  /* 삼킴  */ [ 0,    0,    2,    0,    3,   0,   0,     3,    0,    4,      0 ],
  /* 베임  */ [ 3,    4,    4,    3,    3,   3,   3,     3,    3,    0,      0 ],
  /* 찔림  */ [ 3,    5,    5,    4,    4,   4,   3,     4,    3,    0,      0 ],
  /* 눌림·끼임 */ [ 3, 5,  4,    3,    3,   3,   3,     3,    2,    0,      0 ],
  // ... 24 증상 × 11 부위
];
```

각 셀은 EU RAG 의 severity score (1~5). 매칭 순서:

```
YOLO detected → hazard 클래스 → 증상 매핑 (lexicon)
                                    ↓
                              부상 부위 (룰엔진 fact)
                                    ↓
                        SEVERITY_MATRIX[증상][부위]
                                    ↓
                            × RuleSet add_score
                                    ↓
                     누적 → low/mid/high 등급 산출
```

### 6.3 NITE 데이터로 가중치 보정

일본 NITE (制品評価技術基盤機構) 가 1996~2021 사고사례 3만 건을 공개한다. 계획서는
CISS 만 인용하지만, NITE 데이터로 EU RAG matrix 를 **실제 사고 분포에 맞게 보정**할
수 있는지 분석해봤다.

```python
# tools/data-import/analyze-nite-severity.py
# NITE 3만건 → 위해요인 × 부위 실 분포
# vs EU RAG matrix expected
# → 가중치 보정 권장안 10건 도출
```

결과는 `docs/calibration-nite.md` 로 정리. 실제 적용은 학교측 검토 후 (아직 대기 중 —
EU RAG 원문 존중 우선).

---

## 7. AI 파이프라인 — 탐지 · 분류 · OCR 세 모델 합주

### 7.1 세 모델 왜 나눴나

한 모델(예: YOLOv11-seg) 로 다 할 수도 있다. 왜 세 모델로 나눴나:

| 모델 | 역할 | 왜 분리 |
|---|---|---|
| **YOLOv11s (`hazard_v1.pt`)** | 위해 6 + 안전마크 3 = 9 클래스 bbox 탐지 | 위해요소는 작은 부품 등 좁은 bbox 가 많아 별도 학습 스케줄 |
| **MobileNetV3-small (`category_v3.pt`)** | 협업 시험연구원 35 슬러그 분류 | 온디바이스 실시간 추론용 경량화. 카테고리는 이미지 전역 특징 |
| **EasyOCR** | KC 마크 아래 텍스트 · 사용연령 · 주의문구 | 인증마크는 정형 그래픽이지만 그 아래 국문은 OCR 이 낫다 |

### 7.2 학습 데이터 규모

| 모델 | 현재 학습 데이터 | 결과 |
|---|---|---|
| `hazard_v1.pt` | 79장 (R4-C 학생 수집) | mAP50 **0.53** (sharp_edge 편중) |
| `category_v2.pt` | 79장, 2 슬러그 | val_acc 100% (trivial) |
| `category_v3.pt` | 177장, 8 슬러그 (safetykorea 35 + isafe 114) | val_acc **85.7%** (진짜 다양성) |

### 7.3 온디바이스 vs 서버 추론

계획서는 "온디바이스 추론(오프라인 대응)" 을 명시. 그런데 초기 단계라 서버 추론으로
빠르게 반복 실험 후 성능 목표 달성 시 온디바이스 이관 예정. 현재 흐름:

```
모바일 (Expo) ─사진 POST─▶ NestJS API ─file─▶ FastAPI AI ─inference─▶ Ultralytics
                    ▲                                      │
                    │                              JSON detection
                    └──── Risk Score + violations ◀── Rule Engine (@ NestJS)
```

MobileNetV3-small 는 `.onnx` 로 변환하면 ~5MB 이라 모바일 온디바이스 즉시 가능한
후보. YOLOv11s 는 ~20MB 이라 온디바이스도 가능하지만 라이브 모드 프레임률 감안해서
2차년도 결정.

---

## 8. 모바일 UX — vision-camera 실시간 오버레이의 함정

### 8.1 두 모드

- **단발 검사**: 촬영 → 서버 분석 → 결과 화면
- **라이브 비전**: 카메라 계속 열어놓고 2초마다 자동 프레임 sampling → 서버 → 오버레이

라이브 모드가 UX 킬러 기능이지만 구현이 여러 지점에서 폭발했다.

### 8.2 SurfaceView dim reporting

react-native-vision-camera 는 안드로이드에서 `SurfaceView` 를 쓰는데, 이 뷰가 부모
컨테이너에 report 하는 자기 크기가 특정 조건에서 0 이 되는 이슈가 있다. 우리 앱에서
컨테이너에 `borderRadius` 를 준 순간 미리보기가 사라졌다.

```tsx
// ❌ 미리보기 사라짐
<View style={{ borderRadius: 20 }}>
  <Camera style={StyleSheet.absoluteFill} ... />
</View>

// ✅ overflow:hidden 명시 + Camera 절대 위치
<View style={{ borderRadius: 20, overflow: 'hidden' }}>
  <Camera style={StyleSheet.absoluteFill} ... />
</View>
```

또한 `useCameraFormat({ photoAspectRatio: 1 })` 로 1:1 강제해서 미리보기·촬영 결과의
좌표계 매핑이 이슈되는 걸 원천 차단.

### 8.3 안전 시각화의 진화

정상 판독일 때 사용자에게 "안전하다" 를 어떻게 보여줄까. 세 번 갈아엎었다:

| 시도 | 시각화 | 문제 |
|---|---|---|
| 1차 | 가운데 60% 초록 box | 사용자가 "제품 안에 뭐가 있나?" 오해 |
| 2차 | 상단 초록 배너 | 이미지와 분리돼 무엇에 대한 안전인지 모호 |
| **3차 (현재)** | **이미지 외곽 초록 border + ✓ 마크** | ✅ 사진 자체를 감싸서 즉시 이해 |

교훈: **미리 그린 오버레이가 misleading 하면 데이터로 계속 오해를 재생산**한다.
근본 해결로 바로 갈 것.

### 8.4 EAS OTA production channel

Expo 의 결정적 무기. 재심사(구글 플레이 스토어) 없이 자바스크립트 번들 교체가 즉시 됨.
R5-A + R5-D 배포 시 안드로이드·iOS 양쪽 채널로 발행:

```
eas update --branch production --message "R5-A+D: 협업 시험연구원 조항 툴팁 + 발화 분석 카드"
  ├─ android update: 44658499-...
  └─ ios     update: (동일 그룹 ID)
```

발행 완료 후 사용자 폰이 앱 재시작 시 새 번들 fetch. 회의 중 새 기능이 바로 보이는 게
정부 R&D 심사에서 결정적으로 좋다.

---

## 9. Label Studio 파이프라인의 진화 — 1-소스에서 4-소스로

### 9.1 시작 — 하나의 소스 (safetykorea)

R4-C 학생 수집분 79장을 라벨링하려고 처음 붙인 게 Label Studio Community.
`docker-compose.yml` 하나, `object-detection.xml` 라벨 config 하나, `setup-project.py`
로 프로젝트 자동 생성.

```
tools/labeling/
├── docker-compose.yml
├── setup-project.py         # LS API 로 프로젝트·storage upsert
├── enrich-tasks.py          # meta.txt → task.data 주입
├── refresh-data.sh          # 1-step: rsync + sync + enrich
└── templates/
    └── object-detection.xml  # 9 클래스 bbox 라벨
```

`setup-project.py` 는 `--path /data-source/raw/safetykorea` 하드코드였다.

### 9.2 소스가 늘어난다 — 다중 storage 지원

R5-F 에서 대학원생이 EU + isafe 를 대량 전달. 두 방향 중 선택:

| 옵션 | 학생 UX | 진행률 관리 |
|---|---|---|
| A. 소스별 프로젝트 분리 (3개) | ❌ 왔다갔다 | ✅ 프로젝트 대시보드로 |
| **B. 한 프로젝트에 storage 3개** | ✅ 한 화면 | 태스크 필터 |

B 선택. `setup-project.py` 를 `--path` 다중 지원으로 확장:

```python
# path → storage title 매핑 (선언적)
DEFAULT_STORAGES: dict[str, str] = {
    "/data-source/raw/safetykorea":    "safetykorea raw",
    "/data-source/raw/isafe":          "isafe raw",
    "/data-source/raw/eu-safety-gate": "eu-safety-gate raw",
}

for path, title in DEFAULT_STORAGES.items():
    upsert_storage(project_id, path=path, title=title)
```

`refresh-data.sh` 는 각 소스 순회 rsync (`--exclude='_low_res/'`) → LS storage sync →
enrich. 한 번 실행으로 3 소스 자동 동기화.

### 9.3 R5-G — CPSC 추가로 4-소스

CPSC 296건이 오면서 `data/raw/cpsc/` 신설. 파이프라인은 세 파일만 손보면 끝:

```diff
# setup-project.py
DEFAULT_STORAGES = {
    ...
+   "/data-source/raw/cpsc": "cpsc raw",
}

# enrich-tasks.py
- KNOWN_SOURCES = ("safetykorea", "isafe", "eu-safety-gate")
+ KNOWN_SOURCES = ("safetykorea", "isafe", "eu-safety-gate", "cpsc")
- IMG_SOURCE_RE = re.compile(r"raw/(safetykorea|isafe|eu-safety-gate)/([^/]+)/")
+ IMG_SOURCE_RE = re.compile(r"raw/(safetykorea|isafe|eu-safety-gate|cpsc)/([^/]+)/")

# refresh-data.sh
- DEFAULT_SOURCES=(safetykorea isafe eu-safety-gate)
+ DEFAULT_SOURCES=(safetykorea isafe eu-safety-gate cpsc)
```

**설계 원칙**: 소스별 특수 로직은 코드가 아니라 데이터(DEFAULT_STORAGES) 에. 다음 소스가
왔을 때 손봐야 할 곳이 3개 이하가 되도록 상수만 관리.

### 9.4 결과

| 시점 | LS 태스크 | 완료 |
|---|---|---|
| R4-C (safetykorea) | 79 | 79 |
| R5-F 이후 (isafe + eu 추가) | 435 | 79 |
| **R5-G 이후 (cpsc 추가, 현재)** | **525** | 105 |

라벨링 진행 중.

---

## 10. 데이터 이관 스크립트의 실전

### 10.1 audit CSV 라는 안전장치

`data/raw/` 는 gitignore. 그래서 이관 스크립트가 무엇을 어디로 옮겼는지 **CSV 로 남기지
않으면 재현이 안 된다**. 매 배치마다 `_audit-2026-07-<batch>.csv` 산출.

```csv
source,orig_folder,target,folder_id,status,images,low_res
A_07-14_original,EU Safety Gate/유모차/OR 00027 26,eu-safety-gate,OR-00027-26,copied,1,0
A_07-14_original,소비자위해감시시스템 CISS/유모차/443,isafe,443,skip_exists_in_repo,0,0
B_07-15_7z,어린이/수유용품/66,isafe,66,skip_dup_of_A_07-14_original,0,0
...
```

이 CSV 하나로 이관 후에도 **어느 소스에서 어느 케이스가 왜 스킵됐는지** 재구성 가능.

### 10.2 source_url 도메인 분기

학생이 폴더명을 "CISS" 로 짓든 "유모차" 로 짓든 무관. **판정은 오직 `source_url` 도메인**:

```python
def decide_target(meta: dict[str, str]) -> tuple[str, str] | None:
    url = meta.get("source_url", "")
    rid = meta.get("recall_id", "").strip()
    if not rid:
        return None
    if "cpsc.gov" in url:
        return "cpsc", normalize_cpsc_id(rid)
    if "ec.europa.eu" in url:
        return "eu-safety-gate", normalize_eu_id(rid)
    if "isafe.go.kr" in url:
        return "isafe", rid.strip()
    if "safetykorea.kr" in url:
        return "safetykorea", rid.strip()
    return None
```

이 덕분에 R5-F 첫 zip 의 "CISS 폴더가 실제로는 isafe.go.kr" 이슈도 자동으로 올바른 곳
(`data/raw/isafe/`) 으로 흡수됐다.

### 10.3 recall_id 정규화

- **EU**: `A11/1222/17` · `A11.1222.17` · `A11 1222 17` → `A11-1222-17` (통일)
- **isafe**: 숫자 그대로 (`122`, `130`, ...)
- **CPSC**: `14-236` 형식 그대로 유지
- **safetykorea**: `CB061R1221-6001B` 대문자·공백 제거

핵심은 **정규화 규칙을 코드에 못박기**. 정규화 규칙이 스크립트마다 다르면 소스 간
중복 검사가 뚫린다.

### 10.4 low-res 격리

EU / CPSC 원본 이미지는 웹 리사이즈판이 많아 짧은 변 500px 미만이 대다수.

```python
if short_side < 500:
    shutil.copy2(img, dst / "_low_res" / photo_name)
else:
    shutil.copy2(img, dst / photo_name)
```

`_low_res/` 폴더는 `refresh-data.sh` 의 rsync `--exclude` 로 서버에 안 올라감 →
Label Studio 라벨링 대상에서 자동 제외. **유사 리콜 매칭에는 원본 텍스트가 쓰이니
정보 손실은 없음** — 학습만 격리.

### 10.5 rsync 실패 → tar over ssh 우회

첫 R5-F 배포 시 Windows 로컬에서 서버로 rsync 실행 → `Connection reset by peer`.
로컬 rsync 3.4.1 ↔ 원격 3.2.7 프로토콜 이슈였다. 우회:

```bash
# rsync 대신 tar over ssh
(cd data/raw && tar --exclude='_low_res' -cf - eu-safety-gate) \
  | ssh $SERVER "cd ~/projects/kc-safety-ai/data/raw && tar -xf -"
```

이관 규모(수백MB) 라 tar over ssh 가 rsync 못지않게 빠르고, 프로토콜 호환 이슈 없음.
정착.

### 10.6 CP949 파일명 (7z 특유)

한글 Windows 에서 만든 7z 는 파일명이 CP949 로 저장된다. python 의 `py7zr` 은
UTF-8 로 해석해서 파일명이 깨짐.

```
$ python -c 'import py7zr; ...'
- 어린이/수유용품/66/1.jpg
+ ���/����ǰ/66/1.jpg   ← 깨짐
```

해결: `bsdtar` (MSYS2 기본) 은 인코딩 자동 해석. `subprocess.run(["bsdtar", "-xf", ...])`
로 통일.

---

## 11. 부족 클래스 채우기 — 편중을 이기는 데이터 라운드

### 11.1 R4-C 학생 79장의 편중

첫 학생 수집분 라벨링 결과:

```
sharp_edge       46 (78%)   ← 압도적 편중
small_part       12
button_battery    1
magnet            0
long_cord         0
opening_gap       0 (라벨링 기준)
kc_mark / age_label / safety_text  0
```

이 데이터로 학습한 `hazard_v1.pt` 는 학용가위 · 일반 도구류를 못 잡음. **학습 분포 밖**.

### 11.2 라운드별 부족 클래스 진전

| 클래스 | R4-C 학생 | R5-F 대학원생 | R5-G CPSC | 판정 |
|---|---|---|---|---|
| `long_cord` | 0 | 31 | 47 | ✅ 78건 확보 |
| `opening_gap` | 0 | 26 | **162** | ⭐⭐ 188건 확보 |
| `small_part` | 12 | 65 | 8 | ✅ 85건 |
| `sharp_edge` | 46 | 8 | 14 | 꾸준 |
| `magnet` | 0 | 0 | 0 | ❌ 여전 부족 |
| `button_battery` | 1 | 0 | 0 | ❌ 여전 부족 |

### 11.3 남은 두 클래스 — 왜 안 잡히나

**`magnet`, `button_battery`** 는 다음 라운드도 초점. 원인:

- 자석 · 코인셀 리콜은 있지만 **원본 사이트에 실 제품 사진이 없는 경우가 많다**.
  리콜문에 "OO사 자석 완구" 만 적히고 사진 부재.
- CPSC 296건에도 관련 리콜은 있지만 (Zen Magnets 등) 사진이 벡터 그래픽/썸네일만.

다음 라운드는 **키워드 특정 크롤** (CPSC recall_url 에서 사진 URL 직 파싱) 또는 **OECD
Global Recall Portal** (자석 삼킴 별도 카테고리) 로 접근 예정.

### 11.4 편중이 학습에 미치는 영향 — 실제 관측

R4-C hazard_v1 은 학용가위(sharp_edge 계열이지만 학습 도구 형태) 를 못 잡았다.
Threshold 를 0.7 → 0.5 → 0.3 으로 낮춰가며 관측 (`HAZARD_CONFIDENCE_MIN` env):

```
threshold 0.7:  학용가위 검출 0건
threshold 0.5:  간헐 검출 (신뢰도 0.51~0.58)
threshold 0.3:  검출 대부분 성공, 오탐 소량
```

현재 0.3 유지. **모델 재학습 없이 파라미터 조정으로 임시 대응** — 근본은 R5-F/G
데이터로 v2 재학습 시 해소 예정.

---

## 12. 삽질 로그 — 프로토콜과 상관없이 시간을 잡아먹은 것들

### 12.1 "CISS 폴더" 함정

대학원생 첫 zip 을 검토하다 발견:

```
AI 어린이 위해제품 데이터셋.zip/
  ├ EU Safety Gate/       ← 진짜 EU 데이터
  └ 소비자위해감시시스템 CISS/  ← 폴더명은 CISS
     └ 유모차/443/meta.txt
        source_url: https://www.isafe.go.kr/...  ← 실제로는 isafe!
```

즉 **폴더명(CISS) 과 실제 소스(isafe.go.kr) 가 다름**. 학생이 CISS 대신 접근성 좋은
isafe.go.kr 로 대체 수집한 것.

- 우리 이관 스크립트는 source_url 로 분기하므로 **자동으로 올바르게 `data/raw/isafe/` 로**
- 다만 그중 22건이 이미 협업 시험연구원 2차 데이터셋(114건) 과 recall_id 중복 → 이관 스킵
- **폴더명은 그저 힌트**. 신뢰의 기준은 meta.txt 안의 source_url.

### 12.2 Label Studio `$source` 예약어 충돌

R5-F 초기 배포 후 학생이 스크린샷을 보냈다. 라벨 화면 상단 "소스:" 자리에 **task 전체
JSON 이 통째로 dump** 되고 있었다.

```
소스: {"id":2936,"predictions":[],"annotations":[],"drafts":[],"annotators":[],...전체 JSON...}
```

원인: Label Studio 는 `source` 를 Image 컴포넌트 storage backend 등 코어 개념으로
예약해 뒀다. `task.data.source` 참조가 실패하며 fallback 으로 전체 task 를 dump 하는
것으로 추정 (문서화 안 됨). 해결:

```diff
# object-detection.xml
- <Header value="소스: $source  ·  ID: $recall_id"/>
+ <Header value="소스: $source_name  ·  ID: $recall_id"/>

# enrich-tasks.py
- "source": source,
+ "source_name": source,
```

label_config PATCH + enrich 435 태스크 전량 재갱신. 정상 표시로 복구.

**교훈**: LS 의 예약어 목록은 공식 문서에 다 안 나온다. 필드명은 무난한 접두사(`app_`,
`meta_`, `_name`) 를 붙이는 습관.

### 12.3 MSYS 경로 mangling

Git Bash 에서 setup-project.py 를 실행하면:

```
python setup-project.py --path /data-source/raw/cpsc
```

MSYS 가 `/data-source/...` 를 Unix 경로로 오해해서 `C:/Program Files/Git/data-source/...` 로
변환. Label Studio 에 잘못된 절대경로 전송. 해결:

```bash
MSYS_NO_PATHCONV=1 python setup-project.py --path /data-source/raw/cpsc
```

이걸 스크립트 헤더에 못박거나 `--path=/data-source/...` 형태로 인자 파싱을 우회하면
더 안전.

### 12.4 Label Studio 1.23 legacy 토큰 활성화

LS 1.23 부터 legacy API 토큰이 **기본 비활성**. 최초 1회 활성화 명령 필요:

```bash
docker exec kc-label-studio bash -c 'cd /label-studio && python label_studio/manage.py shell -c "
from organizations.models import Organization
from jwt_auth.models import JWTSettings
o = Organization.objects.first()
s, _ = JWTSettings.objects.get_or_create(organization=o)
s.legacy_api_tokens_enabled = True
s.save()"'
```

이걸 안 하고 토큰 조회하면 응답에 `token` 필드가 아예 안 옴. LS 업그레이드 릴리스 노트에
있지만 배포 자동화에서 놓치기 쉽다.

### 12.5 storage 의 `recursive_scan` 은 REST 로 못 켠다

`POST /api/storages/localfiles` 로 storage 생성 시 `recursive_scan` 필드가 REST 로 안
먹는다 (LS bug/design). 서브폴더 스캔이 안 되어 이미지 발견 0건.

해결: Django shell 로 직접 update:

```bash
docker exec kc-label-studio bash -c "cd /label-studio && python label_studio/manage.py shell -c \"
from io_storages.localfiles.models import LocalFilesImportStorage
LocalFilesImportStorage.objects.filter(id__in=[2,3,4]).update(recursive_scan=True)\""
```

storage 생성 후 이 한 줄이 자동으로 나와야 함을 `setup-project.py` docstring 에 못박음.

### 12.6 EU 이미지 대부분이 500px 미만

EU Safety Gate 이미지 386건 중 정상 이미지 183 vs low-res 격리 203. **절반이 학습
불가**. CPSC 는 더 심해서 296건 중 정상 90 vs low-res 730.

- 유사 리콜 매칭 corpus 로는 여전히 유효 (텍스트 매칭)
- 학습에는 안 씀 (bbox 정확도 저하)
- 다음 라운드에서 EU/CPSC 사이트의 원본 고해상도 링크가 있는 케이스만 별도 크롤 검토

### 12.7 협업 시험연구원 예시판 vs 본편

첫 협업 시험연구원 파일 이름:

```
안전기준 데이터(AI비전 학습용 예시).xlsx
```

"예시" 라는 단어를 놓치고 2 품목만으로 v0.5 를 릴리스한 뒤, 협업 시험연구원 로부터 "본편이
따로 있다" 는 안내를 받고 부랴부랴 v0.6 로 격상. **파일명의 괄호 안 단어를 놓치지
말 것.**

교훈: 협업 raw 는 **파일명의 접미어 · 시트명 · 첫 행 헤더까지** 다시 읽고 시작.

---

## 13. 계획서가 그어놓은 선 — 무엇이 위임됐는가

R5-G 이후 사용자와의 대화에서 나온 발견 하나:

> **RecallCase corpus 3,324건 중 캐나다·CPSC 리콜이 이미 있다.** 그런데 "다음 라운드
> 초점" 이라고 반복해서 말해왔다.

이유는 두 층이 다르기 때문이다:

| 층 | 3,324건 | 상황 |
|---|---|---|
| **텍스트 corpus (RecallCase)** | 있음 | 협업 시험연구원 6월 xlsx 시드가 국제 리콜 텍스트를 이미 포함 |
| **이미지 (원본 사진)** | 없음 | 협업 시험연구원 xlsx 는 sourceUrl + recall_reason 만 |
| **라벨링된 학습 데이터** | 없음 | 이미지 자체가 없으니 학습 불가 |

즉 계획서가 "OECD 및 주요국" 이라고 열린 표현으로 준 부분은 **텍스트 매칭 corpus 는
협업 시험연구원 가 이미 채웠고, 이미지 학습은 우리가 별도 크롤로 채워야 하는** 구도.

또 하나 위임 지점:

- **KS X 3286** (자동등록) 이 스마트팜에 있듯이, 여기서는 **협업 시험연구원 안전기준 세부 시트** 가
  룰의 원천. 우리가 안전기준 룰을 임의로 늘리면 표준 위반.
- **국가법령정보센터** (안전확인대상 어린이제품 안전기준) 원문이 궁극 진리원. 협업 시험연구원
  raw 는 그것의 표 정리본. **의미론적 충돌 시 법령 원문 우선**.

이 구분을 이해하고 나면 "어디까지 우리가 만들어야 하는 부분인가" 가 명확해진다.

---

## 14. 정리 — 이 프로젝트에서 얻은 것

### 14.1 현 시점 스냅샷 (2026-07-24)

| 축 | 수치 |
|---|---|
| RuleSet | v0.6 활성 260 룰 (협업 시험연구원 본편 17품목) |
| RecallCase corpus | 3,324건 |
| 저장소 이미지 | 918 폴더 (safetykorea 35 · isafe 201 · eu 386 · cpsc 296) |
| Label Studio 태스크 | 525 (완료 105 / 미완료 420) |
| AI 모델 | hazard_v1 mAP50 0.53 · category_v3 val_acc 85.7% |
| 배포 | 모바일 EAS OTA + 웹 Cloudflare Tunnel + API Public |

### 14.2 다음 라운드 후보

- **magnet · button_battery** 채우기 — OECD Global Recall Portal 특정 카테고리 크롤
- **hazard_v2** 재학습 — R5-F/G 이미지 라벨링 완료 후 편중 해소
- **category_v4** — 협업 시험연구원 8 슬러그 → 최대 15 슬러그 확장 (EU 카테고리 세분 반영)
- **2차년도 진입** — 교육 콘텐츠 오버레이 · 공공데이터 Open API 연동

### 14.3 얻은 것

**1. 협업 데이터의 실체는 파일명 안에 있다.** "예시" 라는 접미어 하나, 폴더명 "CISS" 하나,
`source_url` 도메인 하나 — 이 셋 중 신뢰할 만한 것은 마지막뿐이었다. 초기 판단은
`source_url` 도메인 하나만 믿고 나머지는 참고만.

**2. `_low_res/` 같은 격리 폴더 하나가 학습 파이프라인을 지킨다.** 저해상도 이미지를
그대로 학습에 넣으면 mAP 가 조용히 떨어진다. 별도 폴더로 밀어놓고, 파이프라인
(rsync exclude · LS regex) 이 자동으로 걸러내는 구조가 안정적.

**3. 다중 소스 파이프라인의 핵심은 "상수만 관리"** 다. `DEFAULT_STORAGES`, `KNOWN_SOURCES`,
`DEFAULT_SOURCES` 세 상수만 바꿔서 4번째 소스가 붙었다. 소스별 특수 로직을 함수로
쓰기 시작하면 5번째 소스에서 다시 리팩터링한다.

**4. 표준·협업기관이 그어놓은 선을 존중하면 오히려 편의가 열린다.** 협업 시험연구원 가 "이 3
품목은 학습 제외" 라고 안내한 걸 soft drop 으로 데이터·메타만 보존해뒀더니, 나중에
"이제 학습 가능하다" 안내가 오면 상수 한 줄로 활성화. 완전 삭제했다면 재수집해야 했다.

**5. 서버 배포 자동화의 마지막 5%가 가장 오래 걸린다.** rsync 프로토콜 이슈, LS legacy
토큰 활성화, storage recursive_scan, MSYS 경로 mangling — 각각은 5분짜리 이슈지만
합치면 반나절. 매번 만난 문제는 스크립트 docstring 에 못박아 두는 습관이
다음 사람(future me)을 살린다.

---

*이 글은 공공 어린이제품 안전 AI 과제의 본 담당 조직 담당분 (WEB/APP 플랫폼) 개발
기록이다. 협약 문서의 조항·표 번호는 원문 참조.*
