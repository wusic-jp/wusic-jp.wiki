## 概要
- 「すぐに作業できないが修正箇所を見つけた」「権限がないので作業できないが修正箇所を見つけた」等のケースにおいて、修正箇所をメモする場所（リポジトリで作成できる項目）です
- 詳細は以下を参考にしてください
  - https://docs.github.com/ja/issues/tracking-your-work-with-issues/about-issues

## 登録方法

- `issues`を押下
<img src="/wusic-jp/wusic-jp/wiki/img/issuesUpdate_001.PNG" width="700">

- `New issue`からissueを新規作成
<img src="/wusic-jp/wusic-jp/wiki/img/issuesUpdate_002.PNG" width="700">

- titleとdescriptionを記入
  - 可能であればdescriptionはコードレベルで修正箇所を示したり修正後のイメージ画像を記載すると親切
  - 例）（画像↓）
<img src="/wusic-jp/wusic-jp/wiki/img/issuesUpdate_003.PNG" width="700">

## issueを修正する
- 修正方法は[サイト更新方法](/wusic-jp/wiki/サイト更新方法)を参考に実施
- コミット時に`close`フォーマットで記述すると自動的に、IssesがCloseされるのでpull request作成時にdescription内にissue番号を記載
  - 例）`close #1`
