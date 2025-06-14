# 手順
### 1. ゲームフォルダの作成
```
src/games/
├── your-game-type/
│   ├── game.js          # メインのゲーム初期化ファイル
│   ├── scenes/          # Phaserシーン
│   │   └── GameScene.js
│   └── assets/          # ゲーム用アセット（オプション）
```
### 2. game.js の作成
`javascript// src/games/your-game-type/game.js`
```
import Phaser from 'phaser';
import GameScene from './scenes/GameScene.js';

export const initializeGame = (container) => {
    const config = {
        type: Phaser.AUTO,
        width: 800,
        height: 600,
        parent: container,
        backgroundColor: '#1a1a2e',
        physics: {
            default: 'arcade',
            arcade: {
                gravity: { y: 0 }, // ゲームタイプに応じて調整
                debug: false
            }
        },
        scene: [GameScene]
    };

    const game = new Phaser.Game(config);
    return game;
};
```
### 3. GameScene.js の作成

`javascript// src/games/your-game-type/scenes/GameScene.js`
```
import Phaser from 'phaser';

class GameScene extends Phaser.Scene {
    constructor() {
        super({ key: 'GameScene' });
    }

    preload() {
        // アセットのロード
    }

    create() {
        // ゲームオブジェクトの作成
    }

    update() {
        // ゲームループ
    }
}

export default GameScene;
```
### 4. games.json への追加
新しいゲームタイプを gameTypes に追加
```
json{
  "gameTypes": {
    "your-game-type": {
      "name": "あなたのゲーム",
      "description": "ゲームの説明",
      "controls": "操作方法の説明",
      "modulePath": "../games/your-game-type/game.js"
    }
  }
}
```
### 新しいゲームを games 配列に追加
```
json{
  "games": [
    {
      "id": 4,
      "title": "Your Amazing Game",
      "description": "素晴らしいゲームの説明",
      "image": "https://example.com/game-image.jpg",
      "path": "/game",
      "gameType": "your-game-type"
    }
  ]
}
```