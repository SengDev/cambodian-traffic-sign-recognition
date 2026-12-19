# Experiment log — exact training identities and validation evidence
**Handover snapshot:** 2026-12-19 (Asia/Phnom_Penh). All training results are preliminary validation results unless explicitly stated. Evidence tags: **Verified** = read from an available original artifact or computed from its rows; **Reported** = documented in earlier reports/conversation, not independently re-run; **Hypothesis** = plausible explanation; **Recommendation** = proposed, not executed; **Unknown** = missing evidence. See [ARTIFACT_REGISTRY.md](ARTIFACT_REGISTRY.md) for provenance and hashes.

## 1. Planned / completed design
| ID | Exact run directory name | Dataset | Architecture/Input | Initialization | Status |
| --- | --- | --- | --- | --- | --- |
| E01 | v2_1_E01_yolov8n_640 | V2.1 FINAL | YOLOv8n 640×640 | yolov8n.pt | Completed / early stop epoch 90 |
| E02 (Baseline 02) | v2_1_E02_yolov8n_800 | V2.1 FINAL | YOLOv8n 800×800 | yolov8n.pt | Completed epoch 100; selected baseline |
| E03 | v2_1_E03_yolov8s_800 | V2.1 FINAL | YOLOv8s 800×800 | yolov8s.pt; resumed last.pt | Completed / early stop epoch 86; highest original mAP |
| No assigned ID | Not completed | V2.1 intended | YOLOv8s 640×640 | unknown | Uncompleted comparison; no metrics |
| E04 | v2_2_E04_yolov8n_800 | V2.2 FINAL | YOLOv8n 800×800 | fresh yolov8n.pt NOT E02 weights | Completed epoch 100; current leading lightweight candidate |
| E05 | Not assigned run name | TBD | TBD | TBD | Pending/conditional; not run |

E01→E02 intended input size only. E02→E03 intended model size only, but resume/hardware/effective optimizer differences confound strict causal comparison. E02→E04 intended training annotation additions alone; recorded protocol comparison empty differences after excluding data/path/name, initialization name same but E02 pretrained file hash unknown. Single runs, not significance tests. No test inference. User explicitly corrected first E03 upload; do not use it.

## 2. Official standalone validation metrics (fractions, source precision retained)
| Experiment | Precision | Recall | mAP@50 | mAP@50–95 | F1 from mean P/R (derived or exported) |
| --- | --- | --- | --- | --- | --- |
| E01_yolov8n_640 | 0.9823450334737214 | 0.9118690240715638 | 0.946874548326289 | 0.7348791092098692 | 0.9457959657801924 |
| E02_yolov8n_800 | 0.9729575571419702 | 0.9294014274903892 | 0.9540941408492739 | 0.7435302557042589 | 0.9506808649683577 |
| E03_yolov8s_800 | 0.9850876572100007 | 0.9243561826610482 | 0.9581010289568921 | 0.7513745572956776 | 0.9537561120065677 |
| E02 same-protocol re-evaluation | 0.9729479738759647 | 0.9294126827790601 | 0.954308632127415 | 0.743501326718644 | 0.9506821784198537 |
| E04 | 0.9772864062385722 | 0.9264542568937216 | 0.9572712485667239 | 0.7477613341458549 | 0.9511916920179518 |

Source E03 `e01_e02_e03_validation_metrics.csv` cross-check with E01/E02/E03 val_metrics_summary.json; E04 `comparison/e02_vs_e04_validation_metrics.csv`. F1 for E01–03 computed from P/R (not average per-class F1 or peak plotted F1). Multiply fractions by 100 for percentages. E03 highest original mAP (75.1375% AP50–95), E02 highest original recall (92.94%), E04 leads only among matched lightweight candidate models; E03 still slightly higher mAP than E04 but evaluated separately. E01→E02 recall +1.7532 pp and AP50–95 +0.8651 pp; E02→E03 mAP50–95 +0.7844 pp, recall −0.5045 pp. No single model best under all criteria.

### Training log (not standalone validation)
| ID | Completed rows/epochs | Epoch 1 AP50–95 | Peak epoch | Peak logged AP50–95 | Last logged AP50–95 |
| --- | --- | --- | --- | --- | --- |
| E01 | 90 | 0.56716 | 60 | 0.73428 | 0.73105 |
| E02 | 100 | 0.56591 | 74 | 0.74336 | 0.74132 |
| E03 | 86 | 0.63311 | 56 | 0.74905 | 0.74256 |
| E04 | 100 | 0.57152 | 76 | 0.74734 | 0.74341 |

Training target always 100 epochs; E01 and E03 ended 30 epochs after logged peak (consistent with patience=30). E02 and E04 completed full 100. Standalone checkpoint validation can differ from logged peaks; don't mix. Loss decreases with flattening validation gains suggests saturation or possible mild overfit; not proof. Artifacts: results.csv/results.png, BoxPR_curve.png, BoxP_curve.png, BoxR_curve.png, BoxF1_curve.png, confusion_matrix.png & confusion_matrix_normalized.png, validation batch examples, labels plots when present. E02 official F1 curve rounded max ≈0.95 at conf .298; E04 official plotted optimum around .395; Stage4A grid optimum different estimator. E01 archive has standalone summary but not E01 per-class AP export; E03 comparison supplies per-class AP50–95.

## 3. Training settings
Exact recorded E02 args.yaml (also E04 values, except dataset path, experiment and project/save_dir; source E04 control/e02_original_args.yaml). Explicit parameters include optimizer auto (actual effective optimizer not established from this arg alone), seed42 deterministic true, batch16, device 0, workers2, amp true, pretrained true, 100 epochs, patience30, save_period10, mosaic1 close_mosaic10; directional flips disabled. Full effective exported record:

```yaml
task: detect
mode: train
model: yolov8n.pt
data: /content/dataset_v2_1_work/cambodia_dataset_v2_1_FINAL/data_colab.yaml
epochs: 100
time: null
patience: 30
batch: 16
imgsz: 800
save: true
save_period: 10
cache: false
device: "0"
workers: 2
project: /content/drive/MyDrive/datasets/cambodia_yolo_training/v2_1_results
name: v2_1_E02_yolov8n_800
exist_ok: false
pretrained: true
cls_remap: true
optimizer: auto
verbose: true
seed: 42
deterministic: true
single_cls: false
rect: false
cos_lr: false
close_mosaic: 10
resume: false
amp: true
fraction: 1.0
profile: false
freeze: null
multi_scale: 0.0
compile: false
channels_last: null
overlap_mask: true
mask_ratio: 4
dropout: 0.0
val: true
split: val
save_json: false
conf: null
iou: null
max_det: 300
quantize: null
dnn: false
plots: true
nms: null
tile: false
tile_overlap: 0.2
source: null
vid_stride: 1
stream_buffer: false
visualize: false
augment: false
agnostic_nms: false
classes: null
retina_masks: false
embed: null
show: false
save_frames: false
save_txt: false
save_conf: false
save_crop: false
show_labels: true
show_conf: true
show_boxes: true
line_width: null
format: torchscript
optimize: false
dynamic: false
simplify: true
opset: null
workspace: null
lr0: 0.01
lrf: 0.01
momentum: 0.937
weight_decay: 0.0005
warmup_epochs: 3.0
warmup_momentum: 0.8
warmup_bias_lr: 0.1
distill_model: null
dis: 6.0
box: 7.5
cls: 0.5
cls_pw: 0.0
dfl: 1.5
pose: 12.0
kobj: 1.0
rle: 1.0
angle: 1.0
dlog: 1.0
dgrad: 0.5
dlam: 1.0
nbs: 64
hsv_h: 0.015
hsv_s: 0.7
hsv_v: 0.4
degrees: 0.0
translate: 0.1
scale: 0.5
shear: 0.0
perspective: 0.0
flipud: 0.0
fliplr: 0.0
bgr: 0.0
mosaic: 1.0
mixup: 0.0
cutmix: 0.0
copy_paste: 0.0
copy_paste_mode: flip
auto_augment: randaugment
erasing: 0.4
cfg: null
tracker: tracktrack.yaml
save_dir: /content/drive/MyDrive/datasets/cambodia_yolo_training/v2_1_results/v2_1_E02_yolov8n_800
```

E01 same args except imgsz=640 and name/save_dir v2_1_E01_yolov8n_640. E03 original setup intended same explicit arguments as E02 except model=yolov8s.pt and run folder; final resumed `args.yaml` records model and resume as its weights/last.pt, optimizer MuSGD and warmup_bias_lr 0.0 rather than E02 0.1. Setup GPU Tesla T4, evaluation profile NVIDIA L4. Do not claim identical effective optimizers or hardware, or reliable total elapsed E03 time across resume. E02 setup compared E01 args, differences empty excluding intended changes. E02/03 setup ultralytics8.4.227, torch2.14.1+cu130; E03 Python3.13.16, E04 Python3.13.18. E01 device 0 but actual GPU unspecified in model profile.

### Architecture size and validation timing
| ID | Parameters | Reported checkpoint size | Inference ms/image | GPU (reported) |
| --- | --- | --- | --- | --- |
| E01 | 3143835 | 6.2 MB | 2.659384145721105 | unspecified |
| E02 | 3143835 | 6.215 MB | 2.1584574841911452 | NVIDIA L4 |
| E03 | 11145275 | 21.491 MB | 4.961640286424529 | NVIDIA L4 profile; T4 setup |
| E02 same-protocol | 3143835 | 6.215005874633789 MiB | 1.9973511175728569 | NVIDIA L4 |
| E04 | 3143835 | 6.215005874633789 MiB | 2.0127840690021563 | NVIDIA L4 |

Original profile labels sizes MB, E04 profile uses MiB; exact bytes E02 6,516,906, E01 6,499,050, E03 22,534,634 recorded by V2.1 diagnostics. Timing is validator-specific, NOT a controlled device benchmark. E02 ~72% fewer params and ~71% smaller checkpoint than E03. No latency/energy guarantee.

## 4. E04 control and evaluation (2026-12-17)
Notebook `Cambodia_Traffic_Sign_V2_2_E04_Training_Colab.ipynb`, sections 1–7. Ground-truth train additions only, V2.2 SHA ad1c2a864b98dd211b7b6b52a8f8a80fc402f815be0048c750eeb10bbb44e2af; original E02 setup settings embedded/frozen. E04 initialized from pretrained yolov8n.pt (SHA f59b3d833e2ff32e194b5bb8e08d211dc7c5bdf144b90d2c8412c47ccfc83b36); E02 initial hash missing, exact byte identity cannot be proven. No E02 weight fine-tuning. E04 runtime NVIDIA L4 22.03 GiB, torch2.14.1+cu130 CUDA13.0, ultralytics8.4.227, python3.13.18; 100 epochs, no resume. Completion UTC 2026-12-17T16:48:44.477940+00:00. best.pt SHA 3ba39a98c7023edf532bedc01c88cc719b7c9271dfbe88f34aa115e08862c23c; last.pt SHA a8eee17d348c26a227bd89ace92e2d2b369ab5c7399d591542ba3d31757c7856. E02 best SHA b49f210879f003cbab51226f4302b4ac2876af674b69f597ae71cdf1177d065c.
- Active Drive run `/content/drive/MyDrive/datasets/cambodia_yolo_training/v2_2_results/v2_2_E04_yolov8n_800`; control dir `.../v2_2_results/v2_2_E04_yolov8n_800_control`. The review ZIP exports the control metadata within run root/control, no weights.
- Verify extracted zip counts/hash and all annotations, data.yaml names; control locks setup, saved recovery checkpoint, auto action only fresh or verified resume, reject incompatible run. Section 5 long training; 6 verify protocol and standalone validation, 7 export. User ran 1–7 successfully. E02 same original best.pt re-evaluated with E04 on same V2.2 unchanged validation split, same runtime with `imgsz=800,batch=16,device=0,workers=2,split='val',conf=0.001,iou=0.7,max_det=300,plots=True,verbose=True`. The low conf here is validation prediction floor, not chosen deployment threshold.
| Metric | E02 original | E02 comparison | E04 | Change (percentage points) |
| --- | --- | --- | --- | --- |
| precision | 0.9729575571419702 | 0.9729479738759647 | 0.9772864062385722 | 0.4338432362607558 |
| recall | 0.9294014274903892 | 0.9294126827790601 | 0.9264542568937216 | -0.2958425885338456 |
| mAP50 | 0.9540941408492739 | 0.954308632127415 | 0.9572712485667239 | 0.29626164393088406 |
| mAP50_95 | 0.7435302557042589 | 0.743501326718644 | 0.7477613341458549 | 0.4260007427210888 |
| F1_from_mean_P_R | 0.9506808649683577 | 0.9506821784198537 | 0.9511916920179518 | 0.050951359809814356 |

Interpretation: modest improvement AP/precision (+.4260 pp AP50–95), official recall slightly lower (−.2958 pp) but identical local diagnostic threshold shows net +9 TP (see ERROR_ANALYSIS). Across 13 added-annotation classes mean AP50–95 delta +1.0481 pp, 10/13 improved; 12 unchanged classes mean -0.2479 pp, 5/12 improved. Association only; cannot establish causal change due to one run, pretrained checksum gap, class-specific training interactions; no significance reported.

## 5. Per-class standalone AP50–95 comparison (percent, six decimals; exact full precision in original CSV)
E01/E02/E03 original comparison export vs matched re-evaluation E02 and E04 from E04 comparison; no conflation.
| ID | Class | E01 | E02 orig | E03 | E02 matched | E04 | E04−matched E02 pp | Train added |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | NoParking | 66.391458 | 70.244814 | 75.140476 | 70.245090 | 73.726923 | +3.481833 | 13 |
| 1 | NoStopping | 71.680916 | 70.823017 | 72.049233 | 71.172076 | 72.593838 | +1.421762 | 4 |
| 2 | NoParkingOnEvenDays | 78.456340 | 79.279127 | 79.305814 | 79.211320 | 78.503786 | -0.707534 | 1 |
| 3 | NoParkingOnOddDays | 76.238001 | 76.525418 | 76.174284 | 76.532668 | 77.164699 | +0.632032 | 0 |
| 4 | NoEntry | 75.006831 | 72.091356 | 70.545012 | 72.089908 | 74.415445 | +2.325537 | 2 |
| 5 | NoLeftTurn | 81.398690 | 80.544759 | 81.891680 | 80.356847 | 81.394020 | +1.037173 | 2 |
| 6 | NoRightTurn | 78.082161 | 78.249528 | 79.625660 | 78.254625 | 76.668705 | -1.585920 | 0 |
| 7 | NoUTurn | 57.271850 | 57.762439 | 60.169201 | 57.764233 | 59.472784 | +1.708551 | 13 |
| 8 | OneWayStreet | 80.002835 | 80.224013 | 79.650321 | 80.226637 | 80.320236 | +0.093599 | 0 |
| 9 | NoHorn | 72.960913 | 73.369306 | 75.127134 | 73.377313 | 74.420538 | +1.043225 | 1 |
| 10 | KeepRight | 53.412819 | 55.960847 | 57.045436 | 55.955449 | 56.726392 | +0.770943 | 10 |
| 11 | SpeedLimit20km_h | 93.615379 | 94.587865 | 93.772474 | 94.587865 | 93.741957 | -0.845908 | 0 |
| 12 | SpeedLimit30km_h | 75.190295 | 76.495798 | 75.911514 | 76.491150 | 75.750374 | -0.740776 | 0 |
| 13 | SpeedLimit40km_h | 77.220664 | 77.685972 | 77.751900 | 77.679547 | 75.989775 | -1.689772 | 0 |
| 14 | Stop | 50.769240 | 59.742437 | 59.007909 | 59.809785 | 59.122208 | -0.687577 | 5 |
| 15 | GiveWayAtIntersection | 70.710179 | 70.080434 | 70.451813 | 70.100237 | 70.993033 | +0.892796 | 0 |
| 16 | GiveWayAtRoundabout | 69.216013 | 67.813096 | 69.574300 | 67.819417 | 68.970821 | +1.151404 | 0 |
| 17 | CrossRoad | 75.813833 | 77.759607 | 78.438890 | 77.765808 | 77.728793 | -0.037015 | 2 |
| 18 | TrafficLightsAhead | 69.485533 | 71.558095 | 73.849182 | 71.558262 | 70.909132 | -0.649130 | 0 |
| 19 | RoundAboutAhead | 82.052986 | 83.110881 | 83.729175 | 83.028468 | 82.797652 | -0.230817 | 0 |
| 20 | PriorityIntersection | 81.695300 | 81.556363 | 81.677327 | 81.558406 | 82.362774 | +0.804369 | 0 |
| 21 | PedestrianCrossing | 63.413057 | 64.491334 | 65.909802 | 64.495068 | 65.473300 | +0.978231 | 6 |
| 22 | PedestrianCrossingWarning | 80.818132 | 81.087124 | 81.940214 | 81.082141 | 82.357306 | +1.275165 | 2 |
| 23 | ChildrenCrossing | 73.916793 | 74.658814 | 76.881448 | 74.468718 | 75.483689 | +1.014971 | 6 |
| 24 | RoadHump | 82.417064 | 83.123194 | 82.816195 | 83.122278 | 82.315155 | -0.807123 | 0 |


### E02 matched and E04 per-class P/R/AP50 (percent)
| ID | Class | E02 P | E04 P | E02 R | E04 R | E02 AP50 | E04 AP50 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | NoParking | 97.669805 | 94.296543 | 75.925926 | 76.545068 | 82.995882 | 87.727772 |
| 1 | NoStopping | 98.147629 | 99.422752 | 86.154487 | 85.365854 | 93.443491 | 96.145196 |
| 2 | NoParkingOnEvenDays | 99.057825 | 98.722366 | 100.000000 | 100.000000 | 100.000000 | 100.000000 |
| 3 | NoParkingOnOddDays | 96.907822 | 100.000000 | 100.000000 | 99.766986 | 99.974613 | 100.000000 |
| 4 | NoEntry | 95.950450 | 96.972468 | 83.874491 | 85.036671 | 87.931255 | 89.743070 |
| 5 | NoLeftTurn | 97.610531 | 95.784774 | 99.130435 | 99.130435 | 99.009901 | 99.009901 |
| 6 | NoRightTurn | 99.411612 | 98.516754 | 98.260870 | 99.130435 | 99.752504 | 99.001291 |
| 7 | NoUTurn | 93.328015 | 94.513164 | 84.411233 | 89.098909 | 91.064164 | 92.029365 |
| 8 | OneWayStreet | 98.664625 | 99.483119 | 100.000000 | 100.000000 | 100.000000 | 100.000000 |
| 9 | NoHorn | 98.196432 | 99.129906 | 95.519428 | 99.939236 | 99.053106 | 99.974171 |
| 10 | KeepRight | 90.667131 | 91.181014 | 79.661017 | 73.728814 | 80.931612 | 78.762062 |
| 11 | SpeedLimit20km_h | 99.379233 | 99.484093 | 100.000000 | 100.000000 | 100.000000 | 100.000000 |
| 12 | SpeedLimit30km_h | 98.365878 | 98.675459 | 100.000000 | 99.122807 | 100.000000 | 99.009901 |
| 13 | SpeedLimit40km_h | 94.517535 | 98.361828 | 100.000000 | 100.000000 | 99.958115 | 99.974613 |
| 14 | Stop | 98.600537 | 95.572034 | 60.740898 | 55.822375 | 74.036234 | 72.164560 |
| 15 | GiveWayAtIntersection | 99.590254 | 99.540467 | 100.000000 | 100.000000 | 100.000000 | 100.000000 |
| 16 | GiveWayAtRoundabout | 99.507017 | 99.616068 | 100.000000 | 100.000000 | 100.000000 | 100.000000 |
| 17 | CrossRoad | 96.581418 | 94.348612 | 96.491228 | 96.491228 | 96.692690 | 95.797450 |
| 18 | TrafficLightsAhead | 97.837882 | 98.869324 | 80.092545 | 77.385388 | 89.935103 | 90.569294 |
| 19 | RoundAboutAhead | 98.254244 | 99.048544 | 98.741857 | 99.122807 | 99.828765 | 99.825094 |
| 20 | PriorityIntersection | 99.377166 | 99.305916 | 98.275862 | 98.275862 | 98.019802 | 98.019802 |
| 21 | PedestrianCrossing | 97.059072 | 97.933670 | 91.674711 | 87.770064 | 94.685203 | 97.303082 |
| 22 | PedestrianCrossingWarning | 97.210687 | 98.212342 | 96.428571 | 98.106408 | 99.813738 | 99.752980 |
| 23 | ChildrenCrossing | 91.128215 | 97.414431 | 98.148148 | 96.296296 | 98.645401 | 98.368516 |
| 24 | RoadHump | 99.348920 | 98.810367 | 100.000000 | 100.000000 | 100.000000 | 100.000000 |

See `e02_per_class_metrics.csv` and `e03_per_class_metrics.csv` in original archives for earlier standalone precision/recall/AP50; all official results are from validator, not fixed threshold TP counts. No fabricated E01 per-class P/R.

## 6. Rejected, failed, pending
- Incorrect E03 result upload explicitly withdrawn; corrected archive is sole E03 record. E03 resumed after a disruption (reason/exact epochs not established); 86 completed, valid result, not failed. Full 2×2 factorial YOLOv8s 640 not completed. Do not assign invented E05 or E00; V1 baseline mentioned in preparation history, metrics/ID absent here. 
- E05 undefined and pending. Do not treat Stage2 augmentation previews or resolution analysis as training experiments. No evidence that 960/1024 inference improves detection yet. Stage4A attempted import version mismatch 8.4.230 vs pinned 8.4.227; fixed before successful result. Annotation patch initial 17 boxes superseded; not trained.
- Resources cost conscious. E04 not final; preserve E02 and E03 for tradeoffs. Deployment threshold/device and test metrics pending.

## 7. Exact per-class official decimals (machine-readable in cited source CSVs)

### E02 recorded baseline — `e02_per_class_metrics.csv`

| class_id | class_name | precision | recall | mAP50 | mAP50_95 |
| --- | --- | --- | --- | --- | --- |
| 0 | NoParking | 0.9766985776084383 | 0.7592592592592593 | 0.8299067527526415 | 0.70244813658137 |
| 1 | NoStopping | 0.9814770220458668 | 0.8615791331790135 | 0.9291693874752075 | 0.7082301678606735 |
| 2 | NoParkingOnEvenDays | 0.9905270787532878 | 1.0 | 1.0 | 0.7927912739530389 |
| 3 | NoParkingOnOddDays | 0.9690874205302814 | 1.0 | 0.9997461284589998 | 0.7652541764339902 |
| 4 | NoEntry | 0.9595020176951108 | 0.8386915391105437 | 0.8793125544983397 | 0.7209135630694877 |
| 5 | NoLeftTurn | 0.9761330062037163 | 0.991304347826087 | 0.9900990099009901 | 0.8054475889277517 |
| 6 | NoRightTurn | 0.9941166907004876 | 0.9826086956521739 | 0.9974681721231463 | 0.7824952836637512 |
| 7 | NoUTurn | 0.9332857379569154 | 0.8441875104550692 | 0.910641640264017 | 0.5776243902069476 |
| 8 | OneWayStreet | 0.9866436721460937 | 1.0 | 1.0 | 0.8022401298307503 |
| 9 | NoHorn | 0.9819642110998562 | 0.9551886733738785 | 0.9904402241179825 | 0.7336930560241357 |
| 10 | KeepRight | 0.9067119692872637 | 0.7966101694915254 | 0.8093301130231315 | 0.559608472459236 |
| 11 | SpeedLimit20km_h | 0.9937929388200489 | 1.0 | 1.0 | 0.9458786549085396 |
| 12 | SpeedLimit30km_h | 0.9836511141260844 | 1.0 | 1.0 | 0.7649579758099333 |
| 13 | SpeedLimit40km_h | 0.9451913913981481 | 1.0 | 0.9995811475135877 | 0.7768597233216316 |
| 14 | Stop | 0.9860042478162941 | 0.6073596106628905 | 0.7404513580483684 | 0.5974243709705787 |
| 15 | GiveWayAtIntersection | 0.9959064628372889 | 1.0 | 1.0 | 0.7008043382896525 |
| 16 | GiveWayAtRoundabout | 0.9950702953463618 | 1.0 | 1.0 | 0.6781309614980664 |
| 17 | CrossRoad | 0.9658411482802651 | 0.9649122807017544 | 0.9669269043102847 | 0.7775960702379245 |
| 18 | TrafficLightsAhead | 0.97837397208114 | 0.8007420580806772 | 0.8993510278870507 | 0.7155809514517227 |
| 19 | RoundAboutAhead | 0.9825421192377026 | 0.9873999263433416 | 0.9982876548524419 | 0.8311088084142355 |
| 20 | PriorityIntersection | 0.9937746396570261 | 0.9827586206896551 | 0.9801980198019802 | 0.8155636348811409 |
| 21 | PedestrianCrossing | 0.9709210824300204 | 0.9166666666666666 | 0.9468520292147689 | 0.6449133418332418 |
| 22 | PedestrianCrossingWarning | 0.9718965917910558 | 0.9642857142857143 | 0.9981373845886612 | 0.8108712395737191 |
| 23 | ChildrenCrossing | 0.911332970386358 | 0.9814814814814815 | 0.9864540124002477 | 0.7465881425355169 |
| 24 | RoadHump | 0.9934925503141399 | 1.0 | 1.0 | 0.8312319398694396 |

### E03 original — `e03_per_class_metrics.csv`

| class_id | class_name | precision | recall | mAP50 | mAP50_95 |
| --- | --- | --- | --- | --- | --- |
| 0 | NoParking | 1.0 | 0.785622794949732 | 0.8837211914909011 | 0.7514047611799801 |
| 1 | NoStopping | 0.9815301912924904 | 0.8641195605495834 | 0.9464299880827862 | 0.7204923264384012 |
| 2 | NoParkingOnEvenDays | 0.9875435172357221 | 1.0 | 1.0 | 0.7930581353724477 |
| 3 | NoParkingOnOddDays | 0.9960138600771482 | 0.9912280701754386 | 0.9995049504950495 | 0.7617428421685848 |
| 4 | NoEntry | 0.9788289765064 | 0.8183307973546542 | 0.8404447235400366 | 0.7054501213919641 |
| 5 | NoLeftTurn | 0.9895868396493815 | 0.991304347826087 | 0.9900990099009901 | 0.8189167975155632 |
| 6 | NoRightTurn | 0.9958350905146949 | 0.991304347826087 | 0.9998307523059997 | 0.7962566007530795 |
| 7 | NoUTurn | 0.9698355088699213 | 0.831527407506382 | 0.929360682900846 | 0.6016920084719424 |
| 8 | OneWayStreet | 0.9958578078609381 | 1.0 | 1.0 | 0.7965032105025933 |
| 9 | NoHorn | 0.9911605849204373 | 0.9836022363602952 | 0.9954369349978479 | 0.7512713383891036 |
| 10 | KeepRight | 0.947670222034543 | 0.788135593220339 | 0.8172107533472951 | 0.5704543644232045 |
| 11 | SpeedLimit20km_h | 0.9946818527008348 | 1.0 | 1.0 | 0.9377247429061126 |
| 12 | SpeedLimit30km_h | 0.9768114131313279 | 0.9912280701754386 | 0.9900990099009901 | 0.7591151353028928 |
| 13 | SpeedLimit40km_h | 0.9425421723652466 | 1.0 | 0.9997461284589997 | 0.777518998817071 |
| 14 | Stop | 0.9836891137531789 | 0.5199330018493328 | 0.7273886257489552 | 0.5900790937685099 |
| 15 | GiveWayAtIntersection | 0.9962264079804743 | 1.0 | 1.0 | 0.7045181344691746 |
| 16 | GiveWayAtRoundabout | 0.9967140481896054 | 1.0 | 1.0 | 0.6957429967087242 |
| 17 | CrossRoad | 0.9581824849954422 | 0.9649122807017544 | 0.9768635692320584 | 0.7843888989731893 |
| 18 | TrafficLightsAhead | 1.0 | 0.8188540010638673 | 0.9185378843615377 | 0.7384918175426766 |
| 19 | RoundAboutAhead | 0.9946416096356032 | 0.9824561403508771 | 0.9990122593596055 | 0.8372917475297678 |
| 20 | PriorityIntersection | 0.9947475863504744 | 0.9827586206896551 | 0.9801980198019802 | 0.8167732709255098 |
| 21 | PedestrianCrossing | 0.9894928367846111 | 0.8719876988486438 | 0.971328565124394 | 0.6590980198514311 |
| 22 | PedestrianCrossingWarning | 0.9793484882404856 | 0.9464285714285714 | 0.9974886924737915 | 0.819402141747984 |
| 23 | ChildrenCrossing | 0.9906886873286728 | 0.9851710256494686 | 0.98982398239824 | 0.7688144787385258 |
| 24 | RoadHump | 0.9955621298323827 | 1.0 | 1.0 | 0.8281619485035041 |

### E02 re-evaluation and E04 — `comparison/e02_vs_e04_per_class_comparison.csv`

| class_id | class_name | E02_precision | E04_precision | E02_recall | E04_recall | E02_mAP50 | E04_mAP50 | E02_mAP50_95 | E04_mAP50_95 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | NoParking | 0.9766980481922124 | 0.942965434904347 | 0.7592592592592593 | 0.765450684495705 | 0.8299588219989747 | 0.877277723832552 | 0.7024509018868873 | 0.7372692286893396 |
| 1 | NoStopping | 0.9814762927190008 | 0.994227519446502 | 0.8615448726047705 | 0.8536585365853658 | 0.9344349140278627 | 0.9614519647451936 | 0.7117207602478135 | 0.7259383789737914 |
| 2 | NoParkingOnEvenDays | 0.9905782512446833 | 0.9872236621014943 | 1.0 | 1.0 | 1.0 | 1.0 | 0.7921132040123512 | 0.7850378631442939 |
| 3 | NoParkingOnOddDays | 0.9690782153009609 | 1.0 | 1.0 | 0.9976698562304375 | 0.9997461284589998 | 1.0 | 0.765326676905007 | 0.7716469936886319 |
| 4 | NoEntry | 0.9595045041210399 | 0.9697246781162868 | 0.8387449092529422 | 0.8503667060508544 | 0.8793125544983397 | 0.8974306973012433 | 0.7208990787235917 | 0.7441544494381087 |
| 5 | NoLeftTurn | 0.9761053057239722 | 0.957847736676074 | 0.991304347826087 | 0.991304347826087 | 0.9900990099009901 | 0.9900990099009901 | 0.8035684679919365 | 0.813940198128204 |
| 6 | NoRightTurn | 0.9941161233723476 | 0.9851675401640061 | 0.9826086956521739 | 0.991304347826087 | 0.9975250402612637 | 0.9900129143349118 | 0.7825462467333936 | 0.7666870468309442 |
| 7 | NoUTurn | 0.9332801477826022 | 0.9451316438186502 | 0.8441123322487878 | 0.8909890939448503 | 0.910641640264017 | 0.9202936542859042 | 0.5776423299911595 | 0.5947278390899599 |
| 8 | OneWayStreet | 0.9866462514737595 | 0.9948311870712201 | 1.0 | 1.0 | 1.0 | 1.0 | 0.802266368520592 | 0.8032023627133713 |
| 9 | NoHorn | 0.981964315788968 | 0.9912990640335954 | 0.9551942797513145 | 0.999392363863459 | 0.9905310588895331 | 0.999741713301765 | 0.7337731303775814 | 0.744205381417723 |
| 10 | KeepRight | 0.9066713091822927 | 0.91181013786526 | 0.7966101694915254 | 0.7372881355932204 | 0.8093161183281046 | 0.7876206161059027 | 0.5595544925615205 | 0.5672639180072181 |
| 11 | SpeedLimit20km_h | 0.9937923277834487 | 0.994840933056104 | 1.0 | 1.0 | 1.0 | 1.0 | 0.9458786549085396 | 0.937419572689562 |
| 12 | SpeedLimit30km_h | 0.9836587828576192 | 0.986754589050588 | 1.0 | 0.9912280701754386 | 1.0 | 0.9900990099009901 | 0.7649115041193366 | 0.7575037435548139 |
| 13 | SpeedLimit40km_h | 0.9451753526564854 | 0.9836182827925598 | 1.0 | 1.0 | 0.9995811475135877 | 0.9997461284589997 | 0.7767954695979566 | 0.7598977545318195 |
| 14 | Stop | 0.9860053680170742 | 0.9557203392790055 | 0.6074089767524389 | 0.5582237521699678 | 0.7403623359882676 | 0.7216456015106103 | 0.5980978487716911 | 0.5912220750592407 |
| 15 | GiveWayAtIntersection | 0.995902544771922 | 0.9954046703962651 | 1.0 | 1.0 | 1.0 | 1.0 | 0.7010023718008873 | 0.7099303327418995 |
| 16 | GiveWayAtRoundabout | 0.9950701668863606 | 0.9961606772676699 | 1.0 | 1.0 | 1.0 | 1.0 | 0.6781941684150574 | 0.6897082065634386 |
| 17 | CrossRoad | 0.9658141770433938 | 0.9434861229184103 | 0.9649122807017544 | 0.9649122807017544 | 0.9669269043102847 | 0.9579744960221704 | 0.777658079067524 | 0.7772879311224725 |
| 18 | TrafficLightsAhead | 0.9783788162988571 | 0.9886932441366074 | 0.8009254524469985 | 0.7738538767956561 | 0.8993510278870507 | 0.9056929437297518 | 0.7155826194082758 | 0.7090913167969023 |
| 19 | RoundAboutAhead | 0.9825424434389324 | 0.9904854434809607 | 0.9874185679140525 | 0.9912280701754386 | 0.9982876548524419 | 0.9982509391930358 | 0.8302846826252704 | 0.827976517125349 |
| 20 | PriorityIntersection | 0.9937716643866717 | 0.9930591582607438 | 0.9827586206896551 | 0.9827586206896551 | 0.9801980198019802 | 0.9801980198019802 | 0.8155840565534647 | 0.8236277415559338 |
| 21 | PedestrianCrossing | 0.9705907161007123 | 0.9793366985792649 | 0.9167471091175423 | 0.8777006350468277 | 0.9468520292147689 | 0.9730308185471431 | 0.6449506825636517 | 0.6547329955559075 |
| 22 | PedestrianCrossingWarning | 0.9721068728200725 | 0.9821234197386484 | 0.9642857142857143 | 0.98106408120927 | 0.9981373845886612 | 0.9975298012676523 | 0.8108214131625067 | 0.8235730603066266 |
| 23 | ChildrenCrossing | 0.9112821483116696 | 0.9741443073975734 | 0.9814814814814815 | 0.9629629629629629 | 0.9864540124002477 | 0.9836851619273016 | 0.7446871782534406 | 0.7548368910855017 |
| 24 | RoadHump | 0.9934892006240591 | 0.988103665412468 | 1.0 | 1.0 | 1.0 | 1.0 | 0.8312227807666652 | 0.8231515548353172 |

Exact E01 per-class AP50–95 available from comparison export (E01 standalone per-class AP/P/R unavailable):
| ID | Class | E01 mAP50_95 |
| --- | --- | --- |
| 0 | NoParking | 0.6639145793200893 |
| 1 | NoStopping | 0.7168091591526256 |
| 2 | NoParkingOnEvenDays | 0.7845634029511478 |
| 3 | NoParkingOnOddDays | 0.7623800055842438 |
| 4 | NoEntry | 0.7500683061999251 |
| 5 | NoLeftTurn | 0.8139868991585913 |
| 6 | NoRightTurn | 0.7808216060800528 |
| 7 | NoUTurn | 0.5727185028295521 |
| 8 | OneWayStreet | 0.8000283547314492 |
| 9 | NoHorn | 0.729609127908165 |
| 10 | KeepRight | 0.534128190704828 |
| 11 | SpeedLimit20km_h | 0.9361537916386886 |
| 12 | SpeedLimit30km_h | 0.7519029456827492 |
| 13 | SpeedLimit40km_h | 0.7722066437279611 |
| 14 | Stop | 0.5076924000383471 |
| 15 | GiveWayAtIntersection | 0.7071017918746321 |
| 16 | GiveWayAtRoundabout | 0.6921601263360289 |
| 17 | CrossRoad | 0.7581383284721002 |
| 18 | TrafficLightsAhead | 0.694855326205918 |
| 19 | RoundAboutAhead | 0.8205298639911339 |
| 20 | PriorityIntersection | 0.8169530018378675 |
| 21 | PedestrianCrossing | 0.634130567945953 |
| 22 | PedestrianCrossingWarning | 0.808181316263917 |
| 23 | ChildrenCrossing | 0.739167934642392 |
| 24 | RoadHump | 0.824170643279156 |
