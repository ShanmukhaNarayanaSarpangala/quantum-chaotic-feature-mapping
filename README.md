<div align="center">

<!-- Full-Width Stanford Cardinal Red Banner -->
<img src="https://capsule-render.vercel.app/api?type=rect&color=8C1515&height=130&section=header&text=Quantum-Chaotic%20Feature%20Mapping&fontSize=36&fontColor=FFFFFF&fontAlignY=50" width="100%" alt="Quantum-Chaotic Feature Mapping" />

<br/>

<!-- Animated Stanford Red Typing Subtitle -->
<a href="https://github.com/ShanmukhaNarayanaSarpangala/quantum-chaotic-feature-mapping">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=8C1515&center=true&vCenter=true&width=720&lines=Delay-Coordinate+Attractor+Reconstruction;Transverse-Field+Ising+Quantum+Reservoir;1.74x+Lorenz-63+Gain+%7C+88.5%25+CHB-MIT+EEG" alt="Typing SVG" />
</a>

<br/>

**Shanmukha Narayana Sarpangala**

<p>
  <img src="https://img.shields.io/badge/LORENZ--63-1.74x%20GAIN%20(k%3D15)-FFFFFF?style=for-the-badge&labelColor=555555" alt="Lorenz-63 Gain" />
  <img src="https://img.shields.io/badge/CHB--MIT%20EEG-88.5%25%20%C2%B1%201.8%25-8C1515?style=for-the-badge&labelColor=555555" alt="CHB-MIT EEG" />
  <img src="https://img.shields.io/badge/DEPTH-O(1)%20NISQ--READY-FFFFFF?style=for-the-badge&labelColor=2E2D29" alt="Circuit Depth" />
</p>

</div>

---

<img src="https://img.shields.io/badge/OVERVIEW-8C1515?style=for-the-badge" alt="Overview" />

Low-data nonlinear dynamical time series (such as chaotic convection and scalp EEG) suffer from folded attractor sheets that diverge exponentially over short horizons. **QCFM** reconstructs the chaotic manifold classically via Takens' theorem, amplifies adjacent sheet separation with Chebyshev polynomials, and projects the state through a fixed, barren-plateau-free transverse-field Ising quantum reservoir.

---

<img src="https://img.shields.io/badge/HOW%20IT%20WORKS-8C1515?style=for-the-badge" alt="How It Works" />

### 1. Scalar Acquisition & Phase-Space Embedding (Takens' Theorem)
Given a scalar time series `s(t)`, QCFM unfolds the folded attractor into an `m`-dimensional delay-coordinate vector:

```text
x(t) = [s(t), s(t + τ), ..., s(t + (m - 1)τ)]ᵀ ∈ ℝᵐ
```

- **Optimal lag (`τ*`):** Selected from the first minimum of Average Mutual Information (**AMI**).
- **Embedding dimension (`m*`):** Determined via False Nearest Neighbors (**FNN**, `R_tol = 15.0`).
- **Lyapunov divergence (`λ_max`):** Tracked using Rosenstein's estimator (`W_th = 15`).

### 2. Zero-Leakage Chebyshev Angle Encoding
Using training-calibrated bounds `[x_min, x_max]`, coordinates are normalized to `x̃_j ∈ [-0.95, 0.95]` and mapped onto qubit rotation angles `θ_j ∈ [0, 2π]` via the `k`-th Chebyshev polynomial `T_k(x̃) = cos(k · arccos(x̃))`:

```text
θ_j(t) = π · (T_k(x̃_j(t)) + 1),    j = 1, ..., n   (n = m)
```

### 3. Fixed Transverse-Field Ising Quantum Reservoir
The encoded angles drive a fixed `O(1)`-depth circuit across `n = m` qubits with coupling `J = 1.0`, transverse field `h = 0.5`, and evolution step `Δt = 0.2`:

```text
R_Y(θ_j)  ──►  IsingZZ(2JΔt)  ──►  R_X(2hΔt)
```

Single-site `⟨Z_j⟩` and two-site `⟨Z_j Z_r⟩` Pauli expectation values are measured to form the quantum feature vector `Φ(t) ∈ ℝ^{d_q}`.

### 4. Hybrid Readout with Residual Skip Path
Standardized classical delay coordinates are concatenated with standardized quantum observables before fitting a lightweight linear/kernel readout:

```text
z(t) = [S_X(x(t))ᵀ  ||  S_Φ(Φ(t))ᵀ] ∈ ℝ^{m + d_q}
```

- **Regression:** Tikhonov Ridge (`α ∝ 1/M`).
- **Classification:** Linear or RBF-SVM.

---

<img src="https://img.shields.io/badge/THEORETICAL%20GUARANTEES-8C1515?style=for-the-badge" alt="Theoretical Guarantees" />

- **Margin Expansion (Lemma 1):** For folded attractor sheets with small classical separation `d_E ≪ 1`, Chebyshev modulation amplifies quantum trace-distance separation:
  ```text
  κ_k = D_tr(ψ, ψ') / d_E(x, x') ≈ (π / 2) · √(Σ |T_k'(x̃_j)|² u_j²) ≤ πk² / 2
  ```
- **RKHS Generalization (Theorem 1):** The hybrid feature norm `R_z = O(√(m + n²))` grows **polynomially** in qubits `n` (not `2ⁿ`), directly motivating `α ∝ 1/M` regularization.
- **NISQ-Ready Complexity:** `O(n)` gates and `O(1)` circuit depth under parallel ring scheduling—no variational optimization loops or barren plateaus (`Var[∇] ∈ O(2⁻ᴺ)`).

---

<img src="https://img.shields.io/badge/EXPERIMENTAL%20RESULTS-8C1515?style=for-the-badge" alt="Experimental Results" />

### Phase 1: Lorenz-63 Chaotic Forecasting
- Error reduction over classical delay embeddings grows monotonically with Chebyshev order: **1.40×** (`k = 1`), **1.45×** (`k = 5`), and **1.74×** (`k = 15`; `0.5195` vs. `0.9048` NMSE).
- Outperforms classical delay embeddings down to `M = 25` training samples (up to **1.50×** gain at `M = 100`).

### Phase 2: CHB-MIT Scalp EEG Detection (Zero-Leakage 5-Fold CV)
Evaluated across 270 windows (FP1-F7). Rosenstein `λ_max` captures the transition from pre-ictal (`-2.73 s⁻¹`) to ictal (`+2.93 s⁻¹`) dynamics.

| Model | Acc. (%) | Sens. (%) | Spec. (%) | F1 |
| :--- | :---: | :---: | :---: | :---: |
| Classical PSR + Log. Reg. | 87.4 ± 1.4 | 85.2 ± 6.2 | 89.6 ± 4.9 | 0.874 |
| Classical PSR + RBF-SVM | 87.8 ± 3.4 | 86.7 ± 7.6 | 88.9 ± 5.2 | 0.877 |
| Quantum Only (`k = 3`) | 83.7 ± 3.0 | **92.6 ± 3.3** | 74.8 ± 4.9 | 0.836 |
| **QCFM Hybrid (`k = 3`)** | **88.5 ± 1.8** | 87.4 ± 3.8 | 89.6 ± 5.4 | **0.885** |

> **Key Finding:** Cuts sensitivity variance nearly in half (**±3.8%** vs. **±6.2–7.6%**).
