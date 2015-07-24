# auth - /api/auth

## 페이스북 인증 - /api/auth/facebook [POST]

페이스북 javascript api로 받은 값을 검증한다.

### Request Parameter

accessToken : 페이스북 엑세스 토큰

userId : 페이스북 유저 아이디

### Response Body (JSON)

result : 결과 (true/false)

accessToken : 액세스 토큰 (API)

userId : 유저 아이디 (API)