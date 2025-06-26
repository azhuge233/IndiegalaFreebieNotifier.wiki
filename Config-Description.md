## Telegram

|      Name      |  Type  |    Default    | Description                           |
| :------------: | :----: | :-----------: | ------------------------------------- |
| EnableTelegram |  bool  |    `true`     | Enable/Disable Telegram notification. |
| TelegramToken  | string | Empty as in `""` | Telegram Bot token.                   |
| TelegramChatID | string | Empty as in `""` | Telegram user chat id.                |

## Bark

|    Name     |  Type  |       Default       | Description                                                  |
| :---------: | :----: | :-----------------: | ------------------------------------------------------------ |
| EnableBark  |  bool  |       `false`       | Enable/Disable Bark notification.                            |
| BarkAddress | string | https://api.day.app | Bark server address.<br />Do **NOT** add additional slash(`/`) at the end of the string. |
|  BarkToken  | string |    Empty as in `""`    | Bark device token.                                           |

## QQ

**Before enabling this notify function, you need to setup [NapCat](https://github.com/NapNeko/NapCatQQ) server first. You can find instructions [here](https://napneko.github.io/guide/install).**

**Both HTTP and WebSocket uses the same `ToQQID`, that means:**
- `ToQQID` should always be set when one of them is enabled.
- If both of them are enabled, notifications will be sent to the same `ToQQID`.

### HTTP

NapCat's built-in HTTP server, check [NapCat's config wiki](https://napneko.github.io/config/basic) for more information

|   Name    |  Type  |    Default    | Description                                                  |
| :-------: | :----: | :-----------: | ------------------------------------------------------------ |
| EnableQQHttp |  bool  |    `false`    | Enable/Disable QQ HTTP notification.                              |
| QQHttpAddress | string |   127.0.0.1   | NapCat's HTTP server address.<br />Do **NOT** add additional `http://` at the head of the string.<br /> Program uses http protocol by default. |
|  QQHttpPort  |  int   |     3000      | NapCat's HTTP server listening port.  |
|  QQHttpToken |  string  |     Empty as in `""`      | NapCat's HTTP server access token (keep it empty if not set).  |
|  ToQQID   | string | Empty as in `""` | Receiver's QQ ID.  |

### WebSocket

NapCat's built-in WebSocket server, check [NapCat's config wiki](https://napneko.github.io/config/basic) for more information

|   Name    |  Type  |    Default    | Description                                                  |
| :-------: | :----: | :-----------: | ------------------------------------------------------------ |
| EnableQQWebSocket |  bool  |    `false`    | Enable/Disable QQ WebSocket notification.                              |
| QQWebSocketAddress | string |   127.0.0.1   | NapCat's WebSocket server address.<br />Program uses websocket (not secure) by default. |
|  QQWebSocketPort  |  int   |     3001      | NapCat's WebSocket server listening port.    |
|  QQWebSocketToken  |  string   |     Empty as in `""`      | NapCat's WebSocket server access token (keep it empty if not set).   |
|  ToQQID   | string | Empty as in `""` | Receiver's QQ ID.  |
## PushPlus

**Before enabling PushPlus notify function, sign up [PushPlus](http://pushplus.plus/) to get a token first.**

|      Name      |  Type  |    Default    | Description                           |
| :------------: | :----: | :-----------: | ------------------------------------- |
| EnablePushPlus |  bool  |    `false`    | Enable/Disable PushPlus notification. |
| PushPlusToken  | string | Empty as in `""` | PushPlus token.                       |

## DingTalk

**You need to setup a DingTalk bot to use this funtion.** Documentation can be found at [企业自建单聊机器人](https://developers.dingtalk.com/document/robots/enterprise-created-chatbot).

A webhook link, which contains the `DingTalkBotToken`  (as in `access_token`), will be generated after adding a bot to a group.

|       Name       |  Type  |    Default    | Description                           |
| :--------------: | :----: | :-----------: | ------------------------------------- |
|  EnableDingTalk  |  bool  |    `false`    | Enable/Disable DingTalk notification. |
| DingTalkBotToken | string | Empty as in `""` | DingTalk group bot access token.      |

## PushDeer

Once you add the device and key in PushDeer App, fill `PushDeerToken` with the PushDeer key.

|       Name       |  Type  |    Default    | Description                           |
| :--------------: | :----: | :-----------: | ------------------------------------- |
|  EnablePushDeer  |  bool  |    `false`    | Enable/Disable PushDeer notification. |
| PushDeerToken | string | Empty as in `""` | PushDeer key.      |

## Discord

Get your Discord channel Webhook URL first.

|       Name       |  Type  |    Default    | Description                           |
| :--------------: | :----: | :-----------: | ------------------------------------- |
|  EnableDiscord  |  bool  |    `false`    | Enable/Disable Discord notification. |
| DiscordWebhookURL | string | Empty as in `""` | Discord Webhook URL.      |

## Email

|       Name       |  Type  |    Default    | Description                                       |
| :--------------: | :----: | :-----------: | ------------------------------------------------- |
|   EnableEmail    |  bool  |    `false`    | Enable/Disable email notification.                |
|    SMTPServer    | string | Empty as in `""` | SMTP server address, in `smtp.xxxxx.xxxx` format. |
|     SMTPPort     |  int   |      465      | Default SMTP port.                                |
| FromEmailAddress | string | Empty as in `""` | Sender's mail address.                            |
|  ToEmailAddress  | string | Empty as in `""` | Receiver's mail address.                          |
|   AuthAccount    | string | Empty as in `""` | SMTP authentication account.                      |
|   AuthPassword   | string | Empty as in `""` | SMTP authentication password.                     |

## MeoW (HarmonyOS)

|    Name     |  Type  |       Default       | Description                                                  |
| :---------: | :----: | :-----------------: | ------------------------------------------------------------ |
| EnableMeow  |  bool  |       `false`       | Enable/Disable MeoW notification.                            |
| MeowAddress | string | https://api.chuckfang.com | MeoW server address.<br />Do **NOT** add additional slash(`/`) at the end of the string. |
|  MeowNickname  | string |    Empty as in `""`    | MeoW device nickname.                                           |

## Auto Claim

|        Name         | Type |   Default   | Description                                                  |
| :-----------------: | :--: | :---------: | ------------------------------------------------------------ |
|   EnableAutoClaim    | bool |   `false`    | Enable/Disable auto claim.                     |
| Cookies | string | `"sessionid=;"` | Set auto claim cookie.<br /> Must be set when `EnableAutoClaim` is set to `true`. |

### How to get cookie

- Open browser, visit [Indiegala Freebies Page](https://freebies.indiegala.com/) and login
- Find the `sessionid` cookie
  - After logging in, in the same indiegala page tab, open browser's developer console.<br />
    Navigate to `Network` tab, press Ctrl + R to refresh page, then select `freebies.indiegala.com` entry in the request list.<br />
    In the right side panel, you will find the `Cookie` section in request headers, select `sessionid=xxxxx` part and copy it.
  - Any cookie checker browser extension can do as well
- Paste `sessionid=xxxxx` to the corresponding (`Cookies`) field

## Cookie Auto Refresh

Auto refresh function uses [2Captcha](https://2captcha.com) to bypass reCAPTCHA on indiegala's login page.<br />
A 2captcha account is needed and make sure you have enough credits.

|        Name         | Type |   Default   | Description                                                  |
| :-----------------: | :--: | :---------: | ------------------------------------------------------------ |
|   EnableCookieAutoRefresh    | bool |   `false`    | Enable/Disable cookie auto refresh.                     |
| TwoCaptchaApiKey | string | Empty as in `""` | 2Captcha API key, can be found on the account dashboard. |
| Username | string | Empty as in `""` | Indiegala account username. |
| Password | string | Empty as in `""` | Indiegala account password. |