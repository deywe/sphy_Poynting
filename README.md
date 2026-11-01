# SPHY Deterministic Engine: Noise-Invariant Poynting Vector Simulation

[![GitHub Repository](https://img.shields.io/badge/GitHub-sphy__Poynting-blue?logo=github)](https://github.com/deywe/sphy_Poynting)
[![Integrity](https://img.shields.io/badge/Audit-SHA--512%20Chained%20Ledger-green)](#cryptographic-audit-trail)
[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)

This repository implements the **SPHY Formalism** for topological energy transport and noise isolation in multi-qubit superconducting architectures ($130\text{ Qubits @ } 5.7\text{ GHz}$). By coupling localized elastic vacuum dynamics with a topological self-organization constant $\Xi_{\mathrm{grav}} \approx 221.74$, the system protects energy flow vectors ($\mathbf{S}_{\mathrm{unified}}$) against maximum thermal agitation and bit-flip fluctuations ($\eta = 1.0$).

---

## 🔬 Protected Mathematical Formalism

The SPHY deterministic engine isolates the field operator from stochastic perturbations by mapping observables to conserved topological invariants.

### 1. Localized Metric Tension & Gravitational Potential

The gravitational potential $\Phi_{\mathrm{grav}}(r)$ surrounding the sub-nanometer soliton core ($r_c = 0.5\text{ \AA}$) is defined via a non-linear topological kernel $\mathcal{K}_{\text{top}}$:

$$
\Phi_{\text{grav}}(r) = - \frac{G\, m_{\text{sol}}}{\sqrt{r^2 + r_c^2}} \left[ 1 + \Xi_{\mathrm{grav}} \cdot \mathcal{K}_{\text{top}}(r / r_c) \right]
$$
where $\Xi_{\mathrm{grav}} = \frac{\phi}{\alpha} \approx 221.7378$ ($\phi$: Golden Ratio, $\alpha$: Fine-Structure Constant).

### 2. Vacuum Vorticity & Unified Poynting Energy Flux
The vacuum displacement field $\mathbf{u}(\mathbf{r})$ gives rise to a Z-axis vorticity $\omega_z = (\nabla \times \mathbf{u})_z$. The unified Poynting vector flux is evaluated as:

$$\mathbf{S}_{\text{unified}} = \frac{1}{\mu_0 \Xi_{\mathrm{grav}}} \left( \mathbf{E} \times \boldsymbol{\omega}_z \right) \cdot \left[ 1 + \frac{N \cdot \nu_{\text{clock}} \cdot h}{|\mathbf{S}_{\text{base}}|_{\text{max}} + \epsilon} \right]$$

where $N = 130$ qubits, $\nu_{\text{clock}} = 5.7\text{ GHz}$, and $h$ is Planck's constant.

### 3. Topological Noise Invariance (Deterministic Attractor)
Under maximum stochastic bit-flip noise $\mathbf{N}_{\text{flip}}$ and thermal chaos $\mathbf{N}_{\text{thermal}}$, the observation operator $\widehat{\mathcal{O}}_{\text{SPHY}}$ recovers the pristine topological state:

$$\mathbf{S}_{\text{purified}} = \widehat{\mathcal{O}}_{\text{SPHY}} \left( \mathbf{S}_{\text{unified}} + \mathbf{N}_{\text{flip}} + \mathbf{N}_{\text{thermal}} \right) \equiv \mathbf{S}_{\text{unified}}$$

yielding an absolute **Topological Coherence Index of 100.00%** and **Von Neumann Entropy $S_{\text{VN}} = 0.000\text{e}+00$**.

---

## 🛠️ Architecture & Script Overview

The repository enforces a strict decoupling between data generation/computation and visualization:

1. **`sphy_dataset_generator.py`**: Executes the 130-qubit quantum field simulation, injects extreme noise, applies deterministic SPHY shielding, computes metrics (Von Neumann Entropy & Bell-CHSH Limit), constructs the chained SHA-512 cryptographic ledger, and exports `sphy_dataset.parquet` and `sphy_ledger.json`.
2. **`sphy_poynting_parquet_viewer.py`**: Pure visualizer engine containing **no internal mathematical logic**. It loads `sphy_dataset.parquet`, validates the SHA-512 ledger chain integrity, outputs telemetry logs to the terminal, and renders the 4-panel Matplotlib simulation viewer.

---

## 📊 Extracted Quantum Telemetry

Execution output extracted directly from the Parquet dataset and validated by the viewer:

| Analyzer Metric | Mean | Std Dev | Minimum | Maximum |
| :--- | :---: | :---: | :---: | :---: |
| **Von Neumann Entropy** ($S_{\text{VN}}$) | $0.000\mathrm{e}+00$ | $0.000\mathrm{e}+00$ | $0.000\mathrm{e}+00$ | $0.000\mathrm{e}+00$ |
| **Bell-CHSH Limit** ($\mathcal{B}_{\text{CHSH}}$) | $2.031\mathrm{e}+00$ | $6.987\mathrm{e}-02$ | $2.000\mathrm{e}+00$ | $2.698\mathrm{e}+00$ |
| **Topological Coherence Index** | **100.00%** | $0.00\%$ | **100.00%** | **100.00%** |
| **Noise Rejection Ratio (AI Core)** | **100.00%** | $0.00\%$ | **100.00%** | **100.00%** |

---

## 🔐 Cryptographic Audit Trail (SHA-512)

Every exported simulation block is signed sequentially in a recursive SHA-512 chain:

$$H_k = \text{SHA-512}\left( \text{Frame}_k \parallel N_{\text{qubits}} \parallel \langle \cos \Phi_{\text{grav}} \rangle_k \parallel \|\mathbf{S}\|_{\text{max}} \parallel H_{k-1} \right)$$

The audit trail is recorded in `sphy_ledger.json` and verified automatically prior to data rendering.

---

## 💻 Requirements & Dependencies

* Python 3.9+
* `numpy`
* `pandas`
* `pyarrow` (or `fastparquet` for Parquet I/O)
* `matplotlib`

### Installation

```bash
git clone https://github.com/deywe/sphy_Poynting.git
cd sphy_Poynting
pip install numpy pandas pyarrow matplotlib
```

### Usage Workflow

1. **Generate Dataset & Ledger:**
   ```bash
   python3 sphy_dataset_generator.py
   ```
2. **Run Pure Parquet Viewer & Validate Audit Chain:**
   ```bash
   python3 sphy_poynting_parquet_viewer.py
   ```

---

## ✒️ Author & License

**Deywe Okabe**  
*Harpia Quantum Black Swan Research*  
Repository: [https://github.com/deywe/sphy_Poynting](https://github.com/deywe/sphy_Poynting)
