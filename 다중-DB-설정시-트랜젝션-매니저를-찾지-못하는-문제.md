```
  datasource:
    product_command:
      driver-class-name: com.mysql.cj.jdbc.Driver
      url: jdbc:mysql://localhost:5433/product-command-db
      username: root
      password: 1234

    product_query:
      driver-class-name: com.mysql.cj.jdbc.Driver
      url: jdbc:mysql://localhost:15433/product-query-db
      username: root
      password: 1234
```

```
2025-12-02T14:17:31.063+09:00 ERROR 10253 --- [product-service] [io-18090-exec-1] o.a.c.c.C.[.[.[/].[dispatcherServlet]    
: Servlet.service() for servlet [dispatcherServlet] in context with path [] threw exception [Request processing failed: 
org.springframework.beans.factory.NoUniqueBeanDefinitionException: No qualifying bean of type 
'org.springframework.transaction.TransactionManager' available: expected single matching bean but found 2: 
commandTransactionManager,queryTransactionManager] with root cause
```

다중 DB 설정했더니 트랜젝션 매니저를 정하지 못하는 문제 발생

<img width="680" height="344" alt="스크린샷 2025-12-02 오후 2 54 13" src="https://github.com/user-attachments/assets/b9ca6d0c-646c-4994-9c54-af5b9ebc5402" />
