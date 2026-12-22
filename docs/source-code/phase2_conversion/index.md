---
title: "Phase 2: MCQ to OSQ Conversion"
---

# Phase 2: MCQ to OSQ Conversion

Converts Multiple-Choice Questions to Open-ended Short-answer Questions using an LLM-based two-stage pipeline (classification and conversion) with rubric generation.

**Key output:** 845 converted OSQs (73.9% conversion rate) with rubrics and grading criteria

## Pages

| Page | Type | Download | What it covers |
|------|------|----------|----------------|
| [MCQ to OSQ Conversion](2.1_Converting_MCQ_to_OSQ.ipynb) | Notebook | <a href="2.1_Converting_MCQ_to_OSQ/2.1_Converting_MCQ_to_OSQ.ipynb" download>.ipynb</a> | Classifier prompts, converter pipeline, suitability scoring, and output visualizations |
| [Conversion Artifacts](artifacts_mcq2osq/README.md) | Notes |  | Output datasets with CSV previews |
| [sysengbench_osq.csv](artifacts_mcq2osq/sysengbench_osq.md) | Dataset | [.csv](artifacts_mcq2osq/sysengbench_osq.csv) | Full output (includes unconverted rows) |
| [sysengbench_osq_filtered.csv](artifacts_mcq2osq/sysengbench_osq_filtered.md) | Dataset | [.csv](artifacts_mcq2osq/sysengbench_osq_filtered.csv) | Filtered to 845 OSQs passing confidence threshold |
| [test.csv](artifacts_mcq2osq/test.md) | Dataset | [.csv](artifacts_mcq2osq/test.csv) | Renamed copy uploaded to [HuggingFace](https://huggingface.co/datasets/rabell/SysEngBench-OSQ) |

??? note "File layout"
    ```
    phase2_conversion/
    ├── 2.1_Converting_MCQ_to_OSQ.ipynb            # Two-stage LLM pipeline (classify + convert)
    └── artifacts_mcq2osq/
        ├── sysengbench_osq.csv                    # Full conversion output (all MCQs attempted)
        ├── sysengbench_osq.jsonl                  # JSONL format of conversion output
        ├── sysengbench_osq_filtered.csv           # Filtered to 845 high-confidence OSQs
        └── test.csv                               # HuggingFace-ready copy of filtered dataset
    ```
