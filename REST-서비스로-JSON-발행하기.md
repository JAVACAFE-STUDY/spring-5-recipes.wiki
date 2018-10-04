## 과제 
스프링에서 JSON 기반의 REST 서비스를 발행해야 한다.

## 해결책
* [x] 애플리케이션 데이터 자체를 REST 서비스로 발행
 * **@RequestMapping**과 **@PathVariable** 애너테이션을 사용하여 스프링 MVC 핸들러 메서드가 자신이 조회한 데이터를 REST 서비스로 발행
 * REST 서비스의 페이로드(전송하려는 데이터)를 생성하는 다양한 메커니즘 중 하나인 **MarshallingView** 클래스 사용
* [ ] 애플리케이션에서 쓸 데이터를 서드파티 REST 서비스에서 가져오는 것

> * 브라우저에는 자바스크립트 언어 해석기는 다 장착되어 있기 때문에 JSON 형식으로 페이로드를 받아 처리하는 방식이 XML 방식보다 훨씬 효율적
> * 표준규격인 RSS/아톰 피드와는 달리, JSON은 구조가 정해져 있지 않음


## 풀이

### MappingJackson2JsonView로 JSON 만들기

```java
@RequestMapping("/members")
public String getRestMembers(Model model) {
  Members members = new Members();
  members.addMembers(memberService.findAll());
  model.addAttribute("members", members);
  return "jsonmembertemplate";
}
```
엔드포인트 URL: host_name/[애플리케이셔명]/members.json

```java 
@Configuration
@EnableWebMvc
@ComponentScan(basePackages = "com.apress.springrecipes.court")
public class CourtRestConfiguration {

  @Bean
  public View jsonmembertemplate() {
    MappingJackson2JsonView view = new MappingJackson2JsonView();
    view.setPrettyPrint(true);
    return view;
  }
}
```

* 실행 결과

```xml
{
  "members" : {
    "members" : [ {
      "name" : "Marten Deinum",
      "phone" : "00-31-1234567890",
      "email" : "marten@deinum.biz"
    }, {
      "name" : "John Doe",
      "phone" : "1-800-800-800",
      "email" : "john@doe.com"
    }, {
      "name" : "Jane Doe",
      "phone" : "1-801-802-803",
      "email" : "jane@doe.com"
    } ]
  }
}
```

### 메서드와 뷰 추가

```java
@Controller
public class RestMemberController {
  ...
  @RequestMapping(value="/members", produces=MediaType.APPLICATION_XML_VALUE)
  public String getRestMembersXml(Model model) {
    Members members = new Members();
    members.addMembers(memberService.findAll());
    model.addAttribute("members", members);
    return "xmlmembertemplate";
  }

  @RequestMapping(value="/members", produces= MediaType.APPLICATION_JSON_VALUE)
  public String getRestMembersJson(Model model) {
    Members members = new Members();
    members.addMembers(memberService.findAll());
    model.addAttribute("members", members);
    return "jsonmembertemplate";
  }
}
```

### @ResponseBody로 JSON 만들기
```java
package com.apress.springrecipes.court.web;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
...

@Controller
public class RestMemberController {
...
  @RequestMapping("/member/{memberid}")
  @ResponseBody
  public ResponseEntity<Member> getMember(@PathVariable("memberid") long memberID) {
    Member member = memberService.find(memberID);
    if (member != null) {
      return new ResponseEntity<Member>(member, HttpStatus.OK);
    }
    return new ResponseEntity(HttpStatus.NOT_FOUND);
  }
}
```

View를 전혀 구성하지 않았지만, JAXB 2, 잭슨, ROME 등 스프링 MVC가 클래스패스에 있는 것들을 자동 감지하여 적합한 HttpMessageConverter를 알아서 등록

### GSON으로 JSON 만들기
잭슨 대신 GSON 라이브러리를 클래스패스에 추가하면 GSON으로 JSON을 생성

```xml
<dependency>
  <groupId>com.google.code.gson</groupId>
  <artifactId>gson</artifactId>
  <version>2.8.0</version>
</dependency>
```

```groovy
compile 'com.google.code.gson:gson:2.8.0'
```