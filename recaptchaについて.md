# recaptchaの簡単な説明（v２の場合）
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

<img src="https://i.gyazo.com/0ce38360545c4848b3d51bc292ae81d5.png" width="500">

### メモ
https://developers.google.com/recaptcha/docs/display
https://developers.google.com/recaptcha/docs/verify