## 과제 
XML SAOP 개발시 엘리먼트를 각 API 별 개발 

## 해결책 
* 스프링 마샬링 API를 개발한다 

스프링 마샬러 

JAXB 2.0   --> org.springframework.oxm.jaxb.Jaxb2Marshaller
Castor     --> org.springframework.oxm.castor.CastorMarshaller
XMLBeans   --> org.springframework.oxm.xmlbeans.XmlBeansMarshaller
JiBX       --> org.springframework.oxm.jibx.JibxMarshaller
XStream    --> org.springframework.oxm.xstream.XStreamMarshaller

## XML 마실링을 이용해 서비스 엔드포인트 작성하기 (캐스터 www.castor.com)

```java
package com.apress.springrecipes.weather;
...
public class GetTemperaturesRequest {
 private String city;
 private List<Date> dates;
 // Constructors, Getters and Setters
 ..
```


```java
package com.apress.springrecipes.weather;
...
public class GetTemperaturesResponse {
 private List<TemperatureInfo> temperatures;
 // Constructors, Getters and Setters
 ...
}
```

일단 객체 모델을 생성한 잉후엔 언드 엔드포인트든 쉽게 마샬링 기능을 넣을 수 있으습니다.  앞 레시피의 엔드포인트에 한번 적용 해봅니다 

```java

package com.apress.springrecipes.weather;

import org.springframework.ws.server.endpoint.annotation.Endpoint;
import org.springframework.ws.server.endpoint.annotation.PayloadRoot;
import org.springframework.ws.server.endpoint.annotation.RequestPayload;
import org.springframework.ws.server.endpoint.annotation.ResponsePayload;
import java.util.List;

@Endpoint
public class TemperatureMarshallingEndpoint {
	private static final String namespaceUri = "http://springrecipes.apress.com/weather/
schemas";
	private final WeatherService weatherService;

	public TemperatureMarshallingEndpoint(WeatherService weatherService) {
		this.weatherService = weatherService;
	}

	@PayloadRoot(localPart = "GetTemperaturesRequest", namespace = namespaceUri)
	public @ResponsePayload GetTemperaturesResponse getTemperature(@RequestPayload GetTemperaturesRequest request) {
		List<TemperatureInfo> temperatures = weatherService.getTemperatures(request.getCity(), request.getDates());
		return new GetTemperaturesResponse(temperatures);
	}
}


```
이 엔드포인트는 요청 객체를 처리하고 읍갑 객체를 처리하고 응답 객체를 돌려주는 일이 전부입니다 

## XML 마샬링을 이용해 웹 서비스 호출하기 

```java
package com.apress.springrecipes.weather.config;

import com.apress.springrecipes.weather.WeatherService;
import com.apress.springrecipes.weather.WeatherServiceClient;
import com.apress.springrecipes.weather.WeatherServiceProxy;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.ClassPathResource;
import org.springframework.oxm.castor.CastorMarshaller;
import org.springframework.ws.client.core.WebServiceTemplate;

@Configuration
public class SpringWsClientConfiguration {
	@Bean
	public WeatherServiceClient weatherServiceClient(WeatherService weatherService) throws Exception {
		return new WeatherServiceClient(weatherService);
	}

	@Bean
	public WeatherServiceProxy weatherServiceProxy(WebServiceTemplate webServiceTemplate) throws Exception {
		return new WeatherServiceProxy(webServiceTemplate);
	}

	@Bean
	public WebServiceTemplate webServiceTemplate() {
		WebServiceTemplate webServiceTemplate = new WebServiceTemplate(marshaller());
		webServiceTemplate.setDefaultUri("http://localhost:8080/springws/services");
		return webServiceTemplate;
	}

	@Bean
	public CastorMarshaller marshaller() {
		CastorMarshaller marshaller = new CastorMarshaller();
		marshaller.setMappingLocation(new ClassPathResource("/mapping.xml"));
		return marshaller;
	}
}
```


 