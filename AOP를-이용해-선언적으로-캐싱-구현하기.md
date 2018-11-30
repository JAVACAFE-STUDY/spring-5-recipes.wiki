## 과제 
캐싱은 수동으로 적용하면 번거롭고 에러가 날 소지가 있음

## 해결책
스프링은 캐시 어드바이스를 활성화하는 **@EnableCaching**을 지원

## 풀이

Configuration 클래스에 @EnableCaching붙여 선언적 캐싱 기능 사용
```java 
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
```
### 스프링 AOP 응용하기

캐싱이 필요한 메서드마다 반복되는 판박이 코드를 제거하고 **@Cacheable** 선언
```java 
@Override
@Cacheable("calculations")  // attributes: key, condition, unless)
public BigDecimal heavyCalculation(BigDecimal base, int power) {
    try {
        Thread.sleep(500);
    } catch (InterruptedException e) {}

    return base.pow(power);
}
```

@EnableCaching의 기본 작동 모드는 스프링 AOP를 사용
```java
package com.apress.springrecipes.caching.config;

import com.apress.springrecipes.caching.CalculationService;
import com.apress.springrecipes.caching.PlainCalculationService;
import org.springframework.cache.CacheManager;
import org.springframework.cache.annotation.EnableCaching;
import org.springframework.cache.ehcache.EhCacheCacheManager;
import org.springframework.cache.ehcache.EhCacheManagerFactoryBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.ClassPathResource;

@Configuration
@EnableCaching
public class CalculationConfiguration {

    @Bean
    public CacheManager cacheManager() {
        EhCacheCacheManager cacheManager = new EhCacheCacheManager();
        cacheManager.setCacheManager(ehCacheManagerFactoryBean().getObject());
        return cacheManager;
    }

    @Bean
    public EhCacheManagerFactoryBean ehCacheManagerFactoryBean() {
        EhCacheManagerFactoryBean factory = new EhCacheManagerFactoryBean();
        factory.setConfigLocation(new ClassPathResource("ehcache.xml"));
        return factory;
    }

    @Bean
    public CalculationService calculationService() {
        return new PlainCalculationService();
    }
}
```
