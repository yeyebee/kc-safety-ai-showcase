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

| 소스 | 폴더 | 정상 이미지 | low-res 격리 |
|---|---|---|---|
| safetykorea | 36 | 40 | 40 |
| isafe | 201 | 181 | 0 |
| **eu-safety-gate (수집 종료)** | **510** | 193 | 312 |
| **cpsc** | **575** | 유효 145 | 대량 |
| oecd | 287 | 유효 218 | 다수 |
| nite | 9 | 유효 1 | 8 |
| **합계** | **1,618** | **~800** | **~1,800+** |

low-res 격리가 많은 이유: EU/CPSC/OECD 원본 이미지가 대부분 웹 리사이즈판
(짧은 변 500px 미만). NITE 는 사고 사례 성격이라 사진 자체가 저해상.

### RecallCase DB (텍스트 매칭 corpus)

| 도메인 | 카운트 | 성격 |
|---|---|---|
| ec.europa.eu | 1,430 | 학생 수집 510 (종료) + 시험연구원 xlsx 시드 920 |
| (url없음) | 460 | 시험연구원 xlsx 원본에 url 필드 없는 케이스 |
| **globalrecalls.oecd.org** (신설) | **287** | 학생 5차 수집 (협약 문서 명시 소스) |
| samrdprc.org.cn (중국) | 270 | 시험연구원 xlsx 시드 |
| isafe.go.kr | 201 | 시험연구원 2차 데이터셋 114 + 학생 87 |
| gov.uk (영국) | 168 | 시험연구원 xlsx 시드 |
| dpac.org.cn (중국) | 137 | 시험연구원 xlsx 시드 |
| recalls-rappels.canada.ca | 86 | 시험연구원 xlsx 시드 |
| **cpsc.gov** | **575** | 학생 수집 (magnet·battery 특화 배치 포함, 이미지 있음) + 시험연구원 xlsx 시드 별개 |
| 그 외 국제 (AU/FR/DE/NZ/UK/JP) | 331 | 시험연구원 xlsx 시드 |
| safetykorea.kr | 35 | 학생 수집 |
| safe-lite.nite.go.jp | 9 | 학생 수집 (SEVERITY_MATRIX 보정 근거) |
| **합계** | **3,924** | |

**중요 — 3층 구분**: RecallCase 3,924 건은 텍스트 매칭 corpus. 이미지가 있는 것은
1,618 폴더에 국한. **텍스트 매칭에는 기여하지만 이미지 학습에는 못 쓰는 케이스** 다수
(예: cpsc.gov 시드 텍스트 83건은 학생 이미지 296건과 별개).

## 부족 클래스 진전 (라운드별)

R4-C 학생 수집분은 `sharp_edge` 78% 편중이었음. 이후 라운드로 부족 클래스 채움:

| 위해 클래스 | R4-C | R5-F | R5-G | R5-I | R5-J | **R5-K** | 상태 |
|---|---|---|---|---|---|---|---|
| `long_cord` (끈·drawstring) | 0 | 31 | 47 | 16 | 5 | 124 | ✅ 223건 |
| `opening_gap` (끼임·fall) | 0 | 26 | 162 | 159 | 14 | 169 | ⭐⭐ 530건 |
| `small_part` (삼킴) | 12 | 65 | 8 | 34 | 28 | 306 | ✅ 453건 |
| `sharp_edge` | 46 | 8 | 14 | 3 | — | 28 | 꾸준 |
| `toxic` | — | — | 4 | 6 | — | 12 | 확대 |
| **`magnet`** | 0 | 0 | 0 | 0 | 0 | **48** | ⭐⭐ **최초 확보** |
| **`button_battery`** | 1 | 0 | 0 | 0 | 0 | **4** | ✅ 5건 |

**관찰**: 협약 문서 명시 4대 위해요소 (소형부품·자석·버튼형 배터리·날카로운 모서리)
중 5개 라운드 연속 확보 못 했던 magnet·button_battery 를 R5-K 에서 학생 특화 요청으로
처음 대량 확보. **4대 위해요소 커버 완성**.
이유는 이번 학생 수집이 유모차·유아용 가구·카시트 중심(11 카테고리)이고, 자석·코인셀
리콜은 **완구(toy) 카테고리**에 몰려있는데 이번 배치엔 없음.

`magnet`·`button_battery` 는 다음 라운드 초점 — OECD/CPSC 의 **toy 카테고리 특정
필터** 로 접근 필요.

## 라이선스·저작권 유의

- 학습·연구 목적 사용은 대체로 허용 (한국 저작권법 §35-5 공공저작물 자유이용)
- 상업적 재배포는 각 사이트 이용약관 개별 확인 필요
- 사진 EXIF 는 이관 전 `exiftool -all=` 로 메타 제거 권장
- 협업기관에서 받은 raw 데이터는 별도 협약 조건 준수

## 관련 문서

- [architecture.md](./architecture.md) — 시스템 아키텍처
- [../blog-post.md](../blog-post.md) — 블로그 §4 (데이터 3축), §11 (부족 클래스 채우기)
- [../tools/data-import/README.md](../tools/data-import/README.md) — 이관 스크립트 설계
