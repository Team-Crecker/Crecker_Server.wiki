## FAQ전체조회

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| GET  | api/faq | FAQ전체조회   |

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
        },
        {
            "faqIdx": 2,
            "title": "첫번째 Faq",
            "content": "Faq란건 말이다....",
            "createAt": "2020-01-02T08:42:40.000Z",
            "updateAt": null
        },
        {
            "faqIdx": 3,
            "title": "첫번째 Faq",
            "content": "Faq란건 말이다....",
            "createAt": "2020-01-02T08:45:19.000Z",
            "updateAt": null
        },
        {
            "faqIdx": 4,
            "title": "첫번째 Faq",
            "content": "Faq란건 말이다....",
            "createAt": "2020-01-02T08:46:10.000Z",
            "updateAt": null
        },
        {
            "faqIdx": 5,
            "title": "첫번째 Faq",
            "content": "Faq란건 말이다....",
            "createAt": "2020-01-02T14:59:33.000Z",
            "updateAt": null
        },
        {
            "faqIdx": 6,
            "title": "첫번째 Faq",
            "content": "Faq란건 말이다....",
            "createAt": "2020-01-02T18:21:10.000Z",
            "updateAt": null
        },
        {
            "faqIdx": 7,
            "title": "첫번째 Faq",
            "content": "Faq란건 말이다....",
            "createAt": "2020-01-03T04:20:45.000Z",
            "updateAt": null
        },
        {
            "faqIdx": 8,
            "title": "첫번째 Faq",
            "content": "Faq란건 말이다....",
            "createAt": "2020-01-03T04:33:10.000Z",
            "updateAt": null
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