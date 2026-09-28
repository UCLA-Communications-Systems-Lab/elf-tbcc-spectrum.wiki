# Gridsearch Results: $(62, 21)$ Rate-1/3 TBCC Code Design Across Memory Orders ($\nu = 3, 4, 5, 6$)

This document reports the code design, search methodology, and distance spectrum results for concatenated $(62, 21)$ rate-1/3 codes constructed from an outer $(31, 21)$ Expurgating Linear Function (ELF) cyclic code and an inner $(62, 31)$ rate-1/2 tail-biting convolutional code (TBCC).

---

## 1. Architecture & Design

### Concatenation Scheme
$$\mathbf{u} \in \{0, 1\}^{21} \xrightarrow{\quad\text{Outer ELF } (31, 21)\quad} \mathbf{v} \in \{0, 1\}^{31} \xrightarrow{\quad\text{Inner TBCC } (62, 31)\quad} \mathbf{c} \in \{0, 1\}^{62}$$

1. **Outer Code**: A $(31, 21)$ cyclic code defined by generator polynomial $g_e(x)$ of degree $M = 10$:
   $$g_e(x) = 1 + \sum_{i=1}^{9} g_i x^i + x^{10}$$
   - Appends $M = 10$ parity bits to the $K = 21$ information bits, yielding a codeword of length $N = 31$.
   - Because $N = 31$ is prime and 2 is a primitive root modulo 31, candidate reciprocal-pair equivalence classes reduce the search space to 512 candidate polynomials.

2. **Inner Code**: A rate-1/2 $(62, 31)$ TBCC with memory order $\nu \in \{3, 4, 5, 6\}$.
   - Encoder generators $G = [G_0, G_1]$ operating over a trellis with $2^\nu$ states per stage.
   - **Tail-biting constraint**: The trellis starting state equals the terminating state ($s_0 = s_K$).
   - Combined folded-shift trellis complexity: $2^{M + \nu} = 2^{10 + \nu}$ states (16,384 states for $\nu=4$; 32,768 states for $\nu=5$; 65,536 states for $\nu=6$).

---

## 2. Curated Best Codes ($\nu = 3, 4, 5, 6$)

The following table summarizes the best codes identified from the evaluation of the repository's HDF5 gridsearch datasets.

| Memory $\nu$ | TBCC Generators $G=[G_0, G_1]$ | TBCC Search Status | Best ELF Poly $g_e(x)$ (Octal / Binary) | ELF Search Status | $d_{min}$ | $A_{d_{min}}$ | DSU $P_{cw}$ (5 dB) | Status / Readiness |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$\nu = 3$** | $[13_8, 17_8]$ | **Joint Search** (4,880 pairs) & Fixed Johannesson | **$2655_8$** (`10110101101`) | Swept (512 candidates) | **15** | **31** | $1.5014 \times 10^{-6}$ | **Verified Optimal** |
| **$\nu = 4$** | $[27_8, 31_8]$<br>*(or $[23_8, 35_8]$)* | **Joint Search** (23,376 pairs) & Fixed Johannesson | **$3203_8$** (`11010000011`)<br>*(or $3013_8$ with $[23, 35]$)* | Swept (512 candidates) | **16** | **93** | $1.2672 \times 10^{-6}$ | **Verified Optimal** |
| **$\nu = 5$** | $[53_8, 75_8]$ | **Fixed TBCC** (Johannesson optimal) | **$2303_8$** (`10011000011`) | Swept (512 candidates) | **16** | **31** | $1.1880 \times 10^{-6}$ | **Verified Optimal** (Fixed TBCC) |
| **$\nu = 6$** | $[133_8, 171_8]$ | **Fixed TBCC only** (Johannesson) | **$3551_8$** (`11101101001`) | Swept (512 candidates) | **16** | **217** | $1.3247 \times 10^{-6}$ | **Preliminary (Not Ready)** |

> [!IMPORTANT]
> **Fixed vs. Joint Optimization**:
> - For **$\nu = 3$** and **$\nu = 4$**, full joint searches over both TBCC generator polynomials and outer ELF polynomials were executed (4,880 and 23,376 evaluated pairs, respectively). In both cases, the optimal inner TBCC matched the known best component codes from Johannesson.
> - For **$\nu = 5$**, the TBCC was **fixed** to Johannesson's optimal code $[53_8, 75_8]$ while searching all 512 outer ELF candidates. No joint search over arbitrary TBCC generators was performed.
> - For **$\nu = 6$**, the current results are **preliminary and not ready**. Only the fixed Johannesson code $[133_8, 171_8]$ was evaluated against the 512 candidate ELFs. A joint search across the $(2^6 \times 2^6 \times 512 > 2 \times 10^6)$ configuration space on a 65,536-state trellis has not yet been conducted. The current best multiplicity ($A_{16} = 217$) is significantly worse than $\nu=4$ ($93$) and $\nu=5$ ($31$), indicating substantial room for optimization.

---

## 3. Detailed Results by Memory Order

### Memory $\nu = 3$
- **HDF5 Datasets**: `k21n62m10v3_gridsearch_merged.h5` (4,880 records), `k21n62m10v3_g13_17_5db_gridsearch_merged.h5` (512 records).
- **Inner TBCC**: $G = [13_8, 17_8]$ (Johannesson optimal $\nu=3$).
- **Outer ELF**: $g_e(x) = 2655_8$ (binary: `10110101101`, reciprocal: $2725_8$).
- **Performance**: $d_{min} = 15$, $A_{15} = 31$, $P_{cw}(\text{DSU at } 5\text{ dB}) = 1.5014 \times 10^{-6}$.
- **Finding**: Both the unconstrained joint gridsearch and the fixed-$[13, 17]$ sweep converge to the same global optimum.

### Memory $\nu = 4$
- **HDF5 Datasets**: `k21n62m10v4_gridsearch_merged.h5` (23,376 records), `k21n62m10v4_g27_31_5db_gridsearch_merged.h5` (512 records), `k21n62m10v4_fixed_23_35_merged.h5` (512 records).
- **Two Co-Optimal Solutions**:
  1. **Component Design**: Inner TBCC fixed to Johannesson $[27_8, 31_8]$ with outer ELF $g_e(x) = 3203_8$ (`11010000011`).
  2. **Joint Design**: Inner TBCC $[23_8, 35_8]$ with outer ELF $g_e(x) = 3013_8$ (`11000001011`).
- **Performance**: Both codes achieve the exact same distance spectrum:
  $$d_{min} = 16, \quad A_{16} = 93, \quad P_{cw}(\text{DSU at } 5\text{ dB}) = 1.2672 \times 10^{-6}$$

### Memory $\nu = 5$
- **HDF5 Datasets**: `k21n62m10v5_fixed_53_75_merged.h5` (512 records), `k21n62v5_gridsearch.h5`.
- **Inner TBCC**: Fixed to Johannesson optimal $G = [53_8, 75_8]$.
- **Outer ELF**: $g_e(x) = 2303_8$ (binary: `10011000011`, reciprocal: $3031_8$).
- **Performance**: $d_{min} = 16$, $A_{16} = 31$, $P_{cw}(\text{DSU at } 5\text{ dB}) = 1.1880 \times 10^{-6}$.
- **Key Discovery**: Even with a fixed TBCC, selecting the optimal outer ELF reduces the minimum distance multiplicity by **$66.7\%$** ($A_{16} = 31$ vs. $93$ for $\nu=4$), yielding a noticeably lower error floor.

### Memory $\nu = 6$ (Preliminary / Incomplete)
- **HDF5 Dataset**: `k21n62m10v6_fixed_133_171_merged.h5` (512 records).
- **Inner TBCC**: Fixed to Johannesson $G = [133_8, 171_8]$.
- **Current Best ELF**: $g_e(x) = 3551_8$ (binary: `11101101001`, Bob's reference).
- **Performance**: $d_{min} = 16$, $A_{16} = 217$, $P_{cw}(\text{DSU at } 5\text{ dB}) = 1.3247 \times 10^{-6}$.
- **Why $\nu = 6$ is Not Ready**:
  1. A joint search over inner TBCC generators has not been run.
  2. With $A_{16} = 217$, the error floor is over **$7\times$ higher** than $\nu=5$ ($A_{16}=31$) and over **$2\times$ higher** than $\nu=4$ ($A_{16}=93$).
  3. Further exploration of alternative TBCC generator pairs at $\nu=6$ is required before finalizing this operating point.

---

## 4. Low-Weight Distance Spectra Comparison

Codeword multiplicities $A_w$ for Hamming weights $w \le 22$ (total verified codewords $\sum_w A_w = 2^{21} = 2,097,152$):

| Weight $w$ | $\nu = 3$ ($G=[13, 17], 2655_8$) | $\nu = 4$ ($G=[27, 31], 3203_8$) | $\nu = 5$ ($G=[53, 75], 2303_8$) | $\nu = 6$ prelim ($G=[133, 171], 3551_8$) |
| :---: | :---: | :---: | :---: | :---: |
| **0** | 1 | 1 | 1 | 1 |
| **15** | **31** ($d_{min}$) | 0 | 0 | 0 |
| **16** | 93 | **93** ($d_{min}$) | **31** ($d_{min}$) | **217** ($d_{min}$) |
| **17** | 403 | 372 | 465 | 0 |
| **18** | 992 | 837 | 868 | 1,457 |
| **19** | 1,767 | 2,294 | 2,139 | 0 |
| **20** | 3,813 | 4,557 | 4,526 | 9,207 |
| **21** | 8,618 | 7,595 | 7,564 | 0 |
| **22** | 16,182 | 14,694 | 15,283 | 30,969 |

---

## 5. Artifacts and Reproduction

### Key Data Files
- $\nu = 3$: `distance_spectrum_computation/output/k21n62m10v3_gridsearch_merged.h5`
- $\nu = 4$: `distance_spectrum_computation/output/k21n62m10v4_gridsearch_merged.h5`, `k21n62m10v4_g27_31_5db_gridsearch_merged.h5`
- $\nu = 5$: `distance_spectrum_computation/output/k21n62m10v5_fixed_53_75_merged.h5`, `distance_spectrum_computation/config/k21n62v5_best.yaml`
- $\nu = 6$: `distance_spectrum_computation/output/k21n62m10v6_fixed_133_171_merged.h5`

### Reproducing on GPU
To execute an ELF sweep for a specified configuration (e.g., $\nu=5$):
```bash
conda activate codex-research
cd distance_spectrum_computation
python code_design.py --yaml config/k21n62v5.yaml
```
Evaluation uses the folded-shift CUDA kernel (`foldshift_v4.cu`), completing 512 candidate polynomials on an NVIDIA L4 GPU in ~15 seconds on a 32,768-state trellis.