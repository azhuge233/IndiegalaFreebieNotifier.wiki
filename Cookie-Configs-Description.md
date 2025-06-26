## Auto Claim

|        Name         | Type |   Default   | Description                                                  |
| :-----------------: | :--: | :---------: | ------------------------------------------------------------ |
|   EnableAutoClaim    | bool |   `false`    | Enable/Disable auto claim.                     |
| Cookie | string | `"sessionid=;"` | Set auto claim cookie.<br /> Must be set when `EnableAutoClaim` is set to `true`. |

### How to get cookie

- Open browser, visit [Indiegala Freebies Page](https://freebies.indiegala.com/) and login
- Find the `sessionid` cookie
  - After logging in, in the same indiegala page tab, open browser's developer console.<br />
    Navigate to `Network` tab, press Ctrl + R to refresh page, then select `freebies.indiegala.com` entry in the request list.<br />
    In the right side panel, you will find the `Cookie` section in request headers, select `sessionid=xxxxx` part and copy it.
  - Any cookie checker browser extension can do as well
- Paste `sessionid=xxxxx` to the corresponding (`Cookies`) field

Or use cookie auto refresh as said below.

## Cookie Auto Refresh

Auto refresh function uses [2Captcha](https://2captcha.com) to bypass reCAPTCHA on indiegala's login page.<br />
A 2captcha account is needed and make sure you have enough credits.

|        Name         | Type |   Default   | Description                                                  |
| :-----------------: | :--: | :---------: | ------------------------------------------------------------ |
|   EnableCookieAutoRefresh    | bool |   `false`    | Enable/Disable cookie auto refresh.                     |
| TwoCaptchaApiKey | string | Empty as in `""` | 2Captcha API key, can be found on the account dashboard.<br /> Must be set when `EnableCookieAutoRefresh` is set to `true`. |
| Username | string | Empty as in `""` | Indiegala account username.<br /> Must be set when `EnableCookieAutoRefresh` is set to `true`. |
| Password | string | Empty as in `""` | Indiegala account password.<br /> Must be set when `EnableCookieAutoRefresh` is set to `true`. |