# (254,120) fixed Johannesson TBCC results

Unrestricted sweeps cover all 64 degree-7 ELFs for each fixed TBCC. Rankings use largest dmin first, then smallest A_dmin, with exact ties in both integers. Recalculated DSU at 2.5 dB and rate 120/254 is reported for comparison only. Joint ELF-TBCC searches remain missing; these are analytical bounds, not measured FER/BER.

| ν | Case | ELF (octal) | TBCC (octal) | dmin | A_dmin | DSU at 2.5 dB | Cyclic | Coverage |
|---:|---|---|---|---:|---:|---:|---|---|
| 3 | J-TBCC | 235 | [13,17] | 13 | 889 | 0.176590556422 | yes | 64/64 |
| 3 | ELF-TBCC | — | — | — | — | — | — | Missing |
| 4 | J-TBCC | 323 | [27,31] | 14 | 762 | 0.0613767110786 | yes | 64/64 |
| 4 | ELF-TBCC | — | — | — | — | — | — | Missing |
| 5 | J-TBCC | 357 | [53,75] | 15 | 1143 | 0.0281334356218 | yes | 64/64 |
| 5 | ELF-TBCC | — | — | — | — | — | — | Missing |
| 6 | J-TBCC | 217 | [133,171] | 16 | 889 | 0.0137994087923 | yes | 64/64 |
| 6 | ELF-TBCC | — | — | — | — | — | — | Missing |

Best cyclic ELF within each completed fixed-TBCC sweep:

| ν | ELF (octal) | TBCC (octal) | dmin | A_dmin | DSU at 2.5 dB |
|---:|---|---|---:|---:|---:|
| 3 | 235 | [13,17] | 13 | 889 | 0.176590556422 |
| 4 | 323 | [27,31] | 14 | 762 | 0.0613767110786 |
| 5 | 357 | [53,75] | 15 | 1143 | 0.0281334356218 |
| 6 | 217 | [133,171] | 16 | 889 | 0.0137994087923 |

The full rankings retain all candidates, including exact distance/multiplicity ties; DSU does not break those ties.

### ν=3 evidence

[Merged HDF5](../distance_spectrum_computation/output/k120n254v3_j_tbcc_sweep_gridsearch_merged.h5) · [distance-first ranking](../distance_spectrum_computation/output/k120n254-distance-first-reranking-20261006/nu3_rankings.csv) · [original production validation](../distance_spectrum_computation/output/k120n254-v3-m7-j-tbcc-run01/validation_report.json)

Ties: 235. Seven pilot/CPU spectra matched exactly. Execution details and hashes are in [the run manifest](../distance_spectrum_computation/output/k120n254-v3-m7-j-tbcc-run01/manifest.json).

### ν=4 evidence

[Merged HDF5](../distance_spectrum_computation/output/k120n254v4_j_tbcc_sweep_gridsearch_merged.h5) · [distance-first ranking](../distance_spectrum_computation/output/k120n254-distance-first-reranking-20261006/nu4_rankings.csv) · [original production validation](../distance_spectrum_computation/output/k120n254-v4v5v6-m7-j-tbcc-run01/nu4/validation_report.json)

Ties: 323. Seven pilot/CPU spectra matched exactly. Execution details and hashes are in [the run manifest](../distance_spectrum_computation/output/k120n254-v4v5v6-m7-j-tbcc-run01/manifest.json).

### ν=5 evidence

[Merged HDF5](../distance_spectrum_computation/output/k120n254v5_j_tbcc_sweep_gridsearch_merged.h5) · [distance-first ranking](../distance_spectrum_computation/output/k120n254-distance-first-reranking-20261006/nu5_rankings.csv) · [original production validation](../distance_spectrum_computation/output/k120n254-v4v5v6-m7-j-tbcc-run01/nu5/validation_report.json)

Ties: 357. Seven pilot/CPU spectra matched exactly. Execution details and hashes are in [the run manifest](../distance_spectrum_computation/output/k120n254-v4v5v6-m7-j-tbcc-run01/manifest.json).

### ν=6 evidence

[Merged HDF5](../distance_spectrum_computation/output/k120n254v6_j_tbcc_sweep_gridsearch_merged.h5) · [distance-first ranking](../distance_spectrum_computation/output/k120n254-distance-first-reranking-20261006/nu6_rankings.csv) · [original production validation](../distance_spectrum_computation/output/k120n254-v4v5v6-m7-j-tbcc-run01/nu6/validation_report.json)

Ties: 217. Seven pilot/CPU spectra matched exactly. Execution details and hashes are in [the run manifest](../distance_spectrum_computation/output/k120n254-v4v5v6-m7-j-tbcc-run01/manifest.json).

[Reranking validation report](../distance_spectrum_computation/output/k120n254-distance-first-reranking-20261006/validation_report.json) checks all 256 saved spectra and their unchanged source hashes. Original run rankings and retained documents preserve the former DSU selection rule as historical evidence.

### Previous DSU selections (historical)

| ν | Former ELF (octal) | dmin | A_dmin | DSU at 2.5 dB |
|---:|---|---:|---:|---:|
| 3 | 265 | 9 | 1 | 0.176501093262 |
| 4 | 361 | 13 | 127 | 0.0613746076167 |
| 5 | 357 | 15 | 1143 | 0.0281334356218 |
| 6 | 217 | 16 | 889 | 0.0137994087923 |

Exact wide spectra use 255×4 uint32 least-significant-first limbs. Retained evidence: `tbcc:tbcc-gridsearch-results/k120n254-v4v5v6-m7-j-tbcc-run01/retained/`. Restore exact objects with `rclone copyto` and verify SHA-256 against the retention manifest. Extract the pilot archive to a temporary directory and verify its member hashes.
## Joint ELF-TBCC results (strictly staged ν=3 → 4 → 5 → 6)

The joint domain uses the current mixed-degree TBCC enumerator. Each memory advances only after validation, local and Drive retention, publication, cleanup, and confirmed Colab session shutdown.

| ν | Joint winner ELF / TBCC (octal) | dmin | A_dmin | DSU at 2.5 dB | Cyclic | Coverage |
|---:|---|---:|---:|---:|---|---|
| 3 | — | — | — | — | — | Pending |
| 4 | — | — | — | — | — | Pending |
| 3 | 235 / [13,17] | 13 | 889 | 0.176590556422 | yes | 612/612 complete |
| 4 | 313 / [23,35] | 14 | 762 | 0.0613767110786 | yes | 2932/2932 complete |


### ν=3 joint-search evidence

Winner: ELF 235 with TBCC [13,17], dmin=13, A_dmin=889.
Best cyclic: 235 / ['13', '17']; best with both generators degree nu: 235 / ['13', '17'].
Full ranking: [CSV](../distance_spectrum_computation/output/k120n254-v3v4v5v6-m7-joint-run01/nu3/rankings.csv) · [validation](../distance_spectrum_computation/output/k120n254-v3v4v5v6-m7-joint-run01/nu3/validation_report.json).

### ν=4 joint-search evidence

Winner: ELF 313 with TBCC [23,35], dmin=14, A_dmin=762.
Best cyclic: 313 / ['23', '35']; best with both generators degree nu: 313 / ['23', '35'].
Full ranking: [CSV](../distance_spectrum_computation/output/k120n254-v3v4v5v6-m7-joint-run01/nu4/rankings.csv) · [validation](../distance_spectrum_computation/output/k120n254-v3v4v5v6-m7-joint-run01/nu4/validation_report.json).
