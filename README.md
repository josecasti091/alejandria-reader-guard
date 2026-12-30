# READER GUARD V3.1 — native Reader V4 compatibility + provenance

José Castillejo / Proyecto Alejandría. Human-directed, AI-assisted software engineering. Progress Prizes, December 2026.

## Real problem and result
The pinned native Villa inference program (`521da2e0150349d3cbff46c549b5cec9ed479a37`) rejects the authentic Reader V4 checkpoint because its training-only loss is unsupported. Our integrated patch allows native inference without replacing the training loss, relaxing strict weights or hiding provenance; unsupported training still rejects. Provenance tags propagate from inference to native TIFF-to-Zarr labels and strict training selection. Issue [#3229](https://github.com/ScrollPrize/villa/issues/3229) identified the exposure/memorization problem; this implementation is a separate practical response, not the discovery of that problem. LimeGS ink-sdk already supports V4 independently.

| Actual native test | Before | After |
|---|---|---|
| Authentic V4 on PHerc0814 and PHerc0306B | CLI rejects training-only loss; no TIFF | successful native TIFFs |
| 6 V4 pairs + 2 V3 pairs (6 papyri) | provenance absent in ordinary output | 1,179,648 exact matching output pixels, tag vs off |
| Strict evaluation requests | uncertified source could be treated as held out | 8/8 known or incompletely documented exposures rejected |
| V4 native TIFF→Zarr on 2 surfaces | no lineage propagation | 294,912 exact values with source lineage; strict training gate rejects uncertified labels |

PHerc0306B is described as directly unseen by the V4 author; complete transitive ancestry and model-selection exposure remain unknown. Strict gate properly refuses to certify it while allowing explicitly tagged exploratory inference. Native compatibility, not improved ink accuracy, independent reading quality or newly discovered writing. 129 native-inclusive tests passed; two known multiprocessing variants deselected. Full 3D and frozen-teacher routes are patched but their complete inference pipelines were not tested. No external adoption claim.

## Install and reproduce
1. Clone the official Villa repository, checkout the pinned commit above. Use a separate checkout; apply `git apply /path/to/reader-guard-v3-integrated.patch` from the repository root. Build native vc_reader following the official README and `REPRODUCTION-NATIVE.md` (CPU build).
2. Extract `reader-guard-reproduction.zip` into a fresh experiment directory. It contains scripts, manifests, checkpoint download instructions and policy tests, and exact result receipts. Build the native reader and install pinned Python dependencies as documented. Set local paths for your checkout and prefix, never overwrite original scientific source data. The final supplement lives under `final-provenance-evidence/`.
3. Run real native before/after and regression commands in the reproduction guide, plus final supplement. Verify exact source and output hashes and strict refusal. The public bundle has a fresh `PUBLIC-SHA256.json`; some historical logs have local paths anonymized and private archive identifiers removed.

See `CANDIDATE-NATIVE.md`, `CANDIDATE-NATIVE-FINAL.md`, `SUPPLEMENT-PROVENANCE.md`, native JSON results and regression log for details. Code MIT, upstream credit and data restrictions in NOTICE and license files. No raw scientific data included.
