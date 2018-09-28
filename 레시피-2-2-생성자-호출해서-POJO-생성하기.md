## 레시피 2-2 생성자 호출해서 POJO 생성하기

## 과제 

IOC 컨테이너에서 생성자를 호출해서 POJO 인스턴스/빈을 생성하세요. 생성자를 호출하는 건 스프링에서 빈을 생성하는 가장 일반적이면서 
직접적인 방법입니다 . 자바 new 연산자로 객체를 생성하는 것과 같습니다 

## 해결책 

POJO 클래스에 생성자를 하나 이상 정의합니다. 자바 구성 클래스에서 IOC 컨테이너가 사용할 POJO 인스턴스값을 생성자로 설정한 다음 IOC 컨테이너를 인스턴스화해서 에너테이션을 붙인 자바 클래스를 스캐닝하도록 합니다. 그러면 POJO 인스턴스/빈을 마치 애플리케이션 일부처럼 엑세스할 수 있습니다 

## 풀이 

온라인 쇼피몰 애플리케이션을 개발할려고 합니다. 먼저 name. price 같은 프로퍼티를 지닌 POJO 클래스 Product를 작성합니다.
쇼핑몰은 다양한 상품을 취급하므로 product는 추상 클래스로 만들어 여러 하위 클래스가 상속하는 구조가 좋겠습니다 

```java
package com.apress.springrecipes.shop;
public abstract class Product {
 private String name;
 private double price;
 public Product() {}
 public Product(String name, double price) {
 this.name = name;
 this.price = price;
 }
 // Getters and Setters
 ...
 public String toString() {
 return name + " " + price;
 }
}

```

## 생성자 있는 POJO 클래스 작성하기 

```java
package com.apress.springrecipes.shop;
public class Battery extends Product {
 private boolean rechargeable;
 public Battery() {
 super();
 }
 public Battery(String name, double price) {
 super(name, price);
 }
 // Getters and Setters
 ...
}
package com.apress.springrecipes.shop;
public class Disc extends Product {
 private int capacity;

 public Disc() {
 super();
 }
 public Disc(String name, double price) {
 super(name, price);
 }
 // Getters and Setters
 ...
}

```

## 자바 구성 클래스 작성하기 

```java
package com.apress.springrecipes.shop.config;
import com.apress.springrecipes.shop.Battery;
import com.apress.springrecipes.shop.Disc;
import com.apress.springrecipes.shop.Product;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
@Configuration
public class ShopConfiguration {
 @Bean
 public Product aaa() {
 Battery p1 = new Battery("AAA", 2.5);
 p1.setRechargeable(true);
 return p1;
 }
 @Bean
 public Product cdrw() {
 Disc p2 = new Disc("CD-RW", 1.5);
 p2.setCapacity(700);
 return p2;
 }
}

```

