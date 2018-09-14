### サークル情報
|key|type|description|example|
|:---|:---|:---|:---|
|circle_id|int|id|12345678|
|name|str|サークル名|Code for Handai|
|genre|str|ジャンル|web制作|
|day|int|活動曜日|016（日月土）|
|frequency|int|活動頻度|1（週2~3回）|
|description|str|詳細|略|
|description_short|str|詳細(文字数制限)searchで使う|楽しいhackサークルです！|
|fee|int|年会費の有無|0（なし）|
|members|int|部員数|120|
|location|int|活動場所|1（吹田）|
|views|int|ページの閲覧数|45|
|created_at|date|ページ作成日|2019-03-15|
|updated_at|date|ページ更新日|2019-03-15|
|founded|int|サークル設立日|2012|
|contact|str|連絡先|twitterDMにて|
|link|array|snsリンク|{twitter: hoge, facebook: piyo}|
|owner|str|代表者|田中 太郎|
### sns_link
|key|type|
|:---|:---|
|id|int|
|facebook|str|
|twitter|str|
|instagtam|str|
|homepage|str|
### frequency
|id|status|
|:---|:---|
|0|週1回以下|
|1|週2,3回|
|2|週4回以上|
### fee
|id|status|
|:---|:---|
|0|会費なし|
|1|会費あり|
### location
|id|status|
|:---|:---|
|0|豊中|
|1|吹田|
|2|箕面|
---
### 画像
+ card-big
+ card-small
+ big
+ small
