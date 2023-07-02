# API 規格

## 建議事項

- 制定 API 時請提供**正確格式**的假資料，可利用 vscode 檢查格式，減少前後端要再溝通格式的時間，也減少開發時，還要另外製作假資料的時間。
- 儘量維持文件格式和風格一致，方便閱讀和查找。
- 不用一次把文件弄非常完美，最重要的先把 end point 、HTTP Method 、Request Nody 的 data structure 確認，其它的可以慢慢補充。
- 第一版儘量精簡，不是每個人都需要的功能或資料，Remark可以處理的，就給車主Remark去填就好了。

## 範本

### user

_**GET /api/user/:id**_

* HTTP Method
  * GET
* Description
  * 取得單一使用者資料
* Parameter
  * id ( 當前頁面的 user id )
* Request body
  * No
* Token

  ```JavaScript
  {
    Header: JWT
  }
  ```

* Response
  * Success
  * Status code: 200
  * data type - JSON

  ```JavaScript
  {
    "user_id": 31,
    "userName": "Herman"
  }
  ```

  * Failure
    * Situation: can't find user
    * Status code: 400
    * data type - JSON
  
    ```JavaScript  
    {"error": "can't find user"}
    ```

***

### TAG: facebook

_**GET /api/facebook**_

* HTTP Method
  * GET
* Description
  * 使用 facebook 第三方登入
* Parameter
  * No
* Request body
  * No
* Token
  * No
* Response
  * Success
  * Status code: 200
  * data type - JSON

_**GET /api/facebook/callback**_

* HTTP Method
  * GET
* Description
  * facebook 回呼函式
* Parameter
  * No
* Request body
  * No
* Token
  * No
* Response
  * Success
  * Status code: 200
  * data type - JSON

***

### TAG: task

_**POST /api/task/create/driver/:user_id**_

* HTTP Method
  * POST
* Description
  * 在司機要建立一張新的TASK的時候，會先自動填上該司機的基本資訊
* Parameter
  * No
* Request body
  * id ( 當前頁面的 user id )
* Token

  ```JavaScript
  {
    Header: JWT  // 確認已經登入了才可以創建 TASK
  }
  ```

* Response
  * Success
  * Status code: 200
  * data type - JSON
  
  ```JavaScript
  {
    "userName": "Herman"
    "carNumber" "AAC-8888"
  }
  ```

_**POST /api/task/create/driver/**_

* HTTP Method
  * POST
* Description
  * 司機建立一張新的TASK
* Parameter
  * No
* Request body

  ```JavaScript
  {
    "departureTime": "2023-06-25 16:00:00", // 發車時間
    "departurePoint": "南港捷運站",          // 發車地點
    "destination": "基隆火車站",             // 目的地
    "fare": 40,                             // 車資
    "Seat": 2 ,                             // 提供座位數
    "Suitcase": True,                        // 是否可以攜帶行李箱
    "Pet": True                            // 剩餘寵物空位
  }
  ```

* Token

  ```JavaScript
  {
    Header: JWT  // 確認已經登入了才可以創建 TASK
  }
  ```

* Response
  * Success
  * Status code: 200
  * data type - JSON
  
  ```JavaScript
  {
   return to Home Page
  }
  ```


_**POST /api/task/findDriver**_

* HTTP Method
  * POST
* Description
  * 在【找便車】中要顯示的TASK
* Parameter
  * No
* Request body
  * No
* Token
  * No
* Response
  * Success
  * Status code: 200
  * data type - JSON
  
  ```JavaScript
  {
    
    "departureTime": "2023-06-25 16:00:00",   // 發車時間 
    "departurePoint": "南港捷運站",             // 發車地點
    "destination": "基隆火車站",                // 目的地
    "fare": 40,                               // 車資
    "emptySeat": 2,                           // 剩餘空位
    "emptySuitcase": 1,                       // 剩餘可容納行李箱件數
    "emptyPet": 0                             // 剩餘寵物空位             
  }
  ```

_**POST /api/task/findPassenger**_

* HTTP Method
  * POST
* Description
  * 在【找乘客】中要顯示的TASK
* Parameter
  * No
* Request body
  * No
* Token
  * No
* Response
  * Success
  * Status code: 200
  * data type - JSON

***

## API v1.0

### user 相關

_**GET /api/user/:id**_

- HTTP Method
  - GET
- Description
  - 取得單一使用者資料
- Parameter
  - id ( 當前頁面的 user id )
- Request body
  - No
- Token

  ```JavaScript
  {
    Header: JWT
  }
  ```

- Response
  - Success
    - Status code: 200
    - data type - JSON

      ```JavaScript
      {
        "user_id": 31,
        "userName": "Herman"
      }
      ```

  - Failure
    - Situation: can't find user
    - Status code: 400
    - data type - JSON
  
      ```JavaScript  
      {"error": "can't find user"}
      ```

_**POST /api/user/**_

- HTTP Method
  - POST
- Description
  - 註冊時送出使用者填的資料
- Parameter
  - null
- Request body

  ```JavaScript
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

- Token

  ```JavaScript
  {
    Header: JWT
  }
  ```

- Response
  - Success
    - Status code: 200
    - data type - JSON

    ```JavaScript
    {
      "msg": "success",
    }
    ```

  - Failure
    - Situation: 已註冊過
    - Status code: 409
    - data type - JSON
  
    ```JavaScript  
    {"error": "this email has been registered"}
    ```

### 發起行程

司機發起行程：

```JavaScript
// post, /api/driver/trips, 司機發起行程
{
  "uid": "1", // required
  "departureTime": "2023-06-25 16:00:00", // 發車時間
  "departurePoint": "南港捷運站",    // 發車地點
  "destination": "敦化南路二段76號", //required
  // "via": ["地點一","地點二"],    //required，第一版先不要
  // "route": "國道一號接三號...在某某交流道下，走中正路", //required，第一版先不要
    // 可上車地點，可填多個
  "seat": 3 //required,
  "Suitcase": True,               // 是否可以攜帶行李箱
  "fare": 40, // 車資
    // 預計行車路線(應該不用太詳細?)
  "Pet": True,
  "remark": null // 抽菸、音量等等                              // 剩餘寵物空位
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

```JavaScript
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

```JavaScript
// get, /trip/:id

{
  "trip_id": "254" 
}

```

### 單一行程頁: 乘客報名

- 問題：有註冊的人才可以報名嗎？報名時應該是有一個按鍵點下去就可以報名，所以我們要從cookie還哪裡，撈出使用者的id資料，一起發過去是嗎？

```JavaScript
// post, /register/trip

{
  "name": "林小明", 
  "trip_id": "254" 
}

```
