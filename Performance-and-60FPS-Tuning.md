# パフォーマンス＆60 FPS描画チューニング (Performance & 60 FPS Tuning)

ANBERNIC RG Rotate は **Unisoc Tiger T618 SoC**（ARM Mali-G52 MP2 GPU、Android 12）を搭載しています。
Godot 4 で3Dシーンを構築する際、デフォルト設定のままでは約40 FPSまで低下してカクつきが生じますが、本プロジェクトのチューニングを適用することで **安定した 60〜61 FPS** を実現できます。

---

## 1. レンダリング方式の比較ベンチマーク

| 項目 | `mobile` (Vulkan Mobile) | `gl_compatibility` (OpenGL ES 3.0) |
|---|---|---|
| **実機フレームレート** | **約 38〜42 FPS** (カクつき頻発) | **安定 60〜61 FPS** (極めて滑らか) |
| **起動・シェーダー初回負荷** | パイプラインコンパイルによる引っかかり大 | 即座に起動、フレーム落ちなし |
| **発熱・バッテリー消費** | 高め | 低発熱・高効率 |
| **判定** | ❌ **非推奨** | ⭕ **RG Rotate 3Dの最適解** |

### 設定方法 (`project.godot`)
```ini
[rendering]
renderer/rendering_method="gl_compatibility"
renderer/rendering_method.mobile="gl_compatibility"
textures/vram_compression/import_etc2_astc=true
```

> [!NOTE]
> **なぜ Mali-G52 では OpenGL ES 3.0 の方が圧倒的に速いのか？**  
> Android 12世代の Unisoc T618 に搭載されている Mali-G52 ドライバは、Vulkan実装のオーバーヘッドが大きく、Godot 4 の Vulkan Mobile バックエンドとの組み合わせではコマンドバッファのフラッシュやパイプライン切り替えコストが増大します。  
> 一方、Mali-G52 のハードウェアアーキテクチャは OpenGL ES 3.0 / 3.2 向けに高度に成熟しており、`gl_compatibility` を選択することでGPUのフル性能（60 FPS張り付き）を引き出せます。

---

## 2. WorldEnvironment & ポストプロセス設定

3Dシーンの背景や光彩を司る `WorldEnvironment` は、モバイルGPUのフィルレートを直撃します。

### A. Glow (ブルーム・光彩効果) は必ず OFF にする
```gdscript
# WorldEnvironment の Environment リソース
glow_enabled = false
```
- **理由**: Glow はフルスクリーンサイズの複数段ガウスぼかしバッファを作成・サンプリングするため、Mali-G52 では **Glowを有効化するだけで約 15〜20 FPS低下** します。
- **代替表現**: エミッション素材（`emission_enabled = true`）や OmniLight3D の光を直接オブジェクトや地面に当てることで、Glowなしでも十分に鮮やかでサイバー感のある発光表現が可能です。

### B. Tonemap Mode 2 (Filmic) の推奨
```gdscript
tonemap_mode = 2 # Filmic
```
- Tonemap Mode はピクセルシェーダーの終端で行われる計算であるため、モバイルでも負荷はほぼゼロです。
- `Filmic`（または `ACES`）を選択することで、白飛びを抑えつつ鮮やかなコントラストが得られ、画面のプレミアム感が劇的に向上します。

### C. 太陽光ディレクショナルシャドウの最適化
```ini
[DirectionalLight3D]
shadow_enabled = true
shadow_bias = 0.04
directional_shadow_max_distance = 60.0
```
- シャドウの最大描画距離（`directional_shadow_max_distance`）を `60.0m` 程度に制限することで、遠景の無駄なデプス描画パスを削減し、CPU/GPU帯域を節約します。

---

## 3. 画面解像度とビューポート設定

RG Rotate のディスプレイは **720 × 720 ピクセル（1:1 正方形）** です。

```ini
[display]
window/size/viewport_width=720
window/size/viewport_height=720
window/stretch/mode="canvas_items"
window/stretch/aspect="keep"
```

- **`canvas_items` + `keep`**: 画面のアスペクト比を維持しながら、UI要素を高解像度かつシャープに描画します。
- **カメラFOV**: 通常の16:9横長画面用のFOV（75°等）のままだと、1:1画面では左右の視界が極端に狭まります。三人称カメラのFOVは **68°〜72°** が最も距離感・視界ともに良好です。

---

## 4. MultiMesh・ライティング・UIの60 FPS死守ルール (Mali-G52 実機検証済)

大群ワラワラ（100体兵士）や宇宙ドッグファイト（100+小惑星群）を 60 FPS 張り付きで動かすために得られた重要な実践原則です：

### A. 動的 OmniLight3D の乱立を厳禁（エミッション素材で代用）
- **現象**: 敵戦闘機やプレイヤー、レーザー弾に個別の `OmniLight3D` を配置すると、GLES3のフォワードレンダリングで重なるライトごとに描画パスが増殖し、40 FPS以下へ急落します。
- **解決策**: バーニアやレーザー弾は `StandardMaterial3D.emission_enabled = true`（または `shading_mode = 0 (Unshaded)`）で発光させ、動的ライトはステージ全体で1〜2個（太陽光＋キーライト）に抑えます。

### B. MultiMesh の毎フレーム CPU-to-GPU バッファ再転送を避ける
- **現象**: `_process` 内で `set_instance_transform(i, t)` をループ実行すると、Godotは毎フレーム全インスタンスバッファをGPU VRAMへ再アップロードするためCPU/GPUバスがボトルネックになります。
- **解決策**: 全天の星や小惑星群を動かす場合、個別の `MultiMesh` バッファを書き換えるのではなく、**親ノード（`MultiMeshInstance3D`）自体を `rotate_y(speed * delta)` で回転** させます。CPU-to-GPU転送コストが完全にゼロになり、60 FPS を余裕で維持できます。

### C. HUD / UI の毎フレーム `Label.new()` ゼロ化（オブジェクトプーリング）
- **現象**: ロックオン矢印やダメージ数値などを `_process` 内で毎フレーム `Label.new()` / `queue_free()` すると、Androidのガベージコレクションとフォントグリフ再生成で激しいスタッターが発生します。
- **解決策**: `_ready()` で固定個数（8〜12個程度）の `Label` をあらかじめ生成（プーリング）し、表示・非表示のトグルと座標更新のみを行うことで、ゼロアロケーション化します。

---

## 5. オープンワールド・地形LOD＆ストリーミングの60 FPS最適化

広大なハイトマップ地形と4輪バギーを 60 FPS で動作させるための実践知見です：

### A. チャンクMeshのキャッシュと動的再利用
- **課題**: プレイヤーが移動するたびに新しいチャンクメッシュを `ArrayMesh` で生成・破棄すると、GCスパイクと頂点アロケーション負荷でフレーム落ちが生じます。
- **解決策**:
  - `active_chunks` 辞書（キー: `Vector2i(cx, cz)`）で生成済みのチャンクノードを管理。
  - すでに現在表示領域内（5×5 = 25チャンク）にあるチャンクは再生成せずそのまま維持。
  - 範囲外になったチャンクのみを削除することで、毎フレームの生成コストをゼロ（境界クロス時のみ1〜2チャンク処理）に抑えます。

### B. 距離ベース 2段階 LOD (Hi-Res 12×12 vs Lo-Res 4×4)
- **効果**:
  - プレイヤー至近（中心4チャンク）: `12×12 = 144クアッド (288 tris)` で走行時の微小な路面凹凸とサスペンション追従を滑らかに表現。
  - 外周（遠景21チャンク）: `4×4 = 16クアッド (32 tris)` で粗く表現。
  - 全25チャンクを均一にHi-Resにした場合（7,200 tris）と比較し、**頂点数を約 1,824 tris（約75%削減）** に抑制。Mali-G52 MP2 の頂点シェーダー負荷を大幅に削減しています。

### C. 距離フォグ（Fog）によるGPUフィルレートとポップインの隠蔽
- `density = 0.0032` に設定することで、LODの切り替えや外周チャンクの出現がフォグの中に完全に溶け込みます。
- 遠景の無駄なテクスチャサンプリングや過剰なオブジェクト描画が自然にカリングされ、GPUフィルレートを節約できます。

### D. 4輪サスペンションの軽量レイキャスト
- `VehicleBody3D` などの重い多体剛体物理を使わず、`RayCast3D` 4本によるプロシージャル高さ検出＋スプリングダンパー計算を採用。
- CPU負荷はほぼゼロでありながら、ジャンプ後の着地バウンドや悪路走行のピッチ・ロール姿勢を60 FPSで極めて滑らかにシミュレーション可能です。


