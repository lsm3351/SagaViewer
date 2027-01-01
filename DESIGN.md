# SagaViewer 설계 문서

이 문서와 `design/` 폴더의 상세 설계만 보고 프로그램을 처음부터 다시 만들 수 있습니다. 기준 버전은 1.6.2입니다.

## 0. 다시 만드는 사람(또는 AI 세션)에게

이 문서는 전체 그림이고, 규칙과 문구와 숫자는 상세 설계에 있습니다. **서로 다르면 상세 설계를 따릅니다.**

| 문서 | 내용 | 언제 읽나 |
|---|---|---|
| `DESIGN.md` | 목적, 구조, 핵심 생각, 색상, 이미 겪은 문제 | 맨 처음 |
| `design/1-front-engine.md` | 해석기, 라이브러리 동작, saga 흐름, 결과 모델 | 1~6단계 |
| `design/5-cases-front.md` | 프론트 입력 → 기대 결과 25개와 한도 | 1~6단계의 테스트 |
| `design/6-example-front.md` | 프론트 예제 프로젝트와 전체 결과 | 6단계 끝 |
| `design/3-screen.md` | 화면 구조, 문구, 그림, CSS | 7단계 |
| `design/4-app-build.md` | Go 창, 파일 읽기, 지난 분석, 빌드 | 8단계 |
| `design/2-back-engine.md` | Java 파서, 빈 주입, 배치, SQL, 진입점 | 9단계 |
| `design/5-cases-back.md` | 백엔드 입력 → 기대 결과 28개, SQL 표 | 9단계의 테스트 |
| `design/7-example-back.md` | 백엔드 예제 프로젝트와 전체 결과 | 9단계 끝 |
| `design/8-service.md` | Service 분석: 문장, 주석, SQL에 들어가는 값, 살펴볼 곳, 화면 | 9단계 뒤 |
| `design/9-example-service.md` | Service 분석 예제와 전체 결과 | 9단계 뒤의 테스트 |

- 16장의 순서대로 만들고, 단계마다 사례를 테스트로 옮겨 통과시킨 뒤 넘어갑니다. 한 번에 문서를 모두 읽지 말고 그 단계의 것만 읽습니다.
- **예제의 기대 결과는 실제 프로그램이 낸 값입니다.** 다르면 문서가 아니라 만든 쪽을 고칩니다. 테스트를 결과에 맞춰 고치지 않습니다.
- 이 프로그램의 가치는 **"일반적인 redux-saga 구조"를 가정하지 않는 것**입니다. 파일 이름이나 작성 관례를 정규식으로 찾는 방식으로 만들면 안 됩니다. 소스를 가상으로 실행해서 실제 값으로 흐름을 알아내야 합니다(5장).
- 모르는 것은 추측으로 채우지 않습니다. 반드시 "미확인" 목록에 위치와 이유를 남깁니다.
- 화면 문구, 설명, 오류 메시지, 코드 주석은 모두 한국어입니다.

## 1. 목적

redux-saga 프론트엔드와 Spring / Spring Boot 백엔드의 **소스만 읽어** 구조와 흐름을 그림과 한글 설명으로 보여 주는 Windows 데스크톱 프로그램입니다.

답해야 하는 질문:

1. 이 버튼을 누르면 어떤 액션 → saga → API → Controller → Service → SQL → 테이블로 이어지는가?
2. 이 테이블이나 액션을 바꾸면 어떤 화면이 영향을 받는가?
3. saga는 어디서 어떻게 등록되고 시작되는가?
4. 공통 래퍼와 팩토리가 실제로 만들어 내는 흐름은 무엇인가?
5. 끊긴 곳(받는 곳 없는 액션, 시작하는 곳을 찾지 못한 saga 등)은 어디인가?

### 제약

- 실행 파일 하나(`SagaViewer.exe`)로 동작합니다. 사용자 PC에 Node, npm, Java가 없어도 됩니다. WebView2 런타임만 필요합니다.
- 인터넷이 없는 환경에서 동작합니다. CDN, 원격 글꼴, 외부 API를 쓰지 않습니다.
- 소스는 읽기만 합니다. 분석 대상 코드를 실제로 실행하거나, 서버에 접속하거나, 결과를 외부로 보내지 않습니다.

### 하지 않는 것

Kotlin, 라우터 함수로 만든 WebFlux API, JAX-RS, `SimpleUrlHandlerMapping` 방식 주소, 소스가 없는 jar나 `node_modules` 안의 코드.

## 2. 기술 선택

| 부분 | 선택 | 이유 |
|---|---|---|
| 창 | Go 1.27 + Wails v2 (WebView2) | 설치 없는 단일 exe |
| 분석 엔진 | 순수 JavaScript, `@babel/parser` | JS/TS/JSX/Flow를 모두 파싱 |
| Java 파서 | 직접 작성 | 외부 실행 환경이 필요 없음 |
| 그래프 배치 | `@dagrejs/dagre` | 왼쪽 → 오른쪽 계층 배치 |
| 화면 | 프레임워크 없는 HTML/CSS/JS, SVG | 빌드가 단순하고 가벼움 |
| 묶기 | `esbuild` | 엔진과 dagre를 IIFE 파일로 묶어 exe에 포함 |
| 테스트 | `node --test`, `go test` | 추가 도구 없음 |

엔진은 화면이 멈추지 않도록 **Web Worker**에서 돕니다. `vendor/engine.js`를 fetch해서 Blob URL로 Worker를 만듭니다. 묶은 파일은 `--charset=utf8`로 만들어야 한글이 깨지지 않습니다.

## 3. 파일 구성과 데이터 흐름

```
main.go  app.go  decode.go  history.go     창, 폴더 읽기, 인코딩, 지난 분석 보관
engine/
  project.js     파싱, import 경로 해석, glob / require.context
  values.js      가상 실행에서 쓰는 값
  interp.js      해석기 (가장 큰 파일, 약 1,300줄)
  libs.js        redux 계열 라이브러리와 JS 기본 함수의 동작
  effects.js     redux-saga effect의 동작
  steps.js       step 트리 순회 (eachStep)
  analyze.js     분석 순서, 모델 만들기, 구조 요약, 점검
  worker.js      Worker 진입점
  cli.mjs  cli-back.mjs  node-files.mjs    명령줄 확인용
  java/parse.js  java/spring.js  java/sql.js  java/model.js  java/beans.js
  java/dynamic.js  java/params.js   MyBatis 조건과 받는 값
  java/shape.js    SQL 한 문장의 짜임새 ("SQL 분석" 창)
  java/paint.js    SQL 을 종류별로 색칠하려고 나누기
  java/comments.js java/detail.js java/outline.js   서비스 메서드를 문장마다 읽기
  ui.js            화면에서 조건을 켜고 끌 때와 SQL 분석 창에서 쓰는 함수
frontend/
  index.html  style.css  app.js  describe.js  graph.js  popup.js  service.js  vendor/
dev-server.mjs   브라우저로 화면을 확인하는 개발용 서버 (포트 5199)
test/            엔진 테스트와 예제 프로젝트(complex, backend)
winres/          아이콘, 버전 정보
```

```
폴더 선택 → Go scan() → [{path, text}] → Worker analyze() → model(JSON)
          → Flow.build(model) → 화면 표시 → 지난 분석에 자동 저장
```

프론트 분석(`analyzeFront`)과 백엔드 분석(`analyzeBack`)은 따로 돌고, 마지막에 `linkApis`가 주소로 잇습니다. 모든 위치는 `{f: 파일 번호, l: 줄}`이며 파일 번호는 `model.files`의 순서입니다. 백엔드 파일 번호는 프론트 파일 수만큼 밀어서 씁니다.

## 4. Go 쪽

### 4.1 폴더 읽기 `scan(root)`

- 읽는 확장자: `.js .jsx .ts .tsx .mjs .cjs .mts .cts .java`. 그 밖에 `package.json`, `tsconfig*.json`, `jsconfig*.json`, `.xml`, `application*` / `bootstrap*`의 `.yml .yaml .properties`.
- `.xml`은 내용에 `<mapper`, `<sqlMap`, `<beans` 중 하나가 있을 때만 남깁니다.
- 제외 파일: `.d.ts`, `.test.*`, `.spec.*`, `.stories.*`, `.min.*`, 2MB 초과.
- 제외 폴더: `.`으로 시작, `node_modules`, `bower_components`, `coverage`, `__tests__`, `__mocks__`, `src/test`.
- `dist`, `build`, `out`, `target`, `bin`은 빌드 결과로 보고 제외하되, **`src` 아래에 있으면 읽습니다**(같은 이름의 패키지일 수 있음).
- 전체 300MB를 넘으면 오류. 읽지 못한 파일은 멈추지 않고 `skipped`에 남깁니다.
- 먼저 폴더를 훑어 목록을 만들고, **파일은 8개씩 동시에 읽습니다**. 백신이 파일마다 검사하는 PC에서는 하나씩 읽으면 분석보다 몇 배 오래 걸립니다. 결과 순서는 훑은 순서를 지킵니다.
- 경로는 `/`로 구분한 상대 경로입니다.
- 인코딩: BOM(UTF-8/UTF-16) → UTF-8 → CP949 순서로 판별합니다.

### 4.2 화면에 제공하는 기능

Wails 바인딩: `Init`(명령줄 폴더, 설정), `Ready`, `SaveSettings`, `PickFolder`, `SaveFile`, `Reveal`(탐색기에서 위치만 보여 주고 실행하지 않음).

용량이 큰 데이터는 바인딩 대신 AssetServer 미들웨어로 주고받습니다.

| 주소 | 동작 |
|---|---|
| `GET /__scan?p=폴더` | 폴더 읽기 결과 |
| `GET /__source?root=&p=` | 지난 분석에서 소스 한 파일 읽기. `filepath.IsLocal`과 허용 확장자 검사 필수 |
| `GET /__history` | 지난 분석 목록 |
| `GET /__history?id=` | 저장된 분석 하나 |
| `POST /__history?info=요약` | 저장(본문은 결과 JSON) |
| `POST /__history?del=` | 삭제 |

명령줄로 받은 여러 폴더는 `|`로 이어 넘깁니다(Windows 경로에 쓸 수 없는 문자).

### 4.3 창

- 1440×900, 최소 900×560. 흰 화면이 깜빡이지 않도록 숨긴 채 시작하고 첫 화면이 준비되면 보여 줍니다. 화면 쪽 오류에 대비해 5초 뒤에는 무조건 보여 줍니다.
- 원격 세션(`GetSystemMetrics(0x1000)`)이면 GPU를 끄고, WebView2 데이터 폴더도 따로 씁니다. 같은 폴더를 다른 옵션으로 동시에 열 수 없기 때문입니다.
- 시스템 다크 모드와 저장된 테마에 맞춰 창 배경색을 정합니다.

### 4.4 지난 분석

- `%LOCALAPPDATA%\SagaViewer\history`에 `<id>.gz`(결과)와 `<id>.json`(요약)을 저장하고 최근 30개만 남깁니다. id는 `YYYYMMDD-HHMMSS-mmm`이며 정규식으로 검사합니다.
- 임시 파일에 쓴 뒤 이름을 바꿔, 도중에 실패해도 깨진 결과가 남지 않게 합니다.
- 소스 원본은 저장하지 않습니다. 대신 파일별 해시를 저장해 두고, 나중에 소스를 열 때 달라졌으면 "분석한 뒤에 바뀐 파일"이라고 알립니다.
- `FORMAT` 번호가 다르면 열지 않고 다시 분석하도록 안내합니다.

## 5. 핵심: 가상 실행

### 5.1 왜 패턴 찾기가 아닌가

실무 코드에서는 `takeLatest(FETCH, worker)`가 그대로 보이지 않는 경우가 많습니다. 다음을 모두 따라가야 합니다.

- `createApiSaga(TYPE, api.fn, { onSuccess })` 같은 팩토리와 래퍼
- `createTypes('ORDER', ['SEARCH'])`처럼 실행 중에 만드는 액션 이름
- `require.context`, `import.meta.glob`, `` import(`../${name}/saga`) `` 자동 등록
- `class OrderSaga extends BaseSaga` 상속
- HOC, 훅, 미들웨어로 saga를 주입하는 구조
- `{ type: API_CALL, payload: { url, next } }` 같은 범용 액션
- 한 폴더의 `index.js`가 slice 액션과 saga 액션을 합쳐 내보내고 `saga.js`가 `'.'`에서 가져오는 순환 import

그래서 AST를 인터프리터처럼 실행합니다. 정확한 값을 알면 그 값으로, 모르면 **이름만 아는 값**으로 계산합니다.

### 5.2 값의 종류 `values.js`

모든 값은 `{k: 종류, ...}`입니다.

| k | 뜻 |
|---|---|
| `lit` | 확정된 원시값. `UNDEF`는 `lit(undefined)` |
| `sym` | 이름만 아는 값. `origin`: `action`(받은 액션에서 옴), `result`(서버 응답 등), `unk` |
| `tpl` | 일부만 아는 문자열. `parts` 배열. `/order/{id}`로 표시 |
| `obj`, `arr` | 객체(`props: Map`), 배열. `open: true`면 모르는 항목이 더 있음 |
| `union` | 가능한 값 여러 개(`alts`) |
| `fn` | 함수. `node`, `scope`, `gen`, `self`, `bound` |
| `iter` | 제너레이터를 부른 결과(아직 실행하지 않음) |
| `effect` | saga effect. yield될 때 실행 |
| `creator` / `act` 표시된 `obj` | 액션 생성 함수 / 만들어진 액션 |
| `native` | JS로 구현한 내장 동작 |
| `ext` | 외부 모듈의 값(`mod`, `path`) |
| `ns` | 모듈 네임스페이스 |
| `state`, `rstate` | store state 경로. 읽거나 바꾼 경로를 기록 |
| `dispatch`, `getState`, `store`, `bound`, `selector`, `connector`, `reducer`, `combined`, `http`, `chan`, `class`, `sagamw`, `cmp`, `composed`, `table` | 라이브러리 개념 |

`concat`은 문자열을 잇되 union은 조합으로 펼치고, 모르는 부분은 `tpl`로 남깁니다. `show`는 화면 표시용 짧은 문자열입니다.

### 5.3 모듈

1. 모든 파일을 파싱하고 import/export를 **지연 평가 함수**로 등록합니다.
2. 최상위 문장을 실행합니다. 선언은 처음 읽을 때 평가하므로 순환 import도 풀립니다.
3. 파싱은 확장자별 플러그인 조합을 차례로 시도합니다(`.ts`는 typescript, `.js`는 jsx+flow → jsx+typescript). 모두 실패하면 `errorRecovery`로 다시 시도합니다. 그래도 안 되면 `parseErrors`에 남기고 나머지를 계속 분석합니다.

`Project.resolve(from, spec)`의 순서:

1. 상대 경로(`.`과 `..` 자체도 포함). 확장자와 `/index`를 붙여 봅니다. `.js`로 적힌 `.ts` 파일도 찾습니다.
2. `tsconfig` / `jsconfig`의 `paths`, `baseUrl`(주석과 끝 쉼표가 있는 JSON 허용)
3. 모노레포 워크스페이스 패키지
4. `package.json`에 있는 외부 패키지면 `null`
5. 그 밖에는 웹팩 별칭으로 보고 **경로 끝부분이 같은 파일** 중 가장 가까운 것

여러 폴더를 함께 열면 맨 위가 프로젝트 루트가 아니므로, 파일마다 가장 가까운 `package.json` 폴더를 루트로 씁니다(`rootOf`).

일부만 아는 경로(`` `../pages/${name}/state/saga` ``)는 모르는 부분을 와일드카드로 보고 맞는 파일을 모두 union으로 돌려줍니다(`matching`).

### 5.4 실행 규칙

- **조건문**: 결과가 확실하면 그쪽만, 아니면 양쪽을 모두 실행하고 `if` step으로 묶습니다. 파일 안에서 다시 대입되는 변수가 섞인 조건은 확정하지 않습니다(`stable`).
- **반복문**: 본문을 한 번 실행하고 `loop` step으로 묶습니다. 항목을 아는 배열의 `map` / `forEach`는 항목별로 실행합니다.
- **콜백**: 외부 함수나 이벤트에 넘긴 함수는 "언젠가 불린다"고 보고 한 번 실행합니다. 제너레이터면 saga 시작점 후보로 등록합니다. 같은 자리의 함수라도 담고 있는 값이 다르면(`['A', 'B'].map((t) => ({ onClick: () => dispatch({ type: t }) }))`) 따로 실행합니다.
- **배열과 안쪽 객체에 든 콜백**: 화면에서는 표의 `columns[].render`, 메뉴의 `items[].onClick`, `menu={{ items }}`처럼 안쪽에 든 함수까지 찾습니다(`callbacks`). `onRow={() => ({ onClick })}`처럼 콜백이 돌려준 객체와 배열도 봅니다. 돌려준 액션에 든 콜백은 받은 saga가 부르므로 뺍니다.
- **따로 분석하는 화면**: 파일 맨 위에 이름을 둔 화면은 저마다 분석하므로(`screens`), `<Route component={Page}/>`나 `routes`로 넘겨받은 곳에서는 실행하지 않습니다. 실행하면 남의 dispatch가 라우터 화면의 것으로 섞입니다. 이름만 대문자이고 JSX나 훅을 쓰지 않는 함수(`onClick={Save}`)는 화면이 아니므로 쓰는 화면에서 실행합니다.
- **화면 안에서 만든 컴포넌트**: 화면 안이나 훅에서 만들어 `<Bar onGo={...}/>`로 쓰는 것은 그 화면의 일부로 보고, 넘긴 속성을 넣어 실행합니다(`innerParts`, `renderInner`). 그 안에서 부르지 않은 콜백만 따로 실행합니다.
- **아직 달지 않은 처리 함수**: 화면이나 훅 안에 만들어 두고 아무도 부르지 않은 함수도 그 화면의 것으로 봅니다. 훅이 돌려준 함수는 다른 화면이 쓸 수 있으므로, 화면을 모두 실행한 뒤에 가려냅니다(`unused`).
- **생성자**: 상위 생성자는 `super(...)`를 만났을 때 그 인자로 실행합니다. 순서는 상위 필드 → 상위 생성자 → 자기 필드 → 나머지 본문입니다.
- **Map과 Set**: 항목을 배열로 들고 있는 값(`arr`에 `coll` 표시)으로 다룹니다. 펼치기와 `for...of`가 배열과 똑같이 동작합니다. 화면이 뜬 뒤에 채우는 등록소처럼 나중에 항목이 생길 수 있는 `Map`에서는 없는 키를 `undefined`로 확정하지 않고 **모르는 값**으로 봅니다(`mayFill`). 비어 있는 등록소를 도는 반복문도 모르는 항목이 하나 있는 것으로 보고 본문을 따라갑니다(`contents`). 확정하면 `if (!x) return` 뒤의 단계가 모두 사라집니다. 처음 넣은 항목만 있고 함수 안에서 더 넣는 코드가 없는 표는 그대로 확정합니다.
- **한도**: `values.js`의 `LIMIT`에 모아 둡니다(흐름, 액션 내용, 후보 값, 문자열 조합, 배열 항목, 계산량 등). 함수 호출은 40단계, 같은 함수 재귀는 2회, saga 중첩은 60단계까지입니다. **한도를 넘으면 조용히 자르지 말고** 반드시 미확인(`kind: 'limit'`)과 점검에 남기고, 구조 파악 맨 위에 경고를 띄웁니다.
- 한 곳에서 오류가 나도 `crashes`에 남기고 전체는 계속합니다.

### 5.5 saga 인스턴스 (가장 중요)

같은 함수라도 받은 값이 다르면 **다른 흐름**입니다. 키는 다음과 같이 만듭니다.

```
키 = 파일#함수 위치 <함수가 실제로 쓰는 클로저 변수의 특징; this의 특징; bind된 값> (인자의 특징)
```

- `sig(value)`가 값의 특징을 문자열로 만듭니다. 알아낸 내용이 없으면 빈 문자열이라 같은 인스턴스로 합쳐집니다. `...` 같은 표시로 잘라 비교하면 다른 값이 같은 값으로 합쳐져 **엉뚱한 saga로 이어집니다**. 8겹보다 깊거나 300개보다 큰 객체는 내용 대신 "어느 객체인지"로 구분합니다. 모듈 전체(`import * as api`), selector, 클래스도 서로 구분해야 합니다.
- `createApiSaga(ORDER, api.search)`와 `createApiSaga(USER, api.info)`는 다른 인스턴스가 됩니다.
- 액션을 받는 saga가 액션 이름을 실제로 쓰지 않으면 액션이 달라도 하나로 씁니다(`typeSens`).
- 한도(함수 하나에 10,000개)를 넘은 흐름은 다른 인스턴스로 잇지 않고 "분석하지 못한 나머지"라는 빈 saga로 모읍니다.
- **끝나지 않는 재귀**: 같은 순서로 돌아와 다시 불렀는데 받은 값의 겹이 계속 늘어나면(`loopBack`) 바로 앞의 같은 saga로 되돌립니다. `step(i + 1)`처럼 단계를 밟는 재귀나, 후속 saga를 겹쳐 만든 팩토리는 재귀로 보면 안 됩니다.

### 5.6 범용 액션 펼치기 `expandVariants`

worker가 `action.payload.url`처럼 액션 내용에 따라 달라지면(`needsAct`), 그 액션을 발행하는 곳마다 실제 내용을 넣어 worker를 다시 실행합니다. 결과를 `variantOf`, `variantLabel`로 원형과 연결하고, 발행한 step에도 `variants`로 남깁니다. 새로 생기는 것이 없을 때까지 반복합니다. 액션을 주고받으며 내용이 계속 불어나는 순환은, 같은 발행 위치를 세 번째 지날 때 겹이 계속 늘고 있으면 멈춥니다.

화면에서는 원형(`template`)을 숨기고 갈라진 흐름만 보여 줍니다. 흐름 그림을 따라갈 때도 **지나온 화면이 만든 갈래로만** 이어져야 합니다. 이 처리가 없으면 모든 화면이 모든 API와 연결되어 보입니다.

### 5.7 라이브러리 동작 `libs.js`

실제 라이브러리 코드를 읽지 않고 결과만 흉내 냅니다.

- 액션: `createAction`(RTK, redux-actions, typesafe-actions), `createActions`, `createAsyncAction`, `createAsyncThunk`, `createSlice`
- reducer: 일반 switch 함수, `createReducer`, `handleAction(s)`, `combineReducers`, `persistReducer`, `extraReducers`의 builder와 matcher, `immer`, immutable
- 연결: `connect`, `bindActionCreators`, `useDispatch`, `useSelector`, `reselect`, 이름이 `use…Dispatch` / `use…Selector`인 훅
- store: `configureStore`, `createStore`, `applyMiddleware`, `injectReducer` 형태
- HTTP: axios 계열(`create`의 `baseURL` 포함), fetch
- 그 밖에 lodash, 배열, 문자열, 객체 기본 메서드

**모르는 외부 함수**: 첫 인자가 주소처럼 보이고 이름이 `get`, `post`, `request`, `callApi` 등이면 서버 호출로 봅니다. `{url, method|data|params…}` 객체도 같습니다. 아니면 인자로 받은 콜백을 실행하고 결과를 `sym`으로 돌려줍니다.

### 5.8 effect `effects.js`

`put putResolve call apply cps fork spawn take takeMaybe takeEvery takeLatest takeLeading debounce throttle retry select all race delay cancel cancelled join actionChannel flush getContext setContext`를 지원합니다. effect는 만들 때가 아니라 **yield될 때** 실행합니다. `yield [a(), b()]`는 `all`로 봅니다. `call`의 대상은 함수, `[context, fn]`, `[context, '이름']`, `{context, fn}`을 모두 받습니다.

### 5.9 step

실행 중 의미 있는 일은 step 트리에 쌓입니다. 이 트리가 설명과 그림의 원본입니다.

| op | 주요 필드 |
|---|---|
| `put`, `dispatch` | `types`, `payload`, `variants` |
| `take`, `actionChannel` | `types` |
| `takeEvery`, `takeLatest`, `takeLeading`, `debounce`, `throttle` | `watch: true`, `types`, `workers`(인스턴스 id), `ms` |
| `call`, `fork`, `spawn` | `saga`(id) 또는 `name`과 `steps` |
| `http` | `method`, `urls`, `via`(거쳐 온 함수 이름) |
| `select` | `paths`(읽은 state 경로) |
| `all`, `race`, `choice` | `branches: [{label, steps}]` |
| `if` | `test`, `then`, `else` |
| `switch` | `cases: [{label, steps}]` |
| `try` | `body`, `catch`, `finally`, `hasCatch` |
| `loop` | `label`, `steps` |
| `delay`, `cancel`, `join`, `channel` | |

모두 `at`을 가집니다. `eachStep(steps, fn, ctx)`은 안쪽까지 돌며, catch가 있는 try의 본문에서는 `ctx.safe`를 참으로 넘깁니다.

## 6. 프론트 분석 순서 `analyzeFront`

1. 모든 파일 파싱과 모듈 실행
2. `sagaMiddleware.run(...)`, `runSaga(...)` 등으로 찾은 시작점(root) 실행
3. 화면, 훅, 미들웨어 실행(`runOwners`). `connect`의 `mapState` / `mapDispatch`를 실행해 props를 채우고, 클래스 컴포넌트는 모든 메서드를 실행합니다. 연결만 하고 자식에게 넘긴 액션도 그 화면이 부르는 것으로 봅니다.
4. 범용 액션 펼치기
5. reducer 수집: store에 연결된 것을 먼저, 이어서 연결을 확인하지 못한 것. 액션별로 바꾸는 state 경로를 기록합니다.
6. 아무도 부르지 않은 제너레이터도 실행해 `orphan`으로 표시
7. 모델 만들기(`build`): 내용이 같은 인스턴스 합치기 → 이름과 모듈 붙이기 → 실제로 시작되는 saga 계산 → 액션, API, 미확인, 점검 정리

### 시작점 추정

등록 코드를 찾지 못한 saga 중 **액션을 기다리는 것**을 파일 이름별로 묶습니다. 같은 이름의 파일이 2개 이상이거나 확인된 시작점이 하나도 없으면 자동 등록으로 추정합니다. 추정한 시작점은 `guess: true`로 구분하고 미확인에도 남깁니다. 하나뿐이면 추정하지 않고 점검에 "시작하는 곳을 찾지 못한 saga"로 남깁니다.

### 모듈 이름

모든 파일의 공통 앞 경로를 떼고, 담는 폴더(`src`, `pages`, `features`, `modules` 등)와 계층 폴더(`sagas`, `reducers`, `state` 등)를 건너뛴 첫 폴더 이름을 씁니다. 없으면 파일 이름에서 `Saga`, `Reducer` 같은 끝말을 뗍니다.

## 7. 결과 모델

```
model = {
  files, lines, elapsed, hasFront,
  sagas:    { id: {id, name, fn, at, end, module, gen, steps, args, orphan, truncated,
                   variantOf, siblings, template, guess, reachable} },
  owners:   [ {id, kind: component|hook|function|middleware|module, name, at, module, connected, steps} ],
  actions:  { 이름: {name, module, def, how, via, partial,
                     from: [{kind: saga|owner, id, at, variants}],
                     takes: [{saga, op, ms, at, workers}],
                     reducers: [{reducer, sets, at}]} },
  reducers: [ {id, name, how, mount, mounted, module, at, cases: [{types, sets, at}]} ],
  apis:     [ {id: "GET /주소", method, url, from, via, at, unknown, to: [{id, guess}]} ],
  roots:    [ {saga, at, code, dynamic, guess} ],
  unresolved: [ {kind, at, code, why, value, saga} ],
  issues:   [ {level: warn|info, kind, text, at, ref: {kind, id}} ],
  structure, stores, parseErrors, missing, crashes,
  back
}

back = {
  endpoints: { "GET /주소": {id, kind: http, method, path, j, at, module, cls, view, dup} },
  entries:   { id: {id, kind: schedule|batch|job|init|common, j, at, module, cls, note} },
  topics:    { 이름: {id, from: [메서드 id], to: [진입점]} },
  methods:   { id: {id, name, cls, fqn, module, layer, at, end, steps, tx: {own, ro, new}, own, role, note, title, loose} },
  sqls:      { id: {id, name, kind, tables: [{name, w, when}], text, at, how, dollar, note, mapper, decl, param, result, db,
                    dyn, long, vals, bare, more, from, next, by, unused, seen} },
  tables:    { 이름: {name, read: [sql], write: [sql]} },
  ext:       { "POST 주소": {id, method, url, path, how, at, from, to} },
  inject:    { 클래스: [{field, type, q, how, to, n, many, miss, at}] },
  ctx, unresolved, parseErrors, crashes, issues,
  structure: {layers, access, bases, multi, common, jobs, mappers, dbs, tx, modules, classes}
}
```

백엔드 step의 op는 `call`(`j`: 메서드 id, `role`, `async`), `sql`(`q`), `ext`, `publish`(`topic`), `throw`와 공통 구조(`if`, `loop`, `try`, `choice`, `switch`)입니다.

모델은 JSON으로 저장하므로 `Set`, `Map`, 순환 참조가 들어가면 안 됩니다.

## 8. 백엔드 분석

### 8.1 Java 파서 `java/parse.js`

토큰을 정규식으로 나눈 뒤 재귀 하강으로 클래스, 필드, 메서드, 애너테이션, 문장, 식을 만듭니다. record, sealed, 텍스트 블록, switch 식, 패턴 매칭, 람다, 메서드 참조를 지원합니다. 해석하지 못한 메서드 본문은 **그 메서드만 건너뛰고** `errors`에 남깁니다.

### 8.2 타입, 빈, 구현 찾기 `java/spring.js`, `java/beans.js`

- 클래스를 찾고 제네릭 인자를 채워 가며 상위 클래스를 폅니다. `AbstractService<Order>`를 상속한 메서드 안의 `T`는 `Order`입니다.
- 클래스 애너테이션, `@Bean`, XML의 빈을 모두 등록하고, 필드마다 **실제로 들어가는 빈**을 고릅니다. 생성자와 setter를 실제로 실행해 어떤 파라미터가 어떤 필드에 담기는지 알아냅니다.
- 순서는 지정한 이름(`@Qualifier`, `@Resource`) → 제네릭 인자 → 빈으로 등록된 것 → `@Primary` → 변수 이름입니다. 그래도 여러 개면 **모두** `choice`로 보여 줍니다.
- 빈 정보는 지역 변수, 인자, 반환값을 거쳐도 유지합니다. 상황에 따라 다른 빈이 담기면 가능한 것을 모두 남깁니다.
- 메서드 흐름은 실제 클래스, 메서드, 넘긴 문자열과 빈으로 구분합니다. 공통 DAO에 SQL 이름을 넘기거나 공통 실행기에 Job을 넘기는 구조가 부르는 곳별로 나뉩니다.

### 8.3 진입점과 나머지 메서드

- API, 스케줄, 배치 Job(`@Bean`과 XML), Quartz, `CommandLineRunner`, `@PostConstruct`, `main`, 메시지와 이벤트 받는 곳. 필터, 인터셉터, AOP, 예외 처리는 "공통 처리"입니다.
- **진입점에서 닿지 않는 메서드도 SQL이나 외부 호출로 이어지면 모두 분석해 남깁니다**(`loose`). 빼면 SQL을 검색해도 "연결 없음"으로 나옵니다.
- 배치는 Job → Step → 읽기, 가공, 쓰기, Tasklet, 리스너까지 역할을 붙여 잇습니다.

### 8.4 데이터 접근

MyBatis XML과 애너테이션, iBATIS `sqlMap`, `SqlSession` / 전자정부 DAO의 SQL 이름, 공통 DAO 래퍼, Spring Data(기본 메서드, 이름으로 만드는 조회, `@Query`), MyBatis-Plus, JdbcTemplate, `StringBuilder`로 이어 붙인 SQL을 지원합니다.

**동적 SQL의 조건** (`dynamic.js`, `params.js`)

- MyBatis의 `if`, `choose`, `where`, `set`, `trim`, `foreach`, `bind`, `include`와 iBATIS의 `dynamic`, `isNotEmpty` 계열, `iterate`를 나무로 읽어 모델의 `sqls[].dyn`에 담습니다. 글자는 문자열, 태그는 `{ t, c: 조건, v: 쓰는 값, n: 번호, at, k: 안쪽 }`입니다. `include` 안의 조건은 조각이 있는 파일과 줄을 가리킵니다.
- `render(nodes, on)`이 고른 조건대로 SQL을 되살립니다. `WHERE`를 붙이고 앞의 `AND`를 지우는 규칙은 MyBatis와 같습니다. 화면도 같은 함수를 씁니다(`engine/ui.js` → `vendor/sql.js`). 화면에 따로 만들면 점검과 결과가 어긋납니다.
- 조건과 `#{ }`에 쓴 이름은 매퍼 메서드의 인자, `@Param`, `parameterType` 클래스의 필드와 getter(상속 포함)에서 찾습니다. 소스에 없는 상위 클래스가 있거나 `Map`이면 없다고 단정하지 않습니다.
- 모든 조건을 끈 SQL에 없는 테이블은 `tables[].when`에 그 조건을 적습니다. 조건 조각에서 그 테이블이 보이는 조건을 쓰고, 조각만으로 알 수 없으면(`, TB_X x`) 그 조건만 껐을 때 사라지는 조건을 씁니다.

SQL에서 테이블을 뽑을 때는 주석과 문자열을 지우고, `extract(… from …)` 같은 함수와 CTE 이름을 빼고, 쓰기(`insert`, `update`, `delete`, `merge`, `truncate`)와 읽기(`from`, `join`, `using`)를 나눕니다. `<include>`는 펼치고, `for update`나 `on duplicate key update`를 테이블로 오인하지 않아야 합니다.

### 8.5 정리 `java/model.js`

내용이 같은 메서드 인스턴스를 합치고, SQL, 외부 호출, 이벤트, 예외로 이어지지 않는 호출(getter, 문자열 도구 등)은 뺍니다.

### 8.6 프론트와 연결 `linkApis`

주소를 조각으로 나누고 변수(`{id}`, `:id`)는 `*`로 봅니다.

1. 메서드와 모든 조각이 맞으면 연결. 고정된 조각이 많이 맞는 쪽을 고릅니다.
2. 앞부분이 다르면 뒷부분으로 맞추고 `guess: true`(게이트웨이나 프록시가 앞을 바꾸는 경우)

`https://호스트`와 `{baseURL}`처럼 앞에 붙은 부분은 떼고 비교합니다. Feign과 RestTemplate 호출도 같은 소스의 API로 이어질 수 있습니다.

## 9. 점검 항목

| 수준 | 프론트 |
|---|---|
| 경고 | 받는 곳 없는 액션, 시작하는 곳을 찾지 못한 saga, 오류 처리 없는 서버 호출, 값이 없는 이름(오타나 누락된 export), 백엔드에 없는 API 호출, 분석 한도 초과 |
| 정보 | 발행하는 곳 없는 액션, 여러 saga가 받는 액션, 순환하는 흐름(강한 연결 요소) |

| 수준 | 백엔드 |
|---|---|
| 경고 | 중복된 API 주소, 적용되지 않는 트랜잭션(같은 클래스 안 호출, private), 트랜잭션 없는 여러 건 쓰기, 연결된 SQL이 없는 매퍼 메서드, @Qualifier로 지정한 빈이 없음, 분석 한도 초과, 조건이 비면 전체를 바꾸는 SQL, SQL에 쓴 이름이 받는 값에 없음, 한 글자를 문자로 비교하는 조건(`'Y'`) |
| 정보 | 반복문 안의 조회, 부르는 곳을 찾지 못한 SQL, 값을 그대로 넣는 SQL(`${}`), 받는 곳 없는 메시지, 프론트에서 부르지 않는 API, WHERE 없는 수정과 삭제, 빈 목록이면 깨지는 SQL, 주입할 빈이 여러 개, 매퍼와 XML의 namespace가 다름 |

AOP 설정으로 트랜잭션을 한꺼번에 적용하는 프로젝트에서는 트랜잭션 점검을 하지 않습니다.

문구는 단정하지 않습니다. 분석기가 못 찾은 것일 수 있으므로 "시작되지 않는 saga"가 아니라 "시작하는 곳을 찾지 못한 saga"라고 씁니다.

## 10. 화면

위쪽 막대: 폴더 열기, 지난 분석, 폴더 추가, 다시 분석, 현재 폴더, 보고서 저장, 테마. 첫 화면은 폴더 열기와 지난 분석 목록입니다.

| 탭 | 내용 |
|---|---|
| 구조 파악 | 건수, saga가 시작되는 구조(트리), 공통 saga와 팩토리, 액션과 reducer 작성 방식, 서버 호출이 모이는 함수, state 구성. 백엔드는 프론트 연결, API와 테이블, 배치 Job, 스케줄, MyBatis 매퍼, DB 연결, 빈 주입, 이벤트, 공통 처리, 공통 상위 클래스, 구현이 여럿인 인터페이스, 트랜잭션 |
| 흐름 | 왼쪽 목록(종류 선택, 검색), 가운데 그림, 오른쪽 설명 |
| 모듈 관계 | 모듈 사이의 호출과 액션 |
| 점검 | 9장 항목을 종류별로 묶어 표시 |
| 미확인 | 추적하지 못한 곳과 이유, 읽지 못한 파일 |

### 흐름 그림 `graph.js`

노드 id는 종류 한 글자와 id입니다: `o` 화면, `a` 액션, `s` saga, `h` API 호출, `r` reducer, `e` 백엔드 API, `j` 메서드, `q` SQL, `t` 테이블, `x` 외부 호출, `p` 메시지, `m` 모듈.

- 고른 노드에서 앞뒤로 너비 우선 탐색합니다. 기본 깊이는 8, 노드는 최대 140개이며 넘으면 더 있다고 표시합니다.
- 양방향으로 볼 때 거슬러 올라가는 쪽은 3단계로 줄입니다. 백엔드 노드와 API 호출은 줄이지 않습니다.
- 로딩, 알림처럼 8곳 이상에서 발행하는 액션은 더 펼치지 않습니다. 그림이 하나로 뭉치는 것을 막습니다.
- state를 읽는 연결(reducer → 화면)은 옵션으로 켭니다.
- 한 번 누르면 설명, 두 번 누르면 그 노드 기준으로 다시 그립니다. 확대, 축소, 끌기를 지원합니다.

### SQL 분석 창과 폭 조절 `popup.js`

- SQL을 우클릭하면 `SQL 분석` 메뉴가 나옵니다. 창은 하나만 띄우고, 제목을 끌어 옮기고 가장자리 여덟 곳을 끌어 크기를 바꿉니다. 테이블과 조인 조건, 찾는 조건, 바꾸는 값, 서브쿼리, 살펴볼 곳을 보여 주며, 조건을 켜고 끄면 다시 분석합니다.
- 흐름 탭의 왼쪽 목록과 오른쪽 설명, 소스 창, SQL 분석 창의 안쪽 경계는 끌어서 폭을 바꿉니다. 크기와 위치는 설정에 기억합니다. 자세한 것은 `design/3-screen.md` 3.10에 있습니다.

### Service 분석 창 `service.js`

- 메서드를 우클릭하면 나옵니다. 메서드의 모든 문장을 순서대로 풀고, 소스의 주석을 단계와 매개변수, 필드의 뜻으로 붙입니다. SQL에 들어가는 값이 어디서 온 것인지, 메서드가 언제 어떻게 끝나는지, 살펴볼 곳을 함께 보여 줍니다. 클래스 전체도 볼 수 있습니다. 경고 수준의 항목은 점검 탭에도 모읍니다. 자세한 것은 `design/8-service.md`에 있습니다.

### 설명 `describe.js`

step 트리를 순서 있는 한국어 문장으로 바꿉니다. 예: "오면 실행 (진행 중이던 이전 실행은 취소)", "서버 호출 GET /order". saga, 액션, 메서드 이름은 누르면 이동하고, 회색 `파일:줄`을 누르면 소스가 열립니다. 소스 글자는 반드시 이스케이프합니다.

### 저장

- **보고서**: CSS를 포함한 HTML 파일 하나
- **이름을 가린 패턴 보고서**: 미확인 코드에서 식별자, 문자열, 숫자, 주석을 가리고 모양만 남깁니다. redux-saga 용어와 JS 기본 이름은 남깁니다. 분석기를 개선할 때 업무 정보 없이 패턴만 주고받기 위한 기능입니다.

### 모양과 색상

이 절의 값을 그대로 쓰면 원래 화면과 거의 같게 나옵니다. 색은 모두 CSS 변수로 두고 `<html data-theme="light|dark">`로 바꿉니다. 저장된 테마가 없으면 시스템 설정을 따릅니다.

| 변수 | 밝게 | 어둡게 | 쓰는 곳 |
|---|---|---|---|
| `--bg` | `#f7f8f9` | `#17191d` | 바탕 |
| `--panel` | `#fff` | `#1f2227` | 막대, 옆 패널, 표, 노드 안쪽 |
| `--line` | `#dde1e6` | `#363b43` | 테두리 |
| `--text` | `#1d2329` | `#e2e6ea` | 글자 |
| `--dim` | `#626d78` | `#9aa4af` | 보조 글자, 연결선 |
| `--accent` | `#1f5fae` | `#78aeee` | 강조 버튼, 선택 표시 |
| `--hover` | `#edf1f5` | `#2a2e35` | 마우스를 올린 곳, 선택한 노드 |
| `--warn` / `--warnbg` | `#9a4b00` / `#fff3e2` | `#f0b070` / `#38291a` | 경고, 미확인, 소스의 해당 줄 |
| `--sk` | `#1f55a5` | `#7fb2f0` | SQL 키워드 |
| `--sf` | `#7a3a9c` | `#cfa0ea` | SQL 함수 |
| `--st` | `#a02c2c` | `#f29090` | SQL 테이블 |
| `--ss` | `#1a6b38` | `#93cf8c` | SQL 문자열 |
| `--sn` | `#0a6a7c` | `#66cbd8` | SQL 숫자 |
| `--sv` | `#a04a08` | `#f3a765` | SQL이 받는 값 |
| `--sc` | `#5f6a75` | `#94a0ab` | SQL 주석 |
| `--by` | `#e2eaf6` | `#2a3647` | SQL에서 조건으로 붙은 부분의 바탕 |

노드 종류별 색입니다. 노드 테두리와 종류 이름, 설명 안의 링크에 같은 색을 씁니다.

| 종류 | 밝게 | 어둡게 |
|---|---|---|
| `a` 액션 | `#b3520a` | `#ef9a58` |
| `s` saga, `m` 모듈 | `#1f5fae` | `#78aeee` |
| `o` 화면 | `#5b6570` | `#a9b3be` |
| `h` API 호출, `x` 외부 호출 | `#0b7a5c` | `#56c7a2` |
| `r` reducer, `p` 메시지 | `#8a3d86` | `#d490cf` |
| `e` 백엔드 API | `#0b6b86` | `#5cc3dd` |
| `j` 메서드 | `#4a5a9c` | `#a3b0ec` |
| `q` SQL | `#7a6410` | `#d3bd62` |
| `t` 테이블 | `#98402f` | `#ec9684` |

**글자**: 본문 14px/1.55 `"Malgun Gothic","Segoe UI",sans-serif`, 코드 12.5px `Consolas,"D2Coding",monospace`, 보조 글자 12.5px, 구역 제목 16px, 페이지 제목 20px, 건수 숫자 23px 굵게.

**배치**

- 위에서부터 막대, 탭, 본문이며 본문만 스크롤합니다. 막대 여백 8px 14px, 버튼 여백 4px 11px, 모서리 5px.
- 탭은 글자만 두고 선택한 탭 아래에 2px 강조선을 긋습니다. 이름 옆에 건수를 작게 붙입니다.
- 일반 페이지: 여백 22px 28px, 내용 최대 폭 1180px, 구역 사이 32px. 건수는 가로로 늘어놓고 카드로 감싸지 않습니다.
- 표: 칸 여백 6px 10px, 가로선만. 12줄(API 15줄, 점검 20줄)을 넘으면 "나머지 N개 보기"로 접습니다.
- 흐름 탭: 왼쪽 목록 290px, 오른쪽 설명 400px, 가운데가 나머지. 창이 1100px 이하면 220px / 310px.
- 소스 보기: 오른쪽에서 겹쳐 나오는 패널(최대 860px, 72vw). 줄 번호와 해당 줄 강조, "탐색기에서 보기", "닫기".
- 알림: 아래 가운데에 3.5초 표시.

**노드와 연결선**

- 노드: 높이 44px, 폭 96~300px, 모서리 6px, 테두리 1.2px. 첫 줄은 종류(11px, 종류 색), 둘째 줄은 이름(13px 고정폭). 이름이 270px를 넘으면 `…`로 자르고 전체 이름은 툴팁으로 보여 줍니다.
- 글자 폭은 한글 12.4px, 그 밖은 7.1px로 계산합니다.
- 기준 노드는 테두리 2.6px, 누른 노드는 `--hover` 바탕, 더 펼치지 않는 공용 액션은 불투명도 0.62입니다.
- dagre: `rankdir: 'LR'`, `nodesep: 16`, `ranksep: 74`, 여백 24.
- 연결선: 1.1px, 불투명도 0.6, 부드러운 곡선과 화살표. 누른 노드에 닿은 선은 강조색 2px입니다. state를 읽는 선은 점선(4 3)입니다. 선 위 글자는 11px이고 바탕색 테두리로 읽기 쉽게 합니다.
- 처음에는 전체가 보이게 맞춥니다. 배율이 0.55보다 작아지면 0.75로 두고 기준 노드를 화면 왼쪽 35% 위치에 놓습니다. 확대 범위는 0.1~2.5입니다.

**노드 첫 줄 문구**: `액션`, `액션 (공용)`, `saga · 모듈`, `화면` / `훅` / `미들웨어` / `모듈 코드` / `함수`, `API 호출 · GET`, `백엔드 API · GET`, `스케줄`, `배치`, `배치 Job`, `시작할 때 실행`, `공통 처리`, `Controller · 트랜잭션`, `배치 Step · 1000건씩 처리`, `@Bean`, `@Mapper · select`, `SQL · select`, `테이블`, `외부 호출 · POST`, `메시지`, `reducer · 이름`, `모듈`

### 흐름 탭의 조작 막대와 목록

- 막대: `← 이전`, 방향(`앞뒤 모두`, `이후 흐름만`, `여기까지 오는 길만`), `깊이`(1~16), `state를 읽는 화면`, `확대`, `축소`, `맞춤`
- 목록: 검색(`이름, 파일명, 주소, 테이블, SQL ID`)과 종류 버튼. 모든 종류를 파일명으로도 찾고, 맞는 소스 파일은 목록 끝에서 바로 엽니다(`design/3-screen.md` 3.5). SQL은 전체 ID, 매퍼, SQL 주석으로도 찾습니다. 모듈별로 묶고, 검색 중에는 모든 종류에서 찾아 종류별로 묶습니다. 최대 1,500개를 표시합니다.
- 처음 열면 화면이 발행하고 saga가 받는 액션을 고릅니다. 없으면 테이블까지 이어지는 API를 고릅니다.

### 오른쪽 설명의 구성

| 고른 것 | 순서 |
|---|---|
| saga | 언제 실행되나 → 하는 일 |
| 액션 | 발행하는 곳 → 받아서 처리하는 saga → 바뀌는 state |
| 화면 | 발행하는 액션 → 읽는 state → saga를 거치지 않는 서버 호출 |
| API 호출 | 호출하는 곳 → 거치는 함수 → 처리하는 백엔드 API |
| reducer | 처리하는 액션(표) → 읽는 화면 |
| 백엔드 API | 처리 메서드 → 부르는 곳 → 보여 주는 화면 → 다루는 테이블 → 하는 일 |
| 메서드 | 상속, 트랜잭션 → 부르는 곳 → 하는 일 → 이 클래스에 주입되는 빈 |
| SQL | SQL ID, 매퍼, 받는 값 → 이어지는 API·배치·스케줄 → 닿는 화면 → 부르는 곳 → 이어서 부르는 SQL → 테이블 → 조건 → SQL |
| 테이블 | 닿는 화면 → 닿는 API·배치·스케줄 → 쓰는 SQL → 읽는 SQL |
| 메시지 | 보내는 곳 → 받는 곳 |

항목이 없으면 비워 두지 않고 "발행하는 곳을 찾지 못했습니다."처럼 문장으로 알립니다.

### "하는 일" 문장

| step | 문장 |
|---|---|
| `put`, `dispatch` | 액션 X 발행 |
| `take` | 액션 X 을(를) 기다림 |
| `takeEvery` | 액션 X 이(가) 올 때마다 실행 → worker |
| `takeLatest` | … 오면 실행 (진행 중이던 이전 실행은 취소) → worker |
| `takeLeading` | … 오면 실행 (이미 실행 중이면 무시) → worker |
| `debounce` / `throttle` | 이 멈춘 뒤 한 번만 실행 / 이 와도 정해진 간격마다 한 번만 실행 |
| `call` / `fork` / `spawn` | X 실행하고 끝날 때까지 대기 / 기다리지 않고 함께 실행 / 독립적으로 실행 (오류와 취소가 서로 전달되지 않음) |
| `http` / `sql` / `ext` | 서버 호출 GET /주소 / SQL 조회 이름 테이블 / 다른 서버 호출 |
| `select` | state 경로 읽기 |
| `all` / `race` | 아래 N개를 동시에 실행하고 모두 기다림 / 아래 중 먼저 끝난 것만 쓰고 나머지는 취소 |
| `choice` | 조건이나 이름에 따라 아래 중 하나 |
| `if` | 만약 `조건` … 아니면 … (바로 끝나는 쪽은 "여기서 끝냄") |
| `try` | 본문은 그대로 펼치고 "오류가 나면", "성공, 실패와 관계없이 마지막에" |

안쪽 단계가 서버 호출 하나뿐인 함수는 한 줄로 줄입니다. 다른 saga나 메서드의 내용은 "안쪽 단계 보기"로 접어 두고, 펼칠 때 만듭니다.

단축키는 Ctrl+O(폴더 열기), Ctrl+F(검색), Esc(메뉴 → 소스 → SQL 분석 창 순으로 닫기)입니다. 강조 버튼은 "폴더 열기" 하나만 씁니다.

## 11. 보안

- 분석 결과를 외부로 보내는 코드를 넣지 않습니다.
- 설정 파일에서 이름에 `pass`, `secret`, `token`, `credential`, `private`, `api-key`, `access-key`, `username`이 들어가거나 `user`로 끝나는 항목은 **읽는 단계에서** 버립니다.
- `/__source`와 `/__history`는 경로를 벗어나는 입력을 거부합니다.
- 결과 JSON에는 SQL 문장, 주소, 짧은 코드 조각이 들어갑니다. README에 이 사실을 알립니다.

## 12. 성능 기준

- JS/TS 약 2,000개 파일: 1초 안팎
- Java/XML 약 3,300개 파일: 1초 안팎
- 그림은 노드 140개까지 멈춤 없이 표시

## 13. 빌드

`package.json`의 스크립트:

```json
{
  "build": "esbuild engine/worker.js --bundle --format=iife --minify --charset=utf8 --outfile=frontend/vendor/engine.js && esbuild engine/ui.js --bundle --format=iife --minify --charset=utf8 --outfile=frontend/vendor/sql.js && esbuild engine/dagre.js --bundle --format=iife --minify --outfile=frontend/vendor/dagre.js",
  "test": "node --test test/"
}
```

```powershell
npm install
npm test
npm run build
go run github.com/tc-hib/go-winres@v0.3.3 make --arch amd64
go test .
go build -trimpath -tags "desktop,production,wv2runtime.error" -ldflags "-s -w -H windowsgui" -o dist\SagaViewer.exe .
```

기준 버전: `@babel/parser` 8.1, `@dagrejs/dagre` 3.1, `esbuild` 0.28, `wails/v2` 2.17, Go 1.27. `frontend/vendor/LICENSES.txt`에 포함한 라이브러리의 라이선스를 넣습니다.

`engine/dagre.js`는 dagre를 전역 변수로 내보내는 두 줄짜리 파일입니다. `dist/`, `node_modules/`, `*.exe`는 저장소에 넣지 않습니다.

## 14. 이미 겪은 문제

다시 만들 때 같은 실수를 하지 않도록 남깁니다.

1. **관례를 가정한 첫 설계는 실패했습니다.** `sagas/`, `actions/` 폴더를 기대하는 방식은 실제 프로젝트의 래퍼와 자동 등록 앞에서 대부분 끊깁니다.
2. `import { actions } from '.'`을 외부 패키지로 처리하면 같은 폴더 구조의 saga가 모두 끊깁니다. 프로젝트 맨 위 폴더의 `'.'`도 확인합니다.
3. 별칭을 쓴 `require.context('@/pages', …)`와 조합한 동적 import를 놓치면 saga 대부분이 "시작하는 곳을 찾지 못함"으로 나옵니다.
4. 여러 화면이 함께 쓰는 API 액션에서 그래프가 멈추거나, 반대로 모든 화면이 이어지는 문제가 있었습니다. 5.6의 갈래 추적으로 해결합니다.
5. 프론트와 백엔드를 함께 열면 모든 모듈이 폴더 이름 하나로 뭉칩니다. 공통 앞 경로는 프론트 파일끼리만 계산합니다.
6. 설정의 최근 폴더(`last`)는 문자열이 아니라 **배열**입니다. 폴더 선택 창에는 첫 번째만 넘깁니다.
7. 같은 액션을 받는 두 인스턴스를 합칠 때 하나라도 실제로 시작되면 `orphan`을 풀어야 합니다.

8. **한도를 넘은 결과를 조용히 버리면 안 됩니다.** 이전 버전은 범용 액션을 400가지 넘는 내용으로 부르면 나머지가 사라지고, 팩토리로 saga를 1,500개 넘게 만들면 엉뚱한 saga로 이어졌는데 아무 표시가 없었습니다.
9. 값을 구분할 때 4겹보다 깊은 내용을 버리면, 설정 객체를 넘기는 팩토리는 단 두 개만 있어도 서로 섞입니다. 반대로 한도를 없애기만 하면 내용이 불어나는 순환에서 끝나지 않습니다. 두 경우를 모두 테스트합니다.
10. **소스에 적힌 이름으로 찾는 표는 일반 객체로 만들면 안 됩니다.** `{}`에 `toString`을 넣으면 자바스크립트에 원래 있는 함수가 나옵니다. `Objects.toString(service.find(1))` 한 줄 때문에 결과를 화면으로 넘기지 못해 분석 전체가 실패했습니다. `values.js`의 `dict`를 쓰고, 결과를 `structuredClone`할 수 있는지 테스트합니다.
11. 안쪽 콜백까지 따라가면 화면 하나의 계산량을 다 써 버릴 수 있습니다. 덤으로 찾은 콜백은 따로 둔 계산량으로 돌립니다(`apart`).

## 15. 한계와 다음 과제

- 등록 코드가 사내 패키지 안에 있으면 추정에 의존합니다. 그 소스를 함께 열도록 안내합니다.
- 실제 대형 프로젝트로 검증하면서 미확인 항목을 줄이는 작업이 남아 있습니다.
- 후보: 두 분석 결과 비교, 라이브러리 동작을 설정 파일로 추가하는 기능.

**1.6.2에서 확인한 한계** (다시 만들 때 고쳐도 되지만, 기준 예제의 결과는 바뀌면 안 됩니다)

| 형태 | 지금 결과 |
|---|---|
| 범용 액션이 만든 액션(`order/setOne`)을 기준으로 거슬러 올라감 | 관계없는 화면도 나옴. 갈래 saga를 기준으로 보면 맞음 |
| `retry(n + 1)`처럼 횟수만 바꾸는 재귀 | 연결은 맞지만 비슷한 saga가 60개쯤 나열됨 |
| `'/m/:id'.replace(':id', id)` | 주소 미확인. 템플릿 문자열과 `join('/')`은 됨 |
| RTK Query의 `createApi` | 서버 호출로 나오지 않음 |
| 메서드에 붙인 데코레이터로 saga 등록 | 시작하는 곳을 찾지 못함 |
| 객체의 getter가 돌려준 함수를 `call` | 이어지지 않음 |

### 프로젝트에 맞춰 고치는 곳

처음부터 모든 구조를 맞추려 하지 말고, 실제 소스를 분석한 뒤 **미확인 탭에 많이 나오는 것부터** 고칩니다. 고칠 때마다 업무 이름을 바꾼 작은 예제를 테스트에 추가합니다.

| 증상 | 고칠 곳 |
|---|---|
| import를 찾지 못함, 별칭 | `project.js`의 `find`, `folder` |
| 사내 통신 함수가 서버 호출로 나오지 않음 | `libs.js`의 `callExternal`, `interp.js`의 `maybeHttp` |
| 사내 패키지의 액션, slice, 훅 | `libs.js`에 그 함수의 동작 추가 |
| saga가 시작하는 곳을 못 찾음 | `addRoot`를 부르는 곳, `analyze.js`의 시작점 추정 |
| 모듈 이름이 기대와 다름 | `analyze.js`와 `java/model.js`의 `LAYER`, `CONTAINER` 목록 |
| 사내 공통 DAO, SQL 호출 | `java/spring.js`의 `SQLTYPE`, `SQLISH`, `external` |
| 직접 만든 매핑이나 스케줄 애너테이션 | `java/spring.js`의 `mapping`, `entries` |

특정 프로젝트 이름을 엔진에 직접 적지 말고, 같은 형태라면 어디서든 통하는 규칙으로 추가합니다.

## 16. 만드는 순서

단계마다 0장의 표에 적은 문서만 읽습니다. 각 상세 설계의 맨 앞에 더 잘게 나눈 순서와 확인 방법이 있습니다.

1. `values.js`, `project.js`와 경로 해석 테스트
2. `interp.js`의 식, 문장, 모듈 실행
3. `effects.js`, `libs.js`의 기본(액션, slice, axios, takeLatest)과 `analyze.js`의 root 추적
4. 명령줄 도구로 예제 프로젝트의 결과 확인
5. 팩토리, 상속, 자동 등록, 범용 액션, HOC, connect
6. 점검, 구조 요약, 미확인
7. Worker, 화면, 흐름 그림
8. Go 창, 폴더 읽기, exe 빌드
9. Java 파서 → SQL 읽기 → 타입과 식 → 매퍼 → 빈 주입 → 진입점과 나머지 메서드 → 배치 → 동적 SQL → 프론트 연결
10. 지난 분석, 보고서

## 17. 완료 기준 (테스트로 만들 것)

1. `design/6-example-front.md`와 `design/7-example-back.md`의 입력을 그대로 만들어 결과를 비교합니다. **두 예제의 모든 표가 같으면 핵심은 완성된 것입니다.**
2. `design/5-cases-front.md`와 `design/5-cases-back.md`의 사례를 하나씩 테스트로 옮깁니다.
3. 아래 목록에서 위 문서에 없는 것을 직접 만들어 확인합니다.

**프론트**

- 타입 팩토리 + saga 팩토리 + 자동 등록이 끝까지 이어진다
- 옵션으로 넘긴 후속 saga는 그 업무에서만 실행된다
- 상속한 클래스 saga와 실행 중에 만든 액션 이름을 찾는다
- 범용 API 액션을 호출한 화면별로 펼치고, 그 화면이 만든 흐름만 이어진다
- HOC로 주입한 saga를 시작점으로 찾는다
- connect로 연결한 액션과 훅에서 부른 액션을 찾는다
- 알 수 없는 액션 이름은 숨기지 않고 미확인으로 남긴다
- 오타로 `undefined`가 된 액션 이름을 알려 준다
- 문법 오류 파일이 있어도 나머지를 분석한다
- 순환 import와 재귀 saga에서 멈추지 않는다
- redux-actions와 immutable reducer를 처리한다

**조용히 빠지거나 섞이지 않는지**

- 범용 액션을 1,000곳에서 부르거나 팩토리로 saga를 2,000개 만들어도 모두 자기 주소로 이어진다
- 깊은 설정, 긴 배열, 모듈 전체, selector, 환경 변수로만 다른 팩토리도 구분한다
- 모든 한도에 대해, 넘으면 미확인과 점검에 남는다
- `super(...)`로 넘긴 값, `Map`과 `Set`에 모아 등록한 saga를 따라간다
- 부를수록 내용이 커지는 재귀와 순환에서 멈추고, 단계별 재귀는 끝까지 따라간다
- 표의 `columns`, 메뉴의 `items`에 든 함수와 아직 달지 않은 처리 함수의 dispatch를 찾고, 라우터에 넘긴 화면이나 다른 화면의 dispatch와 섞지 않는다
- 콜백이 돌려준 객체에 든 함수와, 화면 안에서 만든 컴포넌트의 dispatch를 받은 속성대로 찾는다
- 실행 중에 채우는 `Map`에서 꺼낸 값을 확인한 뒤의 단계가 남고, 고정된 표와 캐시로 쓰는 `Map`은 정확한 값으로 남는다. 비어 있는 등록소를 도는 단계도 남는다

**`state/index.js` + `state/saga.js` 구조** (index가 slice 액션과 saga 액션을 합쳐 내보내고 saga가 `'.'`에서 가져옴)

- 직접 import, index를 거친 순환 재수출, `require.context`, 경로를 조합한 동적 import, 화면 정보로 만든 `await import`가 모두 시작점까지 이어진다
- 등록 코드가 없으면 추정으로 표시하고 미확인에 남긴다
- 쓰지 않는 saga 하나는 추정하지 않고 점검에 남긴다

**백엔드**

- 공통 컨트롤러와 제네릭 서비스를 상속한 API
- `@Resource` 이름으로 구현을 고르고 전자정부 DAO의 SQL을 찾는다
- 전략 패턴, 생성자로 넘긴 테이블 이름, `StringBuilder` SQL, 외부 호출
- Feign 호출이 같은 소스의 API로 이어진다
- JPA 기본 메서드, 이름으로 만드는 조회, JPQL
- 스케줄, 이벤트, 트랜잭션과 반복 조회 점검
- 프론트 API 호출이 백엔드 API로 이어진다
- 설정 파일의 비밀번호가 결과 JSON 어디에도 없다
- SQL 테이블 추출과 Java 최신 문법
- `toString`, `constructor` 같은 이름의 메서드, 액션, 폴더, 테이블이 있어도 멈추지 않고 결과를 넘길 수 있다
- MyBatis와 iBATIS의 조건을 켜고 끈 SQL, 받는 값의 출처, 조건이 비면 전체를 바꾸는 SQL
- SQL 한 문장의 테이블, 조인 조건, 찾는 조건, 바꾸는 값, 서브쿼리와 살펴볼 곳. 깨진 문장에서 멈추지 않는다

**Go**

- 제외 폴더와 파일 규칙, CP949와 UTF-16 읽기
- 지난 분석의 저장, 열기, 삭제, 30개 제한, 잘못된 id 거부
