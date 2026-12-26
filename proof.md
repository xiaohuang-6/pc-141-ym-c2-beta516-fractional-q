# YM-C2: Unconditional Logarithmic Perimeter Gain to $\beta_W^{5/16}$, Haar Total-Variation Prefactor $29/20$, and Fractional-$q$ Conditional Area Law for 3D $SU(2)$ Lattice Yang–Mills

## 1. Setting, Conventions, and Main Theorems

We work on the unit-spacing three-dimensional cubic lattice $\mathbb{Z}^3$ with the isotropic defining $SU(2)$ Wilson action. Identifying $SU(2) \cong S^3 \subset \mathbb{H}$ with unit quaternions, each unoriented unit square (plaquette) $p$ appears once with deficit
$$
d_p(U) := 1 - \operatorname{sc}(U_p) = \tfrac{1}{2}|1 - U_p|^2,
$$
where $\operatorname{sc}(q) = \tfrac{1}{2}\operatorname{Re}\operatorname{Tr}(q)$ is the quaternion scalar part and $|q|$ is the Euclidean norm on $\mathbb{H} \cong \mathbb{R}^4$. The finite-volume Wilson measure on a free box $\Lambda \subset \mathbb{Z}^3$ has density proportional to
$$
\exp\!\left(b \sum_{p \subset \Lambda} \operatorname{Re}\operatorname{Tr} U_p\right) = \exp\!\left(\beta \sum_{p \subset \Lambda} \operatorname{sc} U_p\right),
\qquad \beta := \beta_W = 2b.
$$
For any coordinate rectangle $\partial(R, T)$ with positive integer side lengths $R, T \ge 1$, set
$$
W(R, T) := \operatorname{sc}(U_{\partial(R, T)}) = \tfrac{1}{2}\operatorname{Re}\operatorname{Tr}(U_{\partial(R, T)}),
\qquad P := 2(R + T),
\qquad m := \min(R, T).
$$
All expectations $\mu$ range over every free-box subsequential thermodynamic limit on $\mathbb{Z}^3$ (and every infinite-volume Wilson Gibbs specification), uniformly over all lattice positions, coordinate orientations, and aspect ratios. Throughout, $\log$ denotes the natural logarithm.

### Theorem 1 (Unconditional Logarithmic Perimeter Gain up to $\beta^{5/16}$ and Haar TV Prefactor $29/20$)

There exists an absolute finite constant $C > 0$ such that for every $\beta = \beta_W = 2b \ge 1$, every free-box subsequential thermodynamic limit (and every infinite-volume Wilson Gibbs state) $\mu$, and all positive integers $R, T \ge 1$,
$$
\max\!\left\{\, |\mu W(R, T)|,\; \frac{20}{29}\,\|\mathcal{L}_\mu(U_{\partial(R, T)}) - \mathrm{Haar}_{SU(2)}\|_{\mathrm{TV}} \,\right\}
\;\le\;
\exp\!\left[-\frac{P}{\beta}\left(\frac{3}{4\pi}\log\min\!\big(m,\, \beta^{5/16}\big) - C\right)\right].
\tag{T1}
$$
In particular:
1. For every fixed $R \ge 1$, the static potential lower bound satisfies
   $$
   \liminf_{T \to \infty} -\frac{1}{T}\log|\mu W(R, T)|
   \;\ge\;
   \frac{2}{\beta}\left(\frac{3}{4\pi}\log\min\!\big(R,\, \beta^{5/16}\big) - C\right).
   $$
2. For $m \ge \beta^{5/16}$, the saturated coefficient of $\log\beta$ inside the braces increases from $\frac{3}{16\pi}$ (`#4731`), $\frac{3}{14\pi}$ (`#6645`), and $\frac{9}{40\pi}$ (`#7221`) to
   $$
   \frac{15}{64\pi} \approx 0.07460,
   $$
   a pure diverging gain (no $\log\log\beta$ loss) of $+\frac{1}{80}\log\beta$ over `#7221`, $+\frac{3}{112}\log\beta$ over `#6645`, and $+\frac{1}{16}\log\beta$ over `#4731` inside the braces (equivalently $+\frac{3}{320\pi}\log\beta$ over `#7221` after multiplying by $\frac{3}{4\pi}$).
3. The Haar total-variation prefactor drops from $27$ (`#6645`) and $10$ (`#7221`) to **$\frac{29}{20} = 1.45$** ($6.90\times$ tighter than `#7221`, $18.6\times$ tighter than `#6645`, within $45\%$ of the theoretical leading-$l=1$ floor $1$). In addition, for arbitrary $\lambda_e \in [0, 1]$ without using $\lambda_e \le 1/1000$, we certify the universal prefactor $\frac{49}{5} = 9.8 < 10$.

### Theorem 2 (Fractional-$q$ Conditional Area-Law Criterion up to $\rho = 1/19$)

Fix any $b > 0$ and let $Z_A(t; \Sigma)$ denote the 3D $SU(2)$ Wilson partition function (full-trace coupling $b$) in direction $A \in \{F, P\}$ of length $t$ over a $2s \times 2s$ transverse section $\Sigma \in \{\mathrm{FF}, \mathrm{FP}, \mathrm{PP}\}$. For real $q \in [5/4, 7/5]$ and $x \ge 0$, define
$$
g_q(x) := \big((1 + x)(1 + x^2)\big)^q - 1,
\qquad
C_1(\rho) := \sup_{q \in [5/4, 7/5]} \left(\frac{g_q(g_q(\rho))}{\rho}\right)^{\!q / (q - 1)},
$$
$$
C(\rho) := \max\!\big(12,\, C_1(\rho)\big),
\qquad
q_{\mathrm{eff}}(\rho) := \rho\, C(\rho).
$$
Suppose that at some integer $s \ge 3$ and some $0 < \rho \le \frac{1}{19}$ ($\approx 0.052632$, strictly wider than $\frac{10}{241} \approx 0.041494$ in `#7221` and $\frac{1}{25} = 0.040000$ in `#6645`),
$$
\max_{\Sigma \in \{\mathrm{FF}, \mathrm{FP}, \mathrm{PP}\}}
\left\{\frac{Z_F(s; \Sigma)\, Z_P(s; \Sigma)}{Z_F(2s; \Sigma)} - 1\right\} \;\le\; \rho.
\tag{T2}
$$
Then:
1. $q_{\mathrm{eff}}(\rho) < 1$ for every $\rho \in (0, 1/19]$ (certified $q_{\mathrm{eff}}(1/19) < 0.9987 < 1$; exact critical root $\rho_{\mathrm{crit}} \approx 0.05271284$).
2. Strictly $q_{\mathrm{eff}}(\rho) < q_{7221}(\rho) = g_2(g_2(\rho))^2/\rho < 24\rho$ on all of $(0, 10/241]$. In particular:
   - At $\rho = \frac{1}{25}$: $q_{\mathrm{eff}}(1/25) < \frac{648}{1000}$, giving certified decay rate $m \cdot s = \log(1/q_{\mathrm{eff}}(1/25)) > 0.4351$ (**$7.75\times$** larger than `#7221`'s $0.05614$ and **$10.6\times$** larger than `#6645`'s $0.04082$).
   - At $\rho = \frac{10}{241}$: $q_{\mathrm{eff}}(10/241) < \frac{683}{1000}$, giving $m \cdot s > 0.3814$ (**$103\times$** larger than `#7221`'s $0.00367$).
   - As $\rho \to 0^+$: $q_{\mathrm{eff}}(\rho)/\rho = 12$ (with raw supremum limit $(7/5)^7 \approx 10.5414$), strictly below $16$ (`#7221`) and $24$ (`#6645`).
3. Every free-box subsequential thermodynamic limit $\mu$ satisfies, uniformly for all integers $R, T \ge 1$,
   $$
   0 \;\le\; \mu W(R, T) \;\le\; q_{\mathrm{eff}}(\rho)^{RT / (4 s^2)}
   = \exp\!\left[-\frac{\log(1/q_{\mathrm{eff}}(\rho))}{4 s^2}\, R T\right].
   \tag{T3}
   $$

*Remark 2.1 (Distinction between $A = F$ and $A = P$ in enlargement).* In `#6601` (`1-test.md`, eq. (4)), the error term when enlarging axis $j$ of boundary type $A \in \{F, P\}$ is $E_j^A = \log\frac{1 + S_A(2n)}{1 + S_A(d)} + (q - 1)\log(1 + R_{2n})$ with $S_F = B$ and $S_P = R$. For $A = F$, one has $e^{E_j^F} \le (1 + B_{2n})(1 + R_{2n}) \le 1 + x^2$ (for $x \le 1/\sqrt{3}$); for $A = P$, however, $e^{E_j^P} = (1 + R_{2n})^q / (1 + R_d)$ can exceed $1 + x^2$ (e.g., at $q = 2$, $R_n = x$, $R_{2n} = x^2$, $R_{4n} = x^4$ gives $(1+x^2)^2/(1+x^4) > 1 + x^2$). Theorem 2 above uses the **unconditionally valid** bound $e^{E_j^A} \le (1 + x^2)^q$ for both $A = F$ and $A = P$ (we note this distinction explicitly relative to our sibling `YM-C4` submission `#8672`, whose symmetric formula applied $1 + x^2$ to both boundary types).

### Comparison Against Accepted Baselines (`#4731`, `#6645`, and `#7221`)

| Metric | `#4731` | `#6645` | `#7221` | **This work** | Improvement vs. `#7221` |
|---|---:|---:|---:|---:|---|
| Unconditional cutoff $L(\beta)$ | $\beta^{1/4}$ (`0.2500`) | $\beta^{2/7}$ (`0.2857`) | $\beta^{3/10}$ (`0.3000`) | **$\beta^{5/16}$ (`0.3125`)** | Pure $+\frac{1}{80}\log\beta$ (no $\log\log\beta$ loss) |
| Saturated $\log\beta$ coeff. | $\frac{3}{16\pi} \approx 0.05968$ | $\frac{3}{14\pi} \approx 0.06821$ | $\frac{9}{40\pi} \approx 0.07162$ | **$\frac{15}{64\pi} \approx 0.07460$** | $+4.17\%$ (`+25.0%` vs. `#4731`) |
| Cell comparison threshold | — | $\beta \ge A d^7$ | $\beta \ge A d^5$ | **$\beta \ge A d^4$** | 1 full power of $d$ saved |
| Haar TV prefactor vs. $B_1$ | — | $27$ | $10$ | **$\frac{29}{20} = 1.45$** | **$6.90\times$ tighter** ($18.6\times$ vs. `#6645`) |
| Conditional $\rho$ threshold | — | $\frac{1}{25} = 0.04000$ | $\frac{10}{241} \approx 0.04149$ | **$\frac{1}{19} \approx 0.05263$** | **$+26.8\%$ wider** ($+31.6\%$ vs. `#6645`) |
| Cond. rate $m \cdot s$ at $\rho = 1/25$ | — | `0.04082` | `0.05614` | **`0.43775`** *(cert. `> 0.4351`)* | **$7.80\times$ larger** ($10.72\times$ vs. `#6645`) |
| Cond. rate $m \cdot s$ at $\rho = 10/241$ | — | — | `0.00367` | **`0.38427`** *(cert. `> 0.3814`)* | **$104.7\times$ larger** |
| Low-$\rho$ ratio $q_{\mathrm{eff}}/\rho$ | — | $24$ | $16$ | **$12$** *(raw limit $10.541$)* | $1.33\times$ smaller ($2.0\times$ vs. `#6645`) |

*Honest scope:* Theorem 1 still saturates at fixed coupling $\beta$, and Theorem 2 is conditional on (T2); verifying (T2) at all sufficiently large $b$ and establishing the unconditional fixed-coupling area law requested by `YM-C2` remain **open**.

---

## 2. Exact 3D Discrete Gaffney Identities, Sobolev Inequalities, and Discrete Morrey Estimate

Let $Q = [0, L_1] \times [0, L_2] \times [0, L_3] \cap \mathbb{Z}^3$ be an integer box with vertex set $V(Q)$, edge set $E(Q)$, and plaquette set $P(Q)$ ($L_i \ge 1$). We write $L_{\min} := \min_i L_i$, $L_{\max} := \max_i L_i$, and say $Q$ has *aspect ratio* at most $\kappa$ if $L_{\max} \le \kappa L_{\min}$.

On a pinned cube $c = [0, d]^3$ ($d \ge 2$), let $V_{\mathrm{int}} := \{1, \dots, d-1\}^3$ ($|V_{\mathrm{int}}| = (d-1)^3$), let $E_{\mathrm{int}}$ be the edges with at least one endpoint in $V_{\mathrm{int}}$ ($|E_{\mathrm{int}}| = 3d(d-1)^2$), and let $M := |E_{\mathrm{int}}| - |V_{\mathrm{int}}| = (2d+1)(d-1)^2$. For $Y \in \mathbb{R}^k$-valued 1-forms on $E_{\mathrm{int}}$ extended by $0$ on $\partial c$, set $(DY)_p := \Delta_i Y_j - \Delta_j Y_i$, $(\operatorname{div} Y)(x) := \sum_{i=1}^3 (Y_i(x) - Y_i(x - e_i))$ for $x \in V_{\mathrm{int}}$, and $\Sigma := \{Y \in \mathfrak{su}(2)^{E_{\mathrm{int}}} : \operatorname{div} Y = 0 \text{ on } V_{\mathrm{int}}\}$.

### Lemma 2.1 (Exact Interior-Dirichlet and Full-Box Neumann Discrete Gaffney Identities)

1. *(Interior-Dirichlet, `#7221` Lemma 2.1):* For every $d \ge 2$ and every $\mathbb{R}^k$-valued 1-form $Y$ on $E(c)$ vanishing on $\partial c$,
   $$
   \|DY\|_2^2 + \|\operatorname{div} Y\|_{V_{\mathrm{int}}}^2
   = \sum_{i=1}^3 \left(\sum_{j \ne i} \|\Delta_j Y_i\|_2^2 + \|\nabla_i^* Y_i\|_{V_{\mathrm{int}}}^2\right).
   \tag{1a}
   $$
2. *(Full-box Neumann):* For every box $Q = [0, L_1] \times [0, L_2] \times [0, L_3]$ ($L_i \ge 1$) and every $\mathbb{R}^k$-valued 1-form $Y$ on $E(Q)$, define the Neumann divergence at every vertex $x \in V(Q)$ (including $\partial Q$) by
   $$
   (\operatorname{div}_N Y)(x) := \sum_{i:\, x+e_i \in V(Q)} Y_i(x) - \sum_{i:\, x-e_i \in V(Q)} Y_i(x - e_i).
   $$
   Extending each component $Y_i$ by $0$ at longitudinal coordinates $-1$ and $L_i$, we have the exact identity
   $$
   \|DY\|_2^2 + \|\operatorname{div}_N Y\|_{V(Q)}^2
   = \|\nabla_{\mathrm{mixed}, N} Y\|_2^2
   := \sum_{i=1}^3 \left(\sum_{j \ne i} \|\Delta_j Y_i\|_2^2 + \|\nabla_i^* Y_i\|_{V(Q)}^2\right),
   \tag{1b}
   $$
   where each $Y_i$ has Dirichlet boundary conditions in its longitudinal direction $i$ and Neumann boundary conditions in its two transverse directions $j \ne i$.

*Proof.* Identity (1a) is proved verbatim as in `#7221` Lemma 2.1 (and applies componentwise to $\mathbb{R}^k$). For (1b), expand $\|DY\|_2^2 = \sum_{i<j}\sum_{p \in P_{ij}} |\Delta_i Y_j - \Delta_j Y_i|^2$ and $\|\operatorname{div}_N Y\|_{V(Q)}^2 = \sum_i \|\nabla_i^* Y_i\|_{V(Q)}^2 + 2\sum_{i<j} \sum_{x \in V(Q)} \langle \nabla_i^* Y_i(x), \nabla_j^* Y_j(x) \rangle$, where $\nabla_i^* Y_i(x) = \tilde Y_i(x) - \tilde Y_i(x - e_i)$ with $\tilde Y_i = 0$ at $x_i \in \{-1, L_i\}$. Fix any pair $(i, j)$, say $(1, 2)$, and any slice $x_3 = z \in \{0, \dots, L_3\}$. Since $\tilde Y_1(-1, y) = \tilde Y_1(L_1, y) = 0$ and $\tilde Y_2(x, -1) = \tilde Y_2(x, L_2) = 0$, expanding the four products in
$$
\sum_{x=0}^{L_1 - 1} \sum_{y=0}^{L_2 - 1} \langle Y_2(x+1, y) - Y_2(x, y),\; Y_1(x, y+1) - Y_1(x, y) \rangle
$$
and shifting $x \mapsto x - 1$ or $y \mapsto y - 1$ identifies this sum identically with
$$
\sum_{x=0}^{L_1} \sum_{y=0}^{L_2} \langle \tilde Y_2(x, y) - \tilde Y_2(x, y-1),\; \tilde Y_1(x, y) - \tilde Y_1(x-1, y) \rangle
= \sum_{x=0}^{L_1} \sum_{y=0}^{L_2} \langle \nabla_2^* Y_2(x, y),\; \nabla_1^* Y_1(x, y) \rangle.
$$
By symmetry across all three pairs $(i, j)$, all cross terms cancel with zero boundary remainder, establishing (1b). $\square$

### Lemma 2.2 (Explicit 3D Mixed-BC, Dirichlet, Neumann, and Zero-Mean Sobolev Inequalities)

Set the exact rational constants
$$
C_{\mathrm{Sob}} := \frac{8}{5}, \qquad
C_{\mathrm{Sob}, D} := \frac{6}{5} > \frac{2}{\sqrt{3}}, \qquad
C_{\mathrm{Sob}, N} := \frac{11}{5}, \qquad
C_{\mathrm{Sob}, 0} := \frac{22}{5}.
$$
1. *(Interior-Dirichlet, `#7221` Lemma 2.2):* For every $d \ge 2$ and every $\mathbb{R}^k$-valued 1-form $Y$ vanishing on $\partial c$,
   $$
   \|Y\|_\infty \le \|Y\|_6 \le C_{\mathrm{Sob}} \big(\|DY\|_2^2 + \|\operatorname{div} Y\|_{V_{\mathrm{int}}}^2\big)^{1/2},
   $$
   and for $Q := (D^* D)|_\Sigma$ and $-\Delta_D := \nabla^*\nabla$ on $H^1_0(V_{\mathrm{int}})$,
   $$
   (Q^{-1})_{ee} \le C_{\mathrm{Sob}}^2 = \frac{64}{25} \quad (\forall e \in E_{\mathrm{int}}),
   \qquad
   (-\Delta_D)^{-1}(x, x) \le C_{\mathrm{Sob}, D}^2 \le \frac{64}{25} \quad (\forall x \in V_{\mathrm{int}}).
   \tag{2a}
   $$
   Also $\|u\|_\infty \le \|u\|_6 \le C_{\mathrm{Sob}, D}\|\nabla u\|_2$ for every $\mathbb{R}^k$-valued vertex field $u$ on $c$ vanishing on $\partial c$, and $\|\tilde Y\|_2 \le \frac{d}{2}\|D\tilde Y\|_2$ for every $\tilde Y \in \Sigma$.
2. *(Full-box Neumann 1-forms):* For every box $Q$ with $L_i \ge 1$ and aspect ratio at most $2$, and every $\mathbb{R}^k$-valued 1-form $Y$ on $E(Q)$,
   $$
   \|Y\|_\infty \le \|Y\|_6 \le C_{\mathrm{Sob}, N} \big(\|DY\|_2^2 + \|\operatorname{div}_N Y\|_{V(Q)}^2\big)^{1/2}.
   \tag{2b}
   $$
3. *(Full-box zero-mean vertex fields):* For every box $Q$ with $L_i \ge 1$ and aspect ratio at most $2$, and every $\mathbb{R}^k$-valued vertex field $u$ on $V(Q)$ with mean $\bar u := |V(Q)|^{-1}\sum_{x \in V(Q)} u(x)$,
   $$
   \|u - \bar u\|_\infty \le \|u - \bar u\|_6 \le C_{\mathrm{Sob}, 0} \|\nabla u\|_{E(Q)}.
   \tag{2c}
   $$

*Proof.* Part 1 is proved in `#7221` Lemma 2.2 (with $\frac{256}{21} < (8/5)^6$ and $\frac{64}{27} < (6/5)^6$; Minkowski's inequality $\ell^6(\ell^2) \le \ell^2(\ell^6)$ preserves the exact constant for $\mathbb{R}^k$-valued fields).

For Part 2, take a scalar component $u = Y_1$ on $\{0, \dots, L_1 - 1\} \times \{0, \dots, L_2\} \times \{0, \dots, L_3\}$ with $u(-1, \cdot) = u(L_1, \cdot) = 0$. Write $a = \|\Delta_1 u\|_2$, $b = \|\Delta_2 u\|_2$, $c = \|\Delta_3 u\|_2$, $E = a^2 + b^2 + c^2$. Using $|p^4 - q^4| \le 2(|p|^3 + |q|^3)|p - q|$:
- In direction $1$ (Dirichlet): $|u|^4 \le G_1(y, z)$ with $\sum_{y, z} G_1 \le 2\|u\|_6^3 a$.
- In directions $2, 3$ (Neumann): averaging from $y_0 \in \{0, \dots, L_2\}$ and $z_0 \in \{0, \dots, L_3\}$ yields $|u|^4 \le \tilde G_2(x, z)$ and $|u|^4 \le \tilde G_3(x, y)$ with $\sum \tilde G_2 \le \frac{1}{L_2 + 1}\|u\|_4^4 + 4\|u\|_6^3 b$ and $\sum \tilde G_3 \le \frac{1}{L_3 + 1}\|u\|_4^4 + 4\|u\|_6^3 c$.
- By 1D Dirichlet Poincaré in direction $1$, $\|u\|_2 \le \frac{L_1 + 1}{2} a$. Since $L_1 \le 2 L_j$ implies $\frac{L_1 + 1}{2(L_j + 1)} \le 1$, Hölder gives $\frac{1}{L_j + 1}\|u\|_4^4 \le \frac{1}{L_j + 1}\|u\|_6^3 \|u\|_2 \le \|u\|_6^3 a$ for $j = 2, 3$.

Applying Loomis–Whitney to $|u|^6 \le G_1^{1/2} \tilde G_2^{1/2} \tilde G_3^{1/2}$ yields $\|u\|_6^{3/2} \le \sqrt{2a(4b+a)(4c+a)}$, i.e. $\|u\|_6^6 \le 4 a^2 (4b+a)^2 (4c+a)^2$. With $x = a^2, y = b^2, z = c^2$, Cauchy–Schwarz at weight $t = 7/8$ gives $(4b + a)^2 \le \left(\frac{16}{7/8} + \frac{1}{1/8}\right)(\frac{7}{8}y + \frac{1}{8}x) = \frac{23}{7}(7y + x)$, and similarly for $(4c + a)^2$. By 3-term AM–GM on $(5x,\, 7y+x,\, 7z+x)$ (whose sum is $7(x+y+z) = 7E$),
$$
\|u\|_6^6 \le \frac{4}{5}\left(\frac{23}{7}\right)^{\!2} (5x)(7y+x)(7z+x)
\le \frac{4}{5}\left(\frac{23}{7}\right)^{\!2}\left(\frac{7E}{3}\right)^{\!3}
= \frac{14812}{135}\, E^3 < \left(\frac{11}{5}\right)^{\!6} E^3.
$$
Minkowski over the three axes and $\mathbb{R}^k$ components plus (1b) gives (2b).

For Part 3, first prove the sharp 1D discrete Neumann Poincaré inequality on $\{0, \dots, L\}$: for any $f : \{0, \dots, L\} \to \mathbb{R}$ with mean $\bar f$,
$$
\sum_{i=0}^L (f_i - \bar f)^2 = \frac{1}{L+1}\sum_{0 \le i < j \le L} (f_i - f_j)^2
\le \frac{1}{L+1}\sum_{k=0}^{L-1} (\Delta f_k)^2 \sum_{i=0}^k \sum_{j=k+1}^L (j - i).
$$
Since $\sum_{i=0}^k \sum_{j=k+1}^L (j - i) = \frac{1}{2}(k+1)(L-k)(L+1) \le \frac{1}{8}(L+1)^3$, we get $\|f - \bar f\|_2^2 \le \frac{(L+1)^2}{8}\|\Delta f\|_2^2$ (sharp at $L = 1$). Applying Pythagoras and Jensen sequentially along axes $1, 2, 3$ yields, for $v = u - \bar u$ on $Q$,
$$
\|v\|_2^2 \le \frac{1}{8}\sum_{i=1}^3 (L_i + 1)^2 \|\Delta_i u\|_2^2 \le \frac{(L_{\max} + 1)^2}{8} \|\nabla u\|_2^2.
$$
Since $L_{\max} \le 2 L_j$ implies $\frac{L_{\max} + 1}{2\sqrt{2}(L_j + 1)} \le \frac{1}{\sqrt{2}} < 1$, we obtain $\frac{1}{L_j + 1}\|v\|_4^4 \le \|v\|_6^3 \sqrt{E}$ for all $j = 1, 2, 3$ (where $E = \|\nabla u\|_2^2$). All three Neumann face bounds give $\sum \tilde G_j \le \|v\|_6^3(4\|\Delta_j u\|_2 + \sqrt{E})$. Loomis–Whitney gives $\|v\|_6^6 \le 4\prod_{j=1}^3 (4\|\Delta_j u\|_2 + \sqrt{E})^2$. Cauchy–Schwarz at weight $t = 4/5$ yields $(4\|\Delta_j u\|_2 + \sqrt{E})^2 \le 5(4\|\Delta_j u\|_2^2 + E)$, and 3-term AM–GM gives
$$
\|v\|_6^6 \le 4 \cdot 5^3 \left(\frac{4E + 3E}{3}\right)^{\!3} = \frac{171500}{27}\, E^3 < \left(\frac{22}{5}\right)^{\!6} E^3.
$$
Minkowski over $\mathbb{R}^k$ gives (2c). $\square$

### Lemma 2.3 (Discrete 3D Morrey Inequality at $p = 6$)

Set $C_M := 120$. For every box $Q = [0, L_1] \times [0, L_2] \times [0, L_3]$ with $L_i \ge 1$ and aspect ratio at most $4$, and every $\mathbb{R}^k$-valued vertex field $u$ on $V(Q)$ with mean $\bar u$,
$$
\|u - \bar u\|_{\ell^\infty(V(Q))} \;\le\; C_M\, L_{\max}^{1/2}\, \|\nabla u\|_{\ell^6(E(Q))}.
\tag{2d}
$$

*Proof.* Fix any $x \in V(Q)$ and let $K := \lceil \log_2 L_{\max} \rceil$. For $k = 0, \dots, K$, set $l_{k, i} := \min(L_i, \lceil 2^{-k} L_i \rceil)$ (so $l_{0, i} = L_i$ and $l_{K, i} = 0$ if $L_i \le 2^{K-1}$, or set $l_{K, i} = 0$ explicitly). Choose nested sub-boxes $Q = Q_0 \supset Q_1 \supset \dots \supset Q_K = \{x\}$ with side lengths $l_{k, i}$ containing $x$. Write $|Q_k|_i := l_{k, i} + 1$; then $|Q_k|_i \le 2|Q_{k+1}|_i$ for all $k, i$, and $\max_i |Q_k|_i \le 5 \min_i |Q_k|_i$ (since $L_{\max} \le 4 L_{\min}$).

For any $y \in Q_{k+1}$ and $z \in Q_k$, join $y$ to $z$ by the 3-segment axis-aligned path $y \to (z_1, y_2, y_3) \to (z_1, z_2, y_3) \to z$ inside $Q_k$. Averaging $|u(y) - u(z)|$ over $(y, z) \in Q_{k+1} \times Q_k$, each $x_1$-edge $e \in E_1(Q_k)$ is traversed by at most $|Q_{k+1}|_1 |Q_k|_1 \cdot |Q_k|_2 |Q_k|_3$ pairs (since $y_2, y_3 \in Q_{k+1}$ are fixed by $e$ while $y_1 \in Q_{k+1}$ and $z \in Q_k$ are free), so its weight is at most $(|Q_{k+1}|_2 |Q_{k+1}|_3)^{-1}$. Since $|E_1(Q_k)| = l_{k, 1}|Q_k|_2 |Q_k|_3$, Hölder ($p = 6, p' = 6/5$) gives the $x_1$-segment contribution at most
$$
\frac{(l_{k,1} |Q_k|_2 |Q_k|_3)^{5/6}}{|Q_{k+1}|_2 |Q_{k+1}|_3}\,\|\nabla u\|_6
\le 4\, l_{k,1}^{5/6}\, (|Q_k|_2 |Q_k|_3)^{-1/6}\,\|\nabla u\|_6
\le 4 \cdot 5^{1/3}\, l_{k,1}^{1/2}\,\|\nabla u\|_6,
$$
and identically for the $x_2$- and $x_3$-segments (note the $x_2$-segment fixes $z_1 \in Q_k, y_3 \in Q_{k+1}$ and the $x_3$-segment fixes $z_1, z_2 \in Q_k$, each yielding weight $\le (|Q_{k+1}|_a |Q_{k+1}|_b)^{-1}$). Using $5^{1/3} < 2$ and $l_{k, i} \le 2 \cdot 2^{-k} L_{\max}$ (for $k \le K - 1$), summing over all three segments and $k = 0, \dots, K - 1$ gives
$$
|u(x) - \bar u| \le \sum_{k=0}^{K-1} |u_{Q_{k+1}} - u_{Q_k}|
\le 24\sqrt{2}\, L_{\max}^{1/2} \sum_{k=0}^{\infty} 2^{-k/2}\,\|\nabla u\|_6
= (48\sqrt{2} + 48)\, L_{\max}^{1/2}\,\|\nabla u\|_6
< 120\, L_{\max}^{1/2}\,\|\nabla u\|_6.
$$
This completes the proof. $\square$

---

## 3. Surface-Order Cell Comparison at $\beta \ge A d^4$

Fix a pinned cell $c = [0, d]^3$ with $d \ge 2$, half-surface-weighted energy $E_c(U) := \sum_{p \subset c} w_p d_p(U)$ ($w_p = 1/2$ on $\partial c$, $w_p = 1$ elsewhere), minimizer $U^0$ with $m := \min_{\partial c\text{ fixed}} E_c(U) = E_c(U^0)$, and Gaussian reference integral
$$
G = G_{\beta, d} := (2\pi^2)^{-M} \det(-\Delta_D)^{1/2} \int_{\Sigma} e^{-\frac{\beta}{2}\|D\tilde Y\|_2^2}\, d\tilde Y,
$$
which is boundary-independent and coincides identically with the forest-gauge Gaussian integral of `#6645` (so $(c_G \beta^{-3/2})^M \le G \le (C_G \beta^{-3/2})^M$). Note that $\sum_{p \subset c} d_p(V) \le 2 E_c(V)$ for every configuration $V$ on $c$.

### Proposition 3.1 (Cell Comparison with Weighted Fluctuations at $\beta \ge A d^4$)

There exist absolute constants $d_0, A, C, c, c_0 > 0$ such that for all $d \ge d_0$, $\beta \ge A d^4$, $\beta \ge e^2$, $\beta(1 - 1/d) \le \gamma \le \beta$, and any nonnegative weights $\{w_e\}_{e \in E_{\mathrm{int}}}$ supported on links transverse to a chosen axis $z$ with $\lambda \ge 0$ satisfying
$$
\frac{\lambda\, d^2 \max_e w_e}{\beta} \le c_0,
$$
there exists a measurable boundary-fixing vertex gauge $g_c(U) \in SU(2)^{V_{\mathrm{int}}}$ ($g_c = 1$ on $\partial c$) such that
$$
G\, e^{-C d^2 - C\beta m} \;\le\; Z_c(\beta),
\qquad
\int \exp\!\left(-\gamma E_c(U) + \lambda \sum_{e \in E_{\mathrm{int}}} w_e |U_e^{g_c(U)} - U_e^0|^2\right) dU
\;\le\;
G\, \exp\!\left(C d^2 - c\beta m + \frac{5 C_{\mathrm{Sob}}^2 \lambda}{\beta} \sum_{e \in E_{\mathrm{int}}} w_e\right).
\tag{3}
$$

*Note on the Hessian identity:* For pure imaginary $\alpha, \beta \in \mathfrak{su}(2)$ and unit quaternion $W = s + y$ ($s = \sqrt{1 - |y|^2}$), exact quaternion expansion yields
$$
\frac{d^2}{dt^2}\Big|_{t=0} \big(1 - \operatorname{sc}(e^{t\alpha} W e^{-t\beta})\big)
= s|\alpha - \beta|^2 - 2\det(\alpha - \beta, y, \beta).
\tag{4}
$$
(This corrects the factor-of-2 typographical slip in `#7221` eq. (7); the exact identity (4) is certified in `verify.py`.)

### Step 1 (Large-field and large-$m$ regimes)

Fix $\tau := A_0 d^3 / \beta$ for a sufficiently large absolute $A_0$, then take $A$ sufficiently large (depending only on $A_0$ and the explicit absolute constants of Section 2 and below) so that $d\tau = A_0 d^4/\beta \le A_0/A \ll 1$ and $d^{1/2}\sqrt{\tau} = \sqrt{A_0}\, d^2\beta^{-1/2} \le \sqrt{A_0/A} \ll 1$. Whenever $E_c(U) > \tau$ or $m > \tau$, define $g_c(U)$ to be the vertical forest gauge of `#6645` (with forest axis $z$), which obeys $\sum_{e \perp z} |U_e^{g_c} - U_e^0|^2 \le C d^2 E_c(U)$ unconditionally. Under $\frac{\lambda d^2 \max w_e}{\beta} \le c_0$ (with $c_0$ small), the weighted term is at most $\frac{\gamma}{4} E_c(U)$, so the large-field integral $E_c > \tau$ is bounded by $e^{-\gamma(m+\tau)/4} Z_c(\gamma/2) \le G e^{C d^2 - c\beta m}$ and the $m > \tau$ lower bound follows identically to `#6645` and `#7221`.

Henceforth assume $E_c(U) \le \tau$ and $m \le \tau$.

### Step 2a (Lemma 3.2: Discrete 3D Uhlenbeck Neumann-Coulomb Gauge)

**Lemma 3.2.** *Set $C_0 := 3 C_{\mathrm{Sob}, N} = \frac{33}{5}$ and $B_N := 6 C_{\mathrm{Sob}, N} = \frac{66}{5}$. For $A$ sufficiently large (depending only on $A_0$ and absolute constants), every box $Q \subset c$ of aspect ratio at most $2$ with $L_i \ge 1$ and every $SU(2)$ field $V$ on $E(Q)$ with $E(Q) := \sum_{p \subset Q} d_p(V) \le 2\tau$ admits a unique vertex gauge $g_Q \in SU(2)^{V(Q)}$ with $g_Q(x_0) = 1$ (at the lexicographically smallest vertex $x_0$ of $Q$) such that $W_e = (g_Q \cdot V)_e = s_e + Y_e$ satisfies $\operatorname{sc}(W_e) > 0$, $\operatorname{div}_N Y = 0$ on $V(Q)$, and $\|Y\|_{\ell^6(E(Q))} \le B_N\sqrt{E(Q)}$. Moreover, it satisfies the sharper bound $\|Y\|_{\ell^6(E(Q))} \le 2 C_{\mathrm{Sob}, N}\sqrt{E(Q)}$, $\|W - 1\|_{\ell^6(E(Q))} \le C_0\sqrt{E(Q)}$, and $\|W - 1\|_{\ell^3(E(Q))} \le C_0' d^{1/2}\sqrt{E(Q)} \ll 1$, and depends continuously on $V$.*

*Proof.* First observe that if $E(Q) = 0$, $V$ is flat on the simply connected box $Q$, so $g_Q \cdot V \equiv 1$ uniquely with $Y \equiv 0$. Assume $E(Q) > 0$.

*Uniqueness:* Suppose $g_1, g_2$ both satisfy the conditions with $g_i(x_0) = 1$ and $W^{(i)} = s^{(i)} + Y^{(i)}$. On every edge $e = (x, y) \in E(Q)$, $h := g_2 g_1^{-1}$ obeys $|h_x - h_y| \le |W^{(1)}_e - 1| + |W^{(2)}_e - 1|$, hence $\|\nabla h\|_6 \le 2\sqrt{2} B_N\sqrt{E(Q)}$. By Lemma 2.3 (aspect ratio $\le 2 \le 4$), $\|h - \bar h\|_\infty \le C_M d^{1/2}\|\nabla h\|_6 \le C\sqrt{A_0/A} \ll 1/8$. Since $|h_x| = 1$, $c_0 := \bar h / |\bar h| \in SU(2)$ satisfies $\|c_0^{-1} h - 1\|_\infty \le 2\|h - \bar h\|_\infty \ll 1/4$. In fact, the map $F(c) := \sum_{x \in V(Q)} \log(c h_x) \in \mathfrak{su}(2)$ has $dF = |V(Q)|(I_3 + O(\|h - \bar h\|_\infty)) > 0$ on $B_{1/4}(c_0^{-1})$, yielding a unique $c_* \in SU(2)$ such that $\tilde h := c_* h$ satisfies $\|\tilde h - 1\|_\infty \ll 1/4$ and $\theta := \log \tilde h$ has **exact zero mean** $\bar\theta = 0$ on $V(Q)$, with $\|\nabla\theta\|_6 \le 2\|\nabla h\|_6$ (since $\log$ is $2$-Lipschitz on $B_{1/4}(1)$). Along the geodesic $g(r) := e^{r\theta} g_1$ ($r \in [0, 1]$), $W(r)_e = e^{r\theta_x} W^{(1)}_e e^{-r\theta_y}$ satisfies $|W(r)_e - 1| \le |W^{(1)}_e - 1| + |\theta_x - \theta_y|$ (by Duhamel, $|e^u - e^v| \le |u - v|$ globally on $\mathfrak{su}(2)$), so $\|W(r) - 1\|_\infty \ll 1/4$ ($\min s(r)_e \ge 3/4$) and $\|Y(r)\|_3 \le (3(d+1)^3)^{1/6}\|W(r) - 1\|_6 \le C d^{1/2}\sqrt{\tau} \ll c_1$. Summing (4) over $E(Q)$ (with $\alpha = \theta_x, \beta = \theta_y$), applying Hölder ($\frac{1}{2} + \frac{1}{3} + \frac{1}{6} = 1$), and applying Lemma 2.2(3) ($\|\theta\|_6 \le C_{\mathrm{Sob}, 0}\|\nabla\theta\|_2$ since $\bar\theta = 0$) gives
$$
\frac{d^2}{dr^2}\mathcal{F}_N(g(r); V)
\ge \left(\frac{3}{4} - 2 \cdot 6^{1/6} C_{\mathrm{Sob}, 0}\|Y(r)\|_3\right)\|\nabla\theta\|_2^2
\ge \frac{1}{2}\|\nabla\theta\|_2^2,
\tag{5}
$$
where $\mathcal{F}_N(g; V) := \sum_{e \in E(Q)} (1 - \operatorname{sc}(g \cdot V)_e)$. Because both $g_1 = g(0)$ and $c_* g_2 = g(1)$ are critical points of $\mathcal{F}_N(\cdot; V)$, integrating (5) forces $\nabla\theta \equiv 0$, hence $\theta \equiv 0$, hence $g_2 = c_*^{-1} g_1$; evaluating at $x_0$ gives $c_* = 1$ and $g_1 = g_2$.

*Existence via dyadic longest-axis splitting and continuity re-projection:* We perform strong induction on the side-length sum $S(Q) := L_1 + L_2 + L_3 \ge 3$ (over all boxes $Q \subset c$ with $L_i \ge 1$ and aspect ratio $L_{\max} \le 2 L_{\min}$). For any field $V$ and any preliminary gauge $g_{\mathrm{pre}}$ with $A_{\mathrm{pre}} := \log(g_{\mathrm{pre}} \cdot V)$ obeying $\|A_{\mathrm{pre}}\|_6 \le 2 K_0\sqrt{E(Q)}$ (where $K_0 := 5 C_0 + 32 C_M C_0$ is an absolute constant), define the path $V_Q(t) := e^{t A_{\mathrm{pre}}}$ ($t \in [0, 1]$) connecting $V_Q(0) = 1$ to $V_Q(1) = g_{\mathrm{pre}} \cdot V$. On each plaquette $p \subset Q$, $f(t) = e^{t A_1} e^{t A_2} e^{-t A_3} e^{-t A_4}$ satisfies $|f''(s)| \le (\sum_{k=1}^4 |A_k|)^2 \le 4\sum_{k=1}^4 |A_k|^2$; using the Dirichlet Green's kernel $K(t, s) = \min(t(1-s), s(1-t))$ ($\int_0^1 K = \frac{1}{2}t(1-t) \le \frac{1}{8}$), we get $|f(t) - 1| \le t|f(1) - 1| + \frac{1}{2}\sum_{k=1}^4 |A_k|^2$, hence $d_p(V_Q(t)) \le 2 d_p(V) + \sum_{k=1}^4 |A_k|^4$. Summing over $p \subset Q$ (each edge lies in at most $4$ plaquettes) and applying Hölder ($\|A_{\mathrm{pre}}\|_4^4 \le \|A_{\mathrm{pre}}\|_3^2 \|A_{\mathrm{pre}}\|_6^2$) yields
$$
E(V_Q(t)) \le 2 E(Q) + 4\|A_{\mathrm{pre}}\|_4^4
\le 2 E(Q) + 4\|A_{\mathrm{pre}}\|_3^2 \|A_{\mathrm{pre}}\|_6^2
\le 3 E(Q) \qquad (\forall t \in [0, 1]),
\tag{6}
$$
since $\|A_{\mathrm{pre}}\|_3^2 \|A_{\mathrm{pre}}\|_6^2 \le C K_0^4 (d E(Q)) E(Q) \le 2 C K_0^4 (d\tau) E(Q) \le \frac{1}{4} E(Q)$ for $A$ large. Define
$$
I := \big\{t \in [0, 1] : \exists g(t) \in SU(2)^{V(Q)},\; g(t)(x_0) = 1,\; \operatorname{sc}(W(t)_e) > 0,\; \operatorname{div}_N Y(t) = 0,\; \|Y(t)\|_6 \le B_N\sqrt{E(Q)}\big\}.
$$
At any $t \in I$, $\|Y(t)\|_\infty \le \|Y(t)\|_6 \ll 1/16$ ($\min s(t)_e \ge 3/4$) and $\|Y(t)\|_3 \le C B_N d^{1/2}\sqrt{\tau} \ll c_1$. Expanding $W_1 W_2 - W_4 W_3$ with $W_k = s_k + Y_k$ and $|s_k - 1| \le |Y_k|^2$ gives $|(DY)_p| \le |W_p - 1| + \frac{3}{2}\sum_{e \in \partial p} |Y_e|^2$, so $\|DY\|_2 \le \sqrt{2 E(V_Q(t))} + 6\|Y\|_4^2 \le \sqrt{6 E(Q)} + 6\|Y\|_3 \|Y\|_6$. By Lemma 2.2(2) and $\operatorname{div}_N Y = 0$,
$$
\|Y(t)\|_6 \le C_{\mathrm{Sob}, N}\big(\sqrt{6 E(Q)} + 6\|Y(t)\|_3 \|Y(t)\|_6\big)
\le \frac{1}{2} B_N\sqrt{E(Q)}
$$
(since $\sqrt{6} < 2.45 < 3 = B_N/(2 C_{\mathrm{Sob}, N})$ and $6 C_{\mathrm{Sob}, N}\|Y(t)\|_3 \ll 1/2$). Moreover, for any nonzero $\theta \in \mathfrak{su}(2)^{V(Q)}$ with $\theta(x_0) = 0$, $\operatorname{div}_N Y(t) = 0$ implies $\sum_{e=(x,y)} \det(\theta_x - \theta_y, Y_e, \bar\theta) = -\langle \bar\theta, \sum_x \theta_x \times (\operatorname{div}_N Y(t))(x)\rangle = 0$ identically, so replacing $\theta_y$ by $\theta_y - \bar\theta$ gives $\operatorname{Hess}\mathcal{F}_N(W(t))[\theta, \theta] \ge \frac{1}{2}\|\nabla\theta\|_2^2 > 0$. Thus $I$ is nonempty ($0 \in I$), open by the Implicit Function Theorem, and closed by compactness, so $I = [0, 1]$. At $t = 1$, $E(V_Q(1)) = E(Q)$ upgrades the bound to $\|Y(1)\|_6 \le 2 C_{\mathrm{Sob}, N}\sqrt{E(Q)}$ and $\|W(1) - 1\|_6 \le \sqrt{2}\|Y(1)\|_6 < C_0\sqrt{E(Q)}$ — restoring the **exact** uniform constant $C_0$ with zero growth in recursion depth.

- *Base case ($L_{\max} \le 8$, covering all admissible boxes with $S(Q) \le 18$):* Note that if $L_{\max} \ge 9$ and $L_{\max} \le 2 L_{\min}$, integrality forces $L_{\min} \ge 5$ and hence $S(Q) = L_1 + L_2 + L_3 \ge 9 + 5 + 5 = 19$. Thus every admissible box with $S(Q) \le 18$ (and in fact every box with $L_{\max} \le 8$) is straightened via the slice/tree gauge $g_0$ of `#6645` (`1-cell.md`, eq. (3)); since $L_{\max} \le 8$, $\|g_0 \cdot V - 1\|_6 \le C_{\mathrm{base}}\sqrt{E(Q)} \le K_0\sqrt{E(Q)}$ (enlarging $K_0$ if needed, independent of $d, \beta, \tau$), and the re-projection above yields $g_Q$.
- *Induction step ($L_{\max} \ge 9$, hence $S(Q) \ge 19$):* Assume the lemma holds for every box $Q' \subset c$ with $L'_i \ge 1$, aspect ratio at most $2$, and $S(Q') < S(Q)$. Pick any axis achieving $a := L_{\max}$; without loss of generality assume $L_1 = a \ge 9$ (even when two or three sides tie at $a$, such as the cube $c = [0, d]^3$). Set $m_1 := \lceil 5a/8 \rceil$ and $m_2 := \lfloor 3a/8 \rfloor$ (so $a - m_2 = m_1$), splitting $Q$ into $Q_- := [0, m_1] \times [0, L_2] \times [0, L_3]$ and $Q_+ := [m_2, a] \times [0, L_2] \times [0, L_3]$. Since $a \ge 9$, we have $6 \le m_1 < a$ (as $8 m_1 \le 5a + 7 < 8a$ for all $a \ge 3$, so $a - m_1 = m_2 \ge 3$) and $L_2, L_3 \ge \lceil a/2 \rceil \ge 5$. Hence both sub-boxes $Q_\pm$ have all sides $\ge 1$, satisfy
  $$
  S(Q_\pm) = m_1 + L_2 + L_3 < a + L_2 + L_3 = S(Q)
  $$
  strictly (including when $L_2 = a$ or $L_3 = a$, where $L_{\max}(Q_\pm) = a$ fails to decrease), and retain aspect ratio at most $2$ (since $\max(m_1, L_2, L_3) \le a$ and $\min(m_1, L_2, L_3) \ge \min(5a/8, a/2) = a/2$, so $L_{\max}(Q_\pm)/L_{\min}(Q_\pm) \le 2$). Their overlap $\Omega := Q_- \cap Q_+ = [m_2, m_1] \times [0, L_2] \times [0, L_3]$ has thickness $t := m_1 - m_2 \in [a/4, a/4 + 7/4] \subset [a/4, a/4 + 2]$ (hence $t \ge 3$ and $t < a/2 \le L_2, L_3 \le a \le 4t$, so $\Omega$ has aspect ratio $\le 4$ and $L_{\max}(\Omega) = \max(L_2, L_3) \le a$). Apply the induction hypothesis to $Q_\pm$ (both have $S(Q_\pm) < S(Q)$) to get $g_\pm$ on $Q_\pm$ with $\|g_\pm \cdot V - 1\|_{\ell^6(Q_\pm)} \le C_0\sqrt{E(Q_\pm)} \le C_0\sqrt{E(Q)}$. On $\Omega$, $h := g_+ g_-^{-1}$ satisfies $\|\nabla h\|_{\ell^6(\Omega)} \le 2 C_0\sqrt{E(Q)}$. By Lemma 2.3 on $\Omega$, $\|h - \bar h\|_{\ell^\infty(\Omega)} \le 2 C_M C_0 a^{1/2}\sqrt{E(Q)} \ll 1/8$. Replacing $g_+$ by $c_0^{-1} g_+$ on $Q_+$ ($c_0 = \bar h / |\bar h|$, leaving $g_+ \cdot V$ unchanged) gives $\|h - 1\|_{\ell^\infty(\Omega)} \le 4 C_M C_0 a^{1/2}\sqrt{E(Q)} \ll 1/4$, so $\psi := \log h$ is well-defined on $\Omega$ with $|\psi| \le 8 C_M C_0 a^{1/2}\sqrt{E(Q)}$ and $|\psi_x - \psi_y| \le 2|h_x - h_y|$. Define the linear ramp $\chi(x_1) := (x_1 - m_2)/(m_1 - m_2) \in [0, 1]$ ($|\Delta\chi| = 1/t \le 4/a$) and set $g_{\mathrm{pre}} := g_-$ on $Q_- \setminus \Omega$, $e^{\chi\psi} g_-$ on $\Omega$, and $g_+$ on $Q_+ \setminus \Omega$. Every edge outside $\Omega$ matches $g_-$ or $g_+$ identically (including edges entering $\Omega$ at $x_1 = m_2$ and $x_1 = m_1$). On every edge $e = (x, y) \subset \Omega$, Duhamel's bound $|e^u - e^v| \le |u - v|$ gives
  $$
  |(g_{\mathrm{pre}} \cdot V)_e - 1| \le |(g_- \cdot V)_e - 1| + |\psi_x - \psi_y| + |\chi_x - \chi_y|\,|\psi_y|
  \le 3|(g_- \cdot V)_e - 1| + 2|(g_+ \cdot V)_e - 1| + \frac{4}{a}|\psi_y|\mathbf{1}_{\Delta\chi_e \ne 0}.
  $$
  Since at most $t(L_2 + 1)(L_3 + 1) \le \big(\frac{a}{4} + \frac{7}{4}\big)(a + 1)^2 \le \frac{400}{729} a^3 < a^3$ longitudinal edges have $\Delta\chi_e \ne 0$, the ramp term has $\ell^6$ norm at most $\frac{4}{a} a^{1/2} \cdot 8 C_M C_0 a^{1/2}\sqrt{E(Q)} = 32 C_M C_0\sqrt{E(Q)}$. Taking $K_0 := 5 C_0 + 32 C_M C_0$, we obtain $\|g_{\mathrm{pre}} \cdot V - 1\|_{\ell^6(Q)} \le K_0\sqrt{E(Q)}$, and the re-projection above yields $g_Q$. Continuity in $V$ follows from the Implicit Function Theorem and uniqueness. $\square$

### Step 2b (Lemma 3.3: Quaternion Harmonic Extension and Boundary-Fixing Gauge)

Apply Lemma 3.2 to $Q = c$ for $U^0$ and for $U$ (both satisfy $\sum_{p \subset c} d_p \le 2\tau$). First apply the common gauge $g_{\mathrm{ref}} := g_c^{\mathrm{Neu}}(U^0)$ to both $U^0$ and $U$ simultaneously (preserving $U|_{\partial c} = U^0|_{\partial c}$). Thus
$$
\|U^0 - 1\|_6 \le C_0\sqrt{2m}, \qquad
\|U^0 - 1\|_3 \le C_0' d^{1/2}\sqrt{m} \le C_0'\sqrt{A_0/A} \ll 1.
\tag{7}
$$
Next let $g_{\mathrm{free}} := g_c^{\mathrm{Neu}}(U)$ and $U_1 := g_{\mathrm{free}} \cdot U$, so $\|U_1 - 1\|_6 \le C_0\sqrt{2\tau}$ and $\|U_1 - 1\|_3 \le C_0' d^{1/2}\sqrt{\tau} \ll 1$.

**Lemma 3.3.** *For $A$ sufficiently large, there exists a measurable boundary-fixing vertex gauge $g_{\mathrm{init}} \in SU(2)^{V_{\mathrm{int}}}$ ($g_{\mathrm{init}}|_{\partial c} = 1$) such that $\|g_{\mathrm{init}} \cdot U - U^0\|_6 \le 32\sqrt{2}\, C_{\mathrm{Sob}}\sqrt{\tau}$ and $\|g_{\mathrm{init}} \cdot U - U^0\|_3 \le C_2 d^{1/2}\sqrt{\tau} \ll 1$.*

*Proof.* On $\partial c$, since $U_e = U^0_e$, the boundary quaternion field $h := g_{\mathrm{free}}^{-1}|_{\partial c} \in SU(2)^{\partial c}$ satisfies $h_x U_{1, e} h_y^{-1} = U^0_e$, i.e., $h_x U_{1, e} - U^0_e h_y = 0$ for every edge $e = (x, y) \subset \partial c$. Let $H : V(c) \to \mathbb{H}$ be the unique minimizer of the strictly convex quadratic functional
$$
\mathcal{Q}(H) := \sum_{e=(x,y) \in E_{\mathrm{int}}} |H_x U_{1, e} - U^0_e H_y|^2
\qquad \text{subject to } H|_{\partial c} = h.
$$
Set $G_e := H_x U_{1, e} - U^0_e H_y \in \mathbb{H}$ for every $e \in E(c)$; then $G_e \equiv 0$ identically on all of $\partial c$ (zero boundary, edge, or corner error!).
1. *Exact maximum principle:* At every $x \in V_{\mathrm{int}}$, the Euler–Lagrange equation reads $6 H_x = \sum_{y \sim x} U^0_{xy} H_y U_{1, xy}^*$ (with reverse-edge orientation conventions). Since $U^0, U_1 \in SU(2)$ are unit quaternions, $|H_x| \le \frac{1}{6}\sum_{y \sim x} |H_y|$, forcing $\|H\|_{\ell^\infty(V(c))} \le \max_{\partial c} |h| = 1$.
2. *Interior divergence:* The same Euler–Lagrange equation gives $\sum_{y: x\to y} G_{xy} U_{1, xy}^* - \sum_{z: z\to x} (U^0_{zx})^* G_{zx} = 0$, so $|(\operatorname{div} G)(x)| \le \sum_{y: x\to y} |G_{xy}||U_{1, xy} - 1| + \sum_{z: z\to x} |U^0_{zx} - 1||G_{zx}|$. By Hölder ($\frac{1}{2} = \frac{1}{3} + \frac{1}{6}$), $\|\operatorname{div} G\|_{V_{\mathrm{int}}} \le \sqrt{6}(\|U_1 - 1\|_3 + \|U^0 - 1\|_3)\|G\|_6$.
3. *Exact plaquette curl identity:* Around any plaquette $p = (x, y, z, w)$ of $c$, substituting $H_x U_{1, xy} = G_{xy} + U^0_{xy} H_y$ along both paths from $x$ to $z$ and subtracting yields identically
   $$
   H_x(U_{1, xy} U_{1, yz} - U_{1, xw} U_{1, wz}) - (U^0_{xy} U^0_{yz} - U^0_{xw} U^0_{wz}) H_z
   = (G_{xy} U_{1, yz} + U^0_{xy} G_{yz}) - (G_{xw} U_{1, wz} + U^0_{xw} G_{wz}).
   $$
   The right-hand side differs from $(DG)_p$ by $G_{xy}(U_{1, yz} - 1) + (U^0_{xy} - 1)G_{yz} - G_{xw}(U_{1, wz} - 1) - (U^0_{xw} - 1)G_{wz}$, while the left-hand side has norm $\le |U_{1, p} - 1| + |U^0_p - 1|$ (since $\|H\|_\infty \le 1$). Taking $\ell^2$ norms gives
   $$
   \|DG\|_2 \le 2\sqrt{E_c(U)} + 2\sqrt{E_c(U^0)} + 4(\|U_1 - 1\|_3 + \|U^0 - 1\|_3)\|G\|_6.
   $$
4. *Sobolev closure:* Applying Lemma 2.2(1) to the $\mathbb{R}^4$-valued 1-form $G$ (which vanishes identically on $\partial c$) and absorbing the $\|G\|_6$ term (as $\|U_1 - 1\|_3 + \|U^0 - 1\|_3 \ll 1$) yields
   $$
   \|G\|_6 \le 2 C_{\mathrm{Sob}} \cdot 4\sqrt{\tau} = 8 C_{\mathrm{Sob}}\sqrt{\tau}.
   $$
5. *Morrey closeness to constant and radial normalization:* Since $H_x - H_y = G_e + (U^0_e - 1)H_y - H_x(U_{1, e} - 1)$ and $\|H\|_\infty \le 1$, we have $\|\nabla H\|_6 \le \|G\|_6 + \|U^0 - 1\|_6 + \|U_1 - 1\|_6 \le C_3\sqrt{\tau}$. By Lemma 2.3, $\|H - \bar H\|_\infty \le C_M C_3 d^{1/2}\sqrt{\tau} \ll 1/8$. Since $|H_x| = 1$ on $\partial c$, $c_0 := \bar H / |\bar H| \in SU(2)$ satisfies $\|H c_0^{-1} - 1\|_\infty \le 2\|H - \bar H\|_\infty \ll 1/4$, so $|H_x| \ge 3/4$ on all of $V(c)$. Set $\tilde h_x := H_x |H_x|^{-1} \in SU(2)$ and $g_{\mathrm{init}} := \tilde h\, g_{\mathrm{free}}$. On $\partial c$, $\tilde h = h = g_{\mathrm{free}}^{-1}$, so $g_{\mathrm{init}}|_{\partial c} = 1$ identically. On every edge $e = (x, y) \in E(c)$, noting $r_x := |H_x| \in [3/4, 1]$ and $|r_x - r_y| = ||H_x U_{1, e}| - |U^0_e H_y|| \le |G_e|$, we have
   $$
   |(g_{\mathrm{init}} \cdot U)_e - U^0_e|
   = |\tilde h_x U_{1, e} - U^0_e \tilde h_y|
   \le r_x^{-1}|G_e| + r_x^{-1} r_y^{-1}|H_y|\,|r_x - r_y|
   \le \left(\frac{4}{3} + \frac{16}{9}\right)|G_e|
   < 4|G_e|.
   $$
   Thus $\|g_{\mathrm{init}} \cdot U - U^0\|_6 \le 4\|G\|_6 \le 32 C_{\mathrm{Sob}}\sqrt{\tau}$ (well within $32\sqrt{2}\, C_{\mathrm{Sob}}\sqrt{\tau}$), and Hölder gives the $\ell^3$ bound. Uniqueness of $H$ ensures measurability of $g_{\mathrm{init}}$ in $U$. $\square$

### Step 2c (Existence and Uniqueness of Boundary-Fixing Covariant Coulomb Gauge $g_c(U)$ at $\beta \ge A d^4$)

Write $W_e := (g \cdot U)_e (U^0_e)^{-1} = s_e + Y_e$ ($Y_e = \operatorname{Im} W_e \in \mathfrak{su}(2)$, $s_e = \sqrt{1 - |Y_e|^2}$), $\mathcal{F}(g; U) := \sum_{e \in E_{\mathrm{int}}} (1 - \operatorname{sc} W_e)$, $(\operatorname{div}_{U^0} Y)(x) := \sum_{i=1}^3 (Y_i(x) - \operatorname{Ad}(U^0_i(x - e_i))^{-1} Y_i(x - e_i))$ for $x \in V_{\mathrm{int}}$, and $\Sigma_{U^0} := \ker(\operatorname{div}_{U^0})$. Summing (4) with $\alpha = \theta_x$, $\beta = \operatorname{Ad}(U^0_e)\theta_y$ ($\theta|_{\partial c} = 0$), applying Hölder ($\frac{1}{2} = \frac{1}{3} + \frac{1}{6}$), Lemma 2.2(1), and (7) ($\|U^0 - 1\|_3 \ll 1$) yields $\frac{7}{8}\|\nabla\theta\|_2 \le \|\nabla_{U^0}\theta\|_2 \le \frac{9}{8}\|\nabla\theta\|_2$ and
$$
\operatorname{Hess}\mathcal{F}(W)[\theta, \theta]
\ge \left(\frac{3}{4}\left(\frac{7}{8}\right)^2 - \frac{9}{4} \cdot 6^{1/6} C_{\mathrm{Sob}, D}\|Y\|_3\right)\|\nabla\theta\|_2^2
\ge \frac{1}{2}\|\nabla\theta\|_2^2
\tag{8}
$$
whenever $\min_e s_e \ge 3/4$ and $\|Y\|_3 \le c_1$ (since $\frac{3}{4}\cdot\frac{49}{64} = \frac{147}{256} > \frac{1}{2}$).

*Existence:* Set $Y_{\mathrm{init}} := \log((g_{\mathrm{init}} \cdot U)(U^0)^{-1})$ ($Y_{\mathrm{init}}|_{\partial c} = 0$). By Lemma 3.3, $\|Y_{\mathrm{init}}\|_6 \le 64\sqrt{2}\, C_{\mathrm{Sob}}\sqrt{\tau}$ and $\|Y_{\mathrm{init}}\|_3 \le 2 C_2 d^{1/2}\sqrt{\tau} \ll 1$. Define $U(t) := e^{t Y_{\mathrm{init}}} U^0$ ($t \in [0, 1]$), fixing $U(t)|_{\partial c} = U^0|_{\partial c}$. By the exact same Green's kernel Taylor bound as (6) (with $U^0$ included),
$$
E_c(U(t)) \le 3 E_c(U) + 12 E_c(U^0) + 16\|Y_{\mathrm{init}}\|_4^4
\le 15\tau + 16\|Y_{\mathrm{init}}\|_3^2 \|Y_{\mathrm{init}}\|_6^2
\le 16\tau
\qquad (\forall t \in [0, 1]),
\tag{9}
$$
since $\|Y_{\mathrm{init}}\|_3^2 \|Y_{\mathrm{init}}\|_6^2 \le C d\tau^2 \le \frac{1}{16}\tau$ at $\beta \ge A d^4$ (completely eliminating `#7221`'s $d^6/\beta$ blowup!). Running the continuity bootstrap on
$$
I := \big\{t \in [0, 1] : \exists g(t) \in SU(2)^{V_{\mathrm{int}}},\; g(t)|_{\partial c} = 1,\; \operatorname{sc}(W(t)_e) > 0,\; Y(t) \in \Sigma_{U^0},\; \|Y(t)\|_6 \le B\sqrt{\tau}\big\}
$$
with $B := 4 C_{\mathrm{Sob}}(\sqrt{32} + \sqrt{2})$ closes cleanly at $\beta \ge A d^4$:
- $\|\operatorname{div} Y\|_2 \le 6\|U^0 - 1\|_3 \|Y\|_6 \ll \|Y\|_6$, so Lemma 2.2(1) gives $\|Y\|_6 \le \frac{4}{3} C_{\mathrm{Sob}}\|DY\|_2$;
- $\|Y(t)\|_\infty \le \|Y(t)\|_6 \le B\sqrt{\tau} \ll 1/16$ and $\|Y(t)\|_3 \le 2 C_{\mathrm{Sob}} d^{1/2}\|Y(t)\|_6 \le C\sqrt{A_0/A} \ll c_1$;
- $\|DY\|_2 \le (\sqrt{32} + \sqrt{2})\sqrt{\tau} + C(\|U^0 - 1\|_3 + \|Y\|_3)\|Y\|_6$ improves $\|Y(t)\|_6 \le \frac{1}{2} B\sqrt{\tau}$, while (8) guarantees strict invertibility of $\operatorname{Hess}\mathcal{F}(W(t))$.

Hence $I = [0, 1]$, and at $t = 1$ ($E_c(U(1)) = E_c(U) \le \tau$), re-applying the curl/Sobolev bound yields $g_c(U) := g(1) g_{\mathrm{init}}$ with $Y \in \Sigma_{U^0}$, $\|Y\|_6 \le C_1\sqrt{\tau}$, $\|Z\|_2 := \|DY\|_2 \le C_1'\sqrt{\tau}$, and $\|Y\|_3 \le C_1'' d^{1/2}\sqrt{\tau} \ll c_1$.

*Uniqueness:* If $g_1, g_2$ ($g_i|_{\partial c} = 1$) both yield $Y^{(i)} \in \Sigma_{U^0}$ with $\|Y^{(i)}\|_6 \le C_1\sqrt{\tau}$, then $h := g_2 g_1^{-1}$ ($h|_{\partial c} = 1$) obeys $|h_x - h_y| \le |W^{(1)}_e - 1| + |W^{(2)}_e - 1| + 2|U^0_e - 1|$. Thus $\|\nabla h\|_6 \le C\sqrt{\tau}$ and $\|\nabla h\|_3 \le C' d^{1/2}\sqrt{\tau} \ll 1$. By Lemma 2.3 (discrete 3D Morrey at $p = 6$) and $h|_{\partial c} = 1$ (adjusting from $\bar h$ via $x_{\mathrm{bdry}} \in \partial c$: $|1 - \bar h| \le \|h - \bar h\|_\infty$),
$$
\|h - 1\|_\infty \le 2\|h - \bar h\|_\infty \le 2 C_M d^{1/2}\|\nabla h\|_6 \le C'' d^{1/2}\sqrt{\tau} \le C''\sqrt{A_0/A} \ll \frac{1}{4}.
$$
Thus $h = e^\theta$ with $\theta|_{\partial c} = 0$, $\|\theta\|_\infty \ll 1/2$, and $\|\nabla\theta\|_3 \le 2\|\nabla h\|_3 \le 2 C' d^{1/2}\sqrt{\tau}$. Along $g(r) := e^{r\theta} g_1$ ($r \in [0, 1]$), $|W(r)_e - 1| \le |W^{(1)}_e - 1| + |(\nabla\theta)_e| + 2|U^0_e - 1|\,|\theta_y|$ implies $\min s(r)_e \ge 3/4$ and $\|Y(r)\|_3 \le C''' d^{1/2}\sqrt{\tau} \ll c_1$ uniformly on $[0, 1]$. Integrating (8) from $0$ to $1$ forces $\nabla\theta \equiv 0$, hence $\theta \equiv 0$ and $g_1 = g_2$. Uniqueness and the Implicit Function Theorem imply measurability (in fact continuity) of $g_c(U)$ on $\{E_c \le \tau, m \le \tau\}$.

### Step 3 (Exact Faddeev–Popov Jacobian Retaining $\|Y\|_2^2$)

By the exact Jacobian calculation of `#7221` Step 3 (`det_{\mathbb{R}^3}(A_W) = 1/s`, exact identity $\operatorname{tr}_{\mathbb{R}^3}(\operatorname{Ad}(q) - I) = -4|\operatorname{Im}(q)|^2$, and exact skew-symmetry cancellation $\operatorname{Tr}((Y \times \cdot)\Pi_{\Sigma_{U^0}}) = 0$ and $\operatorname{tr}_{\mathbb{R}^3}(Y_e \times \cdot) = 0$), we retain $\|Y\|_2^2$ directly rather than bounding it by $d^2 H^2$:
- Comparing $\det(-\Delta_{D, U^0})$ to $\det(-\Delta_D)$: $\|K_{U^0}\|_{\mathrm{op}} \le C\|U^0 - 1\|_3 \ll 1/4$ (by Hölder $\frac{1}{2} = \frac{1}{3} + \frac{1}{6}$ and Lemma 2.2(1)), $\|K_{U^0}\|_{\mathrm{HS}}^2 \le C\|U^0 - 1\|_2^2 \le C d^2 m$, and $|\operatorname{Tr}(V^* K_{U^0})| \le C\|U^0 - 1\|_2^2 \le C d^2 m$. Hence $|\log\det((-\Delta_D)^{-1}(-\Delta_{D, U^0}))| \le C d^2 m$.
- Comparing $Y$ to $Y = 0$: $\|\mathcal{M}(Y)\|_{\mathrm{op}} \le C\|Y\|_3 \ll 1/4$, $\|\mathcal{M}(Y)\|_{\mathrm{HS}}^2 \le C\|Y\|_2^2$, $|\operatorname{Tr}(\mathcal{M}_2 \Pi_{\Sigma_{U^0}})| \le C\|Y\|_2^2$, and the $U^0 \ne 1$ cross trace on $\operatorname{Im}(\nabla_{U^0})$ is at most $C\|\mathcal{M}_1\|_{\mathrm{HS}}\|K_{U^0}\|_{\mathrm{HS}} \le C\|Y\|_2 \|U^0 - 1\|_2 \le \frac{1}{64}\beta m + \frac{C' d^2}{\beta}\|Y\|_2^2$ (using $\|U^0 - 1\|_2 \le C d\sqrt{m}$ and AM–GM).

Since $\beta \ge A d^4 \gg d^2$, this gives
$$
\left|\log\frac{J_{\mathrm{Coulomb}}(U^0, Y)}{(2\pi^2)^{-M}\det(-\Delta_D)^{1/2}}\right|
\;\le\; C_{\mathrm{FP}}\|Y\|_2^2 + \frac{1}{32}\beta m.
\tag{10}
$$

### Step 4 (Metric-Adapted Nonlinear Hodge Diffeomorphism $\widehat\Phi$ and Gaussian Integration)

Project $Y \in \Sigma_{U^0}$ onto the boundary-independent subspace $\Sigma = \ker(\operatorname{div})$ via $\tilde Y := \Pi_\Sigma Y$. As in `#7221` Step 4, $Y = (I + \mathcal{S}_{U^0})\tilde Y$, where $\mathcal{S}_{U^0} v = \nabla(-\Delta_D)^{-1}\operatorname{div}(M v)$ with $M := \operatorname{Ad}(U^0)^{-1} - I$. Since $\nabla(-\Delta_D)^{-1}\operatorname{div}$ is an orthogonal projection ($\|\cdot\|_{\mathrm{op}} \le 1$) and $D\mathcal{S}_{U^0} \equiv 0$, we have:
- $DY = D\tilde Y =: Z \in \mathrm{Im}(D)$, with $\tilde Y = D^+ Z$ ($D^+ := Q^{-1} D^*$),
- $\|\mathcal{S}_{U^0} D^+\|_{\mathrm{op}} \le \|M D^+\|_{\mathrm{op}} \le 2 C_{\mathrm{Sob}}\|U^0 - 1\|_3 \ll 1/4$,
- $\|\mathcal{S}_{U^0} D^+\|_{\mathrm{HS}}^2 \le \|M D^+\|_{\mathrm{HS}}^2 = \sum_e |M_e|^2 (Q^{-1})_{ee} \le C_{\mathrm{Sob}}^2 \|M\|_2^2 \le 4 C_{\mathrm{Sob}}^2 \|U^0 - 1\|_2^2 \le C d^2 m$ (by (2a)!),
- $0 \le \frac{1}{2}\log\det(I + \mathcal{S}_{U^0}^* \mathcal{S}_{U^0}) \le C d^2 m \le \frac{1}{64}\beta m$.

In particular, $\|Y\|_2^2 \le 2\|D^+ Z\|_2^2 + 2\|\mathcal{S}_{U^0} D^+ Z\|_2^2 \le 4\|D^+ Z\|_2^2$. Define the 3-component plaquette map
$$
f_p(Y) := \sqrt{w_p}\,\operatorname{Im}(U_p(Y)) \in \mathfrak{su}(2).
$$
From the exact identity $1 - s = \frac{1}{2}(1 - s^2) + \frac{1}{2}(1 - s)^2$ ($s = \sqrt{1 - |v|^2} \in [0, 1]$) and $1 - s = \frac{|v|^2}{1 + s}$, we have $\frac{1}{2} w_p (1 - s_p)^2 = \frac{1}{2 w_p (1 + s_p)^2} |f_p|^4$. Since $w_p \in \{\frac{1}{2}, 1\}$ and $s_p(Y) \ge \frac{1}{2}$ on $\Omega_Z$ (and on $\Omega_0$ below), $2 w_p (1 + s_p)^2 \ge \frac{9}{4} > 2$, hence
$$
\frac{1}{2}\|f(Y)\|_2^2 \;\le\; E_c(Y) \;\le\; \frac{1}{2}\|f(Y)\|_2^2 + \frac{1}{2}\sum_{p \subset c} |f_p(Y)|^4.
\tag{11}
$$
(Unconditionally for all $s_p(Y) \in [0, 1]$, the remainder is at most $\sum_{p \subset c} |f_p(Y)|^4$.)
Expand $f(Y) = f(0) + LY + Q_2(Y) + Q_3(Y)$ (where $Q_2$ is homogeneous quadratic and $Q_3$ is the degree-$\ge 3$ remainder), and define $S(Z) := \Pi_{\mathrm{Im}\,D}\big((L - D)Y + Q_2(Y) + Q_3(Y)\big)$ on the convex ball $\Omega_Z := \{Z \in \mathrm{Im}(D) : \|Z\|_2 \le C_1'\sqrt{\tau}\}$ (so $\Phi(Z) := Z + S(Z) = \Pi_{\mathrm{Im}\,D}(f(Y) - f(0))$).

*Jacobian bounds for $\widetilde T(Z) := dS_Z$:* By Hölder ($\frac{1}{2} = \frac{1}{3} + \frac{1}{6}$) and $\|D^+ v\|_6 \le C_{\mathrm{Sob}}\|v\|_2$,
- $\|\widetilde T(Z)\|_{\mathrm{op}} \le C(\|U^0 - 1\|_3 + \|Y\|_3) \ll 1/4$ on $\Omega_Z$.
- Since $(Q^{-1})_{ee} \le C_{\mathrm{Sob}}^2$, $\|M_{\mathrm{loc}} D^+\|_{\mathrm{HS}}^2 \le C_{\mathrm{Sob}}^2 \|M_{\mathrm{loc}}\|_{\mathrm{HS}}^2$ yields $\|\widetilde T(Z)\|_{\mathrm{HS}}^2 \le C_T(\|Y\|_2^2 + d^2 m)$.
- For $\operatorname{Tr}(\widetilde T(Z))$:
  1. Write $D^+ = D^+_{\mathrm{scal}} \otimes I_3$. For every edge $e \in \partial p$, $|(D^+_{\mathrm{scal}})_{e, p}| \le \|(D^+)^* \delta_e\|_2 = \sqrt{(Q^{-1})_{ee}} \le C_{\mathrm{Sob}}$.
  2. For $\widetilde T_0 = \Pi_{\mathrm{Im}\,D}(L - D)D^+ + \Pi_{\mathrm{Im}\,D} L \mathcal{S}_{U^0} D^+$: since $D\mathcal{S}_{U^0} = 0$, $|\operatorname{Tr}(\Pi_{\mathrm{Im}\,D} L \mathcal{S}_{U^0} D^+)| = |\operatorname{Tr}((L - D)\mathcal{S}_{U^0} D^+)| \le \|(L-D)D^+\|_{\mathrm{HS}}\|\mathcal{S}_{U^0}\|_{\mathrm{HS}} \le C d^2 m$. Since $Y|_{\partial c} = 0$, every plaquette $p$ incident to an edge $e \in E_{\mathrm{int}}$ lies in $P_{\mathrm{int}} := P(c) \setminus P(\partial c)$ where $w_p = 1$, and exact quaternion linearization of $U_p(Y)$ gives (up to edge orientation sign $\varepsilon_{p,e} = \pm 1$) $L_{p,e}(v) = \varepsilon_{p,e}\operatorname{Im}((\operatorname{Ad}(g_{p,e}) v) U^0_p)$ with $g_{p,e}$ a product of at most $4$ links from $\partial p$. Hence $\operatorname{tr}_{\mathbb{R}^3}(\varepsilon_{p,e} L_{p,e} - \varepsilon_{p,e} D_{p,e}) = 3(s_p - 1) - 4 s_p |\operatorname{Im}(g_{p,e})|^2 + 4\operatorname{sc}(g_{p,e})\langle\operatorname{Im}(U^0_p), \operatorname{Im}(g_{p,e})\rangle = O(|U^0 - 1|_{\partial p}^2)$ (purely quadratic, certified in `verify.py`!), so $|\operatorname{Tr}((L - D)D^+)| \le C C_{\mathrm{Sob}}\|U^0 - 1\|_2^2 \le C' d^2 m$.
  3. For $\widetilde T_1 = \Pi_{\mathrm{Im}\,D} dQ_2(Y)(I + \mathcal{S}_{U^0})D^+$: at $U^0 = 1$, $Q_2(Y)_p$ is a linear combination of Lie brackets $[Y_a, Y_b]$, so $(dQ_2(Y))_{p, e} = \mathrm{ad}(v_{p,e}(Y))$ is **skew-symmetric** and $\operatorname{tr}_{\mathbb{R}^3}((dQ_2(Y))_{p, e}) \equiv 0$ identically! The $U^0 \ne 1$ correction satisfies $|\operatorname{Tr}(\widetilde T_1)| \le C\|U^0 - 1\|_2 \|Y\|_2 + C\|\widetilde T_1\|_{\mathrm{HS}}\|\mathcal{S}_{U^0}\|_{\mathrm{HS}} \le \frac{1}{64}\beta m + \frac{C' d^2}{\beta}\|Y\|_2^2$.
  4. For $\widetilde T_2 = \Pi_{\mathrm{Im}\,D} dQ_3(Y)(I + \mathcal{S}_{U^0})D^+$: $|\operatorname{Tr}(\widetilde T_2)| \le C\|Y\|_2^2$.

Thus there is an absolute constant $C_T$ such that $\|\widetilde T(Z)\|_{\mathrm{HS}}^2 \le C_T(\|Y\|_2^2 + d^2 m)$ and $|\operatorname{Tr}(\widetilde T(Z))| \le C_T(\|Y\|_2^2 + d^2 m) + \frac{1}{64}\beta m$ (using $d^2/\beta \ll 1$). Set the absolute constant
$$
C_Y := C_{\mathrm{FP}} + 4 C_T + 1.
$$

*Metric-adapted diffeomorphism $\widehat\Phi$ (retaining the stationarity leftover and eliminating the odd cubic term):* Let $s_p := \operatorname{sc}(U^0_p) = \sqrt{1 - |\operatorname{Im} U^0_p|^2}$. Differentiating $E_c(U(tY)) = \sum_{p \subset c} w_p (1 - s_p(tY))$ at $t = 0$ along $U_e(tY) = (\sqrt{1 - t^2|Y_e|^2} + t Y_e) U^0_e$ ($Y|_{\partial c} = 0$) gives $s_p'(0) = -\langle \operatorname{Im} U^0_p, (\operatorname{Im} U_p)'(0)\rangle / s_p$, so stationarity of $U^0$ yields
$$
\sum_{p \subset c} \frac{1}{s_p}\,\langle f_p(0), (LY)_p\rangle = 0,
$$
**not** $\langle f(0), LY\rangle = 0$. Keeping the leftover term explicitly and noting that $(LY)_p = 0$ on every boundary plaquette $p \subset \partial c$ (since $Y|_{\partial c} = 0$), every nonzero summand lies in $P_{\mathrm{int}} := P(c) \setminus P(\partial c)$ where $w_p = 1$, $1 - s_p = d_p(U^0) \le E_c(U^0) = m \le \tau \le \frac{1}{4}$ (so $s_p \ge \frac{3}{4}$), and $|f_p(0)| = \sqrt{1 - s_p^2} = \sqrt{1 + s_p}\, d_p(U^0)^{1/2}$. Thus
$$
L_{\mathrm{rem}}(Y) := \langle f(0), LY\rangle
= \sum_{p \in P_{\mathrm{int}}} \left(1 - \frac{1}{s_p}\right) \langle f_p(0), (LY)_p\rangle
= -\sum_{p \in P_{\mathrm{int}}} \frac{1 - s_p}{s_p}\,\langle f_p(0), (LY)_p\rangle.
$$
Since $\frac{\sqrt{1 + s_p}}{s_p} \le \frac{\sqrt{7/4}}{3/4} = \frac{2\sqrt{7}}{3} < 2$ for all $s_p \in [3/4, 1]$ and $\sum_{p \in P_{\mathrm{int}}} d_p(U^0)^3 \le \big(\sum_{p \in P_{\mathrm{int}}} d_p(U^0)\big)^3 \le m^3$, Cauchy–Schwarz gives
$$
|L_{\mathrm{rem}}(Y)|
\le \left(\sum_{p \in P_{\mathrm{int}}} \left(\frac{1 - s_p}{s_p}|f_p(0)|\right)^{\!2}\right)^{\!1/2} \|LY\|_2
\le 2 m^{3/2}\,\|LY\|_2.
$$
On every $Y \in \Sigma_{U^0}$ with $Z = DY$, orienting each $p \in P_{\mathrm{int}}$ to match $(DY)_p$, we have $|(LY)_p - (DY)_p| \le 2\big(\sum_{e'' \in \partial p}|U^0_{e''} - 1|\big)\big(\sum_{e' \in \partial p}|Y_{e'}|\big) + |U^0_p - 1|\,|(DY)_p|$, whence Hölder ($\frac{1}{2} = \frac{1}{3} + \frac{1}{6}$, edge multiplicity $\le 4$) yields $\|(L - D)Y\|_2 \le 32\|U^0 - 1\|_3\|Y\|_6 + \sqrt{2m}\,\|Z\|_2 \le \frac{1}{2}\|Z\|_2$ (using $\|Y\|_6 \le \frac{4}{3} C_{\mathrm{Sob}}\|Z\|_2$ from Step 2c, (7), and $A$ sufficiently large). Thus $\|LY\|_2 \le \frac{3}{2}\|Z\|_2$, and hence
$$
|L_{\mathrm{rem}}(Y)| \le 3 m^{3/2}\,\|Z\|_2.
\tag{11b}
$$
In particular, on $\Omega_Z = \{Z \in \mathrm{Im}(D) : \|Z\|_2 \le C_1'\sqrt{\tau}\}$, (11b) yields $|L_{\mathrm{rem}}(Y)| \le 3 C_1' m^{3/2}\tau^{1/2} \le 3 C_1'\tau m$ (using $m \le \tau$), so multiplying by $\gamma \le \beta$ gives
$$
\gamma\,|L_{\mathrm{rem}}(Y)|
\le 3 C_1' \gamma m^{3/2}\tau^{1/2}
\le 3 C_1' \tau\,\beta m
\le \frac{3 C_1' A_0}{A d}\,\beta m
\le \frac{1}{64}\beta m
$$
for $A \ge 192 C_1' A_0$. Combining (11) and (11b) and writing $u_e := \sum_{p \ni e} |f_p(0)|$, we obtain for an absolute constant $C_{\mathrm{cr}}$
$$
E_c(Y) \ge \frac{1}{2}\|f(0)\|_2^2 + \frac{1}{2}\|\Phi(Z)\|_2^2 - C_{\mathrm{cr}}\sum_{e \in E_{\mathrm{int}}} u_e |Y_e|^2 - 3 C_1' m^{3/2}\tau^{1/2}.
$$
Note $\beta(m - \frac{1}{2}\|f(0)\|_2^2) \le \frac{\beta}{2}\sum_p |f_p(0)|^4 \le 2\beta m^2 \le 2 A_0 d^3 m \le \frac{1}{32}\beta m$ (since $s_p \ge 3/4 > 1/2$ and $\beta \ge A d^4$). Also, since $s_e \ge 3/4$ and $(a + b)^2 \le \frac{7}{4} a^2 + \frac{7}{3} b^2$, we have $|U_e^{g_c} - U_e^0|^2 = 2(1 - s_e) \le \frac{8}{7}|Y_e|^2 \le 2|(D^+ Z)_e|^2 + \frac{8}{3}|(\mathcal{S}_{U^0} D^+ Z)_e|^2 \le 2|(D^+ Z)_e|^2 + 4|(\mathcal{S}_{U^0} D^+ Z)_e|^2$, and identically $|Y_e|^2 \le 2|(D^+ Z)_e|^2 + 2|(\mathcal{S}_{U^0} D^+ Z)_e|^2$. Define the symmetric positive semidefinite operator on $\mathrm{Im}(D)$:
$$
B := \frac{8 C_Y}{\gamma}(D^+)^* D^+
+ (D^+)^* \Big(\frac{4\lambda}{\gamma} w + 4 C_{\mathrm{cr}} u\Big) D^+
+ (D^+)^* \mathcal{S}_{U^0}^* \Big(\frac{8\lambda}{\gamma} w + 4 C_{\mathrm{cr}} u\Big) \mathcal{S}_{U^0} D^+.
$$
Then $\frac{\gamma}{2}\langle Z, B Z\rangle \ge C_Y\|Y\|_2^2 + \lambda\sum_e w_e |U_e^{g_c} - U_e^0|^2 + C_{\mathrm{cr}}\gamma\sum_e u_e |Y_e|^2$ identically! Verify the operator norm and trace of $B$:
- *Operator norm:* $\frac{8 C_Y}{\gamma}\|Q^{-1}\|_{\mathrm{op}} \le \frac{2 C_Y d^2}{\gamma} \ll 1$; $\frac{4\lambda}{\gamma} C_{\mathrm{Sob}}^2 \|w\|_{3/2} \le C c_0 \ll 1$; $4 C_{\mathrm{cr}} C_{\mathrm{Sob}}^2 \|u\|_{3/2} \le C d^{1/2}\sqrt{m} \ll 1$ (since $\|u\|_{3/2} \le C d^{1/2}\sqrt{m} = O(A^{-1/2})$); $\frac{8\lambda}{\gamma}(\max w_e)\|\mathcal{S}_{U^0} D^+\|_{\mathrm{op}}^2 \le C c_0 m / d \ll 1$; $4 C_{\mathrm{cr}}\|u\|_\infty \|\mathcal{S}_{U^0} D^+\|_{\mathrm{op}}^2 \le C d m^{3/2} \ll 1$. Thus **$0 \le B \le \frac{1}{4} I$**!
- *Trace:* Using $\operatorname{Tr}(Q^{-1}) \le 3 M C_{\mathrm{Sob}}^2 \le 9 d^3 C_{\mathrm{Sob}}^2$, $\operatorname{Tr}(w Q^{-1}) \le C_{\mathrm{Sob}}^2 \sum_e w_e$, $\|u\|_1 \le 4\|f(0)\|_1 \le C d^{3/2}\sqrt{m}$, and $\|\mathcal{S}_{U^0} D^+\|_{\mathrm{HS}}^2 \le C d^2 m$:
  $$
  \operatorname{Tr}(B)
  \le \frac{C' d^3}{\beta}
  + \frac{4 C_{\mathrm{Sob}}^2 \lambda}{\gamma}\sum_e w_e
  + C' d^{3/2}\sqrt{m}
  + C' c_0 m
  + C' d^2 m^{3/2}.
  $$
  Since $\beta \ge A d^4$, we have $d^{3/2}\sqrt{m} \le C d^3/\beta + \frac{1}{64}\beta m$, $d^2 m^{3/2} \le C \tau^{1/2} d^2 m \ll \beta m$, and $d^3/\beta \ll d^2$. Thus $\operatorname{Tr}(B) \le \frac{4 C_{\mathrm{Sob}}^2 \lambda}{\gamma}\sum_e w_e + \frac{1}{32}\beta m + C'' d^2$.

Now set $A_w := I - B$ (so $\frac{3}{4} I \le A_w \le I$) and define the modified Hodge map
$$
\widehat\Phi(Z) := A_w^{1/2}\big(Z + A_w^{-1} S(Z)\big).
$$
Expanding the squared norm gives the **exact** identity
$$
\|\widehat\Phi(Z)\|_2^2
= \|\Phi(Z)\|_2^2 - \langle Z, B Z\rangle + \underbrace{\langle S(Z), B A_w^{-1} S(Z)\rangle}_{\ge\, 0}
\;\ge\; \|\Phi(Z)\|_2^2 - \langle Z, B Z\rangle!
\tag{12}
$$
Moreover, $d\widehat\Phi_Z = A_w^{1/2}(I + A_w^{-1}\widetilde T(Z))$ with $\|A_w^{-1}\widetilde T(Z)\|_{\mathrm{op}} \le \frac{4}{3}\|\widetilde T(Z)\|_{\mathrm{op}} \le \frac{1}{3}$ on the convex ball $\Omega_Z$. Hence $\widehat\Phi$ is a **global diffeomorphism** onto its image $\widehat\Phi(\Omega_Z)$. Using the elementary matrix bounds $-\frac{1}{2}\log\det(I - B) \le \frac{2}{3}\operatorname{Tr}(B)$ (for $0 \le B \le \frac{1}{4} I$), $|\det(I + T)|^{-1} \le \exp(-\operatorname{Tr}(T) + \frac{3}{4}\|T\|_{\mathrm{HS}}^2)$ (for $\|T\|_{\mathrm{op}} \le \frac{1}{3}$), $\|A_w^{-1}\widetilde T\|_{\mathrm{HS}}^2 \le \frac{16}{9}\|\widetilde T\|_{\mathrm{HS}}^2$, and AM–GM on the trace difference
$$
\big|\operatorname{Tr}(B A_w^{-1}\widetilde T)\big| \le \frac{4}{3}\|B\|_{\mathrm{HS}}\|\widetilde T\|_{\mathrm{HS}}
\le \frac{1}{2}\|B\|_{\mathrm{HS}}^2 + \frac{8}{9}\|\widetilde T\|_{\mathrm{HS}}^2
\le \frac{1}{8}\operatorname{Tr}(B) + \frac{8}{9}\|\widetilde T\|_{\mathrm{HS}}^2
$$
(using $\|B\|_{\mathrm{HS}}^2 \le \|B\|_{\mathrm{op}}\operatorname{Tr}(B) \le \frac{1}{4}\operatorname{Tr}(B)$), the total coefficient of $\|Y\|_2^2$ from (10) and $|\det(I + A_w^{-1}\widetilde T)|^{-1}$ is at most $C_{\mathrm{FP}} + (1 + \frac{4}{3} + \frac{8}{9}) C_T < C_Y$, which is **completely cancelled** by $\frac{\gamma}{2}\langle Z, B Z\rangle$! The total coefficient of $\frac{\lambda}{\beta}\sum_e w_e$ is at most $(\frac{2}{3} + \frac{1}{8}) \cdot \frac{4 C_{\mathrm{Sob}}^2 \beta}{\gamma} \le \frac{19}{6}\cdot\frac{4}{3} C_{\mathrm{Sob}}^2 < 5 C_{\mathrm{Sob}}^2$ (for $d \ge 4$, $\gamma \ge \frac{3}{4}\beta$). Collecting all $\beta m$ terms (with $\gamma \ge \frac{3}{4}\beta$ for $d \ge d_0 \ge 4$):
$$
-\gamma m
+ \underbrace{\frac{1}{32}\beta m}_{m - \frac{1}{2}\|f(0)\|_2^2}
+ \underbrace{\frac{1}{64}\beta m}_{\gamma|L_{\mathrm{rem}}(Y)|}
+ \underbrace{\frac{1}{32}\beta m}_{\text{FP (10)}}
+ \underbrace{\frac{1}{64}\beta m}_{\mathcal{S}_{U^0}}
+ \underbrace{\frac{1}{64}\beta m}_{|\operatorname{Tr}(\widetilde T)|}
+ \underbrace{\frac{1}{32}\beta m}_{\frac{19}{24}\operatorname{Tr}(B)}
+ \underbrace{\frac{1}{32}\beta m}_{\frac{29}{9} C_T d^2 m}
\;\le\; -\left(\frac{3}{4} - \frac{11}{64}\right)\beta m
\;=\; -\frac{37}{64}\beta m
\;\le\; -\frac{1}{2}\beta m.
$$
Finally, noting that the Haar factor in $Y$-coordinates obeys $1/s_e = (1 - |Y_e|^2)^{-1/2} \le e^{|Y_e|^2}$ (for $|Y_e| \le 1/2$, absorbed by the $+1$ in $C_Y = C_{\mathrm{FP}} + 4 C_T + 1$) and changing variables $V = \widehat\Phi(Z)$ gives
$$
\int_{E_c \le \tau} e^{-\gamma E_c(U) + \lambda\sum w_e |U_e^{g_c} - U_e^0|^2}\, dU
\le (2\pi^2)^{-M}\det(-\Delta_D)^{1/2}\det(Q)^{-1/2}
\exp\!\left(C d^2 - c\beta m + \frac{5 C_{\mathrm{Sob}}^2 \lambda}{\beta}\sum_e w_e\right)
\int_{\mathrm{Im}(D)} e^{-\frac{\gamma}{2}\|V\|_2^2}\, dV.
$$
Since $\int_{\mathrm{Im}(D)} e^{-\frac{\gamma}{2}\|V\|_2^2}\, dV = (\beta/\gamma)^{3M/2}\det(Q)^{1/2}\int_\Sigma e^{-\frac{\beta}{2}\|D\tilde Y\|_2^2}\, d\tilde Y$ and $(\beta/\gamma)^{3M/2} \le (1 - 1/d)^{-3M/2} \le e^{9 d^2}$, this proves the upper bound of (3) (with small-field decay coefficient $\frac{1}{2}$, hence global $c > 0$ matching Step 1).

*Lower bound on $Z_c(\beta)$:* Restrict to the symmetric ball $\Omega_0 := \{\tilde Y \in \Sigma : \|D\tilde Y\|_2^2 \le \tau\}$ (since $\mathbb{E}_G[\|D\tilde Y\|_2^2] = 3M/\beta \le 9 d^3/\beta \le \frac{1}{2}\tau$ for $A_0 \ge 18$, Markov's inequality gives $\mu_G(\Omega_0) \ge \frac{1}{2}$ for the normalized Gaussian measure $\mu_G$ on $\Sigma$ with density proportional to $e^{-\frac{\beta}{2}\|D\tilde Y\|_2^2}$). For $\tilde Y \in \Omega_0$, set $Y := (I + \mathcal{S}_{U^0})\tilde Y \in \Sigma_{U^0}$, so $DY = D\tilde Y$, $\|Y\|_6 \le \frac{4}{3} C_{\mathrm{Sob}}\sqrt{\tau} \ll 1/16$ (hence $s_e \ge 15/16 > 3/4$ and $s_p(Y) \ge 1/2$), and the Faddeev–Popov map $(g, Y) \mapsto g \cdot U(Y)$ is injective on $\{g \in SU(2)^{V_{\mathrm{int}}} : g|_{\partial c} = 1\} \times \Omega_0$ by the uniqueness argument of Step 2c; moreover $1/s_e \ge 1$ and $\det(I + \mathcal{S}_{U^0}^*\mathcal{S}_{U^0})^{1/2} \ge 1$. Using (11) (valid since $s_p(Y) \ge 1/2$) and $\frac{1}{2}\|f(0)\|_2^2 \le m$, expand $f(Y) = f(0) + LY + Q_2(Y) + Q_3(Y)$ to obtain
$$
E_c(Y) \le m + \frac{1}{2}\|D\tilde Y\|_2^2 + P(\tilde Y) + L_{\mathrm{rem}}(\tilde Y) + \mathcal{E}_{\mathrm{even}}(\tilde Y),
$$
where $P(\tilde Y) := \langle LY, Q_2(Y)\rangle$ is homogeneous cubic (odd) in $\tilde Y$, $L_{\mathrm{rem}}(\tilde Y) := \langle f(0), LY\rangle = \sum_{p \in P_{\mathrm{int}}}(1 - 1/s_p)\langle f_p(0), (LY)_p\rangle$ is the leftover stationarity term, and $\mathcal{E}_{\mathrm{even}}(\tilde Y) := \langle D\tilde Y, (L - D)Y\rangle + \frac{1}{2}\|(L - D)Y\|_2^2 + \langle f(0), Q_2(Y) + Q_3(Y)\rangle + \langle LY, Q_3(Y)\rangle + \frac{1}{2}\|Q_2(Y) + Q_3(Y)\|_2^2 + \frac{1}{2}\sum_{p \subset c} |f_p(Y)|^4$. By (11b), uniformly on $\Omega_0$,
$$
|L_{\mathrm{rem}}(\tilde Y)| \le 3 m^{3/2}\|D\tilde Y\|_2 \le 3 m^{3/2}\tau^{1/2} \le 3\tau m,
\qquad
\beta\,|L_{\mathrm{rem}}(\tilde Y)| \le 3\tau\,\beta m \le \frac{1}{64}\beta m
$$
for $A \ge 192 A_0$. (In fact $L_{\mathrm{rem}}(\tilde Y)$ is also linear, hence odd in $\tilde Y$, so pairing $\pm\tilde Y$ would cancel it identically alongside $P(\tilde Y)$.) Let $\overline{\mathcal{E}}(\tilde Y) \ge \mathcal{E}_{\mathrm{even}}(\tilde Y)$ be the nonnegative even pointwise majorant obtained by replacing each term of $\mathcal{E}_{\mathrm{even}}$ via $|(L - D)Y_p| \le 2 a_p b_p + |U^0_p - 1|\,|(D\tilde Y)_p|$ (with $a_p = \sum_{e\in\partial p}|U^0_e - 1|$, $b_p = \sum_{e\in\partial p}|Y_e|$), $|Q_2(Y)_p + Q_3(Y)_p| \le C\sum_{e\in\partial p}|Y_e|^2$, $|Q_3(Y)_p| \le C\sum_{e\in\partial p}|Y_e|^3$, $|(LY)_p| \le \sum_{e\in\partial p}|Y_e|$, and $|f_p(Y)|^4 \le C'(|f_p(0)|^4 + \sum_{e\in\partial p}|Y_e|^4)$, and define the nonnegative even functional $\mathcal{H}(\tilde Y) := \beta\big(|L_{\mathrm{rem}}(\tilde Y)| + \overline{\mathcal{E}}(\tilde Y)\big) + C_{\mathrm{FP}}\|Y\|_2^2 \ge 0$. Combining with the Faddeev–Popov lower bound (10) and pairing $\pm\tilde Y$ on the symmetric ball $\Omega_0$ yields $\frac{1}{2}(e^{-\beta P(\tilde Y)} + e^{+\beta P(\tilde Y)}) \ge 1$ pointwise, cancelling $P(\tilde Y)$ completely! Using $\mathbb{E}_G[|\tilde Y_e|^2] = 3(Q^{-1})_{ee}/\beta \le 3 C_{\mathrm{Sob}}^2/\beta$, $\mathbb{E}_G[|\tilde Y_e|^4] = \frac{5}{3}(\mathbb{E}_G[|\tilde Y_e|^2])^2 \le 15 C_{\mathrm{Sob}}^4/\beta^2$, $\mathbb{E}_G[|(D\tilde Y)_p|^2] \le 3/\beta$, $\mathbb{E}_G[\|\mathcal{S}_{U^0}\tilde Y\|_2^2] = \|\mathcal{S}_{U^0} D^+\|_{\mathrm{HS}}^2/\beta \le C d^2 m/\beta$, $\mathbb{E}_G[|(\mathcal{S}_{U^0}\tilde Y)_e|^4] \le 3(\mathbb{E}_G[|(\mathcal{S}_{U^0}\tilde Y)_e|^2])^2$, $\|U^0 - 1\|_1 \le C d^{5/2}\sqrt{m}$, $\|f(0)\|_1 \le C d^{3/2}\sqrt{m}$, and $\|U^0 - 1\|_\infty \le C_0\sqrt{2m}$:
- $\beta\,\mathbb{E}_G[|L_{\mathrm{rem}}(\tilde Y)|] \le 3\beta m^{3/2}\sqrt{3M/\beta} \le 3\beta m^{3/2}\tau^{1/2} \le \frac{1}{64}\beta m$;
- $\beta\,\mathbb{E}_G[\sum_p (2 a_p b_p + |U^0_p - 1|\,|(D\tilde Y)_p|)|(D\tilde Y)_p|] \le C(d^{5/2}\sqrt{m} + d^{3/2}\sqrt{m}) \le C'(d^5/\beta + d^3/\beta) + \frac{1}{64}\beta m \le C'' d^2 + \frac{1}{64}\beta m$ (by Cauchy–Schwarz and AM–GM, since $\beta \ge A d^4$ gives $d^5/\beta \le d/A \ll d^2$);
- $\beta\,\mathbb{E}_G[\frac{1}{2}\|(L - D)Y\|_2^2 + \sum_p |f_p(0)|\sum_{e\in\partial p}|Y_e|^2] \le C(d^2 m + d^{3/2}\sqrt{m} + d^2 m^{3/2}) \le C' d^2 + \frac{1}{32}\beta m$;
- $\beta\,\mathbb{E}_G[\sum_p |f_p(0)|^4 + \sum_e |Y_e|^4] \le C(\beta m^2 + d^3/\beta + d^4 m^2/\beta) \le C' d^2 + \frac{1}{32}\beta m$ (using Young's inequality $|Y_{e'}||Y_e|^3 \le \frac{1}{4}|Y_{e'}|^4 + \frac{3}{4}|Y_e|^4$ for $\langle LY, Q_3(Y)\rangle$);
- $C_{\mathrm{FP}}\,\mathbb{E}_G[\|Y\|_2^2] \le 4 C_{\mathrm{FP}}\operatorname{Tr}(Q^{-1})/\beta \le C d^3/\beta \le C' d^2$.

Thus $\mathbb{E}_G[\mathcal{H}] \le C' d^2 + \frac{3}{32}\beta m$. Since $\mathcal{H} \ge 0$ and $\mu_G(\Omega_0) \ge \frac{1}{2}$, Jensen's inequality gives
$$
Z_c(\beta)
\ge G\, e^{-\frac{33}{32}\beta m}\,\mu_G(\Omega_0)\,\mathbb{E}_G\!\big[e^{-\mathcal{H}} \mid \Omega_0\big]
\ge \frac{1}{2} G\, e^{-\frac{33}{32}\beta m - 2\mathbb{E}_G[\mathcal{H}]}
\ge G\, e^{-C d^2 - C\beta m}
$$
(with explicit $\beta m$ coefficient $\frac{33}{32} + \frac{3}{16} = \frac{39}{32}$). This completes the proof of Proposition 3.1. $\square$

---

## 4. Proof of Theorem 1 ($L(\beta) = \beta^{5/16}$ and Haar TV Prefactor $29/20$)

### Step 1 (Exact Dirichlet lower bound and Haar TV prefactor $29/20$)

Let $K := \lfloor \min(m, \beta^{5/16}) \rfloor$. If $K < 64$, then $\min(m, \beta^{5/16}) < 65$, so taking $C \ge \frac{3}{4\pi}\log 65$ makes the right-hand side of (T1) at least $1$, while $|\mu W(R, T)| \le 1$ and $\frac{20}{29}\mathrm{TV} \le \frac{20}{29} < 1$ trivially.

Assume now $K \ge 64$. Then $\beta \ge K^{16/5} \ge 64^{16/5} = 2^{96/5} > 2^{19} = 524\,288$. In the frozen-plane slab construction of `#6645` Section 3 (with $k = \lfloor \min(K, j, D - 1 - j)/8 \rfloor \ge 2$ and $h_x = (\log(k / \max(1, |x|_2)))_+$, $H = \log k$), consider the four axis edges $(1, 0) \to (2, 0)$, $(-1, 0) \to (-2, 0)$, $(0, 1) \to (0, 2)$, $(0, -1) \to (0, -2)$. On every one of them, since $k \ge 2$, the difference equals $\log k - \log(k/2) = \log 2 > \frac{1}{2}$. Therefore, for every unfrozen slab,
$$
D_e \ge \sum_{xy} (h_x - h_y)^2 \ge 4(\log 2)^2 > 1,
$$
and since $K \mapsto (\log K)^2 / K^{16/5}$ is strictly decreasing for $K > e^{5/8}$,
$$
\lambda_e = \frac{H^2}{\beta D_e} \le \frac{(\log K)^2}{K^{16/5}} \le \frac{(\log 64)^2}{2^{19}} < \frac{18}{524\,288} < \frac{1}{1000} =: \lambda_{\max}.
$$

In the degree-$l$ spherical harmonic bound on $S^3$ ($d_l = (l+1)^2$, $c_l = l(l+2)$, $B_l = \prod_e (1 + c_l\lambda_e)^{-1/2}$, $S := \sum_e \lambda_e$), we have $\mathrm{TV}(\nu, \mathrm{Haar}) = \frac{1}{2}\|f - 1\|_{L^1} \le \frac{1}{2}\|f - 1\|_{L^2} \le \frac{1}{2}\big(\sum_{l \ge 1} d_l B_l^2\big)^{1/2}$. Split at $S_0 := \frac{47}{200} = 0.235$:
- **Case $S \le S_0$:** Since $1 + 3\lambda_e \le e^{3\lambda_e}$, $B_1 \ge e^{-3 S_0 / 2} = e^{-141/400}$, so $\mathrm{TV} \le 1 \le e^{141/400} B_1 < \frac{29}{20} B_1$ (certified $e^{141/400} < 1.4227 < 1.45$ in `verify.py`).
- **Case $S > S_0$:** For every $l \ge 2$ ($c_l \ge 8 > 3$), the function $\varphi(\lambda) := \log\frac{1 + c_l\lambda}{1 + 3\lambda}$ satisfies $\varphi(0) = 0$ and $\varphi''(\lambda) = \frac{(9 - c_l^2) + 6 c_l(3 - c_l)\lambda}{(1 + c_l\lambda)^2(1 + 3\lambda)^2} < 0$ on $[0, \lambda_{\max}]$, so $\varphi(\lambda) \ge (\lambda / \lambda_{\max})\varphi(\lambda_{\max})$. Multiplying over all edges gives
  $$
  \frac{B_l^2}{B_1^2} \le \left(\frac{1 + 3\lambda_{\max}}{1 + c_l\lambda_{\max}}\right)^{\!S_0 / \lambda_{\max}}
  = \left(\frac{1003}{1000 + l(l+2)}\right)^{\!235}.
  $$
  For $l \ge 200$ ($m = l + 1 \ge 201$), $\frac{1003}{999 + m^2} \le \frac{1003}{40400}\frac{201^2}{m^2} < \frac{201^2}{40 m^2}$, so the tail sum satisfies $\sum_{m=201}^\infty m^2 \left(\frac{201^2}{40 m^2}\right)^{235} \le \frac{201^3}{40^{235} \cdot 467} < \frac{1}{1000}$. Fixed-point 96-bit interval arithmetic in `verify.py` certifies $\sum_{l=2}^{199} (l+1)^2 \left(\frac{1003}{1000 + l(l+2)}\right)^{235} < 4$, hence $\sum_{l \ge 1} d_l B_l^2 / B_1^2 < 4 + 4 + \frac{1}{1000} < \left(\frac{29}{10}\right)^2$, yielding $\mathrm{TV} \le \frac{29}{20} B_1$.

*(For universal $\lambda_e \in [0, 1]$, splitting at $S_0 = \frac{38}{25}$ similarly yields $\mathrm{TV} \le \frac{49}{5} B_1 = 9.8\, B_1 < 10\, B_1$, also certified in `verify.py`.)*

### Step 2 (Joint conditional exponential moment and closure at $L(\beta) = \beta^{5/16}$)

For $K = \lfloor \min(m, \beta^{5/16}) \rfloor \ge 64$, set $\eta := A^{-1/4}$ (with $A$ from Proposition 3.1) and choose the cell side
$$
d := \left\lfloor \min\!\left(\eta \beta^{1/4},\; \frac{K}{M_0 \log^2 K}\right) \right\rfloor,
$$
where $M_0$ is the absolute constant from `#6645` Section 2 (we absorb bounded $d < d_0$ into $C$ by enlarging $K_0$ if needed). Then $\beta \ge A d^4$ holds automatically, $A_{\mathrm{cube}} := d\lceil 2K/d\rceil \in [2K, 3K]$ obeys $A_{\mathrm{cube}} \ge M_0 d$, and with $\lambda' := \delta\beta / K^2$,
$$
\frac{\lambda' d^2 \max_e w_e}{\beta} \le C\delta \frac{d^2 \log^4 K}{K^2} \le \frac{C\delta}{M_0^2} \le c_0.
$$
Thus Proposition 3.1 applies to every cell $c \subset B_D$ for all aligned $D \in [A_{\mathrm{cube}}, 2 A_{\mathrm{cube}}]$ (with the factor $5 C_{\mathrm{Sob}}^2$ in place of $4 C_{\mathrm{Sob}}^2$ absorbed into the absolute constant $C$ in the exponent). Running the exact same numerator/denominator comparison, adaptive radius selection, $N = 4\lceil 100 K\rceil$-coloring, and Hölder bound as `#6645` Sections 2–3 and `#7221` Section 4 Step 2 yields
$$
\log\mathbb{E}\exp\!\left(\frac{C}{\beta}\sum_e (J_e + G_e)\right)
\;\le\;
\frac{C' P}{\beta}\left(1 + \frac{K^4}{\beta d} + \frac{K^4\log\beta}{\beta d^3} + \frac{K^2}{\beta}\right).
\tag{13}
$$
Verify both regimes of $d$:
1. **Regime 1** ($K/(M_0 \log^2 K) \ge \eta\beta^{1/4}$, so $d \asymp \beta^{1/4}$):
   $\frac{K^4}{\beta d} \le \frac{\beta^{5/4}}{\eta'\beta^{5/4}} = O(1)$, $\frac{K^4\log\beta}{\beta d^3} = O(\beta^{-1/2}\log\beta) = O(1)$, and $\frac{K^2}{\beta} \le \beta^{-3/8} = O(1)$.
2. **Regime 2** ($K/(M_0 \log^2 K) < \eta\beta^{1/4}$, so $d \asymp K/(M_0 \log^2 K)$):
   $\frac{K^4}{\beta d} \asymp \frac{K^3\log^2 K}{\beta} = O(\beta^{-1/16}\log^2\beta) = O(1)$, $\frac{K^4\log\beta}{\beta d^3} \asymp \frac{K\log^7\beta}{\beta} = O(\beta^{-11/16}\log^7\beta) = O(1)$, and $\frac{K^2}{\beta} \le \beta^{-3/8} = O(1)$.

In both regimes the bracket in (13) is $O(1)$. Combining with conditional Jensen on $\log B_1$ and passing to any free-box subsequential limit (or Gibbs state) exactly as in `#6645` Section 3 completes the proof of Theorem 1. $\square$

---

## 5. Proof of Theorem 2 (Fractional-$q$ Conditional Area-Law Criterion)

### Lemma 5.1 (Fractional Enlargement and Fractional Time-Step Contraction)

1. *(Fractional enlargement, valid for both $A = F$ and $A = P$):* Suppose $p(n; \Sigma) \le x \le 1/\sqrt{3}$ for all boundary types on all sections with both sides in $[2s, 2n]$. For any real $q_0 \in [5/4, 7/5]$ and any integers $d_1, d_2 \in [2s, \lfloor 2 q_0 n \rfloor]$, every boundary type satisfies
   $$
   p(n; d_1, d_2) \le g_{q_0}(g_{q_0}(x)), \qquad g_q(x) := \big((1 + x)(1 + x^2)\big)^q - 1.
   \tag{14}
   $$
2. *(Fractional time step):* For any real $q \in [5/4, 7/5]$, any section $\Sigma$, and any $t \ge 1$ with $p(t; \Sigma) \le y \le \frac{1}{5}$ (and $qt \in \mathbb{Z}$),
   $$
   p(qt; \Sigma) \le y^q.
   \tag{15}
   $$
3. *(Monotonicity of $C_1$):* For every $q > 1$, $x \mapsto g_q(x)/x$ is strictly increasing on $(0, \infty)$; hence $\rho \mapsto C_1(\rho)$ and $\rho \mapsto C(\rho)$ are nondecreasing on $(0, 1/19]$.

*Proof.* (1) For any integer $d \in [2n, \lfloor 2 q_0 n \rfloor]$, set $q := d/(2n) \in [1, q_0]$. By `#6601` (`1-test.md`, eq. (4)), $\log(1 + p(n; d^A, v^D)) \le \log(1 + p(n; (2n)^A, v^D)) + (q - 1)\log(1 + p(n; (2n)^P, v^D)) + E_j^A$, where $E_j^A = \log\frac{1 + S_A(2n)}{1 + S_A(d)} + (q - 1)\log(1 + R_{2n}) \le q\log(1 + R_{2n}) \le q\log(1 + x^2)$ for $A = P$, and $E_j^F \le \log(1 + B_{2n}) + (q - 1)\log(1 + R_{2n}) \le \log((1+B_{2n})(1+R_{2n})) \le \log(1 + x^2) \le q\log(1 + x^2)$ for $A = F$ (since $B_{2n} \le B_n R_n \le \frac{R_n(x - R_n)}{1 - x R_n}$ and $x \le 1/\sqrt{3}$ imply $(1 + B_{2n})(1 + R_{2n}) \le 1 + x^2$, as well as $B_{2n} \le x^2, R_{2n} \le x^2$). Thus $p(n; d^A, v^D) \le ((1 + x)(1 + x^2))^q - 1 \le g_{q_0}(x)$. Repeating along the second axis (with the first in $[2s, \lfloor 2 q_0 n \rfloor]$ and the second in $[2s, 2n]$ covered by the first step and axis permutation) gives (14).

(2) Write $R = R_t$, $B = B_t$. Since $p(t) \le y < 1$, we have $0 \le R \le y$ and $B \le (y - R)/(1 - y R)$. By $\ell^1 \hookrightarrow \ell^q$ (for $q \ge 1$ and $r_i \ge 0$), $R_{qt} = \sum_i r_i^{qt} \le R^q$, and since $r_i^t \le R$, $B_{qt} = \sum_i c_i r_i^{qt} \le B R^{q-1}$. Dropping $B_{2qt} \ge 0$ gives $p(qt) \le (1 + B R^{q-1})(1 + R^q) - 1$. Setting $t_0 := R / y \in [0, 1]$, substituting $B \le (y - R)/(1 - y R)$, and clearing $y^q(1 - y^2 t_0) > 0$, the target inequality $p(qt) \le y^q$ is equivalent to
$$
(1 - t_0^{q-1}) + y^2 t_0(t_0^q - 1) - (1 - t_0) y^q t_0^{2q - 1} \ge 0.
$$
By Bernoulli's inequality (for $\alpha = q - 1 \in (0, 1)$), $1 - t_0^{q-1} \ge (q - 1)(1 - t_0)$; by convexity of $u \mapsto u^q$ ($q \ge 1$), $t_0^q - 1 \ge -q(1 - t_0)$. Since $t_0 \in [0, 1]$ and $2q - 1 > 0$, factoring out $(1 - t_0) \ge 0$ bounds the left-hand side below by $(1 - t_0)\big((q - 1) - q y^2 - y^q\big)$. For $q \in [5/4, 7/5]$ and $y \le 1/5$, noting $7^4 = 2401 < 3125 = 5^5$ gives $(1/5)^{5/4} < 1/7$, hence
$$
(q - 1) - q y^2 - y^q \ge \frac{1}{4} - \frac{7}{125} - \frac{1}{7} = \frac{179}{3500} > 0.
$$

(3) Write $\phi(u) := ((1 + u)^q - 1)/u$ for $u > 0$ and $q > 1$. Then $u^2 \phi'(u) = 1 - (1 + (1 - q)u)(1 + u)^{q-1} =: \psi(u)$, with $\psi(0) = 0$ and $\psi'(u) = q(q - 1) u (1 + u)^{q-2} > 0$ for all $u > 0$. Thus $\phi$ is strictly increasing; since $u(x) = (1 + x)(1 + x^2) - 1$ is strictly increasing with $u(x)/x = 1 + x + x^2$ strictly increasing, $g_q(x)/x = \phi(u(x)) \cdot (u(x)/x)$ is strictly increasing, and hence so is $g_q(g_q(x))/x = (g_q(g_q(x))/g_q(x))(g_q(x)/x)$. $\square$

### Lemma 5.2 (Integer Bridges in $[5/4, 7/5]$)

For every integer $m \ge 47$, the integers $a := \lceil 5m/4 \rceil$ and $b := \lfloor 8m/5 \rfloor$ satisfy $5/4 \le a/m, b/a, 2m/b \le 7/5$. Moreover, for every integer $s \in [3, 46]$, there exists a finite integer sequence $s = n_0 < n_1 < \dots < n_L = 2^j s \ge 47$ with $n_{k+1}/n_k \in [5/4, 7/5]$ for all $k$ (for $s = 3..11$, $j = 4$ gives $16s \ge 48$; for $s = 12..46$, $j = 2$ gives $4s \ge 48$).

*Proof.* For $m \ge 47$: (i) $a/m \ge 5/4$ and $a/m \le (5m+3)/(4m) \le 7/5 \iff 3m \ge 15$; (ii) $2m/b \ge 2m/(8m/5) = 5/4$ and $2m/b \le 10m/(8m-4) \le 7/5 \iff 6m \ge 28$; (iii) $b/a \le (8m/5)/(5m/4) = 32/25 < 7/5$ and $b/a \ge (32m - 16)/(25m + 15) \ge 5/4 \iff 3m \ge 139 \iff m \ge 47$. Every $s \in [3, 46]$ is certified explicitly by exact rational checks in `verify.py`. $\square$

### Proof of Theorem 2

Assume (T2) at some $s \ge 3$ and $0 < \rho \le 1/19$. Fixed-point 96-bit interval arithmetic in `verify.py` (partitioning $[5/4, 7/5]$ into subintervals) certifies:
- $q_{\mathrm{eff}}(1/19) \in [0.9972, 0.9987] < 1$ (so $q_{\mathrm{eff}}(\rho) < 1$ for all $\rho \in (0, 1/19]$ by Lemma 5.1(3)),
- $g_{7/5}(g_{7/5}(1/19)) < 1/5$ (verifying the hypothesis $y \le 1/5$ of Lemma 5.1(2) at every step),
- $q_{\mathrm{eff}}(1/25) \in [0.6454, 0.6472] < 648/1000$, $q_{\mathrm{eff}}(10/241) \in [0.6808, 0.6828] < 683/1000$, $q_{\mathrm{eff}}(1/30) < 51/100$ (so $C(1/30) < 15.3 < 16 \le q_{7221}(\rho)/\rho$ on $(0, 1/30]$, while on $[1/30, 10/241]$ we have $C(\rho) \le C(10/241) < 16.46 < 22 < q_{7221}(1/30)/(1/30) \le q_{7221}(\rho)/\rho$, proving $q_{\mathrm{eff}}(\rho) < q_{7221}(\rho) < 24\rho$ on all of $(0, 10/241]$!).

Build the strictly increasing integer sequence $s = n_0 < n_1 < \dots$ by concatenating Lemma 5.2's bridge from $s$ to $2^{j_0} s \ge 47$ (with $j_0 \le 4$) followed by the 3-step bridges $2^j s \to \lceil 5\cdot 2^j s/4 \rceil \to \lfloor 8\cdot 2^j s/5 \rfloor \to 2^{j+1} s$ for all $j \ge j_0$. Every ratio satisfies $q_k := n_{k+1}/n_k \in [5/4, 7/5]$. Setting $q := q_{\mathrm{eff}}(\rho) = \rho C(\rho) < 1$ and $x_k := \rho\, q^{(n_k - s)/s} = q^{n_k / s} / C(\rho)$, we prove by induction that $p(n_k; \Sigma) \le x_k$ for all boundary types on $[2s, 2 n_k]^2$:
- Base case $k = 0$ ($n_0 = s$): $x_0 = \rho$, given by (T2).
- Step $k \to k + 1$: Since $x_k \le \rho \le 1/19$ and $q_k \in [5/4, 7/5]$, Lemma 5.1(1)–(3) yields
  $$
  p(n_{k+1}; \Sigma) \le g_{q_k}(g_{q_k}(x_k))^{q_k}
  = \left(\frac{g_{q_k}(g_{q_k}(x_k))}{x_k}\right)^{\!q_k} x_k^{q_k}
  \le C_1(x_k)^{q_k - 1} x_k^{q_k}
  \le C(\rho)^{q_k - 1} x_k^{q_k}
  = (\rho C(\rho))^{q_k - 1} \rho\, q^{q_k(n_k - s)/s}
  = \rho\, q^{(n_{k+1} - s)/s} = x_{k+1},
  $$
  since $q_k - 1 + q_k(n_k - s)/s = (n_{k+1} - s)/s$ identically!

In particular, for every dyadic $u = 2^j \ge 16$ (so $t = us = 2^j s \ge 48 > 47$ is in $\{n_k\}$) and all sides in $[2s, 2t]$, we have $R_t(\Sigma) \le p(t; \Sigma) \le q^{t/s} / C$, where $C := C(\rho) \ge 12$ and $q := q_{\mathrm{eff}}(\rho) < 1$.

Now run the twisted-trace propagation of `#6645` Section 4 on tori $(n, n, h)$ with $n = 2su$, $h = nu$, and $u = 2^j \ge 16$:
- **Base case $u = 16$:** Since $z_u \le R_h(n, n) = R_{u^2 s}(2us, 2us) \le R_{us}(2us, 2us)^u \le (q^u / C)^u$, at $u = 16$ we have $z_{16} \le q^{256} / 12^{16} < \frac{1}{16 \cdot 2^{16}} q^{256}$.
- **Inductive step $u \to 2u$ ($u \ge 16$):** By `#6645` eq. (18)–(19), $r = R_{h/2}(n, n) \le (q^u / C)^u$, $R_n(n, n) \le R_{n/2}(n, n)^2 \le q^{2u} / C^2$, and $R_n(2n, n), R_n(2n, 2n) \le q^{2u} / C$. The log-cost is at most
  $$
  4u\left(\frac{4}{C^2} + \frac{3}{C}\right) q^{2u}
  \le 4u\left(\frac{4}{144} + \frac{3}{12}\right)
  = \frac{10}{9} u < u \log\!\left(\frac{31}{10}\right)
  $$
  (since $e^{10/9} < 3.038 < 3.1$, certified in `verify.py`). Thus $z_{2u} \le (31/10)^u \bigl(8 z_u + \frac{9}{2}(q^u/12)^u\bigr)^4$. Assuming $z_u \le \frac{1}{16 \cdot 2^u} q^{u^2}$, the ratio of the bound on $z_{2u}$ to $\frac{1}{16 \cdot 2^{2u}} q^{4 u^2}$ is
  $$
  16\left(\frac{31}{40}\right)^{\!u}\left(\frac{1}{2} + \frac{9}{2 \cdot 6^u}\right)^{\!4}
  \le 16\left(\frac{31}{40}\right)^{\!16}\left(\frac{1}{2} + \frac{9}{2 \cdot 6^{16}}\right)^{\!4}
  < \frac{1}{50} < 1
  $$
  (certified in `verify.py`). Hence $z_u \le q^{u^2}$ for all $u = 2^j \ge 16$.

For the uniform exponential decay `#6601` eq. (7) needed for free-box limit identification (`#6645` Section 4), given any fixed $A \ge 1$ and large $t$, pick the largest $n_k \le t$ (so $t / n_k < 7/5$) and enlarge from $2 n_k$ to $A t$ (ratio $\le \frac{7}{10} A$), giving $R_t + B_t \le C_A q^{t/s}$ uniformly. Applying the charged-trace Hölder bound $\mathbb{E} W \le 8^{T/n} z_u^{RT/n^2} \le 8^{T/n} q^{RT/(4s^2)}$, sending $u = 2^j \to \infty$ (with $u \ge 16$), and invoking `#6601` (`2-limits.md`) for free-box limit identification proves (T3) for all $R, T \ge 1$ and all coordinate orientations. $\square$

---

## 6. Verification, Tamper Suite, and Open Scope

Running `bash verify.sh` executes the standalone, zero-float, zero-dependency Python 3 stdlib verifier `verify.py` (refusing `-O` with exit code `2`). It verifies:
1. Exact rational Sobolev constants ($C_{\mathrm{Sob}} = 8/5$, $C_{\mathrm{Sob}, D} = 6/5$, $C_{\mathrm{Sob}, N} = 11/5$, $C_{\mathrm{Sob}, 0} = 22/5$), exact 1D Neumann Poincaré constant $1/8$, and 3D discrete Morrey constant $C_M = 120$.
2. Exact rectangular 3D discrete Neumann Gaffney identity on `(1, 2, 2)`, `(2, 3, 4)`, `(3, 5, 4)` using exact integer/rational arithmetic (zero residual).
3. Exact quaternion algebraic identities (`det(A_W) = 1/s`, Hessian eq. (4) with exact coefficients `1` and `-2`, `tr_R3(Ad(q) - I) = -4|Im(q)|^2`, `tr_R3(dQ_2(Y)_{p,e}) = 0` at $U^0 = 1$, quadratic `tr_R3((L-D)_{p,e})`, exact `1 - s = (1-s^2)/2 + (1-s)^2/2`, and exact $\beta \ge A d^4$ / $L(\beta) = \beta^{5/16}$ scaling exponents).
4. Exact 96-bit fixed-point interval proofs of:
   - $D_e \ge 4(\log 2)^2 > 1$ and $\lambda_e < 1/1000$ for all $K \ge 64$,
   - Haar TV prefactor $\frac{29}{20} = 1.45$ (and universal $\frac{49}{5} = 9.8 < 10$ at $\lambda_e \le 1$),
   - `q_eff(rho)` rigorous interval enclosures at $\rho \in \{1/19, 1/20, 10/241, 1/25, 1/30, 1/50\}$, confirming $q_{\mathrm{eff}}(1/19) < 1$, $g_{7/5}(g_{7/5}(1/19)) < 1/5$, and $q_{\mathrm{eff}}(\rho) < q_{7221}(\rho)$ on all of $(0, 10/241]$.
5. Exact Bernoulli contraction margin $\frac{179}{3500} > 0$, exact integer bridges in $[5/4, 7/5]$ for all $s \in [3, 46]$ plus the algebraic proof for $m \ge 47$, and exact `z_u` induction from $u = 16$ for all $C \ge 12$.
6. Exact SHA-256 hash verification of every file listed in `manifest.json`.
7. **18 failing tamper controls** (`TAMPER_TESTS_REJECTED=18/18`), verifying rejection of false Hessian factor-of-2, false `A=P` substitution $1 + x^2$, false `p(qt) <= y^q` at $q = 1$, false cutoff exponent $\beta^{1/3}$ at $\beta \ge A d^4$, false Haar TV prefactor `1.40` (below $e^{141/400}$), false `C_Sob,N = 2`, false `C_Sob,0 = 4`, false `C_M = 110`, false `C_pad = 10` at $u = 16$, false `rho = 1/18 > rho_crit`, false `m = 33` generic 3-step bridge, false `1D` Poincaré denominator `9`, false `g_q` trace of `dQ_2` nonzero claim, false `d_p(U)` identity, false `B` factor without `gamma`, manifest hash mismatch, false plain stationarity $\langle f(0), LY\rangle = 0$ (guarding the leftover $\sum_p (1 - 1/s_p)\langle f_p(0), (LY)_p\rangle$ term), and false `L_max` strict decrease on tied-max boxes such as the cube $(9, 9, 9)$ (guarding Lemma 3.2's $L_1 + L_2 + L_3$ induction).

**Honest open scope:** `YM-C2` asks to prove that for every sufficiently large $b$, there exist uniform $c(b), C(b) > 0$ such that $|\mu W(R, T)| \le C(b) e^{-c(b) RT}$ for all $R, T \ge 1$ in every free-box subsequential limit $\mu$. Theorem 1 improves the unconditional logarithmic perimeter-gain range to $\beta^{5/16}$ (still saturating at fixed $\beta$), and Theorem 2 widens and sharpens the conditional finite-volume area-law test to $\rho \le 1/19$ (still unverified at weak coupling). The full problem `YM-C2` remains open.
