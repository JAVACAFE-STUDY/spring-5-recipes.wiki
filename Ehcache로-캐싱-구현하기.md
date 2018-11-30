## 과제 
계산량이 많은 애플리케이션에서 계산 결과를 캐싱하여 재사용하기

## 해결책
**Ehcache**로 계산 결과를 보관하고 (캐싱하고) 이후 계산을 할 때마다 앞서 계선된 결과를 반환

## 풀이

```java
package com.apress.springrecipes.caching;
import java.math.BigDecimal;

public class PlainCalculationService implements CalculationService {
    
    // 오래 걸리는 계산을 시뮬레이션
    @Override
    public BigDecimal heavyCalculation(BigDecimal base, int power) {
        try {
            Thread.sleep(500);
        } catch (InterruptedException e) {}

        return base.pow(power);
    }
}
```

```java 
package com.apress.springrecipes.caching;

import java.math.BigDecimal;

public class Main {

    public static final void main(String[] args) throws Exception {
        CalculationService calculationService = new PlainCalculationService();
        for (int i = 0; i < 10 ;i++) {
            long start = System.currentTimeMillis();
            System.out.println(calculationService.heavyCalculation(BigDecimal.valueOf(2L), 16));
            long duration = System.currentTimeMillis() - start;
            System.out.println("Took: " + duration);
        }
    }
}
```

### 스프링 없이 Ehcache 사용하기

```java 
package com.apress.springrecipes.caching;

import net.sf.ehcache.Ehcache;
import net.sf.ehcache.Element;
import java.math.BigDecimal;

public class PlainCachingCalculationService implements CalculationService {

private final Ehcache cache;

public PlainCachingCalculationService(Ehcache cache) {
    this.cache = cache;
}

@Override
public BigDecimal heavyCalculation(BigDecimal base, int power) {
    String key = base +"^"+power;
    Element result = cache.get(key);
    if (result != null) {
        return (BigDecimal) result.getObjectValue();
    }

    try {
        Thread.sleep(500);
    } catch (InterruptedException e) {}

    BigDecimal calculatedResult = base.pow(power);
    cache.putIfAbsent(new Element(key, calculatedResult));
    return calculatedResult;
    }
}
```

```java 
package com.apress.springrecipes.caching;

import net.sf.ehcache.CacheManager;
import net.sf.ehcache.Ehcache;
...

public class Main {

    public static final void main(String[] args) throws Exception {
        CacheManager cacheManager = CacheManager.getInstance();
        Ehcache cache = cacheManager.getEhcache("calculations");    // classpath(root)에서 ehcache.xml 파일을 찾아 캐시 구성
        CalculationService calculationService = new PlainCachingCalculationService(cache);
        ...
        cacheManager.shutdown();
    }
}
```
```xml
<ehcache>
    <diskStore path="java.io.tmpdir"/>
    
    <defaultCache
    maxElementsInMemory="1000"
    eternal="false"
    timeToIdleSeconds="120"
    timeToLiveSeconds="120"
    overflowToDisk="true"/>

    <cache name="calculations"
    maxElementsInMemory="100"
    eternal="false"
    timeToIdleSeconds="600"
    timeToLiveSeconds="3600"
    overflowToDisk="true"/>
    
</ehcache>
```

### 스프링에서 Ehcache 사용하기
스프링은 CacheManager 구성, 서비스 생성 등의 작업을 대행

* 실행 결과

```java
package com.apress.springrecipes.caching.config;

import com.apress.springrecipes.caching.CalculationService;
import com.apress.springrecipes.caching.PlainCachingCalculationService;
import net.sf.ehcache.CacheManager;
import net.sf.ehcache.Ehcache;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class CalculationConfiguration {

    @Bean
    public CacheManager cacheManager() {
        return CacheManager.getInstance();
    }

    @Bean
    public CalculationService calculationService() {
        Ehcache cache = cacheManager().getCache("calculations");
        return new PlainCachingCalculationService(cache);
    }
}
```

```java
package com.apress.springrecipes.caching;

import com.apress.springrecipes.caching.config.CalculationConfiguration;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import java.math.BigDecimal;

public class Main {

    public static final void main(String[] args) throws Exception {
        Appl icationContext context = new AnnotationConfigApplicationContext(CalculationConfiguration.class);
        CalculationService calculationService = context.getBean(CalculationService.class);

        for (int i = 0; i < 10 ;i++) {
            long start = System.currentTimeMillis();
            Syst em.out.println(
            calculationService.heavyCalculation(BigDecimal.valueOf(2L), 16));
            long duration = System.currentTimeMillis() - start;
            System.out.println("Took: " + duration);
        }
        
        ((AbstractApplicationContext) context).close();
    }
}
```

### 스프링에서 Ehcache 구성하기
* **EcacheManagerFactoryBean**으로 Ecache CacheManager를 구성하고 Cache 인스턴스는 EchacheFactoryBean을 사용해 얻음
* EcacheManagerFactoryBean을 이용하면 스프링의 주특기인 리소스 로딩 메커니즘을 이용해 Ehcache 구성파일을 로드할 수 있음
* 기존과 차이점: 지금까지는 명시적으로 캐시를 정의했지만 EhcacheFactoryBean을 쓰면 이미 구성된 캐시가 있는지 찾아보고 없으면 ehcache.xml 파일의 defaultCache 엘리먼트를 이용해 새로운 캐시를 생성

```java
package com.apress.springrecipes.caching.config;

import com.apress.springrecipes.caching.CalculationService;
import com.apress.springrecipes.caching.PlainCachingCalculationService;
import org.springframework.cache.ehcache.EhCacheFactoryBean;
import org.springframework.cache.ehcache.EhCacheManagerFactoryBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.ClassPathResource;

@Configuration
public class CalculationConfiguration {
    
    @Bean
    public EhCacheManagerFactoryBean cacheManager() {
        EhCacheManagerFactoryBean factory = new EhCacheManagerFactoryBean();
        factory.setConfigLocation(new ClassPathResource("ehcache.xml"));
        return factory;
    }

    @Bean
    public EhCacheFactoryBean calculationsCache() {
        EhCacheFactoryBean factory = new EhCacheFactoryBean();
        factory.setCacheManager(cacheManager().getObject());
        factory.setCacheName("calculations");
        return factory;
    }

    @Bean
    public CalculationService calculationService() {
        return new PlainCachingCalculationService(calculationsCache().getObject());
    }
}
```