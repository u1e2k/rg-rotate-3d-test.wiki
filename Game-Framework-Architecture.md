# 共通フレームワーク設計 (Common Game Framework Architecture)

本プロジェクトの各検証モード（Mode 1〜5）や、今後の新しい3Dゲーム開発でそのまま再利用できる **共通基盤コンポーネント・モジュール群** の設計解説です。

---

## 1. 汎用インタラクティブ・システム (Interactable Framework)

3D空間内のあらゆるオブジェクト（端末、乗り物、宝箱、NPC等）に対して、プレイヤー接近時のHUDプロンプト表示とAボタン実行を統一管理する基底クラスです（`scripts/interactable.gd`）。

### A. 基底クラス `Interactable` (`Area3D`)
```gdscript
# scripts/interactable.gd
class_name Interactable
extends Area3D

signal interacted(by_player: Node3D)

@export var prompt_text: String = "[A] 調べる"
@export var is_interactive: bool = true

func can_interact(_by_player: Node3D) -> bool:
    return is_interactive

func get_prompt() -> String:
    return prompt_text

func interact(by_player: Node3D) -> void:
    if not can_interact(by_player):
        return
    emit_signal("interacted", by_player)
    _on_interacted(by_player)

func _on_interacted(_by_player: Node3D) -> void:
    pass
```

### B. プレイヤー側の検知と自動プロンプト表示
- `Player` ノードに `InteractionDetector`（`Area3D` / 衝突レイヤー: 16）を配置。
- 対象物に接近すると `nearby_interactable_changed` シグナルを発行し、HUDに `[A] 電源起動 (ON)` や `[A] 飛行機に搭乗` を表示。
- Aボタン押下で `current_interactable.interact(player)` を実行。

---

## 2. 共通ポーズ＆設定メニュー・フレームワーク (`CommonPauseMenu`)

複数のテストモードや別ゲーム間で、**設定変更・安全なポーズ・モード選択への復帰** を 100% 確実に共有するための自律型コンポーネントです（`scenes/pause_menu.tscn` / `scripts/pause_menu.gd`）。

![Pause Menu](images/screenshot_settings.png)

### A. 設計の特徴
1. **完全自律動作**:
   - Start ボタン（`JOY_BUTTON_START = 6`）や B ボタンを自身で直接監視し、ポーズ（`get_tree().paused = true`）と開閉を自動管理。
2. **物理ボタン直結ナビゲーション**:
   - 十字キー（▲▼）で項目選択、◀▶で感度スライダー調整、[A]決定、[B]閉じる、[Start]閉じる を物理ボタン番号で直接判定。フォーカス項目の誤作動を排除。
3. **安全なシーン遷移（ランチャー復帰）**:
   - 「🏠 モード選択へ戻る」を押した際、ポーズ解除（`get_tree().paused = false`）を確実に行ってから遷移するため、フリーズや前シーンの残留が発生しません。
4. **導入方法**:
   - 任意の 3D シーンに `scenes/pause_menu.tscn` をインスタンス配置するだけ：
     ```gdscript
     @onready var pause_menu: CommonPauseMenu = $PauseMenu

     func _ready() -> void:
         pause_menu.settings_changed.connect(func():
             player.apply_settings() # 感度変更を即時反映
         )
     ```

---

## 3. プロシージャル音響エンジン (Zero-Dependency Sound Synthesizer)

外部の `.wav` や `.mp3` ファイルを一切含めず、純粋なGDScript内部で `AudioStreamWAV` のPCMバイト配列を数式合成して再生します（`scripts/sound_manager.gd`）：

- **トーンスイープ (Tone Sweep)**: 始点周波数から終点周波数への線形補間波形（ジャンプ音、射撃レーザー音、エンジン音）。
- **ノイズバースト (Noise Burst)**: `randf_range(-1.0, 1.0)` と減衰エンベロープによる衝撃音（着弾音、足音、爆発音）。
- **アルペジオ (Arpeggio)**: 矩形波＋正弦波のコード分散和音（コイン取得チャイム、端末起動音、クリアファンファーレ）。
- **メリット**: アプリサイズ極小、読み込み遅延ゼロ、外部ライセンスフリー。

---

## 4. リアルタイム物理ボタンインジケーター & デバッグHUD

画面最下部に常時表示される物理ボタン入力オーバーレイです。
各ボタン（▲▼◀▶, A, B, X, Y, LB, RB）が押下された瞬間に緑色へ点灯し、実機での入力レスポンスや同時押し判定をリアルタイムで確認できます。

---

## 🔗 関連リンク
- [🏠 Home に戻る](Home)
- [🧩 全体アーキテクチャ・ハブ](Game-Features-and-Architecture)
- [🕹️ 入力・操作設計ガイド](Controls-and-Keybindings)
- [⚡ 60 FPS パフォーマンス最適化](Performance-and-60FPS-Tuning)
