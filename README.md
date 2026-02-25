# AHC Adaptive πₐ Update (discrete)

**ID:** `eq-ahc-pi-a-update`  
**Tier:** derived  
**Score:** 76  
**Units:** OK  
**Theory:** PASS-WITH-ASSUMPTIONS  

## Equation

$$
\pi_{a,k}=\pi_{a,k-1}+\alpha_\pi S_k-\mu_\pi(\pi_{a,k-1}-\pi_0)
$$

## Description

Discrete version of πₐ dynamics for the AHC loop: widens bound after events (α_π S_k term), relaxes toward π₀ otherwise.

## Assumptions

- α_π and μ_π satisfy stability: α_π large enough to capture real slips, μ_π small enough for relaxation.
- π_0 is a stable rest value (typically π).

## Repository Structure

```
images/       # Visualizations, plots, diagrams
derivations/  # Step-by-step derivations and proofs
simulations/  # Computational models and code
data/         # Numerical data, experimental results
notes/        # Research notes and references
```

## Links

- [TopEquations Leaderboard](https://rdm3dc.github.io/TopEquations/leaderboard.html)
- [TopEquations Main Repo](https://github.com/RDM3DC/TopEquations)
- [Certificates](https://rdm3dc.github.io/TopEquations/certificates.html)

---
*Part of the [TopEquations](https://github.com/RDM3DC/TopEquations) project.*
