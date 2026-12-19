# Project status
**Handover snapshot:** 2026-12-19 (Asia/Phnom_Penh). All training results are preliminary validation results unless explicitly stated. Evidence tags: **Verified** = read from an available original artifact or computed from its rows; **Reported** = documented in earlier reports/conversation, not independently re-run; **Hypothesis** = plausible explanation; **Recommendation** = proposed, not executed; **Unknown** = missing evidence. See [ARTIFACT_REGISTRY.md](ARTIFACT_REGISTRY.md) for provenance and hashes.

## 1. Current state — Stage 4B underway
**Verified:** V2.2 final dataset audit PASS; E04 trained and independently re-evaluated E02 on same validation protocol; local Stage 4A comparison complete. **Reported:** user started manual review and asked how to verify the magenta target in Category A. No new reviewed Stage 4B ZIP is available; do not mark Stage 4B complete or infer counts.

| Stage / item | Status | Evidence and result |
| --- | --- | --- |
| Original 42-class audit + class selection | Complete | Original 31,667 sign images; additional 36 Meta images; final 25 selected original classes |
| Intermediate 24-class pilot / V1 | Historical / superseded | 24-class checkpoint, then final V1 25-class 18,777 images; not the training dataset for E01–E04 |
| V2 dataset build | Complete (reported) | 18,380 images; merged duplicate same-scene copies, corrected one label conflict |
| V2.1 grouped split and FINAL | Complete | 17,308 groups, no confirmed crossing in audited split; final 13,194/2,594/2,592 images |
| E01 | Complete; baseline reference | YOLOv8n 640 V2.1; stopped epoch 90 |
| E02 | Complete; selected baseline | YOLOv8n 800 V2.1; 100 epochs |
| E03 | Complete; retained comparison | YOLOv8s 800 V2.1; resumed, stopped epoch 86; corrected results archive only |
| YOLOv8s 640 factorial cell | Not completed | No verified trained result; do not assign E-ID or metrics |
| V2.1 initial error analysis / visual review | Complete | 3-model diagnostic inference; 161 unique selected cases reviewed |
| Dataset image characteristics/range + original audit | Complete | Class images, size distributions and proxy capture guidance; no metre result |
| Lecturer preliminary reports | Complete | Detail Rev3, E02 summary Rev2; before E04 results |
| Stage 2 targeted improvement audit (2A) | Complete | 7 priority classes, 28 augmentation preview sheets; no actual augmentation experiment |
| Stage 2B annotation completeness | Complete | Training-only E02 candidate discovery + 150 random images / 300 candidates manually reviewed |
| Stage 2C annotation editor | Complete (patch exported) | 17-box initial incomplete patch, corrected export 67 boxes/64 images; no automatic model labels |
| Stage 2D resolution/verification | Policy completed for V2.2 | Unresolved candidate f8c71ffa3876d9b8 withheld; no separate Stage2D notebook or result archive confirmed |
| Stage 2E V2.2 dataset preparation | Complete / PASS | Add-only 67 boxes, all images & held-out data unchanged |
| Stage 3 / E04 training | Complete | V2.2, matched E02 recorded args, 100 epochs, validation only; no resume |
| Stage 4A comparative error analysis | Complete | 2,847 validation GTs, both models common threshold .25; 2,623 both detected, 169 both missed |
| Stage 4B targeted visual review | IN PROGRESS | 31 priority selected cases; tool supplied; manual decisions not yet received |
| Stage 4C inference resolution | Pending / proposed | 800/960/1024 with fixed E04 checkpoint; optional E02 reference; no training |
| Stage 5 / E05 | Pending / conditional | Target small signs and hard backgrounds only after Stage4B/4C; no approved config |
| Stage 6 final model selection + test | Pending | Freeze model/threshold first; held-out test not used for iteration |
| Stage 7 app/field testing | Pending | Camera calibration, capture distance, inference benchmark, rule retrieval; user-facing evaluation |
| Literature, license and original removal ledger | Deferred / unknown | User postponed literature/license/removal documentation for present reports; needed for final research/release as applicable |


## 2. Immediate exact next steps (do not start E05 yet)
1. Continue Stage 4B on Mac. Place `traffic_sign_stage4b_review.py` with `stage4a_e02_e04_error_analysis_review.zip`. Run `python3 traffic_sign_stage4b_review.py`; browser http://127.0.0.1:8765 (or explicit ZIP path / --port). Keep Terminal running. No GPU/training/extra packages.
2. Review default priority filter: 16 “Both models missed” and 15 “E04 unmatched / possibly unlabelled” = 31 cases. Focus magenta target only. In Category A it marks the **ground-truth** box, expected class in header e.g. case_002 · Stop, same target in both images. In B it marks E04 prediction; check correct class and whether already annotated. If unrecognizable select uncertain. Select actual visual causes, notes optional; no drawing/edits. Save & Next. See Error Analysis § Stage 4B for exact decision labels and 31 IDs.
3. At 31/31 click Export review results, return `stage4b_review_results.zip`. Verify source-manifest+summary hash, priority_complete, 31 nonblank decisions, IDs match Stage4A; distinguish uncertain from verified errors and from missing annotation. Report category/decision/cause totals and class patterns with denominators (selected sample, not population). Do not change validation labels or test. If necessary request uncropped/original image or mark uncertainty.
4. Stage 4C: only after review, implement local inference comparison at E04 800 vs 960 vs 1024. Verify SHA, pin 8.4.227, same V2.2 validation images/labels, common confidence thresholds .10/.25/.35 or full Stage 4A grid, class-aware IoU=.50, NMS=.70, cache by resolution/model/environment. Compare TP/FP/FN, micro/macro, per-class, common size bins defined at 800 for head-to-head support, per-image latency/memory (warm-up, multiple repeats); also record actual projected size at each input. Report accuracy–latency tradeoff and no promised improvement. Not yet a notebook or result; design is recommendation.
5. Decide whether E05 is justified. If resolution improves difficult-sign recall sufficiently without impractical compute: consider application inference resolution first, then separate train-resolution experiment if warranted. If tiny signs still missed: collect diverse training-only scenes of Stop, NoParking, KeepRight, TrafficLightsAhead and other priority classes; fully annotate all in-scope signs; preserve group independence; add hard backgrounds if verified; compare one intervention at a time. Use new version name for changed data; do not call hypothetical dataset V2.3 until built/validated. If another 800 model train, use E04 as controlled reference; decide and document initialization, effective optimizer etc, not blind resume.
6. Final freeze: model and threshold selected using validation; archive config/weights hashes; held-out test only for final evaluation once protocol frozen; no model-tuning using test. Field pilot independent of train/val/test, actual camera, tape distance/sign dimensions, safe stationary capture, repeated independent scenes, report uncertainty. Define application response for low confidence/out-of-scope.

## 3. Key quantitative state
- V2.1 SHA 38ece919b43ecd5c5be64adc0037a973cc4aeb2333a29caac4bc5a79b521ba27; V2.2 SHA ad1c2a864b98dd211b7b6b52a8f8a80fc402f815be0048c750eeb10bbb44e2af. 18,380 images; train annotations 13,194 → 13,261; val=test 2,847. 13 affected classes.
- E02 original validation P/R/mAP50/mAP50–95 97.2958/92.9401/95.4094/74.3530%; E03 98.5088/92.4356/95.8101/75.1375%; E04 matched comparison 97.7286/92.6454/95.7271/74.7761%. E04 mAP50–95 +0.4260 pp vs re-evaluated E02, recall −0.2958 pp official. At identical local .25 threshold, E04 TP 2,655, FP 88, FN 192 vs E02 2,646/79/201.
- 173/192 (90.10%) E04 misses have shorter projected sign side <32 pixels at 800. Four classes: Stop 45 FN, NoParking 27, KeepRight 27, TrafficLightsAhead 26, 125/192 (65.1%). Above/equal 32 projected px E04 recall 1841/1860 ≈98.98%; below 16 px 222/339 ≈65.49%. Not guaranteed detection/capture distance.
- E04 lower official recall and higher fixed-threshold recall are not contradictory: evaluation operating points and preprocessing/aggregation differ. No significant causal claim from one training run.

## 4. Unresolved and conflicting evidence (handover priority)
- Older `split_manifest_corrected.csv` and `split_audit_summary.csv` count val 2,592/test 2,594. Recovered later `split_manifest(1).csv`, `group_manifest(1).csv`, `split_summary(1).txt` confirm final val 2,594/test 2,592, 17,308 groups, zero cross-group/mismatch, and same images/group IDs but 7,022 individual split assignments differ from older corrected manifest. Later counts align with training and Stage2E; preserve both versions. Exact manifest-to-dataset archive pairing still needs actual V2.1 ZIP file inspection before claiming byte-level archival provenance.
- E03 originally incorrect attachment retracted in chat; use corrected `v2_1_E03_yolov8s_800_review (1).zip`. E03 resume args list MuSGD, original setup optimizer auto and Tesla T4, evaluation profile L4; effective equivalence, elapsed training duration and interruption sequence not reliably known. E01 actual training hardware not recorded in model profile. Exact original E02 pretrained initialization SHA not recorded (E04 recorded).
- Actual V2.1/V2.2 dataset archives and best.pt files are not included in documentation ZIP or independently accessible in this handover; hashes from successful notebook evidence. Original source path / Drive referenced, not mounted. E01 archive contents do not supply separate per-class AP or original raw model timing record; E03 comparison includes E01 class AP.
- Original audit initially couldn't resolve numeric class directories; `classes_map(1).txt` provides mapping. 31,703 files include 36 Meta; actual 31,667 sign images. Historical derived YOLO dataset provenance, license and exact original file removal decisions not confirmed.
- Annotation audit: reviewed random sample 11/150 missing at least one in-scope sign; candidate sample not prevalence. Verified 67-box patch is not a full annotation of all training images. Stage4B potential missing validation labels are **not** corrected; report limitations and consider a separately documented evaluation set only after explicit decision, never replace validation/test to improve metrics.
- No physical-distance measurements, deployment device benchmark, independent scene confidence intervals, repeated seed experiments, user survey, actual mobile app, final test results or finalized rule database. No verified E05 results.
