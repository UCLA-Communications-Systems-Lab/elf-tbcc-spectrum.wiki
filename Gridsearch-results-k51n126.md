# Gridsearch Results: $(126, 51)$ Rate-$\approx 0.405$ TBCC Code Design ($\nu = 3, 4$)

This document reports the code design, search methodology, and distance spectrum results for concatenated $(126, 51)$ rate-$\approx 0.405$ codes constructed from an outer $(63, 51)$ degree-12 Expurgating Linear Function (ELF) code and an inner $(126, 63)$ rate-1/2 tail-biting convolutional code (TBCC).

---

## 1. Architecture & Design

### Concatenation Scheme
$$\mathbf{u} \in \{0, 1\}^{51} \xrightarrow{\quad\text{Outer ELF } (63, 51)\quad} \mathbf{v} \in \{0, 1\}^{63} \xrightarrow{\quad\text{Inner TBCC } (126, 63)\quad} \mathbf{c} \in \{0, 1\}^{126}$$

1. **Outer Code**: A $(63, 51)$ code defined by an ELF generator polynomial $g_e(x)$ of degree $M = 12$:
   $$g_e(x) = 1 + \sum_{i=1}^{11} g_i x^i + x^{12}$$
   - Appends $M = 12$ redundancy bits to $K = 51$ information bits, yielding a codeword of length $N = 63$.
   - **Search Space**: The unconstrained degree-12 candidate space contains $2^{11} = 2,048$ monic polynomials with non-zero constant term. Among these, exactly **63 polynomials** divide $x^{63} - 1$ over $\text{GF}(2)$ (cyclic subcodes).
   - In contrast to $N=31$ in the $(62, 21)$ code where $2$ is a primitive root modulo $31$, $2$ is **not** a primitive root modulo $63$ ($\text{ord}_{63}(2) = 6$). Hence, reciprocal pairing was not used to pre-filter, and the full space of 2,048 polynomials was exhaustively searched for each memory order.

2. **Inner Code**: A rate-1/2 $(126, 63)$ TBCC with memory order $\nu \in \{3, 4\}$.
   - **Tail-biting constraint**: The trellis starting state equals the terminating state ($s_0 = s_{63}$).
   - **Fixed Inner TBCC Generators**:
     - For $\nu = 3$: Johannesson optimal rate-1/2 generators $G = [13_8, 17_8]$ (binary: `[1011, 1111]`).
     - For $\nu = 4$: Johannesson optimal rate-1/2 generators $G = [27_8, 31_8]$ (binary: `[10111, 11001]`).
   - **Combined Trellis Complexity**:
     - $\nu = 3$: $2^{M + \nu} = 2^{12 + 3} = 32,768$ states, evaluated across 8 basis streams $\times$ 63 stages per candidate.
     - $\nu = 4$: $2^{M + \nu} = 2^{12 + 4} = 65,536$ states, evaluated across 16 basis streams $\times$ 63 stages per candidate.

---

## 2. Curated Summary of Best Discovered Codes

All 2,048 candidate polynomials were evaluated on an NVIDIA L4 GPU at target SNR $E_b/N_0 = 3.5$ dB ($E_s/N_0 \approx 1.417$ dB). Every distance spectrum was rigorously verified to sum to exactly $2^{51} = 2,251,799,813,685,248$ codewords.

| Memory $\nu$ | Inner TBCC Generators $G=[G_0, G_1]$ | TBCC Status | Optimal Outer ELF $g_e(x)$ (Octal / Binary) | Algebraic Property | $d_{min}$ | $A_{d_{min}}$ | DSU $P_{cw}$ (3.5 dB) | DSU $P_{cw}$ (5.0 dB) | Status / Readiness |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$\nu = 3$** | $[13_8, 17_8]$ | **Fixed** (Johannesson) | **$17431_8$** (`1111100011001`) | **Cyclic** ($g_e \mid x^{63}-1$) | **18** | **1,071** | $3.5431 \times 10^{-5}$ | $1.0845 \times 10^{-8}$ | **Verified Optimal** |
| **$\nu = 4$** | $[27_8, 31_8]$ | **Fixed** (Johannesson) | **$17205_8$** (`1111010000101`) | **Cyclic** ($g_e \mid x^{63}-1$) | **18** | **315** | $1.7490 \times 10^{-5}$ | $4.2394 \times 10^{-9}$ | **Verified Optimal** |

> [!IMPORTANT]
> **Dominance of Cyclic Polynomials**:
> In both the $\nu=3$ and $\nu=4$ sweeps across all 2,048 unconstrained candidates, **the top-ranked polynomials are strictly cyclic** (divisors of $x^{63}-1$).
> - Non-cyclic candidates suffer from premature low-weight words ($d_{min} = 14$), which degrades their error floor at moderate and high SNRs.
> - The cyclic algebraic structure enforces an effective distance barrier, elevating $d_{min}$ to **18** in both cases.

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
- **Top 5 Candidates in $\nu=3$**:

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
- **Top 5 Candidates in $\nu=4$**:

| Rank | Octal $g_e(x)$ | Binary $g_e(x)$ | Cyclic? | $d_{min}$ | $A_{d_{min}}$ | DSU $P_{cw}$ (3.5 dB) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | **$17205_8$** | `1111010000101` | **Yes** | **18** | 315 | **$1.7490 \times 10^{-5}$** |
| 2 | $13471_8$ | `1011100111001` | **Yes** | 18 | 378 | $1.7701 \times 10^{-5}$ |
| 3 | $17453_8$ | `1111100101011` | **Yes** | 17 | 63 | $1.7766 \times 10^{-5}$ |
| 4 | $11361_8$ | `1001011110001` | **Yes** | 17 | 63 | $1.7945 \times 10^{-5}$ |
| 5 | $10535_8$ | `1000101011101` | **Yes** | 17 | 63 | $1.7990 \times 10^{-5}$ |

*(Note: The best non-cyclic candidate ranks 6th with $g_e(x) = 17433_8$, having $d_{min}=14, A_{14}=1$.)*

---

## 4. Distance Spectra Comparison Across Constraint Lengths

Codeword multiplicities $A_w$ for Hamming weights $w \le 28$ across discovered and curated reference $(126, 51)$ codes ($\sum_w A_w = 2^{51} = 2,251,799,813,685,248$):

| Weight $w$ | $\nu = 3$ ($G=[13, 17], 17431_8$) | $\nu = 4$ ($G=[27, 31], 17205_8$) | $\nu = 5$ Cyclic (Reference) | $\nu = 6$ Standalone ($A_{14}=63$) | $\nu = 7$ Standalone ($A_{15}=63$) | $\nu = 8$ Standalone (ELF 1539) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | 1 | 1 | 1 | 1 | 1 | 1 |
| **14** | 0 | 0 | 0 | **63** ($d_{min}$) | 0 | 0 |
| **15** | 0 | 0 | 0 | 0 | **63** ($d_{min}$) | 0 |
| **16** | 0 | 0 | 0 | 63 | 0 | 0 |
| **17** | 0 | 0 | 0 | 0 | 0 | 0 |
| **18** | **1,071** ($d_{min}$) | **315** ($d_{min}$) | 0 | 252 | 0 | 0 |
| **19** | 0 | 378 | 0 | 0 | 0 | 0 |
| **20** | 7,308 | 1,827 | **2,331** ($d_{min}$) | 1,197 | 252 | 0 |
| **21** | 0 | 3,465 | 0 | 0 | 315 | 0 |
| **22** | 35,343 | 8,820 | 0 | 4,851 | 1,323 | **1,071** ($d_{min}$) |
| **23** | 0 | 21,420 | 0 | 0 | 2,772 | 0 |
| **24** | 196,497 | 50,211 | 84,987 | 20,349 | 6,132 | 5,796 |
| **25** | 0 | 112,140 | 0 | 0 | 15,876 | 0 |
| **26** | 1,061,172 | 267,183 | 0 | 132,237 | 40,194 | 46,998 |
| **27** | 0 | 631,834 | 0 | 0 | 107,982 | 0 |
| **28** | 5,530,329 | 1,460,088 | 2,897,631 | 873,306 | 303,975 | 481,644 |

---

## 5. DSU Error Performance Comparison

Tangential Sphere Upper (DSU) bound probability of codeword error $P_{cw}$ as a function of $E_b/N_0$:

| $E_b/N_0$ (dB) | $\nu = 3$ ($17431_8$) | $\nu = 4$ ($17205_8$) | $\nu = 5$ Joint Cyclic | $\nu = 6$ Standalone | $\nu = 7$ Standalone | $\nu = 8$ Standalone |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **2.0 dB** | $2.4138 \times 10^{-1}$ | $2.1126 \times 10^{-1}$ | $1.9924 \times 10^{-1}$ | $1.9733 \times 10^{-1}$ | $1.9472 \times 10^{-1}$ | $1.9056 \times 10^{-1}$ |
| **2.5 dB** | $1.1034 \times 10^{-2}$ | $8.4565 \times 10^{-3}$ | $7.5144 \times 10^{-3}$ | $7.2309 \times 10^{-3}$ | $6.9744 \times 10^{-3}$ | $6.6575 \times 10^{-3}$ |
| **3.0 dB** | $5.4806 \times 10^{-4}$ | $3.4607 \times 10^{-4}$ | $2.1380 \times 10^{-4}$ | $2.7949 \times 10^{-4}$ | $2.1300 \times 10^{-4}$ | $1.6903 \times 10^{-4}$ |
| **3.5 dB** | $3.5431 \times 10^{-5}$ | $1.7490 \times 10^{-5}$ | $8.5014 \times 10^{-6}$ | $2.4986 \times 10^{-5}$ | $1.0244 \times 10^{-5}$ | $3.8571 \times 10^{-6}$ |
| **4.0 dB** | $2.5998 \times 10^{-6}$ | $1.1437 \times 10^{-6}$ | $4.4210 \times 10^{-7}$ | $3.8427 \times 10^{-6}$ | $1.1946 \times 10^{-6}$ | $8.9355 \times 10^{-8}$ |
| **4.5 dB** | $1.8130 \times 10^{-7}$ | $7.4508 \times 10^{-8}$ | $2.4363 \times 10^{-8}$ | $5.8208 \times 10^{-7}$ | $1.6061 \times 10^{-7}$ | $2.0486 \times 10^{-9}$ |
| **5.0 dB** | $1.0845 \times 10^{-8}$ | $4.2394 \times 10^{-9}$ | $1.1662 \times 10^{-9}$ | $7.4549 \times 10^{-8}$ | $1.8404 \times 10^{-8}$ | $5.4014 \times 10^{-11}$ |

### Key Observations:
1. **Low-Trellis Superiority at Moderate-to-High SNR**:
   - At $E_b/N_0 \ge 3.5$ dB, the **$\nu = 4$ code ($16$ trellis states)** outperforms the unconcatenated **$\nu = 6$ code ($64$ trellis states)**, despite requiring $1/4$ the trellis decoding complexity.
   - At $E_b/N_0 \ge 4.0$ dB, the $\nu = 4$ code matches and then surpasses the **$\nu = 7$ standalone code ($128$ trellis states)** ($7.45 \times 10^{-8}$ vs. $1.61 \times 10^{-7}$ at $4.5$ dB).
   - Even the ultra-lightweight **$\nu = 3$ code ($8$ trellis states)** beats the $\nu = 6$ standalone code by nearly $7\times$ at $5.0$ dB ($1.08 \times 10^{-8}$ vs. $7.45 \times 10^{-8}$).
2. **Mechanism**:
   - The standalone $\nu = 6$ and $\nu = 7$ codes have small minimum distances ($d_{min} = 14$ and $15$, respectively).
   - The ELF concatenation successfully purges the low-weight codewords, achieving $d_{min} = 18$ for both $\nu=3$ and $\nu=4$, steepening the waterfall and dramatically lowering the asymptotic error floor.

---

## 6. Dataset Locations & Reproduction

### HDF5 Search Databases
- $\nu = 3$: `distance_spectrum_computation/output/k51n126v3_gridsearch.h5` (2,048 records)
- $\nu = 4$: `distance_spectrum_computation/output/k51n126v4_gridsearch.h5` (2,048 records)

### Search Configuration Files
- `distance_spectrum_computation/config/k51n126v3.yaml`
- `distance_spectrum_computation/config/k51n126v4.yaml`

To inspect the optimal spectra locally in Python:
```python
import h5py, numpy as np

# Inspect nu=3 optimal spectrum
with h5py.File("distance_spectrum_computation/output/k51n126v3_gridsearch.h5", "r") as f:
    key = "BCH_poly1111100011001_TBCC_13_17"
    spec = f[key]["gpu_spectrum"][:]
    print(f"nu=3 spectrum sum: {np.sum(spec)} (expected: {1 << 51})")
    print(f"d_min = 18, A_18 = {spec[18]}")

# Inspect nu=4 optimal spectrum
with h5py.File("distance_spectrum_computation/output/k51n126v4_gridsearch.h5", "r") as f:
    key = "BCH_poly1111010000101_TBCC_27_31"
    spec = f[key]["gpu_spectrum"][:]
    print(f"nu=4 spectrum sum: {np.sum(spec)} (expected: {1 << 51})")
    print(f"d_min = 18, A_18 = {spec[18]}")
```
