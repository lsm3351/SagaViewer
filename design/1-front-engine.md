# 1. 프론트 분석 엔진 상세 설계

`DESIGN.md` 5~7장을 그대로 재현하기 위한 규칙입니다. **1.0의 순서대로 만들고, 단계마다 오른쪽 칸을 확인한 뒤 넘어가세요.** 표에 적은 이름, 숫자, 문구는 모두 결과에 영향을 주므로 바꾸지 않습니다. 순수 ES 모듈이고 외부 의존은 `@babel/parser`뿐입니다.

## 1.0 만드는 순서와 뼈대

| 순서 | 만들 것 | 끝났는지 확인 |
|---|---|---|
| 1 | `values.js` (1.1) | `show(concat([lit('/a/'), sym('id')]))`가 `/a/{id}` |
| 2 | `project.js` (1.2) | `'.'`, 별칭, `require.context`, 일부만 아는 경로가 파일로 풀림 |
| 3 | `interp.js`의 모듈, 식, 문장, 함수 (1.3) | `names.reduce(…)`로 만든 액션 이름이 `lit`으로 나옴 |
| 4 | `effects.js`, `libs.js`의 axios와 `redux-saga` (1.4, 1.5) | `takeLatest('A', w)`에서 `A → w → GET /주소` |
| 5 | saga 키와 인스턴스 (1.3) | 팩토리로 만든 saga 둘이 섞이지 않음 |
| 6 | `analyze.js`의 시작점, 화면, reducer (1.6) | `6-example-front.md`의 saga, 액션 표 |
| 7 | 범용 액션 펼치기, 합치기, 이름 (1.6) | 같은 문서의 `handle ⟨…⟩` 두 줄 |
| 8 | 추정 시작점, 미확인, 점검, 구조 요약 (1.6) | 같은 문서 전체 |
| 9 | 콜백, 화면 안 컴포넌트, Map과 Set, 한도 (1.3, 1.4) | `5-cases-front.md`의 프론트 사례 전부 |

내보내는 함수:

```
values.js   LIMIT setCutHandler onCut dict lit UNDEF sym obj arr creator native isLit isStr isFn union alts concat show fnName
project.js  parseSource(path, text) → { ast } | { error }
            class Project(files) { files, resolve(from, spec), rootOf, glob, matching(from, parts), context(from, dir, deep, re) }
interp.js   walk(node, visit)  isFnNode  strip(node)  hasOrigin(v, origin)  fileName(file)  class Interp(project)
effects.js  EFFECTS  makeEffect(op, args, node, sc)  runEffect(I, effect)
libs.js     callExternal(I, ext, args, node, sc)  callMethod(I, 값, 이름, args, node, sc) → 값 | undefined  collection(kind, from)  bindMap  isKnownPure
steps.js    eachStep(steps, fn, ctx)
analyze.js  analyze(files, onProgress) → model
```

값의 필드(1.1의 `k`마다):

```
lit{v} sym{name, origin, undef?, isType?, miss?} tpl{parts} union{alts} obj{props: Map, open, dyn?, dynKeys?, cls?, action?, types?, rs?, own?}
arr{items, many?, open?, coll?} fn{node, scope, name, alias, gen, async, self, bound, made, home, owner, extra} iter{fn, args} effect{op, args, node, sc}
creator{type, prepare?} native{name, call(args, node, sc), extra?} ext{mod, path} ns{m} state{path, rec} rstate{path} cmp{types}
class{node, scope, name, parent, methods, extra, inner} reducer{cases, how, name} combined{map} selector{deps, fn, shape} connector{mapState, mapDispatch} chan{types}
액션 이름 하나 = { t: 이름 } | { re: 정규식, label } | { any: true }
변수 범위 sc = { vars: Map(이름 → { v, decl, imp, busy, depth }), parent, file, made, frame?, mod? }
```

`many`는 "이 항목이 몇 개든 있을 수 있음", `made`는 "함수 안에서 만들어짐", `rs`는 "reducer의 state를 펼친 객체"입니다.

실행 문맥 `cur`는 `{ kind: module | owner | saga | reducer, name, steps, inst, ran, red, … }`이고, 아래 네 가지가 뼈대입니다.

```
emit(step)        cur.steps 에 넣는다
nested(fn)        cur.steps 를 새 배열로 바꿔 fn 을 돌리고 그 배열을 돌려준다        // if, try, loop, 갈래
withCur(cur, fn)  cur 를 바꾸고 stack = [], fuel = LIMIT.fuel 로 시작해 돌린 뒤 되돌린다
                  계산량 초과나 스택 넘침 → 한도 기록 + cur.truncated, 다른 오류 → crashes 에 남기고 계속
cond              조건이나 반복 안이면 1 이상. 대입할 때 기존 값과 union 할지 정한다
```

saga 인스턴스를 얻는 과정:

```
saga(fn, args):
  base = fnKey(fn);  act = 받은 액션인 인자
  key  = base + '(' + args.map(a => 액션 이름을 안 쓰는 함수로 이미 알려졌고 a 가 액션이면 '' 아니면 sig(a)) + ')'
  있으면 그대로 돌려준다
  back = loopBack(base, args);  있으면 back                       // 끝나지 않는 재귀
  같은 함수가 LIMIT.instances 개를 넘었거나 60단계보다 깊으면 cutSaga   // 다른 saga 로 잇지 않는다
  inst = 새 인스턴스;  먼저 표에 넣는다                              // 자기 자신을 부르는 saga
  withCur(saga 문맥, () => 제너레이터를 일반 함수처럼 끝까지 실행)
  처음이면: action.type 을 읽었는지 기억하고, 안 읽었으면 액션을 뺀 키로도 등록한다

loopBack(base, args):   A = 지금 쌓인 saga 들
  q = base 가 나온 마지막 위치, p = 그 앞의 위치.  A[p..q) 와 A[q..끝) 의 base 순서가 같지 않으면 없음
  A 가 60개를 넘으면 A[q];  겹(A[p].args) < 겹(A[q].args) < 겹(args) 이면 A[q];  아니면 없음
```

범용 액션 펼치기:

```
반복 (새로 생기는 것이 없을 때까지, 최대 LIMIT.rounds):
  액션을 받은 worker 연결(binding) 중 inst.needsAct 인 것마다, 받는 액션 이름마다, 발행한 내용(acts)마다
    같은 (binding, 이름, 내용)은 한 번만
    site = 발행 위치 + 이름.  지나온 길에 같은 site 가 둘 있고 겹이 계속 늘면 건너뛴다
    받은 액션 자리에 실제 내용을 넣어 saga() 를 다시 부른다
    새 인스턴스에 variantOf, variantLabel.  binding 의 step 과 발행한 step 에 variants 를 단다
```

실제 앱을 흉내 내는 것이 아니라 **일어날 수 있는 일을 모으는 것**이 목적입니다. 막히면 "확정할 수 없으면 양쪽 다", "모르면 이름만 남기고 미확인에", "한도를 넘으면 알린다" 세 가지로 판단합니다.

## 1.1 값 `values.js`

### 한도 `LIMIT` (바꿀 수 있는 객체로 내보내 테스트에서 낮춰 봅니다)

| 이름 | 값 | 뜻 |
|---|---|---|
| `instances` | 10,000 | 함수 하나에서 갈라지는 흐름 |
| `contents` | 5,000 | 액션 하나를 서로 다른 내용으로 부르는 곳 |
| `variants` | 50,000 | 내용별로 펼친 흐름 전체 |
| `rounds` | 40 | 펼친 흐름이 다시 액션을 부르는 단계 |
| `union` | 5,000 | 한 값의 후보 |
| `texts` | 500 | 이어 붙인 문자열의 조합 |
| `items` | 20,000 | 배열 항목 |
| `inner` | 200,000 | 콜백을 찾으려고 훑어보는 값 |
| `fuel` | 400,000 | 함수 하나를 분석하는 계산량 |
| `impls` | 500 | 인터페이스 하나의 구현 |
| `shapes` | 400 | 메서드 하나를 받은 객체의 종류별로 나누는 수 |
| `methods` | 300,000 | 백엔드 메서드 흐름 전체 |
| `calls` | 90 | 백엔드 메서드 호출 깊이 |

한도를 넘으면 `onCut(무엇, 한도)`를 부르고, 해석기가 등록한 처리기가 위치와 함께 기록합니다. 기록은 같은 위치에서 한 번만 남깁니다.

### 만드는 함수와 규칙

- `dict(o)`: `Object.create(null)` 기반 표. **소스에 적힌 이름을 키로 쓰는 모든 표에 씁니다.** 일반 객체를 쓰면 `toString`, `constructor`에서 분석이 깨집니다.
- `union(list)`: 안쪽 union은 풀고, `lit`은 타입과 값으로, 나머지는 객체 자체로 중복을 없앱니다. 0개면 `UNDEF`, 1개면 그 값입니다. `miss` 표시된 값(Map에 있는지 모르는 값)은 `null`/`undefined`가 아닌 아는 값이 함께 있으면 뺍니다.
- `alts(v)`: union이면 후보 배열, 아니면 `[v]`.
- `concat(parts)`: 각 부분의 후보를 곱해 가며 이어 붙입니다. 조합이 `texts`를 넘으면 그 부분을 `sym('…')`로 바꿉니다. 이웃한 `lit`은 합치고, `creator`는 액션 이름으로 바꿉니다. 결과가 `lit` 하나면 `lit`, 아니면 `tpl`입니다.
- `show(v, 깊이)`: 화면 표기.

| 값 | 표기 |
|---|---|
| `lit` 문자열 | 깊이 0이면 그대로, 안쪽이면 `'값'` |
| `tpl` | 아는 부분 그대로, 모르는 부분은 `{이름}` |
| `sym` | 이름 |
| `state` | `state.a.b` |
| `fn` | 함수 이름. 별칭 → 이름 → `(익명 N줄)` |
| `creator`, `act` | 액션 이름 |
| `ext` | 경로를 `.`으로 이은 것, 없으면 모듈 이름 |
| `union` | 앞 4개를 ` \| `로 잇고 더 있으면 ` …` |
| `arr` | `[앞 4개, …]`, 깊이 2부터 `[…]`. Map/Set이면 종류 이름 |
| `obj` | `{앞 4개, …}`, 깊이 2부터 `{…}` |
| `chan` | `채널` |
| `ns` | 파일 경로의 끝 두 부분(확장자와 `/index` 제외) |

## 1.2 파일과 경로 `project.js`

- Babel 옵션: `sourceType: 'unambiguous'`, `allowReturnOutsideFunction`, `allowSuperOutsideMethod`, `allowUndeclaredExports` 모두 참. 공통 플러그인은 `decorators-legacy`, `exportDefaultFrom`.
- 확장자별 시도 순서: `.ts/.tsx`는 `[typescript, jsx]` → `[typescript]`. 나머지는 `[jsx, flow]` → `[jsx, typescript]` → `[jsx]`. 모두 실패하면 같은 순서로 `errorRecovery: true`를 다시 시도합니다. 오류 문구는 맨 처음 것을 씁니다.
- 경로에 붙여 보는 끝: `''`, `.ts`, `.tsx`, `.js`, `.jsx`, `.mjs`, `.cjs`, `/index.ts`, `/index.tsx`, `/index.js`, `/index.jsx`. `.js`/`.jsx`로 적은 파일이 없으면 `.ts`/`.tsx`도 봅니다.
- `resolve`는 `(파일이 있는 폴더, 적은 경로)`로 결과를 기억합니다. 경로의 `?`, `!` 뒤는 버립니다.
- 별칭 추정(설정을 못 읽은 경우): 경로의 끝부분이 같은 파일을 찾습니다. 앞을 최대 한 부분까지 떼어 보되, 한 부분만 남으면 첫 부분이 `@ ~ # $`로 시작할 때만 씁니다. 여럿이면 **공통 앞 경로가 긴 것**, 같으면 짧은 경로를 고릅니다.
- `react, redux, redux-saga, axios, lodash, antd, @reduxjs, @types`와 `package.json`의 의존성은 외부로 확정합니다.
- 찾지 못한 상대 경로와 `@/`, `~` 경로는 `missing`에 남깁니다. 스타일, 그림, 글꼴, json, md는 뺍니다.

자동 등록 네 가지:

| 형태 | 처리 |
|---|---|
| `require.context(폴더, 하위, 정규식)` | 폴더는 상대 경로, 별칭, `@/`→`src/` 순으로 찾습니다. 결과 함수에 `keys()`를 붙입니다. 키는 `./`로 시작합니다 |
| `import.meta.glob(패턴들, { eager, import })` | `eager`면 모듈, 아니면 부르면 모듈이 나오는 함수. `globEager`도 같음 |
| `` import(`../${a}/saga`) `` | 모르는 부분을 `.+`로 보고 맞는 파일 모두 |
| `require(식)` | 위와 같음 |

자기 자신은 뺍니다. 찾은 파일 수를 더해 `structure.autoLoaded`에 넣습니다.

## 1.3 해석기 `interp.js`

### 모듈

- 모듈 상태는 0(안 함) → 1(실행 중) → 2(끝). `exports`는 이름 → 값을 구하는 함수이고, `export *`는 따로 모읍니다.
- `exports`/`module.exports`는 객체로 두고, ES export가 없으면 그 값을 씁니다.
- 변수는 `{ v 값, decl 선언, imp import, busy, depth }`입니다. 읽을 때 값이 없으면 선언을 평가합니다. 평가 중에 다시 읽으면 `sym(이름)`입니다.
- 선언은 끌어올립니다. 모듈 최상위 변수는 이미 값이 있으면 다시 평가하지 않습니다(순환 import).
- 함수, 클래스, reducer에는 처음 담긴 변수나 속성의 이름을 별칭으로 붙입니다. `default`로 내보낸 익명 함수의 이름은 파일 이름(`index`면 폴더 이름)입니다.
- export에 없는 이름은 `sym`에 `undef: "경로 에 이름 export 가 없음"`을 달아 점검에 나오게 합니다.

### 식

| 식 | 규칙 |
|---|---|
| `a.b` | `obj`에 있으면 그 값. 클래스 인스턴스면 메서드(자기 → 상위). `open`이면 `sym`, 아니면 `UNDEF` |
| `a[식]` | 키를 알면 그 값. 키가 `action.type`이면 `table`(액션별 처리표). 모르면 **모든 값의 union** |
| `?:`, `if` | 조건이 확정되면 그쪽만. 아니면 양쪽을 `nested`로 실행해 `if` step |
| `&&`, `\|\|`, `??` | 왼쪽이 확정되면 그에 따름. 아니면 오른쪽을 조건부로 실행. `액션 비교 && …`는 교집합, `\|\|`는 합집합. `state \|\| 기본값`은 state |
| `+` | 문자열이 섞이면 `concat`. 둘 다 `lit`이면 계산 |
| `===` 등 | 한쪽이 `action.type`이면 `cmp`(비교한 액션 이름). 둘 다 `lit`이고 `stable`하면 계산 |
| `! typeof void delete` | 확정되면 계산. `delete state.x`는 reducer의 변경으로 기록 |
| 대입 | 조건 안이면 기존 값과 union(기존이 `null`/`''`이면 덮어씀) |
| `new` | 클래스면 인스턴스, 함수면 `this`에 새 객체를 넣어 실행, `Map/Set/WeakMap/WeakSet`은 모음, 그 밖의 외부 클래스는 인자의 콜백을 실행 |
| `process.env.X`, `import.meta.env.X` | `sym('env.X')` |
| 태그 템플릿 | 안의 식만 평가하고 `sym('template')` |
| JSX | 속성과 자식의 콜백을 실행. 화면 안에서 만든 컴포넌트는 넘긴 속성으로 실행 |

`truth`는 `lit`이면 그 값, 함수·객체·배열·클래스·`creator`·`native`·`reducer`면 참, 나머지는 모름입니다. 단, 식에 **파일 안에서 다시 대입되는 이름**이 섞이면 모름으로 봅니다(`stable`).

### 문장

- 돌려주는 값: 0 계속, 1 함수 끝, 2 반복이나 분기 끝.
- `if`는 바로 끝나는 쪽을 `thenExit`/`elseExit`로 표시합니다. 양쪽이 모두 끝나면 함수도 끝납니다.
- `for...of`, `for...in`: 항목을 모두 알면 항목마다 실행하고 `loop` step을 만들지 않습니다. 모르면 후보의 union으로 한 번 실행하고 `… 항목마다 반복`으로 묶습니다.
- `while`: 조건이 참으로 확정되면 문구는 `계속 반복`, 아니면 `반복: 조건`.
- `switch`: 값을 알면 맞는 case부터 실행. `action.type`이면 case별로 그 액션일 때로 봅니다. 떨어지는 case는 이어서 실행합니다. 라벨이 없으면 `그 외`.
- `try`: 본문, catch, finally를 따로 모읍니다. catch의 변수는 `sym('error', 'result')`.

### 함수 부르기

1. bind된 인자를 앞에 붙입니다. 제너레이터는 실행하지 않고 `iter`를 돌려줍니다.
2. 호출 깊이가 40을 넘거나 같은 함수가 이미 두 번 쌓여 있으면 `sym('이름()')`.
3. 화살표 함수가 아니면 `this`와 `arguments`를 둡니다.
4. 모자란 인자는 `UNDEF`, 인자 목록이 `open`이면 `sym(파라미터 이름)`.
5. 돌려준 값은 모든 `return`의 union.

클래스: `상위 필드 → 상위 생성자 → 자기 필드 → 나머지 생성자`. 상위 생성자는 `super(…)`의 인자로 실행하고, 생성자가 없으면 받은 인자를 그대로 넘깁니다. `super`를 만나지 못했으면 끝난 뒤 한 번 실행합니다. 인스턴스는 `open: true`입니다.

### 콜백

`callbacks(v)`는 값에 든 함수를 모읍니다. 화면을 분석하는 중에는 배열과 안쪽 객체까지, 그 밖에는 바로 아래 속성까지만 봅니다. 파일 맨 위에 있어 따로 분석하는 화면은 뺍니다.

`runCallback`은 `(함수 위치 + 담고 있는 값의 특징)`마다 한 번 실행합니다. 화면이 아니면 함수 위치마다 한 번입니다. 배열이나 안쪽 객체에서 찾은 것, 값만 바꿔 다시 도는 것은 화면마다 따로 둔 계산량(`fuel / 4`)으로 돌리고, 다 쓰면 `안쪽 콜백을 따라가는 계산량` 한도로 남깁니다. 콜백이 함수를 돌려주면 그것도 실행합니다. 화면에서는 돌려준 객체와 배열도 보되, 이미 발행한 액션이면 뺍니다.

### 값의 특징 `sig`와 흐름 키

알아낸 내용이 없으면 빈 문자열입니다. `lit`은 `타입:값`, `tpl`은 표기, 액션에서 온 `sym`은 `a?`, `env.*`은 이름, 그 밖의 `sym`은 빈 문자열입니다. `fn`은 아래 키, `creator`는 액션 이름, `arr`/`obj`/`union`은 안쪽을 이은 것, 받은 액션은 `T:이름들`, `ns`는 파일 번호, `class`는 위치, `selector`는 의존과 결과 함수, `native`는 이름과 속한 객체입니다.

- 함수 키: `파일#위치<쓰는 바깥 변수=특징;…;this=클래스 특징;b=bind된 값>`. **함수 본문에 이름이 나오는 바깥 변수만** 넣고, 모듈 최상위 변수는 넣지 않습니다.
- 자기 자신을 다시 만나면 `^`. 8겹보다 깊거나 한 번에 3,000개를 넘게 보면 `#객체번호`. 한 번이라도 300개를 넘은 객체는 그 뒤로 늘 `#객체번호`입니다. 잘라서 `…`로 비교하면 안 됩니다.
- saga 키: `함수 키(인자 특징,…)`, 끝의 빈 것은 뗍니다.

액션을 받는 saga는 처음 실행할 때 `action.type`을 읽었는지 기록합니다. 읽지 않았으면 다음부터 액션 특징을 키에서 뺍니다.

### saga 실행

- 같은 키가 있으면 그 인스턴스를 씁니다.
- 없으면 되돌아온 재귀인지 봅니다. 지금 쌓인 saga들에서 같은 키의 마지막 두 위치 사이가 **같은 순서로 반복**되고, 인자의 겹이 `p < q < 지금`으로 늘면 마지막 것을 돌려줍니다. 쌓인 saga가 60개를 넘으면 겹을 보지 않고 돌려줍니다.
- 한도를 넘거나 60단계보다 깊으면 `이름 (분석하지 못한 나머지)`라는 빈 saga(`truncated`) 하나로 모읍니다.
- `yield` 처리: `effect`면 실행, `iter`면 `call`, 배열에 effect가 있으면 `all`, union에 있으면 `choice`.
- `fork`/`spawn`의 결과는 `sym('task', 'result')`, `call`의 결과는 saga가 돌려준 값입니다.

### 액션

- `makeAct`: `prepare`가 있으면 실행해 `payload` 등을 채우고, 없으면 첫 인자가 `payload`. redux-actions는 `prepare` 결과 전체가 payload, RTK는 `{payload, meta, error}`입니다.
- 받은 액션은 `type`(이름을 모두 알면 union, 아니면 `isType` 표시된 `sym`)과 `payload/meta/error`(`origin: action`)를 가진 `open` 객체입니다.
- `typeList(값)`: 문자열 → 이름, `creator` → 이름, 배열 → 각각, `cmp` → 비교한 이름, `tpl` → 정규식(미확인에도 남김), 패턴의 `'*'` → 모두, 함수 → 불러 보고 `type`을 꺼냄.
- `put`/`dispatch`: 함수면 thunk로 실행합니다(`dispatch`, `getState`, `extra`를 넘김). 아는 이름이면 내용의 특징별로 `acts`에 모아 5절의 펼치기에 씁니다.

### 서버 호출

`http(인자, 메서드, …, 클라이언트)`는 주소와 설정을 읽어 `http` step을 남기고 `sym('response', 'result')`를 돌려줍니다. 첫 인자가 객체면 `url`, `path`, `uri` 순으로 주소를 찾습니다. `baseURL`은 주소가 `http(s)://`로 시작하지 않을 때 앞에 붙입니다. 메서드가 없으면 `GET`, 모르면 `?`. 주소가 하나도 없으면 미확인에 남깁니다. 주소의 **조각 전체**가 액션 내용이면(앞이 `/ = ? & : _ -`로 끝나지 않으면) 펼치기 대상으로 표시합니다. `via`는 거쳐 온 함수 이름 마지막 6개입니다.

모르는 함수가 서버 호출인지: 첫 인자가 공백 없는 주소 모양(`//`, `/x`, `.do .json .jsp .action .ajax`, `{x}/y`)이고, 함수 이름이 HTTP 동사이거나 `request fetch ajax send call api query mutat down up submit invoke axios http $ exec transaction search retrieve save load default`로 시작하며 `callback`이 없으면 그렇습니다. `{ url, method|data|params|type|headers|body|success }` 객체도 그렇습니다.

### 그 밖의 모르는 함수

`{ key, reducer }`나 `('이름', reducer)`에 이름이 `reducer`를 담으면 주입한 reducer로 기록합니다. `parseInt`, `cloneDeep`, `isEmpty`, `isEqual`, `get`, `pick`, `omit` 같은 순수 함수가 아니면 인자의 콜백을 실행합니다. 인자 중 대문자로 시작하는 함수나 클래스가 있고 이름이 `use…`가 아니면 HOC로 보고 그 컴포넌트를 돌려줍니다. 나머지는 `sym('이름()')`.

## 1.4 라이브러리 동작 `libs.js`

| 이름 | 결과 |
|---|---|
| axios 계열(`axios ky superagent got umi-request` 등) | `create`/`extend`는 `baseURL`을 가진 클라이언트, 동사는 서버 호출, `all`은 그대로 |
| `redux-saga`, 또는 effect 이름을 내보내는 다른 모듈 | effect. `lodash rxjs ramda underscore jquery throttle debounce date-fns moment dayjs react p-`는 뺌 |
| `createSagaMiddleware`(기본 export) | `run`을 만나면 시작점 등록. `runSaga`, `(x).run(제너레이터)`도 같음 |
| `channel stdChannel multicastChannel eventChannel` | 채널. `eventChannel`은 등록 함수를 실행 |
| `createAction actionCreator` | `creator`. typesafe-actions는 한 번 더 부르는 형태 |
| `createActions` | 객체와 이름을 camelCase로. `prefix`, `namespace` 지원 |
| `createAsyncAction` | `request success failure cancel` |
| `createAsyncThunk` | `/pending`을 발행하고 본문을 실행. `pending fulfilled rejected` |
| `createSlice` | 액션 이름은 `이름/키`. `reducers`(함수형 포함), `prepare`, `extraReducers`(builder, 객체), `selectors`, `getInitialState` |
| `createReducer handleAction handleActions combineActions` | reducer. 안쪽 객체는 `/`로 이음 |
| `combineReducers combineSlices persistReducer` | 이름 → reducer |
| `configureStore createStore legacy_createStore applyMiddleware` | store와 미들웨어 |
| `connect` | 컴포넌트에 `mapState`, `mapDispatch`를 붙여 둠 |
| `compose flow flowRight` | 오른쪽부터 적용 |
| `useDispatch`, `use…Dispatch` / `useSelector`, `use…Selector` | dispatch / state 읽기 |
| `bindActionCreators` | 부르면 dispatch되는 함수들 |
| `createSelector createDraftSafeSelector createCachedSelector createDeepEqualSelector createStructuredSelector` | selector |
| `produce` | 함수면 감싸고, 아니면 바로 실행 |
| `isAnyOf isAllOf` | 액션 비교 |
| `useCallback memo forwardRef observer useEvent withRouter` | 받은 함수 그대로 |
| `useMemo` / `useEffect useLayoutEffect` | 실행한 값 / 콜백 실행 |
| `useRef` / `useState` / `useReducer` | `{ current }` / `[값, sym]` / 모르는 값 |
| `keyMirror`, `fromJS Map Record OrderedMap` | 키와 같은 값 / 그대로 |

기본 객체: `Object.assign freeze keys values entries fromEntries`, `Array.from isArray`, `Promise.*`(넘긴 값 그대로), `JSON`(모름), `setTimeout setInterval requestAnimationFrame queueMicrotask`(콜백 실행), `String Number Symbol`.

배열 메서드는 항목을 아는 만큼 실제로 계산합니다: `map flatMap forEach filter reduce reduceRight find some every includes indexOf concat push unshift join flat slice keys pop shift at`. `reverse sort fill values`는 그대로 둡니다. 문자열 메서드는 값과 인자를 모두 알면 실제로 계산하고, `tpl`의 대소문자 바꾸기는 아는 부분만 바꿉니다.

`action.type`의 `startsWith endsWith includes`와 `정규식.test(action.type)`은 정규식 비교입니다.

**Map과 Set**: 항목을 배열로 듭니다. `set`은 같은 키를 덮어쓰되 조건 안이면 union, `get`은 키를 모르면 모든 값의 union, `get(action.type)`은 처리표입니다. 키가 같은지는 타입과 값, 액션 이름, 모르는 값이면 이름과 출처로 봅니다. 실행 중에 채우는 Map(`mayFill`)에 없는 키는 `sym('Map 의 값')`에 `miss`를 답니다. 비어 있으면 모르는 항목이 하나 있는 것으로 돕니다.

`mayFill`의 조건: 만든 곳이 지금과 같은 흐름이면 반복이나 콜백 안으로 더 들어왔을 때, 다른 흐름이면 모듈 실행이 아닐 때. 그리고 비어 있거나, **함수 안에서 `이름.set(…)`을 부르는 코드가 있는 이름**일 때입니다. import로 이름을 바꿔 부른 것도 이어서 봅니다.

## 1.5 effect `effects.js`

| effect | 처리 |
|---|---|
| `put(채널, 값)` | `putChannel` |
| `call cps fork spawn apply` | 대상을 찾아 실행. 제너레이터거나 `fork`/`spawn`이면 saga로, 일반 함수면 안쪽 단계와 함께 `call` step |
| 대상이 union | `choice`(`dynamic: true`) |
| `retry(횟수, 간격, 함수, …)` | `실패하면 최대 N번 시도 (Nms 간격)` 반복으로 묶음 |
| `take` | 채널이면 `takeChannel`(액션 채널이면 그 액션을 `take`). 이름에 `chan`이 든 모르는 값도 채널 |
| `takeEvery` 등 | `debounce`/`throttle`은 첫 인자가 시간. worker마다 saga를 만들어 `workers`에. 남은 인자 뒤에 받은 액션을 붙임 |
| `actionChannel` | 액션 채널 |
| `all race` | 배열이나 객체의 각 항목을 갈래로. `race`의 결과는 `union(값, UNDEF)` |
| `delay cancel cancelled join` | step만 남김 |
| 부를 함수가 `undefined` | 미확인 `부를 함수가 undefined` |

## 1.6 분석 순서와 모델 `analyze.js`

1. 모든 파일 파싱 → 모든 모듈 실행
2. 찾은 시작점 실행(실행 중에 새로 찾은 것도 이어서)
3. 화면과 훅 → 달지 않은 처리 함수 → 나머지 함수 → 달지 않은 처리 함수 → 미들웨어 → 모듈 코드
4. 새로 찾은 시작점 → 범용 액션 펼치기 → 새로 찾은 시작점
5. reducer → 부르지 않은 제너레이터 → 다시 펼치기
6. 모델 만들기

진행 문구: `소스 읽는 중`, `모듈 실행 중`, `saga 추적 중`, `화면 분석 중`, `액션 내용별 흐름 추적 중`, `결과 정리 중`, `Java 소스 읽는 중`, `백엔드 호출 추적 중`, `나머지 메서드 분석 중`, `백엔드 결과 정리 중`.

### 화면(owner)

- 종류: JSX가 있으면 `component`, 이름이 `use[A-Z]`면 `hook`, 미들웨어면 `middleware`, 모듈 최상위 코드면 `module`, 나머지 `function`.
- JSX가 있거나 `connect`된 함수, `render`가 있거나 상위가 `…Component`인 클래스는 화면입니다.
- 나머지 최상위 함수는 다른 곳에서 불리지 않았고, 본문에 `dispatch useSelector getState bindActionCreators run saga inject…` 이름이 나올 때만 봅니다.
- 클래스 화면은 생성자와 getter를 뺀 모든 메서드와, 필드에 든 함수를 실행합니다.
- `component`와 `middleware`는 단계가 없어도 남기고, 나머지는 단계가 있을 때만 남깁니다. 마지막에 액션, 서버 호출, state 읽기가 없는 것은 미들웨어만 남기고 뺍니다.

### 범용 액션 펼치기

대상은 미확인 값이 받은 액션에서 온 worker입니다. 발행한 내용마다 `payload`/`meta`가 없으면 `UNDEF`로 채운 액션을 넣어 다시 실행합니다. 라벨은 받는 이름이 여럿이거나 `payload`가 없으면 액션 이름, 아니면 payload 속성 중 아는 값을 공백으로 이은 것(70자)입니다. 같은 발행 위치와 액션을 세 번째 지나는데 겹이 계속 늘면 건너뜁니다.

### 합치기, 이름, 모듈

- 같은 함수의 인스턴스 중 단계가 같은 것은 합칩니다. `args payload at code workers variants`는 빼고 비교하되 worker 번호는 따로 봅니다. 최대 6번 반복합니다.
- 이름: 클래스 메서드는 `클래스.메서드`, 익명은 `파일 (익명 N줄)`. 같은 함수의 인스턴스가 여럿이면 갈래는 ` ⟨라벨⟩`, 이름이 같고 인자가 있으면 `(인자)`(60자), 아니면 ` ⟨받는 액션 앞 2개⟩`를 붙입니다.
- 모듈 이름을 정할 때 건너뛰는 담는 폴더: `src app apps feature(s) module(s) page(s) container(s) domain(s) view(s) packages screen(s) main webapp frontend client web js resources static biz business`. 계층 폴더: `saga(s) reducer(s) action(s) api(s) service(s) store(s) redux state component(s) constant(s) type(s) slice(s) selector(s) hook(s) worker(s) watcher(s) duck(s)`.
- 액션의 모듈: 정의한 파일(팩토리를 거치지 않은 경우) → reducer가 한 모듈이면 그 모듈 → 받는 saga → 발행하는 곳 → `공통`.

### 도달 여부와 추정

시작점에서 `saga`, `workers`, `variants`를 따라가 닿으면 `reachable`입니다. 닿지 않고 다른 곳에서도 부르지 않으며 액션을 기다리는 saga를 파일 이름별로 묶어, 서로 다른 파일이 2개 이상이거나 시작점이 하나도 없으면 추정 시작점으로 넣습니다.

### 액션 이름 풀기

정규식 이름은 알려진 액션 이름과 맞춰 1~200개면 그 이름들로 바꾸고, 아니면 표기(`{…}` 포함)를 그대로 씁니다. 이름에 `{`나 `…`가 있거나 `*`이면 `partial`입니다.

### 미확인의 종류와 문구

`type pattern worker url call list root reducer limit`. 같은 함수의 다른 인스턴스에서 풀린 것은 뺍니다.

| 이유 | 언제 |
|---|---|
| `이름 일부가 실행 중에 정해짐` | 액션 이름이 `tpl` |
| `값이 undefined (상수 이름 오타나 누락된 export 가능성)` | 액션 이름이 `undefined` |
| `조건 함수에서 액션 이름을 알 수 없음` | 패턴 함수 |
| `함수에서 액션 이름을 알 수 없음` | 액션 생성 함수 |
| `받은 액션 내용에 따라 정해짐` | 액션에서 온 값 |
| `값을 추적하지 못함` | 그 밖의 이름 |
| `주소를 추적하지 못함` | 서버 주소 |
| `실행할 함수를 추적하지 못함` | worker |
| `목록의 한 항목을 추적하지 못함`, `목록 일부를 추적하지 못함`, `all() 에 넘긴 목록을 추적하지 못함` | `all`, `race` |
| `root saga 를 추적하지 못함` | `run`에 넘긴 값 |
| `등록하는 코드를 찾지 못해 자동 등록으로 추정함` | 추정 시작점. 코드 칸은 `파일 (saga N개)` |
| `무엇 한도 N 을 넘어 나머지를 분석하지 못함` | 한도 |

### 점검 문구

| 수준 | 종류 | 문구 |
|---|---|---|
| warn | 받는 곳 없는 액션 | `X 을 발행하지만 받는 saga 와 reducer 가 없습니다`(`'*'`를 기다리는 saga가 있으면 뺌) |
| info | 발행하는 곳 없는 액션 | `X 을 기다리지만 발행하는 곳을 찾지 못했습니다`(`persist/`, `@@` 제외) |
| info | 여러 saga 가 받는 액션 | `X 을 saga N곳에서 받습니다` |
| warn | 시작하는 곳을 찾지 못한 saga | `X 을(를) 실행하는 코드를 찾지 못했습니다. 쓰지 않는 코드이거나, 분석기가 모르는 방식으로 등록됩니다` |
| warn | 분석 한도 초과 | `X : 이유` |
| warn | 오류 처리 없는 서버 호출 | `X 의 GET /주소 이 실패하면 감시 saga 까지 중단될 수 있습니다`. worker마다 처음 하나. catch가 있는 try 안과 `spawn`은 뺌 |
| info | 순환하는 흐름 | `A → B → A 로 다시 돌아올 수 있습니다`(강한 연결 요소, 앞 6개) |
| warn | 값이 없는 이름 | 미확인 중 `undefined`, `export 가 없음` |
| warn | 백엔드에 없는 API 호출 | `X 을(를) 처리하는 백엔드 API 를 찾지 못했습니다`(`http://` 주소 제외) |

`warn`이 먼저 나오게 정렬합니다.

### 구조 요약 `structure`

`effects`(받는 방식별 수), `wrappers`(같은 위치에서 2개 이상 갈라진 함수. `byAction`은 액션 내용 때문인지), `creators`(`createSlice` 등 만든 방식. 팩토리를 거치면 `팩토리() → createAction`, 모르면 `문자열 상수 / 객체`), `reducers`(방식별 수. 함수형은 `함수`, 팩토리로 만들면 `팩토리`), `callers`(서버 호출을 모은 함수와 주소 수), `modules`(`sagas actions reducers screens apis`와 `to: { 모듈: { 이유: 횟수 } }`. 이유는 `saga 호출`, `액션 발행`, `화면에서 dispatch`), `autoLoaded`.

## 1.7 Worker `worker.js`

`postMessage(files)`를 받아 `{ stage, done, total }`을 보내다가 `{ model }`이나 `{ error }`로 끝냅니다. 넘길 수 없는 값이 섞였으면(`DataCloneError`) `crashes`에 `결과 전달`로 남기고 `JSON`으로 한 번 바꿔 보냅니다.
