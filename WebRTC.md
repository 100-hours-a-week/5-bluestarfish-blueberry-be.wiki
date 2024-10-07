## 🤔 What is WebRTC

![image](https://github.com/user-attachments/assets/52689f49-fe9d-45cf-bde1-79a08e959a2f)

**Web** **R**eal-**T**ime **C**ommunication이란,  
웹/앱에서 별다른 플러그인 없이 카메라, 마이크 등을 사용하여 실시간 커뮤니케이션을 제공해주는 기술입니다.

- Latency가 짧아서 실시간성이 높습니다.
- 별도의 플러그인이나 미디어 송출 관련 sw를 설치할 필요가 없습니다.
- 개발 진입장벽이 비교적 낮습니다.
- 비주류 브라우저나 최신 버전을 사용하지 않을 경우 WebRTC 기능을 사용할 수 없습니다.
- STUN/TURN 서버가 필요합니다.


<br><br><br>

## 🛠️ Ways to implement it

**요구사항**
- N 대 N 음성 및 화상 채팅
- 클라이언트 부하 ⬇
- 유저간의 방 구분

<br>

**채택방식**
- **S**elected **F**orwarding **U**nit 채택

<br>

**채택이유 & 구현상세**

- 위 3가지 요구사항 충족가능
- **kurento** 미디어 서버 사용가능
- 스프링 앱에서 시그널링 및 **kurento**와 통신
- STUN/TURN 역할을 위한 **coturn** 사용


<br><br><br>

## 🚀 Flow of WebRTC

#### 입장한 유저

<br>

```mermaid
sequenceDiagram
    participant New_User_Client as 클라이언트 (browser)
    participant Signaling_Server as 시그널링 서버 (Spring)

    New_User_Client ->> New_User_Client: 스터디 룸 입장
    New_User_Client ->> New_User_Client: 본인의 미디어 스트림 얻어서 렌더링
    New_User_Client ->> Signaling_Server: 웹소켓 커넥션 요청 
    New_User_Client ->> Signaling_Server: 웹소켓 joinRoom 메시지 전송
     
    
    Signaling_Server ->> Signaling_Server: 스터디 룸 조회 (없다면 생성 후 조회)
    Signaling_Server ->> Signaling_Server: 유저세션 생성 및 스터디 룸 입장 처리
    Signaling_Server ->> New_User_Client: existingParticipants 메시지 전송으로 현재 존재하는 참가자 이름 전달


    New_User_Client ->> New_User_Client: 참가자 클래스 생성
    New_User_Client ->> Signaling_Server: onIceCandidate 메시지 전송
    Signaling_Server ->> Signaling_Server: 본인 세션 조회하고 ice candidate 추가
    New_User_Client ->> New_User_Client: 이미 존재하는 유저들 클래스 생성
    New_User_Client ->> Signaling_Server: 각 참가자들 객체를 순회하면서 onIceCandidate 메시지 전송
    New_User_Client ->> Signaling_Server: 각 유저들에 대해서 offer 생성하고 receiveVideoFrom 메시지 전송

    Signaling_Server ->> New_User_Client: answer 생성해서 offer 보낸 유저에게 receiveVideoAnswer메시지 전송
    New_User_Client ->> New_User_Client: sdp 협상완료 및 연결완료
```

<br>

#### 이미 유저가 있던 방에 입장

```mermaid
sequenceDiagram
    participant New_User_Client as 클라이언트 (browser)
    participant Signaling_Server as 시그널링 서버 (Spring)
        
    Signaling_Server ->> New_User_Client: 새 참가자가 방에 존재하는 유저들에게 newParticipant 메시지 전송
    New_User_Client ->> Signaling_Server: receiveVideo 를 통해서 iceCandidate받고 sdp offer 전송
    Signaling_Server ->> New_User_Client: answer 받아서 협상완료 및 연결완료
```

<br>

#### 퇴장

```mermaid
sequenceDiagram
    participant New_User_Client as 클라이언트 (Browser)
    participant Signaling_Server as 시그널링 서버 (Spring)
        
    New_User_Client ->> Signaling_Server: receiveVideo 를 통해서 iceCandidate받고 sdp offer 전송
    Signaling_Server ->> Signaling_Server: - 해당 유저세션 찾아서 리소스 해제하고 방에서 제거
    
```


<br><br><br>