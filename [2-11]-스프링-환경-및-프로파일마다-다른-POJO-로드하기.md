# 과제
* 동일한 POJO 인스턴스/빈을 여러 애플리케이션 시나리오 별로 초깃값을 달리하여 구성

# 해결책
* 자바 구성 클래스를 여러개 만들고 각 클래스마다 POJO 인스턴스/빈을 묶음. 
* 묶은 의도를 잘 표현하도록 프로파일을 명명하고 자바 구성 클래스에 @Profile을 붙임 

# 풀이
* POJO 초깃값은 애플리케이션 시나리오마다 달라질 수 있음. 
* 시나리오와 환경이 다르기 때문에 프로퍼티 값을 달리해야 할 빈이 있음
* 자바 구성 클래스를 여러개 두고 각각 상이한 POJO를 구성한 다음 애플리케이션 컨텍스트가 시나리오에 맞는 구성 클래스 파일을 읽어들여 실행하게 만들면 됨

<pre><code>
// @Profile로 자바 구성 클래스를 프로파일별로 작성하기
// 빈 인스턴스가 소멸되기 전에 먼저 실행되는 destroyMethod  
@Configuration
@Profile("global")
@ComponentScan("com.apress.springrecipes.shop")
public class ShopConfigurationGlobal {
     @Bean(initMethod="openFile", destroyMethod="closeFile")
     // Cashier라는 이름을 가진 빈 인스턴스 
     public Cashier cashier() {
         final String path = System.getProperty("java.ip.tmpdir") + "cashier";
         Cashier c1 = new Cashier();
         c1.setFileName("checkout");
         c1.setPath(path);
         return c1;
     }
}
</code>
</pre> 

# 프로파일을 환경에 로드하기
* 프로파일에 속한 빈을 애플리케이션에 로드하려면 프로파일을 활성화 
* setActiveProfiles 메서드 호출
<pre>
<code>
AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext();
context.getEnvironment().setActiveProfiles("global", "winter");
context.scan("com.apress.springrecipes.shop");
context.refresh();
</code>
</pre>

* 자바 런타임 플래그로 로드할 프로파일을 명시하는 방법
<pre>
-Dspring.profiles.active=global,winter
</pre>