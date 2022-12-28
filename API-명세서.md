# Users앱 API
## 로그인 API
method | url
-- | --
POST | /users/signin/

Request
```
{    
    ”email”:email,   
    “password”:password 
}
```
Response
- success : `200 Ok`
```
{    
    "access":access_token,
    "refresh":refresh_token
}
```
- fail : `HTTP_401_UNAUTHORIZED`

<br>

## 이메일 인증 API
method | url
-- | --
GET | /users/activate/< str:uidb64 >/< str:token >/

Request
```
```
Response
- success : `HTTP_200_OK`
```
{
   "email_valid" : true
}
```
- fail : `HTTP_400_BAD_REQUEST` `HTTP_401_UNAUTHORIZED`

<br>
