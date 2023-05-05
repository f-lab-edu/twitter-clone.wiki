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
