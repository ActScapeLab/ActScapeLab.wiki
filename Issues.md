# 目次
* [[What's this?|Issues#whats-this]]
* [[基本の使い方|Issues#基本の使い方]]
* [[テンプレートの活用|Issues#テンプレートの活用]]
* [[オプション機能|Issues#オプション機能]]

<br/>


# What's this?
リポジトリのデータが提供するアプリケーションや機能に対して、バグ報告を行ったり、改善案の議論を行ったりするために利用することのできるGitHubの機能です。

研究室としては各自の書いたプログラムに対してコメントしたり、動作内容に対して議論をするために利用することができます。

ScrapBoxのような場所で議論していると、議論の対象となるコードを見ながら議論することができませんが、ここではコードに対して直接コメントを付けることができ、プログラムを説明するための便利な機能を多数取り揃えている点に価値があります。

![image](images/Issues/issues_home.png)



# 基本の使い方
1. Issuesをつけたいリポジトリを開き，Issuesタブを開く
    - コードレビューの場合は当該コードをGitHubで開き，レビューしたいコードの行番号を選択する．（複数行選択する場合はShiftやCtrlを使う）横に表示されるメニューボタンからissueを立ち上げる
    ![image](images/Issues/code_review.png)
1. 「New issue」をクリックし，Issuesのタイトルと内容を記載する
1. 「Submit issue」をクリックすると，Issueが作成される



# テンプレートの活用
上記の手法はフォーマット（枠組み）を定めずにIssueを記載するため，ほしい情報を安定して記載してもらえるとは限りません

バグ修正などの際には「最低限この情報は入れてほしい」というものがあることも多いため，そのようなときにはテンプレートを作成することで，ユーザーに情報を入れてもらうよう誘導します

[テンプレートの作成方法と使い方](https://docs.github.com/ja/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository)



# オプション機能
## Labels
Issuesには単純なバグ報告だけではなく，様々な修正案やより良い実装の提案を行うことができます

提示されたIssueがどのような種類の内容になっているのかを分かりやすくするために付与する物がLabelです

複数の種類の内容を横断的に含む場合には，複数のLabelをつけることもできます

### ラベルの種類
|ラベル名|内容|
|:---:|:---|
|bug|予期せぬ挙動（バグ）を発見した際に行う報告|
|documentation|READMEやWikiを始めたドキュメントに対する改善や追加の提案|
|duplicate|同様の問題がすでにIssuesやPull Requestに存在する|
|enhancement|新機能のリクエストなど，リポジトリのブラッシュアップを目的とした要求|
|good first issue|一連のIssuesの中で最も分かりやすい問題提起になっているもの|
|help wanted|プログラム自体の問題ではないものの，解決方法が分からない問題|
|invalid|当該のIssueがすでに無効になったことを示す|
|question|`help wanted` に比べてさらに詳細な情報を要求する|
|wontfix|作業が継続できないような問題に対して修正を要求する|


## Assignees
提起されたIssueが特に開発メンバーの誰に当てたものか明示できる場合には明示することで早期の問題解決を促すことができる

AssignされたメンバーにはメールでIssueが来たことを通知することができる


## Milestone
マイルストーンは適当な開発テーマに対してどの程度の問題が残留しているのかを管理するために利用することができる

複数のIssuesをマイルストーンに登録しておき，それがCloseされた割合を表示することができるため，開発の進捗状況が分かりやすい

* [Milestoneの詳細な使用方法（Git公式）](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones)

* [Milestoneの詳細な使用方法（ブログ）](https://atmarkit.itmedia.co.jp/ait/articles/1704/28/news032_4.html)

