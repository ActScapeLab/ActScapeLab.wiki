# 目次
* [[Gitとの連携方法|VSCode連携#Gitとの連携方法]]
* [[Commit, Push, Pullのやり方|VSCode連携#Commit-Push-Pullのやり方]]
* [[その他の便利機能|VSCode連携#その他の便利機能]]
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

また、デフォルトでは変更のあったファイルをただ列挙しているが、階層表示に切り替える場合は上のほうにある![image](https://user-images.githubusercontent.com/101854188/179883766-45ad5344-da46-4ef9-9fcb-1a818a2122c1.png)を押すことで変更できる
![image](https://user-images.githubusercontent.com/101854188/179884684-68e5f0ba-235e-4e0e-a3a5-705544bd48d1.png)
![image](https://user-images.githubusercontent.com/101854188/179884568-76a2fe0d-4a64-4b3f-9345-1a471df1d5c5.png)


## Commit
### 変更履歴をすべてCommitしたい場合
一般的にはこの方法でコミットを行っていけばよい
1. このメッセージボックスに変更内容を端的に表した一文（○○の変更を行った、○○のデータを追加した、など）を記入する<br/>
    ![image](https://user-images.githubusercontent.com/101854188/179887568-a5e93315-fd1b-4e8a-b774-6e4ff99ac1dc.png)
1. メッセージと変更内容を記録するファイルに問題がなければ![image](https://user-images.githubusercontent.com/101854188/179887791-1503c4cf-1b7d-47d0-8ba9-76efecb96cfd.png)を押すことでコミットが行われる


### 変更履歴を部分的にCommitしたい場合
変更内容が多岐にわたり、複数の変更内容がある場合は、その項目ごとにコミットメッセージを付けてコミットする必要がある

この場合には「**ステージ**」というGitの機能を使っていく

0. 表示を階層表示に変更しておいたほうがフォルダ内のファイルを一括で選択することができるため便利
0. メッセージを付けたい変更内容について、ファイルやフォルダの横に表示されている![image](https://user-images.githubusercontent.com/101854188/179889389-c1e4ebcb-77bf-4fa8-89ee-974deef740aa.png)を押す
0. 記録したい内容がすべてステージに移動したら、メッセージを記入したうえで![image](https://user-images.githubusercontent.com/101854188/179887791-1503c4cf-1b7d-47d0-8ba9-76efecb96cfd.png)を押してコミットする<br/>
    ![image](https://user-images.githubusercontent.com/101854188/179889531-de5ad3a7-3110-416b-b670-94b036ad77cf.png)



## Push


## Pull


# その他の便利機能
## ファイルの変更をすべて元に戻す


## 直前のコミットを元に戻す


## branchの切り替え
