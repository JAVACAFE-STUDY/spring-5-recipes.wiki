## 과제 
>JDBC로 쿼리할 때 매개변수가 들어갈 자리를 SQl문에 ?로 표시하고 그 위치에 맞게 값을 지정

이런식으로 바인딩하면 매개변수 순서가 바뀔 때마다 값도 다시 지정해야 하고, 매개변수가 많을 경우 일일이 위치를 따져가며 바인딩해야 하는 붎편함이 있음

## 해결책
* 스프링 JDBC 프레임워크의 기명 매개변수(named parameter)는 위치 대신 이름으로 매개변수를 지정 가능
* **NamedParameterJdbcTemplate**을 이용해 SQl문을 바인딩하면 관리하기 쉽고 가독성 향상
* ?로 표시한 기명 매개변수는 스프링이 런타임에 실젯값으로 치환

## 풀이
* SQL문에서 기명 매개변수를 사용하려면 매개변수명을 키로 값을 설정한 맵이 필요

```java
package com.apress.springrecipes.vehicle;
...
import org.springframework.jdbc.core.namedparam.NamedParameterJdbcDaoSupport;

public class JdbcVehicleDao extends NamedParameterJdbcDaoSupport implements VehicleDao {

    private static final String INSERT_SQL = "INSERT INTO VEHICLE (COLOR, WHEEL, SEAT, VEHICLE_NO) VALUES (:color, :wheel, :seat, :vehicleNo)";

    public void insert(Vehicle vehicle) {
        getNamedParameterJdbcTemplate().update(INSERT_SQL, toParameterMap(vehicle));
    }
    
    private Map<String, Object> toParameterMap(Vehicle vehicle) {
        Map<String, Object> parameters = new HashMap<>();
        parameters.put("vehicleNo", vehicle.getVehicleNo());
        parameters.put("color", vehicle.getColor());
        parameters.put("wheel", vehicle.getWheel());
        parameters.put("seat", vehicle.getSeat());
        return parameters;
    }
    ...
```
* SqlParameterSource(SQL 매개변수 소스)를 이용. 이 인터페이스를 구현한 클래스는 모두 세 종류가 있고 그중 맵을 매개변수 소스로 감싼 **MapSqlParameterSource**가 기본 클래스로 제공
```java
package com.apress.springrecipes.vehicle;
...
import org.springframework.jdbc.core.namedparam.MapSqlParameterSource;
import org.springframework.jdbc.core.namedparam.SqlParameterSource;
import org.springframework.jdbc.core.namedparam.NamedParameterJdbcDaoSupport;

public class JdbcVehicleDao extends NamedParameterJdbcDaoSupport implements VehicleDao {

    public void insert(Vehicle vehicle) {
        SqlParameterSource parameterSource = new MapSqlParameterSource(toParameterMap(vehicle));
        getNamedParameterJdbcTemplate().update(INSERT_SQL, parameterSource);
    }
    ...
}
```
* SqlParameterSource 인터페이스 구현체 중 하나인 **BeanPropertySqlParameterSource**를 쓰면 일반 **자바 객체를 SQL 매개변수 소스로 감싸 기명 매개변수와 이름이 같은 프로퍼티를 해당값으로 매핑 가능**

```java
package com.apress.springrecipes.vehicle;
import org.springframework.jdbc.core.namedparam.BeanPropertySqlParameterSource;
import org.springframework.jdbc.core.namedparam.SqlParameterSource;
import org.springframework.jdbc.core.namedparam.NamedParameterJdbcDaoSupport;

public class JdbcVehicleDao extends NamedParameterJdbcDaoSupport implements VehicleDao {

    public void insert(Vehicle vehicle) {
        SqlParameterSource parameterSource = new BeanPropertySqlParameterSource(vehicle);
        getNamedParameterJdbcTemplate ().update(INSERT_SQL, parameterSource);
    }
}
```
* 배치 수정을 할 때에도 활용 가능. 매개변수 값은 Map, 배열, SqlParameterASource 배열 중 하나를 사용
```java
package com.apress.springrecipes.vehicle;
...
import org.springframework.jdbc.core.namedparam.BeanPropertySqlParameterSource;
import org.springframework.jdbc.core.namedparam.SqlParameterSource;
import org.springframework.jdbc.core.namedparam.NamedParameterJdbcDaoSupport;

public class JdbcVehicleDao extends NamedParameterJdbcDaoSupport implements VehicleDao {
    ...
    @Override
    public void insert(Collection<Vehicle> vehicles) {
        SqlParameterSource[] sources = vehicles.stream()
            .map(v -> new BeanPropertySqlParameterSource(v))
            .toArray(size -> new SqlParameterSource[size]);
        getNamedParameterJdbcTemplate().batchUpdate(INSERT_SQL, sources);
    }
}
```