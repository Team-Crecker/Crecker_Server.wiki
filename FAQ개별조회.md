## FAQ개별조회

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET  | api/faq/:idx | FAQ개별조회   |

### 요청 헤더

```
Content-Type: application/json,
token: access-token
```

### 요청 바디

### 응답 바디
```json
{
    "statusCode": 200,
    "success": true,
    "message": "FAQ 조회 성공",
    "data": [
        {
            "faqIdx": 1,
            "title": "첫번째 Faq",
            "content": "Faq란건 말이다....",
            "createAt": "2020-01-02T08:40:45.000Z",
            "updateAt": ""
        }
    ]
}
```



#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "message": "서버 내부 에러",
    "data": null
}
```

#### DB오류

```json
{
    "status": 600,
    "message": "DB 오류",
    "data": null
}
```

------