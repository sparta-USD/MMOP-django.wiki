API 명세서

***

# Users앱 API
## 로그인 API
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

## 이메일 인증 API
method | url
-- | --
GET | /users/activate/<str:uidb64>/<str:token>/

#### Request
```
```
#### Response
success : `200 Ok`
```
{
   "email_valid" : true
}
```
Fail : `HTTP_400_BAD_REQUEST` `HTTP_401_UNAUTHORIZED`

<br>

## 회원가입 API
method | url
-- | --
POST | /users/signup/

#### Request
```
{
   ”email”:email,
   ”username”:username,
   ”password”:password,
   "password2":password2
}
```
#### Response
success : `200 Ok`
```
{
    "email": email,
    "email_valid": false,
    "username": username,
    "password": password,
    "phone_number": phone_number
}
```
Fail : `HTTP_400_BAD_REQUEST`

<br>

## 카카오로그인 API
method | url
-- | --
POST | /users/oauth/callback/kakao/

#### Request
```
{
    "token": kakao_access_token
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
Fail : `HTTP_400_BAD_REQUEST`

<br>

## 카카오로그인 API
method | url
-- | --
POST | /users/oauth/callback/kakao/

#### Request
```
{
    "token": kakao_access_token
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
Fail : `HTTP_400_BAD_REQUEST`

<br>

## 카카오로그인 API
method | url
-- | --
POST | /users/oauth/callback/kakao/

#### Request
```
{
    "token": kakao_access_token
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
Fail : `HTTP_400_BAD_REQUEST`

<br>


# Custom_Perfume 앱 API

## 커스텀 향수 목록 조회 API
method | url
-- | --
GET | /custom_perfume/

#### Response
success : `200 Ok`
```
{
  "id":id,   
  "creator_username":creator_username,   
  "logo":logo,   
  "title":title,  
  "note01" : { 
    "id": id,                 
    "name":name,                   
    "kor_name":kor_name,                   "image":image,                   
    "note_category":note_category 
  },
  "note02" : { 
    "id": id,                 
    "name":name,                   
    "kor_name":kor_name,                   "image":image,                   
    "note_category":note_category 
  },
  "note03" : { 
    "id": id,                 
    "name":name,                   
    "kor_name":kor_name,                   "image":image,                   
    "note_category":note_category 
  },
  "package": { 
    "id": id,                   
    "name": name,                    
    "image": image,                
    "package_category":package_category
  }
}
```

<br>

## 커스텀 향수 생성 API
method | url
-- | --
POST | /custom_perfume/

#### Request
```
{
  "id":id,   
  "logo":logo,   
  "title":title,   
  "created_at":created_at,   
  "creator": creator,   
  "note01" : note01,   
  "note02" : note02,   
  "note03" : note03,   
  "package":package,
}
```

#### Response
success : `HTTP_201_CREATED`

Fail : `HTTP_400_BAD_REQUEST` `HTTP_401_UNAUTHORIZED`

<br>

## 커스텀 향수 삭제 API
method | url
-- | --
DELETE | /custom_perfume/< int:custom_perfume_id >

#### Response
success : `HTTP_201_CREATED`
```
{
  "messages": "커스텀한 향수가 삭제 되었습니다."
}
```


Fail : `HTTP_401_UNAUTHORIZED` `HTTP_403_FORBIDDEN`

<br>