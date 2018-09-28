# [레시피 2-22] AOP를 이용해 POJO를 도메인 객체에 주입하기

## 과제
스프링의 의존체 주입 능력 덕분에 IoC 컨테이너 선언된 빈들은 서로 연결할 수 있지만 컨테이너 밖에 서만든 객체는 스프링 빈과 연결할 방법이 없습니다.

## 해결책
IoC 컨테이너 외부에서 생성된 객체는 대부분 도메인 객체로 new 연산자 또는 DB 쿼리 결과로 생깁니다. 이렇게 스프링 밖에서 만든 도메인 객체 안에 스프링 빈을 주입하려면 AOP 도움이 절실합니다. 도메인 객체는 스프링이 만든 객체가 아니어서 스프링 AOP로는 주입할 수 없습니다. **따라서 이번 용도에 알맞게 스프링이 제공공하는 AspectJ 프레임워크를 사용하면 됩니다.**

## 풀이


```java
@Component
public class ComplexFormatter {

    @Value(("a +bi"))
    private String pattern;

    public void setPattern(String pattern) {
        this.pattern = pattern;
    }

    public String format(Complex complex){
        return pattern
                .replace("a", Integer.toString(complex.getReal()))
                .replace("b", Integer.toString(complex.getImaginary()));
    }
}
```

```java
// 해당 어노테이션을 추가 해야 함
@Configurable
@Component
@Scope("prototype")

public class Complex {
    private int real;
    private int imaginary;
    private ComplexFormatter complexFormatter;

    ....
    public void setComplexFormatter(ComplexFormatter complexFormatter) {
        this.complexFormatter = complexFormatter;
    }

    @Override
    public String toString() {
        return complexFormatter.format(this);
    }
}
```
* Complex 객체는 IoC 컨테이너가 생상한 인스턴스가 아니므로 일반적으로는 의존성을 주입할 수 없습니다.
* AnnotaionBeanConfigureAspect를 이용하면 IoC 컨테이너가 생성하지 않은 객체도 의존성을 주입할 수 있습니다. 
* @Configurable 어노테이션을 붙인 클래스를 인스턴스화하면 애스팩트는 이 클래스와 동일한 타입의 프로토타입 스코프를 빈을 찾고 빈 정의부 내용에 따라 새 인스턴스를 구상함
