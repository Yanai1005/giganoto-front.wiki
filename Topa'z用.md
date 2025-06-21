ここにちょこちょこかいていく




# 技術
## フロント
### Home画面
〈使用技術〉
*  Battery Status API
*  Network Information API


### Game画面
#### ゲームの種類
* 釣りマスター3D(仮)
  * 使用技術  
　　Three.js     
　　Phaser.js  
　　Web HID API（Joy-con）
## インフラ
使用技術
- 仮
アーキテクチャ図

## その他
**GitHub上のCopilotと壁打ちしてIsuue作成**
<img width="1440" alt="スクリーンショット 2025-06-20 16 53 05" src="https://github.com/user-attachments/assets/e0352ee6-e620-459c-adaf-2bc9634e2bed" />

**GitHub Copilotコードレビューのカスタム命令**
[プレビュー版リリース](https://github.blog/changelog/2025-06-13-copilot-code-review-customization-for-all/)（6/13）が最近知って試してみました
例があるため簡単に[こんな風](https://github.com/Yanai1005/giganoto-front/blob/main/.github/copilot-instructions.md)に設定しました。

<img width="965" alt="スクリーンショット 2025-06-21 2 12 42" src="https://github.com/user-attachments/assets/781ad6a5-acd2-4517-a65f-dc1ed792e104" />

**Amazon Q CLI を使ってゲーム作成**   
遊んでました

https://qiita.com/Ya71/items/3b45e5bfe735d500f710

## 参考
[github.blog](https://github.blog/changelog/2025-06-13-copilot-code-review-customization-for-all/)  
[GitHub Copilot にカスタム指示を追加](https://copilot-instructions.md/)   
[GitHub Copilotにissueを作成してもらう！](https://aadojo.alterbooth.com/entry/2025/05/20/161502)



# ゲーム説明
### 釣りマスター3D(仮) 

#### 〈ゲーム概要〉  
最近釣りに
リアルな3Dの池で魚を釣り上げる、シンプルな釣りゲーム。 
魚とのファイトは2種類のミニゲームで再現。  
釣果で得たポイントで装備を強化し、さらなる大物や珍しい魚をコレクションしていく楽しさが味わえる。
　　
### 〈遊び方〉  
#### ①キャスト  
「キャスト」ボタンで池に釣り糸を投げる。  
#### ②ファイト    
魚がヒットしたら、ミニゲーム（タイミング or テンション）で対決。  
#### ③ゲット＆スコア  
釣り上げるとポイント獲得。釣った魚は「図鑑」に記録される。  
#### ④強化  
貯めたポイントで「竿」や「リール」を強化    
#### ⑤再挑戦  
強化した装備で、さらなる大物や新しい魚を狙う！

### 〈主な機能〉
### 図鑑機能  
プレイヤーがこれまでに釣り上げた魚の種類、最大サイズ、など魚に関する情報を閲覧できるコレクション機能。  
新しい種類の魚を釣り上げるか、これまでの最大サイズ記録を更新すると、そのデータが自動的に図鑑に記録される。  
データはlocalStorageに保存されるため、プレイヤーはゲームを中断しても進捗を失うことはありません。  

### 釣り竿・リール強化機能
魚を釣り上げることで得られるスコア（ポイント）を使って、リールと釣り竿のレベルを上げることができる。    
強化することによって、ミニゲームの難易度が下がり、今まで連れなかった魚も釣れるようになる。   
釣り竿・リールを強化効果はそれぞれ異なり下のようになっている。  
#### ［釣り竿の強化効果］  
竿のレベルが上がるほど、池に出現する魚の最大サイズが大きくなり、レアな魚との遭遇率も上昇する。  
#### ［リールの強化効果］  
リールのレベルが上がると、魚とのバトル中に行われる「テンションミニゲーム」で、プレイヤーが魚を引っ張る力が強くなる。(ミニゲームの難易度が緩和される。)  





