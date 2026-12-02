# Dataset sources, versions and preprocessing

| Dataset | Variables | Training points | Raw test points | Experimental source |
|---|---:|---:|---:|---|
| GENESIS | 18 | 12,976 | 3,244 | `Genesis_AnomalyLabels.csv`, Kaggle version 1 |
| BATADAL | 43 | 8,761 | 2,089 | Official dataset03 and test CSV |
| SWaT | 51 | 495,000 | 449,919 | TSLib CSV converted to the exact historical NPY files |
| PSM | 25 | 132,481 | 87,841 | TSLib PSM train/test/test_label CSV |
| SKAB | 8 | 9,401 | 37,459 | Historical upstream revision, mapped to original filenames |
| HAI | 86 | 896,400 | 284,400 | Official HAI 23.05 files |

These counts refer to observations before method-specific window coverage. GENESIS/BATADAL common evaluated subsets are detailed in `docs/PROTOCOL.md`.

## Download sources and terms

- **GENESIS:** https://www.kaggle.com/datasets/inIT-OWL/genesis-demonstrator-data-for-machine-learning . Creator: inIT / Institute Industrial IT, Ostwestfalen-Lippe University of Applied Sciences. The retained source metadata states **CC BY-NC-SA 4.0**: https://creativecommons.org/licenses/by-nc-sa/4.0/ . The original CSVs are included locally; the processed split, binary anomaly labels and scaled arrays are derived material. Retain attribution, the noncommercial and share-alike conditions.
- **BATADAL:** https://www.batadal.net/data.html . Preserve the original source attribution and published attack intervals. No explicit redistribution license was verified from the retained source material; the local attachment is not evidence of permission to publicly rehost it. Use the official download route unless redistribution permission is established.
- **SWaT:** original owner iTrust, Singapore University of Technology and Design: https://itrust.sutd.edu.sg/itrust-labs_datasets/ . Historical files were recovered from the TSLib public mirror. A mirror's availability or dataset-card tag does not replace the original owner's access and redistribution conditions. The local SWaT attachment is for the owner's handoff; use the original access route for public distribution unless rehosting permission is established.
- **PSM:** originally distributed by eBay RANSynCoders, https://github.com/eBay/RANSynCoders ; the exact experimental files were recovered from https://huggingface.co/datasets/thuml/Time-Series-Library/tree/2b66e59ee19dac8f6f19fb5d4997f289fdfea357/PSM . The mirror declares CC BY 4.0 at dataset-card level; preserve original attribution and consult original dataset terms before rehosting.
- **SKAB:** https://github.com/waico/SKAB , revision `67951a37bde4aa6ac11c33489988cb8d0365aa53`. The upstream project declares **GPLv3**; license and README are retained in `licenses/`. Dataset DOI: https://doi.org/10.34740/KAGGLE/DSV/1693952 . `SKAB_filename_mapping.json` maps upstream CSVs to the train.csv and 0.csv…33.csv names consumed by the experiment. Recent upstream CSVs differ from this historical version.
- **HAI:** https://github.com/icsdataset/hai , revision `2a814cebc9a66b06c9e5cd545e2d72e65d383737`, directory `hai-23.05`. The explicit README license statement says **CC BY-SA 4.0**; retained in `licenses/HAI_README.md`. Metadata elsewhere in the README has a different CC-BY label, so keep the original notice and follow the explicit share-alike statement. Source URL: https://creativecommons.org/licenses/by-sa/4.0/ .

## Exact recovery

`legacy_expected_sha256.json` contains the original experiment hashes, not newly defined replacements. All 49 packaged files match them: PSM 3, SWaT 3, SKAB 35 and HAI 8. `SWAT_format_conversion.json` specifies the numeric formats needed to recover the old NPY bytes. `scripts/fetch_legacy_data.py` can download the pinned PSM/HAI/SKAB sources; SWaT conversion takes local CSVs acquired through the appropriate access route.

## Preprocessing

GENESIS retains acquisition order, excludes the timestamp from model inputs, merges nonzero anomaly labels into one anomaly class, and uses the first 80% for training. BATADAL uses dataset03 for training and the official test CSV for testing; labels are created from the published attack intervals and `DATETIME`/`ATT_FLAG` are not input features. The raw dataset04 is retained for provenance but is not used to train this benchmark.

`prepare_new_datasets.py` reconstructs numeric arrays, segment boundaries, scaling profiles, shared evaluation indices, and row/timestamp mappings. Scaling statistics and any invalid-value replacement statistics are computed from each method's designated training scope; `full_train` and `legacy_holdout80` are both retained. No test labels are used to fit a scaler. PSM/SWaT/SKAB/HAI retain the original loaders' preprocessing, rather than a newly imposed common pipeline.

## Attachment layout

Data ZIPs contain paths relative to the repository root. Extract there, then run `python scripts/verify_data.py`. The local complete handoff contains all six datasets. A public code repository can provide download links and preparation scripts for data whose rehosting rights have not been confirmed; do not treat the complete handoff ZIP as an automatically cleared public dataset release.
