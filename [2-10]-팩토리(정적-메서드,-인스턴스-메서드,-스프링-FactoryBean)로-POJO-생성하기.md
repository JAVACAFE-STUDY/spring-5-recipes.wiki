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
```java
@Configuration
public class ShopConfiguration {
@Bean
public Product aaa() {
     return ProductCreator.createProduct("aaa");
}
@Bean
public Product cdrw() {
     return ProductCreator.createProduct("cdrw");
}
@Bean
public Product dvdrw() {
     return ProductCreator.createProduct("dvdrw");
}
```

* 인스턴스 팩토리 메서드로 POJO 생성하기
```java
// 맵을 구성해서 상품정보 담아두기
// 인스턴스 팩토리 메서드 createProduct()는 productId에 해당하는 상품을 맵에서 찾음
// 일치하는게 없으면 IllegalArgumentException 예외를 던짐 
public class ProductCreator {
   private Map<String, Product> products;
   public void setProducts(Map<String, Product> products) {
      this.products = products;
   }
   public Product createProduct(String productId) {
       if(product != null) {
           return product;
       }
       throw new IllegalArgumentException("Unknown product");
   }
}
```

```java
// ProductCreator에서 상품을 생성하려면 먼저 @Bean을 선언하여 팩토리값을 인스턴스화
// 퍼사드 역할을 하는 두번째 빈 선언
// 팩토리 호출하고 createProduct() 메서드를 호출해서 다른 빈들을 인스턴스화

@Configuration
public class ShopConfiguration {

@Bean
public ProductCreator productCreatorFactory() {
    ProductCreator factory = new ProductCreator();
    Map<String, Product> products = new HashMap<>();
    products.put("aaa", new Battery("AAA", 2.5));
    products.put("cdrw", new Battery("CD-RW", 1.5));
    products.put("dvdrw", new Battery("DVD-RW", 3.5));
    factory.setProducts(products);
    return factory;
}

@Bean
public Product aaa() {
   return productCreatorFactory().createProduct("aaa");
}
@Bean
public Product cdrw() {
   return productCreatorFactory().createProduct("cdrw");
}
@Bean
public Product dvdrw() {
   return productCreatorFactory().createProduct("dvdrw");
}
```

* 스프링 팩토리 빈으로 POJO 생성하기
```java
// 할인가가 적용된 상품을 생성하는 팩토리 빈을 작성
public class DiscountFactoryBean extends AbstractFactoryBean<Product> {
   private Product product;
   private double discount;
   
   public void setProduct(Product product) {
       this.product = product;
   }
   public void setDiscount(double discount) {
       this.discount = discount;
   }
   @Override 
   public Class<?> getObjectType() {
       return product.getClass();
   }
   @Override
   protected Product createInstance() throws Exception {
       product.setPrice(product.getPrice() * (1 - discount));
       return product;
   }
}
```

* 팩토리 빈은 제네릭 클래스 AbstractFactoryBean<T>를 상속하고 createInstance() 메서드를 오버라이드(재정의)해 대상 인스턴스 생성 
* 자동 연결 기능이 작동하도록 getObjectType() 메서드로 대상 빈 타입을 반환 
