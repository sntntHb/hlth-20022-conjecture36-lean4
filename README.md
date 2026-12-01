# Global Attractivity for Periodic Stocking in Discrete-Time Contest Competition Models (`HLTH-20022` / Conjecture 3.6)

[![Verify Lean 4 Proof & Numerical Suite](https://github.com/sntntHb/hlth-20022-conjecture36-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/hlth-20022-conjecture36-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24722316.svg)](https://doi.org/10.5281/zenodo.24722316)
[![Concept DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24722315.svg)](https://doi.org/10.5281/zenodo.24722315)

Machine-verified **Lean 4.36.0** core formalization (zero external imports, zero `sorry`, zero `admit`, zero custom `axiom`, zero `native_decide`; 405 declarations audited strictly under `propext`, `Classical.choice`, `Quot.sound`) and pure-stdlib 80-digit `Decimal` + exact `Fraction` verifier completely resolving **Conjecture 3.6** in:

> Ziyad AlSharawi & A. M. Amleh, *"Harvesting and stocking in discrete-time contest competition models with open problems and conjectures"*, *Palestine Journal of Mathematics*, Vol. 5 (Special Issue 1), 2016, pp. 238–249 ([PDF](https://pjm.ppu.edu/sites/default/files/papers/22%20%20OpenProblems%28AlSharawiAmleh%292015.pdf) · [OpenAlex W3200359399](https://openalex.org/W3200359399) · Unsolved Science [`HLTH-20022`](https://unsolvedscience.org/graveyard/)).

---

## Main Results

For Eq. (3.9), $`x_{n+1} = x_n f(x_{n-1}) + h_n`$ ($`n \ge 0`$, $`x_{-1}, x_0 \ge 0`$), with nontrivial $`p`$-periodic stocking $`h_n \ge 0`$ ($`h_{n+p} = h_n`$, $`p \ge 1`$, $`\sum_{j=0}^{p-1} h_j > 0`$) and strict contest-competition response $`f : [0,\infty) \to (0,\infty)`$ satisfying `(A1')` ($`f`$ continuous, $`f(0) = b > 1`$, $`f`$ strictly decreasing), `(A2)` ($`x f(x) \le M`$), and `(A3')` ($`x f(x)`$ strictly increasing on $`(0,\infty)`$):

1. **Multiplicative Hexagon Metric & 3-Step Strict Contraction (`step_nonexpansive`, `orbit_three_strict_contraction`, `orbit_ge_three_strict_contraction`):**
   Define on $`(0,\infty)^2`$ the multiplicative hexagon metric:
   $$\Lambda\bigl((x_1,x_2),(y_1,y_2)\bigr) = \max\left\{\frac{x_1}{y_1},\;\frac{y_1}{x_1},\;\frac{x_2}{y_2},\;\frac{y_2}{x_2},\;\frac{x_2 y_1}{y_2 x_1},\;\frac{y_2 x_1}{x_2 y_1}\right\} \ge 1.$$
   Single steps are unconditionally nonexpansive ($`\Lambda(T_c X, T_c Y) \le \Lambda(X, Y)`$), whereas every iterate of length $`k \ge 3`$ is **strictly contractive**: $`X \neq Y \implies \Lambda(\mathrm{orbit}(X, k), \mathrm{orbit}(Y, k)) < \Lambda(X, Y)`$.

2. **Self-Contained Existence & Uniqueness (`exists_unique_periodic_solution`):**
   Minimizing $`\varphi(X) = \Lambda(X, \Phi^3(X))`$ over the compact invariant set $`K = \mathcal{P} \cap [\varepsilon, B]^2`$ (proved directly from order completeness via `bolzano_weierstrass_2d` and `extreme_value_2d`, without Brouwer's fixed-point theorem) establishes a unique positive $`p`$-periodic state $`X^* \in (0,\infty)^2`$ with $`\Phi(X^*) = X^*`$.

3. **Unconditional Global Attractivity for ALL Periods $`p \ge 1`$ (`global_attractivity_pos`, `conjecture_3_6_global_attractivity_nonneg`):**
   Every nonnegative initial pair $`(x_{-1}, x_0) \in [0,\infty)^2`$ enters $`(0,\infty)^2`$ within at most $`p + 2`$ steps and converges to the unique $`p`$-periodic solution, completely resolving Conjecture 3.6 beyond the small-period cases of Theorem 3.5.

4. **Sharpness Counterexample (`sharp_Q_3cycle`, `sharp_Q_6cycle`, `sharp_R_3cycle_and_6cycle`):**
   Relaxing strict monotonicity `(A3')` to weak monotonicity ($`x f(x)`$ merely nondecreasing) invalidates Conjecture 3.6 even for $`p = 3`$:
   $$f(x) = \min\!\left(4,\, \frac{2}{x}\right), \qquad h = (3, 0, 0)$$
   admits both the 3-cycle $`(4, 2)`$ and the 6-cycle continuum $`(2c, c, 4, 8/c, 4/c, 4)`$ for $`c \in [\tfrac{1}{2}, 8] \setminus \{2\}`$ (including the rational 6-cycle starting at $`(2, 1)`$).

5. **Resolution of Graveyard Dead End (`ChaloupeMusic`, PR #1829):**
   Explains why double-precision scans of high-$`b`$ Skellam models $`f(x) = b(1 - e^{-x})/x`$ falsely report neutral cycles: for $`x > 36.7`$, IEEE-754 `float64` rounds $`e^{-x}`$ to $`0`$, collapsing $`x f(x)`$ onto the constant-$`b`$ flat regime of the sharpness counterexample. In 80-digit `Decimal` arithmetic (`verify_conjecture36.py`), damped 2D Newton locates $`X^*`$ to $`\sim 10^{-73}`$–$`10^{-78}`$ $`L^1`$ residual and confirms strict decay of $`\Lambda(\Psi^m(Z_0), X^*)`$ for $`(b,p) \in \{(100,3), (500,6), (2000,3)\}`$.

---

## Repository Contents

- [`Conjecture36.lean`](Conjecture36.lean) — Standalone pure Lean 4.36.0 proof across 405 declarations (zero imports).
- [`PROOF.md`](PROOF.md) — Detailed mathematical proof, sharpness counterexample, and graveyard dead-end resolution.
- [`verify_conjecture36.py`](verify_conjecture36.py) — Independent Python 3 stdlib verifier (675 random contraction trials, 80-digit damped 2D Newton Skellam trace, exact `Fraction` 3-/6-cycles).
- [`paper/conjecture36_contest_competition.tex`](paper/conjecture36_contest_competition.tex) — Standalone LaTeX manuscript.
- [`.github/workflows/verify.yml`](.github/workflows/verify.yml) — CI workflow verifying Lean 4.36.0 + axiom audit + Python suite.

---

## Reproduce Locally

```bash
lean Conjecture36.lean
python3 verify_conjecture36.py
```

- **Unsolved Science Submission:** [Okidoki9903/unsolved-science#3469](https://github.com/Okidoki9903/unsolved-science/pull/3469) (`HLTH-20022`)
- **Zenodo Archive (`v1.0.0`):** [`10.5281/zenodo.24722316`](https://doi.org/10.5281/zenodo.24722316) ([Record](https://zenodo.org/records/24722316))
- **Zenodo Concept DOI (all versions):** [`10.5281/zenodo.24722315`](https://doi.org/10.5281/zenodo.24722315)
- **GitHub Release:** [`v1.0.0`](https://github.com/sntntHb/hlth-20022-conjecture36-lean4/releases/tag/v1.0.0)
