# 과제 
JPA를 이용하더라도 데이터 액세스 코드를 작성하는 건 지루한 반복적인 일임. DAO가 한두개가 아니라면 엔티티마다 일일이 findById(), findAll() 메서드를 써서 선언해야 하고 EntityManager나 EntityManagerFactory를 수시로 가져와 쿼리를 생성해야함.

# 해결책
스프링 데이터 JPA는 다른 스프링 모듈처럼 개발자가 어떤 목적을 달성하고자 판박이 코드를 늘어놓는 대신, 정말 중요한 비즈니스 로직에만 집중할 수 있게 하며 가장 빈번하게 사용되는 데이터 액세스 메서드(예: findAll, delete, save)는 기본 구현체를 제공함

# 풀이
스프링 데이터 JPA 인터페이스 중 하나를 상속해 구현하면 이를 자동으로 감지해 그 리포지터리에 대한 기본 구현체를 런타임에 생성함. 대부분 CrudRepository<T, ID>인터페이스를 상속하면 충분함.
```java
public interface CourseRepository extends CrudRepository<Course, Long> {
}
// 이렇게만 선언해도 Course 엔티티에 대한 CRUD 작업은 모두 준비됨. 스프링 데이터 인터페이스를 상속할 경우 엔티티 타입(Course) 및 프라이머리 키 타입(Long)을 꼭 명시함.
// 이 정보가 있어야 런타임시 리포지터리를 생성할 수 있음
(JpaRepository를 상속하면 JPA전용 메서드(예: flush, saveAndFlush)와 페이징/정렬 기능이 부가된 쿼리 메서드를 쓸 수 있음

// 스프링 데이터로 활성화한 리포지터리가 감지되도록 스프링 데이터 JPA에 내장된@EnableJpaRepositories를 붙임

@Configuration
@EnableTransactionManagement
@EnableJpaRepositories("com.apress.springrecipes.course")
public class CourseConfiguration { ... }

// 이렇게 스프링 데이터 JPA를 시동하면 사용 가능한 리포지터리가 함께 구성됨. 
// 모든 리포지터리 메서드에는 @Transactional이 기본으로 달려있어서 다른 애너테이션을 추가할 필요는 없음

스프링 IoC 컨테이너가 CourseRepository 인스턴스를 제대로 가져와 작동하는지 Main 클래스를 실행함
package com.apress.springrecipes.course.datajpa;
...
public class Main {

   public static void main(String[] args) {
      ApplicationContext context = new 
      AnnotationConfigApplicationContext(CourseConfiguration.class);
      
      CourseRepository repository = context.getBean(CourseRepository.class);
      ...
   }
}
// 예외 통역과 트랜잭션 관리 같은 부가 기능 및 EntityManagerFactory를 쉽게 구성할 수 있는 혜택은 스프링 데이터 JPA로 생성한 리포지터리에서도 그대로 누릴 수 있음.
```


