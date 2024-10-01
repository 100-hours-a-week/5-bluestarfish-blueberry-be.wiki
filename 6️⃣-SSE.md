### Overview
+ SSE(Server-Sent Events)
  + HTTP 
  + 웹페이지의 요청 없이도 언제든지 server가 새로운 데이터를 보냄


### Technology Adoption 
+ project 요구 사항
  + 

**기술 채택 이유**
1. 

### Implementation Flow
<div>
  <img src="https://github.com/user-attachments/assets/d8cb0f85-915e-43db-b597-5b5f4101626e" width="572" alt="image1"/>
  <br>
  <img src="https://github.com/user-attachments/assets/96e5b26f-7533-42ad-9069-f419721f35d4" width="605" alt="image2"/>
</div>

### Installation & Configuration
```application.yml
  jpa:
    open-in-view: false
```

### Handler & Endpoint Configuration
```java
/notifications/subscribe/{userId} // subscribe request
```