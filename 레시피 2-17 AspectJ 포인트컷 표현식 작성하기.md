# 레시피 2-17 AspectJ 포인트컷 표현식 작성하기

## 과제

- 조인포인트를 더 강력한 표현식 언어로 매치할 방법이 필요

## 해결책

- AspectJ는 다양한 종류의 조인포인트를 매치할 수 있는 강력한 표현식 언어를 제공
- AOP가 지원하는 조인포인트 대상은 IoC컨테이너 안에 선언된 빈에 국한된다.
- AOP에서는 AspecJ 포인트컷 언어를 활용해 포인트컷을 정의하며 런타임에 AspectJ 라이브러리를 이용해 포인터컷 표현식을 해석
- AOP에서 AspectJ 포인트컷 표현식을 작성할 경우 스프링 AOP가 Ioc 컨테이너 안에 있는 빈에만 조인포인트를 지원한다는 점을 기억, 이 스코프를 벗어나 포인트컷 표현식을 쓰면 `IllegalArgumentException` 예외가 발생한다.

## 풀이

- 스프링에 구현된 포인트컷 표현식 패턴을 알아보자
- 메시지 시그니처 패턴, 타입패턴에 따라 포인트컷을 작성하는 방법과 메서드 인수의 사용법을 잇달아 설명

## 메서드 시그니처 패턴

- 포인트컷 표현식의 가장 일반적인 모습은 시그니처를 기준으로 여러 메서드를 매치

앞쪽의 와일드카드는 수정자와 반환형에 상관없이, 뒷쪽 두 점은(..) 인수 개수에 상관없이 매치

```java
execution(* com.apress.springrecipes.calculator.ArithmeticCalculator.*(..))
```

대상 클래스나 인터페이스가 애스펙트와 같은 패키지에 있으면 패키지명은 생략 가능

```java
execution(* ArithmeticCalculator.*(..))
```

인터페이스에 선언된 모든 public 메서드를 매치하는 포인트컷 표현식

```java
execution(public * ArithmeticCalculator.*(..))
```

메서드 반환형을 특정하는 표현식

```java
execution(public double ArithmeticCalculator.*(..))
```

인수 목록을 제약 두는 표현식, 두 번째 이후 인수는 몇개 라도 상관없이 매치

```java
execution(public double ArithmeticCalculator.*(double, ..))
```

인수형과 개수가 정확히 매치되게 하는 표현식

```java
execution(public double ArithmeticCalculator.*(double, double))
```

- AspectJ에 탑재된 포인트컷 언어는 조인포트를 매치할 만큼 강력하지만 간혹 매치하고 싶은 메서드 사이에 공통 특성이 없는 경우도 있다. 이럴 떄에는 커스텀 애너테이션을 만들어 붙이면 된다.

```java
package com.apress.springrecipes.calculator; 

import java.lang.annotation.Documented; 
import java.lang.annotation.ElementType; 
import java.lang.annotation.Retention; 
import java.lang.annotation.RetentionPolicy; 
import java.lang.annotation.Target; 

@Target( { ElementType.METHOD, ElementType.TYPE }) 
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface LoggingRequired { 

} 
```

- 로깅이 필요한 메서드에 커스텀 애너테이션을 붙인다.
- 클래스 레벨에 붙이면 모든 메서드에 적용된다
- 단, 애너테이션은 상속되지 않으므로 인터페이스가 아닌, 구현 클래스에 붙어야 한다.

```java
package com.apress.springrecipes.calculator; 

@LoggingRequired 
public class ArithmeticCalculatorImpl implements ArithmeticCalculator { 

    public double add(double a, double b) { 
        ... 

    } 

    public double sub(double a, double b) { 
        ... 

    } 

    ... 
} 
```

그런 다음, 애너테이션을 붙인 클래스/메서드를 스캐닝 하도록 `@Pointcut`의 애너테이션 안에 포인트컷 표현식을 넣는다.

```java
package com.apress.springrecipes.calculator; 

import org.aspectj.lang.annotation.Aspect; 
import org.aspectj.lang.annotation.Pointcut; 

@Aspect
public class CalculatorPointcuts { 

	@Pointcut("annotation(com.apress.springrecipes.calculator.LoggingRequired)") 
    public void loggingOperation() {} 

} 
```

## 타입 시그니처 패턴

- 특정한 타입 내부의 모든 조인포인트를 매치하는 포인트컷 표현식이 있다
- AOP에 적용하면 그 타입 안에 구현된 메서드를 실행할 떄만 어드바이스가 적용되도록 포인트컷 적용 범위를 좁힐 수 있다

전체 메서드 실행 조인트를 매치

```java
within(com.apress.springrecipes.calculator.*)
```

하위 패키지도 함꼐 매치하려면 와일드카으 앞에 점 하나를 더 쓴다

```java
within(com.apress.springrecipes.calculator..*)
```

어느 한 클래스 내부에 구현된 메서드 실행 조인트를 매치

```java
within(com.apress.springrecipes.calculator.ArithmeticCalculatorImpl)
```

해당 클래스의 패키지가 애스펙트와 같으면 패키지명은 안 써도 된다

```java
within(ArithmeticCalculatorImpl)
```

인터페이스를 구현한 모든 클래스의 메서드 실행 조인포인트를 매치하려면 맨 뒤에 플러스(+) 기호를 덧붙입니다

```java
within(ArithmeticCalculator+)
```

커스텀 애너테이션은 클래스 또는 메서드 레벨에 적용 가능

```java
package com.apress.springrecipes.calculator; 

@LoggingRequired
public class ArithmeticCalculatorImpl implements ArithmeticCalculator { 

	... 
} 
```

@Point에 Within 키워드를 써서 커스텀 에터이션을 붙인 모든 클래스/메서드의 조인포인트를 매치하는 포인트컷

```java
@Pointcut("within(com.apress.springrecipes.calculator.LoggingRequired)")
public void loggingOperation() {}
```

## 포인트컷 표현식 조합하기

- AspectJ 포인트컷 ㅍ현식은 &&(and), ||(or), !(not) 등의 연산자로 조합이 가능

2개의 인터페이스를 구현한 클래스의 조인포인트를 매치

```java
within(ArithmeticCalculator+) || within(UnitCalculator+)
```

포인트컷 표현식이나 다른 포인트컷을 가리키는 래퍼런스 모두 연산자로 묶을 수 있다

```java
package com.apress.springrecipes.calculator; 

import org.aspectj.lang.annotation.Aspect; 
import org.aspectj.lang.annotation.Pointcut; 

@Aspect 
public class CalculatorPointcuts { 
    
    @Pointcut("within(ArithmeticCalculator+)") 
	public void arithmeticOperation() {} 
    
    @Pointcut("within(UnitCalculator+)") 
	public void unitOperation() {} 

    @Pointcut("arithmeticOperation() || unitOperation()")
	public void loggingOperation() {} 
    
} 
```

## 포인트컷 매개변수 선언하기

- 조인포인트 정보는(어드바이스 메서드에서 org.aspectj.lang.JoinPoint형 인수를 사용해)리플렉션으로 액세스 할 수 있다
- 몇 가지 특수한 포인트컷 표현식을 쓰면 선언적인 방법으로 조인포인트 정보를 얻을 수도 있다

target()와 args()로 각각 현재 조인포인트 대상 객체 및 인수값을 포착하면 포인트컷 매개변수로 뺴낼 수 있다. 이렇게 도출한 매개변수는 자신과 이름이 똑같은 어드바이스 메서드의 인수로 전달

```java
package com.apress.springrecipes.calculator; 
...
import org.aspectj.lang.annotation.Aspect; 
import org.aspectj.lang.annotation.Before; 

@Aspect
public class CalculatorLoggingAspect { 

	...
 	@Before("execution(* *.*(..)) && target(target) && args(a,b)") 
    public void logParameter(Object target, double a, double b) { 

       log.info("Target class : {}", target.getClass().getName());
       log.info("Arguments : {}, {}", a,b);
    }

} 
```

독립적인 포인트컷을 선언해 쓸 경우에는 포인트컷 메서드의 인수 목록에도 함께 넣는다

``` java
package com.apress.springrecipes.calculator; 

import org.aspectj.lang.annotation.Aspect; 
import org.aspectj.lang.annotation.Pointcut; 

@Aspect
public class CalculatorPointcuts { 
	...
 	@Pointcut("execution(* *.*(..)) && target(target) && args(a,b)") 
    public void parameterPointcut(Object target, double a, double b) {} 
} 
```

매개변수화한 포인트컷을 참조하는 모든 어드바이스는 같은 이름의 메서드 인수를 선언해서 포인트컷 매개변수를 참조 할 수 있다

```java
package com.apress.springrecipes.calculator; 
...
import org.aspectj.lang.annotation.Aspect; 
import org.aspectj.lang.annotation.Before; 

@Aspect
 public class CalculatorLoggingAspect { 
	...
 	@Before("CalculatorPointcuts.parameterPointcut(target, a, b)") 
    public void logParameter(Object target, double a, double b) { 
	    log.info("Target class : {}", target.getClass().getName());
        log.info("Arguments : {}, {}"a,b);
    }

} 
```

