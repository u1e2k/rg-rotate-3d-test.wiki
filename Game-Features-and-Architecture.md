# ゲーム機能とシステム設計 (Game Features & Architecture)

本プロジェクトは、ANBERNIC RG Rotate（720×720 正方形画面、Mali-G52 MP2、十字キー＆物理ボタン）のハードウェア特性を最大限に引き出すための **マルチモード・ベンチマークスイート** です。

各機能の詳細解説は、以下の専用ページへ分割して整理しています。

---

## 🏗️ 全体アーキテクチャ概要

```
[起動 (Boot)]
      │
      ▼
┌─────────────────────────────────────────────────────────────────┐
│  モード選択ランチャー (Launcher / Hub)                           │
│  - 十字キー左右 / 上下で選択 / Aボタン決定                      │
│  - 各モードの概要・操作法・技術ターゲット表示                    │
└──────┬──────────┬──────────┬──────────┬──────────┬──────────────┘
       │          │          │          │          │
       ▼          ▼          ▼          ▼          ▼
   【Mode 1】 【Mode 2】 【Mode 3】 【Mode 4】 【Mode 5】
   基本3D     三國無双    宇宙/SF    オープン   ダンジョン探索
   アクション   大群ベンチ  ドッグ    ワールド   ボス＆動的光源
   (Sandbox)  (Musou)    ファイト   (Terrain)  (Dungeon)
```

---

## 🎮 各ベンチマークモード詳細ドキュメント

| モード名 | 実機スクリーンショット | 検証技術・アーキテクチャ | 詳細ドキュメント |
|---|:---:|---|:---:|
| **1. 基本3Dアクション ＆ フライト** | ![Mode 1](images/screenshot.png) | 十字キー旋回、自動カメラ追従、階段昇降、リフト、物理ブロックタワー崩壊、飛行機シームレス搭乗 | [📖 Mode 1 解説](Mode-1-Basic-Sandbox) |
| **2. 三國無双 大群ベンチマーク** | ![Mode 2](images/screenshot_musou.png) | MultiMesh 1 Draw Call 描画、100体兵士密集、2D平面距離AI、放物線薙ぎ払い吹っ飛ばし | [📖 Mode 2 解説](Mode-2-Musou-Horde) |
| **3. 宇宙ドッグファイト** | ![Mode 3](images/screenshot_space_dogfight.png) | 3D無重力フライト（ピッチ/ロール/バレルロール）、アステロイド小惑星群、自動ロックオンHUD、敵編隊AI | [📖 Mode 3 解説](Mode-3-Space-Dogfight) |
| **4. オープンワールド ＆ 地形LOD** | ![Mode 4](images/screenshot_openworld_live.png) | 5×5 チャンク動的ストリーミング、高低2段階距離LOD、大気フォグ、MultiMesh植生、4輪サスペンションバギー | [📖 Mode 4 解説](Mode-4-Open-World-Terrain) |
| **5. ダンジョン探索 ＆ 巨大ボス** | ![Mode 5](images/screenshot_dungeon_live.png) | 石造り円形ボスアリーナ、動的光源ストレステスト（2灯 ↔ 6灯）、Z注目ロックオン、無敵ステップ回避、予兆衝撃波AI | [📖 Mode 5 解説](Mode-5-Dungeon-Boss-Battle) |

---

## 🧩 共通基盤フレームワーク

すべての検証モードおよび今後の新規3Dゲーム制作で共通して利用できるモジュール群です：

- **[共通フレームワーク設計 (Game Framework Architecture)](Game-Framework-Architecture)**:
  - **汎用インタラクティブ・システム (`Interactable`)**: 接近時のHUDプロンプト表示とAボタン実行の統一。
  - **共通ポーズ＆設定メニュー (`CommonPauseMenu`)**: Startボタンで完全自律動作し、感度調整・安全なランチャー復帰を提供。
  - **プロシージャル音響エンジン (`SoundManager`)**: 外部音声ファイルゼロでPCM波形を数式合成。
  - **リアルタイム物理ボタンインジケーター**: 画面下部に全ボタンの入力状態を即時可視化。

---

## 🔗 関連ドキュメント
- [🏠 Home に戻る](Home)
- [🕹️ 操作体系とキーバインド](Controls-and-Keybindings)
- [⚡ 60 FPS パフォーマンス最適化](Performance-and-60FPS-Tuning)
- [🎮 Godot 物理ボタン対応表](Godot-Button-Mapping)
- [🤖 Android ビルド & ADB 手順](Android-Build-and-ADB-Workflow)
