# Godot 4 物理ボタンマッピング仕様 (Godot Button Mapping)

ANBERNIC RG Rotate の物理ゲームパッド（マイクロスイッチ＆十字キー）を Godot 4 で扱う際の完全対応表と、実機開発特有の注意点を解説します。

---

## 1. 物理ボタンと Godot 4 Joypad インデックス対応表

| 実機ボタン | Godot 4 Joypad 定数 | ボタンインデックス | Linuxカーネル入力コード (`/dev/input/event3`) |
|---|---|---|---|
| **A** | `JOY_BUTTON_A` | `0` | `BTN_GAMEPAD` (304 / 0x130) |
| **B** | `JOY_BUTTON_B` | `1` | `BTN_EAST` (305 / 0x131) |
| **X** | `JOY_BUTTON_X` | `2` | `BTN_NORTH` (307 / 0x133) |
| **Y** | `JOY_BUTTON_Y` | `3` | `BTN_WEST` (308 / 0x134) |
| **Select** | `JOY_BUTTON_BACK` | `4` | `BTN_SELECT` (314 / 0x13a) |
| **Start** | `JOY_BUTTON_START` | **`6`** ⚠️ | `BTN_START` (315 / 0x13b) |
| **L1 (LB)** | `JOY_BUTTON_LEFT_SHOULDER` | **`9`** | `BTN_TL` (310 / 0x136) |
| **R1 (RB)** | `JOY_BUTTON_RIGHT_SHOULDER` | **`10`** | `BTN_TR` (311 / 0x137) |
| **D-Pad Up (▲)** | `JOY_BUTTON_DPAD_UP` | `11` | `BTN_DPAD_UP` (544 / 0x220) |
| **D-Pad Down (▼)** | `JOY_BUTTON_DPAD_DOWN` | `12` | `BTN_DPAD_DOWN` (545 / 0x221) |
| **D-Pad Left (◀)** | `JOY_BUTTON_DPAD_LEFT` | `13` | `BTN_DPAD_LEFT` (546 / 0x222) |
| **D-Pad Right (▶)** | `JOY_BUTTON_DPAD_RIGHT` | `14` | `BTN_DPAD_RIGHT` (547 / 0x223) |

---

## 2. ⚠️ 実装上の最大の罠と注意点

### A. Startボタンのインデックスは「6」である（7ではない）
一般的なゲームパッド規格では、Selectが4、Startが6または7に割り振られますが、**RG Rotate では Start がインデックス 6** にマッピングされています（インデックス5はGuide/Homeボタン）。  
`JOY_BUTTON_START` 定数を使用するか、プロジェクト設定で `button_index: 6` を指定してください。

### B. 入力インジケーター（UI）でのクロストーク（混信）防止
アクション（Action）を複数ボタンで共有している場合（例: `jump` に Bボタン と Aボタン の両方が登録されている場合）、UIインジケーターで `Input.is_action_pressed("jump")` を判定して [B] を光らせようとすると、**Aを押してもBが光ってしまう（入力混信）** が発生します。

**解決策**:
UIのボタン点灯判定には、アクション名ではなく **Joypadボタン番号を直接クエリ** します：
```gdscript
# main.gd: 1対1で完全独立したボタン判定
_set_key_active(key_a, Input.is_joy_button_pressed(0, JOY_BUTTON_A) or Input.is_key_pressed(KEY_E))
_set_key_active(key_b, Input.is_joy_button_pressed(0, JOY_BUTTON_B) or Input.is_key_pressed(KEY_SPACE))
_set_key_active(key_x, Input.is_joy_button_pressed(0, JOY_BUTTON_X) or Input.is_key_pressed(KEY_X))
_set_key_active(key_y, Input.is_joy_button_pressed(0, JOY_BUTTON_Y) or Input.is_key_pressed(KEY_SHIFT))
_set_key_active(key_lb, Input.is_joy_button_pressed(0, JOY_BUTTON_LEFT_SHOULDER) or Input.is_key_pressed(KEY_Q))
_set_key_active(key_rb, Input.is_joy_button_pressed(0, JOY_BUTTON_RIGHT_SHOULDER) or Input.is_key_pressed(KEY_F))
```

---

## 3. `project.godot` での推奨 InputMap 構成

```ini
[input]

jump={
"deadzone": 0.5,
"events": [
Object(InputEventKey,"keycode":32), # Space
Object(InputEventJoypadButton,"button_index":1) # Bボタンのみ
]
}
sprint={
"deadzone": 0.5,
"events": [
Object(InputEventKey,"keycode":4194325), # Shift
Object(InputEventJoypadButton,"button_index":3) # Yボタンのみ
]
}
interact={
"deadzone": 0.5,
"events": [
Object(InputEventKey,"keycode":69), # Eキー
Object(InputEventKey,"keycode":4194309), # Enter
Object(InputEventJoypadButton,"button_index":0) # Aボタンのみ
]
}
shoot={
"deadzone": 0.5,
"events": [
Object(InputEventKey,"keycode":70), # Fキー
Object(InputEventJoypadButton,"button_index":10) # RBボタンのみ
]
}
quick_turn={
"deadzone": 0.5,
"events": [
Object(InputEventKey,"keycode":81), # Qキー
Object(InputEventJoypadButton,"button_index":9) # LBボタンのみ
]
}
toggle_menu={
"deadzone": 0.5,
"events": [
Object(InputEventKey,"keycode":4194305), # Esc
Object(InputEventKey,"keycode":80), # Pキー
Object(InputEventJoypadButton,"button_index":6) # Startボタン
]
}
```
