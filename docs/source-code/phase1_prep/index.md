---
title: "Phase 1: Benchmark Preparation"
---

# Phase 1: Benchmark Preparation

Downloads the SysEngBench dataset from HuggingFace, performs initial data exploration, and generates statistical analysis and visualizations of the benchmark composition.

**Key output:** 1,144 MCQs in CSV format with INCOSE category distribution analysis

## Pages

| Page | Type | Download | What it covers |
|------|------|----------|----------------|
| [Benchmark Download and Analysis](1.1_benchmark_download_and_analysis.ipynb) | Notebook | <a href="1.1_benchmark_download_and_analysis/1.1_benchmark_download_and_analysis.ipynb" download>.ipynb</a> | Downloads dataset from HuggingFace, generates category distribution visualizations |
| [SysEngBench Dataset Preview](sysengbench.md) | Dataset | [.csv](sysengbench.csv) | Interactive table preview of all 1,144 MCQs with INCOSE categories |

??? note "File layout"
    ```
    phase1_prep/
    ├── 1.1_benchmark_download_and_analysis.ipynb  # Download, explore, and visualize SysEngBench
    ├── sysengbench.csv                            # Primary benchmark dataset (1,144 MCQs)
    └── sysengbench.yaml                           # lm-evaluation-harness task configuration
    ```
