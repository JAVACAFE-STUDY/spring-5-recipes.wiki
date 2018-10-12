## 과제

* 요청을 비동기 처리해서 서블릿 컨테이너의 부하를 줄이세요 

## 해결책 

* HTTP 요청을 동기적으로 처리하면 요청 처리 스레드가 블로킹되고 응답은 열린 상태로 씌어 질 준비를 합니다 . 일정한 작업 시간이 소요되는 호출이면
  이렇세 하는 편이 좋겠지만 스레드를 블러킹하지 않고 백그라운드에서 처리한 후 결과값을 유저에 돌려주는 게 효율적이다 

##  풀이

* 스프링 MVC 컨트롤의 핸들러 메서도는 여러 가지 반환형을 지원합니다 

DeferredResult  -- 나중에 다른 스레드가 생산할 비동기 결과

ListenableFuture<?> -- 나중에 다른 스레드가 생산할 비동기 결과 DeferredResult 대신 사용가능

CompletableStage<?> -- 나중에 다른 스레드가 생산할 비동기 결과 DeferredResult 대신 사용가능

CompletableFuture<?>

Callable<?>         -- 나중에 결과를 생산할(또는 예외를 던질)작업

ResponseBodyEmitter -- 여러 객체를 응답에 실어 클라이언트에 비동기로 전송할때 사용

SseEmitter          -- 서버 전송 이벤트를 비동시로 작송할때 사용 

StreamingResponseBody -- OutputStream을 비동기로 작성할때 사용 



* 비동기 처리 설정하기 

```java
package com.apress.springrecipes.court.config;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.task.AsyncTaskExecutor;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;
import org.springframework.web.servlet.config.annotation.AsyncSupportConfigurer; 
import org.springframework.web.servlet.config.annotation.WebMvcConfigurationSupport;

@Configuration
public class AsyncConfiguration extends WebMvcConfigurationSupport {
@Override
protected void configureAsyncSupport(AsyncSupportConfigurer configurer) {
        configurer.setDefaultTimeout(5000);
        configurer.setTaskExecutor(mvcTaskExecutor());
    }
@Bean
public ThreadPoolTaskExecutor mvcTaskExecutor() {
ThreadPoolTaskExecutor taskExecutor = new ThreadPoolTaskExecutor(); taskExecutor.setThreadGroupName("mvc-executor");
return taskExecutor;
} }


```

* 비동기 컨트롤러 작성하기 (Callable)

```java
package com.apress.springrecipes.court.web;
import com.apress.springrecipes.court.Delayer;
import com.apress.springrecipes.court.domain.Reservation;
import com.apress.springrecipes.court.service.ReservationService; import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping; import org.springframework.web.bind.annotation.RequestMapping; import org.springframework.web.bind.annotation.RequestParam;
import java.util.List;
import java.util.concurrent.Callable;
@Controller @RequestMapping("/reservationQuery") public class ReservationQueryController {
private final ReservationService reservationService;
public ReservationQueryController(ReservationService reservationService) { this.reservationService = reservationService;
    }
    @GetMapping
public void setupForm() {}
@PostMapping
public Callable<String> sumbitForm(@RequestParam("courtName") String courtName, Model model) {
return () -> {
List<Reservation> reservations = java.util.Collections.emptyList(); if (courtName != null) {
Delayer.randomDelay(); // Simulate a slow service
                reservations = reservationService.query(courtName);
            }
            model.addAttribute("reservations", reservations);
return "reservationQuery"; };
} }


```

* DeferredResult

```java

package com.apress.springrecipes.court.web;
import com.apress.springrecipes.court.Delayer;
import com.apress.springrecipes.court.domain.Reservation;
import com.apress.springrecipes.court.service.ReservationService;
import org.springframework.core.task.AsyncTaskExecutor; import org.springframework.core.task.TaskExecutor; import org.springframework.stereotype.Controller; import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping; import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.context.request.async.DeferredResult;
import java.util.List;
@Controller @RequestMapping("/reservationQuery") public class ReservationQueryController {
private final ReservationService reservationService; private final TaskExecutor taskExecutor;
public ReservationQueryController(ReservationService reservationService, AsyncTaskExecutor taskExecutor) {
this.reservationService = reservationService;
this.taskExecutor = taskExecutor; }
@GetMapping
public void setupForm() {}
@PostMapping
public DeferredResult<String> sumbitForm(@RequestParam("courtName") String courtName, Model model) {
final DeferredResult<String> result = new DeferredResult<>();
taskExecutor.execute(() -> {
List<Reservation> reservations = java.util.Collections.emptyList(); if (courtName != null) {
Delayer.randomDelay(); // Simulate a slow service
            reservations = reservationService.query(courtName);
        }
        model.addAttribute("reservations", reservations);
        result.setResult("reservationQuery");
    });
return result; }
}
```

* CompletableFuture

```java
package com.apress.springrecipes.court.web;
import com.apress.springrecipes.court.Delayer;
import com.apress.springrecipes.court.domain.Reservation;
import com.apress.springrecipes.court.service.ReservationService;
import org.springframework.core.task.TaskExecutor;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping; import org.springframework.web.bind.annotation.PostMapping; import org.springframework.web.bind.annotation.RequestMapping; import org.springframework.web.bind.annotation.RequestParam;
214
import java.util.List;
import java.util.concurrent.CompletableFuture;
@Controller @RequestMapping("/reservationQuery") public class ReservationQueryController {
private final ReservationService reservationService; private final TaskExecutor taskExecutor;
public ReservationQueryController(ReservationService reservationService, TaskExecutor taskExecutor) {
this.reservationService = reservationService;
this.taskExecutor = taskExecutor; }
@GetMapping
public void setupForm() {}
@PostMapping
public CompletableFuture<String> sumbitForm(@RequestParam("courtName") String courtName, Model model) {
return CompletableFuture.supplyAsync(() -> {
List<Reservation> reservations = java.util.Collections.emptyList(); if (courtName != null) {
Delayer.randomDelay(); // Simulate a slow service
                reservations = reservationService.query(courtName);
            }
            model.addAttribute("reservations", reservations);
return "reservationQuery"; }, taskExecutor);
} }


```

* ListenableFuture

```java
package com.apress.springrecipes.court.web;
import com.apress.springrecipes.court.Delayer;
import com.apress.springrecipes.court.domain.Reservation;
import com.apress.springrecipes.court.service.ReservationService; import org.springframework.core.task.AsyncListenableTaskExecutor; import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.util.concurrent.ListenableFuture; import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping; import org.springframework.web.bind.annotation.RequestMapping; import org.springframework.web.bind.annotation.RequestParam;
import java.util.List;
@Controller @RequestMapping("/reservationQuery") public class ReservationQueryController {
private final ReservationService reservationService; private final AsyncListenableTaskExecutor taskExecutor;
public ReservationQueryController(ReservationService reservationService, AsyncListenableTaskExecutor taskExecutor) {
this.reservationService = reservationService;
this.taskExecutor = taskExecutor; }
@GetMapping
public void setupForm() {}
@PostMapping
public ListenableFuture<String> sumbitForm(@RequestParam("courtName") String courtName, Model model) {
return taskExecutor.submitListenable(() -> {

List<Reservation> reservations = java.util.Collections.emptyList(); if (courtName != null) {
Delayer.randomDelay(); // Simulate a slow service
                reservations = reservationService.query(courtName);
            }
            model.addAttribute("reservations", reservations);
return "reservationQuery"; });
} }



```