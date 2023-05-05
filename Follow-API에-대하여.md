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
