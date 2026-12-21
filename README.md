# palomar-c-51a-v2

Lean 4.36.0 + Mathlib formalization of `PalomarBase.C_51a_v2.c51a_v2_inv_sup_ge`, proving a 100-digit rational lower bound on the reciprocal of the supremum over real angles of the norm of a trigonometric series at one explicitly specified complex parameter `q_new`.

## Formalized Statement

In `Challenge.lean` and `Solution.lean`, we define the explicit complex parameter
`q_new = (qx_new + i * qy_new) / 10^102` with

- `qx_new = -191205709389592268177815503992751263343034165604594893679036044541167701864242333806075074559771608717`
- `qy_new = -204897430980860118477991139905686974756317093077143351702857264099971579140902076242187779886208421129`

(which satisfies `0 < |q_new| <= 281 / 1000 < 1`), the trigonometric series

```text
P_q(q, theta) = 2 * sum_{n = 0}^{infinity} q^(n * (n + 1) / 2) * cos((2 * n + 1) * theta)
```

for `theta : R`, and the 100-digit rational constant

```text
B_new = 5850788196745135931824038724393763529047293498518380597609699394478025833748517738810673894597904641 / 10^100.
```

The sole theorem compared by Comparator is:

```lean
public theorem c51a_v2_inv_sup_ge :
    B_new ≤ (⨆ θ : ℝ, ‖P_q q_new θ‖)⁻¹
```

`Solution.lean` proves `c51a_v2_inv_sup_ge` without importing `Challenge.lean`, with zero `sorry`, zero `native_decide`, and only the standard axioms `[propext, Classical.choice, Quot.sound]`.

## Consequence for Problem 51a and the Role of He and Tang's Theorem 2.8

### Problem 51a (Erdős Maximum-Term Constant / Erdős Problem #513)

For a transcendental entire function `f(z) = sum_{n >= 0} a_n z^n`, let
`M(r, f) = max_{|z| = r} |f(z)|` and `mu(r, f) = max_{n >= 0} |a_n| r^n`, and define
`beta(f) = liminf_{r -> infinity} mu(r, f) / M(r, f)`.
Optimization constant 51a in `teorth/optimizationproblems` (`constants/51a.md`, catalogued as Erdős Problem #513) is

```text
C_51a = sup { beta(f) : f is a transcendental entire function }.
```

### The Unformalized Transfer Step: He and Tang (2026), Theorem 2.8

The mathematical step that transfers our fixed-parameter trigonometric series bound to a lower bound on `C_51a` is **Theorem 2.8** of:

- Yixin He and Quanyu Tang, *"Generalizing the Clunie--Hayman construction in an Erdős maximum-term problem"*, 12 February 2026, **arXiv:2602.12217**, https://arxiv.org/abs/2602.12217.

Generalizing the bilateral Laurent-series scaling-identity construction of Clunie and Hayman (1964), He and Tang construct for every scale `K > 1` and unimodular phase `epsilon` (`|epsilon| = 1`) a transcendental entire function `f_{K, epsilon}` satisfying the exact scaling identity

```text
beta(f_{K, epsilon}) = (max_{theta in R} |P_q(epsilon / K, theta)|)^(-1),
```

where `q = epsilon / K` satisfies `0 < |q| = 1 / K < 1` and
`P_q(q, theta) = 2 * sum_{n = 0}^{infinity} q^(n(n+1)/2) cos((2n+1) theta)`.

### How the Scaling Identity Relates to the Pinned Lean Certificate

1. **Parameter correspondence:** The pinned certificate at `theslyprofessor/opt-certs-2026-12` (commit `059163751e408b5b9ebebb0ce750ddda023480d0`, directory `C_51a_v2`) fixes the single complex parameter `q_new` with `0 < |q_new| <= 281 / 1000 < 1`. This corresponds to the He-Tang parameter pair `K = 1 / |q_new| > 1` and `epsilon = q_new / |q_new|` (`|epsilon| = 1`), defining one specific transcendental entire function `f_{K, epsilon}`.
2. **Formalized certificate in Lean:** This repository formalizes the pinned certificate's exact upper bound on `sup_{theta in R} |P_q(q_new, theta)|`:
   - Truncate `P_q(q_new, theta)` at `N_trunc = 19` (`P_trunc`) and bound the infinite tail using `|q_new| <= 281 / 1000`.
   - Approximate the powers `q_new^(n(n+1)/2)` for `0 <= n <= 19` by exact rational Gaussian integers `(c_re[n] + i * c_im[n]) / 10^105` (`P_tilde`), verified by `checkPowersAux`.
   - Rewrite `|P_tilde(theta)|^2` as an integer-scaled polynomial in `x = cos^2(theta) in [0, 1]` via Chebyshev-type polynomials `chebR` (`Q_int_poly`, `P_int_poly`), and certify `|P_tilde(theta)| <= M0 = m_num / m_den` on `[0, 1]` using exact integer Bernstein subdivision (`checkBernstein` on `B_int` with scaling factor `L_bern = 133573286426580`).
   - Combine `M0` with the rounding-error and truncation-tail bounds and take reciprocals to prove `B_new <= (iSup theta : R, ||P_q q_new theta||)^(-1)`.
3. **Consequence for Problem 51a (external to Lean):** Combining the Lean-verified inequality `c51a_v2_inv_sup_ge` with Theorem 2.8 of He and Tang (arXiv:2602.12217) gives

```text
C_51a >= beta(f_{K, epsilon}) = (sup_{theta in R} |P_q(q_new, theta)|)^(-1) >= B_new.
```

**Scope note:** Theorem 2.8 of He and Tang (arXiv:2602.12217) is NOT formalized in this repository. The Lean kernel certifies only the fixed-parameter inequality `B_new <= (iSup theta : R, ||P_q q_new theta||)^(-1)`.

## References

- [HT2026] Yixin He and Quanyu Tang, *"Generalizing the Clunie--Hayman construction in an Erdős maximum-term problem"*, 12 February 2026, arXiv:2602.12217, https://arxiv.org/abs/2602.12217.
- [CH1964] J. Clunie and W. K. Hayman, *"The maximum term of a power series"*, J. Analyse Math. 12 (1964), 143-186, DOI: 10.1007/BF02807433.
- [Er1961] P. Erdős, *"Some unsolved problems"*, Magyar Tud. Akad. Mat. Kutató Int. Közl. 6 (1961), 221-254.
- [Opt51a] Terence Tao et al., *"Optimization Constants in Mathematics: Constant 51a (Erdős maximum-term constant)"*, https://github.com/teorth/optimizationproblems/blob/main/constants/51a.md.
- [Cert] Nakul Tiruviluamala, *"Exact rational/integer certificate for C_51a_v2"*, https://github.com/theslyprofessor/opt-certs-2026-12/tree/059163751e408b5b9ebebb0ce750ddda023480d0/C_51a_v2.
