## GET /categories
```JSON
{
    "categories": [
        {"sports": ["soccer", "baseball", "basketball"] },
        {"volunteer": ["ecology", "education", "re-use"] }
    ]
}
```
## GET /search
```JSON
{
    "circles": [
            {
                "circle_id": "31415926",
                "name": "国際倶楽部",
                "image": "https://imageserver.com/31415926/card",
                "profile": "留学生と日本人でイベントを企画して楽しむ、一番伝統のある国際交流サークルです！"
            },
            {
                "circle_id": "12345678",
                "name": "緑茶研究会",
                "image": "https://imageserver.com/12345678/card",
                "profile": "緑茶好きあつまれ！！！"
            },
}
```
## GET /circles/:id
```JSON
{
    "circle_id": "12345678",
    "name": "緑茶研究会",
    "day": "",
    "profile": "緑茶好きあつまれ！！！",
    "deescription": "全国大会目指して毎日活動しています。現在部員は...",
    "fee": 0, //会費なし
    "members": 140,
    "location": 1, //xxキャンパス
    "link": {facebook: "ryokutya", twitter: "ryokutya", instagram: "ryokutya_club", homepage: "https://ryokutya.ac.jp"},
    "created": "",
    "founded": ""
}
```