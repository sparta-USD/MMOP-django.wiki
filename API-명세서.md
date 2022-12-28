# Users앱 API
## 로그인 API
method | url
-- | --
POST | /users/signin/

**Request**
```
{    
    ”email”:email,   
    “password”:password 
}
```
**Response**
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

***

# CustomPerfume앱 API


***

# Perfume앱 API
## 향수목록 조회 API
method | url
-- | --
GET | /perfume/

**Request**
```

```
**Response**
- success : `200 Ok`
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
GET | /perfume/simple/

**Request**
```

```
**Response**
- success : `200 Ok`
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

## 선호도조사 API
method | url
-- | --
GET | /perfume/survey/

**Request**
```

```
**Response**
- success : `200 Ok`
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

## 향수 추천리스트 조회 API
method | url
-- | --
GET | /perfume/recommend/

**Request**
```

```
**Response**
- success : `200 Ok`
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
GET | /perfume/<int:perfume_id>/recommend/

**Request**
```

```
**Response**
- success : `200 Ok`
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