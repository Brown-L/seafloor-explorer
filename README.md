# seafloor-explorer

## 專案簡介

用 GEBCO 海底深度資料，經 QGIS 和 Blender 處理，做成花蓮外海的 3D 互動網頁（Three.js）。

目前狀態：第 1 週進行中，已完成第一張深度圖。3D 地形、聲納模擬和網頁尚未開始。

## 目前成果

![花蓮外海深度圖](02_qgis/depth_map.png)

花蓮外海深度圖。顏色範圍 0 至 -5,000 公尺，越深越暗；陸地與最淺的海水同色。資料：GEBCO_2026 Grid，經 QGIS 重新取樣為 400 公尺網格。

- 研究範圍：東西 60 × 南北 50 公里，約東經 121.60–122.20 度、北緯 23.62–24.08 度
- 座標系統：EPSG:32651（WGS 84 / UTM zone 51N）
- 研究範圍內最深的一格：-4,706 公尺，位於範圍南緣

## 資料夾說明

| 資料夾 | 用途 |
|---|---|
| `01_raw/` | 下載的原始檔，永遠不修改 |
| `02_qgis/` | QGIS 專案和處理後的檔案 |
| `03_blender/` | Blender 檔和算出的圖 |
| `04_web/` | 網頁（之後放 seafloor-starter 起始包） |
| `05_notes/` | 研究筆記和截圖 |

主要檔案：

- `01_raw/gebco_raw.tif`：GEBCO 原始深度資料
- `01_raw/gebco_tid.tif`：每一格的資料來源代碼
- `02_qgis/seafloor.qgz`：QGIS 專案
- `02_qgis/bathymetry.tif`：裁切並換成公尺的深度資料
- `05_notes/qgis_steps.md`：每一步填入的數字
- `05_notes/download_record.md`：下載紀錄與引用文字

## 四週進度

- [ ] 第 1 週：深度圖
  - [x] 1-1 安裝工具
  - [x] 1-2 認識這片海
  - [x] 1-3 下載 GEBCO
  - [x] 1-4 匯入並裁切
  - [x] 1-5 畫深度圖
  - [ ] 1-6 查資料來源代碼
  - [ ] 1-7 寫筆記
- [ ] 第 2 週：3D 地形
- [ ] 第 3 週：聲納模擬
- [ ] 第 4 週：剖面圖與上線

## 資料來源

GEBCO_2026 Grid（<https://www.gebco.net/>）

> GEBCO Bathymetric Compilation Group 2026 (2026). The GEBCO_2026 Grid - a continuous terrain model for oceans and land at 15 arc-second intervals. NERC EDS British Oceanographic Data Centre NOC. doi:10.5285/4f68d5c7-45eb-f999-e063-7086abc036fa

## 注意事項

聲納為原理模擬，資料不可用於航行。
