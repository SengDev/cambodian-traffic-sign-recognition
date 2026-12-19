# Dataset report — original 42 classes through V2.2 FINAL
**Handover snapshot:** 2026-12-19 (Asia/Phnom_Penh). All training results are preliminary validation results unless explicitly stated. Evidence tags: **Verified** = read from an available original artifact or computed from its rows; **Reported** = documented in earlier reports/conversation, not independently re-run; **Hypothesis** = plausible explanation; **Recommendation** = proposed, not executed; **Unknown** = missing evidence. See [ARTIFACT_REGISTRY.md](ARTIFACT_REGISTRY.md) for provenance and hashes.

## 1. Source and exact taxonomy
**Verified** original local audit of `/Users/mac/Documents/Master class/Thesis_projects_document/Cam_traffic_sign_11_09` reported 31,703 readable images in 43 candidate folders. There are exactly 42 numbered sign folders (Image/0–41) totaling 31,667 and a separate Meta folder of 36 images; exclude Meta from sign-class/image counts. The first audit summary had zero resolved mapping entries; subsequently user supplied `classes_map(1).txt`. Exact-name join to final data.yaml yields 18,858 original image files for selected 25 classes (59.52% of classes), 12,809 for 17 excluded. These are image files, not YOLO instances. Original resolutions: 960×1280 17,341; 720×960 9,522; 540×960 2,605; 720×1280 1,104; 768×1024 750 (includes Meta in inventory; not all signs). Original per-class counts 711–781. URL and limits in PROJECT_CONTEXT.

| Original ID | Original class name | Original image files | Current YOLO ID (or excluded) |
| --- | --- | --- | --- |
| 0 | PedestrianCrossing | 711 | 21 |
| 1 | NoLeftTurn | 766 | 5 |
| 2 | NoRightTurn | 770 | 6 |
| 3 | NoUTurn | 763 | 7 |
| 4 | NoEntry | 728 | 4 |
| 5 | SpeedLimit20km_h | 744 | 11 |
| 6 | NoParkingOnEvenDays | 762 | 2 |
| 7 | NoParking | 761 | 0 |
| 8 | NoStopping | 762 | 1 |
| 9 | NoOvertaking | 733 | Excluded |
| 10 | SpeedLimit40km_h | 768 | 13 |
| 11 | SpeedLimit90km_h | 770 | Excluded |
| 12 | KeepRight | 742 | 10 |
| 13 | SpeedLimit60km_h | 764 | Excluded |
| 14 | NoParkingOnOddDays | 759 | 3 |
| 15 | TurnRightAhead | 756 | Excluded |
| 16 | CurveToTheLeft | 755 | Excluded |
| 17 | RoadHump | 749 | 24 |
| 18 | RailwayCrossingWithoutGates | 745 | Excluded |
| 19 | OneWayStreet | 756 | 8 |
| 20 | NoHorn | 759 | 9 |
| 21 | SlowDown | 761 | Excluded |
| 22 | Stop | 771 | 14 |
| 23 | GiveWayAtRoundabout | 755 | 16 |
| 24 | PriorityIntersection | 769 | 20 |
| 25 | GiveWayAtIntersection | 759 | 15 |
| 26 | RoadJunctionOnTheLeft | 718 | Excluded |
| 27 | RoadJunctionOnTheRight | 758 | Excluded |
| 28 | StaggeredJunctionRightTurnFirst | 781 | Excluded |
| 29 | StaggeredJunctionLeftTurnFirst | 747 | Excluded |
| 30 | RoadNarrowsOnTheBothSides | 757 | Excluded |
| 31 | RoadNarrowsOnTheRight | 758 | Excluded |
| 32 | RoadNarrowsOnTheLeft | 745 | Excluded |
| 33 | ChildrenCrossing | 715 | 23 |
| 34 | PedestrianCrossingWarning | 750 | 22 |
| 35 | TrafficLightsAhead | 752 | 18 |
| 36 | NoTrucks | 752 | Excluded |
| 37 | OtherDanger | 754 | Excluded |
| 38 | CrossRoad | 766 | 17 |
| 39 | SpeedLimit30km_h | 761 | 12 |
| 40 | CurveToTheRight | 755 | Excluded |
| 41 | RoundAboutAhead | 760 | 19 |


### Final mapping, training changes, all 25 class characteristics
**Exact class order is immutable for V2/V2.1/V2.2/E01–E04.** The original numerical IDs in filenames (e.g. orig22 = original Stop, final ID 14; orig0 = original PedestrianCrossing, final ID 21) are not final labels. No automatic flip/remapping of target meanings. Train/val/test counts below are annotation instances; train V2.1 exactly one per image; V2.2 may have more than one. Val and test counts identical in both versions. Original-image small size = box area fraction <0.001 (0.1%). Median widths/heights are original image pixels, not model input. Percentages derived from V2.1 characteristics; no V2.2 size inventory beyond patch.
| Final ID | Class | Original ID | V2.1 train | V2.2 train | Added | Val | Test | V2.1 train small % | Val small % | Train median box W×H px |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | NoParking | 7 | 501 | 514 | 13 | 108 | 108 | 34.33 | 37.96 | 36.94×38.54 |
| 1 | NoStopping | 8 | 568 | 572 | 4 | 123 | 123 | 17.08 | 27.64 | 80.68×80.45 |
| 2 | NoParkingOnEvenDays | 6 | 531 | 532 | 1 | 115 | 115 | 2.64 | 0.00 | 145.94×149.29 |
| 3 | NoParkingOnOddDays | 14 | 530 | 530 | 0 | 114 | 114 | 2.83 | 2.63 | 119.52×121.67 |
| 4 | NoEntry | 4 | 522 | 524 | 2 | 113 | 113 | 7.66 | 29.20 | 68.78×75.61 |
| 5 | NoLeftTurn | 1 | 535 | 537 | 2 | 115 | 115 | 17.01 | 12.17 | 48.52×48.51 |
| 6 | NoRightTurn | 2 | 535 | 535 | 0 | 115 | 115 | 9.16 | 9.57 | 70.32×71.45 |
| 7 | NoUTurn | 3 | 540 | 553 | 13 | 116 | 116 | 12.04 | 21.55 | 52.28×55.48 |
| 8 | OneWayStreet | 19 | 526 | 526 | 0 | 114 | 114 | 0.00 | 0.00 | 217.16×215.57 |
| 9 | NoHorn | 20 | 526 | 527 | 1 | 114 | 114 | 20.72 | 21.93 | 52.29×61.12 |
| 10 | KeepRight | 12 | 548 | 558 | 10 | 118 | 118 | 29.01 | 48.31 | 37.84×42.28 |
| 11 | SpeedLimit20km_h | 5 | 513 | 513 | 0 | 110 | 110 | 0.00 | 0.00 | 221.55×220.37 |
| 12 | SpeedLimit30km_h | 39 | 531 | 531 | 0 | 114 | 114 | 17.33 | 9.65 | 80.22×78.84 |
| 13 | SpeedLimit40km_h | 10 | 536 | 536 | 0 | 116 | 116 | 13.81 | 17.24 | 60.11×56.65 |
| 14 | Stop | 22 | 536 | 541 | 5 | 116 | 116 | 10.63 | 63.79 | 32.90×33.23 |
| 15 | GiveWayAtIntersection | 25 | 529 | 529 | 0 | 114 | 114 | 0.00 | 0.00 | 189.55×169.09 |
| 16 | GiveWayAtRoundabout | 23 | 526 | 526 | 0 | 114 | 114 | 0.00 | 0.00 | 200.08×178.09 |
| 17 | CrossRoad | 38 | 528 | 530 | 2 | 114 | 114 | 22.54 | 23.68 | 45.83×46.41 |
| 18 | TrafficLightsAhead | 35 | 524 | 524 | 0 | 113 | 113 | 15.65 | 32.74 | 106.22×102.54 |
| 19 | RoundAboutAhead | 41 | 531 | 531 | 0 | 114 | 114 | 16.01 | 12.28 | 90.89×88.10 |
| 20 | PriorityIntersection | 24 | 539 | 539 | 0 | 116 | 116 | 14.84 | 19.83 | 50.94×50.60 |
| 21 | PedestrianCrossing | 0 | 498 | 504 | 6 | 108 | 108 | 18.88 | 17.59 | 66.94×64.66 |
| 22 | PedestrianCrossingWarning | 34 | 521 | 523 | 2 | 112 | 112 | 9.79 | 16.96 | 89.21×90.05 |
| 23 | ChildrenCrossing | 33 | 499 | 505 | 6 | 108 | 108 | 23.65 | 23.15 | 53.97×53.48 |
| 24 | RoadHump | 17 | 521 | 521 | 0 | 113 | 113 | 2.50 | 3.54 | 84.30×93.57 |


Portable V2.2 `data.yaml` (source validation review):

```yaml
train: train/images
val: val/images
test: test/images
nc: 25
names:
  0: NoParking
  1: NoStopping
  2: NoParkingOnEvenDays
  3: NoParkingOnOddDays
  4: NoEntry
  5: NoLeftTurn
  6: NoRightTurn
  7: NoUTurn
  8: OneWayStreet
  9: NoHorn
  10: KeepRight
  11: SpeedLimit20km_h
  12: SpeedLimit30km_h
  13: SpeedLimit40km_h
  14: Stop
  15: GiveWayAtIntersection
  16: GiveWayAtRoundabout
  17: CrossRoad
  18: TrafficLightsAhead
  19: RoundAboutAhead
  20: PriorityIntersection
  21: PedestrianCrossing
  22: PedestrianCrossingWarning
  23: ChildrenCrossing
  24: RoadHump
```

## 2. Dataset version history
| Dataset/version | Images | Boxes | Train/val/test images | Notes |
| --- | --- | --- | --- | --- |
| Original annotated derivative (reported) | 31667 | 31734 | 22148/6318/3201 | 42 classes; 123 empty labels; 89 slight normalized boundary violations, earlier assessment rounding |
| Intermediate 24-class remap (reported) | 31667 processed | 18186 | not final | 13,548 excluded rows, 13,641 empty labels (123 source + 13,518 excluded-only images) |
| V1 final 25-class subset (reported) | 18777 | 18938 | 13144/2817/2816 | 25 classes, partially labelled and cross-split scenes |
| V2 (reported) | 18380 | 18888 | 13176/2647/2557 | Approved merging, annotation conflict correction, cleaned archive |
| V2.1 FINAL (verified from training & audit metadata) | 18380 | 18888 | 13194/2594/2592 | Group-aware split; 13194/2847/2847 objects |
| V2.2 FINAL (verified audit PASS) | 18380 | 18955 | 13194/2594/2592 | Add-only train labels: 13261/2847/2847 objects; 67 additions |

The 24-class intermediate excluded GiveWayAtIntersection because examples were considered unsuitable/obscured, SpeedLimit60km_h reserved; final taxonomy includes GiveWayAtIntersection as ID 15. The 18,858 selected raw original files differ from V1 18,777 and V2/V2.1 18,380 because of curation; precise original removal lineage not fully documented. Do not attribute every difference to one operation.

### Original preparation and leakage investigation (historical report)
- Prepared non-destructively; processed 31,667, remapped selected IDs, filtered out-of-scope labels; no malformed rows, invalid IDs, invalid boxes or missing/orphan labels in 24-class prepared audit. Source 89 slight box bounds flagged separately; don't assert all original geometry perfect.
- Initial SHA-256 cross-split check found zero byte-identical cross-split files. pHash Hamming distances 0:617, 2:536, 4:1,041, 6:1,668, 8:2,553, 10:3,979 (10,394 candidate pairs). Candidates ≠ duplicates; visual review needed because shared sign designs/backgrounds/capture bursts may produce close hashes.
- V1 structural risk: near-identical burst frames across splits; partial labels from duplicated scenes in multiple class folders. Some genuine difficult images retained (oblique NoHorn, portrait PedestrianCrossing, distant signs).
- Confirmed overlapping GiveWayAtIntersection (15) / GiveWayAtRoundabout (16) annotation error: physically 15, delete erroneous 16 row in V2. Packaging issues __MACOSX, .DS_Store, ._*; data.yaml path incorrectly pointed to ZIP in V1.

### V2 procedure (historical preparation record)
1. Deterministic non-destructive `build_dataset_v2.py`: same-class near-duplicates if full-image and padded sign-crop pHash distance ≤8; strict cross-class full-image pHash ≤4; SHA-256 checks. Connected components assigned to one split (majority, seed 42, 70/15/15 target), iterate until no strong links remaining across splits.
2. Index all 18,777 with 64-bit DCT pHash and normalized 64×64 grayscale descriptor; locality-sensitive hashing candidate search, filter by pixel NCC and box IoU, keep auto aligned multi-sign vs manual/uncertain separate. Human validation required before merge.
3. Choose deterministic canonical image per approved connected scene group; combine labels; dedup redundant same-class boxes IoU ≥0.85; correct 15/16 conflict; generate portable YAML and exclude macOS metadata.
4. V2 results: 326 merged multi-sign scenes, 397 fewer images, 50 fewer boxes, 16 train/162 val/148 test merged scenes. This concentrated multi-sign scenes in evaluation vs training. Zero exact cross-split SHA matches, all 25 classes in all splits, normalized five-field labels, artifact provenance. Weaker similarities and 159 repetitive within-split frames in 4 groups retained; no sign-free background-only training negatives added. These are limitations, not applied corrections.

### V2.1 group-aware split
- Manual review of 1,183 cross-split candidate pairs: 1,177 Confirmed_same_scene, 6 Similar_but_distinct, 0 Uncertain (historical report). Connected components only for confirmed edges; group wholly assigned to train, val or test. 70/15/15 target, seed 42, 20 restarts in `generate_dataset_v2_1_corrected.py`; objective balances size, class instances, multi-image groups. Use group-preserving assignment instead of exact image proportions.
- Fixed NumPy bool negation incompatibility: historical sorting expression -(sizes[i] > 1) → -int(sizes[i] > 1). Keep old and corrected versions separate. Source script uses non-overwrite output and manual selection via Tk.
- Recomputed from recovered split_manifest(1).csv and group_manifest(1).csv, consistent with later report and split_summary(1).txt: 18,380 records, 17,308 groups (558 multi-image with 1,630 images, 16,750 singletons, largest 21), zero group crossings, duplicate image/label paths or group count mismatches. Original reviewed workbook Pair Review sheet directly confirms all 1,183 Reviewed (1,177 confirmed, six distinct). Train 12,740 groups /388 multi /842 images in multi, val 2,285 /85 /394, test 2,283 /85 /394. Actual image split ~71.78/14.11/14.10, final label counts 13,194/2,847/2,847.
- **Conflict:** inspected older `split_manifest_corrected.csv` and `split_audit_summary.csv` show train 13,194, val 2,592, test 2,594; multi groups 387/85/86 and group counts 12,740/2,283/2,285. `group_integrity_audit.csv` reports objective 2.07268296214773; zero group crossings. Later final setup/archive metadata has the reversed val/test counts stated above. Recovered later split_manifest(1).csv and group_manifest(1).csv agree exactly internally and with final counts. Both manifests have same 18,380 original relative image paths and identical group IDs, but 7,022 assignments changed (old→later: train→val 1,515, train→test 1,519, val→train 1,519, val→test 474, test→train 1,515, test→val 480; unchanged train 10,160, val 599, test 599). This is a distinct split assignment, not just a val/test naming typo. Keep both historical versions, never swap current files. Actual archive bytes unavailable here; before regeneration verify manifests against frozen V2.1 ZIP/hash. `class_distribution_audit.csv` agrees on instance counts (val/test equal). Never manufacture a clean source trail.
- Historical dataset preparation report initially said physical-folder QA pending. Later E02/E03 setup and local analysis validated final file counts, class order/labels and recorded SHA. `inspect_dataset_v2_1.py` produces random and per-class overlay contact sheets locally (12 random per split, seed 42); it can inspect test labels for dataset QA, but no test model inference, no tuning. V2.2 preflight further checked pairing and byte identity. Actual dataset bytes not part of evidence ZIP here.

## 3. V2.1 image distribution and class pattern
Sources `v2_1_dataset_characteristics_review.zip` (per_class_characteristics.csv, image_resolution_distribution.csv, instance_inventory.csv, image_inventory.csv, galleries and gallery_manifest.csv), `Cambodia_Traffic_Sign_V2_1_Dataset_Characteristics.ipynb`, detailed report Rev3. Train/val only. 960×1280 and 720×960 together ~85% train; portrait images dominant. Train size bands vs validation: small 1,676/516 (12.70%/18.12%), medium 5,720/1,201, large 5,798/1,130. Train per-class 498–568 (1.14× imbalance); class balance ≠ size/environment balance. Stop small-object disparity +53.16 pp, KeepRight +19.29, NoEntry +21.54, TrafficLightsAhead +17.09. Train each class has one filename prefix (indicator not proof of one capture session). Gather independent capture groups.

Visual pattern examples from sampled report crops: red/blue parking prohibitions (NoParking, NoStopping, even/odd days); red-bordered turn restrictions, entry/horn and speed limits; blue directional and pedestrian signs; red octagonal Stop; triangular give-way; crossroads/roundabout/priority/intersection/traffic lights and yellow warnings; pedestrian/children/RoadHump. These are qualitative sample descriptions, not legal definitions or population frequencies. Exact appearance, lighting, viewpoint and variations for each class should be inspected in the 25 class galleries, not guessed from class name. `class_visual_notes.csv` template contains blank subjective fields; quantitative class-level patterns above are verified. Gallery up to four distinct images/size band/class, seed 42+class ID. Brightness grayscale thumbnail proxy; multi-annotation counts not proof of overlapping objects; filename groups unverified. Capture patterns not independently measured beyond exported data.

## 4. Stage 2A targeted training audit (2026-12-13)
`stage2_targeted_audit_20261213_160529_443960_review.zip`: 13,194 train images/valid instances, zero structural audit issues. Priority Stop, NoParking, KeepRight, TrafficLightsAhead, NoEntry, NoStopping, NoUTurn. Generated 28 preview sheets, each with original, scale .65, brightness .75, blur .8 variants; no augmentation training, preview decisions blank. Existing E02 already uses scale=.5, mosaic=1, HSV/translation; do not claim more augmentation will help. Evidence suggested inspecting small-sign distribution and annotation completeness first.

## 5. Stage 2B/2C training annotation procedure
**Verified** evidence detailed in ERROR_ANALYSIS. V2.1 has 13,194 train images, exactly 13,194 labels/instances, while val/test have more than one per some images. Hypothesis: incompletely labelled scenes affect loss, recall and unmatched actual signs. E02 in-sample predictions detect candidates, not ground truth. Review 150 randomly sampled images (seed42, blinded to model first) and 300 candidate predictions; count only extra in-scope signs; exclude out-of-scope SlowDown etc. Candidate ID and hashed review image name differ from original filename; use explicit review_image mapping. Manual decision and actual normalized box required before dataset patch. Stage2C editor green original locked, yellow unsaved E02 suggestion, blue verified new annotation. For correct yellow, adopt as blue draft (or batch import verified confirm_missing when geometry safe); no need redraw. Otherwise draw/adjust manually, verify actual class, keep history; no auto unverified adds. `confirm_missing` alone is not a saved box. This differs from Stage4B magenta target, which only records observations.
- Initial `stage2c_verified_patch.zip` SHA 28b436e6a813c170a06bb6373b527bb44a4c111afdaa306ba00be0cd8faba6c5 = 17 additions across 17 images; incomplete, rejected for final dataset.
- Reviewed `stage2c_verified_patch(1).zip` SHA 17c707d9ffaaf87b4c9b5fe7160c331d5eada55bc63efa639437df2bbc9051b4 = 67 boxes across 64 images, 13 classes. The latest editor supports a batch import of already human-confirmed yellow predictions if not covered by blue and no ambiguous overlap; resolve separately. Existing reviewed CSV counts 53 confirm_missing, 167 false_positive, 35 duplicate_existing, 18 uncertain, 14 wrong_class, 7 localization_error, 6 out_of_scope = 300. Random 139 complete, 11 missing, total missing_count 11. Counts are decision rows, not counts of accepted boxes (same image/candidate overlaps; extra manually drawn labels possible).
- Deliberate exception: candidate f8c71ffa3876d9b8, orig39_0039_0345_9be19ac94e.jpg, yellow predicted SpeedLimit30km_h (12), not safely resolved; excluded. Retain manually confirmed PedestrianCrossing (21). Do not silently include class12 merely because row decision says confirm_missing. No edits to original annotations; wrong-class/placement of existing green labels documented, not changed in add-only patch.
- Initial review and original editor GUI had filename mismatch confusion, Save & Next/image loading issue; revised tools solved workflow with explicit map and local save. Exact bug root cause not established in available logs. User confirmed reviews completed; latest patch audited.

## 6. Stage 2E construction and integrity proof (2026-12-16)
Notebook `Cambodia_Traffic_Sign_Stage2E_V2_2_Dataset_Preparation.ipynb`. Input original V2.1 ZIP with exact SHA 38ece919b43ecd5c5be64adc0037a973cc4aeb2333a29caac4bc5a79b521ba27; reviewed patch SHA above (may rename downloaded '(1)' file to stage2c_verified_patch.zip **only if SHA matches**). Read ZIP directly, verify patch CSV/JSON exact geometric equivalence within 1e-9, unique IDs, decisions filled and 150/300 sample sizes; enforce expected 67/64, correct class name/order, finite normalized geometry, positive boxes in-bounds, safe canonical relative filenames. Random missing count reconciled; one unresolved case explicitly excluded. Require matching stem pairs, one train row originally, every addition within original train only, not held-out filename. Reject duplicate/contained additions if IoU ≥.7 or intersection/min-area ≥.95, independent of class. Append normalized YOLO rows (12 decimal precision) preserving original bytes and ordering. Source non-split members recorded not blindly carried (avoid stale V2.1 metadata), generate new YAML, temporary ZIP, verify then atomically publish; no data split/image filtering/deletion.
- Verified output SHA ad1c2a864b98dd211b7b6b52a8f8a80fc402f815be0048c750eeb10bbb44e2af; status PASS; all originally present images byte identical, all val/test images and labels byte identical; V2.1 source unchanged and all original train annotation rows preserved. Only 64 train label members changed. No val/test split assignment changed. 67 additions = +0.508% of original train instances (not enough to assert full annotation completeness). Class additions are exact in mapping table. V2.2 total 18,955 instances.
- `stage2e_v2_2_validation_review.zip`: validation_summary.json, split_integrity_manifest.csv (file-level hashes), modified_training_labels.csv (source/new label hashes, counts, classes), class_distribution_comparison.csv, source_non_split_members.json, data.yaml, README. This is audit evidence, NOT actual data archive.
- V2.2 ZIP uploaded by user to Drive: /content/drive/MyDrive/datasets/cambodia_dataset_v2_2_FINAL.zip. Actual local default: /Users/mac/Documents/Master class/Thesis_projects_document/stage2e_v2_2/cambodia_dataset_v2_2_FINAL.zip. Preserve read-only.
