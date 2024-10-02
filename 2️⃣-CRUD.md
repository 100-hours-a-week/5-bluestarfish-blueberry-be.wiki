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
- URL : `/api/v1/users/whoami`.  
- Request : 따로 요청시 데이터가 필요하지 않음.  
- Response : 
``` json
// 200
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




# Auth API

# Room API

# Post API

# Chat API

# Notification API