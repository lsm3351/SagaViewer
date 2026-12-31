# 7. 기준 예제: 백엔드

이 파일들로 프로젝트를 만들어 `test/`에 두고, 아래 결과와 **한 줄씩** 비교합니다. 결과는 1.4.0 엔진이 실제로 낸 것입니다. MyBatis XML, 동적 SQL, 이어서 조회, Lombok 생성자와 `@Qualifier`, 배치 Job, 스케줄에서 Job 실행이 들어 있습니다. import는 줄였습니다(같은 이름의 클래스가 하나뿐인 다른 패키지는 `import com.shop.….*;`로 가져옵니다).

## 입력

**`src/main/java/com/shop/order/Order.java`**

```java
package com.shop.order;

public class Order { private String id; }
```

**`src/main/java/com/shop/order/OrderController.java`**

```java
package com.shop.order;

@RestController
@RequestMapping("/api/orders")
public class OrderController {
  @Autowired private OrderService orderService;

  @GetMapping
  public List<Order> list(OrderSearch s) { return orderService.search(s); }

  @PostMapping("/cancel")
  public void cancel(@RequestBody Order o) { orderService.cancel(o); }
}
```

**`src/main/java/com/shop/order/OrderMapper.java`**

```java
package com.shop.order;

@Mapper
public interface OrderMapper {
  List<Order> selectOrderList(OrderSearch search);
  int updateOrderStatus(Order order);
  int insertOrderHistory(Order order);
  int selectOldCount(String ymd);
}
```

**`src/main/java/com/shop/order/OrderSearch.java`**

```java
package com.shop.order;

public class OrderSearch { private String ymd; private String memberName; }
```

**`src/main/java/com/shop/order/OrderService.java`**

```java
package com.shop.order;

public interface OrderService {
  List<Order> search(OrderSearch s);
  void cancel(Order o);
}
```

**`src/main/java/com/shop/order/OrderServiceImpl.java`**

```java
package com.shop.order;
import com.shop.pay.*;

@Service
@RequiredArgsConstructor
public class OrderServiceImpl implements OrderService {
  private final OrderMapper orderMapper;
  @Qualifier("cardPay")
  private final PayService pay;

  public List<Order> search(OrderSearch s) {
    return orderMapper.selectOrderList(s);
  }

  @Transactional
  public void cancel(Order o) {
    orderMapper.updateOrderStatus(o);
    orderMapper.insertOrderHistory(o);
    pay.refund(o);
  }
}
```

**`src/main/java/com/shop/pay/CardPayService.java`**

```java
package com.shop.pay;
import com.shop.order.*;

@Service("cardPay")
public class CardPayService implements PayService {
  @Autowired private PayMapper payMapper;
  public void refund(Order o) { payMapper.insertCardRefund(o); }
}
```

**`src/main/java/com/shop/pay/PayMapper.java`**

```java
package com.shop.pay;
import com.shop.order.*;

@Mapper
public interface PayMapper {
  int insertCardRefund(Order o);
  int updatePoint(Order o);
}
```

**`src/main/java/com/shop/pay/PayService.java`**

```java
package com.shop.pay;
import com.shop.order.*;

public interface PayService { void refund(Order o); }
```

**`src/main/java/com/shop/pay/PointPayService.java`**

```java
package com.shop.pay;
import com.shop.order.*;

@Service("pointPay")
public class PointPayService implements PayService {
  @Autowired private PayMapper payMapper;
  public void refund(Order o) { payMapper.updatePoint(o); }
}
```

**`src/main/java/com/shop/settle/Settle.java`**

```java
package com.shop.settle;

public class Settle { private String id; }
```

**`src/main/java/com/shop/settle/SettleClearTasklet.java`**

```java
package com.shop.settle;

@Component
@StepScope
public class SettleClearTasklet implements Tasklet {
  @Autowired private SettleMapper settleMapper;
  public RepeatStatus execute(StepContribution c, ChunkContext x) {
    settleMapper.deleteSettle("ymd");
    return RepeatStatus.FINISHED;
  }
}
```

**`src/main/java/com/shop/settle/SettleJobConfig.java`**

```java
package com.shop.settle;

@Configuration
public class SettleJobConfig {
  private static final int CHUNK = 1000;
  @Autowired private SqlSessionFactory sqlSessionFactory;

  @Bean
  public Job settleJob(JobRepository repo, @Qualifier("clearStep") Step clear, @Qualifier("settleStep") Step settle) {
    return new JobBuilder("settleJob", repo).start(clear).next(settle).build();
  }

  @Bean
  public Step clearStep(JobRepository repo, SettleClearTasklet tasklet, PlatformTransactionManager tx) {
    return new StepBuilder("clearStep", repo).tasklet(tasklet, tx).build();
  }

  @Bean
  public Step settleStep(JobRepository repo, SettleWriter settleWriter, PlatformTransactionManager tx) {
    return new StepBuilder("settleStep", repo).<Settle, Settle>chunk(CHUNK, tx)
        .reader(settleReader()).processor(settleProcessor()).writer(settleWriter).build();
  }

  @Bean
  @StepScope
  public MyBatisPagingItemReader<Settle> settleReader() {
    return new MyBatisPagingItemReaderBuilder<Settle>().sqlSessionFactory(sqlSessionFactory)
        .queryId("com.shop.settle.SettleMapper.selectSettleTarget").pageSize(CHUNK).build();
  }

  @Bean
  public ItemProcessor<Settle, Settle> settleProcessor() {
    return s -> s;
  }
}
```

**`src/main/java/com/shop/settle/SettleMapper.java`**

```java
package com.shop.settle;

@Mapper
public interface SettleMapper {
  List<Settle> selectSettleTarget(String ymd);
  int insertSettle(Settle s);
  int deleteSettle(String ymd);
}
```

**`src/main/java/com/shop/settle/SettleScheduler.java`**

```java
package com.shop.settle;

@Component
public class SettleScheduler {
  @Autowired private JobLauncher jobLauncher;
  @Autowired @Qualifier("settleJob") private Job job;

  @Scheduled(cron = "0 0 2 * * *")
  public void daily() throws Exception {
    jobLauncher.run(job, new JobParametersBuilder().addLong("t", 1L).toJobParameters());
  }
}
```

**`src/main/java/com/shop/settle/SettleWriter.java`**

```java
package com.shop.settle;

@Component
public class SettleWriter implements ItemWriter<Settle> {
  @Autowired private SettleMapper settleMapper;
  public void write(Chunk<? extends Settle> items) {
    for (Settle s : items) settleMapper.insertSettle(s);
  }
}
```

**`src/main/resources/mapper/OrderMapper.xml`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mapper namespace="com.shop.order.OrderMapper">
  <resultMap id="orderMap" type="Order">
    <id property="id" column="ORDER_ID"/>
    <collection property="items" column="ORDER_ID" select="selectOrderItems"/>
  </resultMap>
  <select id="selectOrderList" parameterType="OrderSearch" resultMap="orderMap">
    /* OrderMapper.selectOrderList 주문 목록 */
    SELECT O.* FROM TB_ORDER O
    <if test="memberName != null">JOIN TB_MEMBER M ON M.ID = O.MEMBER_ID AND M.NM = #{memberName}</if>
    <where><if test="ymd != null">AND O.YMD = #{ymd}</if></where>
  </select>
  <select id="selectOrderItems" resultType="OrderItem">SELECT * FROM TB_ORDER_ITEM WHERE ORDER_ID = #{id}</select>
  <update id="updateOrderStatus">UPDATE TB_ORDER SET STATUS = #{status} WHERE ORDER_ID = #{id}</update>
  <insert id="insertOrderHistory">INSERT INTO TB_ORDER_HIST VALUES (#{id})</insert>
  <select id="selectOldCount" resultType="int">SELECT COUNT(*) FROM TB_ORDER_OLD</select>
</mapper>
```

**`src/main/resources/mapper/PayMapper.xml`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mapper namespace="com.shop.pay.PayMapper">
  <insert id="insertCardRefund">INSERT INTO TB_CARD_REFUND VALUES (#{id})</insert>
  <update id="updatePoint">UPDATE TB_POINT SET AMT = 0</update>
</mapper>
```

**`src/main/resources/mapper/SettleMapper.xml`**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mapper namespace="com.shop.settle.SettleMapper">
  <select id="selectSettleTarget" resultType="Settle">SELECT * FROM TB_ORDER WHERE STATUS = 'DONE'</select>
  <insert id="insertSettle">INSERT INTO TB_SETTLE VALUES (#{id})</insert>
  <delete id="deleteSettle">DELETE FROM TB_SETTLE <where><if test="ymd != null">YMD = #{ymd}</if></where></delete>
</mapper>
```

## 기대 결과

내부 오류 0, 파싱 오류 0, 미확인 0.

### 진입점

| id | 종류 | 메서드 | 메모 | 닿는 SQL | 닿는 테이블 |
|---|---|---|---|---|---|
| `GET /api/orders` | http | `OrderController.list` | - | `OrderMapper.selectOrderList`<br>`OrderMapper.selectOrderItems` | TB_ORDER, TB_MEMBER, TB_ORDER_ITEM |
| `POST /api/orders/cancel` | http | `OrderController.cancel` | - | `OrderMapper.updateOrderStatus`<br>`OrderMapper.insertOrderHistory`<br>`PayMapper.insertCardRefund` | TB_ORDER*, TB_ORDER_HIST*, TB_CARD_REFUND* |
| `SCHEDULE SettleScheduler.daily` | schedule | `SettleScheduler.daily` | `cron 0 0 2 * * *` | `SettleMapper.deleteSettle`<br>`SettleMapper.selectSettleTarget`<br>`SettleMapper.insertSettle` | TB_SETTLE*, TB_ORDER |
| `JOB settleJob` | job | `SettleJobConfig.settleJob` | - | `SettleMapper.deleteSettle`<br>`SettleMapper.selectSettleTarget`<br>`SettleMapper.insertSettle` | TB_SETTLE*, TB_ORDER |

`*`는 쓰기입니다. `BATCH …` 진입점은 없어야 합니다. Tasklet과 Writer가 Job에서 불리기 때문입니다.

### 메서드

| 이름 | 층 | 역할 | 메모 | 진입점에서 이어짐 |
|---|---|---|---|---|
| `OrderController.list` | controller | - | - | 예 |
| `OrderServiceImpl.search` | service | - | - | 예 |
| `OrderController.cancel` | controller | - | - | 예 |
| `OrderServiceImpl.cancel` | service | - | - | 예 |
| `CardPayService.refund` | service | - | - | 예 |
| `SettleClearTasklet.execute` | component | - | - | 예 |
| `SettleScheduler.daily` | component | - | - | 예 |
| `SettleJobConfig.settleJob` | component | Job | - | 예 |
| `SettleJobConfig.clearStep` | component | Step | - | 예 |
| `SettleJobConfig.settleStep` | component | Step | 1000건씩 처리 | 예 |
| `SettleJobConfig.settleReader` | component | 읽기 | - | 예 |
| `SettleJobConfig.settleProcessor` | component | 가공 | - | 예 |
| `SettleWriter.write` | component | - | - | 예 |
| `PointPayService.refund` | service | - | - | 아니요 |

`PointPayService.refund`는 아무도 부르지 않지만 남아 있어야 합니다. `cardPay`를 지정했으므로 `OrderServiceImpl.cancel`에서 이어지면 틀린 것입니다.

### SQL

| 이름 | 종류 | 테이블 | 부르는 곳 | 쓰는 값의 출처 | 비고 |
|---|---|---|---|---|---|
| `OrderMapper.selectOrderList` | select | TB_ORDER, TB_MEMBER (`memberName != null`일 때) | `OrderServiceImpl.search` | memberName: OrderSearch.memberName<br>ymd: OrderSearch.ymd | 조건부, 조건이 비면 전체 |
| `OrderMapper.updateOrderStatus` | update | TB_ORDER* | `OrderServiceImpl.cancel` | status: Order에 없음<br>id: Order.id | - |
| `OrderMapper.insertOrderHistory` | insert | TB_ORDER_HIST* | `OrderServiceImpl.cancel` | id: Order.id | - |
| `PayMapper.insertCardRefund` | insert | TB_CARD_REFUND* | `CardPayService.refund` | id: Order.id | - |
| `SettleMapper.deleteSettle` | delete | TB_SETTLE* | `SettleClearTasklet.execute` | ymd: ymd | 조건부, 조건이 비면 전체 |
| `SettleMapper.selectSettleTarget` | select | TB_ORDER | `SettleJobConfig.settleReader` | - | - |
| `SettleMapper.insertSettle` | insert | TB_SETTLE* | `SettleWriter.write` | id: Settle.id | - |
| `PayMapper.updatePoint` | update | TB_POINT* | `PointPayService.refund` | - | - |
| `OrderMapper.selectOrderItems` | select | TB_ORDER_ITEM | 이어서 조회: `OrderMapper.selectOrderList` | id: 모름 | - |
| `OrderMapper.selectOldCount` | select | TB_ORDER_OLD | 없음 | - | 부르는 곳 없음 |

### 배치 Job

| Job | Step | 부품 |
|---|---|---|
| `JOB settleJob` | `SettleJobConfig.clearStep` | Tasklet: `SettleClearTasklet.execute` |
| `JOB settleJob` | `SettleJobConfig.settleStep` 1000건씩 처리 | 읽기: `SettleJobConfig.settleReader`<br>가공: `SettleJobConfig.settleProcessor`<br>쓰기: `SettleWriter.write` |

### 매퍼와 주입

| 매퍼 | 연결된 SQL | 쓰는 SQL |
|---|---|---|
| `OrderMapper` | 4 / 4 | 3 |
| `PayMapper` | 2 / 2 | 2 |
| `SettleMapper` | 3 / 3 | 3 |

| 클래스.필드 | 지정한 이름 | 들어가는 빈 | 방식 |
|---|---|---|---|
| `OrderController.orderService` | - | OrderServiceImpl | Autowired |
| `OrderServiceImpl.orderMapper` | - | OrderMapper (매퍼) | 생성자(Lombok) |
| `OrderServiceImpl.pay` | `cardPay` | CardPayService | 생성자(Lombok) |
| `CardPayService.payMapper` | - | PayMapper (매퍼) | Autowired |
| `PointPayService.payMapper` | - | PayMapper (매퍼) | Autowired |
| `SettleClearTasklet.settleMapper` | - | SettleMapper (매퍼) | Autowired |
| `SettleScheduler.job` | `settleJob` | settleJob | Autowired |
| `SettleWriter.settleMapper` | - | SettleMapper (매퍼) | Autowired |

### 점검

| 수준 | 종류 | 내용 | 위치 |
|---|---|---|---|
| warn | SQL 에 쓴 이름이 받는 값에 없음 | OrderMapper.updateOrderStatus 이(가) 쓰는 status 을(를) Order에서 찾지 못했습니다. 이름이 틀렸으면 실행할 때 오류가 납니다 | OrderMapper.xml:14 |
| warn | 조건이 비면 전체를 바꾸는 SQL | SettleMapper.deleteSettle 은(는) 조건 값이 모두 비면 조건 없이 실행되어 테이블 전체를 삭제합니다. 부르기 전에 값이 있는지 확인하는지 살펴보세요 | SettleMapper.xml:5 |
| info | WHERE 없는 수정, 삭제 | PayMapper.updatePoint 은(는) 테이블 전체를 수정합니다 | PayMapper.xml:4 |
| info | 부르는 곳을 찾지 못한 SQL | OrderMapper.selectOldCount | OrderMapper.xml:16 |

### 화면에서 확인

- 검색 칸에 `com.shop.settle.SettleMapper.insertSettle`을 넣으면 SQL 하나가 나오고, 설명의 "이어지는 API, 배치, 스케줄"에 `JOB settleJob`과 `SCHEDULE SettleScheduler.daily`가 나옵니다.
- `OrderMapper.selectOrderList`에서 `memberName` 조건을 끄면 `JOIN TB_MEMBER`가 사라지고, `ymd`까지 끄면 `WHERE`도 사라집니다.
- 테이블 `TB_ORDER`를 고르면 `GET /api/orders`, `POST /api/orders/cancel`, `JOB settleJob`, `SCHEDULE SettleScheduler.daily`가 모두 나옵니다.
