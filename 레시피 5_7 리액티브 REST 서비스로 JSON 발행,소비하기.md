# 레시피 5-7 리액티브 REST 서비스로 JSON 발행/소비하기

## 과제

- 리액티브 REST 서비스를 작성해 JSON을 발행

## 해결책

- 리액티브 엔드포인트 역시 [레시피 4-1], [레시피 4-2]와 같은 방법으로 작성

## 풀이

- JSON을 발행하려면 `@ResponseBody` 또는 `@RestController`을 사용
- 리액티브형 Mono 나 Flux를 메서드에서 반환하면 응답을 청크로 나눌 수 있다
- 결과는 요청한 표현형에 따라 처리
- JSON을 사용하는 코드에서는 Mono/Flunx형 리액티브 메서드 인수 앞에 `@ResponseBody`를 붙여 리액티브하게 소비하겠다고 선언

### JSON 발행하기

핸들러 메서드에  `@ResponseBody`를 붙이면 처리 결과는 JSON으로 반환

```java
package com.apress.springrecipes.reactive.court.web;

import com.apress.springrecipes.reactive.court.Reservation;
import com.apress.springrecipes.reactive.court.ReservationService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;

@RestController
@RequestMapping("/reservations")
public class ReservationRestController {
    
    private final ReservationService reservationService;
    
    public ReservationRestController(ReservationService reservationService) {
    	this.reservationService = reservationService;
	}
    
    @GetMapping
	public Flux<Reservation> listAll() {
    	return reservationService.findAll();
    }
}
```

### JSON 소비하기

코드명으로 예약 내역을 조회하는 POJO클래스

```java
package com.apress.springrecipes.reactive.court.web;

public class ReservationQuery {
    
    private String courtName;
    
    public String getCourtName() {
    	return courtName;
    }

    public void setCourtName(String courtName) {
    	this.courtName = courtName;
    }
}
```

```java
@PostMapping
public Flux<Reservation> find(@RequestBody Mono<ReservationQuery> query) {
	return query.flatMapMany(q -> reservationService.query(q.getCourtName()));
}
```

- 스프링 웹플럭스에서 이 변환 작업은 HttpMessageReader 인스턴스가 담당
- 구체적으로는 리액티브 스트림을 객체로 디코딩하는 DecoderHttpMessageReader가 처리
- 내부적으로 디코딩 작업은 다시 Decoder 객체에 넘긴다

HttpPie 에서 POST http://localhost:8080/court-rx/reservations courtName="Tennis #1" --stream 하여 다음 JSON서버로 전송하면 예약 내역이 출력된다

```json
{ courtName: "Tennis #1"}
```

