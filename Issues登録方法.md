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

- assigneees等は適宜指定してください
  - 参考：[GitHub の他のユーザに Issue およびプルリクエストをアサインする](https://docs.github.com/ja/issues/tracking-your-work-with-issues/assigning-issues-and-pull-requests-to-other-github-users)

## issueを修正する
- 修正方法は[サイト更新方法](https://github.com/wusic-jp/wusic-jp/wiki/%E3%82%B5%E3%82%A4%E3%83%88%E6%9B%B4%E6%96%B0%E6%96%B9%E6%B3%95)を参考に実施
- コミット時に`close`フォーマットで記述すると自動的に、IssesがCloseされるのでpull request作成時にdescription内にissue番号を記載
  - 例）`close #1`
