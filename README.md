# GSU-Urban3D-Perception

[![DOI](https://img.shields.io/badge/DOI-10.3390%2Fapp162412209-blue)](https://doi.org/10.3390/app162412209)
[![Journal](https://img.shields.io/badge/Applied%20Sciences-2026%2C%2016(24)%2C%2012209-2ea44f)](https://www.mdpi.com/2076-3417/16/24/12209)
[![Open Access PDF](https://img.shields.io/badge/Open%20Access-PDF-d9534f)](https://www.mdpi.com/2076-3417/16/24/12209/pdf)

**Cross-City Understanding of Detection and Semantic Segmentation in Equirectangular Urban Panoramas**  
*Derived Dataset Metadata, Split Manifests, Corridor Source References, and Benchmark Documentation*

**Published Paper:** [*Applied Sciences* **2026**, *16*(24), 12209](https://www.mdpi.com/2076-3417/16/24/12209) *(Special Issue: [Advanced Signal and Image Processing for Applied Engineering](https://www.mdpi.com/journal/applsci/special_issues/7D3V0059G7))*  
**DOI:** [https://doi.org/10.3390/app162412209](https://doi.org/10.3390/app162412209) | **Article Webpage:** [mdpi.com/2076-3417/16/24/12209](https://www.mdpi.com/2076-3417/16/24/12209) | **Full-Text PDF:** [Download PDF](https://www.mdpi.com/2076-3417/16/24/12209/pdf)

**Institutions:**  
- Department of Computer Engineering, NLPLAB, Galatasaray University, Istanbul, Turkey  
- Institut Fresnel, Aix-Marseille University, CNRS, Centrale Marseille, Marseille, France  

**Authors:** Bahadır Akın Akgül, Abdulkadir Hazar Ünal, Ismail Burak Parlak\*, Mouloud Adel, and Salah Bourennane

---

> ### Important Notice on Proprietary Imagery & Data Availability
> The original **Google Street View (GSV)** panoramic imagery analyzed in this study is proprietary and **is not included or redistributed in this public repository**. Its acquisition, use, and redistribution are governed strictly by [Google’s applicable Terms of Service](https://www.google.com/intl/en_ALL/help/terms_maps/).  
>
> Accordingly, this repository provides **only shareable research materials**, including:
> - **Derived dataset metadata** and city-, street-corridor-, class-, and object-scale-level statistical summaries;
> - **Dataset split information** (`13,690`-record train/validation/test split manifest and multi-partition protocols);
> - **Source corridor references** (sampled metropolitan corridors, filename prefixes, reference coordinates, and acquisition specifications);
> - **Class schemas, YOLO/DeepLabV3 configuration templates, and representative derived integer segmentation masks** (`0..3` class indices containing zero proprietary RGB imagery).
>
> Public access to this repository does **not** imply ownership of, or authorization to redistribute, the original Street View imagery. Companion training, evaluation, city-wise benchmarking, and Grad-CAM interpretability scripts are available at [megatony/road-scene-segmentation](https://github.com/megatony/road-scene-segmentation).

---

## 1. Overview

**GSU-Urban3D-Perception** is a multi-city benchmark framework curated to evaluate cross-city object detection, dense semantic segmentation, data augmentation sensitivity, and explainable spatial attention in **$360^\circ$ equirectangular urban street-view panoramas**.

Unlike conventional narrow-field-of-view perspective benchmarks, omnidirectional equirectangular panoramas ($8192 \times 4096$ original 2:1 aspect ratio) provide complete $360^\circ$ horizontal environmental coverage while introducing severe latitude-dependent geometric distortions, dense traffic occlusions, and extreme scale variations (where **77.52%** of annotated traffic participants fall into the small-object regime).

The benchmark spans **four geographically and architecturally distinct European/Eurasian cities**—**Istanbul**, **Paris**, **Marseille**, and **Munich**—and supports joint evaluation across two complementary perception tasks:
1. **Object Detection (`3` foreground classes):** `pedestrian`, `road`, and `vehicle` — benchmarked across **YOLOv8**, **YOLOv10**, and **YOLOv26** (Ultralytics framework).
2. **Semantic Segmentation (`4` pixel-level classes):** `background` (`0`), `pedestrian` (`1`), `road` (`2`), and `vehicle` (`3`) — benchmarked across **DeepLabV3** with **ResNet-50** and **ResNet-101** backbones, accompanied by quantitative **Grad-CAM** spatial interpretability descriptors and **5,000-replicate image-level bootstrap** uncertainty analyses.

---

## 2. Geographic Coverage & Sampled Urban Corridors

Panoramas were systematically sampled across **15 urban corridors and districts** spanning four metropolitan environments chosen to capture wide variations in street canyon geometry, road width, building morphology, pedestrian density, and on-street parking patterns:

- **Istanbul, Turkey (`9` corridors/districts):** Bağdat Avenue (`bagdat-1`), Dolmabahçe (`dolmabahce`), Taksim (`taksim`), Barbaros Boulevard (`barbaros`), Çırağan Avenue (`ciragan`), Levent (`levent`), Ortaköy / Muallim Naci Corridor (`muallimnaci`), Katar Avenue (`katar`), and Libadiye Avenue (`libadiye`) — spanning dense Bosphorus commercial corridors, historic waterfront boulevards, and multi-lane arterial roads.
- **Paris, France (`1` corridor zone):** Avenue des Champs-Élysées and surrounding central corridors (`paris-champs`) — regularized Haussmannian street canyons with wide carriageways, structured/curbside parking, and intensive pedestrian activity.
- **Marseille, France (`2` central sectors):** Compact Mediterranean downtown street networks (`marsilya`, `marsilya2`) — narrower urban road sections, mixed traffic, active pedestrian movement, and dense on-street parking.
- **Munich, Germany (`3` corridors):** Einsteinstraße (`munih-einstein`), Leopoldstraße (`munih-leopold`), and Isar riverfront urban approaches (`munih-isar`) — broad European arterial boulevards integrating dedicated cycling, tramway, pedestrian, and vehicular flows.

Incomplete panoramic renderings, severe stitching/compression artifacts, and unsuitable viewpoints were manually excluded during curation. Full corridor metadata and reference coordinates are provided in [`metadata/corridor_source_references.csv`](metadata/corridor_source_references.csv).

---

## 3. Dataset Statistics

### 3.1. Curated Baseline Dataset (`8,932` Panoramas, `149,752` Annotations)

The manually curated baseline dataset comprises **8,932 equirectangular panoramas** ($8192 \times 4096$ original resolution) and **149,752 bounding-box / instance annotations**:

| City | Country | Sampled Corridors | Baseline Panoramas | Share (%) |
| :--- | :--- | :---: | ---: | ---: |
| **Istanbul** | Turkey | 9 | 2,715 | 30.40% |
| **Marseille** | France | 2 | 2,776 | 31.08% |
| **Munich** | Germany | 3 | 2,657 | 29.75% |
| **Paris** | France | 1 | 784 | 8.78% |
| **Total** | **4 Cities** | **15** | **8,932** | **100.00%** |

#### Class and Object-Scale Breakdown (Baseline `8,932` Panoramas)

| Category | Small | Medium | Large | Total Annotations | Class Share (%) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **`vehicle`** | 75,068 | 18,135 | 4,607 | **97,810** | 65.31% |
| **`pedestrian`** | 40,938 | 1,501 | 16 | **42,455** | 28.35% |
| **`road`** | 76 | 165 | 9,246 | **9,487** | 6.34% |
| **Total** | **116,082** *(77.52%)* | **19,801** *(13.22%)* | **13,869** *(9.26%)* | **149,752** | **100.00%** |

*(Machine-readable table: [`metadata/baseline_dataset_summary.csv`](metadata/baseline_dataset_summary.csv))*

---

### 3.2. Post-Augmentation Dataset (`13,690` Images, `262,099` Annotations)

Following the instance-enhancement / augmentation expansion stage, the dataset comprises **13,690 images** and **262,099 annotations** (`168,115` vehicles, `80,051` pedestrians, and `13,933` road regions):

| City | Images | Image Share (%) | `vehicle` | `pedestrian` | `road` | Total Annotations | Avg. Annotations / Image |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Istanbul** | 5,883 | 42.97% | 67,253 | 38,167 | 5,846 | **111,266** | 18.91 |
| **Marseille** | 3,757 | 27.44% | 59,178 | 21,414 | 3,668 | **84,260** | 22.43 |
| **Munich** | 3,117 | 22.77% | 29,020 | 9,674 | 3,431 | **42,125** | 13.51 |
| **Paris** | 933 | 6.82% | 12,664 | 10,796 | 988 | **24,448** | 26.20 |
| **Total** | **13,690** | **100.00%** | **168,115** | **80,051** | **13,933** | **262,099** | **19.15** |

#### Reference Partition (`70:30` / `70:15:15` Train–Validation–Test)

| Subset | Images | `vehicle` | `pedestrian` | `road` | Total Annotations |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **`train`** | 9,548 | 116,958 | 54,883 | 9,754 | **181,595** |
| **`valid`** | 2,064 | 25,672 | 12,877 | 2,055 | **40,604** |
| **`test`** | 2,078 | 25,485 | 12,291 | 2,124 | **39,900** |
| **Total** | **13,690** | **168,115** | **80,051** | **13,933** | **262,099** |

*(Per-city × split breakdown: [`metadata/split_breakdown.csv`](metadata/split_breakdown.csv); full 13,690-record image-level split manifest: [`metadata/dataset_splits_manifest.csv`](metadata/dataset_splits_manifest.csv))*

---

### 3.3. Street- and Corridor-Level Distribution

| City | Corridor Prefix | Sampled Corridor / District | Images | `vehicle` | `pedestrian` | `road` | Total Annotations |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| **Istanbul** | `katar` | Katar Avenue (Sarıyer / Maslak) | 2,291 | 18,340 | 7,081 | 2,347 | 27,768 |
| **Istanbul** | `muallimnaci` | Muallim Naci Avenue / Ortaköy | 1,497 | 22,200 | 14,199 | 1,524 | 37,923 |
| **Istanbul** | `libadiye` | Libadiye Avenue (Üsküdar) | 814 | 10,409 | 2,871 | 730 | 14,010 |
| **Istanbul** | `levent` | Levent CBD Corridor | 529 | 6,360 | 2,272 | 490 | 9,122 |
| **Istanbul** | `bagdat-1` | Bağdat Avenue (Kadıköy) | 341 | 6,380 | 7,293 | 338 | 14,011 |
| **Istanbul** | `ciragan` | Çırağan Avenue (Beşiktaş–Ortaköy) | 259 | 2,855 | 4,268 | 259 | 7,382 |
| **Istanbul** | `barbaros` | Barbaros Boulevard (Beşiktaş) | 69 | 535 | 106 | 66 | 707 |
| **Istanbul** | `dolmabahce` | Dolmabahçe Avenue (Beşiktaş) | 60 | 93 | 56 | 68 | 217 |
| **Istanbul** | `taksim` | Taksim Central Approaches | 23 | 81 | 21 | 24 | 126 |
| **Marseille** | `marsilya` | Marseille City Centre (Primary) | 2,619 | 41,934 | 18,380 | 2,534 | 62,848 |
| **Marseille** | `marsilya2` | Marseille City Centre (Secondary) | 1,138 | 17,244 | 3,034 | 1,134 | 21,412 |
| **Munich** | `munih-einstein` | Einsteinstraße | 1,980 | 14,419 | 2,793 | 2,262 | 19,474 |
| **Munich** | `munih-leopold` | Leopoldstraße | 1,029 | 13,181 | 6,495 | 1,050 | 20,726 |
| **Munich** | `munih-isar` | Isar Riverfront Approaches | 108 | 1,420 | 386 | 119 | 1,925 |
| **Paris** | `paris-champs` | Avenue des Champs-Élysées | 933 | 12,664 | 10,796 | 988 | 24,448 |
| **Total** | **`all`** | **All 15 Sampled Urban Corridors** | **13,690** | **168,115** | **80,051** | **13,933** | **262,099** |

*(Machine-readable tables: [`metadata/street_corridor_breakdown.csv`](metadata/street_corridor_breakdown.csv) and [`metadata/citywise_annotation_distribution.xlsx`](metadata/citywise_annotation_distribution.xlsx))*

---

## 4. Annotation Protocol & Experimental Configurations

### Class Definitions & Labeling Rules
- **`vehicle`:** Combines cars, buses, trucks, and active/moving bicycles and scooters into a unified traffic-vehicle category. Cars, buses, and trucks are annotated whether moving or parked; unoccupied rental bicycles/scooters parked in designated racks and non-traffic construction machinery are excluded.
- **`pedestrian`:** Visually identifiable walking, standing, or sitting individuals, including partially occluded pedestrians when identity is unambiguous.
- **`road`:** Visible drivable roadway surface (represented by approximate enclosing bounding boxes for object detection and dense pixel boundaries for semantic segmentation).
- **Dense Semantic Mask Generation:** Pixel-level masks (`0: background`, `1: pedestrian`, `2: road`, `3: vehicle`) were generated via a box-prompted **Segment Anything Model (SAM)** workflow using manually curated bounding boxes as prompts, followed by manual boundary inspection and correction across two annotators.
- **Inter-Annotator Agreement:** Evaluated across a dual-annotated subset of `150` panoramas, achieving a mean bounding-box Intersection over Union (**IoU**) of **89.43%**.

### Benchmark Partitioning & Preprocessing Summary
- **Multi-City Data Partitions:** `65:35`, `70:30`, `75:25`, and `95:5` train–test configurations.
- **Cross-City Generalization (Leave-One-City-Out):** Four experiments holding out one entire city (`Istanbul`, `Paris`, `Marseille`, or `Munich`) exclusively for testing while training on the remaining three cities.
- **Model Input Conventions:**
  - *YOLO Object Detection (`YOLOv8`, `YOLOv10`, `YOLOv26`):* Aspect-ratio-preserving resize from $8192 \times 4096$ to $1024 \times 512$ centered within a $1024 \times 1024$ letterbox canvas (`256`-pixel top/bottom gray padding), without spherical reprojection.
  - *DeepLabV3 Semantic Segmentation (`ResNet-50`, `ResNet-101`):* Input resolution $1024 \times 768$ with ImageNet channel normalization and class-weighted cross-entropy loss.

---

## 5. Repository Structure

```text
GSU-Urban3D-Perception/
├── README.md                                        # Benchmark documentation & GSV data policy
├── CITATION.cff                                     # Machine-readable citation metadata (DOI: 10.3390/app162412209)
├── LICENSE                                          # CC BY-NC 4.0 license (derived materials only)
├── metadata/
│   ├── baseline_dataset_summary.csv                 # Curated 8,932-image class x object-size counts
│   ├── city_summary.csv                             # City-level baseline & post-augmentation statistics
│   ├── split_breakdown.csv                          # Per-city train / valid / test annotation counts
│   ├── street_corridor_breakdown.csv                # Per-corridor counts across all 15 street prefixes
│   ├── corridor_source_references.csv               # Corridor coordinates, morphology & GSV source specs
│   ├── dataset_splits_manifest.csv                  # Complete 13,690-record split & filename manifest
│   └── citywise_annotation_distribution.xlsx        # Multi-sheet Excel summary & integrity audit
├── configs/
│   ├── deeplab_classes.csv                          # Semantic segmentation pixel-value schema (0..3)
│   └── yolo_data_template.yaml                      # Ultralytics YOLO configuration template
└── samples/
    └── derived_masks/                               # 4 pure integer (0..3) mask samples (1 per city)
        ├── README.md
        ├── istanbul_bagdat-1-118_mask.png
        ├── marseille_marsilya-1010_mask.png
        ├── munich_munih-leopold-146_mask.png
        └── paris_paris-champs-102_mask.png
```

### Companion Codebase
Training pipelines, city-wise evaluation scripts, failure-mode visualizers, and the Grad-CAM interpretability toolkit are maintained in the companion repository:  
👉 **[https://github.com/megatony/road-scene-segmentation](https://github.com/megatony/road-scene-segmentation)**

---

## 6. Requesting Derived Annotations for Academic Research

Derived bounding-box annotations (YOLO format) and full semantic segmentation masks (8-bit PNG class indices, excluding proprietary Google Street View imagery) are available upon reasonable request strictly for **non-commercial academic research and educational purposes**.

Please contact:
- **Bahadır Akın Akgül:** `akinakgul@gmail.com`
- **Ismail Burak Parlak (Corresponding Author):** `bparlak@gsu.edu.tr`

Include your institutional affiliation and a brief description of your intended non-commercial academic use.

---

## 7. Citation

If you use the **GSU-Urban3D-Perception** metadata, split definitions, or benchmark protocols in your research, please cite our published article:

> Akgül, B.A.; Ünal, A.H.; Parlak, I.B.; Adel, M.; Bourennane, S. Cross-City Understanding of Detection and Semantic Segmentation in Equirectangular Urban Panoramas. *Appl. Sci.* **2026**, *16*, 12209. [https://doi.org/10.3390/app162412209](https://doi.org/10.3390/app162412209)

```bibtex
@article{akgul2026crosscity,
  author         = {Akg{\"u}l, Bahad{\i}r Ak{\i}n and {\"U}nal, Abdulkadir Hazar and Parlak, Ismail Burak and Adel, Mouloud and Bourennane, Salah},
  title          = {Cross-City Understanding of Detection and Semantic Segmentation in Equirectangular Urban Panoramas},
  journal        = {Applied Sciences},
  volume         = {16},
  number         = {24},
  article-number = {12209},
  year           = {2026},
  issn           = {2076-3417},
  doi            = {10.3390/app162412209},
  url            = {https://www.mdpi.com/2076-3417/16/24/12209}
}
```
