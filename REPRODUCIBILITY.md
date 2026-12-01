# Reproduction guide

## Reporting checks

Extract both release assets into the same root directory. The reporting entry uses the Python standard library.

```text
python -B processed_review_package/scripts/verify_processed_package.py
```

## Saved-record checks

Use the versions in `requirements-rescore.txt`. The entry scores saved arrays and retains the original actor-level units.

```text
python reviewer_reproduction/scripts/verify_identity.py
python reviewer_reproduction/scripts/rescore_saved_traces.py --output checks/rescore_new
```

The 75 saved method–actor–condition records correspond to the earlier 6,000 executions. Scoring those records does not create additional experimental replications.

## Selected fixed-input computations

Use the versions in `requirements-fixed-input.txt`. The historical tested PyTorch build was CPU-only. NumPy versions differ from the saved-record scoring environment.

```text
python -I -B scripts/verify_minimal_execution_v5.py --output execution_reproduction/checks/new_check
```

This entry covers actor 230923, smooth_bias and position_bias, with NN23, T23_03 and NIS_05. The original receipt reports 8,640 field checks and 10,828,800 scalar comparisons. These are implementation comparisons on recorded inputs.

Complete time alignment, units, model identities, tolerances and limits are in the package READMEs and contracts. Their historical source paths are provenance. Runtime data paths derive from the extracted package location.

## Physical and auxiliary interfaces

The current source-data snapshot reports the 20 completed original-gate physical runs. Per-run safety protection, measurement timing and arrival conditions are documented in the manuscript. The UTIAS estimator and timing adapters have separate interfaces. Their reporting checks must be interpreted with those study-specific endpoints.

## Supplementary table files

See `supplementary_tables/INDEX.csv` and `supplementary_tables/FILE_MANIFEST.json` after extracting the companion archive. Original table objects and cells are also retained in a structured JSON export. File hashes accompany the release.
