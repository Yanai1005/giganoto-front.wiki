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

### 新しいシーンの追加方法
1. `src/games/scenes/`に新しいファイルを作成（例：`MenuScene.js`）
2. シーンクラスを作成
```javascript
import Phaser from 'phaser';

class MenuScene extends Phaser.Scene {
    constructor() {
        super({ key: 'MenuScene' });
    }
    
    create() {
        // メニュー画面の実装
    }
}

export default MenuScene;
```
3. `game.js`にシーンを追加
```javascript
import MenuScene from './scenes/MenuScene';

const config = {
    scene: [MenuScene, GameScene]  // 配列に追加
};
```

### アセット（画像・音声）の配置と読み込み
**配置場所：**
```
public/
└── assets/
    ├── images/
    │   ├── player.png
    │   └── enemy.png
    └── sounds/
        └── jump.mp3
```

**読み込み方法：**
```javascript
preload() {
    // 画像読み込み
    this.load.image('player', '/assets/images/player.png');
    this.load.image('enemy', '/assets/images/enemy.png');
    
    // 音声読み込み
    this.load.audio('jump', '/assets/sounds/jump.mp3');
}

create() {
    // 使用
    this.player = this.add.sprite(100, 450, 'player');
}
```

### デバッグモードの有効化
`src/games/game.js`でデバッグモードを有効にすると、当たり判定が可視化されます：
```javascript
const config = {
    physics: {
        default: 'arcade',
        arcade: {
            gravity: { y: 300 },
            debug: true  // デバッグモード有効化
        }
    }
};
```