# 匿名VJコメント

## できること
- QRから匿名投稿
- `view.html`でニコニコ風に横流し
- `admin.html`で確認・全削除
- 別PCからHDMI→キャプチャーボード→Resolumeへ入力

## 1. Firebaseを作る
1. Firebase Consoleで新規プロジェクト
2. Webアプリを追加
3. Realtime Databaseを作成
4. 表示された設定値を `firebase-config.js` に貼る
5. Realtime Database > ルールに `database.rules.json` の内容を貼って公開

## 2. GitHub Pagesで公開
1. GitHubで新規Publicリポジトリを作る
2. このフォルダ内のファイルを全部アップロード
3. Settings > Pages
4. Sourceを Deploy from a branch
5. Branchを main / root にしてSave

公開URL例:
- 投稿: `https://ユーザー名.github.io/リポジトリ名/`
- 表示: `https://ユーザー名.github.io/リポジトリ名/view.html`
- 管理: `https://ユーザー名.github.io/リポジトリ名/admin.html`

## 3. QRコード
投稿URLをChromeで開き、共有メニューの「QRコードを作成」を使う。

## 本番
別PCで `view.html` を全画面表示し、HDMIをキャプチャーボード経由でResolumeへ。
背景を黒のまま使い、Resolume側で Add / Screen 合成にするのが簡単。
