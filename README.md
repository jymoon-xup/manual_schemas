# manual_schemas

촬영 세션의 `manual.yaml` 을 쓸 때 VS Code 가 자동완성·오류 표시를 해 주도록 하는 JSON Schema 입니다.

- `manual.schema.json` — `manual.yaml` 의 규칙 (허용 필드·허용값)

이 파일은 손으로 고치지 않습니다. 규칙의 원본은 데이터 처리 코드(`data_scripts` 의 `src/raw/entity.py`)에 있고, 거기서 생성해 이 저장소에 올립니다.

---

## 1. 설치

PC마다 한 번만 하면 됩니다.

1. [VS Code](https://code.visualstudio.com/) 설치
2. 확장 **YAML** (Red Hat, `redhat.vscode-yaml`) 설치
   - VS Code 확장 탭에서 `redhat.vscode-yaml` 검색 → Install
   - 또는 터미널에서 `code --install-extension redhat.vscode-yaml`

다른 설정은 필요 없습니다.

## 2. 스키마 연결

`manual.yaml` 의 **첫 줄**에 아래 주석을 넣습니다.

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/jymoon-xup/manual_schemas/main/manual.schema.json
```

이 줄이 있으면 VS Code 가 스키마를 받아와서

- 필드 이름·허용값 자동완성 (`Ctrl+Space`)
- 필드에 마우스를 올리면 설명 표시
- 틀린 값·모르는 필드에 빨간 줄

을 보여 줍니다. 인터넷 연결이 필요합니다 (한 번 받으면 VS Code 가 캐시합니다).

## 3. manual.yaml 작성법

세션 폴더(촬영 묶음 하나) 안에 `manual.yaml` 하나를 둡니다. 모든 필드는 생략할 수 있고, 생략하면 기본값을 씁니다.

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/jymoon-xup/manual_schemas/main/manual.schema.json

weather: sunny
time_of_day: pm
light_condition: [direct, shadow]
purpose: training_pool
notes: "오후 4시 이후 그림자가 길어짐"
hole: null
```

### 필드

| 필드 | 허용값 | 기본값 | 설명 |
|---|---|---|---|
| `weather` | `sunny` `clear` `cloudy` `overcast` `rainy` `foggy` `snowy` | 없음 | 촬영 당시 날씨. `sunny` 는 맑은 낮(햇빛 있음), `clear` 는 맑은 밤(햇빛 없음) |
| `time_of_day` | `am` `pm` | 없음 | 오전/오후. 같은 날 세션을 나눌 때만 의미가 있음 |
| `light_condition` | 아래 표 참고, **리스트** | 없음 | 조명 조건. 여러 개 가능 (`[direct, shadow]`) |
| `purpose` | `training_pool` `golden_set` `excluded` | `training_pool` | 학습용 / 평가 전용 / 사용 안 함 (제외 사유는 `notes` 에) |
| `notes` | 자유 문자열 | 없음 | 특이사항 메모 |
| `hole` | 문자열 (숫자로 써도 됨) | 없음 | 홀 번호. 일반 학습용이면 `null` |
| `captured_at` | `'HH:MM'` 또는 `'HH:MM:SS'` | 없음 | 촬영 시각. 파일명에 시각이 없을 때만 (아래 참고). **따옴표 필수** |
| `camera_settings` | 블록 (아래) | 없음 | 카메라 노출/게인. 모르면 블록 전체를 생략 |
| `frame_extraction` | 블록 (아래) | 없음 | video → frame 추출 정보. 보통 쓰지 않음 |

#### `light_condition` 값

| 값 | 뜻 |
|---|---|
| `normal` | 특별한 조건 없음 |
| `direct` / `shadow` | 맑은 날 직사광 / 그림자 영역 (관찰) |
| `headlight` / `course_lighting` | 야간 로봇 헤드라이트 / 골프장 조명 |
| `backlit_target` / `shadow_target` / `direct_target` | 그 조건을 **노리고** 촬영 (의도) |

#### `captured_at` (촬영 시각)

**파일명에 시각이 있으면 쓰지 않습니다.** `camera_front_20261112_030934.mkv` 처럼 파일명에 날짜·시각이 들어 있으면
모든 파일 시각의 중간값을 한국 시간으로 바꿔 자동으로 넣습니다. `captured_at` 을 쓰면 자동 계산보다 **우선**하므로,
잘못 쓰면 틀린 시각이 기록됩니다.

직접 쓰는 경우 (파일명에 시각이 없을 때, 예: `IMG_0001.jpg`):

```yaml
captured_at: '14:30'        # 따옴표 필수
```

- **한국 시간**, **24시간제** (`'2:30'` ❌ → `'14:30'` ✅, 시·분은 두 자리)
- 촬영이 13:50~15:10 이었다면 **중간 시각** `'14:30'` (자동 계산과 같은 기준)
- 초는 생략 가능 (`'14:30'` → `14:30:00` 으로 저장)
- 카메라 시계가 틀려 파일명 시각을 믿을 수 없을 때도 직접 쓰고, 이유를 `notes` 에 남깁니다

#### `camera_settings` 블록

```yaml
camera_settings:
  exposure_mode: auto
  gain: auto
```

#### `frame_extraction` 블록

```yaml
frame_extraction:
  method: fixed_interval     # fixed_interval | scene_detect | manual
  interval_frames: 5         # fixed_interval 일 때 N프레임마다 1장 (1 이상)
```

### 자주 틀리는 것

| 틀린 예 | 바른 예 | 이유 |
|---|---|---|
| `captured_at: 17:22` | `captured_at: '17:22'` | 따옴표가 없으면 YAML 이 `17:22` 를 숫자 1042 로 읽음 |
| `weather: Sunny` | `weather: sunny` | 허용값은 모두 소문자 |
| `light_condition: direct, shadow` | `light_condition: [direct, shadow]` | 여러 개는 리스트로 (`[ ]`) |
| `lighting_intent: ...` | `light_condition: [...]` | 옛 필드 이름. 지금은 쓰지 않음 |
| `camera_settings: { gian: auto }` | `camera_settings: { gain: auto }` | 블록 안의 모르는 필드는 오류 |

값이 틀린 `manual.yaml` 은 업로드 단계에서 거부됩니다. 최상위의 모르는 필드(예: 옛 필드 이름)는 경고만 나오고 올라가지만, 빨간 줄은 없애 두는 것이 좋습니다.

---

## 스키마 갱신 (관리자용)

`data_scripts` 의 `src/raw/entity.py` (`Manual` 모델)를 바꾼 뒤:

```bash
cd data_scripts
python main.py schema --out ../manual_schemas/manual.schema.json
cd ../manual_schemas
git add manual.schema.json && git commit -m "Update manual.yaml schema" && git push
```

- 스키마 주소(URL)는 바뀌지 않으므로 기존 `manual.yaml` 은 고칠 필요 없습니다.
- GitHub raw 캐시 때문에 push 후 몇 분간은 이전 규칙이 보일 수 있습니다.
- 이 README 의 필드 표도 함께 고쳐 주세요.
