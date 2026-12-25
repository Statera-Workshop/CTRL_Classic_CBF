# CTRL_Classic_CBF

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `monitoring.hazard_assessment` |
| Learning paradigm (method) | non_learning |
| Role | non-learning baseline (counted apart from the models, decision 41) |
| weights_origin | not_applicable (non-learning) |
| evidence_level | not_applicable |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | non-learning algorithm |
| Data | simulated double integrator among disc obstacles |
| Verdict | **pass** - above the unfiltered controller |
| Metric | collision-free rate = **1.0** (reference: chance / trivial baseline = 0.335) |
| Compute | CPU, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

Control barrier function filter (Ames et al. 2017; exponential CBF of relative degree 2, Nguyen & Sreenath 2016): closest acceleration to the PD command under one linear constraint per obstacle, 2D QP solved exactly by enumerating active sets; 200 scenes, goal reached 1.00 with the filter and 1.00 without it (counting runs with collisions), smallest clearance 0.020 m, filter active 0.28 of the time, 0 infeasible steps; 3 s CPU; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/nb_ctrl.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/nb_ctrl.py --model cbf
python - <<'EOF'
import json; print(json.load(open("runs/nbc_cbf/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
