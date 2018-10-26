## 과제 
도메인 모델이 어느 정도 복잡해지고 각 엔티티를 일일이 손으로 코딩하는 따분한 일들이 발생하기 때문에 대안 필요

## 해결책
ORM 레이어를 다룰 줄 아는 스프링을 이용하면 기존 일반 JDBC 방식의 DB 액세스를 대체 가능

## 풀이
교육 센터의 강좌 관리 시스템 개발
```java
package com.apress.springrecipes.course;
...
public class Course {

  private Long id;
  private String title;
  private Date beginDate;
  private Date endDate;
  private int fee;
  
  // Constructors, Getters and Setters
  ...
}
```
* 엔티티(또는 퍼시스턴스) 클래스는 식별자 프로퍼티를 정의하여, SQL문의 INSERT와 UPDATE문을 구별하여 실행 가능

```java
package com.apress.springrecipes.course;
...

//액세스 로직을 캡슐화한 DAO 인터페이스
public interface CourseDao {

  Course store(Course course);
  void delete(Long courseId);
  Course findById(Long courseId);
  List<Course> findAll();
}
```
ORM 프레임워크에서 객체를 DB에 저장하려면 반드시 해당 엔티티 클래스의 매핑 메타데이터를 지원 가능한 형식으로 지정
* XML로 매핑한 객체를 하이버네이트 API를 이용해 저장
* JPA 애너테이션을 붙인 객체를 하이버네이트 API를 이용해 저장
* JPA 애너테이션을 붙인 객체를 JAP를 이용해 저장

Concept | JDBC | 하이버네이트 | JPA
------------ | ------------- | ------------- | -------------
Resource | Connection | Session | EntityManager
Resource factory | DataSource | SessionFactory | EntityManagerFactory
Exception | SQLException | HibernateException | PersistenceException


#### XML로 매핑한 객체를 하이버네이트 API를 이용해 저장
```xml
<!DOCTYPE hibernate-mapping
PUBLIC "-//Hibernate/Hibernate Mapping DTD 3.0//EN"
"http://hibernate.sourceforge.net/hibernate-mapping-3.0.dtd">
<hibernate-mapping package="com.apress.springrecipes.course">
  <class name="Course" table="COURSE">
    <id name="id" type="long" column="ID">
      <generator class="identity" />
    </id>
    <property name="title" type="string">
      <column name="TITLE" length="100" not-null="true" />
    </property>
    <property name="beginDate" type="date" column="BEGIN_DATE" />
    <property name="endDate" type="date" column="END_DATE" />
    <property name="fee" type="int" column="FEE" />
  </class>
</hibernate-mapping>
```

* 엔티티 클래스에 해당하는 테이블명 및 각 프로퍼티별 컬럼명을 매핑 파일에 기술

```java
package com.apress.springrecipes.course.hibernate;
import com.apress.springrecipes.course.Course;
import com.apress.springrecipes.course.CourseDao;
import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.Transaction;
import org.hibernate.cfg.AvailableSettings;
import org.hibernate.cfg.Configuration;
import org.hibernate.dialect.PostgreSQL95Dialect;
import java.util.List;

// 하이버네이트 API를 써서 DAO 인터페이스 구현
public class HibernateCourseDao implements CourseDao {

  private final SessionFactory sessionFactory;

  public HibernateCourseDao() {
    Configuration configuration = new Configuration()
      .setProperty(AvailableSettings.URL, "jdbc:postgresql://localhost:5432/course")
      .setProperty(AvailableSettings.USER, "postgres")
      .setProperty(AvailableSettings.PASS, "password")
      .setProperty(AvailableSettings.DIALECT, PostgreSQL95Dialect.class.getName())
      .setProperty(AvailableSettings.SHOW_SQL, String.valueOf(true))
      .setProperty(AvailableSettings.HBM2DDL_AUTO, "update")
      .addClass(Course.class);
    sessionFactory = configuration.buildSessionFactory();
  }
  
  @Override
  public Course store(Course course) {
    Session session = sessionFactory.openSession();
    Transaction tx = session.getTransaction();
    try {
      tx.begin();
      session.saveOrUpdate(course);
      tx.commit();
      return course;
    } catch (RuntimeException e) {
      t x.rollback();
      throw e;
    } finally {
      session.close();
    }
  }
  
  @Override
  public void delete(Long courseId) {
    Session session = sessionFactory.openSession();
    Transaction tx = session.getTransaction();
    try {
      tx.begin();
      Course course = session.get(Course.class, courseId);
      session.delete(course);
      tx.commit();
    } catch (RuntimeException e) {
      tx.rollback();
    throw e;
    } finally {
      session.close();
    }
  }
  
  @Override
  public Course findById(Long courseId) {
    Session session = sessionFactory.openSession();
    try {
      return session.get(Course.class, courseId);
    } finally {
      session.close();
    }
  }
  
  @Override
  public List<Course> findAll() {
    Session session = sessionFactory.openSession();
    try {
      return session.createQuery("SELECT c FROM Course c", Course.class).list();
    } finally {
      session.close();
    }
  }
}
```

* org.hibernate.cfg.Configuration 객체를 만들고 DB 설정값 세팅
* addClass() 메서드를 사용해 클래스(Course.class)를 넘겨주면 하이버네이트는 명명 관례에 맞는 XML파일(Course.hbm.xml)을 찾아 읽음
* hivernate.hbm2ddl.auto 프로퍼티를 update로 설정하면 하이버네이트가 필요시 DB 스키마와 테이블을 생성하거나 수정

#### JPA 애너테이션을 붙인 객체를 하이버네이트 API를 이용해 저장
JSR-220 명세로 표준화된 JAP 애터네이션은 하이버네이트를 비롯한 JPA 호환 ORM 프레임워크에서 모두 지원

```java
package com.apress.springrecipes.course;
...
import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;

@Entity
@Table(name = "COURSE")
public class Course {

  @Id
  @GeneratedValue(strategy = GenerationType.IDENTITY)
  @Column(name = "ID")
  private Long id;
  
  @Column(name = "TITLE", length = 100, nullable = false)
  private String title;
  
  @Column(name = "BEGIN_DATE")
  private Date beginDate;
  
  @Column(name = "END_DATE")
  private Date endDate;
  
  @Column(name = "FEE")
  private int fee;
  
  // Constructors, Getters and Setters
  ...
}
```
* 엔티티 클래스에 @Entity를 붙이고 이 클래스에 대응되는 테이블명 지정
* 각 프포퍼티에는 @Clomun을 붙여 컬럼명과 컬럼설명 명시
* 각 엔티티 클래스는 반드시 식별자에 @Id 명시하고, @GeneratedValue를 이용해 식별자 생성 전략 선택 가능

```java
public HibernateCourseDao() {

  Configuration configuration = new Configuration()
    .setProperty(AvailableSettings.URL, "jdbc:postgresql://localhost:5432/course")
    .setProperty(AvailableSettings.USER, "postgres")
    .setProperty(AvailableSettings.PASS, "password")
    .setProperty(AvailableSettings.DIALECT, PostgreSQL95Dialect.class.getName())
    .setProperty(AvailableSettings.SHOW_SQL, String.valueOf(true))
    .setProperty(AvailableSettings.HBM2DDL_AUTO, "update")
    .addAnnotatedClass(Course.class);
  sessionFactory = configuration.buildSessionFactory();
}
```

* 메타데이터를 애터네이션으로 지정하기 때문에 adClass()를 addAnnoatatedClass()로 대체

#### 하이버네이트를 JPA 엔진 삼아 객체 저장
* JPA에는 **퍼시스턴스 애너테이션** 외에도 **객체 퍼시스턴스 전용 프로그래밍 인터페이스**가 정의되어 있음. 하지만, JPA는 퍼시스턴스 구현체가 아니기 때문에 퍼시스턴스 서비스를 제공하기위해서는 JPA 호환 엔진을 골라서 사용
* 하이버네이트는 EntityManager 모듈을 사용해 JPA 호환 엔진으로 변신하여 객체를 저장 가능
* JPA 구성 파일 persistence.xml를 아래와 같이 작성 후 META-INF 디렉터리에 위치

```xml
<persistence xmlns="http://xmlns.jcp.org/xml/ns/persistence"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence
http://xmlns.jcp.org/xml/ns/persistence/persistence_2_1.xsd"
version="2.1">
  <persistence-unit name="course" transaction-type="RESOURCE_LOCAL">
    <class>com.apress.springrecipes.course.Course</class>

    <properties>
      <property name="javax.persistence.jdbc.url"
      value="jdbc:postgresql://localhost:5432/course" />
      <property name="javax.persistence.jdbc.user" value="postgres" />
      <property name="javax.persistence.jdbc.password" value="password" />

      <property name="hibernate.dialect" value="org.hibernate.dialect.PostgreSQL95Dialect" />
      <property name="hibernate.show_sql" value="true" />
      <property name="hibernate.hbm2ddl.auto" value="update" />
    </properties>
  </persistence-unit>
</persistence>
```
* 하이버네이트를 하부 JPA 엔진으로 구성
* javax.persistence 프로퍼티를 사용해 DB 정보 입력, hibernate 프로퍼티 설정
* <class> 엘리먼트에 매핑할 대상 클래스 입력

```java
public class JpaCourseDao implements CourseDao {
  private EntityManagerFactory entityManagerFactory;

  public JpaCourseDao() {
    entityManagerFactory = Persistence.createEntityManagerFactory("course");
  }

  ...이하 기존과 동일
}
```

```java
public class Main {

  public static void main(String[] args) {
    CourseDao courseDao = new JpaCourseDao();
    
    ...이하 기존과 동일
  }
}
```