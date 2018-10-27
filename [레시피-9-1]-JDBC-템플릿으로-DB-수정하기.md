## 과제 
* JDBC를 직접 사용하면 지루하고 API 호출이 반복되면 그때마자 큰 의미가 없는 과정이 되풀이됩니다 

1. 데이터 소스에서 DB 접속을 얻는다 
2. PreparedStatement 객체를 생성한다
3. 배개변수를 PreparedStatement 객체에 바인딩한다 
4. PreparedStatement를 실행한다 
5. SqlException을 처리한다
6. 구문 및 접속 객체를 삭제한다

## 풀이

jdbcTemplate의 다양한 옵션을 이용해 DB를 수정하는 여러 방법을 살펴보겠습니다.
jdbcTemplate의 PreparedStatementCerator, PreparedStatementSetter 그리고 자체수정 메서드를 설명한다

## 생성기로 DB 수정하기 

```java
package com.apress.springrecipes.vehicle;
import java.sql.Connection;
import java.sql.PreparedStatement; import java.sql.SQLException;
import org.springframework.jdbc.core.PreparedStatementCreator; public class JdbcVehicleDao implements VehicleDao {
private class InsertVehicleStatementCreator implements PreparedStatementCreator {
private final Vehicle vehicle;
InsertVehicleStatementCreator(Vehicle vehicle) { this.vehicle = vehicle;
}
public PreparedStatement createPreparedStatement(Connection con) throws SQLException { PreparedStatement ps = con.prepareStatement(INSERT_SQL);
prepareStatement(ps, this.vehicle);
return ps;
} }
}

```java
package com.apress.springrecipes.vehicle;
...
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.PreparedStatementSetter;
public class JdbcVehicleDao implements VehicleDao { ...
public void insert(final Vehicle vehicle) {
JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
jdbcTemplate.update(INSERT_SQL, new PreparedStatementSetter() {
public void setValues(PreparedStatement ps) throws SQLException { prepareStatement(ps, vehicle);
} });
} }

```

java8 람다식

```java
@Override
public void insert(Vehicle vehicle) {
JdbcTemplate jdbcTemplate = new JdbcTemplate(this.dataSource);
    jdbcTemplate.update(INSERT_SQL, ps -> prepareStatement(ps, vehicle));
}
``` 
## 세터로 DB 수정하기 

```java
package com.apress.springrecipes.vehicle;
...
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.PreparedStatementSetter;
public class JdbcVehicleDao implements VehicleDao { ...
public void insert(final Vehicle vehicle) {
JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
jdbcTemplate.update(INSERT_SQL, new PreparedStatementSetter() {
public void setValues(PreparedStatement ps) throws SQLException { prepareStatement(ps, vehicle);
} });
} }

```

## SQL문과 매개변수값으로 DB 수정하기

```java
package com.apress.springrecipes.vehicle;
...
import org.springframework.jdbc.core.JdbcTemplate;
public class JdbcVehicleDao implements VehicleDao { ...
public void insert(final Vehicle vehicle) {
JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
        jdbcTemplate.update(INSERT_SQL, vehicle.getColor(),vehicle.getWheel(),
        vehicle.getSeat(),vehicle.getVehicleNo() );
    }
}
```
## DB 배치 수정하기 

```java

package com.apress.springrecipes.vehicle;
...
import org.springframework.jdbc.core.BatchPreparedStatementSetter; import org.springframework.jdbc.core.JdbcTemplate;
public class JdbcVehicleDao implements VehicleDao { ...
@Override
public void insert(Collection<Vehicle> vehicles) {
JdbcTemplate jdbcTemplate = new JdbcTemplate(this.dataSource); jdbcTemplate.batchUpdate(INSERT_SQL, vehicles, vehicles.size(), new Parameterized PreparedStatementSetter<Vehicle>() {
@Override
public void setValues(PreparedStatement ps, Vehicle argument) throws SQLException {
                prepareStatement(ps, argument);
            }
}); }
}
``` 

