# API 規格

## 範本

### user
```
description: user login,
method: POST,
path: /api/user,
token: need (or null),
parameter: {
    email: string, require   // 電子郵件
    password: hash, require  // 密碼要哈希表
    age: int
    create: datetime, auto
},
success response: {
    code: 200
    cookies: JWT token
},
error response: {
    password wrong: {
        code: 400
        content: "password error"
    },
    email not found: {
        code: 400
        content: "email not found"
    }
    .
    .
    .
    .
    .
    .
}
``` 


***

## 第一版

### user

```JavaScript
// post, /api/user, 使用者填個人資料
{
  // required
  "name": "Richard",
  // required
  "email": "richard@gmail.com",
  // required
  "mobile": "0911111111",
  "line_id": "id_123",
  "fb_account": "Richard Huang",
  "ig_account": "richard12345",
  "telegram_account": "richard12345",
  // 車牌號碼
  "license_plate_number": "ABC-1234",
  "car_brand": "toyota",
  "car_color": "白色"
}
```

### 發起行程

司機發起行程：

```JavaScript
// post, /api/driver/trips, 司機發起行程
{
  "uid": "1", // required
  "destination": "敦化南路二段76號", //required
  "via": ["地點一","地點二"],  //required
    // 可上車地點，可填多個
  "passengersNum": 3 //required,
  "route": "國道一號接三號...在某某交流道下，走中正路", //required
    // 預計行車路線(應該不用太詳細?)
  "remark": null // 抽菸、音量等等
} 
```

乘客發起行程：

```JavaScript
// post, /api/passenger/trips, 乘客發起行程
{
  "uid": "1",  //required
  "destination": "敦化南路二段76號", /required
  "get_on": "中正路旁全家", /required
  "remark": null
}
```

### 主頁: 顯示所有行程、依照日期地點搜尋行程

```
// get
// /trips

// 都沒帶參數就是回所有行程

{
  "date": "2023.5.28", 
  "departure": "台北", 
  "destination" : "宜蘭",
}
```

### 單一行程頁: 顯示單一行程

- 問題： trip_id格式有沒有要特別用什麼規則，例如日期等?

```
// get, /trip/:id

{
  "trip_id": "254" 
}

```

### 單一行程頁: 乘客報名

- 問題：有註冊的人才可以報名嗎？報名時應該是有一個按鍵點下去就可以報名，所以我們要從cookie還哪裡，撈出使用者的id資料，一起發過去是嗎？

```
// post, /register/trip

{
  "name": "林小明", 
  "trip_id": "254" 
}

```


