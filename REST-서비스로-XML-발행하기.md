## 과제 
스프링에서 XML 기반의 REST 서비스를 발행해야 한다.

## 해결책
* [x] 애플리케이션 데이터 자체를 REST 서비스로 발행
 * **@RequestMapping**과 **@PathVariable** 애너테이션을 사용하여 스프링 MVC 핸들러 메서드가 자신이 조회한 데이터를 REST 서비스로 발행
 * REST 서비스의 페이로드(전송하려는 데이터)를 생성하는 다양한 메커니즘 중 하나인 **MarshallingView** 클래스 사용
* [ ] 애플리케이션에서 쓸 데이터를 서드파티 REST 서비스에서 가져오는 것

## 풀이

### MarshallingView로 XML 만들기

```java
package com.apress.springrecipes.court.web;

import com.apress.springrecipes.court.domain.Members;
import com.apress.springrecipes.court.service.MemberService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
public class RestMemberController {

  private final MemberService memberService;
  
  @Autowired
  public RestMemberController(MemberService memberService) {
    super();
    this.memberService=memberService;
  }
  
  @RequestMapping("/members")
  public String getRestMembers(Model model) {
    Members members = new Members();
    members.addMembers(memberService.findAll());
    model.addAttribute("members", members);
    return "membertemplate";
  }
}
```
엔드포인트 URL: host_name/[애플리케이셔명]/members.xml

```java 
@Configuration
@EnableWebMvc
@ComponentScan(basePackages = "com.apress.springrecipes.court")
public class CourtRestConfiguration {

  @Bean
  public View membertemplate() {
    return new MarshallingView(jaxb2Marshaller());
  }
  
  @Bean
  public Marshaller jaxb2Marshaller() {
    Jaxb2Marshaller marshaller = new Jaxb2Marshaller();
    marshaller.setClassesToBeBound(Members.class, Member.class);
    return marshaller;
  }
  
  @Bean
  public ViewResolver viewResolver() {
    return new BeanNameViewResolver();
  }
}
```

```java 
package com.apress.springrecipes.court.domain;

import javax.xml.bind.annotation.XmlRootElement;

@XmlRootElement
public class Member {
  private String name;
  private String phone;
  private String email;
  
  public String getEmail() {
    return email;
  }
  
  public String getName() {
    return name;
  }
  
  public String getPhone() {
    return phone;
  }
  
  public void setEmail(String email) {
    this.email = email;
  }
  
  public void setName(String name) {
    this.name = name;
  }
  
  public void setPhone(String phone) {
    this.phone = phone;
  }
}
```

```java 
package com.apress.springrecipes.court.domain;

import javax.xml.bind.annotation.XmlAccessType;
import javax.xml.bind.annotation.XmlAccessorType;
import javax.xml.bind.annotation.XmlElement;
import javax.xml.bind.annotation.XmlRootElement;
import java.util.ArrayList;
import java.util.Collection;
import java.util.List;

@XmlRootElement
@XmlAccessorType(XmlAccessType.FIELD)
public class Members {

  @XmlElement(name="member")
  private List<Member> members = new ArrayList<>();
  
  public List<Member> getMembers() {
    return members;
  }
  
  public void setMembers(List<Member> members) {
    this.members = members;
  }

  public void addMembers(Collection<Member> members) {
    this.members.addAll(members);
  }
}
```

* 실행 결과

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<members>
  <member>
    <email>marten@deinum.biz</email>
    <name>Marten Deinum</name>
    <phone>00-31-1234567890</phone>
  </member>
  <member>
    <email>john@doe.com</email>
    <name>John Doe</name>
    <phone>1-800-800-800</phone>
  </member>
  <member>
    <email>jane@doe.com</email>
    <name>Jane Doe</name>
    <phone>1-801-802-803</phone>
  </member>
</members>
```

### @ResponseBody로 XML 만들기

```java
@Controller
public class RestMemberController {
  ...
  @RequestMapping("/members")
  @ResponseBody
  public Members getRestMembers() {
    Members members = new Members();
    members.addMembers(memberService.findAll());
    return members;
  }
}
```

### @PathVariable로 결과 거르기

```java
import org.springframework.web.bind.annotation.PathVariable;
@Controller
public class RestMemberController {
  ...
  @RequestMapping("/member/{memberid}")
  @ResponseBody
  public Member getMember(@PathVariable("memberid") long memberID) {
    return memberService.find(memberID);
  }
}
```

```java
@InitBinder
public void initBinder(WebDataBinder binder) {
  SimpleDateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");
  binder.registerCustomEditor(Date.class, new CustomDateEditor(dateFormat, false));
}

@RequestMapping("/reservations/{date}")
public void getReservation(@PathVariable("date") Date resDate) { ... }
```

### @ResponseEntity로 클라이언트에게 알려주기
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