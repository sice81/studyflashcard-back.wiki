# auth - /api/auth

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