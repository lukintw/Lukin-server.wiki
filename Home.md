### 建立好友 ( POST )
#### /api/friends
```
(required) player_id={id},
(required) friend_id={id}
```
### 更新玩家遊戲資料 ( POST )
#### /api/datum/update_data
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

### 更新寵物資料 ( POST )
#### /api/pets/{pet_id}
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
