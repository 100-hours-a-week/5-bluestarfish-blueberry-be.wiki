### Overview
+ SSE(Server-Sent Events)
  + HTTP의 persistent connections을 기반으로하는 표준 기술
  + 서버와 한번 연결을 맺고나면 일정 시간동안 서버에서 변경이 발생할 때마다 데이터를 전송
  + Automatic reconnection

### Technology Adoption 
**project 요구 사항**
+ 댓글 멘션 알림
+ 친구 요청 알림
+ 스터디룸 초대 알림

**기술 채택 이유**
> 알림 기능을 구현하기 위한 방식은 총 4가지 고려   
>    > 1.Short Polling&nbsp;&nbsp;  2.Long Polling&nbsp;&nbsp;  3.SSE&nbsp;&nbsp;  4.WebSocket&nbsp;&nbsp;      
>    >    > Short Polling, Long Polling 이 두가지는 실시간에 적합하지 않음   
>    >    > SSE, WebSocket 이 두가지를 비교하기로 결정

1. 알림 기능
+ 채팅처럼 완전한 실시간 소통이 필요한 것이 아니기 때문에, WebSocket처럼 상시 연결이 유지될 필요 없기에 SSE 선택
2. 서버 부하
+ SSE는 server에서 client로 Simplex만 지원하므로 상대적으로 간단
+ 연결이 끊어지면 자동으로 재연결을 시도하기 때문에 네트워크 상태에 유연하게 대처
+ 재연결시 overhead는 크지 않아서 서버 부하가 상대적으로 적음

### Implementation Flow
<div>
  <img src="https://github.com/user-attachments/assets/d8cb0f85-915e-43db-b597-5b5f4101626e" width="572" alt="image1"/>
  <br>
  <img src="https://github.com/user-attachments/assets/96e5b26f-7533-42ad-9069-f419721f35d4" width="605" alt="image2"/>
</div>

### Installation & Configuration
```application.yml
  jpa:
    open-in-view: false   //setting for connection issue
```

### Handler & Endpoint Configuration
```java
/notifications/subscribe/{userId} // subscribe request
```