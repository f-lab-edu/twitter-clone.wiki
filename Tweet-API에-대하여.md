# Tweet API

<br></br>

## 목차
1. [Tweet API 전체 목록](#Tweet-API-전체-목록)
2. [타임라인 불러오기](#타임라인-불러오기)
3. [트윗 상세내용 불러오기](#트윗-상세내용-불러오기)
4. [트윗 하기](#트윗-하기)
5. [트윗 삭제하기](#트윗-삭제하기)
6. [트윗에 좋아요 표현하기](#트윗에-좋아요-표현하기)
7. [유저 연관 트윗 불러오기](#유저-연관-트윗-불러오기)
8. [기타](기타)

<br></br>

---
## Tweet API 전체 목록
|no.|method|api url|description|
|---|---|---|---|
|1|GET|/tweets/timeline|타임라인 트윗 목록 불러오기|
|2|GET|/tweets/{id}|특정 트윗 상세내용 불러오기|
|3|POST|/tweets|새 트윗 생성|
|4|DELETE|/tweets/{id}|특정 트윗 삭제|
|5|POST|/tweets/{id}/like|특정 트윗에 좋아요 표현|
|6|POST|/tweets/{id}/unlike|특정 트윗 좋아요 표현 취소|
|7|GET|/tweets/users/{userId}|특정 유저 트윗 목록 불러오기|
|8|GET|/tweets/users/{userId}/like|특정 유저가 좋아요를 표현한 트윗 목록 불러오기|

<br></br>

---
## 타임라인 트윗 불러오기
`GET /tweets/timeline` : 타임라인의 트윗 목록을 불러온다

<br></br>

---
## 트윗 상세내용 불러오기
`GET /tweets/{id}` : 특정 트윗의 상세내용을 불러온다

<br></br>

---
## 트윗 하기
`POST /tweets` : 새로운 트윗을 만든다

<br></br>

---
## 트윗 삭제하기
`DELETE /tweets/{id}` : 특정 트윗을 삭제한다

<br></br>

---
## 트윗에 좋아요 표현하기
`POST /tweets/{id}/like` : 특정 트윗에 좋아요를 표현한다

`POST /tweets/{id}/unlike` : 특정 트윗에 좋아요 표현을 취소한다

<br></br>

---
## 유저 연관 트윗 불러오기
`GET /tweets/users/{userId}` : 특정 유저의 트윗 목록을 불러온다

`GET /tweets/users/{userId}/like` : 특정 유저가 좋아요를 표현한 트윗 목록을 불러온다

<br></br>

---
## 기타

- 이후 [Tweet API 전체 목록](#Tweet-API-전체-목록)을 응용해 search parameter(키워드, 유저이름, 해시태그 등)를 넣어 search 기능을 추가할 수 있다.

<br></br>
