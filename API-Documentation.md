\* 아직 Swagger를 안달아서 일단 여기에 정리했어요!

#### POST /login
- Request Body
```
{
    "socialId": 123, // long type
    "name": "string",
    "socialType": "KAKAO" // enum type (KAKAO, GOOGLE, APPLE)
}
```
- Response Body
```
{
    "token": "string",
    "userId": 123 // long type
}
```