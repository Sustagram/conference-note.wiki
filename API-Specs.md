# Common

- Error Message에 대한 정의는 [이곳](https://github.com/Sustagram/instagram-clone-back/blob/develop/api/errors.py)을 참고해주세요.
- 모든 Request, Response는 `JSON`을 사용합니다.
- API 상태에 따라 success 값이 변경됩니다.
- API 성공일 시 message 값은 `null`이 반환됩니다.
- API 실패일 시 data 값은 `null`이 반환됩니다.

# Authentication

## Register
### `POST` /api/register/
### Request
```json
{
    "email": "이메일",
    "realname": "실명",
    "username": "닉네임",
    "password": "비밀번호"
}
```
### Response
```json
{
    "success": true,
    "message": null,
    "data": {
        "user_id": "uuid",
        "email": "이메일",
        "realname": "실명",
        "username": "닉네임",
        "created_at": "생성일",
        "updated_at": "수정일",
        "last_login": "최근 로그인 날짜",
        "is_superuser": false
    }
}
```

## Login
### `POST` /api/login/
### Request
```json
{
    "email": "이메일",
    "password": "비밀번호"
}
```
### Response
```json
{
    "success": true,
    "message": null,
    "data": {
        "user": {
            "user_id": "uuid",
            "email": "이메일",
            "realname": "실명",
            "username": "닉네임",
            "created_at": "생성일",
            "updated_at": "수정일",
            "last_login": "최근 로그인 날짜",
            "is_superuser": false
        },
        "token": "JWT Token"
    }
}
```

## Me
### `GET` /api/me/
### Response
```json
{
    "success": true,
    "message": null,
    "data": {
        "user_id": "uuid",
        "email": "이메일",
        "realname": "실명",
        "username": "닉네임",
        "created_at": "생성일",
        "updated_at": "수정일",
        "last_login": "최근 로그인 날짜",
        "is_superuser": false
    }
}
```

