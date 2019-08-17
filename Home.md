### 建立好友 ( POST )
#### /api/friends
#### params:
```
(required) player_id={id},
(required) friend_id={id}
```
#### return
```
true
```
### 更新玩家遊戲資料 ( POST )
#### /api/datum/update_data
#### params:
```
(required) player_id={id}
data : {
    point :  3
    current_hp : 3
    current_pet : 1
    latitude : 15.5
    longitude : 16.7
}
```
#### return
```
true
```

### 更新寵物資料 ( PUT )
#### /api/pets/{pet_id}
#### params:
```
pet : {
    is_used: false,
    lv: 1
    equipment: ‘sword’,
    experience: 4.5
    go_time: 2018-01-01 18:00:00,
    back_time: 2018-01-01 18:00:00,
}
```
#### return
```
true
```

# 地圖 API

### 和陌生人打招戶 ( POST )
#### /api/chats/say_hello
#### params:
```
(required) player_id={id}
(required) friend_id={id}
```
#### return
```
true
```
ps: 會自動產生一筆 "Hello~" 的聊天內容

### 拿取陌生人資料 (GET)
#### /api/players/strangers
#### params:
```
(required) player_id={id}
```
#### return:
```
{"code":200,
 "msg":"success",
 "data":
    [{"player_data":{
         "id":1,
         "player_id":1,
         "current_hp":30,
         "point":5,
         "current_pet":1,
         "latitude":20.554,
         "longitude":121.322,
         "created_at":"2019-08-04T09:41:11.481Z",
         "updated_at":"2019-08-12T13:23:53.604Z"},
      "player":{
         "id":1,
         "name":"johnliu",
         "gender":1,
         "birth":'1990-11-11T00:00:00.000Z',
         "height":175,
         "education":1,
         "personality":1,
         "image":"www.fff.com",
         "created_at":"2019-08-04T09:40:26.180Z",
         "updated_at":"2019-08-04T09:40:26.180Z"},
      "player_pet":[
         { 
           "id":1,
           "player_id":1,
           "is_used":true,
           "lv":1,
           "equipment":3,
           "experience":333,
           "go_time": "2019-08-04T09:41:17.226Z",
           "back_time":"2019-08-07T09:41:17.226Z",
           "created_at":"2019-08-04T09:41:17.226Z",
           "updated_at":"2019-08-12T13:38:18.387Z"}],
       "match_value":30
       }]}
```
