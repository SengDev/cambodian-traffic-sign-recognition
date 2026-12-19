# Artifact registry — evidence, identity and migration checklist
**Handover snapshot:** 2026-12-19 (Asia/Phnom_Penh). All training results are preliminary validation results unless explicitly stated. Evidence tags: **Verified** = read from an available original artifact or computed from its rows; **Reported** = documented in earlier reports/conversation, not independently re-run; **Hypothesis** = plausible explanation; **Recommendation** = proposed, not executed; **Unknown** = missing evidence. See [ARTIFACT_REGISTRY.md](ARTIFACT_REGISTRY.md) for provenance and hashes.

**Scope:** this handover ZIP contains nine Markdown documents, not underlying notebooks, reports, data, weights or gallery images. Source artifacts below were accessed as local copies from conversation or Library; compute hashes of exact local bytes at extraction time. Stable Library IDs are provenance/access locators for the user's account, not public URLs or guarantees of Git/Codex access. To migrate, copy approved notebooks/scripts/lightweight results to shared repo and verify SHA256; put datasets/checkpoints externally under Drive/private storage. Actual data/weights hashes below come from original successful audit/model profiles, not from independently hashing unavailable raw files during handover. Source report claims labelled historical are not newly executed.

## 1. Most important external immutable datasets and model checkpoints
| Artifact | SHA-256 (recorded by original work) | Where / evidence |
| --- | --- | --- |
| cambodia_dataset_v2_1_FINAL.zip | 38ece919b43ecd5c5be64adc0037a973cc4aeb2333a29caac4bc5a79b521ba27 | Drive datasets root; Mac thesis root; V2.1 run_metadata.json + Stage2E validation_summary.json |
| cambodia_dataset_v2_2_FINAL.zip | ad1c2a864b98dd211b7b6b52a8f8a80fc402f815be0048c750eeb10bbb44e2af | Drive datasets root; Mac stage2e_v2_2/; Stage2E validation_summary.json + Stage4A summary |
| E01 v2_1_E01_yolov8n_640/weights/best.pt | 5f3c5e99307a1576749a8af725d078a8d593cd3efea25b8df4f966469487c84a | V2.1 diagnostic run_metadata.json |
| E02 v2_1_E02_yolov8n_800/weights/best.pt | b49f210879f003cbab51226f4302b4ac2876af674b69f597ae71cdf1177d065c | E02 Stage2B and Stage4A, E04 same protocol model_profile |
| E03 v2_1_E03_yolov8s_800/weights/best.pt | 1c9fd1ee0855fdee2517751d456efd81eb1e652d716d1905436260a41bb94dcb | V2.1 diagnostic run_metadata.json |
| E04 v2_2_E04_yolov8n_800/weights/best.pt | 3ba39a98c7023edf532bedc01c88cc719b7c9271dfbe88f34aa115e08862c23c | E04 control/training_complete + Stage4A summary |
| E04 weights/last.pt | a8eee17d348c26a227bd89ace92e2d2b369ab5c7399d591542ba3d31757c7856 | E04 control/training_complete.json |
| E04 base yolov8n.pt | f59b3d833e2ff32e194b5bb8e08d211dc7c5bdf144b90d2c8412c47ccfc83b36 | E04 control/initialization.json; E02 initial checksum unknown |
| Stage2C correct reviewed patch | 17c707d9ffaaf87b4c9b5fe7160c331d5eada55bc63efa639437df2bbc9051b4 | stage2c_verified_patch(1).zip; exact SHA controls Stage2E |
| Stage4B source manifest+summary | 615a781fbb9a2ba075f46623c6d7a5f3fbf3cfbbb0e4e379a991ba223ea4e338 | Computed from raw concatenated manifest and summary in Stage4A ZIP; validate returned review_state/summary |

Full Drive/Mac paths are in METHODOLOGY. Use original best.pt, not latest.pt or arbitrary renamed model. E01–E03 last.pt/checkpoint-specific SHA not available here. Original raw Kaggle/source archives and V1/V2 raw ZIP hashes unavailable. 
## 2. Local evidence inventory (actual bytes verified where listed)
Each item name exact. All copied Markdown references name/member. Library ID may resolve latest revision if user later edits; SHA pins bytes. Earlier evidence represented by historical reports with underlying unavailable exact copy flagged separately. 
| File name | Bytes | SHA-256 of inspected copy | Role/provenance | Library locator if known |
| --- | --- | --- | --- | --- |
| 7d0c366b84940e1f_initial_review.zip | 6188999 | 1df30310792f72550e03959c1cf973d2acd0cd202a7bc3c1f167cd2b9010cf67 | Research output archive (see member index) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-c49c6912b8688191bf292d1d90fdd206_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-c49c6912b8688191bf292d1d90fdd206_545494c029188191a70592fd37a23829`; revision 0 |
| Cambodia_Original_42_Class_Dataset_Audit.ipynb | 10606 | 59862e16656cc9821255869c5845a8fe2e00760104b3feca821f7ca70c8af921 | Reproducible notebook/source (do not execute automatically) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-87b0d4bf7b14819196b38b66e096ea85_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-87b0d4bf7b14819196b38b66e096ea85_545494c029188191a70592fd37a23829`; revision 0 |
| Cambodia_Traffic_Sign_Stage2B_Annotation_Completeness.ipynb | 17219 | 690f1d4286590969607b938453a68ea192d2fcd39487f67017eb5d8ca55f4ec3 | Reproducible notebook/source (do not execute automatically) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-c043d750eb648191a9c25f675249b98d_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-c043d750eb648191a9c25f675249b98d_545494c029188191a70592fd37a23829` |
| Cambodia_Traffic_Sign_Stage2E_V2_2_Dataset_Preparation.ipynb | 25948 | a82a7871d25e7b7b6de2559fed1d03a5a42ecada3dd9fc36b17f632e2352cfff | Reproducible notebook/source (do not execute automatically) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-acaf734b33cc8191a2f17411d9425945_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-acaf734b33cc8191a2f17411d9425945_545494c029188191a70592fd37a23829`; revision 0 |
| Cambodia_Traffic_Sign_Stage2_Targeted_Improvement.ipynb | 44548 | bafcf12c763f90df42ceae4031be8ea178c0e8d079a6b58122cb6794d3dc8b44 | Reproducible notebook/source (do not execute automatically) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-8f8bc5cbcb74819199318d4bc7f49e4c_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-8f8bc5cbcb74819199318d4bc7f49e4c_545494c029188191a70592fd37a23829`; revision 0 |
| Cambodia_Traffic_Sign_Stage4A_E02_E04_Comparative_Error_Analysis.ipynb | 46541 | 5d5435e217fee0319235809b9a34d6fecd99b672de06eed15836f609d48432d5 | Reproducible notebook/source (do not execute automatically) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-6d71e01092d88191bba807de41e80238_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-6d71e01092d88191bba807de41e80238_545494c029188191a70592fd37a23829`; revision 0 |
| Cambodia_Traffic_Sign_V2_1_Dataset_Characteristics.ipynb | 11416 | 507904a1c8b0d93dbed90edd37d85b7d7e8d60b8e3240a4562e2b38844efee59 | Reproducible notebook/source (do not execute automatically) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-6e415cd96cdc8191963dd504da254af1_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-6e415cd96cdc8191963dd504da254af1_545494c029188191a70592fd37a23829`; revision 1 |
| Cambodia_Traffic_Sign_V2_1_Detection_Range_Analysis.ipynb | 12384 | 4ecfac9a24a75779fb0a8aee1a70a0a6977ee51ad61d60ec43da7ca03d21cd17 | Reproducible notebook/source (do not execute automatically) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-1c61d3ef7ae88191b4852eb0d08007db_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-1c61d3ef7ae88191b4852eb0d08007db_545494c029188191a70592fd37a23829`; revision 1 |
| Cambodia_Traffic_Sign_V2_1_E02_Preliminary_Summary_Rev2.docx | 2398488 | 45d979be145e3d30961648400822741edbac50d48743b043edc5502b01c56c22 | Historical research report | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-f9257f1eedac8191a487255481ccbda1_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-f9257f1eedac8191a487255481ccbda1_545494c029188191a70592fd37a23829`; revision 0 |
| Cambodia_Traffic_Sign_V2_1_Error_Analysis.ipynb | 28242 | 150bdf3ee28dbe243970e63241ddf900c7200b53feb7e33e326faab3b3ee1dc3 | Reproducible notebook/source (do not execute automatically) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-92b6423a8a1c8191a10a8c59d8491de7_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-92b6423a8a1c8191a10a8c59d8491de7_545494c029188191a70592fd37a23829`; revision 0 |
| Cambodia_Traffic_Sign_V2_1_Preliminary_Training_Report_Rev3.docx | 9792006 | 162ae71bc59b224f5f58eca098457b678ad0cf3436ffa35d21174892155fa039 | Historical research report | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-3674e4daf56c819193e5bd4181fe0902_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-3674e4daf56c819193e5bd4181fe0902_545494c029188191a70592fd37a23829`; revision 0 |
| Cambodia_Traffic_Sign_V2_1_Visual_Error_Review(1).ipynb | 13300 | fa7d45cfd8efa91cc207cb204972b80d8257e90e735c9adad6d30f0f96aa4daa | Reproducible notebook/source (do not execute automatically) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-29a90c7c8d1c81918d79c698549bdbf1_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-29a90c7c8d1c81918d79c698549bdbf1_545494c029188191a70592fd37a23829`; revision 0 |
| Cambodia_Traffic_Sign_V2_2_E04_Training_Colab.ipynb | 38403 | 0aae6635001237dde684861c6d302c3b5075300cd8a2502cf3e19e41f7464683 | Reproducible notebook/source (do not execute automatically) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-4fe06abd3ab481918bb0b82dedb761d5_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-4fe06abd3ab481918bb0b82dedb761d5_545494c029188191a70592fd37a23829`; revision 0 |
| Cambodian_Traffic_Sign_Dataset_Preparation_V1_V2_V2_1_Report.docx | 49350 | 0cef70073ba4289485eca134aa4350f5b741361d0bc6aae97bf4a81232986b8e | Historical research report | [Library](https://chatgpt.com/library?file_id=libfile_c3c56598e970819185c33c5bf39d275e&account_id=personal) — `libfile_c3c56598e970819185c33c5bf39d275e`; revision 0 |
| Dataset_V2_Confirmed_CrossSplit_Affected_Images_Report.xlsx | 201537 | 7d4e099a5b9137a41a06010386e534bf15301afcc4d414db31347d7b872b42f3 | Reviewed split provenance workbook | [Library](https://chatgpt.com/library?file_id=libfile_3cde10f688148191ab8695a7f48e56c3&account_id=personal) — `libfile_3cde10f688148191ab8695a7f48e56c3`; revision 0 |
| Dataset_V2_CrossSplit_Review_Workbook_reviewed_reviewed(1).xlsx | 175893 | 6f5d4f18b6c43fb41be4123e2ff52eec4f5dec302c3fa250bda76445a8e3a5ec | Reviewed split provenance workbook | [Library](https://chatgpt.com/library?file_id=libfile_7eb732fe43e88191828c33fc8995c2df&account_id=personal) — `libfile_7eb732fe43e88191828c33fc8995c2df`; revision 0 |
| build_dataset_V2.1.py | 55899 | 9d8a460afc209b8b3a3b8fd0bcf65c2ca3be1008650f564d16c656c7a2422da1 | Script/source | [Library](https://chatgpt.com/library?file_id=libfile_045a2a60aadc81918c668734c86f7f5a&account_id=personal) — `libfile_045a2a60aadc81918c668734c86f7f5a`; revision 0 |
| candidate_review.csv | 80747 | ddddf243163ed03ea6ef14db2768e5580260331bd8d6f6b9e2942732091bd078 | Configuration or tabular evidence | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-1ac8e8ad04ac81919c42da7eb1c4e4e5_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-1ac8e8ad04ac81919c42da7eb1c4e4e5_545494c029188191a70592fd37a23829`; revision 0 |
| class_distribution_audit.csv | 975 | 576ae5f23d7eb3fd3bd84dd7ce9b73c89a12524d606c4db6478a510efab0db53 | Configuration or tabular evidence | [Library](https://chatgpt.com/library?file_id=libfile_544a538ab6bc81918f82ce6fec4ee28f&account_id=personal) — `libfile_544a538ab6bc81918f82ce6fec4ee28f`; revision 0 |
| classes_map(1).txt | 890 | ed245fe723643d7279fabad4b475219e867bef95019845b4e50e17e083edf0c8 | Configuration or tabular evidence | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-d70a480198c481919260d72fcce3fcd0_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-d70a480198c481919260d72fcce3fcd0_545494c029188191a70592fd37a23829`; revision 0 |
| data(3).yaml | 627 | 7a30b7326ae47ee788ee017f2194841c8299885bd294e71ca87667a81abd3635 | Configuration or tabular evidence | [Library](https://chatgpt.com/library?file_id=libfile_99659d17abec8191843b89cf03f1a8a5&account_id=personal) — `libfile_99659d17abec8191843b89cf03f1a8a5`; revision 0 |
| generate_dataset_v2_1_corrected.py | 23794 | bccce8ca302682ca2b5611d96f9353d25dccb7934d6863afb7000059ee50ddd6 | Script/source | [Library](https://chatgpt.com/library?file_id=libfile_4e7cd8259d7c8191a02bb42be012caa6&account_id=personal) — `libfile_4e7cd8259d7c8191a02bb42be012caa6`; revision 0 |
| group_integrity_audit.csv | 220 | 5904979886e81651279a6ad228f05a2029ce9d2ba883de659af19b2a3b2c0bd8 | Historical corrected assignment, not final | [Library](https://chatgpt.com/library?file_id=libfile_b47054d4f77081918c8d2a86766fc2ce&account_id=personal) — `libfile_b47054d4f77081918c8d2a86766fc2ce`; revision 0 |
| group_manifest(1).csv | 373966 | 5277ea67a4c100263c0b4bb1b39a1770d4ed4f044b0feff285e83cf552d74950 | Later final-count manifest/summary; archive pairing to verify | [Library](https://chatgpt.com/library?file_id=libfile_4873f52e98688191b56dbb895ada33b8&account_id=personal) — `libfile_4873f52e98688191b56dbb895ada33b8`; revision 0 |
| inspect_dataset_v2_1.py | 11371 | 2932cbe82d55d5359debf8465aff8f0d5141b38e657121d9db86f118f33d9e3b | Script/source | [Library](https://chatgpt.com/library?file_id=libfile_e481552507d88191a6d3dba4db2ae23e&account_id=personal) — `libfile_e481552507d88191a6d3dba4db2ae23e`; revision 0 |
| original_dataset_audit_review.zip | 5522260 | d8d45120f7aa94ac9043f776b0e39842bc7a355864b63cd9666d25862a6f1612 | Research output archive (see member index) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-bfbb0387464c8191910ef6a3027d47a5_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-bfbb0387464c8191910ef6a3027d47a5_545494c029188191a70592fd37a23829`; revision 0 |
| random_review.csv | 14873 | d4a7b88fe6a9972a2dc51d93ec66428dd21fd9e31f7e090ac21a0b3e7c8f4fe2 | Configuration or tabular evidence | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-b4281167096c819186053b35d4407a81_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-b4281167096c819186053b35d4407a81_545494c029188191a70592fd37a23829`; revision 0 |
| split_audit_summary.csv | 169 | 4bdaece48eb17a32c2ab037c3f41abc545967a19622139d2246025e57a4a88db | Historical corrected assignment, not final | [Library](https://chatgpt.com/library?file_id=libfile_d0bf49dc344881918d028b4abab65da7&account_id=personal) — `libfile_d0bf49dc344881918d028b4abab65da7`; revision 0 |
| split_manifest(1).csv | 2341764 | 5f6fe11d85c5cd060a772519e5f15c651cc308d4e0194a74c074270c5b414c14 | Later final-count manifest/summary; archive pairing to verify | [Library](https://chatgpt.com/library?file_id=libfile_ee473547d5d481918ee0819374b50f4c&account_id=personal) — `libfile_ee473547d5d481918ee0819374b50f4c`; revision 0 |
| split_manifest_corrected.csv | 2323385 | bd22a9f401eccfca91d1bb76e78e9d60a8715919c01ce4bf8afd2678a7b44298 | Historical corrected assignment, not final | [Library](https://chatgpt.com/library?file_id=libfile_4ff518aebed481919ca8da37c32079f5&account_id=personal) — `libfile_4ff518aebed481919ca8da37c32079f5`; revision 0 |
| split_summary(1).txt | 2201 | 38ec13f0aea9274735d3f7c2886cc32dd8a012c6fd8e983ce2bd4b77018461bb | Later final-count manifest/summary; archive pairing to verify | [Library](https://chatgpt.com/library?file_id=libfile_88e3f7b864588191a02b80e2f2af38d7&account_id=personal) — `libfile_88e3f7b864588191a02b80e2f2af38d7`; revision 0 |
| stage2_targeted_audit_20261213_160529_443960_review.zip | 5072550 | c0a9ffc8026814c5f952a2143e3acb97b27782d9be0bc52180c9c04a39c0c863 | Research output archive (see member index) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-c08368402fac8191b5ac6aaa5139c70a_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-c08368402fac8191b5ac6aaa5139c70a_545494c029188191a70592fd37a23829`; revision 0 |
| stage2c_verified_patch(1).zip | 58598 | 17c707d9ffaaf87b4c9b5fe7160c331d5eada55bc63efa639437df2bbc9051b4 | Authoritative 67-box reviewed patch | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-d411aa5e46308191bdd8d6378708e1dc_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-d411aa5e46308191bdd8d6378708e1dc_545494c029188191a70592fd37a23829`; revision 0 |
| stage2c_verified_patch.zip | 47933 | 28b436e6a813c170a06bb6373b527bb44a4c111afdaa306ba00be0cd8faba6c5 | Superseded 17 additions (reject for V2.2) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-3f7c35f7ed008191b4cabfbb30aa2021_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-3f7c35f7ed008191b4cabfbb30aa2021_545494c029188191a70592fd37a23829`; revision 0 |
| stage2e_v2_2_validation_review.zip | 2178212 | 5e83437691b5c350b57264d8682ea11aeac8de633135ceebe3153aac31d20e62 | Research output archive (see member index) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-1444a298a7b48191a358d15a501eddb6_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-1444a298a7b48191a358d15a501eddb6_545494c029188191a70592fd37a23829`; revision 0 |
| stage4a_e02_e04_error_analysis_review.zip | 10444899 | 975ed5e49bb7f8a377964e4d9cb434e4c87689d892004665d59b763ac9ce65ab | Research output archive (see member index) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-79ec80cf6b5c81919b7c3b18d8d0ef67_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-79ec80cf6b5c81919b7c3b18d8d0ef67_545494c029188191a70592fd37a23829` |
| traffic_sign_annotation_editor_v2.py | 19294 | 87966909b5082f0c1781e95832346d588680514da3e7d768b8bc31bebd790bb9 | Script/source | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-6e6efd88f49881918aeb4c0805a4ee2c_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-6e6efd88f49881918aeb4c0805a4ee2c_545494c029188191a70592fd37a23829` |
| traffic_sign_annotation_editor_v2_1.py | 23946 | e29c08ed1ec4f1e80a33f416b2123ea9abbfd49d1e5e580cae367d0f5844e56a | Script/source | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-5b2dff2ef3b08191b1f3fbaae82e2f06_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-5b2dff2ef3b08191b1f3fbaae82e2f06_545494c029188191a70592fd37a23829`; revision 0 |
| traffic_sign_stage4b_review.py | 33759 | 004eaf073d1f04df40a29b3ec94fd33dd176cbcbd416902c4ce35a561b0ef5e4 | Script/source | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-63f564af57208191b0df466637ec6670_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-63f564af57208191b0df466637ec6670_545494c029188191a70592fd37a23829`; revision 0 |
| v2_1_E01_yolov8n_640(1).zip | 12563406 | 81d61d4797e59f368e3b1c3dc7752557a77fe9ca4b4ece9d8ba7b709e14e2fdc | Research output archive (see member index) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-40176f06a3088191ae3c21dee7ca56c1_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-40176f06a3088191ae3c21dee7ca56c1_545494c029188191a70592fd37a23829`; revision 0 |
| v2_1_E02_yolov8n_800_review(1).zip | 5483411 | 17736cd0a101878f51e0147f8e3b9469ee478ca705cf4029f0ab423d08921338 | Research output archive (see member index) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-3dbb717ced1c81919c92cfdae7d6c87e_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-3dbb717ced1c81919c92cfdae7d6c87e_545494c029188191a70592fd37a23829` |
| v2_1_E03_yolov8s_800_data_colab.yaml | 633 | 078f8d63747131c4896622e41a8d96861087c15642344d129801e1cdf47017c1 | Configuration or tabular evidence | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-6ff42bfb51d881918436043ec4352a8d_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-6ff42bfb51d881918436043ec4352a8d_545494c029188191a70592fd37a23829` |
| v2_1_E03_yolov8s_800_review (1).zip | 5446349 | 44cc5befff6f4dd9567e9dd1688e0ceb182779288d42992a0c2e5d828541fdf6 | Research output archive (see member index) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-b7f4c80c92208191bdfc4d282a94baa8_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-b7f4c80c92208191bdfc4d282a94baa8_545494c029188191a70592fd37a23829`; revision 0 |
| v2_1_dataset_characteristics_review.zip | 7605783 | 3d7baff82a945b49a846cfa54969703327f47f96fa88e12e15dec51bbca1476b | Research output archive (see member index) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-ef378f2f67c88191a6d3ffad4898fbf8_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-ef378f2f67c88191a6d3ffad4898fbf8_545494c029188191a70592fd37a23829`; revision 0 |
| v2_1_detection_range_review.zip | 1290123 | 3f01f4550bd6aaf57f030d50562d0d0fd5d0a0d351677f19c17396d89e9f39f4 | Research output archive (see member index) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-10555ccf8fa08191a0082e496129c8ca_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-10555ccf8fa08191a0082e496129c8ca_545494c029188191a70592fd37a23829`; revision 0 |
| v2_1_error_analysis_review.zip | 26970218 | f2b75527a4fe5e9616c15f07067a58aead289d89cea7ea66953022750ce618d0 | Research output archive (see member index) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-f63a33621a5c819198cbb17abd931a7e_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-f63a33621a5c819198cbb17abd931a7e_545494c029188191a70592fd37a23829`; revision 0 |
| v2_1_visual_review_results.zip | 8885 | da4c8486d8b7be39b33330195bffe5cb9199e4c4b9cb90dfd72c390a25fe7bda | Research output archive (see member index) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-97becc8026388191b26fb1977984282b_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-97becc8026388191b26fb1977984282b_545494c029188191a70592fd37a23829`; revision 0 |
| v2_2_E04_yolov8n_800_review.zip | 19370783 | 82726dc1d4a990bf20746d9cfb28522477388783509e4b16b8cf834ffff97c97 | Research output archive (see member index) | [Library](https://chatgpt.com/library?file_id=libfile_fde3_f-59bdcadfda848191989b70ac36d79d23_545494c029188191a70592fd37a23829&account_id=personal) — `libfile_fde3_f-59bdcadfda848191989b70ac36d79d23_545494c029188191a70592fd37a23829`; revision 0 |


## 3. Archive member index and research use
The following listings preserve actual non-image source filenames (zip member paths; original images/plots present where archived; not reproduced in handover). ZIPs are result/audit/review bundles, not data/checkpoint bundles unless an actual weight member exists. Use `unzip -l` or Python zipfile. Do not extract untrusted paths blindly. 

### `7d0c366b84940e1f_initial_review.zip`
- 42 non-macOS file entries; 36 visual entries. No .pt weight member.
- `summary.json`
- `candidate_class_summary.csv`
- `all_candidates.csv`
- `candidate_review.csv`
- `random_review.csv`
- `README.txt`

### `original_dataset_audit_review.zip`
- 51 non-macOS file entries; 44 visual entries. No .pt weight member.
- `summary.json`
- `image_folders.csv`
- `gallery_manifest.csv`
- `metadata_inventory.csv`
- `original_class_counts_and_mapping.csv`
- `original_image_inventory.csv`
- `original_resolution_counts.csv`

### `stage2_targeted_audit_20261213_160529_443960_review.zip`
- 42 non-macOS file entries; 29 visual entries. No .pt weight member.
- `summary.json`
- `augmentation_baseline.csv`
- `per_class_error_analysis.csv`
- `train_images.csv`
- `e02_args.yaml`
- `train_instances.csv`
- `e02_per_class_metrics.csv`
- `preview_review.csv`
- `experiment_plan.md`
- `object_size_by_class.csv`
- `class_improvement_plan.csv`
- `per_class_characteristics.csv`
- `annotation_audit.csv`

### `stage2c_verified_patch(1).zip`
- 4 non-macOS file entries; 0 visual entries. No .pt weight member.
- `stage2c_additions.csv`
- `stage2c_annotation_patch.json`
- `random_review.csv`
- `candidate_review.csv`

### `stage2c_verified_patch.zip`
- 4 non-macOS file entries; 0 visual entries. No .pt weight member.
- `stage2c_additions.csv`
- `stage2c_annotation_patch.json`
- `random_review.csv`
- `candidate_review.csv`

### `stage2e_v2_2_validation_review.zip`
- 8 non-macOS file entries; 0 visual entries. No .pt weight member.
- `README.txt`
- `class_distribution_comparison.csv`
- `data.yaml`
- `modified_training_labels.csv`
- `source_non_split_members.json`
- `split_integrity_manifest.csv`
- `validation_summary.json`

### `stage4a_e02_e04_error_analysis_review.zip`
- 139 non-macOS file entries; 124 visual entries. No .pt weight member.
- `stage4a_summary.json`
- `README.txt`
- `threshold_summary.csv`
- `per_class_threshold_metrics.csv`
- `fixed_threshold_overall.csv`
- `best_macro_f1_on_grid.csv`
- `paired_gt_outcomes.csv`
- `false_positive_events.csv`
- `per_image_counts.csv`
- `paired_by_class.csv`
- `paired_by_size.csv`
- `paired_by_class_and_size.csv`
- `error_reason_summary.csv`
- `visual_review.csv`
- `gallery.html`
- Key image files: `threshold_tradeoffs.png`, `priority_class_recall_curves.png`, `recall_by_sign_size.png`, `paired_class_recall_change.png`

### `v2_1_E01_yolov8n_640(1).zip`
- 34 non-macOS file entries; 29 visual entries. No .pt weight member.
- `v2_1_E01_yolov8n_640/args.yaml`
- `v2_1_E01_yolov8n_640/val_metrics_summary.csv`
- `v2_1_E01_yolov8n_640/results.csv`
- `v2_1_E01_yolov8n_640/val_metrics_summary.json`
- Key image files: `v2_1_E01_yolov8n_640/confusion_matrix.png`, `v2_1_E01_yolov8n_640/results.png`, `v2_1_E01_yolov8n_640/BoxR_curve.png`, `v2_1_E01_yolov8n_640/val_batch0_labels.jpg`, `v2_1_E01_yolov8n_640/confusion_matrix_normalized.png`, `v2_1_E01_yolov8n_640/BoxF1_curve.png`, `v2_1_E01_yolov8n_640/val_batch0_pred.jpg`, `v2_1_E01_yolov8n_640/BoxP_curve.png`, `v2_1_E01_yolov8n_640/BoxPR_curve.png`, `v2_1_E01_yolov8n_640/validation_evaluation/confusion_matrix.png`, `v2_1_E01_yolov8n_640/validation_evaluation/BoxR_curve.png`, `v2_1_E01_yolov8n_640/validation_evaluation/val_batch0_labels.jpg`, `v2_1_E01_yolov8n_640/validation_evaluation/confusion_matrix_normalized.png`, `v2_1_E01_yolov8n_640/validation_evaluation/BoxF1_curve.png`, `v2_1_E01_yolov8n_640/validation_evaluation/val_batch0_pred.jpg`, `v2_1_E01_yolov8n_640/validation_evaluation/BoxP_curve.png`, `v2_1_E01_yolov8n_640/validation_evaluation/BoxPR_curve.png`

### `v2_1_E02_yolov8n_800_review(1).zip`
- 24 non-macOS file entries; 13 visual entries. No .pt weight member.
- `v2_1_E02_yolov8n_800/args.yaml`
- `v2_1_E02_yolov8n_800/results.csv`
- `v2_1_E02_yolov8n_800/val_metrics_summary.json`
- `v2_1_E02_yolov8n_800/val_metrics_summary.csv`
- `v2_1_E02_yolov8n_800/e02_per_class_map.csv`
- `v2_1_E02_yolov8n_800/e02_per_class_metrics.csv`
- `v2_1_E02_yolov8n_800/e02_model_profile.json`
- `v2_1_E02_yolov8n_800/e01_vs_e02_validation_metrics.csv`
- `v2_1_E02_yolov8n_800/e01_vs_e02_model_profile.csv`
- `v2_1_E02_yolov8n_800/e01_vs_e02_per_class_comparison.csv`
- `v2_1_E02_yolov8n_800/setup.json`
- Key image files: `v2_1_E02_yolov8n_800/results.png`, `v2_1_E02_yolov8n_800/validation_evaluation/confusion_matrix.png`, `v2_1_E02_yolov8n_800/validation_evaluation/confusion_matrix_normalized.png`, `v2_1_E02_yolov8n_800/validation_evaluation/BoxF1_curve.png`, `v2_1_E02_yolov8n_800/validation_evaluation/BoxP_curve.png`, `v2_1_E02_yolov8n_800/validation_evaluation/BoxR_curve.png`, `v2_1_E02_yolov8n_800/validation_evaluation/BoxPR_curve.png`, `v2_1_E02_yolov8n_800/validation_evaluation/val_batch0_labels.jpg`, `v2_1_E02_yolov8n_800/validation_evaluation/val_batch0_pred.jpg`

### `v2_1_E03_yolov8s_800_review (1).zip`
- 26 non-macOS file entries; 13 visual entries. No .pt weight member.
- `v2_1_E03_yolov8s_800/args.yaml`
- `v2_1_E03_yolov8s_800/results.csv`
- `v2_1_E03_yolov8s_800/val_metrics_summary.json`
- `v2_1_E03_yolov8s_800/val_metrics_summary.csv`
- `v2_1_E03_yolov8s_800/e03_per_class_map.csv`
- `v2_1_E03_yolov8s_800/e03_per_class_metrics.csv`
- `v2_1_E03_yolov8s_800/e03_model_profile.json`
- `v2_1_E03_yolov8s_800/e01_e02_e03_validation_metrics.csv`
- `v2_1_E03_yolov8s_800/e03_minus_e02_validation_deltas.csv`
- `v2_1_E03_yolov8s_800/e01_e02_e03_model_profiles.csv`
- `v2_1_E03_yolov8s_800/e01_e02_e03_per_class_comparison.csv`
- `v2_1_E03_yolov8s_800/setup.json`
- `v2_1_E03_yolov8s_800/data_colab.yaml`
- Key image files: `v2_1_E03_yolov8s_800/results.png`, `v2_1_E03_yolov8s_800/validation_evaluation/confusion_matrix.png`, `v2_1_E03_yolov8s_800/validation_evaluation/confusion_matrix_normalized.png`, `v2_1_E03_yolov8s_800/validation_evaluation/BoxF1_curve.png`, `v2_1_E03_yolov8s_800/validation_evaluation/BoxP_curve.png`, `v2_1_E03_yolov8s_800/validation_evaluation/BoxR_curve.png`, `v2_1_E03_yolov8s_800/validation_evaluation/BoxPR_curve.png`, `v2_1_E03_yolov8s_800/validation_evaluation/val_batch0_labels.jpg`, `v2_1_E03_yolov8s_800/validation_evaluation/val_batch0_pred.jpg`

### `v2_1_dataset_characteristics_review.zip`
- 37 non-macOS file entries; 29 visual entries. No .pt weight member.
- `image_resolution_distribution.csv`
- `instance_inventory.csv`
- `class_visual_notes.csv`
- `gallery_manifest.csv`
- `filename_groups.csv`
- `per_class_characteristics.csv`
- `image_inventory.csv`
- `methodology.txt`

### `v2_1_detection_range_review.zip`
- 15 non-macOS file entries; 5 visual entries. No .pt weight member.
- `input_height_px_bins.csv`
- `input_sqrt_area_px_bins.csv`
- `cumulative_recall.csv`
- `input_short_px_bins.csv`
- `validation_instance_sizes_and_outcomes.csv`
- `input_width_px_bins.csv`
- `area_fraction_bins.csv`
- `candidate_size_thresholds.csv`
- `physical_distance_capture_template.csv`
- `methodology.txt`

### `v2_1_error_analysis_review.zip`
- 236 non-macOS file entries; 214 visual entries. No .pt weight member.
- `all_errors.csv`
- `best_f1_thresholds.csv`
- `comparison_with_previous.csv`
- `confidence_analysis.csv`
- `dataset_class_distribution.csv`
- `error_analysis_report.txt`
- `error_analysis_summary.csv`
- `experiment_comparison.csv`
- `false_negatives.csv`
- `false_positives.csv`
- `ground_truth_outcomes.csv`
- `localization_analysis.csv`
- `localization_matches.csv`
- `manual_review.csv`
- `misclassification_pairs.csv`
- `object_size_analysis.csv`
- `object_size_by_class.csv`
- `per_class_error_analysis.csv`
- `per_class_metrics.csv`
- `persistent_errors.csv`
- `previous_validation_metrics.csv`
- `run_metadata.json`

### `v2_1_visual_review_results.zip`
- 5 non-macOS file entries; 0 visual entries. No .pt weight member.
- `condition_summary.csv`
- `review_progress.csv`
- `annotation_summary.csv`
- `visual_review.csv`
- `review_summary.txt`

### `v2_2_E04_yolov8n_800_review.zip`
- 64 non-macOS file entries; 44 visual entries. No .pt weight member.
- `v2_2_E04_yolov8n_800/args.yaml`
- `v2_2_E04_yolov8n_800/results.csv`
- `v2_2_E04_yolov8n_800/comparison/comparison_metadata.json`
- `v2_2_E04_yolov8n_800/comparison/e02_vs_e04_per_class_comparison.csv`
- `v2_2_E04_yolov8n_800/comparison/e02_vs_e04_validation_metrics.csv`
- `v2_2_E04_yolov8n_800/validation/e04/model_profile.json`
- `v2_2_E04_yolov8n_800/validation/e04/per_class_metrics.csv`
- `v2_2_E04_yolov8n_800/validation/e04/val_metrics_summary.json`
- `v2_2_E04_yolov8n_800/validation/e02_same_protocol/model_profile.json`
- `v2_2_E04_yolov8n_800/validation/e02_same_protocol/per_class_metrics.csv`
- `v2_2_E04_yolov8n_800/validation/e02_same_protocol/val_metrics_summary.json`
- `v2_2_E04_yolov8n_800/control/e02_original_args.yaml`
- `v2_2_E04_yolov8n_800/control/e02_original_setup.json`
- `v2_2_E04_yolov8n_800/control/e02_recorded_metrics.json`
- `v2_2_E04_yolov8n_800/control/initialization.json`
- `v2_2_E04_yolov8n_800/control/protocol_comparison.json`
- `v2_2_E04_yolov8n_800/control/runtime_sessions.json`
- `v2_2_E04_yolov8n_800/control/setup.json`
- `v2_2_E04_yolov8n_800/control/training_complete.json`
- `v2_2_E04_yolov8n_800/control/validation_protocol.json`
- Key image files: `v2_2_E04_yolov8n_800/BoxF1_curve.png`, `v2_2_E04_yolov8n_800/BoxPR_curve.png`, `v2_2_E04_yolov8n_800/BoxP_curve.png`, `v2_2_E04_yolov8n_800/BoxR_curve.png`, `v2_2_E04_yolov8n_800/confusion_matrix.png`, `v2_2_E04_yolov8n_800/confusion_matrix_normalized.png`, `v2_2_E04_yolov8n_800/results.png`, `v2_2_E04_yolov8n_800/val_batch0_labels.jpg`, `v2_2_E04_yolov8n_800/val_batch0_pred.jpg`, `v2_2_E04_yolov8n_800/validation/e04/BoxF1_curve.png`, `v2_2_E04_yolov8n_800/validation/e04/BoxPR_curve.png`, `v2_2_E04_yolov8n_800/validation/e04/BoxP_curve.png`, `v2_2_E04_yolov8n_800/validation/e04/BoxR_curve.png`, `v2_2_E04_yolov8n_800/validation/e04/confusion_matrix.png`, `v2_2_E04_yolov8n_800/validation/e04/confusion_matrix_normalized.png`, `v2_2_E04_yolov8n_800/validation/e04/val_batch0_labels.jpg`, `v2_2_E04_yolov8n_800/validation/e04/val_batch0_pred.jpg`, `v2_2_E04_yolov8n_800/validation/e02_same_protocol/BoxF1_curve.png`, `v2_2_E04_yolov8n_800/validation/e02_same_protocol/BoxPR_curve.png`, `v2_2_E04_yolov8n_800/validation/e02_same_protocol/BoxP_curve.png`, `v2_2_E04_yolov8n_800/validation/e02_same_protocol/BoxR_curve.png`, `v2_2_E04_yolov8n_800/validation/e02_same_protocol/confusion_matrix.png`, `v2_2_E04_yolov8n_800/validation/e02_same_protocol/confusion_matrix_normalized.png`, `v2_2_E04_yolov8n_800/validation/e02_same_protocol/val_batch0_labels.jpg`, `v2_2_E04_yolov8n_800/validation/e02_same_protocol/val_batch0_pred.jpg`

## 4. Additional historical files named in conversation (not all read here)
The main preparation and training reports plus original archives were inspected, not every intermediate duplicate or screenshot. The following earlier variants are important for provenance but not authoritative for current results. Locate exact latest revision before reuse.
- `Cambodia_Traffic_Sign_V2_1_Preliminary_Training_Report.docx` (initial); `Cambodia_Traffic_Sign_V2_1_Preliminary_Training_Report_Rev2.docx` (superseded by Rev3); `Cambodia_Traffic_Sign_V2_1_E02_Preliminary_Summary.docx` initial (superseded by Rev2).
- `build_dataset_v2.py` (historically named in preparation report; exact source not supplied here); earlier `generate_dataset_v2_1.py`, `build_dataset_V2.1.py` (available byte copy above), `generate_dataset_v2_1_corrected.py` (available). Older `split_manifest.csv`, `group_manifest.csv`, `split_summary.txt`; exact final ZIP correspondence to later (1) versions must be checked. `dataset_v2_1_corrected_package.zip` historical build outputs (not the final dataset ZIP or necessarily later split). Build provenance `v2_build_summary.json`, `v2_changelog.csv`, `v2_class_distribution.csv` cited in prep report but standalone originals not inspected here. 
- `Dataset_V2_CrossSplit_Review_Workbook_reviewed_reviewed.xlsx` (older), `Dataset_V2_CrossSplit_Review_Workbook_reviewed_reviewed(1).xlsx` (reviewed one above), `Dataset_V2_Confirmed_CrossSplit_Affected_Images_Report.xlsx` (above). `data(3).yaml` and `v2_1_E03_yolov8s_800_data_colab.yaml` inspected copies available. 
- `traffic_sign_review.py` and `traffic_sign_review_v1_1.py` original local reviewers used for Stage2B, later `traffic_sign_annotation_editor_v2.py` and `traffic_sign_annotation_editor_v2_1.py` (inspected copies listed). `traffic_sign_review_v1_1(1).py` historical variant listed by Library; not independently run here. `random_review.csv` and `candidate_review.csv` originally reviewed standalone, authoritative final decisions in updated patch package. 
- For earlier software/initialization history, no full E01–E03 training notebooks supplied as named artifacts in current snapshot; settings recovered from run args/setup and summaries. Do not invent missing filenames. E03 incorrect upload retracted, only corrected named archive in use. 
- User has original raw local download Cam_traffic_sign_11_09 and actual V2.1/V2.2 archives & weights in Drive/Mac; not copied to documentation ZIP.

## 5. Pending artifacts (do not treat as existing)
- `stage4b_review_results.zip`: next user upload, actual 31 priority decisions needed. Local tool output contains `stage4b_visual_review.csv`, `stage4b_priority_review.csv`, `stage4b_summary.json`, `stage4b_decision_counts.csv`, `stage4b_cause_counts.csv`, README.txt; no reviewed result yet. 
- Stage4C notebook/result not created; decide exact filename/config after review. E05 notebook/args/results/checkpoints not created, no final test result. Final field pilot (physical distance / device latency) and deployment rule database/application not created. 
- Complete thesis/research report not final; lecturer summary/detailed preliminary reports remain as historical E01–03 milestone. Future reports include E04 and diagnostic comparison clearly dated.
- Literature and verified data license/source lineage, physical images and historical image-removal ledger not yet verified. 
- For repository adoption copy nine Markdown docs at root. Recommended first import: exact Stage4B script + Stage4A ZIP, Stage4A notebook, E04 review ZIP/training notebook, Stage2E audit + reviewed patch + notebook, earlier reports and original mapping. Keep datasets/checkpoints external referenced by hashes. No Git write or Project creation performed.
