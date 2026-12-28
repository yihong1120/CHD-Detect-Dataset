<p align="center">
  <strong>English (UK)</strong> · <a href="README-fr.md">Français</a> · <a href="README-zh-tw.md">繁體中文</a>
</p>

<p align="center">
  <a href="https://github.com/yihong1120/Construction-Hazard-Detection">Construction Hazard Detection</a> · <strong>Object detection</strong> · <a href="https://github.com/yihong1120/CHD-Pose-Dataset">Pose estimation</a> · <a href="https://github.com/yihong1120/CHD-Classify-Dataset">Image classification</a><br>
  <a href="https://github.com/yihong1120/CHD-OBB-Dataset">Oriented bounding boxes</a> · <a href="https://github.com/yihong1120/CHD-Segment-Dataset">Instance segmentation</a> · <a href="https://github.com/yihong1120/CHD-Semantic-Dataset">Semantic segmentation</a> · <a href="https://github.com/yihong1120/CHD-Depth-Dataset">Monocular depth estimation</a>
</p>

<p align="center"><small>Access to the other six dataset repositories requires an invitation.</small></p>

<h1 align="center">CHD Detect Dataset</h1>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25623797"><img src="https://zenodo.org/badge/github/1505807570.svg" alt="Zenodo DOI for all releases"></a>
  <a href="#annotation-format"><img src="https://img.shields.io/badge/YOLO-Detect-0069B4" alt="YOLO Detect annotation format"></a>
  <a href="https://huggingface.co/yihong1120/Construction-Hazard-Detection/tree/main/models/yolo26_detect_31cls"><img src="https://img.shields.io/badge/Hugging%20Face-YOLO26-FFD21E?logo=huggingface" alt="YOLO26 models on Hugging Face"></a>
  <a href="#yolo26-validation"><img src="https://img.shields.io/badge/Validation-50%20configurations-5156B8" alt="Validation results for 50 YOLO26 configurations"></a>
  <a href="#sources-and-licence"><img src="https://img.shields.io/badge/Original%20work-CC%20BY%204.0-00765A?logo=creativecommons&amp;logoColor=white" alt="CC BY 4.0 for original material and third-party exclusions"></a>
  <a href="CITATION.cff"><img src="https://img.shields.io/badge/Citation-CFF-35516D" alt="Dataset citation metadata in CFF format"></a>
</p>

<p align="center">
  A <code>YOLO Detect</code> dataset with bounding boxes for people, protective equipment, machinery, vehicles and roadside infrastructure.
</p>

<p align="center">
  <strong>19,325</strong> images · <strong>31</strong> classes · <strong>169,863</strong> bounding boxes
</p>

<p align="center">
  <a href="https://1drv.ms/u/c/fe8347250d266d29/IQBPGofzRJs7TKHWB8mmndqQAQDoRLQ8PMHdzVR-QjpEDVY?e=c6aby3"><strong>Download Detect</strong></a> ·
  <a href="#yolo26-validation">YOLO26 validation</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#object-classes">Classes</a> ·
  <a href="#annotation-format">Annotations</a> ·
  <a href="#dataset-statistics">Statistics</a> ·
  <a href="#annotation-gallery">Gallery</a> ·
  <a href="#data-quality-and-limitations">Quality</a> ·
  <a href="#citation">Citation</a> ·
  <a href="#sources-and-licence">CC BY 4.0</a>
</p>

## Annotated examples

![Personal protective equipment, an excavator loading a lorry, a forklift truck and an aerial work platform](examples/en-gb/example-a.jpg)

**A1** shows separate boxes for a person, a helmet and harness straps. In **A2**, the bucket reaches over the tipper body, so the excavator and lorry boxes overlap. Compare the forklift driver in **A3** with the people on the platform in **A4**.

[Browse the other 20 examples](#annotation-gallery) · [Read the labels for A1](#annotation-format)

## Quick start

This repository contains [annotated examples](examples/en-gb/), [charts](charts/en-gb/), [reports](reports/en-gb/) and [data tables](metadata/).

### Download and verify the dataset

[Download the Detect dataset from OneDrive](https://1drv.ms/u/c/fe8347250d266d29/IQBPGofzRJs7TKHWB8mmndqQAQDoRLQ8PMHdzVR-QjpEDVY?e=c6aby3) and check [which files CC BY 4.0 covers](#sources-and-licence). Extract the archive and run the commands below from the directory containing `data.yaml`. The main files are shown below.

```text
.
├── data.yaml          # Class IDs, names and split paths
├── README.md
├── images/
│   ├── train/         # 15,460 JPEG images
│   └── val/           #  3,865 JPEG images
└── labels/
    ├── train/         # 135,077 boxes
    └── val/           #  34,786 boxes
```

The training and validation sets contain roughly **80% and 20%** of the images respectively. There is no separate test set. Match files by split and base name. For example, `images/val/abc.jpg` pairs with `labels/val/abc.txt`, with one line per object.

> **Check the splits before training across tasks.** Detect and Pose share the same images, but [6,158 images switch between training and validation](#data-quality-and-limitations). Class IDs also differ. A traffic cone is `7` in Detect and `1` in Pose.

<details>
<summary>Check image and label pairs and count boxes with Python 3</summary>

This script uses only the Python standard library. It prints the totals for each split once the file names match and the counts agree with this release.

```python
from pathlib import Path

for split, expected in {"train": (15460, 135077), "val": (3865, 34786)}.items():
    images = {p.stem for p in (Path("images") / split).glob("*.jpg")}
    labels = {p.stem: p for p in (Path("labels") / split).glob("*.txt")}
    if images != labels.keys():
        raise ValueError(f"{split} — {len(images ^ labels.keys())} unmatched file names")
    boxes = sum(
        1 for path in labels.values()
        for line in path.read_text(encoding="utf-8").splitlines() if line.strip()
    )
    if (len(images), boxes) != expected:
        raise ValueError(f"{split} — counts differ from this release")
    print(f"{split}  {len(images):,} images  {boxes:,} boxes")
```

</details>

### Train a model

Install [Ultralytics](https://docs.ultralytics.com/quickstart/) with `python -m pip install ultralytics` if needed. Run the following in Bash and enter the local path to your [YOLO Detect weights](https://docs.ultralytics.com/tasks/detect/) when prompted. See the [training guide](https://docs.ultralytics.com/modes/train/) for more options.

```bash
read -r -p "Path to Detect model weights (.pt) " weights
yolo detect train data="$PWD/data.yaml" model="$weights"
```

## YOLO26 validation

[Download the 31-class models](https://huggingface.co/yihong1120/Construction-Hazard-Detection/tree/0c1f6624c473926a46c253a4635a324397371b9c/models/yolo26_detect_31cls) · [Validation method and charts](https://huggingface.co/yihong1120/Construction-Hazard-Detection/blob/0c1f6624c473926a46c253a4635a324397371b9c/evaluation/yolo26_detect_31cls/README.md) · [Model revision `0c1f662`](https://huggingface.co/yihong1120/Construction-Hazard-Detection/tree/0c1f6624c473926a46c253a4635a324397371b9c)

The 50 configurations use all 3,865 validation images and 34,786 boxes. The training directory contained 46,236 images after augmentation. The source dataset below still contains 15,460 training images. SHA-256 checks confirmed unchanged validation images and labels, with no identical JPEG shared between augmented training and validation. Similar scenes may still overlap. There is no independent test split.

**Box mAP50–95 (%)** at batch 1. FP32 uses ONNX Runtime CUDA. The other columns use TensorRT. Partial PTQ leaves the Detect head in floating point. Each resolution was trained separately. Completed epochs differ between runs.

| YOLO26 | Input | FP32 | FP16 | INT8 PTQ | INT8 QAT | Partial PTQ |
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

[All 50 results](metadata/yolo26_summary.csv) · [1,550 per-class results](metadata/yolo26_per_class.csv) · [Best AP by class](metadata/yolo26_best_by_class.csv) · [960 minus 640](metadata/yolo26_resolution_delta.csv)

Use only the `models/yolo26_detect_31cls/` files for this class map. The earlier 11-class weights use different IDs. The models follow the model repository’s AGPL-3.0 licence. Dataset rights are described [below](#sources-and-licence).

## Object classes

IDs follow `data.yaml`. **Training**, **Validation** and **Total** count boxes. **Images** counts distinct images containing the class. The 7 cones in [B4](#roadworks-and-civil-engineering) count as 7 boxes in 1 image.

Select an example to jump to its panel. Images 1–4 run from top left to top right, then bottom left to bottom right.

| ID | Class and example | Description | Training | Validation | Total | Images |
|---:|---|---|---:|---:|---:|---:|
| 0 | `person` [A1](#annotated-examples) | **Person**<br>Full body or visible part, including bystanders and children. | 32,471 | 7,801 | 40,272 | 10,893 |
| 1 | `helmet` [A1](#annotated-examples) | **Helmet**<br>Hard hats, motorcycle helmets and cycle helmets. | 7,994 | 2,089 | 10,083 | 4,027 |
| 2 | `no_helmet` [C2](#people-and-protective-equipment) | **No helmet**<br>Head clearly visible without a helmet. | 15,512 | 3,517 | 19,029 | 5,891 |
| 3 | `safety_vest` [A1](#annotated-examples) | **High-visibility vest or harness**<br>Includes separate yellow shoulder straps and fall-arrest harnesses. | 7,706 | 2,112 | 9,818 | 4,089 |
| 4 | `no_safety_vest` [C3](#people-and-protective-equipment) | **No safety vest**<br>Torso clearly visible without a vest or harness. | 16,356 | 3,634 | 19,990 | 6,677 |
| 5 | `mask` [C1](#people-and-protective-equipment) | **Face mask**<br>Visible mask, including one set aside. | 1,039 | 345 | 1,384 | 644 |
| 6 | `no_mask` [A3](#annotated-examples) | **No face mask**<br>Face clearly visible without a mask. | 7,999 | 1,964 | 9,963 | 4,620 |
| 7 | `safety_cone` [B4](#roadworks-and-civil-engineering) | **Traffic cone**<br>Conical warning marker, often in rows along a road. | 7,364 | 3,161 | 10,525 | 1,536 |
| 8 | `excavator` [A2](#annotated-examples) | **Excavator**<br>A boom, dipper arm and bucket dig or load material. | 2,896 | 1,142 | 4,038 | 2,972 |
| 9 | `bulldozer` [B2](#roadworks-and-civil-engineering) | **Bulldozer**<br>A broad front blade pushes earth and rubble. | 474 | 124 | 598 | 513 |
| 10 | `loader` [D1](#heavy-machinery) | **Loader**<br>A large front bucket scoops up and loads material. | 1,278 | 293 | 1,571 | 1,348 |
| 11 | `road_roller` [D2](#heavy-machinery) | **Road roller**<br>Steel drums or tyres compact the road surface. | 510 | 130 | 640 | 530 |
| 12 | `asphalt_paver` [B1](#roadworks-and-civil-engineering) | **Asphalt paver**<br>Spreads and levels asphalt. | 167 | 34 | 201 | 188 |
| 13 | `crane` [D3](#heavy-machinery) | **Crane**<br>A jib or tower supports the lifting of loads. | 1,849 | 473 | 2,322 | 1,490 |
| 14 | `forklift` [A3](#annotated-examples) | **Forklift truck**<br>Forks and a mast lift and move loads. | 898 | 152 | 1,050 | 931 |
| 15 | `aerial_work_platform` [A4](#annotated-examples) | **Aerial work platform**<br>A raised platform or basket carries people. | 1,287 | 263 | 1,550 | 1,234 |
| 16 | `piling_rig` [D3](#heavy-machinery) | **Piling rig**<br>A mast guides the equipment used for foundation piles. | 434 | 100 | 534 | 447 |
| 17 | `dump_truck` [A2](#annotated-examples) | **Tipper lorry**<br>A tipping body discharges loads such as soil or gravel. | 2,947 | 1,240 | 4,187 | 2,090 |
| 18 | `concrete_mixer_truck` [B3](#roadworks-and-civil-engineering) | **Concrete mixer lorry**<br>A rotating drum mixes and transports concrete. | 907 | 354 | 1,261 | 1,010 |
| 19 | `concrete_pump_truck` [B3](#roadworks-and-civil-engineering) | **Concrete pump lorry**<br>A pump and pipework deliver concrete. | 433 | 85 | 518 | 447 |
| 20 | `flatbed_truck` [E1](#transport-and-emergency-vehicles) | **Flatbed lorry**<br>Open load bed for long items or equipment. | 656 | 210 | 866 | 736 |
| 21 | `box_truck` [D4](#heavy-machinery) | **Box lorry**<br>Separate enclosed cargo box behind the cab. | 731 | 159 | 890 | 752 |
| 22 | `semi_trailer` [E2](#transport-and-emergency-vehicles) | **Articulated lorry**<br>Tractor unit coupled to a semi-trailer. | 860 | 182 | 1,042 | 826 |
| 23 | `fire_truck` [E3](#transport-and-emergency-vehicles) | **Fire engine**<br>Specialist vehicle carrying firefighting or rescue equipment. | 684 | 130 | 814 | 644 |
| 24 | `pickup_truck` [E4](#transport-and-emergency-vehicles) | **Pick-up**<br>Small vehicle with an open load bed behind the cab. | 1,210 | 259 | 1,469 | 1,201 |
| 25 | `van` [F4](#road-traffic) | **Van**<br>Cab and load space form a continuous body. | 2,141 | 408 | 2,549 | 1,725 |
| 26 | `car` [E4](#transport-and-emergency-vehicles) | **Car**<br>Standard passenger car. | 10,079 | 2,455 | 12,534 | 4,123 |
| 27 | `bus` [F1](#road-traffic) | **Bus**<br>Large passenger vehicle, including buses and coaches. | 1,100 | 238 | 1,338 | 904 |
| 28 | `motorcycle` [F2](#road-traffic) | **Motorcycle**<br>Powered two-wheeler. The rider has a separate person box. | 1,539 | 517 | 2,056 | 868 |
| 29 | `bicycle` [C3](#people-and-protective-equipment) | **Bicycle**<br>The bicycle and rider have separate boxes. | 1,584 | 288 | 1,872 | 928 |
| 30 | `utility_pole` [C1](#people-and-protective-equipment) | **Utility pole**<br>Supports overhead power or telecommunications lines. | 3,972 | 927 | 4,899 | 2,387 |

## Annotation format

Each line describes one axis-aligned bounding box in the order `class_id x_center y_center width height`. These three lines from [A1](#annotated-examples) describe the person, helmet and harness straps respectively.

```text
0 0.64189000 0.50780000 0.56796000 0.98132000
1 0.63804000 0.13756000 0.15660000 0.20430000
3 0.64181818 0.65027322 0.30181818 0.69945355
```

The origin is at the top left. Horizontal values are normalised by image width and vertical values by image height. Take the helmet on the second line (ID 1) in the original 275 × 183 px image.

- **Centre** — Multiply `x_center` by the image width and `y_center` by its height to get approximately (175.5, 25.2) px.
- **Size** — Multiply `width` and `height` by the corresponding image dimensions to get approximately 43.1 × 37.4 px.
- **Corners** — Subtract and add half the box dimensions to the centre coordinates. The top left is (154, 6) and the bottom right is (197, 44).

### Protective equipment

- `helmet` covers hard hats and motorcycle and cycle helmets. `no_helmet` marks a head clearly visible without one.
- `safety_vest` includes vests, separate safety straps and fall-arrest harnesses. `no_safety_vest` marks a torso clearly visible without this equipment.
- `mask` marks the mask itself. `no_mask` marks a face clearly visible without a mask.

Equipment may have a box even when someone is carrying it or it is hanging up or lying nearby. If distance, occlusion or cropping makes it unclear whether someone is wearing it, record the status as unknown.

> **Interpretation** — Labels record class and position only. They omit identity, role, action, degree of occlusion, who owns the equipment and compliance. Match each person to their equipment before estimating usage. Dividing helmet boxes by person boxes gives a misleading rate.

## Dataset statistics

[One-page overview (PDF)](reports/en-gb/dataset-statistics.pdf) · [Three-page report (PDF)](reports/en-gb/dataset-report.pdf) · [Class data (CSV)](metadata/classes.csv) · [Co-occurrence counts (CSV)](metadata/cooccurrence.csv)

### Seven-panel overview

![Detect statistics by class and split, boxes and classes per image, relative area, resolution, dataset size and box centres](charts/en-gb/dataset-statistics.png)

**(a–b) Classes and splits** — People account for 40,272 boxes (23.71%), about 200 times the 201 asphalt paver boxes. The validation set has 7,801 person boxes and just 34 paver boxes. Each paver represents 2.94% of that class’s validation targets. Both plots show class IDs on the horizontal axis and counts on a logarithmic vertical scale.

**(c–d) Density and area** — Images average 8.79 boxes, with a median of 5, a 95th percentile of 30 and a maximum of 764. The median box covers 0.315% of the image. In total, 113,774 boxes (66.98%) cover less than 1%.

**(e–f) Resolution and scale** — The 3,824 image sizes include 1280 × 720 (2,271 images), 960 × 720 (1,319) and 1080 × 1080 (1,241), the three most common. The orange dot in (f) marks this dataset.

**(g) Object positions** — The two outer strips, each 20% of the image width, contain 56.67% of car box centres and 21.87% of excavator box centres in total. The large map combines all classes. Each smaller map uses its own peak for the colour scale. Curves above and to the right show horizontal and vertical distributions respectively.

<details>
<summary>Methods, distributions and comparisons with other datasets</summary>

- Training and validation images average 8.74 and 9.00 boxes respectively. Both medians are 5. Counts include images with empty label files.
- Exactly 2,889 images have one box (14.95%) and 3,686 contain a single class (19.07%). The last point in (c) groups all 1,853 images with more than 20 boxes, including 329 with at least 51.
- In (d), relative area is normalised `width × height`. Each interval includes its upper bound. In all, 149,779 boxes (88.18%) cover at most 10% of the image.
- Panel (e) counts each image once on a 48 × 48 grid of widths and heights. There are 14,876 landscape, 2,516 square and 1,933 portrait images.
- Panel (g) places each box centre on a 100 × 100 grid and applies Gaussian smoothing with a standard deviation of 4 cells. The side strips are `x_center < 0.2` and `x_center ≥ 0.8`.

Panel (f) compares image and object counts on logarithmic axes. The datasets use different splits and annotation targets, so the figures only indicate scale.

- [PASCAL VOC 2007](https://www.robots.ox.ac.uk/`vgg/projects/pascal/VOC/voc2007/index.html) contains 9,963 images and 24,640 annotated objects across all splits.
- [CrowdHuman](https://www.crowdhuman.org/) has 19,370 training and validation images with about 470,000 people, counting each instance once.
- [Open Images V7, Table 2](https://storage.googleapis.com/openimages/web/factsfigures_v7.html) lists 1,910,098 images with boxes and 15,851,536 boxes across training, validation and test sets.

</details>

### Image counts and object sizes by class

![Training and validation images, share of boxes, median area and proportion below 1% of image area for all 31 classes](charts/en-gb/class-metrics.png)

**Helmet and cone box counts are similar, yet helmets appear in 2,491 more images.** The 10,525 cones appear in 1,536 images, averaging 6.85 per image containing cones. The 10,083 helmets appear in 4,027 images, averaging 2.50 per image containing helmets.

The 373 validation images with cones contain 3,161 cone boxes (30.03% of the class total). Each of the 34 validation images with pavers contains one paver. Together they account for 16.92% of all paver boxes. Report both validation images and boxes when assessing rare classes.

The median box covers 0.059% of the image for cones and 47.67% for pavers. Resize the longer image side to 640 px, keeping the aspect ratio and avoiding cropping. The median shorter side of the box then measures 8.56 px for cones, 15.30 px for helmets, 136.89 px for excavators and 318.65 px for pavers.

<details>
<summary>Image counts and small boxes across five groups</summary>

**11,659 images** contain at least two groups. Each image counts once within a group, so group totals overlap. Small boxes cover less than 1% of an image. Roadside infrastructure has the highest proportion of small boxes and machinery the lowest.

- **People and personal protective equipment** (IDs 0–6, 7 classes) appear in 11,023 images. Of 110,539 boxes (65.08% of all boxes), 75.65% are small.
- **Site and roadside infrastructure** (IDs 7 and 30, 2 classes) appears in 3,710 images. Of 15,424 boxes (9.08% of all boxes), 85.91% are small.
- **Construction machinery** (IDs 8–16, 9 classes) appears in 8,081 images. Of 12,504 boxes (7.36% of all boxes), 14.37% are small.
- **Construction and transport vehicles** (IDs 17–24, 8 classes) appear in 6,666 images. Of 11,047 boxes (6.50% of all boxes), 24.29% are small.
- **General road vehicles** (IDs 25–29, 5 classes) appear in 6,383 images. Of 20,349 boxes (11.98% of all boxes), 61.05% are small.

</details>

### Class co-occurrence

An image counts once per pair of classes, even if it contains several excavators and several tippers. Select the chart to enlarge it.

![Matrix of 31 classes showing shared image counts, with colours relative to the row total and orange outlines for excavators and tippers](charts/en-gb/cooccurrence-counts.png)

The orange cells have equal counts but different colours. Roughly half the 2,972 excavator images also show a tipper. Around three quarters of the 2,090 tipper images also show an excavator.

Another 745 images show both a helmet and an uncovered head, and 866 show both a safety vest or harness and an unprotected torso. Scenes can contain several people or loose equipment. Co-occurrence alone cannot tell you what a particular person is wearing.

## Annotation gallery

Including [group A](#annotated-examples), the gallery covers all 31 classes in 24 validation images with 111 boxes. Each coloured tag gives the class ID. The number after `×` counts boxes of that class in the image.

[B Roadworks and civil engineering](#roadworks-and-civil-engineering) · [C People and protective equipment](#people-and-protective-equipment) · [D Heavy machinery](#heavy-machinery) · [E Transport and emergency vehicles](#transport-and-emergency-vehicles) · [F Road traffic](#road-traffic)

### Roadworks and civil engineering

![Asphalt paver, row of bulldozers, concrete mixer and pump lorries, and cones on an access road](examples/en-gb/example-b.jpg)

In **B1**, a cone sits near the right edge. **B2** shows the blades of 5 bulldozers. In **B3**, use the drum and pumping equipment to distinguish the concrete lorries. The boxes around the 7 cones in **B4** shrink with distance along the road.

### People and protective equipment

![Work at height beside a utility pole, forklift driver, cyclist and helmet close-up](examples/en-gb/example-c.jpg)

**C1** shows two person boxes and two mask boxes beside a utility pole. In **C2**, the uncovered head has its own box. The cycle helmet in **C3** belongs to `helmet`. Only the upper body is visible in **C4**.

### Heavy machinery

![Loader, road roller, piling rig and crane](examples/en-gb/example-d.jpg)

Compare the loader’s large bucket in **D1** with the wide blades in B2. The roller and driver in **D2** have separate boxes. Compare the piling mast in **D3** with the crane jib in **D4**. Across the dataset, 4,589 images show both people and construction machinery.

### Transport and emergency vehicles

![Flatbed lorry, articulated lorry, fire engine and pick-up](examples/en-gb/example-e.jpg)

**E1** separates the flatbed lorry, crane jib and forklift. **E2** shows a bus and cars beside the articulated lorry. There are 3 fire engines in **E3**. In **E4**, compare the pick-up’s open load bed with the body of a car.

### Road traffic

![Bus, motorcycles on display, rider on a circuit and van](examples/en-gb/example-f.jpg)

The person box in **F1** lies within the bus window. **F2** shows 4 motorcycle boxes. **F3** labels the rider and equipment separately. **F4** includes a van, a car and a utility pole. Across the dataset, the 4,123 images containing cars average 3.04 cars each.

<details>
<summary>Original file names, dimensions and box counts for the 24 images A1–F4</summary>

Find each original in `images/val/`. Replace the extension with `.txt` to find its labels in `labels/val/`. Select an image reference to return to its panel.

| Ref. | Validation image file | Size (px) | Boxes |
|---|---|---:|---:|
| [A1](#annotated-examples) | `c391b9427a1e9a5dbc742cd440c5395c_18471.jpg` | 275 × 183 | 3 |
| [A2](#annotated-examples) | `07b40834be78a32162400aafc1ba9c0a_15571.jpg` | 1280 × 720 | 2 |
| [A3](#annotated-examples) | `fef653dc615b5e7fe2aae993cc19ea53_19311.jpg` | 960 × 568 | 5 |
| [A4](#annotated-examples) | `fb30d141787c60bb2f932f6141064666_19245.jpg` | 1920 × 1080 | 4 |
| [B1](#roadworks-and-civil-engineering) | `524d330bd66b12c875cbfea8a127a05d_16743.jpg` | 960 × 632 | 2 |
| [B2](#roadworks-and-civil-engineering) | `d80b04d0a3878d9b8d53bcaecbb5da23_18775.jpg` | 960 × 634 | 5 |
| [B3](#roadworks-and-civil-engineering) | `dc574d81361fa1da1ec1acdfffc8374a_18838.jpg` | 1576 × 1141 | 2 |
| [B4](#roadworks-and-civil-engineering) | `501c31a1ac087ece2d0416f1faedb870_16699.jpg` | 1366 × 768 | 14 |
| [C1](#people-and-protective-equipment) | `a5cea37a9dc79978c24171460ef30823_18042.jpg` | 1920 × 1080 | 10 |
| [C2](#people-and-protective-equipment) | `5f447b59f78119642143522f878a72dd_16915.jpg` | 1024 × 680 | 4 |
| [C3](#people-and-protective-equipment) | `29d7243d50d663577a7f9bf42dbc2eac_16116.jpg` | 1024 × 791 | 5 |
| [C4](#people-and-protective-equipment) | `d6fed01827dd8dc08f312957169f4091_18757.jpg` | 1604 × 902 | 4 |
| [D1](#heavy-machinery) | `5ae6151b14ced48347f953f987868e32_16852.jpg` | 960 × 540 | 4 |
| [D2](#heavy-machinery) | `3c4866b8db31f15cf6766c0c361355ec_16412.jpg` | 1024 × 681 | 5 |
| [D3](#heavy-machinery) | `26960fa53eb8cea0f3d85abc7698eb6c_16067.jpg` | 960 × 720 | 4 |
| [D4](#heavy-machinery) | `fecf61966587559bf89add8ad355a91b_19305.jpg` | 960 × 719 | 3 |
| [E1](#transport-and-emergency-vehicles) | `56fa17c9b0d078bf1d8a6adf8e5059eb_16800.jpg` | 1024 × 576 | 5 |
| [E2](#transport-and-emergency-vehicles) | `f0f873b727b167db8c454037dd767f21_19113.jpg` | 1023 × 684 | 4 |
| [E3](#transport-and-emergency-vehicles) | `fbea783caba0d638ca81b3b080940e60_19256.jpg` | 1024 × 683 | 5 |
| [E4](#transport-and-emergency-vehicles) | `302d707b7caee951d7f3a9c6e5ac9519_16207.jpg` | 960 × 720 | 4 |
| [F1](#road-traffic) | `9630ed9471f627fb1400cc495042765d_17775.jpg` | 1024 × 577 | 5 |
| [F2](#road-traffic) | `73696c1d0a268581f4b8145431624641_17222.jpg` | 960 × 720 | 4 |
| [F3](#road-traffic) | `cbf8ca22fab786abf8039849dccbfeea_18597.jpg` | 960 × 637 | 4 |
| [F4](#road-traffic) | `6c80536b752305408ed8474b11247d4d_17115.jpg` | 1024 × 602 | 4 |

</details>

## Data quality and limitations

- **File pairs and bounds** — Checks covered all 19,325 image and label pairs. Class IDs range from 0 to 30. All widths and heights are positive and boxes lie within the image, allowing a floating-point tolerance of `0.00001`. No two boxes in the same image match in all five fields.
- **Empty labels** — The 1,125 images without boxes comprise 923 training and 202 validation images. Some may show only background, others may lack annotations. Inspect a sample before using them as negatives.
- **Duplicate images** — All JPEG files have distinct SHA-256 hashes. Similar scenes from bursts, crops or recompression may still span both splits. Class assignments and box positions still need visual review.
- **Overlap between tasks** — This release shares all 19,325 images with the [Pose dataset](https://github.com/yihong1120/CHD-Pose-Dataset). Detect training and Pose validation share 3,081 images. Pose training and Detect validation share 3,077. Before pre-training on the other task, align the splits or reserve a separate test set unseen during training.

## Citation

Cite the version you used. The [DOI for all releases](https://doi.org/10.5281/zenodo.25623797) identifies the repository as a whole. The examples below cite the [v1.0.0 archive](https://doi.org/10.5281/zenodo.25623798). Zenodo archives the GitHub repository. If you used the full dataset from OneDrive, also report the download date in your methods. [Citation metadata](./CITATION.cff)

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

**Suggested APA citation**

> Wong, Y. H., Chang, P. K., Chang, C. J., & Cheng, C. N. (2026). *CHD Detect Dataset* (Version 1.0.0) [GitHub repository archive]. Zenodo. <https://doi.org/10.5281/zenodo.25623798>

If you also used the [Construction Hazard Detection software](https://github.com/yihong1120/Construction-Hazard-Detection#citation), cite its version separately. The [Zenodo DOI for v6.0.0](https://doi.org/10.5281/zenodo.25186297) identifies the software only.

## Sources and licence

Software agents initially searched public datasets. The team assembled the images locally, standardised the classes and revised the annotations. Scenes include construction sites, road traffic and educational or promotional material. People include children and others who are not workers. The statistics use the local JPEG files and their matching text labels.

Records currently identify local file names and splits. The JPEG EXIF data provides no usable camera make, model, author, copyright or GPS information. The names, versions and URLs of source datasets, individual image credits and licences still need verification.

### Open licence

The team releases its original material under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)** wherever it holds the necessary rights. This covers eligible documentation, detection annotations, class definitions, charts and reports in the repository and download.

You may share, adapt and use this material commercially. When sharing original or adapted material, credit the creators and source, link to the [licence](https://creativecommons.org/licenses/by/4.0/) and indicate any changes. See the [licence summary](https://creativecommons.org/licenses/by/4.0/deed.en).

**Example attribution for unmodified material**

> [CHD Detect Dataset](https://github.com/yihong1120/CHD-Detect-Dataset), Yi Hung Wong, Po Kai Chang, Chia Jung Chang and Chung Nan Cheng, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), unmodified.

### Third-party material

The project’s CC BY 4.0 licence excludes original images, third-party images in examples and reports, and upstream annotations. Check the applicable permissions and attribution requirements before using or distributing files that contain these materials.

## Contributing

Report missing labels, incorrect classes or split overlap in [Issues](https://github.com/yihong1120/CHD-Detect-Dataset/issues). Include the split (`train` or `val`), file name, class ID and suggested correction. If you can trace an image, include the source dataset URL, version and licence details.

[Back to top](#chd-detect-dataset) · [Object classes](#object-classes) · [Pose](https://github.com/yihong1120/CHD-Pose-Dataset) · [Classify](https://github.com/yihong1120/CHD-Classify-Dataset) · [OBB](https://github.com/yihong1120/CHD-OBB-Dataset) · [Segment](https://github.com/yihong1120/CHD-Segment-Dataset) · [Semantic](https://github.com/yihong1120/CHD-Semantic-Dataset) · [Depth](https://github.com/yihong1120/CHD-Depth-Dataset)
