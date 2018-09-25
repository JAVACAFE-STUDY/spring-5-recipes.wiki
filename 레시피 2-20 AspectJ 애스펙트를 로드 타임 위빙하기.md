# 레시피 2-20 AspectJ 애스펙트를 로드 타임 위빙하기

## 과제

- 스프링 AOP 프레임워크는 제한된 타입의 AspectJ 포인트컷만 지원하며 IoC 컨테이너에 선언한 빈에 한하여 에스팩트를 적용할 수 있다
- 포인트컷 타입을 추가하거나, IoC 컨테이너 외부 객채에 애스펙트를 적용하려면 스프링 애플리케이션에서 AspectJ 프레임워크를 직접 끌어쓰는 수밖에 없다

## 해결책

- 위빙은 애스펙트를 대상 객체에 적용 하는 과정
- AOP는 런타임에 동적 프록시를 활용해 위빙을 하는 반면, AspectJ 프레임워크는 **컴파일 타임(컴파일시점에 하는) 위빙, 로드 타임(로드하는 시점에 하는) 위빙** 모두 지원
- AspectJ에서 컴파일 타임 위빙은 **ajc**라는 전용 컴파일러가 담당
- 컴파일 타임 위빙은 애스펙트를 자바 소스 파일에 엮고 위빙된 바이너리 클래스 파일을 결과물로 내놓는다
- 이미 컴파일된 클래스 파일이나 JAR 파일 안에도 애스펙트를 욱여넣을 수 있다. 이를 포스트 **컴파일 타임(컴파일 이후에 하는)** 위빙이라고 한다
- 컴파일 시점 위빙, 포스트 컴파일 타임 위빙 모두 클래스 IoC 컨테이너에 선언하기 이전에 수행할 수 있으며 스프링은 위빙 과정에 전혀 관여하지 않는다
- AspectJ 로드 타임 위빙(LTW)은 JVM이 클래스 로더를 이용해 대상 클래스를 로드하는 시점에 일어납니다
- 바이트코드에 코드를 넣어 클래스를 위빙하려면 특수한 클래스 로더가 필요
- AspectJ, 스프링 둘 다 클래스 로더에 위빙 기능을 부여한 로드 타임 위버를 제공

## 풀이

로드 타임 위빙이 어떻게 처리되즞니 복소수 계산기 예제를 보자

```java
package com.apress.springrecipes.calculator;

public class Complex {
    
    private int real;
    private int imaginary;
    
    public Complex(int real, int imaginary) {
	    this.real = real;
    	this.imaginary = imaginary;
    }
    
    // Getters and Setters
    ...
        
    public String toString() {
   		return "(" + real + " + " + imaginary + "i)";
    }
    
}
```

복소수 계산기 인터페이스다

```java
package com.apress.springrecipes.calculator;

public interface ComplexCalculator {
    public Complex add(Complex a, Complex b);
    public Complex sub(Complex a, Complex b);
}
```

인터페이스 구현 코드는 어렵지 않다. 호출할 때마다 새로운 복소수 객체를 반환하게끔 구현한다

```java
package com.apress.springrecipes.calculator;

import org.springframework.stereotype.Component;

@Component("complexCalculator")
public class ComplexCalculatorImpl implements ComplexCalculator {
    
    public Complex add(Complex a, Complex b) {
        Complex result = new Complex(a.getReal() + b.getReal(),
        a.getImaginary() + b.getImaginary());
        System.out.println(a + " + " + b + " = " + result);
        return result;
    }
    
    public Complex sub(Complex a, Complex b) {
        Complex result = new Complex(a.getReal() - b.getReal(),
        a.getImaginary() - b.getImaginary());
        System.out.println(a + " - " + b + " = " + result);
        return result;
    }
    
}
```

Main 클래스에서 복소수 계산기를 테스트해보자

```java
package com.apress.springrecipes.calculator;

import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Main {
    public static void main(String[] args) {

        ApplicationContext context =
        new AnnotationConfigApplicationContext(CalculatorConfiguration.class);
        ComplexCalculator complexCalculator =
        context.getBean("complexCalculator", ComplexCalculator.class);
        complexCalculator.add(new Complex(1, 2), new Complex(2, 3));
        complexCalculator.sub(new Complex(5, 8), new Complex(2, 3));
    }
}
```

성능을 조금이라도 높이려면 복소수 객체를 캐시하는 편이 좋다. 캐싱은 전형적인 공통 관심사이므로 애스펙트로 모듈화하기에 안성맞춤이다

```java
package com.apress.springrecipes.calculator;

import java.util.Collections;
import java.util.HashMap;
import java.util.Map;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;

@Aspect
public class ComplexCachingAspect {
    
    private final Map<String, Complex> cache = new ConcurrentHashMap<>();
    
    @Around("call(public Complex.new(int, int)) && args(a,b)")
    public Object cacheAround(ProceedingJoinPoint joinPoint, int a, int b)
    throws Throwable {
        String key = a + "," + b;
        Complex complex = cache.get(key);
        if (complex == null) {
            System.out.println("Cache MISS for (" + key + ")");
            complex = (Complex) joinPoint.proceed();
            cache.put(key, complex);
        }
        else {
        	System.out.println("Cache HIT for (" + key + ")");
        }
        return complex;
    }
}
```

실수와 허수를 조합한 키를 이용해서 복소수 객체를 맵에 캐시한다. Call 포인트컷은 스프링 AOP가 지원하지 않으므로 스프링이 이 애너테이션을 스캐닝할 때 지원하지 않는 포인트컷 호출을 의미하는 “unsupported pointcut primitive call.” 에러가 난다. AOP에서 지원되지 않는 포인트컷을 쓴 애스펙트를 적용하려면  AspectJ 프레임워크를 직접 써야 한다. AspectJ 프레임워크는 클래스패스 루트의 META-INF 디렉터리에 있는 aop.xml파일에 구성한다

```xml
<!DOCTYPE aspectj PUBLIC "-//AspectJ//DTD//EN"
"http://www.eclipse.org/aspectj/dtd/aspectj.dtd">

<aspectj>
    <weaver>
    	<include within="com.apress.springrecipes.calculator.*" />
    </weaver>
    
    <aspects>
    	<aspect
    	name="com.apress.springrecipes.calculator.ComplexCachingAspect" />
    </aspects>
    
</aspectj>
```

AspectJ 구성 파일에는 에스펙트를 위빙해 넣을 대상 클래스를 지정한다. 로드 타임 시점 위빙을 작동시키려면 다음 절에서 설명할 두가지 방법중 하나로 애플리케이션을 실행해야 한다

## AspectJ 위버로 로드 타임에 위빙하기

로드 타임 위빙용 에이전트를 사용한다. 애플리케이션 실행 명령어에 VM인수를  추가하면 클래스가 JVM에 로드되는 시점에 위빙을 한다

```java
java -javaagent:lib/aspectjweaver-1.9.0.jar -jar Recipe_2_19_ii-4.0.0.jar
```

이렇게 애플리케이션을 실행하면 다음과 같이 캐시 상태가 출력된다. 생성자를 호출할 때마다 어드바이스를 적용한다

```java
Cache MISS for (1,2)
Cache MISS for (2,3)
Cache MISS for (3,5)
(1 + 2i) + (2 + 3i) = (3 + 5i)
Cache MISS for (5,8)
Cache HIT for (2,3)
Cache HIT for (3,5)
(5 + 8i) - (2 + 3i) = (3 + 5i)
```

## 스프링 로드 타임 위버로 로드 타임이 위빙하기

- 스프링은 여러 런타임 환경용 로드 타임 위버를 제공
- 스프링에 로드 타임 위버를 적용하려면 구성 클래스에 @EnableLoadTimeWeaving를 붙인다
- 스프링은 자신의 런타임 환경에 가장 알맞은 로드 타임 위버를 감지한다

단순 자바 애플리케이션안에서 스프링으로 로드 타임 위빙을 하려면 위빙 에이전트가 반드시 필요하므로 시동 명령어의 VM 인수에 스프링 에이전트를 지정한다

```java
java -javaagent:lib/aspectjweaver-1.9.0.jar -jar Recipe_2_19_ii-4.0.0.jar
```

그런데 막상 애플리케이션을 실행하면 캐시 상태가 이렇게 출력된다

```java
Cache MISS for (1,2)
Cache MISS for (2,3)
Cache MISS for (3,5)
(1 + 2i) + (2 + 3i) = (3 + 5i)
Cache MISS for (5,8)
Cache HIT for (2,3)
Cache HIT for (3,5)
(5 + 8i) - (2 + 3i) = (3 + 5i)
```

IoC 컨테이너에 선언한 빈이 생성자를 호출한 경우에만 스프링 에이전트가 어드바이스를 적용하기 때문이다

