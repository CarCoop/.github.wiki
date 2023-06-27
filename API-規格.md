# API 規格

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
  ```
  {
    Header: JWT
  }
  ```
* Response
  * Success
  * Status code: 200
  * data type - JSON
  ```
  {
    "user_id": 31,
    "userName": "Herman"
  }
  ```
  * Failure
    * Situation: can't find user
    * Status code: 400
    * data type - JSON
    ```  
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
  ```
  {
    "departureTime": "2023-06-25 16:00:00" // 發車時間
    "departurePoint": "南港捷運站"          // 發車地點
    "destination": "基隆火車站"             // 目的地
    "fare": 40                             // 車資
    "emptySeat": 2                         // 剩餘空位
    "emptySuitcase: 1                      // 剩餘可容納行李箱件數
    "emptyPet": 0                          // 剩餘寵物空位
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

