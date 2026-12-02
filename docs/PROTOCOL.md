# Experiment protocol and result provenance

## Scope

The final comparison uses GENESIS, BATADAL, SWaT, PSM, SKAB and HAI, 14 methods and seeds 2021/2022/2023. These are fixed archived configurations; packaging does not select new hyperparameters. `configs/main` stores per-run source summaries or parameter headers. The launcher reads these records for the old datasets. The two new datasets use the frozen method-specific runtime in `code/new_datasets`.

## Training and validation

For Deep-QCAD and the TSLib-family baselines on PSM and SWaT, the final 20% of the training sequence is used for validation and remains part of the training loader. Their original HAI and SKAB loaders use unlabeled test features for validation. Validation does not read anomaly labels. The new GENESIS/BATADAL TSLib runs use the training sequence's last 20% for validation, with the whole training sequence still used for training.

The ALoRa-T, CATCH, MtsCID, SARAD and DualLMAD adapters retain their prefix-80% training and suffix-20% validation, including scaling on the training prefix. PaAno retains its fixed 100 training updates, training-loss checkpoint selection and internal RevIN, rather than a new validation-based early-stop rule. These historical differences have not been replaced with a uniform new protocol.

Deep-QCAD uses a window of 100, hidden dimension 128, lower/upper quantile levels 0.05/0.95, temporal consistency coefficient 0.01, Top-k proportion 0.25, batch size 128, learning rate 1e-4, maximum 50 epochs and patience 10. The default network is `no_local` + `gru` + `center_width`. Other methods retain their archived settings, including resource-adapted CATCH/PaAno configurations where recorded.

## Evaluation

The archived threshold is a percentile determined using the known anomaly proportion, with strict `score > threshold`. The two new datasets compute this proportion over their common evaluation indices. This is a known-proportion evaluation protocol, not an estimated prevalence obtained from a separate deployment history. The old TSLib entry retains the archived fixed percentage supplied on its command line.

Point adjustment fills a true contiguous anomaly interval if at least one original prediction within the interval is positive. Raw-F1 is computed before this adjustment. AUC-ROC and average precision are calculated from continuous scores; the release column `AUC_PR` means AP.

GENESIS/BATADAL use fixed common evaluation indices shared by all methods, accounting for different window lengths. GENESIS has 3,072 evaluated points (50 anomalies); BATADAL has 1,920 (377 anomalies). The raw test sequences contain 3,244 and 2,089 points respectively.

For the old four datasets, original score coverage is preserved. In particular, the seven older TSLib comparison methods use PA-P/R/F1 and AUC values from the original overlapping-window logs, while the archived Raw-F1 is from a later non-overlapping rescore of the same saved checkpoints. The launcher consequently keeps two outputs: `step1.log` for the original evaluation and `evaluation_nonoverlap/summary.json` for the separate rescore. The main table reconstruction uses the recorded source of each metric; it does not substitute every metric with the later rescore. Deep-QCAD uses its frozen non-overlapping scoring adapter.

## Aggregation and cost

Each dataset/method mean is computed across seeds 2021/2022/2023. Standard deviation uses `ddof=0`, consistent with the archived summaries. AVG is an equally weighted mean across six dataset means. Friedman tests use datasets as blocks and methods as treatments, using the per-dataset seed means.

Parameter storage is computed as parameter count × 4 / 1,000,000 MB. Original parameter-count scopes are retained: most TSLib baselines count all registered parameters; the runtime metadata records the initial/final trainable scope where used. Training-time definitions also follow the archived adapters: TSLib averages timed training loops, MtsCID/SARAD include epoch validation, CATCH uses its fit-process timing, and PaAno reports an equivalent epoch from fixed update steps. `code/new_datasets/cost_accounting.py` and each run record contain these definitions. The release does not recalculate paper runtimes on the packaging machine.

## Ablation and ratio analysis

| ID | Change from C00 |
|---|---|
| C00 | Complete Deep-QCAD |
| C01 | Mean over all variable scores, reusing C00 weights |
| C02 | Independent encoding at each time step instead of GRU recurrence |
| C03 | Direct lower/upper output heads |
| C04 | Point estimation with squared-error training and absolute-error scoring |
| C05 | Remove the temporal consistency term |
| topk20 | Aggregate the largest 20% of variable scores, reusing C00 weights |
| topk30 | Aggregate the largest 30% of variable scores, reusing C00 weights |

The original integer selection rule is retained in the model. No new seed draws or additional experiments were performed during release preparation.
