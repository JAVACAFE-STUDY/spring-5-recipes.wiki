# [레시피 2-23] 스프링 TaskExecutor로 동시성 적용하기

## 과제
* 스레드 기반의 동시성 프로그램을 스프링으로 개발하고 싶은데, 이렇다 할 표준 가이드가 없어서 어떻게 접근해야 좋을지 모르겠습니다.

## 해결책
* 스프링 TaskExecutor (작업 실행기) 추상체가 정답입니다. TaskExceutor는 기본 자바의 Executor, CommonJ의 WorkManager 등 다양한 구현체를 제공하며 필요하면 커스텀 구현체를 만들어 쓸수도 있습니다.

## 풀이

```java
public class DemonstrationRunnable implements Runnable {
    public void run() {
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println(Thread.currentThread().getName());
        System.out.printf("Hello at %s \n", new Date());
    }
}
```
* 자바에서는 Thread 객체를 이용해서 간단하세 스레드를 생성 할 수 있습니다.

```java
public class ExecutorsDemo {

    public static void main(String[] args) throws Throwable {
        Runnable task = new DemonstrationRunnable();

        // will create a pool of threads and attempt to
        // reuse previously created ones if possible
        ExecutorService cachedThreadPoolExecutorService = Executors
                .newCachedThreadPool();
        if (cachedThreadPoolExecutorService.submit(task).get() == null)
            System.out.printf("The cachedThreadPoolExecutorService "
                    + "has succeeded at %s \n", new Date());

        // limits how many new threads are created, queueing the rest
        ExecutorService fixedThreadPool = Executors.newFixedThreadPool(100);
        if (fixedThreadPool.submit(task).get() == null)
            System.out.printf("The fixedThreadPool has " +
                            "succeeded at %s \n",
                    new Date());

        // doesn't use more than one thread at a time
        ExecutorService singleThreadExecutorService = Executors
                .newSingleThreadExecutor();
        if (singleThreadExecutorService.submit(task).get() == null)
            System.out.printf("The singleThreadExecutorService "
                    + "has succeeded at %s \n", new Date());

        // support sending a job with a known result
        ExecutorService es = Executors.newCachedThreadPool();
        if (es.submit(task, Boolean.TRUE).get().equals(Boolean.TRUE))
            System.out.println("Job has finished!");

        // mimic TimerTask
        ScheduledExecutorService scheduledThreadExecutorService = Executors
                .newScheduledThreadPool(10);
        if (scheduledThreadExecutorService.schedule(
                task, 30, TimeUnit.SECONDS).get() == null)
            System.out.printf("The scheduledThreadExecutorService "
                    + "has succeeded at %s \n", new Date());


        // this doesn't stop until it encounters
        // an exception or its cancel()ed
        scheduledThreadExecutorService.scheduleAtFixedRate(task, 0, 5,
                TimeUnit.SECONDS);

    }
}
```
* 스레드 관리 기능이 강화된 ExecutorService는 스레드에 이벤트를 이르켜 메시지를 제공합니다.
