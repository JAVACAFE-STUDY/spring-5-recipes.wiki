## 과제 
애플리케이션 구성하는 POJO/빈 인스턴스들은 서로 함께 움직여 임무를 완수합니다. 애네테이션을 붙여 POJO 레퍼런스와 자동 연결하세요 

## 해결책
자바 구성 크래스에 정의된 POJO/빈 인스턴스들 사이의 참조 관계는 죠푼 자바 코드로도 맺어줄 수 있습니다. 필드, 세터 메서드, 생성자, 또는 
다른 아무 메서드에 @Autowired를 붙이면 POJO 레퍼런스를 자동 연결해 쓸 수 있습니다 

## 풀이 
생성자, 필드, 프로퍼티 자동 여결하는 방법을 차례로 소개하고 마지막에 자동 연결 관련 이슈의 해결 방법을 제시합니다 

## 자바 구성 클래스에서 POJO 참조하기 
```java 
package com.apress.springrecipes.sequence.config;
import com.apress.springrecipes.sequence.DatePrefixGenerator;
import com.apress.springrecipes.sequence.SequenceGenerator;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class SequenceConfiguration {
 @Bean
 public DatePrefixGenerator datePrefixGenerator() {
 DatePrefixGenerator dpg = new DatePrefixGenerator();
 dpg.setPattern("yyyyMMdd");
 return dpg;
 }
 @Bean
 public SequenceGenerator sequenceGenerator() {
 SequenceGenerator sequence = new SequenceGenerator();
 sequence.setInitial(100000);
 sequence.setSuffix("A");
 sequence.setPrefixGenerator(datePrefixGenerator());
 return sequence;
 }
}
```
## POJO 필드에 @Autowired를 붙여 자동 연결하기 
```java
 package com.apress.springrecipes.sequence;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;
@Component
public class SequenceService {
 @Autowired
 private SequenceDao sequenceDao;
 public void setSequenceDao(SequenceDao sequenceDao) {
 this.sequenceDao = sequenceDao;
 }

 public String generate(String sequenceId) {
 Sequence sequence = sequenceDao.getSequence(sequenceId);
 int value = sequenceDao.getNextValue(sequenceId);
 return sequence.getPrefix() + value + sequence.getSuffix();
 }
}
```
## @Autowired로 POJO 메서그와 생성자를 자동 연결하기, 자동연결을 선택적으로 적용하기

```java
package com.apress.springrecipes.sequence;
import org.springframework.beans.factory.annotation.Autowired;
public class SequenceGenerator {
 ...
 @Autowired
 public void setPrefixGenerator(PrefixGenerator prefixGenerator) {
 this.prefixGenerator = prefixGenerator;
 }
}
```
## @Primary로 모호한 자동 연결 명시하기 

```java
package com.apress.springrecipes.sequence;
...
import org.springframework.stereotype.Component;
import org.springframework.context.annotation.Primary;
@Component
@Primary
public class DatePrefixGenerator implements PrefixGenerator {
 public String getPrefix() {
 DateFormat formatter = new SimpleDateFormat("yyyyMMdd");
 return formatter.format(new Date());
 }
}
```
## @Qualifier로 모호한 자동 연결 명시하기 

```java
package com.apress.springrecipes.sequence;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Qualifier;
public class SequenceGenerator {
 @Autowired
 @Qualifier("datePrefixGenerator")
 private PrefixGenerator prefixGenerator;
 ...
}
```
## 여러 곳에 분산된 POJO 참조 문제 해결하기 

```java
package com.apress.springrecipes.sequence.config;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Import;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Configuration;
import com.apress.springrecipes.sequence.SequenceGenerator;
import com.apress.springrecipes.sequence.PrefixGenerator;
@Configuration
@Import(PrefixConfiguration.class)
public class SequenceConfiguration {
 @Value("#{datePrefixGenerator}")
 private PrefixGenerator prefixGenerator;
 @Bean
 public SequenceGenerator sequenceGenerator() {
 SequenceGenerator sequence= new SequenceGenerator();
 sequence.setInitial(100000);
 sequence.setSuffix("A");
 sequence.setPrefixGenerator(prefixGenerator);
 return sequence;
 }
```
