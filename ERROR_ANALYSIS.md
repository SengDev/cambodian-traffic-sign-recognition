# Error analysis — earlier V2.1, annotation audit, comparative Stage 4A and Stage 4B
**Handover snapshot:** 2026-12-19 (Asia/Phnom_Penh). All training results are preliminary validation results unless explicitly stated. Evidence tags: **Verified** = read from an available original artifact or computed from its rows; **Reported** = documented in earlier reports/conversation, not independently re-run; **Hypothesis** = plausible explanation; **Recommendation** = proposed, not executed; **Unknown** = missing evidence. See [ARTIFACT_REGISTRY.md](ARTIFACT_REGISTRY.md) for provenance and hashes.

## 1. Initial E01/E02/E03 error analysis (V2.1)
Notebook `Cambodia_Traffic_Sign_V2_1_Error_Analysis.ipynb`, result `v2_1_error_analysis_review.zip`. All 2,594 validation images and 2,847 GT boxes. No test inference or training. Mac MPS, torch2.15.0, Ultralytics8.4.230, conf floor .001, NMS IoU .7, max_det300, batch1, E01 input640 vs E02/E03 input800. Cache persistent inference. Class-aware, confidence-ordered one-to-one matching at IoU .50. Diagnostic AP computed separately; not official AP. Original earlier taxonomy assigns “missed”, “classification”, “localization”, “combined” and FP background/unmatched/duplicate categories; Stage4A refines them, so don't compare individual reason counts without definitions.

| Model | TP | FP | FN | Micro P | Micro R | Micro F1 | Custom AP50 | Custom AP50–95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| E01 | 2605 | 74 | 242 | 0.972378 | 0.914998 | 0.942816 | 0.941814 | 0.732167 |
| E02 | 2646 | 79 | 201 | 0.971009 | 0.929399 | 0.949749 | 0.947834 | 0.739359 |
| E03 | 2639 | 59 | 208 | 0.978132 | 0.926941 | 0.951849 | 0.950928 | 0.746997 |

Shared confidence=.25, match IoU=.50. E02 most TP/fewest FN, E03 fewer FP and higher F1/custom AP (and official AP), E01 weakest recall. FN breakdown missed/classification/localization/combined E01 222/12/8/0; E02 178/14/8/1; E03 181/18/8/1. FP E01 background48/class12/local8/dup6, E02 background52/class14/local8/dup4/combined1, E03 background29/class18/local8/dup3/combined1. **153 GT missed or incorrectly detected by all three**. FP and FN can describe same event. Best sampled micro F1 E01 .50 → .945555; E02 .40 → .952054; E03 .25 → .951849 (not deployment thresholds). 
| Model | Original-image area band | Support | TP | Recall % |
| --- | --- | --- | --- | --- |
| E01 | large | 1130 | 1125 | 99.558 |
| E01 | medium | 1201 | 1155 | 96.170 |
| E01 | small | 516 | 325 | 62.984 |
| E02 | large | 1130 | 1123 | 99.381 |
| E02 | medium | 1201 | 1156 | 96.253 |
| E02 | small | 516 | 367 | 71.124 |
| E03 | large | 1130 | 1121 | 99.204 |
| E03 | medium | 1201 | 1161 | 96.669 |
| E03 | small | 516 | 357 | 69.186 |

Small signs 516 GT (18.12%) but 149/201 (74.13%) E02 FN. E02 Stop TP73/116 recall62.93%, E01 46/116, E03 62/116. E02 KeepRight 34/57 small, all medium/large; Stop standalone recall60.74%, KeepRight AP50–95 55.96%, NoUTurn AP50–95 57.76% from official standalone. E03 NoUTurn→SpeedLimit40km_h 10 associated errors incl one combined. E02 original diagnostic error analysis and new Stage4A have identical fixed TP/FP/FN for E02, but different cached version/batch and error categorization; don't assume identical per-event outputs by count alone.
- Original confusion matrices (Ultralytics axes predicted vertical / true horizontal, background row unmatched GT, background column unmatched prediction) different matching/confidence aggregation from custom diagnostic: not interchangeable. Original matrix/PR/F1 curves and detail report figures remain supporting evidence.
- Original `v2_1_visual_review_results.zip` 161 unique targeted cases (153 persistent failures, 10 E03 NoUTurn confusion cases, overlap 2); all reviewed, one reviewer, error-enriched. Condition labels normalize multiple_sign and multiple_signs, trim whitespace, dedup repeated flags. Reported observations small object126 (78.26%), multiple signs60 (37.27%), occlusion29, low resolution28, low light15, complex background6, uncertain2, viewpoint1, no obvious cause1; 75 multiple conditions. Annotation assessment uncertain90, none67, inaccurate_box4. Review status all reviewed/zero pending is not same as uncertainty of annotation assessment. 9 of 10 E03 targeted confusion cases no observed annotation issue, 1 uncertain. No dataset modification from review.
- V2.1 dataset characteristics and error-enriched galleries support class/size disparity, not causal failure proof. Original V2.1 report treats small original-image area fraction <0.001, medium 0.001–<0.01, large ≥0.01. This differs from shortest projected side bins below.

### Pixel-size detection range (earlier E02 analysis)
`v2_1_detection_range_review.zip`, `Cambodia_Traffic_Sign_V2_1_Detection_Range_Analysis.ipynb`. Reuse cached validation outcomes, scale = min(input width/orig width,input height/orig height); shortest side = min(original box width,height)×scale. No new inference or physical measurement. E02 exact disjoint bins from detailed report:
| Shortest side at 800 (px) | Support | TP | Recall % |
| --- | --- | --- | --- |
| 0–<4 | 12 | 0 | 0.00 |
| 4–<8 | 50 | 15 | 30.00 |
| 8–<12 | 66 | 42 | 63.64 |
| 12–<16 | 211 | 169 | 80.09 |
| 16–<24 | 320 | 272 | 85.00 |
| 24–<32 | 328 | 312 | 95.12 |
| 32–<48 | 388 | 373 | 96.13 |
| 48–<64 | 323 | 321 | 99.38 |
| 64–<96 | 427 | 426 | 99.77 |
| 96–<128 | 311 | 311 | 100.00 |
| ≥128 | 411 | 405 | 98.54 |

Cumulative ≥12 2719, 95.22%; ≥16 2508, 96.49%; ≥24 2188, 98.17%; ≥32 1860, 98.71%; ≥48 1472, 99.39%; ≥64 1149, 99.39%. Cumulative cutoff includes easier larger signs; disjoint bin 24–<32 is 95.12%, not 98.17%. Descriptive Wilson intervals ignore correlated frames/selection; minimum support 30 for candidate cutoffs. Prior E02 recommendation aim ≥24 px, prefer ≥48 px. Stage4A reinforces ≥32 px conservative starting guide; not a universal physical distance. No user device distance data or final threshold.

## 2. Stage 2 — targeted improvement and annotation completeness
See DATASET_REPORT for exact patch and version construction. Source `stage2_targeted_audit_20261213_160529_443960_review.zip` no structural training issues but weak size representation; seven high-priority classes Stop, NoParking, KeepRight, TrafficLightsAhead, NoEntry, NoStopping, NoUTurn. 28 preview sheets variants original, scale .65, brightness .75, blur .8. No augmentation training conducted, no decision that scaling is best.
**Annotation discovery protocol (not independent performance evaluation):** `Cambodia_Traffic_Sign_Stage2B_Annotation_Completeness.ipynb` V2.1 SHA 38ece919b43ecd5c5be64adc0037a973cc4aeb2333a29caac4bc5a79b521ba27; E02 best SHA b49f210879f003cbab51226f4302b4ac2876af674b69f597ae71cdf1177d065c; MPS batch4, imgsz800, conf .10 floor, NMS .7, max_det100, torch2.15.0, Ultra8.4.230. Only train content decoded. All 13,194 training images, 13,542 prediction rows; 0 images capped. Inference cache via signature/SQLite. Class-independent IoU/containment vs existing single GT; high IoU ≥.5 matched if same class else class_disagreement; IoU<.2 AND containment<.5 (intersection/min area) primary if conf≥.25, exploratory .10–<.25; other intermediate cases ambiguous_overlap. Candidate discovery not auto-ground-truth. Round-robin class-aware sampling by confidence, seed42 random 150 images; selected 300 nonmatched candidate predictions across 255 images, all 300 rendered; primary 85 (82 images), exploratory171, ambiguous42, class_disagreement2. Exact IDs/paths in `7d0c366b84940e1f_initial_review.zip` all_candidates.csv, candidate_review.csv, random_review.csv.
- Random review independent of candidate overlays: 150 images, 139 complete, 11 missing, total missing_count 11. Candidate decisions 53 confirm_missing, 167 false_positive, 35 duplicate_existing, 18 uncertain, 14 wrong_class, 7 localization_error, 6 out_of_scope. Human verified yellow boxes require explicit adopted/drawn blue annotation before patch, not just confirm_missing status. Candidate sample and in-sample predictions are biased; no extrapolation to all training/validation.
- User reported filename mismatch (review image names are hashed, original filename in CSV); previous web review tool Save & Next/image loading issue. Tools traffic_sign_review.py/v1_1.py, traffic_sign_annotation_editor_v2.py/v2_1.py. For Stage2C green original locked, yellow suggestion, blue new annotation; confirm appropriate class and geometry, drag or adopt, save, resolve mismatches. The incomplete 17-box patch superseded by 67 boxes/64 images (13 classes). Excluded unresolved candidate f8c71ffa3876d9b8 SpeedLimit30km_h; keep verified separate PedestrianCrossing. Correct Stage2E patch SHA 17c707d9ffaaf87b4c9b5fe7160c331d5eada55bc63efa639437df2bbc9051b4. V2.2 audit pass; no eval label correction; E04 retrained fresh.

## 3. Stage 4A E02 vs E04 — complete
Source `stage4a_e02_e04_error_analysis_review.zip`, `Cambodia_Traffic_Sign_Stage4A_E02_E04_Comparative_Error_Analysis.ipynb`. Completed 2026-12-18T13:18:40.418105+00:00. Goal investigate why E04 had better official mAP but lower official recall. Conditions strictly shared on unchanged V2.2 validation only.
- Dataset SHA ad1c2a864b98dd211b7b6b52a8f8a80fc402f815be0048c750eeb10bbb44e2af; E02 checkpoint b49f210879f003cbab51226f4302b4ac2876af674b69f597ae71cdf1177d065c; E04 3ba39a98c7023edf532bedc01c88cc719b7c9271dfbe88f34aa115e08862c23c; 2594 val images / 2847 annotations, exact 25 class order.
- Apple MPS arm64 macOS-26.6.2, Python 3.11.9, Torch2.15.0, Ultralytics8.4.227. Initially failed version check with 8.4.230; installed pinned version and restarted before run. 
- Prediction protocol imgsz800, conf floor .001 NMS .70, max_det300, agnostic_nms false, rect false (square letterbox), half false, augment false, batch4, verbose false. Cache indexed by dataset SHA + checkpoint SHA + prediction protocol + env + cache_schema1. Analysis signature separately includes thresholds, fixed conf, match IoU, gallery limit/seed; no untracked cache reuse. SQLite batches committed for restart; validation-only extraction cache. Class-aware confidence-ordered descending one-to-one IoU≥.50 match: choose highest IoU among unused same-class GT for prediction. No test inference/edits. Diagnostic metrics are not official Ultralytics P/R or AP; Mac square preprocessing/backend differs from Colab.
| Model | .25 TP | FP | FN | Micro P | Micro R | Micro F1 | Macro P | Macro R | Macro F1 | F1 from macro P/R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| E02 | 2646 | 79 | 201 | 0.9710091743 | 0.9293993678 | 0.9497487437 | 0.9708476909 | 0.9296677758 | 0.9472957715 | 0.9498115951 |
| E04 | 2655 | 88 | 192 | 0.9679183376 | 0.9325605901 | 0.9499105546 | 0.9673154678 | 0.9328471351 | 0.9472003414 | 0.9497686793 |

E04 +9 TP net, +9 FP, −9 FN at fixed .25. Exact changes (computed directly from the Stage4A summary): Δmicro P = -0.309084 pp, Δmicro R = +0.316122 pp, Δmicro F1 = +0.016181 pp, Δmacro F1 = -0.009543 pp. Expected fixed E04 slight recall gain despite lower official recall; operating point matters, cannot exactly isolate Mac vs Colab.
### Full common threshold sweep (fractions retained; all 15 points per model)
| Model | Conf | TP | FP | FN | Micro P | Micro R | Micro F1 | Macro P | Macro R | Macro F1 | F1 macro P/R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| E02 | 0.05 | 2673 | 236 | 174 | 0.9188724647645239 | 0.9388830347734457 | 0.928769979152189 | 0.9219038681074783 | 0.9390462976013936 | 0.9281403362025877 | 0.9303961277877262 |
| E02 | 0.1 | 2661 | 162 | 186 | 0.9426142401700319 | 0.934668071654373 | 0.9386243386243386 | 0.9434007810058099 | 0.9349143932502657 | 0.9370695922421558 | 0.939138416017107 |
| E02 | 0.15 | 2653 | 123 | 194 | 0.9556916426512968 | 0.9318580962416579 | 0.9436243997865909 | 0.9558418272436814 | 0.9321190797872688 | 0.9415757428471062 | 0.9438314120960303 |
| E02 | 0.2 | 2650 | 96 | 197 | 0.9650400582665696 | 0.9308043554618897 | 0.9476130877883068 | 0.9651618955520541 | 0.931078678578659 | 0.9453384422165995 | 0.9478139794968171 |
| E02 | 0.25 | 2646 | 79 | 201 | 0.9710091743119266 | 0.9293993677555321 | 0.949748743718593 | 0.9708476909406534 | 0.9296677758428923 | 0.9472957714901127 | 0.949811595110581 |
| E02 | 0.298 | 2645 | 71 | 202 | 0.9738586156111929 | 0.9290481208289427 | 0.9509257594822936 | 0.9737164247963852 | 0.9293229482566855 | 0.948324419474585 | 0.951001888317211 |
| E02 | 0.3 | 2645 | 70 | 202 | 0.9742173112338858 | 0.9290481208289427 | 0.9510967277957569 | 0.9740642508833417 | 0.9293229482566855 | 0.948499091963668 | 0.951167751712669 |
| E02 | 0.35 | 2638 | 59 | 209 | 0.9781238413051538 | 0.926589392342817 | 0.9516594516594516 | 0.9777381706906642 | 0.9268742525829795 | 0.9488882102351218 | 0.9516270345681301 |
| E02 | 0.395 | 2631 | 51 | 216 | 0.9809843400447428 | 0.9241306638566913 | 0.9517091698317959 | 0.9807073249050569 | 0.9244389155792877 | 0.9486908375925114 | 0.9517421777610199 |
| E02 | 0.4 | 2631 | 49 | 216 | 0.9817164179104477 | 0.9241306638566913 | 0.9520535552741091 | 0.9814309085677709 | 0.9244389155792877 | 0.9490227840003362 | 0.9520827848128826 |
| E02 | 0.45 | 2622 | 42 | 225 | 0.9842342342342343 | 0.9209694415173867 | 0.9515514425694066 | 0.9841990184352292 | 0.9212856966399169 | 0.948207921957295 | 0.951703754071482 |
| E02 | 0.5 | 2616 | 37 | 231 | 0.9860535243120995 | 0.9188619599578504 | 0.9512727272727272 | 0.9859244447950869 | 0.919191188338512 | 0.9474102152045389 | 0.9513890351448618 |
| E02 | 0.6 | 2598 | 25 | 249 | 0.9904689287075867 | 0.9125395152792413 | 0.949908592321755 | 0.9904838957663202 | 0.9128965755898852 | 0.9456099129881611 | 0.9501088933393659 |
| E02 | 0.7 | 2565 | 20 | 282 | 0.9922630560928434 | 0.9009483667017913 | 0.9444035346097202 | 0.9921919468015895 | 0.9014333499166873 | 0.9395248279285243 | 0.9446376872084844 |
| E02 | 0.8 | 2387 | 7 | 460 | 0.9970760233918129 | 0.8384264137688795 | 0.9108948673917191 | 0.9968033991982523 | 0.8389852773179719 | 0.9024307242235154 | 0.9111107253313007 |
| E04 | 0.05 | 2693 | 251 | 154 | 0.9147418478260869 | 0.9459079733052336 | 0.9300638922465896 | 0.9183638844138728 | 0.9462226317336601 | 0.9304261436427567 | 0.9320851395993738 |
| E04 | 0.1 | 2679 | 162 | 168 | 0.9429778247096093 | 0.9409905163329821 | 0.9419831223628693 | 0.9431088927254041 | 0.9412661728653063 | 0.9405418316054235 | 0.9421866318026215 |
| E04 | 0.15 | 2668 | 125 | 179 | 0.9552452559971357 | 0.9371268001404988 | 0.9460992907801419 | 0.9545482944152147 | 0.9373917063625828 | 0.943910900828258 | 0.9458922102598549 |
| E04 | 0.2 | 2662 | 101 | 185 | 0.9634455302207745 | 0.9350193185809624 | 0.9490196078431372 | 0.9629223130957095 | 0.9352715813623845 | 0.9465054298802978 | 0.9488955550088897 |
| E04 | 0.25 | 2655 | 88 | 192 | 0.9679183375865841 | 0.9325605900948367 | 0.9499105545617175 | 0.9673154678490112 | 0.9328471351069899 | 0.9472003413985267 | 0.9497686792949921 |
| E04 | 0.298 | 2648 | 73 | 199 | 0.9731716280779126 | 0.9301018616087109 | 0.9511494252873564 | 0.9722876583111969 | 0.9303821825205851 | 0.9481596925322812 | 0.950873445475901 |
| E04 | 0.3 | 2648 | 72 | 199 | 0.9735294117647059 | 0.9301018616087109 | 0.9513202802227412 | 0.9726440939547613 | 0.9303821825205851 | 0.9483105031392938 | 0.951043867481891 |
| E04 | 0.35 | 2639 | 60 | 208 | 0.9777695442756577 | 0.9269406392694064 | 0.9516768842408942 | 0.9768967421808967 | 0.9272407592590861 | 0.9484471236042006 | 0.9514212878560788 |
| E04 | 0.395 | 2630 | 55 | 217 | 0.9795158286778398 | 0.9237794169301019 | 0.9508315256688359 | 0.9785837475554987 | 0.9240588369792939 | 0.947382239430724 | 0.9505400194478167 |
| E04 | 0.4 | 2630 | 54 | 217 | 0.9798807749627422 | 0.9237794169301019 | 0.951003435183511 | 0.9789198333153132 | 0.9240588369792939 | 0.947552445952862 | 0.9506985409660649 |
| E04 | 0.45 | 2621 | 42 | 226 | 0.984228313931656 | 0.9206181945907973 | 0.9513611615245009 | 0.9829882737064503 | 0.920933639731772 | 0.9476170816037686 | 0.9509496816319996 |
| E04 | 0.5 | 2618 | 40 | 229 | 0.9849510910458992 | 0.9195644538110291 | 0.9511353315168029 | 0.9836948608073706 | 0.9198644594743098 | 0.9472426358936946 | 0.9507094754371304 |
| E04 | 0.6 | 2601 | 29 | 246 | 0.9889733840304182 | 0.9135932560590094 | 0.9497900310388898 | 0.9883451078398852 | 0.9139608693736991 | 0.9453296564784686 | 0.9496986970789121 |
| E04 | 0.7 | 2574 | 19 | 273 | 0.9926725800231392 | 0.9041095890410958 | 0.9463235294117647 | 0.9919227108624342 | 0.9045649016636971 | 0.9413373278994672 | 0.9462318271766751 |
| E04 | 0.8 | 2375 | 11 | 472 | 0.9953897736797989 | 0.8342114506498068 | 0.9077011274603478 | 0.9942781176676766 | 0.8347739027107539 | 0.899439267724288 | 0.9075711520699367 |

Best macro F1 on sampled grid E02=.949022784 at conf=.40 (TP2631/FP49/FN216), E04=.9484471236 at .35 (2639/60/208). Difference .057566 pp; not definitive. At .10 both FP162, E04 TP2679 vs E02 2661, FN168 vs186. Lowering E04 .25→.10 yields 24 net more true matches, +74 unmatched predictions; do not simply lower threshold without false-alert assessment. At .35 both close and E04 peak macro F1; .25/.35 balanced candidates, .10 recall-oriented exploration, no final app threshold.

### Paired outcomes
Both detected 2,623; E04-only 32; E02-only 23; both missed169. 2,847 total. E04 regressed 23, not only its net improvement; 19/23 E04 misses below conf, 3 localization, 1 wrong class; E04 recovered 32, 24/32 E02 below conf, 6 no matching prediction, 2 wrong class. Majority of changed cases due to confidence heuristic, not necessarily absent objects.
| Class | GT | Both detected | E02 only | E04 only | Both missed | E02 recall % | E04 recall % | Δ pp | Train added? |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NoParking | 108 | 80 | 2 | 1 | 25 | 75.92593 | 75.00000 | -0.92593 | True |
| NoStopping | 123 | 104 | 1 | 3 | 15 | 85.36585 | 86.99187 | +1.62602 | True |
| NoParkingOnEvenDays | 115 | 115 | 0 | 0 | 0 | 100.00000 | 100.00000 | +0.00000 | True |
| NoParkingOnOddDays | 114 | 114 | 0 | 0 | 0 | 100.00000 | 100.00000 | +0.00000 | False |
| NoEntry | 113 | 94 | 1 | 2 | 16 | 84.07080 | 84.95575 | +0.88496 | True |
| NoLeftTurn | 115 | 114 | 0 | 0 | 1 | 99.13043 | 99.13043 | +0.00000 | True |
| NoRightTurn | 115 | 113 | 0 | 1 | 1 | 98.26087 | 99.13043 | +0.86957 | False |
| NoUTurn | 116 | 98 | 1 | 8 | 9 | 85.34483 | 91.37931 | +6.03448 | True |
| OneWayStreet | 114 | 114 | 0 | 0 | 0 | 100.00000 | 100.00000 | +0.00000 | False |
| NoHorn | 114 | 109 | 0 | 4 | 1 | 95.61404 | 99.12281 | +3.50877 | True |
| KeepRight | 118 | 91 | 4 | 0 | 23 | 80.50847 | 77.11864 | -3.38983 | True |
| SpeedLimit20km_h | 110 | 110 | 0 | 0 | 0 | 100.00000 | 100.00000 | +0.00000 | False |
| SpeedLimit30km_h | 114 | 113 | 1 | 0 | 0 | 100.00000 | 99.12281 | -0.87719 | False |
| SpeedLimit40km_h | 116 | 116 | 0 | 0 | 0 | 100.00000 | 100.00000 | +0.00000 | False |
| Stop | 116 | 68 | 5 | 3 | 40 | 62.93103 | 61.20690 | -1.72414 | True |
| GiveWayAtIntersection | 114 | 114 | 0 | 0 | 0 | 100.00000 | 100.00000 | +0.00000 | False |
| GiveWayAtRoundabout | 114 | 114 | 0 | 0 | 0 | 100.00000 | 100.00000 | +0.00000 | False |
| CrossRoad | 114 | 110 | 0 | 0 | 4 | 96.49123 | 96.49123 | +0.00000 | True |
| TrafficLightsAhead | 113 | 85 | 5 | 2 | 21 | 79.64602 | 76.99115 | -2.65487 | False |
| RoundAboutAhead | 114 | 112 | 0 | 0 | 2 | 98.24561 | 98.24561 | +0.00000 | False |
| PriorityIntersection | 116 | 114 | 0 | 0 | 2 | 98.27586 | 98.27586 | +0.00000 | False |
| PedestrianCrossing | 108 | 94 | 2 | 6 | 6 | 88.88889 | 92.59259 | +3.70370 | True |
| PedestrianCrossingWarning | 112 | 109 | 0 | 1 | 2 | 97.32143 | 98.21429 | +0.89286 | True |
| ChildrenCrossing | 108 | 105 | 1 | 1 | 1 | 98.14815 | 98.14815 | +0.00000 | True |
| RoadHump | 113 | 113 | 0 | 0 | 0 | 100.00000 | 100.00000 | +0.00000 | False |

Largest practical gains NoUTurn +6.03 pp, PedestrianCrossing +3.70, NoHorn +3.51, NoStopping +1.63, NoEntry +.88. Weakest E04 Stop 71/116 TP =61.21% (45 FN incl 40 common misses), NoParking81/108=75.0% (27 FN incl25 common), TrafficLightsAhead87/113=76.99% (26 FN incl21), KeepRight91/118=77.12% (27 FN incl23). Total 125/192 FN (65.10%) from four. Compare fixed threshold not official per-class recall.

### Size analysis at common 800 input
| Shorter projected side px | GT | Both detected | E02 only | E04 only | Both missed | E02 recall % | E04 recall % | E04 FN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <16 | 339 | 213 | 13 | 9 | 104 | 66.666667 | 65.486726 | 117 |
| 16–31 | 648 | 579 | 5 | 13 | 51 | 90.123457 | 91.358025 | 56 |
| 32–63 | 711 | 691 | 3 | 9 | 8 | 97.609001 | 98.452883 | 11 |
| 64–127 | 738 | 735 | 2 | 0 | 1 | 99.864499 | 99.593496 | 3 |
| ≥128 | 411 | 405 | 0 | 1 | 5 | 98.540146 | 98.783455 | 5 |

<16 px: 339 GT, 117 E04 FN (60.94% of 192 missed vs 11.9% of val GT), E04 recall65.49%; 16–<32 px: 648 GT, 56 FN. 173/192 (90.10%) E04 FN <32 px; 155/169 (91.72%) shared misses <32 px. ≥32: E04 TP1841/1860=98.98%, <32: 814/987=82.47%. Association strong; image-plane size threshold not physical distance and cannot guarantee individual success. Not monotonic for largest bins (e.g. occlusion or low confidence). Initial Stage4A examples case_006 KeepRight 2.9 px, case_040 2.5 px, case_036 Stop7.8, case_044 NoParking5.6. Large both misses case_050 PedestrianCrossing145.9 px and case_056 NoEntry159.5 px (E04 below confidence); don't reduce all errors to size. `paired_by_class_and_size.csv` supports detailed analysis.

### Diagnostic reasons (heuristic, ordered)
For unmatched GT: eligible above-confidence correct-class IoU≥.50 but already used => competing_match; below-conf same-class IoU≥.50 => below_confidence; wrong-class above-conf IoU≥.50 => wrong_class_overlap; correct-class above-conf IoU .10–<.50 => localization_overlap; wrong-class above-conf .10–<.50 => mixed_class_localization; otherwise no_matching_prediction (not necessarily no box at all). Choose strongest by IoU, then confidence. FP: duplicate if same-class IoU≥.50 to already matched GT; then wrong-class overlap; localization; mixed; else background_or_unlabelled. These labels are model/GT-match heuristics and not human-confirmed causes.
| Kind | Reason | E02 | E04 |
| --- | --- | --- | --- |
| FN | below_confidence | 72 | 86 |
| FN | localization_overlap | 5 | 7 |
| FN | mixed_class_localization | 5 | 3 |
| FN | no_matching_prediction | 107 | 90 |
| FN | wrong_class_overlap | 12 | 6 |
| FP | background_or_unlabelled | 40 | 61 |
| FP | duplicate | 4 | 2 |
| FP | localization_overlap | 13 | 14 |
| FP | mixed_class_localization | 2 | 0 |
| FP | wrong_class_overlap | 20 | 11 |

86/192 E04 FN below confidence (44.8%). 61 E04 background_or_unlabelled vs40 E02; +21 category events, but not all genuine model false positives (possibly correct unlabelled in-scope signs). FP wrong-class overlap reduced20→11, FN wrong-class12→6. Selected gallery cases025 (NoUTurn .828),042 (KeepRight .842) visually worth checking; no confirmed human verdict. Case052 predicted PedestrianCrossing .683; cannot infer truth from confidence. The user must assess.

## 4. Stage 4B — targeted manual review (CURRENT, NO results yet)
Purpose: distinguish actual errors, annotation ambiguity/missing annotations and visual difficulty on targeted examples. Stage4A gallery has 60 cases (16 both_missed,15 E04_FP_background_or_unlabelled,13 E04_regression,12 E04_recovery,3 E04_FP_localization_overlap,1 E04_FP_wrong_class_overlap). Only 31 priority required, rest optional. Gallery target set is deliberately selected, not random/representative. Stage4A visual_review.csv currently 60 rows with blank review_decision/observed_cause/notes. Tool `traffic_sign_stage4b_review.py` supplied; see PROJECT_STATUS for steps. Reads ZIP or extracted folder, verifies manifest and status, uses standard Python local HTTP bound 127.0.0.1:8765; no GPU, no external packages. User can pass path and --output, --port, --no-browser. It binds review state by SHA256(raw visual_review.csv + raw stage4a_summary.json), validates option and cause strings, uses atomic state/CSV writes. No original images or labels modified. The code was tested with all 120 image URLs and simulated saving 31 cases, export and restart persistence; JS syntax checked; interactive browser automation was unavailable. Simulated decisions were **test only**, not research data.
- Stage4B overlay: **magenta** is target; green detected GT; red missed GT; blue matched prediction; orange unmatched prediction. These differ from Stage2C editor colors. Category A `both_missed`: same magenta GT in both E02/E04; header `case_002 · Stop` tells expected ground truth class, not prediction. Verify physical object corresponds to class and box; identify visual difficulties; if too tiny/ambiguous, choose uncertain, do not guess. Category B `E04_FP_background_or_unlabelled`: focus on magenta predicted target in E04 (E02 for context). Class in header is predicted class; judge whether correct object/class and whether matching ground-truth annotation exists. Misaligned/duplicate vs true absent annotation distinct. No draw/copied boxes and no auto label edits.
| Case ID | Class | Category (A/B) | Stage4A details | Image filename |
| --- | --- | --- | --- | --- |
| case_002 | Stop | A | size=29.4 px; both_missed | orig22_0022_0412_1af2723ddb.jpg |
| case_004 | Stop | B | confidence=0.509 | orig7_0007_0277_de47fc868f.jpg |
| case_006 | KeepRight | A | size=2.9 px; both_missed | orig12_0012_0186_839f29397b.jpg |
| case_008 | KeepRight | B | confidence=0.258 | orig12_0012_0703_09c7cdfb27.jpg |
| case_010 | NoParking | A | size=18.3 px; both_missed | orig20_0020_0005_dfbbe43b9e.jpg |
| case_012 | NoParking | B | confidence=0.554 | orig0_0000_0112_365b509c31.jpg |
| case_014 | TrafficLightsAhead | A | size=12.4 px; both_missed | orig22_0022_0409_7ecd1f7570.jpg |
| case_016 | TrafficLightsAhead | B | confidence=0.304 | orig0_0000_0222_95b9050ad7.jpg |
| case_018 | PedestrianCrossing | A | size=23.9 px; both_missed | orig0_0000_0115_52eedc827c.jpg |
| case_020 | PedestrianCrossing | B | confidence=0.385 | orig0_0000_0668_8fa635997c.jpg |
| case_022 | NoUTurn | A | size=11.3 px; both_missed | orig12_0012_0259_59c65ad5c9.jpg |
| case_025 | NoUTurn | B | confidence=0.828 | orig12_0012_0428_4cf4c54d70.jpg |
| case_027 | NoEntry | A | size=20.7 px; both_missed | orig4_0004_0249_2e72cc3747.jpg |
| case_029 | NoEntry | B | confidence=0.309 | orig35_0035_0213_809a6efce4.jpg |
| case_031 | NoStopping | A | size=12.8 px; both_missed | orig8_0008_0443_c43c590bb9.jpg |
| case_034 | NoStopping | B | confidence=0.272 | orig8_0008_0533_dc9cb9bacc.jpg |
| case_036 | Stop | A | size=7.8 px; both_missed | orig22_0022_0516_c87ba055e7.jpg |
| case_038 | Stop | B | confidence=0.521 | orig25_0025_0192_e342b1f97b.jpg |
| case_040 | KeepRight | A | size=2.5 px; both_missed | orig12_0012_0183_ee1f5c943c.jpg |
| case_042 | KeepRight | B | confidence=0.842 | orig3_0003_0606_e52ed3f49f.jpg |
| case_044 | NoParking | A | size=5.6 px; both_missed | orig7_0007_0416_8ace1a1111.jpg |
| case_045 | NoParking | B | confidence=0.254 | orig8_0008_0493_d63f61ff36.jpg |
| case_047 | TrafficLightsAhead | A | size=24.3 px; both_missed | orig35_0035_0123_eb6744a5ff.jpg |
| case_050 | PedestrianCrossing | A | size=145.9 px; both_missed | orig0_0000_0629_bb95881f40.jpg |
| case_052 | PedestrianCrossing | B | confidence=0.683 | orig3_0003_0642_3617b0761e.jpg |
| case_053 | NoUTurn | A | size=7.6 px; both_missed | orig12_0012_0175_4328ad977f.jpg |
| case_055 | NoUTurn | B | confidence=0.443 | orig12_0012_0622_740415ea04.jpg |
| case_056 | NoEntry | A | size=159.5 px; both_missed | orig12_0012_0153_30e9a7f228.jpg |
| case_057 | NoEntry | B | confidence=0.322 | orig38_0038_0463_d92330991f.jpg |
| case_058 | NoStopping | A | size=15.3 px; both_missed | orig8_0008_0441_dbe94c8fc7.jpg |
| case_060 | NoStopping | B | confidence=0.514 | orig7_0007_0186_fea8ae5497.jpg |

### Exact saved decision values
| Category | Machine value | Human meaning |
| --- | --- | --- |
| A | valid_gt_model_miss | Correct ground-truth sign; model missed it |
| A | gt_wrong_class | Ground truth has wrong class |
| A | gt_bad_box | Ground-truth box incorrect / misplaced |
| A | gt_not_a_valid_sign | Ground truth not valid target sign |
| A/B | uncertain | Cannot confidently verify target/prediction |
| B | correct_unlabelled_sign | Correct sign and class; no matching ground-truth annotation |
| B | wrong_class | Real sign, predicted class wrong |
| B | background_false_positive | Not target traffic sign/background object |
| B | localization_error | Correct sign/class, poorly positioned predicted box |
| B | duplicate_prediction | Duplicate of already labelled/detected sign |
| Optional GT recovery/regression | valid_gt_detection_difference | Ground truth correct; detection difference genuine |

Optional semicolon-separated causes: small_distant, blur, lighting, occlusion, viewpoint, clutter, similar_sign, low_confidence, annotation_issue, box_alignment, no_obvious_cause, other (requires notes). Notes optional; only use actual visible evidence; automatic reasons displayed as hints. Save & next pending persists on disk, progress 31/31; export `stage4b_review_results.zip` in output folder/Downloads, return to assistant. Output directory stage4b_review_output with review_state.json, stage4b_visual_review.csv, stage4b_review_results.zip. ZIP contains stage4b_visual_review.csv all60 (blank entries unreviewed), stage4b_priority_review.csv 31, stage4b_summary.json, stage4b_decision_counts.csv, stage4b_cause_counts.csv, README.txt. 
- Review can be uncertain; this is legitimate completed assessment, not proof of bad label. No verified decisions yet. Analyze after receipt with denominator per category, affected classes, reviewed vs unreviewed, and multi-cause caveat. Any label issue evidence must preserve frozen eval sets and not automatically revise metric totals. If changing evaluation benchmark later, make a distinct audited version and re-evaluate all models; test cannot be tuned. 
- Once complete, Stage 4C comparison of inference resolution and feasibility of E05, details PROJECT_STATUS/METHODOLOGY. User previously limited Colab compute, so local diagnostics first.
