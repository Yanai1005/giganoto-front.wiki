# Phaser.js
### メインの開発ファイル
`src/games/scenes/GameScene.js`  
このファイルでゲームロジックを実装：  
* preload(): 画像や音声などのアセット読み込み
* create(): ゲームオブジェクトの初期化・配置
* update(): フレームごとの更新処理（移動、衝突判定など）

### ゲーム設定
`src/games/game.js`    
ゲーム全体の設定を変更する場合：
* 画面サイズ (width, height)
* 物理エンジンの設定 (physics)
* 背景色 (backgroundColor)
* シーンの追加