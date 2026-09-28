# TBCC Decoder & Distance Spectrum Wiki

Welcome to the documentation wiki for the **TBCC Distance Spectrum Computation & Parallel Decoder** project.

This repository implements high-performance GPU algorithms for tail-biting convolutional code (TBCC) decoding and distance spectrum computation via **Expurgating Linear Function (ELF)** cyclic code concatenation.

---

## $(62, 21)$ Rate-1/3 Concatenated Code Results ($\nu = 3, 4, 5, 6$)

We investigate concatenated $(62, 21)$ rate-1/3 codes constructed from an outer $(31, 21)$ Expurgating Linear Function (ELF) cyclic code and an inner $(62, 31)$ rate-1/2 TBCC across constraint lengths $\nu \in \{3, 4, 5, 6\}$.

### Curated Best Discovered Codes

| Memory $\nu$ | Inner TBCC Generators $G=[G_0, G_1]$ | TBCC Search Status | Optimal Outer ELF $g_e(x)$ (Octal / Binary) | ELF Search Status | $d_{min}$ | $A_{d_{min}}$ | DSU $P_{cw}$ (5 dB) | Status / Readiness |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$\nu = 3$** | $[13_8, 17_8]$ | **Joint Search** (4,880 pairs) & Fixed Johannesson | **$2655_8$** (`10110101101`) | Swept (512) | **15** | **31** | $1.5014 \times 10^{-6}$ | **Verified Optimal** |
| **$\nu = 4$** | $[27_8, 31_8]$<br>*(or $[23_8, 35_8]$)* | **Joint Search** (23,376 pairs) & Fixed Johannesson | **$3203_8$** (`11010000011`)<br>*(or $3013_8$ with $[23, 35]$)* | Swept (512) | **16** | **93** | $1.2672 \times 10^{-6}$ | **Verified Optimal** |
| **$\nu = 5$** | $[53_8, 75_8]$ | **Fixed TBCC** (Johannesson optimal) | **$2303_8$** (`10011000011`) | Swept (512) | **16** | **31** | $1.1880 \times 10^{-6}$ | **Verified Optimal** (Fixed TBCC) |
| **$\nu = 6$** | $[133_8, 171_8]$ | **Fixed TBCC only** (Johannesson) | **$3551_8$** (`11101101001`) | Swept (512) | **16** | **217** | $1.3247 \times 10^{-6}$ | **Preliminary (Not Ready)** |

### Key Findings
- **$\nu = 3$**: Both joint search (over 4,880 generator pairs) and fixed component search identify $[13_8, 17_8]$ with ELF $2655_8$ as optimal ($d_{min}=15, A_{15}=31$).
- **$\nu = 4$**: Two co-optimal designs achieve identical distance spectrum ($d_{min}=16, A_{16}=93$): fixed Johannesson $[27_8, 31_8] + 3203_8$ and joint $[23_8, 35_8] + 3013_8$.
- **$\nu = 5$**: Fixing the inner TBCC to Johannesson optimal $[53_8, 75_8]$ and optimizing the outer ELF yields $g_e(x) = 2303_8$ ($d_{min}=16, A_{16}=31$). This achieves a **$3\times$ reduction in error-floor multiplicity** compared to $\nu=4$ ($31$ vs. $93$).
- **$\nu = 6$ (Preliminary / Not Ready)**: Only the fixed Johannesson $[133_8, 171_8]$ code has been tested against candidate ELFs. No joint search has been performed over the vast $>2 \times 10^6$ configuration space on a 65,536-state trellis. Its current multiplicity ($A_{16}=217$) is significantly higher than $\nu=5$ ($31$) and $\nu=4$ ($93$).

For comprehensive analysis, full distance spectra, and reproduction instructions, see **[[Gridsearch-results]]**.

---

## $(126, 51)$ Rate-$\approx 0.405$ Concatenated Code Results ($\nu = 3, 4, 5$)

We investigate concatenated $(126, 51)$ rate-$\approx 0.405$ codes constructed from an outer $(63, 51)$ degree-12 Expurgating Linear Function (ELF) code and an inner $(126, 63)$ rate-1/2 TBCC for memory orders $\nu \in \{3, 4, 5\}$.

### Curated Best Discovered Codes

| Memory $\nu$ | Inner TBCC Generators $G=[G_0, G_1]$ | TBCC Search Status | Optimal Outer ELF $g_e(x)$ (Octal / Binary) | Algebraic Property | $d_{min}$ | $A_{d_{min}}$ | DSU $P_{cw}$ (3.5 dB) | DSU $P_{cw}$ (5.0 dB) | Status / Readiness |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$\nu = 3$** | $[13_8, 17_8]$ | **Fixed** (Johannesson) | **$17431_8$** (`1111100011001`) | **Cyclic** ($g_e \mid x^{63}-1$) | **18** | **1,071** | $3.5431 \times 10^{-5}$ | $1.0845 \times 10^{-8}$ | **Verified Optimal** |
| **$\nu = 4$** | $[27_8, 31_8]$ | **Fixed** (Johannesson) | **$17205_8$** (`1111010000101`) | **Cyclic** ($g_e \mid x^{63}-1$) | **18** | **315** | $1.7490 \times 10^{-5}$ | $4.2394 \times 10^{-9}$ | **Verified Optimal** |
| **$\nu = 5$** | $[53_8, 75_8]$ | **Fixed** (Johannesson) | **$17235_8$** (`1111010011101`) | **Cyclic** ($g_e \mid x^{63}-1$) | **18** | **63** | $9.5976 \times 10^{-6}$ | $1.4914 \times 10^{-9}$ | **Verified Optimal** |
| **$\nu = 5$ (Alt)** | $[53_8, 75_8]$ | **Fixed** (Johannesson) | **$14375_8$** (`1100011111101`) | **Cyclic** ($g_e \mid x^{63}-1$) | **19** | **315** | $9.6051 \times 10^{-6}$ | $1.4116 \times 10^{-9}$ | **Verified Optimal ($d_{min}=19$)** |

### Key Findings
- **Cyclic Dominance**: In sweeps across all candidate polynomials, cyclic subcodes dominate the top ranks. The best cyclic codes achieve $d_{min} \ge 18$, whereas non-cyclic candidates collapse to $d_{min} = 14$.
- **Error-Floor Multiplicity Reduction**: Increasing constraint length dramatically clears low-weight codewords: $A_{18} = 1,071$ ($\nu=3$) $\to 315$ ($\nu=4$) $\to \mathbf{63}$ ($\nu=5$, a $17\times$ reduction over $\nu=3$), while $14375_8$ achieves $d_{min} = 19$.
- **Low-Trellis Superiority**: At $5.0$ dB, the $\nu = 5$ code ($32$ states) outperforms the standalone $\nu = 6$ code ($64$ states, $d_{min}=14$) by over **$52\times$** ($1.41 \times 10^{-9}$ vs. $7.45 \times 10^{-8}$) and beats the standalone $\nu = 7$ code ($128$ states, $d_{min}=15$) by over **$13\times$**.

For full spectrum tables, top candidate rankings, and reproduction steps, see **[[Gridsearch-results-k51n126]]**.

---

## Documentation Pages

- **[[Gridsearch-results]]**: Complete results, curated code designs, and distance spectrum analysis for $(62, 21)$ rate-1/3 TBCC codes across memory orders $\nu \in \{3, 4, 5, 6\}$.
- **[[Gridsearch-results-k51n126]]**: Complete results, curated code designs, and distance spectrum analysis for $(126, 51)$ rate-$\approx 0.405$ TBCC codes for memory orders $\nu \in \{3, 4, 5\}$.
- **[[Gridsearch-Execution-Guide]]**: Step-by-step instructions for launching and analyzing ELF-TBCC grid searches on local GPU machines or Google Colab.

---

## Quick Reference

- **Primary Repository**: [UCLA-Communications-Systems-Lab/tbcc-decoder-test](https://github.com/UCLA-Communications-Systems-Lab/tbcc-decoder-test)
- **Active Environment**: `codex-research` (`/Users/brucequ/miniforge3/envs/codex-research`)
- **Key Modules**:
  - `distance_spectrum_computation/`: CUDA-accelerated folded-shift distance spectrum evaluation and DSU bounding.
  - `tbcc_parallel_decoder/`: Highly-parallel GPU combiner and CPU reference decoders.
  - `cyclic_codes_lyndon_approach/`: Lyndon-word-based encoder and cyclic code generators.
