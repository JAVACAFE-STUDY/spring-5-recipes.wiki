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
