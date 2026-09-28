# Guide: Running ELF-TBCC Distance Spectrum Grid Searches

This guide provides step-by-step instructions for running distance spectrum grid searches on local GPU machines or Google Colab instances using the accelerated pipeline.

---

## 1. Repository & Branch Setup

Always work on the active research branch:

```bash
# Clone the repository (if not already cloned)
git clone https://github.com/UCLA-Communications-Systems-Lab/tbcc-decoder-test.git
cd tbcc-decoder-test

# Check out and pull the active branch
git checkout dev-spectrum-codex
git pull origin dev-spectrum-codex
```

---

## 2. Environment Setup

Always use the conda environment `codex-research`:

```bash
conda activate codex-research
# Required packages: pyyaml, h5py, numba, numpy, scipy, matplotlib
```

If setting up a fresh environment:
```bash
conda create -n codex-research python=3.12 -y
conda activate codex-research
pip install pyyaml h5py numba numpy scipy matplotlib
```

---

## 3. Configuration YAML Format

Experiment files live in `distance_spectrum_computation/config/` following `k{K}n{N}v{V}.yaml`.

### Example: $(126, 51)$ with Fixed Inner TBCC $\nu=3$ (`config/k51n126v3.yaml`)
```yaml
bch_config:
  K: 51
  N: 63
  M: 12

tbcc_config:
  K: 63
  N: 126
  V: 3
  gen_polys: ["13", "17"]  # Fixed octal TBCC generators

target_EbNo_dB: 3.5
```

### Search Modes:
- **Fixed TBCC Sweep** (search only outer ELF): Specify `gen_polys` under `tbcc_config`.
- **Joint Sweep** (search both TBCC and ELF): Omit `gen_polys` from `tbcc_config`.
- **Cyclic Only**: Pass `--cyclic-only` to restrict outer ELFs to divisors of $x^{N_{elf}} - 1$.

---

## 4. Execution Options

### Option A: Local / Server with NVIDIA GPU

```bash
cd distance_spectrum_computation

# 1. Compile CUDA kernel (creates lib/libfoldshift.so)
mkdir -p lib output
make compile-kernel

# 2. Run grid search
python code_design.py config/k51n126v3.yaml
# (Results are written to output/k51n126v3_gridsearch.h5)
```

For batch processing on large parameter spaces:
```bash
python code_design.py config/k51n126v3.yaml --batch-index 0 --batch-size 1000
```

---

### Option B: Remote Execution via Colab CLI (`colab-cli`)

For fast, headless GPU runs using Google Colab:

```bash
# 1. Launch a GPU session (L4 recommended, or T4)
colab new -s k51-sweep --gpu l4

# 2. Upload workspace archive
tar --exclude='.venv' --exclude='dsu_bound_plots/data' --exclude='output' \
    --exclude='*.so' --exclude='.git' --exclude='wiki' \
    -czf /tmp/workspace.tar.gz distance_spectrum_computation
colab upload -s k51-sweep /tmp/workspace.tar.gz /content/workspace.tar.gz

# 3. Setup and compile on Colab
colab install -s k51-sweep pyyaml
cat << 'EOF' | colab exec -s k51-sweep
import subprocess
cmds = """
cd /content && tar -xzf workspace.tar.gz
cd /content/distance_spectrum_computation
mkdir -p lib output
make compile-kernel
"""
subprocess.run(cmds, shell=True, check=True)
EOF

# 4. Execute the grid search
cat << 'EOF' | colab exec -s k51-sweep --timeout 1800
import os
os.chdir("/content/distance_spectrum_computation")
from code_design import run_grid_search
run_grid_search("config/k51n126v3.yaml")
EOF

# 5. Download HDF5 database locally
colab download -s k51-sweep \
  /content/distance_spectrum_computation/output/k51n126v3_gridsearch.h5 \
  distance_spectrum_computation/output/k51n126v3_gridsearch.h5

# 6. IMPORTANT: Always terminate the remote VM immediately to save credits
colab stop -s k51-sweep
```

---

## 5. Result Verification & Analysis

Run this Python snippet locally to find the best candidate and verify distance spectrum integrity:

```python
import h5py, numpy as np
from cyclic import divides_xN_minus_1

h5_path = "distance_spectrum_computation/output/k51n126v3_gridsearch.h5"
with h5py.File(h5_path, "r") as f:
    best_key = min(f.keys(), key=lambda k: float(f[k]["dsub_pcw"][()]))
    best_pcw = float(f[best_key]["dsub_pcw"][()])
    spec = f[best_key]["gpu_spectrum"][:]
    
    # Extract polynomial
    poly_bin = best_key.split("_TBCC_")[0].replace("BCH_poly", "")
    poly_oct = oct(int(poly_bin, 2))[2:]
    
    print(f"Best Configuration: {best_key}")
    print(f"Optimal ELF (Octal): {poly_oct} (Binary: {poly_bin})")
    print(f"Cyclic (divides x^N-1): {divides_xN_minus_1(poly_bin, 63)}")
    print(f"DSU P_cw: {best_pcw:.6e}")
    
    # Verify codeword count: sum(A_w) must equal 2^K
    print(f"Codeword Count Sum: {np.sum(spec)} (Expected: {1 << 51})")
    
    # Minimum distance and low-weight spectrum
    nonzeros = [(d, int(spec[d])) for d in np.nonzero(spec)[0] if d > 0]
    print(f"d_min = {nonzeros[0][0]}, A_dmin = {nonzeros[0][1]}")
    print("First 5 non-zero weights:", nonzeros[:5])
```
