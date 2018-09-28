# 과제
* 컴포넌트가 IoC 컨테이너와 직접적인 의존 관계를 가지도록 설계하는 방법은 바람직하지 않지만 빈에서 컨테이너의 리소스를 인지해야 하는 경우도 있음

# 해결책
* 빈이 IoC 컨테이너 리소스를 인지하게 하려면 Aware 인퍼테이스를 구현함
* 스프링은 이 인터페이스를 구현한 빈을 감지해 대상 리소스를 세터 메서드로 주입

# Aware 인터페이스가 언제 어느 시점에 실행되는가
* 생성자나 팩토리 메서드를 호출해 빈 인스턴스를 생성함
* 빈 프로퍼티에 값, 빈 레퍼런스를 설정함
* Aware 인터페이스에 정의한 세터 메서드를 호출함
* 빈 인스턴스를 각 빈 후처리기에 있는 postProcessBeforeInitialization() 메서드로 넘겨 초기화 콜백 메서드를 호출함
* 빈 인스턴스 각 빈 후처리기 postProcessAfterInitialization() 메서드로 넘김
* 빈을 사용할 준비가 끝남
* 컨테이너가 종료되면 페기 콜백 메서드를 호출

# 풀이 
BeanName을 POJO 클래스에서 인지할 수 있게한다.
<pre><code>
// 쇼핑몰 애플리케이션에서 Cashier 클래스의 POJO 인스턴스가 자신의 빈 이름을 인지하려면 이 클래스가 BeanNameAware 인터페이스를 구현하도록 수정
   public class Cashier implements BeanNameAware {
      private String fileName;
      @Override
      public void setBeanName(String beanName) {
          this.fileName = beanName;
      }
   }
</pre></code>

<pre><code>
// 빈 이름이 주입되면 그 값을 이용해 빈 이름이 필수인 다른 연관 작업을 수행
@Bean(initMethod="openFile", destroyMethod="closeFile")
public Cashier cashier() {
   final String path = System.getProperty("java.io.tmpdir") + "cashier";
   Cashier cashier = new Cashier();
   cashier.setPath(path);
   return cashier;
}
</code></pre>
