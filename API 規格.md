# API 規格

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

### 行程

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
