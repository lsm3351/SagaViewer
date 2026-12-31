# 6. 기준 예제: 프론트

이 파일들로 프로젝트를 만들어 `test/`에 두고, 아래 결과와 **한 줄씩** 비교합니다. 결과는 1.4.0 엔진이 실제로 낸 것입니다. 타입 팩토리, saga 팩토리와 후속 saga, 클래스 상속, 범용 API 액션, `require.context` 자동 등록, `.` import, 표의 콜백, `connect`가 모두 들어 있습니다.

## 입력

**`package.json`**

```json
{ "name": "sample", "dependencies": { "react": "18", "redux": "4", "redux-saga": "1", "@reduxjs/toolkit": "2", "axios": "1" } }
```

**`src/core/http.js`**

```js
import axios from 'axios'
const client = axios.create({ baseURL: '/api' })
export const request = (method, url, data) => client.request({ method, url, data })
export default { get: (u, q) => request('get', u, q), post: (u, d) => request('post', u, d) }
```

**`src/core/types.js`**

```js
export const createTypes = (domain, names) =>
  names.reduce((acc, n) => ({ ...acc, [n]: ['REQUEST', 'SUCCESS', 'FAILURE'].reduce((o, p) => ({ ...o, [p]: `${domain}/${n}_${p}` }), {}) }), {})
```

**`src/core/createApiSaga.js`**

```js
import { call, put } from 'redux-saga/effects'
export default (types, api, opt = {}) => function* apiSaga(action) {
  try {
    const res = yield call(api, action.payload)
    yield put({ type: types.SUCCESS, payload: res.data })
    if (opt.after) yield* opt.after(res)
  } catch (e) {
    yield put({ type: types.FAILURE, error: e })
  }
}
```

**`src/core/BaseSaga.js`**

```js
import { all, call, put, takeLatest } from 'redux-saga/effects'
import { createTypes } from './types'
export default class BaseSaga {
  constructor(domain, service) {
    this.service = service
    this.types = createTypes(domain, ['LIST'])
    this.list = this.list.bind(this)
  }
  * list(action) {
    const res = yield call([this.service, 'getList'], action.payload)
    yield put({ type: this.types.LIST.SUCCESS, payload: res.data })
  }
  * watch() { yield all([takeLatest(this.types.LIST.REQUEST, this.list)]) }
}
```

**`src/core/apiCall.js`**

```js
import { call, put, takeEvery } from 'redux-saga/effects'
import { request } from './http'
export const apiCall = (method, url, next) => ({ type: 'COMMON/API', payload: { method, url, next } })
function* handle({ payload: { method, url, next } }) {
  try {
    const res = yield call(request, method, url)
    if (next) yield put({ type: next, payload: res.data })
  } catch (e) { yield put({ type: 'COMMON/ERROR' }) }
}
export default [takeEvery('COMMON/API', handle)]
```

**`src/pages/order/state/index.js`**

```js
import { createSlice, createAction } from '@reduxjs/toolkit'
const slice = createSlice({
  name: 'order', initialState: { rows: [], one: null },
  reducers: { setRows(s, { payload }) { s.rows = payload }, setOne(s, a) { s.one = a.payload }, clear: (s) => ({ ...s, rows: [] }) },
})
const sagaAction = { fetchList: createAction('order/fetchList'), cancel: createAction('order/cancel') }
export const actions = { ...slice.actions, ...sagaAction }
export default slice.reducer
```

**`src/pages/order/state/saga.js`**

```js
import { all, call, put, select, takeLatest } from 'redux-saga/effects'
import createApiSaga from '../../../core/createApiSaga'
import http from '../../../core/http'
import { actions } from '.'
const T = { SUCCESS: 'order/CANCELED', FAILURE: 'order/CANCEL_FAILED' }
function* fetchList({ payload }) {
  const page = yield select((s) => s.order.page)
  const res = yield call(http.get, '/orders', { ...payload, page })
  yield put(actions.setRows(res.data))
}
export default function* orderSaga() {
  yield all([
    takeLatest(actions.fetchList, fetchList),
    takeLatest(actions.cancel, createApiSaga(T, (p) => http.post(`/orders/${p.id}/cancel`), { * after() { yield put(actions.fetchList({})) } })),
  ])
}
```

**`src/pages/order/OrderPage.jsx`**

```jsx
import { useEffect } from 'react'
import { useDispatch, useSelector } from 'react-redux'
import { actions } from './state'
import { apiCall } from '../../core/apiCall'
export default function OrderPage() {
  const dispatch = useDispatch()
  const rows = useSelector((s) => s.order.rows)
  useEffect(() => { dispatch(actions.fetchList({ page: 1 })) }, [])
  const columns = [{ title: '취소', render: (_, r) => <a onClick={() => dispatch(actions.cancel(r))}>취소</a> }]
  return <Table rows={rows} columns={columns} onRow={(r) => ({ onClick: () => dispatch(apiCall('get', `/orders/${r.id}`, 'order/setOne')) })} />
}
```

**`src/pages/settle/state/saga.js`**

```js
import BaseSaga from '../../../core/BaseSaga'
import http from '../../../core/http'
class SettleService { constructor(base) { this.base = base } getList(p) { return http.get(`${this.base}/list`, p) } }
export default new BaseSaga('SETTLE', new SettleService('/settle'))
```

**`src/pages/settle/SettlePage.jsx`**

```jsx
import { connect } from 'react-redux'
import { apiCall } from '../../core/apiCall'
const load = () => ({ type: 'SETTLE/LIST_REQUEST' })
const SettlePage = ({ load, code }) => <a onClick={() => { load(); code() }}>조회</a>
export default connect(null, { load, code: () => apiCall('get', '/codes', 'SETTLE/CODE') })(SettlePage)
```

**`src/store.js`**

```js
import { createStore, combineReducers, applyMiddleware } from 'redux'
import createSagaMiddleware from 'redux-saga'
import { all, fork } from 'redux-saga/effects'
import order from './pages/order/state'
import common from './core/apiCall'
const mw = createSagaMiddleware()
const ctx = require.context('./pages', true, /state\/saga\.js$/)
const settle = (state = {}, action) => {
  switch (action.type) {
    case 'SETTLE/LIST_SUCCESS': return { ...state, rows: action.payload }
    case 'SETTLE/CODE': return { ...state, codes: action.payload }
    default: return state
  }
}
export const store = createStore(combineReducers({ order, settle }), applyMiddleware(mw))
mw.run(function* rootSaga() {
  yield all(common)
  for (const s of ctx.keys().map((k) => ctx(k).default)) yield typeof s === 'function' ? fork(s) : fork([s, s.watch])
})
```

## 기대 결과

내부 오류 0, 파싱 오류 0, 미확인 0. 시작점은 `rootSaga`(store.js:16) 하나입니다. `structure.autoLoaded`는 2입니다.

### saga 10개

| 이름 | 모듈 | 서버 호출 | 비고 |
|---|---|---|---|
| `rootSaga` | 공통 | - |  |
| `handle ⟨COMMON/API⟩` | core | `? /api{action.payload.url}` | 원형(화면에서 숨김) |
| `orderSaga` | order | - |  |
| `fetchList` | order | `GET /api/orders` |  |
| `apiSaga` | core | `POST /api/orders/{action.payload.id}/cancel` |  |
| `after` | order | - |  |
| `BaseSaga.watch` | core | - |  |
| `BaseSaga.list` | core | `GET /api/settle/list` |  |
| `handle ⟨get /orders/{r.id} order/setOne⟩` | core | `GET /api/orders/{r.id}` | 액션 내용별 갈래 |
| `handle ⟨get /codes SETTLE/CODE⟩` | core | `GET /api/codes` | 액션 내용별 갈래 |

### 액션

| 액션 | 부르는 곳 | 받는 saga | 바뀌는 state | 모듈 |
|---|---|---|---|---|
| `COMMON/API` | `OrderPage`, `SettlePage` | takeEvery → `handle ⟨get /orders/{r.id} order/setOne⟩`<br>takeEvery → `handle ⟨get /codes SETTLE/CODE⟩` | - | core |
| `order/fetchList` | `after`, `OrderPage` | takeLatest → `fetchList` | - | order |
| `order/cancel` | `OrderPage` | takeLatest → `apiSaga` | - | order |
| `order/setRows` | `fetchList` | - | `order.rows` | order |
| `order/CANCELED` | `apiSaga` | - | - | core |
| `order/CANCEL_FAILED` | `apiSaga` | - | - | core |
| `SETTLE/LIST_REQUEST` | `SettlePage` | takeLatest → `BaseSaga.list` | - | core |
| `SETTLE/LIST_SUCCESS` | `BaseSaga.list` | - | `settle.rows` | 공통 |
| `order/setOne` | `handle ⟨get /orders/{r.id} order/setOne⟩` | - | `order.one` | order |
| `COMMON/ERROR` | `handle ⟨get /orders/{r.id} order/setOne⟩`, `handle ⟨get /codes SETTLE/CODE⟩` | - | - | core |
| `SETTLE/CODE` | `handle ⟨get /codes SETTLE/CODE⟩` | - | `settle.codes` | 공통 |
| `order/clear` | - | - | `order.rows` | order |

### 단계

들여쓰기는 안쪽 단계입니다.

```
rootSaga
  all
    takeEvery COMMON/API → handle ⟨COMMON/API⟩ variants handle ⟨get /orders/{r.id} order/setOne⟩,handle ⟨get /codes SETTLE/CODE⟩
  fork → orderSaga
  choice
    call {service: {base: '/settle', …}, types: {LIST: {…}}, list: list, …}
    fork → BaseSaga.watch

orderSaga
  all
    takeLatest order/fetchList → fetchList
    takeLatest order/cancel → apiSaga

fetchList
  select order.page
  call get
    http GET /api/orders  via fetchList > get > request
  put order/setRows

apiSaga
  try
    call (익명 14줄)
      http POST /api/orders/{action.payload.id}/cancel  via apiSaga > (익명 14줄) > post > request
    put order/CANCELED
    call → after
  catch
    put order/CANCEL_FAILED

BaseSaga.list
  call getList
    http GET /api/settle/list  via list > getList > get > request
  put SETTLE/LIST_SUCCESS
```

### 화면과 state

- `OrderPage`(component, 모듈 order): dispatch `order/fetchList`, `order/cancel`, `COMMON/API`, 읽는 state `order.rows`
- `SettlePage`(component, 모듈 settle): dispatch `SETTLE/LIST_REQUEST`, `COMMON/API`
- state `order`: createSlice, store에 연결됨, 액션 3개
- state `settle`: 함수, store에 연결됨, 액션 2개

### 점검

| 수준 | 종류 | 내용 | 위치 |
|---|---|---|---|
| warn | 받는 곳 없는 액션 | order/CANCELED 을 발행하지만 받는 saga 와 reducer 가 없습니다 | createApiSaga.js:5 |
| warn | 받는 곳 없는 액션 | order/CANCEL_FAILED 을 발행하지만 받는 saga 와 reducer 가 없습니다 | createApiSaga.js:8 |
| warn | 받는 곳 없는 액션 | COMMON/ERROR 을 발행하지만 받는 saga 와 reducer 가 없습니다 | apiCall.js:8 |
| warn | 오류 처리 없는 서버 호출 | fetchList 의 GET /api/orders 이 실패하면 감시 saga 까지 중단될 수 있습니다 | http.js:3 |
| warn | 오류 처리 없는 서버 호출 | BaseSaga.list 의 GET /api/settle/list 이 실패하면 감시 saga 까지 중단될 수 있습니다 | http.js:3 |

### 그림으로 확인

- saga `handle ⟨get /orders/{r.id} order/setOne⟩`를 기준으로 **거슬러 올라가면** `COMMON/API` → `OrderPage`만 나옵니다. `SettlePage`가 나오면 갈래 추적이 안 되는 것입니다. (액션 `order/setOne`을 기준으로 하면 `SettlePage`도 나옵니다. 1.4.0의 알려진 한계입니다.)
- `SettlePage`에서 **내려가면** `GET /api/codes`와 `GET /api/settle/list`만 나오고 `/api/orders`는 나오지 않습니다.
