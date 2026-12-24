# 間取りエディタ（PWA版）

## 中身
- index.html … アプリ本体
- manifest.webmanifest … アプリ名・アイコンなどの設定
- sw.js … オフラインで動かすためのファイル
- icons/ … アイコン

## GitHub Pages に置く手順（PCのブラウザで作業）
1. GitHub にサインインし、右上の「＋」→「New repository」。
   - Repository name：madori-editor
   - 公開範囲：Public（無料プランで GitHub Pages を使うには Public が必要です）
   - 「Create repository」
2. 作成したリポジトリで「uploading an existing file」（または「Add file」→「Upload files」）を開き、
   このフォルダの中身（index.html、manifest.webmanifest、sw.js、README.md、icons フォルダ）をまとめてドラッグ。
   下の「Commit changes」を押す。
3. 「Settings」→ 左メニューの「Pages」。
   - Source：Deploy from a branch
   - Branch：main ／ (root) を選んで「Save」
4. 1〜2分待つと、ページ上部に URL が表示されます。
   例：https://ユーザー名.github.io/madori-editor/

## 端末に入れる
- Android（Chrome）：URL を開く →右上の「︙」→「アプリをインストール」または「ホーム画面に追加」
- iPad（Safari）：URL を開く →共有ボタン →「ホーム画面に追加」
ホーム画面のアイコンから起動すると、全画面で動きます。一度開けば圏外でも使えます。

## これまでの間取りを移す
1. Claude 上の間取りエディタで「データ」→「コピー」。
2. コピーした文字を、メモアプリやメールなどで移し先の端末に送る。
3. インストールしたアプリで「データ」→ 欄に貼り付け →「貼り付けた内容を読み込む」。
インストール版では「ファイルに保存」「ファイルを選ぶ」も使えます。

## 更新するとき
1. 新しい index.html で上書きアップロードする。
2. sw.js の 1行目近くにある VERSION（例：'madori-v1'）を 'madori-v2' のように変えてアップロードする。
3. 端末でアプリを開き直すと新しい版になります（反映されないときは、もう一度開き直してください）。

## 注意
- 間取りのデータは端末ごと・アプリごとに保存され、ほかの端末とは自動では同期しません。
- 端末の故障などに備えて、ときどき「ファイルに保存」でバックアップしてください。
