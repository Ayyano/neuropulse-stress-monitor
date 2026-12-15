# NeuroPulse — Leakage-Aware Agentic Stress Monitoring

[![Live App](https://img.shields.io/badge/Live%20App-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://neuropulse-stress-monitorg.streamlit.app)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Base Paper DOI](https://img.shields.io/badge/Base%20Paper-DOI%2010.1007%2Fs44196--026--01215--0-blue)](https://doi.org/10.1007/s44196-026-01215-0)
[![Evaluation](https://img.shields.io/badge/Evaluation-Leakage--Free%20Held--Out%20Participants-213B30)](docs/RESULTS.md)

**Muhammad Ayan Ali & Umar Nasir** · Supervisor: **Prof. Didar Hussain**

**A reproducible reproduction, critical evaluation, and advancement of an agentic AI stress-monitoring system — with participant-level leakage measured, not hidden.**

NeuroPulse builds on Iqbal, Curry & Ullah (2026), *Agentic AI System for Stress
Monitoring: A Multi-agent Healthcare Crew* ([DOI: 10.1007/s44196-026-01215-0](https://doi.org/10.1007/s44196-026-01215-0)),
which pairs a **Model Agent** with a **Clinical Summary Agent** over heart-rate
(HR) and respiratory-rate (RR) signals from the public
[Stress-Predict dataset](https://github.com/italha-d/Stress-Predict-Dataset).

This repository asks the question most stress-detection projects skip:
**how much of the reported performance survives when the test participants
have never been seen during training?**

![Leakage-free results overview](assets/results-overview.svg)

## Headline findings (all computed, none hand-typed)

Three evaluation regimes are reported separately and must never be mixed:

| Regime | System | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---:|---:|---:|---:|---:|
| Leakage-free, held-out participants (70/30) | Base paper Random Forest | 57.56% | 0.357 | 0.334 | 0.345 | 0.518 |
| Leakage-free, held-out participants (70/30) | Proposed Soft Voting (RF + tuned XGBoost) | 60.69% | 0.367 | 0.243 | 0.292 | 0.527 |
| **Leakage-free, held-out participants (70/30)** | **NeuroPulse Advance System** | **64.17%** | **0.463** | **0.441** | **0.452** | **0.631** |
| Paper-style random split (seen participants) | Proposed Soft Voting | 74.20% | 0.695 | 0.376 | 0.488 | 0.773 |
| Personalised within-participant (mean) | Random Forest / ExtraTrees | 92.10% / 92.19% | — | — | 0.877 / 0.878 | 0.970 |

> **Honest reading:** the Advance System beats the base-paper Random Forest on
> *every* leakage-free metric, yet its accuracy (64.17%) remains below the
> 66.55% majority-class baseline — which detects no stress at all (F1 = 0).
> That is precisely why this project reports F1 and ROC-AUC next to accuracy.
> Full tables: [`docs/RESULTS.md`](docs/RESULTS.md) ·
> raw values: [`results/all_experiment_results.csv`](results/all_experiment_results.csv)

## Contributions

1. **Leakage audit of the base system** — the same pipeline evaluated
   paper-style (random split) and leakage-free (held-out participants),
   quantifying roughly **+16 accuracy points of participant-leakage inflation**
   for the base Random Forest.
2. **Proposed model upgrade** — AdaBoost replaced with hyperparameter-tuned
   **XGBoost**, Random Forest retained, combined by **Soft Voting**, keeping the
   original two-agent architecture unchanged.
3. **Advance System** — multimodal HR/RR/**EDA/TEMP** signals, **personalised
   baseline-delta features** (each participant's first 300 s as their own
   reference), **causal 60 s smoothing**, and a decision threshold selected
   out-of-fold on *training participants only* — never on the test set.
4. **End-to-end agentic application** — Dash dashboard, dynamic 3-section
   threshold, Mistral-via-Ollama Clinical Summary Agent with a clearly labelled
   non-LLM fallback, and ReportLab clinical PDF reports.
5. **Reproducibility package** — one-command experiment script, free-Colab
   notebooks, saved result CSVs, ablation study, and generated research reports.

## Architecture

```mermaid
flowchart LR
    A[Wearable signals<br/>HR · RR · EDA · TEMP] --> B[Model Agent<br/>preprocessing · classification<br/>dynamic threshold]
    B -->|stress above personalised threshold| C[Clinical Summary Agent<br/>Mistral via local Ollama<br/>labelled template fallback]
    C --> D[Structured clinical report<br/>ReportLab PDF]
    B --> E[Dash dashboard<br/>upload · train/test · manual report]
```

Only two agents are used, exactly as in the base paper. EDA/TEMP signals,
personalised deltas, smoothing, and the training-selected threshold belong
**only** to the Advance System and are never retrofitted into the base or
proposed systems, so every comparison stays fair.

## Live application

**Live app:** [https://neuropulse-stress-monitorg.streamlit.app](https://neuropulse-stress-monitorg.streamlit.app)

A Streamlit deployment of the proposed two-agent system lives at
[`app.py`](app.py) (deploy guide:
[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)). The Dash application in `app/`
preserves the base paper's original stack.

## Quick start

### Option 1 — Google Colab (free tier, recommended)

Upload [`experiments/notebooks/NeuroPulse_Complete_Advance_System.ipynb`](experiments/notebooks/NeuroPulse_Complete_Advance_System.ipynb)
via **File → Upload notebook**, then **Runtime → Run all**. It downloads the
dataset itself and runs, in order: setup → base paper (normal) → base with
leakage → base leakage-free → proposed with leakage → proposed leakage-free →
Advance System → comparison-table PDF → detailed research-report PDF.

### Option 2 — Local experiment script

```bash
pip install -r experiments/requirements.txt
python experiments/neuropulse_complete_advance_system.py
```

Outputs (CSVs, figures, both PDFs) appear in `neuropulse_outputs/`.

### Option 3 — Interactive Dash application

```bash
pip install -r app/requirements.txt
# place the Stress-Predict CSV as described in data/README.md
cd app && python app.py   # http://127.0.0.1:8050
```

Optional: run [Ollama](https://ollama.com) with the `mistral` model locally for
LLM-generated clinical summaries. Without it, the app uses a structured
template that is explicitly labelled **NOT LLM-generated**.

## Repository structure

```text
├── app/                 Dash application: Model Agent + Clinical Summary Agent
├── experiments/         Complete experiment script + Colab notebooks
├── results/             Computed result tables (CSV/JSON) — the evidence
├── reports/             Generated comparison + detailed research PDFs
├── docs/                Methodology, results, reproducibility, ethics
├── data/                Dataset provenance and download instructions
└── assets/              Result figures
```

## Documentation

- [Methodology](docs/METHODOLOGY.md) — systems, signals, splits, leakage design
- [Results](docs/RESULTS.md) — every table, ablation, and what may be claimed
- [Reproducibility](docs/REPRODUCIBILITY.md) — environments, seeds, runtimes
- [Ethics & limitations](docs/ETHICS_AND_LIMITATIONS.md) — scope and honest limits

## Dataset & base paper

- **Base paper:** Iqbal, T., Curry, E. & Ullah, I. (2026). Agentic AI System for
  Stress Monitoring: A Multi-agent Healthcare Crew. *International Journal of
  Computational Intelligence Systems*, 19:95.
  https://doi.org/10.1007/s44196-026-01215-0
- **Dataset:** Stress-Predict — https://github.com/italha-d/Stress-Predict-Dataset
  (Iqbal et al., 2022, *Sensors* 22, 8135. DOI: 10.3390/s22218135).
  The dataset is **not redistributed** here; see [`data/README.md`](data/README.md).

The base paper reports 97% Random Forest accuracy without documenting its
split. Under every documented split reproduced here, that figure was not
reached; training accuracy (≈99.99%) matches the paper's reported 99%. This
repository therefore compares systems under identical, documented protocols
instead of chasing an undocumented headline.

## Disclaimer

Research and monitoring prototype only — **not a medical diagnosis tool**.
Stress predictions from wearable signals are probabilistic and must not replace
clinical judgement.

## Citation

If you use this work, please cite the base paper and dataset above, and this
repository via [`CITATION.cff`](CITATION.cff).

## License

Code is released under the [MIT License](LICENSE). The Stress-Predict dataset
remains under its own license and terms.
