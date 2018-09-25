# 레시피 2-18 인트로덕션을 이용해 POJO에 기능 더하기

## 과제

- 어떤 공통 로직을 공유하는 클래스가 여러 개 있을 경우, 보통 OOP에서는 같은 베이스 클래스를 상속하거나 같은 인터페이스를 구현하는 형태로 애플리케이션을 개발
- AOP관점 에서는 충분히 모듈화 가능한 공통 관심사인데, 자바는 언어 구조상 클래스를 오직 한개만 상속할 수 있기 떄문에 동시에 여러 구현 클래스로부터 기능을 물려받아 쓰는 일은 불가능

## 해결책

- 인트로덕션(끌어들임)은 AOP 어드바이스의 특별한 타입
- 객체가 어떤 인터페이스의 구현 클래스를 공급받아 동적으로 인터페이스를 구현하는 기술
- 마치 객체가 런타임에 구현 클래스를 상속하는 것처럼 보임
- 여러 구현 클래스를 지닌 여러 인터페이스를 동시에 인트로듀스할 수 있어서 사실상 다중 상속도 가능

## 풀이

두 인터페이스에 각각 max(), min() 메서드를 정의

```java
package com.apress.springrecipes.calculator; 

public interface MaxCalculator { 
	public double max(double a, double b); 
} 
```

```java
package com.apress.springrecipes.calculator; 
public interface MinCalculator { 
	public double min(double a, double b); 
} 
```

두 인터페이스의 구현 클래스에 메서드 실행 시점을 파악해보자

```java
package com.apress.springrecipes.calculator;

public class MaxCalculatorImpl implements MaxCalculator { 
	public double max(double a, double b) {
 		double result = (a >= b) ? a : b;
		System.out.println("max(" + a + ", " + b + ") = " + result); return result; 
	} 
} 
```

``` java
package com.apress.springrecipes.calculator;

public class MinCalculatorImpl implements MinCalculator { 

	public double min(double a, double b) {
		 double result = (a <= b) ? a : b;
		 System.out.println("min(" + a + ", " + b + ") = " + result); return result; 
	} 
} 
```

- 만일 `ArithmeticCalculatorImpl` 클래스에서 max()와 min()을 둘다 계산하려면?
- 자바는 단일 상속만 가능해서 Impl클래스를 동시에 상속할 수 없다
- 구현 코드를 복사하든지, 아니면 실제 구현 클래스에게 처리를 맡기든지 해서 두 클래스 중 한쪽은 상속하고 다른 쪽은 인터페이스를 구현하는 방법뿐이다
- 어느 쪽이든 메서드 선언은 반복될 수 밖에 없다
- 이럴떄 인트로덕션을 쓰면 인터페이스를 둘 다 동적으로 구현한 것처럼 구현 클래스를 이용할 수 있다(다중상속한것처럼)
- 인트로덕션이 참으로 기발한 이유는 캘르스를 고쳐 새 메서드를 들여올 필요가 없다는점
- 소스 코드 하나 없이도 기존클래스에 메서드를 가져다 쓸 수 있다

```
TIP_ 스프링 AOP에서 인트로덕션이 어떻게 움직이는지 궁금할 겁니다. 그 비결은 바로 동적 프록시 입니다. 인트로덕션은 동적 프록시에 인터페이스를 추가하는 식으로 작동합니다. 이 인터페이스에 선언된 메서드를 프록시 객체에서 호출하면 프록시는 백엔드 구현 클래스에 처리를 위임합니다.
```

인트로덕션 역시 어드바이스처럼 애스펙트 안에서 필드에 `@DeclareParents`를 붙여 선언한다. 애스펙트를 새로 만들거나 용도가 비슷한 기존 애스펙트를 재사용할 수도 있다

```java
package com.apress.springrecipes.calculator; 

import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.DeclareParents; 

import org.springframework.stereotype.Component;

@Aspect
@Component
public class CalculatorIntroduction {
    
    @DeclareParents(
    	value = "com.apress.springrecipes.calculator.ArithmeticCalculatorImpl",
        defaultImpl = MaxCalculatorImpl.class)
	public MaxCalculator maxCalculator;

	@DeclareParents(
        value = "com.apress.springrecipes.calculator.ArithmeticCalculatorImpl",
        defaultImpl = MinCalculatorImpl.class)
	public MinCalculator minCalculator; 

}
```

- 인트로덕션 대상 클래스는 `@DeclareParents`의 속성으로 지정하며 이 애너테이션을 붙인 필드형에 따라 들여올 인터페이스 결정
- 새 인터페이스에서 사용할 구현 클래스는 `defaultImpl` 속성에 명시

두 인트로덕션을 사용해 Impl클래스로 두 인터페이스를 동적으로 들여올 수 있다. `@DeclareParents`의 value 속성값에 AspectJ의 타입 매치 표현식을 넣으면 여러 클래스로 인터페이스를 들여올 수 있다

```java
package com.apress.springrecipes.calculator; 

public class Main {
    
public static void main(String[] args) { 
    	...
        ArithmeticCalculator arithmeticCalculator =
            (ArithmeticCalculator) context.getBean("arithmeticCalculator");
        ...
        MaxCalculator maxCalculator = (MaxCalculator) arithmeticCalculator;
        maxCalculator.max(1, 2);
        MinCalculator minCalculator = (MinCalculator) arithmeticCalculator;
        minCalculator.min(1, 2);
    }
}
```

