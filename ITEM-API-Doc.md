- 상품 등록하기
    - 등록 성공했을 때
    - 등록 실패했을 때 (상품 이름, 상품 카테고리가 동일한 상품을 등록할 때)
- 등록한 상품 삭제하기
- 등록한 상품 수정하기
- 등록한 상품  조회 (상품 id로 조회) 

# ✅ 상품 등록하기
## 1. 등록 성공했을 때
### request-fields
Path | Type | Description
-- | -- | --
files | File | 상품 이미지
loginId | String | 회원 아이디
itemName | String | 상품 이름
quantity | Integer | 상품 수량
itemType | String | 상품 등급
categoryType | String | 상품 카테고리

### Example request
```
POST /api/items
Content-Type: multipart/form-data; boundary=--------------------------707314556211009394529486
Host: localhost:8080

request body; {
files: undefined
loginId: "test2"
itemName: "초코 철학 이야"
quantity: "10"
itemType: "BEST"
categoryType: "BOOK"
}
```
### Example response
```
HTTP 201 created
Response Body {"id":62}
```

## 2. 상품 등록 실패했을 때 (같은 상품명, 카테고리 경우)
### Example response
```
HTTP 409Conflict
Response Body {이미 등록된 상품이 존재합니다.}
```

# ✅ 등록한 상품 삭제하기
### request-fields
Path | Type | Description
-- | -- | --
itemId | Long | 상품 번호

### Example request
```
DELETE api/items/3
Host: localhost:8080
```
### Example response
```
HTTP 200 ok
RESPONSE BODY { "success": true, "message": "상품이 삭제되었습니다." }
```

# ✅ 등록한 상품 수정하기
### request-fields
Path | Type | Description
-- | -- | --
itemId | Long | 상품 번호

### Example request
```
PATCH /api/items/1
Content-Type: multipart/form-data; boundary=--------------------------525302011217717751198166
Host: localhost:8080

Request Body {
multipartFileList: (postman으로 2개 등록)
itemName: "초코 철학 이야"
quantity: "10"
}
```
### Example response
```
HTTP 200 ok
{"id":1,"itemName":"초코 철학 이야","main_img_path":"https://github.com/Kim-Gyuri/bookstore/assets/57389368/c87b0c45-1ac6-41c3-beb2-82cd80d8c7fd"}

// 원래 1개 있던 상품 정보였는데 2개 등록해서 3개가 조회된다.
추가로 등록한 이미지 파일 정보=https://github.com/Kim-Gyuri/bookstore/assets/57389368/62c68662-fd5a-4e15-90a3-7279d99c94cf
추가로 등록한 이미지 파일 정보=C:/newThing/chimm/a8a3040b-7b2e-41e1-b973-228fe0e4bba1..PNG
추가로 등록한 이미지 파일 정보=C:/newThing/chimm/221f95eb-a59d-4695-8684-10db5ca5edb4..PNG
```

# ✅ 등록한 상품  조회 (상품 id로 조회)
### request-fields
Path | Type | Description
-- | -- | --
itemId | Long | 상품 번호

### Example request
```
GET /api/items/1
Accept: */*
Host: localhost:8080
```
### Example response
```
HTTP 200 ok
Content-Type: application/json
---- ( response body) -----
{
    "id": 1,
    "name": "1984",
    "price": 10000,
    "quantity": 10,
    "itemType": "HIGHEST",
    "categoryType": "BOOK",
    "status": "SELL",
    "itemImgDtoList": [
        {
            "id": 2,
            "imgName": "1984.jpg",
            "originImgName": "origin.jpg",
            "savePath": "https://github.com/Kim-Gyuri/bookstore/assets/57389368/c87b0c45-1ac6-41c3-beb2-82cd80d8c7fd",
            "yn": null
        }
    ]
}
```