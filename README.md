# YOLO26 Detect Dataset

工地物件偵測資料集 · **19,325 張影像** · **31 類** · **169,863 個標註框**

**[從 OneDrive 下載 detect_dataset](https://1drv.ms/u/c/fe8347250d266d29/IQBPGofzRJs7TKHWB8mmndqQAQDoRLQ8PMHdzVR-QjpEDVY?e=c6aby3)** · [完整圖集](docs/gallery.md) · [標註規則與類別字典](docs/annotations.md) · [統計分析](docs/statistics.md)

## 標註示例

![人員與防墜裝備、挖掘機裝車、堆高機搬運與高空作業平台](figures/examples/a.jpg)

**A1–A4**　從左上開始依序為人員與防墜裝備、挖掘機裝車、堆高機搬運和高空作業。框線顏色對應各圖下方的類別 ID。[對照 A1 的 YOLO 原始標註](docs/annotations.md#標註欄位與屬性)

![瀝青鋪築機、成排推土機、混凝土攪拌車與泵浦車、施工便道交通錐](figures/examples/b.jpg)

**B1–B4**　同一場景可同時包含大型機具與遠處的小物件。B2 的 `×5` 表示 5 個推土機框，B4 則有 7 個交通錐框。

[查看全部 24 張驗證集示例與檔名，涵蓋 31 類](docs/gallery.md)

## 資料統計

| 分割 | 影像 | 標註框 | 空標註檔 |
| --- | ---: | ---: | ---: |
| 訓練集 | 15,460 | 135,077 | 923 |
| 驗證集 | 3,865 | 34,786 | 202 |
| **合計** | **19,325** | **169,863** | **1,125** |

訓練集和驗證集按影像張數分為 80% 與 20%，本版提供這兩個分割。空標註代表檔案內沒有框，可能是背景影像，也可能有未標出的目標。所有影像均納入每張框數的統計。

![每張影像的物件數、標註框面積、原始解析度及資料集規模](figures/overview.png)

[各類分布與位置熱圖](docs/statistics.md#類別分布) · [三頁統計報告 PDF](figures/dataset-report.pdf) · [逐類統計 CSV](stats/classes.csv)

## 下載與訓練

從 [OneDrive 下載完整資料集](https://1drv.ms/u/c/fe8347250d266d29/IQBPGofzRJs7TKHWB8mmndqQAQDoRLQ8PMHdzVR-QjpEDVY?e=c6aby3)，解壓後在含有 `data.yaml` 的目錄執行訓練。以下指令使用已安裝 Ultralytics 的環境。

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

```bash
yolo detect train data="$PWD/data.yaml" model=yolo26n.pt
```

## 圖片來源與版本

Construction Hazard Detection V2 由團隊在本機獨立整理。早期透過代理程式搜尋公開資料集，再由團隊彙整影像、統一類別並修訂標註。個別影像的原始出處與授權仍待查證，本版供內部使用。[來源紀錄與資料檢查](docs/statistics.md#圖片來源與版本)
