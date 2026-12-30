# Additional native CLI evidence, V3.1
Use the V3.0 combined patch and original source checkout pin. See earlier V1 archive native build instructions (`configure_native.sh`, `build_native.sh`, compiler and test logs) and official [Villa README](https://github.com/ScrollPrize/villa/tree/521da2e0150349d3cbff46c549b5cec9ed479a37/vesuvius). Build `vc_reader` with C++ CPU flags, GCC14.2, Python3.12.16, Torch2.12 CPU and native signed Debian libraries (CMake, Ninja, Blosc/Blosc2, SQLite, TIFF, JPEG, PNG, Boost, concurrentqueue, nlohmann-json, curl, etc.) as in V1 reproduction. Set `PYTHONPATH` to your native install + isolated model dependencies, `LD_LIBRARY_PATH` to the native libraries and signed sysroot libs if necessary. Sibling LASAGNA native compile reused read-only; exact binary SHA metadata supplied for reproducibility but binaries not redistributed. Use local files only. In this experiment a narrow import harness skips unrelated top-level package reexports; actual original/prepatched `infer.main`, native Zarr reader, TIFF writer and label converter were used. No fake native modules.

After reacquiring V3 stage sources and both verified weights, run the two extra surfaces:
```
python acquire_native_additional_ct.py
# Build a separate copy of the official source for before/after, do not overwrite modified repo.
mkdir -p original-cli/vesuvius/src/vesuvius
cp -a villa/vesuvius/src/vesuvius/ink_detection original-cli/vesuvius/src/vesuvius/
for f in config.py models/checkpoint.py models/model.py inference/infer.py inference/infer_full3d_tifxyz.py training/dynamic_labels.py training/train.py preprocessing/create_label_zarrs.py; do git -C villa show HEAD:vesuvius/src/vesuvius/ink_detection/$f > original-cli/vesuvius/src/vesuvius/ink_detection/$f; done
export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=2 ACCELERATE_USE_CPU=1 PYTEST_DISABLE_PLUGIN_AUTOLOAD=1
python original_cli_failure.py # actual original main must fail V4 loss parser; no output
python real_native_v4_cli.py  # five V4 and two V3 tagged/untagged exact TIFF comparisons
python native_v4_label_pipeline.py # genuine output conversion, selected-label gate, actual train staging reject
python -B narrow_harness.py --noconftest -p no:cacheprovider -q villa/vesuvius/tests/ink_detection/test_reader_lineage.py villa/vesuvius/tests/ink_detection/test_checkpoint_foundation.py villa/vesuvius/tests/ink_detection/test_config_foundation.py villa/vesuvius/tests/ink_detection/test_training_config.py villa/vesuvius/tests/ink_detection/test_heldout_validation.py villa/vesuvius/tests/ink_detection/test_flat_inference.py villa/vesuvius/tests/ink_detection/test_reader_preflight.py -k 'not test_flat_inference_ignores_embedded_io_paths_and_keeps_reference_defaults'
```
Run from a fresh isolated copy; the script refuses overwrite of prior TIFF results. The actual published model and real CT bytes must match prior hashes. No generated map pixel arrays, raw CT, source weights or training labels are distributed in this packet. Output logs include only diagnostics; any temporary environment paths are omitted or anonymized. Do not confuse provenance-consistent unknown/exposed data with evaluation independence.
