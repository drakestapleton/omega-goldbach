# omega-goldbach

**Pure Seeded Omega (`OM-2`) + 1-PFLOP Zero-CUDA Blackwell GB10 + Lean 4.36.0 Research Program on the Goldbach Conjecture**

## What This Unlocks
This repository collects the complete, standalone, zero-C / zero-CUDA / zero-Python research program attacking the two classical walls that have kept binary Goldbach open since 1742—the **Circle-Method Minor-Arc $L^2$ Barrier** and the **Selberg Parity Barrier**—using bit-exact 4-bit NVFP4 and BF16 Tensor Core arithmetic on a 48-SM NVIDIA Blackwell GB10 (DGX Spark) paired with standalone zero-Mathlib Lean 4.36.0 formal proofs and 3-node bit-exact `OMSC01` proof-carrying capsules.

> **Honest Scope:** Binary Goldbach itself remains an open conjecture. Every claim in this repository is scoped strictly to formally proved universal reduction/obstruction laws (`302` zero-sorry Lean 4 theorems, `50` broken-model negative controls), exact finite/frontier computational measurements, and live 48-SM GB10 silicon receipts (`3.89 PFLOP-seconds` cumulative verified Tensor Core execution, `XID_DELTA=0`).

This repository mirrors the Goldbach track of [`omega-principia`](https://interplane.io/drakestapleton/omega-principia) so every paper, Lean proof, pure-`.om` engine, and hardware receipt is browsable and reproducible in one dedicated home while preserving canonical Owl Library of Liberty numbering.

---

## Complete Chronological Progression (4 Live Zenodo Papers)

| Stage | Owl Paper | Live Zenodo DOI | Core Discovery & Exact Verified Metrics | Live 48-SM GB10 Silicon (`XID_DELTA=0`) | Lean 4.36.0 (`0 sorry`, `0 native_decide`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Phase 1 — 1-PFLOP Hardware Exactness & Frontier** | **#441** | [10.5281/zenodo.24893484](https://zenodo.org/records/24893484) | Universal 2:4 prime sparsity for $n \ge 4$ (`0/262,144` violations), bit-exact NVFP4/FP32 pair-count convolutions (`0/16,384` `HMMA` diffs), exact Comet to `1M`, exhaustive $p_{\min}$ ladder to `20M`, `1,000,001` consecutive evens at `> 4×10^18` (`0` fails). | **`994.763 TFLOP/s`** peak · **`230.897 TFLOP`** executed (`FULL_WORKLOAD_GPU_PASS`) | **60** theorems (`8` `neg_ctrl_*`) |
| **Round 1 — Three Proof-Barrier Colliders** | **#446** | [10.5281/zenodo.24895152](https://zenodo.org/records/24895152) | Minor-arc signed cancellation $\Gamma=9.67\times$ beats `9.46×` Parseval $L^2$ wall at `N=262,144` ($\Gamma \sim N^{+0.218}$); primes vs. semiprimes invert phase (`+0.820` major vs. `-0.523` minor); universal $\mu(4k)=0$ lossless 2-stream 2:4 NVFP4; hostile minimal-$\mathfrak{S}$ cleared through $2^{62}$ & `4×10^18` (`0` fails); sealed-Turing Active `+22,295.61 T_ideal` beats Random by `+1,314.59`. | **`988.179 TFLOP/s`** peak · **`230.897 TFLOP`** executed (`0/49,152` `HMMA` diffs) | **102** theorems (`12` `neg_ctrl_*`) |
| **Round 2 — Proof-Mechanism Synthesis** | **#451** | [10.5281/zenodo.24897643](https://zenodo.org/records/24897643) | Vaughan `k=2` Type I × Type II cross-term locks onto anti-parallel **`-0.9991`** (`9.26×` RMS cancellation); no non-negative prime weight beats flat $1_{\mathbb{P}}$ on Parseval $L^2$; Harman role-reversal slashes $\theta_{\text{crit}}$ from `1.000` to **`0.690`**; $L^4$/$L^6$ Markov certifies **zero exceptions** up to `2^22`; Mellin spectrum locks onto first 5 Riemann zeta zeros (`168.9×`, `+0.9845` phase coherence). | **`984.179 TFLOP/s`** peak · **`1,220.457 TFLOP`** executed (`0/49,152` `HMMA` diffs, 3/3 CPU `mix64_C` match) | **76** theorems (`14` `neg_ctrl_*`) |
| **Round 3 — Deep Trilinear, 4-Step BFI & 10-Zero Collapse** | **#454** | [10.5281/zenodo.24898595](https://zenodo.org/records/24898595) | Heath-Brown `k=3` trilinear cancellation hits **`637.67×`** RMS (`corr = -1.0000`); unconditional short-interval Fejér crossover **`H*(N) = [4, 5, 6, 7, 8]`** (`4K..1M`, $\alpha=0.113 < 7/36$); 4-step Buchstab + BFI well-factorable dispersion reaches **`\theta_crit = 0.670`** (BFI `4/7` error `1.38%`, remaining parity gap `+0.170` above BV `0.500`); exact `2^23 = 8,388,608` NTT + out-of-sample 10-zero subtraction (`10/10` signs match $-1/\gamma_j$, `2.45×–3.02×` osc $L^4$ collapse, `E_eff^(4) = 0`). | **`996.179 TFLOP/s`** peak · **`2,210.018 TFLOP`** executed (`0/49,152` `HMMA` diffs, 3/3 CPU `mix64_C` match) | **64** theorems (`16` `neg_ctrl_*`) |
| **Cumulative Totals** | **4 Papers** | **4 Live DOIs (HTTP 200)** | **Exact NTT to `8,388,608` · Hostile frontier to `2^62` (`4.61×10^18`) · 3-Node bit-exact `.omp` capsules** | **`996.179 TFLOP/s` peak · `3,892.269 TFLOP` (`3.89 PFLOP-s`)** | **302 theorems · 50 `neg_ctrl_*` · 0 `sorry`** |

---

## Repository Layout

- `src/` — Pure seeded `OM-2` 48-SM Blackwell GB10 VFIO engines (`omsci_goldbach*_sm121_1pflop.om`), 3-node `OMSC01` capsule witnesses, and fail-closed LaTeX/capsule publishers.
- `experiments/` — Bit-exact cross-platform (`MacBook a64macos == Spark aarch64`) pure-`OM-2` CPU colliders, sealed-Turing MDL receipts, live GB10 logs, and Lean check logs across `goldbach_1pflop/`, `goldbach_walls/`, `goldbach_r2/`, and `goldbach_r3/`.
- `proofs/` — Standalone zero-Mathlib Lean 4.36.0 files (`GoldbachSm121Nvfp4ExactLaw.lean`, `GoldbachBarriersExactLaw.lean`, `GoldbachProofMechanismsExactLaw.lean`, `GoldbachR3ExplicitShortIntervalLaw.lean`).
- `paper/` — 672-byte 3-node bit-exact `OMSC01` `.omp` capsules, `.pdf` manuscripts (`OVERFULL_HBOX: 0`), `.tex`, `.cff`, and Zenodo publication manifests.
- `receipts/` — `omega-receipt-lint`-clean audit receipts for all four papers.
- `docs/evidence/SHA256SUMS.txt` — Complete SHA-256 manifest verifiable from the repository root (`shasum -a 256 -c docs/evidence/SHA256SUMS.txt`).

---

## Reproducing Locally

### 1. Verify Checksums & `OMSC01` Capsules
```sh
shasum -a 256 -c docs/evidence/SHA256SUMS.txt
for f in paper/*.omp; do omega-inspector verify-capsule "$f" --json; done
```

### 2. Re-Check All 302 Lean 4.36.0 Theorems (Zero Mathlib Required)
```sh
for f in proofs/Goldbach*.lean; do
  lean -DwarningAsError=true "$f"
done
```

### 3. Compile & Run Any Pure-`OM-2` CPU Collider
On Apple Silicon macOS:
```sh
{ printf 'target a64macos\n'; cat experiments/goldbach_r3/goldbach_8m_zero_subtract.om; } | omc > /tmp/gb_r3 && chmod +x /tmp/gb_r3 && codesign -s - -f /tmp/gb_r3 && /tmp/gb_r3
```
On Linux AArch64 (DGX Spark / Pi 5):
```sh
omc < experiments/goldbach_r3/goldbach_8m_zero_subtract.om > /tmp/gb_r3 && chmod +x /tmp/gb_r3 && /tmp/gb_r3
```

---

## License & Author

- **Author:** M. Drake Stapleton (ORCID [0009-0002-6890-7111](https://orcid.org/0009-0002-6890-7111))
- **License:** `Apache-2.0 WITH LLVM-exception` (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).
