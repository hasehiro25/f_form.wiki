# recaptcha v２
## 概要
- recaptchaはラベル単位で管理され、1つのラベルにサイトキーとシークレットキーが対で発行されます。
- 1つのラベルに複数ドメインが設定することができ、そこに登録がないドメインからきたリクエストは遮断されます。
<img src="https://i.gyazo.com/7b0ebbb5a72d2e21689eb01c26ecbc8d.png" width="500">

- Recaptchaを使うにはフロントエンドのフォームにRecaptchaのサイトキーを入れて、バックエンドにシークレットキーが必要です。
  - フロント側ではこんな感じでrecaptchaを埋め込みます
```html
<html>
  <head>
    <title>reCAPTCHA demo: Simple page</title>
    <script src="https://www.google.com/recaptcha/api.js" async defer></script>
  </head>
  <body>
    <form action="?" method="POST">
      <div class="g-recaptcha" data-sitekey="your_site_key"></div>
      <br/>
      <input type="submit" value="Submit">
    </form>
  </body>
</html>
```


## 認証の流れ
スパム認証のチェックが成功したフォームにはrecaptchaからトークンが発行され、フォーム送信時にparamsと一緒にトークンが渡されます。
そのトークンとシークレットキーをクエリとしてrecaptchaのAPIにリクエストを送信すると trueかfalseがapiから返され、
スパム対策が通った有効なトークンかどうかを判断します。

もしユーザーを人間として確認できなかった場合、画像認証などのキャプチャが要求されます

<img src="https://i.gyazo.com/adc8808d4c142785c8d382140e0fbacf.png" width="500">

### メモ
- https://developers.google.com/recaptcha/docs/display
- https://developers.google.com/recaptcha/docs/verify

# recaptcha v3
## 概要
- v2との大きな違いはv3ではキャプチャ機能がありません。ユーザーの行動をもとにスコアを出し、そのスコアに応じてバックエンド側で処理を実装できます。
- ラベル機能はv2と同じ
- 正しく機械学習させるにはウェブサイト全体にrecaptchaのスクリプトを埋め込む必要があります。
- フロント側はJSでrecaptcha apiにトークンの発行を求めます
```javascript
<script src="https://www.google.com/recaptcha/api.js?render=_reCAPTCHA_site_key"></script>
<script>
grecaptcha.ready(function() {
    grecaptcha.execute('_reCAPTCHA_site_key_', {action: 'homepage'}).then(function(token) {
      //tokenをフォームに入れる
       ...
    });
});
</script>
```
## 認証の流れ
アクセスしてからの行動データを元に機械学習でスコア化してその数値を返します(0~1の間)。値が高い程人間の可能性が高いと判断し、
低ければbotの可能性が高いとrecaptcha v3が判断します。

フロントエンドでrecaptcha apiにリクエストを投げて、tokenが返ってくるのでフォームに値を保存する。
フォーム内容がバックエンドに届いた時、トークンとシークレットキーをapiに送ることでリクエストの情報が返ってきます。
```
{
  "success": true|false,      // whether this request was a valid reCAPTCHA token for your site
  "score": number             // the score for this request (0.0 - 1.0)
  "action": string            // the action name for this request (important to verify)
  "challenge_ts": timestamp,  // timestamp of the challenge load (ISO format yyyy-MM-dd'T'HH:mm:ssZZ)
  "hostname": string,         // the hostname of the site where the reCAPTCHA was solved
  "error-codes": [...]        // optional
}
```
この情報を元にどんな流れにするかをするかバックエンド側で実装できます。
<img src="https://i.gyazo.com/c71aefabf1b57d7558a1117625ab2f65.png" width="500">