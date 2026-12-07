# KC Safety AI — 어린이제품 안전기준 인지·확인 AI 플랫폼

> 정부 R&D 과제 AI 로 어린이제품이 KC 안전기준을 위반하는지
> 사진 한 장에서 판별하는 웹·앱 플랫폼. 이 저장소는 프로젝트의 **아키텍처·설계 결정·
> 파이프라인 진화**를 문서화한 공개 스냅샷입니다.

📝 **블로그 글**: [AI 로 어린이제품 KC 안전기준 위반을 잡아내는 앱을 만들며](./blog-post.md)

---

## 이 저장소는 무엇인가

- 실제 개발은 별도 사설 저장소에서 진행. 이 곳은 **블로그 발행 시점의 공개 스냅샷**.
- **협업기관 이름·개인정보·인프라 좌표·raw 데이터는 제외**돼 있음. 아키텍처와 설계
  결정을 이해하는 데 필요한 것만 남김.
- 블로그 발행 시점 태그: `v1.0-blog` — 블로그 원문은 이 태그의 스냅샷을 가리킵니다.
- 이후 갱신은 `main` 브랜치에서 계속됩니다 — 2026-09 산식 확정·근거 추적,
  **2026-10 ~ 11 근거 감사·산식 실험실·품목 화면** (아래 "최근 갱신").

## 프로젝트 개요

| 축 | 내용 |
|---|---|
| 목표 | 폰으로 어린이제품 촬영 → AI 가 위해요소·안전기준 위반·Risk Score 를 실시간 판정 |
| 담당 범위 | 모바일 앱 · 웹 관리자 · API 서버 · DB 스키마 · 데이터/라벨링 파이프라인 |
| 협업 인터페이스 | AI 추론 서버 (외부 대학) · 안전기준/리콜 raw 데이터 (외부 시험연구원) · 통관 실증 (외부 관리원) |
| 기간 | 1차년도 2026-04 ~ 2026-12 (9개월) |
| 현재 상태 (2026-11 말) | 10월 현장 시연 대응 · **운영 산식: 품목 사고 통계 + min(5, 물리 위해 ÷ 10) — 9월 정의 유지** · 등급 낮음 / 보통 / 주의 / 위험 · 결과 화면 간편·상세 두 모드 · 품목 화면 9종(점수는 사고 통계가 있는 3종만) · Android·iOS 무선 업데이트 운영 |

## 스택 결정 요약

| 계층 | 선택 | 이유 (요약) |
|---|---|---|
| 모노레포 | pnpm workspaces + Turborepo | 프론트·백·모바일 스키마 공유가 잦음 |
| 언어 | TypeScript 전역 + Python (AI/이관) | 학교·타 기관 협업 러닝 커브 최소화 |
| DB | PostgreSQL + Prisma 6 | 나중에 pgvector RAG 확장 계획 |
| API | NestJS 11 | RBAC·JWT·Swagger·DI 내장, 감사 대비 데코레이터 강제 |
| 모바일 | Expo SDK 57 + React Native 0.86 (2026-09 에 52 → 57) | 단독 개발자 부담·EAS OTA (재심사 없이 배포) |
| 관리자 웹 | Next.js 15 (App Router) | 리포트·PDF·산식 실험실. 2026-11 부터 앱 화면의 웹 묶음도 하위 경로에 탑재 |
| 카메라 | react-native-vision-camera v4 | 실시간 프레임 processor 필요 |
| AI 서버 | FastAPI + Ultralytics YOLOv11 | 모델 추론 원-라이너, python 학생 인계 편함 |
| 분류기 | MobileNetV3-small | 온디바이스 이관 가능한 경량 |
| OCR | EasyOCR | 한글+영문 mix |
| 라벨링 | Label Studio (self-host) | 개인정보·라이센스 이슈로 클라우드 배제 |
| 벡터 검색 | pgvector | 별도 벡터 DB 부담 대비 corpus 규모 충분 |
| 배포 | Cloudflare Tunnel + Ubuntu 워크스테이션 | 무료 티어 + CGNAT 우회 |

상세 결정 흐름은 [docs/architecture.md](./docs/architecture.md) 및 [blog-post.md §3](./blog-post.md).

## 저장소 구조 (개발 저장소 기준)

```
apps/
├── api/           # NestJS 11 + Prisma 6 + PostgreSQL
├── web-admin/     # Next.js 15 관리자 대시보드 (+ 앱 화면의 웹 묶음)
├── mobile/        # Expo SDK 57 + RN 0.86 + vision-camera
└── ai-inference/  # FastAPI + Ultralytics + EasyOCR

packages/
├── shared-types/  # 스키마·판정 함수 공유 (Evidence, Item, Attribute, 점수 보류 게이트)
├── rules-schema/  # RuleSet DSL 스키마
├── api-client/    # API 클라이언트
└── config/        # eslint / tsconfig / prettier

tools/
├── data-import/   # 안전기준 raw xlsx → RuleSet DSL 변환 · 리콜 이관
├── labeling/      # Label Studio 셋업 / refresh / task enrich
├── training/      # YOLOv11 / MobileNetV3 학습
└── validation/    # 원자료 ↔ 구현 대조 검사
```

(이전 판의 `web/ # SvelteKit` 표기는 오기였습니다 — 관리자 웹은 처음부터 Next.js.)

## 데이터 파이프라인 3층

이 프로젝트를 이해하는 핵심 개념 — **세 층이 별개**:

| 층 | 형태 | 용도 |
|---|---|---|
| **리콜 corpus** (`RecallCase` DB) | 케이스 단위 텍스트 메타 (recall_reason 등) | 유사 리콜 매칭 · 룰엔진 fact 자동 분류 |
| **이미지 (raw 저장소)** | 폴더 + meta.txt + 사진 | 학습 후보 & UI 썸네일 |
| **라벨링 태스크** (Label Studio) | bbox 라벨링 대상 | YOLOv11 / MobileNetV3 재학습 입력 |

한 소스가 세 층 모두에 존재하지 않을 수 있음 (예: 텍스트 corpus 는 있지만 이미지가
없는 경우 — 학습에는 못 쓰지만 유사 리콜 매칭엔 기여). 상세는 [docs/architecture.md](./docs/architecture.md#데이터-파이프라인).

## 최근 갱신 (2026-10 ~ 11)

두 달 동안 한 일은 "더 만들기"보다 **근거를 다시 재는 일**에 가까웠습니다.

| 시기 | 한 일 | 문서 |
|---|---|---|
| 10월 | 화면의 숫자를 원자료와 다시 대조 · **점수를 내지 않는 경우**(품목 미확정 · 통계 미지원 · 위해 부위 미특정)를 정함 · 점수 추적 안내서 | [architecture §4.7](./docs/architecture.md) |
| 10월 | 공식 인증정보 조회 연동 · 수집 데이터 감사 · 유아 제품 유형 정리 | [architecture §5.5](./docs/architecture.md) · [datasets](./docs/datasets.md) |
| 11월 | 산식 실험실 · 부위 탐지 모델(시험용) · 가중 구성을 넓힌 산식(v2·v3)을 시험한 뒤 **운영 산식은 9월 정의로 정리** | [architecture §4.8 · §6.6](./docs/architecture.md) |
| 11월 | 결과 화면의 간편·상세 두 모드 · 등급 이름 변경(낮음 / 보통 / 주의 / 위험) | [architecture §4.9](./docs/architecture.md) |
| 11월 | 품목 화면 9종 — 사고 데이터(비식별) · 리콜 데이터 · KC 정보 · 앱 화면의 웹판 | [architecture §7.3 · §7.4](./docs/architecture.md) |
| 11월 | 신규 품목 분류 후보 검증 → **배포 보류** | [architecture §6.8](./docs/architecture.md) |
| 9 ~ 11월 | iOS TestFlight 배포 · Expo SDK 57 업그레이드 · 배포 절차 정비 | [architecture §7.2 · §9.1](./docs/architecture.md) |

읽을 때 주의할 점:

- 점수는 **품목 사고 통계에서 출발하는 참고 점수**입니다. 제품의 사고 확률이나 안전 인증
  결과가 아닙니다.
- 부위 탐지 모델은 시험용이고 신규 품목 분류 후보는 배포를 보류했습니다. 문서의 일치
  수치는 독립된 성능 지표가 아닙니다.
- "미확인"은 사진에서 찾지 못했다는 뜻이며, 제품에 표시가 없다는 판정이 아닙니다.

## 라운드 진행 방식

기술 부채·데이터 편중을 **작은 라운드로 반복 해소**. 라운드마다:

1. 목표 정의 (어떤 지표를 얼마나 개선할 것인가)
2. 이관 스크립트 dry-run → apply → audit CSV
3. 파이프라인 서버 배포 (DB import · Label Studio sync)
4. 문서 갱신 (`docs/round-history.md`)
5. 커밋 태그

이 방식으로 R1 (시드 메타) → R4-C (학생 데이터) → R5-A/D (모바일 시각화) → R5-F (대학원생
3파일) → R5-G (CPSC 신규) 순으로 진행. 상세는 블로그 §4·§11.

## 참조 문서

- [blog-post.md](./blog-post.md) — 블로그 발행본 (frontmatter 포함)
- [docs/architecture.md](./docs/architecture.md) — 아키텍처 상세
- [docs/datasets.md](./docs/datasets.md) — 데이터 소스 카탈로그 (마스킹)
- [tools/data-import/README.md](./tools/data-import/README.md) — 이관 스크립트 설계
- [tools/labeling/README.md](./tools/labeling/README.md) — Label Studio 파이프라인 설계

## 라이선스

정부 R&D 과제 산출물. 참여기관 표기 및 협약 규정에 따름. 상세는 [LICENSE](./LICENSE).

## 문의

블로그 글에 대한 문의는 블로그 페이지 댓글로. 프로젝트 자체 문의는 담당 조직으로.
