# 7.2. Quadratic variation and continuous local martingales

**확률미분방정식 강의노트(Gerald Tratnau), 2026년 가을학기**

---

참고

- [7.1. Ito's formula without probability (1)](7-1-ito-formula-1.md)
  
- [7.1. Ito's formula without probability (2)](7-1-ito-formula-2.md)

---
## Motivation and Goal
[7.1. Ito's formula without probability (1)](7-1-ito-formula-1.md) 그리고 [7.1. Ito's formula without probability (2)](7-1-ito-formula-2.md)에서는 stochastic process에 대한 확률론적 이론을 사용하지 않고, 순수히 deterministic한 관점에서 pathwise Ito formula / Ito integral을 정의했다.

구체적으로, 연속함수 $X:\mathbb{R}^+\to \mathbb{R}$이 주어졌을 때, $(\star)$를 만족하는 sequence of partition $(\tau_n)$에 대해 quadratic variation $\langle X\rangle$ along $(\tau_n)$이 존재하고 연속이면 $F\in C^2(\mathbb{R})$에 대해

$$F(X_t)-F(X_0)=\int_0^t F'(X_s)dX_s+\frac{1}{2}\int_0^t F''(X_s)d\langle X\rangle_s$$

가 성립함을 밝혔다.

문제는 임의의 연속함수 $X:\mathbb{R}^+\to\mathbb{R}$에 대해 그 quadratic variation $\langle X\rangle$이 항상 존재하는 것은 아니라는 것이다. 또한, quadratic variation은 $(\tau_n)$-variant이므로 어떤 sequence of partitions를 택하느냐에 따라 값이 달라질 수 있다. 또한, pathwise Ito formula를 적용하여 integration along $dX_s$가 가능한 대상(integrand)가 $F\in C^2(\mathbb{R})$에 대해 $F'(X_s)$꼴의 함수뿐이라는 문제도 있다.

-> 더 일반적인 상황에서 stochastic integration theory를 전개하려면 이걸로는 부족하다.

이 문제를 해결하고, 더 일반적인 adapted process $H=(H_s)_{s\ge 0}$과 $M=(M_s)_{s\ge 0}$에 대해

$$\int_0^t H_s dM_s\quad\cdots\quad (7.11)$$

를 $(\tau_n)$-independent non-anticipating Riemann-Stieltjes sum의 probabilistic limit으로 정의하는 것이 이 절의 목표다. 이 절에서 $M$은 infinite variation을 가지되 적절한 조건 하에서 항상 quadratic variation을 가짐을 보일 것이고, 특히 continuous local martingale을 이용하여 $(7.11)$의 적분을 잘 정의하는 것이 관건이다.

Unless otherwise stated, we fix throughout this section a filtered probability space $(\Omega, \mathcal{F}, (\mathcal{F}_t)_{t\ge 0}, \mathbb{P})$ where $(\mathcal{F}_t)_{t\ge 0}$ satisfies the usual conditions, i.e. right-continuous and completed.

## Continuous local martingales
**Definition.** An $(\mathcal{F}_t)_{t\ge 0}$-adapted process $(M_t)_{t\ge 0}$ is called a continuous local martingale (up to $\infty$) if
- $t\mapsto M_t(\omega)$ is continuous on $t\ge 0$ for $\mathbb{P}$-a.e. $\omega\in\Omega$.
- there exists a localizing sequence of stopping times $T_n\nearrow \infty$, $\mathbb{P}$-a.s. as $n\to\infty$ where $(M_{t\wedge T_n})_{t\ge 0}$ is a martingale for each $n\ge 1$.

Note that for a continuous local martingale as above and fixed $t\ge 0$, we always have

$$\lim_{n\to\infty} M_{t\wedge T_n}=M_t,\quad\mathbb{P}\text{-a.s.}$$

주. $T_n\nearrow \infty$이므로 당연하다.
주2. Martingale이면 반드시 local martingale이다 (optional stopping theorem, **Theorem 6.9.** of [6.2. The optional stopping theorem and some applications](6-2-optional-stopping.md)). 그러나 local martingale이라고 해서 그 극한 $M_t:=\lim_{n\to\infty} M_{t\wedge T_n}$이 항상 martingale인 것은 아니다. 사실, $(M_t)_{t\ge 0}$가 local martingale이라는 것에는 $M_t$의 integrability마저도 포함되어 있지 않다.

**Remark.** Obviously, every continuous martingale is a continuous local martingale (by OST again, with $T_n\equiv \infty$). Also, by **Theorem 6.22.** (see [6.3. Doob's inequalities and some applications](6-3-doob-ineq.md)) we get that a bounded continuous local martingale is a martingale. Here, a local martingale $(M_t)_{t\ge 0}$ is called bounded if for some constant $c>0$,

$$\sup_{t\ge 0} |M_t(\omega)|\le c\quad\text{for }\mathbb{P}\text{-a.e. }\omega\in\Omega$$

주. Bounded continuous local martingale이면 유계임에 의해 $\mathcal{L}^2$ convergence -> $\mathcal{L}^1$ convergence를 얻고 그러면 **Theorem 6.22**에 의해 $(M_t)_{t\ge 0}$이 martingale이다.
주2. 애초에 local martingale이 martingale이 되지 않는 이유는 a.s. convergence가 $\mathcal{L}^1$ convergence를 보장하지 않기 때문이었고 ($\mathcal{L}^1$ convergence가 있으면 expectation과 limit을 교환할 수 있어 local martingale이 martingale임을 보일 수 있다), **Theorem 2.12.** diagram을 보면 $(X_n)$이 a.s. converge일 때 $\sup_n |X_n|\in\mathcal{L}^p$이면 $(X_n)$이 converges in $\mathcal{L}^p$임을 알 수 있다. Bounded 조건은 따라서 $\mathcal{L}^1$ convergence를 보장하고, 따라서 bounded continuous local martingale이면 martingale이 된다.

---

### Local martingale이 martingale이 아닌 이유
$(M_t)_{t\ge 0}$이 $(\mathcal{F}_t)$-continuous local martingale이라면
- $t\mapsto M_t(\omega)$ is continuous on $t\ge 0$ for $\mathbb{P}$-a.e. $\omega\in\Omega$.
- there exists a localizing sequence of stopping times $T_n\nearrow \infty$, $\mathbb{P}$-a.s. as $n\to\infty$ where $(M_{t\wedge T_n})_{t\ge 0}$ is a martingale for each $n\ge 1$.

이 성립하고, 특히 두 번째 조건으로부터 $M_{t\wedge T_n}\to M_t$ almost surely임을 얻는다. 그런데 이것이 $(M_t)_{t\ge 0}$ 자체가 martingale임을 보장하는 것은 아니다.

$$\mathbb{E}[M_{t\wedge T_n}\mid\mathcal{F}_s]=M_{s\wedge T_n}$$

의 양변에 $n\to\infty$인 극한을 취할 때, 좌변에서

$$\lim_{n\to\infty} \mathbb{E}[M_{t\wedge T_n}\mid\mathcal{F}_s]\ne\mathbb{E}\Big[\lim_{n\to\infty} M_{t\wedge T_n}\mid\mathcal{F}_s\Big]$$

이기 때문이다. 앞서의 remark에서처럼, $(M_t)_{t\ge 0}$이 bounded라면 DCT에 의해 극한과 expectation의 순서를 바꿀 수 있어 위의 등식이 참이고, 그러면 $(M_t)_{t\ge 0}$이 martingale이 된다.

---

**Remark 7.16.** Let $(M_t)_{t\ge 0}$ be a continuous local martingale (up to $\infty$) such that $M_0=0$. Consider the stopping times

$$R_n(\omega):=\inf\{t>0\mid |M_t(\omega)|>n\},\quad n\ge 1$$

then $R_n(\omega)\nearrow \infty$ as $n\nearrow \infty$ for $\mathbb{P}$-a.e. $\omega\in\Omega$ (for the proof, see Exercise 105). Then for all $n\ge 1$, $(M_{t\wedge R_n})_{t\ge 0}$ is a continuous bounded martingale.

**proof.** By the definition of $R_n(\omega)$, it is clear that $M_{t\wedge R_n}\le n$ for all $t\ge 0$ is clear. Also, that $(M_{t\wedge R_n})_{t\ge 0}$ is an adapted process and continuous is obvious. So we remain to show that $(M_{t\wedge R_n})_{t\ge 0}$ satisfies the martingale property.

Since $M=(M_t)_{t\ge 0}$ is a continuous local martingale, there is a localizing sequence $(T_k)_{k\in\mathbb{N}}$ for $M$. Here we may assume $T_k\le k$ (otherwise, consider $T_k\wedge k$).

주. If $(M_{t\wedge T_k})_{t\ge 0}$ is a martingale, so is $(M_{t\wedge (T_k\wedge k)})_{t\ge 0}$. For convenience, let us denote $M_{t\wedge T_k}$ by $N_t^{(k)}$. Then $M_{t\wedge T_k\wedge k}=N_{t\wedge k}^{(k)}$. Since $N_t^{(k)}$ is a martingale and $S\equiv k$ is a stopping time, we get that $N_{t\wedge S}^{(k)}=N_{t\wedge k}^{(k)}$ is also a martingale by the Optional stopping theroem, (4) (check **Theore 6.9.** of [6.2. The optional stopping theorem and some applications](6-2-optional-stopping.md)). Indeed, $T_k\wedge k$ is a localizing sequence.
주2. Similarly, if $(a_k)$ is a sequence of positive real numbers s.t. $a_k\nearrow\infty$, $(T_k\wedge a_k)_{k\in\mathbb{N}}$ is a localizing sequence hence $(M_{t\wedge (T_k\wedge a_k)})_{t\ge 0}$ is a martingale.
주3. 그러면 왜 굳이 $T_k\wedge k$를 고려하냐? 각 localizing stopping time이 유한하고 bounded이도록 만들면 앞으로 이어나갈 stopping argument가 편해지기 때문이다. 반드시 $T_k\wedge k$를 고려하지 않아도 $(M_{t\wedge T_k})$를 $R_n$에서 정지시키면 같은 결과를 얻지만, $T_k\wedge k$를 고려하면 훨씬 편해진다.

Since $(M_{t\wedge T_k\wedge R_n})_{t\ge 0}$ is a martingale for a stopping time $R_n$ by the OST,

$$M_{s\wedge T_k\wedge R_n}=\mathbb{E}[M_{t\wedge T_k\wedge R_n}\mid \mathcal{F}_s]\quad\Rightarrow\quad \mathbb{E}[M_{s\wedge T_k\wedge R_n};A]=\mathbb{E}[M_{t\wedge T_k\wedge R_n};A]\quad\text{for all }A\in\mathcal{F}_s$$

by definition, for any $0\le s\le t$ and $k\ge 1$. From our assumption $T_k\le k$ and the definition of $R_n$ we get

$$|M_{\tilde{t}\wedge T_k\wedge R_n}|\cdot 1_A\le n$$

주. 이 부분에서 $T_k\wedge k$ 가정이 들어간 것 같은데, 사실 이거 없어도 $\wedge R_n$에 의한 stopping에 의해 같은 결론을 얻을 수 있는거 아닌가...

for any $k\ge 1, \tilde{t}\in\mathbb{R}^+$ and $A\in\mathcal{F}_s$ and then the Lebesgue's DCT applies, getting

$$\mathbb{E}[M_{\tilde{t}\wedge T_k\wedge R_n}; A]\overset{k\to\infty}{\longrightarrow} \mathbb{E}[M_{\tilde{t}\wedge R_n};A]$$

Thus, we get $\mathbb{E}[M_{t\wedge R_n};A]=\mathbb{E}[M_{s\wedge R_n};A]$ for all $A\in\mathcal{F}_s$ hence $\mathbb{E}[M_{t\wedge R_n}\mid\mathcal{F}_s]=M_{s\wedge R_n}$ by definition. This proves that $(M_{t\wedge R_n})_{t\ge 0}$ is a martingale.

## Quadratic variation for continuous local martingales
Let $(M_t)_{t\ge 0}$ be a continuous local martingale on $(\Omega, \mathcal{F}, (\mathcal{F}_t)_{t\ge 0}, \mathbb{P})$ and let $(\tau_n)_{n\in\mathbb{N}}$ be any sequence of partitions of $[0, \infty)$ with the following properties (which we will call $(\star')$ from now on) :
- $\tau_n :=\{0=t_0^{(n)}<t_1^{(n)}<t_2^{(n)}<\cdots\}$,
- $t_k^{(n)}\to \infty$ as $k\to\infty$ and
- the 'modified' mesh $|\tau_n|:=\sup_{i\ge 0}|t_{i+1}^{(n)}-t_i^{(n)}|\to 0$ as $n\to\infty$

주. 기존에 사용하던 조건 $(\star)$과는 $\tau_n$의 정의가 다르다. $(\star)$에서는 $\tau_n$이 유한한 partition이어여서 mesh가 $\sup_{0\le i\le N(\tau_n)-1}$에 대해 정의된 반면, $(\star')$에서는 $\tau_n$이 무한한 partition이고 mesh 역시 $\sup_{i\ge 0}$에 대해 정의된다.

**Definition.** Let

$$V_t^{(n)}:=\sum_{\substack{s\in\tau_n\\s\le t}} (M_{s'\wedge t}-M_{s\wedge t})^2,\quad n\in\mathbb{N}, t\ge 0$$

Here, $s'>s$ denotes the successor of $s$ in $\tau_n$. By truncation with $t$, $V_t^{(n)}$ represents a finite adapted sum for any $t, n$-and note that $t\mapsto V_t^{(n)}$ is $\mathbb{P}$-a.s. continuous for any $n$. Moreover, by changing the substacked index for the sum, we may also write

$$V_t^{(n)}=\sum_{\substack{s\in\tau_n\\s'\le t}} (M_{s'\wedge t}-M_{s\wedge t})^2+(M_t-M_{\delta_n(t)})^2$$

for $\delta_n(t):=\sup\{s\in\tau_n : s\le t\}$.

**Proposition 7.19.** Let $M=(M_t)_{t\ge 0}$ be a continuous local martingale and $(\tau_n)_{n\in\mathbb{N}}$ be a sequence of partitions of $[0, \infty)$ as in $(\star')$. Then there exists a $\mathbb{P}$-a.s. unique continuous increasing $(\mathcal{F}_t)$-adapted process $\langle M\rangle=(\langle M\rangle_t)_{t\ge 0}$ with $\langle M\rangle _0=0$, the so-called quadratic variation of $M$ such that
- $\langle M\rangle_t=\lim_{n\to\infty} V_t^{(n)}$ in probability, locally uniformly in $t\ge 0$ ; that is, for all $t\ge 0$ and $\epsilon>0$ we have

$$\mathbb{P}\left(\sup_{0\le s\le t}\Bigg|V_s^{(n)}-\langle M\rangle_s\Bigg|\ge\epsilon\right)\to 0\quad\text{as}\quad n\to\infty$$

- If $M_0\in \mathcal{L}^2(\Omega, \mathcal{F}, \mathbb{P})$ then $M^2-\langle M\rangle$ is a continuous local martingale.
- If $M_t\in\mathcal{L}^2(\Omega, \mathcal{F}, \mathbb{P})$ for all $t\ge 0$ and if $M$ is a martingale, then $M^2-\langle M\rangle$ is a martingale. In particular, since martingales have constant expectations,

$$\mathbb{E}[M_t^2]=\mathbb{E}[M_0^2]+\mathbb{E}[\langle M\rangle_t],\quad\forall t\ge 0$$

**proof.** The proof is too long and too technical, so here we omit the proof / 이 증명을 지금 보는게 무슨 의미가 있을지 정말 모르겠다 - 애초에 교수님도 그리 말씀하셨고...

주. 핵심은 $M=(M_t)_{t\ge 0}$이 continuous local martingale이면 적절한 sequence of partition에 대해 (사실, 이것도 필요없다) $\mathbb{P}$-a.s. unique $\langle M\rangle$이 존재한다는 것이다. 이때 $\langle M\rangle$은 continuous, increasing, $(\mathcal{F}_t)$-adpated process with $\langle M\rangle_0=0$이며 특히 $V_t^{(n)}\to \langle M\rangle_t$ in probability로 characterize된다.

## Properties of continuous local martingales and covariations
**Remark 7.20.** Recall that convergence in probability implies $\mathbb{P}$-a.s. convergence along some subsequence (Cauchy, see **Theorem 2.30.** of [[해석학 1, 5주차-2026-04-11]]). Since **Proposition 7.19.** (1) suggests that $V_t^{(n)}$ converges to $\langle M\rangle_t$ locally uniformly in probability, i.e.

$$Y_k^{(n)}:=\sup_{0\le t\le n}|V_t^{(n)}-\langle M\rangle_t|\to 0\quad\text{in probability}$$

we may take a subsequence through which $Y_n$ converges to 0 a.s. pointwise. For $n=1$, let $n_k^{(1)}$ be such subsequence. Then we may take a subsequence $n_k^{(2)}$ of $n_k^{(1)}$ such that $Y_k^{(2)}$ converges to 0 a.s. pointwise. Repeatedly, we produce redundant subsequence $n_k^{(i)}$ for $i=1, 2, \ldots$ and choose the diagonal term of $n_k^{(i)}$ to make $n_k=(n_j^{(j)}:j=1, 2, \ldots)$. Then $Y_{n_k}:=\sup_{t\ge 0} |V_t^{(n)}-\langle M\rangle_t|$ converges to 0 a.s. pointwise, hence there exists a subsequence $(n_k)_{k\in \mathbb{N}}$ such that

$$\mathbb{P}(V_s^{(n_k)}\overset{k\to\infty}{\longrightarrow}\langle M\rangle_s \text{ locally uniformly on }[0, \infty))=1$$

Now let

$$\Omega_0 :=\{V_s^{(n_k)}(\omega)\to \langle M\rangle_t(\omega)\text{ locally uniformly on }[0, \infty)\}\cap\{\text{path of }M\text{ and }\langle M\rangle\text{ is continuous}\}$$

then $\mathbb{P}(\Omega_0)=1$. Fix $\omega\in\Omega_0$ and define $X_t:=M_t(\omega)$ for $t\ge 0$, then $X$ is a deterministic continuous function. Here, the QV of $X=(X_t)_{t\ge 0}$ exists since

$$\begin{aligned} &V_t^{(n_k)}(\omega)=\sum_{\substack{s\in\tau_{n_k}\\s\le t}}(X_{s'\wedge t}-X_{s\wedge t})^2=\sum_{\substack{s\in\tau_{n_k}\\s'\le t}}\big[(X_{s'\wedge t}-X_{s\wedge t})^2+\underbrace{(X_t-X_{\delta_n(t)})^2}_{\to 0\text{ as } n_k\to\infty}\big]\\
&\Longrightarrow\quad \lim_{k\to\infty} V_t^{(n_k)}(\omega)=\lim_{k\to\infty}\sum_{\substack{s\in\tau_{n_k}\\s'\le t}}(X_{s'\wedge t}-X_{s\wedge t})^2=\lim_{k\to\infty}\sum_{\substack{s\in\tau_{n_k}\\ s'\le t}}(X_{s'}-X_s)^2=\langle X\rangle_t

\end{aligned}$$

thus $\langle X\rangle_t=\langle M\rangle_t(\omega)$.

주. 두 번째 등호에서 $\delta_n(t)=\sup_{s\in\tau_n}\{s\le t\}$이다. $V_t^(n)$의 정의에서 해당 modification을 다뤘다.

Since the path of $\langle M\rangle$ is a.e. continuous, we get that $\langle X\rangle$ is also a.e. continuous. Hence we may apply all results from **Section 7.1.1.** to $(M_t(\omega))_{t\ge 0}=(\langle X\rangle_t)_{t\ge 0}$ for fixed $\omega\in\Omega_0$.

---

### Pathwise Ito formula를 적용하기 위한 조건
Fix a continuous real-valued function $(X_t)_{t\ge 0}$ with the following properties:

 - $\exists$ a sequence of partitions $(\tau_n)_{n\in\mathbb{N}}$ satisfying $(\star)$ as above such that the quadratic variation along $(\tau_n)_{n\in\mathbb{N}}$ exists for all $t\ge 0$ and such that $t\mapsto \langle X\rangle_t$ is continuous on $[0, \infty)$ where the quadratic variation $\langle X\rangle_t$ is defined by

$$\langle X\rangle_t :=\lim_{n\to\infty}\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}}\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)^2\quad\cdots\quad (7.3)$$

---

**Corollary 7.21.** Let $M$ be a continuous local martingale. Assume $M_0\equiv 0$. by the previous remark, we may apply the pathwise Ito-formula, **Theorem 7.4.** (see [7.1. Ito's formula without probability (1)](7-1-ito-formula-1.md)) and obtain

$$M_t^2-\langle M\rangle_t=2\int_0^t M_s dM_s$$

$\mathbb{P}$-a.s. Hence the continuous local martingale $M^2-\langle M\rangle$ is an Ito integral for $\mathbb{P}$-a.e. path.

이 Remark는 [7.1. Ito's formula without probability (1)](7-1-ito-formula-1.md)에서 다룬 pathwise Ito formula와 probability process를 이어준다. 이 덕에 7.1절에서 다룬 내용을 continuous local martingale에 대한 적분에도 적용할 수 있다.

**proof.** $M=(M_t)_{t\ge 0}$이 continuous local martingale이고, $M_0\equiv 0\in \mathcal{L}^2$이므로 **Proposition 7.19.** (2)에 의해 $M^2-\langle M\rangle$이 continuous local martingale이다. 이때 **Theorem 7.4**에 $F(x)=x^2$을 적용하면

$$M_t^2-M_0^2=M_t^2=2\int_0^t M_s dM_s+\int_0^t d\langle M\rangle_s$$

이 되고 **Lemma 7.3**에 의해

$$\int_0^t g(s)d\langle X\rangle_s=\lim_{n\to\infty}\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}}g(t_i^{(n)})\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)^2\quad\cdots\quad(7.5)$$

이므로

$$\int_0^t d\langle M\rangle_s=\lim_{n\to\infty}\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}} \left(M_{t_{i+1}^{(n)}}-M_{t_i^{(n)}}\right)^2=\langle M\rangle_t$$

가 되어 **Corollary 7.21**을 얻는다.

**Definition.** A continuous adapted process $(A_t)_{t\ge 0}$ is called increasing (resp. of finite variation) if $t\mapsto A_t(\omega)$ is increasing (resp. of finite variation) for $\mathbb{P}$-a.e. $\omega\in\Omega$.

**Corollary 7.23.** Let $M$ be a continuous local martingale. Then $M$ is of finite variation if and only if its paths are constant $\mathbb{P}$-a.s., i.e.

$$\mathbb{P}(M_t=M_0, \forall t\ge 0)=1$$

**proof.** The only if part is trivial. For the if part, consider the continuous local martingale $\widetilde{M}_t=M_t-M_0$. Suppose that $M$ (hence $\widetilde{M}$) is of finite variation (note that the total variation of $M$ and $\widetilde{M}$ is equal). Then since $\widetilde{M}$ has finite total variation, $\langle \widetilde{M}\rangle_t=0$, $\mathbb{P}$-a.s. for all $t\ge 0$. Since $\widetilde{M}^2-\langle \widetilde{M}\rangle$ is a continuous local martingale, we conclude that $\widetilde{M}^2$ itself is a continuous local martingale. Let $T_n\nearrow\infty$ be the localizing sequence of stopping times, then

$$\mathbb{E}[\widetilde{M}_t^2]\le\liminf_{n\to\infty} \mathbb{E}\Big[\widetilde{M}_{t\wedge T_n}^2\Big]=\mathbb{E}[\widetilde{M}_0^2]=0, \quad\mathbb{P}\text{-a.s.}$$

where the first inequality is Fatou's lemma and the next equality is the property of the martingale, since $(\widetilde{M}_{t\wedge T_n}^2)_{t\ge 0}$ is a martingale (hence the expectation is a constant). Thus if $\Omega_t:\{\widetilde{M}_t=0\}$ then $\mathbb{P}(\Omega_t)=1$.

주. $\widetilde{M}$을 사용하지않고 굳이 $\widetilde{M}^2-\langle\widetilde{M}\rangle=\widetilde{M}^2$을 사용한 것은, Fatou's lemma를 적용하기 위해서는 integrand가 nonnegative여야하기 때문이고 그리고 바로 그 때 $\mathbb{E}[\widetilde{M}_t^2]\le 0$으로부터 $\widetilde{M}_t^2=0, \mathbb{P}$-a.e. 임을 알 수 있기 때문이다.
주2. 지금까지 한 것은, 각각의 $t\ge 0$에 대해 $\mathbb{P}(\Omega_t)=1$이고 $\omega\in\Omega_t \Rightarrow \widetilde{M}_t(\omega)=0$인 $\Omega_t$를 잡을 수 있음을 보인 것이다. 그런데 우리가 해야 할 것은 모든 $t\ge 0$에 대한 uniform한 $\Omega$를 잡아 $\omega\in\Omega\Rightarrow \widetilde{M}_t(\omega)=0, \forall t\ge 0$을 보이는 것. 따라서 $t\in \mathbb{Q}\cap [0, \infty)$를 생각한 뒤 countable union을 해주는 과정이 필요하다.

Now let $\widetilde{\Omega}_t=\Omega_t\cap\{\lim_{n} T_n=\infty\}\cap\{t\mapsto \widetilde{M}_t\text{ is continuous on }[0, \infty)\}$ and define $\widetilde{\Omega}=\bigcap_{t\in \mathbb{Q}\cap[0, \infty)}\widetilde{\Omega}_t$ then $\mathbb{P}(\widetilde{\Omega})=1$ and

$$\widetilde{M}_t(\omega)=0\text{ for all }\omega\in\widetilde{\Omega}\text{ and }t\in\mathbb{Q}\cap [0, \infty)$$

but then by the continuity of $t\mapsto \widetilde{M}_t$, we get $\widetilde{M}_t(\omega)$ for all $\omega\in\widetilde{\Omega}$ and $t\ge 0$. Hence

$$\mathbb{P}(\widetilde{M}_t=0, \forall t\ge 0)=\mathbb{P}(\Omega)=1$$

and we are done.

**Corollary 7.24.** Let $M$ be a continuous local martingale with $M_0\in\mathcal{L}^2$. Then $\langle M\rangle$ is the $\mathbb{P}$-a.s. unique increasing continiuous adapted process such that $\langle M\rangle_0=0$ and $M^2-\langle M\rangle$ is a continuous local martingale. In particular, $\langle M\rangle$ is (up to a $\mathbb{P}$-zero set in $\mathcal{F}$) independent of the chosen sequence of partitions $(\tau_n)_{n\in\mathbb{N}}$.

**proof.** Let $A, B$ be two such processes, then $M^2-A$ and $M^2-B$ are both continuous local martingales. Hence, $B-A$ is a continuous local martingale (w.r.t. $(\mathcal{F}_t)$). Furthermore, $B-A$ has finite variation since $A, B$ are increasing (increasing이면 finite variation을 가짐이 명백하다. increasing인 함수의 합과 차 역시 finite variation을 가진다). Then by the previous corollary,

$$\mathbb{P}(B_t-A_t=B_0-A_0=0, \forall t\ge 0)=1$$

so we are done ($\langle M\rangle$ is $\mathbb{P}$-a.s. unique).

**Definition.** Let $M, N$ be continuous local martingales. Then define the covariation process of $M, N$ by polarization through

$$\langle M, N\rangle_t:=\frac{1}{2}(\langle M+N\rangle_t-\langle M\rangle_t-\langle N\rangle_t), \quad t\ge 0$$

**Proposition 7.27.** Let $M, N$ be continuous local martingales. Then $\langle M, N\rangle$ is $\mathbb{P}$-a.s. uniquely determined by the following:
- $\langle M, N\rangle$ is $\mathbb{P}$-a.s. continuous, of finite variation and $\langle M, N\rangle_0=0$.
- $M\cdot N-\langle M, N\rangle$ is a continuous local martingale where $M\cdot N=(M_t\cdot N_t)_{t\ge 0}$.

In particular, $\langle M, N\rangle\equiv 0$ if and only if $M\cdot N$ is a local martingale.

**proof.** Use polarization identity.

Finally, we present conditions for a continuous local martingale to be a martingale.

**Proposition 7.29.** The following hold for a continuous local martingale $(M_t)_{t\ge 0}$ on $(\Omega, \mathcal{F}, (\mathcal{F}_t)_{t\ge 0}, \mathbb{P})$.
- If $\sup_{s\le t}|M_s|\in\mathcal{L}^1$ for all $t\ge 0$ then $(M_t)_{t\ge 0}$ is a martingale.
- The following two conditions, (a) and (b) are equivalent:

(a) $M$ is a martingale and $\mathbb{E}[M_t^2]<\infty$ for all $t\ge 0$.
(b) $M_0\in\mathcal{L}^2$ and $\mathbb{E}[\langle M\rangle_t]<\infty$ for all $t>0$.

**proof.** (1) Consider a localizing sequence $T_n\nearrow \infty$ for $M=(M_t)_{t\ge 0}$. Then $M_{t\wedge T_n}\to M_t$ as $n\to\infty$ $\mathbb{P}$-a.s. and then $(M_{t\wedge T_n})_{n\ge 1}$ is dominated by integrable factor as

$$\sup_{n\ge 1} |M_{t\wedge T_n}|\le \sup_{s\le t}|M_s|\in\mathcal{L}^1$$

주. Recall that a.s. convergence of $(X_n)_{n\ge 1}$ with $\sup_n |X_n|\in\mathcal{L}^p$ implies $\mathcal{L}^p$-convergence of $(X_n)$ for $p\ge 1$ (**Theorem 2.12.** of [[2. Basic probability theory, (1)]]).

hence $M_{t\wedge T_n}\to M_t$ in $\mathcal{L}^1$ and then

$$\lim_{n\to\infty}\mathbb{E}[M_{t\wedge T_n}\mid \mathcal{F}_s]\overset{\text{DCT}}{=}\mathbb{E}\Big[\lim_{n\to\infty} M_{t\wedge T_n}\mid\mathcal{F}_s\Big]=\mathbb{E}[M_t\mid\mathcal{F}_s]=\lim_{n\to\infty} M_{s\wedge T_n}=M_s$$

and getting that $M=(M_t)_{t\ge 0}$ is a martingale.

(2) $(a)\Rightarrow (b)$ : Recall that **Proposition 7.19.** (3) states that if $M_t\in\mathcal{L}^2(\Omega, \mathcal{F}, \mathbb{P})$ for all $t\ge 0$ and if $M$ is a martingale, then $M^2-\langle M\rangle$ is a martingale. Then

$$\mathbb{E}[M_t^2-\langle M\rangle_t]=\mathbb{E}[M_0^2-\langle M\rangle_0]$$

and $\langle M\rangle_0=0$, we get that $\mathbb{E}[\langle M\rangle_t]=\mathbb{E}[M_t^2]-\mathbb{E}[M_0^2]<\infty$ so we are done.

$(b)\Rightarrow (a)$ : Now suppose (b) is true. For a continuous local martingale $M=(M_t)_{t\ge 0}$, **Proposition 7.19.** (2) implies that $M^2-\langle M\rangle$ is also a continuous local martingale as $M_0\in\mathcal{L}^2$ (assumption of (b)). Let $S_n\nearrow\infty$ and $U_n\nearrow\infty$ be localizing sequences of $M$ and $M^2-\langle M\rangle$ then $T_n=S_n\wedge U_n$ is a common localizing sequence that makes both $(M_{t\wedge T_n})$ and $(M^2_{t\wedge T_n}-\langle M\rangle_{t\wedge T_n})$ martingale. Then

$$\mathbb{E}[M_{t\wedge T_n}^2]=\mathbb{E}[M_0^2]+\mathbb{E}[\langle M\rangle_{t\wedge T_n}]\le \mathbb{E}[M_0^2]+\mathbb{E}[\langle M\rangle_t]<\infty$$

주. 첫 번째 부등식은 $\langle M\rangle_{t\wedge T_n}\le \langle M\rangle_t$ since QV is increasing이므로 성립한다.

since $\mathbb{E}[\langle M\rangle_t]<\infty$ for all $t\ge 0$ by the assumption of (b). Fatou's lemma implies

$$\mathbb{E}\Big[\sup_{s\le t}|M_s|^2\Big]\le \liminf_{n\to\infty}\mathbb{E}\Big[\sup_{s\le t}|M_{s\wedge T_n}|^2\Big]$$

주. $X_n:=\sup_{s\le t}|M_{s\wedge T_n}|^2\to \sup_{s\le t}|M_s|^2$ $\mathbb{P}$-a.s.이므로 좌변에서 $\liminf_n X_n=\sup_{s\le t}|M_s|^2$이다.
주2. $\sup_{s\le t}|M_{s\wedge T_n}|=\sup_{s\le t\wedge T_n} |M_s|$이고 $T_n\nearrow$이니 따라서 $X_n$은 increasing sequence이고, 그러면 Fatou's lemma 대신 MCT를 적용할 수 있어

$$\mathbb{E}\Big[\sup_{s\le t}|M_s|^2\Big]=\lim_{n\to\infty}\mathbb{E}\Big[\sup_{s\le t}|M_{s\wedge T_n}|^2\Big]$$

를 얻는다. 단, 이러나 저러나 결과는 같다.

and then Doob's $\mathcal{L}^p$- inequality implies

$$\mathbb{E}\Big[\sup_{s\le t}|M_{s\wedge T_n}|^2\Big]\le 4\mathbb{E}[M_{t\wedge T_n}^2]\le 4(\mathbb{E}[M_0^2]+\mathbb{E}[\langle M\rangle_t])<\infty$$

hence finally getting $\mathbb{E}\Big[\sup_{s\le t}|M_s|^2\Big]<\infty$. Then $\sup_{s\le t}|M_s|\in\mathcal{L}^2$ for all $t\ge 0$ and since $\mathcal{L}^2\subset\mathcal{L}^1$ in a finite measure space, we get $\sup_{s\le t}|M_s|\in\mathcal{L}^1$ then (1) shows that $M$ is a martingale and we are done.

**Remark.** In fact, $(b)\Rightarrow (a)$ is almost direct from Exercise 109 : if $M$ is a continuous local martingale and $M_0\in\mathcal{L}^2$ then

$$\mathbb{E}\Big[\sup_{0\le s\le t} |M_s|^2\Big]\le 4\left(\mathbb{E}[\langle M\rangle_t]+\mathbb{E}[M_0^2]\right)$$

which is a key inequality for the proof. The key to the solution of Exercise 109 is the stopping identity for the quadratic variation, $\langle M^{T_n}\rangle_s=\langle M\rangle _{s\wedge T_n}$. Here, for a stopping time $T$ and a stochastic process $X=(X_t)_{t\ge 0}$ we define $X^T:=(X_t^T)_{t\ge 0}:=(X_{t\wedge T})_{t\ge 0}$.

**solution.** Similar to $R_n(\omega)$ for above **Remark 7.16.** define the sequence of stopping times $(T_n)_{n\ge 1}$ by

$$T_n:=\inf\{s>0 : |M_s-M_0|>n\},\quad n\ge 1$$

then again, **Remark 7.16.** implies that $T_n\nearrow \infty$, $\mathbb{P}$-a.s. as $n\to\infty$ and that $(M_{s\wedge T_n}-M_0)_{s\ge 0}$ is a bounded continuous martingale. Since $M_0\in\mathcal{L}^2$, we conclude that $(M_{s\wedge T_n})_{s\ge 0}$ is itself a continuous bounded martingale. Now by the definition of $T_n$, we have $|M_{s\wedge T_n}-M_0|\le n$ so

$$|M_{s\wedge T_n}|\le |M_{s\wedge T_n}-T_n|+|M_0|\le n+|M_0|\in\mathcal{L}^2$$

Applying Doob's $\mathcal{L}^p$ maximal inequality (check [6.3. Doob's inequalities and some applications](6-3-doob-ineq.md))

$$\|\sup_{s\le t}|M_s|\|_p\le\frac{p}{p-1}\|M_t\|_p$$

for $p=2$ on $(M_{s\wedge T_n})_{s\ge 0}$, we get

$$\mathbb{E}[\sup_{s\le t}M_{s\wedge T_n}^2]\le 4\mathbb{E}[M_{t\wedge T_n}^2]$$

Since $(M_{t\wedge T_n})_{t\ge 0}$ is a martingale with $M_{t\wedge T_n}\in\mathcal{L}^2$ for all $t\ge 0$, by **Proposition 7.19** (3) we have

$$\mathbb{E}[M_{t\wedge T_n}^2]\le \mathbb{E}[\langle M^{T_n}\rangle _t]+\mathbb{E}[M_0^2]$$

Now applying the stopping identity for quadratic variation, we get

$$\mathbb{E}[\sup_{s\le t}M_{s\wedge T_n}^2]\le 4\left(\mathbb{E}[\langle M\rangle_{t\wedge T_n}]+\mathbb{E}[M_0^2]\right)$$

Since $\sup_{s\le t} M_{s\wedge T_n}^2=\sup_{s\le t\wedge T_n} M_s^2$ and $\langle M\rangle _{t\wedge T_n}$ increases monotonely on $n$, taking $n\nearrow \infty$ we get $\mathbb{E}[\sup_{s\le t} M_s^2]\le 4(\mathbb{E}[\langle M\rangle_t]+\mathbb{E}[M_0^2])$ by the MCT so we are done.

#probability #Analysis 
