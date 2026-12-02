# Supplementary tables

Use the table number cited in the paper. Each heading identifies the corresponding supplement section. The December 1 release contains the original bilingual CSV and JSON exports. Table S37 and Figure 4 include subsequent hardware returns.

[Original release](https://github.com/tyrooryt/bfdg-po-mappo-reproducibility/releases/tag/repro-2026-12-01) · [Figure 4 source](Figure4_hardware_traces.csv) · [Table S37 cells](Table_S37.csv) · [Run-level endpoints and denominators](Hardware_additional_runs.csv)

[Table S1](#table-s1) · 
[Table S2](#table-s2) · 
[Table S3](#table-s3) · 
[Table S4a](#table-s4a) · 
[Table S4b](#table-s4b) · 
[Table S4c](#table-s4c) · 
[Table S5](#table-s5) · 
[Table S6](#table-s6) · 
[Table S6b](#table-s6b) · 
[Table S7](#table-s7) · 
[Table S7b](#table-s7b) · 
[Table S7c](#table-s7c) · 
[Table S8](#table-s8) · 
[Table S9](#table-s9) · 
[Table S10](#table-s10) · 
[Table S11](#table-s11) · 
[Table S12](#table-s12) · 
[Table S12b](#table-s12b) · 
[Table S12c](#table-s12c) · 
[Table S13](#table-s13) · 
[Table S13b](#table-s13b) · 
[Table S13c](#table-s13c) · 
[Table S13d](#table-s13d) · 
[Table S14](#table-s14) · 
[Table S15](#table-s15) · 
[Table S16](#table-s16) · 
[Table S17](#table-s17) · 
[Table S18](#table-s18) · 
[Table S19](#table-s19) · 
[Table S20](#table-s20) · 
[Table S21](#table-s21) · 
[Table S22](#table-s22) · 
[Table S23](#table-s23) · 
[Table S24](#table-s24) · 
[Table S25](#table-s25) · 
[Table S26](#table-s26) · 
[Table S27](#table-s27) · 
[Table S28](#table-s28) · 
[Table S29](#table-s29) · 
[Table S30](#table-s30) · 
[Table S31a](#table-s31a) · 
[Table S31b](#table-s31b) · 
[Table S32a](#table-s32a) · 
[Table S32b](#table-s32b) · 
[Table S32c](#table-s32c) · 
[Table S33a](#table-s33a) · 
[Table S33b](#table-s33b) · 
[Table S33c](#table-s33c) · 
[Table S33d](#table-s33d) · 
[Table S33e](#table-s33e) · 
[Table S34](#table-s34) · 
[Table S35](#table-s35) · 
[Table S36](#table-s36) · 
[Table S37](#table-s37) · 

## Table S1

Supplement §7 Complete primary and safety results

Table S1. Separate four-agent main suite

| Method | Clean % | Fault mean % | Bias/combined % | Stress % | Extremes % |
| --- | --- | --- | --- | --- | --- |
| Raw MAPPO | 91.625 ± 3.236 | 26.488 ± 1.407 | 12.063 ± 1.500 | 5.094 ± 0.938 | 12.312 ± 1.252 |
| Standard KF | 90.750 ± 2.281 | 47.812 ± 2.226 | 23.688 ± 3.279 | 10.047 ± 0.919 | 12.281 ± 1.301 |
| Rule fault belief | 91.188 ± 2.353 | 72.150 ± 1.347 | 42.094 ± 1.533 | 19.281 ± 0.447 | 17.250 ± 0.650 |
| Three-class likelihood | 92.625 ± 1.050 | 89.462 ± 0.713 | 86.156 ± 1.972 | 70.797 ± 0.652 | 66.656 ± 1.310 |
| Binary + hidden bias | 91.000 ± 1.931 | 91.137 ± 1.660 | 90.375 ± 3.057 | 84.797 ± 1.856 | 83.844 ± 2.247 |

## Table S2

Supplement §7 Complete primary and safety results

Table S2. Safety outcomes: clean

| Method | Arrival % | Native contact % | Sampled contact % | Contact-free arrival % | Overlap % | Min centre m |
| --- | --- | --- | --- | --- | --- | --- |
| Raw MAPPO | 91.625 ± 2.332 | 16.062 ± 3.648 | 17.438 ± 2.674 | 77.562 ± 2.158 | 15.500 ± 3.628 | 0.284 ± 0.004 |
| Standard KF | 90.500 ± 2.020 | 9.375 ± 2.243 | 11.000 ± 2.571 | 82.125 ± 2.543 | 9.000 ± 2.269 | 0.293 ± 0.003 |
| NIS-KF | 90.188 ± 1.934 | 10.250 ± 3.325 | 11.938 ± 4.059 | 81.188 ± 3.228 | 9.812 ± 3.413 | 0.292 ± 0.008 |
| t-reweighted KF | 92.188 ± 1.190 | 10.875 ± 5.065 | 12.125 ± 4.787 | 82.000 ± 4.030 | 10.500 ± 4.612 | 0.291 ± 0.007 |
| MKF-Mix | 90.688 ± 1.759 | 10.062 ± 2.158 | 11.625 ± 2.533 | 81.000 ± 3.220 | 9.750 ± 2.374 | 0.292 ± 0.006 |
| BFDG-PO | 91.438 ± 1.843 | 10.062 ± 1.814 | 11.938 ± 1.787 | 81.875 ± 2.441 | 10.188 ± 1.857 | 0.290 ± 0.004 |

Table S2. Safety outcomes: dropout

| Method | Arrival % | Native contact % | Sampled contact % | Contact-free arrival % | Overlap % | Min centre m |
| --- | --- | --- | --- | --- | --- | --- |
| Raw MAPPO | 8.250 ± 3.567 | 8.812 ± 1.456 | 9.750 ± 1.521 | 8.250 ± 3.567 | 8.562 ± 1.373 | 0.298 ± 0.004 |
| Standard KF | 92.062 ± 2.149 | 8.062 ± 1.178 | 9.625 ± 1.315 | 84.562 ± 2.406 | 7.750 ± 1.553 | 0.294 ± 0.003 |
| NIS-KF | 91.562 ± 2.688 | 8.688 ± 3.009 | 10.125 ± 3.581 | 82.812 ± 2.548 | 8.500 ± 3.025 | 0.293 ± 0.005 |
| t-reweighted KF | 92.250 ± 1.135 | 9.812 ± 2.730 | 10.688 ± 3.089 | 83.250 ± 2.639 | 9.750 ± 2.683 | 0.291 ± 0.006 |
| MKF-Mix | 92.625 ± 1.762 | 8.938 ± 2.818 | 9.938 ± 2.984 | 84.125 ± 1.981 | 8.875 ± 2.721 | 0.294 ± 0.004 |
| BFDG-PO | 92.250 ± 0.922 | 9.500 ± 2.895 | 11.188 ± 3.524 | 82.812 ± 2.539 | 9.562 ± 3.010 | 0.291 ± 0.003 |

Table S2. Safety outcomes: delay

| Method | Arrival % | Native contact % | Sampled contact % | Contact-free arrival % | Overlap % | Min centre m |
| --- | --- | --- | --- | --- | --- | --- |
| Raw MAPPO | 89.438 ± 3.273 | 16.875 ± 3.501 | 18.438 ± 3.125 | 74.875 ± 2.835 | 16.188 ± 3.251 | 0.280 ± 0.007 |
| Standard KF | 90.375 ± 2.628 | 10.750 ± 2.396 | 11.812 ± 1.981 | 81.438 ± 2.227 | 10.562 ± 2.279 | 0.291 ± 0.004 |
| NIS-KF | 91.812 ± 0.677 | 10.188 ± 3.844 | 11.750 ± 3.648 | 82.000 ± 2.835 | 9.875 ± 3.621 | 0.292 ± 0.007 |
| t-reweighted KF | 93.250 ± 1.262 | 12.125 ± 4.218 | 13.125 ± 4.116 | 82.562 ± 3.538 | 12.062 ± 3.760 | 0.290 ± 0.008 |
| MKF-Mix | 91.375 ± 1.971 | 11.312 ± 2.415 | 12.687 ± 2.978 | 81.250 ± 2.760 | 11.250 ± 2.697 | 0.290 ± 0.008 |
| BFDG-PO | 92.312 ± 1.959 | 13.750 ± 1.939 | 15.812 ± 1.618 | 78.875 ± 0.523 | 13.250 ± 1.408 | 0.287 ± 0.002 |

Table S2. Safety outcomes: outlier

| Method | Arrival % | Native contact % | Sampled contact % | Contact-free arrival % | Overlap % | Min centre m |
| --- | --- | --- | --- | --- | --- | --- |
| Raw MAPPO | 10.500 ± 4.254 | 20.875 ± 3.823 | 22.125 ± 3.559 | 9.812 ± 4.078 | 20.188 ± 3.540 | 0.266 ± 0.007 |
| Standard KF | 11.812 ± 1.746 | 13.375 ± 2.523 | 14.875 ± 3.304 | 11.500 ± 1.814 | 13.188 ± 2.737 | 0.275 ± 0.005 |
| NIS-KF | 7.375 ± 1.618 | 13.375 ± 3.674 | 14.375 ± 3.387 | 7.000 ± 1.492 | 12.937 ± 3.526 | 0.276 ± 0.006 |
| t-reweighted KF | 9.938 ± 2.683 | 16.375 ± 3.863 | 18.500 ± 3.720 | 8.875 ± 2.216 | 15.750 ± 3.728 | 0.268 ± 0.005 |
| MKF-Mix | 14.938 ± 1.645 | 11.375 ± 3.993 | 13.125 ± 3.730 | 13.875 ± 1.648 | 11.375 ± 3.780 | 0.278 ± 0.005 |
| BFDG-PO | 91.625 ± 1.114 | 11.562 ± 2.471 | 13.312 ± 2.068 | 80.000 ± 2.856 | 11.688 ± 2.149 | 0.290 ± 0.003 |

Table S2. Safety outcomes: bias

| Method | Arrival % | Native contact % | Sampled contact % | Contact-free arrival % | Overlap % | Min centre m |
| --- | --- | --- | --- | --- | --- | --- |
| Raw MAPPO | 3.438 ± 1.148 | 17.125 ± 2.859 | 18.312 ± 2.506 | 3.188 ± 1.046 | 16.250 ± 2.838 | 0.272 ± 0.002 |
| Standard KF | 4.438 ± 1.114 | 9.562 ± 2.303 | 11.438 ± 1.959 | 4.125 ± 0.973 | 9.438 ± 1.944 | 0.282 ± 0.001 |
| NIS-KF | 3.875 ± 1.572 | 10.312 ± 2.318 | 12.062 ± 3.122 | 3.625 ± 1.492 | 9.875 ± 1.830 | 0.283 ± 0.007 |
| t-reweighted KF | 4.125 ± 0.973 | 12.312 ± 2.953 | 13.688 ± 3.205 | 3.812 ± 1.135 | 12.000 ± 2.675 | 0.280 ± 0.006 |
| MKF-Mix | 3.438 ± 0.383 | 10.125 ± 1.408 | 12.562 ± 1.630 | 3.188 ± 0.342 | 10.000 ± 1.269 | 0.282 ± 0.004 |
| BFDG-PO | 91.750 ± 0.873 | 10.625 ± 2.061 | 11.812 ± 1.315 | 82.250 ± 1.759 | 10.312 ± 1.593 | 0.292 ± 0.004 |

Table S2. Safety outcomes: combined

| Method | Arrival % | Native contact % | Sampled contact % | Contact-free arrival % | Overlap % | Min centre m |
| --- | --- | --- | --- | --- | --- | --- |
| Raw MAPPO | 22.625 ± 5.232 | 16.000 ± 2.269 | 17.438 ± 1.787 | 20.750 ± 4.488 | 15.375 ± 2.343 | 0.275 ± 0.003 |
| Standard KF | 44.750 ± 5.046 | 11.750 ± 2.115 | 13.250 ± 2.216 | 41.812 ± 5.208 | 11.438 ± 1.909 | 0.280 ± 0.003 |
| NIS-KF | 42.312 ± 3.230 | 12.250 ± 4.710 | 13.375 ± 3.849 | 38.562 ± 2.115 | 11.875 ± 4.262 | 0.281 ± 0.007 |
| t-reweighted KF | 44.062 ± 3.724 | 14.812 ± 3.608 | 16.062 ± 3.793 | 39.375 ± 2.286 | 14.000 ± 3.025 | 0.278 ± 0.006 |
| MKF-Mix | 46.812 ± 2.876 | 12.188 ± 2.490 | 13.625 ± 2.583 | 42.438 ± 2.030 | 12.250 ± 2.030 | 0.281 ± 0.006 |
| BFDG-PO | 93.312 ± 0.356 | 12.375 ± 2.970 | 14.000 ± 2.876 | 81.438 ± 2.476 | 12.000 ± 2.592 | 0.285 ± 0.004 |

Table S2. Safety outcomes: fault_mean

| Method | Arrival % | Native contact % | Sampled contact % | Contact-free arrival % | Overlap % | Min centre m |
| --- | --- | --- | --- | --- | --- | --- |
| Raw MAPPO | 26.850 ± 2.917 | 15.937 ± 2.340 | 17.212 ± 2.116 | 23.375 ± 2.777 | 15.313 ± 2.203 | 0.278 ± 0.004 |
| Standard KF | 48.688 ± 1.666 | 10.700 ± 1.381 | 12.200 ± 1.443 | 44.688 ± 1.400 | 10.475 ± 1.245 | 0.284 ± 0.002 |
| NIS-KF | 47.387 ± 1.198 | 10.963 ± 3.215 | 12.338 ± 3.266 | 42.800 ± 0.584 | 10.612 ± 3.002 | 0.285 ± 0.006 |
| t-reweighted KF | 48.725 ± 0.671 | 13.087 ± 3.055 | 14.412 ± 3.150 | 43.575 ± 1.165 | 12.712 ± 2.811 | 0.282 ± 0.006 |
| MKF-Mix | 49.837 ± 1.150 | 10.787 ± 2.162 | 12.387 ± 2.376 | 44.975 ± 0.740 | 10.750 ± 2.128 | 0.285 ± 0.005 |
| BFDG-PO | 92.250 ± 0.309 | 11.562 ± 1.758 | 13.225 ± 1.774 | 81.075 ± 1.333 | 11.363 ± 1.562 | 0.289 ± 0.002 |

## Table S3

Supplement §5 Training and fault specifications

Table S3. MAPPO training configuration

| Item | Frozen setting |
| --- | --- |
| Budget | 10,000,000 target / 10,002,240 terminal environment steps |
| Vector environments | 48; eight each of six standard conditions |
| Rollout / horizon | 60 steps |
| Discount / GAE | 0.99 / 0.95 |
| PPO clip / epochs | 0.2 / 3 |
| Actor / critic learning rate | 0.0003 / 0.0005 |
| Adam epsilon / entropy | 0.00001 / 0.005 |
| Actor / critic minibatch | 4096 / 2048 |
| Gradient norm cap | 0.5 |
| Training / evaluation action | Sample / deterministic tanh(mean) |

## Table S4a

Supplement §5 Training and fault specifications

Table S4a. Six standard conditions

| Condition | Definition |
| --- | --- |
| clean | Independent nominal Gaussian noise N(0, 0.01²) per state coordinate; no injected fault. |
| dropout | Fault blocks mark the measurement absent and fill all four coordinates with NaN. |
| delay | Each block uses an integer age drawn uniformly from {1,2,3} control steps. The corresponding historical truth receives current nominal noise. |
| outlier | Each coordinate and frame receives an independent random sign and magnitude U[0.65,1.25]. |
| bias | Per block, coordinate offset magnitude U[0.16,0.30] with independent signs, plus cumulative N(0,0.003²) drift per step. |
| combined | At each new fault block, select uniformly from dropout, delay, outlier and bias. The modes are not all active simultaneously. |

## Table S4b

Supplement §5 Training and fault specifications

Table S4b. Four stronger fault conditions

| Stress condition | Transformation |
| --- | --- |
| bias_scale_1p5 | Scale the entire standard bias path by 1.5. |
| bias_fast_drift | Keep the first bias vector and multiply subsequent drift increments from it by 2. |
| bias_long | One bias block starts uniformly at steps 10–18 and persists to the episode end. |
| combined_bias_scale_1p5 | Standard combined schedule; only its bias vectors are multiplied by 1.5. |

## Table S4c

Supplement §5 Training and fault specifications

Table S4c. Fourteen fault-surface conditions

| Surface conditions | Transformation |
| --- | --- |
| magnitude_0p5 / 1p0 / 1p5 / 2p0 | Standard bias path ×0.5 / ×1 / ×1.5 / ×2. |
| drift_0p5 / 1p0 / 2p0 / 4p0 | Retain each block first vector; scale deviations from it by 0.5 / 1 / 2 / 4. |
| duration_short | One block, duration drawn uniformly from 4–6 steps. |
| duration_standard | Unmodified repeated standard bias schedule. |
| duration_long | One block, duration drawn uniformly from 24–32 steps. |
| duration_persistent | One block through the remaining horizon. |
| bias_independent | Standard independent per-agent schedules and offsets. |
| bias_common_mode | Broadcast agent 0 mode and bias path to all agents in the same environment; nominal noise stays independently drawn. |

## Table S5

Supplement §7 Complete primary and safety results

Table S5. Strong-filter composites by training seed

| Method | Metric | 230923 | 230924 | 230925 | 230926 | 230927 | Mean ± SD % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Standard KF | Clean | 89.062 | 90.000 | 88.438 | 93.438 | 91.562 | 90.500 ± 2.020 |
| NIS-KF | Clean | 89.375 | 90.312 | 87.812 | 90.312 | 93.125 | 90.188 ± 1.934 |
| t-reweighted KF | Clean | 90.625 | 91.250 | 92.812 | 93.438 | 92.812 | 92.188 ± 1.190 |
| MKF-Mix | Clean | 89.688 | 92.188 | 91.250 | 88.125 | 92.188 | 90.688 ± 1.759 |
| BFDG-PO | Clean | 90.000 | 89.375 | 92.812 | 91.250 | 93.750 | 91.438 ± 1.843 |
| Standard KF | Fault mean | 49.375 | 49.813 | 46.000 | 50.062 | 48.187 | 48.688 ± 1.666 |
| NIS-KF | Fault mean | 46.312 | 48.625 | 47.563 | 46.000 | 48.438 | 47.388 ± 1.198 |
| t-reweighted KF | Fault mean | 48.000 | 49.062 | 49.188 | 48.000 | 49.375 | 48.725 ± 0.671 |
| MKF-Mix | Fault mean | 49.688 | 50.125 | 50.812 | 47.938 | 50.625 | 49.837 ± 1.150 |
| BFDG-PO | Fault mean | 91.938 | 92.312 | 92.750 | 92.125 | 92.125 | 92.250 ± 0.309 |
| Standard KF | Bias + comb. | 26.094 | 27.500 | 20.156 | 25.781 | 23.438 | 24.594 ± 2.878 |
| NIS-KF | Bias + comb. | 21.562 | 24.531 | 22.969 | 21.562 | 24.844 | 23.094 ± 1.568 |

Table S5. Strong-filter composites by training seed (continued 2)

| Method | Metric | 230923 | 230924 | 230925 | 230926 | 230927 | Mean ± SD % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| t-reweighted KF | Bias + comb. | 24.062 | 25.938 | 23.750 | 22.031 | 24.688 | 24.094 ± 1.425 |
| MKF-Mix | Bias + comb. | 24.219 | 26.875 | 25.938 | 23.281 | 25.312 | 25.125 ± 1.412 |
| BFDG-PO | Bias + comb. | 92.500 | 92.812 | 93.125 | 92.344 | 91.875 | 92.531 ± 0.474 |
| Standard KF | Stress | 9.922 | 11.641 | 9.297 | 11.250 | 9.453 | 10.312 ± 1.068 |
| NIS-KF | Stress | 10.078 | 10.625 | 9.766 | 8.750 | 8.281 | 9.500 ± 0.964 |
| t-reweighted KF | Stress | 9.688 | 10.312 | 11.094 | 8.828 | 9.609 | 9.906 ± 0.848 |
| MKF-Mix | Stress | 9.844 | 10.625 | 9.453 | 9.453 | 8.906 | 9.656 ± 0.636 |
| BFDG-PO | Stress | 85.703 | 84.609 | 85.078 | 85.156 | 85.391 | 85.188 ± 0.404 |
| Standard KF | Extremes | 12.188 | 11.719 | 11.719 | 12.031 | 11.250 | 11.781 ± 0.360 |
| NIS-KF | Extremes | 12.031 | 12.188 | 12.031 | 10.938 | 11.406 | 11.719 ± 0.530 |
| t-reweighted KF | Extremes | 11.875 | 12.031 | 13.750 | 10.625 | 12.188 | 12.094 ± 1.114 |
| MKF-Mix | Extremes | 12.188 | 11.562 | 12.656 | 9.531 | 10.469 | 11.281 ± 1.276 |

Table S5. Strong-filter composites by training seed (continued 3)

| Method | Metric | 230923 | 230924 | 230925 | 230926 | 230927 | Mean ± SD % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BFDG-PO | Extremes | 84.844 | 84.531 | 85.469 | 84.844 | 83.125 | 84.562 ± 0.873 |

## Table S6

Supplement §8 Frozen actor mechanism interventions

Table S6. Frozen-actor mechanism substitutions

| Interface | Condition | Success % | Mixed-state RMSE |
| --- | --- | --- | --- |
| hard_predict_only | bias | 91.125 ± 0.753 | 0.015675 ± 0.000233 |
| hard_predict_only | clean | 92.562 ± 0.559 | 0.009311 ± 0.000028 |
| hard_predict_only | combined | 91.938 ± 0.559 | 0.020498 ± 0.000714 |
| hard_predict_only | duration_persistent | 64.875 ± 1.556 | 0.026927 ± 0.001154 |
| hard_predict_only | strong_bias | 91.687 ± 1.281 | 0.011659 ± 0.001359 |
| hard_predict_only | strong_combined | 93.125 ± 0.797 | 0.019711 ± 0.000448 |
| nis_hard_reject | bias | 7.125 ± 0.973 | 0.149663 ± 0.000030 |
| nis_hard_reject | clean | 92.562 ± 0.559 | 0.009208 ± 0.000000 |
| nis_hard_reject | combined | 68.750 ± 0.797 | 0.075208 ± 0.000127 |
| nis_hard_reject | duration_persistent | 0.250 ± 0.140 | 0.196182 ± 0.000012 |
| nis_hard_reject | strong_bias | 10.375 ± 0.464 | 0.168268 ± 0.000260 |
| nis_hard_reject | strong_combined | 64.312 ± 1.069 | 0.080301 ± 0.000144 |

Table S6. Frozen-actor mechanism substitutions (continued 2)

| Interface | Condition | Success % | Mixed-state RMSE |
| --- | --- | --- | --- |
| no_confirmation | bias | 90.938 ± 0.797 | 0.017223 ± 0.000379 |
| no_confirmation | clean | 92.562 ± 0.559 | 0.009310 ± 0.000029 |
| no_confirmation | combined | 91.875 ± 0.494 | 0.020998 ± 0.000814 |
| no_confirmation | duration_persistent | 60.438 ± 2.138 | 0.031509 ± 0.001426 |
| no_confirmation | strong_bias | 91.687 ± 1.281 | 0.011904 ± 0.001438 |
| no_confirmation | strong_combined | 93.125 ± 0.797 | 0.019762 ± 0.000526 |
| oracle_hard_reject | bias | 91.562 ± 0.733 | 0.008780 ± 0.000089 |
| oracle_hard_reject | clean | 92.562 ± 0.559 | 0.009208 ± 0.000000 |
| oracle_hard_reject | combined | 92.312 ± 0.719 | 0.018706 ± 0.000445 |
| oracle_hard_reject | duration_persistent | 86.250 ± 1.888 | 0.010012 ± 0.000564 |
| oracle_hard_reject | strong_bias | 91.562 ± 1.250 | 0.008881 ± 0.000291 |
| oracle_hard_reject | strong_combined | 93.000 ± 0.844 | 0.019152 ± 0.000340 |

Table S6. Frozen-actor mechanism substitutions (continued 3)

| Interface | Condition | Success % | Mixed-state RMSE |
| --- | --- | --- | --- |
| soft_r_inflation | bias | 27.437 ± 1.645 | 0.097586 ± 0.000037 |
| soft_r_inflation | clean | 92.625 ± 0.568 | 0.009257 ± 0.000020 |
| soft_r_inflation | combined | 52.625 ± 0.753 | 0.264965 ± 0.000056 |
| soft_r_inflation | duration_persistent | 0.250 ± 0.140 | 0.155187 ± 0.000053 |
| soft_r_inflation | strong_bias | 5.875 ± 0.895 | 0.144653 ± 0.000020 |
| soft_r_inflation | strong_combined | 45.500 ± 1.182 | 0.261409 ± 0.000089 |

## Table S6b

Supplement §8 Frozen actor mechanism interventions

Table S6b. Persistent confirmation paired differences

| Seed | Hard success % | No-confirm success % | Hard minus no-confirm pp |
| --- | --- | --- | --- |
| 230923 | 62.8125 | 57.5000 | 5.3125 |
| 230924 | 64.6875 | 60.6250 | 4.0625 |
| 230925 | 66.2500 | 61.5625 | 4.6875 |
| 230926 | 64.0625 | 59.3750 | 4.6875 |
| 230927 | 66.5625 | 63.1250 | 3.4375 |
| Mean / sample SD | NA | NA | 4.4375 ± 0.7126 |

## Table S7

Supplement §9 Scale transfer and finite horizon

Table S7. Same-suite native and cross-scale outcomes

| Target N | Deployment | Method | Clean % | Fault mean % | Bias/combined % | Stress % | Extremes % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 6 | native | Raw MAPPO | 70.104 ± 6.322 | 14.500 ± 2.939 | 2.760 ± 1.005 | 0.703 ± 0.271 | 4.271 ± 0.942 |
| 6 | native | Standard KF | 76.979 ± 2.887 | 33.958 ± 2.257 | 10.312 ± 1.690 | 2.891 ± 0.435 | 5.260 ± 0.942 |
| 6 | native | MKF-Mix | 69.583 ± 3.662 | 29.875 ± 1.068 | 7.500 ± 0.716 | 2.240 ± 0.520 | 4.792 ± 0.592 |
| 6 | native | BFDG-PO | 76.667 ± 2.545 | 74.375 ± 1.245 | 73.073 ± 0.861 | 65.964 ± 2.736 | 63.594 ± 2.817 |
| 6 | cross | Raw MAPPO | 78.021 ± 1.804 | 16.604 ± 0.904 | 3.073 ± 0.239 | 0.651 ± 0.163 | 4.896 ± 1.310 |
| 6 | cross | Standard KF | 75.729 ± 3.702 | 35.083 ± 1.961 | 10.729 ± 1.097 | 2.995 ± 0.592 | 5.625 ± 0.312 |
| 6 | cross | MKF-Mix | 70.521 ± 9.070 | 30.083 ± 4.569 | 7.188 ± 1.901 | 2.109 ± 0.282 | 4.167 ± 0.705 |
| 6 | cross | BFDG-PO | 73.021 ± 8.042 | 69.188 ± 6.118 | 69.167 ± 7.445 | 62.500 ± 4.961 | 60.052 ± 4.791 |
| 8 | native | Raw MAPPO | 48.542 ± 5.981 | 9.333 ± 1.439 | 0.521 ± 0.239 | 0.104 ± 0.045 | 2.344 ± 0.625 |
| 8 | native | Standard KF | 54.062 ± 2.441 | 22.125 ± 1.832 | 3.125 ± 0.313 | 0.964 ± 0.239 | 2.760 ± 0.239 |
| 8 | native | MKF-Mix | 42.188 ± 12.204 | 17.812 ± 5.456 | 1.823 ± 0.861 | 0.547 ± 0.282 | 1.771 ± 1.263 |
| 8 | native | BFDG-PO | 46.042 ± 7.331 | 46.333 ± 8.245 | 46.198 ± 7.283 | 39.349 ± 6.513 | 37.448 ± 5.395 |

Table S7. Same-suite native and cross-scale outcomes (continued 2)

| Target N | Deployment | Method | Clean % | Fault mean % | Bias/combined % | Stress % | Extremes % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 8 | cross | Raw MAPPO | 39.375 ± 9.823 | 7.583 ± 2.804 | 0.156 ± 0.000 | 0.052 ± 0.045 | 1.823 ± 0.239 |
| 8 | cross | Standard KF | 46.771 ± 4.905 | 20.271 ± 1.992 | 2.396 ± 1.214 | 0.859 ± 0.234 | 2.500 ± 0.716 |
| 8 | cross | MKF-Mix | 39.167 ± 4.944 | 16.500 ± 1.090 | 1.979 ± 0.738 | 0.573 ± 0.163 | 2.135 ± 0.239 |
| 8 | cross | BFDG-PO | 46.875 ± 1.624 | 50.292 ± 1.844 | 50.990 ± 1.347 | 42.839 ± 2.422 | 40.000 ± 3.634 |

## Table S7b

Supplement §9 Scale transfer and finite horizon

Table S7b. Archived cross-deployment paired contrasts

| Target | Metric | Comparator | Difference pp | Seed SD pp | Bootstrap 95% CI pp |
| --- | --- | --- | --- | --- | --- |
| 6 | clean | Raw MAPPO | -5.0000 | 9.1590 | [-15.3125, 2.1875] |
| 6 | clean | Standard KF | -2.7083 | 7.0318 | [-9.6875, 4.3750] |
| 6 | clean | MKF-Mix | 2.5000 | 9.7628 | [-3.7500, 13.7500] |
| 6 | standard_robust | Raw MAPPO | 52.5833 | 5.2150 | [46.5625, 55.6875] |
| 6 | standard_robust | Standard KF | 34.1042 | 5.8042 | [27.8125, 39.2500] |
| 6 | standard_robust | MKF-Mix | 39.1042 | 4.4766 | [35.7500, 44.1875] |
| 6 | bias_combined | Raw MAPPO | 66.0938 | 7.2079 | [57.9688, 71.7188] |
| 6 | bias_combined | Standard KF | 58.4375 | 6.4405 | [51.0938, 63.1250] |
| 6 | bias_combined | MKF-Mix | 61.9792 | 6.4506 | [54.5312, 65.7813] |
| 6 | strong_ood | Raw MAPPO | 61.8490 | 5.0585 | [56.4062, 66.4062] |
| 6 | strong_ood | Standard KF | 59.5052 | 4.8136 | [54.5312, 64.1406] |
| 6 | strong_ood | MKF-Mix | 60.3906 | 4.8431 | [55.2344, 64.8438] |

Table S7b. Archived cross-deployment paired contrasts (continued 2)

| Target | Metric | Comparator | Difference pp | Seed SD pp | Bootstrap 95% CI pp |
| --- | --- | --- | --- | --- | --- |
| 6 | surface_extremes | Raw MAPPO | 55.1562 | 6.0837 | [48.2812, 59.8437] |
| 6 | surface_extremes | Standard KF | 54.4271 | 4.5724 | [49.3750, 58.2812] |
| 6 | surface_extremes | MKF-Mix | 55.8854 | 4.7143 | [50.4687, 59.0625] |
| 8 | clean | Raw MAPPO | 7.5000 | 10.5558 | [1.2500, 19.6875] |
| 8 | clean | Standard KF | 0.1042 | 6.1264 | [-5.6250, 6.5625] |
| 8 | clean | MKF-Mix | 7.7083 | 3.4422 | [4.3750, 11.2500] |
| 8 | standard_robust | Raw MAPPO | 42.7083 | 3.6988 | [39.3750, 46.6875] |
| 8 | standard_robust | Standard KF | 30.0208 | 3.7051 | [26.1250, 33.5000] |
| 8 | standard_robust | MKF-Mix | 33.7917 | 1.6469 | [32.4375, 35.6250] |
| 8 | bias_combined | Raw MAPPO | 50.8333 | 1.3471 | [49.3750, 52.0312] |
| 8 | bias_combined | Standard KF | 48.5938 | 2.4407 | [45.7812, 50.1562] |
| 8 | bias_combined | MKF-Mix | 49.0104 | 1.2726 | [48.1250, 50.4687] |

Table S7b. Archived cross-deployment paired contrasts (continued 3)

| Target | Metric | Comparator | Difference pp | Seed SD pp | Bootstrap 95% CI pp |
| --- | --- | --- | --- | --- | --- |
| 8 | strong_ood | Raw MAPPO | 42.7865 | 2.4610 | [40.3125, 45.2344] |
| 8 | strong_ood | Standard KF | 41.9792 | 2.5512 | [39.2969, 44.3750] |
| 8 | strong_ood | MKF-Mix | 42.2656 | 2.5781 | [39.6875, 44.8438] |
| 8 | surface_extremes | Raw MAPPO | 38.1771 | 3.5298 | [34.8438, 41.8750] |
| 8 | surface_extremes | Standard KF | 37.5000 | 4.2043 | [34.0625, 42.1875] |
| 8 | surface_extremes | MKF-Mix | 37.8646 | 3.6854 | [34.3750, 41.7188] |

## Table S7c

Supplement §9 Scale transfer and finite horizon

Table S7c. Archived BFDG cross minus native contrasts

| Target | Metric | Difference pp | Bootstrap 95% CI pp |
| --- | --- | --- | --- |
| 6 | clean | -3.6458 | [-12.7083, 2.7083] |
| 6 | standard_robust | -5.1875 | [-12.2292, -0.8750] |
| 6 | bias_combined | -3.9062 | [-12.0312, 1.7188] |
| 6 | strong_ood | -3.4635 | [-8.8542, 1.6146] |
| 6 | surface_extremes | -3.5417 | [-8.9062, 1.3542] |
| 8 | clean | 0.8333 | [-5.0000, 9.0625] |
| 8 | standard_robust | 3.9583 | [-2.3958, 13.1042] |
| 8 | bias_combined | 4.7917 | [-0.4688, 12.8646] |
| 8 | strong_ood | 3.4896 | [-2.3958, 10.1562] |
| 8 | surface_extremes | 2.5521 | [-3.1250, 8.7500] |

## Table S8

Supplement §9 Scale transfer and finite horizon

Table S8. Finite-horizon stress audit

| Method | Condition | Horizon | Success by 60 % | Final success % | Final RMSE | Max predict-only steps |
| --- | --- | --- | --- | --- | --- | --- |
| BFDG-PO | clean | 60 | 92.125 ± 0.948 | 92.125 ± 0.948 | 0.009086 ± 0.000001 | 0.717500 ± 0.047062 |
| BFDG-PO | clean | 120 | 92.125 ± 0.948 | 97.125 ± 0.713 | 0.008992 ± 0.000000 | 0.728750 ± 0.051273 |
| BFDG-PO | clean | 240 | 92.125 ± 0.948 | 97.125 ± 0.713 | 0.009090 ± 0.000000 | 0.728750 ± 0.051273 |
| BFDG-PO | duration_persistent | 60 | 64.750 ± 2.850 | 64.750 ± 2.850 | 0.029842 ± 0.001573 | 48.420000 ± 0.039131 |
| BFDG-PO | duration_persistent | 120 | 64.750 ± 2.850 | 69.875 ± 2.554 | 0.034068 ± 0.001395 | 108.367500 ± 0.045586 |
| BFDG-PO | duration_persistent | 240 | 64.750 ± 2.850 | 69.875 ± 2.554 | 0.044899 ± 0.001255 | 228.216250 ± 0.038679 |
| Raw MAPPO | clean | 60 | 92.125 ± 1.046 | 92.125 ± 1.046 | 0.009885 ± 0.000000 | 0.000000 ± 0.000000 |
| Raw MAPPO | clean | 120 | 92.125 ± 1.046 | 97.750 ± 0.713 | 0.009808 ± 0.000000 | 0.000000 ± 0.000000 |
| Raw MAPPO | clean | 240 | 92.125 ± 1.046 | 97.750 ± 0.713 | 0.009880 ± 0.000000 | 0.000000 ± 0.000000 |
| Raw MAPPO | duration_persistent | 60 | 0.250 ± 0.342 | 0.250 ± 0.342 | 0.234894 ± 0.000000 | 0.000000 ± 0.000000 |
| Raw MAPPO | duration_persistent | 120 | 0.250 ± 0.342 | 0.250 ± 0.342 | 0.236519 ± 0.000000 | 0.000000 ± 0.000000 |
| Raw MAPPO | duration_persistent | 240 | 0.250 ± 0.342 | 0.250 ± 0.342 | 0.239237 ± 0.000000 | 0.000000 ± 0.000000 |

Table S8. Finite-horizon stress audit (continued 2)

| Method | Condition | Horizon | Success by 60 % | Final success % | Final RMSE | Max predict-only steps |
| --- | --- | --- | --- | --- | --- | --- |
| Standard KF | clean | 60 | 90.125 ± 1.618 | 90.125 ± 1.618 | 0.009086 ± 0.000001 | 0.000000 ± 0.000000 |
| Standard KF | clean | 120 | 90.125 ± 1.618 | 97.125 ± 0.559 | 0.008992 ± 0.000001 | 0.000000 ± 0.000000 |
| Standard KF | clean | 240 | 90.125 ± 1.618 | 97.625 ± 1.027 | 0.009089 ± 0.000000 | 0.000000 ± 0.000000 |
| Standard KF | duration_persistent | 60 | 0.250 ± 0.342 | 0.250 ± 0.342 | 0.233336 ± 0.000004 | 0.000000 ± 0.000000 |
| Standard KF | duration_persistent | 120 | 0.250 ± 0.342 | 0.250 ± 0.342 | 0.234931 ± 0.000002 | 0.000000 ± 0.000000 |
| Standard KF | duration_persistent | 240 | 0.250 ± 0.342 | 0.250 ± 0.342 | 0.237626 ± 0.000002 | 0.000000 ± 0.000000 |
| MKF-Mix | clean | 60 | 90.375 ± 1.505 | 90.375 ± 1.505 | 0.009085 ± 0.000000 | 0.000000 ± 0.000000 |
| MKF-Mix | clean | 120 | 90.375 ± 1.505 | 95.875 ± 0.948 | 0.008991 ± 0.000001 | 0.000000 ± 0.000000 |
| MKF-Mix | clean | 240 | 90.375 ± 1.505 | 96.125 ± 0.815 | 0.009088 ± 0.000000 | 0.000000 ± 0.000000 |
| MKF-Mix | duration_persistent | 60 | 0.500 ± 0.280 | 0.500 ± 0.280 | 0.233334 ± 0.000016 | 0.000000 ± 0.000000 |
| MKF-Mix | duration_persistent | 120 | 0.500 ± 0.280 | 0.500 ± 0.280 | 0.234931 ± 0.000012 | 0.000000 ± 0.000000 |
| MKF-Mix | duration_persistent | 240 | 0.500 ± 0.280 | 0.500 ± 0.280 | 0.237628 ± 0.000013 | 0.000000 ± 0.000000 |

## Table S9

Supplement §13 Negative qualification ledger

Table S9. Historical negative evidence

| Task / study | Retained finding | Interpretation |
| --- | --- | --- |
| Default mass-50 Transport | Raw clean learnability rejected; four 100k arms zero success. Zero-shot diagnostic precision 45.9%. | Not a positive second benchmark. |
| Flocking zero-shot | Diagnostic precision 36.2%; clean control inferior. | Likelihood transfer failed. |
| Flocking task-fitted / on-policy | Offline diagnosis/estimation gains did not yield successful observer-interface control; STOP_100K. | Estimator interface harmful under frequent feedback demand. |
| Passage qualification | Raw-clean qualification did not establish stable usable task success. | No four-method positive qualification claimed. |

## Table S10

Supplement §15 Reproduction coverage and provenance

Table S10. Historical primary-suite environment and current processed-check entry

| Table S10 item | Historical environment or current entry |
| --- | --- |
| Historical primary-suite platform | WSL2 Ubuntu 22.04.5 LTS; Ryzen 7 9700X, 8 cores / 16 threads |
| Historical primary-suite stack | Python 3.10.12; PyTorch 2.6.0+cpu; VMAS 1.5.2; NumPy 1.26.4 |
| Historical lock references | base_20261021/core/environment/environment.yml and requirements-lock.txt |
| Historical postprocessing entry | python scripts/reproduce_all.py (historical; not supplied at the current package root) |
| Current processed-summary check | python -B scripts/verify_processed_package.py (from processed_review_package) |

## Table S11

Supplement §10 Low rate deployment compatibility

Table S11. Cross-rate compatibility

| Interface | Packet profile | Clean % | Bias % | Combined % |
| --- | --- | --- | --- | --- |
| binary_diagnosis_interval_v3 | fixed_0p5hz_fresh | 90.500 ± 3.491 | 22.500 ± 4.760 | 55.500 ± 6.766 |
| binary_diagnosis_interval_v3 | fixed_10hz_fresh | 91.750 ± 4.294 | 91.750 ± 3.260 | 90.000 ± 5.229 |
| binary_diagnosis_interval_v3 | fixed_1hz_fresh | 90.750 ± 3.708 | 87.500 ± 2.652 | 88.500 ± 3.893 |
| binary_diagnosis_interval_v3 | fixed_1hz_naive_repeat | 91.250 ± 4.677 | 18.000 ± 2.592 | 48.750 ± 3.853 |
| binary_diagnosis_interval_v3 | fixed_2hz_fresh | 90.750 ± 4.012 | 92.500 ± 1.531 | 90.250 ± 4.627 |
| binary_diagnosis_interval_v3 | fixed_5hz_fresh | 91.750 ± 4.294 | 92.000 ± 2.271 | 91.500 ± 4.183 |
| binary_diagnosis_interval_v3 | mixed_fresh | 91.500 ± 4.276 | 90.000 ± 3.423 | 90.250 ± 4.793 |
| binary_diagnosis_only | fixed_0p5hz_fresh | 90.500 ± 3.491 | 1.500 ± 1.046 | 30.250 ± 2.404 |
| binary_diagnosis_only | fixed_10hz_fresh | 91.750 ± 4.294 | 91.750 ± 3.260 | 90.000 ± 5.229 |
| binary_diagnosis_only | fixed_1hz_fresh | 90.750 ± 3.708 | 11.000 ± 2.054 | 65.250 ± 3.354 |
| binary_diagnosis_only | fixed_1hz_naive_repeat | 91.250 ± 4.677 | 18.000 ± 2.592 | 55.000 ± 5.303 |
| binary_diagnosis_only | fixed_2hz_fresh | 90.750 ± 4.012 | 3.750 ± 1.976 | 71.750 ± 2.878 |

Table S11. Cross-rate compatibility (continued 2)

| Interface | Packet profile | Clean % | Bias % | Combined % |
| --- | --- | --- | --- | --- |
| binary_diagnosis_only | fixed_5hz_fresh | 91.750 ± 4.294 | 3.000 ± 1.677 | 72.500 ± 2.652 |
| binary_diagnosis_only | mixed_fresh | 91.500 ± 4.276 | 44.000 ± 4.873 | 76.250 ± 2.339 |
| binary_diagnosis_time_aware_v2 | fixed_0p5hz_fresh | 90.500 ± 3.491 | 10.500 ± 5.123 | 50.750 ± 5.047 |
| binary_diagnosis_time_aware_v2 | fixed_10hz_fresh | 91.750 ± 4.294 | 91.750 ± 3.260 | 90.000 ± 5.229 |
| binary_diagnosis_time_aware_v2 | fixed_1hz_fresh | 90.750 ± 3.708 | 64.500 ± 2.437 | 85.750 ± 2.271 |
| binary_diagnosis_time_aware_v2 | fixed_1hz_naive_repeat | 91.250 ± 4.677 | 18.000 ± 2.592 | 54.750 ± 5.823 |
| binary_diagnosis_time_aware_v2 | fixed_2hz_fresh | 91.000 ± 4.183 | 85.500 ± 6.162 | 90.000 ± 4.146 |
| binary_diagnosis_time_aware_v2 | fixed_5hz_fresh | 91.750 ± 4.294 | 92.000 ± 2.878 | 90.750 ± 4.809 |
| binary_diagnosis_time_aware_v2 | mixed_fresh | 91.500 ± 4.276 | 85.750 ± 3.260 | 90.000 ± 5.078 |

## Table S12

Supplement §11 Asynchronous rollback adapter and acceptance

Table S12. Twelve asynchronous digital-shadow conditions

| Condition | Success % | Return | Mixed-state RMSE |
| --- | --- | --- | --- |
| bias_10hz | 91.500 ± 5.108 | 4.034789 ± 0.061698 | 0.016473 ± 0.001123 |
| bias_20hz | 92.750 ± 3.236 | 4.032252 ± 0.058389 | 0.016572 ± 0.002203 |
| clean_10hz | 93.500 ± 3.469 | 4.035431 ± 0.057216 | 0.009367 ± 0.000093 |
| clean_20hz | 93.500 ± 3.791 | 4.032508 ± 0.063501 | 0.009381 ± 0.000088 |
| clean_50hz | 93.500 ± 4.541 | 4.039509 ± 0.065159 | 0.009366 ± 0.000079 |
| clean_blackout_recovery_20hz | 94.000 ± 2.404 | 4.031606 ± 0.072057 | 0.009155 ± 0.000230 |
| clean_burst_2_50hz | 92.750 ± 3.791 | 4.024614 ± 0.083543 | 0.008863 ± 0.000181 |
| clean_jitter_delay_reorder_20hz | 93.250 ± 3.708 | 4.033749 ± 0.066179 | 0.008837 ± 0.000122 |
| clean_random_1_50hz | 93.000 ± 3.377 | 4.021967 ± 0.087851 | 0.008935 ± 0.000165 |
| clean_utias_timing | 93.000 ± 3.491 | 4.016725 ± 0.101208 | 0.008899 ± 0.000299 |
| combined_10hz | 94.500 ± 3.601 | 4.045124 ± 0.071102 | 0.018279 ± 0.000690 |
| combined_random_async | 92.750 ± 4.089 | 4.019577 ± 0.074878 | 0.022076 ± 0.003164 |

## Table S12b

Supplement §11 Asynchronous rollback adapter and acceptance

Table S12b. Individual-seed engineering acceptance

| Seed | Comparison | Success delta pp | Return delta | RMSE ratio | Gate |
| --- | --- | --- | --- | --- | --- |
| 230923 | bias_20hz | 0.000 | 0.006489 | 0.978045 | PASS |
| 230923 | combined_random_async | -1.250 | -0.037330 | 1.206003 | PASS |
| 230924 | bias_20hz | 2.500 | 0.009206 | 1.271961 | FAIL |
| 230924 | combined_random_async | -1.250 | -0.044174 | 0.984942 | PASS |
| 230925 | bias_20hz | -2.500 | -0.011458 | 1.002717 | PASS |
| 230925 | combined_random_async | -3.750 | -0.018855 | 1.411522 | FAIL |
| 230926 | bias_20hz | 2.500 | -0.006696 | 0.835445 | PASS |
| 230926 | combined_random_async | -3.750 | -0.017407 | 1.197457 | PASS |
| 230927 | bias_20hz | 3.750 | -0.010227 | 0.964861 | PASS |
| 230927 | combined_random_async | 1.250 | -0.009969 | 1.230137 | PASS |

## Table S12c

Supplement §11 Asynchronous rollback adapter and acceptance

Table S12c. Seven clean seed-mean gates

| Condition | Allowed loss pp | Observed delta pp | RMSE ratio | Gate |
| --- | --- | --- | --- | --- |
| clean_20hz | 5.0 | 0.000 | 1.001429 | PASS |
| clean_50hz | 5.0 | 0.000 | 0.999828 | PASS |
| clean_blackout_recovery_20hz | 10.0 | 0.500 | 0.977371 | PASS |
| clean_burst_2_50hz | 5.0 | -0.750 | 0.946171 | PASS |
| clean_jitter_delay_reorder_20hz | 5.0 | -0.250 | 0.943334 | PASS |
| clean_random_1_50hz | 5.0 | -0.500 | 0.953834 | PASS |
| clean_utias_timing | 5.0 | -0.500 | 0.949975 | PASS |

## Table S13

Supplement §12 UTIAS held out evidence and alarm boundary

Table S13. One-shot UTIAS held-out estimation

| Hz cap | Clean hybrid m | Clean EKF m | Bias hybrid m | Bias EKF m | Clean high-risk fraction | Strong-bias recall |
| --- | --- | --- | --- | --- | --- | --- |
| 0.5 | 1.455888 | 2.620537 | 1.482840 | 2.965007 | 0.000000 | 0.366667 |
| 1.0 | 1.044198 | 1.906039 | 1.093803 | 2.884225 | 0.000000 | 0.600000 |
| 2.0 | 1.356037 | 1.640501 | 1.281926 | 2.752762 | 0.000000 | 0.700000 |
| 5.0 | 1.310368 | 1.634324 | 1.328071 | 2.199657 | 0.148642 | 0.866667 |
| 10.0 | 1.310368 | 1.634324 | 1.327878 | 2.198268 | 0.148642 | 0.866667 |

## Table S13b

Supplement §12 UTIAS held out evidence and alarm boundary

Table S13b. Held-out engineering checks

| Frozen check | Existing result |
| --- | --- |
| all_events_committed_once | True |
| strict_measurement_time_order | True |
| no_within_budget_late_rejection | True |
| actual_order_inversions_present | True |
| numeric_equivalence_le_1e_9 | True |
| zero_action_mismatches | True |
| finite_psd | True |
| clean_rmse_noninferior | True |
| common_bias_rmse_improves_5pct | True |
| no_confirmation_without_auxiliary | True |
| max_numeric_error | 0.0 |
| action_mismatches | 0 |

Table S13b. Held-out engineering checks (continued 2)

| Frozen check | Existing result |
| --- | --- |
| decision | SUPPORTED_SOFT_ASYNC_ON_HELDOUT |

## Table S13c

Supplement §12 UTIAS held out evidence and alarm boundary

Table S13c. UTIAS development results and alarm boundary

| Hz cap | Clean hybrid m | Clean EKF m | Bias hybrid m | Bias EKF m | Clean high-risk fraction | Strong-bias recall |
| --- | --- | --- | --- | --- | --- | --- |
| 0.5 | 0.331774 | 0.598171 | 0.370509 | 0.706018 | 0.000000 | 0.450000 |
| 1.0 | 0.350666 | 0.442391 | 0.368857 | 0.629410 | 0.000000 | 0.550000 |
| 2.0 | 0.320526 | 0.534471 | 0.381271 | 0.610586 | 0.000000 | 0.800000 |
| 5.0 | 0.340034 | 0.533679 | 0.374213 | 0.789534 | 0.038604 | 0.900000 |
| 10.0 | 0.339998 | 0.536861 | 0.374172 | 0.794223 | 0.039846 | 0.900000 |

## Table S13d

Supplement §12 UTIAS held out evidence and alarm boundary

Table S13d. Combined-score cross-dataset alarm audit

| Fold | Hz | Clean high fraction | Recall | Median delay s | AUROC |
| --- | --- | --- | --- | --- | --- |
| 5→6 | 0.5 | 0.032569 | 0.400000 | 132.089950 | 0.840000 |
| 5→6 | 1.0 | 0.000698 | 0.500000 | 92.264950 | 0.820000 |
| 5→6 | 2.0 | 0.000000 | 0.700000 | 87.271200 | 0.920000 |
| 5→6 | 5.0 | 0.027283 | 0.800000 | 47.798450 | 0.820000 |
| 5→6 | 10.0 | 0.028010 | 0.800000 | 47.798450 | 0.820000 |
| 6→5 | 0.5 | 0.000000 | 0.700000 | 84.747600 | 0.980000 |
| 6→5 | 1.0 | 0.000000 | 0.800000 | 67.652475 | 0.980000 |
| 6→5 | 2.0 | 0.009241 | 1.000000 | 58.007075 | 0.960000 |
| 6→5 | 5.0 | 0.040525 | 1.000000 | 42.185650 | 1.000000 |
| 6→5 | 10.0 | 0.040525 | 1.000000 | 42.185650 | 1.000000 |

## Table S14

Supplement §14 Hardware qualification and independent paired repeats

Table S14  Complete attempt ledger and frozen design

| Run | Condition | Layout / noise seed | Arm order | Execution |
| --- | --- | --- | --- | --- |
| F1 | Clean | A / 491225 | K–C | PASS |
| F1R2 | Clean | A / 491227 | C–K | INVALID; 0 blocks |
| F1R2R | Clean | A / 491227 | C–K | PASS |
| F1R3 | Clean | A / 491229 | K–C | PASS |
| F2 | Position | A / 491225 | C–K | PASS |
| F2R2 | Position | A / 491227 | K–C | PASS |
| F2R3 | Position | A / 491229 | C–K | PASS |
| F3 | Velocity | B / 491226 | C–K | PASS |
| F3R2 | Velocity | B / 491228 | K–C | PASS |
| F3R3 | Velocity | B / 491230 | C–K | PASS |
| F4 | Combined | B / 491226 | K–C | PASS |
| F4R2 | Combined | B / 491228 | C–K | PASS |
| F4R3 | Combined | B / 491230 | K–C | PASS |

## Table S15

Supplement §14 Hardware qualification and independent paired repeats

Table S15  Every arm and run-level estimation summary

| Run / arm | State RMSE | Position RMSE m | Fault-period state RMSE |
| --- | --- | --- | --- |
| F1 K | 0.009221 | 0.008826 | N/A |
| F1 C | 0.008897 | 0.008135 | N/A |
| F1R2R C | 0.008755 | 0.008182 | N/A |
| F1R2R K | 0.009089 | 0.008880 | N/A |
| F1R3 K | 0.009309 | 0.009004 | N/A |
| F1R3 C | 0.008972 | 0.008292 | N/A |
| F2 C | 0.010359 | 0.011332 | 0.008576 |
| F2 K | 0.040562 | 0.056555 | 0.127244 |
| F2R2 K | 0.040591 | 0.056649 | 0.127387 |
| F2R2 C | 0.010246 | 0.011353 | 0.006753 |
| F2R3 C | 0.010653 | 0.011740 | 0.010388 |
| F2R3 K | 0.040237 | 0.056089 | 0.126082 |
| F3 C | 0.011015 | 0.008467 | 0.009452 |
| F3 K | 0.040215 | 0.008920 | 0.126189 |
| F3R2 K | 0.040208 | 0.009017 | 0.126027 |
| F3R2 C | 0.011391 | 0.008920 | 0.010902 |
| F3R3 C | 0.011309 | 0.008498 | 0.010924 |
| F3R3 K | 0.039952 | 0.009062 | 0.125221 |
| F4 K | 0.056200 | 0.056233 | 0.178399 |
| F4 C | 0.012484 | 0.011899 | 0.007817 |
| F4R2 C | 0.012467 | 0.011751 | 0.011073 |
| F4R2 K | 0.056132 | 0.056124 | 0.178083 |
| F4R3 K | 0.055859 | 0.055945 | 0.177214 |
| F4R3 C | 0.012283 | 0.011388 | 0.007521 |

Table S15  Every arm and run-level estimation summary

| Bias | Runs (n=3) | KF RMSE | Candidate RMSE | Paired ratio | Reduction % |
| --- | --- | --- | --- | --- | --- |
| Position | F2, F2R2, F2R3 | 0.12690 ± 0.00072 | 0.00857 ± 0.00182 | 0.06760 ± 0.01469 | 93.24 ± 1.47 |
| Velocity | F3, F3R2, F3R3 | 0.12581 ± 0.00052 | 0.01043 ± 0.00084 | 0.08288 ± 0.00692 | 91.71 ± 0.69 |
| Combined | F4, F4R2, F4R3 | 0.17790 ± 0.00061 | 0.00880 ± 0.00197 | 0.04948 ± 0.01102 | 95.05 ± 1.10 |

Table S15  Every arm and run-level estimation summary

| Run | TP / FN / FP | Precision % | Recall % | Hard entries |
| --- | --- | --- | --- | --- |
| F1 | 0/0/0 | N/A | N/A | 0 |
| F1R2R | 0/0/0 | N/A | N/A | 0 |
| F1R3 | 0/0/0 | N/A | N/A | 0 |
| F2 | 120/4/4 | 96.77 | 96.77 | 4 |
| F2R2 | 120/4/4 | 96.77 | 96.77 | 4 |
| F2R3 | 120/4/4 | 96.77 | 96.77 | 4 |
| F3 | 120/4/4 | 96.77 | 96.77 | 4 |
| F3R2 | 120/4/4 | 96.77 | 96.77 | 4 |
| F3R3 | 120/4/4 | 96.77 | 96.77 | 4 |
| F4 | 120/4/4 | 96.77 | 96.77 | 4 |
| F4R2 | 120/4/4 | 96.77 | 96.77 | 4 |
| F4R3 | 120/4/4 | 96.77 | 96.77 | 4 |

## Table S16

Supplement §14 Hardware qualification and independent paired repeats

Table S16  All nested robot episodes and moving recovery

| Run | Robot | Confirm s | Release s | Speed m/s | Goal error m |
| --- | --- | --- | --- | --- | --- |
| F2 | 1 | 0.1108 | 0.1005 | 0.1193 | 0.7683 |
| F2 | 2 | 0.1010 | 0.1034 | 0.1132 | 0.8875 |
| F2 | 3 | 0.0999 | 0.0958 | 0.1088 | 0.8100 |
| F2 | 4 | 0.0992 | 0.1001 | 0.0815 | 0.7671 |
| F2R2 | 1 | 0.0997 | 0.1002 | 0.1096 | 0.8759 |
| F2R2 | 2 | 0.0995 | 0.0969 | 0.1254 | 0.9929 |
| F2R2 | 3 | 0.1098 | 0.1084 | 0.0972 | 0.5529 |
| F2R2 | 4 | 0.0996 | 0.0918 | 0.1046 | 0.6868 |
| F2R3 | 1 | 0.1006 | 0.0915 | 0.0942 | 0.7588 |
| F2R3 | 2 | 0.1011 | 0.1007 | 0.1089 | 0.8929 |
| F2R3 | 3 | 0.0982 | 0.1026 | 0.1196 | 0.8059 |
| F2R3 | 4 | 0.1134 | 0.1023 | 0.0702 | 0.7722 |
| F3 | 1 | 0.0998 | 0.1061 | 0.1251 | 0.7069 |
| F3 | 2 | 0.1011 | 0.0956 | 0.0913 | 0.9792 |
| F3 | 3 | 0.0997 | 0.1016 | 0.1020 | 0.5953 |
| F3 | 4 | 0.1008 | 0.0963 | 0.1109 | 0.7613 |
| F3R2 | 1 | 0.1007 | 0.1031 | 0.1279 | 0.7125 |
| F3R2 | 2 | 0.1459 | 0.0966 | 0.0879 | 0.9338 |
| F3R2 | 3 | 0.1010 | 0.1001 | 0.1153 | 0.5652 |
| F3R2 | 4 | 0.0987 | 0.0985 | 0.1023 | 0.7504 |
| F3R3 | 1 | 0.1017 | 0.0937 | 0.1089 | 0.7172 |
| F3R3 | 2 | 0.0990 | 0.0998 | 0.1136 | 0.9635 |
| F3R3 | 3 | 0.1006 | 0.1035 | 0.1094 | 0.5791 |
| F3R3 | 4 | 0.1043 | 0.0968 | 0.1135 | 0.7617 |
| F4 | 1 | 0.1000 | 0.0874 | 0.1128 | 0.7063 |
| F4 | 2 | 0.0994 | 0.1023 | 0.1034 | 0.9306 |
| F4 | 3 | 0.0998 | 0.0982 | 0.1072 | 0.5635 |
| F4 | 4 | 0.1017 | 0.0950 | 0.1158 | 0.7454 |
| F4R2 | 1 | 0.0992 | 0.0958 | 0.0980 | 0.7203 |
| F4R2 | 2 | 0.1019 | 0.0990 | 0.1121 | 0.9592 |
| F4R2 | 3 | 0.0996 | 0.1028 | 0.1042 | 0.5867 |
| F4R2 | 4 | 0.1066 | 0.1018 | 0.1083 | 0.7676 |
| F4R3 | 1 | 0.0997 | 0.0977 | 0.1188 | 0.7213 |
| F4R3 | 2 | 0.1049 | 0.1000 | 0.1047 | 0.9336 |
| F4R3 | 3 | 0.0956 | 0.1002 | 0.1090 | 0.5695 |
| F4R3 | 4 | 0.1016 | 0.1004 | 0.1128 | 0.7456 |

## Table S17

Supplement §14 Hardware qualification and independent paired repeats

Table S17  Observed safety arrival and terminal hold

| Run / arm | Sep m | Margin m | Arrival s | Hold s | Tail goal mm | Tail upper mm/s |
| --- | --- | --- | --- | --- | --- | --- |
| F1 K | 0.2929 | 0.2995 | 15.11 | 17.11 | 1.479 | 1.124 |
| F1 C | 0.3200 | 0.2890 | 16.08 | 16.02 | 2.404 | 0.598 |
| F1R2R C | 0.2909 | 0.2997 | 15.78 | 16.37 | 2.785 | 1.272 |
| F1R2R K | 0.3184 | 0.2864 | 16.13 | 16.12 | 2.407 | 0.639 |
| F1R3 K | 0.2939 | 0.2985 | 15.80 | 16.41 | 3.424 | 0.550 |
| F1R3 C | 0.3184 | 0.2897 | 16.05 | 16.23 | 2.497 | 1.280 |
| F2 C | 0.2872 | 0.2982 | 15.44 | 16.69 | 1.392 | 0.533 |
| F2 K | 0.3222 | 0.2888 | 16.26 | 15.91 | 2.289 | 1.197 |
| F2R2 K | 0.2879 | 0.2990 | 15.44 | 16.73 | 3.150 | 2.214 |
| F2R2 C | 0.3215 | 0.2888 | 16.30 | 15.93 | 5.701 | 1.258 |
| F2R3 C | 0.2921 | 0.2993 | 15.48 | 16.73 | 1.950 | 0.931 |
| F2R3 K | 0.3191 | 0.2882 | 16.16 | 16.06 | 2.099 | 1.497 |
| F3 C | 0.3204 | 0.3696 | 20.42 | 11.75 | 1.564 | 0.577 |
| F3 K | 0.3222 | 0.3654 | 22.04 | 10.00 | 1.090 | 0.703 |
| F3R2 K | 0.3262 | 0.3709 | 18.26 | 13.89 | 1.867 | 0.546 |
| F3R2 C | 0.3236 | 0.3651 | 18.12 | 14.16 | 1.529 | 0.928 |
| F3R3 C | 0.3235 | 0.3705 | 18.51 | 14.11 | 0.878 | 0.581 |
| F3R3 K | 0.3232 | 0.3657 | 18.47 | 13.60 | 1.198 | 0.699 |
| F4 K | 0.3208 | 0.3713 | 16.10 | 16.00 | 1.444 | 0.936 |
| F4 C | 0.3208 | 0.3662 | 15.81 | 16.43 | 2.343 | 1.767 |
| F4R2 C | 0.3229 | 0.3709 | 15.84 | 16.36 | 0.995 | 0.335 |
| F4R2 K | 0.3214 | 0.3647 | 15.57 | 16.63 | 1.258 | 0.708 |
| F4R3 K | 0.3271 | 0.3704 | 18.28 | 13.90 | 0.967 | 0.779 |
| F4R3 C | 0.3239 | 0.3660 | 15.65 | 16.43 | 1.290 | 0.741 |

Table S17  Observed safety arrival and terminal hold

| Run | Substeps | Full-run sep m | Full-run margin m | Entry s |
| --- | --- | --- | --- | --- |
| F1 | 15744 | 0.292910 | 0.149161 | 531.57 |
| F1R2 invalid | 40 | 0.416173 | 0.096663 | No formal block |
| F1R2R | 12745 | 0.290927 | 0.286441 | 431.83 |
| F1R3 | 14688 | 0.293909 | 0.183307 | 496.83 |
| F2 | 14412 | 0.287169 | 0.182412 | 487.17 |
| F2R2 | 15002 | 0.287943 | 0.200605 | 507.32 |
| F2R3 | 14609 | 0.292065 | 0.183207 | 494.50 |
| F3 | 13967 | 0.320379 | 0.314421 | 472.12 |
| F3R2 | 14364 | 0.323636 | 0.137616 | 485.99 |
| F3R3 | 14268 | 0.323249 | 0.179896 | 483.58 |
| F4 | 14738 | 0.320757 | 0.208942 | 497.97 |
| F4R2 | 14633 | 0.321436 | 0.346473 | 495.15 |
| F4R3 | 15407 | 0.323875 | 0.111096 | 521.17 |

## Table S18

Supplement §14 Hardware qualification and independent paired repeats

Table S18  Shared interventions and acceptance provenance

| Run / arm | Route % | Proactive % | Barrier % | Max wheel request rad/s |
| --- | --- | --- | --- | --- |
| F1 K | 28.28 | 31.56 | 45.00 | 9.6561 |
| F1 C | 27.42 | 22.03 | 50.00 | 9.6375 |
| F1R2R C | 28.44 | 32.81 | 47.19 | 9.6522 |
| F1R2R K | 27.42 | 21.33 | 49.69 | 9.6149 |
| F1R3 K | 28.52 | 30.86 | 47.40 | 9.6541 |
| F1R3 C | 27.11 | 21.09 | 49.38 | 9.6179 |
| F2 C | 28.28 | 32.42 | 46.25 | 9.6482 |
| F2 K | 27.50 | 21.41 | 50.62 | 9.6178 |
| F2R2 K | 28.44 | 32.03 | 46.04 | 9.6518 |
| F2R2 C | 27.19 | 21.25 | 50.31 | 9.6411 |
| F2R3 C | 28.44 | 31.95 | 46.46 | 9.6541 |
| F2R3 K | 27.34 | 21.48 | 50.31 | 9.6390 |
| F3 C | 31.41 | 26.95 | 61.67 | 9.6530 |
| F3 K | 32.42 | 27.97 | 65.31 | 9.6474 |
| F3R2 K | 30.00 | 26.80 | 55.10 | 9.6573 |
| F3R2 C | 29.38 | 26.17 | 54.58 | 9.6512 |
| F3R3 C | 30.00 | 25.86 | 54.48 | 9.6574 |
| F3R3 K | 29.77 | 26.17 | 55.73 | 9.6505 |
| F4 K | 28.28 | 25.86 | 48.23 | 9.6179 |
| F4 C | 27.42 | 25.70 | 47.29 | 9.6298 |
| F4R2 C | 28.20 | 25.70 | 47.19 | 9.6527 |
| F4R2 K | 27.66 | 24.92 | 46.46 | 9.6547 |
| F4R3 K | 29.92 | 26.41 | 55.10 | 9.6518 |
| F4R3 C | 27.50 | 25.31 | 47.08 | 9.6334 |

## Table S19

Supplement §16 Component evidence and development exposure

Table S19. Fault-period coordinate errors by physical paired run

| Run | Pos KF<br>m | Pos cand<br>m | Vel KF<br>m/s | Vel cand<br>m/s | Mixed KF | Mixed cand |
| --- | --- | --- | --- | --- | --- | --- |
| F1 | NA | NA | NA | NA | NA | NA |
| F1R2R | NA | NA | NA | NA | NA | NA |
| F1R3 | NA | NA | NA | NA | NA | NA |
| F2 | 0.179655 | 0.010219 | 0.010309 | 0.006531 | 0.127244 | 0.008576 |
| F2R2 | 0.179927 | 0.007814 | 0.009017 | 0.005491 | 0.127387 | 0.006753 |
| F2R3 | 0.178072 | 0.012787 | 0.009146 | 0.007233 | 0.126082 | 0.010388 |
| F3 | 0.008885 | 0.010340 | 0.178237 | 0.008472 | 0.126189 | 0.009452 |
| F3R2 | 0.009434 | 0.013366 | 0.177979 | 0.007684 | 0.126027 | 0.010902 |
| F3R3 | 0.009783 | 0.009551 | 0.176819 | 0.012143 | 0.125221 | 0.010924 |
| F4 | 0.178566 | 0.009734 | 0.178232 | 0.005242 | 0.178399 | 0.007817 |
| F4R2 | 0.178193 | 0.014286 | 0.177973 | 0.006414 | 0.178083 | 0.011073 |
| F4R3 | 0.177597 | 0.009215 | 0.176830 | 0.005311 | 0.177214 | 0.007521 |

## Table S20

Supplement §16 Component evidence and development exposure

Table S20. Actual deployment evidence windows

| Run | Window samples | Entry / release decisions | Max confirmed fault &#124;x−ref&#124; |
| --- | --- | --- | --- |
| F1 | [1] | 2 / 2 | NA |
| F1R2R | [1] | 2 / 2 | NA |
| F1R3 | [1] | 2 / 2 | NA |
| F2 | [1] | 2 / 2 | 1.04e-17 |
| F2R2 | [1] | 2 / 2 | 1.39e-17 |
| F2R3 | [1] | 2 / 2 | 1.39e-17 |
| F3 | [1] | 2 / 2 | 1.39e-17 |
| F3R2 | [1] | 2 / 2 | 1.39e-17 |
| F3R3 | [1] | 2 / 2 | 1.39e-17 |
| F4 | [1] | 2 / 2 | 1.39e-17 |
| F4R2 | [1] | 2 / 2 | 1.39e-17 |
| F4R3 | [1] | 2 / 2 | 1.39e-17 |

## Table S21

Supplement §16 Component evidence and development exposure

Table S21. Existing active-trajectory model residuals

| Condition | Active robot transitions | Max residual ≤1e−5 % | 99th percentile | Maximum |
| --- | --- | --- | --- | --- |
| clean | 281860 | 98.5386 | 0.003899 | 0.352713 |
| bias | 286336 | 98.6341 | 0.003521 | 0.301962 |
| combined | 284848 | 98.6298 | 0.003787 | 0.385652 |

## Table S22

Supplement §16 Component evidence and development exposure

Table S22. Post hoc four-actor sensitivity without the development actor

| Contrast | Reference arrival % | Async arrival % | Ratio of mean RMSE | Old individual gates |
| --- | --- | --- | --- | --- |
| bias_20hz | 90.3125 | 91.8750 | 1.012327 | 3/4 |
| combined_random_async | 93.7500 | 91.8750 | 1.208166 | 3/4 |

## Table S23

Supplement §16 Component evidence and development exposure

Table S23. Development exposure and stage separation

| Stage | Exposure and role | Retained boundary |
| --- | --- | --- |
| VMAS development | Seeds 230923–230927; binary/hidden-state and stress-family feedback | Same trained seeds are not untouched by method selection. |
| 10M primary / strong suite | Frozen endpoint and new paired scenes; existing actors reused | Fixed configurations; historical two_model_imm is MKF-Mix, not standard IMM. |
| Async v1–v5 | Seed230923 development; final fresh-scene five-actor matrix | Original failures and five-actor gate retained; four-actor subset post hoc. |
| H development | Geometry/velocity/time/reset errors and scientific gates retained in H archives | No H run pooled into final F n; later success does not rewrite old gates. |
| C1 / C1R | Clean entry qualification; filename/hash orchestration fix retained | Qualification is not a fault-control trial or an extra physical repeat. |
| F1–F4 and repeats | Initial four observed before repeat registration; later repeats prospective | 13 attempts;12 valid; n=3 per condition; initialization-invalid F1R2 retained;F1R2R replaces execution only. |
| Numerical audit / later formal confirmation | Prior arithmetic/synthetic checks; later 32,000 paired executions with frozen actors | No new training or hardware; interaction-initialized IMM now has fixed-actor results, not a retrained ranking. |

## Table S24

Supplement §17 Matched frozen actor confirmation

Table S24  Team arrival percent

| Condition | BFDG-PO | KF | Pure model | IMM | TRR |
| --- | --- | --- | --- | --- | --- |
| Clean | 91.750 ± 3.199 | 91.750 ± 3.199 | 85.000 ± 2.119 | 91.750 ± 3.199 | 91.750 ± 3.199 |
| Bias | 90.750 ± 1.996 | 3.750 ± 1.712 | 87.500 ± 1.976 | 4.000 ± 1.906 | 91.625 ± 2.101 |
| Combined | 91.875 ± 1.768 | 46.250 ± 3.030 | 88.750 ± 2.864 | 48.500 ± 2.746 | 92.000 ± 1.677 |
| Position bias | 4.375 ± 1.768 | 5.250 ± 1.505 | 87.250 ± 3.205 | 4.625 ± 1.218 | 92.500 ± 3.217 |
| Smooth bias | 88.125 ± 1.531 | 8.750 ± 1.466 | 85.750 ± 2.437 | 2.125 ± 1.135 | 0.375 ± 0.559 |
| Mismatch clean | 96.500 ± 1.439 | 96.375 ± 1.677 | 1.000 ± 0.948 | 96.375 ± 1.677 | 96.375 ± 1.677 |
| Mismatch bias | 93.875 ± 1.618 | 5.250 ± 2.101 | 1.250 ± 0.884 | 5.375 ± 2.816 | 91.625 ± 2.746 |
| Mismatch combined | 96.000 ± 0.839 | 56.750 ± 2.138 | 1.250 ± 1.250 | 57.125 ± 2.484 | 94.125 ± 1.218 |

## Table S25

Supplement §17 Matched frozen actor confirmation

Table S25  Active position coordinate RMSE (m)

| Condition | BFDG-PO | KF | Pure model | IMM | TRR |
| --- | --- | --- | --- | --- | --- |
| Clean | 0.008920 ± 0.000030 | 0.008886 ± 0.000026 | 0.021360 ± 0.003141 | 0.008884 ± 0.000026 | 0.008886 ± 0.000026 |
| Bias | 0.024952 ± 0.004028 | 0.162579 ± 0.000750 | 0.017605 ± 0.002034 | 0.150893 ± 0.000564 | 0.011867 ± 0.001866 |
| Combined | 0.023843 ± 0.001791 | 0.308390 ± 0.010191 | 0.018583 ± 0.001720 | 0.128422 ± 0.003015 | 0.018736 ± 0.000945 |
| Position bias | 0.162147 ± 0.000892 | 0.162483 ± 0.000851 | 0.021143 ± 0.004477 | 0.153063 ± 0.000701 | 0.015828 ± 0.004001 |
| Smooth bias | 0.041623 ± 0.000739 | 0.140490 ± 0.000546 | 0.019950 ± 0.001079 | 0.152682 ± 0.000514 | 0.201381 ± 0.000903 |
| Mismatch clean | 0.009394 ± 0.000522 | 0.008894 ± 0.000022 | 0.130713 ± 0.001263 | 0.008893 ± 0.000022 | 0.008900 ± 0.000031 |
| Mismatch bias | 0.054617 ± 0.001956 | 0.162429 ± 0.000808 | 0.130508 ± 0.001293 | 0.150878 ± 0.000658 | 0.034001 ± 0.004667 |
| Mismatch combined | 0.039435 ± 0.000994 | 0.305614 ± 0.009658 | 0.129179 ± 0.001063 | 0.128500 ± 0.003188 | 0.032638 ± 0.001766 |

## Table S26

Supplement §17 Matched frozen actor confirmation

Table S26  Within actor paired arrival differences

| Condition | BFDG minus TRR arrival pp |
| --- | --- |
| Clean | 0.000 ± 0.000 |
| Bias | -0.875 ± 0.948 |
| Combined | -0.125 ± 0.280 |
| Position bias | -88.125 ± 3.878 |
| Smooth bias | 87.750 ± 1.957 |
| Mismatch clean | 0.125 ± 0.280 |
| Mismatch bias | 2.250 ± 1.630 |
| Mismatch combined | 1.875 ± 0.442 |

## Table S27

Supplement §17 Matched frozen actor confirmation

Table S27  Diagnostic counts in robot control frames

| Condition | Interface | Non-bias hard frames | Bias hard frames |
| --- | --- | --- | --- |
| Clean | BFDG | 8.600 ± 3.507 | NA |
| Clean | TRR | 0.000 ± 0.000 | NA |
| Bias | BFDG | 77.800 ± 10.378 | 12002.600 ± 243.854 |
| Bias | TRR | 913.800 ± 19.942 | 13233.600 ± 260.281 |
| Combined | BFDG | 21.600 ± 4.980 | 2987.800 ± 131.678 |
| Combined | TRR | 3710.800 ± 224.451 | 3331.000 ± 131.362 |
| Position bias | BFDG | 17.400 ± 11.327 | 25.000 ± 5.244 |
| Position bias | TRR | 938.800 ± 30.687 | 13315.800 ± 306.462 |
| Smooth bias | BFDG | 90.400 ± 4.722 | 11829.800 ± 289.045 |
| Smooth bias | TRR | 9870.200 ± 80.949 | 8945.600 ± 168.952 |
| Mismatch clean | BFDG | 183.800 ± 30.622 | NA |
| Mismatch clean | TRR | 0.600 ± 1.342 | NA |
| Mismatch bias | BFDG | 158.000 ± 13.172 | 10212.200 ± 317.599 |
| Mismatch bias | TRR | 865.600 ± 66.853 | 11359.600 ± 303.335 |
| Mismatch combined | BFDG | 89.800 ± 14.255 | 2446.200 ± 130.708 |
| Mismatch combined | TRR | 3312.000 ± 173.989 | 2809.600 ± 118.534 |

## Table S28

Supplement §17 Matched frozen actor confirmation

Table S28  Explicit denominator diagnostic rates

| Condition | Interface | Non-bias hard % | Bias hard % | Segment recall % |
| --- | --- | --- | --- | --- |
| Clean | BFDG | 0.030 ± 0.013 | NA | NA |
| Clean | TRR | 0.000 ± 0.000 | NA | NA |
| Bias | BFDG | 0.509 ± 0.067 | 89.663 ± 0.141 | 97.448 ± 0.444 |
| Bias | TRR | 6.025 ± 0.092 | 99.994 ± 0.014 | 100.000 ± 0.000 |
| Combined | BFDG | 0.086 ± 0.020 | 89.364 ± 0.406 | 97.310 ± 0.743 |
| Combined | TRR | 14.879 ± 1.004 | 100.000 ± 0.000 | 100.000 ± 0.000 |
| Position bias | BFDG | 0.091 ± 0.059 | 0.132 ± 0.028 | 1.103 ± 0.119 |
| Position bias | TRR | 6.144 ± 0.185 | 99.907 ± 0.105 | 99.970 ± 0.042 |
| Smooth bias | BFDG | 0.578 ± 0.030 | 85.513 ± 0.294 | 96.676 ± 0.652 |
| Smooth bias | TRR | 51.432 ± 0.422 | 46.820 ± 0.765 | 60.304 ± 0.566 |
| Mismatch clean | BFDG | 0.740 ± 0.125 | NA | NA |
| Mismatch clean | TRR | 0.002 ± 0.005 | NA | NA |
| Mismatch bias | BFDG | 1.093 ± 0.093 | 86.992 ± 0.237 | 96.664 ± 0.514 |
| Mismatch bias | TRR | 6.096 ± 0.396 | 99.678 ± 0.217 | 100.000 ± 0.000 |
| Mismatch combined | BFDG | 0.398 ± 0.060 | 86.470 ± 1.050 | 96.255 ± 0.500 |
| Mismatch combined | TRR | 14.721 ± 0.971 | 99.776 ± 0.366 | 100.000 ± 0.000 |

## Table S29

Supplement §17 Matched frozen actor confirmation

Table S29  Normalized fault MSE

| Condition | BFDG-PO | KF | Pure model | IMM | TRR |
| --- | --- | --- | --- | --- | --- |
| Clean | NA | NA | NA | NA | NA |
| Bias | 9.301534 ± 2.921403 | 624.316857 ± 3.381570 | 2.591207 ± 0.643525 | 460.394234 ± 2.185763 | 1.325642 ± 0.386584 |
| Combined | 14.716136 ± 1.700231 | 2456.288120 ± 163.465750 | 3.077003 ± 0.508326 | 352.332094 ± 16.489072 | 9.058340 ± 1.171520 |
| Position bias | 322.760824 ± 2.530262 | 333.494951 ± 2.261451 | 3.957805 ± 1.547610 | 255.786250 ± 1.790230 | 2.463138 ± 1.036601 |
| Smooth bias | 26.746721 ± 1.180687 | 462.712535 ± 2.208140 | 3.410262 ± 0.318716 | 462.851745 ± 2.125179 | 441.526999 ± 3.219960 |
| Mismatch clean | NA | NA | NA | NA | NA |
| Mismatch bias | 59.402006 ± 2.990288 | 624.466598 ± 3.312797 | 143.521118 ± 2.638876 | 460.265682 ± 2.380443 | 23.419927 ± 2.721158 |
| Mismatch combined | 44.034740 ± 2.504062 | 2455.273406 ± 157.256156 | 140.719399 ± 1.677001 | 360.730067 ± 15.121081 | 29.133237 ± 2.778756 |

## Table S30

Supplement §17 Matched frozen actor confirmation

Table S30  Paired arrival differences by actor selection group

| Condition | Selection actors n=3 | Other actors n=2 |
| --- | --- | --- |
| Clean | 0.000 ± 0.000 | 0.000 ± 0.000 |
| Bias | -0.625 ± 1.083 | -1.250 ± 0.884 |
| Combined | -0.208 ± 0.361 | 0.000 ± 0.000 |
| Position bias | -88.333 ± 1.301 | -87.812 ± 7.513 |
| Smooth bias | 88.542 ± 0.722 | 86.563 ± 3.094 |
| Mismatch clean | 0.000 ± 0.000 | 0.312 ± 0.442 |
| Mismatch bias | 2.500 ± 2.253 | 1.875 ± 0.000 |
| Mismatch combined | 2.083 ± 0.361 | 1.562 ± 0.442 |

## Table S31a

Supplement §19 Three arm comparison on reused fixed inputs

Table S31a Team arrival and sampled contact

| Condition | Arm | Arrival % | Activity contact % | Full horizon contact % | No contact arrival % |
| --- | --- | --- | --- | --- | --- |
| C | NN23 | 91.75 ± 2.74 | 8.00 ± 2.88 | 8.00 ± 2.88 | 85.25 ± 4.63 |
| C | T23_03 | 92.00 ± 3.14 | 8.25 ± 3.01 | 8.25 ± 3.01 | 85.50 ± 4.97 |
| C | NIS_05 | 92.00 ± 3.14 | 8.25 ± 3.01 | 8.25 ± 3.01 | 85.50 ± 4.97 |
| P | NN23 | 3.50 ± 2.24 | 14.00 ± 3.89 | 14.00 ± 3.89 | 3.25 ± 1.90 |
| P | T23_03 | 3.25 ± 2.09 | 14.00 ± 4.45 | 14.00 ± 4.45 | 3.00 ± 1.68 |
| P | NIS_05 | 41.00 ± 7.78 | 13.00 ± 2.27 | 13.00 ± 2.27 | 38.00 ± 7.79 |
| S | NN23 | 88.25 ± 2.59 | 10.00 ± 3.42 | 10.00 ± 3.42 | 81.50 ± 1.05 |
| S | T23_03 | 29.75 ± 3.99 | 9.75 ± 3.89 | 9.75 ± 3.89 | 27.00 ± 3.38 |
| S | NIS_05 | 76.25 ± 3.19 | 10.25 ± 4.18 | 10.25 ± 4.18 | 69.25 ± 1.68 |
| B | NN23 | 90.50 ± 3.49 | 9.25 ± 0.68 | 9.25 ± 0.68 | 83.00 ± 4.11 |
| B | T23_03 | 85.00 ± 7.23 | 9.25 ± 1.90 | 9.25 ± 1.90 | 77.75 ± 7.88 |
| B | NIS_05 | 91.25 ± 2.80 | 9.00 ± 1.05 | 9.00 ± 1.05 | 83.50 ± 3.47 |
| M | NN23 | 94.25 ± 2.27 | 17.25 ± 2.71 | 17.25 ± 2.71 | 78.75 ± 4.59 |
| M | T23_03 | 91.50 ± 3.79 | 17.25 ± 2.71 | 17.50 ± 3.06 | 76.50 ± 6.34 |
| M | NIS_05 | 95.25 ± 2.40 | 17.25 ± 2.71 | 17.25 ± 2.71 | 79.25 ± 4.38 |

## Table S31b

Supplement §19 Three arm comparison on reused fixed inputs

Table S31b Activity window estimation errors

| Condition | Arm | Position RMSE m | Velocity RMSE m/s | Normalized fault MSE |
| --- | --- | --- | --- | --- |
| C | NN23 | 0.0090 ± 0.0001 | 0.0097 ± 0.0001 | NA |
| C | T23_03 | 0.0089 ± 0.0001 | 0.0104 ± 0.0005 | NA |
| C | NIS_05 | 0.0091 ± 0.0005 | 0.0106 ± 0.0008 | NA |
| P | NN23 | 0.1624 ± 0.0005 | 0.0099 ± 0.0002 | 323.682 ± 1.036 |
| P | T23_03 | 0.1617 ± 0.0005 | 0.0106 ± 0.0004 | 305.721 ± 0.548 |
| P | NIS_05 | 0.0909 ± 0.0029 | 0.0097 ± 0.0010 | 75.304 ± 4.522 |
| S | NN23 | 0.0407 ± 0.0033 | 0.0215 ± 0.0008 | 26.092 ± 3.891 |
| S | T23_03 | 0.1030 ± 0.0010 | 0.0751 ± 0.0007 | 177.876 ± 3.400 |
| S | NIS_05 | 0.0525 ± 0.0052 | 0.0309 ± 0.0021 | 36.218 ± 4.915 |
| B | NN23 | 0.0246 ± 0.0026 | 0.0254 ± 0.0023 | 14.613 ± 3.004 |
| B | T23_03 | 0.0540 ± 0.0036 | 0.0491 ± 0.0029 | 61.114 ± 7.396 |
| B | NIS_05 | 0.0201 ± 0.0011 | 0.0247 ± 0.0020 | 11.474 ± 1.663 |
| M | NN23 | 0.0412 ± 0.0019 | 0.0437 ± 0.0014 | 45.035 ± 3.467 |
| M | T23_03 | 0.0572 ± 0.0020 | 0.0585 ± 0.0011 | 77.724 ± 3.720 |
| M | NIS_05 | 0.0296 ± 0.0015 | 0.0413 ± 0.0014 | 31.699 ± 2.605 |

## Table S32a

Supplement §19 Three arm comparison on reused fixed inputs

Table S32a All prespecified paired arrival differences

| Condition | Comparison | Difference ± sample SD pp | 95% t reference interval pp |
| --- | --- | --- | --- |
| C | NN23 − T23_03 | -0.25 ± 0.56 | [-0.94, +0.44] |
| C | NN23 − NIS_05 | -0.25 ± 0.56 | [-0.94, +0.44] |
| P | NN23 − T23_03 | +0.25 ± 0.56 | [-0.44, +0.94] |
| P | NN23 − NIS_05 | -37.50 ± 6.67 | [-45.79, -29.21] |
| S | NN23 − T23_03 | +58.50 ± 5.55 | [+51.61, +65.39] |
| S | NN23 − NIS_05 | +12.00 ± 1.90 | [+9.65, +14.35] |
| B | NN23 − T23_03 | +5.50 ± 4.97 | [-0.67, +11.67] |
| B | NN23 − NIS_05 | -0.75 ± 1.43 | [-2.52, +1.02] |
| M | NN23 − T23_03 | +2.75 ± 2.05 | [+0.20, +5.30] |
| M | NN23 − NIS_05 | -1.00 ± 1.85 | [-3.30, +1.30] |

## Table S32b

Supplement §19 Three arm comparison on reused fixed inputs

Table S32b Five actor directions of paired arrival differences

| Condition | Comparison | Actor differences in seed order pp | Positive / negative / tied |
| --- | --- | --- | --- |
| C | NN23 − T23_03 | 0.00, -1.25, 0.00, 0.00, 0.00 | 0/1/4 |
| C | NN23 − NIS_05 | 0.00, -1.25, 0.00, 0.00, 0.00 | 0/1/4 |
| P | NN23 − T23_03 | 0.00, 0.00, 0.00, 0.00, +1.25 | 1/0/4 |
| P | NN23 − NIS_05 | -41.25, -32.50, -32.50, -33.75, -47.50 | 0/5/0 |
| S | NN23 − T23_03 | +67.50, +57.50, +52.50, +56.25, +58.75 | 5/0/0 |
| S | NN23 − NIS_05 | +12.50, +13.75, +8.75, +12.50, +12.50 | 5/0/0 |
| B | NN23 − T23_03 | +3.75, +12.50, +1.25, +8.75, +1.25 | 5/0/0 |
| B | NN23 − NIS_05 | -2.50, -1.25, -1.25, +1.25, 0.00 | 1/3/1 |
| M | NN23 − T23_03 | +6.25, +1.25, +1.25, +2.50, +2.50 | 5/0/0 |
| M | NN23 − NIS_05 | -3.75, +1.25, -1.25, 0.00, -1.25 | 1/3/1 |

## Table S32c

Supplement §19 Three arm comparison on reused fixed inputs

Table S32c Paired team outcomes for all prespecified contrasts

| Condition | Comparison | W | L | Both arrive | Neither arrives | Unknown |
| --- | --- | --- | --- | --- | --- | --- |
| C | NN23 − T23_03 | 0 | 1 | 367 | 32 | 0 |
| C | NN23 − NIS_05 | 0 | 1 | 367 | 32 | 0 |
| P | NN23 − T23_03 | 3 | 2 | 11 | 384 | 0 |
| P | NN23 − NIS_05 | 10 | 160 | 4 | 226 | 0 |
| S | NN23 − T23_03 | 235 | 1 | 118 | 46 | 0 |
| S | NN23 − NIS_05 | 61 | 13 | 292 | 34 | 0 |
| B | NN23 − T23_03 | 25 | 3 | 337 | 35 | 0 |
| B | NN23 − NIS_05 | 1 | 4 | 361 | 34 | 0 |
| M | NN23 − T23_03 | 14 | 3 | 363 | 20 | 0 |
| M | NN23 − NIS_05 | 1 | 5 | 376 | 18 | 0 |

## Table S33a

Supplement §19 Three arm comparison on reused fixed inputs

Table S33a Separate diagnostic frame and episode fractions

| Condition | Arm | Current CLEAN rejection frames % | Current rejection affected teams % | Hard false entry affected teams % | Non BIAS hard occupancy % |
| --- | --- | --- | --- | --- | --- |
| C | NN23 | 0.5000 ± 0.1077 | 64.25 ± 6.59 | 2.25 ± 1.37 | 0.018 ± 0.015 |
| C | T23_03 | 0.1515 ± 0.0166 | 27.00 ± 2.88 | 1.00 ± 0.56 | 0.009 ± 0.006 |
| C | NIS_05 | 0.0487 ± 0.0416 | 2.00 ± 0.68 | 1.00 ± 0.56 | 0.033 ± 0.036 |
| P | NN23 | 3.8035 ± 0.3322 | 99.50 ± 0.68 | 6.00 ± 0.56 | 0.062 ± 0.025 |
| P | T23_03 | 7.6471 ± 0.0974 | 100.00 ± 0.00 | 1.50 ± 1.05 | 0.027 ± 0.019 |
| P | NIS_05 | 9.4912 ± 0.8012 | 84.00 ± 3.11 | 76.00 ± 4.09 | 7.842 ± 0.661 |
| S | NN23 | 1.6343 ± 0.1045 | 86.75 ± 5.05 | 0.50 ± 0.68 | 0.633 ± 0.038 |
| S | T23_03 | 11.6748 ± 0.1764 | 100.00 ± 0.00 | 5.25 ± 3.79 | 7.976 ± 0.290 |
| S | NIS_05 | 2.6868 ± 0.5392 | 34.50 ± 6.41 | 26.25 ± 5.45 | 2.357 ± 0.472 |
| B | NN23 | 1.4669 ± 0.1042 | 81.25 ± 4.15 | 4.00 ± 1.05 | 0.115 ± 0.028 |
| B | T23_03 | 6.0832 ± 0.3896 | 100.00 ± 0.00 | 58.00 ± 3.60 | 1.620 ± 0.179 |
| B | NIS_05 | 0.0089 ± 0.0146 | 0.50 ± 0.68 | 0.25 ± 0.56 | 0.002 ± 0.005 |
| M | NN23 | 3.8621 ± 0.4061 | 98.25 ± 1.12 | 28.50 ± 7.97 | 0.341 ± 0.114 |
| M | T23_03 | 6.8309 ± 0.3736 | 100.00 ± 0.00 | 77.00 ± 3.01 | 1.936 ± 0.164 |
| M | NIS_05 | 0.0781 ± 0.0517 | 3.50 ± 1.85 | 1.00 ± 1.05 | 0.020 ± 0.014 |

## Table S33b

Supplement §19 Three arm comparison on reused fixed inputs

Table S33b Current rejection counts and observation boundaries

| Condition | Arm | Rejected / eligible controls | Fragments / clear onsets | Left / right censored fragments | Affected teams / planned |
| --- | --- | --- | --- | --- | --- |
| C | NN23 | 472 / 94400 | 455 / 189 | 266 / 2 | 257 / 400 |
| C | T23_03 | 143 / 94400 | 134 / 25 | 109 / 0 | 108 / 400 |
| C | NIS_05 | 46 / 94400 | 14 / 14 | 0 / 0 | 8 / 400 |
| P | NN23 | 1772 / 46595 | 1746 / 259 | 1487 / 39 | 398 / 400 |
| P | T23_03 | 3563 / 46595 | 3550 / 20 | 3530 / 59 | 400 / 400 |
| P | NIS_05 | 4422 / 46595 | 736 / 16 | 720 / 559 | 336 / 400 |
| S | NN23 | 762 / 46622 | 744 / 199 | 545 / 18 | 347 / 400 |
| S | T23_03 | 5443 / 46622 | 3527 / 7 | 3520 / 83 | 400 / 400 |
| S | NIS_05 | 1253 / 46622 | 203 / 4 | 199 / 139 | 138 / 400 |
| B | NN23 | 657 / 44784 | 647 / 162 | 485 / 13 | 325 / 400 |
| B | T23_03 | 2724 / 44784 | 1970 / 360 | 1610 / 50 | 400 / 400 |
| B | NIS_05 | 4 / 44784 | 2 / 2 | 0 / 0 | 2 / 400 |
| M | NN23 | 1730 / 44784 | 1561 / 982 | 579 / 182 | 393 / 400 |
| M | T23_03 | 3059 / 44784 | 2075 / 378 | 1697 / 53 | 400 / 400 |
| M | NIS_05 | 35 / 44784 | 19 / 16 | 3 / 4 | 14 / 400 |

## Table S33c

Supplement §19 Three arm comparison on reused fixed inputs

Table S33c Hard confirmation events episodes and occupancy counts

| Condition | Arm | False new entry events | Affected teams / planned | Non BIAS hard controls / denominator |
| --- | --- | --- | --- | --- |
| C | NN23 | 10 | 9 / 400 | 17 / 96000 |
| C | T23_03 | 8 | 4 / 400 | 9 / 96000 |
| C | NIS_05 | 8 | 4 / 400 | 32 / 96000 |
| P | NN23 | 24 | 24 / 400 | 30 / 48195 |
| P | T23_03 | 10 | 6 / 400 | 13 / 48195 |
| P | NIS_05 | 527 | 304 / 400 | 3779 / 48195 |
| S | NN23 | 2 | 2 / 400 | 305 / 48222 |
| S | T23_03 | 23 | 21 / 400 | 3846 / 48222 |
| S | NIS_05 | 115 | 105 / 400 | 1137 / 48222 |
| B | NN23 | 17 | 16 / 400 | 96 / 83590 |
| B | T23_03 | 313 | 232 / 400 | 1354 / 83590 |
| B | NIS_05 | 1 | 1 / 400 | 2 / 83590 |
| M | NN23 | 139 | 114 / 400 | 285 / 83590 |
| M | T23_03 | 511 | 308 / 400 | 1618 / 83590 |
| M | NIS_05 | 5 | 4 / 400 | 17 / 83590 |

## Table S33d

Supplement §19 Three arm comparison on reused fixed inputs

Table S33d Fault segment coverage and observed confirmation tails

| Condition | Arm | New entry recall % | Coverage recall % | Cumulative tail steps per actor | Censored tail records % |
| --- | --- | --- | --- | --- | --- |
| C | NN23 | NA | NA | 0.00 ± 0.00 | NA |
| C | T23_03 | NA | NA | 0.00 ± 0.00 | NA |
| C | NIS_05 | NA | NA | 0.00 ± 0.00 | NA |
| P | NN23 | 1.28 ± 0.45 | 1.30 ± 0.43 | 1.20 ± 2.17 | 0.000 ± 0.000 |
| P | T23_03 | 0.24 ± 0.14 | 0.28 ± 0.12 | 0.00 ± 0.00 | 0.000 ± 0.000 |
| P | NIS_05 | 75.00 ± 1.18 | 82.29 ± 0.87 | 74.00 ± 11.51 | 0.964 ± 0.465 |
| S | NN23 | 97.74 ± 0.14 | 97.74 ± 0.14 | 60.40 ± 3.21 | 0.058 ± 0.131 |
| S | T23_03 | 79.30 ± 1.30 | 79.30 ± 1.30 | 764.60 ± 29.67 | 1.639 ± 0.254 |
| S | NIS_05 | 91.37 ± 0.58 | 93.61 ± 0.41 | 68.00 ± 18.28 | 0.791 ± 0.165 |
| B | NN23 | 98.31 ± 0.31 | 98.31 ± 0.31 | 15.40 ± 3.65 | 0.128 ± 0.287 |
| B | T23_03 | 98.23 ± 0.20 | 98.23 ± 0.20 | 178.80 ± 25.50 | 2.138 ± 0.746 |
| B | NIS_05 | 98.31 ± 0.31 | 98.31 ± 0.31 | 0.00 ± 0.00 | 0.000 ± 0.000 |
| M | NN23 | 97.65 ± 0.50 | 98.31 ± 0.31 | 22.40 ± 5.64 | 0.128 ± 0.287 |
| M | T23_03 | 97.95 ± 0.65 | 97.95 ± 0.65 | 192.20 ± 20.58 | 2.138 ± 0.746 |
| M | NIS_05 | 98.13 ± 0.34 | 98.31 ± 0.31 | 0.40 ± 0.89 | 0.000 ± 0.000 |

## Table S33e

Supplement §19 Three arm comparison on reused fixed inputs

Table S33e Pooled observed confirmation-tail endpoints and censoring counts

| Condition | Arm | Observed tail steps | Tail records | Known nonconfirmation tail endpoints | Censored records |
| --- | --- | --- | --- | --- | --- |
| C | NN23 | 0 | 0 | 0 | 0 |
| C | T23_03 | 0 | 0 | 0 | 0 |
| C | NIS_05 | 0 | 0 | 0 | 0 |
| P | NN23 | 6 | 3418 | 3418 | 0 |
| P | T23_03 | 0 | 3418 | 3418 | 0 |
| P | NIS_05 | 370 | 3418 | 3385 | 33 |
| S | NN23 | 302 | 3414 | 3412 | 2 |
| S | T23_03 | 3823 | 3414 | 3358 | 56 |
| S | NIS_05 | 340 | 3414 | 3387 | 27 |
| B | NN23 | 77 | 902 | 901 | 1 |
| B | T23_03 | 894 | 902 | 883 | 19 |
| B | NIS_05 | 0 | 902 | 902 | 0 |
| M | NN23 | 112 | 902 | 901 | 1 |
| M | T23_03 | 961 | 902 | 883 | 19 |
| M | NIS_05 | 2 | 902 | 902 | 0 |

## Table S34

Supplement §19 Three arm comparison on reused fixed inputs

Table S34 Evidence providers, frozen operating points, protocol exposure and source identities

| Item | Frozen specification and limitation |
| --- | --- |
| Common backend and actor | Same prediction, F/B/Q/R, frozen 23 feature normalization, two-step entry, innovation sign consistency, mode precedence, continuation logic, 0.58 override, immediate suspicious-measurement rejection and 17 dimensional actor input. Five fixed NN-trained actors, seeds 230923–230927; actor weights held fixed across arms. Provider-specific evidence controls both entry and continuation. |
| NN23 evidence and workpoint | The frozen binary network uses the 23 normalized features; entry is argmax(p_clean,p_bias)=bias (a tie is clean), continuation is p_bias ≥ 0.25. The shared backend applies persistent confirmation and overrides. |
| T23_03 evidence and workpoint | Mahalanobis score of the 22 nonconstant normalized coordinates from the same 23 dimensional interface, using a previously estimated mean and Ledoit–Wolf covariance (shrinkage 0.008979437738389103, no extra ridge). Enter when score &gt; 694.3882986522548; continue when score ≥ 309.56352300606864. This data-estimated rule is one specified statistical comparator. |
| NIS_05 evidence and workpoint | Innovation score νᵀ(P_pred+R)⁻¹ν. Enter when score &gt; 1.7652733325958252; continue when score ≥ 1.2622331271767548. It receives innovation and covariance, and therefore does not match the NN23/T23 information representation. |
| Calibration exposure | Archived KF-anchor trajectories from three source actors, seeds 230923–230925, supplied 576 episode records across clean, bias and combined. Families were split into 32/16/16 fit/calibration/held-out groups per actor. T23 used 22,656 eligible rows from 96 clean fit episodes; the original NN supervised training was not matched in data, supervision or distribution. The constant zero feature was removed only from the covariance calculation, without changing the 23 dimensional interface or NN normalization. |
| Calibration and realized false alarms | Workpoints were selected on calibration data before task evaluation. The clean hard false-entry episode target was 1/48, with current-rejection and confirmation-occupancy limits and discrete-resolution tolerances. This constrains calibration behavior and does not enforce equal evaluation false-alarm fractions; Table S33a shows the realized differences. No task-outcome workpoint selection was added. |
| Complete task units | Five actors × five conditions × three methods × 80 planned team episodes = 75 complete batches and 6000 method executions. Every batch retains all 80 episodes and 60 controls at 0.1 s with two physical substeps per control; four robots. Complete 6000, partial 0. |
| Arrival and action convention | A team arrives when all four true positions simultaneously enter their own physical goal radius strictly after the same physical step. First team arrival is latched; zero action is applied from the next control, without claiming rest or goal retention. |
| Input exposure and pairing | The 25 staged cells reproduce registered, already exposed inputs: 25 × 80 = 2000 slots. The five mismatch-combined cells reuse their combined parent inputs with only drag 0.25→0.20, leaving 1600 distinct drag-paired base inputs. Each method uses the same actor/cell/pair identity; shared slots and drag pairs are not additional independent samples. This is not a project-naive blind test. |
| Older execution records | The previous 1120 complete executions and 80-execution failed partial batch are retained as exposure history. They are not pooled, credited against the new 6000, or used as a continuation point; the old unknown-tail record remains preserved. |
| Audit scope and limit | All staged arrays and 75 saved trajectory initials/modes were checked against accepted stages, alongside source guards and rebuild-return events. Full age/noise/outlier/bias arrays were not separately archived for every rebuild; this is not an independent per-rebuild replay of all complete exogenous plans. |
| Statistics and interpretation | The summary unit is five equally weighted fixed actors, with sample SD using n−1. Episodes, robots, frames and segments are nested. The ten prespecified arrival contrasts use within-actor, within-input pairs; their df=4 t intervals are unadjusted, model-dependent references, not simultaneous or population-coverage guarantees. No global significance, power or minimum detectable effect guarantee is claimed. |
| Source identities | Execution real6000_reuse25_20261029_001; frozen package SHA256 96dbf38c30ef264ad624596e2c73057462e5c5ade6312f5d49cfa4e59ace78cc. Verified comparison JSON SHA256 602293c7fbf715d2131bac948958aef9163e2639812a23b5650411b5addfc3f5. Selected workpoint JSON SHA256 942d48a050ea2ffd372d5efbb80e993a58fd0f219f4ce1c4c66d2804c2fe8f38. |

## Table S35

Supplement §20 Diagnostic data partitions and supplementary figures

Supplementary Table S35 | Diagnostic-likelihood partitions and evaluation exposure

| Data partition | Conditions or labels | Purpose | Affects classifier weights |
| --- | --- | --- | --- |
| Offline training | Standard fault generator; bias is positive, nominal plus collision impulse is negative | Fit the 23→32→32→2 diagnostic network | Yes |
| Offline held-out | Same generator protocol; independent seeds 930344–930346 | Check class-wise recall and numerical finiteness | No |
| MAPPO training | Formal 4-, 6- and 8-agent training seeds | Learn the control policy with the frozen diagnostic model | No |
| Standard deterministic evaluation | Clean, dropout, delay, outlier, bias and combined conditions with independent evaluation seeds | Primary results | No |
| Fault-parameter stress | bias_scale_1p5, bias_fast_drift, bias_long, combined_bias_scale_1p5 | Parameter-extrapolation evaluation | No |
| Fourteen-condition fault surface | Magnitude, drift, duration, and independent/common-mode axes | Failure-boundary evaluation | No |
| Cross-scale evaluation | Native re-evaluation and zero-shot deployment between 6 and 8 agents | Team-size transfer | No |

## Table S36

Supplement §22 Protected four-robot comparison of frozen estimators

Table S36. First team arrival and position error in all 20 single-arm hardware runs.

| Window | Method | Arrival 0 (s) | Arrival 1 (s) | RMSE 0 (cm) | RMSE 1 (cm) |
| --- | --- | --- | --- | --- | --- |
| Clean | NN23 | 20.86 | 16.76 | 1.29 | 1.31 |
| Clean | NIS_05 | 16.76 | 16.84 | 1.25 | 1.27 |
| Late position | NN23 | 16.58 | 16.53 | 25.24 | 25.26 |
| Late position | NIS_05 | 36.89 | 32.83 | 24.66 | 24.58 |
| Smooth | NN23 | 16.75 | 16.71 | 10.84 | 14.83 |
| Smooth | NIS_05 | — | 16.71 | 47.17 | 13.67 |
| Early position | NN23 | 17.13 | 16.96 | 25.54 | 25.44 |
| Early position | NIS_05 | — | — | 35.19 | 40.06 |
| Early position | Pure model | — | — | 41.58 | 53.74 |
| Early position | TRR | — | — | 44.17 | 36.73 |

## Table S37

Supplement §22.1 Persistent offsets and joint bias

Additional physical comparisons across batches 0 and 1. NR denotes no team arrival within 320 observations. Missing denotes an unavailable task endpoint.

| Condition | Method | Arrival 0/1 (s) | Position RMSE 0/1 (cm) | Velocity RMSE 0/1 (m/s) |
| --- | --- | --- | --- | --- |
| Persistent position | NN23 | NR / NR | 25.48 / 25.49 | — |
| Persistent position | NIS_05 | NR / NR | 69.93 / 75.51 | — |
| Persistent position | Pure model | NR / NR | 108.62 / 108.27 | — |
| Persistent position | TRR | NR / NR | 74.59 / 77.01 | — |
| Smooth | Pure model | NR / NR | 118.20 / 120.81 | — |
| Smooth | TRR | 30.52 / 31.41 | 24.08 / 24.12 | — |
| Joint | NN23 | 20.63 / 29.57 | 9.64 / 9.48 | 0.029 / 0.017 |
| Joint | Standard KF | NR / Missing | 32.22 / Missing | 0.316 / Missing |
| Joint | TRR | NR / NR | 101.67 / 108.20 | 0.014 / 0.019 |
