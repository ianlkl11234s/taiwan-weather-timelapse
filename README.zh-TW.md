# 台灣氣象變化

**逐小時重播台灣最近的溫度、濕度和氣壓。**

地圖由寬約 3 公里的方格上色，你可以看到熱、濕氣和氣壓怎麼在島上移動。

> **目前沒有可用的線上網站。** 你可以照下面的步驟，在自己的電腦執行。想看即時天氣，請打開 [Mini Taiwan Pulse](https://mini-taiwan-pulse.itsmigu.com/)。

[English](README.md) · **繁體中文** · [回報問題](https://github.com/ianlkl11234s/taiwan-weather-timelapse/issues)

## 你可以做什麼

- **切換地圖**：溫度、濕度或氣壓。
- **播放時間軸**：逐格看，或用 1 到 8 倍速播放。
- **比較**：在電腦上把兩張地圖並排。
- **讀數值**：把游標移到方格上，就會顯示數字。
- **顯示氣象站**：看 835 個測站在哪裡。

## 使用資料前請先知道

- **濕度和氣壓是測站之間的推估值。** 溫度是氣象署做好的網格，另外兩種由我們依測站資料計算。
- **山區比較不準。** 那裡的測站較少。
- **氣壓已換算成海平面的數值。** 沒有這一步，地圖顯示的大多會是地勢高低。
- **檔案只包含最近幾天。** 程式大約每天更新一次。

請不要用這張地圖判斷天氣警報，請以[中央氣象署](https://www.cwa.gov.tw/)為準。

## 怎麼做到的

- **氣壓先換算到海平面。** 山上的測站讀數一定偏低。我們用每個測站的海拔和氣溫，推算海平面高度的氣壓，再填滿地圖。見 [`update_pressure.py`](scripts/update_pressure.py)。
- **835 個測站變成完整的網格。** 三次內插（在零散的點之間畫出平滑曲面的方法）會填滿 120 × 67 個方格。見 [`update_humidity.py`](scripts/update_humidity.py)。
- **海上留白。** 內插也會替沒有測站的海面上色，所以我們拿溫度網格當模板，只留下陸地。
- **平滑的曲面可能會超出範圍。** 不可能的結果會被截掉，例如超過 100% 的濕度。

## 在自己的電腦執行

你需要 Python 3。這個 repo 的歷史紀錄非常大，請保留指令中的 `--depth 1`。

```bash
git clone --depth 1 https://github.com/ianlkl11234s/taiwan-weather-timelapse.git
cd taiwan-weather-timelapse/public
python3 -m http.server 8000
```

接著打開 <http://localhost:8000>。背景地圖可能會出現「API key required」，因為供應商 CARTO 現在需要金鑰。天氣的顏色來自你下載的檔案。

公式、限制和更新程式，請看[技術文件](docs/TECHNICAL.md)。

## 資料和授權

氣象資料來自中央氣象署，底圖來自 [CARTO](https://carto.com/) 和 [OpenStreetMap](https://www.openstreetmap.org/)。

程式碼採用 [MIT 授權](LICENSE)。資料依各來源的規定使用。

---

Migu 的個人專案。歡迎到 [Threads](https://www.threads.com/@ianlkl1314) 打招呼。
