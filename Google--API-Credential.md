# ライブラリ
Googleアカウントでログインできるように、以下のライブラリーを使っています。  
リポジトリ：https://github.com/laravel/socialite/tree/2.0

# Google+ API Credentialを作成手順
以下のURLをアクセスして、Google+ APIをEnableする。  
https://console.developers.google.com/apis/library/plus.googleapis.com

Enableしてから、Create CredentialsのOAuth client IDを選択する。  
![Screen Shot 2019-11-01 at 10 40 59](https://user-images.githubusercontent.com/40752726/67996743-1f2e5400-fc94-11e9-919d-68ac919f6916.png)

以下の画像の通りを進めましょう。  
![Screen Shot 2019-11-01 at 10 44 17](https://user-images.githubusercontent.com/40752726/67996832-9663e800-fc94-11e9-9864-fc342478e740.png)

Credential作成したら、以下の画像の通り、client id・client secretがわかります。
![Screen Shot 2019-11-13 at 10 49 52](https://user-images.githubusercontent.com/40752726/68725947-5fca8d80-0603-11ea-8385-0d4418fd0cc4.png)

client id・client secretをコピーして、この[ファイル](https://github.com/dachoa1995/task-management/blob/fe03815fc9425c01817bfbce2d9040f10a94d01e/config/services.php#L38)でclient id・client secretを差し替えしてください。  

Googleアカウントでログインできるようになっているか、以下のURLで確認しましょう。  
http://{your domain}/auth/google/