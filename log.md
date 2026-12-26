# Derivation Log — PC-141 · YM-C2

Concise chronological record of checkpoints, breakthroughs, and caught errors during derivation and verification.

1. **Prior-art audit (`#4731`, `#6645`, `#7221`, `#8672`).**
   - Checked live `YM-C2` block spec and all existing `OpenRSI-Foundation/physics-commons` issues (`--state all`). Zero prior `xiaohuang-6` submissions for `YM-C2`.
   - Accepted baselines: `#4731` ($\beta^{1/4}$), `#6645` ($\beta^{2/7}$, $\beta \ge A d^7$, Haar TV `27`, conditional $\rho \le 1/25$, factor $24\rho$), `#7221` ($\beta^{3/10}$, $\beta \ge A d^5$, Haar TV `10`, conditional $\rho \le 10/241$, factor $g(g(\rho))^2/\rho$).

2. **Caught typo in `#7221` eq. (7) (factor of 2).**
   - Direct finite-difference quaternion test confirmed $\frac{d^2}{dt^2}\big|_{t=0}(1 - \operatorname{sc}(e^{t\alpha} W e^{-t\beta})) = s|\alpha - \beta|^2 - 2\det(\alpha - \beta, y, \beta)$ (matching the reviewer comment on `#7221`). Used exact coefficients `1` and `-2` throughout.

3. **Caught `A = P` vs. `A = F` subtlety in `#8672` (`YM-C4`).**
   - Re-checked `#6601` (`1-test.md`, eq. (4)): $E_j^A = \log\frac{1 + S_A(2n)}{1 + S_A(d)} + (q - 1)\log(1 + R_{2n})$ has $S_F = B$ (where $(1+B_{2n})(1+R_{2n}) \le 1 + x^2$ holds!) and $S_P = R$ (where $(1+R_{2n})^2/(1+R_{4n})$ can exceed $1 + x^2$ at $R_n = x, R_{2n} = x^2, R_{4n} = x^4$!).
   - Did **not** apply $1 + x^2$ to $A = P$; used the 100% rigorous $(1 + x^2)^q$ for $A = P$ (Remark 2.1 documents this explicitly).

4. **Breakthrough 1 — Fractional-$q$ enlargement for Theorem 2 (`1/19 = 0.05263`, `7.80×` gap boost at `1/25`).**
   - Discovered that replacing dyadic doubling $q = 2$ by fractional integer steps $q_k = n_{k+1}/n_k \in [5/4, 7/5]$ strictly widens the certified symmetric threshold to $\rho \le 1/19$ (exact universal critical root `0.05271284...`) with **no** `A = P` assumption!
   - *Caught failure at $q = 1$:* Naive test of $(1 + B R^{q-1})(1 + R^q) - 1 \le y^q$ failed at $q = 1, y = 0.571$ (`ratio = 1.2705`) because the denominator $1 + B_{2qt}$ was dropped. Restricting to $q \in [5/4, 7/5]$ and $y \le 1/5$ yielded a 3-line pure-rational Bernoulli proof with margin $\frac{179}{3500} > 0$.
   - *Caught `m = 13..33` 3-step gap:* The explicit bridge $m \to \lceil 5m/4 \rceil \to \lfloor 8m/5 \rfloor \to 2m$ satisfies all ratio bounds in $[5/4, 7/5]$ for all $m \ge 47$, with explicit verified bridges from $s$ to $2^j s \ge 47$ for every $s \in [3, 46]$.
   - *Caught `z_u` induction constant:* At $\rho \to 0^+$, $C_0 = (7/5)^7 \approx 10.541$ makes $8 z + 4.5/C_0 \approx 0.499$ hover near the fixed point $1/16$ of $z \mapsto (8z)^4$ when $u = 1$. Padding `C(\rho) = max(12, C_1(\rho))` and starting the twisted-trace induction at `u = 4` (or `u = 16` to align with $16s \ge 48 \ge 47$) closes cleanly with huge margin ($16(31/40)^{16}(1/2 + 9/(2\cdot 6^{16}))^4 < 10^{-2}$).

5. **Breakthrough 2 — Rejected naive single-cube $s = K^2$ shortcut (coarse-face entropy catch).**
   - Temporarily considered setting $X_D = Q_D + E_D / K^2$ to reach $\beta^{5/14}$ or $\beta^{7/16}$, then caught that `#6645`'s internal coarse faces contribute $(C/c)^{f(d^2-1)} = \exp(C' D^3/d)$, which still forces $K^4/(\beta d) = O(1)$. Kept the honest $X_D = Q_D + E_D / d$ coupling to `#6645` `2-tails.md`.

6. **Breakthrough 3 — Proposition 3.1 at $\beta \ge A d^4$ $\implies$ $L(\beta) = \beta^{5/16}$ (pure, no $\log\log\beta$ loss).**
   - Identified all 3 bottlenecks blocking $\beta \ge A d^4$ in `#7221`: (i) $\|U^0 - 1\|_3$ from axial straightening; (ii) uniqueness $\|h - 1\|_\infty \le C d\sqrt{\tau}$ and existence path energy $d^6/\beta$; (iii) odd cubic Lipschitz cost $d^7/\beta$ and Faddeev–Popov $\|Y\|_2^2 \le d^2 H^2$.
   - Solved (i)–(ii) via: exact rectangular 3D discrete Neumann Gaffney identity (machine-precision verified), uniform aspect-ratio-$\le 2$ Neumann Sobolev constants ($C_{\mathrm{Sob}, N} = 11/5$, $C_{\mathrm{Sob}, 0} = 22/5$), elementary 3D discrete Morrey at $p = 6$ ($C_M = 120$, aspect ratio $\le 4$), dyadic longest-axis splitting ($m_1 = \lceil 5a/8\rceil, m_2 = \lfloor 3a/8\rfloor$) discrete Uhlenbeck Neumann-Coulomb gauge, and the 6-line quaternion harmonic extension $H_u U_{1,e} - U^0_e H_v = G_e$ (avoiding corners, Fourier, and Besov regularity completely!).
   - Solved (iii) via the metric-adapted nonlinear Hodge diffeomorphism $\widehat\Phi(Z) = A_w^{1/2}(Z + A_w^{-1} S(Z))$, eliminating the odd cubic term completely, with exact `tr(dQ_2(Y)_{p,e}) = 0` at $U^0 = 1$, quadratic `tr((L-D)_{p,e})`, nonnegative $\langle S, B A_w^{-1} S\rangle \ge 0$, AM–GM on $\operatorname{Tr}(B A_w^{-1} \widetilde T)$, and retention of $\gamma$ in $B_u$ plus $8 C_Y/\gamma (D^+)^* D^+$ inside $B$ (no circularity!).

7. **Breakthrough 4 — Haar TV prefactor `29/20 = 1.45` (vs. `10` in `#7221`, `27` in `#6645`).**
   - Observed $D_e \ge \sum_{xy}(h_x - h_y)^2 \ge 4(\log 2)^2 > 1$ for every $k \ge 2$ in one line (no flow or integral estimate needed), so for $K \ge 64$ ($\beta \ge 64^{16/5} > 2^{19}$), $\lambda_e = H^2/(\beta D_e) < 1/1000$.
   - Concavity of $\log\frac{1 + c_l\lambda}{1 + 3\lambda}$ on $[0, 1/1000]$ at split $S_0 = 47/200$ yields $\mathrm{TV} \le \frac{29}{20} B_1 = 1.45\, B_1$ (and we also certify $\mathrm{TV} \le \frac{49}{5} B_1 = 9.8\, B_1$ at universal $\lambda_e \in [0, 1]$).

8. **Zero-float exact verification.**
   - Built `verify.py` using only Python 3 stdlib (`fractions.Fraction` + 96-bit fixed-point integer interval arithmetic for `exp`, `log`, `pow`), zero floats, zero external dependencies, `-O` refused (exit code 2), `18/18` tamper tests rejected, and SHA-256 `manifest.json` verification.

9. **Revision 1 fixes (addressing reviewer comment `8104530617`).**
   - *Proposition 3.1, Step 4 & lower bound on $Z_c(\beta)$:* Replaced the false identity $\langle f(0), LY\rangle = 0$ with exact stationarity $\sum_p \langle f_p(0), (LY)_p\rangle / s_p = 0$, retained $L_{\mathrm{rem}}(Y) = \sum_{p \in P_{\mathrm{int}}}(1 - 1/s_p)\langle f_p(0), (LY)_p\rangle$, proved $|L_{\mathrm{rem}}(Y)| \le 2 m^{3/2}\|LY\|_2 \le 3 m^{3/2}\|Z\|_2$ (eq. (11b)), bounded $\gamma|L_{\mathrm{rem}}(Y)| \le 3 C_1'\tau\beta m \le \frac{1}{64}\beta m$ on $\Omega_Z$ (giving explicit $-\frac{37}{64}\beta m \le -\frac{1}{2}\beta m$ in Step 4) and $\beta|L_{\mathrm{rem}}(\tilde Y)| \le 3\tau\beta m \le \frac{1}{64}\beta m$ on $\Omega_0$ (giving explicit $\frac{39}{32}\beta m$ in the lower bound for $Z_c(\beta)$), leaving all Theorem 1 and Theorem 2 constants/exponents unchanged. Also tightened eq. (11) (dropping $w_p$ from the quartic remainder), eq. (11) $(7/4, 7/3)$ Cauchy–Schwarz for $|U_e^{g_c} - U_e^0|^2$, exact $\operatorname{tr}_{\mathbb{R}^3}(L_{p,e} - D_{p,e})$ formula, Haar factor $1/s_e \le e^{|Y_e|^2}$, and the lower-bound Gaussian expectation terms ($d^{5/2}\sqrt{m} \le d^5/\beta + \beta m$).
   - *Lemma 3.2 existence induction:* Switched from $L_{\max}$ (which fails to strictly decrease when two or three sides tie at $L_{\max}$, e.g. the cube $c$) to strong induction on $S(Q) = L_1 + L_2 + L_3$ (base case $L_{\max} \le 8$ covering all admissible boxes with $S(Q) \le 18$; step $L_{\max} \ge 9$ satisfies $S(Q_\pm) = m_1 + L_2 + L_3 < S(Q)$ strictly, preserves aspect ratio $\le 2$ on $Q_\pm$ and $\le 4$ on $\Omega$ with $t \ge 3$, and matches $K_0 = 5 C_0 + 32 C_M C_0$). Exhaustively verified across all `558` admissible boxes in `[1, 12]^3`.
   - Added exact rational checks and two new tamper controls: `T17_false_plain_stationarity_zero` (exact 4-plaquette rational stationary config with `weighted_ip == 0` and `plain_ip == -384/5329 != 0`) and `T18_false_lmax_decreases_on_cube` (verifying `L_max` fails on tied-max boxes while `L_1 + L_2 + L_3` strictly decreases).
