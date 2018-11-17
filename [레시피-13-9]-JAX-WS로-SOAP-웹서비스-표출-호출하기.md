# 웹 서비스 
## 브라우저나 HTML중심의 WWW(World Wide Web)와 같은 웹이 아님. 
## 기술중 하나의 이름. 이기종간의 통신을 위한 것
웹 서비스(web service)는 네트워크 상에서 서로 다른 종류의 컴퓨터들 간에 상호작용을 하기 위한 소프트웨어 시스템. 웹 서비스는 서비스 지향적 분산 컴퓨팅 기술의 일종이다. 웹 서비스 프로토콜 스택은 SOAP, WSDL(Web Service Description Language), UDDI(Universal Description, Discovery and Integration: 웹 서비스 관련 정보의 공개와 탐색을 위한 표준) 등으로 이루어진다. 모든 메시징에 XML(개방형 데이터 교환 포맷)이 사용되어 상호 운용성이 높음.

* 웹서비스는 표준 인터넷 프로토콜을 통하여 접근 가능 하도록 프로그래밍된 어플리케이션 로직. 
* 웹서비스는 CBD(Component-Based Development)와 Web 형태의 최선의 결합이다

# 자바를 이용한 웹서비스 구축
자바 언어, 특히 JSP (Java Server Pages), 자바 서블릿 기술에 익숙함을 가정. 간략하게 EJB(Enterprise Java Beans)와 웹 서비스 사이의 관계를 논하므로, EJB에 익숙하면 도움이될 것. 또한 XML(Extensible Markup Language)이 웹 서비스를 다루는 모든 것 중에서도 핵심이라는 것을 알게 될 것임.


# 과제 
* SOAP는 상이한 플랫폼 간의 통신을 위한 엔터프라이즈 표준 기술임.
* 아주 중요한 원격 작업을 수행하는 현대 소프트웨어는 대부분 SOAP를 사용함.
* 개발한 자바 애플리케이션에서 서드파티 SOAP 웹 서비스를 호출하려고 함. 또 반대로 실행 플랫폼이 다른 서드파티 애플리케이션에서 자바 애플리케이션에 있는 웹 서비스를 SOAP를 사용해 호출할 수 있게 표출하려고 함.


# 해결책
* JAX-WS @WebService, @WebMethod 및 스프링 SimpleJaxWsServiceExporter를 이용해서 SOAP을 사용해 빈에 구현된 비즈니스 로직에 액세스 함. 아파치 CXF를 스프링과 함께 사용하면 톰캣 같은 자바 서버에 SOAP 서비스를 표출할 수 있음. 
* 스프링에서 아파치 CXF를 이용하거나 스프링 JaxWsPortProxyFactoryBean을 활용하면 SOAP 서비스에 액세스할 수 있음.


# SOAP
* SOAP(Simple Object Access Protocol)은 일반적으로 널리 알려진 HTTP, HTTPS, SMTP 등을 통해 XML 기반의 메시지를 컴퓨터 네트워크 상에서 교환하는 프로토콜. SOAP은 웹 서비스에서 기본적인 메시지를 전달하는 기반이 됨. 
* SOAP에는 몇가지 형태의 메시지 패턴이 있지만, 보통의 경우 원격 프로시져 호출(Remote Procedure Call:RPC) 패턴으로, 네트워크 노드(클라이언트)에서 다른 쪽 노드(서버)쪽으로 메시지를 요청 하고, 서버는 메시지를 즉시 응답하게 됨. 
* SOAP는 XML-RPC와 WDDX에서 envelope/header/body로 이루어진 구조와 전송(transport)과 상호 중립성(interaction neutrality)의 개념을 가져옴.
* SOAP은 XML을 근간으로 헤더와 바디를 조합하는 디자인 패턴으로 설계되어 있음. 
* 헤더는 선택사항으로 반복이나 보안 및 트랜잭션을 정보로 하는 메타 정보를 가지고 있음. 바디 부분은 주요한 정보인 정보를 가지고 있음.
# Apache CXF 
* 오픈소스 서비스 프레임워크임. 웹 서비스를 구현하기 위한 오픈 소스 프레임워크로는 Apache CXF이외에도 Apache Axis2, Metro, Spring Web Service 등의 다양한 프로젝트가 존재함.
* SOAP, REST/HTTP, XML/HTTP, CORBA 등의 다양한 프로토콜 바인딩을 지원
* JSR(Java Specification Requests)에 규격화된 JAX-WS(Java API for XML Web Service), JAX-RS(Java API for Restful Web Service)와 같은 프로그래밍 API를 사용하여 서비스를 지원.
* 다양한 데이터 바인딩 프레임워크와 연동이 가능(JAXB 2.X, Aegis, JIBX 등)
* WSDL(Web Service Description Language) 생성을 지원(Java to WSDL, XSD to WSDL 등)
* POJO를 이용한 웹 서비스 구축이 가능 
* WS-Security, WS-Addressing 등 WS-* 관련 기반 기술을 지원


# JAXB
* JAXB(Java Architecture for XML Binding)는 자바 클래스를 XML로 표현하는 자바 API. 웹 서비스에서는 데이터 바인딩 역할을 수행함.
* JAXB는 주로 두가지 기능이 있음. 자바 객체를 XML로 직렬화하는(Marshalling) 곳과 반대로 XML에서 자바 객체로 역직렬화(Unmarshalling) 것임.
* 데이터 바인딩을 위한 오픈 소스 프레임워크로는 JiBX가 많이 사용 됨
* CXF + JAXB로 연계하여 구축함 


# JAX-WS 
* 웹 서비스를 생성하는 자바 API로서, Java EE의 일부임. 다른 Java EE의 자바 API와 같이 JAX-WS는 Java SE 5에서 도입된 어노테이션(annotation)을 사용하여 웹서비스 클라이언트 및 모듈의 개발 및 배포를 쉽게 하고 있음.
* 웹 서비스가 RPC(Remote Procedure Call)타입에서 도큐먼트 타입으로 변경되는 것을 반영. JAX-RPC 2.0은 JAX-WS 2.O으로 변경됨.


# 풀이
JAX-WS 2.0의 전신은 JAX-RPC 1.1(XML 기반 웹 서비스용 자바 API) 임. 자바로 SOAP을 다룬다면 자바 EE 및 표준 JDK 모두 기꺼이 지원하는 JAX-WS가 가장 최신 표준임.


# JDK의 JAX-WS 엔드포인트 지원 기능을 이용해 웹 서비스 표출하기
* 자바 JDK에 내장된 JAX-WS 런타임을 이용해 JAX-WS 서비스를 표출하는 방법임. 
* 따라서 굳이 JAX-WS 서비스를 자바 웹 어플리케이션의 일부로 배포할 필요가 없음. 다른 런타임이 없으면 JDK가 제공하는 JAX-WS 지원 기능이 사용됨. 
* 지금부터 앞 레시피에서 작성한 날씨 애플리케이션을 JAX-WS로 구현함.
* 클라이언트에서 표시할 날씨 서비스는 애너테이션을 붙여 표시하고 WeatherServiceImpl 클래스에는 @WebService, @WebMethod를 붙임. 
* Main 클래스에는 @WebService를 표출되는 서비스 메서드에는 @WebMethod를 각각 적용함. 

```java
package com.apress.springrecipes.weather;

import java.util.ArrayList;
import java.util.Date;
import java.util.List;

import javax.jws.WebMethod;
import javax.jws.WebService;

import org.springframework.stereotype.Component;

// @WebService에서 endpointInterface, serviceName 같은 속성값을 꼭 지정할 필요는 없지만 SOAP 규약의 가독성은 좋아짐.
// @WebMethod의 operationName도 필수 속성은 아니지만 향후 자바 코드를 리펙토링하더라도 SOAP 엔드포인트를 사용하는 클라이언트를 보호하는 효과가 있어 이렇게 하는 편이 좋음.
@Component
@WebService(serviceName="weather", endpointInterface = "com.apress.springrecipes.weather.WeatherService")
public class WeatherServiceImpl implements WeatherService {

    @WebMethod(operationName = "getTemperatures")
    public List<TemperatureInfo> getTemperatures(String city, List<Date> dates) {
        List<TemperatureInfo> temperatures = new ArrayList<>();
        for (Date date : dates) {
            temperatures.add(new TemperatureInfo(city, date, 5.0, 10.0, 8.0));
        }
        return temperatures;
    }
}
```


* 스프링이 @WebService 빈을 감지하려면 자바 구성 클래스에 SimpleHttpServerJaxWsServiceExporter 빈을 선언해야 함.
```java
@Bean
public SimpleHttpServerJaxWsServiceExporter jaxWsService() {
    SimpleHttpServerJaxWsServiceExporter simpleJaxWs = new SimpleHttpServerJaxWsServiceExporter();
    simpleJaxWs.setPort(8888);
    simpleJaxWs.setBasePath("/jaxws/");
    return simpleJaxWs;
}
// SimpleHttpServerJaxWsServiceExporter 객체의 setPort(), setBasePath() 메서드를 이용해 포트와 기본 경로를 각각 8888번과 /jaxws/로 설정함. 이것이 바로 애플리케이션의 JAX-WS 서비스 엔드포인트로, @WebService 빈은 모두 이 주소(즉, JDK 기반의 단독형 서버) 밑으로 집결됨.
// 예를들어 weather라는 @WebService 빈의 액세스 경로는 http://localhost:8888/jaxws/weather 임.
// 브라우저에서 http://localhost:8888/jaxws/weather?wsdl 에 접속하면 SOAP WSDL 규약이 생성되어 반환됨.
// SOAP WSDL은 클라이언트가 서비스에 액세스하는 데 사용하는 규약. 생성된 WSDL을 보면 날씨 서비스 메서드를 아주 기본적으로 서술하고 있지만 프로그래밍 // 언어에 구애받지 않고 작동한다는 사실이 중요함. 이러한 중립성이 SOAP의 존재 가치 
```


# CXF를 이용해 웹 서비스 표출하기
* JAX-WS 서비스 익스포터 및 JDK JAX-WS 지원 기능을 이용하면 간단히 단독형 SOAP 엔드포인트를 익스포트 할 수 있지만 실제로 많은 자바 애플리케이션이 톰캣 같은 전용 런타임에서 작동되므로 사실 실효성은 떨어짐. 
* 톰캣 자체는 JAX-WS를 지원하지 않으므로 애플리케이션에 장착할 JAX-WS 런타임이 필요함.
* 가장 널리 쓰이는 런타임은 아파치 CXF
* CXF는 확실하게 검증된 빈틈없는 라이브러리임. 
* REST형 엔드포인트 API로 JAX-RS 같은 주요 표준을 효과적으로 지원
* 먼저 서블릿 3.1규격 서버(예: 아파치 톰캣 8.5)에서 애플리케이션을 시동하는 Initializer클래스를 봄. 

```java
public class Initializer implements WebApplicationInitializer {
   @Override
   public void onStartup(ServletContext container) throws ServletException {
     XmlWebApplicationContext context = new XmlWebApplicationContext();
     context.setConfigLocation("/WEB-INF/appContext.xml"); 
     
     container.addListener(new ContextLoaderListener(context));
     ServletRegistration.Dynamic cxf = container.addServlet("cxf", new CXFServlet());
     cxf.setLoadOnStartup(1);
     cxf.addMapping("/*");
   }
}
// Initializer 클래스는 스프링 MVC 애플리케이션과 생김새가 비슷함. 서비스를 표출하려면 해야 할 번거로운 일들을 CXFServlet에 맡기는 게 유일한 차이점임. 
```

```java
@Configuration
@ImportResource("classpath:META-INF/cxf/cxf.xml")
public class WeatherConfig {

    @Bean
    public WeatherService weatherService() {
         return new WeatherServiceImpl();
    }
    
    @Bean(initMethod = "publish")
    public EndpointImpl endpoint(Bus bus) {
        EndpointImpl endpoint = new EndpointImpl(bus, weatherService());
        endpoint.setAddress("/weather");
        return endpoint;
   }
}
// 엔드포인트는 EndpointImp 객체를 이용해 등록함. 이 객체는 (아파치 CXF가 제공한 cxf.xml) 파일을 임포트해 구성하는 CXF Bus를 필요로 하며, 스프링 빈인 weatherService를 구현체로 사용함. 서비스 주소는 address 프로퍼티에 지정함. 
// 좀 전에 Initializer 클래스에서 CXF 서블릿을 루트 디렉터리(/)에 마운트했기 때문에 CXF weatherService 엔드포인트는 (애플리케이션 컨텍스트 루트가 /cxf이므로) /cxf/weather 이하의 경로로 액세스 할 수 있음.
 
```

# 스프링 JaxWsPortProxyFactoryBean을 이용해 웹 서비스 호출하기
* 스프링은 SOAP WSDL 규약을 가져와 그 하부 서비스를 일반 스프링 빈처럼 다룰 수 있게 지원함.
* JaxWsPortProxyFactoryBean 덕분에 가능한 일임. 
* 다음은 JaxWsPortProxyFactoryBean을 이용해 weather라는 SOAP 서비스에 액세스하는 빈 코드 임.

```java
@Bean
public JaxWsPortProxyFactoryBean weatherService() throws MalformedURLException {
    JaxWsPortProxyFactoryBean weatherService = new JaxWsPortProxyFactoryBean();
    weatherService.setServiceInterface(WeatherService.class);
    weatherService.setWsdlDocumentUrl(new URL("http://localhost:8080/cxf/weather?WSDL"));
    weatherService.setNamespaceUri("http://weather.springrecipes.apress.com/");
    weatherService.setServiceName("weather");
    weatherService.setPortName("WeatherServiceImplPort");
    return weatherService;
} 
// weatherService라는 이름의 빈 인스턴스를 만들고 이를 사용해 그 하부 SOAP 서비스 메서드를 로컬에 있는 빈처럼(weatherService.getTemperatures(city, dates) 식으로) 호출 하는 것. JaxWsPortProxyFactoryBean은 지금부터 설명할 몇가지 필수 프로퍼티를 설정해야 함.
// serviceInterface는 SOAP 호출할 서비스 인터페이스 임. 날씨 서비스라면 서버 측 구현 코드를 이용하게 될테니 결국 같은 코드임.
// 서버 측 코드를 알 수 없는 SOAP 서비스라면 java2wsdl  같은 툴로 WSDL 규약에서 자바 인터페이스를 추출한 다음 액세스 해야 함. 클라이언트가 사용하는 // setServiceInterface에도 서버 측 구현체에 적용한 것과 같은 JAX-WS 애너테이션을 붙임.
// wsdlDocumentUrl은 WSDL 규약의 위치를 나타내는 프로퍼티임. 예제에서는 CXF SOAP 엔드포인트를 가리키고 있음. JAX-WS JDK 엔드포인트든, WSDL 규약이든 어느 것이라도 이 프로퍼티에 지정하면 똑같이 액세스 할 수 있음.
// namespaceUrl, serviceName, portName은 WSDL 규약 자체에 관한 프로퍼티임. WSDL 규약에서 네임스페이스, 서비스, 포트는 천차만별이기 때문에 스프링이 어떤 값을 이용해 서비스에 액세스하면 좋을지 귀띔해줘야 함. 
// 날씨 WSDL 규약을 하나씩 잘 살펴보면 쉽게 값을 확인할 수 있음.
```


# CXF를 이용해 웹 서비스 호출하기
* CXF를 이용해 웹 서비스 클라이언트를 작성
* 서비스 인터페이스를 클래스패스에 잘 놓아두기만 하면 CXF 네임스페이스 지원 기능을 이용해 클라이언트를 생성할 수 있음.
```java
@Configuration
@ImportResource("classpath:META-INF/cxf/cxf.xml")
public class WeatherConfigCxfClient {
   @Bean
   public WeatherServiceClient weatherClient(WeatherService weatherService) {
       return new WeatherServiceClient(weatherService);
   }

   @Bean
   public WeatherService weatherServiceProxy() {
      JaxWsProxyFactoryBean factory = new JaxWsProxyFactoryBean();
      factory.setServiceClass(WeatherService.class);
      factory.setAddress("http://localhost:8080/cxf/weather");
      return (WeatherService) factory.create();
   }
}
// @ImportResource("classpath:META-INF/cxf/cxf.xml") 를 붙여 아파치 CXF가 제공한 인프라 빈을 임포트함.
// 클라이언트를 생성하려면 일단 JaxWsProxyFactoryBean을 만들고 이 빈을 이용할 서비스 클래스 및 접속할 주소에 넘김.
// 이후 create() 메서드를 호출해 여느 WeatherService처럼 작동할 프록시를 생성함.
// 앞 레시피 예제처럼 클라이언트를 WeatherServiceClient에 주입한 뒤 weatherService 레퍼런스를 이용해 weatherService.getTemperatures (city, dates) 식으로) 호출하면 됨. 
```