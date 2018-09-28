## 과제 
@Component와 같은 annotation을 이용하여 POJO 인스턴스를 선언할 때, 상황에 따라 default scope이 아닌 목적에 맞는 scope을 설정해야 한다.

## 해결책
bean의 scope은 **@Scope** 어노테이션을 이용한다. 스프링에서 **scope 설정을 별도로 하지 않으면 singletone으로 세팅**이되고, 이는 IoC container내에서 bean 하나에 instance 하나만 생성한다. 그리고 이 instance들은 IoC 컨테이너 영역에서 공유되고 사용되어진다.
아래 표를 참고하여 목적에 적합한 scope를 설정해줄 수 있다.

Scope | Description
------------ | -------------
singleton | Creates a single bean instance per Spring IoC container
prototype | Creates a new bean instance each time when requested
request | Creates a single bean instance per HTTP request; valid only in the context of a web application
session | Creates a single bean instance per HTTP session; valid only in the context of a web application
globalSession | Creates a single bean instance per global HTTP session; valid only in the context of a portal application

## 풀이

* ShoppingCart class 생성

```java 
package com.apress.springrecipes.shop;
...
@Component
public class ShoppingCart {

  private List<Product> items = new ArrayList<>();
  
  public void addItem(Product item) {
    items.add(item);
  }
  
  public List<Product> getItems() {
    return items;
  }
}
```

* ShoppingCart에 담길 product bean들 생성

```java 
package com.apress.springrecipes.shop.config;

import com.apress.springrecipes.shop.Battery;
import com.apress.springrecipes.shop.Disc;
import com.apress.springrecipes.shop.Product;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan("com.apress.springrecipes.shop")
public class ShopConfiguration {

  @Bean
  public Product aaa() {
    Battery p1 = new Battery();
    p1.setName("AAA");
    p1.setPrice(2.5);
    p1.setRechargeable(true);
    return p1;
  }
  
  @Bean
  public Product cdrw() {
    Disc p2 = new Disc("CD-RW", 1.5);
    p2.setCapacity(700);
    return p2;
  }
  @Bean
  public Product dvdrw() {
    Disc p2 = new Disc("DVD-RW", 3.0);
    p2.setCapacity(700);
    return p2;
  }
}
```
* 첫번째 customer가 shopping cart를 가져와 상품 2개를 담는다.<br/>두번째 customer가 shopping cart를 가져와 다른 상품 1개를 담는다.

```java 
package com.apress.springrecipes.shop;

import com.apress.springrecipes.shop.config.ShopConfiguration;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Main {
  public static void main(String[] args) throws Exception {
    ApplicationContext context = new AnnotationConfigApplicationContext(ShopConfiguration.class);

    Product aaa = context.getBean("aaa", Product.class);
    Product cdrw = context.getBean("cdrw", Product.class);
    Product dvdrw = context.getBean("dvdrw", Product.class);

    ShoppingCart cart1 = context.getBean("shoppingCart", ShoppingCart.class);
    cart1.addItem(aaa);
    cart1.addItem(cdrw);
    System.out.println("Shopping cart 1 contains " + cart1.getItems());

    ShoppingCart cart2 = context.getBean("shoppingCart", ShoppingCart.class);
    cart2.addItem(dvdrw);
    System.out.println("Shopping cart 2 contains " + cart2.getItems());
  }
}
```

* 실행 결과

```
Shopping cart 1 contains [AAA 2.5, CD-RW 1.5]
Shopping cart 2 contains [AAA 2.5, CD-RW 1.5, DVD-RW 3.0]
```
**스프링 default bean의 scope은 singleton**이다. 이렇게되면 스프링은 IoC container당 하나의 shopping cart instance만 생성하게 된다.<br/>
customer 마다 다른 shopping cart를 할당해주기 위해서는 shoppingCart bean의 scope 설정을 **prototype**으로 설정하면 된다.<br/> 그러면 Spring은 getBean() 메소드가 호출될 때 마다 새로운 instance를 생성하여 반환해준다.
* Scope 설정

```java
package com.apress.springrecipes.shop;
...
import org.springframework.stereotype.Component;
import org.springframework.context.annotation.Scope;

@Component
@Scope("prototype")
public class ShoppingCart { ... }
```
* 실행 결과

```
Shopping cart 1 contains [AAA 2.5, CD-RW 1.5]
Shopping cart 2 contains [DVD-RW 3.0]
```

