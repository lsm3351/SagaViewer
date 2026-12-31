# 5-2. 백엔드 사례 모음 (입력 → 기대 결과)

만들면서 하나씩 테스트로 옮기는 목록입니다. **결과는 1.4.0 엔진이 실제로 낸 것**이므로 다르면 새로 만든 쪽을 고칩니다. 이어져야 할 것만큼 **이어지면 안 되는 것**이 중요합니다. 적히지 않은 SQL이 더 나와도 틀린 것입니다.

- 자바 파일은 모두 `package a;`이고 한 클래스가 한 파일입니다. XML은 `src/main/resources` 아래입니다.
- `기본`이라고 적힌 사례에는 아래 세 개가, `결제`라고 적힌 사례에는 그다음 세 개까지 함께 들어 있습니다.
- 모든 사례에서 내부 오류와 파싱 오류가 없어야 합니다.

**기본**

```java
@Mapper public interface OrderMapper { List<Order> selectList(Order o); int updateOrder(Order o); int insertHist(Order o); }
```
```xml
<!-- mapper/OrderMapper.xml -->
<mapper namespace="a.OrderMapper">
<select id="selectList">select * from TB_ORDER</select>
<update id="updateOrder">update TB_ORDER set x = 1 where id = 1</update>
<insert id="insertHist">insert into TB_HIST values (1)</insert>
</mapper>
```
```java
@Mapper public interface EtcMapper { @Select("select 1 from TB_ETC") int etc(); }
```

**결제**

```java
public interface Pay { Object pay(); }
```
```java
@Service("cardPay") public class CardPay implements Pay { @Autowired OrderMapper m; public Object pay() { return m.selectList(null); } }
```
```java
@Service("pointPay") public class PointPay implements Pay { @Autowired EtcMapper m; public Object pay() { return m.etc(); } }
```

## 매퍼와 SQL

### 진입점이 없는 서비스 (기본)

진입점이 없어도 SQL 에서 부르는 메서드를 찾을 수 있어야 합니다.

```java
@Service public class S { @Autowired OrderMapper m; public Object run() { return m.selectList(null); } }
```

- 진입점 없음: S.run → OrderMapper.selectList

### XML namespace 가 인터페이스와 다름

이어 주되 점검에 남깁니다.

```xml
<!-- mapper/OrderMapper.xml -->
<mapper namespace="OrderMapper">
<select id="selectList">select * from TB_ORDER</select>
</mapper>
```
```java
@RestController public class C { @Autowired OrderMapper m; @GetMapping("/x") public Object x(String k) { return m.selectList(null); } }
```

위 "기본"의 `OrderMapper` 인터페이스만 함께 둡니다.

- `GET /x` → OrderMapper.selectList
- 점검: 매퍼와 XML 의 namespace 가 다름

### resultMap 의 이어서 조회

```xml
<!-- mapper/OrderMapper.xml -->
<mapper namespace="a.OrderMapper">
<resultMap id="rm" type="Order"><collection property="items" column="id" select="selectItems"/></resultMap>
<select id="selectList" resultMap="rm">select * from TB_ORDER</select>
<select id="selectItems">select * from TB_ITEM</select>
</mapper>
```
```java
@RestController public class C { @Autowired OrderMapper m; @GetMapping("/x") public Object x(String k) { return m.selectList(null); } }
```

위 "기본"의 `OrderMapper` 인터페이스만 함께 둡니다.

- `GET /x` → OrderMapper.selectList, OrderMapper.selectItems

### 제네릭 공통 서비스의 getMapper()

추상 메서드가 돌려주는 매퍼의 실제 타입을 따라갑니다.

```java
public interface BaseMapper2<T> { List<T> selectList(T o); }
```
```java
@Mapper public interface OrderMapper extends BaseMapper2<Order> { }
```
```java
public abstract class BaseService<T> { protected abstract BaseMapper2<T> getMapper(); public List<T> list(T p) { return getMapper().selectList(p); } }
```
```java
@Service public class OrderService extends BaseService<Order> { @Autowired OrderMapper m; protected BaseMapper2<Order> getMapper() { return m; } }
```
```java
@RestController public class C { @Autowired OrderService s; @GetMapping("/x") public Object x(String k) { return s.list(null); } }
```

위 "기본"의 XML만 함께 둡니다.

- `GET /x` → OrderMapper.selectList

### 소스가 없는 공통 DAO 에 SQL ID 전달

메서드 이름이 getList 라도 전체 ID 가 맞으면 잇습니다.

```java
@RestController public class C { @Autowired CommonDao dao; @GetMapping("/x") public Object x(String k) { return dao.getList("a.OrderMapper.selectList", null); } }
```

위 "기본"의 XML만 함께 둡니다.

- `GET /x` → OrderMapper.selectList

### enum 에 담은 SQL ID

```java
public enum Q { LIST("a.OrderMapper.selectList"), UPD("a.OrderMapper.updateOrder"); private final String id; Q(String id) { this.id = id; } public String getId() { return id; } }
```
```java
@RestController public class C { @Autowired SqlSession s; @GetMapping("/x") public Object x(String k) { return s.selectList(Q.LIST.getId()); } }
```

위 "기본"의 XML만 함께 둡니다.

- `GET /x` → OrderMapper.selectList

### 일부가 실행 중에 정해지는 SQL ID

other 는 이어지면 안 됩니다.

```xml
<!-- mapper/ord.xml -->
<mapper namespace="ord">
<select id="selectCardList">select 1 from A1</select>
<select id="selectPointList">select 1 from A2</select>
<select id="other">select 1 from A3</select>
</mapper>
```
```java
@RestController public class C { @Autowired SqlSession s; @GetMapping("/x") public Object x(String k) { return s.selectList("ord.select" + k + "List"); } }
```

- `GET /x` → ord.selectCardList, ord.selectPointList

### Spring Data 의 직접 만든 구현

```java
public interface RepoCustom { Object find1(); }
```
```java
@Repository public class RepoImpl implements RepoCustom { @Autowired SqlSession s; public Object find1() { return s.selectList("a.OrderMapper.selectList"); } }
```
```java
public interface Repo extends JpaRepository<Order, Long>, RepoCustom { }
```
```java
@RestController public class C { @Autowired Repo r; @GetMapping("/x") public Object x(String k) { return r.find1(); } }
```

위 "기본"의 XML만 함께 둡니다.

- `GET /x` → OrderMapper.selectList

## 빈 주입

### 필드 @Qualifier (기본 + 결제)

`@Qualifier(상수)`, 클래스에 붙은 `@Qualifier`, 직접 만든 Qualifier 애너테이션, `@Resource(name)`도 같습니다.

```java
@RestController public class C { @Autowired @Qualifier("cardPay") private Pay p; @GetMapping("/x") public Object x(String k) { return p.pay(); } }
```

- `GET /x` → OrderMapper.selectList
- 진입점 없음: PointPay.pay → EtcMapper.etc

### 생성자 파라미터의 @Qualifier (기본 + 결제)

필드 이름이 달라도 됩니다. setter 에 붙은 것도 같습니다.

```java
@RestController public class C { private final Pay p; public C(@Qualifier("cardPay") Pay target) { this.p = target; } @GetMapping("/x") public Object x() { return p.pay(); } }
```

- `GET /x` → OrderMapper.selectList
- 진입점 없음: PointPay.pay → EtcMapper.etc

### 파라미터 이름으로 선택 (기본 + 결제)

```java
@RestController public class C { private final Pay p; public C(Pay pointPay) { this.p = pointPay; } @GetMapping("/x") public Object x() { return p.pay(); } }
```

- `GET /x` → EtcMapper.etc
- 진입점 없음: CardPay.pay → OrderMapper.selectList

### 상위 생성자로 넘긴 빈 (기본 + 결제)

```java
public abstract class BaseC { private final Pay pay; protected BaseC(Pay p) { this.pay = p; } protected Object go() { return pay.pay(); } }
```
```java
@RestController public class C extends BaseC { public C(@Qualifier("pointPay") Pay z) { super(z); } @GetMapping("/x") public Object x() { return go(); } }
```

- `GET /x` → EtcMapper.etc
- 진입점 없음: CardPay.pay → OrderMapper.selectList

### 지역 변수와 인자를 거침 (기본 + 결제)

```java
@RestController public class C { @Autowired @Qualifier("cardPay") private Pay p; @GetMapping("/x") public Object x() { Pay t = p; return h(t); } private Object h(Pay q) { return q.pay(); } }
```

- `GET /x` → OrderMapper.selectList
- 진입점 없음: PointPay.pay → EtcMapper.etc

### @Bean 이 돌려주는 인터페이스 (기본)

본문에서 new 하는 클래스를 봅니다.

```java
public interface Pay { Object pay(); }
```
```java
public class CardPay implements Pay { OrderMapper m; public CardPay(OrderMapper m) { this.m = m; } public Object pay() { return m.selectList(null); } }
```
```java
public class PointPay implements Pay { EtcMapper m; public PointPay(EtcMapper m) { this.m = m; } public Object pay() { return m.etc(); } }
```
```java
@Configuration public class Cfg { @Bean("card") public Pay a1(OrderMapper m) { return new CardPay(m); } @Bean public Pay point(EtcMapper m) { return new PointPay(m); } }
```
```java
@RestController public class C { @Autowired @Qualifier("card") private Pay p; @GetMapping("/x") public Object x(String k) { return p.pay(); } }
```

- `GET /x` → OrderMapper.selectList
- 진입점 없음: PointPay.pay → EtcMapper.etc

### 상황에 따라 고름 (기본 + 결제)

첫 번째 것만 이으면 틀립니다. 삼항, `if/else` 대입, `switch` 식도 같습니다.

```java
@Component public class PF { @Autowired @Qualifier("cardPay") Pay c; @Autowired @Qualifier("pointPay") Pay p; public Pay of(String k) { if ("c".equals(k)) return c; return p; } }
```
```java
@RestController public class C { @Autowired PF f; @GetMapping("/x") public Object x(String k) { return f.of(k).pay(); } }
```

- `GET /x` → OrderMapper.selectList, EtcMapper.etc

### 다시 대입하면 마지막 것만 (기본 + 결제)

```java
@RestController public class C { @Autowired @Qualifier("cardPay") Pay c; @Autowired @Qualifier("pointPay") Pay p; @GetMapping("/x") public Object x(String k) { Pay q = c; q = p; return q.pay(); } }
```

- `GET /x` → EtcMapper.etc
- 진입점 없음: CardPay.pay → OrderMapper.selectList

### XML property 로 주입 (기본 + 결제)

```java
public class Old { private Pay pay; public void setPay(Pay p) { this.pay = p; } public Object go() { return pay.pay(); } }
```
```xml
<!-- ctx.xml -->
<beans><bean id="old" class="a.Old"><property name="pay" ref="pointPay"/></bean></beans>
```
```java
@RestController public class C { @Autowired Old old; @GetMapping("/x") public Object x(String k) { return old.go(); } }
```

- `GET /x` → EtcMapper.etc
- 진입점 없음: CardPay.pay → OrderMapper.selectList

### 없는 이름을 지정 (기본 + 결제)

```java
@RestController public class C { @Autowired @Qualifier("nope") private Pay p; @GetMapping("/x") public Object x(String k) { return p.pay(); } }
```

- `GET /x` → EtcMapper.etc, OrderMapper.selectList
- 점검: @Qualifier 로 지정한 빈이 없음

## 배치

### Step 을 @Qualifier 로 주입 (기본)

bStep 의 SQL 은 이 Job 에 이어지면 안 됩니다.

```java
@Configuration @RequiredArgsConstructor public class Cfg { final OrderMapper m; final EtcMapper e; @Bean public Job aJob(JobRepository r, @Qualifier("aStep") Step s) { return new JobBuilder("aJob", r).start(s).build(); } @Bean public Step aStep(JobRepository r) { return new StepBuilder("aStep", r).tasklet((c, x) -> { m.updateOrder(null); return null; }, null).build(); } @Bean public Step bStep(JobRepository r) { return new StepBuilder("bStep", r).tasklet((c, x) -> { e.etc(); return null; }, null).build(); } }
```

- `JOB aJob` → OrderMapper.updateOrder
- JOB aJob: Cfg.aStep

### 읽기와 쓰기 (기본)

queryId 와 statementId, 클래스 Writer

```java
@Component public class W implements ItemWriter<Order> { @Autowired OrderMapper m; public void write(List<? extends Order> l) { m.updateOrder(null); } }
```
```java
@Configuration @RequiredArgsConstructor public class Cfg { final OrderMapper m; final EtcMapper e; @Bean public Job aJob(JobRepository r, Step s1) { return new JobBuilder("a", r).start(s1).build(); } @Bean public Step s1(JobRepository r, W w) { return new StepBuilder("s1", r).<Order, Order>chunk(100, null).reader(rd()).writer(w).build(); } @Bean public MyBatisPagingItemReader<Order> rd() { return new MyBatisPagingItemReaderBuilder<Order>().queryId("a.OrderMapper.selectList").build(); } }
```

- `JOB aJob` → OrderMapper.selectList, OrderMapper.updateOrder
- JOB aJob: Cfg.s1(100건씩 처리) [읽기 Cfg.rd, 쓰기 W.write]

### CompositeItemWriter 와 람다, 익명 클래스 (기본)

```java
@Configuration @RequiredArgsConstructor public class Cfg { final OrderMapper m; final EtcMapper e; @Bean public Job aJob(JobRepository r) { return new JobBuilder("a", r).start(s1(r)).build(); } @Bean public Step s1(JobRepository r) { return new StepBuilder("s1", r).<Order, Order>chunk(10, null).writer(cw()).build(); } @Bean public CompositeItemWriter<Order> cw() { CompositeItemWriter<Order> w = new CompositeItemWriter<>(); w.setDelegates(Arrays.asList(w1(), w2())); return w; } @Bean public ItemWriter<Order> w1() { return l -> l.forEach(m::updateOrder); } @Bean public ItemWriter<Order> w2() { return new ItemWriter<Order>() { public void write(Chunk<? extends Order> c) { m.insertHist(null); } }; } }
```

- `JOB aJob` → OrderMapper.updateOrder, OrderMapper.insertHist
- JOB aJob: Cfg.s1(10건씩 처리) [쓰기 Cfg.cw]

### JobLauncher 에 @Qualifier Job (기본)

`GET /x` 는 bJob 의 SQL 만 가져야 합니다.

```java
@Configuration @RequiredArgsConstructor public class Cfg { final OrderMapper m; final EtcMapper e; @Bean public Job aJob(JobRepository r) { return new JobBuilder("a", r).start(s1(r)).build(); } @Bean public Job bJob(JobRepository r) { return new JobBuilder("b", r).start(s2(r)).build(); } @Bean public Step s1(JobRepository r) { return new StepBuilder("s1", r).tasklet((c, x) -> { m.updateOrder(null); return null; }, null).build(); } @Bean public Step s2(JobRepository r) { return new StepBuilder("s2", r).tasklet((c, x) -> { e.etc(); return null; }, null).build(); } }
```
```java
@RestController public class C { @Autowired JobLauncher l; @Autowired @Qualifier("bJob") Job job; @GetMapping("/x") public Object x(String k) { l.run(job, null); return null; } }
```

- `GET /x` → EtcMapper.etc
- `JOB aJob` → OrderMapper.updateOrder
- `JOB bJob` → EtcMapper.etc
- JOB aJob: Cfg.s1
- JOB bJob: Cfg.s2

### Map<String, Job> 에서 골라 실행 (기본)

등록된 모든 Job 이 후보입니다.

```java
@Configuration @RequiredArgsConstructor public class Cfg { final OrderMapper m; final EtcMapper e; @Bean public Job aJob(JobRepository r) { return new JobBuilder("a", r).start(s1(r)).build(); } @Bean public Job bJob(JobRepository r) { return new JobBuilder("b", r).start(s2(r)).build(); } @Bean public Step s1(JobRepository r) { return new StepBuilder("s1", r).tasklet((c, x) -> { m.updateOrder(null); return null; }, null).build(); } @Bean public Step s2(JobRepository r) { return new StepBuilder("s2", r).tasklet((c, x) -> { e.etc(); return null; }, null).build(); } }
```
```java
@RestController public class C { @Autowired JobLauncher l; @Autowired Map<String, Job> jobs; @GetMapping("/x") public Object x(String k) { l.run(jobs.get(k), null); return null; } }
```

- `GET /x` → OrderMapper.updateOrder, EtcMapper.etc
- `JOB aJob` → OrderMapper.updateOrder
- `JOB bJob` → EtcMapper.etc
- JOB aJob: Cfg.s1
- JOB bJob: Cfg.s2

### Job 을 받는 공통 실행기 (기본)

부르는 곳이 넘긴 Job 으로 나뉘어야 합니다.

```java
@Configuration @RequiredArgsConstructor public class Cfg { final OrderMapper m; final EtcMapper e; @Bean public Job aJob(JobRepository r) { return new JobBuilder("a", r).start(s1(r)).build(); } @Bean public Job bJob(JobRepository r) { return new JobBuilder("b", r).start(s2(r)).build(); } @Bean public Step s1(JobRepository r) { return new StepBuilder("s1", r).tasklet((c, x) -> { m.updateOrder(null); return null; }, null).build(); } @Bean public Step s2(JobRepository r) { return new StepBuilder("s2", r).tasklet((c, x) -> { e.etc(); return null; }, null).build(); } }
```
```java
@Component public class Runner1 { @Autowired JobLauncher l; public void run(Job job) { l.run(job, null); } }
```
```java
@RestController public class C { @Autowired Runner1 r; @Autowired @Qualifier("aJob") Job job; @GetMapping("/x") public Object x(String k) { r.run(job); return null; } }
```

- `GET /x` → OrderMapper.updateOrder
- `JOB aJob` → OrderMapper.updateOrder
- `JOB bJob` → EtcMapper.etc
- JOB aJob: Cfg.s1
- JOB bJob: Cfg.s2

### XML 로 만든 Job (기본)

```java
@Component("t1") public class T1 implements Tasklet { @Autowired OrderMapper m; public RepeatStatus execute(StepContribution c, ChunkContext x) { m.updateOrder(null); return null; } }
```
```xml
<!-- job.xml -->
<beans><batch:job id="xj"><batch:step id="s1"><batch:tasklet ref="t1"/></batch:step></batch:job></beans>
```

- `JOB xj` → OrderMapper.updateOrder
- JOB xj: job.xml.s1 [Tasklet T1.execute]

## 그 밖의 부르는 방식

### Runnable 클래스와 스레드 풀 (기본)

```java
public class Wk implements Runnable { OrderMapper m; Wk(OrderMapper m) { this.m = m; } public void run() { m.updateOrder(null); } }
```
```java
@RestController public class C { @Autowired OrderMapper m; @Autowired ExecutorService ex; @GetMapping("/x") public Object x(String k) { ex.submit(new Wk(m)); return null; } }
```

- `GET /x` → OrderMapper.updateOrder

### 이벤트 (기본)

```java
public class Ev { }
```
```java
@Component public class L { @Autowired OrderMapper m; @TransactionalEventListener public void on(Ev e) { m.insertHist(null); } }
```
```java
@RestController public class C { @Autowired ApplicationEventPublisher pub; @GetMapping("/x") public Object x(String k) { pub.publishEvent(new Ev()); return null; } }
```

- `GET /x` → OrderMapper.insertHist

### 문자열이 길어지는 재귀 (기본)

1초 안에 끝나야 합니다.

```java
@Service public class S { @Autowired OrderMapper m; public void flat(String p, Map<String, Object> v) { for (String k : v.keySet()) { flat(p + "." + k, null); flat(p + "[" + k + "]", null); } m.updateOrder(null); } }
```

- 진입점 없음: S.flat → OrderMapper.updateOrder / S.flat({p}.{k}) → OrderMapper.updateOrder

## 테이블 추출 `sqlTables`

`*`는 쓰기입니다.

| SQL | 결과 |
|---|---|
| `select a from T1 a, S.T2 b where x in (select 1 from t3) for update nowait` | T1, S.T2, T3 |
| `insert into A select * from B left outer join C on 1=1 -- from D` | A*, B, C |
| `with x as (select 1 from A), y as (select 1 from x) select trim(both ' ' from q) from y` | A |
| `update A set b=1 on duplicate key update c=2` | A* |
| `delete from A where id in (select id from dual)` | A* |
| `select a from A a join B b on a.x = b.x, C c where 1=1 order by p, q` | A, B, C |
| `select nvl(a, b), c from (select 1 from D) x, C c, table(fn(1, 2)) t limit 1, 10` | D, C |
| `insert into T (a, b) select x, y from A join B on nvl(x, y) = 1 on duplicate key update a = 1, b = 2` | T*, A, B |
| `update T set a = 1, b = (select 1 from A join B using (x, y), C), c = 3` | T*, A, B, C |
| `with r as (select 1 from A) select (select 1 from D), e from B join C on 1=1, r union select p, q from E` | A, D, B, E, C |

`SELECT 1 FROM TB_A a JOIN TB_B b ON b.ID = a.ID <if test="n != null">, TB_C c</if> WHERE 1 = 1`에서 `TB_C`는 조건 `n != null`일 때만 쓰는 테이블입니다. 조각만 봐서는 테이블인지 알 수 없으므로, 그 조건만 껐을 때 사라지는지로 가립니다.

## 동적 SQL `parseDynamic` → `render` → `plain`

공백은 하나로 줄여 비교합니다.

| 입력 | 켠 조건 | 결과 |
|---|---|---|
| `SELECT 1 FROM T <where><if test="a != null">AND A = #{a}</if> <if test="b != null">OR B = #{b}</if></where>` | 모두 | `SELECT 1 FROM T WHERE A = #{a} OR B = #{b}` |
| 같음 | `b != null` | `SELECT 1 FROM T WHERE B = #{b}` |
| 같음 | 없음 | `SELECT 1 FROM T` |
| `<choose><when test="a">A</when><when test="b">B<if test="c"> C</if></when><otherwise>D</otherwise></choose>` | 모두 / `b` / `b, c` / 없음 / `c` | `A` / `B` / `B C` / `D` / `D` |
| `UPDATE T <set><if test="a">A = 1,</if><if test="b">B = 2,</if></set>` | `a` | `UPDATE T SET A = 1` |
| `<trim prefix="(" suffix=")" suffixOverrides=","><if test="a">A,</if><if test="b">B,</if></trim>` | 모두 | `( A,B )` |
| `X IN <foreach collection="l" item="i" open="(" separator="," close=")">#{i}</foreach>` | 모두 / 없음 | `X IN (#{i}, …)` / `X IN` |
| `<if test="a > 1 and b == 'x > y'">A &lt; 1 AND B <![CDATA[ <= ]]> 2</if>` | 모두 | `A < 1 AND B <= 2` |
| `SELECT 1 FROM T <dynamic prepend="WHERE"><isNotEmpty prepend="AND" property="a">A = #a#</isNotEmpty><isEqual prepend="AND" property="b" compareValue="1">B = 1</isEqual></dynamic>` | `b == '1'` | `SELECT 1 FROM T WHERE B = 1` |

조건식 `a != null and b.c.size() > 0 and !d or @x.Y@has(e) and f == 'g' and "h".equals(i)`에서 뽑는 이름은 `a, b.c, d, e, f, i`입니다.

## 조건 때문에 잘못될 수 있는 SQL

| SQL | 점검 |
|---|---|
| `DELETE FROM T <where><if test="x != null">X = #{x}</if></where>` | 조건이 비면 전체를 바꾸는 SQL |
| `UPDATE T SET A = 1 WHERE 1 = 1 <if test="x != null">AND X = #{x}</if>` | 조건이 비면 전체를 바꾸는 SQL |
| `UPDATE T SET A = (SELECT 1 FROM U WHERE U.ID = 1) <where>…</where>`(안쪽 WHERE는 세지 않음) | 조건이 비면 전체를 바꾸는 SQL |
| `DELETE FROM T WHERE K = 1 <if test="x != null">AND X = #{x}</if>` | 없음 |
| `DELETE FROM T` | WHERE 없는 수정, 삭제 |
| `… WHERE X IN <foreach collection="l" …>` / 바깥에 `l.size() > 0` 조건이 있음 | 빈 목록이면 깨지는 SQL / 없음 |
| `<if test="s == 'Y'">`: `s`가 `String` / `char`, 또는 `s == "Y"`, `'Z'.toString()` | 한 글자를 문자로 비교하는 조건 / 없음 |
| `#{ss}`인데 인자는 `@Param("s")` / 받는 클래스가 `HashMap`을 상속 | SQL 에 쓴 이름이 받는 값에 없음 / 없음 |

## SQL 한 문장의 짜임새 `shape`

1.5.0에서 넣은 "SQL 분석" 창의 분석입니다. 결과는 실제 분석기가 낸 것이고, 살펴볼 곳은 문구의 첫 문장입니다.

| SQL | 테이블, 조건, 값 | 살펴볼 곳 |
|---|---|---|
| `SELECT o.id, m.nm AS name FROM TB_ORDER o INNER JOIN TB_MEMBER AS m ON m.id = o.mid LEFT OUTER JOIN TB_ITEM i ON i.oid = o.id, TB_CODE c WHERE c.cd = o.cd AND o.dt BETWEEN #{from} AND #{to} ORDER BY o.id DESC` | `FROM TB_ORDER o` `INNER JOIN TB_MEMBER m ON m.id = o.mid` `LEFT JOIN TB_ITEM i ON i.oid = o.id` `, TB_CODE c` · 조건 `c.cd = o.cd`(조인) `o.dt BETWEEN #{from} AND #{to}` | - |
| `select 1 from T where A = 1 or B = 2 and C = 3` | `FROM T` · 조건 `A = 1 or B = 2 and C = 3` | - |
| `select 1 from T where (A = 1 or B = 2) and CASE WHEN x = 1 AND y = 2 THEN 1 END = 1` | `FROM T` · 조건 `(A = 1 or B = 2)` `CASE WHEN x = 1 AND y = 2 THEN 1 END = 1` | - |
| `WITH r AS (SELECT id FROM TB_LOG) SELECT a.id, (SELECT nm FROM TB_M m WHERE m.id = a.id) nm FROM TB_A a UNION ALL SELECT id, nm FROM TB_B` | **WITH r** `FROM TB_LOG`<br>**1번째 조회** `FROM TB_A a`<br>**1번째 조회 · 서브쿼리 1 (조회하는 값 안)** `FROM TB_M m` · 조건 `m.id = a.id`<br>**2번째 조회** `FROM TB_B` | 조회하는 값 안에 서브쿼리가 있습니다 |
| `UPDATE TB_A SET NM = #{nm}, DT = NOW() WHERE ID = #{id}` | `UPDATE TB_A` · 조건 `ID = #{id}` · 값 `NM = #{nm}` `DT = NOW()` | - |
| `INSERT INTO TB_A (ID, NM) SELECT b.id, b.nm FROM TB_B b WHERE b.use = 'Y'` | `INSERT TB_A` `FROM TB_B b` · 조건 `b.use = 'Y'` · 값 `ID = b.id` `NM = b.nm` | - |
| `MERGE INTO TB_A T USING (SELECT 1 id FROM DUAL) S ON (T.ID = S.ID) WHEN MATCHED THEN UPDATE SET T.A = 1` | `MERGE TB_A T` `USING 서브쿼리 S ON (T.ID = S.ID)`<br>**서브쿼리 1 (테이블 자리, S)** `FROM DUAL` | - |
| `SELECT a.id FROM TB_A a, TB_B b WHERE a.id = 1` | `FROM TB_A a` `, TB_B b` · 조건 `a.id = 1` | TB_B b 을(를) TB_A a 와(과) 잇는 조건이 보이지 않습니다 |
| `SELECT a.id FROM TB_A a, TB_B b WHERE a.id = b.id(+)` | `FROM TB_A a` `, TB_B b` · 조건 `a.id = b.id(+)`(조인) | - |
| `SELECT id FROM TB_A, TB_B WHERE AID = BID` | `FROM TB_A` `, TB_B` · 조건 `AID = BID` | - |
| `SELECT a.id FROM TB_A a LEFT JOIN TB_B b ON b.id = a.id WHERE b.use = 'Y'` | `FROM TB_A a` `LEFT JOIN TB_B b ON b.id = a.id` · 조건 `b.use = 'Y'` | LEFT JOIN한 TB_B b 의 칸을 WHERE에서 비교합니다(b.use = 'Y') |
| `SELECT a.id FROM TB_A a LEFT JOIN TB_B b ON b.id = a.id WHERE b.id IS NULL` | `FROM TB_A a` `LEFT JOIN TB_B b ON b.id = a.id` · 조건 `b.id IS NULL` | - |
| `SELECT id FROM T WHERE TO_CHAR(reg_dt, 'YYYYMMDD') = #{d}` | `FROM T` · 조건 `TO_CHAR(reg_dt, 'YYYYMMDD') = #{d}` | reg_dt 칸에 TO_CHAR() 를 씌워 비교합니다 |
| `SELECT id FROM T WHERE reg_dt = TO_DATE(#{d}, 'YYYYMMDD') AND nm LIKE #{q} \|\| '%'` | `FROM T` · 조건 `reg_dt = TO_DATE(#{d}, 'YYYYMMDD')` `nm LIKE #{q} \|\| '%'` | - |
| `DELETE FROM T WHERE 1 = 1` | `DELETE T` · 조건 `1 = 1` | WHERE 조건이 없어 테이블 전체를 삭제합니다 |
| `findByName (Spring Data 가 만드는 SQL)` | `null` | - |

`SELECT`, `SELECT a FROM`, `WITH x AS`, `MERGE INTO`, `SELECT 1 FROM T WHERE ))) AND`, 닫히지 않은 따옴표처럼 깨진 문장에서도 오류 없이 끝나야 합니다.

## SQL 색칠 `paint`

1.5.1에서 넣었습니다. 종류마다 나온 글자를 겹치지 않게 적었습니다.

| SQL | 테이블 | 결과 |
|---|---|---|
| `/* 목록 */ SELECT NVL(o.nm, '없음') FROM TB_ORDER o WHERE o.id = #{id} AND o.cnt > 10 -- 끝` | TB_ORDER | 주석 `/* 목록 */` `-- 끝`<br>키워드 `SELECT` `FROM` `WHERE` `AND`<br>함수 `NVL`<br>문자열 `'없음'`<br>테이블 `TB_ORDER`<br>받는 값 `#{id}`<br>숫자 `10` |
| `select ${col} from T where a = #id# and b = $nm$ and c = :code and d = ?` | T | 키워드 `select` `from` `where` `and`<br>받는 값 `${col}` `#id#` `$nm$` `:code` `?`<br>테이블 `T` |
| `SELECT OWN.TB_A.ID, pkg.fn_nm(1) FROM OWN.TB_A` | OWN.TB_A | 키워드 `SELECT` `FROM`<br>테이블 `TB_A`<br>함수 `fn_nm`<br>숫자 `1` |
| `SELECT a.date, KEY, LEVEL, FIRST FROM T a ORDER BY b NULLS LAST` | T | 키워드 `SELECT` `FROM` `ORDER` `BY` `NULLS` `LAST`<br>테이블 `T` |
| `SELECT LEFT(a, 2), REPLACE(b, 'x', '') FROM T LEFT JOIN U ON 1 = 1` | T, U | 키워드 `SELECT` `FROM` `LEFT` `JOIN` `ON`<br>함수 `LEFT` `REPLACE`<br>숫자 `2` `1`<br>문자열 `'x'` `''`<br>테이블 `T` `U` |
| `INSERT INTO TB_X (ID) VALUES (1)` | 없음 | 키워드 `INSERT` `INTO` `VALUES`<br>숫자 `1` |
| `SELECT CAST(a AS VARCHAR(10)), ROW_NUMBER() OVER (PARTITION BY b ORDER BY c), SYSDATE FROM T` | T | 키워드 `SELECT` `AS` `VARCHAR` `OVER` `PARTITION` `BY` `ORDER` `FROM`<br>함수 `CAST` `ROW_NUMBER` `SYSDATE`<br>숫자 `10`<br>테이블 `T` |
| `SELECT 1 FROM T START WITH P IS NULL CONNECT BY PRIOR ID = P` | T | 키워드 `SELECT` `FROM` `START` `WITH` `IS` `NULL` `CONNECT` `BY` `PRIOR`<br>숫자 `1`<br>테이블 `T` |

- 나눈 글자를 이으면 넣은 글자와 같아야 합니다. 닫히지 않은 따옴표와 주석, `#{`, 빈 글자에서도 같습니다.
- `["SELECT 'a"], ["b' FROM T ", 1]`처럼 문자열이 조건의 경계에 걸치면 `'a`(조건 없음)와 `b'`(조건 1)가 모두 문자열입니다.
