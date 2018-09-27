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
ApplicationContext context = new AnnotationConfigApplicationContext (SequenceGeneratorConfiguration.class);
`

* Ioc 컨테이너에서 POJO 인스턴스/빈 가져오기
-캐스팅 O -
`SequenceGenerator generator =(SequenceGenerator) context.getBean("sequenceGenerator");`
-캐스팅 x -
`SequenceGenerator generator = context.getBean("sequenceGenerator",SequenceGenerator.class);`
-Bean 하나일 경우 -
`SequenceGenerator generator = context.getBean(SequenceGenerator.class);`

## 실핼결과
```java

public class Main {
 public static void main(String[] args) {
 ApplicationContext context =
 new AnnotationConfigApplicationContext(SequenceGeneratorConfiguration.class);
 SequenceGenerator generator = context.getBean(SequenceGenerator.class);
 System.out.println(generator.getSequence());
 System.out.println(generator.getSequence());
 }
}
If everything is available in the Java classpath (the SequenceGenerator POJO class and the Spring JAR
dependencies), you should see the following output, along with some logging messages:

```
`
30100000A
30100001A
` 

## POJO 클래스에 @COmponent를 붙여 DAO 빈 생성하기 

```java
@Component("sequenceDao")
public class SequenceDaoImpl implements SequenceDao {
 private final Map<String, Sequence> sequences = new HashMap<>();
 private final Map<String, AtomicInteger> values = new HashMap<>();
 public SequenceDaoImpl() {
 sequences.put("IT", new Sequence("IT", "30", "A"));
 values.put("IT", new AtomicInteger(10000));
 }
 public Sequence getSequence(String sequenceId) {
 return sequences.get(sequenceId);
 }
 public int getNextValue(String sequenceId) {
 AtomicInteger value = values.get(sequenceId);
 return value.getAndIncrement();
 }
```

## 애너테이션을 스캐닝하는 필터로 IoC 컨테이너 초기화하기 

```java
@ComponentScan(
 includeFilters = {
 @ComponentScan.Filter(
 type = FilterType.REGEX,
 pattern = {"com.apress.springrecipes.sequence.*Dao",
"com.apress.springrecipes.sequence.*Service"})
 },
 excludeFilters = {
 @ComponentScan.Filter(
 type = FilterType.ANNOTATION,
 classes = {org.springframework.stereotype.Controller.class}) }
 )
```

## IoC 컨테이너에서 POJO 인스턴트/빈 가져오기 

```java
package com.apress.springrecipes.sequence;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
public class Main {
 public static void main(String[] args) {
 ApplicationContext context =
 new AnnotationConfigApplicationContext("com.apress.springrecipes.sequence");
 SequenceDao sequenceDao = context.getBean(SequenceDao.class);
 System.out.println(sequenceDao.getNextValue("IT"));
 System.out.println(sequenceDao.getNextValue("IT"));
 }
}
```

