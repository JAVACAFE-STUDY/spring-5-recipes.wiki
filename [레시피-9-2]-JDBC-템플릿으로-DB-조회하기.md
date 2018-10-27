## 과제
 
* 다음은 JDBC를 사용해 DB 데이터를 쿼리하는 작업 순서입니다. 수정보다 절차가 2개(5,6번) 많습니다

1. 데이터 소스에서 DB 접속을 얻는다
2. PreparedStatement 객체를 생성한다
3. 매개변수를 PreparedStatement 객체에 바인딩한다
4. PreparedStatement를 실해한다
5. 반환된 ResultSet을 순회한다
6. ResultSet에서 데이터를 꺼낸다.
7. SQLException을 처리한다.
8. 구문 및 접속 객체를 삭제한다

* 이 중 지즈니스 로직과 연관된 곳은 쿼리를 정의하고 ResultSet에서 결과를 꺼내는 부분이며 나머지는 JDBC 템플릿으로 처리하는게 좋습니다

## 풀이

* RowCallbackHandler, RowMapper 인터페이스 지원 query()메서드 결과를 가져오는 방법을 알아봄 

* 로울 콜백 핸들러로 데이터 추출하기

```java

package com.apress.springrecipes.vehicle;
...
import org.springframework.jdbc.core.JdbcTemplate; import org.springframework.jdbc.core.RowCallbackHandler;
public class JdbcVehicleDao implements VehicleDao { ...
@Override
public Vehicle findByVehicleNo(String vehicleNo) {
JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
final Vehicle vehicle = new Vehicle(); jdbcTemplate.query(SELECT_ONE_SQL,
new RowCallbackHandler() {
public void processRow(ResultSet rs) throws SQLException {
                    vehicle.setVehicleNo(rs.getString("VEHICLE_NO"));
                    vehicle.setColor(rs.getString("COLOR"));
                    vehicle.setWheel(rs.getInt("WHEEL"));
                    vehicle.setSeat(rs.getInt("SEAT"));
                }
            }, vehicleNo);
return vehicle; }
}

```

## 로우 매퍼로 데이터 추출하기

```java
package com.apress.springrecipes.vehicle; 
import java.sql.ResultSet;
import java.sql.SQLException;
import org.springframework.jdbc.core.RowMapper; 
public class JdbcVehicleDao implements VehicleDao {
private class VehicleRowMapper implements RowMapper<Vehicle> { @Override
public Vehicle mapRow(ResultSet rs, int rowNum) throws SQLException { return toVehicle(rs);
} }
}

```

## 여러 로우 쿼리하기 

```java
package com.apress.springrecipes.vehicle;
...
import org.springframework.jdbc.core.JdbcTemplate;
public class JdbcVehicleDao implements VehicleDao { ...
@Override
public List<Vehicle> findAll() {
JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
List<Map<String, Object>> rows = jdbcTemplate.queryForList(SELECT_ALL_SQL); return rows.stream().map(row -> {
Vehicle vehicle = new Vehicle(); vehicle.setVehicleNo((String) row.get("VEHICLE_NO")); vehicle.setColor((String) row.get("COLOR")); vehicle.setWheel((Integer) row.get("WHEEL")); vehicle.setSeat((Integer) row.get("SEAT"));
return vehicle;
        }).collect(Collectors.toList());
    }
}
```
Main 클래스에서 findAll() 메서드를 호출해봅시다

```java
package com.apress.springrecipes.vehicle; ...
public class Main {
public static void main(String[] args) { ...
        VehicleDao vehicleDao = (VehicleDao) context.getBean("vehicleDao");
        List<Vehicle> vehicles = vehicleDao.findAll();
        vehicles.forEach(System.out::println);
} }

```

## 단일값 쿼리하기 
* 단일값 인터페이스에 추가

```java

ackage com.apress.springrecipes.vehicle; ...
public interface VehicleDao {
...
public String getColor(String vehicleNo); public int countAll();
}

```

* 단일값을 쿼리하는 메서드는 queryForObject()입니다 결과값을 특정 형식에 맞게 매핑하려면 java.lang.Class형 
  객체를 두 번째 인수로 추가 합니다 

```java
ckage com.apress.springrecipes.vehicle;
...
import org.springframework.jdbc.core.JdbcTemplate;
public class JdbcVehicleDao implements VehicleDao {
private static final String COUNT_ALL_SQL = "SELECT COUNT(*) FROM VEHICLE"; private static final String SELECT_COLOR_SQL = "SELECT COLOR FROM VEHICLE WHERE VEHICLE_NO=?";
...
public String getColor(String vehicleNo) {
JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
return jdbcTemplate.queryForObject(SELECT_COLOR_SQL, String.class, vehicleNo); }
public int countAll() {
JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
return jdbcTemplate.queryForObject(COUNT_ALL_SQL, Integer.class); }
}
```

Main 클래스에서 두 메서드를 테스트해봅시다

```java

package com.apress.springrecipes.vehicle; ...
public class Main {
public static void main(String[] args) { ...
        VehicleDao vehicleDao = context.getBean(VehicleDao.class);
        int count = vehicleDao.countAll();
        System.out.println("Vehicle Count: " + count);
        String color = vehicleDao.getColor("TEM0001");
        System.out.println("Color for [TEM0001]: " + color);
} }

```



 