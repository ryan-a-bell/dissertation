---
title: "Phase 3: MCQ Golden Answer Variants"
---

# Phase 3: MCQ Golden Answer Variants

Creates four variants of the SysEngBench MCQ dataset by systematically shifting the correct answer to positions A, B, C, or D to control for position bias in model evaluation.

**Key output:** Four position-controlled CSV datasets (1,144 questions each)

## Pages

| Page | Type | Download | What it covers |
|------|------|----------|----------------|
| [MCQ Shift Golden Answer](3.1_MCQ_Shift_Golden.ipynb) | Notebook | <a href="3.1_MCQ_Shift_Golden/3.1_MCQ_Shift_Golden.ipynb" download>.ipynb</a> | Cyclic rotation of answer choices with verification checks |
| [Variant A](sysengbench_a.md) | Dataset | [.csv](sysengbench_a.csv) | All correct answers shifted to position A |
| [Variant B](sysengbench_b.md) | Dataset | [.csv](sysengbench_b.csv) | All correct answers shifted to position B |
| [Variant C](sysengbench_c.md) | Dataset | [.csv](sysengbench_c.csv) | All correct answers shifted to position C |
| [Variant D](sysengbench_d.md) | Dataset | [.csv](sysengbench_d.csv) | All correct answers shifted to position D |

??? note "File layout"
    ```
    phase3_variants/
    ├── 3.1_MCQ_Shift_Golden.ipynb                 # Rotation logic and verification
    ├── sysengbench_a.csv                          # Variant A: correct answer always in position A
    ├── sysengbench_b.csv                          # Variant B: correct answer always in position B
    ├── sysengbench_c.csv                          # Variant C: correct answer always in position C
    └── sysengbench_d.csv                          # Variant D: correct answer always in position D
    ```
