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
- 이후 갱신(산식 확정·근거 추적 등, 2026-09)은 `main` 브랜치에서 계속됩니다.

## 프로젝트 개요

| 축 | 내용 |
|---|---|
| 목표 | 폰으로 어린이제품 촬영 → AI 가 위해요소·안전기준 위반·Risk Score 를 실시간 판정 |
| 담당 범위 | 모바일 앱 · 웹 관리자 · API 서버 · DB 스키마 · 데이터/라벨링 파이프라인 |
| 협업 인터페이스 | AI 추론 서버 (외부 대학) · 안전기준/리콜 raw 데이터 (외부 시험연구원) · 통관 실증 (외부 관리원) |
| 기간 | 1차년도 2026-04 ~ 2026-12 (9개월) |
| 현재 상태 | 3차 시연 완료(2026-09) · **산식 확정: 품목 사고 통계 + AI 탐지 가중 = 단일 점수·4구간 등급** · 결과 화면 근거 추적(원천 파일·행·모델 버전) 완결 · 라벨링·데이터 라운드 진행 중 |

## 스택 결정 요약

| 계층 | 선택 | 이유 (요약) |
|---|---|---|
| 모노레포 | pnpm workspaces + Turborepo | 프론트·백·모바일 스키마 공유가 잦음 |
| 언어 | TypeScript 전역 + Python (AI/이관) | 학교·타 기관 협업 러닝 커브 최소화 |
| DB | PostgreSQL + Prisma 6 | 나중에 pgvector RAG 확장 계획 |
| API | NestJS 11 | RBAC·JWT·Swagger·DI 내장, 감사 대비 데코레이터 강제 |
| 모바일 | Expo SDK 52 + React Native 0.76 | 단독 개발자 부담·EAS OTA (재심사 없이 배포) |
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
├── web/           # SvelteKit 관리자 대시보드
├── mobile/        # Expo SDK 52 + RN 0.76 + vision-camera
└── ai/            # FastAPI + Ultralytics + EasyOCR

packages/
├── shared-types/  # 스키마 공유 (Evidence, Item, Attribute)
└── config/        # eslint / tsconfig / prettier

tools/
├── data-import/   # 안전기준 raw xlsx → RuleSet DSL 변환 · 리콜 이관
├── labeling/      # Label Studio 셋업 / refresh / task enrich
└── training/      # YOLOv11 / MobileNetV3 학습
```

## 데이터 파이프라인 3층

이 프로젝트를 이해하는 핵심 개념 — **세 층이 별개**:

| 층 | 형태 | 용도 |
|---|---|---|
| **리콜 corpus** (`RecallCase` DB) | 케이스 단위 텍스트 메타 (recall_reason 등) | 유사 리콜 매칭 · 룰엔진 fact 자동 분류 |
| **이미지 (raw 저장소)** | 폴더 + meta.txt + 사진 | 학습 후보 & UI 썸네일 |
| **라벨링 태스크** (Label Studio) | bbox 라벨링 대상 | YOLOv11 / MobileNetV3 재학습 입력 |

한 소스가 세 층 모두에 존재하지 않을 수 있음 (예: 텍스트 corpus 는 있지만 이미지가
없는 경우 — 학습에는 못 쓰지만 유사 리콜 매칭엔 기여). 상세는 [docs/architecture.md](./docs/architecture.md#데이터-파이프라인).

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
