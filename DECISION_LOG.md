# Research decision log
**Handover snapshot:** 2026-12-19 (Asia/Phnom_Penh). All training results are preliminary validation results unless explicitly stated. Evidence tags: **Verified** = read from an available original artifact or computed from its rows; **Reported** = documented in earlier reports/conversation, not independently re-run; **Hypothesis** = plausible explanation; **Recommendation** = proposed, not executed; **Unknown** = missing evidence. See [ARTIFACT_REGISTRY.md](ARTIFACT_REGISTRY.md) for provenance and hashes.

This is a chronological decision record, not evidence that all alternatives were experimentally tested. Keep original rationales and date evidence, not retroactively substitute new conclusions. Decisions marked provisional may be revisited with pre-specified evidence.

## D01 — Focus on 25 urban-relevant Cambodian sign classes (historical, approved)
- Original 42 classes / 31,667 numbered-folder images. User explicitly explained 25 chosen because commonly encountered in urban city traffic. Intermediate 24-class pilot revised to final 25 with GiveWayAtIntersection included; retain original IDs/mapping in DATASET_REPORT. Other 17 out of scope; no measured urban frequency or user-error survey.
- Reason: practical domain relevance and manageable training/application scope; preserve localized recognition + rule retrieval. Not class-frequency ranking; never infer sign importance from exclusion. Extend only with studied scope, new dataset/model and app mapping.

## D02 — Audit duplicates/leakage, avoid destructive cleaning (historical, approved)
- Exact cross-split SHA not sufficient; initial 10,394 pHash candidates were only leads. Preserve difficult legitimate images; avoid indiscriminate deletion. Use dual full/crop hashes, cross-class similarity, NCC and IoU, manual approval of same scenes, canonical merged annotations. Correct confirmed class15/16 conflict and remove packaging artifacts. V2 supersedes V1.
- Reason: credible generalization and complete scene labels; two visually similar signs/streets are not necessarily duplicate frames. V2 still has within-split repetition and no sign-free negatives; record as limitations.

## D03 — V2.1 group-aware split and freeze (historical, approved)
- Use 1,177 confirmed scene edges, exclude six similar-but-distinct, assign connected components as units with seed42 target70/15/15, balance class counts and group sizes. Prefer group integrity over exact proportions. Correct NumPy bool sort bug. Retain source versions/manifests. 
- The later final 13,194/2,594/2,592 image counts/the recorded ZIP SHA govern E01–03; older corrected audit has distinct assignment of 7,022 images despite same group IDs; later manifest recovered and consistent with final counts. Exact archive pairing requires actual ZIP verification. Never silently regenerate an alternative split and compare to past metrics.

## D04 — E01→E02 resolution ablation vs E02→E03 architecture (approved)
- E01 YOLOv8n640 vs E02 YOLOv8n800 same V2.1, intended resolution-only. E03 YOLOv8s800 architecture comparison. No flips as directional signs (left/right and arrows) would change meaning; standard HSV/scale/mosaic/translation etc retained.
- E01 and E03 stopped before cap; E03 resumed, recorded MuSGD/T4/L4 details limit causal attribution. YOLOv8s640 factorial cell unfinished, no invented result. Wrong E03 attachment retracted; corrected archive authoritative.
- Reason: higher input retains apparent pixel detail; larger architecture may improve AP but cost compute/latency. Test held out. No multiple seeds, no claim significance.

## D05 — Select E02 as preliminary Baseline 02 rather than E03 (approved, provisional)
- E03 actually highest original mAP50 and mAP50–95 (95.81%,75.14%) and higher F1 from mean P/R; original E02 recall highest (92.94% vs E03 92.44%). Fixed .25 E02 fewer FN (201 vs208), small objects 367 vs357 TP, E03 fewer FP (59 vs79).
- YOLOv8n 3,143,835 params /6.215 reported MB vs YOLOv8s 11,145,275 /21.491. Reported E02 inference speed 2.158 ms/image vs E03 4.962 ms/image (not mobile matched benchmark). Use E02 lightweight, recall-oriented starting point for assistive app; preserve E03 comparison; not universally “best” nor final.
- E02 800 input rather than E01 640 improved recall ~1.75 pp, AP50–95 ~.87 pp with same architecture. See EXPERIMENT_LOG. User initially limited Colab quota; local audits instead of more compute.

## D06 — Preliminary reporting and lecturer questions (approved)
- Detail document Rev3 covers 3 experiments, preparation, original class mapping, curves/matrices, class patterns, visual errors, range proxy, appendices/evidence. E02-only summary Rev2 8–10 pages recommended, no appendices, report actual original confusion matrices/curves; both explicitly preliminary. User requested minor detail update after summary revised. Maintain each report's date/experiment scope; do not incorporate E04 into older report as if known then.
- Lecturer questions: 25 relevant signs, potential human-recognition difficulties, why YOLOv8n, dataset images per class, appropriate camera capture distance. Avoid presenting design choice as survey result. No measured distance yet; project should eventually test actual app. 
- User deferred literature and license/exact historical image removal details for now. Do not invent literature, license or removal ledger. Revisit before publication/distribution.

## D07 — Analyze errors before further training (approved)
- E02 fixed .25 missed 201; size strongly associated (149/201 original area small). Stop train small10.63% vs val63.79%; others KeepRight, NoEntry, TrafficLightsAhead. Targeted 161-case visual review done; many uncertain boxes and small objects. Keep validation frozen, avoid modifying test.
- Stage2A seven classes, no new training; augmentation previews only. Existing E02 scale/mosaic enabled; rejecting blind increase/retraining. If augmentation experiment later: one controlled change, no directional flips, document target sampling implementation and test separately. 
- Size proxy vs distance: prior E02 guide ≥24 px shortest side preferably ≥48; later E04 results support conservative ≥32 px at 800. Both are empirical associations and suggest pilot criteria, not guaranteed capture minimum/metres. Actual smartphone/camera dimensions, orientation, calibrated focal length, known sign size and controlled distance needed. No driving while collecting.

## D08 — Investigate annotation completeness on training only (approved)
- Reason: train exactly 1 sign/image despite multi-sign scenes; val/test multi-box. Annotation omissions can be treated as background during training. Hypothesis, not proof of cause. E02 in-sample candidate inference is a discovery tool; independent random sample catches model misses. 150 random and 300 candidates reviewed. Model predictions not automatically true labels.
- User requested local web review to avoid manual opening. Hashed filenames differ from source, fixed by explicit review_image mapping; Save & Next issue prompted revised tool. Distinguish Stage2B green existing/orange suggested overlay; Stage2C green locked/yellow current suggestion/blue added box. Correct yellow with no green corresponding sign is confirm_missing after human verification; can adopt as blue rather than drawing. A correct `confirm_missing` row without blue box is not yet an annotation. If wrong prediction draw corrected class/location only for in-scope missing sign; do not alter existing green in add-only patch.
- Initial 17-addition export incomplete; revised v2.1 editor batch import already verified predictions with overlap/conflict checks, preserve manual decisions. Latest verified 67/64/13; ambiguous yellow f8c71ffa3876d9b8 withheld, retain manually drawn class21. No out-of-scope/uncertain adds. Counts of candidate decisions not annotation counts.

## D09 — Build V2.2 add-only and E04 controlled retraining (approved, executed)
- New immutable dataset version V2.2; 67 train additions, no existing deletion/relabel, no image removal/assignment changes; validation and test byte-identical; audit PASS with exact hashes. This isolates intended dataset-label intervention while retaining benchmark comparability. Dataset ZIP uploaded to Drive.
- E04 YOLOv8n800 fresh yolov8n.pt, not fine-tune from E02, matched recorded E02 parameters, seed42, Ultra8.4.227, torch2.14.1+cu130, L4. User requested Colab-only training notebook. Re-evaluate E02 best on same val and protocol, compare E04 vs same-protocol E02 vs recorded E02; E04 100 epochs, no resume. E02 initial pretrained SHA unrecorded, so byte match not proven. Single runs cannot isolate all random effects.
- E04 precision/AP improved .43/.43 pp, official recall −.30 pp, F1 +.05, modest. 10/13 affected-class AP50–95 improved. Not final, E04 leading lightweight candidate; E02 remains baseline, E03 remains bigger higher-AP original candidate. Need diagnostic comparisons.

## D10 — Stage4A matched-threshold and paired GT analysis (approved, completed)
- Goal compare identical op point and sizes, not just official P/R; local Mac, pin 8.4.227 (8.4.230 error fixed), dataset + model checksums, same square input800 and inference/cache protocols, no test. Stage4A lower recall official vs higher fixed .25 recall resolved as metric/operating point differences, not automatic causal conclusion. E04 2655/88/192 vs E02 2646/79/201; E04 32 recovered vs23 regressions. Over 90% E04 misses <32 px short side. Weak four 125/192 FN. 
- E04 .10 recall gain +24 vs .25 with extra +74 FP, .35 best macro F1 grid but E02 .40 tiny peak advantage; not final threshold. E04 unmatched bg/unlabelled61 vs40; possible omitted valid signs not proven. Heuristic error labels require manual inspection. 
- Do not declare E04 “best overall” or blindly start E05. Official E03 AP still higher across separate original validation, compute and precision–recall need balanced selection. Use E04 for subsequent local inference exploration.

## D11 — Stage4B targeted review of 31 instead of 60 (approved, in progress)
- Focus 16 both_missed GT and 15 E04 unmatched/background predicted targets; all 60 available optional. New single Python browser review tool uses ZIP directly, no extraction/ML packages, save/next/resume/export. Magenta target: A expected GT class in header (not model prediction), both images show same original target; B expected prediction class, review E04 target and E02 context. Do not draw/edit labels. Mark uncertain when visual evidence insufficient; record causes, not assumed mechanisms. 
- Only selected cases reviewed, not all 61 unmatched or 169 shared misses; no prevalence estimate. ZIP pending. Do not treat assistant test writes as actual decisions. If reviewer finds missed validation label, record limitation, preserve original benchmark. Any separately corrected evaluation set requires explicit planned audit and reevaluation of all models, not silent replacement.

## D12 — Stage4C inference-only resolution before E05 (recommended, not run)
- Compare E04 800/960/1024 at same fixed confidence(s)/NMS/match; preserve 800-reference size strata; measure device time, peak memory and precision/recall tradeoff. Pin versions, cache by config; optional E02 side-by-side comparison. Higher resolution may help tiny signs but may be slower or not help; no predicted results. 
- E05 conditional, target training data small/distant Stop/KeepRight/NoParking/TrafficLightsAhead and hard negatives if review confirms. Separate dataset/augmentation/input change experiments; verify complete labels and group independence, avoid data leakage. Training only Colab when user has compute. No E05 architecture/hyperparams decided. 
- Final evaluation after model/threshold frozen, held-out test; physical-distance pilot/device benchmarking and app development. No final test result, mobile deployment readiness, safety claims or app rules database yet.
