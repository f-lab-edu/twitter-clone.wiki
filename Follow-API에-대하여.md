### 회원가입 정책
1. username 중복여부 개별 확인(API)
2. email 중복여부 개별 확인(API)
3. 1번과 2번 완료 후 회원가입 폼 입력 후 제출


### 로그인 정책
- username/email 둘 중 하나 선택하여 비밀번호와 함께 로그인 가능
- username 중보


### 비로그인시 조회 가능 항목
(이외는 로그인/회원가입 폼 표시)
- 개별 트윗(GET /tweets/{tweetId}
- 특정 유저 타임라인(GET users/{userId})

