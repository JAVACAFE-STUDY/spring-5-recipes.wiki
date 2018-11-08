## 과제 
* 빈 구성 파일에 트랜잭션을 선언하려면 포인트컷, 어드바이스, 어드바이저 같은 AOP 지식이 필수라서 관련지식이 부족한 개발자는 선언적으로 트랜재션을 과
  련 지식이 부족한 개발자는 선언적으로 트랜잭션을 관리하는 데 어려움을 겪을지도 모릅니다 

## 해결책 
* 스프링에서는 각각 트랜잭션을 적용할 메서드에 @Transactional 구성 클래스에는 @EnableTransactionManagement을 붙여 트랜젝션을 선언합니다 

## 풀이
* 메서드에 @Transactional만 붙이면 트랜잰션이 걸린 메서드로 선언됩니다. 주의할 점은, 스프링 AOP가 프록시 기반으로 움직이는 한계 때문에 public 
  메서드에만 이런 방법이 통한다 

```java

package com.apress.springrecipes.bookshop;
import org.springframework.jdbc.core.support.JdbcDaoSupport;
import org.springframework.transaction.annotation.Transactional; public class JdbcBookShop extends JdbcDaoSupport implements BookShop {
@Transactional
public void purchase(final String isbn, final String username) {

int price = getJdbcTemplate().queryForObject("SELECT PRICE FROM BOOK WHERE ISBN = ?", Integer.class, isbn);

getJdbcTemplate().update("UPDATE BOOK_STOCK SET STOCK = STOCK - 1 WHERE ISBN = ?", isbn);

getJdbcTemplate().update("UPDATE ACCOUNT SET BALANCE = BALANCE - ? WHERE USERNAME = ?", price, username);

} }
```

```java
@Configuration
@EnableTransactionManagement
public class BookstoreConfiguration { ... }
```