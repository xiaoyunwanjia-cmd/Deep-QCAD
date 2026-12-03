# Deep-QCAD

Reproduction materials for **Deep-QCAD: A Lightweight Multivariate Time Series Anomaly Detection Method Based on Dynamic Quantile Intervals and Top-k Aggregation**.

The complete experimental code is available in the [v1.0 release](https://github.com/xiaoyunwanjia-cmd/Deep-QCAD/releases/tag/v1.0). Download and extract `Deep-QCAD_GitHub.zip`, then run the commands below from the extracted `Deep-QCAD` directory. The repository homepage contains documentation; the full implementation is provided in the release attachment.

The code package includes Deep-QCAD and 13 comparison methods, archived configurations for seeds **2021, 2022, 2023**, per-seed results, ablation and aggregation-ratio experiments, and scripts to rebuild the numerical tables. Download sources and preparation instructions for the six datasets are provided in [datasets/DATA_SOURCES.md](datasets/DATA_SOURCES.md).

For the DualLMAD baseline, download `Deep-QCAD_GPT2.zip` from the same release and extract it into the `Deep-QCAD` directory, preserving the `pretrained/gpt2` folder structure.

## Layout

| Directory | Contents |
|---|---|
| `code/tslib` | Original models, data loaders, training loops and method adapters |
| `code/new_datasets` | Frozen GENESIS/BATADAL experiment runtime and preprocessing |
| `configs/main` | 252 archived method/dataset/seed configurations |
| `configs/ablation` | Archived ablation settings |
| `datasets` | Source links, checksums, preprocessing and license information |
| `results/main` | Per-seed metrics, costs and table reference |
| `results/ablation` | Ablation and Top-k ratio results |
| `scripts` | Portable launch, preprocessing, integrity and table-export commands |
| `provenance` | Original file mappings and release verification records |

The historical Chinese directory names inside `code/tslib` are retained because the original adapters use them in imports. All commands below run from the repository root.

## Installation

Use Python 3.11. Install a PyTorch build compatible with your GPU, then the remaining dependencies. The verified packaging environment and the recorded experiment environments are described in [docs/ENVIRONMENT.md](docs/ENVIRONMENT.md).

```bash
python -m pip install torch==2.7.1 --index-url https://download.pytorch.org/whl/cu128
python -m pip install -r requirements.txt
```

A CUDA GPU is required by the archived new-dataset runtime. DualLMAD additionally requires the pinned GPT-2 files; extract the supplied weight attachment or use `python scripts/download_gpt2.py`.

## Data

Obtain the datasets from the sources listed in [datasets/DATA_SOURCES.md](datasets/DATA_SOURCES.md), following the specified versions, file names, and preprocessing instructions. Place the files in the corresponding directories under `datasets/legacy`, `datasets/raw`, and `datasets/processed` as described there. Dataset files are not included in the public release attachments.

```bash
python scripts/verify_data.py
# Optional: rebuild the two new datasets in a separate output directory.
python scripts/prepare_new_datasets.py --output outputs/rebuilt_data --verify-against-packaged
```

For GENESIS, the first 80% of observations in acquisition order form the training sequence and the remaining 20% form the test sequence. For BATADAL, dataset03 is used for training, and the official test sequence is labeled using the published attack intervals; the time column is excluded from the model inputs.

PSM, SWaT, SKAB and HAI retain the exact files used in the original experiments. Scaling, validation, window coverage, and checkpoint selection follow each archived method's implementation; [docs/PROTOCOL.md](docs/PROTOCOL.md) records these settings.

## Rebuild the reported tables without training

```bash
python scripts/export_tables.py --output outputs/tables
```

This reads the archived per-seed records and verifies the 504 dataset/method/metric means and four Friedman tests against the frozen reference. It does not generate new model predictions. Costs are taken from the archived cost records. Reported AUC-PR uses average precision (AP). Values in the per-seed CSV are on the 0–1 scale; exported detection tables use percent.

## Run an experiment

```bash
# Preview only: no training or inference.
python scripts/run_experiment.py --dataset GENESIS --method Deep-QCAD --seed 2021

# Explicitly start this one experiment.
python scripts/run_experiment.py --dataset GENESIS --method Deep-QCAD --seed 2021 --execute

# A method name containing spaces must be quoted.
python scripts/run_experiment.py --dataset BATADAL --method "Non-stationary Transformer" --seed 2022 --execute

# Ablation. C01/topk20/topk30 reuse the corresponding C00 checkpoint.
python scripts/run_experiment.py --dataset GENESIS --method Deep-QCAD --seed 2021 --variant C02 --execute
```

Methods: `Deep-QCAD`, `Autoformer`, `Non-stationary Transformer`, `Crossformer`, `iTransformer`, `PatchTST`, `TimesNet`, `CATCH`, `ALoRa-T`, `KAN-AD`, `PaAno`, `MtsCID`, `SARAD`, `DualLMAD`.

Datasets: `GENESIS`, `BATADAL`, `SWAT`, `PSM`, `SKAB`, `HAI`. Results are written under `outputs/`; an existing run directory is not overwritten. `step1.log`, subsequent step logs, and `launch_plan.json` record the commands and output. Training is never started by the data verification or table export commands.

## Verification and provenance

The release was checked for file integrity, Python syntax, all 252 main launch plans, 126 variant plans, and imports of all 14 methods. The old four datasets match all **49 historical SHA-256 hashes**. The GENESIS/BATADAL preprocessing rebuild matches all **44 numeric arrays** checked. Full training was not repeated during packaging, so fresh-run numerical equality is not claimed. Complete training logs, manuscript drafts, obsolete experiment queues, and old model checkpoints are not part of this release.

See [docs/PROTOCOL.md](docs/PROTOCOL.md) for the relationship between original overlapping-window results and separately rescored Raw-F1 for the older TSLib baselines. Archived values are preserved rather than recomputed under a different protocol.

## Credits and terms

The repository incorporates Time-Series-Library and the upstream comparison implementations listed in [THIRD_PARTY.md](THIRD_PARTY.md). Their notices and license files are retained. Dataset terms are separate from code licenses. No blanket license is assigned to third-party files by this release.
