## 과제 
대부분의 JDBC API는 java.sql.SQLException을 던지도록 선언되어 있고, 이 예외를 catch하여 처리해야합니다.
매번 DB 작업을 할 때마다 예외 체크를 처리하는 것은 번거럽고, 자체적으로 처리 정책을 수립하지 않게되면 일관성이 결여되기 쉽습니다.

## 해결책
* **JDBC 프레임워크**를 비롯한 **스프링 데이터 액세스 모듈**은 일관성 있는 예외 처리 메커니즘을 제공
![](http://underpop.online.fr/j/java/expert-one-on-one-j2ee-design-and-development/images/figu330_1_0.jpg)
* 스프링 JDBC 프레임워크에서 발생한 모든 예외는 **RuntimeException**을 상속한 **org.springframework.dao.DataAccessException**
* **NestedRuntimeException**은 다른 예외를 RuntimeException으로 감싸는 역활을 담당하는 스프링의 핵심 예외 클래스
* **DataAccessException**은 스프링 데이터 액세스 모듈이 던지는 최상위 예외 클래스

## 풀이
* 스프링 JDBC에서 예외를 처리하는 방법
* 커스텀 예외 및 매핑을 사용해 활용하는 방법

#### 스프링 JDCB 프레임워크의 예외 처리 방식
```java
package com.apress.springrecipes.vehicle;
...
public class Main {

  public static void main(String[] args) {
    ...
    VehicleDao vehicleDao = context.getBean(VehicleDao.class);
    Vehicle vehicle = new Vehicle("EX0001", "Green", 4, 4);
    vehicleDao.insert(vehicle);
  }
}
```
만약 레코드가 이미 DB에 있다면 DataAccessException의 하위 클래스인 DuplicateKeyException이 발생하지만, 언체크 예외라 DAO 메서드에서 try/catch 블록으로 감싸거나 메서드 시그니처에 throws를 붙이 필요 없음

스프링 JDBC 프레임워크는 SQLException 예외가 나면 자동으로 DataAccessException의 하위 클래스 중 하나로 감싸고, 이 예외는 붙잡아 처리하지 않아도 되는 RuntimeException
```java
package com.apress.springrecipes.vehicle;
...
import java.sql.SQLException;
import org.springframework.dao.DataAccessException;
public class Main {

  public static void main(String[] args) {
  ...
  VehicleDao vehicleDao = context.getBean(VehicleDao.class);
  Vehicle vehicle = new Vehicle("EX0001", "Green", 4, 4);
  try {
    vehicleDao.insert(vehicle);
  } catch (DataAccessException e) {
    SQLException sqle = (SQLException) e.getCause();
    System.out.println("Error code: " + sqle.getErrorCode());
    System.out.println("SQL state: " + sqle.getSQLState());
  }
  }
}
```
```yml
//PostgreSQL returns
Error code : 0
SQL state : 23505
```

Error code나 SQL state값은 DB에 따라 다르기 때문에, 자주 발생하는 에러를 일부 매핑한 error-codes.xml(org.springframework.jdbc.support 패키지에 위치)파일에 정의
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN 3.0//EN"
"http://www.springframework.org/dtd/spring-beans-3.0.dtd">
<beans>
...
  <bean id="PostgreSQL" class="org.springframework.jdbc.support.SQLErrorCodes">
    <property name="useSqlStateForTranslation">
      <value>true</value>
    </property>
    <property name="badSqlGrammarCodes">
      <value>03000,42000,42601,42602,42622,42804,42P01</value>
    </property>
    <property name="duplicateKeyCodes">
      <value>23505</value>
    </property>
    <property name="dataIntegrityViolationCodes">
      <value>23000,23502,23503,23514</value>
    </property>
    <property name="dataAccessResourceFailureCodes">
      <value>53000,53100,53200,53300</value>
    </property>
    <property name="cannotAcquireLockCodes">
      <value>55P03</value>
    </property>
    <property name="cannotSerializeTransactionCodes">
      <value>40001</value>
    </property>
    <property name="deadlockLoserCodes">
      <value>40P01</value>
    </property>
  </bean>
...
</beans>
```

#### 데이터 액세스 예외 처리 커스터마이징하기
* 커스텀 예외 클래스 작성
```java
package com.apress.springrecipes.vehicle;
import org.springframework.dao.DataIntegrityViolationException;
public class MyDuplicateKeyException extends DataIntegrityViolationException {

  public MyDuplicateKeyException(String msg) {
    super(msg);
  }

  public MyDuplicateKeyException(String msg, Throwable cause) {
    super(msg, cause);
  }
}
```
* 커스텀 매핑 설정
  * **sql-error-codes.xml**을 클래스패스 루트에 위치시켜 매핑 오버라이드
  * **CustomSQLErrorCodesTranslation** 빈을 사용해 바인딩을 추가
  * **customTranslations** 카테고리에 빈을 추가
  
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN 2.0//EN"
"http://www.springframework.org/dtd/spring-beans-2.0.dtd">
<beans>
  <bean id="PostgreSQL" class="org.springframework.jdbc.support.SQLErrorCodes">
    <property name="useSqlStateForTranslation">
      <value>true</value>
    </property>
    <property name="customTranslations">
      <list>
        <ref bean="myDuplicateKeyTranslation" />
      </list>
    </property>
  </bean>
  
  <bean id="myDuplicateKeyTranslation" class="org.springframework.jdbc.support.CustomSQLErrorCodesTranslation">
    <property name="errorCodes">
      <value>23505</value>
    </property>
    <property name="exceptionClass">
      <value>
        com.apress.springrecipes.vehicle.MyDuplicateKeyException
      </value>
    </property>
</bean>
</beans>
```
