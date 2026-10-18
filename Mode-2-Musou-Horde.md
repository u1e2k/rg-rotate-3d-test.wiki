# Mode 2: 三國無双ライク 大群ワラワラベンチマーク (Musou Horde)

画面内に 50〜100体以上の敵兵士を密集させ、**60 FPS を維持しながら「薙ぎ払い吹っ飛ばし」の爽快感** を検証するベンチマークシステムです（`scenes/musou_mode.tscn` / `scripts/musou_horde.gd`）。

![Mode 2 Live 60FPS](images/screenshot_musou.png)

---

## 🎯 検証ターゲット
1. **MultiMeshInstance3D による 1 Draw Call レンダリング**:
   - 1体300〜500ポリゴンのローポリ兵士モデル（兜・鎧・槍）を `MultiMesh` で一括描画。
   - 100体以上描画しても Draw Call が1回に抑制され、Mali-G52 MP2 のCPU-GPU負荷を最小限にキープ。
2. **超軽量群集AI（2D平面距離・円形押し合いロジック）**:
   - 重い物理ノード（CharacterBody3D）を個別に置かず、スクリプト内で配列一括更新。
   - プレイヤー追従・包囲＆2フレームごとの軽量セパレーション（押し合い）でリアルな包囲網を形成。
3. **コンボ攻撃＆放物線吹っ飛ばしアクション**:
   - 通常斬撃・3段コンボと無双奥義による大回転薙ぎ払い。
   - 被弾兵士が放物線を描いて勢いよく上空へ吹っ飛ぶヒットリアクション。
4. **即時負荷切り替え（LBボタン）**:
   - 敵兵数を **30体 / 60体 / 100体 / 150体** に即座に切り替えてフレームレート推移をリアルタイム検証。

---

## 🕹️ 操作体系

| ボタン / キー | 動作 | 詳細仕様 |
|---|---|---|
| **十字キー 上 (▲)** | **前進 (Forward)** | プレイヤー武将の前進移動。 |
| **十字キー 下 (▼)** | **後退 (Backward)** | プレイヤー武将の後退。 |
| **十字キー 左右 (◀ ▶)** | **旋回 (Turn)** | 旋回＋背後へのカメラ回り込み。 |
| **RBボタン** | **通常攻撃・3段コンボ** | 薙ぎ払い斬撃。兵士を一斉に放物線吹っ飛ばし。 |
| **Aボタン** | **無双奥義 (Musou Special)** | 360度全周囲一斉大回転薙ぎ払い！ |
| **Yボタン** | **ダッシュ (Sprint)** | 高速ダッシュで敵の包囲網を突破。 |
| **Bボタン** | **ジャンプ (Jump)** | 敵兵士の頭上を跳び越えるジャンプ。 |
| **LBボタン** | **負荷切替 (Horde Count)** | 敵兵数を 30体 → 60体 → 100体 → 150体 へ即時切り替え。 |
| **Startボタン** | **ポーズメニュー** | 設定変更およびランチャー復帰。 |

---

## 🏗️ アーキテクチャと実装ポイント

### 1. MultiMesh による超低負荷描画
個別のノードを作らず、単一の `MultiMeshInstance3D` に兵士モデル（ArrayMesh）を登録し、インデックスごとの `Transform3D` を管理します：

```gdscript
var multimesh: MultiMesh = multimesh_instance.multimesh
multimesh.instance_count = current_horde_count

for i in range(current_horde_count):
    var t = Transform3D()
    t.origin = soldiers[i].position
    multimesh.set_instance_transform(i, t)
```

### 2. 2D平面距離による軽量セパレーション（押し合い）
全兵士間の物理衝突を毎回計算すると $O(N^2)$ で重くなるため、2フレームに1回の間引き更新と2D平面距離判定（Y軸無視）で処理を高速化しています：

```gdscript
# 兵士同士の重なり解消（2フレームごとに分割実行）
if Engine.get_process_frames() % 2 == (soldier_index % 2):
    for j in range(soldier_index + 1, current_horde_count):
        var diff = soldiers[soldier_index].pos_2d - soldiers[j].pos_2d
        var dist_sq = diff.length_squared()
        if dist_sq < 0.64 and dist_sq > 0.001: # 直径0.8m以内の押し合い
            var push = diff.normalized() * (0.8 - sqrt(dist_sq)) * 0.5
            soldiers[soldier_index].pos_2d += push
            soldiers[j].pos_2d -= push
```

---

## 🔗 関連リンク
- [🏠 Home に戻る](Home)
- [🕹️ 入力・操作設計ガイド](Controls-and-Keybindings)
- [⚡ 60 FPS パフォーマンス最適化](Performance-and-60FPS-Tuning)
- [🧩 共通フレームワーク設計](Game-Framework-Architecture)
