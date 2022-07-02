## ✔️ 로그인
`POST /api/auth/token`

### Request
```json
{
    "code" : "code"
}
```
### Response
- 성공 : 200 OK
```json
{
    "accesstoken" : "aaaaaaaaaa.bbbbbbbbbb.cccccccccc"
}
```
- 실패 : 401 Unauthorized

## ✔️ 에러 글 등록하기
`POST /api/articles/questions`

### Request
```JSON
{ 
    "title" : "제 컴퓨터가 이상해요"
    "content" : "컴퓨터가 안켜져요 : 윈도우라서 그래요...? ㅗㅗ"
}
```

### Response
- 성공 : 201 Created
- 실패
  - 400 : Bad Request
    - 데이터 형식이 올바르지 않을 경우
    - 제목: 제목은 1글자 이상 500자 이하여야 합니다
    - 내용: 내용은 10000자 이하여야 합니다
  - 401 : Unauthorized
    - 글 등록 요청 시점에 accessToken 유효시간이 만료되었을 경우
        - 로그인 유효시간이 만료되었습니다.  다시 로그인 해주세요.
    - acessToken의 값이 비어 있거나 유효하지 않을 때
        - 유효하지 않은 토큰입니다.

  - 404 : Not Found
    - 사용자가 존재하지 않을 경우
        - 존재 하지 않은 사용자입니다.

## ✔️ 토론 글 등록하기
`POST /api/articles/discussions`

### Request
```JSON
{ 
    "title" : "토론 합시다"
    "content" : "회식은 어떤 메뉴가 좋을까요?"
}
```
### Response
- 성공 : 201 Created
- 실패
  - 400 : Bad Request
    - 데이터 형식이 올바르지 않을 경우
    - 제목: 제목은 1글자 이상 500자 이하여야 합니다
    - 내용: 내용은 10000자 이하여야 합니다
  - 401 : Unauthorized
    - 글 등록 요청 시점에 accessToken 유효시간이 만료되었을 경우
        - 로그인 유효시간이 만료되었습니다.  다시 로그인 해주세요.
    - acessToken의 값이 비어 있거나 유효하지 않을 때
        - 유효하지 않은 토큰입니다.

  - 404 : Not Found
    - 사용자가 존재하지 않을 경우
        - 존재 하지 않은 사용자입니다.