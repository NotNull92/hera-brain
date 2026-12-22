# Hera Brain

Explore Markdown notes and directed links in a rotating 3D brain. Find the shortest path between two notes or replay the first observations of surviving links from the last 7 or 30 days. Define regions by folder or tag, rediscover older paths and compare activity across dates. The interface supports Korean, English, Japanese, Simplified Chinese and Russian. Growth recording is off by default. The source repository is private. Release files include the JavaScript that runs on your device.

## Quick start

Use Obsidian 1.15.1 or later. This is a local candidate tested on Windows with 1.15.1. Android and iOS have not been tested on physical devices. Back up plugin settings before updating. Disable Hera Brain, replace only `main.js`, `manifest.json` and `styles.css` in `.obsidian/plugins/hera-brain/`, then enable it in Community plugins. Keep your existing `data.json`.

Run **Open 3D brain graph**. Choose **View settings** for language and rendering quality. **Auto** follows the host language or the browser language in the standalone demo. A manual choice applies to this view and leaves your note titles, paths and custom region names unchanged. **More** opens the other tools in narrow split views. Select a note by search or tap, then use **Open note**. Only **Follow this link** records a successful traversal while growth recording is enabled.

| Action | Control |
| --- | --- |
| Find a note | /, then arrows and Enter |
| Rotate | Drag, or arrow keys with the canvas focused |
| Pan and zoom | Shift-drag, wheel, or move and pinch with two fingers |
| Reset, zoom, toggle rotation | 0, +/−, Space with canvas focus |
| Return to the previous view | Esc |

Replay uses the current names and positions of links that survive today. Removed notes cannot be reconstructed. Statistics reflect observed activity and cannot measure learning, memory or skill.

Hera Brain automatically skips `node_modules`, `Library/PackageCache` and `Library_old/PackageCache` at any depth, ignoring case. Personal notes such as `Library/Books.md` and `Docs/TableOfContents.md` remain visible. On upgrade, the plugin removes cached entries and their links from its growth history without logging new activity. It leaves the files and Obsidian's own index alone.

## 설치와 시작

1. 수동 설치는 `main.js`, `manifest.json`, `styles.css` 세 파일을 보관함의 `.obsidian/plugins/hera-brain/`에 넣습니다. 설정 폴더 이름을 바꿨다면 해당 폴더를 사용하세요. 업데이트 전에는 플러그인을 끄고 이 세 파일만 교체하세요.
2. Obsidian을 다시 열고 설정의 커뮤니티 플러그인에서 Hera Brain을 켭니다. 리본의 뇌 아이콘 또는 명령 팔레트의 **3D 뇌 그래프 열기**를 선택합니다.
3. 드래그로 회전하고 Shift 드래그로 이동합니다. 휠이나 두 손가락으로 확대합니다. **측면**, **정면**, **위쪽**을 골라 보거나 **내부 보기**로 표면을 흐리게 할 수 있습니다.
4. 그래프에 초점을 두고 **/** 로 검색합니다. 방향키와 Enter로 선택하고 Esc로 닫습니다. 노트 카드의 **가운데로**와 **노트 열기**로 이동합니다.

Hera Brain은 보관함 어디에 있든 `node_modules`, `Library/PackageCache`, `Library_old/PackageCache` 아래의 문서를 대소문자 구분 없이 자동으로 제외합니다. `Library/독서.md`나 `문서/TableOfContents.md` 같은 개인 노트는 계속 표시합니다. 업데이트 시 기존 성장 기록에서도 캐시 문서와 관련 연결을 정리하며 이 작업을 새 활동으로 세지 않습니다. 원본 파일과 Obsidian 자체 검색에는 영향을 주지 않습니다.

기본 **구조** 화면을 열면 흰 입자 사이로 가는 청록색 전류가 흐릅니다. 이 전류는 뇌의 표면을 따라 움직이는 배경 효과입니다. 노트나 링크를 만들지 않으며, 활동량을 나타내지 않습니다. 노트를 고르면 직접 연결된 방향 링크가 붉게 표시됩니다. 큰 보관함에서는 배경 연결선을 일부만 그립니다.

그래프 탭이 열려 있으면 **기록 시작**을 누르기 전에도 새 노트와 새 연결에서 빛이 퍼집니다. 편집을 잠시 멈추면 해당 노트가 짧게 빛납니다. 다른 탭을 쓰는 동안에는 그래프 그리기를 쉬고 돌아오면 최근 효과를 보여 줍니다. 기록을 끈 상태에서 이 효과를 위해 사용하는 위치와 경로는 메모리에만 남으며 그래프를 닫으면 사라집니다.

**보기 설정**에서 언어를 자동·한국어·English·日本語·简体中文·Русский로, 화질을 자동·정밀·절약으로 바꿀 수 있습니다. 자동 화질은 조작 중 부하에 따라 조절됩니다. 선택과 검색, 경로 계산은 전체 구조를 사용합니다. 화면이 좁으면 **더보기**에서 타임랩스·영역·통계·경로 찾기를 엽니다. 그래프에 초점을 두면 방향키로 회전하고 +/−로 확대·축소하며 0으로 초기화합니다. Space는 자동 회전을 전환합니다.

**전류 애니메이션**을 끄면 해당 탭의 장식 전류가 멈춥니다. 시스템 모션 감소를 켜면 자동 시점 이동과 장식 펄스를 중지하고 타임랩스는 날짜별 정지 화면으로 바뀝니다. 그리기에 실패해도 검색과 노트 열기는 사용할 수 있습니다.

## 지식이 자라는 모습 보기

**성장 → 기록 시작**을 누르면 현재 노트와 링크가 기준이 됩니다. 처음에는 변화가 0건입니다. 색인이 끝나지 않았다면 기다리세요. 이미 색인이 끝났는데 안내가 남아 있다면 **현재 상태로 기준 확정**을 누릅니다. 기존 노트는 순위가 달라져도 제자리에 남습니다.

- 노트에 새 위키링크를 쓰면 Obsidian이 해석한 뒤 방향 링크 하나가 추가됩니다. 같은 방향의 반복 링크는 한 개로 셉니다. 반대 방향은 따로 셉니다.
- **지난 방문 이후**의 대표 항목이나 노트 카드의 방향 링크를 누르면 양 끝점과 **왜 빛났나요?**가 표시됩니다. **출발 노트 열기**는 원본을 확인합니다. **이 연결 따라가기**로 대상이 실제로 열렸을 때만 선과 양 끝 노트에 사용일이 쌓입니다. 일반 열기, 검색, 호버, 자동 저장은 사용일을 늘리지 않습니다.
- 같은 날 여러 번 따라가도 하루입니다. 한 노트가 여러 경로에 걸쳐도 하루에 한 번만 셉니다. 시작할 때 정한 시간대가 유지됩니다. 5일까지 선과 점이 커집니다. 이전 사용에서 30일 이상 지나 다시 따라가면 **다시 찾음**으로 표시합니다.
- 성장 보기에서는 출발점에 모인 빛이 실제 연결을 따라 도착점으로 이동합니다. 그날 처음 따라간 길에도 빛이 흐릅니다. 30일 이상 쉬었던 길을 다시 쓰면 뇌의 주름을 따라 전류가 갈라졌다 사라집니다. 주변 노트의 사용일은 늘지 않습니다.
- 새 연결, 경로 사용, 현재 편집기에서 감지한 변경에는 금빛 잔광이 남습니다. 편집은 해당 노트만 밝힙니다. 7일마다 잔광이 절반으로 줄어도 노트와 누적 사용일은 그대로입니다. 위치와 빛은 기억력이나 이해도를 평가하지 않습니다.
- 서로 다른 최상위 폴더를 잇는 새 링크를 따로 셉니다. 동기화도 변화를 만들 수 있습니다. 대량 변경은 한 건으로 묶고, 기록을 쉬던 동안의 차이는 **기록 밖 변경**으로 표시합니다. **확인** 또는 요약 닫기를 눌러야 읽음으로 바뀝니다.

## 성장 타임랩스

**타임랩스**에서 최근 7일 또는 30일을 선택합니다. 기록 시간대의 오늘을 포함하며, 재생을 연 시점의 날짜를 고정합니다. 재생은 시작 전에서 대기합니다. **재생**을 누르면 하루에 1초씩 진행합니다. 속도를 0.5배나 2배로 바꾸거나 일시정지할 수 있습니다. 슬라이더의 맨 왼쪽은 시작 전이고 나머지 눈금은 해당 날짜의 끝입니다. 방향키와 이전·다음 날짜 버튼으로도 이동할 수 있습니다.

목록의 한 줄을 선택하면 그날의 실제 출발과 도착이 강조됩니다. **현재 경로 찾기**로 두 노트를 넘기거나 Esc로 원래 시점에 돌아옵니다. 다른 탭으로 이동하면 재생이 멈춥니다. 새 연결은 **다시 불러오기**로 반영합니다. 삭제와 폴더 제외는 곧바로 반영됩니다. 시스템 모션 감소를 사용하면 재생 선이 중간 동작 없이 나타납니다.

**현재 남은 연결의 최초 관측일**을 보여 줍니다. 작성 시각과 다를 수 있습니다. 모든 이름과 위치는 현재 기준이며 과거 배치나 삭제한 연결은 복원하지 않습니다. 기준 링크와 날짜가 없거나 유효하지 않은 링크는 배경으로만 남습니다. 순번이 불확실한 날은 함께 표시합니다. 일괄 변경과 기록 공백은 ‘일부 기록 없음’으로 표시합니다. 표시된 내역의 시작일은 확인할 수 있는 근거의 범위입니다. v0.2.0은 최초 기록 시작일을 따로 저장하지 않았습니다.

기록을 켜지 않으면 타임랩스에서 기록 설정을 열 수 있습니다. 기록을 일시정지한 동안은 보존된 근거만 재생합니다. 기록이 손상되면 재생과 쓰기가 멈추며 현재 구조의 경로 찾기는 계속 사용할 수 있습니다.

## 두 노트의 현재 경로 찾기

**구조**와 **성장** 어디서든 **경로 찾기**를 누릅니다. 이미 선택한 노트가 있으면 출발에 들어갑니다. 제목이나 폴더 경로를 입력하고 결과에서 노트를 선택합니다. 화살표 버튼은 출발과 도착을 바꿉니다.

현재 해석된 전체 Markdown 링크에서 단계가 가장 적은 경로 하나를 찾습니다. 길이가 같으면 고정 식별자 순서를 따릅니다. **역방향도 허용**을 켜면 거슬러 간 구간의 실제 방향을 주황색 화살표와 텍스트로 표시합니다. 목록에서 제목을 누르면 위치가 강조됩니다. 파일을 열려면 **노트 열기**를 누르세요. 이 조작과 재생·탐색은 사용일과 읽음 상태를 바꾸지 않습니다. 탐색에는 성장 기록이 필요하지 않습니다.

## 기록 관리와 삭제

기록을 시작한 뒤에는 그래프 탭을 닫거나 구조 보기로 바꿔도 관측합니다. **기록 관리**에서 일시정지하거나 다시 시작할 수 있습니다. 폴더를 제외하면 하위 폴더도 함께 제외되고 관련 기록과 인접 경로가 삭제됩니다. 제외를 해제하면 새 기준으로 시작합니다. 링크를 제거하면 그 방향의 통계가 사라지며 노트 자체의 누적 사용일은 유지됩니다.

**기록 관리 → 기록 삭제 후 끄기 → 기록 삭제**를 누르면 이 보관함의 기록, 위치, 제외 규칙이 지워지고 꺼진 설정만 남습니다. 원본 노트는 유지됩니다. 동기화 도구의 백업과 버전 기록은 별도로 관리하세요.

기록은 보관함의 플러그인 폴더 안 `data.json` 한 파일에 저장됩니다. 노트 경로, 식별자, 좌표, 링크 관계, 편집 감지일, 경로 사용일과 일수, 설정을 포함합니다. 상세 변경 내역은 최근 90일까지만 남습니다. 파일은 동기화될 수 있으므로 **한 기기에서만 기록하세요**. 충돌, 저장 실패, 지원하지 않는 데이터가 감지되면 기록이 멈춥니다. 플러그인을 끄고 파일을 백업한 뒤 저장 공간과 동기화를 확인하고, 올바른 파일 한 벌로 복구한 뒤 다시 켜세요. 여러 기기의 기록을 자동으로 합치지 않습니다.

## Privacy and distribution

The plugin reads local Markdown file names, tags and resolved link metadata. While a graph is open, a local editor change can trigger a brief visual effect even when growth recording is off. This does not create a history file. The plugin never rewrites notes, frontmatter, or links. It does not save note contents, typed text or a general browsing history. It requires no network, accounts, payments, ads, analytics or access to files outside the vault. There is no automatic installation or self-update.

Growth is optional. Its vault-local `data.json` contains paths, stable positions, directed relationships, activity dates, distinct-day counts and up to 90 days of changes. Vault sync may copy this file. Use a single recording device. Pause, exclude folders, or delete the history and disable recording in **Recording**. Region rules can be saved separately and may sync even without growth recording. Optional daily history stores successful directed UID pairs once per calendar day for up to 90 days. Daily history requires separate consent and can be deleted independently. Missing days are unknown. Both comparison periods use current regions and the recording time zone.

Users receive readable JavaScript, CSS and a manifest. The JavaScript includes a small, offline WebAssembly module compiled from C++ for drawing the brain surface. It receives procedural points and camera parameters only. If WebAssembly is unavailable, JavaScript renders the same pixels. Licensed by NotNull92 for free personal, non-commercial use only; commercial use, modification, and derivative works are prohibited (see `LICENSE`).

## 렌더러 빌드

일반 빌드는 Node.js 20 이상에서 `npm run build`로 실행합니다. C++ 컴파일러를 별도로 설치할 필요가 없습니다. `src/splat.cpp`를 수정했다면 wasm32를 지원하는 Clang++과 wasm-ld를 PATH에 두고 `npm run wasm`으로 `src/splat.json`을 갱신합니다. CXX 환경 변수로 컴파일러 경로를 지정할 수도 있습니다. `npm run wasm:check`는 다시 컴파일한 바이트를 비교합니다. 기준 도구는 Android NDK의 Clang 및 LLD 18.0.3입니다. 다른 버전은 같은 코드에서도 바이트가 달라질 수 있습니다.

## 개발본 확인하기

`npm run verify`로 빌드, 독립 HTML 생성과 자동 검사를 실행합니다. 별도 Playwright와 Chromium이 설치된 개발 환경에서 `npm run test:ui`, `npm run test:metrics`, `npm run test:scale`, `npm run test:acceptance`로 화면과 대형 그래프를 검사합니다. `npm run stage`는 세 설치 파일을 분리하고 비공개 심사본을 재빌드합니다. `python scripts/package.py`로 샘플 ZIP을 만듭니다.

`dist/hera-brain.html`에서 **성장 → 기록 시작 → 12월 예제 → 타임랩스**를 선택하세요. 끝까지 이동하면 7일에 5개, 30일에 7개가 표시됩니다. **현재 경로 찾기**에서 과수원과 오브젝트 풀을 고르면 수확 연출을 거치는 2단계 경로가 나타납니다. 출발과 도착을 바꾸고 역방향 허용을 비교해 보세요. 예제는 메모리에서만 실행됩니다.

## 영역과 재발견

**영역 → 영역 관리**에서 이름과 색, 폴더 또는 태그 규칙을 추가합니다. 폴더에서 시작할 수도 있습니다. 하위 태그까지 포함하려면 `tech/*`처럼 입력합니다. 직접 지정, 깊은 폴더, 정확한 태그, 하위 태그, 목록 순서로 결정됩니다. 미리보기 후 설정을 저장해도 노트 위치는 그대로입니다. **위치 재배치**는 기록 중에 별도로 적용합니다. 그래프나 설정이 바뀌기 전까지 마지막 이동 한 번을 같은 세션에서 되돌릴 수 있습니다.

영역과 재발견은 기본 꺼짐입니다. 규칙은 기록 없이도 저장할 수 있습니다. 영구 식별자가 없는 직접 지정은 세션에서만 유지됩니다. 규칙과 직접 지정은 설정 동기화에 포함될 수 있습니다. 영역 설정 초기화로 규칙과 지정을 지울 수 있습니다. 성장 기록을 삭제하면 직접 지정과 재발견 동의가 지워지며 일반 규칙은 남습니다.

재발견을 켠 뒤 성장에서 노트를 선택하고 **다시 찾아보기**를 누르세요. 두 단계 이내의 순방향 경로에서 마지막 경로 사용과 신호가 모두 30일 이상 지난 노트를 보여줍니다. 결과 열람은 활동으로 세지 않습니다. 기록을 일시정지하면 추천도 멈춥니다.

## 통계와 날짜 비교

**통계**의 7·30·90일은 오늘을 포함합니다. 7·30일은 오늘을 뺀 두 구간도 비교할 수 있습니다. 숫자를 눌러 근거를 확인합니다. 영역은 두 기간 모두 현재 규칙으로 계산합니다. **날짜 비교**에서는 현재 남은 연결의 최초 관측일에 따라 기준일까지 확인한 항목, 이후 확인한 항목, 시점 불명을 구분합니다. 기록하지 못한 과거 활동은 추정하지 않습니다.

**일별 기록 켜기**를 별도로 선택하면 설정의 `statsV1`에 날짜와 성공한 방향별 UID 쌍을 하루 한 번씩 최대 90일간 저장합니다. 동기화하면 다른 기기에 복사될 수 있습니다. 시작·중단·재개 날짜는 부분 기록입니다. 앱을 열지 않은 날짜는 알 수 없습니다. 관측 근거가 부족하면 변화율을 표시하지 않습니다. 현재도 남은 항목만 집계하므로 링크 삭제와 제외로 이전 기간 수치도 바뀝니다.

**일별 기록 삭제 후 끄기**는 일별 행만 삭제합니다. 기본 성장 기록을 삭제하면 일별 기록도 삭제됩니다. 구버전으로 임의로 되돌리면 새 설정이 사라질 수 있습니다.

## Reporting issues and licensing

For this local candidate, send the maintainer the plugin and Obsidian versions, operating system, window size, language, quality setting, steps, expected and observed results using synthetic notes. Omit your private vault paths, screenshots of real notes and `data.json`.

**Author**: NotNull92  
**Support**: [GitHub Issues](https://github.com/NotNull92/hera-brain/issues)  
**License**: Free for personal, non-commercial use only. Commercial use, modification, and derivative works are prohibited without prior written permission from NotNull92. See `LICENSE` for full terms.
