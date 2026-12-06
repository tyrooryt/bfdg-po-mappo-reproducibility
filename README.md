# BFDG-PO-MAPPO research artifacts

Research materials for **Fault-Diagnosis-Gated Predict-Only State Estimation for Decentralized Multi-Agent Navigation**.

This repository links diagnostic evidence and measurement-update choices to decentralized navigation outcomes. It contains reporting data, selected frozen source code and download instructions for the saved-record/model archive.

## Paper tables and hardware data

The current manuscript reports **38 scored four-robot runs**. The December 3 snapshot covers 37. The independent batch-1 standard KF repeat completed the series: the team did not reach all goals, and fault-period position RMSE was 32.67 cm. The earlier prescreen abort remains unscored.

| Current manuscript | Fixed data release |
| --- | --- |
| Simulation records, models and reproduction scripts | [December 1 simulation release](https://github.com/tyrooryt/bfdg-po-mappo-reproducibility/releases/tag/repro-2026-12-01) |
| Table 4: five-arm results on 2,400 runs | [All 20 cells and acceptance criteria](https://github.com/tyrooryt/bfdg-po-mappo-reproducibility/releases/tag/table4-five-arm-2400-2026-12-03) |
| Table 5: three-way operating-point comparison; §7.2: phase-resolved AUC | [Paired results, traces and analysis scripts](https://github.com/tyrooryt/bfdg-po-mappo-reproducibility/releases/tag/gate-evidence-2026-12-06) |
| Table 6: hardware results and recovery curves | [37-run historical snapshot](https://github.com/tyrooryt/bfdg-po-mappo-reproducibility/releases/tag/hardware-tables-2026-12-03) |
| Table 6C: recurrent joint position and velocity bias (archived as Table 5C) | [Six scored runs, standard KF repeat and original prescreen abort](https://github.com/tyrooryt/bfdg-po-mappo-reproducibility/releases/tag/table5c-joint-bias-2026-12-04) |

Table 5 in the current manuscript refers to the operating-point experiment. The filename Table_5C_scored_runs.csv in the hardware release retains the earlier numbering for current Table 6C.

Browse the [numbered supplementary tables](Supplementary-tables.md). Each table points back to its section in the supplement. [Table S36](Supplementary-tables.md#table-s36) covers the initial 20 scored hardware runs and [Table S37](Supplementary-tables.md#table-s37) adds 17. The earlier response-matched paired study is reported separately.

* [Figure 4 source data](Figure4_hardware_traces.csv) give four-robot position RMSE in cm by batch, estimator, offset duration and control index. Relative index zero is observation 39, the first observation after all finite offsets ended. Persistent NN23 retained the offset at the corresponding indices.
* [Additional run summaries](Hardware_additional_runs.csv) give arrival, fault-period position RMSE in metres, velocity RMSE in m/s when recorded, measurement counts and team travel distances. Hold-excluded position RMSE uses the affected observations outside terminal hold. This historical file records 17 additional scored runs, two earlier pre-task aborts and the repeat as pending at the snapshot date. The Table 6C release above supplies the verified repeat. Empty endpoints are missing; a completed run without team arrival is labelled separately.
* [Table S37 as CSV](Table_S37.csv) uses batch 0 / batch 1 order. Both hardware batches use one frozen actor. All archived table IDs and cell values for the original series remain available from the December 1 release.

## Downloads

Use the fixed [research release](https://github.com/tyrooryt/bfdg-po-mappo-reproducibility/releases/tag/repro-2026-12-01).

1. Download `bfdg-po-records-models.zip` and `bfdg-po-reporting-code.zip`.
2. Verify their hashes against `SHA256SUMS.txt`.
3. Extract both archives into the same directory. The resulting root contains `reviewer_reproduction/`, `processed_review_package/`, `execution_reproduction/`, `scripts/`, `source_data/` and `supplementary_tables/`.

The first archive binds 75 saved three-arm records, 25 input plans, five trained actors, the diagnostic network, statistical artifacts and source identities. The companion contains reporting summaries, the selected fixed-input verifier, current engineering-table data and the full exported supplementary tables.

## Verification coverage

| Level | Entry | What it checks |
| --- | --- | --- |
| Reporting | `python -B processed_review_package/scripts/verify_processed_package.py` | Processed tables, figures, stored summaries and reporting identities |
| Saved-record scoring | `python reviewer_reproduction/scripts/rescore_saved_traces.py --output checks/rescore_new` | All 75 saved records and actor-paired contrasts |
| Fixed-input computations | `python -I -B scripts/verify_minimal_execution_v5.py --output execution_reproduction/checks/new_check` | Six records, one actor, two fault forms and three evidence providers |

Run from the extracted root. Choose fresh output directories.

Saved-record scoring was checked with Python 3.12.14 and NumPy 2.3.5. Fixed-input computations were checked with Python 3.12.14, NumPy 1.26.4 and PyTorch 2.6.0+cpu. Keep these tested environments distinct. The requirements files identify their package versions.

The fixed-input checks use recorded measurements, actions and lidar slots. New sensor generation, simulator trajectories, full policy training and physical robot execution are outside these entries. Supplementary Sections 15 and 21 describe the coverage.

## Engineering results and source data

The original December 1 reporting snapshot corresponds to manuscript revision v11. The independent-training, 32,000-run interface and 6,000-run evidence comparisons have different protocols.

In the December 1 release, `source_data/` contains 20 original-gate Robotarium run summaries, the recovery curves and the main engineering tables. The physical controller used shared healthy tracking for routing, safety and terminal hold. Early-offset arrival followed withdrawal. Each method–condition comparison has two physical runs from previously exposed input seeds and one frozen actor.

`supplementary_tables/` provides the complete tabular record and an index connecting table identifiers, captions and source objects. The current manuscript gives the methods, interpretation and operating conditions; the numbered tables remain available in the archives.

## Third-party materials and reuse

Original UTIAS MR.CLAM data are available from [the dataset provider](https://asrl.utias.utoronto.ca/datasets/mrclam/).

Raw Robotarium MAT files, platform logs, qualification records and videos are held outside this public package. Dependency installations and publisher reference PDFs are also outside the download set.

Third-party source and notice files retain their original license scope. VMAS and Robotarium software have different licenses. Consult `THIRD_PARTY_NOTICES.md` and the archive's `legal/` folders. The existing project notice is retained in its original scope. A single replacement license is not assigned to the entire collection.

Historical `ACCESS_STATUS.json` and preparation notes are retained inside the frozen payload for identity checks. Their local-candidate timestamps precede this public research release. Current download locations and file hashes are recorded here.

Final manuscript authorship and bibliographic citation details will be added after author confirmation.
