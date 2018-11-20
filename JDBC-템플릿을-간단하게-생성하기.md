## 과제 
필요할 떄마다 JdbcTemplate 인스턴스를 새로 만들면 생성문을 반복하며 객체를 생성해야 하므로 비용면에서 비효율적

## 해결책
* JdbcTemplate는 **thread-safe**이기 떄문에, IoC 컨테이너에 인스턴스를 하나만 선언하고 모든 DAO 인스턴스에 주입
* 스프링 JDBC 프레임워크에는 **org.springframework.jdbc.core.support.JdbcSupport**라는 간편 클래스가 있어서 DAO 구현부를 단순화 가능

## 풀이
* JdbcTemplate을 매번 새로 만들지 말고 Bean 형태의 단일 인스턴스로 만들어 필요한 DAO에 주입
* 스프링 JdbcDaoSupport 클래스를 상속하여 JdbcTemplate Getter로 가져올 수 있음

#### JDBC 템플릿 주입하기
JdbcTemplate 인스턴스를 클래스 레벨에 주입하면 클래스에 속한 모든 DAO 메서드가 가져다 쓸 수 있음

```java
package com.apress.springrecipes.vehicle;
...
import org.springframework.jdbc.core.JdbcTemplate;

public class JdbcVehicleDao implements VehicleDao {

    private final JdbcTemplate jdbcTemplate;

    public JdbcVehicleDao (JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public void insert(final Vehicle vehicle) {
        jdbcTemplate.update(INSERT_SQL, vehicle.getVehicleNo(), vehicle.getColor(),
        vehicle.getWheel(), vehicle.getSeat());
    }
    ...
}
```
```java
@Configuration
public class VehicleConfiguration {

    @Bean
    public VehicleDao vehicleDao(JdbcTemplate jdbcTemplate) {
        return new JdbcVehicleDao(jdbcTemplate);
    }

    @Bean
    public JdbcTemplate jdbcTemplate(DataSource dataSource) {
        return new JdbcTemplate(dataSource);
    }
}
```

#### JdbcDaoSupport 클래스 상속하기
JdbcDaoSupport 클래스를 상속한 DAO는 이 클래스에 구현된 setDataSource(), setJdbcTemplate() 메소드 사용 가능

```java
package org.springframework.jdbc.core.support;
...

public abstract class JdbcDaoSupport extends DaoSupport {

    private JdbcTemplate jdbcTemplate;

    public final void setDataSource(DataSource dataSource) {
        if( this.jdbcTemplate == null || dataSource != this.jdbcTemplate.getDataSource() ){
            this.jdbcTemplate = createJdbcTemplate(dataSource);
            initTemplateConfig();
        }
    }
    ...
    public final void setJdbcTemplate(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
        initTemplateConfig();
    }

    public final JdbcTemplate getJdbcTemplate() {
        return this.jdbcTemplate;
    }
    ...
}
```
```java
package com.apress.springrecipes.vehicle;
...
import org.springframework.jdbc.core.support.JdbcDaoSupport;

public class JdbcVehicleDao extends JdbcDaoSupport implements VehicleDao {

    public void insert(final Vehicle vehicle) {
        getJdbcTemplate().update(INSERT_SQL, vehicle.getVehicleNo(),
        vehicle.getColor(), vehicle.getWheel(), vehicle.getSeat());
    }
    ...
}
```

DAO가 자체적으로 JdbcTemplate을 생성하도록 DataSource를 DAO 인스턴스에 주입할 수도 있음
```java
@Configuration
public class VehicleConfiguration {
    ...
    @Bean
    public VehicleDao vehicleDao(DataSource dataSource) {
        JdbcVehicleDao vehicleDao = new JdbcVehicleDao();
        vehicleDao.setDataSource(dataSource);
        return vehicleDao;
    }
}
```