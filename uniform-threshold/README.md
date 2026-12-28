# No.101 — A sharp uniform threshold for log-concavity of squared perturbed trapezoidal polynomials

Ryutaro Yonezu · Independent Researcher · Preprint v1.0 · 28 December 2026

Let [r] denote the sum of the first r nonnegative powers of x. For fixed integers m ≥ 2 and k ≥ 0, the coefficients of ([m][n] + x^k)² are log-concave for every n ≥ m with k ≤ m+n−2 exactly when k ≤ m−2. The quantifier over n matters. We also treat n=m+1 and k=m−1 separately.

The uniform criterion is the subject of this independent preprint (No.101). Corollary 4 recovers Lemma 3 of [No.53, the earlier preprint on alternating two-valued compositions](https://doi.org/10.5281/zenodo.23954556). Cite the two works separately.

[Read the preprint](Threshold_v1.0.pdf) · [Download the reproducibility archive](Threshold_v1.0_evidence.zip) · [SHA-256](Threshold_SHA256SUMS.txt)

## Reproduction

Use Python 3.10 or later with the standard library and assertions enabled. In the extracted directory run

```sh
python verify.py
python test_direct.py
python check_local.py
```

Compare with run.txt, allowing for the interpreter version. The 912 retained leaves can overlap. The direct checks cover 44,892 determinant comparisons and 209 counterexamples. The local script checks 3,663 parameter triples. The finite checks supplement the symbolic argument. The direct check shares the coefficient routine with the verifier.

Compile the manuscript with Typst using `typst compile Threshold_v1.0.typ`. The mathematical scripts reproduce the checks independently of the typesetting tool.

AI tools assisted with the argument, implementation, checking, literature review and writing. This work has not undergone human peer review or proof-assistant certification. No priority claim is made.

© 2026 Ryutaro Yonezu. All rights reserved.
