# 과제 
* SOAP는 상이한 플랫폼 간의 통신을 위한 엔터프라이즈 표준 기술임.
* 아주 중요한 원격 작업을 수행하는 현대 소프트웨어는 대부분 SOAP를 사용함.
* 개발한 자바 애플리케이션에서 서드파티 SOAP 웹 서비스를 호출하려고 함. 또 반대로 실행 플랫폼이 다른 서드파티 애플리케이션에서 자바 애플리케이션에 있는 웹 서비스를 SOAP를 사용해 호출할 수 있게 표출하려고 함.

# 해결책
* JAX-WS @WebService, @WebMethod 및 스프링 SimpleJaxWsServiceExporter를 이용해서 SOAP을 사용해 빈에 구현된 비즈니스 로직에 액세스 함. 아파치 CXF를 스프링과 함께 사용하면 톰캣 같은 자바 서버에 SOAP 서비스를 표출할 수 있음. 
* 스프링에서 아파치 CXF를 이용하거나 스프링 JaxWsPortProxyFactoryBean을 활용하면 SOAP 서비스에 액세스할 수 있음.

# SOAP
# CXF 
# JAX-WS 

# 풀이
JAX-WS 2.0의 전신은 JAX-RPC 1.1(XML 기반 웹 서비스용 자바 API) 임. 자바로 SOAP을 다룬다면 자바 EE 및 표준 JDK 모두 기꺼이 지원하는 JAX-WS가 가장 최신 표준임.

# JDK의 JAX-WS 엔드포인트 지원 기능을 이용해 웹 서비스 표출하기
* 자바 JDK에 내장된 JAX-WS 런타임을 이용해 JAX-WS 서비스를 표출하는 방법임. 
* 따라서 굳이 JAX-WS 서비스를 자바 웹 어플리케이션의 일부로 배포할 필요가 없음. 다른 런타임이 없으면 JDK가 제공하는 JAX-WS 지원 기능이 사용됨. 
* 지금부터 앞 레시피에서 작성한 날씨 애플리케이션을 JAX-WS로 구현함.
* 클라이언트에서 표시할 날씨 서비스는 애너테이션을 붙여 표시하고 WeatherServiceImpl 클래스에는 @WebService, @WebMethod를 붙임. 
* Main 클래스에는 @WebService를 표출되는 서비스 메서드에는 @WebMethod를 각각 적용함. 

