# 인증관련

API를 요청할 때에 parameter 'accessToken' 또는 header 'x-session-token'에 발급받은 액세스토큰을 같이 전송해야 한다.
액세스토큰이 만료된 경우 status 401(Unauthorized)을 리턴한다. 
(추후 토큰 탈취를 대비해 발급자 IP와 요청자 IP를 비교하는 로직도 추가할 예정 **TODO**)

# AUTH - /api/auth

## 1. 페이스북 인증 - /api/auth/facebook [POST]

페이스북 javascript api로 받은 값을 검증한다.

### Request Parameter

```
accessToken : 페이스북 엑세스 토큰
userId : 페이스북 유저 아이디
```

### Response Body (JSON)


```
result : 결과 (true/false)
accessToken : 액세스 토큰 (API)
userId : 유저 아이디 (API)
```



# APP - /api/app/v1

## 1. 카드 생성 - /users/{userId}/cardpacks [POST]

### Request Body (JSON)

```
cardpackName : 카드팩명
docData : 문서 데이터 (JSON 문자열)
```

### Response Status

201 : Created (생성됨)

### Response Body (JSON)

```
cardpackId : 카드팩ID
```

## 1. 카드팩 리스트 가져오기 - /users/{userId}/cardpacks [GET]

### Response Body (JSON)
```
[
{
"cardpackName": "name",
  "cards": [
    "front": "<h1>문제?</h1>",
    "back": "<p>답</p>"
  ]
}
]
```

## 1. 카드 팩 정보 가져오기- /users/{userId}/cardpacks/{cardpackId} [GET]

### Response Body (JSON)
```
{
"cardpackName": "name",
  "cards": [
    "front": "<h1>문제?</h1>",
    "back": "<p>답</p>"
  ]
}
```