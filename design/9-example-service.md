# 9. 기준 예제: Service 분석

아래 파일로 프로젝트를 만들어 분석하고, 결과와 **한 줄씩** 비교합니다. 결과는 1.6.1 분석기가 실제로 낸 것을 글로 옮긴 것입니다. 이름은 모두 가상입니다. 줄 번호는 파일의 줄입니다.

읽는 법: `줄 [종류] 변수:타입 ← 코드   // 주석   뜻 [[코드, 값, 뜻]]`. `·`는 넣는 값, `SQL … {이름=종류:글@줄 when 조건 «뜻»}`은 SQL에 들어가는 값, `×`는 항목마다 실행, `→`는 부르는 메서드(`#`는 번호, `j`는 흐름), `~`는 case나 catch, `!`는 살펴볼 곳, `#`는 주석에 남은 것.

## 9.1 주문 취소

설명 주석이 인터페이스에 있고, 상수와 필드의 주석, 이력 저장, 반복, 외부 호출, TODO와 주석 처리된 코드가 들어 있습니다.

`src/main/java/com/shop/common/BizException.java`

```java
package com.shop.common;
import java.util.*;
import com.shop.order.*;
import com.shop.common.*;
import com.shop.stock.*;

/** 업무 오류 */
public class BizException extends RuntimeException {
  public BizException(String code, String msg) { super(msg); }
}
```

`src/main/java/com/shop/common/StockException.java`

```java
package com.shop.common;
import java.util.*;
import com.shop.order.*;
import com.shop.common.*;
import com.shop.stock.*;

public class StockException extends Exception {
  public StockException(String msg) { super(msg); }
}
```

`src/main/java/com/shop/common/OrderConst.java`

```java
package com.shop.common;
import java.util.*;
import com.shop.order.*;
import com.shop.common.*;
import com.shop.stock.*;

public class OrderConst {
  /** 주문 취소 */
  public static final String ST_CANCEL = "90";
  public static final String ST_DONE = "40"; // 배송 완료
}
```

`src/main/java/com/shop/order/OrderVO.java`

```java
package com.shop.order;
import java.util.*;
import com.shop.order.*;
import com.shop.common.*;
import com.shop.stock.*;

/** 주문 */
public class OrderVO {
  /** 주문 번호 */
  private Long orderId;
  private String status; // 주문 상태
  /** 취소 사유 */
  private String reason;
  private String modUser;
  private List<OrderItemVO> items;
  public Long getOrderId() { return orderId; }
  public void setOrderId(Long v) { orderId = v; }
  public String getStatus() { return status; }
  public void setStatus(String v) { status = v; }
  public String getReason() { return reason; }
  public void setReason(String v) { reason = v; }
  public String getModUser() { return modUser; }
  public void setModUser(String v) { modUser = v; }
  public List<OrderItemVO> getItems() { return items; }
}
```

`src/main/java/com/shop/order/OrderItemVO.java`

```java
package com.shop.order;
import java.util.*;
import com.shop.order.*;
import com.shop.common.*;
import com.shop.stock.*;

public class OrderItemVO { /** 상품 번호 */ private Long itemId; /** 수량 */ private int qty; public Long getItemId() { return itemId; } public int getQty() { return qty; } }
```

`src/main/java/com/shop/order/OrderHistVO.java`

```java
package com.shop.order;
import java.util.*;
import com.shop.order.*;
import com.shop.common.*;
import com.shop.stock.*;

@Getter @Setter
public class OrderHistVO {
  private Long orderId;
  /** 처리 구분 */
  private String gubun;
  /** 메모 */
  private String memo;
}
```

`src/main/java/com/shop/order/OrderService.java`

```java
package com.shop.order;
import java.util.*;
import com.shop.order.*;
import com.shop.common.*;
import com.shop.stock.*;

public interface OrderService {
  /**
   * 주문을 취소한다.
   * 이미 배송이 끝난 주문은 취소할 수 없다.
   *
   * @param orderId 취소할 주문 번호
   * @param reason 취소 사유
   * @return 취소한 주문
   * @throws BizException 주문이 없거나 취소할 수 없을 때
   */
  OrderVO cancel(Long orderId, String reason);
  List<OrderVO> search(OrderVO cond);
  void closeAll(List<OrderVO> list) throws Exception;
}
```

`src/main/java/com/shop/order/OrderMapper.java`

```java
package com.shop.order;
import java.util.*;
import com.shop.order.*;
import com.shop.common.*;
import com.shop.stock.*;

@Mapper
public interface OrderMapper {
  OrderVO selectOrder(Long orderId);
  List<OrderVO> selectOrderList(OrderVO cond);
  int updateStatus(OrderVO vo);
  int insertHist(OrderHistVO vo);
  int updateClose(@Param("id") Long id, @Param("st") String status);
}
```

`src/main/java/com/shop/stock/StockService.java`

```java
package com.shop.stock;
import java.util.*;
import com.shop.order.*;
import com.shop.common.*;
import com.shop.stock.*;

public interface StockService { void restore(Long itemId, int qty); }
```

`src/main/java/com/shop/stock/StockServiceImpl.java`

```java
package com.shop.stock;
import java.util.*;
import com.shop.order.*;
import com.shop.common.*;
import com.shop.stock.*;

@Service
public class StockServiceImpl implements StockService {
  @Autowired private StockMapper stockMapper;
  /** 재고를 되돌린다 */
  @Override @Transactional
  public void restore(Long itemId, int qty) { stockMapper.updateStock(itemId, qty); }
}
```

`src/main/java/com/shop/stock/StockMapper.java`

```java
package com.shop.stock;
import java.util.*;
import com.shop.order.*;
import com.shop.common.*;
import com.shop.stock.*;

@Mapper public interface StockMapper { @Update("UPDATE TB_STOCK SET QTY = QTY + #{qty} WHERE ITEM_ID = #{id}") int updateStock(@Param("id") Long id, @Param("qty") int qty); }
```

`src/main/java/com/shop/order/OrderServiceImpl.java`

```java
package com.shop.order;
import java.util.*;
import com.shop.order.*;
import com.shop.common.*;
import com.shop.stock.*;

/**
 * <pre>
 * 클래스명 : OrderServiceImpl
 * 설명 : 주문 처리 서비스
 * 작성자 : 아무개
 * </pre>
 */
@Slf4j
@Service
@RequiredArgsConstructor
public class OrderServiceImpl implements OrderService {
  /** 주문 DB */
  private final OrderMapper orderMapper;
  private final StockService stockService;
  private final RestTemplate restTemplate;
  private final NoticeService noticeService;
  private String lastUser;

  @Override
  @Transactional
  public OrderVO cancel(Long orderId, String reason) {
    // 1. 주문 조회
    OrderVO order = orderMapper.selectOrder(orderId);
    if (order == null) { // 없는 주문
      throw new BizException("E001", "주문이 없습니다");
    }
    // 2. 취소할 수 있는 상태인지 확인
    checkStatus(order);

    /* 3. 상태 변경 */
    order.setStatus(OrderConst.ST_CANCEL);
    order.setReason(reason);      // 화면에서 받은 사유
    order.setModUser(lastUser);
    orderMapper.updateStatus(order);

    // 4. 이력 저장
    OrderHistVO hist = new OrderHistVO();
    hist.setOrderId(orderId);
    hist.setGubun("CANCEL");
    orderMapper.insertHist(hist);

    // 5. 재고 되돌리기
    for (OrderItemVO item : order.getItems()) {
      if (item.getQty() > 0) stockService.restore(item.getItemId(), item.getQty());
    }

    try {
      // 6. 결제 취소 요청
      restTemplate.postForObject("http://pay/cancel", order, String.class);
    } catch (Exception e) {
      log.error("결제 취소 실패", e);
    }
    // TODO 알림톡 발송
    // noticeService.send(order);
    return order;
  }

  /** 배송이 끝난 주문인지 본다 */
  private void checkStatus(OrderVO o) {
    if (OrderConst.ST_DONE.equals(o.getStatus())) throw new BizException("E002", "배송이 끝난 주문");
    else if (o.getStatus() == "90") return;
  }

  public List<OrderVO> search(OrderVO cond) {
    this.lastUser = cond.getModUser();
    return orderMapper.selectOrderList(cond);
  }

  /**
   * 완료 처리
   * @param orders 대상 목록
   */
  @Transactional
  public void closeAll(List<OrderVO> list) throws Exception {
    int cnt = 0;
    list.stream().filter(o -> o.getStatus() != null).forEach(o -> {
      // 한 건씩 완료로 바꾼다
      orderMapper.updateClose(o.getOrderId(), OrderConst.ST_DONE);
    });
    if (list.isEmpty()) {
      throw new StockException("대상 없음");
    }
  }
}
```

`src/main/java/com/shop/order/OrderController.java`

```java
package com.shop.order;
import java.util.*;
import com.shop.order.*;
import com.shop.common.*;
import com.shop.stock.*;

@RestController @RequestMapping("/orders") public class OrderController {
  @Autowired OrderService orderService;
  @PostMapping("/cancel") public OrderVO cancel(Long id, String reason) { return orderService.cancel(id, reason); }
  @GetMapping public List<OrderVO> list(OrderVO c) { return orderService.search(c); }
}
```

`src/main/resources/mapper/OrderMapper.xml`

```xml
<mapper namespace="com.shop.order.OrderMapper">
<select id="selectOrder" resultType="OrderVO">SELECT * FROM TB_ORDER WHERE ORDER_ID = #{orderId}</select>
<select id="selectOrderList" resultType="OrderVO">SELECT * FROM TB_ORDER <where><if test="status != null">STATUS = #{status}</if></where></select>
<update id="updateStatus">UPDATE TB_ORDER SET STATUS = #{status}, REASON = #{reason}, MOD_USER = #{modUser} WHERE ORDER_ID = #{orderId}</update>
<insert id="insertHist">INSERT INTO TB_ORDER_HIST (ORDER_ID, GUBUN, MEMO) VALUES (#{orderId}, #{gubun}, #{memo})</insert>
<update id="updateClose">UPDATE TB_ORDER SET STATUS = #{st} WHERE ORDER_ID = #{id}</update>
</mapper>
```

### 결과: OrderServiceImpl

```
=== OrderServiceImpl (service) 주문 처리 서비스 @Slf4j @Service @RequiredArgsConstructor impl OrderService up []
  주입 orderMapper: OrderMapper → OrderMapper (매퍼) 생성자(Lombok) used 0,2,3 주문 DB
  주입 stockService: StockService → StockServiceImpl 생성자(Lombok) used 0 
  주입 restTemplate: RestTemplate →  생성자(Lombok) used 0 
  주입 noticeService: NoticeService →  생성자(Lombok) used  
  상태 [{"name":"lastUser","type":"String","at":{"f":11,"l":23},"by":[2]}]
  ! info | 쓰지 않는 주입 | noticeService 을(를) 주입받지만 이 클래스의 어느 메서드에서도 쓰지 않습니다. | 22
  ! warn | 요청끼리 섞일 수 있는 필드 | search 에서 받은 값을 필드 lastUser 에 담습니다. 이 객체는 하나를 모든 요청이 함께 쓰므로, 동시에 부르면 다른 요청의 값이 섞일 수 있습니다. | 71

 public OrderVO cancel(orderId:Long«취소할 주문 번호», reason:String«취소 사유») 36줄 cx5 deep2 js 1 tx {"own":true,"text":"@Transactional"} doc {"d":"주문을 취소한다. 이미 배송이 끝난 주문은 취소할 수 없다.","r":"취소한 주문","t":{"BizException":"주문이 없거나 취소할 수 없을 때"},"from":"OrderService"}
  29 [do] order:OrderVO ← orderMapper.selectOrder(orderId)   // 1. 주문 조회
     SQL OrderMapper.selectOrder {orderId=in:orderId}
  30 [if] order == null   // 없는 주문
    31 [throw] BizException("E001", "주문이 없습니다")
  34 [do] checkStatus(order)   // 2. 취소할 수 있는 상태인지 확인
     → OrderServiceImpl.checkStatus «배송이 끝난 주문인지 본다» j2 #1
  37 [set] order    // 3. 상태 변경
     · status = OrderConst.ST_CANCEL @37 «주문 상태» [["OrderConst.ST_CANCEL","\"90\"","주문 취소"]]
     · reason = reason @38 «취소 사유 / 화면에서 받은 사유» 
     · modUser = lastUser @39  
  40 [do] orderMapper.updateStatus(order)
     SQL OrderMapper.updateStatus {status=set:OrderConst.ST_CANCEL = "90"@37 «주문 상태»; reason=set:reason@38 «취소 사유»; modUser=set:lastUser@39; orderId=res:orderMapper.selectOrder(orderId) 의 orderId@29 «주문 번호»}
  43 [do] hist:OrderHistVO ← new OrderHistVO()   // 4. 이력 저장
  44 [set] hist 
     · orderId = orderId @44  
     · gubun = "CANCEL" @45 «처리 구분» 
  46 [do] orderMapper.insertHist(hist)
     SQL OrderMapper.insertHist {orderId=set:orderId@44; gubun=set:"CANCEL"@45 «처리 구분»; memo=none: «메모»}
  49 [loop] item : order.getItems()   // 5. 재고 되돌리기
    50 [if] item.getQty() > 0   뜻 [["item.getQty()",null,"수량"]]
      50 [do] stockService.restore(item.getItemId(), item.getQty())   뜻 [["item.getItemId()",null,"상품 번호"],["item.getQty()",null,"수량"]]
         → StockServiceImpl.restore «재고를 되돌린다» j3 #0
  53 [try] 
    55 [do] restTemplate.postForObject("http://pay/cancel", order, String.class)   // 6. 결제 취소 요청
       EXT POST http://pay/cancel
  ~ Exception e 
    57 [log] log.error("결제 취소 실패", e)
  61 [ret] order   // TODO 알림톡 발송
  ! info | 트랜잭션 안의 외부 호출 | 트랜잭션 안에서 POST http://pay/cancel 을(를) 부릅니다. 응답이 늦으면 DB 연결을 오래 잡고, 외부 호출이 끝난 뒤 되돌려지면 양쪽 데이터가 달라집니다. | 27
  ! info | 값을 넣지 않은 SQL 입력 | 새로 만든 hist 에 memo 을(를) 넣는 코드가 보이지 않는데 OrderMapper.insertHist 이(가) 씁니다. 빈 값으로 실행됩니다. | 46
  # 59 | todo | TODO 알림톡 발송
  # 60 | code | noticeService.send(order);

 private void checkStatus(o:OrderVO) 4줄 cx3 deep1 js 2 tx undefined doc {"d":"배송이 끝난 주문인지 본다"}
  66 [if] OrderConst.ST_DONE.equals(o.getStatus())   뜻 [["OrderConst.ST_DONE","\"40\"","배송 완료"],["o.getStatus()",null,"주문 상태"]]
    66 [throw] BizException("E002", "배송이 끝난 주문")
  else
    67 [if] o.getStatus() == "90"   뜻 [["o.getStatus()",null,"주문 상태"]]
      67 [ret] 
  ! warn | 문자열을 ==로 비교 | o.getStatus() == "90" 은(는) 내용이 아니라 같은 객체인지를 비교합니다. equals를 써야 맞습니다. | 67

 public List<OrderVO> search(cond:OrderVO) 4줄 cx1 deep0 js 5 tx undefined doc undefined
  71 [do] lastUser ← cond.getModUser()
  72 [ret] orderMapper.selectOrderList(cond)
     SQL OrderMapper.selectOrderList {status=in:cond.status «주문 상태»}

 public void closeAll(list:List<OrderVO>) 10줄 cx2 deep1 js 6 tx {"own":true,"text":"@Transactional"} doc {"d":"완료 처리"}
  81 [do] cnt:int ← 0
  82 [do] list.stream().filter(o -> o.getStatus() != null).forEach(o -> { … })   뜻 [["o.getStatus()",null,"주문 상태"]]
    82 [loop] o
      84 [do] orderMapper.updateClose(o.getOrderId(), OrderConst.ST_DONE)   // 한 건씩 완료로 바꾼다   뜻 [["o.getOrderId()",null,"주문 번호"],["OrderConst.ST_DONE","\"40\"","배송 완료"]]
         SQL OrderMapper.updateClose × {st=set:OrderConst.ST_DONE = "40"; id=set:o.getOrderId()}
  86 [if] list.isEmpty()
    87 [throw] StockException("대상 없음")
  ! warn | 되돌리지 않는 예외 | StockException 은(는) 검사 예외라 @Transactional 의 기본 설정에서는 되돌리지 않습니다. 앞에서 바꾼 내용이 저장됩니다. rollbackFor를 지정해야 합니다. | 87
  ! info | 설명과 다른 매개변수 | 설명 주석의 @param orders 이(가) 실제 매개변수에 없습니다. 코드만 바뀌고 주석은 그대로일 수 있습니다. | 80
  ! info | 쓰지 않는 변수 | cnt 에 담은 값을 쓰지 않습니다. | 81
  ! info | 반복문 안에서 저장 | OrderMapper.updateClose 을(를) 항목마다 한 번씩 실행합니다. 건수가 많으면 한 번에 처리하는 SQL(foreach, batch)로 줄일 수 있습니다. | 84
```

## 9.2 갈래, 람다, 잘못 쓴 곳

`else if`와 `else` 사이의 주석, `switch`, builder, `Map`, 여러 모양의 반복, 익명 클래스, 잘못 쓴 트랜잭션이 들어 있습니다.

`src/main/java/a/V.java`

```java
package a;
import java.util.*;
public class V { /** 번호 */ Long no; /** 구분 */ String gb; String nm; public Long getNo(){return no;} public void setNo(Long v){no=v;} public String getGb(){return gb;} public void setGb(String v){gb=v;} public void setNm(String v){nm=v;} public static VBuilder builder(){return null;} }
```

`src/main/java/a/Gb.java`

```java
package a;
import java.util.*;
public enum Gb { /** 신규 */ NEW("N"), OLD("O"); // 기존
  private final String code; Gb(String c){ code=c; } public String getCode(){ return code; } }
```

`src/main/java/a/M.java`

```java
package a;
import java.util.*;
@Mapper public interface M { V one(Long no); List<V> list(Map<String,Object> p); int ins(V v); int upd(V v); int del(Long no); Integer cnt(Long no); }
```

`src/main/java/a/Base.java`

```java
package a;
import java.util.*;
public abstract class Base { @Autowired protected M m;
  /** 공통 저장 */
  protected void save(V v) { m.ins(v); } }
```

`src/main/java/a/S1.java`

```java
package a;
import java.util.*;
@Service public class S1 extends Base {
  @Autowired S2 s2;
  // 읽기만 하는 줄 알았는데 저장한다
  @Transactional(readOnly = true)
  public void ro(V v) { m.upd(v); }
  public void noTx(V v) { m.ins(v); m.upd(v); }
  @Transactional(rollbackFor = Exception.class)
  public void swallow(V v) {
    try { m.ins(v); save(v); }
    catch (DuplicateKeyException | DataIntegrityViolationException e) { /* 중복은 무시 */ }
    catch (Exception e) { throw new RuntimeException("실패"); }
    finally { s2.log("끝"); }
  }
  public String kind(V v, String unused) {
    V one = m.one(v.getNo());
    String nm = one.getGb();
    switch (nm) { case "N": // 신규
        v.setGb(Gb.NEW.getCode()); break;
      case "O": case "X": return "old"; default: throw new IllegalStateException(); }
    if (v.getNo() == null) {
      // 번호가 없으면 새로 만든다
      m.ins(v);
    } else if (v.getGb() != null && v.getNo() > 0) { // 있으면 고친다
      m.upd(v);
    }
    // 둘 다 아니면 지운다
    else {
      m.del(v.getNo());
      // 이후 처리 없음
    }
    return v.getNo() > 0 ? "a" : "b";
  }
  public void build(Long no) {
    V v = V.builder().no(no) // 번호
      .gb("N")
      .build();
    m.ins(v);
    Map<String, Object> p = new HashMap<>();
    p.put("gb", "N"); // 신규만
    p.put("no", no);
    List<V> l = m.list(p);
    for (int i = 0; i < l.size(); i++) m.del(l.get(i).getNo());
    l.forEach(x -> m.upd(x));
    l.stream().map(V::getNo).forEach(m::del);
    async();
    new S2().log("x");
    int c = m.cnt(no);
  }
  @Async public void async() { m.del(1L); }
  public void anon() { run(new Runnable() { public void run() { m.del(2L); } }); while (true) { if (m.cnt(1L) > 0) break; } }
  void run(Runnable r) {}
}
```

`src/main/java/a/S2.java`

```java
package a;
import java.util.*;
@Service public class S2 { @Autowired M m; public void log(String s) { System.out.println(s); } }
```

`src/main/java/a/C.java`

```java
package a;
import java.util.*;
@RestController public class C { @Autowired S1 s; @GetMapping("/a") public String a(V v) { s.noTx(v); s.ro(v); s.swallow(v); s.build(1L); s.anon(); return s.kind(v, ""); } }
```

`src/main/resources/M.xml`

```xml
<mapper namespace="a.M"><select id="one">select * from T where NO = #{no}</select><select id="list">select * from T where GB=#{gb} and NO=#{no} and NM=#{nm}</select><insert id="ins">insert into T values (#{no}, #{gb}, #{nm})</insert><update id="upd">update T set GB=#{gb} where NO=#{no}</update><delete id="del">delete from T where NO=#{no}</delete><select id="cnt">select count(*) from T where NO=#{no}</select></mapper>
```

### 결과: S1

```
=== S1 (service)  @Service impl  up [["Base.save","a.Base",0]]
  주입 s2: S2 → S2 Autowired used 2 
  주입 m: M → M (매퍼) Autowired used 0,1,2,3,4,5,6 

 public void ro(v:V) 1줄 cx1 deep0 js 2 tx {"own":true,"ro":true,"text":"@Transactional(readOnly = true)"} doc {"d":"읽기만 하는 줄 알았는데 저장한다"}
  7 [do] m.upd(v)
     SQL M.upd {gb=in:v.gb «구분»; no=in:v.no «번호»}
  ! warn | 읽기 전용 트랜잭션에서 저장 | readOnly = true 인데 M.upd 을(를) 실행합니다. DB나 드라이버에 따라 오류가 나거나 저장되지 않습니다. | 7

 public void noTx(v:V) 1줄 cx1 deep0 js 1 tx undefined doc undefined
  8 [do] m.ins(v)
     SQL M.ins {no=in:v.no «번호»; gb=in:v.gb «구분»; nm=in:v.nm}
  8 [do] m.upd(v)
     SQL M.upd {gb=in:v.gb «구분»; no=in:v.no «번호»}
  ! warn | 트랜잭션 없는 여러 건 저장 | M.ins, M.upd 을(를) 트랜잭션 없이 실행합니다. 중간에 실패하면 앞의 것만 저장됩니다. | 8

 public void swallow(v:V) 6줄 cx3 deep1 js 3 tx {"own":true,"roll":["Exception"],"text":"@Transactional(rollbackFor = Exception.class)"} doc undefined
  11 [try] 
    11 [do] m.ins(v)
       SQL M.ins {no=in:v.no «번호»; gb=in:v.gb «구분»; nm=in:v.nm}
    11 [do] save(v)
       → Base.save «공통 저장» j4 #0
  ~ DuplicateKeyException | DataIntegrityViolationException e // 중복은 무시 
  ~ Exception e 
    13 [throw] RuntimeException("실패")
  finally
    14 [do] s2.log("끝")
       → S2.log #0
  ! info | 오류를 잡아 되돌려지지 않음 | DuplicateKeyException | DataIntegrityViolationException 을(를) 잡고 다시 던지지 않아, 오류가 나도 트랜잭션이 되돌려지지 않고 그때까지 바꾼 내용이 저장됩니다(M.ins). | 12
  ! info | 원래 오류를 잃음 | Exception 을(를) 잡아 다른 오류로 바꾸면서 원래 오류(e)를 넘기지도 기록하지도 않습니다. 원인을 찾기 어렵습니다. | 13

 public String kind(v:V, unused:String(안 씀)) 19줄 cx8 deep1 js 9 tx undefined doc undefined
  17 [do] one:V ← m.one(v.getNo())   뜻 [["v.getNo()",null,"번호"]]
     SQL M.one {no=set:v.getNo()}
  18 [do] nm:String ← one.getGb()   뜻 [["one.getGb()",null,"구분"]]
  19 [switch] nm
  ~ "N" // 신규 
    20 [set] v 
       · gb = Gb.NEW.getCode() @20 «구분» [["Gb.NEW","\"N\"","신규"]]
  ~ "O", "X" 
    21 [ret] "old"
  ~ 그 외 
    21 [throw] IllegalStateException()
  22 [if] v.getNo() == null   뜻 [["v.getNo()",null,"번호"]]
    24 [do] m.ins(v)   // 번호가 없으면 새로 만든다
       SQL M.ins {no=in:v.no «번호»; gb=set:Gb.NEW.getCode()@20 when nm = "N" «구분»; nm=in:v.nm}
  else
    25 [if] v.getGb() != null && v.getNo() > 0   // 있으면 고친다   뜻 [["v.getGb()",null,"구분"],["v.getNo()",null,"번호"]]
      26 [do] m.upd(v)
         SQL M.upd {gb=set:Gb.NEW.getCode()@20 when nm = "N" «구분»; no=in:v.no «번호»}
    else // 둘 다 아니면 지운다
      30 [do] m.del(v.getNo())   뜻 [["v.getNo()",null,"번호"]]
         SQL M.del {no=set:v.getNo()}
      31 [c]    // 이후 처리 없음
  33 [ret] v.getNo() > 0 ? "a" : "b"   뜻 [["v.getNo()",null,"번호"]]
  ! info | 결과가 없을 때를 확인하지 않음 | M.one 의 결과가 없으면 one 이(가) 비어 있어 one.getGb() 에서 오류(NullPointerException)가 납니다. 이 메서드에서 확인하는 코드를 찾지 못했습니다. | 18

 public void build(no:Long) 16줄 cx2 deep1 js 5 tx undefined doc undefined
  36 [do] v:V ← V.builder().no(no).gb("N").build()   // 번호
     · no = no @36 «번호» 
     · gb = "N" @37 «구분» 
  39 [do] m.ins(v)
     SQL M.ins {no=set:no@36 «번호»; gb=set:"N"@37 «구분»; nm=none:}
  40 [do] p:Map<String, Object> ← new HashMap<>()
  41 [set] p 
     · gb = "N" @41 «신규만» 
     · no = no @42  
  43 [do] l:List<V> ← m.list(p)
     SQL M.list {gb=set:"N"@41; no=set:no@42; nm=none:}
  44 [loop] int i = 0; i < l.size(); i++
    44 [do] m.del(l.get(i).getNo())   뜻 [["l.get(i).getNo()",null,"번호"]]
       SQL M.del × {no=set:l.get(i).getNo()}
  45 [do] l.forEach(x -> m.upd(x))
    45 [loop] x
      45 [do] m.upd(x)
         SQL M.upd × {gb=res:x.gb «구분»; no=res:x.no «번호»}
  46 [do] l.stream().map(V::getNo).forEach(m::del)
     SQL M.del ×
  47 [do] async()
     → S1.async j6 #5
  48 [do] new S2().log("x")
     → S2.log #0
  49 [do] c:int ← m.cnt(no)
     SQL M.cnt {no=in:no}
  ! warn | 트랜잭션 없는 여러 건 저장 | M.ins, M.del, M.upd 을(를) 트랜잭션 없이 실행합니다. 중간에 실패하면 앞의 것만 저장됩니다. | 35
  ! warn | 적용되지 않는 @Async | 같은 클래스의 async 을(를) 직접 불러 @Async(비동기)가 적용되지 않습니다. | 47
  ! warn | 직접 만든 스프링 빈 | new S2() 로 만들면 스프링이 주입을 하지 않아 안의 필드가 비어 있습니다. 주입받아 써야 합니다. | 48
  ! info | 값을 넣지 않은 SQL 입력 | 새로 만든 v 에 nm 을(를) 넣는 코드가 보이지 않는데 M.ins 이(가) 씁니다. 빈 값으로 실행됩니다. | 39
  ! info | 값을 넣지 않은 SQL 입력 | 새로 만든 p 에 nm 을(를) 넣는 코드가 보이지 않는데 M.list 이(가) 씁니다. 빈 값으로 실행됩니다. | 43
  ! info | 반복문 안에서 저장 | M.del 을(를) 항목마다 한 번씩 실행합니다. 건수가 많으면 한 번에 처리하는 SQL(foreach, batch)로 줄일 수 있습니다. | 44
  ! info | 반복문 안에서 저장 | M.upd 을(를) 항목마다 한 번씩 실행합니다. 건수가 많으면 한 번에 처리하는 SQL(foreach, batch)로 줄일 수 있습니다. | 45
  ! info | 반복문 안에서 저장 | M.del 을(를) 항목마다 한 번씩 실행합니다. 건수가 많으면 한 번에 처리하는 SQL(foreach, batch)로 줄일 수 있습니다. | 46
  ! info | 쓰지 않는 변수 | c 에 담은 값을 쓰지 않습니다. | 49

 public void async() 1줄 cx1 deep0 js 6 tx undefined doc undefined
  51 [do] m.del(1L)
     SQL M.del {no=set:1L}

 public void anon() 1줄 cx3 deep2 js 7 tx undefined doc undefined
  52 [do] run(new Runnable() { … })
     → S1.run #7
    52 [fn] Runnable.run
      52 [do] m.del(2L)
         SQL M.del {no=set:2L}
  52 [loop] true
    52 [if] m.cnt(1L) > 0
       SQL M.cnt × {no=set:1L}
      52 [brk] break

  void run(r:Runnable(안 씀)) 1줄 cx1 deep0 js undefined tx undefined doc undefined
```

## 9.3 지적하지 않아야 하는 것

9.2의 `V`, `M`을 쓰는 빈에 아래 메서드를 넣었을 때, `count`의 `함께 쓰는 필드를 바꿈`(info) 말고는 아무것도 나오지 않아야 합니다.

```java
public List<V> all() { if (cache == null) { cache = m.list(null); } return cache; }          // 한 번만 채우는 캐시
public synchronized void keep(V v) { cache = List.of(v); }                                    // 잠그고 바꿈
public void mark(V v) { last = v; }                                                           // last 는 volatile
public void count() { hit++; }
public String ok(Long no) { V v = m.one(no); if (v == null) return ""; return v.getGb(); }
public String ok2(Long no) { V v = m.one(no); Assert.notNull(v, "없음"); return v.getGb(); }
@Transactional public void rethrow(V v) { try { m.ins(v); } catch (Exception e) { log.error("실패", e); throw e; } }
@Transactional public void mark2(V v) { try { m.ins(v); } catch (Exception e) { TransactionAspectSupport.currentTransactionStatus().setRollbackOnly(); } }
@Transactional(rollbackFor = Exception.class) public void roll(V v) throws Exception { m.ins(v); throw new Exception("x"); }
@Transactional public void biz(V v) { m.ins(v); throw new IllegalStateException("x"); }
public void either(V v) { if (v.getNo() == null) { m.ins(v); return; } m.upd(v); }            // 하나만 실행됨
public void skip() { try { m.cnt(1L); } catch (Exception ignored) { } try (V r = m.one(1L)) { m.cnt(2L); } }
```

## 9.4 점검 탭에 올라가는 것

| 예제 | 경고 (종류, 대상, 줄) |
|---|---|
| 9.1 | 요청끼리 섞일 수 있는 필드 `OrderServiceImpl` 71 / 문자열을 ==로 비교 `OrderServiceImpl.checkStatus` 67 / 되돌리지 않는 예외 `OrderServiceImpl.closeAll` 87 |
| 9.2 | 트랜잭션 없는 여러 건 쓰기 `GET /a` / 읽기 전용 트랜잭션에서 저장 `S1.ro` / 적용되지 않는 @Async `S1.build` / 직접 만든 스프링 빈 `S1.build` |

9.1의 `OrderController.cancel`은 나오지 않아야 합니다. 저장이 여러 건이지만 `@Transactional`인 `OrderServiceImpl.cancel` 안에서 일어납니다.

9.2의 `V`, `M`에 아래를 더했을 때의 결과입니다.

```java
@Service class In  { @Transactional void two(V v) { m.ins(v); m.upd(v); }   @Transactional(propagation = REQUIRES_NEW) void log(V v) { m.ins(v); }
                     void raw(V v) { m.ins(v); m.upd(v); }                  void one(V v) { m.ins(v); } }
@Service class Out { void call(V v) { in.two(v); }   void chain(V v) { in.raw(v); }   void sum(V v) { in.one(v); m.upd(v); }
                     @Transactional(readOnly = true) void ro(V v) { in.log(v); }
                     @Transactional void safe(V v) { try { in.two(v); } catch (Exception e) { log.warn("x", e); } }
                     @Transactional void lost(V v) { try { in.raw(v); } catch (Exception e) { log.warn("x", e); } } }
class W implements ItemWriter<V> { void write(List<? extends V> l) { for (V v : l) m.ins(v); in.raw(l.get(0)); } }     // Step 에 등록됨
@RestController: GET /call → out.call,  GET /chain → out.chain,  GET /alt → if (…) in.one(v); else in.one(v);
```

- 창에서 경고가 나오는 것은 `Out.sum`(여러 건 저장)과 `Out.lost`(오류를 잡아 되돌려지지 않음)뿐입니다. `In.raw`는 배치에서도 부르므로 트랜잭션 안일 수 있어 말하지 않습니다.
- 점검 탭에는 여기에 `GET /chain`(여러 건 쓰기)이 더해집니다.

## 9.5 주석 읽기

| 주석 | 결과 |
|---|---|
| `/** <pre> 1. 메소드명 : save / 2. 설명 : 저장한다 / 3. 작성자 : 아무개 </pre> @param a 값 {@link X} (다음 줄) 이어서 @param b @return 건수 */` | 설명 `저장한다`, a `값 X 이어서`, 돌려주는 값 `건수` |
| `/** @Description : 주문 취소 */` | 설명 `주문 취소` |
| `// ===== 저장 =====` | `저장` |
| `// -----------` | 없음 |
| `/* vo.setA(1); (다음 줄) mapper.update(vo); */` | 주석 처리된 코드 |
| `// TODO 지우기`, `// 추후 변경 예정`, `// 하드코딩` | 할 일 |
| `// 임시저장한다`, `// 주문을 확인한다` | 보통 주석 |
