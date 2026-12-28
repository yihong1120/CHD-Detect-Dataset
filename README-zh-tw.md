<p align="center">
  <a href="README.md">English (UK)</a> · <a href="README-fr.md">Français</a> · <strong>繁體中文</strong>
</p>

<p align="center">
  <a href="https://github.com/yihong1120/Construction-Hazard-Detection">Construction Hazard Detection</a> · <strong>Detect 物件偵測</strong> · <a href="https://github.com/yihong1120/CHD-Pose-Dataset/blob/main/README-zh-tw.md">Pose 姿態估計</a> · <a href="https://github.com/yihong1120/CHD-Classify-Dataset/blob/main/README-zh-tw.md">Classify 影像分類</a><br>
  <a href="https://github.com/yihong1120/CHD-OBB-Dataset/blob/main/README-zh-tw.md">OBB 旋轉框</a> · <a href="https://github.com/yihong1120/CHD-Segment-Dataset/blob/main/README-zh-tw.md">Segment 實例分割</a> · <a href="https://github.com/yihong1120/CHD-Semantic-Dataset/blob/main/README-zh-tw.md">Semantic 語意分割</a> · <a href="https://github.com/yihong1120/CHD-Depth-Dataset/blob/main/README-zh-tw.md">Depth 單目深度估測</a>
</p>

<p align="center"><small>其餘六個資料集皆為私人儲存庫，需取得存取權才能開啟。</small></p>

<h1 align="center">CHD Detect Dataset</h1>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25623797"><img src="https://zenodo.org/badge/github/1505807570.svg" alt="所有版本的 Zenodo DOI"></a>
  <a href="#標註欄位與屬性"><img src="https://img.shields.io/badge/YOLO-Detect-0069B4" alt="YOLO Detect 標註格式"></a>
  <a href="https://huggingface.co/yihong1120/Construction-Hazard-Detection/tree/main/models/yolo26_detect_31cls"><img src="https://img.shields.io/badge/Hugging%20Face-YOLO26-FFD21E?logo=huggingface" alt="Hugging Face 上的 YOLO26 模型"></a>
  <a href="#yolo26-驗證結果"><img src="https://img.shields.io/badge/%E9%A9%97%E8%AD%89%E7%B5%90%E6%9E%9C-50%20%E7%B5%84-5156B8" alt="YOLO26 的 50 組驗證結果"></a>
  <a href="#來源與授權"><img src="https://img.shields.io/badge/%E5%8E%9F%E5%89%B5%E5%85%A7%E5%AE%B9-CC%20BY%204.0-00765A?logo=creativecommons&amp;logoColor=white" alt="原創內容的 CC BY 4.0 授權與第三方素材的適用範圍"></a>
  <a href="CITATION.cff"><img src="https://img.shields.io/badge/%E5%BC%95%E7%94%A8-CFF-35516D" alt="資料集的 CFF 引用檔"></a>
</p>

<p align="center">
  工地危害偵測專案的 <code>YOLO Detect</code> 資料集，以外框標記人員、防護裝備、施工機具、車輛與道路設施。
</p>

<p align="center">
  <strong>19,325</strong> 張影像　·　<strong>31</strong> 類物件　·　<strong>169,863</strong> 個標註框
</p>

<p align="center">
  <a href="https://1drv.ms/u/c/fe8347250d266d29/IQBPGofzRJs7TKHWB8mmndqQAQDoRLQ8PMHdzVR-QjpEDVY?e=c6aby3"><strong>下載 Detect 資料集</strong></a> ·
  <a href="#yolo26-驗證結果">YOLO26 驗證</a> ·
  <a href="#快速開始">快速開始</a> ·
  <a href="#物件類別總表">類別</a> ·
  <a href="#標註欄位與屬性">標註</a> ·
  <a href="#分布分析">統計</a> ·
  <a href="#標註圖集">圖集</a> ·
  <a href="#資料品質與限制">品質</a> ·
  <a href="#引用方式">引用</a> ·
  <a href="#來源與授權">CC BY 4.0</a>
</p>

## 標註示例

![人員與防墜裝備、挖掘機裝車、堆高機搬運與高空作業平台](examples/zh-tw/example-a.jpg)

**A1** 標出人員、安全帽和防墜肩帶。**A2** 的挖斗伸到車斗上方，挖掘機與傾卸卡車的框彼此重疊。**A3、A4** 可對照堆高機駕駛與高空作業平台上的人員。

[查看其餘 20 張示例](#標註圖集) · [對照 A1 的原始標註](#標註欄位與屬性)

## 快速開始

這個儲存庫收錄[標註示例](examples/zh-tw/)、[統計圖表](charts/zh-tw/)、[分析報告](reports/zh-tw/)和[統計資料](metadata/)。

### 下載與檢查

從 [OneDrive 下載 Detect 資料集](https://1drv.ms/u/c/fe8347250d266d29/IQBPGofzRJs7TKHWB8mmndqQAQDoRLQ8PMHdzVR-QjpEDVY?e=c6aby3)（[CC BY 4.0 適用範圍與第三方素材](#來源與授權)）。解壓後進入含有 `data.yaml` 的目錄，後續指令都在這裡執行。下載包的主要檔案如下。

```text
.
├── data.yaml          # 類別 ID、名稱與分割路徑
├── README.md
├── images/
│   ├── train/         # 15,460 張 JPEG
│   └── val/           #  3,865 張 JPEG
└── labels/
    ├── train/         # 135,077 個框
    └── val/           #  34,786 個框
```

訓練集與驗證集的影像張數約為 **80% / 20%**，沒有獨立測試集。影像和標註依分割與檔名配對，例如 `images/val/abc.jpg` 對應 `labels/val/abc.txt`。每個物件占一行。

> **跨任務訓練前請先核對分割。** Detect 和 Pose 共用影像，其中 [6,158 張在兩個任務中分屬不同集合](#資料品質與限制)。同名類別的 ID 也可能不同，例如交通錐在 Detect 是 `7`，在 Pose 是 `1`。

<details>
<summary>用 Python 3 檢查下載的影像、標註配對及框數</summary>

以下程式只使用 Python 標準函式庫。影像與標註檔名一一對應且數量符合本版時，程式會印出訓練和驗證資料的總數。

```python
from pathlib import Path

for split, expected in {"train": (15460, 135077), "val": (3865, 34786)}.items():
    images = {p.stem for p in (Path("images") / split).glob("*.jpg")}
    labels = {p.stem: p for p in (Path("labels") / split).glob("*.txt")}
    if images != labels.keys():
        raise ValueError(f"{split} 有 {len(images ^ labels.keys())} 個未配對檔名")
    boxes = sum(
        1 for path in labels.values()
        for line in path.read_text(encoding="utf-8").splitlines() if line.strip()
    )
    if (len(images), boxes) != expected:
        raise ValueError(f"{split} 的影像或標註框數與此版不符")
    print(f"{split}  {len(images):,} 張影像  {boxes:,} 個框")
```

</details>

### 開始訓練

若尚未安裝 [Ultralytics](https://docs.ultralytics.com/quickstart/)，請先執行 `python -m pip install ultralytics`。在 Bash 執行下列指令，依提示輸入本機[物件偵測模型](https://docs.ultralytics.com/tasks/detect/)的權重路徑。更多參數見[訓練指南](https://docs.ultralytics.com/modes/train/)。

```bash
read -r -p "物件偵測模型權重檔路徑 (.pt) " weights
yolo detect train data="$PWD/data.yaml" model="$weights"
```

## YOLO26 驗證結果

[下載 31 類模型](https://huggingface.co/yihong1120/Construction-Hazard-Detection/tree/0c1f6624c473926a46c253a4635a324397371b9c/models/yolo26_detect_31cls) · [驗證方法與圖表](https://huggingface.co/yihong1120/Construction-Hazard-Detection/blob/0c1f6624c473926a46c253a4635a324397371b9c/evaluation/yolo26_detect_31cls/README.md) · [模型版本 `0c1f662`](https://huggingface.co/yihong1120/Construction-Hazard-Detection/tree/0c1f6624c473926a46c253a4635a324397371b9c)

50 組設定都使用相同的 3,865 張驗證影像、34,786 個標註框。原始訓練集有 15,460 張，這次訓練使用擴充後的 46,236 張。逐檔比對 SHA-256 後，確認驗證影像與標註均未改動，擴充訓練集和驗證集之間也沒有內容完全相同的 JPEG。相似場景仍可能跨集合出現。本資料集沒有獨立測試集。

下表為 batch 1 的 **mAP50–95（%）**。FP32 使用 ONNX Runtime CUDA，其餘使用 TensorRT。部分量化（Partial PTQ）讓 Detect 偵測頭保留浮點運算。兩種解析度分開訓練，各組實際完成的輪數也有差異。

| YOLO26 | 輸入尺寸 | FP32 | FP16 | INT8 PTQ | INT8 QAT | Partial PTQ |
|---|---:|---:|---:|---:|---:|---:|
| YOLO26n | 640 | 46.95 | 46.95 | 46.37 | 45.84 | 46.44 |
| YOLO26n | 960 | 49.43 | 49.41 | 48.23 | 48.33 | 48.74 |
| YOLO26s | 640 | 53.11 | 53.09 | 52.39 | 51.64 | 52.57 |
| YOLO26s | 960 | 55.32 | 55.25 | 54.56 | 53.16 | 54.73 |
| YOLO26m | 640 | 56.48 | 56.46 | 55.90 | 55.38 | 56.25 |
| YOLO26m | 960 | 58.15 | 58.15 | 56.73 | 57.41 | 57.66 |
| YOLO26l | 640 | 58.15 | 58.10 | 57.04 | 56.12 | 57.96 |
| YOLO26l | 960 | 60.02 | 59.98 | 59.00 | 58.44 | 59.87 |
| YOLO26x | 640 | 59.56 | 59.53 | 57.35 | 57.84 | 59.31 |
| YOLO26x | 960 | 60.56 | 60.49 | 49.05 | 58.61 | 59.88 |

[50 組完整結果](metadata/yolo26_summary.csv) · [1,550 筆逐類指標](metadata/yolo26_per_class.csv) · [各類最高 AP](metadata/yolo26_best_by_class.csv) · [960 與 640 的差值](metadata/yolo26_resolution_delta.csv)

請使用 `models/yolo26_detect_31cls/` 下的模型。舊版 11 類模型的類別 ID 不同。模型沿用模型庫的 AGPL-3.0 授權，資料集的適用範圍請見[來源與授權](#來源與授權)。

## 物件類別總表

ID 順序與 `data.yaml` 一致。**訓練、驗證、合計** 計算標註框數，**張數** 計算含有該類的影像數。例如 [B4](#道路與土木施工) 有 7 個交通錐，計為 7 框、1 張。

點選圖號可跳到對應畫面。每組 1–4 號依序位於左上、右上、左下、右下。

| ID | 類別與示例 | 中文與辨識說明 | 訓練 | 驗證 | 合計 | 張數 |
|---:|---|---|---:|---:|---:|---:|
| 0 | `person` [A1](#標註示例) | **人員**<br>全身或可見部位，含非工人與兒童。 | 32,471 | 7,801 | 40,272 | 10,893 |
| 1 | `helmet` [A1](#標註示例) | **安全帽**<br>含工地、機車與自行車用安全帽。 | 7,994 | 2,089 | 10,083 | 4,027 |
| 2 | `no_helmet` [C2](#人員與防護裝備) | **未戴安全帽**<br>框住能判斷未戴安全帽的頭部。 | 15,512 | 3,517 | 19,029 | 5,891 |
| 3 | `safety_vest` [A1](#標註示例) | **安全背心與防墜裝備**<br>含背心、獨立黃色肩帶及防墜帶。 | 7,706 | 2,112 | 9,818 | 4,089 |
| 4 | `no_safety_vest` [C3](#人員與防護裝備) | **未穿安全背心**<br>框住能判斷未穿背心的軀幹。 | 16,356 | 3,634 | 19,990 | 6,677 |
| 5 | `mask` [C1](#人員與防護裝備) | **口罩**<br>可見口罩，含獨立放置的口罩。 | 1,039 | 345 | 1,384 | 644 |
| 6 | `no_mask` [A3](#標註示例) | **未戴口罩**<br>框住能判斷未戴口罩的臉部。 | 7,999 | 1,964 | 9,963 | 4,620 |
| 7 | `safety_cone` [B4](#道路與土木施工) | **交通錐**<br>錐形警示設施，常沿道路成列擺放。 | 7,364 | 3,161 | 10,525 | 1,536 |
| 8 | `excavator` [A2](#標註示例) | **挖掘機**<br>以動臂、斗桿及挖斗挖掘或裝車。 | 2,896 | 1,142 | 4,038 | 2,972 |
| 9 | `bulldozer` [B2](#道路與土木施工) | **推土機**<br>前方有寬推土鏟，可推移土石。 | 474 | 124 | 598 | 513 |
| 10 | `loader` [D1](#大型施工機具) | **裝載機**<br>以車前大型鏟斗鏟取及裝載物料。 | 1,278 | 293 | 1,571 | 1,348 |
| 11 | `road_roller` [D2](#大型施工機具) | **壓路機**<br>以鋼輪或輪胎壓實路面。 | 510 | 130 | 640 | 530 |
| 12 | `asphalt_paver` [B1](#道路與土木施工) | **瀝青鋪築機**<br>將瀝青混合料攤鋪於路面。 | 167 | 34 | 201 | 188 |
| 13 | `crane` [D3](#大型施工機具) | **起重機**<br>以吊臂或塔架吊運物料。 | 1,849 | 473 | 2,322 | 1,490 |
| 14 | `forklift` [A3](#標註示例) | **堆高機**<br>以貨叉及升降架搬運貨物。 | 898 | 152 | 1,050 | 931 |
| 15 | `aerial_work_platform` [A4](#標註示例) | **高空作業平台**<br>以升降平台或吊籃承載作業人員。 | 1,287 | 263 | 1,550 | 1,234 |
| 16 | `piling_rig` [D3](#大型施工機具) | **打樁機**<br>以樁架、導桿等進行樁基施工。 | 434 | 100 | 534 | 447 |
| 17 | `dump_truck` [A2](#標註示例) | **傾卸卡車**<br>配有可傾卸車斗，常用於運送土石。 | 2,947 | 1,240 | 4,187 | 2,090 |
| 18 | `concrete_mixer_truck` [B3](#道路與土木施工) | **混凝土攪拌車**<br>以旋轉攪拌筒載運混凝土。 | 907 | 354 | 1,261 | 1,010 |
| 19 | `concrete_pump_truck` [B3](#道路與土木施工) | **混凝土泵浦車**<br>以泵送設備及管線澆置混凝土。 | 433 | 85 | 518 | 447 |
| 20 | `flatbed_truck` [E1](#運輸與救援車輛) | **平台貨車**<br>開放式貨床，可載運長件或機具。 | 656 | 210 | 866 | 736 |
| 21 | `box_truck` [D4](#大型施工機具) | **廂式貨車**<br>駕駛室後方有封閉式貨箱。 | 731 | 159 | 890 | 752 |
| 22 | `semi_trailer` [E2](#運輸與救援車輛) | **半拖車**<br>牽引車與半掛車連接成運輸車組。 | 860 | 182 | 1,042 | 826 |
| 23 | `fire_truck` [E3](#運輸與救援車輛) | **消防車**<br>配有消防救援設備的專用車輛。 | 684 | 130 | 814 | 644 |
| 24 | `pickup_truck` [E4](#運輸與救援車輛) | **皮卡車**<br>駕駛室後方有開放式貨斗的小型車。 | 1,210 | 259 | 1,469 | 1,201 |
| 25 | `van` [F4](#道路交通) | **廂型車**<br>駕駛室與乘員或載貨空間連成一體。 | 2,141 | 408 | 2,549 | 1,725 |
| 26 | `car` [E4](#運輸與救援車輛) | **小客車**<br>一般乘用汽車。 | 10,079 | 2,455 | 12,534 | 4,123 |
| 27 | `bus` [F1](#道路交通) | **巴士**<br>公車、客運等大型載客車輛。 | 1,100 | 238 | 1,338 | 904 |
| 28 | `motorcycle` [F2](#道路交通) | **機車**<br>機動二輪車，騎士另以人員標註。 | 1,539 | 517 | 2,056 | 868 |
| 29 | `bicycle` [C3](#人員與防護裝備) | **自行車**<br>框住車體，騎士另以人員標註。 | 1,584 | 288 | 1,872 | 928 |
| 30 | `utility_pole` [C1](#人員與防護裝備) | **電線桿**<br>支撐架空電力或通訊線路的桿體。 | 3,972 | 927 | 4,899 | 2,387 |

## 標註欄位與屬性

每行表示一個與影像座標軸平行的矩形框，欄位順序為 `class_id x_center y_center width height`。[A1](#標註示例) 的三行標註依序對應人員、安全帽與防墜肩帶。

```text
0 0.64189000 0.50780000 0.56796000 0.98132000
1 0.63804000 0.13756000 0.15660000 0.20430000
3 0.64181818 0.65027322 0.30181818 0.69945355
```

原點在左上角，水平與垂直數值分別按原圖寬、高正規化。以第二行的安全帽（ID 1）為例，原圖為 275 × 183 px。

- **中心點**　`x_center × 圖寬`、`y_center × 圖高` 換算後約為 (175.5, 25.2) px。
- **寬與高**　`width × 圖寬`、`height × 圖高` 換算後約為 43.1 × 37.4 px。
- **兩個角點**　中心座標各減、加一半框寬與框高，可得左上角 (154, 6) 與右下角 (197, 44)。

### 穿戴屬性

- `helmet` 包含工地、機車與自行車用安全帽。`no_helmet` 框住確認未戴帽的頭部。
- `safety_vest` 包含背心、獨立安全肩帶與防墜安全帶。`no_safety_vest` 框住確認未穿戴的軀幹。
- `mask` 框住口罩本體。`no_mask` 框住確認未戴口罩的臉部。

手持、懸掛或獨立放置的裝備都可能有框。遠景、遮擋或畫面邊緣若看不清楚，穿戴狀態應保留為「未知」。

> **判讀限制**　標註只記錄類別與位置，沒有記錄人物身分、職務、動作、遮擋程度、裝備歸屬或合規狀態。估計穿戴率前需先配對人員和裝備，直接用安全帽框數除以人員框數會失真。

## 分布分析

[單頁統計圖 PDF](reports/zh-tw/dataset-statistics.pdf) · [三頁統計報告 PDF](reports/zh-tw/dataset-report.pdf) · [逐類數據 CSV](metadata/classes.csv) · [共現張數 CSV](metadata/cooccurrence.csv)

### 七區統計總圖

![工地危害偵測資料集統計。依序為各類框數與出現張數、訓練與驗證框數、每圖框數與類別數、相對面積、解析度、資料集規模、整體與各類框中心分布](charts/zh-tw/dataset-statistics.png)

**(a–b) 類別與分割**　人員有 40,272 框，占全部框的 23.71%，約為瀝青鋪築機 201 框的 200 倍。驗證集有 7,801 個人員框，瀝青鋪築機只有 34 框，後者每一個案例就占該類驗證目標的 2.94%。兩圖的橫軸是類別 ID，縱軸採對數刻度。

**(c–d) 標註密度與面積**　平均每張 8.79 框，中位數 5，第 95 百分位 30，最多 764 框。標註框面積的中位數為原圖的 0.315%。共有 113,774 框小於原圖面積的 1%，占 66.98%。

**(e–f) 解析度與規模**　原圖有 3,824 種寬高組合，最常見的是 1280 × 720（2,271 張）、960 × 720（1,319 張）和 1080 × 1080（1,241 張）。圖 (f) 的橘點表示本資料集。

**(g) 物件位置**　畫面左右兩側各取 20% 的寬度，56.67% 的小客車框中心落在這兩個區域，挖掘機則為 21.87%。大圖合併所有類別，小圖各自按峰值著色。上方與右側曲線分別代表水平與垂直分布。

<details>
<summary>統計方法、分布明細與外部資料集比較範圍</summary>

- 訓練集與驗證集平均每張分別有 8.74 框與 9.00 框，中位數均為 5。統計涵蓋全部影像，包括空標註。
- 2,889 張影像只有一個框（14.95%），3,686 張只含單一類別（19.07%）。圖 (c) 最右點合併所有超過 20 的值，共 1,853 張有超過 20 個框，其中 329 張至少有 51 個框。
- 框面積比例為正規化的 `width × height`。圖 (d) 各區間包含上界，149,779 框占原圖面積的 10% 以下（88.18%）。
- 圖 (e) 把原始寬高分成 48 × 48 格，每張計一次。橫式 14,876 張，正方形 2,516 張，直式 1,933 張。
- 圖 (g) 每框取一個中心點，投到 100 × 100 網格，以標準差 4 格的高斯核平滑。左右兩側定義為 `x_center < 0.2` 或 `x_center ≥ 0.8`。

圖 (f) 的雙對數座標比較影像數與物件數。各資料集的標註對象及分割不同，以下數字只用來比較規模。

- [PASCAL VOC 2007](https://www.robots.ox.ac.uk/~vgg/projects/pascal/VOC/voc2007/index.html) 全集含 9,963 張影像、24,640 個標註物件。
- [CrowdHuman](https://www.crowdhuman.org/) 的訓練與驗證集合計 19,370 張影像，約 470,000 個人員實例，每人計一次。
- [Open Images V7 表 2](https://storage.googleapis.com/openimages/web/factsfigures_v7.html) 的訓練、驗證與測試集合計 1,910,098 張有框標註的影像、15,851,536 個標註框。

</details>

### 各類影像張數與物件大小

![31 類各自的訓練和驗證影像張數、框數占比、面積中位數及面積低於原圖 1% 的框所占比例](charts/zh-tw/class-metrics.png)

**安全帽與交通錐的框數接近，出現張數相差 2,491 張。** 交通錐的 10,525 框集中在 1,536 張圖，平均每張含交通錐的影像有 6.85 個。安全帽的 10,083 框分布在 4,027 張圖，平均每張有 2.50 個。

驗證集的 373 張交通錐影像共有 3,161 框，占該類全部框的 30.03%。瀝青鋪築機在驗證集的 34 張圖各有 1 框，占該類全部框的 16.92%。評估稀有類別時，建議同時報告驗證影像數與框數。

交通錐的框面積中位數占原圖 0.059%，瀝青鋪築機則為 47.67%。若保持長寬比，把長邊縮放至 640 px 且不裁切，框的短邊中位數分別為交通錐 8.56 px、安全帽 15.30 px、挖掘機 136.89 px、瀝青鋪築機 318.65 px。

<details>
<summary>查看五組物件的影像張數與小框比例</summary>

**11,659 張影像** 同時包含至少兩組物件。影像張數在各組內去重，不能跨組加總。「小框」指面積小於原圖 1% 的標註框。道路設施的小框比例最高，施工機具最低。

- **人員與個人防護裝備**（ID 0–6，共 7 類）出現在 11,023 張影像中，共 110,539 框，占全部框 65.08%，小框占組內 75.65%。
- **工地與道路設施**（ID 7、30，共 2 類）出現在 3,710 張影像中，共 15,424 框，占全部框 9.08%，小框占組內 85.91%。
- **施工機具**（ID 8–16，共 9 類）出現在 8,081 張影像中，共 12,504 框，占全部框 7.36%，小框占組內 14.37%。
- **工程與運輸車輛**（ID 17–24，共 8 類）出現在 6,666 張影像中，共 11,047 框，占全部框 6.50%，小框占組內 24.29%。
- **一般交通工具**（ID 25–29，共 5 類）出現在 6,383 張影像中，共 20,349 框，占全部框 11.98%，小框占組內 61.05%。

</details>

### 類別共現

同一張影像中，即使多台挖掘機與多輛傾卸卡車一起出現，這對類別也只計一次。點選圖表可放大查看各組合。

![31 類共現矩陣。數字為同圖張數，底色以該列影像數為分母。橘框為挖掘機與傾卸卡車。](charts/zh-tw/cooccurrence-counts.png)

橘框的張數相同，底色卻不同。從 2,972 張挖掘機影像來看，約一半也有傾卸卡車。從 2,090 張傾卸卡車影像來看，約四分之三也有挖掘機。

另有 745 張影像同時出現安全帽與未戴帽的頭部，866 張同時出現安全背心類裝備與未穿背心的軀幹。這些組合可能來自多人場景或獨立放置的裝備，無法單憑共現判定個人的穿戴狀態。

## 標註圖集

連同[頁首 A 組](#標註示例)，共 24 張驗證影像、111 個標註框，涵蓋全部 31 類。色塊數字是類別 ID，`×` 後是該圖的同類框數。

[B 道路與土木施工](#道路與土木施工) · [C 人員與防護裝備](#人員與防護裝備) · [D 大型施工機具](#大型施工機具) · [E 運輸與救援車輛](#運輸與救援車輛) · [F 道路交通](#道路交通)

### 道路與土木施工

![瀝青鋪築機、成排推土機、混凝土攪拌車與泵浦車、施工便道交通錐](examples/zh-tw/example-b.jpg)

**B1** 的交通錐貼近畫面右緣。**B2** 可看到 5 台推土機的前鏟。**B3** 可從攪拌筒和泵送設備分辨兩種混凝土車。**B4** 的 7 個交通錐沿路延伸，遠處的框明顯變小。

### 人員與防護裝備

![電線桿旁高空作業、堆高機駕駛、單車騎士與安全帽近景](examples/zh-tw/example-c.jpg)

**C1** 的電線桿旁有兩個人員框和兩個口罩框。**C2** 對未戴安全帽的頭部另標一框。**C3** 的自行車安全帽屬於 `helmet`。**C4** 只看得到人員上半身。

### 大型施工機具

![裝載機、壓路機、打樁機與起重機](examples/zh-tw/example-d.jpg)

**D1** 的裝載機前端有大型鏟斗，與 B2 的寬推土鏟不同。**D2** 的壓路機和駕駛各有自己的框。**D3、D4** 可比較打樁機的樁架與起重機的吊臂。全資料集有 4,589 張影像同時標出人員與施工機具。

### 運輸與救援車輛

![平台貨車、半拖車、消防車與皮卡車](examples/zh-tw/example-e.jpg)

**E1** 分開標出平台貨車、吊臂與堆高機。**E2** 的半拖車旁有巴士及小客車。**E3** 有 3 台消防車。**E4** 可對照皮卡車的開放式貨斗和一般小客車的車身。

### 道路交通

![巴士、機車展示、賽道騎士與廂型車](examples/zh-tw/example-f.jpg)

**F1** 的人員框位於巴士車窗內。**F2** 有 4 個機車框，**F3** 另標騎士與裝備。**F4** 同時出現廂型車、小客車及電線桿。全資料集有 4,123 張影像含小客車，平均每張有 3.04 輛。

<details>
<summary>查閱 A1–F4 的 24 筆原始檔名、影像尺寸與框數</summary>

在 `images/val/` 以檔名搜尋原圖，將副檔名換成 `.txt` 即可在 `labels/val/` 找到標註。點選圖號可回到對應的畫面。

| 圖號 | 驗證集原圖檔名 | 尺寸（px） | 框數 |
|---|---|---:|---:|
| [A1](#標註示例) | `c391b9427a1e9a5dbc742cd440c5395c_18471.jpg` | 275 × 183 | 3 |
| [A2](#標註示例) | `07b40834be78a32162400aafc1ba9c0a_15571.jpg` | 1280 × 720 | 2 |
| [A3](#標註示例) | `fef653dc615b5e7fe2aae993cc19ea53_19311.jpg` | 960 × 568 | 5 |
| [A4](#標註示例) | `fb30d141787c60bb2f932f6141064666_19245.jpg` | 1920 × 1080 | 4 |
| [B1](#道路與土木施工) | `524d330bd66b12c875cbfea8a127a05d_16743.jpg` | 960 × 632 | 2 |
| [B2](#道路與土木施工) | `d80b04d0a3878d9b8d53bcaecbb5da23_18775.jpg` | 960 × 634 | 5 |
| [B3](#道路與土木施工) | `dc574d81361fa1da1ec1acdfffc8374a_18838.jpg` | 1576 × 1141 | 2 |
| [B4](#道路與土木施工) | `501c31a1ac087ece2d0416f1faedb870_16699.jpg` | 1366 × 768 | 14 |
| [C1](#人員與防護裝備) | `a5cea37a9dc79978c24171460ef30823_18042.jpg` | 1920 × 1080 | 10 |
| [C2](#人員與防護裝備) | `5f447b59f78119642143522f878a72dd_16915.jpg` | 1024 × 680 | 4 |
| [C3](#人員與防護裝備) | `29d7243d50d663577a7f9bf42dbc2eac_16116.jpg` | 1024 × 791 | 5 |
| [C4](#人員與防護裝備) | `d6fed01827dd8dc08f312957169f4091_18757.jpg` | 1604 × 902 | 4 |
| [D1](#大型施工機具) | `5ae6151b14ced48347f953f987868e32_16852.jpg` | 960 × 540 | 4 |
| [D2](#大型施工機具) | `3c4866b8db31f15cf6766c0c361355ec_16412.jpg` | 1024 × 681 | 5 |
| [D3](#大型施工機具) | `26960fa53eb8cea0f3d85abc7698eb6c_16067.jpg` | 960 × 720 | 4 |
| [D4](#大型施工機具) | `fecf61966587559bf89add8ad355a91b_19305.jpg` | 960 × 719 | 3 |
| [E1](#運輸與救援車輛) | `56fa17c9b0d078bf1d8a6adf8e5059eb_16800.jpg` | 1024 × 576 | 5 |
| [E2](#運輸與救援車輛) | `f0f873b727b167db8c454037dd767f21_19113.jpg` | 1023 × 684 | 4 |
| [E3](#運輸與救援車輛) | `fbea783caba0d638ca81b3b080940e60_19256.jpg` | 1024 × 683 | 5 |
| [E4](#運輸與救援車輛) | `302d707b7caee951d7f3a9c6e5ac9519_16207.jpg` | 960 × 720 | 4 |
| [F1](#道路交通) | `9630ed9471f627fb1400cc495042765d_17775.jpg` | 1024 × 577 | 5 |
| [F2](#道路交通) | `73696c1d0a268581f4b8145431624641_17222.jpg` | 960 × 720 | 4 |
| [F3](#道路交通) | `cbf8ca22fab786abf8039849dccbfeea_18597.jpg` | 960 × 637 | 4 |
| [F4](#道路交通) | `6c80536b752305408ed8474b11247d4d_17115.jpg` | 1024 × 602 | 4 |

</details>

## 資料品質與限制

- **配對與邊界**　已檢查 19,325 組影像和標註檔。所有類別 ID 均在 0–30，寬高為正，框的邊界均落在影像範圍內（浮點容差 `0.00001`）。同張圖內未見五個欄位完全相同的重複框。
- **空標註**　訓練集 923 張、驗證集 202 張，共 1,125 張影像沒有標註框。可能是背景，也可能漏標，建議抽查後再當作負樣本。
- **影像重複**　全部 JPEG 的 SHA-256 值互異。重新壓縮、裁切或連續拍攝的相似場景仍可能跨分割出現。類別和框的位置是否正確，仍需人工檢視。
- **跨任務重疊**　本版與[姿態估計資料集](https://github.com/yihong1120/CHD-Pose-Dataset/blob/main/README-zh-tw.md)共用 19,325 張影像。Detect 訓練集與 Pose 驗證集重疊 3,081 張，Pose 訓練集與 Detect 驗證集重疊 3,077 張。跨任務預訓練時，請先統一分割，或另備未參與訓練的測試集。

## 引用方式

請引用實際使用的版本。[通用 DOI](https://doi.org/10.5281/zenodo.25623797) 涵蓋所有版本，以下範例引用 [v1.0.0 的 DOI](https://doi.org/10.5281/zenodo.25623798)。Zenodo 封存的是 GitHub 儲存庫。若從 OneDrive 下載完整資料集，請在研究方法中一併記錄下載日期。[引用資料檔](./CITATION.cff)

**BibTeX**

```bibtex
@misc{chd_detect_dataset,
  author    = {Wong, Yi Hung and Chang, Po Kai and Chang, Chia Jung and Cheng, Chung Nan},
  title     = {{CHD Detect Dataset}},
  year      = {2026},
  publisher = {Zenodo},
  version   = {v1.0.0},
  doi       = {10.5281/zenodo.25623798},
  url       = {https://doi.org/10.5281/zenodo.25623798}
}
```

**建議引用格式（APA）**

> Wong, Y. H., Chang, P. K., Chang, C. J., & Cheng, C. N. (2026). *CHD Detect Dataset* (Version 1.0.0) [GitHub repository archive]. Zenodo. <https://doi.org/10.5281/zenodo.25623798>

若也使用了 [Construction Hazard Detection 軟體](https://github.com/yihong1120/Construction-Hazard-Detection#citation)，請另行引用實際使用的軟體版本。[Zenodo DOI](https://doi.org/10.5281/zenodo.25186297) 僅對應主程式 v6.0.0。

## 來源與授權

早期由代理程式搜尋公開資料集，團隊在本機獨立彙整影像、統一類別並修訂標註。影像涵蓋施工現場、道路交通及教學宣傳場景，人物包含非工人與兒童。本頁統計使用本機 JPEG 和配對的文字標註。

目前可追溯至本機檔名與資料分割。JPEG 的 EXIF 沒有提供可用的相機廠牌、機型、作者、版權或 GPS 紀錄。各上游資料集的名稱、版本、網址、逐張作者與授權仍待核對。

### 開放授權

團隊有權授權的原創內容採用 **[創用 CC 姓名標示 4.0 國際（CC BY 4.0）](LICENSE)**。適用範圍包括本儲存庫及下載包中的文件、偵測標註、類別定義、統計圖表及報告。

你可以分享、修改及商業使用這些內容。分享原作或改作時，請註明作者與來源、附上[授權連結](https://creativecommons.org/licenses/by/4.0/)，並標示是否修改。詳見[繁體中文授權摘要](https://creativecommons.org/licenses/by/4.0/deed.zh-hant)。

**署名範例**（以未修改的內容為例）

> [CHD Detect Dataset](https://github.com/yihong1120/CHD-Detect-Dataset)，翁逸宏、張博凱、張家榮、鄭中南，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，未修改。

### 第三方素材

原始影像、示例圖與報告中的第三方影像，以及上游標註，均不在本專案的 CC BY 4.0 授權範圍內。使用或散布含有這些素材的檔案前，請先確認各自的授權與署名要求。

## 參與貢獻

若發現漏標、類別錯誤或分割重複，請在 [Issues](https://github.com/yihong1120/CHD-Detect-Dataset/issues) 附上 `train` 或 `val`、影像檔名、類別 ID 和建議修正。若能追溯影像出處，請一併提供原始資料集網址、版本與授權說明。

[回到頁首](#chd-detect-dataset) · [物件類別總表](#物件類別總表) · [Pose](https://github.com/yihong1120/CHD-Pose-Dataset/blob/main/README-zh-tw.md) · [Classify](https://github.com/yihong1120/CHD-Classify-Dataset/blob/main/README-zh-tw.md) · [OBB](https://github.com/yihong1120/CHD-OBB-Dataset/blob/main/README-zh-tw.md) · [Segment](https://github.com/yihong1120/CHD-Segment-Dataset/blob/main/README-zh-tw.md) · [Semantic](https://github.com/yihong1120/CHD-Semantic-Dataset/blob/main/README-zh-tw.md) · [Depth](https://github.com/yihong1120/CHD-Depth-Dataset/blob/main/README-zh-tw.md)
