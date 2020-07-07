** api 명세서 wiki 작성 예시

### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST   | /user/singin | 로그인 |
| POST   | /user/singup | 회원가입 |
| GET    | /main/recommendation | 메인 뷰 추천(8개) |
| GET    | /main/detail/:bookstoreId | 메인 뷰 자세히|
| GET    | /main/map/:location | 지역별 조회 |
| GET    | /main/interest | 관심 책방 조회 |
| PUT    | /main/interest/:bookstoreIdx | 북마크 업데이트 |
| GET    | /main/mypage | 내 프로필 정보 |
| GET    | /main/mypage/review | 후기 조회 |
| POST   | /main/detail/review | 후기 작성 |
| GET    | /main/search/:keyword | 검색 |
| GET    | /main/recent | 최근 본 책방 조회 | 






### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body

```json
{
  "id": "gngsn",
  "password": "qwerty",
  "name": "gyeongseon",
  "email": "rudts4540@gmail.com",
  "phone": "000-0000-0000"
}
```
* id : 사용자 아이디
* password : 사용자 비밀번호
* name : 사용자 이름
* email : 사용자 이메일
* phone : 사용자 핸드폰 번호


#### ㅤ
## Response

### < Success >
```json
{
    "status": 204,
    "message": "회원가입 성공"
}
```

#### ㅤ
### < Fail >

- 아이디 중복

```json
{
    "status": 200,
    "message": "존재하는 ID 입니다."
}
```


- 데이터 누락 
```json
{
    "status": 400,
    "message": "필요한 값이 없습니다. phone"

}
```
### ㅤ
### ㅤ