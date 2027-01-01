# 4. 창, 파일 읽기, 빌드 상세 설계

`DESIGN.md` 4장과 13장을 그대로 재현하기 위한 문서입니다. Go 파일 네 개와 빌드 설정입니다.

## 4.0 만드는 순서

| 순서 | 만들 것 | 끝났는지 확인 |
|---|---|---|
| 1 | `decode.go` | CP949로 쓴 `const a = '한글'`이 그대로 읽힘 |
| 2 | `app.go`의 `wanted`, `scan` | 아래 "읽는 파일" 표의 예가 모두 맞음 |
| 3 | `history.go` | 저장, 열기, 삭제, 30개 제한, 잘못된 id 거부 |
| 4 | `app.go`의 바인딩과 미들웨어, `main.go` | 창이 뜨고 폴더를 열면 구조 파악이 나옴 |
| 5 | `winres/`, exe 빌드 | 속성에 버전과 아이콘이 나오고, 명령줄로 폴더를 넘기면 바로 분석 |

## 4.1 `go.mod`

모듈 이름 `sagaviewer`, Go 1.27. 직접 쓰는 것은 `github.com/wailsapp/wails/v2` 2.17, `golang.org/x/sys`(레지스트리, 메시지 상자), `golang.org/x/text`(CP949, UTF-16).

## 4.2 `main.go`

```
//go:embed frontend  →  fs.Sub(assets, "frontend")
데이터 폴더 = os.UserCacheDir()/SagaViewer   (못 구하면 임시 폴더)
설정 = 데이터 폴더/settings.json,  지난 분석 = 데이터 폴더/history
원격 = user32 GetSystemMetrics(0x1000) != 0
WebView2 폴더 = 원격이면 WebView2-remote, 아니면 WebView2
```

| Wails 설정 | 값 |
|---|---|
| Title / Width / Height | `SagaViewer` / 1440 / 900 |
| MinWidth / MinHeight | 900 / 560 |
| StartHidden | 참. 화면이 `Ready()`를 부르거나 5초가 지나면 한 번만 보여 줌 |
| BackgroundColour | 밝게 255,255,255 / 어둡게 24,26,31. 설정의 `theme`가 `dark`면 어둡게, `light`면 밝게, 없으면 레지스트리 `AppsUseLightTheme`가 0일 때 어둡게 |
| AssetServer | `Assets`와 `Middleware` |
| EnableDefaultContextMenu | 참 |
| DragAndDrop.EnableFileDrop | 참 |
| Windows | `WebviewUserDataPath`, `WebviewGpuIsDisabled: 원격`, `Theme: SystemDefault`, 한국어 `Messages` |

WebView2가 없을 때의 문구는 `이 프로그램은 Microsoft Edge WebView2 런타임이 필요합니다. 관리자에게 설치를 요청하세요.` 시작에 실패하면 메시지 상자로 `실행하지 못했습니다.`와 이유를 보여 주고 끝냅니다.

## 4.3 `app.go`

바인딩(화면에서는 `window.go.main.App`):

| 함수 | 동작 |
|---|---|
| `Init() { folder, settings }` | 명령줄로 받은 폴더(있는 것만, 절대 경로, `\|`로 이음)와 설정 JSON. 깨졌으면 `{}` |
| `Ready()` | 창 보이기 |
| `SaveSettings(json)` | 올바른 JSON일 때만 저장 |
| `PickFolder(시작 폴더)` | 제목 `소스 폴더 열기` |
| `SaveFile(이름, 내용)` | 저장 위치를 물어 UTF-8로 저장. 취소하면 빈 문자열 |
| `Reveal(root, 상대 경로)` | `explorer.exe /select,"경로"`. **파일을 실행하지 않음** |

미들웨어는 `/__scan`, `/__source`, `/__history`만 처리하고 나머지는 넘깁니다. 모두 `Cache-Control: no-store`. 오류는 `/__source`가 404, 나머지는 400이고 본문은 한국어 문장입니다.

### 읽는 파일

상수: 파일 2MB, 전체 300MB, 동시에 읽는 수 8.

| 예 | 읽는가 | 이유 |
|---|---|---|
| `src/a.js`, `src/A.java`, `package.json`, `tsconfig.app.json` | 예 | |
| `src/main/resources/m.xml`(`<mapper namespace="a"/>`) | 예 | 내용에 `<mapper`, `<sqlMap`, `<beans` |
| `pom.xml`(`<project/>`) | 아니요 | 위의 태그가 없음 |
| `application-dev.yml`, `bootstrap.properties` | 예 | 이름이 `application`, `bootstrap`으로 시작 |
| `src/a.test.js`, `a.spec.ts`, `a.stories.jsx`, `a.min.js`, `a.d.ts` | 아니요 | |
| `node_modules/`, `bower_components/`, `coverage/`, `__tests__/`, `__mocks__/`, `.`으로 시작 | 아니요 | |
| `src/test/java/T.java` | 아니요 | 경로가 `/src/test`로 끝나는 폴더 |
| `build/gen/A.java`, `dist/a.js`, `target/…` | 아니요 | 빌드 결과(`dist build out target bin`) |
| `src/main/java/com/x/adapter/out/A.java` | 예 | `src` 아래의 같은 이름은 패키지 |
| 2MB를 넘는 파일, 읽지 못한 파일 | `skipped`에 | |

`src` 폴더 자체를 열었을 때도 그 안의 `out`을 읽어야 하므로, 연 폴더의 이름까지 붙여 `/src/`가 있는지 봅니다. 300MB를 넘으면 `소스가 너무 많습니다. 프로젝트 폴더 하나만 골라 주세요`, 폴더가 없으면 `폴더가 없습니다: 경로`.

순서: `WalkDir`로 상대 경로 목록을 만들고 크기를 더함 → 고루틴 8개가 읽고 디코딩 → 훑은 순서대로 결과를 만들며 XML을 거름. 권한이 없는 폴더는 `skipped`에 남기고 계속합니다.

### 인코딩 `decode.go`

UTF-8 BOM이면 떼고, UTF-16 BOM이면 바꾸고, 올바른 UTF-8이면 그대로, 아니면 CP949(`korean.EUCKR`)로 읽습니다. 그것도 안 되면 잘못된 글자만 `U+FFFD`로 바꿉니다.

### 지난 분석의 소스 읽기

`readSource(root, 상대 경로)`: `filepath.IsLocal`이고 `wanted`인 이름만 읽습니다. `../a.js`, `secret.txt`, `C:\a.js`는 `열 수 없는 경로입니다`, 없으면 `원래 폴더에서 파일을 찾지 못했습니다`.

## 4.4 `history.go`

```
id = 20260102-150405-000 (밀리초),  정규식 ^\d{8}-\d{6}-\d{3}$
<id>.gz    결과 JSON 을 gzip 으로        <id>.json   { id, time, size, info }
저장: 폴더 만들기(0700) → 임시 파일 save-*.tmp 에 gzip → 비었으면 오류 → 이름 바꾸기 → 요약 쓰기(실패하면 .gz 도 지움) → 30개 넘으면 오래된 것부터 삭제
목록: *.json 중 id 가 맞고 .gz 가 있는 것만, 새것부터. size 는 .gz 의 크기
```

`GET /__history` 목록, `GET ?id=` 결과, `POST ?info=` 저장(본문은 결과) → `{ id }`, `POST ?del=` 삭제 → `{}`. 저장은 한 번에 하나씩만 합니다.

## 4.5 빌드

`package.json`: `type: module`, 개발 의존성 `@babel/parser` 8.1, `@dagrejs/dagre` 3.1, `esbuild` 0.28.

| 묶음 | 입력 | 옵션 |
|---|---|---|
| `frontend/vendor/engine.js` | `engine/worker.js` | `--bundle --format=iife --minify --charset=utf8` |
| `frontend/vendor/sql.js` | `engine/ui.js`(`self.DynSql = { render, lines, eachNode, shape, paint, eachItem, outs }`) | 같음 |
| `frontend/vendor/dagre.js` | `engine/dagre.js`(`window.dagre = …`) | `--bundle --format=iife --minify` |

```powershell
npm install
npm test
npm run build
go run github.com/tc-hib/go-winres@v0.3.3 make --arch amd64
go test .
go build -trimpath -tags "desktop,production,wv2runtime.error" -ldflags "-s -w -H windowsgui" -o dist\SagaViewer.exe .
```

- 엔진이나 화면을 고치면 `npm run build`와 `go build`를 다시 해야 exe에 들어갑니다. **테스트가 통과했다고 exe가 새것인 것은 아닙니다.**
- 결과의 모양이 바뀌면 화면의 `FORMAT`(지금 2)을 올립니다. 안 올리면 옛 결과를 열다가 화면이 깨집니다.
- `winres/winres.json`: 아이콘 `icon.png`, 매니페스트(`as invoker`, `per monitor v2`, `use-common-controls-v6`, `long-path-aware`, `win10`), 버전 정보(언어 `0412`).
- `frontend/vendor/LICENSES.txt`에 `@babel/parser`(MIT), `dagre`(MIT)의 라이선스를 넣습니다.
- 저장소에 넣지 않는 것: `dist/`, `build/`, `node_modules/`, `*.exe`.

## 4.6 개발용 서버와 명령줄

- `dev-server.mjs`: `127.0.0.1:5199`. `/__scan`, `/__source`, `/__history`(메모리에만)를 exe와 같은 모양으로 흉내 냅니다. `?dir=폴더|폴더`로 바로 엽니다.
- `engine/node-files.mjs`: `readFiles(폴더)`. Go의 규칙과 같아야 합니다. 테스트와 개발용 서버가 씁니다.
- `engine/cli.mjs`, `engine/cli-back.mjs`: 화면 없이 결과를 글자로 확인합니다.

## 4.7 테스트할 때 주의할 점

- 백신이 갓 만든 테스트 실행 파일을 막아 `Access is denied`가 날 수 있습니다. 몇 초 뒤 다시 돌리면 됩니다.
- 처음 읽는 파일은 백신 검사 때문에 두 번째보다 몇 배 느립니다. 속도를 비교할 때는 매번 새로 만든 파일로 잽니다.
- exe를 확인할 때는 설정과 지난 분석 폴더를 미리 옮겨 두고, 끝나면 되돌립니다.
