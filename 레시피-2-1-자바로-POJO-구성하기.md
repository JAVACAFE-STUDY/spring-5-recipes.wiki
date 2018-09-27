## 과제 
* 스프링 IoC 컨테이너에서 에노테이션을 붙여 POJO를 관리하세요 

## 해결책
* 먼저 POJO 클래스를 설계합니다. @Configuration, @Bean을 붙인 자바 구성 클래스를 만들거나 @Component, @Repository, @Service, 
  @Controller 등을 붙인 자바 컴포넌트를 구성합니다. IoC 컨테이너는 이렇게 에너테이션을 붙인 자바 클래스를  스캐닝 탐색하여 
  에플리케이션의 일부인 것처럼 POJO 인스턴트/빈을 구성합니다 

## 풀이

```java 
package com.apress.springrecipes.sequence;
import java.util.concurrent.atomic.AtomicInteger;
public class SequenceGenerator {
 private String prefix;
 private String suffix;
 private int initial;
 private final AtomicInteger counter = new AtomicInteger();
 public SequenceGenerator() {
 }
 public void setPrefix(String prefix) {
 this.prefix = prefix;
 }
 public void setSuffix(String suffix) {
 this.suffix = suffix;
 }
 public void setInitial(int initial) {
 this.initial = initial;
 }

}
```
## 구성 클래스에서 @Configuration 과 @Bean을 붙여 자바 POJO 생성
* 자바를 구성 클래스에 초기값을 지정하여 IOC 컨테이너에서 POJO 인스턴스를 정의할 수 있습니다.

```java
package com.apress.springrecipes.sequence.config;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import com.apress.springrecipes.sequence.SequenceGenerator;
@Configuration
public class SequenceGeneratorConfiguration {
 @Bean
 public SequenceGenerator sequenceGenerator() {
 SequenceGenerator seqgen = new SequenceGenerator();
 seqgen.setPrefix("30");
 seqgen.setSuffix("A");
 seqgen.setInitial("100000");
 return seqgen;
 }
}

```
* IOC 컨테이너를 초기화하여 애너테이션 스캐닝하기

`
ApplicationContext context = new AnnotationConfigApplicationContext
 (SequenceGeneratorConfiguration.class);
`

* Ioc 컨테이너에서 POJO 인스턴스/빈 가져오기

`SequenceGenerator generator =
 (SequenceGenerator) context.getBean("sequenceGenerator");`
