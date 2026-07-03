# Physics-Informed Neural Networks for Direct Lithium Extraction (PINN-DLE)

A physics-informed surrogate-and-optimization pipeline for **Direct Lithium Extraction (DLE)** from natural brines — the recovery of lithium from magnesium-rich brine using inorganic ion-sieve sorbents in packed-bed columns.

> **Status:** Manuscript in preparation for *Computers & Chemical Engineering*. Full source code will be released publicly on publication. This repository documents the work; the code is currently private pre-submission. Repo access available to reviewers on request.

---

## The problem

In DLE, lithium and magnesium are chemically similar and compete for the same adsorption sites on the ion-sieve sorbent, so **selectivity is the whole game** — especially for Indian brines (Rajasthan, Ladakh, J&K), where Mg/Li mass ratios range from ~8 to over 100. Column dynamics are governed by a stiff system of PDEs (the General Rate Model) that takes minutes to hours per evaluation in a validated simulator, making process optimization, uncertainty quantification, and design-space exploration computationally prohibitive.

## What this project does

An end-to-end system, not a single model:

1. **Mechanistic simulation.** Competitive Li/Mg breakthrough data generated with CADET (a validated C++ chromatography/adsorption simulator), over large Sobol/LHS parameter sweeps covering realistic DLE operating envelopes.
2. **Neural surrogates.** A benchmarked suite — Fourier Neural Operators, DeepONets (plain / POD / physics-informed), a Transformer, an MLP baseline, and a true physics-informed network with collocation losses — reproducing the column physics in milliseconds instead of seconds-to-minutes, with a 10-seed ensemble for uncertainty.
3. **Domain specialization.** LoRA-style fine-tuning adapts a broad backbone surrogate to specific brine chemistries from as few as 4–6 site-specific simulations, with a physics-informed variant (PI-LoRA) that enforces monotonic breakthrough curves.
4. **Inverse recovery.** A PINN-based inverse method for DLE adsorption kinetics recovers parameters such as the pseudo-second-order rate constant k₂ directly from batch kinetic uptake data.
5. **Optimization.** The fast surrogate is wrapped in a multi-objective NSGA-II optimizer that designs the packed-bed column, trading productivity against throughput under a recovery constraint.

## Novel contribution

As far as I have been able to verify against the literature, **no prior work poses DLE ion-sieve column design as a formal constrained optimization problem** — the field stops at parametric sweeps. This is a genuine methodological gap, not an incremental tweak. To my knowledge, this is also the first PINN surrogate for DLE *column* breakthrough prediction (prior ML work is limited to batch pseudo-second-order kinetics), and among the first to apply a PINN-based inverse method and LoRA transfer to DLE adsorption surrogates. (Fitting pseudo-second-order kinetics is itself standard in DLE; the contribution is the PINN-based inverse formulation, not the parameter recovery per se.)

## Representative results

> **Note:** The figures below are from the current-architecture prototype on an earlier data iteration. Final validated values, computed on the corrected and regenerated dataset (updated Langmuir affinity convention and Mg/Li capacity ratio), are reported in the manuscript. Numbers here are representative and subject to re-validation.


| Contribution | Metric | Value |
|---|---|---|
| Forward surrogate (physics-informed) | Validation R² | 0.9925 |
| Model comparison (best baseline, OOD holdout) | Median R² | 0.9881 |
| Two-component competitive Li/Mg surrogate | Mean R² (holdout) | 0.9880 |
| LoRA transfer across brine chemistries (LOO-CV) | Mean R² | 0.9977 |
| Conformal uncertainty quantification | Empirical coverage | 0.960 |
| Inverse kinetic recovery (k₂, best case) | Error | ≤ 3.1% |

The forward-prediction and inverse-recovery methods are validated against independent published experimental datasets; final reported values accompany the manuscript.

## What I'm most proud of

The discipline behind it. Much of the effort went into things that don't show up as a flashy number but decide whether the science is trustworthy: catching and fixing a wrong Langmuir affinity convention and a mis-specified Mg/Li capacity ratio and regenerating all data so the physics stays internally consistent; keeping strict provenance between simulated operating envelopes and real experimental validation data; and being explicit about what the models can and cannot claim (for example, that the LoRA specialization is an in-silico capability, not a real-brine transfer claim). In ML-for-science, the hard part is rigor and correctness, not fitting curves.

## Methodological transfer

CADET — the simulator at the center of this pipeline — is a standard tool in biopharmaceutical downstream processing, where the same packed-bed adsorption physics governs protein and monoclonal-antibody purification. The physics-informed surrogate and multi-objective optimization approach transfers directly to bioprocess chromatography design: fast surrogates replacing expensive column simulations, and formal optimization replacing manual parameter sweeps.

## Tech

Python, PyTorch, CADET, physics-informed loss functions, pymoo (NSGA-II), GPU training. Emphasis throughout on reproducibility and data provenance.

---

*Supported by the IndiaAI Fellowship, Ministry of Electronics and Information Technology (MeitY), Government of India.*
