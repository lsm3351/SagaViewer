# 5-1. 프론트 사례 모음 (입력 → 기대 결과)

만들면서 하나씩 테스트로 옮기는 목록입니다. **결과는 1.4.0 엔진이 실제로 낸 것**이므로 다르면 새로 만든 쪽을 고칩니다. 업무 이름은 모두 가상입니다.

- 예제에는 아래 import가 필요한 만큼 앞에 붙어 있다고 봅니다. `package.json`에는 `redux-saga`, `react`만 있습니다.
- 모든 사례에서 내부 오류(`crashes`)와 파싱 오류가 없어야 하고, 결과를 `structuredClone`할 수 있어야 합니다.
- `발행`은 액션 ← 부르는 화면이나 saga, `흐름`은 액션 → 실행되는 saga → 서버 호출입니다. 적히지 않은 것이 더 나와도 틀린 것입니다.

```js
import { useMemo, useRef, useEffect, Component } from 'react'
import { useDispatch } from 'react-redux'
import mk from 'redux-saga'
import { all, call, put, take, fork, select, cancel, race, delay, takeEvery, takeLatest } from 'redux-saga/effects'
import axios from 'axios'
const mw = mk()
```

## 등록과 시작점

### 같은 폴더의 index 를 `.` 으로 가져오는 saga

두 업무(order, settle)가 같은 모양이면 여기부터 확인합니다. 아래 네 가지 등록 방법에서 결과가 모두 같아야 합니다: 직접 import, index 를 거친 재수출, `require.context`, `` import(`./pages/${n}/state/saga`) ``.

```js
// src/pages/order/state/index.js
import { createSlice, createAction } from '@reduxjs/toolkit'
const slice = createSlice({ name: 'order', initialState: {}, reducers: { setList(s, { payload }) { s.list = payload } } })
export const actions = { ...slice.actions, fetchList: createAction('order/fetchList') }
export default slice.reducer
```
```js
// src/pages/order/state/saga.js
import { actions } from '.'
function* fetchList() { const r = yield call(axios.get, '/order'); yield put(actions.setList(r.data)) }
export default function* () { yield all([takeLatest(actions.fetchList, fetchList)]) }
```
```js
// src/store.js
const c = require.context('./pages', true, /saga\.js$/)
mw.run(function* () { yield all(c.keys().map(c).map((m) => fork(m.default))) })
```

- 발행: `order/setList` ← fetchList
- 흐름: `order/fetchList` → fetchList → GET /order

### 등록하는 코드를 찾을 수 없음

같은 이름의 파일이 둘 이상이면 추정합니다. 하나뿐이고 다른 시작점이 있으면 추정하지 않고 점검에 남깁니다.

```js
// src/pages/order/state/index.js
import { createSlice, createAction } from '@reduxjs/toolkit'
const slice = createSlice({ name: 'order', initialState: {}, reducers: { setList(s, { payload }) { s.list = payload } } })
export const actions = { ...slice.actions, fetchList: createAction('order/fetchList') }
export default slice.reducer
```
```js
// src/pages/order/state/saga.js
import { actions } from '.'
function* fetchList() { const r = yield call(axios.get, '/order'); yield put(actions.setList(r.data)) }
export default function* () { yield all([takeLatest(actions.fetchList, fetchList)]) }
```
```js
// src/pages/settle/state/index.js
import { createSlice, createAction } from '@reduxjs/toolkit'
const slice = createSlice({ name: 'settle', initialState: {}, reducers: { setList(s, { payload }) { s.list = payload } } })
export const actions = { ...slice.actions, fetchList: createAction('settle/fetchList') }
export default slice.reducer
```
```js
// src/pages/settle/state/saga.js
import { actions } from '.'
function* fetchList() { const r = yield call(axios.get, '/settle'); yield put(actions.setList(r.data)) }
export default function* () { yield all([takeLatest(actions.fetchList, fetchList)]) }
```
```js
// src/store.js
import { start } from '@corp/framework'
start(mw)
```

- 발행: `order/setList` ← fetchList / `settle/setList` ← fetchList
- 흐름: `order/fetchList` → fetchList → GET /order · `settle/fetchList` → fetchList → GET /settle
- 추정 시작점: saga, saga
- 미확인: 등록하는 코드를 찾지 못해 자동 등록으로 추정함(`saga.js (saga 2개)`)

### Map 에 모아 등록

`Set`, `for...of`, `forEach`, `new Map(Object.entries(…))`도 같습니다.

```js
// src/a.js
function* w() { try { yield call(axios.get, '/m') } catch (e) {} }
const r = new Map()
r.set('T0', w)
mw.run(function* () { yield all([...r.entries()].map(([t, s]) => takeEvery(t, s))) })
```

- 흐름: `T0` → w → GET /m

### HOC 로 주입

```jsx
// src/a.jsx
function* w() { try { yield call(axios.get, '/u') } catch (e) {} }
function* user() { yield takeEvery('USER', w) }
const withSaga = (saga) => (C) => class extends Component { constructor(p) { super(p); this.t = mw.run(saga) } render() { return <C/> } }
const Page = () => <a/>
export default withSaga(user)(Page)
```

- 흐름: `USER` → w → GET /u

### take 반복과 취소

```js
// src/a.js
function* poll() { while (true) { yield call(axios.get, '/poll'); yield delay(1000) } }
mw.run(function* () { while (true) { yield take('START'); const t = yield fork(poll); yield race({ stop: take('STOP'), late: delay(60000) }); yield cancel(t) } })
```

- 시작 saga 가 직접 부르는 API: GET /poll

## 팩토리와 상속

### 설정 객체의 깊은 곳만 다른 팩토리

값을 얕게 비교하면 T1 이 /d0 으로 이어집니다. 45번째 속성, 35번째 배열 항목, 모듈 전체(`import * as`), selector, `process.env.X` 만 달라도 나뉘어야 합니다.

```js
// src/a.js
const f = (c) => function* w() { try { yield call(axios.get, c.api.list.request.url) } catch (e) {} }
mw.run(function* () { yield all([takeEvery('T0', f({ api: { list: { request: { url: '/d0' } } } })), takeEvery('T1', f({ api: { list: { request: { url: '/d1' } } } }))]) })
```

- 흐름: `T0` → w ⟨T0⟩ → GET /d0 · `T1` → w ⟨T1⟩ → GET /d1

### 후속 saga 를 겹친 팩토리

재귀로 보면 안 됩니다.

```js
// src/a.js
const f = (u, next) => function* w() { try { yield call(axios.get, u); if (next) yield call(next) } catch (e) {} }
mw.run(function* () { yield takeEvery('A', f('/1', f('/2', f('/3')))) })
```

- 흐름: `A` → w ⟨A⟩ → GET /1, GET /2, GET /3

### super 로 넘긴 값

필드 초깃값과 생성자의 순서까지 맞아야 주소가 나옵니다.

```js
// src/a.js
class H { path = '/p'; constructor(b) { this.base = b + this.path } get(u) { return axios.get(this.base + u) } }
class S extends H { own = '/m'; constructor() { super('/api'); this.own += '/x' } find() { return this.get(this.own) } }
const s = new S()
function* w() { try { yield call([s, s.find]) } catch (e) {} }
mw.run(function* () { yield takeEvery('A', w) })
```

- 흐름: `A` → w → GET /api/p/m/x

## 액션 이름과 범용 액션

### 범용 API 액션은 부른 화면별로

1,000곳에서 불러도 모두 나와야 하고, P 의 흐름에 Q 의 API 가 섞이면 안 됩니다.

```js
// src/a.js
function* api({ payload }) { try { yield call(axios.get, payload.url) } catch (e) {} }
mw.run(function* () { yield takeEvery('API', api) })
```
```jsx
// src/P.jsx
export default function P() { const d = useDispatch(); return <a onClick={() => d({ type: 'API', payload: { url: '/p' } })}/> }
```
```jsx
// src/Q.jsx
export default function Q() { const d = useDispatch(); return <a onClick={() => d({ type: 'API', payload: { url: '/q' } })}/> }
```

- 발행: `API` ← P, Q
- 흐름: `API` → api ⟨/p⟩ → GET /p / api ⟨/q⟩ → GET /q

### 상수 이름 오타

```js
// src/a.js
const T = { LOAD: 'LOAD' }
mw.run(function* () { yield put({ type: T.LAOD }); yield put({ type: T.LOAD }) })
```

- 발행: `LOAD` ← a (익명 6줄)
- 미확인: 값이 undefined (상수 이름 오타나 누락된 export 가능성)(`put({ type: T.LAOD })`)
- 점검: 값이 없는 이름

### 실행해야 아는 이름

추측하지 않고 남깁니다.

```js
// src/a.js
mw.run(function* () { const r = yield call(axios.get, '/menu'); yield put({ type: r.data.next }) })
```

- 시작 saga 가 직접 부르는 API: GET /menu
- 미확인: 값을 추적하지 못함(`put({ type: r.data.next })`)

### 이름의 일부만 앎

```js
// src/a.js
mw.run(function* () { yield takeEvery((a) => /_DONE$/.test(a.type), function* () { yield put({ type: 'LOG' }) }); yield put({ type: 'A_DONE' }) })
```

- 발행: `A_DONE` ← a (익명 5줄) / `LOG` ← a (익명 5줄)
- 흐름: `A_DONE` → a (익명 5줄)

## 화면

### 표의 columns 와 메뉴의 items

```jsx
// src/P.jsx
export default function P() { const d = useDispatch(); const columns = useMemo(() => [{ title: 'x', render: (_, r) => <a onClick={() => d({ type: 'COLUMN' })}/> }], []); const items = [{ key: 'b', children: [{ onClick: () => d({ type: 'SUBMENU' }) }] }]; return <><Table columns={columns}/><Dropdown menu={{ items }}/></> }
```

- 발행: `COLUMN` ← P / `SUBMENU` ← P

### 같은 자리에서 값만 바꿔 만든 콜백

```jsx
// src/P.jsx
export default function P() { const d = useDispatch(); const items = ['A', 'B'].map((t) => ({ onClick: () => d({ type: t }) })); return <Menu items={items}/> }
```

- 발행: `A` ← P / `B` ← P

### 콜백이 돌려준 객체

```jsx
// src/P.jsx
export default function P() { const d = useDispatch(); return <Table onRow={() => ({ onClick: () => d({ type: 'ROW' }) })}/> }
```

- 발행: `ROW` ← P

### 발행한 액션에 든 콜백

화면이 아니라 받은 saga 가 부르므로 DONE 은 나오지 않습니다.

```jsx
// src/P.jsx
export default function P() { const d = useDispatch(); return <a onClick={() => d({ type: 'GO', onDone: () => d({ type: 'DONE' }) })}/> }
```

- 발행: `GO` ← P

### 화면 안에서 만든 컴포넌트

넘긴 속성으로 실행합니다.

```jsx
// src/P.jsx
export default function P() { const d = useDispatch(); const Bar = ({ t }) => <a onClick={() => d({ type: t })}/>; return <div><Bar t="A"/><Bar t="B"/></div> }
```

- 발행: `A` ← P / `B` ← P

### 만들어 두고 아직 달지 않은 함수

```jsx
// src/P.jsx
export default function P() { const d = useDispatch(); const send = (type) => d({ type }); const a = () => send('A'); const on = { list: [{ run: () => d({ type: 'D' }) }] }; return <a/> }
```

- 발행: `A` ← P / `D` ← P

### 라우터에 넘긴 화면

Page 의 dispatch 가 App 의 것으로 섞이면 안 됩니다.

```jsx
// src/App.jsx
function Page() { const d = useDispatch(); return <a onClick={() => d({ type: 'PAGE' })}/> }
export default function App() { const d = useDispatch(); d({ type: 'APP' }); return <Route component={Page}/> }
```

- 발행: `PAGE` ← Page / `APP` ← App

### 훅 안의 함수는 쓰는 화면의 것

아무도 쓰지 않는 later 는 두 화면에 남습니다.

```js
// src/useJob.js
export const useJob = () => { const d = useDispatch(); const run = (type) => d({ type }); const later = () => d({ type: 'LATER' }); return { run } }
```
```jsx
// src/P.jsx
import { useJob } from './useJob'
export function P() { const { run } = useJob(); return <a onClick={() => run('A')}/> }
```
```jsx
// src/Q.jsx
import { useJob } from './useJob'
export function Q() { const { run } = useJob(); return <a onClick={() => run('B')}/> }
```

- 발행: `A` ← P / `LATER` ← P, Q / `B` ← Q

## 실행 중에 채우는 Map

### 없는 키를 undefined 로 확정하지 않기

확정하면 `if (!x) return` 뒤가 사라집니다. 비어 있는 등록소를 `for...of`로 도는 본문도 남아야 합니다.

```js
// src/a.js
const r = new Map()
export const add = (k, v) => r.set(k, v)
function* work({ payload }) { const x = r.get(payload.id); if (!x) return; yield put({ type: 'DONE' }) }
mw.run(function* () { yield takeEvery('GO', work) })
```

- 발행: `DONE` ← work
- 흐름: `GO` → work

### 더 넣는 코드가 없는 표는 확정

EXTRA 가 나오면 틀린 것입니다.

```js
// src/a.js
const extra = new Map([['ORDER', function* () { yield put({ type: 'EXTRA' }) }]])
const make = (name) => function* () { yield put({ type: name }); const x = extra.get(name); if (x) yield call(x) }
const user = make('USER')
function* work() { yield call(user) }
mw.run(function* () { yield takeEvery('GO', work) })
```

- 발행: `USER` ← user
- 흐름: `GO` → work

### 캐시로 쓰는 Map

```js
// src/a.js
const made = new Map()
const api = (n) => { const c = made.get(n); if (c) return c; const v = { list: () => axios.get('/' + n) }; made.set(n, v); return v }
function* work() { yield call(api('order').list); yield call(api('user').list) }
mw.run(function* () { yield takeEvery('GO', work) })
```

- 흐름: `GO` → work → GET /order, GET /user

## 끝나지 않는 코드와 재귀

### 부를수록 내용이 커지는 재귀

1초 안에 끝나야 합니다. 두 액션이 서로를 부르며 내용이 커지는 경우도 같습니다.

```js
// src/a.js
function* t(n) { yield call(t, { a: { b: n } }); yield call(t, { c: { d: n } }); yield call(axios.get, '/x') }
mw.run(function* () { yield call(t, {}) })
```

- 시작 saga 가 직접 부르는 API: GET /x

### 단계를 밟는 재귀는 끝까지

```js
// src/a.js
const S = ['/s0', '/s1', '/s2', '/s3']
function* step(i) { if (i >= S.length) return; try { yield call(axios.get, S[i]) } catch (e) {} yield call(step, i + 1) }
mw.run(function* () { yield call(step, 0) })
```

- 시작 saga 가 직접 부르는 API: GET /s0, GET /s1, GET /s2, GET /s3

## 한도와 특별한 이름

| 확인할 것 | 기대 |
|---|---|
| 범용 액션을 1,000곳에서 서로 다른 주소로 부름 | API 1,000개, 미확인 0 |
| 팩토리 하나로 saga 2,000개 | `T0`~`T1999`가 모두 자기 주소로 |
| 폴더 700개를 조합한 동적 import | 추정 없이 모두 시작점까지 |
| `LIMIT.instances = 3`으로 낮추고 팩토리 5개 | 앞의 3개만 이어지고, 나머지는 단계가 없는 `(분석하지 못한 나머지)`로. 미확인 `limit`과 점검 `분석 한도 초과` |
| `contents`, `variants`, `items`, `union`, `texts`, `fuel`, `inner`를 하나씩 낮춤 | 모두 미확인 `limit`과 점검에 남음 |
| 화면 하나가 안쪽 콜백으로 계산량을 다 씀 | 한도로 알리고, 그 화면의 나머지 버튼은 그대로 분석 |
| 액션, 폴더, 함수 이름이 `toString valueOf constructor hasOwnProperty __proto__` | 멈추지 않고, 그 이름의 액션이 `from`과 `takes`를 하나씩 가짐 |
| 문법이 깨진 파일 하나 | `parseErrors`에 하나, 나머지는 정상 |
| 서로 import 하는 파일, 자기를 부르는 saga | 멈추지 않음 |
