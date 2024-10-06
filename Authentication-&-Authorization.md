## 🤔 Necessity

- 서비스 내에서 필요한 **회원관리 기능**
- 비회원과는 달리, 회원 혹은 특정 유저만 사용할 수 있는 **인증-인가적용 API**








<br><br><br><br><br>

## 🛠️ Selected Tech

**Cookie & JWT**

```
JWT(JSON Web Token)는 클라이언트 측에서 상태 정보를 관리합니다. 
서버는 JWT를 발급하고 클라이언트는 쿠키형태로 이를 저장하여 이후 요청에 포함시켜 서버에 전송합니다.
```

- 서버 부하 X
    - 세션 기반 인증과는 다르게, 서버에 저장할 필요가 없어 서버의 부하를 줄일 수 있음
    <br>
- 스케일링 용이성
    - 정보를 공유할 필요가 없음
    - OAuth2와 같은 인증 표준과 통합
    <br>
- 보안
    - 서명이 포함되어 있어 변조 방지가능
    - 만료시간 설정가능





<br><br><br><br><br>








## 📃 Details

### Process to issue JWT

```mermaid
flowchart LR
  A[Login] --로그인 성공--> 
  B(Access Token - 쿠키
  Refresh Token - DB
  발급)

  A[로그인 시도] --로그인 실패--> A

  B --로그아웃--> F[Access Token 쿠키 폐기
  Refresh Token 삭제] ----> A

  B --API 호출--> C[JWT Filter] 
  --인증 실패--> A

  C --인증 성공--> D[API 호출 성공]

```

1. 회원가입했던 계정으로 로그인을 시도합니다.

    1-1. 유효한 계정이라면, 클라이언트에게 쿠키에 담긴 Access Token을 발급하고 서버에는 해당 인증 유저의 Refresh Token이 DB에 저장됩니다.

    1-2. 유효한 계정이 아니라면 인증 실패하고 1로 돌아갑니다.

<br>

2. 인증이 필요한 API 호출했을 때, JWT Filter를 통해서 유효한 토큰인지 검사를 진행합니다.

    2-1. 유효한 토큰이라면, 정상적으로 API가 호출됩니다. 

    2-2. 유효하지 않은 토큰이라면 401 상태코드와 함께 1로 돌아갑니다.




<br><br><br>

### Process to reissue JWT

```mermaid
flowchart LR
  
  
  A(Access Token - 쿠키
  Refresh Token - DB
  소유)

  A --API 호출--> B[JWT Filter 에서
  Access Token 
  검사] 
  
  B --Access Token 만료--> C[Refresh Token 검사]
  B --Access Token 유효--> F[API 호출 성공]

  C --Refresh Token 유효--> D[Access Token 및 Refresh Token 재발급
  API 호출 성공]
  C --Refresh Token 만료--> G[유저 로그아웃]
```

- 최초 인증이 성공한 상태에서, 인증이 필요한 API를 호출합니다.

    1-1. Access Token이 유효하다면, API가 정상적으로 호출됩니다.

    1-2. Access Token이 만료되었다면, 해당 유저의 Refresh Token을 검사합니다.


<br>

- Access Token이 만료돼서 Refresh Token을 조회헀을 경우, 

    1-1. Refresh Token이 유효하다면, Access Token과 Refresh Token을 재발급하고 API를 정상적으로 호출합니다.
    
    1-2. Refresh Token이 유효하지 않다면, 해당 유저를 로그아웃 시키기위해 Access token이 담긴 쿠키를 만료시키고 Refresh Token을 폐기합니다.


<br><br><br><br><br>