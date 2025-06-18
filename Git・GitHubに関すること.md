# Git・GitHubの決め事
## ブランチの命名規則
- 自分の名前/develop/自分が担当するissue番号
例） yanai/develop/issue5 

## コミットメッセージ
1.何をしたかを書く
* add  機能追加
* modify  機能修正
* wip  わからない場合

2.issue番号を書く  
自分が担当しているissue番号を書く  

3.変更した内容の概要を書く  
コミットメッセージの例  
```bash
[add] #6 ⚪︎⚪︎を実装
```
PRする先は必ずreleaseブランチにすること

![image](https://github.com/user-attachments/assets/2300223c-959e-4cf2-9ace-af09d873dd5e)


## ブランチ取得
```
git fetch origin
git checkout ブランチ名
``` 
### CopilotにIssueを作成

[参考](https://aadojo.alterbooth.com/entry/2025/05/20/161502)
## Labelの更新
labelを設定したいリポジトリのディレクトリに移動します。
```bash
cd {ディレクトリパス}
```
--token でアクセストークンを設定し、 --labels でJSONファイルを指定します。
```bash 
github-label-setup --token {Githubのアクセストークン} --labels labels.json Yanai1005/giganoto-front
```


# 参考
[GitHubでブランチの命名規則を制限する方法](https://qiita.com/taclose/items/dc9eb04b97f2fbcb6fb1)
[GitHubのLabelをjsonファイルで一括登録する](https://zenn.dev/suzu_prog/articles/5864ad2544b465)
