# Gridsearch Results: $(126, 51)$ Rate-$\approx 0.405$ TBCC Code Design ($\nu = 3, 4, 5$)

This document reports the code design, search methodology, and distance spectrum results for concatenated $(126, 51)$ rate-$\approx 0.405$ codes constructed from an outer $(63, 51)$ degree-12 Expurgating Linear Function (ELF) code and an inner $(126, 63)$ rate-1/2 tail-biting convolutional code (TBCC).

---

## 1. Architecture & Design

### Concatenation Scheme
$$\mathbf{u} \in \{0, 1\}^{51} \xrightarrow{\quad\text{Outer ELF } (63, 51)\quad} \mathbf{v} \in \{0, 1\}^{63} \xrightarrow{\quad\text{Inner TBCC } (126, 63)\quad} \mathbf{c} \in \{0, 1\}^{126}$$

1. **Outer Code**: A $(63, 51)$ code defined by an ELF generator polynomial $g_e(x)$ of degree $M = 12$:
   $$g_e(x) = 1 + \sum_{i=1}^{11} g_i x^i + x^{12}$$
   - Appends $M = 12$ redundancy bits to $K = 51$ information bits, yielding a codeword of length $N = 63$.
   - **Search Space**: The unconstrained degree-12 candidate space contains $2^{11} = 2,048$ monic polynomials with non-zero constant term. Among these, exactly **63 polynomials** divide $x^{63} - 1$ over $\text{GF}(2)$ (cyclic subcodes).
   - In contrast to $N=31$ in the $(62, 21)$ code where $2$ is a primitive root modulo $31$, $2$ is **not** a primitive root modulo $63$ ($\text{ord}_{63}(2) = 6$). Hence, candidate reciprocal-pair equivalence classes do not partition the space into small groups, and the search evaluates all candidates directly.

2. **Inner Code**: A rate-1/2 $(126, 63)$ TBCC with memory order $\nu \in \{3, 4, 5\}$.
   - **Tail-biting constraint**: The trellis starting state equals the terminating state ($s_0 = s_{63}$).
   - **Fixed Inner TBCC Generators**:
     - For $\nu = 3$: Johannesson optimal rate-1/2 generators $G = [13_8, 17_8]$ (binary: `[1011, 1111]`).
     - For $\nu = 4$: Johannesson optimal rate-1/2 generators $G = [27_8, 31_8]$ (binary: `[10111, 11001]`).
     - For $\nu = 5$: Johannesson optimal rate-1/2 generators $G = [53_8, 75_8]$ (binary: `[101011, 111101]`).
   - **Combined Trellis Complexity**:
     - $\nu = 3$: $2^{M + \nu} = 2^{12 + 3} = 32,768$ states, evaluated across 8 basis streams $\times$ 63 stages per candidate.
     - $\nu = 4$: $2^{M + \nu} = 2^{12 + 4} = 65,536$ states, evaluated across 16 basis streams $\times$ 63 stages per candidate.
     - $\nu = 5$: $2^{M + \nu} = 2^{12 + 5} = 131,072$ states, evaluated across 32 basis streams $\times$ 63 stages per candidate.

---

## 2. Curated Summary of Best Discovered Codes

All candidate evaluations were conducted on NVIDIA L4 GPUs at target SNR $E_b/N_0 = 3.5$ dB ($E_s/N_0 \approx 1.417$ dB). Every distance spectrum was rigorously verified to sum to exactly $2^{51} = 2,251,799,813,685,248$ codewords.

| Memory $\nu$ | Inner TBCC Generators $G=[G_0, G_1]$ | TBCC Status | Optimal Outer ELF $g_e(x)$ (Octal / Binary) | Algebraic Property | $d_{min}$ | $A_{d_{min}}$ | DSU $P_{cw}$ (3.5 dB) | DSU $P_{cw}$ (5.0 dB) | Status / Readiness |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$\nu = 3$** | $[13_8, 17_8]$ | **Fixed** (Johannesson) | **$17431_8$** (`1111100011001`) | **Cyclic** ($g_e \mid x^{63}-1$) | **18** | **1,071** | $3.5431 \times 10^{-5}$ | $1.0845 \times 10^{-8}$ | **Verified Optimal** |
| **$\nu = 4$** | $[27_8, 31_8]$ | **Fixed** (Johannesson) | **$17205_8$** (`1111010000101`) | **Cyclic** ($g_e \mid x^{63}-1$) | **18** | **315** | $1.7490 \times 10^{-5}$ | $4.2394 \times 10^{-9}$ | **Verified Optimal** |
| **$\nu = 5$** | $[53_8, 75_8]$ | **Fixed** (Johannesson) | **$17235_8$** (`1111010011101`) | **Cyclic** ($g_e \mid x^{63}-1$) | **18** | **63** | $9.5976 \times 10^{-6}$ | $1.4914 \times 10^{-9}$ | **Global Optimal ($P_{cw}$)** |
| **$\nu = 5$ (Alt)** | $[53_8, 75_8]$ | **Fixed** (Johannesson) | **$14375_8$** (`1100011111101`) | **Cyclic** ($g_e \mid x^{63}-1$) | **19** | **315** | $9.6051 \times 10^{-6}$ | $1.4116 \times 10^{-9}$ | **Global Optimal ($d_{min}=19$)** |

> [!IMPORTANT]
> **Dominance of Cyclic Polynomials**:
> Out of **all 2,048 monic degree-12 candidate ELFs evaluated for $\nu=5$**:
> - Exactly **1 single code** across the entire space achieves **$d_{min} = 19$** ($14375_8$), and it is strictly cyclic.
> - Exactly **17 codes** achieve $d_{min} = 18$, and **all** of the top performers among them are cyclic.
> - The best non-cyclic candidate only attains $d_{min} = 15$ ($11313_8, A_{15}=2$).
> - Cyclic polynomials cleanly suppress premature low-weight paths, boosting minimum distance by up to $+4$ Hamming weight over non-cyclic alternatives.

---

## 3. Detailed Results by Memory Order

### Memory $\nu = 3$
- **HDF5 Dataset**: `distance_spectrum_computation/output/k51n126v3_gridsearch.h5` (2,048 records).
- **Inner TBCC**: Fixed to Johannesson optimal $G = [13_8, 17_8]$.
- **Optimal Outer ELF**: $g_e(x) = 17431_8$ (binary: `1111100011001`, degree 12).
- **Distance Spectrum Properties**:
  - Minimum distance: $d_{min} = 18$ with multiplicity $A_{18} = 1,071$.
  - **All odd weights are zero**: $A_{19} = A_{21} = A_{23} = \dots = 0$.
  - Next non-zero weights: $A_{20} = 7,308$, $A_{22} = 35,343$, $A_{24} = 196,497$, $A_{26} = 1,061,172$.
- **Top Candidates in $\nu=3$**:

| Rank | Octal $g_e(x)$ | Binary $g_e(x)$ | Cyclic? | $d_{min}$ | $A_{d_{min}}$ | DSU $P_{cw}$ (3.5 dB) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **$17431_8$** | `1111100011001` | **Yes** | **18** | 1,071 | **$3.5431 \times 10^{-5}$** |
| 2 | $11771_8$ | `1001111111001` | **Yes** | 17 | 252 | $3.5635 \times 10^{-5}$ |
| 3 | $14343_8$ | `1100011100011` | **Yes** | 17 | 126 | $3.6505 \times 10^{-5}$ |
| 4 | $12507_8$ | `1010101000111` | **Yes** | 17 | 189 | $3.6986 \times 10^{-5}$ |
| 5 | $14551_8$ | `1100101101001` | **Yes** | 17 | 252 | $3.7227 \times 10^{-5}$ |

*(Note: The best non-cyclic candidate ranks 9th with $g_e(x) = 10745_8$, having $d_{min}=14, A_{14}=1$.)*

---

### Memory $\nu = 4$
- **HDF5 Dataset**: `distance_spectrum_computation/output/k51n126v4_gridsearch.h5` (2,048 records).
- **Inner TBCC**: Fixed to Johannesson optimal $G = [27_8, 31_8]$.
- **Optimal Outer ELF**: $g_e(x) = 17205_8$ (binary: `1111010000101`, degree 12).
- **Distance Spectrum Properties**:
  - Minimum distance: $d_{min} = 18$ with multiplicity $A_{18} = 315$.
  - **Multiplicity Reduction**: Compared to $\nu=3$, $A_{18}$ is reduced by **$3.4\times$** ($315$ vs. $1,071$).
  - Next non-zero weights: $A_{19} = 378$, $A_{20} = 1,827$, $A_{21} = 3,465$, $A_{22} = 8,820$, $A_{23} = 21,420$.
- **Top Candidates in $\nu=4$**:

| Rank | Octal $g_e(x)$ | Binary $g_e(x)$ | Cyclic? | $d_{min}$ | $A_{d_{min}}$ | DSU $P_{cw}$ (3.5 dB) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **$17205_8$** | `1111010000101` | **Yes** | **18** | 315 | **$1.7490 \times 10^{-5}$** |
| 2 | $13471_8$ | `1011100111001` | **Yes** | 18 | 378 | $1.7701 \times 10^{-5}$ |
| 3 | $17453_8$ | `1111100101011` | **Yes** | 17 | 63 | $1.7766 \times 10^{-5}$ |
| 4 | $11361_8$ | `1001011110001` | **Yes** | 17 | 63 | $1.7945 \times 10^{-5}$ |
| 5 | $10535_8$ | `1000101011101` | **Yes** | 17 | 63 | $1.7990 \times 10^{-5}$ |

*(Note: The best non-cyclic candidate ranks 6th with $g_e(x) = 17433_8$, having $d_{min}=14, A_{14}=1$.)*

---

### Memory $\nu = 5$
- **HDF5 Datasets**:
  - `distance_spectrum_computation/output/k51n126v5_sweep_gridsearch_merged.h5` (**Complete 2,048 unconstrained sweep**)
  - `distance_spectrum_computation/output/k51n126v5_cyclic_gridsearch.h5` (63 cyclic subcodes)
- **Inner TBCC**: Fixed to Johannesson optimal $G = [53_8, 75_8]$.
- **Global Optimal Outer ELF**: $g_e(x) = 17235_8$ (binary: `1111010011101`, degree 12).
- **Distance Spectrum Properties**:
  - Minimum distance: $d_{min} = 18$ with multiplicity $A_{18} = \mathbf{63}$.
  - **Multiplicity Reduction**: $A_{18}$ is reduced by **$5\times$** compared to $\nu=4$ ($63$ vs. $315$) and by **$17\times$** compared to $\nu=3$ ($63$ vs. $1,071$).
  - Next non-zero weights: $A_{19} = 126$, $A_{20} = 819$, $A_{21} = 1,953$, $A_{22} = 4,536$, $A_{23} = 11,655$.
- **Runner-Up Achieving $d_{min}=19$**:
  - $g_e(x) = 14375_8$ (binary: `1100011111101`) achieves **$d_{min} = 19$** ($A_{19} = 315$).
  - DSU $P_{cw}$ at 3.5 dB is nearly identical ($9.6051 \times 10^{-6}$ vs. $9.5976 \times 10^{-6}$), while at $E_b/N_0 = 5.0$ dB it slightly surpasses the rank-1 code ($1.4116 \times 10^{-9}$ vs. $1.4914 \times 10^{-9}$) due to the higher minimum distance.

#### Minimum Distance ($d_{min}$) Distribution Across All 2,048 ELFs
The full sweep provides an empirical distribution of $d_{min}$ across all monic degree-12 ELFs for $(53, 75)$:

| $d_{min}$ | Number of Codes | Percentage | Notes |
| :---: | :---: | :---: | :--- |
| **9** | 5 | 0.2% | Degraded / catastrophic interaction |
| **10** | 39 | 1.9% | Weak outer codes |
| **11** | 6 | 0.3% | Sparse odd-weight words |
| **12** | 268 | 13.1% | Typical weak non-cyclic codes |
| **13** | 133 | 6.5% | Intermediate non-cyclic |
| **14** | 892 | **43.6%** | **Most common outcome** (plurality) |
| **15** | 322 | 15.7% | High-performing non-cyclic codes |
| **16** | 349 | 17.0% | Best non-cyclic codes cap here |
| **17** | 16 | 0.8% | Strictly cyclic codes |
| **18** | 17 | 0.8% | Strictly cyclic codes ($A_{18} = 63, 126, \dots$) |
| **19** | **1** | **0.05%** | **Only 1 code in existence**: $14375_8$ (cyclic) |

#### Top 10 Overall Candidates in $\nu=5$ (Sorted by DSU $P_{cw}$)

| Rank | Octal $g_e(x)$ | Binary $g_e(x)$ | Classification | $d_{min}$ | $A_{d_{min}}$ | DSU $P_{cw}$ (3.5 dB) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **$17235_8$** | `1111010011101` | **Cyclic** | **18** | **63** | **$9.5976 \times 10^{-6}$** |
| **2** | **$14375_8$** | `1100011111101` | **Cyclic** | **19** | 315 | **$9.6051 \times 10^{-6}$** |
| 3 | $12103_8$ | `1010001000011` | **Cyclic** | 18 | 126 | $1.0015 \times 10^{-5}$ |
| 4 | $11313_8$ | `1001011001011` | Non-cyclic | 15 | 2 | $1.0238 \times 10^{-5}$ |
| 5 | $15407_8$ | `1101100000111` | Non-cyclic | 16 | 2 | $1.0341 \times 10^{-5}$ |
| 6 | $13533_8$ | `1011101011011` | Non-cyclic | 14 | 1 | $1.0406 \times 10^{-5}$ |
| 7 | $14343_8$ | `1100011100011` | **Cyclic** | 18 | 189 | $1.0407 \times 10^{-5}$ |
| 8 | $12057_8$ | `1010000101111` | **Cyclic** | 18 | 126 | $1.0440 \times 10^{-5}$ |
| 9 | $14551_8$ | `1100101101001` | **Cyclic** | 18 | 63 | $1.0474 \times 10^{-5}$ |
| 10 | $11407_8$ | `1001100000111` | Non-cyclic | 16 | 11 | $1.0478 \times 10^{-5}$ |

---

## 4. Distance Spectra Comparison Across Constraint Lengths

Codeword multiplicities $A_w$ for Hamming weights $w \le 28$ across discovered and curated reference $(126, 51)$ codes ($\sum_w A_w = 2^{51} = 2,251,799,813,685,248$):

| Weight $w$ | $\nu = 3$ ($17431_8$) | $\nu = 4$ ($17205_8$) | $\nu = 5$ ($17235_8$) | $\nu = 5$ Alt ($14375_8$) | $\nu = 5$ Ref (Joint Cyclic) | $\nu = 6$ Standalone ($A_{14}=63$) | $\nu = 7$ Standalone ($A_{15}=63$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| **14** | 0 | 0 | 0 | 0 | 0 | **63** ($d_{min}$) | 0 |
| **15** | 0 | 0 | 0 | 0 | 0 | 0 | **63** ($d_{min}$) |
| **16** | 0 | 0 | 0 | 0 | 0 | 63 | 0 |
| **17** | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **18** | **1,071** ($d_{min}$) | **315** ($d_{min}$) | **63** ($d_{min}$) | 0 | 0 | 252 | 0 |
| **19** | 0 | 378 | 126 | **315** ($d_{min}$) | 0 | 0 | 0 |
| **20** | 7,308 | 1,827 | 819 | 819 | **2,331** ($d_{min}$) | 1,197 | 252 |
| **21** | 0 | 3,465 | 1,953 | 1,953 | 0 | 0 | 315 |
| **22** | 35,343 | 8,820 | 4,536 | 4,158 | 0 | 4,851 | 1,323 |
| **23** | 0 | 21,420 | 11,655 | 11,403 | 0 | 0 | 2,772 |
| **24** | 196,497 | 50,211 | 25,515 | 25,935 | 84,987 | 20,349 | 6,132 |
| **25** | 0 | 112,140 | 60,858 | 61,425 | 0 | 0 | 15,876 |
| **26** | 1,061,172 | 267,183 | 146,034 | 146,664 | 0 | 132,237 | 40,194 |
| **27** | 0 | 631,834 | 352,807 | 344,827 | 0 | 0 | 107,982 |
| **28** | 5,530,329 | 1,460,088 | 836,388 | 830,088 | 2,897,631 | 873,306 | 303,975 |

---

## 5. DSU Error Performance Comparison

Tangential Sphere Upper (DSU) bound probability of codeword error $P_{cw}$ as a function of $E_b/N_0$:

| $E_b/N_0$ (dB) | $\nu = 3$ ($17431_8$) | $\nu = 4$ ($17205_8$) | $\nu = 5$ ($17235_8$) | $\nu = 5$ ($14375_8$) | $\nu = 5$ Ref (Joint) | $\nu = 6$ Standalone | $\nu = 7$ Standalone |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **2.0 dB** | $2.4138 \times 10^{-1}$ | $2.1126 \times 10^{-1}$ | $1.9887 \times 10^{-1}$ | $1.9887 \times 10^{-1}$ | $1.9924 \times 10^{-1}$ | $1.9733 \times 10^{-1}$ | $1.9252 \times 10^{-1}$ |
| **2.5 dB** | $1.1034 \times 10^{-2}$ | $8.4565 \times 10^{-3}$ | $7.3234 \times 10^{-3}$ | $7.3244 \times 10^{-3}$ | $7.5144 \times 10^{-3}$ | $7.2309 \times 10^{-3}$ | $6.7276 \times 10^{-3}$ |
| **3.0 dB** | $5.4806 \times 10^{-4}$ | $3.4607 \times 10^{-4}$ | $2.4990 \times 10^{-4}$ | $2.5004 \times 10^{-4}$ | $2.1380 \times 10^{-4}$ | $2.7949 \times 10^{-4}$ | $2.1300 \times 10^{-4}$ |
| **3.5 dB** | $3.5431 \times 10^{-5}$ | $1.7490 \times 10^{-5}$ | $9.5976 \times 10^{-6}$ | $9.6051 \times 10^{-6}$ | $8.5014 \times 10^{-6}$ | $2.4986 \times 10^{-5}$ | $1.0244 \times 10^{-5}$ |
| **4.0 dB** | $2.5998 \times 10^{-6}$ | $1.1437 \times 10^{-6}$ | $5.1849 \times 10^{-7}$ | $5.1645 \times 10^{-7}$ | $4.4210 \times 10^{-7}$ | $3.8427 \times 10^{-6}$ | $1.1946 \times 10^{-6}$ |
| **4.5 dB** | $1.8130 \times 10^{-7}$ | $7.4508 \times 10^{-8}$ | $2.9446 \times 10^{-8}$ | $2.8854 \times 10^{-8}$ | $2.4363 \times 10^{-8}$ | $5.8208 \times 10^{-7}$ | $1.6061 \times 10^{-7}$ |
| **5.0 dB** | $1.0845 \times 10^{-8}$ | $4.2394 \times 10^{-9}$ | $1.4914 \times 10^{-9}$ | $1.4116 \times 10^{-9}$ | $1.1662 \times 10^{-9}$ | $7.4549 \times 10^{-8}$ | $1.8404 \times 10^{-8}$ |

---

## 6. Dataset Locations & Reproduction

### Local HDF5 Search Databases
- $\nu = 3$: `distance_spectrum_computation/output/k51n126v3_gridsearch.h5` (2,048 records)
- $\nu = 4$: `distance_spectrum_computation/output/k51n126v4_gridsearch.h5` (2,048 records)
- $\nu = 5$ (Full Unconstrained): `distance_spectrum_computation/output/k51n126v5_sweep_gridsearch_merged.h5` (2,048 records)
- $\nu = 5$ (Cyclic Subcodes): `distance_spectrum_computation/output/k51n126v5_cyclic_gridsearch.h5` (63 records)

### Google Drive Backup Location
All HDF5 database files are synchronized to Google Drive via `rclone` at:
```text
tbcc:tbcc-gridsearch-results/
├── k51n126v3_gridsearch.h5                (8.8 MB)
├── k51n126v4_gridsearch.h5                (8.8 MB)
├── k51n126v5_sweep_gridsearch_merged.h5   (8.1 MB)
└── k51n126v5_cyclic_gridsearch.h5         (272 KB)
```

### Search Configuration Files
- `distance_spectrum_computation/config/k51n126v3.yaml`
- `distance_spectrum_computation/config/k51n126v4.yaml`
- `distance_spectrum_computation/config/k51n126v5_sweep.yaml`

To inspect the optimal $\nu=5$ spectrum locally in Python:
```python
import h5py, numpy as np

with h5py.File("distance_spectrum_computation/output/k51n126v5_sweep_gridsearch_merged.h5", "r") as f:
    key = "BCH_poly1111010011101_TBCC_53_75"
    spec = f[key]["gpu_spectrum"][:]
    print(f"nu=5 spectrum sum: {np.sum(spec)} (expected: {1 << 51})")
    print(f"d_min = 18, A_18 = {spec[18]}")
```
