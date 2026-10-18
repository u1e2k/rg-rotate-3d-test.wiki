# RG Rotate 3D Game Development Wiki

ようこそ！本Wikiは、**ANBERNIC RG Rotate**（3.5インチ 720×720 正方形液晶・十字キー＆物理ボタン搭載・アナログスティック非搭載）をターゲットにした **Godot 4 による3Dゲーム開発ナレッジベース** です。

本リポジトリで確立した「60 FPS描画チューニング」「スティックレス3D操作体系」「物理ボタンマッピング」「乗り物＆インタラクション設計」などを、今後の別の3Dゲーム制作にもそのまま応用・再利用できるよう体系化してまとめています。

---

## 🎮 実機検証済マルチモード・ベンチマークスイート

起動時の **モード選択ハブ (Launcher Hub)** から、十字キーとAボタンで各検証モードを即座に切り替え可能です：

| 1. 基本3Dアクション & フライト | 2. 三國無双 大群ベンチマーク |
| :---: | :---: |
| [![Mode 1](images/screenshot.png)](Mode-1-Basic-Sandbox) | [![Mode 2](images/screenshot_musou.png)](Mode-2-Musou-Horde) |
| [📖 Mode 1 詳細解説を読む](Mode-1-Basic-Sandbox)<br>十字キー旋回、階段昇降、リフト、物理ブロック、飛行機搭乗テスト | [📖 Mode 2 詳細解説を読む](Mode-2-Musou-Horde)<br>MultiMesh 1 Draw Call、100体兵士密集、薙ぎ払い吹っ飛ばし |

| 3. 宇宙ドッグファイト (60 FPS) | 4. オープンワールド & 地形LOD (60 FPS) |
| :---: | :---: |
| [![Mode 3](images/screenshot_space_dogfight.png)](Mode-3-Space-Dogfight) | [![Mode 4](images/screenshot_openworld_live.png)](Mode-4-Open-World-Terrain) |
| [📖 Mode 3 詳細解説を読む](Mode-3-Space-Dogfight)<br>3D無重力フライト、自動ロックオンHUD、誘導ミサイル、敵機AI | [📖 Mode 4 詳細解説を読む](Mode-4-Open-World-Terrain)<br>25チャンクストリーミング、高低LODメッシュ、MultiMesh植生、4輪バギー走破 |

| 5. ダンジョン探索 & 巨大ゴーレムボス (60 FPS) |
| :---: |
| [![Mode 5](images/screenshot_dungeon_live.png)](Mode-5-Dungeon-Boss-Battle) |
| [📖 Mode 5 詳細解説を読む](Mode-5-Dungeon-Boss-Battle)<br>石造りダンジョン回廊、動的光源ストレステスト、Z注目ロックオン、緊急無敵ステップ回避、予兆衝撃波リングを放つ大型ボスAI |

---

## 📚 ドキュメント一覧 (Table of Contents)

### 🕹️ 操作・入力設計
- **[操作体系とキーバインド (Controls & Keybindings)](Controls-and-Keybindings)**
  - スティックレス3D操作の設計思想（十字キー旋回＋自動カメラ追従）
  - 各モード（徒歩・飛行機・無双・宇宙・バギー・ダンジョン）の操作一覧表
  - 任天堂スタイル「Yダッシュ＋Bジャンプ/回避」の人間工学
  - メニュー復帰時の誤ジャンプ防止（入力抑制タイマー）＆ 乗り物搭乗デバウンス
- **[Godot 4 物理ボタンマッピング仕様 (Godot Button Mapping)](Godot-Button-Mapping)**
  - RG Rotate 実機ボタンと Godot 4 Joypad インデックスの完全対応表
  - **最大の罠**: `JOY_BUTTON_START` は `6`（7ではない！）
  - アクション共有時の入力クロストークを防ぐ直接判定手法

### 🧩 アーキテクチャ ＆ システム
- **[ゲーム機能・全体アーキテクチャ (Game Features & Architecture)](Game-Features-and-Architecture)**
  - 全5モードの検証目的・技術比較ハブ
- **[共通フレームワーク設計 (Game Framework Architecture)](Game-Framework-Architecture)**
  - 汎用インタラクティブ・システム（`Interactable` 基底クラス設計）
  - 共通ポーズ＆設定メニュー・フレームワーク (`CommonPauseMenu`)
  - 外部音声ファイル不要のプロシージャル音響エンジン（`AudioStreamWAV` 合成）
  - リアルタイム物理ボタン入力インジケーター

### ⚡ パフォーマンス ＆ ビルド
- **[パフォーマンス＆60 FPS描画チューニング (Performance & 60 FPS Tuning)](Performance-and-60FPS-Tuning)**
  - Mali-G52 MP2 の描画アーキテクチャ特性
  - レンダラー比較: `mobile`（~40 FPS） vs `gl_compatibility`（60 FPS）
  - ポストプロセス（Glow）無効化、Tonemap Mode 2 (Filmic)
  - 地形LOD頂点削減（約75%カット）、フォグによるフィルレート抑制
  - 動的 OmniLight3D の描画パス増殖とエミッシブ最適化
- **[Android ビルド＆実機デプロイワークフロー (Android Build & ADB Workflow)](Android-Build-and-ADB-Workflow)**
  - Godot 4 ヘッドレス APK エクスポート
  - ADB によるワンライナー実機インストール ＆ 自動起動
  - スクリーンショット取得 ＆ `adb logcat` デバッグ手順

---

## 🎯 対象ハードウェア仕様

| 項目 | スペック | 3Dゲーム開発における留意点 |
|---|---|---|
| **ディスプレイ** | 3.5インチ IPS, **720 × 720 (1:1 正方形)** | 縦横比1:1のため左右の視界が狭くなりやすい。Camera3DのFOVは68°〜72°推奨。 |
| **画面ギミック** | スイベル構造（画面回転） | 1:1固定のため回転時もアスペクト比変化なし。 |
| **操作部** | 十字キー, ABXY, L1/R1/L2/R2, Start/Select | **アナログスティック非搭載**。右スティックによる手動カメラ操作を前提とした設計は不可。 |
| **SoC** | Unisoc Tiger T618 (8コア 2.0GHz) | CPU性能は十分高い。 |
| **GPU** | ARM Mali-G52 MP2 | VulkanドライバよりもOpenGL ES 3.0 (`gl_compatibility`) の方が圧倒的に安定動作。 |
| **OS** | Android 12 | 標準的なAndroid APKとして配備可能。 |
