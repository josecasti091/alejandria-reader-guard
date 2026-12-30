# READER GUARD V3.1 — additional independent-source provenance challenge (30 Dec 2026)

This is an evidence supplement, **not a new algorithm or better ink model**.
The unchanged integrated patch is SHA-256 `def2efdf7476e4a4d5d77453005003079007dacf62fb2d2c48c08cc909b1acb8`, pinned Villa commit `521da2e0150349d3cbff46c549b5cec9ed479a37`. Original V3.1 archive SHA-256 `5ed02e9f3b0792f6814d16cbc315a226630a279e265e7c73c8eb528a849838e2`. Respect upstream MIT attribution.

## Why this case matters
Original [Reader V4 author repository, pinned ca389f9](https://github.com/DomRusso2/reader-v4/blob/ca389f910ca9f5ffea19a37bc12770c9499562b3/README.md) states that its weights were trained from scratch using V3's converted training corpus, and identifies PHerc. 0306B as previously unseen; it also displays a known First Letters example on that scroll. The README bytes were independently reacquired from the pinned raw URL and matched SHA-256 `ba2a5c4d312f419231424a02b34a8ab703c795da6ffd9f253afdf33d572c4a01`. The Reader V3 corpus includes pseudo-labels from teacher predictions ([author's Reader v2 dataset card](https://huggingface.co/datasets/domenicor046/reader-v2-labels)); a complete teacher ancestry and model-selection exposure manifest was not available. "Never seen" must not be interpreted as verified complete transitive independence. We do not authenticate the author's historical training statement beyond documenting it; the final checkpoint alone does not establish teacher and selection ancestry closure.

Authentic Reader V4 SHA-256 `d3bf96b910916d0a9653aaaf11d6033cbc17b3db32c0130a56084917fab8fecb` (author's published hash); safely loaded with `weights_only=True`. Its resolved declared training scrolls are 0009b, 0139, 0172, 0343p, 0500p2, 0814, 1667 and paris4. 0306b is not listed. Missing transitive lineage keeps strict certification false. This is precisely where a permissive tool might incorrectly treat an unlisted scroll as held out. The gate preserves exploratory usefulness without laundering missing provenance.

The official [PHerc. 306B data record](https://scrollprize.org/data_browser/PHerc0306B) identifies the custodian (Biblioteca Nazionale di Napoli, Italy), 8.64 µm, ESRF 116 keV, CT volume `20250521133212`, one published segment, CC BY-NC 4.0. Known First Letters result credited to Warner & Bodill, not ours. No raw image, weights, output TIFF pixels or labels are redistributed.

## Frozen experiment
Unchanged V3.1 patch. Pre-CT metadata only selected central 384² region on source chunk grid, coordinates ZYX (0,2048,3456), using all 31 layers. Nine authenticated source object hashes plus full uncompressed crop hash in acquisition manifest; nonzero fraction 0.999991. No images, labels or model outputs influenced selection.

This is a new physical papyrus for this project's *native implementation validation*, not a verified scientific evaluation set. No improvement of AP, AUC, reading, text or ink discovery may be inferred.

## Reproduction
1. Retrieve original V3.1 evidence archive and read `REPRODUCTION-NATIVE.md`, build native vc_reader at exact source pin; apply unchanged integrated patch in a clean local checkout.
2. In that checkout's evidence root, copy these supplement scripts and JSON files. Use the same dependencies as original V3.1 (CPU Torch 2.12, numpy 2.5.5, zarr 2.18.7). Acquire the V4 model using original `download_models.py` or author direct URL, verify SHA above.
3. `python acquire-306b.py` — reacquire nine exact objects from official public source, check against supplied manifest (object hashes and crop SHA).
4. Prepare original CLI overlay from unmodified official source exactly as described in original V3.1 reproduction (do not overwrite patched checkout). Run `python original-306b.py`.
5. `python native-306b.py` with isolated CPU environment; ensure actual native `vc_reader` is imported. This program refuses to overwrite previous TIFF outputs. Strict mode must refuse creation, tag and off must produce matching TIFF bytes, and later strict consumption of the tag must refuse. Logs and receipts contain no raster pixels.
6. Match source and output hashes and compare semantic policy results. Wall times are machine-dependent, not a speed promise.

## Observed outcome (native program)
- Original native official `infer.main`, on exactly the same new CT SHA, rejected published Reader V4's unsupported training-only BrierNNPULoss in 0.143s: no output.
- V3.1 CPU compatibility preflight loaded authentic architecture (34,546,498 parameters; input depth 17; 384-pixel tile) in 1.964s. Model-compatible = true; heldout-ready = false.
- Patched native `infer.main`: strict policy refused before output/sidecar in 0.242s. Exploratory tagged and untagged TIFFs both succeeded and were byte-identical across 147,456 pixels. TIFF SHA-256 `d341f3b007e95cf0e96201ff662a5fd7f105b2f38459789931fbf20224b9538a`.
- Real sidecar status `unlisted_incomplete_lineage`; strict later consumption refused. The tag is not an authenticated source identity; the acquisition manifest independently records exact public CT source and chunks.
- Observed cold tag 8.256s, later warm off 3.397s; **not a benchmark** due run order and other concurrent CPU work.
- Rebuilt actual native C++ reader: GCC 14.2, CPU -O0 -DNDEBUG -g0, pinned official commit; new _reader binary SHA-256 `31edc16c885b048fc92b6e670f941225a5f12d9955081ae80dea4ecfd1296125`. Prior binary hash differs because this was a rebuilt environment; no claim identical build bytes.
- Cumulative original V3.1 plus this supplement: eight real native tagged/untagged pair comparisons across six physical papyri; 1,179,648 exact matching output pixels (six V4 pairs, two V3). Strict gate rejected all eight native requests for known exposure or incomplete lineage; this case is the first in our program where the author explicitly described direct scroll non-exposure but transitive independence remained unverified. Previous 129 passing tests, two known variants deselected, remained archived; not rerun here.
- No new accuracy, no new scriptural or papyrological reading, no letters discovered, no external adoption evidence. Candidate is a compatibility and scientific-provenance tool; no code changes from V3.1.
