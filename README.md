# 芒果小車・手勢遙控

用電腦或手機的鏡頭辨識手勢，透過藍牙（BLE）遙控「台灣芒果機器人」的芒果小車（Raspberry Pi Pico、X2-Lite 主板）。

```
鏡頭 → 網頁（MediaPipe 手勢辨識）→ Web Bluetooth → 芒果 BLE 5.0 模組 → Pico（main.py）→ 左右輪馬達
```

## 手勢

| 手勢 | 動作 |
| --- | --- |
| ☝️ 只伸食指，指上／下 | 前進／後退 |
| ☝️ 指左／右 | 原地左轉／右轉 |
| ☝️ 斜著指 | 一邊前進（或後退）一邊轉彎 |
| ✋ 張開手掌、✊ 握拳、手離開畫面 | 停車 |

網頁上可以調「最高速度」和「轉向靈敏」，也有「緊急停止」鍵。

## 檔案

| 檔案 | 用途 |
| --- | --- |
| `index.html` | 遙控網頁（鏡頭、手勢辨識、藍牙連線、操作介面） |
| `gesture.js` | 手勢判斷與左右輪速度換算 |
| `car/main.py` | 小車上的接收程式，存進 Pico 命名為 `main.py` 會開機自動執行 |
| `car/test_motors.py` | 馬達測試：左輪 → 右輪 → 兩輪前進 |
| `car/test_pins.py` | 逐一測試 GP10～GP13 四個馬達腳位 |
| `car/query2.py` | 查詢芒果韌體的藍牙設定與模組（只讀資訊） |

## 使用方式

### 小車

1. 把 BLE 5.0 模組插在主板 `TX RX GND 5V` 插座（模組 RX 對板子 TX）。
2. 用 Thonny 連上 Pico，把 `car/main.py` 另存到 Raspberry Pi Pico，檔名 `main.py`。
3. 開電源，Pico 上的小燈慢閃代表在等手機連線，連上後恆亮。

### 網頁

網址：**https://a0901001506-dev.github.io/mango-gesture-car/**

網頁要放在 https 網址上（這裡用 GitHub Pages：Settings → Pages → 分支 `main`、資料夾 `/ (root)`），才能使用鏡頭和藍牙。

- Android：Chrome
- Windows／Mac：Chrome 或 Edge（電腦要有藍牙）
- iPhone：Safari 不支援，要用 Bluefy 瀏覽器

按「連接小車（藍牙）」選 `doiot` 開頭的裝置，再按「開啟鏡頭」。

## 硬體設定（來自韌體的 `board.py`）

| 用途 | 腳位 |
| --- | --- |
| 左輪（M2） | GP10、GP11 |
| 右輪（M1） | GP12、GP13 |
| 藍牙模組 | UART0：TX = GP0、RX = GP1 |
| 板上 LED | GP25 |

藍牙服務 UUID 是 `FFA0`，手機寫入 `FFA2`。

## 通訊格式

網頁每 0.06 秒送一行文字 `M,左輪,右輪\n`，數值 -100～100。小車 0.6 秒沒收到指令就自動停車；藍牙模組的鮑率會自動偵測。

## 調整（`car/main.py` 最上方）

- `SWAP_SIDES`、`INVERT_LEFT`、`INVERT_RIGHT`：左右輪接反或方向相反時使用
- `MIN_DUTY`：低速時輪子轉不動就調高
- `DECAY`：`'slow'`（速度跟指令成正比，建議）或 `'fast'`
