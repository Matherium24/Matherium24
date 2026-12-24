<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="assets/header-dark.svg"
  />
  <source
    media="(prefers-color-scheme: light)"
    srcset="assets/header-light.svg"
  />
  <img
    alt="Suwin Michael D Souza"
    src="assets/header-light.svg"
    width="100%"
  />
</picture>

<br>

**Suwin Michael D Souza** · M1 Mathematics Major, Data Science Minor, IISER Thiruvananthapuram<br>
Research in market design, dynamic trading networks, cooperative game theory and queueing systems.<br>
[suwin23@iisertvm.ac.in](mailto:suwin23@iisertvm.ac.in)

<br>

## My Research in GitHub

**[correlated-ai-committees](https://github.com/Matherium24/correlated-ai-committees)** ([Technical Note PDF](https://github.com/Matherium24/correlated-ai-committees/blob/main/paper/main.pdf)): Formal finite-$N$ failure thresholds and a reproducible multi-agent dependence audit showing how shared AI advisors and correlated errors erode committee safety guarantees.

| Component | Formal Result / Method | Key Artifacts & Findings |
| :--- | :--- | :--- |
| **Failure Thresholds** | Two-component Binomial-mixture jury model, Condorcet inversion threshold $\lambda_{\mathrm{crit}}(p) = \frac{2p-1}{2p}$, and Accuracy–Safety Divergence Region ($\pi > \pi^*$) | `src/theory_verify.py`, `tests/test_theory.py` (`sympy` + 200k-draw Monte Carlo verification) |
| **Quota Impossibility** | Minimal supermajority quota $k^*$, finite-$N$ unanimity ceiling $\lambda_{\max}(N,p,\alpha) = 1 - \frac{1-\alpha^{1/N}}{p}$, and tighter joint safety–recall ceiling $\lambda_{\mathrm{feas}}$ | Exact finite-$N$ proof that anonymous quota tightening cannot substitute for agent decorrelation |
| **Multi-Agent Audit** | Three-arm audit over 40 ambiguous AI deployment scenarios (`data/cases.json`) comparing homogeneous clones, a shared pro-velocity advisor, and 5 heterogeneous model families | `src/provider_router.py`, `results/summary.json` (shared advisor drove $\bar{\rho}: 0.518 \to 0.739$ and $N_{\mathrm{eff}}: 1.63 \to 1.26$ via synchronized reactance; heterogeneous arm reached $N_{\mathrm{eff}} = 3.21$) |
| **Dependence Graphs** | Rank-1 spectral gap $(m-1)\rho_0$, exact LP Ollivier–Ricci curvature ($\kappa_{\mathrm{OR}}$ via `scipy.optimize.linprog`), and Augmented Forman–Ricci curvature ($\mathrm{AFRC}_3$) | Fiedler connectivity $1.95 \to 3.28$ ($\kappa_{\mathrm{OR}} = 0.72$) under shared advisor vs. $0.00$ ($\kappa_{\mathrm{OR}} = 0.47$) across heterogeneous families |

<br>

**[GameTheory](https://github.com/Matherium24/GameTheory)**: An open-source Julia package for representing and solving finite strategic-form and extensive-form games using directed graph structures (`Graphs.jl`) and linear programming (`JuMP.jl` with `HiGHS`).

| Component | Solution Concept / Method | Key Routines |
| :--- | :--- | :--- |
| **Strategic-Form Games** | Dominance reduction (IESDS), pure Nash equilibria, primal-dual zero-sum minimax LP, $N \times N$ indifference systems and ESS checks | `eliminate_strictly_dominated`, `pure_nash_equilibria`, `solve_zero_sum_lp`, `solve_indifference_full_game`, `check_mutation_ess` |
| **Correlated Equilibria** | Incentive-compatibility LP over the correlated polytope (utilitarian, player-specific, egalitarian and weighted objectives) | `compute_correlated_equilibrium`, `is_correlated_equilibrium`, `nash_to_correlated` |
| **Behavior Strategies** | Perfect-recall verification, Kuhn's Theorem mixed/behavior equivalence and terminal outcome probabilities on `DiGraph` game trees | `has_perfect_recall`, `mixed_to_behavior`, `behavior_to_mixed`, `are_equivalent`, `compute_outcome_probabilities` |
| **Equilibrium Refinements** | Subgame perfect equilibria (SPE) via reverse topological sort backward induction with chance-node expectations | `has_perfect_information`, `backward_induction`, `backward_induction_path` |

<br>

## Computational Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=julia&theme=dark" width="48" height="48" alt="Julia" title="Julia" />
  <img src="assets/icon-jump-dark.svg" width="48" height="48" alt="JuMP" title="JuMP" />
  <img src="https://skillicons.dev/icons?i=py&theme=dark" width="48" height="48" alt="Python" title="Python" />
  <img src="https://skillicons.dev/icons?i=r&theme=dark" width="48" height="48" alt="R" title="R" />
  <img src="https://skillicons.dev/icons?i=c&theme=dark" width="48" height="48" alt="C" title="C" />
  <img src="https://skillicons.dev/icons?i=cpp&theme=dark" width="48" height="48" alt="C++" title="C++" />
  <img src="https://skillicons.dev/icons?i=matlab&theme=dark" width="48" height="48" alt="MATLAB" title="MATLAB" />
  <img src="assets/icon-mathematica-dark.svg" width="48" height="48" alt="Wolfram Mathematica" title="Wolfram Mathematica" />
  <img src="https://skillicons.dev/icons?i=latex&theme=dark" width="48" height="48" alt="LaTeX" title="LaTeX" />
</p>

<br>

## Current Focus

I am extending our non-atomic cooperative framework for coalition formation in $M/M/1$ queues
to observable queue states, heterogeneous arrival classes and pricing mechanisms, while
finalizing a manuscript on weighted budgeting games and improving move dynamics.
In parallel, I am developing an open-source Julia package using `JuMP` and graph-based
representations to solve strategic-form, extensive-form and repeated games.
