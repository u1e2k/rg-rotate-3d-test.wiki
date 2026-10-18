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

---

## 6. 三國無双ライク 大群ワラワラベンチマーク (`MusouHorde`)

画面内に50〜100体以上の敵兵士を密集させ、60 FPS を維持しながら「薙ぎ払い吹っ飛ばし」の爽快感を検証するベンチマークシステムです（`scenes/musou_mode.tscn` / `scripts/musou_horde.gd`）。

![Musou Horde Benchmark](images/screenshot_musou.png)

### A. 設計の特徴
1. **MultiMeshInstance3D による 1 Draw Call レンダリング**:
   - 1体300〜500ポリゴンのローポリ兵士モデル（プロシージャル頂点カラー ArrayMesh、兜・鎧・槍）を `MultiMesh` で一括描画。
   - 100体以上描画しても Draw Call が1回に抑制され、Mali-G52 MP2 のCPU-GPU負荷を最小限に保ちます。
2. **超軽量群集AI（2D平面距離・円形押し合いロジック）**:
   - 重い物理ノード（CharacterBody3D）を個別に置かず、スクリプト内で配列一括更新。
   - プレイヤー追従・包囲＆2フレームごとの軽量セパレーション（押し合い）でリアルな包囲網を形成。
3. **コンボ攻撃＆薙ぎ払い放物線吹っ飛ばし**:
   - RBボタン（通常斬撃・3段コンボ）/ Aボタン（360度大回転無双奥義）による扇形・円形一斉ヒット判定。
   - 撃破された敵兵士は上空・放射状へ放物線を描いて勢いよく吹っ飛びます。
4. **即時負荷切り替え（LBボタン）**:
   - LBボタンで敵兵士数を **30体 / 60体 / 100体 / 150体** に即座に切り替え可能。

---

## 7. スターフォックス / Elite風 宇宙ドッグファイト (`SpaceFlightMode`)

3D空間の自由飛行（ピッチ・ロール・急旋回・ブースト・ブレーキ・バレルロール）、高速アステロイド群描画、自動ロックオン＆ドッグファイト性能を検証する宇宙戦闘シミュレータです（`scenes/space_flight_mode.tscn` / `scripts/space_fighter.gd`）。

| モード選択画面 | 宇宙ドッグファイト戦闘画面 (60 FPS) |
| :---: | :---: |
| ![Launcher Space Mode](images/screenshot_space_launcher.png) | ![Space Dogfight 60FPS](images/screenshot_space_dogfight.png) |

### A. 設計の特徴
1. **スティックレス（十字キー）向け 3D無重力フライト物理**:
   - **ピッチ（▲▼）**: 急上昇・急降下。
   - **ヨー＆ロール傾斜（◀▶）**: 旋回角速度に応じた滑らかなバンク傾斜。
   - **ブースト加速（Yボタン）**: アフターバーナー全開（32 m/s → 68 m/s、カメラFOVダイナミック拡大、エナジーゲージ管理）。
   - **エアブレーキ（Bボタン）**: 14 m/s まで急減速し、精密射撃を可能に。
   - **バレルロール（LBボタン）**: スターフォックス伝統の360度高速スピン回避（攻撃弾き効果）。
   - **視点切替（Xボタン）**: 三人称追従チェイスカメラ ↔ コックピット主観カメラの即時切り替え。
2. **MultiMesh アステロイドベルト＆スターフィールド**:
   - 110個の不規則小惑星岩石群＋260個の恒星粒子をわずか 2 Draw Calls で描画。
   - CPUからGPUへの毎フレーム頂点バッファ再転送をゼロにし、ノード自身の回転で滑らかな天体公転・自転を実現。
3. **前方ターゲット自動ロックオンHUD & レティクル**:
   - 前方32度の円錐視野内に入った敵機を自動捕捉（TRACKING）し、0.35秒維持で **赤色LOCK-ON枠＋距離表示＋ロックオンチャイム** が発動。
   - 画面外にいる敵機の位置を画面端の方向矢印インジケーター（オフスクリーンアロー）でリアルタイム誘導（メモリ確保をプーリングし毎フレームのゼロアロケーション化）。
4. **戦闘兵装システム**:
   - **連射ツインプラズマブラスター (RBボタン)**: 主翼先端からの高速パルスレーザー。
   - **ホーミングミサイル (Aボタン)**: ロックオン敵機を自動追尾して放物線旋回する誘導魚雷。
5. **敵戦闘機編隊AI (`SpaceEnemy`)**:
   - 索敵巡航（Patrol）→ プレイヤー急襲・接近すれ違い射撃（Attack Run）→ 回避ループ旋回（Evasive Loop）の3段行動ルーチン。

---

## 8. オープンワールド・広大マップ＆LODベンチマーク (`OpenWorldMode`)

広大な起伏フィールド（山・谷・平原）を高速走破した際の **チャンク動的ストリーミング・距離ベースLOD・軽量フォグ・4輪バギー物理** を検証するベンチマークシステムです（`scenes/openworld_mode.tscn` / `scripts/openworld_mode.gd`）。

| モード選択ハブ (Launcher) | 実機走行画面 (Mali-G52 MP2 / 60 FPS 達成) |
| :---: | :---: |
| ![Launcher OpenWorld](images/screenshot_openworld_launcher.png) | ![OpenWorld Live 60FPS](images/screenshot_openworld_live.png) |

### A. 設計の特徴
1. **5×5 (計25チャンク) 動的ストリーミング＆距離ベースLOD (`TerrainChunkManager`)**:
   - 1チャンク 80m×80m のグリッドをプレイヤー中心に 5×5 (計400m×400m) ストリーミング。
   - **高精度LOD0 (至近4チャンク)**: 12×12クアッド (288ポリゴン)。段差や起伏を滑らかに表現し、タイヤの接地判定精度を向上。
   - **低精度LOD1 (外周21チャンク)**: 4×4クアッド (32ポリゴン)。遠景の頂点負荷を約65%削減。
   - **プロシージャル頂点カラー**: 高さ・傾斜に応じて谷底の青緑、平原の若草、岩肌の濃グレー、山頂の純白雪を `Color8` 頂点カラーで埋め込み。追加テクスチャサンプリング負荷をゼロに。
2. **低負荷距離フォグ（Fog）と地平線スカイボックス統合**:
   - `WorldEnvironment` の `fog_enabled = true`, `density = 0.0032`（淡いスカイブルー `Color(0.68, 0.82, 0.94)`）。
   - 遠景チャンクの出現（ポップイン）を美しい大気フォグで完全に溶かし込み、余計な描画パスなしでGPUフィルレートを節約。
3. **MultiMesh 植生・岩石ストリーミング (`VegetationStreamer`)**:
   - 針葉樹（松の木 140本）および巨岩（70個）を2つの `MultiMeshInstance3D` のみで一括描画。
   - 地形ハイトマップの標高と傾斜をサンプリングし、山頂の雪帯や急斜面を避けて自然に自生・配置。
   - 毎フレームのバッファ更新を行わない静的インスタンス配置により、60 FPS を余裕で維持。
4. **4輪サスペンション・オフロードバギー (`OffroadBuggy`)**:
   - 起伏に富む地形を高速走破するための独自サスペンション接地物理。4本の軽量レイキャストで路面高さを検出し、車体ピッチ・ロール姿勢を滑らかに傾斜追従。
   - **十字キー操作体系**:
     - **▲ / ▼**: アクセル前進（後退・バックギア同期）
     - **◀ / ▶**: ステアリング操舵（速度に応じた自然な旋回フィール）
     - **Yボタン**: ニトロターボ加速（最大100 km/h超、HUDニトロゲージ消費＆自動リチャージ）
     - **Bボタン**: ハンドブレーキ / ドリフト
     - **LBボタン**: 180°クイックJターン（咄嗟の方向転換）
   - **速度連動ダイナミックチェイスカメラ**: 車速の上昇に合わせてスプリングアーム長（5.5m → 7.8m）とFOV（70° → 82°）が広がり、スピード感を強調。

---

## 9. ダンジョン探索＆ボスバトル・動的ライティング検証 (`DungeonMode`)

閉鎖空間（石造りダンジョン回廊・柱・部屋）における **動的光源負荷限界の検証・Z注目ロックオン・無敵ステップ緊急回避・予兆モーション巨大ボスAI** を検証するベンチマークシステムです（`scenes/dungeon_mode.tscn` / `scripts/dungeon_mode.gd`）。

| モード選択ハブ (Launcher) | 巨大ゴーレム ボス戦 (Mali-G52 MP2 / 60 FPS 達成) |
| :---: | :---: |
| ![Launcher Dungeon](images/screenshot_dungeon_hub.png) | ![Dungeon Live 60FPS](images/screenshot_dungeon_live.png) |

### A. 設計の特徴
1. **動的光源（OmniLight3D）ストレステスター (`DungeonGenerator`)**:
   - **最適化モード (2 Lights - 60 FPS)**: プレイヤーの携帯ランタン（足元照射）＋ ボスの胸部発光コアのみを動的ライトとして機能させ、壁面の松明はエミッシブ無陰影素材で表現。Mali-G52 MP2 において 60 FPS 張り付きを実現。
   - **ストレステストモード (6 Lights - LBボタンで即時切替)**: 4本の壁面松明すべてにリアルタイムシャドウ付き `OmniLight3D` を点灯。GLES3のForwardレンダリングにおける複数光源描画パスの負荷増大とフレームレート変化（60 FPS → 約45 FPS）を実機上で定量比較・検証可能。
2. **スティックレス Z注目ロックオンシステム (`DungeonPlayer`)**:
   - アナログスティック非搭載の RG Rotate において、カメラ操作を完全に自動化するロックオン機構（Xボタン）。
   - ボスの弱点コア（胸部クリスタル）を画面中央に捉え続け、カメラが自動でプレイヤー背後〜ボスの間へスムーズに回り込みます。
   - 十字キー ◀▶ が「旋回」から「ボスを中心とした滑らかな円周平行移動（ストレイフ）」へシームレスに変化。
3. **無敵フレーム付き緊急ステップ・ロール回避**:
   - 十字キー＋Bボタンで、入力方向への高速ダッシュロール（0.35秒間の完全無敵フレーム `is_invulnerable = true`）。
   - ボスの薙ぎ払い腕や衝撃波リングを紙一重ですり抜けるアクションゲームの手触りを実現。
4. **古代ゴーレム ボスAI (`GolemBoss`)**:
   - **攻撃の予兆（Telegraph）**: 両腕を高く振り上げコアが赤く点滅するグランドスラム予兆、腕を水平に引く薙ぎ払い予兆、HUD上部への警告バナー表示。
   - **グランドスラム衝撃波リング (`DungeonShockwave`)**: 地面を叩き割った地点から全周囲へ高速拡大する物理判定リング。ジャンプまたは無敵ステップで跳び越える必要があります。
   - **部位破壊＆スタッガーダウン**: 弱点コアへの累積ダメージでゴーレムが膝をつき、コア露出（大ダメージチャンス）が発生。


