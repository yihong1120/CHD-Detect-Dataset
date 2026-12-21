# YOLO26 Detect Dataset

工地物件偵測資料集 **Construction Hazard Detection V2**，包含 19,325 張影像、31 個類別及 169,863 個標註框。影像涵蓋人員、防護裝備、施工機具、車輛及工地設施。

**[從 OneDrive 下載 detect_dataset](https://1drv.ms/u/c/fe8347250d266d29/IQBPGofzRJs7TKHWB8mmndqQAQDoRLQ8PMHdzVR-QjpEDVY?e=c6aby3)**

## 資料夾結構

```text
yolo26_detect_dataset/
├── data.yaml       # 31 個類別名稱與訓練、驗證路徑
├── README.md       # 資料來源與標註原則
├── images/
│   ├── train/      # 訓練影像（.jpg）
│   └── val/        # 驗證影像（.jpg）
└── labels/
    ├── train/      # 訓練標註（.txt）
    └── val/        # 驗證標註（.txt）
```

## 資料統計

| 分割 | 影像 | 標註框 | 空標註檔 |
| --- | ---: | ---: | ---: |
| 訓練集 | 15,460 | 135,077 | 923 |
| 驗證集 | 3,865 | 34,786 | 202 |
| **合計** | **19,325** | **169,863** | **1,125** |

每張影像都有同名的 YOLO 標註檔。例如，`images/train/001.jpg` 對應 `labels/train/001.txt`。每行代表一個框，格式為 `class_id x_center y_center width height`。類別編號為 0–30，座標與寬高依影像尺寸正規化。空檔代表該影像沒有標出的目標。

## 開始訓練

安裝 Ultralytics 後，進入含有 `data.yaml` 的資料夾執行以下指令。

```bash
yolo detect train data="$PWD/data.yaml" model=yolo26n.pt
```

類別定義及標註限制請參閱下載資料中的 `data.yaml` 與 `README.md`。原圖與標註的授權及署名要求請於再散布前確認。
