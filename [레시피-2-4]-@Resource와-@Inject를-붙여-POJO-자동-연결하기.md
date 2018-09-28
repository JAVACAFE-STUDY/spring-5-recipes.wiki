## 과제 

스프링 전용 @Autowierd 대신, 자바 표준 에너테이션 @Resource, @Inject로 POJO를 자동 연결하여 참조 

## 풀이 

앞 레시피에서 등장한 @Autowired는 스프링 프레임워크, 구체적인으로는 factory.anntation 패키지에 속해 있어서 스프링에서만 쓸수 있음
스프링 @Autowierd를 처음 선보인 지 얼마 지나지 않아 자바 진영에서도 동일한 기능의 애너테이션을 여럿 표준화했습니다

##  @Resource Annotation로 POJO 자동 연결하기 

타입으로 POJO를 찾아 자동 연결하는 기능은 @Resource나 @Autowired나 마찬가지입니다 예를 들어 다음 코드에서 PrefixGenerator 프로퍼티에  
@Resource를 붙이면 PrefixGenerator형 POJO가 자동 연결됩니다 

```java 
package com.apress.springrecipes.sequence;
import javax.annotation.Resource;
public class SequenceGenerator {
 @Resource
 private PrefixGenerator prefixGenerator;
 ...
}
```

## @Inject로 POJO 자동 연결하기 

```java 
package com.apress.springrecipes.sequence;
import javax.inject.Inject;
public class SequenceGenerator {
 @Inject @DataPrefixAnnotation
 private PrefixGenerator prefixGenerator;
 ...
}

```