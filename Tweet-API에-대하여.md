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
