---
title: "Phase 4: Model Inference"
---

# Phase 4: Model Inference

Runs LLM inference on all benchmark variants using multiple execution environments (cloud GPU, DoD HPC, proprietary APIs) to generate model responses for both MCQ and OSQ formats.

**Key output:** Per-model result files with question IDs, responses, and correctness scores

## Pages

| Page | Type | Download | What it covers |
|------|------|----------|----------------|
| [Proprietary API Inference](proprietary-manual.ipynb) | Notebook | <a href="proprietary-manual/proprietary-manual.ipynb" download>.ipynb</a> | OpenRouter integration, monkey-patched lm-eval adapter, batch evaluations |
| [RunPod Automated](runpod-auto-multiple-pods-cli.ipynb) | Notebook | <a href="runpod-auto-multiple-pods-cli/runpod-auto-multiple-pods-cli.ipynb" download>.ipynb</a> | Parallel pod orchestration, status tracking, automated result collection |
| [RunPod Manual (VM)](runpod-manual-on-vm.ipynb) | Notebook | <a href="runpod-manual-on-vm/runpod-manual-on-vm.ipynb" download>.ipynb</a> | Step-by-step pod setup, Ollama installation, model pulling, lm-eval execution |
| [RunPod Remote Control](runpod-manual-remote-control.ipynb) | Notebook | <a href="runpod-manual-remote-control/runpod-manual-remote-control.ipynb" download>.ipynb</a> | Programmatic pod creation, SSH provisioning, SCP result retrieval |

??? note "File layout"
    ```
    phase4_inference/
    ├── proprietary-manual.ipynb                   # Inference via OpenRouter / proprietary APIs
    ├── runpod-auto-multiple-pods-cli.ipynb        # Automated multi-pod GPU inference
    ├── runpod-manual-on-vm.ipynb                  # Manual single-VM setup and execution
    ├── runpod-manual-remote-control.ipynb         # Remote pod lifecycle management via SDK
    ├── sysengbench.yaml                           # lm-eval task config (original positions)
    ├── sysengbench-a.yaml                         # lm-eval task config (variant A)
    ├── sysengbench-b.yaml                         # lm-eval task config (variant B)
    ├── sysengbench-c.yaml                         # lm-eval task config (variant C)
    ├── sysengbench-d.yaml                         # lm-eval task config (variant D)
    ├── sysengbench-osq.yaml                       # lm-eval task config (open-ended questions)
    └── output/                                    # Inference results (19 models x 6 variants)
        ├── sysengbench/                            #   Original MCQ position
        ├── sysengbench-a/                          #   Variant A results
        ├── sysengbench-b/                          #   Variant B results
        ├── sysengbench-c/                          #   Variant C results
        ├── sysengbench-d/                          #   Variant D results
        └── sysengbench-osq/                        #   Open-ended question results
    ```
