# QGIS 處理紀錄

使用版本：QGIS 3.44.16

## 任務 1-4：座標轉換與裁切

工具：Raster > Projections > Warp (Reproject)

| 欄位 | 填入 |
|---|---|
| Input layer | `01_raw/gebco_raw.tif`（EPSG:4326） |
| Target CRS | EPSG:32651（WGS 84 / UTM zone 51N） |
| Resampling method | Bilinear |
| Output file resolution | 400 |
| Georeferenced extents | `358000,418000,2613000,2663000 [EPSG:32651]` |
| Reprojected | `02_qgis/bathymetry.tif` |

結果檢查：

| 項目 | 處理前 `gebco_raw.tif` | 處理後 `bathymetry.tif` |
|---|---|---|
| 格數（寬 × 高） | 180 × 144 | 150 × 125 |
| 一格大小 | 15 角秒 | 400 公尺 |
| 最低 / 最高（公尺） | -4864 / 2240 | -4706 / 62 |

處理前的畫面：`info_1.png`、`info_2.png`

## 任務 1-5：深度圖

- Render type：Singleband pseudocolor
- Min / Max：-5000 / 0（固定，之後每張圖的顏色才能比較）
- Color ramp：Blues，反轉（越深越暗）
- 陸地與最淺的海水同色
- 輸出：`02_qgis/depth_map.png`，3754 × 3124 像素，含比例尺與指北針
