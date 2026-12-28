<p align="center">
  <a href="README.md">English (UK)</a> · <strong>Français</strong> · <a href="README-zh-tw.md">繁體中文</a>
</p>

<p align="center">
  <a href="https://github.com/yihong1120/Construction-Hazard-Detection">Construction Hazard Detection</a> · <strong>Détection d’objets</strong> · <a href="https://github.com/yihong1120/CHD-Pose-Dataset/blob/main/README-fr.md">Estimation de pose</a> · <a href="https://github.com/yihong1120/CHD-Classify-Dataset/blob/main/README-fr.md">Classification d’images</a><br>
  <a href="https://github.com/yihong1120/CHD-OBB-Dataset/blob/main/README-fr.md">Boîtes englobantes orientées</a> · <a href="https://github.com/yihong1120/CHD-Segment-Dataset/blob/main/README-fr.md">Segmentation d’instances</a> · <a href="https://github.com/yihong1120/CHD-Semantic-Dataset/blob/main/README-fr.md">Segmentation sémantique</a> · <a href="https://github.com/yihong1120/CHD-Depth-Dataset/blob/main/README-fr.md">Estimation monoculaire de profondeur</a>
</p>

<p align="center"><small>L’accès aux six autres dépôts de données se fait sur invitation.</small></p>

<h1 align="center">CHD Detect Dataset</h1>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25623797"><img src="https://zenodo.org/badge/github/1505807570.svg" alt="DOI Zenodo de toutes les versions"></a>
  <a href="#format-des-annotations"><img src="https://img.shields.io/badge/YOLO-Detect-0069B4" alt="Format des annotations YOLO Detect"></a>
  <a href="https://huggingface.co/yihong1120/Construction-Hazard-Detection/tree/main/models/yolo26_detect_31cls"><img src="https://img.shields.io/badge/Hugging%20Face-YOLO26-FFD21E?logo=huggingface" alt="Modèles YOLO26 sur Hugging Face"></a>
  <a href="#validation-yolo26"><img src="https://img.shields.io/badge/Validation-50%20configurations-5156B8" alt="Résultats de validation des 50 configurations YOLO26"></a>
  <a href="#sources-et-licence"><img src="https://img.shields.io/badge/Cr%C3%A9ations%20originales-CC%20BY%204.0-00765A?logo=creativecommons&amp;logoColor=white" alt="CC BY 4.0 pour les créations originales et exclusions pour les contenus tiers"></a>
  <a href="CITATION.cff"><img src="https://img.shields.io/badge/Citation-CFF-35516D" alt="Métadonnées de citation du jeu de données au format CFF"></a>
</p>

<p align="center">
  Un jeu de données <code>YOLO Detect</code> avec des boîtes englobantes pour les personnes, les équipements de protection, les engins, les véhicules et les équipements routiers.
</p>

<p align="center">
  <strong>19 325</strong> images · <strong>31</strong> classes · <strong>169 863</strong> boîtes englobantes
</p>

<p align="center">
  <a href="https://1drv.ms/u/c/fe8347250d266d29/IQBPGofzRJs7TKHWB8mmndqQAQDoRLQ8PMHdzVR-QjpEDVY?e=c6aby3"><strong>Télécharger Detect</strong></a> ·
  <a href="#validation-yolo26">Validation YOLO26</a> ·
  <a href="#démarrage-rapide">Démarrage</a> ·
  <a href="#classes-dobjets">Classes</a> ·
  <a href="#format-des-annotations">Annotations</a> ·
  <a href="#statistiques-du-jeu-de-données">Statistiques</a> ·
  <a href="#galerie-des-annotations">Galerie</a> ·
  <a href="#qualité-et-limites-des-données">Qualité</a> ·
  <a href="#citation">Citation</a> ·
  <a href="#sources-et-licence">CC BY 4.0</a>
</p>

## Exemples annotés

![Équipements de protection, pelle chargeant un camion, chariot élévateur et nacelle](examples/fr/example-a.jpg)

Dans **A1**, trois boîtes délimitent la personne, le casque et les bretelles du harnais. Dans **A2**, le godet surplombe la benne, ce qui explique le chevauchement des boîtes de la pelle et du camion. Comparez le cariste en **A3** aux personnes dans la nacelle en **A4**.

[Voir les 20 autres exemples](#galerie-des-annotations) · [Lire les annotations de l’image A1](#format-des-annotations)

## Démarrage rapide

Ce dépôt contient les [exemples annotés](examples/fr/), les [graphiques](charts/fr/), les [rapports](reports/fr/) et les [tableaux de données](metadata/).

### Téléchargement et vérification

[Téléchargez le jeu de données Detect sur OneDrive](https://1drv.ms/u/c/fe8347250d266d29/IQBPGofzRJs7TKHWB8mmndqQAQDoRLQ8PMHdzVR-QjpEDVY?e=c6aby3) et vérifiez [quels fichiers relèvent de la licence CC BY 4.0](#sources-et-licence). Décompressez l’archive et exécutez les commandes depuis le répertoire contenant `data.yaml`. Voici les principaux fichiers.

```text
.
├── data.yaml          # Identifiants, noms des classes et chemins des sous-ensembles
├── README.md
├── images/
│   ├── train/         # 15 460 images JPEG
│   └── val/           #  3 865 images JPEG
└── labels/
    ├── train/         # 135 077 boîtes
    └── val/           #  34 786 boîtes
```

L’entraînement et la validation regroupent respectivement environ **80 % et 20 %** des images. Il n’y a pas de jeu de test distinct. Les fichiers sont associés par sous-ensemble et par nom de base. Par exemple, `images/val/abc.jpg` correspond à `labels/val/abc.txt`, avec une ligne par objet.

> **Vérifiez la répartition avant de combiner les tâches.** Detect et Pose utilisent les mêmes images, mais [6 158 passent de l’entraînement à la validation ou inversement](#qualité-et-limites-des-données). Les identifiants diffèrent aussi. Un cône porte le numéro `7` dans Detect et `1` dans Pose.

<details>
<summary>Vérifier les paires image-annotation et compter les boîtes avec Python 3</summary>

Ce script utilise uniquement la bibliothèque standard de Python. Il affiche les totaux par sous-ensemble une fois les noms de fichiers appariés et les effectifs de cette version vérifiés.

```python
from pathlib import Path

for split, expected in {"train": (15460, 135077), "val": (3865, 34786)}.items():
    images = {p.stem for p in (Path("images") / split).glob("*.jpg")}
    labels = {p.stem: p for p in (Path("labels") / split).glob("*.txt")}
    if images != labels.keys():
        raise ValueError(f"{split} — {len(images ^ labels.keys())} noms de fichiers sans correspondance")
    boxes = sum(
        1 for path in labels.values()
        for line in path.read_text(encoding="utf-8").splitlines() if line.strip()
    )
    if (len(images), boxes) != expected:
        raise ValueError(f"{split} — les totaux diffèrent de ceux de cette version")
    print(f"{split}  {len(images)} images  {boxes} boîtes")
```

</details>

### Entraîner un modèle

Si nécessaire, installez [Ultralytics](https://docs.ultralytics.com/quickstart/) avec `python -m pip install ultralytics`. Exécutez ces commandes dans Bash et indiquez le chemin local du fichier de [poids YOLO Detect](https://docs.ultralytics.com/tasks/detect/). Le [guide d’entraînement](https://docs.ultralytics.com/modes/train/) présente les autres options.

```bash
read -r -p "Chemin des poids du modèle Detect (.pt) " weights
yolo detect train data="$PWD/data.yaml" model="$weights"
```

## Validation YOLO26

[Modèles à 31 classes](https://huggingface.co/yihong1120/Construction-Hazard-Detection/tree/0c1f6624c473926a46c253a4635a324397371b9c/models/yolo26_detect_31cls) · [Méthode et graphiques](https://huggingface.co/yihong1120/Construction-Hazard-Detection/blob/0c1f6624c473926a46c253a4635a324397371b9c/evaluation/yolo26_detect_31cls/README.md) · [Révision `0c1f662`](https://huggingface.co/yihong1120/Construction-Hazard-Detection/tree/0c1f6624c473926a46c253a4635a324397371b9c)

Les 50 configurations ont été évaluées sur les mêmes 3 865 images de validation et 34 786 boîtes. Les 15 460 images d’entraînement du jeu initial ont donné 46 236 images après augmentation. Les empreintes SHA-256 confirment que les images et les annotations de validation sont inchangées et qu’aucun JPEG identique ne figure dans les deux ensembles. Des scènes similaires peuvent toutefois apparaître dans les deux ensembles. Il n’existe pas de jeu de test indépendant.

**mAP50–95 des boîtes (%)**, avec un lot de taille 1. La colonne FP32 utilise ONNX Runtime CUDA et les autres utilisent TensorRT. La quantification partielle conserve la tête de détection en virgule flottante. Les deux résolutions ont fait l’objet d’entraînements distincts et le nombre d’époques varie.

| YOLO26 | Entrée | FP32 | FP16 | INT8 PTQ | INT8 QAT | Partial PTQ |
|---|---:|---:|---:|---:|---:|---:|
| YOLO26n | 640 | 46,95 | 46,95 | 46,37 | 45,84 | 46,44 |
| YOLO26n | 960 | 49,43 | 49,41 | 48,23 | 48,33 | 48,74 |
| YOLO26s | 640 | 53,11 | 53,09 | 52,39 | 51,64 | 52,57 |
| YOLO26s | 960 | 55,32 | 55,25 | 54,56 | 53,16 | 54,73 |
| YOLO26m | 640 | 56,48 | 56,46 | 55,90 | 55,38 | 56,25 |
| YOLO26m | 960 | 58,15 | 58,15 | 56,73 | 57,41 | 57,66 |
| YOLO26l | 640 | 58,15 | 58,10 | 57,04 | 56,12 | 57,96 |
| YOLO26l | 960 | 60,02 | 59,98 | 59,00 | 58,44 | 59,87 |
| YOLO26x | 640 | 59,56 | 59,53 | 57,35 | 57,84 | 59,31 |
| YOLO26x | 960 | 60,56 | 60,49 | 49,05 | 58,61 | 59,88 |

[50 résultats](metadata/yolo26_summary.csv) · [1 550 résultats par classe](metadata/yolo26_per_class.csv) · [Meilleure AP par classe](metadata/yolo26_best_by_class.csv) · [Écart entre 960 et 640](metadata/yolo26_resolution_delta.csv)

Utilisez les modèles de `models/yolo26_detect_31cls/` pour ces classes. Les anciens modèles à 11 classes utilisent d’autres identifiants. Les modèles sont sous licence AGPL-3.0. Voir les [conditions du jeu de données](#sources-et-licence).

## Classes d’objets

Les identifiants suivent `data.yaml`. Les colonnes **Entraînement**, **Validation** et **Total** comptent les boîtes. **Images** compte les images distinctes contenant la classe. Les 7 cônes de [B4](#travaux-routiers-et-génie-civil) donnent 7 boîtes dans 1 image.

Sélectionnez un exemple pour voir le groupe correspondant. Les images 1 à 4 se lisent de gauche à droite, d’abord en haut, puis en bas.

| ID | Classe et exemple | Description | Entraînement | Validation | Total | Images |
|---:|---|---|---:|---:|---:|---:|
| 0 | `person` [A1](#exemples-annotés) | **Personne**<br>Corps entier ou partie visible, y compris les passants et les enfants. | 32 471 | 7 801 | 40 272 | 10 893 |
| 1 | `helmet` [A1](#exemples-annotés) | **Casque**<br>Casques de chantier, de moto ou de vélo. | 7 994 | 2 089 | 10 083 | 4 027 |
| 2 | `no_helmet` [C2](#personnes-et-équipements-de-protection) | **Sans casque**<br>Tête visiblement dépourvue de casque. | 15 512 | 3 517 | 19 029 | 5 891 |
| 3 | `safety_vest` [A1](#exemples-annotés) | **Gilet de sécurité ou harnais**<br>Inclut les bretelles jaunes seules et les harnais antichute. | 7 706 | 2 112 | 9 818 | 4 089 |
| 4 | `no_safety_vest` [C3](#personnes-et-équipements-de-protection) | **Sans gilet de sécurité**<br>Torse visiblement dépourvu de gilet ou de harnais. | 16 356 | 3 634 | 19 990 | 6 677 |
| 5 | `mask` [C1](#personnes-et-équipements-de-protection) | **Masque**<br>Masque visible, même posé à part. | 1 039 | 345 | 1 384 | 644 |
| 6 | `no_mask` [A3](#exemples-annotés) | **Sans masque**<br>Visage visiblement dépourvu de masque. | 7 999 | 1 964 | 9 963 | 4 620 |
| 7 | `safety_cone` [B4](#travaux-routiers-et-génie-civil) | **Cône de signalisation**<br>Balise conique, souvent disposée en file le long d’une route. | 7 364 | 3 161 | 10 525 | 1 536 |
| 8 | `excavator` [A2](#exemples-annotés) | **Pelle mécanique**<br>Flèche, balancier et godet pour creuser ou charger. | 2 896 | 1 142 | 4 038 | 2 972 |
| 9 | `bulldozer` [B2](#travaux-routiers-et-génie-civil) | **Bouteur**<br>Large lame frontale pour pousser la terre et les gravats. | 474 | 124 | 598 | 513 |
| 10 | `loader` [D1](#engins-de-chantier) | **Chargeuse**<br>Grand godet frontal pour ramasser et charger des matériaux. | 1 278 | 293 | 1 571 | 1 348 |
| 11 | `road_roller` [D2](#engins-de-chantier) | **Rouleau compresseur**<br>Cylindres en acier ou pneus pour compacter la chaussée. | 510 | 130 | 640 | 530 |
| 12 | `asphalt_paver` [B1](#travaux-routiers-et-génie-civil) | **Finisseur**<br>Répand et égalise l’enrobé. | 167 | 34 | 201 | 188 |
| 13 | `crane` [D3](#engins-de-chantier) | **Grue**<br>Flèche ou tour servant au levage des charges. | 1 849 | 473 | 2 322 | 1 490 |
| 14 | `forklift` [A3](#exemples-annotés) | **Chariot élévateur**<br>Fourches et mât pour lever et déplacer des charges. | 898 | 152 | 1 050 | 931 |
| 15 | `aerial_work_platform` [A4](#exemples-annotés) | **Nacelle élévatrice**<br>Plateforme ou panier qui élève des personnes. | 1 287 | 263 | 1 550 | 1 234 |
| 16 | `piling_rig` [D3](#engins-de-chantier) | **Machine de battage**<br>Mât guidant les outils de mise en place des pieux de fondation. | 434 | 100 | 534 | 447 |
| 17 | `dump_truck` [A2](#exemples-annotés) | **Camion-benne**<br>Benne basculante pour décharger de la terre ou du gravier. | 2 947 | 1 240 | 4 187 | 2 090 |
| 18 | `concrete_mixer_truck` [B3](#travaux-routiers-et-génie-civil) | **Camion-toupie**<br>Tambour rotatif pour malaxer et transporter le béton. | 907 | 354 | 1 261 | 1 010 |
| 19 | `concrete_pump_truck` [B3](#travaux-routiers-et-génie-civil) | **Camion-pompe à béton**<br>Pompe et conduites pour acheminer le béton. | 433 | 85 | 518 | 447 |
| 20 | `flatbed_truck` [E1](#véhicules-de-transport-et-de-secours) | **Camion-plateau**<br>Plateau ouvert pour les charges longues ou le matériel. | 656 | 210 | 866 | 736 |
| 21 | `box_truck` [D4](#engins-de-chantier) | **Camion fourgon**<br>Caisse fermée distincte derrière la cabine. | 731 | 159 | 890 | 752 |
| 22 | `semi_trailer` [E2](#véhicules-de-transport-et-de-secours) | **Ensemble articulé**<br>Tracteur routier attelé à une semi-remorque. | 860 | 182 | 1 042 | 826 |
| 23 | `fire_truck` [E3](#véhicules-de-transport-et-de-secours) | **Camion de pompiers**<br>Véhicule équipé pour la lutte contre les incendies ou les secours. | 684 | 130 | 814 | 644 |
| 24 | `pickup_truck` [E4](#véhicules-de-transport-et-de-secours) | **Pick-up**<br>Véhicule léger à benne ouverte derrière la cabine. | 1 210 | 259 | 1 469 | 1 201 |
| 25 | `van` [F4](#circulation-routière) | **Fourgonnette**<br>Habitacle et espace de chargement dans une carrosserie continue. | 2 141 | 408 | 2 549 | 1 725 |
| 26 | `car` [E4](#véhicules-de-transport-et-de-secours) | **Voiture**<br>Voiture particulière. | 10 079 | 2 455 | 12 534 | 4 123 |
| 27 | `bus` [F1](#circulation-routière) | **Bus**<br>Grand véhicule de transport de voyageurs, autobus ou autocar. | 1 100 | 238 | 1 338 | 904 |
| 28 | `motorcycle` [F2](#circulation-routière) | **Moto**<br>Deux-roues motorisé. Le conducteur est annoté séparément. | 1 539 | 517 | 2 056 | 868 |
| 29 | `bicycle` [C3](#personnes-et-équipements-de-protection) | **Vélo**<br>Le vélo et le cycliste ont chacun leur boîte. | 1 584 | 288 | 1 872 | 928 |
| 30 | `utility_pole` [C1](#personnes-et-équipements-de-protection) | **Poteau de réseau**<br>Support de lignes électriques ou de télécommunications aériennes. | 3 972 | 927 | 4 899 | 2 387 |

## Format des annotations

Chaque ligne décrit une boîte parallèle aux axes de l’image, dans l’ordre `class_id x_center y_center width height`. Ces trois lignes de [A1](#exemples-annotés) correspondent respectivement à la personne, au casque et aux bretelles du harnais.

```text
0 0.64189000 0.50780000 0.56796000 0.98132000
1 0.63804000 0.13756000 0.15660000 0.20430000
3 0.64181818 0.65027322 0.30181818 0.69945355
```

L’origine se trouve en haut à gauche. Les valeurs horizontales sont normalisées par la largeur et les valeurs verticales par la hauteur de l’image. Prenons le casque de la deuxième ligne (ID 1) dans l’image originale de 275 × 183 px.

- **Centre** — Multipliez `x_center` par la largeur de l’image et `y_center` par sa hauteur pour obtenir environ x = 175,5 et y = 25,2 px.
- **Dimensions** — Multipliez `width` et `height` par les dimensions correspondantes de l’image pour obtenir environ 43,1 × 37,4 px.
- **Coins** — Soustrayez puis ajoutez les demi-dimensions de la boîte aux coordonnées du centre. Le coin supérieur gauche est en (154, 6) et le coin inférieur droit en (197, 44).

### Équipements de protection

- `helmet` regroupe les casques de chantier, de moto et de vélo. `no_helmet` délimite une tête visiblement dépourvue de casque.
- `safety_vest` inclut les gilets, les bretelles de sécurité seules et les harnais antichute. `no_safety_vest` délimite un torse visiblement dépourvu de ces équipements.
- `mask` délimite le masque lui-même. `no_mask` délimite un visage visiblement dépourvu de masque.

Un équipement peut être annoté même s’il est tenu à la main, suspendu ou posé à proximité. Si la distance, un obstacle ou le cadrage empêche de déterminer si la personne le porte, conservez le statut « inconnu ».

> **Interprétation** — Les annotations indiquent uniquement la classe et la position. Elles ne précisent ni l’identité, ni la fonction, ni l’action, ni le degré d’occultation, ni l’appartenance de l’équipement, ni la conformité. Associez chaque personne à son équipement avant d’estimer le taux de port. Diviser le nombre de casques par le nombre de personnes fausse ce taux.

## Statistiques du jeu de données

[Synthèse sur une page (PDF)](reports/fr/dataset-statistics.pdf) · [Rapport de trois pages (PDF)](reports/fr/dataset-report.pdf) · [Données par classe (CSV)](metadata/classes.csv) · [Cooccurrences (CSV)](metadata/cooccurrence.csv)

### Vue en sept graphiques

![Statistiques de Detect par classe et sous-ensemble, boîtes et classes par image, surface relative, résolution, taille du jeu et centres des boîtes](charts/fr/dataset-statistics.png)

**(a–b) Classes et répartition** — Les personnes représentent 40 272 boîtes (23,71 %), soit environ 200 fois les 201 boîtes des finisseurs. En validation, on compte 7 801 boîtes de personnes et seulement 34 de finisseurs. Chaque finisseur représente donc 2,94 % des objets de sa classe en validation. Les deux graphiques présentent les identifiants en abscisse et les effectifs en ordonnée sur une échelle logarithmique.

**(c–d) Densité et surface** — Une image contient en moyenne 8,79 boîtes. La médiane est de 5, le 95ᵉ centile de 30 et le maximum de 764. La surface médiane d’une boîte représente 0,315 % de l’image. Au total, 113 774 boîtes (66,98 %) en couvrent moins de 1 %.

**(e–f) Résolution et taille** — Parmi les 3 824 formats, les plus fréquents sont 1280 × 720 (2 271 images), 960 × 720 (1 319) et 1080 × 1080 (1 241). Le point orange en (f) représente ce jeu de données.

**(g) Position des objets** — Les bandes latérales couvrant chacune 20 % de la largeur regroupent 56,67 % des centres des boîtes de voitures et 21,87 % de ceux des pelles. La grande carte réunit toutes les classes. Chaque petite carte ajuste son échelle de couleurs à son maximum. Les courbes en haut et à droite indiquent respectivement les distributions horizontale et verticale.

<details>
<summary>Méthodes, distributions et comparaison avec d’autres jeux de données</summary>

- Les moyennes sont de 8,74 boîtes par image en entraînement et de 9,00 en validation. Les deux médianes valent 5. Les images sans annotation sont incluses.
- On compte 2 889 images avec une seule boîte (14,95 %) et 3 686 avec une seule classe (19,07 %). Le dernier point de (c) regroupe les 1 853 images ayant plus de 20 boîtes, dont 329 en ont au moins 51.
- En (d), la surface relative est le produit des dimensions normalisées `width × height`. Chaque intervalle inclut sa borne supérieure. Au total, 149 779 boîtes (88,18 %) couvrent au plus 10 % de l’image.
- En (e), chaque image compte une fois dans une grille de 48 × 48 cases selon sa largeur et sa hauteur. On trouve 14 876 images au format paysage, 2 516 carrées et 1 933 au format portrait.
- En (g), les centres des boîtes sont projetés sur une grille de 100 × 100 cases avec un lissage gaussien d’écart type 4 cases. Les bandes latérales correspondent à `x_center < 0.2` ou `x_center ≥ 0.8`.

Le graphique (f) compare les nombres d’images et d’objets sur deux axes logarithmiques. Les répartitions et les objets annotés diffèrent entre les jeux. Seuls les ordres de grandeur sont comparables.

- [PASCAL VOC 2007](https://www.robots.ox.ac.uk/`vgg/projects/pascal/VOC/voc2007/index.html) compte 9 963 images et 24 640 objets annotés, tous sous-ensembles confondus.
- [CrowdHuman](https://www.crowdhuman.org/) compte 19 370 images d’entraînement et de validation pour environ 470 000 personnes, chaque occurrence comptant une fois.
- Le [tableau 2 d’Open Images V7](https://storage.googleapis.com/openimages/web/factsfigures_v7.html) recense 1 910 098 images avec annotations et 15 851 536 boîtes pour l’entraînement, la validation et le test.

</details>

### Nombre d’images et taille des objets par classe

![Images d’entraînement et de validation, part des boîtes, surface médiane et proportion sous 1 % de la surface de l’image pour les 31 classes](charts/fr/class-metrics.png)

**Les nombres de casques et de cônes sont proches, mais les casques figurent dans 2 491 images de plus.** Les 10 525 cônes se répartissent sur 1 536 images, soit 6,85 par image contenant des cônes. Les 10 083 casques figurent dans 4 027 images, soit 2,50 par image contenant des casques.

Les 373 images de validation contenant des cônes totalisent 3 161 boîtes de cette classe (30,03 % du total). Les 34 images de validation avec un finisseur en montrent chacune un seul, soit 16,92 % du total de la classe. Pour les classes rares, précisez à la fois le nombre d’images et le nombre de boîtes en validation.

La surface médiane des boîtes représente 0,059 % de l’image pour les cônes et 47,67 % pour les finisseurs. Après redimensionnement du grand côté de l’image à 640 px, sans recadrage ni déformation, la médiane du petit côté des boîtes vaut 8,56 px pour les cônes, 15,30 px pour les casques, 136,89 px pour les pelles et 318,65 px pour les finisseurs.

<details>
<summary>Nombre d’images et part des petites boîtes dans cinq groupes</summary>

**11 659 images** contiennent au moins deux groupes. Chaque image compte une seule fois par groupe. Les effectifs ne s’additionnent donc pas. Les petites boîtes couvrent moins de 1 % de l’image. Leur proportion est maximale pour les équipements routiers et minimale pour les engins.

- **Personnes et équipements de protection individuelle** (ID 0–6, 7 classes) — 11 023 images et 110 539 boîtes (65,08 % du total), dont 75,65 % de petites boîtes.
- **Équipements de chantier et de voirie** (ID 7 et 30, 2 classes) — 3 710 images et 15 424 boîtes (9,08 % du total), dont 85,91 % de petites boîtes.
- **Engins de chantier** (ID 8–16, 9 classes) — 8 081 images et 12 504 boîtes (7,36 % du total), dont 14,37 % de petites boîtes.
- **Véhicules de chantier et de transport** (ID 17–24, 8 classes) — 6 666 images et 11 047 boîtes (6,50 % du total), dont 24,29 % de petites boîtes.
- **Véhicules courants** (ID 25–29, 5 classes) — 6 383 images et 20 349 boîtes (11,98 % du total), dont 61,05 % de petites boîtes.

</details>

### Cooccurrence des classes

Chaque image compte une seule fois par paire de classes, même si plusieurs pelles et plusieurs camions-bennes y figurent. Cliquez sur le graphique pour l’agrandir.

![Matrice des 31 classes avec effectifs communs, couleurs relatives au total de la ligne et encadrés orange pour les pelles et les camions-bennes](charts/fr/cooccurrence-counts.png)

Les cases encadrées en orange ont le même effectif mais des couleurs différentes. Environ la moitié des 2 972 images de pelles montrent aussi un camion-benne. Environ les trois quarts des 2 090 images de camions-bennes montrent aussi une pelle.

Par ailleurs, 745 images montrent à la fois un casque et une tête nue, et 866 un gilet ou un harnais et un torse sans protection. La présence de plusieurs personnes ou d’équipements posés à part empêche de déduire de cette seule cooccurrence ce que porte chaque personne.

## Galerie des annotations

Avec le [groupe A](#exemples-annotés), la galerie couvre les 31 classes dans 24 images de validation contenant 111 boîtes. Chaque étiquette colorée indique l’identifiant de la classe. Le nombre après `×` donne le nombre de boîtes de cette classe dans l’image.

[B Travaux routiers et génie civil](#travaux-routiers-et-génie-civil) · [C Personnes et équipements de protection](#personnes-et-équipements-de-protection) · [D Engins de chantier](#engins-de-chantier) · [E Véhicules de transport et de secours](#véhicules-de-transport-et-de-secours) · [F Circulation routière](#circulation-routière)

### Travaux routiers et génie civil

![Finisseur, rangée de bouteurs, camion-toupie, camion-pompe et cônes sur une voie d’accès](examples/fr/example-b.jpg)

En **B1**, un cône se trouve près du bord droit. **B2** montre les lames de 5 bouteurs. En **B3**, le tambour et la pompe distinguent les deux types de camions à béton. En **B4**, les boîtes des 7 cônes rétrécissent avec la distance le long de la route.

### Personnes et équipements de protection

![Travail en hauteur près d’un poteau, cariste, cycliste et gros plan sur un casque](examples/fr/example-c.jpg)

En **C1**, deux boîtes de personnes et deux de masques se trouvent près d’un poteau. En **C2**, la tête nue a sa propre boîte. Le casque de vélo de **C3** appartient à `helmet`. En **C4**, seul le haut du corps est visible.

### Engins de chantier

![Chargeuse, rouleau compresseur, machine de battage et grue](examples/fr/example-d.jpg)

Comparez le grand godet de la chargeuse en **D1** aux larges lames de B2. En **D2**, le rouleau et son conducteur ont des boîtes distinctes. Comparez le mât de battage de **D3** à la flèche de la grue de **D4**. Au total, 4 589 images montrent à la fois des personnes et des engins de chantier.

### Véhicules de transport et de secours

![Camion-plateau, ensemble articulé, camion de pompiers et pick-up](examples/fr/example-e.jpg)

**E1** distingue le camion-plateau, la flèche de la grue et le chariot élévateur. **E2** montre un bus et des voitures à côté de l’ensemble articulé. **E3** présente 3 camions de pompiers. En **E4**, comparez la benne ouverte du pick-up à la carrosserie d’une voiture.

### Circulation routière

![Bus, exposition de motos, pilote sur circuit et fourgonnette](examples/fr/example-f.jpg)

En **F1**, la boîte de la personne se trouve dans l’encadrement de la fenêtre du bus. **F2** montre 4 boîtes de motos. **F3** distingue le pilote de son équipement. **F4** réunit une fourgonnette, une voiture et un poteau. Les 4 123 images contenant des voitures en montrent en moyenne 3,04 chacune.

<details>
<summary>Noms des fichiers, dimensions et nombres de boîtes des 24 images A1 à F4</summary>

Cherchez l’original dans `images/val/`. Remplacez l’extension par `.txt` pour trouver ses annotations dans `labels/val/`. Sélectionnez la référence pour revenir à l’image.

| Réf. | Fichier de validation | Dimensions (px) | Boîtes |
|---|---|---:|---:|
| [A1](#exemples-annotés) | `c391b9427a1e9a5dbc742cd440c5395c_18471.jpg` | 275 × 183 | 3 |
| [A2](#exemples-annotés) | `07b40834be78a32162400aafc1ba9c0a_15571.jpg` | 1280 × 720 | 2 |
| [A3](#exemples-annotés) | `fef653dc615b5e7fe2aae993cc19ea53_19311.jpg` | 960 × 568 | 5 |
| [A4](#exemples-annotés) | `fb30d141787c60bb2f932f6141064666_19245.jpg` | 1920 × 1080 | 4 |
| [B1](#travaux-routiers-et-génie-civil) | `524d330bd66b12c875cbfea8a127a05d_16743.jpg` | 960 × 632 | 2 |
| [B2](#travaux-routiers-et-génie-civil) | `d80b04d0a3878d9b8d53bcaecbb5da23_18775.jpg` | 960 × 634 | 5 |
| [B3](#travaux-routiers-et-génie-civil) | `dc574d81361fa1da1ec1acdfffc8374a_18838.jpg` | 1576 × 1141 | 2 |
| [B4](#travaux-routiers-et-génie-civil) | `501c31a1ac087ece2d0416f1faedb870_16699.jpg` | 1366 × 768 | 14 |
| [C1](#personnes-et-équipements-de-protection) | `a5cea37a9dc79978c24171460ef30823_18042.jpg` | 1920 × 1080 | 10 |
| [C2](#personnes-et-équipements-de-protection) | `5f447b59f78119642143522f878a72dd_16915.jpg` | 1024 × 680 | 4 |
| [C3](#personnes-et-équipements-de-protection) | `29d7243d50d663577a7f9bf42dbc2eac_16116.jpg` | 1024 × 791 | 5 |
| [C4](#personnes-et-équipements-de-protection) | `d6fed01827dd8dc08f312957169f4091_18757.jpg` | 1604 × 902 | 4 |
| [D1](#engins-de-chantier) | `5ae6151b14ced48347f953f987868e32_16852.jpg` | 960 × 540 | 4 |
| [D2](#engins-de-chantier) | `3c4866b8db31f15cf6766c0c361355ec_16412.jpg` | 1024 × 681 | 5 |
| [D3](#engins-de-chantier) | `26960fa53eb8cea0f3d85abc7698eb6c_16067.jpg` | 960 × 720 | 4 |
| [D4](#engins-de-chantier) | `fecf61966587559bf89add8ad355a91b_19305.jpg` | 960 × 719 | 3 |
| [E1](#véhicules-de-transport-et-de-secours) | `56fa17c9b0d078bf1d8a6adf8e5059eb_16800.jpg` | 1024 × 576 | 5 |
| [E2](#véhicules-de-transport-et-de-secours) | `f0f873b727b167db8c454037dd767f21_19113.jpg` | 1023 × 684 | 4 |
| [E3](#véhicules-de-transport-et-de-secours) | `fbea783caba0d638ca81b3b080940e60_19256.jpg` | 1024 × 683 | 5 |
| [E4](#véhicules-de-transport-et-de-secours) | `302d707b7caee951d7f3a9c6e5ac9519_16207.jpg` | 960 × 720 | 4 |
| [F1](#circulation-routière) | `9630ed9471f627fb1400cc495042765d_17775.jpg` | 1024 × 577 | 5 |
| [F2](#circulation-routière) | `73696c1d0a268581f4b8145431624641_17222.jpg` | 960 × 720 | 4 |
| [F3](#circulation-routière) | `cbf8ca22fab786abf8039849dccbfeea_18597.jpg` | 960 × 637 | 4 |
| [F4](#circulation-routière) | `6c80536b752305408ed8474b11247d4d_17115.jpg` | 1024 × 602 | 4 |

</details>

## Qualité et limites des données

- **Fichiers et limites** — Les contrôles ont porté sur les 19 325 paires image-annotation. Les identifiants vont de 0 à 30. Les largeurs et hauteurs sont positives et les boîtes restent dans l’image avec une tolérance numérique de `0.00001`. Aucune image ne contient deux boîtes identiques sur les cinq champs.
- **Annotations vides** — Les 1 125 images sans boîte se répartissent entre 923 images d’entraînement et 202 de validation. Certaines peuvent ne montrer que le fond, d’autres avoir des annotations manquantes. Examinez un échantillon avant de les utiliser comme exemples négatifs.
- **Doublons** — Chaque fichier JPEG a une empreinte SHA-256 distincte. Des vues proches issues de rafales, de recadrages ou de recompressions peuvent figurer dans les deux sous-ensembles. Les classes et les positions des boîtes restent à vérifier visuellement.
- **Chevauchement entre tâches** — Cette version partage ses 19 325 images avec le [jeu Pose](https://github.com/yihong1120/CHD-Pose-Dataset/blob/main/README-fr.md). L’entraînement de Detect et la validation de Pose ont 3 081 images en commun. L’entraînement de Pose et la validation de Detect en ont 3 077. Avant un préentraînement sur l’autre tâche, harmonisez les répartitions ou réservez un jeu de test indépendant exclu de l’entraînement.

## Citation

Citez la version utilisée. Le [DOI commun à toutes les versions](https://doi.org/10.5281/zenodo.25623797) identifie le dépôt dans son ensemble. Les exemples ci-dessous citent [la version v1.0.0](https://doi.org/10.5281/zenodo.25623798) du dépôt GitHub archivée sur Zenodo. Si vous avez utilisé le jeu de données complet disponible sur OneDrive, précisez aussi la date du téléchargement dans votre méthodologie. [Métadonnées de citation](./CITATION.cff)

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

**Référence suggérée au format APA**

> Wong, Y. H., Chang, P. K., Chang, C. J., & Cheng, C. N. (2026). *CHD Detect Dataset* (Version 1.0.0) [GitHub repository archive]. Zenodo. <https://doi.org/10.5281/zenodo.25623798>

Si vous avez également utilisé le [logiciel Construction Hazard Detection](https://github.com/yihong1120/Construction-Hazard-Detection#citation), citez séparément la version utilisée. Le [DOI Zenodo de la version v6.0.0](https://doi.org/10.5281/zenodo.25186297) désigne uniquement le logiciel.

## Sources et licence

Des agents logiciels ont d’abord recherché des jeux de données publics. L’équipe a rassemblé les images localement, harmonisé les classes et révisé les annotations. Les scènes couvrent les chantiers, la circulation et des supports pédagogiques ou promotionnels. Des enfants et des personnes extérieures au chantier y figurent aussi. Les statistiques proviennent des fichiers JPEG locaux et des annotations texte correspondantes.

Les informations disponibles permettent de retrouver les noms des fichiers locaux et leur répartition. Les données EXIF des JPEG ne fournissent aucune information exploitable sur la marque ou le modèle de l’appareil, l’auteur, les droits ou la position GPS. Les noms, versions et URL des jeux sources ainsi que les auteurs et licences de chaque image restent à vérifier.

### Licence ouverte

L’équipe publie ses créations sous **[licence Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)** dans la limite des droits dont elle dispose. Cela couvre la documentation, les annotations de détection, les définitions des classes, les graphiques et les rapports concernés dans le dépôt et l’archive.

Vous pouvez partager, adapter et exploiter ces contenus à des fins commerciales. Lors de la diffusion de l’original ou d’une adaptation, citez les auteurs et la source, ajoutez un lien vers la [licence](https://creativecommons.org/licenses/by/4.0/) et indiquez les modifications éventuelles. Consultez le [résumé en français](https://creativecommons.org/licenses/by/4.0/deed.fr).

**Exemple de mention pour un contenu non modifié**

> [CHD Detect Dataset](https://github.com/yihong1120/CHD-Detect-Dataset), Yi Hung Wong, Po Kai Chang, Chia Jung Chang et Chung Nan Cheng, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), sans modification.

### Contenus de tiers

La licence CC BY 4.0 du projet exclut les images originales, les images de tiers figurant dans les exemples et les rapports, ainsi que les annotations issues des jeux sources. Avant d’utiliser ou de diffuser des fichiers contenant ces éléments, vérifiez les autorisations et les obligations d’attribution applicables.

## Contribuer

Signalez les annotations manquantes, les erreurs de classe ou les chevauchements dans [Issues](https://github.com/yihong1120/CHD-Detect-Dataset/issues). Précisez le sous-ensemble (`train` ou `val`), le nom du fichier, l’identifiant de classe et la correction proposée. Si vous connaissez l’origine d’une image, ajoutez l’URL, la version et la licence du jeu source.

[Haut de page](#chd-detect-dataset) · [Classes d’objets](#classes-dobjets) · [Pose](https://github.com/yihong1120/CHD-Pose-Dataset/blob/main/README-fr.md) · [Classify](https://github.com/yihong1120/CHD-Classify-Dataset/blob/main/README-fr.md) · [OBB](https://github.com/yihong1120/CHD-OBB-Dataset/blob/main/README-fr.md) · [Segment](https://github.com/yihong1120/CHD-Segment-Dataset/blob/main/README-fr.md) · [Semantic](https://github.com/yihong1120/CHD-Semantic-Dataset/blob/main/README-fr.md) · [Depth](https://github.com/yihong1120/CHD-Depth-Dataset/blob/main/README-fr.md)
