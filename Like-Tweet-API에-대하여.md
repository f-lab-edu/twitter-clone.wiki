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
