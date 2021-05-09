### Auth

|api 구분|http method|url|설명|
|---------|---|-------|------|
|로그인|post| /auth/sign-in |request body의 social, normal, apple 인증 type을 받아 분기처리|
|사용자 로그아웃|get| /auth/sign-out|

### User

|api 구분|http method|url|설명|
|---------|---|-------|------|
|회원가입|post| /users|
|회원탈퇴|delete| /users|
|사용자 아이디 가입 확인|get| /users/check?id=ganghee123|
|사용자 정보 확인|get| /users?id=ganghee123|
|사용자 정보 변경|put| /users |request body의 name, image, password, password-temp type으로 구분|


### Plogging
|api 구분|http method|url|설명|
|----|---|----|------|
|산책 이력조회|get|/ploggings?user_id=xowns1234| 기존 path 방식에서 queryString 방식으로 변경|
|산책 등록|post|/ploggings|
|산책 이력삭제|delete|/ploggings|
|산책점수 계산하기|post|/calc-plogging-score|

### Ranking
|api 구분|http method|url|설명|
|----|---|----|------|
|전체 랭킹 가져오기|get|/ranks/{rank_id}| rank_id -> weekly, monthly|
|유저 랭킹 가져오기|get|/ranks?user_id=xowns1234
   

response 형식
  - rc : Custom rcCode 정의 필요
  - rc : response message
  - meta : data에 대한 설명이 필요할 때 작성, 없으면 빈 객체
  - data : response data
    - 값이 여러개일 경우(getMany) JSonArray로 return
    - 값이 1개일 경우(getOne) JsonObject로 return
```
 { 
         rc: 200
         rcmsg : response 메시지
         meta : {
   	페이징 정보 or result에 대한 정보
         }
         data : [
             { ...
             },
             { ...
            }
        ]
   } 
   ```

