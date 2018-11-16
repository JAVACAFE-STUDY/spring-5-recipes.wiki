# 과제
* 자체 프로토콜로 통신하는 RMI는 방화벽에서 차단될 가능성이 있음. HTTP로 통신하면 그럴 일은 없음.

# 해결책 
* 헤시안은 카우초 테크놀로지에서 개발된 단순 경량급 원격 기술임.
* 고유 메세지를 이용해 HTTP로 통신하며 자체 직렬화 메커니즘을 사용하지만 RMI 구조보다 훨씬 더 단순함.
* 헤시안 메시지 포멧은 PHP, 파이썬 C#, 루비 등 자바 아닌 환경에서도 잘 작동하므로 자바 애플리케이션에서 이종 플랫폼의 애플리케이션과 통신하는 것도 가능함.
* 스프링 프레임워크는 HTTP 인보커(호출기, 실행기)라는 원격 기술을 제공
* HTTP 통신을 하는 건 같지만 자바 객체 직렬화 메커니즘으로 객체를 직렬화하므로 해시안과 달리 통신하는 양쪽 서비스 모두 자바 기반으로 스프링 위에서 실행되어야 함. 하지만 해시안의 자체 직렬화 메커니즘으로 직렬화 할 수 없는 자바 객체도 HTTP 인보커로는 직렬화할 수 있음
* 스프링 원격 지원 기능은 해시안, HTTP 인보커 같은 기술로 개발한 원격 서비스를 일관성 있게 표출/호출하는 기능을 제공함.
* 서버 측에서는 HsessianServiceExporter, HttpInvokerServiceProxyExporter 같은 서비스 익스포터를 이용해 스프링 빈을 원격에서 호출 가능한 원격 서비스로 익스포트 함. 
* 클라이언트 측에서는 HessianProxyFactoryBean, HttpInvokerProxyFactoryBean 같은 팩토리 빈을 구성해 원격 서비스에 대한 프록시 를 생성하며 원격 서비스를 마치 로컬 빈처럼 사용할 수 있음. 양쪽 모두 별다른 프로그램 없이 구성 코드 몇 줄만 추가하면 됨.

# 풀이
* HessianServiceExporter, HttpInvokerServiceExporter를 이용해 서비스를 익스포트 함.
* 이렇게 표출된 서비스를 HessianProxyFactoryBean, HttpInvokerProxyFactorybean 같은 편의성 클래스로 사용하는 방법을 아래와 같이 살펴봄.

# 해시안 서비스 표출하기
* 스프링 MVC로 간단한 웹 애플리케이션을 만들어 서비스를 배포함.
* 다음은 웹 애플리케이션 및 스프링 애플리케이션 컨텍스트를 시동하는 WeatherServiceInitializer 클래스 임.
```java
// DispatcherServlet 서블릿을 만들어 루트 경로(/*) 이하 전체 경로를 매핑
public class WeatherServiceInitializer extends AbstractAnnotationConfigDispatcherServletInitializer {
   
    @Override
    protected String[] getServletMappings() {
         return new String[] {"/*"};
    }
    @Override
    protected Class<?>[] getRootConfigClasses() {
         return null;
    } 
    @Override 
    protected Class<?>[] getServiceConfigClasses() {
         return new Class[] {WeatherConfigHessianServer.class};
    }
}
```


```java
// 다음 WeatherConfigHessianServer를 구성 클래스로 사용하는 설정
@Configuration
public class WeatherConfigHessianServer {
    // 앞 레시피에서 사용한 것과 동일한 WeatherService 빈을 생성하고 HessianServiceExporter 인스턴스를 사용해 필요한 작업을 표출함.
    // HessianServiceExporter 인스턴스에는 익스포트할 서비스 객체와 그 서비스 인터페이스를 설정함. 
    // 스프링 빈은 전부 다 헤시안 서비스로 익스포트할 수 있음. HessianServiceExporter는 이 빈을 감싼 프록시를 생성함.
    // 프록시는 실행 요청을 받고 해당 빈 메서드를 호출 함. 
    // BeanNameUrlHandlerMapping은 스프링 MVC 애플리케이션에 기본 구성되어 있으므로 빈 이름과 동일한 URL 패턴으로 매핑함. 
    
    @Bean
    public WeatherService weatherService() {
         WeatherService wService = new WeatherServiceImpl();
         return wService;
    }
    // 위 구성 파일에는 /weather라는 URL 패턴을 HessianServiceExporter에 매핑했음. 
    // 웹 애플리케이션을 톰캣 컨테이너에 배포함.
    // 톰캣의 기본 리스닝 포트는 8080이므로 해시안 컨텍스트 경로에 애플리케이션을 배포하면 날씨서비스는 http://localhost:8080/hessian/weather 
    // 로 액세스할 수 있음 
    @Bean(name = "/weather")
    public HessianServiceExporter exporter() {
         HessianServiceExporter exporter = new HessianServiceExporter();
         exporter.setService(weatherService());
         exporter.setServiceInterface(WeatherService.class);
         return exporter;
    }
}

```

# 해시안 서비스 호출하기
* 스프링 원격 지원 기능을 이용하면 원격 서비스도 로컬 빈처럼 호출할 수 있음.
* 클라이언트 애플리케이션에서는 자바 구성 클래스에 HessianProxyFactoryBean 인스턴스를 생성하고 원격 해시안 서비스용 프록시를 만듦. 그리고 이 서비스를 로컬 빈처럼 호출하면 됨.

```java
public HessianProxyFactoryBean weatherService() {
   // HessianProxyFactoryBean 인스턴스에는 대상 서비스를 가리키는 serviceURL과 원격 서비스에 대한 로컬 프록시를 생성하는 데 필요한 
   // serviceInterface 프로퍼티를 반드시 설정해야 함.
   // 프록시는 실행 요청을 원격 서비스에 그대로 넘김.
   HessianProxyFactoryBean factory = new HessianProxyFactoryBean();
   factory.setServiceUrl("http://localhost:8080/hessian/weather");
   factory.setServiceInterface(WeatherService.class);
   return factory;
}
```

# HTTP 인보커 서비스 표출하기
* HTTP 인보커를 이용해 서비스를 표출하는 방법은 HttpInvokerServiceExporter를 대신 사용하는 점을 제외하면 헤시안과 비슷함.
```java
@Bean
public HttpInvokerServiceExporter exporter() {
   HttpInvokerServiceExporter exporter = new HttpInvokerServiceExporter();
   exporter.setService(weatherService());
   exporter.setServiceInterface(WeatherService.class);
   return exporter;
}

```

# HTTP 인보커 서비스 호출하기
* HTTP 인보커로 표출한 서비스를 호출하는 방법 역시 HttpInvokerProxyFactoryBean을 사용한다는 점을 제외하면 해시안과 별 다를 바 없음.
```java
@Bean
public HttpInvokerServiceProxyFactoryBean weatherService() {
   HttpInvokerServiceProxyFactoryBean factory = new HttpInvokerServiceProxyFactoryBean();
   factory.setServiceUrl("http://localhost:8080/httpinvoker/weather");
   factory.setServiceInterface(WeatherService.class);
   return factory;
}

```