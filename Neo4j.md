## 과제 
애플리케이션에서 Neo4j 사용하기

## 해결책
* 스프링 데이터 Neo4j 라이브러리를 이용해 noeo4j애 액세스 가능
> Neo4j는 그래프 DB이다. 그래프 DB란 데이터 간의 관계를 일급(first-class) 엔티티로 다룰 수 있도록 설계된 데이터베이스다. 관계형 데이터베이스의 경우 검색 시점에 저장된 관계를 이용하는 반면, 그래프 DB는 데이터 간의 관계를 저장 시점에 저장한다. 그래프 모델에서 가장 핵심적인 요소는 노드(Node)와 관계(Relation)이다.
![](https://www.popit.kr/wp-content/uploads/2018/04/popit_neo4j_graph_model2-1024x405.png)
## 풀이
### 1. Neo4j 리포지터리에서 객체를 조회 및 저장하는 기본적인 사용법 

#### Neo4j 설치하기
http://neo4j.com/download에서 설치 (brew install neo4j 지원)

#### Neo4j 시작하기
```java
package com.apress.springrecipes.nosql;

import org.neo4j.graphdb.GraphDatabaseService;
import org.neo4j.graphdb.Node;
import org.neo4j.graphdb.Transaction;
import org.neo4j.graphdb.factory.GraphDatabaseFactory;
import java.nio.file.Paths;

public class Main {

    public static void main(String[] args) {
        final String DB_PATH = System.getProperty("user.home") + "/friends";

        Grap hDatabaseService db = new GraphDatabaseFactory().newEmbeddedDatabase(Paths.get(DB_PATH).toFile());

        Transaction tx1 = db.beginTx();

        Node hello = db.createNode();
        hello.setProperty("msg", "Hello");

        Node world = db.createNode();
        world.setProperty("msg", "World");
        tx1.success();

        db.getAllNodes().stream()
            .map(n -> n.getProperty("msg"))
            .forEach(m -> System.out.println("Msg: " + m));

        db.shutdown();
    }
}
```
```java
package com.apress.springrecipes.nosql;

import org.neo4j.graphdb.*;
import org.neo4j.graphdb.factory.GraphDatabaseFactory;
import java.nio.file.Paths;

import static com.apress.springrecipes.nosql.Main.RelationshipTypes.*;

public class Main {
    // enum을 이용해 관계를 설정
    enum RelationshipTypes implements RelationshipType {FRIENDS_WITH, MASTER_OF, SIBLING, LOCATION}

    public static void main(String[] args) {
        final String DB_PATH = System.getProperty("user.home") + "/friends";
        final GraphDatabaseService db = new GraphDatabaseFactory().newEmbeddedDatabase(Paths.get(DB_PATH).toFile());

        final Label character = Label.label("character");
        final Label planet = Label.label("planet");
        try (Transaction tx1 = db.beginTx()) {
            // Planets
            Node dagobah = db.createNode(planet);
            dagobah.setProperty("name", "Dagobah");
            Node tatooine = db.createNode(planet);
            tatooine.setProperty("name", "Tatooine");
            Node alderaan = db.createNode(planet);
            alderaan.setProperty("name", "Alderaan");
            // Characters
            Node yoda = db.createNode(character);
            yoda.setProperty("name", "Yoda");
            Node luke = db.createNode(character);
            luke.setProperty("name", "Luke Skywalker");
            Node leia = db.createNode(character);
            leia.setProperty("name", "Leia Organa");
            Node han = db.createNode(character);
            han.setProperty("name", "Han Solo");
            // Relations
            yoda.createRelationshipTo(luke, MASTER_OF);
            yoda.createRelationshipTo(dagobah, LOCATION);
            luke.createRelationshipTo(leia, SIBLING);
            luke.createRelationshipTo(tatooine, LOCATION);
            luke.createRelationshipTo(han, FRIENDS_WITH);
            leia.createRelationshipTo(han, FRIENDS_WITH);
            leia.createRelationshipTo(alderaan, LOCATION);
            tx1.success();
        }

        Result result = db.execute("MATCH (n) RETURN n.name as name");  // cypher query
        result.stream()
            .flatMap(m -> m.entrySet().stream())
            .map(row -> row.getKey() + " : " + row.getValue() + ";")
            .forEach(System.out::println);

        db.shutdown();
    }
}
```
![](https://media.springernature.com/lw785/springer-static/image/chp%3A10.1007%2F978-1-4842-2790-9_12/MediaObjects/314861_4_En_12_Fig4_HTML.gif)
#### Neo4j에서 객체 매핑하기
```java
package com.apress.springrecipes.nosql;

public class Planet {
    private long id = -1;
    private String name;
    // Getters and Setters omitted
}

package com.apress.springrecipes.nosql;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Character {
    private long id = -1;
    private String name;
    private Planet location;    // LOACTION
    private final List<Character> friends = new ArrayList<>();  // FRIENDS_WITH
    private Character apprentice;   // MASTER_OF

    public void addFriend(Character friend) {
        friends.add(friend);
    }
    
    // Getters and Setters omitted
}
```
```java
package com.apress.springrecipes.nosql;

public interface StarwarsRepository {

    Planet save(Planet planet);
    Character save(Character character);

}
```
```java
package com.apress.springrecipes.nosql;

import org.neo4j.graphdb.GraphDatabaseService;
import org.neo4j.graphdb.Label;
import org.neo4j.graphdb.Node;
import org.neo4j.graphdb.Transaction;

import static com.apress.springrecipes.nosql.RelationshipTypes.*;

public class Neo4jStarwarsRepository implements StarwarsRepository {

    private final GraphDatabaseService db;

    public Neo4jStarwarsRepository(GraphDatabaseService db) {
        this.db = db;
    }

    @Override
    public Planet save(Planet planet) {
        if (planet.getId() != null) {
            return planet;
        }

        try (Transaction tx = db.beginTx()) {
            Label label = Label.label("planet");
            Node node = db.createNode(label);
            node.setProperty("name", planet.getName());
            tx.success();
            planet.setId(node.getId());
            return planet;
        }
    }

    @Override
    public Character save(Character character) {
        if (character.getId() != null) {
            return character;
        }

        try (Transaction tx = db.beginTx()) {
            Label label = Label.label("character");
            Node node = db.createNode(label);
            node.setProperty("name", character.getName());

            if (character.getLocation() != null) {
                Planet planet = character.getLocation();
                planet = save(planet);
                node.createRelationshipTo(db.getNodeById(planet.getId()), LOCATION);
            }
            for (Character friend : character.getFriends()) {
                friend = save(friend);
                node.createRelationshipTo(db.getNodeById(friend.getId()), FRIENDS_WITH);
            }

            if (character.getApprentice() != null) {
                save(character.getApprentice());
                node.createRelationshipTo(db.getNodeById(character.getApprentice().getId()), MASTER_OF);
            }

            tx.success();
            character.setId(node.getId());
            return character;
        }
    }
}
```
```java
package com.apress.springrecipes.nosql;

import org.neo4j.graphdb.GraphDatabaseService;
import org.neo4j.graphdb.Result;
import org.neo4j.graphdb.Transaction;
import org.neo4j.graphdb.factory.GraphDatabaseFactory;
import java.nio.file.Paths;

public class Main {

    public static void main(String[] args) {
        final String DB_PATH = System.getProperty("user.home") + "/starwars";
        final GraphDatabaseService db = new GraphDatabaseFactory().
        newEmbeddedDatabase(Paths.get(DB_PATH).toFile());
        StarwarsRepository repository = new Neo4jStarwarsRepository(db);

        try (Transaction tx = db.beginTx()) {
            // Planets
            Planet dagobah = new Planet();
            dagobah.setName("Dagobah");
            Planet alderaan = new Planet();
            alderaan.setName("Alderaan");
            Planet tatooine = new Planet();
            tatooine.setName("Tatooine");
            dagobah = repository.save(dagobah);
            repository.save(alderaan);
            repository.save(tatooine);
            // Characters
            Character han = new Character();
            han.setName("Han Solo");
            Character leia = new Character();
            leia.setName("Leia Organa");
            leia.setLocation(alderaan);
            leia.addFriend(han);
            Character luke = new Character();
            luke.setName("Luke Skywalker");
            luke.setLocation(tatooine);
            luke.addFriend(han);
            luke.addFriend(leia);
            Character yoda = new Character();
            yoda.setName("Yoda");
            yoda.setLocation(dagobah);
            yoda.setApprentice(luke);
            repository.save(han);
            repository.save(luke);
            repository.save(leia);
            repository.save(yoda);
            tx.success();
        }

        Result result = db.execute("MATCH (n) RETURN n.name as name");
        result.stream()
        .flatMap(m -> m.entrySet().stream())
        .map(row -> row.getKey() + " : " + row.getValue() + ";")
        .forEach(System.out::println);

        db.shutdown();
    }
}
```
#### Neo4j OGM을 이용해 객체 매핑하기
노드와 관계로 변환하는 과정에서 프로퍼티는 다루기가 번거롭기때문에, JPA처럼 저장할 대상을 지정할 수 있게 애너테이션을 제공
```java
package com.apress.springrecipes.nosql;

import org.neo4j.ogm.annotation.GraphId;
import org.neo4j.ogm.annotation.NodeEntity;

@NodeEntity
public class Planet {

    @GraphId
    private Long id;
    private String name;

    // Getters/setters omitted
}

package com.apress.springrecipes.nosql;

import org.neo4j.ogm.annotation.GraphId;
import org.neo4j.ogm.annotation.NodeEntity;
import org.neo4j.ogm.annotation.Relationship;
import java.util.Collections;
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

@NodeEntity
public class Character {

    @GraphId
    private Long id;
    private String name;

    @Relationship(type = "LOCATION")
    private Planet location;
    @Relationship(type="FRIENDS_WITH")
    private final Set<Character> friends = new HashSet<>();
    @Relationship(type="MASTER_OF")
    private Character apprentice;

    // Getters / Setters omitted
}
```
```java
package com.apress.springrecipes.nosql;

import org.neo4j.ogm.model.Result;
import org.neo4j.ogm.session.Session;
import org.neo4j.ogm.session.SessionFactory;
import org.neo4j.ogm.transaction.Transaction;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Repository;
import javax.annotation.PreDestroy;
import java.util.Collections;

@Repository
public class Neo4jStarwarsRepository implements StarwarsRepository {

    private final SessionFactory sessionFactory;

    @Autowired
    public Neo4jStarwarsRepository(SessionFactory sessionFactory) {
        this.sessionFactory = sessionFactory;
    }

    @Override
    public Planet save(Planet planet) {
        Session session = sessionFactory.openSession();
        try (Transaction tx = session.beginTransaction()) {
            session.save(planet);
            return planet;
        }
    }
    
    @Override
    public Character save(Character character) {
        Session session = sessionFactory.openSession();
        try (Transaction tx = session.beginTransaction()) {
            session.save(character);
            return character;
        }
    }

    @Override
    public void printAll() {
        Session session = sessionFactory.openSession();
        Resu lt result = session.query("MATCH (n) RETURN n.name as name", Collections.emptyMap(), true);
        result.forEach(m -> m.entrySet().stream()
        .map(row -> row.getKey() + " : " + row.getValue() + ";")
        .forEach(System.out::println));
    }
}
```
```java
package com.apress.springrecipes.nosql;

import org.neo4j.ogm.session.SessionFactory;

public class Main {

    public static void main(String[] args) {
        SessionFactory sessionFactory = new SessionFactory("com.apress.springrecipes.nosql");
        StarwarsRepository repository = new Neo4jStarwarsRepository(sessionFactory);
        
        // Planets
        Planet dagobah = new Planet();
        dagobah.setName("Dagobah");

        Planet alderaan = new Planet();
        alderaan.setName("Alderaan");
        
        Planet tatooine = new Planet();
        tatooine.setName("Tatooine");
        
        dagobah = repository.save(dagobah);
        repository.save(alderaan);
        repository.save(tatooine);
        
        // Characters
        Character han = new Character();
        han.setName("Han Solo");

        Character leia = new Character();
        leia.setName("Leia Organa");
        leia.setLocation(alderaan);
        leia.addFriend(han);

        Character luke = new Character();
        luke.setName("Luke Skywalker");
        luke.setLocation(tatooine);
        luke.addFriend(han);
        luke.addFriend(leia);

        Character yoda = new Character();
        yoda.setName("Yoda");
        yoda.setLocation(dagobah);
        yoda.setApprentice(luke);
        
        repository.save(han);
        repository.save(luke);
        repository.save(leia);
        repository.save(yoda);

        repository.printAll();

        sessionFactory.close();
    }
}
```
#### 스프링을 이용해 설정하기
```java
package com.apress.springrecipes.nosql;

import org.neo4j.ogm.session.SessionFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class StarwarsConfig {

    @Bean
    public SessionFactory sessionFactory() {
        return new SessionFactory("com.apress.springrecipes.nosql");
    }

    @Bean
    public Neo4jStarwarsRepository starwarsRepository(SessionFactory sessionFactory) {
        return new Neo4jStarwarsRepository(sessionFactory);
    }
}
```
```java
package com.apress.springrecipes.nosql;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Main {

    public static void main(String[] args) {
        Anno tationConfigApplicationContext context = new AnnotationConfigApplicationContext(StarwarsConfig.class);
        StarwarsRepository repository = context.getBean(StarwarsRepository.class);

        // Planets
        Planet dagobah = new Planet();
        dagobah.setName("Dagobah");

        Planet alderaan = new Planet();
        alderaan.setName("Alderaan");

        Planet tatooine = new Planet();
        tatooine.setName("Tatooine");

        dagobah = repository.save(dagobah);
        repository.save(alderaan);
        repository.save(tatooine);

        // Characters
        Character han = new Character();
        han.setName("Han Solo");

        Character leia = new Character();
        leia.setName("Leia Organa");
        leia.setLocation(alderaan);
        leia.addFriend(han);

        Character luke = new Character();
        luke.setName("Luke Skywalker");
        luke.setLocation(tatooine);
        luke.addFriend(han);
        luke.addFriend(leia);

        Character yoda = new Character();
        yoda.setName("Yoda");
        yoda.setLocation(dagobah);
        yoda.setApprentice(luke);
        
        repository.save(han);
        repository.save(luke);
        repository.save(leia);
        repository.save(yoda);

        repository.printAll();

        context.close();
    }
}
```
추가적으로, Neo4jTransactionManager 구현체를 이용하여 트랜잭션을 시작하고 종료하는 작업을 알아서 할 수 있게 처리 가능
```java
package com.apress.springrecipes.nosql;

import org.neo4j.ogm.session.SessionFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.neo4j.transaction.Neo4jTransactionManager;
import org.springframework.transaction.annotation.EnableTransactionManagement;

@Configuration
@EnableTransactionManagement
public class StarwarsConfig {
    
    @Bean
    public SessionFactory sessionFactory() {
        return new SessionFactory("com.apress.springrecipes.nosql");
    }

    @Bean
    public Neo4jStarwarsRepository starwarsRepository(SessionFactory sessionFactory) {
        return new Neo4jStarwarsRepository(sessionFactory);
    }

    @Bean
    public Neo4jTransactionManager transactionManager(SessionFactory sessionFactory) {
        return new Neo4jTransactionManager(sessionFactory);
    }
}
```
```java
package com.apress.springrecipes.nosql;

import org.neo4j.ogm.model.Result;
import org.neo4j.ogm.session.Session;
import org.neo4j.ogm.session.SessionFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Transactional;
import javax.annotation.PreDestroy;
import java.util.Collections;

@Repository
@Transactional
public class Neo4jStarwarsRepository implements StarwarsRepository {

    private final SessionFactory sessionFactory;

    @Autowired
    public Neo4jStarwarsRepository(SessionFactory sessionFactory) {
        this.sessionFactory = sessionFactory;
    }

    @Override
    public Planet save(Planet planet) {
        Session session = sessionFactory.openSession();
        session.save(planet);
        return planet;
    }

    @Override
    public Character save(Character character) {
        Session session = sessionFactory.openSession();
        session.save(character);
        return character;
    }

    @Override
    public void printAll() {
        Session session = sessionFactory.openSession();
        Resu lt result = session.query("MATCH (n) RETURN n.name as name",
        Collections.emptyMap(), true);
        result.forEach(m -> m.entrySet().stream()
        .map(row -> row.getKey() + " : " + row.getValue() + ";")
        .forEach(System.out::println));
    }

    @PreDestroy
    public void cleanUp() {
        Session session = sessionFactory.openSession();
        session.query("MATCH (n) OPTIONAL MATCH (n)-[r]-() DELETE n,r", null);
    }
}
```
SessionFactory, Session을 이용해 Neo4j 엔티티를 다루어 코드 작성을 쉽게 할수 있었음

### 2. 스프링 데이터 Neo4j 기반의 리포지터리 사용법
스프링 데이터 JPA/몽고디비처럼 Neo4j에서도 스프링 데이터로 하여긂 리포지터리를 대신 만들게 할 수 있음

```java
package com.apress.springrecipes.nosql;

import org.springframework.data.repository.CrudRepository;

public interface CharacterRepository extends CrudRepository<Character, Long> {}

package com.apress.springrecipes.nosql;

import org.springframework.data.repository.CrudRepository;

public interface PlanetRepository extends CrudRepository<Planet, Long> {}
```
```java
package com.apress.springrecipes.nosql;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import javax.annotation.PreDestroy;
@Service
@Transactional
public class Neo4jStarwarsService implements StarwarsService {
    
    private final PlanetRepository planetRepository;
    private final CharacterRepository characterRepository;

    Neo4jStarwarsService( PlanetRepository planetRepository, CharacterRepository characterRepository) {
        this.planetRepository=planetRepository;
        this.characterRepository=characterRepository;
    }

    @Override
    public Planet save(Planet planet) {
        return planetRepository.save(planet);
    }

    @Override
    public Character save(Character character) {
        return characterRepository.save(character);
    }

    @Override
    public void printAll() {
        planetRepository.findAll().forEach(System.out::println);
        characterRepository.findAll().forEach(System.out::println);
    }

    @PreDestroy
    public void cleanUp() {
        characterRepository.deleteAll();
        planetRepository.deleteAll();
    }
}
```
이제 모든 작업은 리포지터리 인터페이스 구현체에서 이루어지고, 인터페이스 그 자체로는 인스턴스를 생성할 수 없으므로 설정 클래스에 **@EnableNeo4jRepositories**를 붙여 생성기능을 활성화<br/>
**@ComponentScan**으로 StarwarsSrive를 자동 감지  
```java
@Configuration
@EnableTransactionManagement
@EnableNeo4jRepositories
@ComponentScan
public class StarwarsConfig { ... }
```
```java
package com.apress.springrecipes.nosql;

import com.apress.springrecipes.nosql.config.StarwarsConfig;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Main {

    public static void main(String[] args) {
        AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext(StarwarsConfig.class);
        StarwarsService service = context.getBean(StarwarsService.class);
        ...
    }
}
```