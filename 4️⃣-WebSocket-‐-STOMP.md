### Overview
+ WebSocket
  + 하나의 TCP 접속에 Full Duplex 채널을 제공하는 컴퓨터 통신 프로토콜 (ws, wss)   
  + OSI 7Layer에 위치해 있으며 4Layer의 TCP에 의존
  + WebSocket handshaking으로 HTTP upgrade header를 사용하여 HTTP 프로토콜에서 websocket 프로토콜로 변경

+ STOMP(Simple Text Oriented Messaging Protocol)
  + WebSocket 위에서 동작하는 프로토콜
  + client와 server가 주고받을 메시지의 유형, 형식, 내용들을 정의
  + WebSocket 통신을 더 쉽게 관리하고, 메시지 전달의 규칙을 정립

### Technology Adoption 
+ project 요구 사항
  + Real-Time Networking
  + Text Networking

**기술 채택 이유**
1. WebSocket으로 실시간 통신 구현
  + 채팅은 실시간 통신이 필수이므로, 양방향 실시간 연결을 지원하는 WebSocket 선택
2. STOMP로 메시지 관리 간편화
  + WebSocket은 메시지 형식에 대한 명확한 규칙이 없기 때문에, 이를 보완하기 위해 STOMP 선택
  + Spring에서 STOMP를 지원해주기에 고드 작성이 간편하고 유지보수성이 높음
3. Subscribe/Publish 모델로 채팅방 구분 편리

### Implementation Flow
<img width="701" alt="image" src="https://github.com/user-attachments/assets/c17f91d4-b667-4898-823f-ceeb2f35b749">

### Installation & Configuration
```build.gradle
implementation 'org.springframework.boot:spring-boot-starter-websocket'
implementation 'org.webjars:sockjs-client:1.5.1'
implementation 'org.webjars:stomp-websocket:2.3.3'
```

### Handler & Endpoint Configuration
```java
@Override
    public void registerStompEndpoints(StompEndpointRegistry registry) { //websocket 서버에 연결하는 websocket endpoint
        registry.addEndpoint(wsChatConnection).setAllowedOrigins(frontendServerIp) 
                .withSockJS();
    }

@Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker(subscribe); //subscribe
        registry.setApplicationDestinationPrefixes(publish); //message-handling methods로 라우팅
    }
```


