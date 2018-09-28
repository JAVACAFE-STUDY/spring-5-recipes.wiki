# 과제 
* 모든 빈 인스턴스 또는 특정 타입의 인스턴스를 생성할 때 해당 빈 프로퍼티를 어떤 기준에 따라 검증 또는 수정

# 해결책
* 빈 후처리기를 이용하면 초기화 콜백  메서드 전후에 원하는 로직을 빈에 적용할 수 있음
* @Baen(initMethod="init")
* @PostConstruct
* @Required

# 풀이
* 빈이 잘 생성되었는지 하나하나 검사 
* 애플리케이션을 디버깅하거나 빈마다 프로퍼티값이 올바른지 확인

* 모든 빈 인스턴스를 처리하는 후처리기 생성하기
<pre>
<code class="java">
@Component
public class AuditCheckBeanPostProcessor implements BeanProcessor {
    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) throws BeansException {
       System.out.println("In AuditCheckBeanPostProcessor.postProcessBeforeInitialization, "+" processing bean type: " 
       bean.getClass());
       return bean;
    }
    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) throws BeanException {
        return bean;
    }
}
</code>
</pre>