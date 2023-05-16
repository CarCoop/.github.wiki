# 後端開發串接Facebook Messenger

## ChatGPT聊天記錄(尚未整理)

**Human:**
用nodejs串接facebook的messenger，需要注意什麼？

***

**Assistant:**

串接 Facebook Messenger 以建立自己的聊天機器人是一個很好的想法，而 Node.js 是一個非常適合用於此目的的框架。以下是在使用 Node.js 串接 Facebook Messenger 時需要注意的事項：

1. Facebook API 文件：首先，請仔細閱讀 Facebook Messenger API 的文件。該文件包含了與 API 交互所需的所有資訊，並且提供了很多有用的範例。

2. 驗證：在建立任何 Facebook Messenger 應用程式之前，您必須確定您的 Facebook 帳戶已被驗證。這可以在 Facebook 開發者後台進行。

3. HTTPS：Facebook Messenger 要求所有的 Webhook 訊息必須通過 HTTPS 進行傳輸。確保您的應用程式遵守這一點，以避免任何安全問題。

4. Webhook：Facebook Messenger 需要一個 Webhook，以便在用戶與您的應用程式互動時接收來自 Facebook 伺服器的即時訊息。您的應用程式必須設定一個端口，以便 Facebook 伺服器可以向其發送訊息。

5. 訊息處理：一旦您的應用程式已設定 Webhook，它將會接收到來自 Facebook 伺服器的訊息。請確保您的應用程式能夠正確地處理這些訊息，例如回應用戶傳送的訊息、處理使用者的按鈕點擊等等。

6. API 串接：在開發 Messenger 機器人時，您需要與其他 API 進行串接，例如語音識別 API、機器學習 API 等等。請確保您的程式能夠正確地處理 API 回應和錯誤。

7. 資料儲存：當使用者傳送訊息時，您可能需要將一些資料保存在資料庫中，例如使用者個人資料、對話歷史等等。請確保您的程式能夠正確地處理這些資料並將其儲存到適當的資料庫中。

8. 測試：在發布您的 Messenger 機器人之前，請務必對它進行測試，以確保它能夠正確地處理各種使用情境，例如不同種類的訊息、使用者的

***

**Human:**
我可以利用facebook的messenger開發一個可以幫我的網站使用者開聊天室，讓我的使用者們可以聊天的功能嗎？可以給個範例嗎？

***

**Assistant:**

是的，您可以使用 Facebook Messenger 平台來建立一個聊天機器人，以在您的網站上提供聊天室功能。下面是一個使用 Node.js 和 Facebook Messenger 平台的簡單範例：

1. 建立 Facebook 應用程式：首先，您需要在 Facebook 開發者後台中建立一個應用程式，以便在 Facebook Messenger 平台上建立聊天機器人。在建立應用程式後，您需要創建一個頁面，並將其與您的應用程式關聯。

2. 創建 Webhook：在建立 Facebook 頁面後，您需要在您的應用程式中創建一個 Webhook，以便從 Facebook Messenger 平台接收訊息。在創建 Webhook 時，您需要設定一個 URL，以便 Facebook Messenger 平台將接收到的訊息發送到您的伺服器。

3. 撰寫程式碼：在收到 Facebook Messenger 平台發送的訊息後，您的程式碼需要能夠解析訊息內容並回應用戶的訊息。以下是一個簡單的 Node.js 程式碼，可以接收來自 Facebook Messenger 平台的訊息，並將其發送回用戶：

```JavaScript
const express = require('express');
const bodyParser = require('body-parser');
const app = express();

const PAGE_ACCESS_TOKEN = 'your_page_access_token';

app.use(bodyParser.json());

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.get('/webhook', (req, res) => {
  if (req.query['hub.verify_token'] === 'your_verify_token') {
    res.send(req.query['hub.challenge']);
  } else {
    res.send('Error, wrong validation token');
  }
});

app.post('/webhook', (req, res) => {
  const body = req.body;

  if (body.object === 'page') {
    body.entry.forEach(function(entry) {
      const webhookEvent = entry.messaging[0];
      console.log(webhookEvent);

      const senderPsid = webhookEvent.sender.id;

      if (webhookEvent.message) {
        handleMessage(senderPsid, webhookEvent.message);
      } else if (webhookEvent.postback) {
        handlePostback(senderPsid, webhookEvent.postback);
      }
    });

    res.status(200).send('EVENT_RECEIVED');
  } else {
    res.sendStatus(404);
  }
});

function handleMessage(senderPsid, receivedMessage) {
  const response = {
    text: `You sent the message: "${receivedMessage.text}".`
  };

  callSendAPI(senderPsid, response);
}

function handlePostback(senderPsid, receivedPostback) {
  console.log('handlePostback');
}

function callSendAPI(senderPsid, response) {
  const requestBody = {
    recipient: {
      id: senderPsid
    },
    message: response
  };

  const requestOptions = {
    method: 'POST',
    uri: 'https://graph.facebook.com/v11.0/me/messages',

```

***

**Human:**
你先說個"hello"，然後再繼續程式碼的部份。

***

**Assistant:**

您好！以下是 Node.js 的簡單範例程式碼，透過 Facebook Messenger 平台與用戶互動：

```JavaScript
const express = require('express');
const bodyParser = require('body-parser');
const request = require('request');
const app = express();
const PAGE_ACCESS_TOKEN = 'your_page_access_token';

app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: true }));

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.get('/webhook', (req, res) => {
  const VERIFY_TOKEN = 'your_verify_token';
  const mode = req.query['hub.mode'];
  const token = req.query['hub.verify_token'];
  const challenge = req.query['hub.challenge'];

  if (mode && token) {
    if (mode === 'subscribe' && token === VERIFY_TOKEN) {
      console.log('WEBHOOK_VERIFIED');
      res.status(200).send(challenge);
    } else {
      res.sendStatus(403);
    }
  }
});

app.post('/webhook', (req, res) => {
  const body = req.body;

  if (body.object === 'page') {
    body.entry.forEach(function(entry) {
      const webhookEvent = entry.messaging[0];
      console.log(webhookEvent);

      const senderPsid = webhookEvent.sender.id;

      if (webhookEvent.message) {
        handleMessage(senderPsid, webhookEvent.message);
      } else if (webhookEvent.postback) {
        handlePostback(senderPsid, webhookEvent.postback);
      }
    });

    res.status(200).send('EVENT_RECEIVED');
  } else {
    res.sendStatus(404);
  }
});

function handleMessage(senderPsid, receivedMessage) {
  const messageText = receivedMessage.text;

  if (messageText) {
    callSendAPI(senderPsid, { text: 'You said: ' + messageText });
  }
}

function handlePostback(senderPsid, receivedPostback) {
  console.log('handlePostback');
}

function callSendAPI(senderPsid, response) {
  const requestBody = {
    recipient: {
      id: senderPsid
    },
    message: response
  };

  request({
    uri: 'https://graph.facebook.com/v11.0/me/messages',
    qs: { access_token: PAGE_ACCESS_TOKEN },
    method: 'POST',
    json: requestBody
  }, (error, response, body) => {
    if (!error && response.statusCode === 200) {
      const recipientId = body.recipient_id;
      const messageId = body.message_id;

      console.log(`Successfully sent message with id ${messageId} to recipient ${recipientId}`);
    } else {
      console.error('Unable to send message:' + error);
    }
  });
}

app.listen(process.env.PORT || 1337, () => console.log('Webhook server is listening, port 1337'));

```

這個程式碼可以協助您建立一個與用戶互動的 Facebook Messenger 機器人，可以接收用戶傳來的訊息並將其發送回去。在上面的程式碼中，我們定義了一個 `/webhook` 端點，用來接收來自 Facebook Messenger 平台的 Webhook 事件，並且定義了一個 `callSendAPI()` 函式，用來發送回應給用戶。您可以

***

**Human:**
繼續

***

**Assistant:**

您可以利用這個程式碼的架構，搭配您的網站後端，建立一個簡單的聊天室。以下是一些您可能需要注意的事項：

1. 您需要先申請一個 Facebook App，並且在 App 中設定一個 Facebook Page，然後綁定 App 和 Page 的 Messenger 功能。

2. 您需要在 App 中取得一個 Page Access Token，並且在程式碼中替換掉 `PAGE_ACCESS_TOKEN` 變數的值。

3. 程式碼中的 `VERIFY_TOKEN` 變數，是一個由您自行定義的字串，用來在 Facebook Messenger 平台設定 Webhook 時驗證身份用的，請務必替換成您自己的字串。

4. 您需要在 Facebook Messenger 平台中設定 Webhook，並且將 Webhook 的網址設定為您的應用程式所在的網址。

5. 程式碼中的 `handleMessage()` 函式，是用來處理用戶傳來的訊息的，您可以在這個函式中加上您的聊天室邏輯，例如建立聊天室房間、加入/退出房間、傳送訊息等等。

6. 程式碼中的 `handlePostback()` 函式，是用來處理用戶傳來的按鈕點擊事件的，您可以在這個函式中處理您需要的邏輯，例如用來切換聊天室房間等等。

7. 您需要在程式碼中加上適當的驗證和錯誤處理機制，以確保程式的正確性和安全性。

希望這些資訊對您有幫助，祝您順利開發出一個好用的聊天室！

***

**Human:**
那有可能產生一個messenger聊天室的連結，讓他們自己點了之後，去加入聊天室，我就不用處理他們的談話內容了？

***

**Assistant:**

是的，您可以在 Messenger 平台中建立一個聊天室連結，讓用戶可以透過點擊連結的方式加入聊天室，而不需要您直接處理他們的對話內容。

以下是一個建立聊天室連結的範例程式碼：

```JavaScript
// 建立聊天室連結
function createChatroomLink() {
  // 產生一個唯一的聊天室 ID
  const chatroomId = generateChatroomId();

  // 建立一個 Messenger 聊天室連結
  const link = `https://m.me/${PAGE_ID}?ref=${chatroomId}`;

  // 將聊天室 ID 和連結儲存起來，以便之後查詢
  saveChatroomLink(chatroomId, link);

  return link;
}

// 生成唯一的聊天室 ID
function generateChatroomId() {
  // 這裡可以採用各種不同的方式生成唯一 ID，例如使用 uuid 或者自行定義的算法
  return uuid.v4();
}

// 將聊天室 ID 和連結儲存起來，以便之後查詢
function saveChatroomLink(chatroomId, link) {
  // 這裡可以將聊天室 ID 和連結儲存在資料庫或者其他儲存系統中
  // 例如可以使用 Firebase Realtime Database 或者 MongoDB 等等
}

// 查詢聊天室連結
function getChatroomLink(chatroomId) {
  // 這裡可以根據聊天室 ID 從資料庫或者其他儲存系統中查詢聊天室連結
  // 例如可以使用 Firebase Realtime Database 或者 MongoDB 等等
}

```

這個範例程式碼中，`createChatroomLink()` 函式用來建立一個聊天室連結，並且將聊天室 ID 和連結儲存在資料庫中；`getChatroomLink()` 函式用來查詢聊天室連結，這個函式可以用來回覆用戶的訊息，讓用戶可以透過點擊連結的方式加入聊天室。

注意，當用戶加入聊天室後，您仍然需要處理聊天室內容的相關邏輯，例如訊息的傳送和接收，用戶的加入和退出等等。

***

**Human:**
你誤會我的意思了，我的意思是，facebook messenger有沒有提供webhook或是api，讓我可以打webhook或是api創建一個messenger的聊天室，然後我跟facebook拿到聊天室的uri，我的網站把這個uri丟給我要丟的我的網站的使用者。我的網站的使用者，例如3個使用者，他們點了我給的uri之後，他們手機裡的facebook messenger就會自動打開，進入剛剛建立的聊天室。這樣的話，我的網站就不用自己建立聊天室，他們開始聊天之後，我也不需要管理及儲存他們的對話歷史了。

***

**Assistant:**

非常抱歉，我理解錯了您的意思。您是可以使用 Facebook Messenger Platform 提供的 Send API 和 Messenger Extensions API，來創建一個聊天室，並且取得聊天室的 URI，然後將這個 URI 提供給您的網站使用者。

以下是一個簡單的範例程式碼：

```JavaScript
// 創建一個新的聊天室
function createChatroom() {
  // 呼叫 Send API，建立一個新的聊天室
  request({
    uri: 'https://graph.facebook.com/v12.0/me/messages',
    qs: { access_token: PAGE_ACCESS_TOKEN },
    method: 'POST',
    json: {
      recipient: { id: USER_ID },
      message: {
        attachment: {
          type: 'template',
          payload: {
            template_type: 'generic',
            elements: [{
              title: 'Join my chatroom!',
              subtitle: 'Click the button below to join the chatroom.',
              buttons: [{
                type: 'web_url',
                url: 'https://my-website.com/chatroom',
                title: 'Join Chatroom'
              }]
            }]
          }
        }
      },
      messaging_type: 'RESPONSE'
    }
  }, function(error, response, body) {
    if (error) {
      console.error('Error sending messages: ', error);
    } else if (response.body.error) {
      console.error('Error: ', response.body.error);
    } else {
      // 將聊天室 URI 儲存到資料庫中，以便之後查詢
      saveChatroomUri(body.uri);
    }
  });
}

// 查詢聊天室 URI
function getChatroomUri() {
  // 這裡可以從資料庫或者其他儲存系統中查詢聊天室 URI
  // 例如可以使用 Firebase Realtime Database 或者 MongoDB 等等
}

```

這個範例程式碼中，`createChatroom()` 函式用來創建一個新的聊天室，並且在聊天室中顯示一個按鈕，用戶可以點擊這個按鈕來加入聊天室；`getChatroomUri()` 函式用來查詢聊天室的 URI，以便您可以將這個 URI 提供給您的網站使用者。

當您的網站使用者點擊聊天室的 URI 時，會自動打開 Facebook Messenger，並且進入您剛剛創建的聊天室。在這個聊天室中，您可以使用 Messenger Platform 提供的相關 API，來處理聊天室的內容和相關邏輯。

***

**Human:**
要使用你提到的這兩個API，我需要獲得使用者授權什麼權限嗎？

***

**Assistant:**

是的，你需要請求使用者授權，以便使用 Facebook API 來創建聊天室。具體而言，你需要請求以下權限：

1. pages_messaging: 該權限允許你透過 Facebook Messenger 發送訊息給使用者。

2. pages_messaging_subscriptions: 該權限允許你訂閱 Facebook 頁面的更新事件。

你需要在 Facebook 開發人員帳戶中註冊一個應用程式，並在註冊時請求這些權限。接下來，你需要通過 Facebook 的授權流程，獲得使用者的授權。這通常涉及到將使用者重新導向到 Facebook 網站，然後要求他們授權你的應用程式。

在獲得了使用者授權之後，你可以使用 Facebook API 來創建聊天室。你可以使用 Facebook 的「Messenger Platform」來實現這一點，該平台提供了一個 RESTful API，你可以通過這個 API 與 Facebook Messenger 進行交互。

***

**Human:**
向使用者請求權限的時機，我可以放在使用者註冊我的網站的時候嗎？如果使用者不同意，我可以再適當的時候，再跳出來請求一次嗎？

***

**Assistant:**

通常，當使用者註冊你的網站時，你可以向他們請求授權，但是你應該讓使用者明確知道授權的目的和範圍。建議你提供清晰的說明，告知使用者授權可以讓你使用 Facebook Messenger API，進而創建聊天室，並向使用者發送消息。

如果使用者拒絕授權，你可以在適當的時候再次提醒他們，但是你不能強制使用者授權，這是使用者的自由。你應該尊重使用者的決定，而不是不斷地向他們發送授權請求。

在實現這些功能時，你應該遵守 Facebook API 的相關規定和要求，這樣可以保證你的應用程式符合相關標準和準則，同時也可以提供更好的使用體驗。

***

Exported on 2023年5月16日 下午3:32.
