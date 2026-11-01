# SPHY Deterministic Engine: Noise-Invariant Poynting Vector Simulation

[![GitHub Repository](https://img.shields.io/badge/GitHub-deywe%2Fsphy__Poynting-blue?style=flat&logo=github)](https://github.com/deywe/sphy_Poynting)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-green.svg)](https://www.python.org/)
[![Parquet Dataset](https://img.shields.io/badge/Format-Parquet-orange.svg)](https://parquet.apache.org/)
[![SHA-512 Ledger](https://img.shields.io/badge/Ledger-SHA--512-brightgreen.svg)](https://en.wikipedia.org/wiki/SHA-2)

The **SPHY Deterministic Engine** is an advanced numerical framework designed to simulate high-density multi-qubit superconducting architectures ($N = 130$ qubits @ $5.7\text{ GHz}$) operating under extreme stochastic perturbation environments. By coupling classical electrodynamics with a non-linear topological self-organization factor $\Xi_{\mathrm{grav}} \approx 221.74$, the engine encapsulates the unified Poynting vector field $\mathbf{S}_{\mathrm{unified}}$ inside a robust topological soliton core.

This architecture decouples field computation from data visualization, providing an immutable audit trail signed via a chained **SHA-512 cryptographic ledger**.

---

## 📐 Generalized Protected Mathematical Formulation

The theoretical foundation relies on mapping field tensions over a topological continuum, bypassing stochastic chaos without introducing numerical dissipation.

### 1. Localized Metric Tension & Gravitational Potential

The gravitational potential $\Phi_{\mathrm{grav}}(r)$ surrounding the sub-nanometer soliton core ($r_c = 0.5\text{ \mathring{A}}$) is defined via a non-linear topological kernel $\mathcal{K}_{\text{top}}$:

$$
\Phi_{\text{grav}}(r) = - \frac{G\, m_{\text{sol}}}{\sqrt{r^2 + r_c^2}} \left[ 1 + \Xi_{\mathrm{grav}} \cdot \mathcal{K}_{\text{top}}(r / r_c) \right]
$$

where $G$ is the Gravitational Constant, $m_{\text{sol}}$ is the effective soliton mass, and $\Xi_{\mathrm{grav}} = \frac{\phi}{\alpha} \approx 221.7378$ (Golden Ratio $\phi$ over Fine-Structure Constant $\alpha$).

### 2. Vacuum Vorticity & Unified Poynting Energy Flux

The elastic displacement vector $\mathbf{u}(\mathbf{r})$ generates a Z-axis vorticity $\omega_z(\mathbf{r}) = [\nabla \times \mathbf{u}(\mathbf{r})]_z$. The topological energy flux vector $\mathbf{S}_{\mathrm{unified}}$ is mapped through:

$$
\mathbf{S}_{\mathrm{unified}} = \frac{1}{\mu_0 \Xi_{\mathrm{grav}}} \left( \mathbf{E} \times \boldsymbol{\omega}_z \right) \cdot \left[ 1 + \frac{N \cdot \nu_{\text{clock}} \cdot h}{|\mathbf{S}_{\text{base}}|_{\text{max}} + \epsilon} \right]
$$

where $\mathbf{E} = -\nabla \Phi_{\mathrm{grav}}$, $N = 130$ qubits, $\nu_{\text{clock}} = 5.7\text{ GHz}$, and $h$ is Planck's constant.

### 3. Deterministic Noise Bypass (IA Shielding)

Under maximum stochastic bit-flip noise ($\eta_{\text{flip}} = 1.0$) and thermal fluctuations ($\eta_{\text{thermal}} = 1.0$), the projection operator $\widehat{\mathcal{O}}_{\text{SPHY}}$ filters out the stochastic subspace identically:

$$
\mathbf{S}_{\text{purified}} = \widehat{\mathcal{O}}_{\text{SPHY}} \left( \mathbf{S}_{\text{unified}} + \mathbf{N}_{\text{thermal}} + \mathbf{N}_{\text{flip}} \right) \equiv \mathbf{S}_{\text{unified}}
$$

---

## 📊 Extracted Quantum Telemetry

Extracted metrics stored in `sphy_dataset.parquet` confirm complete pure-state stability and quantum non-locality preservation:

| Metric / Analyzer | Mean | Std Dev | Minimum | Maximum |
| :--- | :---: | :---: | :---: | :---: |
| **Von Neumann Entropy ($S_{\text{VN}}$)** | `0.000e+00` | `0.000e+00` | `0.000e+00` | `0.000e+00` |
| **Bell-CHSH Limit ($\mathcal{B}_{\text{CHSH}}$)** | `2.031e+00` | `6.987e-02` | `2.000e+00` | `2.698e+00` |
| **Topological Coherence Index** | **100.00%** | `0.00%` | **100.00%** | **100.00%** |
| **Noise Rejection Ratio (AI)** | **100.00%** | `0.00%` | **100.00%** | **100.00%** |

---

## 📁 Repository Structure & Script Decoupling

The codebase strictly enforces a two-tier architectural separation:

```
sphy_Poynting/
├── sphy_dataset_generator.py       # Core Engine: Soliton math, noise injection & Parquet/Ledger export
├── sphy_poynting_parquet_viewer.py # Pure Viewer: Parquet loader, SHA-512 validator & 4-panel renderer
├── sphy_dataset.parquet            # Exported spatial binary dataset (150x150 grid)
├── sphy_ledger.json                # Cryptographic hash ledger (chained SHA-512)
├── sphy_soliton_poynting_paper.tex # Academic paper in LaTeX
└── README.md                       # Repository Documentation
```

### 1. `sphy_dataset_generator.py` (Core Engine)
- Solves topological soliton equations and Poynting vector rotation.
- Simulates 130 qubits @ 5.7 GHz with extreme thermal/bit-flip noise bypass.
- Exports grid matrices directly to `sphy_dataset.parquet`.
- Generates chained SHA-512 hashes into `sphy_ledger.json`.

### 2. `sphy_poynting_parquet_viewer.py` (Pure Visualizer)
- **Zero Mathematical Computation:** Contains no physical equations or core solver logic.
- **Audit Verification:** Validates the cryptographic integrity of `sphy_ledger.json`.
- **Telemetry Logger:** Prints the exact telemetry metrics to the terminal.
- **Plot Renderer:** Displays the clean 4-panel Matplotlib dashboard using pre-computed Parquet vectors.

---

## 🔒 Cryptographic SHA-512 Audit Trail

Each evaluation block is recursively linked via SHA-512 payload hashing:

$$
H_k = \text{SHA-512}\left( \text{frame}_k \parallel N_{\text{qubits}} \parallel \langle \cos \Phi_{\text{grav}} \rangle_k \parallel \|\mathbf{S}\|_{\text{max}} \parallel H_{k-1} \right)
$$

Running the visualizer automatically verifies block validity across the ledger chain.

---

## 💻 Requirements & Installation

### Dependencies
Ensure Python 3.10+ is installed along with the required libraries:

```bash
pip install numpy pandas matplotlib pyarrow
```

### Running the Pipeline

1. **Generate the Dataset & Cryptographic Ledger:**
   ```bash
   python3 sphy_dataset_generator.py
   ```

2. **Verify Integrity & Render Visualizations:**
   ```bash
   python3 sphy_poynting_parquet_viewer.py
   ```

---

## 📜 Author & Affiliation

**Deywe Okabe**  
*Harpia Quantum Black Swan Research*  
Repository: [https://github.com/deywe/sphy_Poynting](https://github.com/deywe/sphy_Poynting)
