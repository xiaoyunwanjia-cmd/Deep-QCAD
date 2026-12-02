# Environment

Use Python 3.11. `requirements.txt` records the scientific and model-import dependencies used for this packaging verification. Install PyTorch separately using the appropriate CUDA wheel.

The additional GENESIS/BATADAL runs record Python 3.11, PyTorch 2.7.1+cu128, CUDA 12.8 and their actual GPU in `configs/main` and `results/main/run_records`. Earlier experiments were performed on the original RTX 4090 server. The archived configuration records retain the environment that actually produced each result. Changing hardware or numerical libraries can change runtime and small numerical details.

The package was checked using the existing scientific environment, including the original supplementary Python dependencies. A clean-environment installation and a fresh GPU training sweep were not performed during packaging. Module imports were checked in isolated processes; no detection model was constructed, trained or used for inference.

The upstream subdirectories also contain their original requirements files for provenance. Do not install all of them on top of the release requirements: some describe unrelated upstream workflows and conflicting old package versions.

DualLMAD uses GPT-2 at revision `607a30d783dfa663caf39e06633721c8d4cfcd7e`. The weight file is 548,105,171 bytes; SHA-256 is recorded in `pretrained/gpt2_source.json`. This is an upstream pretrained model, not a checkpoint trained on the six datasets.

Unused forecasting-only imports were deferred (sktime/datasets) or removed when unused (patool). The six anomaly datasets do not require these forecasting utilities. No data-loader numerical operations were changed.
