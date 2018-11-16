# 과제 
* SOAP는 상이한 플랫폼 간의 통신을 위한 엔터프라이즈 표준 기술임.
* 아주 중요한 원격 작업을 수행하는 현대 소프트웨어는 대부분 SOAP를 사용함.
* 개발한 자바 애플리케이션에서 서드파티 SOAP 웹 서비스를 호출하려고 함. 또 반대로 실행 플랫폼이 다른 서드파티 애플리케이션에서 자바 애플리케이션에 있는 웹 서비스를 SOAP를 사용해 호출할 수 있게 표출하려고 함.

# 웹 서비스 
웹 서비스(web service)는 네트워크 상에서 서로 다른 종류의 컴퓨터들 간에 상호작용을 하기 위한 소프트웨어 시스템. 웹 서비스는 서비스 지향적 분산 컴퓨팅 기술의 일종이다. 웹 서비스 프로토콜 스택은 SOAP, WSDL, UDDI 등으로 이루어진다. 모든 메시징에 XML이 사용되어 상호운용성이 높음.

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
# JAX-WS 

# 풀이
JAX-WS 2.0의 전신은 JAX-RPC 1.1(XML 기반 웹 서비스용 자바 API) 임. 자바로 SOAP을 다룬다면 자바 EE 및 표준 JDK 모두 기꺼이 지원하는 JAX-WS가 가장 최신 표준임.

# JDK의 JAX-WS 엔드포인트 지원 기능을 이용해 웹 서비스 표출하기
* 자바 JDK에 내장된 JAX-WS 런타임을 이용해 JAX-WS 서비스를 표출하는 방법임. 
* 따라서 굳이 JAX-WS 서비스를 자바 웹 어플리케이션의 일부로 배포할 필요가 없음. 다른 런타임이 없으면 JDK가 제공하는 JAX-WS 지원 기능이 사용됨. 
* 지금부터 앞 레시피에서 작성한 날씨 애플리케이션을 JAX-WS로 구현함.
* 클라이언트에서 표시할 날씨 서비스는 애너테이션을 붙여 표시하고 WeatherServiceImpl 클래스에는 @WebService, @WebMethod를 붙임. 
* Main 클래스에는 @WebService를 표출되는 서비스 메서드에는 @WebMethod를 각각 적용함. 

