---
title: "Phase 6: Analysis"
---

# Phase 6: Results Processing and Analysis

Aggregates results from all previous phases and performs comprehensive statistical analysis including position bias detection, MCQ and OSQ analyses, and cross-modality comparison.

**Key output:** Statistical test results, publication-ready figures, and LaTeX tables

## Pages

| Page | Type | Download | What it covers |
|------|------|----------|----------------|
| [Main Analysis](analysis-v2.ipynb) | Notebook | <a href="analysis-v2/analysis-v2.ipynb" download>.ipynb</a> | Position bias (chi-square, Friedman), inter-judge agreement, MCQ vs OSQ comparison, token analysis, INCOSE category heatmaps |
| [Question Difficulty Analysis](question-difficulty-analysis.ipynb) | Notebook | <a href="question-difficulty-analysis/question-difficulty-analysis.ipynb" download>.ipynb</a> | Per-question failure rates, wrong-answer consensus, item discrimination, category concentration |
| [Result Parsers](parsers.py) | Script | <a href="parsers/parsers.py" download>.py</a> | Functions to parse Phase 4 MCQ inference and Phase 5 judge outputs into DataFrames |
| [Region Scatter Generator](gen_region_scatter.py) | Script | <a href="gen_region_scatter/gen_region_scatter.py" download>.py</a> | MCQ vs OSQ scatter plots by INCOSE category |
| [Category Analysis](run_category_analysis.py) | Script | <a href="run_category_analysis/run_category_analysis.py" download>.py</a> | INCOSE category-level statistical analysis |
| [Consolidated Bias Table](gen_consolidated_bias_table.py) | Script | <a href="gen_consolidated_bias_table/gen_consolidated_bias_table.py" download>.py</a> | Merged chi-square and Friedman results |
| [Objective 7 Artifacts](gen_obj7_artifacts.py) | Script | <a href="gen_obj7_artifacts/gen_obj7_artifacts.py" download>.py</a> | Research artifacts for Objective 7 |
| [Anomalies](anomalies/README.md) | Notes |  | Documented data issues (Claude Sonnet 4.5 missing scores) |

??? note "File layout"
    ```
    phase6_analysis/
    ├── analysis-v2.ipynb                          # Main analysis notebook (6 sections)
    ├── question-difficulty-analysis.ipynb         # Item difficulty and discrimination analysis
    ├── parsers.py                                 # MCQ/OSQ result parsers for Phase 4 & 5 outputs
    ├── gen_region_scatter.py                      # Region scatter plot generator
    ├── run_category_analysis.py                   # INCOSE category-level analysis
    ├── gen_consolidated_bias_table.py             # Consolidated position bias table generator
    ├── gen_obj7_artifacts.py                      # Objective 7 research artifact generator
    ├── insert_consolidated_bias_cell.py           # Utility: insert bias cells into notebooks
    ├── insert_obj7_cells.py                       # Utility: insert Obj7 cells into notebooks
    ├── insert_region_scatter_cell.py              # Utility: insert scatter cells into notebooks
    ├── anomalies/                                 # Documented data anomalies
    │   └── claude-gpt-oss-grading.jsonl           #   Claude Sonnet 4.5 scoring anomalies
    └── output_v3/                                 # Publication-ready outputs
        ├── fig_*.png                               #   Analysis figures (20 figures)
        └── table_*.csv                             #   Statistical result tables (16 tables)
    ```
