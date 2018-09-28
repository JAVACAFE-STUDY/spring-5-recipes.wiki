## 과제 
특정 POJO는 사용되기 전에 특정 초기화 작업을 해주어야만 한다. 예를들면, 파일 오픈, 네트워크/데이터베이스 컨넥션 오픈, 메모리 할당 등이 있다.
또한 라이프 사이클에 따라 POJO가 폐기되기 전에 특정 작업을 해주어야 할수 도 있다.

## 해결책
* **initMethod**를 세팅하여 초기화/폐기 콜백 메서드를 명시할 수 있다.
* **@PostConstruct** **@PreDestroy**를 선언한 POJO 메소드를 통해서 초기화/폐기 콜백 메서드를 명시할 수 있다.
* **@Lazy** 애너테이션을 통해 빈이 필요한 시점이 올 때 초기화를 할 수 있다.
* **@DependsOn** 애너테이션에 이 전에 초기화가 필요한 빈을 설정하여 빈 간에 디펜던시를 해결 할 수 있다.

## 풀이

```java
package com.apress.springrecipes.shop;

import java.io.*;
import java.util.Date;

public class Cashier {
  private String fileName;
  private String path;
  private BufferedWriter writer;
  
  public void setFileName(String fileName) {
    this.fileName = fileName;
  }
  
  public void setPath(String path) {
    this.path = path;
  }
  public void openFile() throws IOException {
    File targetDir = new File(path);
    if (!targetDir.exists()) {
      targetDir.mkdir();
    }
  
    File checkoutFile = new File(path, fileName + ".txt");
    if (!checkoutFile.exists()) {
      checkoutFile.createNewFile();
    }
    writer = new BufferedWriter(new OutputStreamWriter(
    new FileOutputStream(checkoutFile, true)));
  }
  
  public void checkout(ShoppingCart cart) throws IOException {
    writer.write(new Date() + "\t" + cart.getItems() + "\r\n");
    writer.flush();
  }
  
  public void closeFile() throws IOException {
    writer.close();
  }
}
```
```java 
@Configuration
public class ShopConfiguration {

  @Bean(initMethod = "openFile", destroyMethod = "closeFile")
  public Cashier cashier() {
    String path = System.getProperty("java.io.tmpdir") + "/cashier";
    Cashier c1 = new Cashier();
    c1.setFileName("checkout");
    c1.setPath(path);
    return c1;
  }
}
```
#### POJO 초기화 및 폐기화 콜백 함수 정의하기
```java
@Component
public class Cashier {
  @Value("checkout")
  private String fileName;
  @Value("c:/Windows/Temp/cashier")
  private String path;
  private BufferedWriter writer;

  public void setFileName(String fileName) {
    this.fileName = fileName;
  }
  
  public void setPath(String path) {
    this.path = path;
  }
  
  @PostConstruct
  public void openFile() throws IOException {
    File targetDir = new File(path);
    if (!targetDir.exists()) {
      targetDir.mkdir();
    }
    File checkoutFile = new File(path, fileName + ".txt");
    if(!checkoutFile.exists()) {
      checkoutFile.createNewFile();
    }
    writer = new BufferedWriter(new OutputStreamWriter(
    new FileOutputStream(checkoutFile, true)));
  }
  
  public void checkout(ShoppingCart cart) throws IOException {
    writer.write(new Date() + "\t" +cart.getItems() + "\r\n");
    writer.flush();
  }
  
  @PreDestroy
    public void closeFile() throws IOException {
    writer.close();
  }
}
```
#### POJO Lazy 초기화 정의하기
```java
package com.apress.springrecipes.shop;
...
import org.springframework.stereotype.Component;
import org.springframework.context.annotation.Scope;
import org.springframework.context.annotation.Lazy;

@Component
@Scope("prototype")
@Lazy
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
#### POJO들 간에 디펜던시 정의하기
```java
package com.apress.springrecipes.sequence.config;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.DependsOn;
import org.springframework.context.annotation.Configuration;
import com.apress.springrecipes.sequence.DatePrefixGenerator;
import com.apress.springrecipes.sequence.NumberPrefixGenerator;
import com.apress.springrecipes.sequence.SequenceGenerator;

@Configuration
public class SequenceConfiguration {

  @Bean
  @DependsOn("datePrefixGenerator")
  public SequenceGenerator sequenceGenerator() {
    SequenceGenerator sequence= new SequenceGenerator();
    sequence.setInitial(100000);
    sequence.setSuffix("A");
    return sequence;
  }
}
```