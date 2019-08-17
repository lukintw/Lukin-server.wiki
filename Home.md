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
