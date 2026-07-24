# tools/labeling — Label Studio 파이프라인 설계

실 스크립트·라벨 config·비밀 정보는 이 저장소에 포함되지 않음. 설계·규약 문서만.

## 스크립트 유형

| 파일 | 역할 |
|---|---|
| `docker-compose.yml` | Label Studio Community 컨테이너 (self-host) |
| `setup-project.py` | 프로젝트·storage upsert (다중 path 지원, 멱등) |
| `enrich-tasks.py` | meta.txt → task.data 주입 (라벨 화면에 리콜 사유 표시) |
| `refresh-data.sh` | 1-step: rsync + LS sync + enrich (전체 소스 순회) |
| `assign-categories.py` | R4-C 카테고리 프로젝트용 담당자 자동 배정 |
| `templates/object-detection.xml` | 9 클래스 bbox 라벨 config |
| `kotiti-35class-*.{md,xml,json}` | 35 슬러그 카테고리 프로젝트 (별도 프로젝트 id=4) |

## 단일 프로젝트 + 다중 storage 설계

한 프로젝트(`kc-safety-objects`, id=1) 에 소스별 storage 4개 붙임 (safetykorea·isafe·
eu-safety-gate·cpsc). 학생이 한 화면에서 왔다갔다 없이 모두 라벨링.

### DEFAULT_STORAGES 상수

소스별 특수 로직은 코드가 아니라 데이터 상수에.

```python
DEFAULT_STORAGES: dict[str, str] = {
    "/data-source/raw/safetykorea":    "safetykorea raw",
    "/data-source/raw/isafe":          "isafe raw",
    "/data-source/raw/eu-safety-gate": "eu-safety-gate raw",
    "/data-source/raw/cpsc":           "cpsc raw",
}
```

다음 소스가 붙을 때 이 dict 한 줄만 추가.

## task enrich

Storage sync 는 image URL 만 넣음. 라벨링 화면에 "왜 이 사진이 리콜됐는지" 를 보이려면
meta.txt 파싱 필요.

```python
IMG_SOURCE_RE = re.compile(r"raw/(safetykorea|isafe|eu-safety-gate|cpsc)/([^/]+)/")

for task in all_tasks:
    m = IMG_SOURCE_RE.search(task['data']['image'])
    source, recall_id = m.group(1), m.group(2)
    meta = parse_meta(DATA_ROOT / source / recall_id / "meta.txt")
    task.data.update({
        "source_name": source,          # ⚠ 'source' 는 LS 예약어
        "recall_id": recall_id,
        "product_name": meta['product_name'],
        "recall_reason": meta['recall_reason'],
        ...
    })
```

**주의 — LS 예약어**: `source` 필드명은 Label Studio 코어와 충돌 (Image 컴포넌트
storage backend 등). 라벨 화면에 task 전체 JSON 이 dump 되는 이슈 발생. `source_name`
으로 우회.

## Label config

9 클래스 bbox 라벨. 라벨 화면 상단에 리콜 사유·제품·소스·recall_id 표시. 상세는 실
저장소 `templates/object-detection.xml` 참조.

```xml
<View>
  <View style="background:#fef3c7;">
    <Header value="📋 리콜 사유: $recall_reason"/>
    <Header value="제품: $product_name · 분류: $category"/>
    <Header value="소스: $source_name · ID: $recall_id"/>
  </View>
  <RectangleLabels name="label" toName="image" showInline="true">
    <Label value="small_part"     hotkey="1" .../>
    <Label value="magnet"         hotkey="2" .../>
    <Label value="button_battery" hotkey="3" .../>
    <Label value="sharp_edge"     hotkey="4" .../>
    <Label value="long_cord"      hotkey="5" .../>
    <Label value="opening_gap"    hotkey="6" .../>
    <Label value="kc_mark"        hotkey="7" .../>
    <Label value="age_label"      hotkey="8" .../>
    <Label value="safety_text"    hotkey="9" .../>
  </RectangleLabels>
  <Image name="image" value="$image"/>
</View>
```

## 실무 유의사항

### 1. LS 1.23+ legacy API 토큰 활성화

LS 1.23 부터 legacy API 토큰이 기본 비활성. 최초 1회:

```bash
docker exec <container> bash -c "cd /label-studio && python label_studio/manage.py shell -c \"
from organizations.models import Organization
from jwt_auth.models import JWTSettings
o = Organization.objects.first()
s, _ = JWTSettings.objects.get_or_create(organization=o)
s.legacy_api_tokens_enabled = True; s.save()\""
```

### 2. storage 의 recursive_scan 은 REST 로 못 켠다

`POST /api/storages/localfiles` 로 storage 생성 시 `recursive_scan` 필드가 REST 로
안 먹음. Django shell 로 직접 update 필요.

```bash
docker exec <container> bash -c "cd /label-studio && python label_studio/manage.py shell -c \"
from io_storages.localfiles.models import LocalFilesImportStorage
LocalFilesImportStorage.objects.filter(id__in=[2,3,4]).update(recursive_scan=True)\""
```

storage 생성 후 이 한 줄이 자동으로 나와야 함을 스크립트 docstring 에 못박음.

### 3. _low_res/ 는 rsync 단계에서 제외

`refresh-data.sh` 의 rsync `--exclude='_low_res/'` — 저해상도 이미지는 서버에도 안
올라가고 Label Studio 태스크에도 안 뜸.

### 4. Windows Git Bash 에서 MSYS 경로 mangling

```bash
# ❌ MSYS 가 /data-source/... 를 Unix 경로로 오해해 mangle
python setup-project.py --path /data-source/raw/cpsc

# ✅
MSYS_NO_PATHCONV=1 python setup-project.py --path /data-source/raw/cpsc
```

## 관련 문서

- [../../docs/architecture.md#8-라벨링-파이프라인-label-studio](../../docs/architecture.md#8-라벨링-파이프라인-label-studio)
- [../../blog-post.md#9-label-studio-파이프라인의-진화--1-소스에서-4-소스로](../../blog-post.md)
- [../../blog-post.md#12-삽질-로그--프로토콜과-상관없이-시간을-잡아먹은-것들](../../blog-post.md)
