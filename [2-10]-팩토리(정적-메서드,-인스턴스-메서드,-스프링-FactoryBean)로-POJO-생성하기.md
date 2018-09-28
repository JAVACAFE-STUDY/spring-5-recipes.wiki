# 과제 
* 정적/인스턴스 팩토리 메소드를 써서 IoC 컨테이너에 POJO 인스턴스를 생성. 
*  객체 생성 로직을 정적 메서드나 다른 객체 인스턴스 메서드 내부로 캡슐화 하는 것. 
*  객체가 필요한 클라이언트는 생성 로직은 알 필요없이 메서드를 호출해 쓰면 됨

# 해결책
*  자바 구성 클래스의 @Bean 메서드는 (일반 자바 구문으로) 정적 팩토리를 호출하거나 인스턴스 팩토리 메서드를 호출해서 POJO를 생성
*  스프링은 FactoryBean 인터페이스를 상속한 간편한 템플릿 클래스 AbstractFactoryBean을 제공

# 풀이
* 스프링에서 팩토리 메서드를 정의, 활용하는 방법 : 팩토리 메서드 사용법을 배운다음 인스턴스 팩토리 메서드와 스프링의 팩토리 빈까지 다룸

# 정적 팩토리 메서드로 POJO 생성하기
```java
public class ProductCreator {
     public static Product createProduct(String productId) {
         if("aaa".equals(productId)) {
              return new Battery("AAA", 2.5);
         } else if("cdrw".equals(productId)) {
              return new Disc("CD-RW", 1.5);
         } else if("dvdrw".equals(productId)) {
              return new Disc("DVD-RW", 3.0);
         }
         throw new IllegalArgumentException("Unknown product");
     }
}

```

* 자바 구성 클래스 @Bean 메서드에서는 일반 자바 구문으로 정적 팩토리 메서드를 호출해 POJO를 생성
