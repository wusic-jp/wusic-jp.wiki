## 概要

ここには「女子大学生ICT駆動ソーシャルイノベーションコンソーシアム」のWebサイト https://wusic.jp/ の運用に関する情報をまとめています。

![wusic.jp mainvisual](https://wusic.jp/img/hero-image.png)

## Webサイトの構成

下図のように各種ツールを使ってWebサイトを構成しています。

<img src="/wusic-jp/wusic-jp/wiki/img/img_composition.jpg" width="700">

各ツールの役割については以下の通りです。

### Firebase Hosting

- Firebase内の機能のひとつ
- 静的なWebサイトのホスティング機能
- wusic.jpのホスティングで使用

### Firebase Firestore

- Firebase内の機能のひとつ
- データベース機能
- イベントの管理に使用

### GitHubリポジトリ

- Gitベースのコード管理サービス
- wusic.jpのソースコード管理に使用

### GitHub Actions

- GitHub内のワークフロー機能
- wusic.jpのmainブランチに変更が走ったタイミングでmainブランチの内容をFirebase Hostingにデプロイするために使用

## 各種アカウント管理

- Webサイトの運用には適切なアカウント管理が必要です。
- 新規で管理を担当する方が増えた場合、GitHubリポジトリ、Firebaseプロジェクトへのアクセス権を付与してください。
- また、不要となった権限は定期的に棚卸しのうえ削除することをおすすめします。

## GitHub

### メンバー追加

- wusic-jpオーガナイゼーションのメンバーアカウントでログインした状態でwusic-jpオーガナイゼーションのPeopleページを開く
    - https://github.com/orgs/wusic-jp/people
- 下記ページに従って招待する
    - https://docs.github.com/ja/organizations/managing-membership-in-your-organization/inviting-users-to-join-your-organization#inviting-a-user-to-join-your-organization

### メンバー削除

- wusic-jpオーガナイゼーションのメンバーアカウントでログインした状態でwusic-jpオーガナイゼーションのPeopleページを開く
    - https://github.com/orgs/wusic-jp/people
- 下記ページに従って削除する
    - https://docs.github.com/ja/organizations/managing-membership-in-your-organization/removing-a-member-from-your-organization#revoking-the-users-membership

## Firebase

- 下記ページに従って追加または削除を行う
    - https://support.google.com/firebase/answer/7000272

## 運用方法

＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝<br>
__★別ページに作成して完成したらリンクを貼る__<br>
＝＝＝＝＝＝＝＝＝＝＝＝＝＝＝
