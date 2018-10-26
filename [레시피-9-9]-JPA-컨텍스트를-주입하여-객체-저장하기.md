* 과제 
* 자바 EE 환경에서는 자바 EE 컨테이너 엔티티 관리자를 대신 관리하며 엔티티 관리자를 직접 EJB 컴포넌트에 주입함. EJB컴포넌트는 이렇게 주입받은 
엔티티 관리자를 이용해 그냥 할일을 하면 됨
엔티티 관리자를 생성하고 트랜잭션을 관리하는 등의 잡다한 일은 신경쓰지 않음.

* 해결책
@PersistenceContext는 원래 엔티티 관리자를 EJB 컴포넌트에 주입하는 용도로 쓰는 애너테이션임
스프링은 빈 후처리기를 사용해 이 애너테이션을 붙인 프로퍼티에 엔티티 관리자를 주입하고 하나의 트랜잭션 내에서 모든 퍼시스턴스 작업을 같은 엔티티 관리자가 처리하도록 보장함

* 풀이
```java
컨텍스트 주입 방식으로 하려면 일단 DAO에 엔티티 관리자 필드를 선언
@PersistenceContext를 붙임
스프링은 객체 퍼시스턴스에 사용할 엔티티 관리자를 여기에 주입함

public class JpaCourseDao implements CourseDao {
   @persistenceContext 
   private EntityManager entityManager;

   @Transactional
   public Course store(Course course) {
       return entityManager.merge(course);
   }

   @Transactional
   public void delete(Long courseId) {
       Course couse = entityManager.find(Course.class, courseId);
       entityManager.remove(course);
   }

   @Transactional(readOnly = true)
   public Course findById(Long courseId) {
       return entityManager.find(Course.class, courseId);
   }

   @Transactional(readOnly = true)
   public List<Course> findAll() {
       TypedQuery<Course> query = entityManager.createQuery("select c from Course c", Course.class);
       return query.getResultList();
   }
} 
// 메서드/클래스 레벨에 @Transactional을 붙여 DAO 메서드마다 트랜젝션을 걸어줌
// 이렇게 해야 어느 메서드라도 동일한 엔티티 관리자가 동일한 트랜잭션 내에서 퍼시스턴스 작ㅇ업을 수행할 수 있음
```

```java
빈 구성 파일에는 JpaTransactionManager 인스턴스를 선언하고 @EnableTransaction Management로 선언적 트랜잭션 관리를 가동함
자바로 구성하면 PersistenceAnnotationBeanPostProcessor 인스턴스가 자동으로 등록되어 @PersistenceContext 프로퍼티에 엔티티 관리자가 주입됨

@Configuration
@EnableTransactionManagement
public class CourseConfiguration {

   @Bean
   public CourseDao courseDao() {
       return new JpaCourseDao();
   }

   @Bean
   public LocalContainerEntityManagerFactoryBean entityManagerFactory() {
      LocalContainerEntityManagerFactoryBean emf = new LocalContainerEntityManagerFactoryBean();
      emf.setDataSource(dataSource());
      emf.setJpaVendorAdapter(jpaVendorAdapter());
      return emf;
   }

   private JpaVendorAdapter jpaVendorAdapter() {
      HibernateJpaVendorAdapter jpaVendorAdapter = new HibernateJpaVendorAdapter();
      jpaVendorAdapter.setShowSql(true);
      jpaVendorAdapter.setGenerateDdl(true);
      jpaVendorAdapter.setDatabasePlatform(DerbyTenSevenDialect.class.getName());
      return jpaVendorAdapter;
   }

   @Bean
   public JpaTransactionManager transactionManager(EntityManagerFactory entityManagerFactory) {
       return new JpaTransactionManager(entityManagerFactory);
   }

   @Bean 
   public DataSource dataSource() { ... }
}

// PersistenceAnnotationBeanPostProcessor는 @PersistenceUnit 프로퍼티에 엔티티 관리자 팩토리를 주입하는 기능이 있어서 엔티티 관리자를 여러분이 직접 만들고 트랜잭션 관리를 할 수도 있음
세터 메서드를 사용해 엔티티 관리자 팩토리에 주입하는 것과 별 다를바 없음
```

```java
public class JpaCourseDao implements CourseDao {
   @PersistenceContext
   private EntityManager entityManager;

   @PersistenceUnit
   private EntityManagerFactory entityManagerFactory;
   ...
}
JPA 엔티티 관리자로 네이티브 메서드를 호출하면 예외가 날 경우 네이티브 예외인 PersistenceException이나 IllegalArgumentException, IllegalStateException 같은 자바 예외를 던지는 문제점이 있음. 일관된 예외 처리를 위해 JPA 예외를 스프링 DataAccessException으로 변환하려면 예외 처리할 DAO클래스에 @Repository를 붙임
```