## FAQ등록

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| POST   | api/faq | FAQ등록    |

### 요청 헤더

```json
Content-Type: application/json
```

### 요청 바디
```json
title: '첫번째 FAQ',
content: 'FAQ 입니다'
```
### 응답 바디

#### FAQ등록 성공

```json
{
    "statusCode": 200,
    "success": true,
    "message": "FAQ 등록 성공"
}
```
#### DB 오류

```json
{
    "status": 600,
    "success": false,
    "message": "DB 오류 입니다"
}
```

#### INTERNAL_SERVER_ERROR

```json
{
    "status": 500,
    "success": false,
    "message": "내부 서버 오류 입니다"
}
```
