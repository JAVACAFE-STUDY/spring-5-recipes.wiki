## 과제 
애플리케이션에서 구현하다보면 다양한 종류의 외부 리소스(텍스트, XML, 프로퍼티, 이미지 파일)의 데이터를 사용해야 한다. 
보통 이런 경우에는 리소스 종류에 따라 제공되는 API(혹은 코드)를 일일이 사용 및 구현해야한다.

## 해결책
스프링에서는 **@PorpertySource** 어노테이션을 이용하여 .properties 파일의 내용을 가져와 bean 프로퍼티에 설정할 수 있다.
또한, Resource loader mechanism을 통해 다양한 외부 리소스를 조회할 수 있는 통합 Resource 인터페이스를 제공한다. 
<br/>
이때 파라미터로 받게 되는 resource 경로는 prefix를 이용하여 구별된다.
* 파일 시스템으로부터 리소스를 로드할 경우 **file** prefix
* 클래스 경로로 부터 리소스를 로드할 경우 **classpath** prefix
* 웹으로부터 리소스를 로드할 경우 **URL 경로**를 지정
만약, 하나의 bean에 다른....

## 풀이

### POJO 인스턴스 값을 설정하기 위해 프로퍼티 파일의 데이터 사용하기

* discounts.properties

```properties
specialcustomer.discount=0.1
summer.discount=0.15
endofyear.discount=0.2
```

```java
package com.apress.springrecipes.shop.config;

import com.apress.springrecipes.shop.Battery;
import com.apress.springrecipes.shop.Disc;
import com.apress.springrecipes.shop.Product;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.PropertySource;
import org.springframework.context.support.PropertySourcesPlaceholderConfigurer;

@Configuration
@PropertySource("classpath:discounts.properties")
@ComponentScan("com.apress.springrecipes.shop")
public class ShopConfiguration {

  @Value("${endofyear.discount:0}")
  private double specialEndofyearDiscountField;

  @Bean
  public static PropertySourcesPlaceholderConfigurer
    propertySourcesPlaceholderConfigurer() {
    return new PropertySourcesPlaceholderConfigurer();
  }
  
  @Bean
  public Product dvdrw() {
    Disc p2 = new Disc("DVD-RW", 3.0, specialEndofyearDiscountField);
    p2.setCapacity(700);
    return p2;
  }
}
```

### 어떤 외부 리소스 파일로부터의 데이터를 사용하기 위해 POJO 내에 참조하여 사용하기

* banner.txt

```properties
*************************
* Welcome to My Shop! *
*************************
```

```java 
package com.apress.springrecipes.shop;

import org.springframework.core.io.Resource;
...
import javax.annotation.PostConstruct;
public class BannerLoader {

  private Resource banner;

  public void setBanner(Resource banner) {
    this.banner = banner;
  }

  @PostConstruct
  public void showBanner() throws IOException {
    InputStream in = banner.getInputStream();
    BufferedReader reader = new BufferedReader(new InputStreamReader(in));
    while (true) {
      String line = reader.readLine();
      if (line == null)
      break;
      System.out.println(line);
    }
    reader.close();
  }
}
```
```java 
@Configuration
@PropertySource("classpath:discounts.properties")
@ComponentScan("com.apress.springrecipes.shop")
public class ShopConfiguration {

  @Value("classpath:banner.txt")
  private Resource banner;
  
  @Bean
  public static PropertySourcesPlaceholderConfigurer propertySourcesPlaceholderConfigurer() {
    return new PropertySourcesPlaceholderConfigurer();
  }
  
  @Bean
  public BannerLoader bannerLoader() {
    BannerLoader bl = new BannerLoader();
    bl.setBanner(banner);
    return bl;
  }
}
```

#### 스프링 Resource mechanism을 직접 사용하기

```java
import org.springframework.core.io.ClassPathResource;
import org.springframework.core.io.support.PropertiesLoaderUtils;
...

...
public class Main {
  public static void main(String[] args) throws Exception {
    ...
    Resource resource = new ClassPathResource("discounts.properties");
    Properties props = PropertiesLoaderUtils.loadProperties(resource);
    System.out.println("And don't forget our discounts!");
    System.out.println(props);
  }
}
```

```java
//파일 시스템에 있는 외부 리소스
Resource resource = new FileSystemResource("c:/shop/banner.txt")
//URL을 통한 외부 리소스
Resource resource = new UrlResource("http://www.apress.com/")
```