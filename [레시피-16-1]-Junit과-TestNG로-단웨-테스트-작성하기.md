# 과제 
자동화한 테스트를 작성해서 자바 애플리케이션이 제대로 작동하는지 반복적으로 검증하세요.

# 해결책
* JUnit과 TestNG는 자바 플랫폼에서 가장 유명한 테스트 프레임워크
* @Test, public 메서드를 테스트 케이스로 실행하는건 같음.

# 풀이 
<pre>
// 이자 계산기 인터페이스 정의 
package com.apress.springrecipes.bank;

public interface InterestCalculator {

    void setRate(double rate);
    double calculate(double amount, double year);
}
</pre>

<pre>
// 이자 계산기 구현 
package com.apress.springrecipes.bank;

public class SimpleInterestCalculator implements InterestCalculator {

    private double rate;

    public void setRate(double rate) {
        this.rate = rate;
    }

    public double calculate(double amount, double year) {
        if (amount < 0 || year < 0) {
            throw new IllegalArgumentException("Amount or year must be positive");
        }
        return amount * year * rate;
    }
}
</pre>

# JUnit 테스트 작성하기 
* 테스트 케이스는 public 메서드에 @Test를 붙인 메서드 입니다. 테스트 데이터는 @Before 메서드에 설정하고 테스트가 끝나면 @After 메서드에서 리소스를 해제함 
* 모든 테스트 케이스 전후에 꼭 한번만 실행할 로직은 @BeforeClass/@AfterClass를 붙인 public static 메서드에 구현함 
* JUnit 테스트 케이스를 컴파일, 실행하려면 클래스 패스에 라이브러리 추가 
<pre>
package com.apress.springrecipes.bank;

import static org.junit.Assert.assertEquals;

import org.junit.Before;
import org.junit.Test;

public class SimpleInterestCalculatorJUnit4Tests {

    private InterestCalculator interestCalculator;

    @Before
    public void init() {
        interestCalculator = new SimpleInterestCalculator();
        interestCalculator.setRate(0.05);
    }

    @Test
    public void calculate() {
        double interest = interestCalculator.calculate(10000, 2);
        assertEquals(interest, 1000.0, 0);
    }

    @Test(expected = IllegalArgumentException.class)
    public void illegalCalculate() {
        interestCalculator.calculate(-10000, 2);
    }
}
</pre>


# TestNG 테스트 작성하기
* 전용 클래스와 애너테이션 타입을 사용하는 차이만 있을뿐 JUnit 테스트와 다르지 않음
* TestNG의 특장점은 데이터 주도 테스트를 기본으로 지원함
* 데이터 세트는 @DataProvider를 붙인 데이터 공급자 메서드가 제공함  
<pre>
package com.apress.springrecipes.bank;

import static org.testng.Assert.assertEquals;

import org.testng.annotations.BeforeMethod;
import org.testng.annotations.Test;

public class SimpleInterestCalculatorTestNGTests {

    private InterestCalculator interestCalculator;

    @BeforeMethod
    public void init() {
        interestCalculator = new SimpleInterestCalculator();
        interestCalculator.setRate(0.05);
    }

    @Test
    public void calculate() {
        double interest = interestCalculator.calculate(10000, 2);
        assertEquals(interest, 1000.0);
    }

    @Test(expectedExceptions = IllegalArgumentException.class)
    public void illegalCalculate() {
        interestCalculator.calculate(-10000, 2);
    }

}
</pre>

<pre>
package com.apress.springrecipes.bank;

import static org.testng.Assert.assertEquals;

import org.testng.annotations.BeforeMethod;
import org.testng.annotations.DataProvider;
import org.testng.annotations.Test;

public class SimpleInterestCalculatorTestNGTests {

    private InterestCalculator interestCalculator;

    @BeforeMethod
    public void init() {
        interestCalculator = new SimpleInterestCalculator();
        interestCalculator.setRate(0.05);
    }

    @DataProvider(name = "legal")
    public Object[][] createLegalInterestParameters() {
        return new Object[][]{new Object[]{10000, 2, 1000.0}};
    }

    @DataProvider(name = "illegal")
    public Object[][] createIllegalInterestParameters() {
        return new Object[][]{
                new Object[]{-10000, 2},
                new Object[]{10000, -2},
                new Object[]{-10000, -2}
        };
    }

    @Test(dataProvider = "legal")
    public void calculate(double amount, double year, double result) {
        double interest = interestCalculator.calculate(amount, year);
        assertEquals(interest, result);
    }

    @Test(
            dataProvider = "illegal",
            expectedExceptions = IllegalArgumentException.class)
    public void illegalCalculate(double amount, double year) {
        interestCalculator.calculate(amount, year);
    }

}
// calculate() 메서드는 1회 illegalCalculate() 메서드는 3회 실행됨 
// 데이터 공급자 illegal은 세 데이터 세트를 반환함 

</pre>
