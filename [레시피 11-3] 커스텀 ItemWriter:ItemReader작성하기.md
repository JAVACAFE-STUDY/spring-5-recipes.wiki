# [레시피 11-3] 커스텀 ItemWriter/ItemReader작성하기

## 과제
* 스프링 배치 자체로 접속 방법을 알 수 없은 리소스(RESS 피드, 기타...)와 통신하세요

## 해결책
ItemWriter/ItemReader를 직접 작성합니다. 인터페이스가 단순해서 구현 클래스도 별로하는 일이 없습니다.

## 풀이

### 커스텀 ItemReader 작성하기

```java
public class UserRegistrationItemReader implements ItemReader<UserRegistration> {

    private final UserRegistrationService userRegistrationService;

    public UserRegistrationItemReader(UserRegistrationService userRegistrationService) {
        this.userRegistrationService = userRegistrationService;
    }

    public UserRegistration read() throws Exception {
        final Date today = new Date();
        Collection<UserRegistration> registrations = userRegistrationService.getOutstandingUserRegistrationBatchForDate(1, today);
        return registrations.stream().findFirst().orElse(null);
    }
}
```
* 중요한 작업은 원격 서비스에게 넙깁니다. ItemReader<T> 인터페이스의 reade()메서드는 레코드 1개를 매개변수화한 아이템 타입으로 변환합니다.


### 커스텀 ItemWriter 작성하기
```java
public class UserRegistrationServiceItemWriter implements ItemWriter<UserRegistration> {

    private static final Logger logger = LoggerFactory.getLogger(UserRegistrationServiceItemWriter.class);

    // this is the client interface to an HTTP Invoker service.
    private final UserRegistrationService userRegistrationService;

    public UserRegistrationServiceItemWriter(UserRegistrationService userRegistrationService) {
        this.userRegistrationService = userRegistrationService;
    }

    /**
     * takes aggregated input from the reader and 'writes' them using a custom implementation.
     */
    public void write(List<?extends UserRegistration> items) throws Exception {
        items.forEach(this::write);
    }

    private void write(UserRegistration userRegistration) {
        UserRegistration registeredUserRegistration = userRegistrationService.registerUser(userRegistration);
        logger.debug("Registered: {}", registeredUserRegistration);

    }
}
```
* ItemWriter<T> 출력할 아이템 타입으로 매개변수화한 인터페이스로 구성됩니다.
* 주어진 타입의 객체리스트의 write() 메서드하나만 있습니다.