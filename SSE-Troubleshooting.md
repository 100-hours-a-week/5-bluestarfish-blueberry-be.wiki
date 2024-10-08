### Issue
**connection 고갈 문제** 
+ 로그인 즉시 SSE 구독 요청 
+ hikariCP에서 connection pool 크기는 10개
+ SSE 구독 요청 메서드에는 데이터베이스 접근 코드가 없지만, class 단위에 @Transactional 적용되어 있어 class 내 모든 메서드에서 트랜잭션 실행 시 connection을 가져오게 됨
+ 구독 메서드에는 이벤트를 리슨하는 메서드를 내부에서 호출하므로, stateful한 HTTP연결이 완성되면서 connection이 반납되지 않음
+ 10개의 connection이 모두 소진되었을 때 추가 요청이 timeout됨   

```
2024-09-23T12:36:24.550+09:00 ERROR 28787 --- [blueberry] [nio-8080-exec-2] o.h.engine.jdbc.spi.SqlExceptionHelper   : HikariPool-1 - Connection is not available, request timed out after 30008ms (total=10, active=10, idle=0, waiting=0)
2024-09-23T12:36:24.559+09:00 ERROR 28787 --- [blueberry] [nio-8080-exec-2] o.a.c.c.C.[.[.[/].[dispatcherServlet]    : Servlet.service() for servlet [dispatcherServlet] in context with path [] threw exception [Request processing failed: org.springframework.transaction.CannotCreateTransactionException: Could not open JPA EntityManager for transaction] with root cause

java.sql.SQLTransientConnectionException: HikariPool-1 - Connection is not available, request timed out after 30008ms (total=10, active=10, idle=0, waiting=0)
```

### Environment 
OS : Amazon EC2    
Framework : Spring Boot    
ORM : JPA   
Database : MySQL           

### Troubleshooting & Result
1. connection pool size up -> 프로젝트의 규모가 계속 커지게 된다면 임시 방편일뿐
2. **open-in-view 값을 false로 설정** (default는 true)
>   + OSIV가 true 일 경우 사용자에게 응답 또는 view가 렌더링 될 때까지 영속성 컨텍스트 유지(connection을 계속 가지고 있음)
>   + OSIV가 false 일 경우 트랜잭션이 끝나면 영속성 컨텍스트가 닫힘(connection 반납)

```application.yml
jpa:
   open-in-view: false
```

### References
