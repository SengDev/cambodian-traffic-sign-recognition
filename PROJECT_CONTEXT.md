# Cambodian traffic sign detection and recognition — project context
**Handover snapshot:** 2026-12-19 (Asia/Phnom_Penh). All training results are preliminary validation results unless explicitly stated. Evidence tags: **Verified** = read from an available original artifact or computed from its rows; **Reported** = documented in earlier reports/conversation, not independently re-run; **Hypothesis** = plausible explanation; **Recommendation** = proposed, not executed; **Unknown** = missing evidence. See [ARTIFACT_REGISTRY.md](ARTIFACT_REGISTRY.md) for provenance and hashes.

## 1. Research goal and boundaries
- Master's thesis in computer science / AI-data science. Working subject: Cambodian traffic sign detection and recognition, focusing on 25 frequently encountered urban traffic-sign classes selected from an original 42-class dataset. Do not conflate this with the user's earlier GTSRB (German signs) classification project or parking detection research.
- End-to-end goal: a lightweight application that takes a real-world camera image, localizes individual signs, classifies each into one of the selected IDs, and retrieves the name, meaning and associated Cambodian traffic-rule information from a reference database. The detector is YOLOv8 object detection, not image-only classification. The application is an educational/assistive tool, not a certified driving safety system; an unknown/out-of-scope sign must not be presented as a confident valid rule.
- Lecturer questions: (1) Which signs do road users commonly face problems with? Scope is the 25 urban-relevant signs, **not measured prevalence or evidence that those 25 are most misunderstood**. (2) Why do users have problems? Potentially similar visual patterns (NoParking/NoStopping; turn restrictions), unfamiliarity or forgetting signs not seen recently, small/distant signs, blur, obstruction, light or viewing angle. These are motivations and hypotheses; no user-recognition survey or causal study supplied. (3) Why choose YOLOv8n? Compact single detector performing localization and recognition; E02 showed improved recall and small-object performance relative to E01 and was much lighter than E03. E03 had higher original mAP, so selection is a tradeoff. (4) What does each class's dataset imagery look like? Preserve class-level sample crops/galleries and quantitative image/box sizes, see DATASET_REPORT. Additional lecturer request: appropriate physical capture distance. Only image-plane size evidence exists; field calibration still required.
- Original source URL supplied by user: https://www.kaggle.com/datasets/chrensophearith/cambodia-traffic-sign-dataset-raw . Historical preparation report describes a YOLO-labelled derivative as “Cambodia Traffic Sign Detection and Classification” / Dataset 2; do not claim these titles/archives are demonstrably identical without matching provenance. Original folder inventory and classes_map establish the 42 named classes.
- Literature search was deferred by user. Dataset license and exact historical per-image removals were deliberately omitted from lecturer reports **for now**, not verified or permanently waived. Before distributing data/model or publishing, verify rights/provenance. No fabricated citations, legal sign meanings or license. Rule database sources, Khmer/English language choices, app architecture and UI are not finalized.
- E01–E03 trained on V2.1 FINAL; E04 trained on V2.2 FINAL. Current status: Stage 4A complete, Stage 4B visual review in progress (user asked how to interpret magenta). No Stage 4B completed export supplied as of snapshot. E04 is current leading lightweight candidate; preserve E02 as baseline and E03 as higher-capacity reference. E05 is not yet run. Test inference remains reserved.

## 2. Working environments and preferences
- Local machine: MacBook Pro M2 Pro (ARM64), Python 3.11.9, Jupyter, MPS when available. Use local inference/audits/review to minimize Google Colab cost. Training notebooks for E04 and future GPU experiments should target Google Colab only unless user requests otherwise.
- Colab: Google Drive mounted at /content/drive; original E02 and E04 matched Ultralytics 8.4.227, torch 2.14.1+cu130, NVIDIA L4. Pin versions; Stage 4A local required 8.4.227 (initial environment had 8.4.230; see METHODOLOGY). Do not infer mobile latency from Colab speed.
- User prefers concrete file paths, steps to run notebook, output to upload, automated local review instead of editing CSV/image opening manually. Preserve original files; avoid wasting compute. Explain decisions plainly before proposing paid training.
- Reports split into detailed technical record and concise lecturer summary, not final thesis. Final reported revisions: `Cambodia_Traffic_Sign_V2_1_Preliminary_Training_Report_Rev3.docx` and `Cambodia_Traffic_Sign_V2_1_E02_Preliminary_Summary_Rev2.docx`. Summary only E02, approximately 8–10 pages, no appendices, clearly preliminary; detail report covers E01–E03 with appendices. Both predate E04; update/add interim progress record rather than quietly rewriting earlier results. The user's meeting email referred to README.md for the four questions; actual README filename/content not available in current evidence.
- Keep exact dataset version names, class capitalization/order, checkpoint identity, source filenames, protocols, and result tables. Clearly distinguish hypothesis from verified observation.

## 3. Documentation map
| File | Purpose |
| --- | --- |
| PROJECT_STATUS.md | Chronological milestones, current Stage 4B, next actions and gaps |
| DATASET_REPORT.md | Original taxonomy, remapping, V1–V2.2 construction and audit evidence |
| EXPERIMENT_LOG.md | E01–E05 status, exact metrics/settings, per-class comparisons, model lineage |
| DECISION_LOG.md | Research decisions, rejected alternatives and rationale |
| ERROR_ANALYSIS.md | V2.1 diagnostics, annotation audit, E02/E04 Stage 4A/4B detailed analyses |
| METHODOLOGY.md | Reproducibility, paths, step-by-step pipeline, metric semantics and evaluation controls |
| ARTIFACT_REGISTRY.md | File inventory, checksums, source IDs, archive members, gaps |
| AGENTS.md | Repository and AI-assistant workflow guardrails |

## 4. Proposed repository organization (not created)
```text
repo/
  AGENTS.md
  PROJECT_CONTEXT.md
  PROJECT_STATUS.md
  DATASET_REPORT.md
  EXPERIMENT_LOG.md
  DECISION_LOG.md
  ERROR_ANALYSIS.md
  METHODOLOGY.md
  ARTIFACT_REGISTRY.md
  notebooks/          # versioned exact notebooks
  scripts/            # versions of generators/review tools
  configs/            # copied YAML, parameter manifests
  evidence/           # lightweight CSV/JSON audits, metrics, figures when permitted
  reports/            # preliminary and later thesis reports
  data/               # ignored, immutable archives external to Git
  weights/            # ignored, checkpoints external to Git
```
The user requested a documentation ZIP, not creation of a ChatGPT Project/Git repo or transferring raw data/weights. Put these nine files at the repo root, copy notebooks/scripts and small evidence as appropriate, link large data/checkpoints by hash and Drive path in registry. Attach the same Markdown to the ChatGPT Project or use a connected repo; access must be explicitly configured by user. Future agents should read AGENTS and status first.
