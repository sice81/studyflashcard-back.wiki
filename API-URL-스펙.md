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

## 1. 유저 카드팩 리스트 가져오기 - /users/{userId}/cardpacks [GET]

### Response Body (JSON)
```
[
{
"cardpackId": "35",
"cardpackCategoryId": "computer",
"cardpackName": "자바 제1장",
"createdDate": 1437883292946,
"ownerUserId": "fb-97427382738472",
"s3Key": "LCL/201507/d28764af-7363-43b3-bdc7-f7a876beb7ab"
}
]
```

## 1. 유저 학습행동집계 가져오기 - /users/{userId}/studyAct/statistics [GET]

메모라이즈 플레이어를 통해 얻은 맞음 클릭수(rightCnt), 틀림 클릭수(wrongCnt), 카드 후면 본 횟수(backViewCnt)를 일별로 집계한다. 통계된 데이터는 30분간 서버에서 캐시한다.
시작일과 종료일이 생략될 경우 최근 7일간을 자동으로 산정하여 응답한다.

### Request Param
```
startDate : 시작일 ('20150723')
endDate : 종료일 ('20150729')
date : 대상일 ('20150729') - type이 시간별일 때
type : hour시간별, day일별, month월별 생략시 일별 집계(현재 일별만 지원)
```

### Response Body (JSON)
```
[
  {"date" : "20150723", "wrongCnt": 1, "rightCnt": 2, "backViewCnt": 3},
  {"date" : "20150724", "wrongCnt": 1, "rightCnt": 2, "backViewCnt": 3},
  {"date" : "20150725", "wrongCnt": 1, "rightCnt": 2, "backViewCnt": 3},
  {"date" : "20150726", "wrongCnt": 1, "rightCnt": 2, "backViewCnt": 3},
  {"date" : "20150727", "wrongCnt": 1, "rightCnt": 2, "backViewCnt": 3},
  {"date" : "20150728", "wrongCnt": 1, "rightCnt": 2, "backViewCnt": 3},
  {"date" : "20150729", "wrongCnt": 5, "rightCnt": 10, "backViewCnt": 15}
]
```

## 1. 유저 학습상태 목록 가져오기 - /users/{userId}/studystatus [GET]

### Request Param
```
studyStatus : [IN_STUDY|END|COMPLETE] - 기본 IN_STUDY
```

### Response Body (JSON)
```
[
{
"cardpackId": 2,
"cardpackName": "자바 제7장 정리",
"rightCnt": 0,
"wrongs": 1,
"studyStatus": "[IN_STUDY|END|COMPLETE]"
}
]
```

## 1. 유저 카드팩 학습상태 가져오기 - /users/{userId}/cardpacks/{cardpackId}/studystatus [GET]

### Response Body (JSON)
```
{
"rights": ["d95a01a655205434", "49b8ffc61f5ba178"],
"wrongs": ["7dc372f43f71482e"], 
"current": "7dc372f43f71482e"
}
```

## 1. 카드팩 학습상태 저장 - /users/{userId}/cardpacks/{cardpackId}/studystatus [PUT]

### Request Body (JSON)
```
{
"rights": ["d95a01a655205434", "49b8ffc61f5ba178"],
"wrongs": ["7dc372f43f71482e"], 
"current": "7dc372f43f71482e"
}
```

## 1. 카드팩 정보 가져오기 - /cardpacks/{cardpackId} [GET]

### Response Body (JSON)
```
{
"cardpackName": "자바 제7장 오버라이드", // 카드팩명
"ownerUserId": "fb-1872812", // 소유유저ID
"cardCnt": 100, // 카드개수
"inStudyUserCnt": 12, // 학습중인 유저수
"completeStudyUserCnt": 10, // 학습완료한 유저수
"accessCd": "public" // 카드팩 공개코드
}
```

## 1. 카드팩 문서 정보 가져오기- /cardpacks/{cardpackId}/doc [GET]

### Response Body (JSON)
```
{
"docVer": "1.0",
"s3Url": "https://dev-geniusflashcard-doc...s3.amazonaws.com/..."
}
```