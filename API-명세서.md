# Users앱 API
## 로그인 API
method | url
-- | --
POST | `/users/signin/`

**Request**
```
{    
    "email":email,   
    “password":password 
}
```
**Response**
- success : `HTTP_200_OK`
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
GET | `/users/activate/<str:uidb64>/<str:token>/`

**Request**
```
```
**Response**
- success : `HTTP_200_OK`
```
{
   "email_valid" : true
}
```
- fail : `HTTP_400_BAD_REQUEST` `HTTP_401_UNAUTHORIZED`

<br>

## 회원가입 API
method | url
-- | --
POST | `/users/signup/`

**Request**
```
{
   "email":email,
   "username":username,
   "password":password,
   "password2":password2
}
```
**Response**
- success : `HTTP_200_OK`
```
{
    "email": email,
    "email_valid": false,
    "username": username,
    "password": password,
    "phone_number": phone_number
}
```
- fail : `HTTP_400_BAD_REQUEST`

<br>

## 카카오로그인 API
method | url
-- | --
POST | `/users/oauth/callback/kakao/`

**Request**
```
{
    "token": kakao_access_token
}
```
**Response**
- success : `HTTP_200_OK`
```
{
    "access":access_token,
    "refresh":refresh_token
}
```
- fail : `HTTP_400_BAD_REQUEST`

<br>

## 비밀번호 초기화 메일 전송 API
method | url
-- | --
POST | `/users/password_reset/`

**Request**
```
{
   "email":email
}
```
**Response**
- success : `HTTP_200_OK`
```
{
    "access":access_token,
    "refresh":refresh_token
}
```
- fail : `HTTP_400_BAD_REQUEST` `HTTP_401_UNAUTHORIZED`

<br>


## 비밀번호재설정 API
method | url
-- | --
POST | `/users/password_reset_confirm/<uidb64>/<token>/`

**Request**
```
{
  "new_password":new_password,
  "new_password2":new_password2
}
```
**Response**
- success : `HTTP_200_OK` 
```
password_reset_done.html
```
- fail : `HTTP_400_BAD_REQUEST` `HTTP_401_UNAUTHORIZED`

<br>

## 마이페이지 조회 API
method | url
-- | --
GET | `/users/`

**Request**
```
```
**Response**
- success : `HTTP_200_OK` 
```
{
    "id": id,
    "user_reviews": [
        {
            "id": id
            "user": user,
            "perfume": {
                "id": id,
                "brand_title": brand_title,
                "origin_id": origin_id,
                "image": image,
                "title": title,
                "gender": gender,
                "price": price,
                "price_unit": "USD",
                "launch_date": launch_date,
                "desc": desc
                "desc_ko": desc_ko,
                "brand": brand,
                "top_notes": [],
                "heart_notes": [],
                "base_notes": [],
                "none_notes": [],
                "likes": []
            },
            "good_content": "",
            "bad_content": "",
            "grade": grade,
            "survey": true,
            "image": image,
            "created_at": created_at,
            "updated_at": updated_at
        },
       ......
    ],
    "like_perfume": [],
    "custom_perfume": [
        {
            "id": id,
            "note01": {
                "id": id,
                "name": name,
                "kor_name": kor_name,
                "image": image,
                "note_category": note_category
            },
            "note02": {},
            "note03": {},
            "package": {
                "id": id,
                "name": name,
                "image": image,
                "package_category": package_category
            },
            "creator_username": creator_username,
            "title": title,
            "logo": logo,
            "created_at": created_at,
            "creator": creator
        }
    ],
    "email": email,
    "is_active": true,
    "is_admin": true,
    "email_valid": true,
    "username": username,
    "password": password,
    "created_at": created_at,
    "last_login": last_login,
    "provider": null,
    "phone_number": null
}
```
- fail : `HTTP_400_BAD_REQUEST` `HTTP_401_UNAUTHORIZED`

<br>

## 개인정보 및 비밀번호 수정 API API
method | url
-- | --
PUT | `/users/`

**Request**
```
{
   "username":username,
   "phone_number":phone_number,
   "email":email,
   "origin_password":origin_password,
   "password":password,
   "password2":password2,
}
```
**Response**
- success : `HTTP_200_OK` 
- fail : `HTTP_400_BAD_REQUEST` `HTTP_401_UNAUTHORIZED`

<br>
<hr>

# Custom_Perfume 앱 API

## 커스텀 향수 목록 조회 API
method | url
-- | --
GET | `/custom_perfume/`

**Response**
- success : `HTTP_200_OK`
```
{
  "id":id,   
  "creator_username":creator_username,   
  "logo":logo,   
  "title":title,  
  "note01" : { 
    "id": id,                 
    "name":name,                   
    "kor_name":kor_name,                   
    "image":image,                   
    "note_category":note_category 
  },
  "note02" : { 
    "id": id,                 
    "name":name,                   
    "kor_name":kor_name,                   
    "image":image,                   
    "note_category":note_category 
  },
  "note03" : { 
    "id": id,                 
    "name":name,                   
    "kor_name":kor_name,                   
    "image":image,                   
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
POST | `/custom_perfume/`

**Request**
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

**Response**
- success : `HTTP_201_CREATED`

- fail : `HTTP_400_BAD_REQUEST` `HTTP_401_UNAUTHORIZED`

<br>

## 커스텀 향수 상세 조회 API
method | url
-- | --
GET | `/custom_perfume/<int:custom_perfume_id>/`

**Response**
- success : `HTTP_200_OK`
```
{
  "id":id,   
  "creator_username":creator_username,   
  "logo":logo,   
  "title":title,  
  "note01" : { 
    "id": id,                 
    "name":name,                   
    "kor_name":kor_name,                   
    "image":image,                   
    "note_category":note_category 
  },
  "note02" : { 
    "id": id,                 
    "name":name,                   
    "kor_name":kor_name,                   
    "image":image,                   
    "note_category":note_category 
  },
  "note03" : { 
    "id": id,                 
    "name":name,                   
    "kor_name":kor_name,                   
    "image":image,                   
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

## 커스텀 향수 삭제 API
method | url
-- | --
DELETE | `/custom_perfume/<int:custom_perfume_id>/`

**Response**
- success : `HTTP_204_NO_CONTENT`
```
{
  "messages": "커스텀한 향수가 삭제 되었습니다."
}
```

- fail : `HTTP_401_UNAUTHORIZED` `HTTP_403_FORBIDDEN`

<br>

***

# Perfume앱 API
## 향수목록 조회 API
method | url
-- | --
GET | `/perfume/`

<br>

query string | 설명
-- | --
`?page=<int:page>` | 페이지 번호
`?page_size=<int:page_size>` | 한 페이지 크기
`?search=title,brand_titile,note_name,kor_note_name` | 향수이름, 브랜드 이름, note 이름, note 이름(한글)
`?ordering=-lanch_date` | 최신순 정렬
`?ordering=-likes_count` | 인기순 정렬
`?ordering=-avg_reviews_grade` | 리뷰평점순 정렬
`?ordering=-reviews_count` | 리뷰많은순 정렬
`?ordering=-?` | 랜덤 정렬

<br>

**Request**
```

```
**Response**
- success : `HTTP_200_OK`
```
{
   "next": next,
   "previous": previous,
   "last": last,
   "count": count,
   "results": [
        {
            "id": id,
            "perfume_reviews": [],
            "avg_grade": avg_grade,
            "likes": [],
            "likes_count": likes_count,
            "brand_title": "brand_title",
            "top_notes": [
                ....
                {
                    "id": id,
                    "name": "name",
                    "kor_name": "kor_name",
                    "image": image,
                    "note_category": note_category
                },
                ....
            ],
           "heart_notes": [
                ....
                {
                    "id": id,
                    "name": "name",
                    "kor_name": "kor_name",
                    "image": image,
                    "note_category": note_category
                },
                ....
            ],
            "base_notes": [
                ....
                {
                    "id": id,
                    "name": "name",
                    "kor_name": "kor_name",
                    "image": image,
                    "note_category": note_category
                },
                ....
            ],
            "none_notes": [
                ....
                {
                    "id": id,
                    "name": "name",
                    "kor_name": "kor_name",
                    "image": image,
                    "note_category": note_category
                },
                ....
            ],
            "origin_id": origin_id,
            "image": image,
            "title": "title",
            "gender": gender,
            "price": price,
            "price_unit": "USD",
            "launch_date":launch_date,
            "desc": desc,
            "desc_ko": desc_ko,
            "brand": brand_id
        },
.....
}
```

<br>

## 향수목록 simple 조회 API
method | url
-- | --
GET | `/perfume/simple/`

<br>

query string | 설명
-- | --
`?page=<int:page>` | 페이지 번호
`?page_size=<int:page_size>` | 한 페이지 크기
`?search=<str:title, brand_title` | 향수이름, 브랜드 이름
`?ordering=<__all__>` | 전체 필드 정렬

<br>

**Request**
```

```
**Response**
- success : `HTTP_200_OK`
```
{
    "next": next,
    "previous": previous,
    "last": last,
    "count": count,
    "results": [
        {
            "id": id,
            "brand_title": brand_title,
            "origin_id": origin_id,
            "image": image,
            "title": title,
            "gender": gender,
            "price": price,
            "price_unit": "USD",
            "launch_date": launch_date,
            "desc": desc,
            "desc_ko": desc_ko,
            "brand": brand_id,
            "top_notes": [
                top_notes,
                top_notes,
                top_notes,
            ],
            "heart_notes": [
                heart_notes,
                heart_notes,
                heart_notes,
            ],
            "base_notes": [
                base_notes,
                base_notes,
                base_notes,
            ],
            "none_notes": [
             base_notes
             ],
            "likes": []
        },
........
]
}
```

<br>
 
## 향수 상세조회 API
method | url
-- | --
GET | `/perfume/<int:perfume_id>/`

**Request**
```

```
**Response**
- success : `HTTP_200_OK`
```
{
    "id": id,
    "perfume_reviews": [],
    "avg_grade": avg_grade,
    "likes": [],
    "likes_count": likes_count,
    "brand_title": brand_title,
    "top_notes": [
        {
            "id": id,
            "name": name,
            "kor_name": kor_name,
            "image": image,
            "note_category": note_category
        }
    ],
    "heart_notes": [
        {
            "id": id,
            "name": name,
            "kor_name": kor_name,
            "image": image,
            "note_category": note_category
        }
    ],
    "base_notes": [
        {
            "id": id,
            "name": name,
            "kor_name": kor_name,
            "image": image,
            "note_category": note_category
        }
    ],
    "none_notes": [
         {
            "id": id,
            "name": name,
            "kor_name": kor_name,
            "image": image,
            "note_category": note_category
        }
    ],
    "origin_id": origin_id,
    "image": image,
    "title": title,
    "gender": gender,
    "price": price,
    "price_unit": "USD",
    "launch_date": launch_date,
    "desc": desc,
    "desc_ko": desc_ko,
    "brand": brand_id
}
```

<br>


## 향수 추천 선호도조사 조회 API
method | url
-- | --
GET | `/perfume/survey/`

**Request**
```

```
**Response**
- success : `HTTP_200_OK`
```
[
    {
        "id": id,
        "user": user,
        "perfume": perfume,
        "grade": grade,
        "survey": true
    },
    .......
]
```
- fail : `HTTP_400_BAD_REQUEST`

<br>


## 향수 추천 선호도조사 생성 API
method | url
-- | --
POST | `/perfume/survey/`

**Request**
```
{
    'perfume_id':[perfume_id]
}
```
**Response**
- success : `HTTP_200_OK`

- fail : `HTTP_400_BAD_REQUEST`

<br>

## 향수 추천리스트 조회 API
method | url
-- | --
GET | `/perfume/recommend/`

**Request**
```

```
**Response**
- success : `HTTP_200_OK`
```
[
     {
        "id": id,
        "perfume_reviews": [],
        "avg_grade": avg_grade,
        "likes": [],
        "likes_count": likes_count,
        "brand_title": brand_title,
        "top_notes": [],
        "heart_notes": [],
        "base_notes": [],
        "none_notes": [],
        "origin_id": origin_id,
        "image": image,
        "title": title,
        "gender": gender,
        "price": price,
        "price_unit": "USD",
        "launch_date": launch_date,
        "desc": desc,
        "desc_ko": desc_ko,
        "brand": brand
    },
....
]
```

<br>

## 특정향수에 따른 추천 향수리스트 조회 API
method | url
-- | --
GET | `/perfume/<int:perfume_id>/recommend/`

**Request**
```

```
**Response**
- success : `HTTP_200_OK`
```
[
     {
        "id": id,
        "perfume_reviews": [],
        "avg_grade": avg_grade,
        "likes": [],
        "likes_count": likes_count,
        "brand_title": brand_title,
        "top_notes": [],
        "heart_notes": [],
        "base_notes": [],
        "none_notes": [],
        "origin_id": origin_id,
        "image": image,
        "title": title,
        "gender": gender,
        "price": price,
        "price_unit": "USD",
        "launch_date": launch_date,
        "desc": desc,
        "desc_ko": desc_ko,
        "brand": brand
    },
....
]
```

<br>

## 전체 브랜드 조회 API
method | url
-- | --
GET | `/perfume/brand/`

**Request**
```

```
**Response**
- success : `HTTP_200_OK`
```
[
  {
    "id":id,
    "origin_id":origin_id,
    "image":image,
    "title":title,
    "website":website,
    "brand_desc":brand_desc,
    "brand_desc_ko":brand_desc_ko,
  }
.....
]
```

<br>

## 브랜드 상세조회 API
method | url
-- | --
GET | `/perfume/brand/<int:brand_id>/`

**Request**
```

```
**Response**
- success : `HTTP_200_OK`
```
{
    "id": 73,
    "brand_perfume": [
        {
            "id": 3595,
            "perfume_reviews": [],
            "avg_grade": 0,
            "likes": [],
            "likes_count": likes_count,
            "brand_title": brand_title,
            "top_notes": [].
            "heart_notes": [],
            "base_notes": [],
            "none_notes": [],
            "origin_id": origin_id,
            "image": image,
            "title": title,
            "gender": gender,
            "price": price,
            "price_unit": "USD",
            "launch_date":launch_date,
            "desc": desc,
            "desc_ko": desc_ko,
            "brand": brand
        }
     .......
    ],
    "origin_id": origin_id,
    "image": image,
    "title": title,
    "website": website,
    "brand_desc": brand_desc,
    "brand_desc_ko": brand_desc_ko
}
```

<br>

## 브랜드 랜덤 조회 API(8개 랜덤 출력)
method | url
-- | --
GET | `/perfume/brand/random/`

**Request**
```

```
**Response**
- success : `HTTP_200_OK`
```
[
    {
        "id": id,
        "origin_id": origin_id,
        "image": image,
        "title": title,
        "website": website,
        "brand_desc": brand_desc,
        "brand_desc_ko": brand_desc_ko
    },
..... 
]
```

<br>

## 리뷰 조회하기 API
method | url
-- | --
GET | `/perfume/<int:perfume_id>/reviews/`

**Request**
```

```
**Response**
- success : `HTTP_200_OK`
```
[
    {
        "id": id,
        "user": user,
        "perfume": {
            "id": id,
            "brand_title": brand_title,
            "origin_id": origin_id,
            "image": image,
            "title": title,
            "gender": gender,
            "price": price,
            "price_unit": "USD",
            "launch_date": launch_date,
            "desc": desc,
            "desc_ko": desc_ko,
            "brand": brand,
            "top_notes": [],
            "heart_notes": [],
            "base_notes": [],
            "none_notes": [],
            "likes": []
        },
        "good_content": "",
        "bad_content": "",
        "grade": grade,
        "survey": true,
        "image": image,
        "created_at":created_at,
        "updated_at": updated_at
    },
....
]
```
- fail : `HTTP_400_BAD_REQUEST`

<br>

## 리뷰 작성하기 API
method | url
-- | --
POST | `/perfume/<int:perfume_id>/reviews/`

**Request**
```
{
    "id": id,
    "good_content": good_content,
    "bad_content": bad_content,
    "grade": grade,
    "survey": false,
    "image": image,
    "created_at": created_at,
    "updated_at": updated_at,
    "user": user_id,
    "perfume": perfume_id
}
```
**Response**
- success : `HTTP_201_CREATED` 

- fail : `HTTP_400_BAD_REQUEST` `HTTP_401_UNAUTHORIZED` `HTTP_403_FORBIDDEN`

<br>

## 리뷰 수정하기 API
method | url
-- | --
PUT | `/perfume/reviews/<int:review_id>/`

**Request**
```
{
    "good_content": good_content,
    "bad_content": bad_content,
    "grade": grade,
    "image": image
}
```
**Response**
- success : `HTTP_200_OK` 

- fail : `HTTP_400_BAD_REQUEST` `HTTP_401_UNAUTHORIZED` `HTTP_403_FORBIDDEN`

<br>

## 리뷰 삭제하기 API
method | url
-- | --
DELETE | `/perfume/reviews/<int:review_id>/`

**Request**
```

```
**Response**
- success : `HTTP_204_NO_CONTENT` 
```
{
    "messages": "리뷰가 삭제 되었습니다."
}
```
- fail : `HTTP_401_UNAUTHORIZED` `HTTP_403_FORBIDDEN`

<br>

## 향수 찜하기 API
method | url
-- | --
POST | `/perfume/<int:perfume_id>/like/`

**Request**
```
{
   "perfume_id":perfume_id,
   "user":user,
}
```
**Response**
- success : `HTTP_200_OK` 
```
{
    "messages": "찜 목록에서 추가되었습니다!"
}
```
- fail : `HTTP_401_UNAUTHORIZED`

<br>

## 찜 해제하기 API
method | url
-- | --
DELETE | `/perfume/<int:perfume_id>/like/`

**Request**
```

```
**Response**
- success : `HTTP_200_OK` 
```
{
    "messages": "찜 목록에서 해제되었습니다!"
}
```
- fail : `HTTP_401_UNAUTHORIZED`

<br>
