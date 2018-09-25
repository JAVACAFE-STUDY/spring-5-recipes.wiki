# 레시피 2-19 AOP를 이용해 POJO에 상태 추가하기

## 과제

- 기존 객체에 새로운 상태를 추가해서 호출 횟수, 최종 수정 일자 등 사용 내역을 파악하고 싶은 경우가 있다
- 모든 객체가 동일한 베이스 클래스를 상속하는 건 해결책이 될 수 없다
- 레이어 구조가 다른 여러 클래스에 상태를 추가하는건 더 더욱 어렵다

## 해결책

- 상태 필드가 위치한 구현 클래스의 인터페이스를 기존 객체에 들여온 다음, 조건에 따라 상태값을 바꾸는 어드바이스 작성

## 풀이

각 객체의 호출 횟수를 기록하려고 한다. 원본 클래스에는 호출 횟수를 담을 카운터 필드가 없기 떄문에 스프링 AOP인트로덕션을 적용해야 한다

우선, 인터페이스 작성

```java
package com.apress.springrecipes.calculator; 

public interface Counter {
	public void increase();
	public int getCount(); 
}
```

간단한 구현 클래스 구성, 호출 횟수는 count 필드에 저장

```java
package com.apress.springrecipes.calculator; 

public class CounterImpl implements Counter { 

    private int count; 
	
    @Override
    public void increase() { count++; 
    } 
	
    @Override
    public int getCount() { return count; 
    } 
} 
```

Counter 인터페이스를 CounterImpl로 구현한 모든 Calculator 객체에 들여오기 위해 다음과 같이 타입 매치 표현식을 이용해 인트로덕션을 적용

```java
package com.apress.springrecipes.calculator;
...
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.DeclareParents;

@Aspect
@Component
public class CalculatorIntroduction {
    ...
    @DeclareParents(
        value = "com.apress.springrecipes.calculator.*CalculatorImpl",
	defaultImpl = CounterImpl.class) 
    public Counter counter;
}
```

이로써 CounterImpl을 각 Calculator객체에 들여온다. 하지만 아직 호출 횟수를 기록하기는 이르다. 계산기 메서드를 한번씩 호출할 떄마다 counter 값을 하나씩 증가시키려면 다음 코드처럼 After 어드바이스를 적용한다. 그리고 Counter 인터페이스를 구현한 객체는 프록시가 유일하므로 반드시 target이 아닌, this객체를 가져와 사용해야 합니다

```java
package com.apress.springrecipes.calculator; 
...
import org.aspectj.lang.annotation.After; 
import org.aspectj.lang.annotation.Aspect;

@Aspect
@Component
public class CalculatorIntroduction {
    ...
    @After("execution(* com.apress.springrecipes.calculator.*Calculator.*(..))"
		+ " && this(counter)")
	public void increaseCount(Counter counter) {
        counter.increase();
    }
}
```

Main 클래스에서 각 Calculator객체를 Counter형으로 캐스팅해서 호출 횟수를 출력해보자

```java
package com.apress.springrecipes.calculator; 

public class Main {
	public static void main(String[] args) { ...
        ArithmeticCalculator arithmeticCalculator =
            (ArithmeticCalculator) context.getBean("arithmeticCalculator");
		...
        UnitCalculator unitCalculator =
            (UnitCalculator) context.getBean("unitCalculator");
		...
        Counter arithmeticCounter = (Counter) arithmeticCalculator;
        System.out.println(arithmeticCounter.getCount());
        Counter unitCounter = (Counter) unitCalculator;
        System.out.println(unitCounter.getCount());
    }
}
```

