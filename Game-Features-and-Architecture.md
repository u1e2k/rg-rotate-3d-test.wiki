# ゲーム機能とシステム設計 (Game Features & Architecture)

本プロジェクトで構築した各種ゲーム機能のアーキテクチャと実装パターンを解説します。今後の新しい3Dゲーム開発でもそのままモジュールとして活用できます。

---

## 1. 汎用インタラクティブ・システム (Interactable Framework)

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
- 対象物に接近すると `nearby_interactable_changed` シグナルを発行し、HUDに `[A] 電源起動 (ON)` や `[A] 飛行機に搭乗` を表示します。
- Aボタンが押されたら `current_interactable.interact(player)` を実行します。

### C. 実装例：サイバー端末 (Interactive Terminal)
- **STANDBY（赤）** ⇔ **ONLINE（青緑）** をトグル。
- ホログラムコアの回転速度、上下浮遊、ライトエネルギーのTweenアニメーション、プロシージャル起動チャイムを同期再生。

---

## 2. 乗り物＆フライトシステム (Airplane Vehicle System)

### A. 搭乗・降機とカメラの切り替え
```gdscript
# airplane.gd
func mount_player(p: Player) -> void:
    passenger = p
    is_boarded = true
    board_cooldown = 0.4
    
    # プレイヤーの非表示＆処理停止
    passenger.visible = false
    passenger.process_mode = Node.PROCESS_MODE_DISABLED
    
    # 飛行機カメラを有効化
    camera.current = true
    emit_signal("board_state_changed", true)

func dismount_player() -> void:
    is_boarded = false
    board_cooldown = 0.4
    
    # プレイヤーの再配置＆処理復帰
    passenger.global_position = global_position + transform.basis.x * 2.0
    passenger.visible = true
    passenger.process_mode = Node.PROCESS_MODE_INHERIT
    
    # プレイヤーカメラへ切り戻し
    var player_cam = passenger.get_node("CameraMount/SpringArm3D/Camera3D") as Camera3D
    player_cam.current = true
    emit_signal("board_state_changed", false)
```

### B. 十字キー向けの3Dフライト物理
- **ローカルX軸ピッチ（上下）**: 機首の上下傾斜。
- **ワールドY軸ヨー（左右）**: カメラの追従が破綻しないよう、旋回はワールドY軸回転として安定化。
- **ローカルZ軸ロール（バンク）**: 旋回角速度に応じて機体ビジュアルを左右に最大35°バンク傾斜（`visual_model.rotation.z`）。
- **対地・対空境界制限**: 地面付近では機首が自然に水平復帰し、滑走路を低速タキシング可能。

---

## 3. 破壊可能ターゲット (Destructible Target)

- **StaticBody3D** としてステージに配置。
- 弾丸（Bullet）が命中すると `take_damage(1)` を呼び出し。
- 耐久値（HP 3）がゼロになると、8個のキューブ状破片（`RigidBody3D`）にインスタンス化して爆発飛散：
  ```gdscript
  # 放射状にランダムな衝撃インパルスを破片に加える
  var impulse = (dir + Vector3(0, 0.4, 0)).normalized() * randf_range(6.0, 12.0)
  fragment.apply_central_impulse(impulse)
  ```
- 破片は一定時間後にフェードアウトして自動消滅（`queue_free`）。

---

## 4. プロシージャル音響エンジン (Zero-Dependency Sound Synthesizer)

外部の `.wav` や `.mp3` ファイルを一切含めず、純粋なGDScript内部で `AudioStreamWAV` のPCMバイト配列を数式合成して再生します：

- **トーンスイープ (Tone Sweep)**: 始点周波数から終点周波数への線形補間波形（ジャンプ音、射撃レーザー音、エンジン吹け上がり）。
- **ノイズバースト (Noise Burst)**: `randf_range(-1.0, 1.0)` と減衰エンベロープによる衝撃音（着弾音、足音、爆発音）。
- **アルペジオ (Arpeggio)**: 矩形波＋正弦波のコード分散和音（コイン取得チャイム、端末起動音、クリアファンファーレ）。
- **メリット**: アプリサイズ極小、読み込み遅延ゼロ、外部ライセンスフリー。

---

## 5. 共通ポーズ＆設定メニュー・フレームワーク (`CommonPauseMenu`)

複数のテストモードや別ゲーム間で、**設定変更・安全なポーズ・モード選択への復帰** を 100% 確実に共有するための自律型コンポーネントです（`scenes/pause_menu.tscn` / `scripts/pause_menu.gd`）。

### A. 設計の特徴
1. **完全自律動作**:
   - `CommonPauseMenu` は自身で Start ボタン（`JOY_BUTTON_START = 6`）や B ボタンを監視し、ポーズ（`get_tree().paused = true`）と開閉を自動管理。各ステージ側のスクリプトに個別実装する必要がありません。
2. **物理ボタン直結ナビゲーション**:
   - 十字キー（▲▼）で項目移動、◀▶で感度スライダー調整、[A]決定、[B]閉じる、[Start]閉じる を物理ボタン番号で直接判定。フォーカス項目の誤作動を防ぎます。
3. **安全なシーン遷移（ランチャー復帰）**:
   - 「🏠 モード選択へ戻る」ボタンを押した際、ポーズ状態の解除（`get_tree().paused = false`）を確実に行ってからランチャー画面へ遷移するため、フリーズや前シーンの残留が発生しません。
4. **導入方法**:
   - 任意の 3D シーンに `scenes/pause_menu.tscn` をインスタンス配置するだけ：
     ```gdscript
     @onready var pause_menu: CommonPauseMenu = $PauseMenu

     func _ready() -> void:
         pause_menu.settings_changed.connect(func():
             player.apply_settings() # 感度変更を即時反映
         )
     ```

