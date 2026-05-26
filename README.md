# Week 14 — ARIA v9.5：Landsat 長期趨勢與韌性監測

> NTU《遙測與空間資訊之分析與應用》（蘇文瑞 老師）— Week 14
> 主題：**Landsat 多衛星波段調和 × 26 年長期趨勢 × 生態韌性分析**

把 ARIA 系統從 **v9.0（Sentinel-2、6 年）** 升級到 **v9.5（Landsat L5/L7/L8/L9 波段調和、26 年）**，
回答指揮官的跨世代問題：**這片土地的長期趨勢是什麼？它有沒有從災害中恢復的能力？**

```
v9.0 (W13) → 雲端引擎：數百張 Sentinel-2 → 6 年時序趨勢
v9.5 (W14) → 韌性監測引擎：數千張 Landsat → 26 年長期趨勢 + 韌性 + 埤塘消失分析
```

---

## 研究區

| 區域 | 用途 | 範圍 (BBOX) |
|------|------|------------|
| 秀林 / 太魯閣 | Task 1 / 2 / 4 與多數 Bonus | `121.345, 24.046, 121.851, 24.358` |
| 桃園台地（全） | Task 3 水頻率圖 | `120.94, 24.83, 121.35, 25.08` |
| 桃園都市化走廊（中壢/新屋/高鐵） | Task 3 消失偵測聚焦區 | `121.00, 24.88, 121.28, 25.05` |

---

## 檔案結構

| 檔案 | 說明 |
|------|------|
| `Homework-Week14.ipynb` | **作業主檔**（已執行）：4 Core Tasks + 3 Bonus，每格含中文說明；地圖以靜態 PNG 嵌入 |
| `Homework-Week14.md` | 作業題目與評分標準 |
| `Pre-lab-Week14.md` | 課前準備講義 |
| `Week14-Student.ipynb` | 課堂練習（來源檔，含**互動地圖**，可用 Jupyter 開啟操作） |
| `Week14-Student.executed.ipynb` | 課堂練習（已執行、純靜態版） |
| `taoyuan_ponds_223.geojson` | Task 3 驗證資料：223 口已知埤塘中心點（老師提供） |
| `multi_index_dashboard.png` | Bonus 1 產出：NDVI/MNDWI/NBR 多指標儀表板 |
| `taroko_ndvi_26yr_timelapse.gif` | Bonus 2 產出：26 年 NDVI 動畫（27 幀） |

---

## 環境與執行

- **語言/平台：** Python + [Google Earth Engine](https://earthengine.google.com/) + [geemap](https://geemap.org/)，所有運算在 GEE 雲端執行（不需 GPU）。
- **主要套件：** `earthengine-api`、`geemap`、`numpy`、`pandas`、`matplotlib`、`Pillow`、`gdown`。
- **執行方式（互動）：** 用 Jupyter / VS Code 開 `.ipynb` → 選對應 kernel → 由上而下執行。
  - 第一次需 `ee.Authenticate()`，並把 `ee.Initialize(project=...)` 換成自己的 GEE Cloud 專案 ID。
- **互動地圖：** geemap 互動地圖（ipyleaflet widget）僅在 **live kernel** 下渲染；
  靜態檢視器（GitHub、VS Code 預覽）只會看到嵌入的 PNG 靜態預覽，這是正常現象。

---

## 主要成果（實際執行數值）

### Task 1 — 波段調和 + 26 年 NDVI 時序
- 太魯閣 Landsat 影像總數：**882**（L5=178、L7=387、L8=235、L9=82）
- 26 年 NDVI 趨勢：**+0.00279 / 年**（累積 **+0.0725**）→ 長期**緩慢綠化**

### Task 2 — 像素級線性趨勢
| 類別 | 像素佔比 |
|------|---------|
| 綠化 greening (slope > 0.001) | **82.6%** |
| 褐化 browning (slope < −0.001) | **4.7%** |
| 穩定 stable | **12.7%** |
- 趨勢圖 GeoTIFF 已匯出至 Google Drive `GEE_Exports/`（EPSG:32651）。

### Task 3 — 桃園埤塘消失（MNDWI）
- 桃園 Landsat 影像數：**2498**
- 消失水體：**580.8 公頃**｜新增水體：**162.6 公頃**｜**淨變化 −418.2 公頃**（水域淨減少）
- MNDWI 對 223 口已知埤塘偵測率：**89.2%（199 / 223）**

### Task 4 — 植被韌性（recovery ratio）
| 恢復類別 | 佔受損像素 |
|----------|-----------|
| 超越基線 (>1.0) | **49.7%** |
| 恢復中 (0.5–1.0) | **18.0%** |
| 緩慢恢復 (0–0.5) | **18.7%** |
| 持續退化 (<0) | **13.6%** |
- 受損像素總數：554,936；多數受損區已現恢復跡象。

### Bonus
- **Bonus 1**：NDVI/MNDWI/NBR 26 年三面板儀表板（`multi_index_dashboard.png`）。
- **Bonus 2**：26 年 NDVI 動畫 GIF（27 幀，`taroko_ndvi_26yr_timelapse.gif`）。
- **Bonus 3**：跨感測器一致性 R²≈0.18、S2 較 Landsat 平均低 0.048；
  多解析度受損面積 Landsat 30m = 11,732 ha vs Sentinel-2 10m = 7,489 ha
  （粗解析度混合像元傾向高估受損面積）。

---

## 資料來源

- Landsat C2 L2：`LANDSAT/LT05|LE07|LC08|LC09/C02/T1_L2`（USGS / GEE 公開資料集）
- Sentinel-2 L2A：`COPERNICUS/S2_SR_HARMONIZED`（ESA / GEE 公開資料集）
- DEM：`USGS/SRTMGL1_003`
- 埤塘驗證點：老師提供之 223 口已知埤塘 GeoJSON

---

## 注意事項

1. **GEE 專案 ID：** notebook 內 `ee.Initialize(project='your-project-id')` 已改為**佔位符**；
   要自行執行時請替換成你自己的 GEE Cloud 專案 ID。真正的認證存於本機 `~/.config/earthengine/credentials`（不在此 repo）。
2. **L7 SLC-off：** Landsat 7 在 2003 年後有條帶狀缺值，年中位數合成可大幅填補。
3. **山區雲量：** 早期 L5/L7 年份有效觀測較少，年均值波動較大，解讀趨勢時須留意。
4. **執行成本：** scale=30 的多年迴圈運算量大（完整執行約 50 分鐘），會消耗 GEE 雲端額度。
