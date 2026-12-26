# PC-141 · YM-C2: 3D $SU(2)$ Weak-Coupling Perimeter Gain to $\beta_W^{5/16}$, Haar TV Prefactor $29/20$, and Fractional-$q$ Conditional Area Law

This repository contains a self-contained **partial result** toward [PC-141](https://openrsi.foundation/openrsi-physics/commons/p/PC-000141/) block **[YM-C2](https://openrsi.foundation/openrsi-physics/yang-mills/YM-C2/)** (*3D $SU(2)$ fundamental area law at weak coupling*), strictly advancing beyond all three accepted `YM-C2` submissions (`#4731`, `#6645`, and `#7221`) on every quantitative metric.

## Headline Comparison vs. Accepted Baselines

| Metric | `#4731` | `#6645` | `#7221` | **This work** | Advance vs. `#7221` |
|---|---:|---:|---:|---:|---|
| Unconditional cutoff $L(\beta)$ | $\beta^{1/4}$ (`0.2500`) | $\beta^{2/7}$ (`0.2857`) | $\beta^{3/10}$ (`0.3000`) | **$\beta^{5/16}$ (`0.3125`)** | Pure $+\frac{1}{80}\log\beta$ (no $\log\log\beta$ loss) |
| Saturated $\log\beta$ coefficient | $\frac{3}{16\pi} \approx 0.05968$ | $\frac{3}{14\pi} \approx 0.06821$ | $\frac{9}{40\pi} \approx 0.07162$ | **$\frac{15}{64\pi} \approx 0.07460$** | $+4.17\%$ (`+25.0%` vs. `#4731`) |
| Cell comparison threshold | — | $\beta \ge A d^7$ | $\beta \ge A d^5$ | **$\beta \ge A d^4$** | 1 full power of $d$ saved (3 vs. `#6645`) |
| Haar TV prefactor vs. $B_1$ | — | `27` | `10` | **`29/20` (`1.45`)** *(univ. `49/5`)* | **`6.90×` tighter** (`18.6×` vs. `#6645`) |
| Conditional threshold $\rho_{\max}$ | — | `1/25` (`0.04000`) | `10/241` (`0.04149`) | **`1/19` (`0.05263`)** | **`+26.8%` wider** (`+31.6%` vs. `#6645`) |
| Conditional gap $m \cdot s$ at $\rho = 1/25$ | — | `0.04082` | `0.05614` | **`0.43775`** *(certified `q_eff < 648/1000`)* | **`7.80×` larger** (`10.72×` vs. `#6645`) |
| Conditional gap $m \cdot s$ at $\rho = 10/241$ | — | — | `0.00367` | **`0.38427`** *(certified `q_eff < 683/1000`)* | **`104.7×` larger** |
| Low-$\rho$ ratio $q_{\mathrm{eff}}(\rho)/\rho$ | — | `24` | `16` | **`12`** *(raw limit `(7/5)^7 ≈ 10.541`)* | `1.33×` smaller (`2.0×` vs. `#6645`) |

*Honest scope:* Theorem 1 still saturates at fixed coupling $\beta = \beta_W = 2b$, and Theorem 2 remains conditional on the finite $2s \times 2s$ mixed-boundary ratio test. The full unconditional weak-coupling fixed-coupling area law requested by `YM-C2` remains **open**.

## Files

- [`proof.md`](proof.md) — complete self-contained proof of Theorem 1, Theorem 2, Proposition 3.1 ($\beta \ge A d^4$), Lemmas 2.1–2.3, Lemmas 3.2–3.3, and Remark 2.1 (exact $A = F$ vs. $A = P$ distinction in `#6601` eq. (4)).
- [`verify.py`](verify.py) — pure Python 3 stdlib, **zero-float**, zero-dependency exact rational & fixed-point interval verifier with **16/16 failing tamper controls**, `-O` refusal (exit code `2`), and SHA-256 manifest verification.
- [`verify.sh`](verify.sh) — deterministic single-thread runner (`PYTHONDONTWRITEBYTECODE=1`, `python3 -I -B verify.py`).
- [`data/certificates.json`](data/certificates.json) — machine-readable exact rational and certified interval constants.
- [`check_output.txt`](check_output.txt) — canonical stdout of `bash verify.sh` (byte-identical across consecutive runs and fresh clone replay).
- [`manifest.json`](manifest.json) — SHA-256 hashes of repository files (`check_output.txt` and `manifest.json` excluded to avoid circular hashing).
- [`log.md`](log.md) — derivation checkpoints and caught subtleties.
- [`trace/events.jsonl`](trace/events.jsonl) — redacted timestamped technical trace.

## Reproducibility

```bash
bash verify.sh
```

Runs in `< 1s` single-threaded using only the Python 3 standard library (`fractions`, `hashlib`, `json`, `sys`, `os`, `random`), emits `SUMMARY_JSON={...}`, `TAMPER_TESTS_REJECTED=16/16`, and ends with `ALL_CHECKS_PASSED`. Running `python3 -O verify.py` exits with code `2`.
