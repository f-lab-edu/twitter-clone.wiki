# User API

<br></br>

## 목차
1. [User API 전체 목록](#User-API-전체-목록)
2. [회원가입](#회원가입)
3. [로그인](#로그인)
4. [유저 프로필](#유저-프로필)
5. [기타](기타)

<br></br>

---
## User API 전체 목록
|no.|method|api url|description|
|---|---|---|---|
|1|POST|/users/new|회원가입|
|2|POST|/users/signin|로그인|
|3|POST|/users/signout|로그아웃|
|4|GET|/users/{id}/profile|유저 프로필 조회|
|5|PUT|/users/{id}/profile|유저 프로필 수정|


<br></br>

---
## 회원가입
- `POST /users/new` : 회원가입 하기


<br></br>

---
## 로그인
- `POST /users/signin` : 로그인 하기

- `POST /users/singout` : 로그아웃 하기

<br></br>

---
## 유저 프로필
- `GET /users/{id}/profile` : 유저 프로필 조회
  - 유저 페이지 하위 API
    - 유저 페이지 = 유저 프로필 + 유저 트윗 목록

- `PUT /users/{id}/profile` : 유저 프로필 수정

<br></br>

---
## 기타

- 




<br></br>

# Tweet API

<br></br>

## 목차
1. [Tweet API 전체 목록](#Tweet-API-전체-목록)
2. [타임라인 불러오기](#타임라인-불러오기)
3. [트윗 상세내용 불러오기](#트윗-상세내용-불러오기)
4. [트윗 하기](#트윗-하기)
5. [트윗 삭제하기](#트윗-삭제하기)
6. [유저 관련 트윗 불러오기](#유저-관련-트윗-불러오기)
7. [기타](기타)

<br></br>

---
## Tweet API 전체 목록
|no.|method|api url|description|
|---|---|---|---|
|1|GET|/tweets/timeline|타임라인 트윗 목록 조회|
|2|GET|/tweets/{id}|특정 트윗 상세내용 조회|
|3|POST|/tweets|새 트윗 생성|
|4|DELETE|/tweets/{id}|특정 트윗 삭제|
|5|GET|/tweets/users/{userId}|특정 유저 트윗 목록 조회|
|6|GET|/tweets/users/{userId}/likes|특정 유저가 좋아요를 표시한 트윗 목록 조회|

<br></br>

---
## 타임라인 트윗 불러오기
- `GET /tweets/timeline` : 타임라인의 트윗 목록을 조회하는 기능 제공

<br></br>

---
## 트윗 상세내용 불러오기
- `GET /tweets/{id}` : 특정 트윗의 상세내용을 조회하는 기능 제공

<br></br>

---
## 트윗 하기
- `POST /tweets` : 새로운 트윗을 생성하는 기능 제공

<br></br>

---
## 트윗 삭제하기
- `DELETE /tweets/{id}` : 특정 트윗을 삭제하는 기능 제공

<br></br>

---
## 유저 관련 트윗 불러오기
- `GET /users/{userId}/tweets` : 특정 유저의 트윗 목록을 조회하는 기능 제공

- `GET /users/{userId}/like/tweets` : 특정 유저의 좋아요 표시 트윗 목록을 조회하는 기능 제공

<br></br>

---
## 기타

- 트윗에 좋아요를 표현하는 기능, 특정 트윗에 좋아요를 표시한 유저 목록을 조회하는 기능은 'Like API에 대하여' 위키 페이지를 참고
- (예정)향후 [Tweet API 전체 목록](#Tweet-API-전체-목록)을 응용해 search parameter(키워드, 유저이름, 해시태그 등)를 넣어 search 기능 추가 예정

<br></br>



# Like-tweet API

<br></br>

## 목차
1. [Like-tweet API 전체 목록](#Like-tweet-API-전체-목록)
2. [좋아요 표현하기](#좋아요-표현하기)
3. [좋아요 표현 유저 목록 조회](좋아요-표현-유저-목록-조회)
3. [기타](기타)

<br></br>

---
## Like-tweet API 전체 목록
|no.|method|api url|description|
|---|---|---|---|
|1|POST|/tweets/{tweetId}/like|특정 트윗에 좋아요 표현하기|
|2|POST|/tweets/{tweetId}/unlike|특정 트윗에 대한 좋아요 취소하기|
|3|GET|/tweets/{tweetId}/likes|특정 트윗에 좋아요를 표현한 유저 목록 조회|

<br></br>

---
## 좋아요 표현하기
- `POST /tweets/{tweetId}/like` : 특정 트윗에 좋아요를 표현한다

- `POST /tweets/{tweetId}/unlike` : 특정 트윗에 대한 좋아요를 취소한다

<br></br>

---
## 좋아요 표현 유저 목록 조회
- `GET /tweets/{tweetId}/likes` : 특정 트윗에 좋아요를 표현한 유저 목록을 불러온다

<br></br>


---

## 기타

- 특정 유저가 좋아요를 표시한 트윗 목록을 불러오는 기능은 'Tweet API에 대하여' 위키 페이지를 참고
- 추가 구현 필요 사항
  - 좋아요 수 반환
  - 

<br></br>



# Follow API

<br></br>

## 목차
1. [Follow API 전체 목록](#Follow-API-전체-목록)
2. [팔로우 하기](#팔로우-하기)
3. [팔로우 유저 목록 불러오기](#팔로우-유저-목록-불러오기)
4. [기타](기타)

<br></br>

---
## Follow API 전체 목록
|no.|method|api url|description|
|---|---|---|---|
|1|POST|/users/{userId}/follow|특정 유저 팔로우 하기|
|2|POST|/users/{userId}/unfollow|특정 유저 팔로우 취소하기|
|3|GET|/users/{userId}/following|내가 팔로우하는 유저 목록 불러오기|
|4|GET|/users/{userId}/followed|나를 팔로우하는 유저 목록 불러오기|

<br></br>

---
## 팔로우 하기
- `POST /users/{userId}/follow` : 특정 유저를 팔로우한다

- `POST /users/{userId}/unfollow` : 특정 유저에 대한 팔로우를 취소한다

<br></br>

---
## 팔로우 유저 목록 불러오기
- `GET /users/{userId}/following` 내가 팔로우하는 유저 목록 불러온다

- `GET /users/{userId}/followed` 나를 팔로우하는 유저 목록을 불러온다

<br></br>

---
## 기타

- 

<br></br>
