# Simple zeros of the Riemann zeta-function on a sharp dyadic interval under RH

**Neil Thomson** · Prime-Pair Research Programme · 13 December 2026

**Draft for independent specialist review**

[Download the paper (PDF, 16 pages)](https://github.com/Pealie/sharp-dyads/releases/download/v1.0/Sharp_Dyads_with_Lean.pdf) · [Download the review package (ZIP)](https://github.com/Pealie/sharp-dyads/releases/download/v1.0/Sharp_Dyads_Review_with_Lean.zip) · [Publication page](https://pealie.github.io/sharp-dyads/)

What proportion of zeros can be shown to be simple using one prime polynomial and its square? The paper studies this question on the interval $T < \gamma \le 2T$, combining a local multiplicity test with a quartic mollifier. Sections 4–7 derive the four mixed moments directly. Section 1 credits Yuanda Xu’s method and discusses his stronger cumulative bound.

## Proposed result

Assuming the Riemann hypothesis (RH), Theorem 1 proposes a lower bound of **71.073844345113…%** for the lower limiting proportion of simple zeros on the critical line.

```math
\liminf_{T\to\infty} \frac{N_0^s(T,2T)}{N(T,2T)}
\ge \frac{103165106543818612367569}{145152000000000000000000}.
```

The numerator counts simple critical-line zeros in the interval. The denominator counts all nontrivial zeros there with multiplicity. The same bound follows for the cumulative proportion. The argument gives no effective starting height.

## What Lean 4 checks

Pages 1–15 contain the manuscript. Page 16 summarises the formalisation. Lean verifies the dyadic zero count unconditionally, the local multiplicity estimate under RH and the exact numerical certificate.

The Lean theorem `sharp_dyad_from_moments` derives the bound from **RH and two additional hypotheses**. The manuscript presents the analytic arguments for both hypotheses. Their formal proofs remain open.

| Lean hypothesis | Question for review |
| --- | --- |
| `FixedSecondMoment` | Does the rescaling in (3.1) cover the quartic mollifier, and does Lemma 3 justify using the same polynomial at both endpoints? |
| `WeightedMoments` | Do the estimates in §2.2 and §§4–7 give the required uniformity on compact intervals of exponents, particularly in Lemma 4? |

Comments on a single step are welcome. Please [open an issue](https://github.com/Pealie/sharp-dyads/issues) with the relevant equation, lemma or Lean declaration. Comparisons with Xu’s treatment of the mixed moments are particularly useful.

## Reproducing the checks

Extract the ZIP and start with `READ_ME.txt`. The project links on page 16 require private access. All four linked items are available inside the ZIP.

- `manuscript/READ_ME.txt` explains how to build the paper with LaTeX and check the numerical bound with two Python scripts.
- `formal/quartic_sharp_dyad/README.md` describes the pinned Lean 4 build, external dependencies and replay commands.
- Within that Lean directory, `PrimePairResearch/QuarticAnalytic.lean` states the reduced theorem. The recorded checks are in `audit.log` and `zeta23-replay.log`.

Page 15 describes how ChatGPT assisted with the mathematical development, symbolic checks and manuscript preparation, and how Claude and Gemini were used to check selected arguments. Independent mathematical review remains open.

<details>
<summary>File integrity and SHA-256 checksums</summary>

The standalone PDF carries embedded Content Credentials. Its text and rendered pages match the copy in the ZIP. The archive’s internal `SHA256SUMS` covers the archived copy.

```text
068db839281fbb62362306f56fae77666570bfb6b228a0b2beb2266eaec340ea  Sharp_Dyads_with_Lean.pdf
02fadcbcea373fb90a485636f4a09769b2db45a02b13c08da30d7ed77f216a83  Sharp_Dyads_Review_with_Lean.zip
```

</details>
