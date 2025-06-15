# 開発者向け開発のやり方

## 前提
- VScode
- Node.js
- git
- インターネット

## 環境整備

### ダウンロード(clone)
```bash
$ git clone https://github.com/sonneko/sf25-site-temporary.git
$ cd sf25-site-temporary
```
VScodeでこのディレクトリを開いておく。以下VScodeのterminalで実行する。

### 依存関係インストール・開発サーバー実行 or ビルド&静的サーバー開始
```
$ npm install

$ npm run dev
$ # or
$ npm run build
$ npm run start
```

### 実際に開発する
ブランチをdevelopから切る(新しく作成する)
```
$ git checkout develop
$ git branch [branch_name] -m
```
ブランチ名は、
feature/[したいことがわかる英語・ハイフン区切り]: 機能追加
fix/[...]: バグ修正
update/[...]: コードリファクタリングなど
にすること

開発......(適宜、既に設定されてる開発ツールを使うこと推奨)
ひと段落ついたら毎度ちゃんとした名前(英語)でcommitしてね
(これ)[https://qiita.com/itosho/items/9565c6ad2ffc24c09364]のライト版を適用する
途中からpull request(PR)出してそれに随時、説明を殴り書きしてもよい。
(git pushしたら、このレポジトリのブラウザのトップページにPR作成のボタンが出現する)

マージ前に
```
npm run full-check
```
が全部通ることを確認する。
developブランチはいつでも品質に高い状態に保つ。(checkはマージ前だけでいいです。)
PR作成して、マージ・ブランチ削除
マージする時は一言言ってもらえると助かる。
ローカルのブランチも削除を忘れずに
```
git branch [branch_name] -d
```
別のトピックブランチがマージされて、開発の途中でその更新を取り入れたかったら
developからマージしてください。他のトピックブランチから直接マージは避ける。
開発中のブランチ上で、
```
git merge develop
```
