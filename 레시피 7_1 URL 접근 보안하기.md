# 레시피 7_1 URL 접근 보안하기

## 과제

- 대다수 웹 애플리케이션에는 특별이 보안에 신경 써야 할 민감한 URL이 있습니다. 이런 URL에 미인가 외부 유저가 제약 없이 접근할 수 없도록 보안하세요.

## 해결책

- 스프링 시큐리티를 이용하면 몇가지 구성만으로도 웹 애플리케이션의 URL 접근을 선언적인 방식으로 보안
- 스프링 시큐리티는 HTTP 요청에 서블릿 필터를 적용해 보안을 처리
- `AbstractSecurityWebApplicationInitializer` 라는 베리스 클래스를 상속하면 편리하게 필터를 등록하고 구성 내용이 자동 감지되게 할 수 있다
- `WebSecurityConfigurerAdapter`라는 구성 어댑터에 준비된 다양한 configure() a세더를 이용하면 웹 애플리케이션 보안을 쉽게 구성할 수 있다.
- 다음의 기본 보안 설정을 바로 적용 가능
  - **폼 기반 로그인 서비스(form-based login service)** : 유저가 애플리케이션에 로그인하는 기본 폼 페이지를 제공
  - **HTTP 기본인증(Basic authentication)** : 요청 헤더에 표시된 HTTP 기본 인증 크레덴션을 처리한다. 원격 프로토콜, 웹 서비스를 이용해 인증 요청을 할때에도 쓰인다.
  - **로그아웃 서비스** : 유저를 로그아웃시키는 핸들러를 기본 제공
  - **익명 로그인(anonymous login)** : 익명 유저도 주체를 할당하고 권한을 부여해서 마치 일반 유저처럼 처리
  - **서블릿 API 연계** : such as HttpServletRequest.isUserInRole() , HttpServletRequest.getUserPrincipal() 같은 표준 서블릿 API를 이용해 웹 애플리케이션에 위치한 보안 정보에 접근
  - **CSFR** : 사이트 간 요청 위조 방어용 토큰을 생성해 HttpSession에 넣는다.
  - **보안 헤더** : 보안이 적용된 패키지에 대해서 캐시를 해제하는 식으로 XSS 방어, 전송 보안(transfer security), X-Frame 보안 기능을 제공

## 풀이

- 스프링 시큐리티가 사용하는 필터를 등록
- 방금전 소개한 클래스를 상속받는 방법이 가장 알기 쉽다.

```java
package com.apress.springrecipes.board.security;

import org.springframework.security.web.context.AbstractSecurityWebApplicationInitializer;

public class TodoSecurityInitializer extends AbstractSecurityWebApplicationInitializer {
    public TodoSecurityInitializer() {
    	super(TodoSecurityConfig.class);
	}
}
```

`AbstractSecurityWebApplicationInitializer`생성자는 하나 이상의 구성 클래스를 인수로 받아 보안 기능을 가동

> 프로젝트에 이미 `AbstractAnnotationConfigDispatcherServletInitializer`를 상속한 클래스가 있으면 그 클래스에 보안 구성을 추가하세요. 안 그러면 애플리케이션 시동중 예외가 발생합니다.

스프링 시큐리티를 웹/서비스 레이어의 구성 클래스의 설정해도 되긴 하지만 다른 클래스로 나누어 구성하는 편이 좋다. 내부의 구성 클래스 목록에 이 클래스를 추가하면 된다.

먼저 TodoSecurityConfig 클래스를 만들어 보안을 구성하자.

```java
package com.apress.springrecipes.board.security;

import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.
WebSecurityConfigurerAdapter;

@Configuration
@EnableWebSecurity
public class TodoSecurityConfig extends WebSecurityConfigurerAdapter {}
```

애플리 케이션 배포후 http://localhost:8080/todo/toods에 접속하면 스프링 시큐리티가 기본 제공하는 로그인 페이지가 나타난다.

### URL 접근 보안하기

WebSecurityConfigurerAdapter 클래스에 있는 `configure(HttpSecurity http)` 메서드는 anyRequest().
authenticated()기본적으로 매번 요청이 들어올 떄마다 반드시 인증을 받도록 강제한다.

```java
protected void configure(HttpSecurity http) throws Exception {
    http
    .authorizeRequests()
    .anyRequest().authenticated()
    .and()
    .formLogin().and()
    .httpBasic();
}
```

이제 보안 규칙을 작성해보자. 그냥 로그인만 할 수 있는 정도가 아니라, 더 강력한 URL 접근 규칙도 정의 가능

```java
package com.apress.springrecipes.board.security;

import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.annotation.authentication.builders.
AuthenticationManagerBuilder;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.
WebSecurityConfigurerAdapter;

@Configuration
@EnableWebSecurity
public class TodoSecurityConfig extends WebSecurityConfigurerAdapter {
   
    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.inMemoryAuthentication()
        .withUser("marten@ya2do.io").password("user").authorities("USER")
        .and()
        .withUser("admin@ya2do.io").password("admin").authorities("USER", "ADMIN");
    }
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
        .antMatchers("/todos*").hasAuthority("USER")
        .antMatchers(HttpMethod.DELETE, "/todos*").hasAuthority("ADMIN")
        .and()
        	.formLogin()
        .and()
        	.csrf().disable();
    }
    
}
```

### CSFR 공격 방어

- CSFR 방어 기능이 작동하는 상태에서 스프링 시큐리티는 `CsrfTokenRepository` 인터페이스의 구현체를 이용해 토큰 값을 생성/보관하는 `CsfrFilter`를 보안 필터 목록에 추가
- 기본 구현체인 `HttpSessionCsrfTokenRepository`클래스는 그 이름 그대로 생성한 토큰을 `HttpSession`에 저장하며 `CookieCsrfTokenRepository`클래스는 쿠키에 토큰 정보를 보관

다음은 HttpSessionCsrfTokenRepository를 명시적으로 구성한 예제 코드

```java
@Override
protected void configure(HttpSecurity http) throws Exception {
    HttpSessionCsrfTokenRepository repo = new HttpSessionCsrfTokenRepository();
    repo.setSessionAttributeName("csfr_token");
    repo.setParameterName("csfr_token")
    http.csrf().csrfTokenRepository(repo);
}
```

- CSFR 방어 기능이 켜진 상태에서 애플리케이션에 로그인 후 할일을 완료 또는 삭제 처리하려고 시도하면 CSFR 토큰이 없기 떄문에 실패
- 콘텐트를 수정하는 요청을 전송할 때 CSFR 토큰을 서버에 재전송하면 된다.
- 알기 쉽게 토큰 값을 폼의 hidden 입력 필드에 심어 두면 된다.
- `HttpSessionCsrfTokenRepository`는 _csfr라는 세션값으로 토큰을 보관
- 폼에서는 _csfr의 parameterName, token 속성을 이용해 input 태그를 렌더링할 수 있다.

다시 폼을 전송해보면 토큰도 함께 전송되므로 정상 처리된다.

할 일을 완료하고 삭제하는 각 폼에 다음 한 줄을 각각 넣는다.

```java
<input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}"/>
```

스프링 MVC 폼 태그를 사용하는 경우 CSFR 토큰은 자동으로 추가 된다. 물밑에서 스프링 시큐리티가 클래스를 등록하고 이 클래스가 토큰을 알아서 폼에 넣어주는 덕분에 따로 코드를 수정할 필요가 없다.