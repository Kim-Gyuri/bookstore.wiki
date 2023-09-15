- 회원가입
    - 회원 가입 성공했을 때
    - 회원 가입 실패했을 때 (중복된 아이디)
- 로그인
    - 로그인 성공했을 때
    - 로그인 실패했을 때 (잘못된 ID, PASSWORD 입력)
- 로그아웃
- 마이페이지 (개인정보 조회)

# ✅ 회원가입
### request-fields

Path | Type | Description
-- | -- | --
loginId | String | 로그인 아이디
password | String | 비밀번호
name | String | 이용자 이름
email | String | 이용자 이메일
city | String | 주소 도시
street | String | 주소 지역
zipcode | String | 주소 우편번호


<h2>1. 회원 가입 성공했을 때</h2>
<h3><strong>Example request</strong></h3>

```
POST http://localhost:8080/api/users
Content-Type: multipart/form-data;
Content-Length: 186081
Host: localhost:8080
Request Body { loginId: "test20", password: "test20!", name: "userAA", email: "test20@naver.com", city: "bucheon", street: "sosa", zipcode: "1234" }
```

### Example response
```
HTTP 201 Created
Content-Type: application/json
response body {"name":"userAA","email":"test20@naver.com","password":"test20!"}
```

## 2. 회원 가입 실패했을 때 (중복된 아이디)
### Example response
```
HTTP 409 Conflict
Content-Type: text/plain;charset=UTF-8
Content-Length: 39
Response Body : 이미 존재하는 아이디입니다.
```

# ✅ 로그인
### request-fields

Path | Type | Description
-- | -- | --
loginId | String | 로그인 아이디
password | String | 비밀번호


## 1. 로그인 성공했을 때
### Example request
```
POST /api/users/login
Content-Type: multipart/form-data
Content-Length: 282
Host: localhost:8080
Request Body : { loginId: "test20", password: "test20!"}
```

### Example response
```
HTTP 200 ok
Response Body :{"loginId":"test20","password":"test20!"}
```

## 2. 로그인 실패했을 때 (잘못된 ID, PASSWORD 입력)
### Example response
```
HTTP 404 Not Found
Content-Type : text/plain;charset=UTF-8
Content-Length : 59
Response Body : 아이디 또는 비밀번호가 일치하지 않습니다.
```

# ✅ 로그아웃
### Example request
```
POST /api/users/logout
```

### Example response
```
HTTP 200 OK
Response Body : {"success":true,"message":"logout success!"}
```


# ✅ 마이페이지
## 회원 정보 조회
### Example request
```
GET /api/users/info
Content-Type: multipart/form-data
Content-Length: 167
Host: localhost:8080
Request Body : { loginId: "test2"}
```

### Example response
```
HTTP 200 ok
Content-Type: application/json
Response Body : {"email":"nana10@naver.com","name":"userB","city":"진주","income":0}
```
