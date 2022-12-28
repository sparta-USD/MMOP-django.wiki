# API 명세서

***

## Users앱 API
### 로그인 API
method | url
-- | --
POST | /users/signin/

#### Request
```
{    
    ”email”:email,   
    “password”:password 
}
```
#### Response
success : `200 Ok`
```
{    
    "access":access_token,
    "refresh":refresh_token
}
```
Fail : `HTTP_401_UNAUTHORIZED`

<br>