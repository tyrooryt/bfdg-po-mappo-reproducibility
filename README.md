# BFDG-PO-MAPPO research artifacts

Research materials for **Fault-Diagnosis-Gated Predict-Only State Estimation for Decentralized Multi-Agent Navigation**.

This repository links diagnostic evidence and measurement-update choices to decentralized navigation outcomes. It contains reporting data, selected frozen source code and download instructions for the saved-record/model archive.

## Downloads

| Fixed release | Contents |
| --- | --- |
| [Simulation reproducibility](https://github.com/tyrooryt/bfdg-po-mappo-reproducibility/releases/tag/repro-2026-12-01) | Frozen models, saved simulation inputs and scoring scripts for reproducing the reported comparisons. |
| [Robotarium hardware data](https://github.com/tyrooryt/bfdg-po-mappo-reproducibility/releases/tag/hardware-tables-2026-12-03) | Figure 4 position-error traces, Table S37, run-level results for the additional hardware experiments and a numbered table index. |

### Using the simulation archives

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

The December 1 reporting snapshot corresponds to manuscript revision v11. The independent-training, 32,000-run interface and 6,000-run evidence comparisons have different protocols.

`source_data/` contains 20 original-gate Robotarium run summaries, the recovery curves and the main engineering tables. The physical controller used shared healthy tracking for routing, safety and terminal hold. Early-offset arrival followed withdrawal. Each method–condition comparison has two physical runs from previously exposed input seeds and one frozen actor.

`supplementary_tables/` provides the complete tabular record and an index connecting table identifiers, captions and source objects. The manuscript and its supplementary PDF supply the methods, scientific interpretation and operating conditions.

## Third-party materials and reuse

Original UTIAS MR.CLAM data are available from [the dataset provider](https://asrl.utias.utoronto.ca/datasets/mrclam/).

Raw Robotarium MAT files, platform logs, qualification records and videos are held outside this public package. Dependency installations and publisher reference PDFs are also outside the download set.

Third-party source and notice files retain their original license scope. VMAS and Robotarium software have different licenses. Consult `THIRD_PARTY_NOTICES.md` and the archive's `legal/` folders. The existing project notice is retained in its original scope. A single replacement license is not assigned to the entire collection.

Historical `ACCESS_STATUS.json` and preparation notes are retained inside the frozen payload for identity checks. Their local-candidate timestamps precede this public research release. Current download locations and file hashes are recorded here.

Final manuscript authorship and bibliographic citation details will be added after author confirmation.
