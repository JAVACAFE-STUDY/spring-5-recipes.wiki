# [레시피 4-3] 스프링으로 REST 서비스 액세스하기

## 과제
스프링 애플리케이션 서드파티 REST 서비스의 페이로드를 받아 사용하세요

## 해결책
* 스프링 애플리케이션 에서 서드파티 REST 서비스는 RestTemplate 클래스를 이용해 액세스합니다.
* 스프링 애플리케이션에서 REST 서비스를 호출하고 반환받는 페이로드를 사용하기 아주 간편해 졌습니다.

## 풀이
```java
    @GetMapping("/members")
    public Member member(){
        return Member
                .builder()
                .address("address")
                .age(10)
                .email("asdasd@asd.com")
                .build();
    }
    
    ...
    @Override
    public void run(ApplicationArguments args) throws Exception {
        final RestTemplate restTemplate = restTemplateBuilder.build();
        final String URL = "http://localhost:8080/members";
        final String result = restTemplate.getForObject(URL, String.class);
        System.out.println(result); //{"name":"name","email":"asdasd@asd.com","age":10,"address":"address"}
    }
```
* RestTemplate 클래스를 메서드를 이요해서 REST 서비스를 엑세스해서 그 결과를 print로 출력한 코드입니다.
* `getContentAsString()` 메서드 호출 결과로 받은 응답은 stirng contentAsString 변수에 할당됩니다.
* JSON을 문자열을 데이터 추출하는 조작은 비효율적이고 실수를 하기 좋은 구조입니다.

### 매개변수화한 URL에서 데이터 가져오기
```java
    @Override
    public void run(ApplicationArguments args) throws Exception {
        final RestTemplate restTemplate = restTemplateBuilder.build();
        Map<String, String> params = new HashMap<>();
        params.put("memberId", "1");

        final String URL = "http://localhost:8080/members/{memberId}";
        final String result = restTemplate.getForObject(URL, String.class, params);
        System.out.println(result); // {"name":"name","email":"asdasd@asd.com","age":10,"address":"address"}
    }
```
* `http://localhost:8080/members/{memberId}` 처럼 URL 자체를 매개변수화 해서 바인딩 시킬 수 있습니다.
* `http://localhost:8080/members/1` 가 실제 호출되는 URL 주소
* 
### 데이터를 매핑된 객체로 가져오기

```java
    @Override
    public void run(ApplicationArguments args) {
        final RestTemplate restTemplate = restTemplateBuilder.build();
        final String URL = "http://localhost:8080/members";
        final Member member = restTemplate.getForObject(URL, Member.class);
        System.out.println(member.toString()); // Member(name=name, email=asdasd@asd.com, age=10, address=address)
    }

```
* 리턴 타입을 인자로 넘긴 클래스타입으로 받을 수 있음 Member.class
* 캡슐화 안전성 등등 해당 방법이 가장 좋다고 생각

### RestTemplateBuilder 사용법

```java
@Component
public class RestTemplateFactory {
    @Autowired
    private RestTemplateBuilder restTemplateBuilder;

    @Bean
    public RestTemplate restTemplate() {
        return restTemplateBuilder
                .additionalInterceptors(new CustomClientHttpRequestInterceptor())
                .errorHandler(new CustomResponseErrorHandler())
                .setConnectTimeout(3000)
                .build();
    }
}
```
* additionalInterceptors: Http Request 에대한 로깅 처리
* errorHandler : Http Request 에러 핸들링 처리
* setConnectTimeout : Http connection Timeout 설정

```java
@Slf4j
public class CustomClientHttpRequestInterceptor implements ClientHttpRequestInterceptor {
    
    @Override
    public ClientHttpResponse intercept(HttpRequest request, byte[] body, ClientHttpRequestExecution execution) throws IOException {
        logRequestDetails(request, body);
        return execution.execute(request, body);
    }

    private void logRequestDetails(HttpRequest request, byte[] body) {
        log.info("================");
        log.info("Headers: {}", request.getHeaders()); 
        log.info("Request Method: {}", request.getMethod());
        log.info("Request URI: {}", request.getURI());
        log.info("Request body: {}", new String(body, StandardCharsets.UTF_8));
        log.info("================");
    }
}
```
```
 Headers: {Accept=[application/json, application/json, application/*+json, application/*+json], Content-Type=[application/json;charset=UTF-8],
 Request Method: POST
 Request URI: http://localhost:8080/members
 Request body: {"name":null,"email":null,"age":10,"address":null}
```

```java
@Slf4j
public class CustomResponseErrorHandler implements ResponseErrorHandler {

    @Override
    public boolean hasError(ClientHttpResponse response) throws IOException {
        final HttpStatus statusCode = response.getStatusCode();
        return !statusCode.is2xxSuccessful();
    }

    @Override
    public void handleError(ClientHttpResponse response) throws IOException {
        final String error = getErrorAsString(response);

        log.error("================");
        log.error("Headers: {}", response.getHeaders());
        log.error("Response Status : {}", response.getRawStatusCode());
        log.error("Request body: {}", error);
        log.error("================");

        throw new RestClientException(error);
    }

    private String getErrorAsString(ClientHttpResponse response) throws IOException {
        final InputStream is = response.getBody();
        final Reader reader = new InputStreamReader(is);
        final BufferedReader bufferedReader = new BufferedReader(reader);
        final String error = bufferedReader.readLine();

        is.close();
        reader.close();
        bufferedReader.close();
        return error;
    }
}
```

```
Headers: {Content-Type=[application/json;charset=UTF-8], Transfer-Encoding=[chunked], Date=[Fri, 05 Oct 2018 16:44:21 GMT], Connection=[close]}
Response Status : 400
Request body: {
  "timestamp": "2018-10-05T16:44:21.354+0000",
  "status": 400,
  "error": "Bad Request",
  "errors": [
    ..
      "defaultMessage": "반드시 값이 존재하고 길이 혹은 크기가 0보다 커야 합니다.",
      "objectName": "member",
      "field": "name",
    },
    ...
  ],
  "message": "Validation failed for object='member'. Error count: 2",
  "path": "/members"
}
```
