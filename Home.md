# RG Rotate 3D Game Development Wiki

ようこそ！本Wikiは、**ANBERNIC RG Rotate**（3.5インチ 720×720 正方形液晶・十字キー＆物理ボタン搭載・アナログスティック非搭載）をターゲットにした **Godot 4 による3Dゲーム開発ナレッジベース** です。

本リポジトリで確立した「60 FPS描画チューニング」「スティックレス3D操作体系」「物理ボタンマッピング」「乗り物＆インタラクション設計」などを、今後の別の3Dゲーム制作にもそのまま応用・再利用できるよう体系化してまとめています。

---

## 📚 ドキュメント一覧 (Table of Contents)

1. **[操作体系とキーバインド (Controls & Keybindings)](Controls-and-Keybindings)**
   - スティックレス3D操作の設計思想（十字キー旋回＋自動カメラ追従）
   - 徒歩モード ＆ 飛行機フライトモードの操作一覧
   - 任天堂スタイル「Yダッシュ＋Bジャンプ」の人間工学
   - 180°クイックターンの有用性
   - メニュー復帰時の誤ジャンプ防止（入力抑制タイマー）＆ 乗り物搭乗デバウンス

2. **[パフォーマンス＆60 FPS描画チューニング (Performance & 60 FPS Tuning)](Performance-and-60FPS-Tuning)**
   - Unisoc Tiger T618 + Mali-G52 MP2 の描画アーキテクチャ特性
   - レンダラー比較ベンチマーク: `mobile`（Vulkan / ~40 FPS） vs `gl_compatibility`（GLES3 / 60 FPS）
   - ポストプロセス（Glow）無効化による劇的なFPS改善
   - Tonemap Mode 2 (Filmic) による低負荷＆美麗な明暗表現
   - 720×720 正方形ディスプレイ向け画面設定

3. **[Godot 4 物理ボタンマッピング仕様 (Godot Button Mapping)](Godot-Button-Mapping)**
   - RG Rotate 実機ボタンと Godot 4 Joypad インデックスの完全対応表
   - **最大の罠**: `JOY_BUTTON_START` は `6`（7ではない！）
   - LB (`9`) / RB (`10`) の割り当て
   - アクション共有時の入力クロストーク（ボタン点灯混信）を防ぐ直接判定手法
   - Linuxカーネル入力デバイス情報（`/dev/input/event3 retrogame_joypad`）

4. **[ゲーム機能とシステム設計 (Game Features & Architecture)](Game-Features-and-Architecture)**
   - 汎用インタラクティブ・システム（`Interactable` 基底クラス設計）
   - 乗り物・飛行機（Airplane）の3Dフライト物理とカメラ切り替え
   - 三國無双ライク 大群ワラワラベンチマーク（MultiMesh 1 Draw Call・円形押し合いAI）
   - スターフォックス / Elite風 宇宙ドッグファイト（3D無重力フライト・自動ロックオンHUD・小惑星帯）
   - オープンワールド・広大マップ＆LODベンチマーク（5×5チャンクストリーミング・MultiMesh植生・4輪バギー）
   - ダンジョン探索＆ボスバトル・動的ライティング検証（Z注目ロックオン・無敵ステップ回避・巨大ゴーレムボス）
   - 破壊可能ターゲット（DestructibleTarget）と剛体破片シミュレーション
   - 外部音声ファイル不要のプロシージャル音響エンジン（`AudioStreamWAV` 合成）
   - 共通ポーズ＆設定メニュー・フレームワーク (`CommonPauseMenu`)

5. **[Android ビルド＆実機デプロイワークフロー (Android Build & ADB Workflow)](Android-Build-and-ADB-Workflow)**
   - Godot 4 コンソールによるヘッドレス APK エクスポート
   - ADB によるワンライナー実機インストール ＆ 自動起動
   - スクリーンショット取得 ＆ `adb logcat` によるリアルタイムデバッグ
   - ドキュメント画像ディレクトリの `.gdignore` 管理ルール

---

## 🎮 実機検証済マルチモード・ベンチマークスイート

本プロジェクトは起動時に **モード選択ハブ (Launcher Hub)** が立ち上がり、十字キーとAボタンで各検証モードを即座に切り替え可能です：

| 1. 基本3Dアクション & フライト | 2. 三國無双 大群ベンチマーク |
| :---: | :---: |
| ![Mode 1](images/screenshot.png) | ![Mode 2](images/screenshot_musou.png) |
| 十字キー旋回、階段昇降、リフト、物理ブロック、飛行機搭乗テスト | MultiMesh 1 Draw Call、100体兵士密集、薙ぎ払い吹っ飛ばし |

| 3. 宇宙ドッグファイト (60 FPS) | 4. オープンワールド & 地形LOD (60 FPS) |
| :---: | :---: |
| ![Mode 3](images/screenshot_space_dogfight.png) | ![Mode 4](images/screenshot_openworld_live.png) |
| 3D無重力フライト、自動ロックオンHUD、誘導ミサイル、敵機AI | 25チャンクストリーミング、高低LODメッシュ、MultiMesh植生、4輪バギー走破 |

| 5. ダンジョン探索 & 巨大ゴーレムボス (60 FPS) |
| :---: |
| ![Mode 5](images/screenshot_dungeon_live.png) |
| 石造りダンジョン回廊、動的光源ストレステスト、Z注目ロックオン、緊急無敵ステップ回避、予兆衝撃波リングを放つ大型ボスAI |


## 🎯 対象ハードウェア仕様

| 項目 | スペック | 3Dゲーム開発における留意点 |
|---|---|---|
| **ディスプレイ** | 3.5インチ IPS, **720 × 720 (1:1 正方形)** | 縦横比1:1のため左右の視界が狭くなりやすい。Camera3DのFOVは68°〜72°推奨。 |
| **画面ギミック** | スイベル構造（画面回転） | 1:1固定のため回転時もアスペクト比変化なし。 |
| **操作部** | 十字キー, ABXY, L1/R1/L2/R2, Start/Select | **アナログスティック非搭載**。右スティックによる手動カメラ操作を前提とした設計は不可。 |
| **SoC** | Unisoc Tiger T618 (8コア 2.0GHz) | CPU性能は十分高い。 |
| **GPU** | ARM Mali-G52 MP2 | VulkanドライバよりもOpenGL ES 3.0 (`gl_compatibility`) の方が圧倒的に安定動作。 |
| **OS** | Android 12 | 標準的なAndroid APKとして配備可能。 |
