# Auth

### 登入和註冊
#### /api/home/auth?fb_id=MTAw
#### params:
```
(required) fb_id={id},
```
note: fb_id 要先用 base_64 加密，例如 id: 100，要加密為 MTAw
#### return
```
data:{
'fb_id': 100
'timestamp': 1566490222000
}
```

### Token 製作法
每次呼叫 API 時，都要將`fb_id`和登入`timestamp`做加密。

要使用`HMAC-SHA256`加密，key 是登入`timestamp(毫秒)`，data 是`fb_id`。

加密後的文字儲存在`auth_token`
然後要在`header`設置:
```
fb_id: 100
timestamp: 1566490222000
auth_token: 6a3bf3c845a54633aa1ff7e65f7233cb2bd12365252eec7bc1adda828b040bba
```
否則 status_code 會回 401


# 資料交換 API

### 用戶資料
#### /api/players/{player_id}
#### return
```
 "data": {
        "id": 1,
        "name": "johnliu",
        "gender": 1,
        "birth": "1994-11-18T15:59:16.000Z",
        "height": 175,
        "education": 3,
        "personality": 2,
        "image": "https://www.image.com",
        "created_at": "2019-08-04T09:40:26.180Z",
        "updated_at": "2019-08-24T17:02:40.893Z",
        "log_in_at": "2019-08-24T17:02:40.893Z",
        "answer_result": "ENTJ"
    },
    "player_data": [
        {
            "id": 1,
            "player_id": 1,
            "current_hp": 14,
            "point": 2,
            "current_pet": 1,
            "latitude": 20.554,
            "longitude": 121.322,
            "created_at": "2019-08-04T09:41:11.481Z",
            "updated_at": "2019-08-12T13:23:53.604Z"
        }
    ],
    "player_pets": [
        {
            "id": 1,
            "player_id": 1,
            "is_used": false,
            "lv": 1,
            "equipment": 2,
            "experience": 123.5,
            "go_time": "2019-08-24T17:02:40.893Z",
            "back_time": "2019-08-24T17:02:40.893Z",
            "created_at": "2019-08-04T09:41:17.226Z",
            "updated_at": "2019-08-12T13:38:18.387Z"
        }
    ]
```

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
### 篩選好友 ( POST )
#### /api/players/filter_friends
#### params:
```
(required) player_id={id}
gender = 1
age = 20,30
height=170,190
education=1
personality=2
```
#### return
```
"data" :   [{
            "id": 1,
            "name": "johnliu",
            "gender": 0,
            "birth": 1994-11-18,
            "height": 175,
            "education": 2,
            "personality": 4,
            "image": null,
            "created_at": "2019-08-04T09:40:26.180Z",
            "updated_at": "2019-08-04T09:40:26.180Z",
            "log_in_at": "2019-08-04T09:40:26.180Z",
            "datum": [
                {
                    "latitude": 20.554,
                    "longitude": 121.322
                }
            ]
        }]
```

# 心測 API
### 答題 ( POST )
#### /api/player_grades/answer
#### params:
```
(required) player_id={id}
(required) questions={
'1' : 3,
'2' : 4,
..
..
'20' : 1
}
```
#### return
```
    "answer_result": "ENTJ",
    "grades": [
        {
            "id": 17,
            "player_id": 1,
            "aspect": "IE",
            "grade": 50,
            "created_at": "2019-08-24T17:02:27.314Z",
            "updated_at": "2019-08-24T17:02:27.314Z"
        },
        {
            "id": 18,
            "player_id": 1,
            "aspect": "NS",
            "grade": 65,
            "created_at": "2019-08-24T17:02:27.329Z",
            "updated_at": "2019-08-24T17:02:40.882Z"
        },
        {
            "id": 19,
            "player_id": 1,
            "aspect": "FT",
            "grade": 50,
            "created_at": "2019-08-24T17:02:27.342Z",
            "updated_at": "2019-08-24T17:02:27.342Z"
        },
        {
            "id": 20,
            "player_id": 1,
            "aspect": "PJ",
            "grade": 50,
            "created_at": "2019-08-24T17:02:27.349Z",
            "updated_at": "2019-08-24T17:02:27.349Z"
        }
    ]
```

### 獲取答題結果 ( GET )
#### /api/player_grades/grade
#### params:
```
(required) player_id={id}
```
#### return
```
    "answer_result": "ENTJ",
    "grades": [
        {
            "id": 17,
            "player_id": 1,
            "aspect": "IE",
            "grade": 50,
            "created_at": "2019-08-24T17:02:27.314Z",
            "updated_at": "2019-08-24T17:02:27.314Z"
        },
        {
            "id": 18,
            "player_id": 1,
            "aspect": "NS",
            "grade": 65,
            "created_at": "2019-08-24T17:02:27.329Z",
            "updated_at": "2019-08-24T17:02:40.882Z"
        },
        {
            "id": 19,
            "player_id": 1,
            "aspect": "FT",
            "grade": 50,
            "created_at": "2019-08-24T17:02:27.342Z",
            "updated_at": "2019-08-24T17:02:27.342Z"
        },
        {
            "id": 20,
            "player_id": 1,
            "aspect": "PJ",
            "grade": 50,
            "created_at": "2019-08-24T17:02:27.349Z",
            "updated_at": "2019-08-24T17:02:27.349Z"
        }
    ]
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

# 聊天 API
### WebSocket 建立方法
1. 建立 WebSocket 綁定 'ws://18.222.92.89//cable'

2. 建立 subscribe msg 綁定 'ChatMessagesChannel'
```
{"command":"subscribe","identifier":"{\"channel\":\"ChatMessagesChannel\"}"}
```

3. 建立 data JSON object:
```
{"command":"message","identifier":"{\"channel\":\"ChatMessagesChannel\"}","data":"{\"content\":\"Go\",\"speaker_id\":\"2\",\"chat_box_id\":\"11\",\"action\":\"send_text\"}"}
```

4. 綁定 onmessage 事件去監聽 event

5. JS Example
```javascript
//step1
var socket = new WebSocket('ws://localhost:5000/cable')
//step2
var subscribeMsg = {"command": "subscribe", "identifier":"{\"channel\":\"ChatMessagesChannel\"}"}
socket.send(JSON.stringify(subscribeMsg))
//step3
var data = {"command":"message","identifier":"{\"channel\":\"ChatMessagesChannel\"}","data":"{\"content\":\"Go\",\"speaker_id\":\"2\",\"chat_box_id\":\"11\",\"action\":\"send_text\"}"}
socket.send(JSON.stringify(data))
//step4
socket.onmessage = event => {
    console.log(event)
}
```
### 獲取使用者聊天資料 ( GET )
#### /api/chats/chat_info
#### params:
```
(required) player_id:{id}
(required) friend_id:{id}
```
#### return
```
"data": {
        "id": 5,
        "player_id": 1,
        "friend_id": 100,
        "match_value":10,
        "created_at": "2019-08-25T06:45:26.574Z",
        "updated_at": "2019-08-25T06:45:26.574Z",
        "chat_box_id": 11
    }
```

### 更新使用者聊天契合度評分 ( POST )
#### /api/chats/update_match_value
#### params:
```
(required) player_id: {id}
(required) friend_id: {id}
(required) match_value: 10
```
#### return
```
true
```
