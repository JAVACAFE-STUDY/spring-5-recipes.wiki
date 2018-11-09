## 과제 
* JMS receive()메서드 동기식을 비동기식으로 구현   

## 해결책
* 스프링에서 EJB명세에 기반한 MDB와 동일한 방식으로 IOC컨테이너에 빈을 선언해서 JMS 메시지를 리스닝할 수 있습니다. POJO에 메시지 리스닝 기능이 
  가미되어 메시지 주도라고 부릅니다 

## 풀이
* JMS 메시지를 비동기 수신해서 스레드가 블로킹되지 않도록 구현

메시지 리스너로 JMS 메시지 리스닝하기 

```java

package com.apress.springrecipes.post;

import javax.jms.JMSException;
import javax.jms.MapMessage;
import javax.jms.Message;
import javax.jms.MessageListener;
import org.springframework.jms.support.JmsUtils;

public class MailListener implements MessageListener {
	public void onMessage(Message message) {
		MapMessage mapMessage = (MapMessage) message;
		try {
			Mail mail = new Mail();
			mail.setMailId(mapMessage.getString("mailId"));
			mail.setCountry(mapMessage.getString("country"));
			mail.setWeight(mapMessage.getDouble("weight"));
			displayMail(mail);
		} catch (JMSException e) {
			throw JmsUtils.convertJmsAccessException(e);
		}
	}

	private void displayMail(Mail mail) {
		System.out.println("Mail #" + mail.getMailId() + " received");
	}
}

```

```java
@Configuration
public class BackOfficeConfiguration {
	@Bean
public ConnectionFactory connectionFactory() { ... }

	@Bean
	public MailListener mailListener() {
		return new MailListener();
	}

	@Bean
	public Object container() {
		SimpleMessageListenerContainer smlc = new SimpleMessageListenerContainer();
		smlc.setConnectionFactory(connectionFactory());
		smlc.setDestinationName("mail.queue");
		smlc.setMessageListener(mailListener());
		return smlc;
	}
}

```

```java
package com.apress.springrecipes.post;

import org.springframework.context.support.GenericXmlApplicationContext;

public class BackOfficeMain {
	public static void main(String[] args) {
		new AnnotationConfigApplicationContext(BackOfficeConfiguration.class);
	}
}
```

## POJO 형태의 JMS 메세지 리스닝하기 

## 지원타입 

* Raw JMS message type: For TextMessage, MapMessage, BytesMessage, and ObjectMessage
* String: For TextMessage only
* Map: For MapMessage only
* byte[]: For BytesMessage only
* Serializable: For ObjectMessage only


```java
package com.apress.springrecipes.post;
import org.springframework.jms.annotation.JmsListener; import java.util.Map;
   public class MailListener {
       ## @JmsListener(destination = "mail.queue") //리스닝시 필요 
       public void displayMail(Map map) {
       Mail mail = new Mail();
       mail.setMailId((String) map.get("mailId")); mail.setCountry((String) map.get("country")); 
       mail.setWeight((Double) map.get("weight")); System.out.println("Mail #" + mail.getMailId() + "received");
   } 
}
```

```java
package com.apress.springrecipes.post.config;

import com.apress.springrecipes.post.MailListener;
import org.apache.activemq.ActiveMQConnectionFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jms.annotation.EnableJms;
import org.springframework.jms.config.SimpleJmsListenerContainerFactory;
import org.springframework.jms.listener.SimpleMessageListenerContainer;
import org.springframework.jms.listener.adapter.MessageListenerAdapter;
import javax.jms.ConnectionFactory;

@Configuration
@EnableJms
public class BackOfficeConfiguration {
	@Bean
	public ConnectionFactory connectionFactory() {
		return new ActiveMQConnectionFactory("tcp://localhost:61616");
	}

	@Bean
	public MailListener mailListener() {
		return new MailListener();
	}

	@Bean
	public SimpleJmsListenerContainerFactory jmsListenerContainerFactory() {
		SimpleJmsListenerContainerFactory listenerContainerFactory = new SimpleJmsListenerContainerFactory();
		listenerContainerFactory.setConnectionFactory(connectionFactory());
		return listenerContainerFactory;
	}
}

```

* JMS 메시지 변환하기 
```java
package com.apress.springrecipes.post;

import javax.jms.JMSException;
import javax.jms.MapMessage;
import javax.jms.Message;
import javax.jms.Session;
import org.springframework.jms.support.converter.MessageConversionException;
import org.springframework.jms.support.converter.MessageConverter;

public class MailMessageConverter implements MessageConverter {
	public Object fromMessage(Message message) throws JMSException, MessageConversionException {
		MapMessage mapMessage = (MapMessage) message;
		Mail mail = new Mail();
		mail.setMailId(mapMessage.getString("mailId"));
		mail.setCountry(mapMessage.getString("country"));
		mail.setWeight(mapMessage.getDouble("weight"));
		return mail;
	}

public Message toMessage(Object object, Session session) throws JMSException, MessageConversionException {
...
}
}


```
* POJO 메서드를 호출하기 전에 메시지 변환기가 메시지를 객체로 변환하려면 리스너 컨테이너 팩토리에 메시지 변환기를 적용해야 합니다 

```java
package com.apress.springrecipes.post.config;

import com.apress.springrecipes.post.MailListener;
import com.apress.springrecipes.post.MailMessageConverter;
import org.apache.activemq.ActiveMQConnectionFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jms.annotation.EnableJms;
import org.springframework.jms.config.SimpleJmsListenerContainerFactory;
import javax.jms.ConnectionFactory;

@Configuration
@EnableJms
public class BackOfficeConfiguration {

	@Bean
	public ConnectionFactory connectionFactory() {
		return new ActiveMQConnectionFactory("tcp://localhost:61616");
	}

	@Bean
	public MailListener mailListener() {
		return new MailListener();
	}

	@Bean
	public MailMessageConverter mailMessageConverter() {
		return new MailMessageConverter();
	}

	@Bean
	public SimpleJmsListenerContainerFactory jmsListenerContainerFactory() {
		SimpleJmsListenerContainerFactory listenerContainerFactory = new SimpleJmsListenerContainerFactory();
		listenerContainerFactory.setConnectionFactory(connectionFactory());
		listenerContainerFactory.setMessageConverter(mailMessageConverter());
		return listenerContainerFactory;
	}
}

```

이제 POJO의 리스너 메서드는 메시지 변환기를 이용해 mail 객체를 인수로 받을 수 있습니다 

```java
package com.apress.springrecipes.post;
import org.springframework.jms.annotation.JmsListener; public class MailListener {

@JmsListener(destination = "mail.queue") public void displayMail(Mail mail) {
        System.out.println("Mail #" + mail.getMailId() + " received");
    }
}
```

* JMS 트랜잭션 관리하기 
  SimpleMessageListenerContainer 트랙잭션을 지원하지 않음 DefaultMessageListenerContainer 사용 

```java
@Bean
public DefaultJmsListenerContainerFactory jmsListenerContainerFactory() {
  DefaultJmsListenerContainerFactory listenerContainerFactory = new DefaultJmsListenerContainerFactory();
   listenerContainerFactory.setConnectionFactory(cachingConnectionFactory()); 
   listenerContainerFactory.setMessageConverter(mailMessageConverter()); 
   listenerContainerFactory.### > setSessionTransacted(true); // 설정필요 
  return listenerContainerFactory;
}


```

