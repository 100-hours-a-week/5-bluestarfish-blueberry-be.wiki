해당 페이지에서는 각 도메인 별 API에 대한 설명을 작성한다.

차례는 다음과 같다.
  
**1. User**  
**2. Auth**  
**3. Room**  
**4. Post**  
**5. Chat**  
**6. Notification**  
  
  
각 도메인 별 내용의 구성은 다음과 같다.
  
1. API 개요 (Overview)
2. 엔드포인트 (API EndPoints)
3. 요청 및 응답 (Request & Response)
4. 인증 및 권한 (Authentication & Authorization)
5. 에러 처리 (Error Handling)
6. 테스트 케이스 (Test Case)
7. 성능 및 최적화 (Performance & Optimization)
8. 추가 설명 (Additional Features)

---


# User API
## 1. API 개요 (Overview)
User API는 사용자 계정 관리를 담당하는 API이다.   
회원가입, 로그인, 사용자 정보 조회 및 수정, 계정 삭제 등의 기능을 한다. 

## 2. 엔드포인트 (API Endpoints)
### 유저 정보 조회
- 기능 : 유저의 요청을 통해서 받은 인증 쿠키를 통해 유저 본인의 정보를 반환하는 api.  
- Method : `GET`
- URL : `/api/v1/users/whoami`.  
- Request : 따로 요청시 데이터가 필요하지 않음.  
- Response
``` json
// 200 OK
{
	"data": {  
		"id": 1,  
		"email" : "example@gmail.com",
		"nickname" : "ian",  
		"profile_image" : "s3 url",  
		"createdAt" : ""  
		}  
}
```


### 회원가입
- 기능 : 유저가 입력한 폼 데이터로 회원가입을 요청
- Method : `POST`
- URL : `/api/v1/users`
- Request
``` json
{
	"email" : "jms0538@naver.com",
	"nickname" : "ian",
	"password" : "asdasdasd"
}
```
- Response : `null`

### 유저 목록 검색 조회
- 기능 : 닉네임으로 유저를 검색한다.
- Method : `GET`
- URL : `/api/v1/user`
- Request : 
  - Query Parameter   
    `?keyword=ian`
- Response  
``` json
// 200 OK
{
	"data": [
			{
					"id": 1,
					"profileImage" : "s3 url",
					"nickname" : "ian",
					"time" : "00:00:00",  // 오늘 기준 어제 공부시간
					"isFriend" : false
			},
			{
					"id": 2,
					"profileImage" : "s3 url",
					"nickname" : "iann",
					"time" : "00:00:00",  
					"isFriend" : true
			},
			{
					"id": 3,
					"profileImage" : "s3 url",
					"nickname" : "iann",
					"time" : "00:00:00",  
					"isFriend" : false
			}
	]
}

404 Not Found
{
	"message" : "No user with the nickname {input} was Found"
}
```  

### 회원 정보 조회
- 기능 : Path variable로 전달한 유저 아이디에 해당하는 유저 정보를 응답
- Method : `GET`
- URL : `/api/v1/users/{userId}`
- Request : `null`
- Response
``` json
// 200 OK
{
	"data" :
			{
				"id" : 1,
				"email" : "jms0538@naver.com",
				"nickname" : "ian",
				"profileImage" : "s3 url",
				"createdAt" : "2024-08-12 00:00:00"
				"authType" : "LOCAL" 
			}
}

// 404 Not Found
{
	"message" : "A user with {userId} not found"
}
```

### 회원 정보 수정
- 기능 : Path variable로 전달한 유저의 데이터를 수정
- Method : `PATCH`
- URL : `/api/v1/users/{userId}
- Request
  - 프론트 멀티파트 전송 예시
  ```jsx
  const formData = new FormData();
  formData.append('nickname', nicknameInput.value);
  formData.append('password', passwordInput.value);

  if (profileImage.files.length > 0) {
      formData.append('profile-image', profileImage.files[0]);
  } else {
      formData.append('profile-image', null); 
  }

  const data = {
      method: 'PATCH',
      body: formData, 
      credentials: 'include',
  }

  await fetch(`${BACKEND_IP_PORT}/users/${userId}`, data)
  ```  
  - body
  ``` json
  multipart/form-data
  ```
- Response
  ``` json
  // 204 No Content
  null
  
  // 404 Not Found
  {
  	"message" : "A user with {userId} not found"
  }
  ```

### 회원 탈퇴
- 기능 : Path Variable로 전달한 유저 삭제
- Method : `DELETE`
- URL : `/api/v1/users/{userId}
- Request : `null`
- Response
  ``` json
  // 204 No Content
  null

  404 Not Found
  {
  	"message" : "A user with {userId} not found"
  }
  ```

### 유저 랭킹 조회
- 기능
- URL
- Request
- Response

### 닉네임 중복 검사
- 기능
- URL
- Request
- Response

### 비밀번호 재설정
- 기능
- URL
- Request
- Response

### 유저 하루 공부 시간 조회
- 기능
- URL
- Request
- Response

### 유저 하루 공부 시간 업데이트
- 기능
- URL
- Request
- Response

### 유저 마이페이지 차트 데이터 요청
- 기능
- URL
- Request
- Response





# Auth API

# Room API

# Post API

# Chat API

# Notification API