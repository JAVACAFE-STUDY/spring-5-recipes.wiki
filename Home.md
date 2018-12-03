# Spring 5 Receipes

## CHAPTER 1 스프링 개발 툴 
* [레시피 1-1] STS로 스프링 애플리케이션 빌드하기 
* [레시피 1-2] 인텔리제이로 스프링 애플리케이션 빌드하기 
* [레시피 1-3] 메이븐 CLI로 스프링 애플리케이션 빌드하기 
* [레시피 1-4] 메이븐 래퍼로 스프링 애플리케이션 빌드하기 
* [레시피 1-5] 그레이들 CLI로 스프링 애플리케이션 빌드하기 
* [레시피 1-6] 그레이들 래퍼로 스프링 애플리케이션 빌드하기 

## CHAPTER 2 스프링 코어
* [[레시피 2-1] 자바로 POJO 구성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-2-1-%EC%9E%90%EB%B0%94%EB%A1%9C-POJO-%EA%B5%AC%EC%84%B1%ED%95%98%EA%B8%B0)
* [[레시피 2-2] 생성자 호출해서 POJO 생성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-2-2-%EC%83%9D%EC%84%B1%EC%9E%90-%ED%98%B8%EC%B6%9C%ED%95%B4%EC%84%9C-POJO-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0)
* [[레시피 2-3] POJO 레퍼런스와 자동 연결을 이용해 다르 POJO와 상호 작용하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-2-3--POJO-%EB%A0%88%ED%8D%BC%EB%9F%B0%EC%8A%A4%EC%99%80-%EC%9E%90%EB%8F%99-%EC%97%B0%EA%B2%B0%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%B4-%EB%8B%A4%EB%A5%B4-POJO%EC%99%80-%EC%83%81%ED%98%B8-%EC%9E%91%EC%9A%A9%ED%95%98%EA%B8%B0)
* [[레시피 2-4] @Resource와 @Inject를 붙여 POJO 자동 연결하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-2-4%5D-@Resource%EC%99%80-@Inject%EB%A5%BC-%EB%B6%99%EC%97%AC-POJO-%EC%9E%90%EB%8F%99-%EC%97%B0%EA%B2%B0%ED%95%98%EA%B8%B0)
* [[레시피 2-5] @Scope를 붙여 POJO 스코프 지정하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/@Scope%EB%A5%BC-%EB%B6%99%EC%97%AC-POJO-%EC%8A%A4%EC%BD%94%ED%94%84-%EC%A7%80%EC%A0%95%ED%95%98%EA%B8%B0)
* [[레시피 2-6] 외부 리소스(텍스트, XML, 프로퍼티, 이미지 파일)의 데이터 사용하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EC%99%B8%EB%B6%80-%EB%A6%AC%EC%86%8C%EC%8A%A4(%ED%85%8D%EC%8A%A4%ED%8A%B8,-XML,-%ED%94%84%EB%A1%9C%ED%8D%BC%ED%8B%B0,-%EC%9D%B4%EB%AF%B8%EC%A7%80-%ED%8C%8C%EC%9D%BC)%EC%9D%98-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)
* [[레시피 2-7] 프로퍼티 파일에서 로케일마다 다른 다국어 메시지를 해석하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%ED%94%84%EB%A1%9C%ED%8D%BC%ED%8B%B0-%ED%8C%8C%EC%9D%BC%EC%97%90%EC%84%9C-%EB%A1%9C%EC%BC%80%EC%9D%BC%EB%A7%88%EB%8B%A4-%EB%8B%A4%EB%A5%B8-%EB%8B%A4%EA%B5%AD%EC%96%B4-%EB%A9%94%EC%8B%9C%EC%A7%80%EB%A5%BC-%ED%95%B4%EC%84%9D%ED%95%98%EA%B8%B0)
* [[레시피 2-8] 애너테이션을 이용해 POJO 초기화/폐기 커스터마이징하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EC%95%A0%EB%84%88%ED%85%8C%EC%9D%B4%EC%85%98%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%B4-POJO-%EC%B4%88%EA%B8%B0%ED%99%94-%ED%8F%90%EA%B8%B0-%EC%BB%A4%EC%8A%A4%ED%84%B0%EB%A7%88%EC%9D%B4%EC%A7%95%ED%95%98%EA%B8%B0)
* [[레시피 2-9] 후처리기를 만들어 POJO 검증/수정하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B2-9%5D-%ED%9B%84%EC%B2%98%EB%A6%AC%EA%B8%B0%EB%A5%BC-%EB%A7%8C%EB%93%A4%EC%96%B4-POJO-%EA%B2%80%EC%A6%9D-%EC%88%98%EC%A0%95%ED%95%98%EA%B8%B0)
* [[레시피 2-10] 팩토리(정적 메서드, 인스턴스 메서드, 스프링 FactoryBean)로 POJO 생성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B2-10%5D-%ED%8C%A9%ED%86%A0%EB%A6%AC(%EC%A0%95%EC%A0%81-%EB%A9%94%EC%84%9C%EB%93%9C,-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EB%A9%94%EC%84%9C%EB%93%9C,-%EC%8A%A4%ED%94%84%EB%A7%81-FactoryBean)%EB%A1%9C-POJO-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0)
* [[레시피 2-11] 스프링 환경 및 프로파일마다 다른 POJO 로드하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B2-11%5D-%EC%8A%A4%ED%94%84%EB%A7%81-%ED%99%98%EA%B2%BD-%EB%B0%8F-%ED%94%84%EB%A1%9C%ED%8C%8C%EC%9D%BC%EB%A7%88%EB%8B%A4-%EB%8B%A4%EB%A5%B8-POJO-%EB%A1%9C%EB%93%9C%ED%95%98%EA%B8%B0) 
* [[레시피 2-12] POJO에게 IoC 컨테이너 리소스 알려주기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B2-12%5D-POJO%EC%97%90%EA%B2%8C-IoC-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%95%8C%EB%A0%A4%EC%A3%BC%EA%B8%B0)  
* [[레시피 2-13] 애너테이션을 활용해 애스펙트 지향 프로그래밍하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-2-13%5D-%EC%95%A0%EB%84%88%ED%85%8C%EC%9D%B4%EC%85%98%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%B4-%EC%95%A0%EC%8A%A4%ED%8E%99%ED%8A%B8-%EC%A7%80%ED%96%A5-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D%ED%95%98%EA%B8%B0) 
* [[레시피 2-14] 조인포인트 정보 가져오기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-2-14%5D-%EC%A1%B0%EC%9D%B8%ED%8F%AC%EC%9D%B8%ED%8A%B8-%EC%A0%95%EB%B3%B4-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0) 
* [[레시피 2-15] @Order로 애스펙트 우선순위 설정하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-2-15%5D-@Order%EB%A1%9C-%EC%95%A0%EC%8A%A4%ED%8E%99%ED%8A%B8-%EC%9A%B0%EC%84%A0%EC%88%9C%EC%9C%84-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0) 
* [[레시피 2-16] 애스펙트 포인트컷 재사용하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-2-16%5D-%EC%95%A0%EC%8A%A4%ED%8E%99%ED%8A%B8-%ED%8F%AC%EC%9D%B8%ED%8A%B8%EC%BB%B7-%EC%9E%AC%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0) 
* [[레시피 2-17] AspectJ 포인트컷 표현식 작성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-2_17-AspectJ-%ED%8F%AC%EC%9D%B8%ED%8A%B8%EC%BB%B7-%ED%91%9C%ED%98%84%EC%8B%9D-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0)
* [[레시피 2-18] 인트로덕션을 이용해 POJO에 기능 더하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-2_18-%EC%9D%B8%ED%8A%B8%EB%A1%9C%EB%8D%95%EC%85%98%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%B4-POJO%EC%97%90-%EA%B8%B0%EB%8A%A5-%EB%8D%94%ED%95%98%EA%B8%B0)
* [[레시피 2-19] AOP를 이용해 POJO에 상태 추가하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-2_19-AOP%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%B4-POJO%EC%97%90-%EC%83%81%ED%83%9C-%EC%B6%94%EA%B0%80%ED%95%98%EA%B8%B0)
* [[레시피 2-20] AspectJ 애스펙트를 로드 타임 위빙하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-2_20-AspectJ-%EC%95%A0%EC%8A%A4%ED%8E%99%ED%8A%B8%EB%A5%BC-%EB%A1%9C%EB%93%9C-%ED%83%80%EC%9E%84-%EC%9C%84%EB%B9%99%ED%95%98%EA%B8%B0)
* [[레시피 2-21] 스프링에서 AspectJ 애스펙트 구성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-2-21%5D-%EC%8A%A4%ED%94%84%EB%A7%81%EC%97%90%EC%84%9C-AspectJ-%EC%95%A0%EC%8A%A4%ED%8E%99%ED%8A%B8-%EA%B5%AC%EC%84%B1%ED%95%98%EA%B8%B0)
* [[레시피 2-22] AOP를 이용해 POJO를 도메인 객체에 주입하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-2-22%5D-AOP%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%B4-POJO%EB%A5%BC-%EB%8F%84%EB%A9%94%EC%9D%B8-%EA%B0%9D%EC%B2%B4%EC%97%90-%EC%A3%BC%EC%9E%85%ED%95%98%EA%B8%B0)
* [[레시피 2-23] 스프링 TaskExecutor로 동시성 적용하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-2-23%5D-%EC%8A%A4%ED%94%84%EB%A7%81-TaskExecutor%EB%A1%9C-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0)
* [[레시피 2-24] POJO끼리 애플리케이션 이벤트 주고받기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-2-24%5D-POJO%EB%81%BC%EB%A6%AC-%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%A3%BC%EA%B3%A0%EB%B0%9B%EA%B8%B0)

## CHAPTER 3 스프링 MVC
* [[레시피 3-1] 간단한 스프링 MVC 웹 애플리케이션 개발하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-3-1%5D-%EA%B0%84%EB%8B%A8%ED%95%9C-%EC%8A%A4%ED%94%84%EB%A7%81-MVC-%EC%9B%B9-%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98-%EA%B0%9C%EB%B0%9C%ED%95%98%EA%B8%B0)
* [[레시피 3-2] @RequestMapping에서 요청 매핑하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-3-2%5D-@RequestMapping%EC%97%90%EC%84%9C-%EC%9A%94%EC%B2%AD-%EB%A7%A4%ED%95%91%ED%95%98%EA%B8%B0)
* [[레시피 3-3] 핸들러 인터셉터로 요청 가로채기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-3-3%5D-%ED%95%B8%EB%93%A4%EB%9F%AC-%EC%9D%B8%ED%84%B0%EC%85%89%ED%84%B0%EB%A1%9C-%EC%9A%94%EC%B2%AD-%EA%B0%80%EB%A1%9C%EC%B1%84%EA%B8%B0)
* [[레시피 3-4] 유저 로케일 해석하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-3_4-%EC%9C%A0%EC%A0%80-%EB%A1%9C%EC%BC%80%EC%9D%BC-%ED%95%B4%EC%84%9D%ED%95%98%EA%B8%B0)
* [[레시피 3-5] 로케일별 텍스트 메시지 외부화하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-3_5-%EB%A1%9C%EC%BC%80%EC%9D%BC%EB%B3%84-%ED%85%8D%EC%8A%A4%ED%8A%B8-%EB%A9%94%EC%8B%9C%EC%A7%80-%EC%99%B8%EB%B6%80%ED%99%94%ED%95%98%EA%B8%B0)
* [[레시피 3-6] 이름으로 뷰 해석하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-3_6-%EC%9D%B4%EB%A6%84%EC%9C%BC%EB%A1%9C-%EB%B7%B0-%ED%95%B4%EC%84%9D%ED%95%98%EA%B8%B0)
* [[레시피 3-7] 뷰와 콘텐트 협상 활용하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B레시피-3-7%5D-뷰와-콘텐트-협상-활용하기)
* [[레시피 3-8] 뷰에 예외 매핑하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B레시피-3-8%5D-뷰에-예외-매핑하기)
* [[레시피 3-9] 컨트롤러에서 폼 처리하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B레시피-3-9%5D-컨트롤러에서-폼-처리하기)
* [[레시피 3-10] 마법사 폼 컨트롤러로 다중 페이지 폼 처리하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-3_10%5D-%EB%A7%88%EB%B2%95%EC%82%AC-%ED%8F%BC-%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC%EB%A1%9C-%EB%8B%A4%EC%A4%91-%ED%8E%98%EC%9D%B4%EC%A7%80-%ED%8F%BC-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0)
* [[레시피 3-11] 표준 애너테이션(JSR-303)으로 빈 검증하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-3_11%5D-%ED%91%9C%EC%A4%80-%EC%95%A0%EB%84%88%ED%85%8C%EC%9D%B4%EC%85%98(JSR-303)%EC%9C%BC%EB%A1%9C-%EB%B9%88-%EA%B2%80%EC%A6%9D%ED%95%98%EA%B8%B0)
* [[레시피 3-12] 엑셀 및 PDF 뷰 생성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-3_12%5D-%EC%97%91%EC%85%80-%EB%B0%8F-PDF-%EB%B7%B0-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0)

## CHAPTER 4 스프링 REST
* [[레시피 4-1] REST 서비스로 XML 발행하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/REST-%EC%84%9C%EB%B9%84%EC%8A%A4%EB%A1%9C-XML-%EB%B0%9C%ED%96%89%ED%95%98%EA%B8%B0)
* [[레시피 4-2] REST 서비스로 JSON 발행하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/REST-%EC%84%9C%EB%B9%84%EC%8A%A4%EB%A1%9C-JSON-%EB%B0%9C%ED%96%89%ED%95%98%EA%B8%B0)
* [[레시피 4-3] 스프링으로 REST 서비스 액세스하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-4-3%5D-%EC%8A%A4%ED%94%84%EB%A7%81%EC%9C%BC%EB%A1%9C-REST-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%A1%EC%84%B8%EC%8A%A4%ED%95%98%EA%B8%B0)
* [[레시피 4-4] RSS/아톰 피드 발행하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-4-4%5D-RSS:%EC%95%84%ED%86%B0-%ED%94%BC%EB%93%9C-%EB%B0%9C%ED%96%89%ED%95%98%EA%B8%B0)

## CHAPTER 5 스프링 MVC : 비동기 처리
* [[레시피 5-1] 트롤러에서 TaskExecutor로 요청을 비동기 처리하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-5-1%5D-%ED%8A%B8%EB%A1%A4%EB%9F%AC%EC%97%90%EC%84%9C-TaskExecutor%EB%A1%9C-%EC%9A%94%EC%B2%AD%EC%9D%84-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0)
* [[레시피 5-2] 응답 출력기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-5-2%5D-%EC%9D%91%EB%8B%B5-%EC%B6%9C%EB%A0%A5%EA%B8%B0)
* [[레시피 5-3] 비동기 인터셉터](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-5-3%5D-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%9D%B8%ED%84%B0%EC%85%89%ED%84%B0) 
* [[레시피 5-4] 웹소켓 ](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-5-4%5D-%EC%9B%B9%EC%86%8C%EC%BC%93)
* [[레시피 5-5] 스프링 웹플럭스로 리액티브 애플리케이션 개발하기 ](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-5-5%5D-%EC%8A%A4%ED%94%84%EB%A7%81-%EC%9B%B9%ED%94%8C%EB%9F%AD%EC%8A%A4%EB%A1%9C-%EB%A6%AC%EC%95%A1%ED%8B%B0%EB%B8%8C-%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98-%EA%B0%9C%EB%B0%9C%ED%95%98%EA%B8%B0)
* [[레시피 5-6] 리액티브 컨트롤러로 폼 처리하기 ](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-5-6%5D-%EB%A6%AC%EC%95%A1%ED%8B%B0%EB%B8%8C-%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC%EB%A1%9C-%ED%8F%BC-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0)
* [[레시피 5-7] 리액티브 REST 서비스로 JSON 발행/소비하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-5_7-%EB%A6%AC%EC%95%A1%ED%8B%B0%EB%B8%8C-REST-%EC%84%9C%EB%B9%84%EC%8A%A4%EB%A1%9C-JSON-%EB%B0%9C%ED%96%89,%EC%86%8C%EB%B9%84%ED%95%98%EA%B8%B0)
* [[레시피 5-8] 비동기 웹 클라이언트](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-5_8-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%9B%B9-%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8)
* [[레시피 5-9] 리액티브 핸들러 함수 작성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-5_9-%EB%A6%AC%EC%95%A1%ED%8B%B0%EB%B8%8C-%ED%95%B8%EB%93%A4%EB%9F%AC-%ED%95%A8%EC%88%98-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0)

## CHAPTER 6 스프링 소셜 
* [[레시피 6-1] 스프링 소셜 구성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EC%86%8C%EC%85%9C-%EA%B5%AC%EC%84%B1%ED%95%98%EA%B8%B0)
* [[레시피 6-2] 트위터 접속하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%ED%8A%B8%EC%9C%84%ED%84%B0-%EC%A0%91%EC%86%8D%ED%95%98%EA%B8%B0)
* [[레시피 6-3] 페이스북 접속하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%ED%8E%98%EC%9D%B4%EC%8A%A4%EB%B6%81-%EC%A0%91%EC%86%8D%ED%95%98%EA%B8%B0)
* [[레시피 6-4] 서비스 공급자 접속 상태 보여주기](6_4) 
* [[레시피 6-5] 트위터 API 활용하기](6_5)
* [[레시피 6-6] UsersConnectionRepository로 저장하기](6_6) 
* [[레시피 6-7] 스프링 소셜과 스프링 시큐리티 연계하기](6_7)

## CHAPTER 7 스프링 시큐리티
* [[레시피 7-1] URL 접근 보안하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-7_1-URL-%EC%A0%91%EA%B7%BC-%EB%B3%B4%EC%95%88%ED%95%98%EA%B8%B0)
* [[레시피 7-2] 웹 애플리케이션 로그인하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-7_2-%EC%9B%B9-%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%ED%95%98%EA%B8%B0)
* [[레시피 7-3] 유저 인증하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-7-3%5D-%EC%9C%A0%EC%A0%80-%EC%9D%B8%EC%A6%9D%ED%95%98%EA%B8%B0)
* [[레시피 7-4] 접근 통제 결정하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-7-4%5D-%EC%A0%91%EA%B7%BC-%ED%86%B5%EC%A0%9C-%EA%B2%B0%EC%A0%95%ED%95%98%EA%B8%B0)
* [[레시피 7-5] 메서드 호출 보안하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B레시피-7-5%5D-메서드-호출-보안하기)
* [[레시피 7-6]뷰에서 보안 처리하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B레시피-7-6%5D-뷰에서-보안-처리하기)
* [[레시피 7-7] 도메인 객체 보안 처리하기](7_7)
* [[레시피 7-8] 웹플럭스 애플리케이션에 보안 기능 추가하기](7_8)

## CHAPTER 8 스프링 모바일
* [[레시피 8-1] 스프링 모바일 없이 기기 감지하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%AA%A8%EB%B0%94%EC%9D%BC-%EC%97%86%EC%9D%B4-%EA%B8%B0%EA%B8%B0-%EA%B0%90%EC%A7%80%ED%95%98%EA%B8%B0)
* [[레시피 8-2] 스프링 모바일을 이용해 기기 감지하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%AA%A8%EB%B0%94%EC%9D%BC%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%B4-%EA%B8%B0%EA%B8%B0-%EA%B0%90%EC%A7%80%ED%95%98%EA%B8%B0)
* [[레시피 8-3] 사이트 기본 설정](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EC%82%AC%EC%9D%B4%ED%8A%B8-%EA%B8%B0%EB%B3%B8-%EC%84%A4%EC%A0%95)
* [[레시피 8-4] 기기 정보에 따라 뷰 렌더링하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-8-4%5D-%EA%B8%B0%EA%B8%B0-%EC%A0%95%EB%B3%B4%EC%97%90-%EB%94%B0%EB%9D%BC-%EB%B7%B0-%EB%A0%8C%EB%8D%94%EB%A7%81%ED%95%98%EA%B8%B0)
* [[레시피 8-5] 사이트 스위칭 구현하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-8-5%5D-%EC%82%AC%EC%9D%B4%ED%8A%B8-%EC%8A%A4%EC%9C%84%EC%B9%AD-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0%5D)

## CHAPTER 9 데이터 엑세스
* [[레시피 9-0]](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-9-0%5D)
* [[레시피 9 1] JDBC 템플릿으로 DB 수정하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-9-1%5D-JDBC-%ED%85%9C%ED%94%8C%EB%A6%BF%EC%9C%BC%EB%A1%9C-DB-%EC%88%98%EC%A0%95%ED%95%98%EA%B8%B0)
* [[레시피 9 2] JDBC 템플릿으로 DB 조회하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-9-2%5D-JDBC-%ED%85%9C%ED%94%8C%EB%A6%BF%EC%9C%BC%EB%A1%9C-DB-%EC%A1%B0%ED%9A%8C%ED%95%98%EA%B8%B0)
* [[레시피 9-3] JDBC 템플릿을 간단하게 생성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/JDBC-%ED%85%9C%ED%94%8C%EB%A6%BF%EC%9D%84-%EA%B0%84%EB%8B%A8%ED%95%98%EA%B2%8C-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0)
* [[레시피 9-4] JDBC 템플릿에서 기명 매개변수 사용하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/JDBC-%ED%85%9C%ED%94%8C%EB%A6%BF%EC%97%90%EC%84%9C-%EA%B8%B0%EB%AA%85-%EB%A7%A4%EA%B0%9C%EB%B3%80%EC%88%98-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)
* [[레시피 9-5] 스프링 JDBC 프레임워크 예외 처라히기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-JDBC-%ED%94%84%EB%A0%88%EC%9E%84%EC%9B%8C%ED%81%AC-%EC%98%88%EC%99%B8-%EC%B2%98%EB%9D%BC%ED%9E%88%EA%B8%B0)
* [[레시피 9-6] ORM 프레임 워크 활용하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/ORM-%ED%94%84%EB%A0%88%EC%9E%84-%EC%9B%8C%ED%81%AC-%ED%99%9C%EC%9A%A9%ED%95%98%EA%B8%B0)
* [[레시피 9-7] 스프링에서 ORM 리소스 팩토리 구성하기](9_7)
* [[레시피 9-8] 하이버네이트 컨텍스트 세션으로 객체 저장하](9_8)
* [[레시피 9-9] JPA 컨텍스트를 주입하여 객체 저장하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-9-9%5D-JPA-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8%EB%A5%BC-%EC%A3%BC%EC%9E%85%ED%95%98%EC%97%AC-%EA%B0%9D%EC%B2%B4-%EC%A0%80%EC%9E%A5%ED%95%98%EA%B8%B0)
* [[레시피 9-10] 스프링 데이터 JPA로 JPA 코드 단소화하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-9-10%5D-%EC%8A%A4%ED%94%84%EB%A7%81-%EB%8D%B0%EC%9D%B4%ED%84%B0-JPA%EB%A1%9C-JPA-%EC%BD%94%EB%93%9C-%EB%8B%A8%EC%86%8C%ED%99%94%ED%95%98%EA%B8%B0)


## CHAPTER 10 스프링 트랜잭션 관리
* [[레시피 10-1] 트랜잭션 관리의 중요성](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-10-1%5D-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EA%B4%80%EB%A6%AC%EC%9D%98-%EC%A4%91%EC%9A%94%EC%84%B1)
* [[레시피 10-2] 트랜잭션 관리자 구현체 선정하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-10-2%5D-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EA%B4%80%EB%A6%AC%EC%9E%90-%EA%B5%AC%ED%98%84%EC%B2%B4-%EC%84%A0%EC%A0%95%ED%95%98%EA%B8%B0)
* [[레시피 10-3] 트랜잭션 괸리자 API를 이용해서 프로그램 방식으로 트랜잭션 관리하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-10-3%5D-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EA%B4%B8%EB%A6%AC%EC%9E%90-API%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%B4%EC%84%9C-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EB%B0%A9%EC%8B%9D%EC%9C%BC%EB%A1%9C-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EA%B4%80%EB%A6%AC%ED%95%98%EA%B8%B0)
* [[레시피 10-4] 트랜잭션 템플릿을 이용해 프로그램 방식으로 트랜잭션 관리하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-10-4%5D-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%ED%85%9C%ED%94%8C%EB%A6%BF%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%B4-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8-%EB%B0%A9%EC%8B%9D%EC%9C%BC%EB%A1%9C-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EA%B4%80%EB%A6%AC%ED%95%98%EA%B8%B0)
* [[레시피 10-5] @Transcational을 붙여 선언적으로 트랜잭션 관리하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-10-5%5D-@Transcational%EC%9D%84-%EB%B6%99%EC%97%AC-%EC%84%A0%EC%96%B8%EC%A0%81%EC%9C%BC%EB%A1%9C-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EA%B4%80%EB%A6%AC%ED%95%98%EA%B8%B0)
* [[레시피 10-6] 트랜잭션 전달 속성 설정하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-10-6%5D-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EC%A0%84%EB%8B%AC-%EC%86%8D%EC%84%B1-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)
* [[레시피 10-7] 트랜잭션 격리 속성 설정하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-10-7%5D-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EA%B2%A9%EB%A6%AC-%EC%86%8D%EC%84%B1-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)
* [[레시피 10-8] 트랜잭션 롤백 속성 설정하기](10_8)
* [[레시피 10-9] 트랜잭션 타임아웃, 읽기 전용 속성 설정하기](10_9)
* [[레시피 10-10] 로드타임 의빙을 이용해 트랜잭션 관리하기](10_10)


## CHAPTER 11 스프링 배치
* [[레시피 11-1] 스프링 배치 기초 공사하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-11-1%5D-%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B0%B0%EC%B9%98-%EA%B8%B0%EC%B4%88-%EA%B3%B5%EC%82%AC%ED%95%98%EA%B8%B0)
* [[레시피 11-2] 데이터 읽기/쓰기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-11-2%5D-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%9D%BD%EA%B8%B0:%EC%93%B0%EA%B8%B0)
* [[레시피 11-3] 커스텀 ItemWriter/ItemReader작성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-11-3%5D-%EC%BB%A4%EC%8A%A4%ED%85%80-ItemWriter:ItemReader%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0)
* [[레시피 11-4] 출력하기 전에 입력 데이터 처라히기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EC%B6%9C%EB%A0%A5%ED%95%98%EA%B8%B0-%EC%A0%84%EC%97%90-%EC%9E%85%EB%A0%A5-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%B2%98%EB%9D%BC%ED%9E%88%EA%B8%B0)
* [[레시피 11-5] 트랜잭션 걸고 편하게 삽시다](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EA%B1%B8%EA%B3%A0-%ED%8E%B8%ED%95%98%EA%B2%8C-%EC%82%BD%EC%8B%9C%EB%8B%A4)
* [[레시피 11-6] 재시도](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EC%9E%AC%EC%8B%9C%EB%8F%84)
* [[레시피 11-7] 스텝 실행 제어하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/11_7)
* [[레시피 11-8] 잡 실행하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/11_8)
* [[레시피 11-9] 잡을 매개변수화하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/11_9)


## CHAPTER 12 스프링 NoSQL
* [[레시피 12-1] 몽고디비](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-12-1%5D-%EB%AA%BD%EA%B3%A0%EB%94%94%EB%B9%84)
* [[레시피 12-2] 레디스](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-12-2%5D-%EB%A0%88%EB%94%94%EC%8A%A4)
* [[레시피 12-3] Neo4j](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/Neo4j)
* [[레시피 12-4] 카우치베이스](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EC%B9%B4%EC%9A%B0%EC%B9%98%EB%B2%A0%EC%9D%B4%EC%8A%A4)

## CHAPTER 13 스프링 자바 엔터프라이즈 서비스와 원격 기술
* [[레시피 13-1] 스프링 빈을 JVMX MBean으로 등록하기](13_1)
* [[레시피 13-2] JMX 알림 주고 받기](13_2)
* [[레시피 13-3] 스프링에서 원격 JMX MBean 엑세스하기](13_3)
* [[레시피 13-4] 스프링에서 이메일 보내기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-13-4%5D-%EC%8A%A4%ED%94%84%EB%A7%81%EC%97%90%EC%84%9C-%EC%9D%B4%EB%A9%94%EC%9D%BC-%EB%B3%B4%EB%82%B4%EA%B8%B0)
* [[레시피 13-5] 스프링 쿼츠로 작업 스케줄링하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-13-5%5D-%EC%8A%A4%ED%94%84%EB%A7%81-%EC%BF%BC%EC%B8%A0%EB%A1%9C-%EC%9E%91%EC%97%85-%EC%8A%A4%EC%BC%80%EC%A4%84%EB%A7%81%ED%95%98%EA%B8%B0)
* [[레시피 13-6] 스프링에서 작업 스케줄링하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-13-6%5D-%EC%8A%A4%ED%94%84%EB%A7%81%EC%97%90%EC%84%9C-%EC%9E%91%EC%97%85-%EC%8A%A4%EC%BC%80%EC%A4%84%EB%A7%81%ED%95%98%EA%B8%B0)
* [[레시피 13-7] RMI로 서비스 표출/호출하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-13-7%5D-RMI%EB%A1%9C-%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%91%9C%EC%B6%9C-%ED%98%B8%EC%B6%9C%ED%95%98%EA%B8%B0)
* [[레시피 13-8] HTTP로 서비스 표출/호출하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-13-8%5D-HTTP%EB%A1%9C-%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%91%9C%EC%B6%9C-%ED%98%B8%EC%B6%9C%ED%95%98%EA%B8%B0)
* [[레시피 13-9] JAX-WS로 SOAP 웹서비스 표출/호출하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-13-9%5D-JAX-WS%EB%A1%9C-SOAP-%EC%9B%B9%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%91%9C%EC%B6%9C-%ED%98%B8%EC%B6%9C%ED%95%98%EA%B8%B0)
* [[레시피 13_10] 규약우선 SOAP 웹서비스](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-13_10%5D-%EA%B7%9C%EC%95%BD%EC%9A%B0%EC%84%A0-SOAP-%EC%9B%B9%EC%84%9C%EB%B9%84%EC%8A%A4)
* [[레시피 13-11] 스프링 웹 서비스로 SOAP 웹 서비스 표출/호출하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-13_11%5D-%EC%8A%A4%ED%94%84%EB%A7%81-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4%EB%A1%9C-SOAP-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%91%9C%EC%B6%9C-%ED%98%B8%EC%B6%9C%ED%95%98%EA%B8%B0)
* [[레시피 13-12] 스프링 웹 서비스와 XML 마샬링을 이용해 SOAP 웹서비스 개발하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-13_12%5D-%EC%8A%A4%ED%94%84%EB%A7%81-%EC%9B%B9-%EC%84%9C%EB%B9%84%EC%8A%A4%EC%99%80-XML-%EB%A7%88%EC%83%AC%EB%A7%81%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%B4-SOAP-%EC%9B%B9%EC%84%9C%EB%B9%84%EC%8A%A4-%EA%B0%9C%EB%B0%9C%ED%95%98%EA%B8%B0)

## CHAPTER 14 스프링 메시징
* [[레시피 14-1] 스프링에서 JMS 메시지 주고 받기](14_1)
* [[레시피 14-2] JMS 메시지 변환하기](14_2)
* [[레시피 14-3] JMS 트랜잰션 관리하기](14_3)
* [[레시피 14-4] 스프링에서 메시지 주도 POJO 생성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-14_4%5D-%EC%8A%A4%ED%94%84%EB%A7%81%EC%97%90%EC%84%9C-%EB%A9%94%EC%8B%9C%EC%A7%80-%EC%A3%BC%EB%8F%84-POJO-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0)
* [[레시피 14-5] JMS 컨넥션 캐싱/폴링하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-14_5%5D-JMS-%EC%BB%A8%EB%84%A5%EC%85%98-%EC%BA%90%EC%8B%B1-%ED%8F%B4%EB%A7%81%ED%95%98%EA%B8%B0)
* [[레시피 14-6] 스프링에서 AMQP 메시지 주고 받기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-14-6%5D-%EC%8A%A4%ED%94%84%EB%A7%81%EC%97%90%EC%84%9C-AMQP-%EB%A9%94%EC%8B%9C%EC%A7%80-%EC%A3%BC%EA%B3%A0-%EB%B0%9B%EA%B8%B0)
* [[레시피 14-7] 스프링에서 카프카로 메시지 주고 받기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EC%8A%A4%ED%94%84%EB%A7%81%EC%97%90%EC%84%9C-%EC%B9%B4%ED%94%84%EC%B9%B4%EB%A1%9C-%EB%A9%94%EC%8B%9C%EC%A7%80-%EC%A3%BC%EA%B3%A0-%EB%B0%9B%EA%B8%B0)


## CHAPTER 15 스프링 인티그레이션
* [[레시피 15-1] 서로다른 두 시스템 연계하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-15_1%5D-%EC%84%9C%EB%A1%9C%EB%8B%A4%EB%A5%B8-%EB%91%90-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%97%B0%EA%B3%84%ED%95%98%EA%B8%B0)
* [[레시피 15-2] JMS를 이용해서 두 시스템 연계하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-15_2%5D-JMS%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%B4%EC%84%9C-%EB%91%90-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%97%B0%EA%B3%84%ED%95%98%EA%B8%B0)
* [[레시피 15-3] 스프링 인티그레이션 메시지에 컨텍스트 정보 얻기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-15_3%5D-%EC%8A%A4%ED%94%84%EB%A7%81-%EC%9D%B8%ED%8B%B0%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EB%A9%94%EC%8B%9C%EC%A7%80%EC%97%90-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8-%EC%A0%95%EB%B3%B4-%EC%96%BB%EA%B8%B0)
* [[레시피 15-4] 파일시스템 사용해서 시스템 연계하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-15_4%5D-%ED%8C%8C%EC%9D%BC%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%82%AC%EC%9A%A9%ED%95%B4%EC%84%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%97%B0%EA%B3%84%ED%95%98%EA%B8%B0)
* [[레시피 15-5] 메시지 형변환하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-15_5%5D-%EB%A9%94%EC%8B%9C%EC%A7%80-%ED%98%95%EB%B3%80%ED%99%98%ED%95%98%EA%B8%B0)
* [[레시피 15-6] 스프링 인티그레이션을 이용해서 예외 처리하기](15_6)
* [[레시피 15-7] 스필리터와 애그리게이터로 연계 분기 처리하기](15_7)
* [[레시피 15-8] 라우터를 이용해 조건부 라우팅하기](15_8)
* [[레시피 15-9] 스프링 배치를 응용해 이벤트 스테이징하기](15_9)
* [[레시피 15-10] 게이트웨이 활용하기](15_10)

## CHAPTER 16 스프링 테스트
* [[레시피 16-1] Junit과 TestNG로 단위 테스트 작성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-16-1%5D-Junit%EA%B3%BC-TestNG%EB%A1%9C-%EB%8B%A8%EC%9B%A8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0) 
* [[레시피 16-2] 단위/통합 테스트 작성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-16-2%5D-%EB%8B%A8%EC%9C%84-%ED%86%B5%ED%95%A9-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0)
* [[레시피 16-3] 스프링 MVC 컨트롤러에 대한 단위 테스트 작성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-16-3%5D-%EC%8A%A4%ED%94%84%EB%A7%81-MVC-%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC%EC%97%90-%EB%8C%80%ED%95%9C-%EB%8B%A8%EC%9C%84-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0)
* [[레시피 16-4] 통합 테스트 시 애플리케이션 컨텍스트 관리하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-16-4%5D-%ED%86%B5%ED%95%A9-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%9C-%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8-%EA%B4%80%EB%A6%AC%ED%95%98%EA%B8%B0)
* [[레시피 16-5] 통합 테스트에 테스트 픽스처 관리하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-16-5%5D-%ED%86%B5%ED%95%A9-%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%97%90-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%94%BD%EC%8A%A4%EC%B2%98-%EA%B4%80%EB%A6%AC%ED%95%98%EA%B8%B0)
* [[레시피 16-6] 통합 테스트 트랜잭션 관리하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-16-6%5D-%ED%86%B5%ED%95%A9-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EA%B4%80%EB%A6%AC%ED%95%98%EA%B8%B0)
* [[레시피 16-7] 통합 테스트에서 DB 엑세스하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-16-7%5D-%ED%86%B5%ED%95%A9-%ED%85%8C%EC%8A%A4%ED%8A%B8%EC%97%90%EC%84%9C-DB-%EC%97%91%EC%84%B8%EC%8A%A4%ED%95%98%EA%B8%B0)
* [[레시피 16-8] 스프링 공통 테스트 애너테이션 활용하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-16-8%5D-%EC%8A%A4%ED%94%84%EB%A7%81-%EA%B3%B5%ED%86%B5-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%95%A0%EB%84%88%ED%85%8C%EC%9D%B4%EC%85%98-%ED%99%9C%EC%9A%A9%ED%95%98%EA%B8%B0)
* [[레시피 16-9] 스프링 MVC 컨트롤러에 대한 통합 테스트 작성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-16-9%5D-%EC%8A%A4%ED%94%84%EB%A7%81-MVC-%EC%BB%A8%ED%8A%B8%EB%A1%A4%EB%9F%AC%EC%97%90-%EB%8C%80%ED%95%9C-%ED%86%B5%ED%95%A9-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0)
* [[레시피 16-10] REST 클라이언트에 대한 통합 테스트 작성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-16-10%5D-REST-%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8%EC%97%90-%EB%8C%80%ED%95%9C-%ED%86%B5%ED%95%A9-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0)

## Appendix A. 클라우드에 배포하기
## Appendix B. 캐싱
* [[레시피 B-1] Ehcache로 캐싱 구현하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/Ehcache%EB%A1%9C-%EC%BA%90%EC%8B%B1-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)
* [[레시피 B-2] 스프링 캐시 추상화를 이용해 캐시 적용하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EC%8A%A4%ED%94%84%EB%A7%81-%EC%BA%90%EC%8B%9C-%EC%B6%94%EC%83%81%ED%99%94%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%B4-%EC%BA%90%EC%8B%9C-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0)
* [[레시피 B-3] AOP를 이용해 선언적으로 캐싱 구현하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/AOP%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%B4-%EC%84%A0%EC%96%B8%EC%A0%81%EC%9C%BC%EB%A1%9C-%EC%BA%90%EC%8B%B1-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0)
* [레시피 B_4 커스텀 키 생성기 구성하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-B_4-%EC%BB%A4%EC%8A%A4%ED%85%80-%ED%82%A4-%EC%83%9D%EC%84%B1%EA%B8%B0-%EA%B5%AC%EC%84%B1%ED%95%98%EA%B8%B0)
* [[레시피 B-5] 캐시 객체 추가/삭제하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%EB%A0%88%EC%8B%9C%ED%94%BC-B_5-%EC%BA%90%EC%8B%9C-%EA%B0%9D%EC%B2%B4-%EC%B6%94%EA%B0%80-%EC%82%AD%EC%A0%9C%ED%95%98%EA%B8%B0)
* [[레시피 B-6] 트랜잭션이 걸린 리소스의 캐시 동기화하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-B-6%5D-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98%EC%9D%B4-%EA%B1%B8%EB%A6%B0-%EB%A6%AC%EC%86%8C%EC%8A%A4%EC%9D%98-%EC%BA%90%EC%8B%9C-%EB%8F%99%EA%B8%B0%ED%99%94%ED%95%98%EA%B8%B0)
* [[레시피 B-7] 레디스를 캐시 공급자로 활용하기](https://github.com/JAVACAFE-STUDY/spring-5-recipes/wiki/%5B%EB%A0%88%EC%8B%9C%ED%94%BC-B-7%5D-%EB%A0%88%EB%94%94%EC%8A%A4%EB%A5%BC-%EC%BA%90%EC%8B%9C-%EA%B3%B5%EA%B8%89%EC%9E%90%EB%A1%9C-%ED%99%9C%EC%9A%A9%ED%95%98%EA%B8%B0)