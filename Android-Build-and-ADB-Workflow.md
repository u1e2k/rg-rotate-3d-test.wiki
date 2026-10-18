# Android ビルド & ADB デバッグ・ワークフロー

ANBERNIC RG Rotate は Android ベースの携帯型ゲーム端末です。
本ページでは、Godot 4.x プロジェクトを RG Rotate 向けに高速にビルド・実機転送（ADB）・リアルタイムデバッグするための実践的な手順とコマンドライン手法をまとめます。

---

## 1. 開発環境の前提要件

RG Rotate に APK を送り込むための PC 側の環境整備要件です。

| コンポーネント | 推奨バージョン / 設定 | 備考 |
|---|---|---|
| **Godot Engine** | 4.x (4.3+ 推奨) | headless 実行可能なバイナリ |
| **JDK** | OpenJDK 17 | Godot 4 の Gradle ビルドに必須 |
| **Android SDK** | SDK Platform 34 (Android 14) / 33 (13) | `cmdline-tools` と `platform-tools` を導入 |
| **ビルドツール** | `build-tools;34.0.0` | |
| **接続方式** | USB デバッグ (ADB) または Wi-Fi ADB | デバイス名例: `ROTATE12549517` |

---

## 2. エクスポートプリセット (`export_presets.cfg`) の設定要点

Godot のエクスポート設定で特に注意すべきパラメータです：

1. **アーキテクチャ (Architectures)**:
   - `arm64-v8a`: **有効** (RG Rotate の Unisoc T618 / 64bit SoC 向け)
   - `armeabi-v7a`: 通常は不要（サイズ削減のため無効推奨）
   - `x86_64` / `x86`: 無効
2. **グラフィックスドライバ (Rendering)**:
   - `gl_compatibility` (OpenGL ES 3.0): 60 FPS 安定動作の推奨設定
3. **署名 (Signing)**:
   - 開発時は標準の `debug.keystore` を指定
4. **パーミッション (Permissions)**:
   - 通常のスタンドアロン 3D ゲームであれば特別なパーミッションは不要（ストレージやカメラ等は要求しない）

> [!TIP]
> **Git 管理と `.gdignore`**:
> 出力先フォルダ（例: `build/` や `exports/`）には空の `.gdignore` ファイルを配置してください。これがないと、出力された APK ファイルを Godot エディタがリソースとして再スキャンしてフリーズする原因になります。

---

## 3. CLI による Headless 自動ビルド

エディタ GUI を開かずに、PowerShell や bash からワンライナーで APK をビルドできます。

### 基本ビルドコマンド
```powershell
# Godot 実行ファイルパス (環境に合わせて設定)
$GODOT = "godot"

# デバッグ APK のビルド
& $GODOT --headless --export-debug "Android" build/rg-rotate-test.apk
```

Release ビルドの場合：
```powershell
& $GODOT --headless --export-release "Android" build/rg-rotate-test.apk
```

---

## 4. ADB 実機転送・自動起動ワークフロー

ビルド完了後、USB 接続された RG Rotate に一発でインストールして起動するフローです。

### デバイス確認
```powershell
adb devices -l
# 出力例:
# ROTATE12549517    device product:RG_Rotate model:RG_Rotate device:RG_Rotate
```

### インストール & 上書き
```powershell
# -r オプションで既存データを保持したまま上書きインストール
adb install -r build/rg-rotate-test.apk
```

### アプリの自動起動
Godot 4 のデフォルトテンプレートではアクティビティが外部非公開 (`exported="false"`) になっているため、以下の `monkey` コマンドでランチャー経由起動します（または実機ホーム画面の「RG Rotate 3D Test」アプリアイコンをタップ）：
```powershell
adb shell monkey -p com.anbernic.rgrotate.test3d -c android.intent.category.LAUNCHER 1
```

### 停止（強制終了）
```powershell
adb shell am force-stop com.anbernic.rgrotate.test3d
```

### ワンライナー（ビルド → インストール → 起動）
開発サイクルを爆速にする PowerShell スクリプト例：
```powershell
& godot --headless --export-debug "Android" build/rg_rotate_3d_test.apk && `
adb install -r build/rg_rotate_3d_test.apk && `
adb shell monkey -p com.anbernic.rgrotate.test3d -c android.intent.category.LAUNCHER 1
```

---

## 5. リアルタイム・ログデバッグ (logcat)

Godot 内の `print()` やエラー、警告は Android の `logcat` に出力されます。
Godot 以外の余計なシステムログを除外し、Godot タグのみをフィルタリングします。

### Godot ログのみリアルタイム監視
```powershell
adb logcat -s godot:*
```

### 直近のログのみダンプ（実行確認・エラー調査）
```powershell
adb logcat -d -s godot:*
```

### ログバッファのクリア
調査を始める前に一度ログを空にしておくと見やすくなります：
```powershell
adb logcat -c
```

---

## 6. 実機スクリーンショット・動画の取得

PC から直接 RG Rotate の実機画面をキャプチャしてファイルに保存できます。

### スクリーンショット取得 (720x720 PNG)
```powershell
adb exec-out screencap -p > screenshot.png
```

### 画面録画 (MP4)
```powershell
# 端末側で録画開始 (Ctrl+C で停止)
adb shell screenrecord /sdcard/demo.mp4

# PC にダウンロード
adb pull /sdcard/demo.mp4 ./demo.mp4

# 端末側の録画ファイルを削除
adb shell rm /sdcard/demo.mp4
```

---

## 7. トラブルシューティング

| 症状 | 原因 | 対処法 |
|---|---|---|
| **`INSTALL_FAILED_UPDATE_INCOMPATIBLE`** | 前回のビルドとキーストア署名が異なる | `adb uninstall com.anbernic.rgrotate.test3d` で一度アンインストール |
| **起動直後にクラッシュする** | スクリプトのエラー、または Vulkan 非対応ドライバクラッシュ | `adb logcat -d -s godot:*` でスタックトレースを確認。レンダラーを `gl_compatibility` に変更 |
| **`device unauthorized`** | RG Rotate 側で USB デバッグの許可ダイアログが未承認 | RG Rotate の画面を見て「このコンピュータからのデバッグを常に許可」をタップ |
| **テクスチャがピンク/紫または真っ黒** | インポート形式や圧縮（ETC2/ASTC/VRAM）の不整合 | プロジェクト設定のテクスチャインポート設定を確認し、再インポートを実行 |
