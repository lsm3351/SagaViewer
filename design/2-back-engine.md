# 2. 백엔드 분석 엔진 상세 설계

`DESIGN.md` 8장을 그대로 재현하기 위한 규칙입니다. **2.0의 순서대로 만들고, 단계마다 오른쪽 칸을 확인한 뒤 넘어가세요.** 외부 라이브러리를 쓰지 않습니다. 핵심은 두 가지입니다.

- **진입점에서 닿지 않는 메서드도 모두 분석합니다.** 진입점에서 닿은 것만 남기면 SQL을 부르는 코드가 있어도 "연결 없음"으로 나옵니다.
- **필드와 파라미터에 실제로 들어가는 빈을 스프링과 같은 순서로 고르고**, 그 정보가 지역 변수, 인자, 반환값을 거쳐도 유지되게 합니다.

## 2.0 만드는 순서와 뼈대

| 순서 | 만들 것 | 끝났는지 확인 |
|---|---|---|
| 1 | `parse.js` (2.1) | 최신 문법 예제에서 오류 0, 큰 실제 소스에서 파일이 통째로 빠지지 않음 |
| 2 | `sql.js` (2.2) | `5-cases-back.md`의 테이블 추출 표 |
| 3 | `spring.js`의 클래스, 타입, 식 (2.3) | 제네릭 상위 클래스의 `T`가 실제 타입으로 바뀜 |
| 4 | 매퍼와 SQL 등록 (2.6) | `Controller → Service → Mapper → SQL → 테이블` |
| 5 | `beans.js` (2.4) | `5-cases-back.md`의 주입 사례. 이어지지 **않아야** 하는 SQL도 확인 |
| 6 | 메서드 흐름과 재귀 방지 (2.5) | 문자열이 길어지는 재귀에서 3초 안에 끝남 |
| 7 | 진입점과 나머지 메서드 (2.7) | 진입점 없는 서비스의 SQL에도 부르는 곳이 나옴 |
| 8 | 배치 (2.8), 외부 호출과 메시지 (2.9) | `7-example-back.md`의 Job 표 |
| 9 | `dynamic.js`, `params.js` (2.6) | 조건을 켜고 끈 SQL 사례 |
| 10 | `model.js`, 프론트와 잇기 (2.10) | `7-example-back.md` 전체 |

내보내는 함수:

```
parse.js    parseJava(text)
sql.js      sqlTables(sql, entity)  sqlKind(sql)  readMapperXml  readBeansXml  flatten(body, frag, all)  readProps(path, text, out: Map)
beans.js    CALLBACK  isPart(타입 이름)  roleOf(메서드 이름)  roleOfType(타입 이름)
            class Beans(S) { list, byName, build, classOf, want, match, forType, forPart, pick, wired(c) → Map(필드 → 값), callbacks(c), report }
dynamic.js  parseDynamic(body, at, find)  render(nodes, on) → [{ s, n }]  lines  plain  eachNode  isDynamic  namesIn     // 화면에서도 쓴다
params.js   readConditions(S)  whereOf(sql)
shape.js    shape(sql) → { kind, blocks } | null  TOKEN     // 화면의 SQL 분석 창에서만 쓴다
paint.js    paint(segs, tables) → [글자, 조건 번호, 종류][]     // 화면에서 SQL 을 색칠할 때만 쓴다
comments.js detail.js outline.js   메서드를 문장마다 읽기. 8-service.md
spring.js   class Spring(files, 파일 번호 시작값) { load(onProgress), entries(), rest(), list, stmts, … }
model.js    analyzeBack(files, offset, onProgress) → back   linkApis(model)
```

읽는 순서(`load`): Java 파싱 → XML → 설정 파일 → 상하위 클래스 연결 → 엔티티 테이블 → XML의 SQL 등록 → `@MapperScan` → 빈 등록 → 매퍼 연결 → 조건 분석 → DB 구분 → `mark`.

실행 문맥 `x`는 `{ self 실제 클래스, own 코드가 있는 클래스, bind 제네릭, env 변수, steps, inst, rets, quiet, depth, en }`입니다. `quiet`면 값만 구하고 단계를 남기지 않습니다. 필드 초깃값, 생성자, 애너테이션 값, 값만 필요한 메서드에 씁니다.

메서드 하나를 부르는 과정:

```
call(o.n(args)):
  받는 쪽 r = ev(o);  args 를 모두 평가
  대상 메서드를 찾는다: 없음 → external(…)   있음 → project(…)

project:
  인터페이스 메서드이고 데이터 접근이면 SQL, 외부 호출 단계를 남기고 끝              // 2.6
  추상이면 targets = pick(r.t) 각각에서 메서드 찾기,  아니면 그 메서드 하나
  worth 한 대상이 없으면 람다 인자만 실행하고 반환 타입만 돌려준다                 // 2.5 mark
  works 도 throws 도 아니면 quiet 로 돌려 값만 얻는다
  하나면 { op: 'call', j },  여럿이면 { op: 'choice', impl, branches }
  반환 타입 = narrow(선언, joinT(실제로 돌려준 것들));  @Bean 이면 bean 이름과 called 를 단다

inst(클래스, 메서드, args, enum 상수):
  파라미터마다 값 = 문자열 후보, 클래스 리터럴, narrow(선언, 넘긴 타입).  구현이 하나로 정해지면 그 클래스로 바꾼다
  @Bean 메서드인데 넘긴 값이 없으면 want(애너테이션, 파라미터 이름) 으로 주입한다
  키가 같으면 그대로 돌려준다.  먼저 표에 넣고 본문을 실행한다
  @Bean 이면 돌려준 람다, 익명 클래스, 부품 객체를 이 안에서 실행한다
```

빈을 고르는 과정:

```
pick(t):
  t.only 있으면 그것
  구현 l = 추상이 아닌 하위 클래스 전부
  t.bean 있으면 이름이나 Qualifier 가 맞는 빈의 클래스.  있으면 그것
  l 이 하나 이하면 l
  제네릭 인자가 맞는 것 → 빈으로 등록된 것으로 줄인다
  t.hint(변수 이름)가 있으면 @Primary 하나 → 이름이 같은 빈 하나 (@Resource 면 순서를 바꿈)
  못 정하면 l 전부
```

## 2.1 Java 파서 `java/parse.js`

문장과 식의 글자 위치(`p`, `z`)와 주석을 처음부터 남기는 것이 좋습니다. Service 분석에서 씁니다(`8-service.md` 8.1). 호출이 무엇으로 이어졌는지의 기록(`S.notes`)도 같은 문서 8.2에 있습니다.

`parseJava(text)`는 `{ pkg, imports: [{ name, static, star }], types, errors, text }`를 돌려줍니다. 정규식 하나로 토큰을 나누고(공백과 주석은 버림) 재귀 하강으로 읽습니다. `>>`, `>>>`, `>=`는 `>` 토큰을 붙어 있는지 보고 식에서만 합칩니다.

| 마디 | 모양 |
|---|---|
| 타입 | `{ n 짧은 이름, q 적은 이름, a 제네릭 인자, dims 배열 차수 }`. `?`는 상한 또는 `Object` |
| 클래스 | `{ kind class·interface·enum·annotation·record, name, mods, annos, l, end, tparams, ext, impl, fields, methods, inner, enums }` |
| 필드 | `{ name, type, init, annos, mods, l }`. record는 구성 요소를 필드로 |
| 메서드 | `{ name, ret, params: [{ name, type, annos }], tparams, body, ctor, annos, mods, l, end, broken }` |
| 애너테이션 | `{ n, q, args: { 이름: 식 }, l }`. 이름이 없으면 `value` |
| 문장 `k` | `block if while for foreach return throw break expr yield try local multi`. `do`는 `while`로 |
| 식 `k` | `lit`(문자열, `ch`면 문자) `num bool null this super name field call new lambda mref bin un cond assign cast index arr instanceof classlit switch ctor` |

- 애너테이션 값의 `{…}`는 `arr`. enum 상수는 `{ name, args, body }`. 익명 클래스는 `new`의 `body`에 `이름$줄`인 클래스로 둡니다.
- 메서드 본문을 못 읽으면 그 메서드만 `broken`으로 두고 짝이 맞는 괄호까지 건너뜁니다. 멤버를 못 읽으면 그 멤버만 건너뜁니다. 오류 문구는 `N줄: '…' 가 필요한 곳에 '토큰'` 꼴입니다.
- 형 변환은 괄호 안이 타입으로 읽히고 다음 토큰이 이름, 글자, 숫자, `(`, `!`, `~`일 때만입니다.
- 텍스트 블록은 공통 들여쓰기를 뺍니다. `@interface`, record의 짧은 생성자, `sealed/permits`, `case A a when …`, `yield`를 읽습니다.

## 2.2 SQL과 설정 읽기 `java/sql.js`

- **테이블 뽑기** `sqlTables(sql, entity)`: 주석을 지우고 문자열을 `''`로, `extract trim substring overlay`의 괄호 안 `from`을 지우고, `${x}`는 `{동적}`, `#{x}`는 `?`로 바꿉니다. 쓰기는 `insert into`, `merge into`, `replace into`, `delete from`, `truncate table`, `update`(앞이 `for `, `key `, `then `이면 제외). 읽기는 `from` 뒤 쉼표 목록, `join`, `using`, `),` 뒤. 여기에 더해 낱말과 괄호를 차례로 읽으며 `from` 절이 이어지는 동안 **같은 깊이의 쉼표** 다음 낱말도 넣습니다(뒤가 `(`이면 함수라 뺌). 그래야 `A join B on …, C`와 `(…) x, C`의 `C`를 놓치지 않습니다. `from` 절은 `where group order having union minus intersect except connect start limit offset fetch for set when values select update returning window ;`에서 끝나고, 괄호를 닫으면 바깥 상태로 돌아갑니다. CTE 이름과 예약어(`select set values where dual on using when as only lateral unnest table left right inner outer cross full natural group order by nowait wait skip of the`)는 뺍니다. 이름은 엔티티면 그 테이블, 아니면 대문자로 바꿉니다. 소문자로 시작하는 `별칭.속성`(JPQL)은 엔티티를 모르면 뺍니다.
- **종류** `sqlKind`: 첫 낱말로 `select insert update delete merge replace truncate`, `with`는 `select`, `call { call begin declare`는 `call`. 아니면 `null`.
- **매퍼 XML**: `<mapper>`나 `<sqlMap>`의 `namespace`, `<sql>` 조각, `select insert update delete statement procedure`(`id databaseId resultMap resultType|resultClass parameterType|parameterClass`), `resultMap`의 `select`(`collection association case result discriminator`)와 `extends`, 안쪽 `resultMap`. 주석은 줄 수를 지키며 지웁니다. `statement`는 SQL 종류로, `procedure`는 `call`로 봅니다.
- **`<include>`**: 같은 파일 → `이름` 끝부분 → 다른 파일의 `namespace.id` → 끝 두 부분. `<property>` 값은 조각의 `${이름}`에 넣습니다. 9겹까지.
- **스프링 XML** `readBeansXml`: `<bean>`(안쪽 빈, `property`, `constructor-arg`, `p:이름`, `p:이름-ref`), `job > step > tasklet|chunk|listener|partition`(접두사 유무 모두, `commit-interval`, `parent`), `task:scheduled`, `mybatis:scan`.
- **설정 파일**: `.properties`와 들여쓰기로 읽는 `.yml`. 이름이 `pass secret token credential private api-key access-key username`을 담거나 `user`로 끝나면 **읽을 때 버립니다.** 이름이 짧은 파일(`application.yml`)을 먼저 읽고, 먼저 읽은 값을 씁니다.

## 2.3 클래스와 타입 `java/spring.js`

- 클래스 표: 전체 이름 → `{ fqn, name, node, unit, f 파일, outer, kind, abs, kids }`. `abs`는 인터페이스, 애너테이션, 추상 클래스입니다.
- `resolve(이름, 클래스)`: 바깥 클래스들과 그 안쪽(상속 포함) → import → 같은 패키지 → `*` import. 점이 있으면 전체 이름 → 첫 부분부터 차례로.
- `lin(타입)`: 자기부터 상위를 너비 우선으로 펴며 `{ c, n, a, bind }`를 만듭니다. 소스가 없는 상위도 `c` 없이 이름으로 남깁니다(`JpaRepository<Order, Long>` 등).
- `annoIn`: 애너테이션 이름이 같거나, 직접 만든 애너테이션에 그 애너테이션이 붙어 있으면(4겹까지) 찾습니다.
- 애너테이션 값과 `@Value`의 `${키:기본값}`은 설정 값으로 바꾸고, 없으면 `{키}`로 남깁니다.

**식의 값**은 `{ t 타입, v 가능한 문자열들, str, lit 클래스 리터럴, en enum 상수, lam 람다, cls 클래스 이름, ext 모르는 이름, called, par }`입니다. 타입 `t`에는 `bean`(지정한 빈 이름), `hint`(변수 이름), `byName`(`@Resource`), `only`(가능한 구현들)를 함께 싣습니다.

**`narrow(선언, 값)`**: 값의 타입이 더 자세하면 그것을 씁니다. 배열이면 선언 그대로. 선언이 `Object`나 타입 변수면 값. 같은 클래스면 선언에 빈 정보를 옮김. 값이 하위 타입이면 값. 선언이 소스에 없는 타입이고 값이 소스의 클래스면 값.

**`joinT(값들, 선언)`**: 삼항, `if/else` 대입, `switch` 식, 여러 `return`처럼 갈래마다 다른 빈이 담기면 가능한 구현을 모두 `only`에 모읍니다. `Job` 같은 부품 타입은 `bean`을 이름 배열로 둡니다. 첫 번째만 쓰면 틀린 결과가 나옵니다.

**문자열**: `+`, `+=`, `StringBuilder.append`, `concat`, `String.format`, `formatted`, `replace`, 대소문자 바꾸기를 실제로 계산합니다. 모르는 부분은 `{코드}`(40자)로 남깁니다. 조합이 `LIMIT.texts`를 넘으면 `{…}`를 붙이고, SQL로 보일 때만 한도로 알립니다.

**enum**: 상수의 필드 값은 생성자에 적은 값으로 구합니다. 생성자가 없으면(Lombok) 정적이 아니고 초깃값이 없는 필드에 순서대로 넣습니다. 어느 상수인지 모르면 모든 상수의 값입니다.

**소스에 없는 getter**(Lombok, record)는 같은 이름의 필드 값을 씁니다.

## 2.4 빈 등록과 주입 `java/beans.js`

### 등록

1. 클래스 애너테이션: `Controller RestController Service Repository Component Configuration ControllerAdvice RestControllerAdvice Mapper SpringBootApplication FeignClient`(합성 포함). 이름은 `value`, 없으면 첫 글자를 소문자로(앞 두 글자가 대문자면 그대로).
2. `@Bean` 메서드: 이름은 `value`/`name`의 모든 값, 없으면 메서드 이름. 만드는 클래스는 선언이 인터페이스면 **본문이 돌려주는 타입**으로 봅니다.
3. XML `<bean>`, XML의 `job`과 `step`.

`@Qualifier`, `@Named`의 값과, `@Qualifier`가 붙은 직접 만든 애너테이션(`@이름`)은 별칭으로 둡니다. `@Primary`도 기록합니다.

### 어떤 필드에 무엇이 들어가나

필드 애너테이션 → 생성자 → `@Autowired @Inject @Resource`가 붙은 setter → XML `property`, `constructor-arg` 순으로 봅니다. 생성자는 `@Autowired`가 붙은 것, 없으면 인자가 가장 많은 것을 **실제로 실행해** `this.x = 파라미터`를 기록합니다. 파라미터에는 그 자리의 `@Qualifier`와 **파라미터 이름**을 싣습니다. `super(x)`는 상위 생성자를 그 값으로 이어 실행합니다.

### 고르는 순서 `pick`

1. 가능한 구현이 이미 정해졌으면(`only`) 그대로
2. 지정한 이름(`@Qualifier`, `@Resource(name)`)과 맞는 빈
3. 제네릭 인자가 맞는 것
4. 빈으로 등록된 것만
5. `@Primary` → 변수 이름과 같은 빈 이름. `@Resource`면 이름이 먼저
6. 그래도 여럿이면 모두 `choice`

### 라이브러리가 대신 부르는 메서드

이런 타입의 객체를 소스가 없는 메서드에 넘기거나 `new Thread(객체)`처럼 넣으면 해당 메서드를 부른 것으로 잇습니다.

| 타입 | 메서드 |
|---|---|
| `Tasklet` / `ItemReader` / `ItemProcessor` / `ItemWriter` | `execute` / `read` / `process` / `write` |
| `ItemStreamReader`, `ItemStreamWriter`, `ItemStream…` | `read`/`write`와 `open update close` |
| `AbstractItemCountingItemStreamItemReader` / `AbstractPagingItemReader` | `doRead doOpen doClose` / `doReadPage` |
| `JobExecutionListener` / `StepExecutionListener` / `ChunkListener`(와 `…Support`) | `beforeJob afterJob` / `beforeStep afterStep` / `beforeChunk afterChunk afterChunkError` |
| `ItemReadListener ItemProcessListener ItemWriteListener SkipListener` | `before… after… on…Error`, `onSkipIn…` |
| `Partitioner` / `JobExecutionDecider` | `partition` / `decide` |
| `QuartzJobBean` / Quartz `Job` | `executeInternal` / `execute` |
| `Runnable Thread TimerTask` / `Callable` / `Supplier` / `Consumer BiConsumer` / `Function BiFunction` | `run` / `call` / `get` / `accept` / `apply` |
| `RowMapper` / `ResultSetExtractor` / `RowCallbackHandler` / `ResultHandler` | `mapRow` / `extractData` / `processRow` / `handleResult` |
| `TransactionCallback` / `TransactionCallbackWithoutResult` / `RetryCallback` / `RecursiveTask RecursiveAction` | `doInTransaction` / `doInTransactionWithoutResult` / `doWithRetry` / `compute` |

배치 부품이면 `@BeforeStep`, `@AfterJob`, `@OnReadError` 같은 애너테이션이 붙은 메서드도 봅니다.

## 2.5 호출 추적

### 메서드 흐름 키

`실제 클래스 # 선언 클래스 # 메서드 # 줄 # 순번 (인자 특징)`. 인자 특징은 알아낸 문자열들, 클래스 리터럴, enum 상수, 좁혀진 구현이나 빈 이름입니다. 후보가 하나로 정해지면 그 클래스로 바꿔 넣습니다. 그래서 `run(job)`처럼 빈을 넘기는 공통 메서드도 부르는 곳별로 나뉩니다.

- 같은 메서드가 400종류를 넘으면 타입으로는 더 나누지 않습니다.
- **재귀 방지**: 같은 메서드가 이미 두 번 쌓였고 넘기는 문자열이 계속 길어지면, 세 번째부터 문자열을 보지 않습니다. `flatten(경로 + "." + 이름)`에서 끝나지 않는 것을 막습니다.
- 익명 클래스가 바깥 변수를 찾을 때 서로를 가리키면 끝나지 않으므로 30단계까지만 봅니다.

### 들어갈 메서드 가리기 `mark`

SQL, 외부 호출, 메시지로 이어질 수 있는 메서드를 이름으로 먼저 표시합니다. 다음에서 시작해 부르는 쪽으로 넓힙니다.

- 매퍼, Repository, Feign, HTTP 인터페이스의 메서드 이름을 부르는 곳. Repository가 있으면 `save find delete remove count exists get query read stream search insert select update list page flush`로 시작하는 호출도
- 등록된 SQL 이름이나 SQL 문장이 든 문자열
- 파일에 이런 이름이 나오면 그 안의 모든 메서드: `SqlSession SqlMapClient JdbcTemplate JdbcClient DaoSupport Egov…DAO EntityManager JPAQueryFactory JpaRepository CrudRepository BaseMapper< ServiceImpl< IService< springframework.batch org.quartz JobLauncher JobOperator JobBuilder StepBuilder Tasklet ItemReader ItemWriter RestTemplate WebClient RestClient OkHttpClient HttpClient KafkaTemplate RabbitTemplate AmqpTemplate JmsTemplate StreamBridge SqsTemplate RocketMQTemplate EventPublisher publishEvent getBean(`

`throw`가 있는 빈의 메서드도 같은 식으로 표시합니다. 표시가 없으면 문자열, 추상 타입, enum, 함수형 타입을 돌려주거나 `StringBuilder`를 받을 때만 들어가 **값만 얻고 기록하지 않습니다.** 이때 구현이 3개를 넘으면 앞의 3개만 봅니다.

### 부르는 대상

1. 데이터 접근 인터페이스면 2.6절
2. 여러 인터페이스를 합친 저장소에서 직접 만든 구현이 있으면 그 구현
3. 추상 타입이면 `pick`. 하나면 `call`, 여럿이면 `choice`(`impl`: 인터페이스 이름)
4. 자기 메서드면 실제 클래스에서 먼저 찾고(재정의), `super.x()`는 상위부터
5. 못 찾으면 바깥 클래스 → `static` import → 소스가 없는 호출

`@Async`면 `async`, 같은 클래스의 `@Transactional` 메서드를 직접 부르면 `selfTx`를 표시합니다. 람다와 메서드 참조는 넘긴 자리에서 실행하고, `forEach map filter …`처럼 반복하는 메서드면 `항목마다 반복 (이름)`으로 묶습니다. 다른 클래스에서 만든 람다는 만든 곳의 문맥으로 실행합니다.

`@Bean` 메서드가 돌려준 람다, 익명 클래스, 부품 객체는 그 메서드 안에서 실행한 것으로 남깁니다.

## 2.6 SQL 찾기

| 방식 | 규칙 |
|---|---|
| 매퍼 인터페이스 | `@Mapper`(MapStruct의 것은 제외), `@MapperScan`·XML `scan` 범위(구현이 없는 인터페이스), `@Select` 등이 있는 인터페이스, XML namespace와 전체 이름이 같은 인터페이스 |
| 매퍼 메서드 → SQL | 애너테이션 → `전체이름.메서드`(상위 인터페이스 포함) → **짧은 이름이 같은 namespace**. 마지막 경우는 점검에 남김 |
| `@SelectProvider` 등 | 만드는 메서드의 `SELECT FROM JOIN … WHERE` 호출이나 문자열로 대강의 SQL을 만듦. 방식은 `코드로 만드는 SQL` |
| SQL 이름을 넘기는 호출 | 메서드 이름이 `select insert update delete merge list queryFor query execute batch call procedure getOne`로 시작하거나, 받는 쪽이 `SqlSession… SqlMapClient… Egov…DAO JdbcTemplate …DaoSupport`면 이름으로 찾음. **전체 이름이 정확히 같으면 메서드 이름과 관계없이** 연결(로그, 비교 메서드는 제외) |
| 이름의 앞부분이 없음 | 끝이 같은 SQL이 8개 이하면 모두 후보 |
| 이름 일부가 실행 중에 정해짐 | `{…}`를 아무 글자로 보고 맞는 SQL이 30개 이하면 모두 후보 |
| 코드 안의 SQL | 공백이 있고 `sqlKind`가 나오는 문자열 |
| `fromClause`, `setFromClause` | `select * from …`으로 읽음 |
| Spring Data | `Repository BaseMapper JpaSpecificationExecutor QuerydslPredicateExecutor`로 끝나는 상위. `@Query`면 그 문장, 아니면 이름으로 종류를 정하고 엔티티의 테이블 |
| MyBatis-Plus `ServiceImpl`, `IService` | `save remove update get list page count …`를 엔티티의 테이블로 |
| `EntityManager`, `Session`, QueryDSL의 `Q엔티티` | 엔티티의 테이블 |

엔티티의 테이블 이름은 `@Table(name)`, `@TableName`, `@Entity(name)`, 클래스 이름 순이고 뒤의 둘은 `ORDER_ITEM` 꼴로 바꿉니다.

SQL 정보: `{ id, name(짧은 namespace.id), kind, tables: [{ name, w, when }], text(6,000자), at, how, dollar, note(SQL 주석 200자), mapper, decl(인터페이스 위치), param, result, db, dyn, long, vals, bare, more, from, next, by, unused, seen }`

- 같은 ID가 여러 파일에 있으면(DB별 매퍼) 테이블을 합치고 나머지 문장은 `more`에 둡니다.
- `next`/`by`: `resultMap`의 `select`로 이어서 부르는 SQL. 부모가 쓰이면 자식도 쓰이는 것입니다.
- `seen`: 부르는 곳을 못 찾은 SQL의 짧은 이름이 나오는 자바 줄(10곳, 매퍼 선언 제외).
- `db`: `SqlSessionFactory`가 둘 이상일 때만. XML 위치가 `mapperLocations`와 맞는 것 → 매퍼 스캔의 `sqlSessionFactoryRef`/`TemplateRef`. 이름은 `DataSource` 빈입니다.

### 동적 SQL과 받는 값 `dynamic.js`, `params.js`

나무의 마디: `if`/`when`(`c` 조건), `else`(otherwise), `each`(`foreach`, `iterate`), `choose where set trim dynamic key(selectKey) bind`. 켜고 끌 수 있는 `if when else each`에는 나온 순서대로 번호 `n`을 붙입니다. iBATIS 조건은 `a == null`, `a 비어 있지 않음`, `a == '1'`, `파라미터 있음`처럼 읽기 쉬운 문장으로 바꿉니다.

되살리기: `where`는 내용이 있을 때만 `WHERE`를 붙이고 앞의 `and`/`or`를 하나 지웁니다. `set`은 앞뒤 쉼표, `trim`은 `prefixOverrides`/`suffixOverrides`를 지웁니다. `choose`는 켜진 첫 `when`, 없으면 `else`. `each`는 `(내용, …)` 꼴. `dynamic`은 첫 조건의 `prepend`를 지우고 자기 `prepend`를 붙입니다.

받는 값의 출처:

| 메서드 인자 | 표기 |
|---|---|
| 하나, `@Param` 없음, 객체 | `클래스.필드`(getter, 상속, 안쪽 객체 포함) |
| 하나, `Map` | `p 맵의 이름` |
| 하나, 단순 타입이나 목록 | 인자 이름 |
| `@Param`이나 여러 개 | `메서드(인자)`, 그 안의 속성은 `인자클래스.필드` |
| 인터페이스가 없고 `parameterType`만 | 그 클래스의 필드, 단순 타입이면 `넘긴 값` |

`foreach`의 항목과 `<bind>` 이름, `_`로 시작하는 이름, `arg0`/`param1`은 뺍니다. 소스에 없는 상위 클래스가 있거나 `Map`이면 없다고 단정하지 않습니다.

### SQL 한 문장의 짜임새 `shape.js`

"SQL 분석" 창이 지금 켜진 조건의 SQL을 넣어 부릅니다. 결과 모델에는 넣지 않습니다.

```
토큰: 주석(버림)  '문자열'  "이름"  `이름`  #{…} ${…} #x# $x$  낱말  숫자  (+)  <= >= <> != ||  그 밖의 한 글자.  괄호 깊이 d 를 단다
시작이 SELECT WITH INSERT UPDATE DELETE MERGE REPLACE 가 아니면 null
block(a, b, 제목):
  WITH 는 이름마다 block("WITH 이름") 을 부르고 나머지를 이어서.  전체가 괄호면 벗긴다
  UNION [ALL] MINUS EXCEPT INTERSECT 로 나뉘면 조각마다 block("N번째 조회")
  같은 깊이의 낱말로 절을 나눈다. CASE … END 안의 WHEN 은 절이 아니다. MERGE 의 WHEN 부터는 한 덩어리
  블록 = { title, kind, cols: [{ text, sub }], distinct, from, where, sets, group, having, order, start, connect, when, limit, hints }
  괄호 뒤가 SELECT 나 WITH 면 block("서브쿼리 N (자리, 별칭)"). 자리는 조회하는 값 안·테이블 자리·조건 안·바꾸는 값 안·묶은 조건 안·넣는 값
```

- `from`: `{ how, name, alias, on, using, sub, fn }`. `how`는 `FROM`, `,`, `LEFT JOIN`(`OUTER`는 뺌), `UPDATE`, `DELETE`, `INSERT`, `MERGE`, `USING`.
- `where`: `AND`로 나눈 조건 `{ text, refs, or, sub, join, always }`. `BETWEEN x AND y`와 `CASE` 안의 `AND`는 나누지 않습니다. 같은 깊이에 `OR`가 있으면 **나누지 않고 한 덩어리**로 둡니다. `refs`는 `별칭.`으로 가리킨 테이블, `join`은 두 테이블을 `=`로 잇는 조건, `always`는 `1 = 1`입니다.
- `sets`: UPDATE의 `칸 = 값`, INSERT의 칸과 값. `INSERT … SELECT`는 조회하는 값을 짝지웁니다.

살펴볼 곳(`hints`, 문구 그대로):

| 수준 | 조건 | 문구 |
|---|---|---|
| warn | UPDATE, DELETE에 `1 = 1`이 아닌 조건이 없음 | `WHERE 조건이 없어 테이블 전체를 수정합니다.` (삭제) |
| warn | 어느 조건으로도 첫 테이블과 이어지지 않는 테이블. `CROSS JOIN`, `DUAL`, 테이블 함수는 뺌. 별칭 없는 칸끼리 비교하는 조건이 있으면 말하지 않음 | `X 을(를) Y 와(과) 잇는 조건이 보이지 않습니다. 줄 수가 곱으로 늘어날 수 있습니다.` |
| info | LEFT JOIN한 테이블의 칸을 WHERE에서 비교. `IS NULL`, `NVL COALESCE IFNULL`, `(+)`, OR는 뺌 | `LEFT JOIN한 X 의 칸을 WHERE에서 비교합니다(조건). 짝이 없는 줄이 빠져 INNER JOIN과 같아질 수 있습니다.` |
| info | 비교하는 **왼쪽 칸**에 함수를 씌움. 값 쪽의 함수는 괜찮음 | `X 칸에 TO_CHAR() 를 씌워 비교합니다. 그 칸의 인덱스를 쓰지 못할 수 있습니다.` |
| info | `LIKE '%…`, `LIKE CONCAT('%'` | `앞에 %가 붙은 LIKE 입니다(조건). 인덱스를 쓰지 못할 수 있습니다.` |
| info | `NOT IN (SELECT` | `NOT IN 서브쿼리의 결과에 NULL이 있으면 한 줄도 나오지 않습니다. NOT EXISTS로 바꿀 수 있는지 보세요.` |
| info | `*`, `a.*`. `COUNT(*)`는 뺌 | `* 로 모든 칸을 조회합니다. 필요한 칸만 적으면 읽는 양이 줄어듭니다.` |
| info | 조회하는 값 안의 서브쿼리 | `조회하는 값 안에 서브쿼리가 있습니다. 결과 줄마다 실행될 수 있습니다.` |

씌운 함수로 보는 이름: `TO_CHAR TO_DATE TO_NUMBER SUBSTR SUBSTRING SUBSTRB NVL IFNULL COALESCE UPPER LOWER TRIM LTRIM RTRIM TRUNC DATE_FORMAT STR_TO_DATE CAST CONVERT DATE YEAR MONTH LEFT RIGHT REPLACE CONCAT ROUND ABS LPAD RPAD`.

### SQL 색칠 `paint.js`

`paint(segs, tables)`: `segs`는 `[글자, 조건 번호][]`, `tables`는 이 SQL이 다루는 테이블 이름(대문자). `[글자, 조건 번호, 종류][]`를 돌려줍니다. **글자를 이어 붙이면 넣은 것과 똑같아야** 합니다(복사와 짜임새 분석이 화면의 글자를 그대로 읽음). 조각을 모두 이은 뒤 `shape.js`의 `TOKEN`으로 나누므로, 문자열이나 주석이 조건의 경계에 걸쳐도 됩니다.

주석을 뺀 토큰마다 위에서부터 처음 맞는 것:

| 순서 | 조건 | 종류 |
|---|---|---|
| 1 | `'…'` | `s` 문자열 |
| 2 | `#{…}`, `${…}`, `#x#`, `$x$`, `?` | `v` 받는 값 |
| 3 | 숫자로 시작 | `n` 숫자 |
| 4 | `tables`에 있는 이름(앞이 `.`이면 `소유자.이름`으로) | `t` 테이블 |
| 5 | 낱말이 아님, `"이름"` | 없음 |
| 6 | `:` 바로 뒤의 낱말(`::`는 뺌). `:`까지 | `v` |
| 7 | 앞이 `.` | 뒤가 `(`이거나 `NEXTVAL CURRVAL` 따위면 `f`, 아니면 없음 |
| 8 | `LEFT RIGHT REPLACE INSERT TRUNCATE`에 `(`가 붙음 | `f` 함수 |
| 9 | 키워드 | `k` |
| 10 | `AS` 뒤의 타입 이름(`(`가 이어지거나 가까이에 `CAST`) | `k` |
| 11 | `SYSDATE SYSTIMESTAMP CURRENT_DATE CURRENT_TIME CURRENT_TIMESTAMP LOCALTIMESTAMP ROWNUM ROWID NEXTVAL CURRVAL` | `f` |
| 12 | 뒤가 `(`이고 앞이 `INTO WITH RECURSIVE`가 아님 | `f` |

- 키워드: `SELECT DISTINCT UNIQUE ALL FROM WHERE AND OR NOT IN EXISTS BETWEEN LIKE ILIKE RLIKE REGEXP ESCAPE IS NULL TRUE FALSE AS ON USING JOIN LEFT RIGHT FULL INNER OUTER CROSS NATURAL STRAIGHT_JOIN LATERAL UNION MINUS EXCEPT INTERSECT GROUP ORDER BY HAVING ASC DESC LIMIT OFFSET FETCH CASE WHEN THEN ELSE END INSERT INTO VALUES UPDATE SET DELETE MERGE MATCHED REPLACE RETURNING WITH RECURSIVE OVER PARTITION WITHIN UNBOUNDED PRECEDING FOLLOWING CONNECT PRIOR NOCYCLE SIBLINGS PIVOT UNPIVOT FOR NOWAIT ANY SOME CALL BEGIN DECLARE EXEC EXECUTE ELSIF LOOP TRUNCATE COMMIT ROLLBACK INTERVAL SEPARATOR COLLATE`.
- 칸 이름으로도 흔한 낱말은 **앞뒤 낱말이 맞을 때만** 키워드입니다(`START WITH`, `NULLS LAST`, `FETCH FIRST`, `ROWS ONLY`, `DUPLICATE KEY`, `CURRENT ROW`, `SKIP LOCKED` …): `START CURRENT ROW ROWS RANGE ONLY FIRST LAST NEXT NULLS KEEP KEY DUPLICATE IGNORE SKIP LOCKED WAIT TABLE CREATE DROP ALTER IF`.

## 2.7 진입점

| 종류 | id | 조건 |
|---|---|---|
| `http` | `GET /주소` | `@RequestMapping` 계열과 합성 애너테이션. 상위 클래스와 인터페이스의 매핑 포함. 메서드가 없으면 `ALL`. 앞에 `server.servlet.context-path` |
| `schedule` | `SCHEDULE 클래스.메서드` | `@Scheduled`(메모 `cron …`), XML `task:scheduled`, `MethodInvokingJobDetailFactoryBean` |
| `job` | `JOB 빈이름` | `Job`을 돌려주는 `@Bean`, XML `job` |
| `batch` | `BATCH 클래스.메서드`, `RUNNER 이름` | `Tasklet QuartzJobBean Job ItemReader ItemProcessor ItemWriter CommandLineRunner ApplicationRunner`. **다른 곳에서 불리면 진입점에서 뺌** |
| `init` | `시작 클래스.메서드`, `MAIN 클래스` | `@PostConstruct`, `afterPropertiesSet`, `SmartLifecycle.start`, `contextInitialized`, `main`. SQL이나 외부 호출이 있을 때만 |
| `message` | `KAFKA 이름`, `RABBIT`, `JMS`, `MSG`, `EVENT 클래스` | `@KafkaListener @RabbitListener @JmsListener @SqsListener @EventListener @TransactionalEventListener`, `ApplicationListener`. `topics`에 넣음 |
| `common` | `필터 …`, `인터셉터 …`, `AOP …`, `예외 …` | `Filter`류, `HandlerInterceptor`류, `@Aspect`, `@ExceptionHandler` |

`@Controller`가 `String`이나 `ModelAndView`를 돌려주면 그 문자열을 `view`에 넣습니다. 그다음 `rest()`가 아직 분석하지 않은 메서드 중 `works`인 것을 모두 분석합니다. 추상 클래스의 메서드는 첫 하위 클래스로 실행합니다. 여기서만 닿는 메서드는 `loose: true`입니다.

## 2.8 배치

- `.reader(x)`, `.writer(x)` 같은 메서드 이름이 역할이 됩니다: `tasklet` → `Tasklet`, `reader` → `읽기`, `processor` → `가공`, `writer` → `쓰기`, `listener` → `리스너`, `partitioner` → `분할`, `decider` → `분기`. `@Bean`이 돌려주는 타입으로도 정합니다(`Job Step Flow …`).
- 넘긴 값이 `Job Step Flow Tasklet ItemReader …` 타입의 필드나 파라미터면 빈을 찾아 잇습니다. 순서는 지정한 이름 → 변수 이름 → `@Primary` → 제네릭 인자. 여럿이면 모두 `choice`.
- `jobLauncher.run(job, …)`도 같은 규칙입니다. `Map<String, Job>`에서 꺼내거나 이름이 실행 중에 정해지면 등록된 모든 Job이 후보입니다. `getJob("이름")`은 그 이름의 Job입니다.
- `new JobBuilder("이름")`, `jobBuilderFactory.get("이름")`은 `title`, `chunk(100)`은 `note: "100건씩 처리"`.
- `queryId`, `setStatementId`에 적은 SQL 이름은 2.6절 규칙으로 이어집니다. `RepositoryItemReader`는 `repository`와 `methodName`을 잇습니다.
- `structure.jobs`: `{ id, j, at, steps: [{ j, note, parts: [{ role, j }] }] }`. Step에서 3단계 안의 부품을 모읍니다.

## 2.9 외부 호출과 메시지

- `RestTemplate` 등: `getFor postFor patchFor put delete exchange execute headFor`. 메서드는 이름이나 `HttpMethod.X`.
- `WebClient`, `RestClient`: `baseUrl`/`create` → `get()`·`post()` → `uri()`를 이어서 봅니다.
- Feign: `url` 또는 `{이름}` + `path` + 메서드 매핑. `@HttpExchange` 계열도 같습니다(`HTTP Interface`).
- `publishEvent(new X())` → `EVENT X`. `KafkaTemplate RabbitTemplate …`의 `send convertAndSend …`는 첫 문자열, 받는 곳이 없으면 두 번째 문자열.
- 주소를 모르면 `(주소 미확인)`과 미확인 `주소가 실행 중에 정해짐`.

## 2.10 결과 정리 `java/model.js`

- 단계가 같은 메서드 흐름을 최대 6번 합칩니다. 흐름이 여럿 남으면 이름에 `(문자열 인자)`(50자)를 붙입니다.
- `sql ext publish`로 이어지거나, 빈에서 예외를 던지거나, 배치 역할이 있는 메서드만 남깁니다. 갈래가 하나만 남은 `choice`는 풉니다.
- 층: `@RestController @Controller` → `controller`, `@Repository`나 `…Dao …DAO …Repository(Impl)` → `dao`, `@Service`나 `…Service(Impl)` → `service`, 다른 빈 → `component`, 나머지 `class`.
- 모듈: 빈 패키지의 공통 앞부분을 떼고, 계층 이름(`web api rest controller service impl dao repository mapper entity domain dto vo model config common adapter … batch job util …`)을 건너뛴 첫 부분. 없으면 클래스 이름에서 끝말을 뗀 것.
- `inject`: 클래스 → `[{ field, type, q, how, to, n, many, miss, at }]`. `how`는 `Autowired Resource Inject`, `생성자·setter`, `생성자(Lombok)`.
- `structure`: `layers access bases multi common jobs mappers dbs tx modules classes`. `mappers`는 `{ name, at, xml, ns, methods, linked, missing, used, db }`.

### 프론트와 잇기 `linkApis`

주소를 `/`로 나누고 `{ * :`가 든 조각은 `*`로 봅니다. 프론트 주소는 `https://호스트`, 맨 앞의 `{…}`를 떼고 비교합니다.

1. 조각 수가 같고 모두 맞음. 고정된 조각이 가장 많이 맞는 것
2. 백엔드 주소(context-path 제외)가 프론트 주소의 뒷부분과 같음(고정 조각 2개 이상). `guess`
3. 프론트 주소가 백엔드 주소의 뒷부분과 같음. 최대 5개, `guess`

### 점검 문구

| 수준 | 종류 | 조건 |
|---|---|---|
| warn | 중복된 API 주소 | 같은 id를 두 클래스가 처리 |
| warn | 적용되지 않는 트랜잭션 | 같은 클래스에서 직접 부름(부르는 쪽에 트랜잭션이 없거나 `REQUIRES_NEW`), 또는 `private` |
| warn | 트랜잭션 없는 여러 건 쓰기 | API에서 트랜잭션 밖의 쓰기 SQL이 2개 이상. `@Transactional`을 쓰는 프로젝트만. 갈라져 하나만 실행되는 것은 뺌(`8-service.md`) |
| warn | Service 분석의 경고 | 되돌리지 않는 예외, 요청끼리 섞일 수 있는 필드 등. `8-service.md` 8.6 |
| warn | 연결된 SQL 이 없는 매퍼 메서드 | 매퍼인데 SQL이 없음 |
| warn | @Qualifier 로 지정한 빈이 없음 | 이름과 맞는 빈이 없음 |
| warn | 조건이 비면 전체를 바꾸는 SQL | 모든 조건을 끄면 WHERE가 없거나 `1=1`뿐인 수정, 삭제 |
| warn | 한 글자를 문자로 비교하는 조건 | `x == 'Y'`인데 `x`가 `char`가 아님 |
| warn | SQL 에 쓴 이름이 받는 값에 없음 | 받는 클래스가 모두 소스에 있을 때만 |
| warn | 분석 한도 초과 | |
| info | 반복문 안의 조회 | 반복 안에서 조회 SQL에 닿음 |
| info | 매퍼와 XML 의 namespace 가 다름 | 짧은 이름으로 이은 경우 |
| info | 주입할 빈이 여러 개 | 이름으로도 정해지지 않음 |
| info | WHERE 없는 수정, 삭제 | 조건 없이 항상 전체 |
| info | 빈 목록이면 깨지는 SQL | `IN (` 바로 뒤의 반복이고 목록을 확인하는 바깥 조건이 없음 |
| info | 값을 그대로 넣는 SQL | `${ }`나 `$x$` |
| info | 부르는 곳을 찾지 못한 SQL | 다른 SQL 점검은 하지 않음 |
| info | 받는 곳 없는 메시지, 프론트에서 부르지 않는 API | |

`<tx:advice`, `<aop:advisor`, `TransactionInterceptor`가 있으면 트랜잭션 점검을 하지 않습니다.

미확인 종류는 `impl sql url bean event reflect limit`이고 문구는 `X 의 구현 클래스를 찾지 못함`, `'X' 에 해당하는 SQL 을 찾지 못함`, `SQL 이름이나 문장이 실행 중에 정해짐`, `주소가 실행 중에 정해짐`, `'X' 이름의 빈을 찾지 못함`, `빈 이름이 실행 중에 정해짐`, `이벤트 타입을 추적하지 못함`, `리플렉션으로 부르는 메서드라 대상을 알 수 없음`입니다. 공통 DAO 자체를 진입점 없이 분석할 때 SQL 이름이 파라미터에서 오면 남기지 않습니다.
