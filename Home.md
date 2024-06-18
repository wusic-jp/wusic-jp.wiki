# wusic.jp運用マニュアル

## 構成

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

## イベント更新方法

### ケース

- イベントの追加／削除

### 手順

#### 追加

- Firebase管理画面にログイン
- 管理画面左部メニューからFirestore Databaseをクリックする
- 画面中央の「ドキュメントの追加」をクリックする
- ドキュメントID欄の横にある「自動ID」をクリックし、ドキュメントID欄にランダム生成のIDを格納する
- 以下のフィールドをカッコ内のタイプで作成し、それぞれの情報を値の欄に格納する
    - date(timestamp): 開催日(日付のみ入力。時刻は空欄にする)
    - desc(string): 概要テキスト
    - name(string): イベント名
    - url(string): イベント情報URL(任意)
- 保存をクリックする

#### 削除

- 「ドキュメントの追加」の下にあるドキュメントIDを襦袢にクリックし、右側に表示される情報から削除したいイベントを探す
- 削除したいイベントが見つかったタイミングで、ドキュメントIDにマウスオーバーした際に現れる3点リーダーをクリックする
- 「ドキュメントを削除」をクリックする

## サイト更新方法

### ケース

- 会員の増減
- 生徒代表の変更
- その他Firebase上で更新ができない修正をサイトに加えるとき

### 手順

- リポジトリのmainブランチから、編集用のブランチを切る
    - ブランチに関する考え方については、下記参考欄のGit flowを参照
- リポジトリ内の「public」ディレクトリ内を修正する
    - 「public」ディレクトリ内の内容が本番サイトに公開される
    - publicディレクトリのhtmlをブラウザで開くことにより、表示確認を行うことができる
- 修正完了後、作成したブランチからmainブランチへpull requestを作成
- 作業者以外が確認の上、mergeを行い、mainブランチにmergeが完了したタイミングでGitHub Actionsによるデプロイが開始される
- GitHubの「Actions」タブで、最新のworkflowの左に緑のチェックマークがついていることを確認する
    - 10分以上待ってもついていない場合、再実行(re-run)する
        - 再実行の方法：https://developer.mamezou-tech.com/blogs/2022/04/14/github-actions-workflow-rerun-individual-jobs/
- GitHub Actionsでのデプロイが完了したことを確認し、wusic.jpにブラウザからアクセスし、修正が反映されていることを確認して完了

### 参考

- Git flow
    - Gitでソースコードを管理する際の代表的な運用方法(考え方)
        - https://zenn.dev/mo_ri_regen/articles/about-git-flow
    - 事故を未然に防ぐために有用
        - mainブランチを直接変更してpushしてしまうと、検証ができないまま本番環境が更新されてしまう
    - 現状のwusic.jpでは、developブランチを省略する形でGit flowを運用している

## 各種アカウント管理

- Webサイトの運用には適切なアカウント管理が必要です。
- 新規で管理を担当する方が増えた場合、GitHubリポジトリ, Firebaseプロジェクトへのアクセス権を付与してください。
- また、不要となった権限は定期的に棚卸しのうえ削除することをおすすめします。

### GitHub

#### メンバー追加

- wusic-jpオーガナイゼーションのメンバーアカウントでログインした状態でwusic-jpオーガナイゼーションのPeopleページを開く
    - https://github.com/orgs/wusic-jp/people
- 下記ページに従って招待する
    - https://docs.github.com/ja/organizations/managing-membership-in-your-organization/inviting-users-to-join-your-organization#inviting-a-user-to-join-your-organization

#### メンバー削除

- wusic-jpオーガナイゼーションのメンバーアカウントでログインした状態でwusic-jpオーガナイゼーションのPeopleページを開く
    - https://github.com/orgs/wusic-jp/people
- 下記ページに従って削除する
    - https://docs.github.com/ja/organizations/managing-membership-in-your-organization/removing-a-member-from-your-organization#revoking-the-users-membership

### Firebase

- 下記ページに従って追加または削除を行う
    - https://support.google.com/firebase/answer/7000272