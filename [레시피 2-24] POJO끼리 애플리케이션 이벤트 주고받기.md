# [레시피 2-24] POJO끼리 애플리케이션 이벤트 주고받기

## 과제
POJO들이 서로 통신할 때에는 대부분 송신기가 수신기를 찾아 그 메서드를 호출합니다. 이 처럼 송신기가 반드시 수신기를 인지해야 하는 구조는 단순하고 직접적인 통신이 가능하지만 양측 POJO가 서로 단단히 결합할 수 밖에 없습니다.

IoC 컨테이너는 POJO가 구현체가 아닌, 인터페이스를 사용해서 소통하므로 이러한 결합도를 낮츨수 있습니다.

## 해결책
* 스프링 애플리케이션 컨텍스트는 빈 간의 이벤트 기반 통신을 지원합니다.
* 송수신기의 결합을 느슨하게 엮어 송신기와 수신기가 누가 이벤트를 발행했는지 알필요 없게 한다.


## 풀이

### 이벤트 정의

```java
public class CheckoutEvent extends ApplicationEvent {

    private final String cart;
    private final Date date;

    public CheckoutEvent(String cart, Date date) {
        super(cart);
        this.cart = cart;
        this.date = date;
    }

    public String getCart() {
        return cart;
    }

    public Date getDate() {
        return date;
    }
}
```
* 쇼핑 카트를 체크아웃하면 Casger 빈이 체크아웃 시각이 기록된 CheckoutEvent를 발생

### 이벤트 발행하기

```java
@Component("cashier")
public class Cashier implements ApplicationEventPublisherAware {

    @Autowired
    private ApplicationEventPublisher applicationEventPublisher;

    @Override
    public void setApplicationEventPublisher(ApplicationEventPublisher applicationEventPublisher) {
        this.applicationEventPublisher = applicationEventPublisher;
    }

    public void checkout(String cart){
        CheckoutEvent event = new CheckoutEvent("cart", new Date());
        applicationEventPublisher.publishEvent(event);

    }
}
```


### 이벤트 리스닝하기
```java
@Component
public class CheckoutListener{

    @EventListener
    public void onApplicationEvent(CheckoutEvent event) {
        System.out.println("Checkout event : " + event.getDate());
    }
}
```
