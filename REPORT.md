# Technical Report: Resolution of Questions 1.3, 1.4, and 1.8 from arXiv:2109.11299

## 1. Target Source & Literature Audit (2021–2026)

- **Target Paper:** M. Jin, H. Miao, and Q. Li, On some open problems concerning strong $d$-spaces and super $\mathrm{H}$-sober spaces, arXiv:2109.11299 (September 2021).
- **Origin of Questions 1.3–1.9:** X. Xu, On $\mathrm{H}$-sober spaces and $\mathrm{H}$-sobrifications of $`T_0`$ spaces, Topology Appl. 289 (2021) 107548 (arXiv:2003.07737), where positive answers were proved under the additional hypothesis that the $R$-subset system $\mathrm{H}$ satisfies *property $M$*, and the general case (without property $M$) was posed as open problems.
- **Why Questions 1.3, 1.4, and 1.8 Remained Open:**
  In Section 4 of arXiv:2109.11299 (and its later journal version M. Jin and Q. Li, The answers to some questions on $\mathrm{H}$-sober spaces, Filomat 38:30 (2024), 10809–10817), the authors claimed positive answers to Questions 1.3–1.8 solely by invoking their Proposition 4.7 ("every $R$-subset system satisfies property $M$") together with Xu's property-$M$ theorems. However, Proposition 4.7's proof defines $`f : P_S(X) \to P_S(X)`$ by $f(K) = \ua(K \cap A)$, which is **not well-defined* when $K \cap A = \emptyset$ since $K(X)$ consists of nonempty* compact saturated subsets.
- **Exclusion Scope:** Proposition 4.7 and Question 1.5 are explicitly excluded here (covered by PR #4726).
- **2021–2026 Literature Audit:** Systematic web and arXiv searches across Xu, Huang, Bao, Zhang, Jin, Miao, Li, Wen, and Zhao through December 2026 (including Bao–Zhang–Xu 2022 arXiv:2204.08703, Jin–Li 2024 Filomat, and Xu–Huang Nov 2026 arXiv:2611.05214) confirm **zero** prior proof or disproof of Questions 1.3, 1.4, or 1.8 in the general setting (without property $M$).

## 2. Exact Statements Disproved

We refute the following three open questions from Section 1 of arXiv:2109.11299:

- **Question 1.3:** Let $`\mathrm{H} : \mathbf{Top}_0 \to \mathbf{Set}`$ be an $R$-subset system (may not have property $M$) and $`\{X_i \mid i \in I\}`$ a family of super $\mathrm{H}$-sober spaces. Is the product space $`\prod_{i \in I} X_i`$ super $\mathrm{H}$-sober?
  - **Resolution:** **NO.** Even for a two-factor product $X \times X$ of a single super $\mathrm{H}$-sober space $X$, $X \times X$ need not be super $\mathrm{H}$-sober.
- **Question 1.4:** Let $`\mathrm{H} : \mathbf{Top}_0 \to \mathbf{Set}`$ be an $R$-subset system, $T$ a $`T_0`$ space and $Y$ a super $\mathrm{H}$-sober space. Is the function space $`\mathbf{Top}_0(T, Y)`$ equipped with the topology of pointwise convergence super $\mathrm{H}$-sober?
  - **Resolution:** **NO.** Taking $T = \{0, 1\}$ (2-point discrete $`T_0`$ space) and $Y = X$, $`\mathbf{Top}_0(T, X) \cong X \times X`$ is not super $\mathrm{H}$-sober.
- **Question 1.8:** For an $R$-subset system $`\mathrm{H} : \mathbf{Top}_0 \to \mathbf{Set}`$, is $\mathbf{SH\text{-}Sob}$ reflective in $`\mathbf{Top}_0`$? Or equivalently, for any $`T_0`$ space $W$, does the super $\mathrm{H}$-sobrification of $W$ exist?
  - **Resolution:** **NO.** The $`T_0`$ space $X \times X$ has no super $\mathrm{H}$-sobrification.

## 3. Mathematical Construction and Proof

### 3.1. The Base Space $X$
Let $`X = (\mathbb{N}, \tau_{\mathrm{upper}})`$, where $`\tau_{\mathrm{upper}} = \{\emptyset\} \cup \{\ua n \mid n \in \mathbb{N}\}`$ and $\ua n = \{m \in \mathbb{N} \mid n \le m\}$.
- $X$ is $`T_0`$ with specialization order equal to the usual order $\le$ on $\mathbb{N}$.
- Every nonempty compact saturated subset of $X$ has the form $\ua m$ for a unique $m \in \mathbb{N}$ (by well-ordering of $\mathbb{N}$ and saturation).
- In the Smyth power space $`P_S(X)`$, the specialization order is reverse inclusion: $`\ua m \le_{P_S(X)} \ua n \iff \ua n \subseteq \ua m \iff m \le n`$.

### 3.2. The Irreducible Chain $`A_0`$ in $`Z_0 = P_S(X \times X)`$
In the product space $X \times X$, define for each $n \in \mathbb{N}$:
$$K_n := \{(a, b) \in \mathbb{N} \times \mathbb{N} \mid n \le a \text{ or } 1 \le b\} = (\ua n \times \ua 0) \cup (\ua 0 \times \ua 1),$$
and define:
$$R_0 := \{(a, b) \in \mathbb{N} \times \mathbb{N} \mid 1 \le b\} = \ua 0 \times \ua 1.$$
1. Each $`K_n`$ and $`R_0`$ is open (hence saturated), nonempty (contains $(0, 1)$), and compact (covered by the open neighborhoods of $(n, 0), (0, 1)$ for $`K_n`$, and of $(0, 1)$ for $`R_0`$). Thus $`K_n, R_0 \in K(X \times X) = Z_0`$.
2. Since $`R_0 \subseteq K_{n+1} \subseteq K_n`$ for all $n \in \mathbb{N}$, in the specialization order of $`Z_0 = P_S(X \times X)`$ we have:
   $$K_0 \le_{Z_0} K_1 \le_{Z_0} K_2 \le_{Z_0} \cdots \le_{Z_0} R_0.$$
3. Because $`A_0 := \{K_n \mid n \in \mathbb{N}\}`$ is a nonempty chain in the specialization order, $`A_0 \in \mathrm{Irr}(Z_0)`$.

### 3.3. The $R$-Subset System $`\mathrm{H}_{\mathrm{ce}}`$
For every $`T_0`$ space $W$, define:
$$\mathrm{H}_{\mathrm{ce}}(W) := S(W) \cup \{ f(A_0) \mid f : Z_0 \to W \text{ continuous} \}.$$
Since singletons are irreducible, continuous images of irreducible sets are irreducible, and compositions of continuous maps are continuous, $`\mathrm{H}_{\mathrm{ce}} : \mathbf{Top}_0 \to \mathbf{Set}`$ is a valid $R$-subset system.

### 3.4. Proof that $X$ is Super $`\mathrm{H}_{\mathrm{ce}}`$-Sober
Let $`\mathcal{B} \in \mathrm{H}_{\mathrm{ce}}(P_S(X))`$.
- If $\mathcal{B} = \{K\}$ is a singleton, then $\overline{\mathcal{B}} = \overline{\{K\}}$.
- If $`\mathcal{B} = f(A_0)`$ for a continuous map $`f : Z_0 \to P_S(X)`$:
  Since $f$ is continuous, it is monotone with respect to the specialization order. From $`K_n \le_{Z_0} R_0`$ for all $n \in \mathbb{N}$, we obtain $`f(K_n) \le_{P_S(X)} f(R_0)`$ for all $n \in \mathbb{N}$. Writing $`f(R_0) = \ua M`$ and $`f(K_n) = \ua k_n`$, reverse inclusion gives $`k_n \le M`$ for all $n \in \mathbb{N}$. Hence $`\{k_n \mid n \in \mathbb{N}\}`$ is a nonempty bounded subset of $\mathbb{N}$ and attains a maximum $`k_{n_0}`$. Then $`f(K_n) \le_{P_S(X)} f(K_{n_0})`$ for all $n \in \mathbb{N}$, so $`\overline{f(A_0)} = \overline{\{f(K_{n_0})\}}`$.

Thus $`P_S(X)`$ is $`\mathrm{H}_{\mathrm{ce}}`$-sober, i.e., $X$ is super $`\mathrm{H}_{\mathrm{ce}}`$-sober.

### 3.5. Proof that $X \times X$ is NOT Super $`\mathrm{H}_{\mathrm{ce}}`$-Sober (Disproves Question 1.3)
Taking $`f = \mathrm{id}_{Z_0}`$, we have $`A_0 \in \mathrm{H}_{\mathrm{ce}}(P_S(X \times X))`$. Suppose for contradiction that $`\overline{A_0} = \overline{\{K^\}}`$ in $`P_S(X \times X)`$ for some $K^ \in K(X \times X)$.
- For every $n \in \mathbb{N}$, $`\Box K_n`$ is open in $`P_S(X \times X)`$ (since $`K_n`$ is open in $X \times X$) and contains $`K_n \in A_0`$. Hence $`K^ \in \Box K_n`$, i.e., $`K^ \subseteq K_n`$.
- Therefore $`K^ \subseteq \bigcap_{n \in \mathbb{N}} K_n = R_0`$ (for any $(a, b) \in K^$, $`(a, b) \in K_{a+1}`$ forces $1 \le b$).
- Since $`\Box R_0`$ is open in $`P_S(X \times X)`$ and contains $`K^*`$, there must exist $n \in \mathbb{N}$ with $`K_n \in \Box R_0`$, i.e., $`K_n \subseteq R_0`$.
- Contradiction: $`(n, 0) \in K_n`$ while $`(n, 0) \notin R_0`$.

### 3.6. Disproof of Question 1.4
Let $T = \{0, 1\}$ with the discrete topology. Every map $T \to X$ is continuous, and the evaluation map $\varphi \mapsto (\varphi(0), \varphi(1))$ is a homeomorphism $`\mathbf{Top}_0(T, X) \cong X \times X`$ (with the topology of pointwise convergence on $`\mathbf{Top}_0(T, X)`$). Since super $\mathrm{H}$-sobriety is a topological invariant and $X \times X$ is not super $`\mathrm{H}_{\mathrm{ce}}`$-sober, $`\mathbf{Top}_0(T, X)`$ is not super $`\mathrm{H}_{\mathrm{ce}}`$-sober.

### 3.7. Disproof of Question 1.8
Suppose for contradiction that $X \times X$ has a super $`\mathrm{H}_{\mathrm{ce}}`$-sobrification $\langle \widehat{X \times X}, \mu \rangle$. Since $X$ is super $`\mathrm{H}_{\mathrm{ce}}`$-sober, the projections $`\pi_1, \pi_2 : X \times X \to X`$ factor through $\mu$ as $`\pi_1^ \circ \mu = \pi_1`$ and $`\pi_2^ \circ \mu = \pi_2`$. Then $`g := (\pi_1^*, \pi_2^*) : \widehat{X \times X} \to X \times X`$ is continuous and satisfies $`g \circ \mu = \mathrm{id}_{X \times X}`$. Hence $`(\mu \circ g) \circ \mu = \mu = \mathrm{id}_{\widehat{X \times X}} \circ \mu`$, so by uniqueness of the universal factorization, $`\mu \circ g = \mathrm{id}_{\widehat{X \times X}}`$. Thus $X \times X \cong \widehat{X \times X}$ is super $`\mathrm{H}_{\mathrm{ce}}`$-sober, contradiction.

## 4. Lean 4 Formalization Summary

- **Toolchain:** `leanprover/lean4:v4.36.0` (`Init`-only, zero external imports).
- **File:** `Main.lean` (verified clean with zero warnings and zero errors).
- **Main Theorems & Axioms:**
  - `SuperHSoberCounterexample.question_1_3_false`: `[propext, Classical.choice, Quot.sound]`
  - `SuperHSoberCounterexample.question_1_4_false`: `[propext, Classical.choice, Quot.sound]`
  - `SuperHSoberCounterexample.question_1_8_false`: `[propext, Classical.choice, Quot.sound]`
- **Independent Verification:** `verify_all.py` checks `lean-toolchain`, scans for zero banned tokens and zero external imports, verifies finite-truncation combinatorics for $N = 2, \dots, 7$, compiles `Main.lean` with Lean 4 `v4.36.0`, and verifies the exact `#print axioms` output.
