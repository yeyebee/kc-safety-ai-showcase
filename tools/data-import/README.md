# tools/data-import — 이관 스크립트 설계

실 스크립트는 이 저장소에 포함되지 않음. 설계·규약 문서만.

## 스크립트 유형

| 스크립트 | 역할 |
|---|---|
| `extract-kotiti-rules.py` | 안전기준 raw xlsx → RuleSet DSL JSON |
| `extract-kotiti-categories.py` | 종합 분류체계 xlsx → ProductCategory 시드 (`gpc-*` slug) |
| `extract-kotiti-recalls.py` | 리콜 raw xlsx → RecallCase 시드 (텍스트만) |
| `ingest-recall-data.py` | 학생 수집 폴더 → data/raw/safetykorea/ (초기 라운드) |
| `ingest-2026-07-batch.py` | 대학원생 3파일 → data/raw/{isafe,eu-safety-gate}/ (R5-F) |
| `ingest-2026-07-cpsc.py` | 대학원생 CPSC 7z → data/raw/cpsc/ 신설 (R5-G) |
| `analyze-nite-severity.py` | 일본 NITE 사고사례 분포 → EU RAG matrix 보정 권장안 |

## 이관 스크립트의 공통 설계

### 1. source_url 도메인 분기

폴더명·카테고리는 신뢰하지 않음. `meta.txt` 안의 `source_url` 도메인만 신뢰.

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

이 덕분에 폴더명이 실제 소스와 다른 케이스도 (예: "CISS" 폴더가 실제로는 isafe)
자동으로 올바른 곳으로 이관.

### 2. recall_id 정규화

정규화 규칙을 코드 상수로 못박음. 규칙이 스크립트마다 다르면 소스 간 중복 검사가
뚫린다.

- EU: `A11/1222/17` · `A11.1222.17` · `A11 1222 17` → `A11-1222-17`
- CPSC: `14-236` 그대로
- isafe/그 외: 원본 그대로

### 3. 중복 검사 3단계

```
① 기존 저장소 (data/raw/<target>/<recall_id>/) 에 이미 있음
   → status='skip_exists_in_repo'
② 이번 이관 안에서 다른 소스가 먼저 잡음
   → status='skip_dup_of_<other_source>'
③ 이미지 파일이 하나도 없음
   → status='skip_no_images'
```

### 4. low-res 격리

짧은 변 500px 미만은 `<recall_id>/_low_res/` 로. 학습에서 자동 제외, 텍스트 매칭엔
기여.

```python
if short_side < 500:
    shutil.copy2(img, dst / "_low_res" / photo_name)
else:
    shutil.copy2(img, dst / photo_name)
```

### 5. audit CSV

`data/raw/` 는 `.gitignore` 대상이라 이관 흔적을 재현하려면 CSV 로 남겨야 함. 매
배치마다:

```csv
source,orig_folder,target,folder_id,status,images,low_res
A_07-14,EU Safety Gate/유모차/OR 00027 26,eu-safety-gate,OR-00027-26,copied,1,0
A_07-14,CISS/유모차/443,isafe,443,skip_exists_in_repo,0,0
...
```

이 CSV 하나로 이관 후에도 무엇이 왜 스킵됐는지 재구성 가능.

### 6. dry-run 우선

기본 모드는 dry-run. `--apply` 명시해야 실 복사.

```bash
python tools/data-import/ingest-2026-07-batch.py           # dry-run
python tools/data-import/ingest-2026-07-batch.py --apply   # 실 복사
```

파괴적 작업은 항상 dry-run 결과 검토 후 진행.

## 파일 인코딩 유의

- 7z 파일이 CP949 (한글 Windows) 로 저장된 경우 py7zr 는 UTF-8 로 해석해 파일명 깨짐
  → `bsdtar` (MSYS2 기본) 로 우회
- Windows 콘솔 cp949 → `PYTHONIOENCODING=utf-8` env 로 유니코드 유지

## 관련 문서

- [../../docs/architecture.md#5-데이터-파이프라인](../../docs/architecture.md#5-데이터-파이프라인)
- [../../docs/datasets.md](../../docs/datasets.md)
- [../../blog-post.md#10-데이터-이관-스크립트의-실전](../../blog-post.md)
