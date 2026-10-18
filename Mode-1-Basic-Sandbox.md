# Mode 1: 基本3Dアクション ＆ 飛行機フライト (3D Sandbox)

3.5インチ 720×720 正方形画面およびアナログスティック非搭載のハードウェア特性を前提とした、**基本3D移動・カメラ追従・ギミック・乗り物シームレス搭乗** を検証する基礎サンドボックスモードです（`scenes/main.tscn` / `scripts/main.gd`）。

![Mode 1 Gameplay](images/screenshot.png)

---

## 🎯 検証ターゲット
1. **十字キー旋回＋自動追従カメラ**: スティックがなくても酔わずに前方の視界を確保できる追従補間。
2. **段差・階段・リフト昇降**: キャラクターコントローラの物理接地性と上下移動の安定性。
3. **物理オブジェクト干渉**: 射撃による物理ブロックタワー（RigidBody3D）崩壊の負荷テスト。
4. **シームレス搭乗型ビークル**: 徒歩から飛行機への即時切り替え、フライト物理、視点遷移。

---

## 🕹️ 操作体系

### A. 徒歩モード
| ボタン / キー | 動作 | 詳細仕様 |
|---|---|---|
| **十字キー 上 (▲)** | **前進 (Forward)** | 速度 6.0 m/s。 |
| **十字キー 下 (▼)** | **後退 (Backward)** | 速度 3.5 m/s。 |
| **十字キー 左右 (◀ ▶)** | **旋回 (Turn)** | 角速度 2.8 rad/s。カメラが背後へ自動回り込み。 |
| **Aボタン** | **調べる / 搭乗 (Interact)** | プロンプト対象の起動、飛行機への搭乗。 |
| **Bボタン** | **ジャンプ (Jump)** | 初速 8.5 m/s。 |
| **Yボタン** | **ダッシュ (Sprint)** | 速度 9.5 m/s。Yダッシュ＋Bジャンプ可能。 |
| **RBボタン** | **射撃 (Shoot)** | 前方にエナジー弾を発射。物理ブロックや標的に作用。 |
| **LBボタン** | **180°クイックターン** | 0.2秒で真後ろへ反転。 |
| **Startボタン** | **ポーズメニュー** | 設定変更およびランチャー復帰。 |

### B. 飛行機フライトモード
![Airplane Flight](images/screenshot_airplane.png)

| ボタン / キー | 動作 | 詳細仕様 |
|---|---|---|
| **十字キー 上 (▲)** | **降下 (Dive)** | ピッチダウン（機首を下げる）。 |
| **十字キー 下 (▼)** | **上昇 (Climb)** | ピッチアップ（大空へ急上昇）。 |
| **十字キー 左右 (◀ ▶)** | **旋回＆バンク (Roll)** | 旋回と連動し機体が約35°自動ロール傾斜。 |
| **Yボタン** | **ブースト加速 (Boost)** | 最高速度 24.0 m/s。プロペラ超高速回転。 |
| **Bボタン** | **減速 / 着陸 (Brake)** | 最低速度 6.0 m/s。滑走路へのアプローチ。 |
| **RBボタン** | **2連装ブラスター** | 主翼先端からツイン弾を一斉射撃。 |
| **Aボタン** | **降機 (Dismount)** | 飛行機から降りて徒歩モードに復帰。 |

---

## 🏗️ アーキテクチャと実装ポイント

### 1. 飛行機の搭乗・降機とカメラ切り替え (`scripts/airplane.gd`)
プレイヤーが飛行機に接近してAボタンを押すと、プレイヤー自体の描画・処理を一時停止し、飛行機側の追従カメラへ切り替えます：

```gdscript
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

### 2. 十字キー向けのフライト物理
- **ローカルX軸ピッチ（上下）**: 機首の上下傾斜。
- **ワールドY軸ヨー（左右）**: カメラの追従が破綻しないよう、旋回はワールドY軸回転として安定化。
- **ローカルZ軸ロール（バンク）**: 旋回角速度に応じて機体ビジュアルを左右に最大35°バンク傾斜（`visual_model.rotation.z`）。
- **対地・対空境界制限**: 地面付近では機首が自然に水平復帰し、滑走路を低速タキシング可能。

### 3. 破壊可能ターゲット (`DestructibleTarget`)
- 耐久値（HP 3）がゼロになると、8個のキューブ状破片（`RigidBody3D`）にインスタンス化して爆発飛散：
```gdscript
var impulse = (dir + Vector3(0, 0.4, 0)).normalized() * randf_range(6.0, 12.0)
fragment.apply_central_impulse(impulse)
```

---

## 🔗 関連リンク
- [🏠 Home に戻る](Home)
- [🕹️ 入力・操作設計ガイド](Controls-and-Keybindings)
- [⚡ 60 FPS パフォーマンス最適化](Performance-and-60FPS-Tuning)
- [🧩 共通フレームワーク設計](Game-Framework-Architecture)
