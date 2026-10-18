# Mode 5: ダンジョン探索 ＆ 巨大ボスバトル (Dungeon Boss Battle)

閉鎖空間（石造りダンジョン回廊・柱・部屋）における **動的光源負荷限界の検証・Z注目ロックオン・無敵ステップ緊急回避・予兆モーション巨大ボスAI** を検証するベンチマークシステムです（`scenes/dungeon_mode.tscn` / `scripts/dungeon_mode.gd`）。

![Mode 5 Live 60FPS](images/screenshot_dungeon_live.png)

---

## 🎯 検証ターゲット
1. **動的光源（OmniLight3D）ストレステスター (`DungeonGenerator`)**:
   - **最適化モード (2 Lights - 60 FPS)**: プレイヤーの携帯ランタン（足元照射）＋ ボスの胸部発光コアのみを動的ライトとし、壁面の松明はエミッシブ無陰影素材で表現。Mali-G52 MP2 において 60 FPS 張り付きを実現。
   - **ストレステストモード (6 Lights - LBボタンで即時切替)**: 4本の壁面松明すべてにリアルタイムシャドウ付き `OmniLight3D` を点灯。Forward レンダリングにおける複数光源描画パスの負荷増大とフレームレート変化（60 FPS → 約45 FPS）を実機上で定量比較・検証可能。
2. **スティックレス Z注目ロックオンシステム (`DungeonPlayer`)**:
   - アナログスティック非搭載の RG Rotate において、カメラ操作を完全に自動化するロックオン機構（Xボタン）。
   - ボスの弱点コア（胸部クリスタル）を画面中央に捉え続け、カメラが自動でプレイヤー背後〜ボスの間へスムーズに回り込みます。
   - 十字キー ◀▶ が「旋回」から「ボスを中心とした滑らかな円周平行移動（ストレイフ）」へシームレスに変化。
3. **無敵フレーム付き緊急ステップ・ロール回避**:
   - 十字キー＋Bボタンで、入力方向への高速ダッシュロール（0.35秒間の完全無敵フレーム `is_invulnerable = true`）。
4. **古代ゴーレム ボスAI (`GolemBoss`)**:
   - **攻撃の予兆（Telegraph）**: 両腕を高く振り上げコアが赤く点滅するグランドスラム予兆、腕を水平に引く薙ぎ払い予兆、HUD上部への警告バナー表示。
   - **グランドスラム衝撃波リング (`DungeonShockwave`)**: 地面を叩き割った地点から全周囲へ高速拡大する物理判定リング。ジャンプまたは無敵ステップで跳び越える必要があります。
   - **部位破壊＆スタッガーダウン**: 弱点コアへの累積ダメージでゴーレムが膝をつき、コア露出（大ダメージチャンス）が発生。

---

## 🕹️ 操作体系

| ボタン / キー | 動作 | 詳細仕様 |
|---|---|---|
| **十字キー 上 (▲)** | **前進 / 接近 (Forward)** | 通常時は前進。ロックオン時はボス方向へ直進接近。 |
| **十字キー 下 (▼)** | **後退 / 間合い取り (Backward)** | 通常時は後退。ロックオン時はボスから後退して間合いを確保。 |
| **十字キー 左右 (◀ ▶)** | **旋回 / ストレイフ (Strafe)** | 通常時は旋回。**ロックオン時はボスを中心とした円周ストレイフ平行移動**。 |
| **Xボタン** | **Z注目ロックオン (Lock-on)** | ボスの胸部弱点コアを自動捕捉。カメラが両者を画面内に自動維持。 |
| **Bボタン** | **緊急ステップ・ロール回避 (Dodge)** | 入力方向へ素早くステップダッシュ。**0.35秒間の完全無敵フレーム**。 |
| **RBボタン** | **剣の3段斬撃コンボ (Slash Combo)** | 連続入力で3段斬撃。スタッガー時のコア露出に大ダメージ。 |
| **Yボタン** | **ダッシュ (Sprint)** | 高速ダッシュ移動。ボスから緊急離脱。 |
| **LBボタン** | **光源ストレステスト切替** | 動的光源 2灯 (60 FPS 最適化) ↔ 6灯 (負荷検証) を即時トグル。 |
| **Startボタン** | **ポーズメニュー** | 設定変更およびランチャー復帰。 |

---

## 🏗️ アーキテクチャと実装ポイント

### 1. Z注目ロックオンとカメラ自動軌道
ロックオン中はプレイヤーの位置とボスの位置の中間点（Midpoint）をターゲットとして、カメラがプレイヤーの背後からボスを見通す位置へ滑らかに `lerp` 追従します：

```gdscript
# scripts/dungeon_player.gd
if is_locked_on and lock_target and is_instance_valid(lock_target):
    var to_boss = (lock_target.global_position - global_position).normalized()
    var cam_target_pos = global_position - to_boss * 4.2 + Vector3(0, 1.8, 0)
    camera_mount.global_position = camera_mount.global_position.lerp(cam_target_pos, delta * 7.0)
    
    var target_look = atan2(to_boss.x, to_boss.z)
    camera_mount.rotation.y = lerp_angle(camera_mount.rotation.y, target_look, delta * 7.0)
```

### 2. 無敵ステップ回避の判定
```gdscript
# scripts/dungeon_player.gd
func take_damage(amount: float, knockback: Vector3 = Vector3.ZERO) -> void:
    if is_invulnerable:
        return # 無敵フレーム中はダメージ無効
    current_health = max(0.0, current_health - amount)
```

---

## 🔗 関連リンク
- [🏠 Home に戻る](Home)
- [🕹️ 入力・操作設計ガイド](Controls-and-Keybindings)
- [⚡ 60 FPS パフォーマンス最適化](Performance-and-60FPS-Tuning)
- [🧩 共通フレームワーク設計](Game-Framework-Architecture)
