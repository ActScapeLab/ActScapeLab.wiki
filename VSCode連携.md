# 目次
* [[Gitとの連携方法|VSCode連携#Gitとの連携方法]]
* [[Commit, Push, Pullのやり方|VSCode連携#Commit-Push-Pullのやり方]]
* その他の便利機能
    * [[ファイルの変更をすべて元に戻す|VSCode連携#ファイルの変更をすべて元に戻す]]
    * [[直前のコミットを元に戻す|VSCode連携#直前のコミットを元に戻す]]
    * [[branchの切り替え|VSCode連携#branchの切り替え]]
<br/>

# Gitとの連携方法

1. [[リポジトリを作成|基本操作#リポジトリの作成方法]]したり、[[Clone|基本操作#リポジトリのデータを自身のPCに保存する]]したりしておくことでローカルにリポジトリのフォルダを作成する
    > Tips: ctrlを押しながらリンクを踏むことで新しいタブにリンク内容が表示される
1. VSCodeを開き、リポジトリのフォルダをVSCodeへドラッグアンドドロップする
1. 「フォルダの作成者を信頼しますか？」というダイアログでは「信頼する」ボタンを押す

これでVSCodeがリポジトリのフォルダを読み込み、Gitをはじめとした諸機能（フォルダの階層表示等）を利用することができる



# Commit, Push, Pullのやり方
## 共通
上記の設定を行ったうえで左側にあるGitマーク![image](https://user-images.githubusercontent.com/101854188/179883447-724c1684-8145-4d53-bb73-b4ae391aacbe.png)を選択すると、変更点の一覧を表示することができる。

ここで適当なファイルを選択すると以下の画面のように変更点をハイライトした画面を見ることができる。
![image](https://user-images.githubusercontent.com/101854188/179884354-8ec7e54e-0d05-4936-96c8-a75b397f19bd.png)

また、デフォルトでは変更のあったファイルをただ列挙しているが、階層表示に切り替える場合は上のほうにある![image](https://user-images.githubusercontent.com/101854188/179883766-45ad5344-da46-4ef9-9fcb-1a818a2122c1.png)を押すことで変更できる<br/>
![image](https://user-images.githubusercontent.com/101854188/179884684-68e5f0ba-235e-4e0e-a3a5-705544bd48d1.png)
![image](https://user-images.githubusercontent.com/101854188/179884568-76a2fe0d-4a64-4b3f-9345-1a471df1d5c5.png)


## Commit
### 変更履歴をすべてCommitしたい場合
一般的にはこの方法でコミットを行っていけばよい
1. このメッセージボックスに変更内容を端的に表した一文（○○の変更を行った、○○のデータを追加した、など）を記入する

    <img src=https://user-images.githubusercontent.com/101854188/179887568-a5e93315-fd1b-4e8a-b774-6e4ff99ac1dc.png width=40%/>

1. メッセージと変更内容を記録するファイルに問題がなければ![image](https://user-images.githubusercontent.com/101854188/179887791-1503c4cf-1b7d-47d0-8ba9-76efecb96cfd.png)を押すことでコミットが行われる


### 変更履歴を部分的にCommitしたい場合
変更内容が多岐にわたり、複数の変更内容がある場合は、その項目ごとにコミットメッセージを付けてコミットする必要がある

この場合には「**ステージ**」というGitの機能を使っていく

0. 表示を[[階層表示に変更|VSCode連携#共通]]しておいたほうがフォルダ内のファイルを一括で選択することができるため便利
0. メッセージを付けたい変更内容について、ファイルやフォルダの横に表示されている![image](https://user-images.githubusercontent.com/101854188/179889389-c1e4ebcb-77bf-4fa8-89ee-974deef740aa.png)を押す
0. 記録したい内容がすべてステージに移動したら、メッセージを記入したうえで![image](https://user-images.githubusercontent.com/101854188/179887791-1503c4cf-1b7d-47d0-8ba9-76efecb96cfd.png)を押してコミットする

    <img src=https://user-images.githubusercontent.com/101854188/179889531-de5ad3a7-3110-416b-b670-94b036ad77cf.png width=40%/>


## Push
全ての変更をコミットするとVSCode上のGitの画面に「変更を同期する」というボタンが表示される

これを押すことで変更がPushされ、GitHubから変更済みの最新データを閲覧することができる

また，このボタンは共同編集者がいた場合，その変更内容をローカルに取り込むPullも同時に行っている

<img src=https://user-images.githubusercontent.com/101854188/179943899-4e7a3908-c87c-4e61-ac83-4cb91d8809aa.png width=40%/>


## Pull
Commitボタンの左側にあるメニューボタンを押すと、Pullという項目があるため、これを選択することでリモートリポジトリからデータをロードすることができる

<img src=https://user-images.githubusercontent.com/101854188/179945100-eceed8ff-3c40-4bce-89d4-e700bc937a69.png width=40%/>



# その他の便利機能
## ファイルの変更をすべて元に戻す
変更を取り消したいファイルやフォルダについて、それらの横に表示されている![image](https://user-images.githubusercontent.com/101854188/179946632-d506188d-72fc-45db-9f70-ff4cd7910f64.png)を押す

これにより、ファイルやフォルダの内容を最後にコミットされた際の状態までロールバックすることができる


## 直前のコミットを元に戻す
Commitボタンの左側にあるメニューボタンを押し、図のように項目をたどっていくと「直前のコミットを取り消す」という項目がある

これを選択すると、前のコミットが元に戻り、コミットメッセージを変更したり、コミットするファイルを変更することができる

<img src=https://user-images.githubusercontent.com/101854188/179947106-4e23a765-d24a-4913-90ed-a67afe658295.png width=40%/>


## branchの切り替え
VSCodeの左下にある![image](https://user-images.githubusercontent.com/101854188/179949222-3f053a2b-fe89-4c59-859e-a4f73c4f9e35.png)を選択し、上側に以下のような選択画面が出ることを確認する

選択画面で切り替えたい（新規作成したい）ブランチを選択することでブランチの切り替えを行うことができる

![branch](https://user-images.githubusercontent.com/101854188/179949501-8f5f5fa8-04ef-4976-8fe6-01183f92ffeb.png)

