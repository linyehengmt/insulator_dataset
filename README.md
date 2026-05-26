# Insulator Defect Detection Dataset (IDDD)

A benchmark dataset for insulator defect detection in complex transmission line inspection scenarios. This dataset is part of the master's thesis *"Research on Defect Detection Methods for Transmission Line Insulators in Complex Backgrounds"*.

## Overview

This dataset contains **2,000** aerial images of transmission line insulators captured by UAVs (Unmanned Aerial Vehicles), annotated with **3 categories**. It covers real-world inspection challenges including complex backgrounds (tower structures, vegetation), adverse weather (rain, snow, motion blur), and lighting variations (reflection, shadow).

| Item | Value |
|------|-------|
| Total Images | 2,000 |
| Annotation Format | COCO (JSON) |
| Image Source | CPLID (1,600) + Web & On-site Photography (400) |
| Data Augmentation | Motion blur, Rain, Snow (via Imgaug) |
| Train / Val / Test | 1,400 / 400 / 200 (7:2:1) |
| Input Resolution | 640×640 |

## Dataset Structure

```
dataset/
├── images/
│   ├── train/          # 1,400 training images
│   ├── val/            #   400 validation images
│   └── test/           #   200 test images
├── annotations/
│   ├── train.json      # COCO-format training annotations
│   ├── val.json        # COCO-format validation annotations
│   └── test.json       # COCO-format test annotations
└── LICENSE
```

## Categories & Instances

| Category | Class Name | Instances | Description |
|----------|-----------|-----------|-------------|
| 0 | Intact (绝缘子本体) | 2,299 | Normal insulator strings without visible defects |
| 1 | Damage (破损) | 1,186 | Broken or cracked porcelain sheds, edge chipping |
| 2 | Flashover (闪络) | 3,236 | Burn marks, carbonization traces, arc erosion on insulator surfaces |

## Complex Background Scenarios

The dataset covers 3 categories of challenging real-world inspection conditions:

1. **Artificial Structures & Vegetation Interference** — Tower steel frames overlapping with insulators, tree branches partially occluding the target, repetitive shed textures mimicking defect patterns
2. **Light Reflection & Cast Shadows** — Sun glare on porcelain surfaces creating highlight artifacts, tower shadows causing pseudo-defect features
3. **Natural Weather Degradation** — Rain, snow, and UAV motion blur degrading image quality and fine defect details

## Key Features

- **Real inspection scenarios**: Images sourced from actual power line patrols across multiple regions, UAV models, and lighting conditions
- **Complex backgrounds**: Tower structures, vegetation, reflective surfaces, and weather degradation are intentionally retained
- **Small target defects**: Flashover marks and minor damages occupy only a small fraction of the image area
- **Data augmentation**: Motion blur, rain, and snow conditions simulated via Imgaug to improve model robustness




## Quick Start

```python
import json
import cv2

# Load annotations
with open('annotations/train.json', 'r') as f:
    ann = json.load(f)

# Category mapping
# 0: intact (绝缘子本体)
# 1: damage (破损)
# 2: flashover (闪络)
categories = {c['id']: c['name'] for c in ann['categories']}
print(categories)
```

### YOLO Training Example

```bash
yolo detect train \
  data=insulator.yaml \
  model=yolo11n.pt \
  epochs=200 \
  imgsz=640 \
  batch=16
```

## Citation

If you use this dataset in your research, please cite:

```bibtex
@mastersthesis{lin2026insulator,
  title   = {Research on Defect Detection Methods for Transmission Line 
             Insulators in Complex Backgrounds},
  author  = {Lin Yeheng},
  school  = {Guangdong University of Technology},
  year    = {2026},
}
```

## Download

The dataset is available at: [Aliyun Drive](https://www.alipan.com/t/rQWH9o0gPBb7jVXcBGe0)

If you cannot access the link, please contact me by email: 1452930516@qq.com.

## License

This dataset is released under the [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) license for non-commercial research purposes.

## Contact

- **Author**: Lin Yeheng 
- **GitHub Issues**: [Open an issue](https://github.com/linyehengmt/insulator_dataset/issues)

## Acknowledgments

- Part of the images are sourced from [CPLID](https://github.com/...). 
- Data augmentation is powered by [Imgaug](https://github.com/aleju/imgaug).
