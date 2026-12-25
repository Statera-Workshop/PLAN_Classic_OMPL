# PLAN_Classic_OMPL

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `planning.path_motion_planning` |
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
| Data | simulated planar 6-joint arm among obstacles |
| Verdict | **pass** - success above the straight joint-space line, all plans valid |
| Metric | planning success = **1.0** (reference: chance / trivial baseline = 0.34) |
| Compute | CPU, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

OMPL (Sucan et al. 2012), official Python wheel, RRT-Connect, no path simplification; ompl ?, 100 problems, 0 plans rejected by the re-check, median planning time 0.005 s, 5.6 waypoints per plan; 3 s CPU; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/nb_plan.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/nb_plan.py --model ompl
python - <<'EOF'
import json; print(json.load(open("runs/nbp_ompl/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
