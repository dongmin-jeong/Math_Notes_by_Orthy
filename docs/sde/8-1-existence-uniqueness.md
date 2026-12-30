# 8.1. Existence and uniqueness of Ito SDEs

**확률미분방정식 강의노트(Gerald Tratnau), 2026년 가을학기**

---

참고

- [7.1. Ito's formula without probability (1)](7-1-ito-formula-1.md)
- 
- [7.1. Ito's formula without probability (2)](7-1-ito-formula-2.md)
- 
- [7.2. Quadratic variation and continuous local martingales](7-2-qv-local-martingale.md)
- 
- [7.3. Construction of the stochastic integral and Ito-formula (1)](7-3-consturcting-stochastic-integral-1.md)
- 
- [7.3. Construction of the stochastic integral and Ito-formula (2)](7-3-constructing-stochastic-integral-2.md)

---

## Stochastic differential equations
### Solving SDE
Fix a filtered probability sapce $(\Omega, \mathcal{F}_\infty, (\mathcal{F}_t)_{t\ge 0}, \mathbb{P})$ that satisfies the usual conditions. Let $(B_t)_{t\ge 0}$ be an $(\mathcal{F}_t)$-Brownian motion starting from zero. Let $\sigma : \mathbb{R}^+\times \mathbb{R}\to \mathbb{R}$, the dispersion coefficient and $b:\mathbb{R}^+\times\mathbb{R}\to \mathbb{R}$, the drift coefficient be measurable functions. Let $\xi : \Omega\to \mathbb{R}$, an $\mathcal{F}_0$-measurable r.v. be the initial condition. A solution to the stochastic differential equation

$$\begin{cases} dX_t=\sigma(t, X_t)dB_t+b(t, X_t)dt \\ X_0=\xi \end{cases}\quad\cdots\quad (8.1)$$

is a continuous $(\mathcal{F}_t)$-adapted stochastic process $X=(X_t)_{t\ge 0}$ that satisfies for all $t\ge 0$ :

$$\int_0^t (|\sigma(s, X_s)|^2+|b(s, X_s)|)ds<\infty,\quad\mathbb{P}\text{-a.s.}\quad\cdots\quad (8.2)$$

and

$$X_t=\xi+\int_0^t \sigma(s, X_s)dB_s+\int_0^t b(s, X_s)ds,\quad\mathbb{P}\text{-a.s.}\quad\cdots\quad (8.3)$$

The integral $\int_0^t b(s, X_s)ds$ has to be understood for $\mathbb{P}$-a.e. path as a Lebesgue-Stieltjes integral while $\int_0^t \sigma(s, X_s)dB_s$ is a stochastic integral as defined in [7.3. Construction of the stochastic integral and Ito-formula (1)](7-3-consturcting-stochastic-integral-1.md) and [7.3. Construction of the stochastic integral and Ito-formula (2)](7-3-consturcting-stochastic-integral-2.md) since $\sigma(\cdot, X_\cdot)\in\overline{\mathcal{E}}^{B}_{\text{loc}, 2}$ and $B\in\mathring{\mathcal{M}}_{c, \text{loc}}$. The condition $(8.2)$ just ensures the existence of the integrals in $(8.3)$. In particular, $(8.2)$ and $(8.3)$ imply that $(X_t)_{t\ge 0}$ is a continuous semimartingale to which we can apply **Theorem 7.47.**

주. 식 $(8.3)$이 존재하려면 주어진 두 적분이 각각 수렴해야 한다. 먼저

$$\int_0^t |b(s, X_s)|ds<\infty \quad\Longrightarrow\quad \int_0^t b(s, X_s)ds<\infty$$

는 명백하다. 다음으로

$$\int_0^t |\sigma(s, X_s)|^2 ds<\infty$$

라 하자. Brownian motion $B=(B_t)$에 대하여 $\langle B\rangle_t=t$이므로, 이는 곧 $\int_0^t \sigma(s, X_s)^2 d\langle B\rangle_s<\infty$를 의미하고 (locally square integrable), 그러면 $X$가 continuous and adapted이고 $\sigma$는 measurable이니 $\sigma(\cdot, X_\cdot)$가 predictable이고, $\sigma(\cdot, X_\cdot)\in\overline{\mathcal{E}}^{B}_{\text{loc}, 2}$를 얻는다. 따라서 $\sigma, b$가 $(8.2)$를 만족하면 $(8.3)$의 적분이 모두 잘 정의된다.
주2. 확률미분방정식 $(8.1)$의 해는 식 $(8.2)$와 $(8.3)$을 동시에 만족하는 $X=(X_t)_{t\ge 0}$으로 주어진다. 이때 $(8.3)$에서

$$M_t=\int_0^t\sigma(s, X_s)dB_s=:(\sigma.B)_s\in \mathring{\mathcal{M}}_{c, \text{loc}}$$

이고 ([7.3. Construction of the stochastic integral and Ito-formula (2)](7-3-consturcting-stochastic-integral-2.md), **Proposition 7.43.**)

$$A_t=\int_0^t b(s, X_s)ds \quad\Rightarrow\quad \operatorname{Var}(A_t)=\sup_\tau\sum_{t_i\in\tau} |A_{t_{i+1}}-A_{t_i}| \le\int_0^t |b(s, X_s)|ds<\infty$$

이므로 $A_t$는 finite variation process이므로 $X_t=X_0+M_t+A_t$는 semimartingale이다.

### Existence and uniqueness of the solution of SDE
**Example 8.1.** For $\sigma, \mu, x_0\in \mathbb{R}$ solve

$$\begin{cases} dX_t=\sigma X_tdB_t+\mu X_t dt \\ X_0=x_0\end{cases}$$

**Idea for finding a solution.** Similar to the heuristics for deterministic ODE, we first consider $\log (X_t)$ and apply Ito's formula in order to simplify the local martingale and dirft parts. Then

$$ dF(X_t)=F'(X_t)dX_t+\frac{1}{2}F''(X_t)d\langle X\rangle_t \quad\Longrightarrow\quad d\log X_t=\frac{1}{X_t}dX_t-\frac{1}{2X_t^2}d\langle X\rangle_t$$

and for the first term, we get

$$\frac{1}{X_t}dX_t=\frac{1}{X_t}(\sigma X_t dB_t+\mu X_tdt)=\sigma dB_t+\mu dt$$

For the second term, since the local martingale part of $X$ is

$$M_t=\int_0^t \sigma X_s dB_s$$

and

$$\langle X\rangle_t=\langle M\rangle_t=\int_0^t \sigma^2 X_s^2 d\langle B\rangle_s=\int_0^t\sigma^2 X_s^2 ds$$

we get that $d\langle X\rangle_t=\sigma^2 X_t^2 dt$. Hence

$$-\frac{1}{2X_t^2}d\langle X\rangle_t=-\frac{\sigma^2}{2}dt$$

so finally, $d\log X_t=\sigma dB_t+(\mu-\sigma^2/2)dt$ and then we get

$$\log X_t=\log x_0+\sigma B_t+\left(\mu-\frac{\sigma^2}{2}\right)t$$

by integrating both sides. Hence this is a candidate for our solution to the SDE above. However, $F(x)=\log x\notin C^2(\mathbb{R})$, $\log x_0$ may not be defined and so is $\frac{1}{X_t} dX_t$ so this is not a proof of the existence of the SDE.

해의 존재성을 엄밀히 보이기 위하여, 우리는 거꾸로 $X_t$를 잡고 그 $X_t$가 SDE를 만족시키는지 검토한다.

**Claim (Existence) :** $X_t=x_0e^{\sigma B_t+\left(\mu-\frac{\sigma^2}{2}\right)t}$ for $t\ge 0$ solves the SDE above.

**proof.** Let $(B_t)_{t\ge 0}$ be an $(\mathcal{F}_t)$-Brownian motion starting from zero on a filtered probability space $(\Omega, \mathcal{F}_\infty, (\mathcal{F}_t)_{t\ge 0}, \mathbb{P})$ that satisfies the usual conditions (and such BM indeed exists : see **Example 5.2.** of the lecture note), then $B\in\mathring{\mathcal{M}}_{c, \text{loc}}$. Choosing such a BM, $(X_t)_{t\ge 0}$ is $(\mathcal{F}_t)$-adapted and $\mathbb{P}$-a.s. continuous. Clearly, the coefficients $\sigma(s, x)=\sigma x$ and $b(s, x)=\mu x$ satisfy the integrability condition $(8.2)$.

Hence it remains to show $(8.3)$ for the given SDE. Let

$$Z_t:=\sigma B_t+\left(\mu-\frac{\sigma^2}{2}\right)t$$

for $t\ge 0$ and $F(x):= x_0e^x$ for $x\in\mathbb{R}$, then $F\in C^2(\mathbb{R})$ and $Z$ is clearly a semimartingale so by Ito's formula (**Theorem 7.47.**) we have

$$\begin{aligned} X_t &= F(Z_t)\\
&=F(Z_0)+\int_0^t F'(Z_s)\sigma dB_s+\int_0 F'(Z_s)\left(\mu-\frac{\sigma^2}{2}\right)ds+\frac{1}{2}\int_0^t F''(Z_s)\sigma^2 ds\\
&=x_0+\int_0^t X_s \sigma dB_s+\int_0^t X_s\left(\mu-\frac{\sigma^2}{2}\right)ds+\frac{1}{2}\int_0^t X_s\sigma^2 ds\\
&=x_0+\int_0^t \sigma X_s dB_s+\int_0^t \mu X_s ds\end{aligned}$$

since $M_t=\sigma B_t \Rightarrow dM_t=\sigma dB_t, d\langle M\rangle_t=\sigma^2 dt$ and $A_s=(\mu-\sigma^2/2)t \Rightarrow  dA_s=(\mu-\sigma^2/2)ds$. And this is precisely $(8.3)$ so $X_t$ is the solution of the given SDE, showing the existence of a solution to the SDE.

**Uniqueness :** Let $X, Y$ be two solutions (=processes) to the given SDE, i.e. defined on the same filtered probability space with same initial condition $\mathbb{P}(X_0=x_0=Y_0)=1$ and same BM $B$. Then $\mathbb{P}(X_t=Y_t)=1$ for all $t\ge 0$.

**proof.** Apply Ito's formula with $F(x)=x^2$ to the continuous semimartingale $X-Y$ (since $X, Y$ are semimartingales themselves) then from

$$dX_t=\sigma X_t dB_t+\mu X_t dt\quad\text{and}\quad dY_t=\sigma Y_t dB_t+\mu Y_t dt$$

we obtain $d(X_t-Y_t)=\sigma(X_t-Y_t) dB_t+\mu(X_t-Y_t)dt$ where $\sigma (X_t-Y_t)dB_t$ is a continuous local martingale part and $\mu(X_t-Y_t)dt$ is a finite variation part. Then $\mathbb{P}$-a.s. for any $t\ge 0$ (fist for all rational $t\ge 0$ and then for all $t\ge 0$ by continuity of $X$ and $Y$)

$$\begin{aligned} (X_t-Y_t)^2&=2\int_0^t (X_s-Y_s) d(X_s-Y_s)+\langle X-Y\rangle_t\\
&=2\int_0^t (X_s-Y_s)^2 \sigma dB_s+2\int_0^t (X_s-Y_s)^2 \mu ds+\int_0^t \sigma^2 (X_s-Y_s)^2 ds\end{aligned}$$

since

$$\langle X-Y\rangle_t=\Bigg\langle \int_0^\cdot \sigma(X_s-Y_s)dB_s\Bigg\rangle_t=\int_0^t \sigma^2(X_s-Y_s)^2 ds$$

by **Lemma 7.34.** (2) of [7.3. Construction of the stochastic integral and Ito-formula (1)](7-3-consturcting-stochastic-integral-1.md).

주. 해당 보조정리는

$$\langle H.M\rangle_t=\int_0^t H_s^2 d\langle M\rangle_s$$

임을 보인다.
주2. 여기서 보인건 각 $t$에 대해 $(X_t-Y_t)^2=\text{RHS}$가 $\mathbb{P}$-a.s. 성립함이다. 각 유리수에 대해 1의 확률로 해당 식이 성립하는 집합을 모두 합집합하여 전체 유리수에 대해 해당 식이 성립하도록 하는 확률 1의 사건을 구성하고, 그 뒤 $X, Y$의 연속성을 이용하면 모든 $t\ge 0$에 대해 $\omega\in \Omega_0$이면 $(X_t(\omega)-Y_t(\omega))^2=\text{RHS}(\omega)$가 되도록 하는 확률 1의 사건 $\Omega_0$를 구성할 수 있다.

The above equality also holds $\mathbb{P}$-a.s. with $t$ replaced by $t\wedge R_n$ where $R_n\nearrow \infty$ are appropriate stopping times, i.e. $R_n=\inf\{t\ge 0 : |X_t-Y_t|\ge n\}$ so that

$$\left(\int_0^{t\wedge R_n}(X_s-Y_s)^2 \sigma dB_s\right)_{t\ge 0}$$

is a martingale and $(X_{t\wedge R_n}-Y_{t\wedge R_n})^2$ is bounded for all $n\ge 1$ (for details, see proof of **Proposition 8.6.** below). Thus taking expectations, we get

$$\begin{aligned} \mathbb{E}[(X_{t\wedge R_n}-Y_{t\wedge R_n})^2] &= (2\mu+\sigma^2)\mathbb{E}\Bigg[\int_0^{t\wedge R_n}(X_s-Y_s)^2 ds\Bigg]\\
&=(2\mu+\sigma^2)\int_0^t \mathbb{E}[(X_{s\wedge R_n}-Y_{s\wedge R_n})^2]ds\end{aligned}$$

for every $n\ge 1$ since

$$\int_0^t (X_s-Y_s)^2 \sigma dB_s=:(H.B)_t\text{ is a local martingale}\quad \Longrightarrow\quad (H.B)_{t\wedge R_n}\text{ is a martingale}$$

hence

$$\mathbb{E}\Bigg[\int_0^{t\wedge R_n}(X_s-Y_s)^2\sigma dB_s\Bigg]=0$$

주. 기댓값과 적분의 위치를 바꿀 수 있는 것은 integrand가 positive이므로 바로 Fubini's theorem을 쓰면 바로 나온다 (정확히는 Tornelli's theorem).

Then the uniqueness follows from Gronwall's lemma :

---

**Lemma 8.2. (Gronwall's lemma)** Let $g:[0, T] \to \mathbb{R}$ be continuous, $h:[0, T]\to\mathbb{R}$ be integrable and $\beta\ge 0$. If

$$0\le g(t)\le h(t)+\beta \int_0^t g(s)ds,\quad \forall t\in [0, T]$$

then

$$0\le g(t)\le h(t)+\beta \int_0^t h(s)e^{\beta(t-s)} ds,\quad\forall t\in [0, T]$$

and if $h$ is an increasing function, then $g(t)\le h(t)e^{\beta t}$ for all $t\in [0, T]$.

**proof.** Here we omit the proof : 증명 자체는 확률미분방정식과는 별 관련이 없다.

---

Continuing the proof of uniqueness, let

$$g_n(t)=\mathbb{E}[(X_{t\wedge R_n}-Y_{t\wedge R_n}^2)]=(2\mu+\sigma^2)\int_0^t \mathbb{E}[(X_{s\wedge R_n}-Y_{s\wedge R_n})]ds$$

and $\beta=\max\{2\mu+\sigma^2, 0\}$. Taking $h(t)=0$, we get $g=g_n$ is continuous in $t\ge 0$, $h$ is integrable and $\beta\ge 0$ so we may apply Gronwall's lemma. Then

$$0\le g_n(t)\le 0+\beta\int_0^t g_n(t)$$

for all $t\ge 0$ we get $0\le g_n(t)\le 0$ hence $g_n(t)=0$, concluding $\mathbb{P}(X_{t\wedge R_n}-Y_{t\wedge R_n})=1$. Now taking $n\to\infty$, we get $\mathbb{P}(X_t-Y_t)=1$ as desired.

**Example 8.3.** (1) Non-uniqueness, i.e. more than one solution :

Consider the following SDE

$$\begin{cases} dX_t=3X_t^{2/3} dB_t+3X_t^{1/3}dt \\ X_0=0\end{cases}$$

For $\alpha>0$, let $F_\alpha(x)=(x-\alpha)^3 1_{[\alpha, \infty)} (x)$. Then $F_\alpha\in C^2(\mathbb{R})$. Applying Ito's formula for $F_\alpha$, we find that $\{F_\alpha : \alpha>0\}$ is the solution of the given SDE thus it has more than one solution.

(2) Explosion in finite time :

Consider the following SDE

$$\begin{cases} dX_t=X_t^2 d B_t+X_t^3 dt \\ X_0=1\end{cases}$$

With the heuristic using Ito's formula for $1/X_t$, we get

$$\begin{aligned} d\left(\frac{1}{X_t}\right)&=-\frac{1}{X_t^2} dX_t+\frac{1}{2}\frac{2}{X_t^3} d\langle X\rangle_t \\
&=-d B_t-X_t dt+ X_t dt=-dB_t\end{aligned}$$

since the local martingale part of $X_t$ is $M_t=\int_0^t X_s^2 dB_s$ then

$$\langle M\rangle_t=\langle X\rangle_t=\langle X^2.B\rangle_t=\int_0^t X_s^4 dB_s \quad\Longrightarrow\quad d\langle X\rangle_t=X_t^4 d\langle B\rangle_t=X_t^4 dt$$

Thus $1/X_t-X_0=1/X_t-1=-B_t$, concluding $X_t=1/(1-B_t)$ as our candidate for the solution. Similar to **Example 8.1.** we may indeed prove that $X_t=1/(1-B_t)$ is a solution of the given SDE, but only up to the first hitting time $\sigma_{\{1\}}:=\inf\{t>0 \mid B_t=1\}$. A detailed proof is left as an exercise (해의 검증은 시험기간에 연습문제로 풀이하는 것으로 하자).

-> But since the solution explodes at finite time as $\mathbb{P}(\sigma_{\{1\}}<\infty)=1$, the solution $X_t=1/(1-B_t)$ is not a global solution. However, it does not mean that the given SDE has no global solution. To answer this, we need following propositions.

주. $\forall t\ge 0$에서 주어진 SDE를 만족시키는 process를 global solution of the SDE라고 한다.

**Question.** Are there conditions that guarantee existence, in particular non-explosion and uniqueness of a solution?

### Uniqueness of the solution of SDE
**Definition.** A measurable function $g:\mathbb{R}^+\times \mathbb{R}\to \mathbb{R}$ is said to satisfy a Lipschitz condition in $x$ if for any $T>0$, there exists a constant $K_T>0$ such that

$$|g(s, x)-g(s, y)|\le K_T |x-y|,\quad \forall 0\le s\le T, x, y\in\mathbb{R}$$

**Definition.** Pathwise uniqueness is said to hold for the SDE $(8.1)$, if whenever $(X_t)$ and $(Y_t)$ are two solutions to $(8.1)$ on $(\Omega, \mathcal{F}_\infty, (\mathcal{F}_t)_{t\ge 0}, \mathbb{P})$ with same BM $B=(B_t)_{t\ge 0}$ and $\mathbb{P}(X_0=Y_0)=1$ then $\mathbb{P}(X_t=Y_t, \forall t\ge 0)=1$.

**Proposition 8.6.** Suppose that $\sigma, b$ satisfy both a Lipschitz condition in $x$, then pathwise uniqueness holds for

$$\begin{cases} dX_t=\sigma(t, X_t)dB_t+b(t, X_t)dt \\ X_0=\xi \end{cases}\quad\cdots\quad (8.1)$$

**proof.** Let $X, Y$ be two solutions of $(8.1)$ with $\mathbb{P}(X_0=Y_0)=1$. We claim that

$$\mathbb{P}(X_t=Y_t, \forall t\ge 0)=1$$

기본 전략 : local martingale을 적절히 stopping하여 martingale으로 만든 뒤, martingale의 기댓값이 임의의 시각에 대해 0임을 이용한다. 따라서 적절한 stopping time을 정의하고 $Z_t=X_t-Y_t$의 local martingale part를 stopping해야 한다.

Define the stopping time $T_n :=\inf\{t>0 : |X_t-Y_t|>n\}$ then $T_n$ is indeed a stopping time with $T_n\nearrow \infty$. For the semimartingale $X-Y$, applying Ito's formula (**Theorem 7.47.**) for $F(x)=x^2\in C^2(\mathbb{R})$ we get

$$\begin{aligned} (X_s-Y_s)^2&=2\int_0^t (X_s-Y_s) d(X_s-Y_s) +\langle X-Y\rangle_t\\
&=2\int_0^t (X_s-Y_s)(\sigma(s, X_s)-\sigma(s, Y_s))dB_s\\
&\quad+2\int_0^t (X_s-Y_s)(b(s, X_s)-b(s, Y_s))ds+\int_0^t (\sigma(s, X_s)-\sigma(s, Y_s))^2 ds \end{aligned}$$

$\mathbb{P}$-a.s. for all rational $t\ge 0$ and then for all $t\ge 0$ by the continuity. Here, note that

$$\begin{aligned} \langle X-Y\rangle_t&=\Bigg\langle \int_0^\cdot (\sigma(s, X_s)-\sigma(s, Y_s)dB_s\Bigg\rangle_t \\ &=\langle (\sigma(\cdot, X_\cdot)-\sigma(\cdot, Y_\cdot)).B\rangle_t=\int_0^t (\sigma(s, X_s)-\sigma(s, Y_s))^2 ds\end{aligned}$$

Then since the identity holds for all $t\ge 0$, it also holds if we replace $t$ by $t\wedge T_n$. In particular, a continuous local martingale

$$M_t=\int_0^{t\wedge T_n} (X_s-Y_s)(\sigma(s, X_s)-\sigma(s, Y_s))dB_s,\quad t\ge 0$$

is indeed a continuous maringale. To see this, we need **Proposition 7.29.** of [7.2. Quadratic variation and continuous local martingales](7-2-qv-local-martingale.md) :  a continuous local martingale $M$ is a continuous martingale with $\mathbb{E}[M_t^2]<\infty$ for all $t\ge 0$ if $M_0\in\mathcal{L}^2$ and $\mathbb{E}[\langle M\rangle_t]<\infty$ for all $t\ge 0$. Since $M_0=0$ and from the Lipschitz condition of $\sigma$ in $x$,

$$\langle M\rangle_t=\int_0^{t\wedge T_n} (X_s-Y_s)^2(\sigma(s, X_s)-\sigma(s, Y_s))^2 ds\le K_t^2\int_0^{t\wedge T_n} (X_s-Y_s)^4 ds\le K_t^2 n^4 t$$

hence $\mathbb{E}[\langle M\rangle_t]<\infty$ for all $t\ge 0$ and $M$ is a martingale. Moreover, $(X_{t\wedge T_n}-Y_{t\wedge T_n})^2$ is bounded by $n^2$ hence by the continuity of $Z=X-Y$ and DCT, we see that

$$g(t):=\mathbb{E}[(X_{t\wedge T_n}-Y_{t\wedge T_n})^2]$$

is a continuous function in $t\ge 0$.

Now let $T>0$ be arbitrary (Lipschitz condition을 사용하기 위하여 $T>0$을 고정해야 했다). Taking expectations and using the Lipschitz condition and the fact that $M$ is a martingale, we get for all $t\le T$ and $n$ that

$$\begin{aligned}\mathbb{E}[(X_{t\wedge T_n}-Y_{t\wedge T_n})^2] &= 2\mathbb{E}[M_t]+2\mathbb{E}\Bigg[\int_0^{t\wedge T_n} (X_s-Y_s)(b(s, X_s)-b(s, Y_s))ds\Bigg]\\
&\quad+\mathbb{E}\Bigg[\int_0^{t\wedge T_n} (\sigma(s, X_s)-\sigma(s, Y_s))^2 ds\Bigg] \\
&\le 2K_T \mathbb{E}\Bigg[\int_0^{t\wedge T_n} (X_s-Y_s)^2 ds\Bigg]+K_T^2\mathbb{E}\Bigg[\int_0^{t\wedge T_n}(X_s-Y_s)^2 ds\Bigg]\\
&=(2K_t+K_T^2)\mathbb{E}\Bigg[\int_0^{t}(X_{s\wedge T_n}-Y_{s\wedge T_n})^2 ds\Bigg]\\
&= (2K_T+K_T^2)\int_0^t \mathbb{E}[(X_{s\wedge T_n}-Y_{s\wedge T_n})^2] ds\end{aligned}$$

where the last equality is by Fubini's theorem (to be precise, Tornelli's theorem). Then applying **Lemma 8.2. (Gronwall)** for $g(t):=\mathbb{E}[(X_{t\wedge T_n}-Y_{t\wedge T_n})^2]$ and $\beta=2K_T+K_T^2>0, h(t)=0$ we get that $g(t)=0$ for all $t\le T$. Since our choice of $T$ was arbitrary, we have $g(t)=0$ for all $t\ge 0$ and then taking $n\to\infty$, we get $\mathbb{P}(X_t=Y_t, \forall t\ge 0)=1$ as desired.

### Existence of the solution of SDE
For the existence, in particular non-explosion of a solution, we have to impose some growth condition on the coefficients. The proof of existence is similar to the corresponding proof for ODE(ordinary differential equation). Note also that our typical examples in **Example 8.3.** were just simple modification of the well-known examples in the theory of ODEs :

(1) : $dX_t/dt=3X_t^{2/3}, X_0=0$ with the solutions $X_t^\alpha = (t-\alpha)^3 1_{[\alpha, \infty)}(t)$
(2) : $dX_t/dt=X_t^2, X_0=1$ with the exploding solution $X_t=1/(1-t)$

**Definition.** A measurable function $g:\mathbb{R}^+\times \mathbb{R}\to\mathbb{R}$ is said to satisfy a linear growth condition in $x$, if for any $T>0$ there exists a constant $C_T>0$ such that

$$|g(s, x)|\le C_T(1+|x|),\quad \forall 0\le s\le T, x\in\mathbb{R}\quad\cdots\quad (8.7)$$

Since for all $x\ge 0$, $1+x^2\le (1+x)^2\le 2(1+x^2)$ holds, it follows that $(8.7)$ is equivalent with : for any $T>0$ there exists a constant $C_T'>0$ such that

$$|g(s, x)|^2\le C_T'(1+x^2),\quad \forall 0\le s\le T, x\in\mathbb{R}$$

**Theorem 8.8.** Let $\sigma, b$ satisfy both a Lipschitz and a linear growth condition in $x$. Let $\mathbb{E}[\xi^2]<\infty$. Then the SDE

$$\begin{cases} dX_t=\sigma(t, X_t)dB_t+b(t, X_t)dt \\ X_0=\xi \end{cases}\quad\cdots\quad (8.1)$$

has a pathwise unique solution.

**proof.** **Step 1. (Picard's iteration)** First, assume $\sigma, b$ are bounded in space (first coordinate를 space variable, second coordinate를 time variable로 이해하고 있다) for convenience, i.e. for any $T>0$ there exists some $\tilde{C}_T$ with

$$\sup_{x\in\mathbb{R}, s\le T}(|\sigma(s, x)|+|b(s, x)|)\le \tilde{C}_T<\infty$$

Fix an arbitrary $T>0$ and then we proceed by Picard iteration as in the ODEs. Define $X_t^0=\xi$ for $t\le T$ and inductively define

$$X_t^{i+1}:=\xi+\int_0^t \sigma(s, X_s^i) d B_s+\int_0^t b(s, X_s^i)ds,\quad i=0, 1, 2, \ldots$$

for $t\le T$.

주. 일반적인 ODE

$$\begin{cases} x'(t)=f(t, x(t)) \\ x(0)=x_0\end{cases}$$

에서 Picard iteration은 $x^{(0)}(t)=x_0$에 대해

$$x^{(n+1)}(t)=x_0+\int_0^t f(s, x^{(n)}(s))ds$$

로 귀납적으로 정의된다. ODE에서는, Lipschitz condition과 Gronwall's lemma를 이용하여 해의 존재성과 유일성을 보이는데, SDE에서도 같은 논리로 pointwise unique solution의 존재성을 보이게 되는 것이다. ODE에서와 달리 SDE에서의 Picard iteration은 SDE 자체의 drift term이 추가되어 있는 모습까지 발견할 수 있다.

Then $(X_t^{i+1})_{t\in [0, T]}$ is continuous and indeed adapted since the stochastic integral term is itself continuous local martingale and the Lebesgue-Stieltjes integral term is adapted by the Fubini-Tornelli theorem (그 중 measurability에 관한 명제). For $i\ge 1$, define $F_t$ and $G_t$ by

$$X_t^{i+1}-X_t^i =\underbrace{\int_0^t \big(\sigma(s, X_s^i)-\sigma(s, X_s^{i-1})\big)dB_s}_{=: F_t}+\underbrace{\int_0^t \big(b(s, X_s^i)-b(s, X_s^{i-1})\big)ds}_{=: G_t}$$

and for $i\ge 0$, let

$$g_i(t):=\mathbb{E}\Big[\sup_{s\le t}|X_s^{i+1}-X_s^i|^2\Big]$$

then using Doob's inequality, **Proposition 7.19.** (3) of [7.2. Quadratic variation and continuous local martingales](7-2-qv-local-martingale.md), **Lemma 7.43.** (3) of [7.3. Construction of the stochastic integral and Ito-formula (2)](7-3-consturcting-stochastic-integral-2.md), the Lipschitz condition and Fubini we get for $i\ge 1$ that

$$\begin{aligned} \mathbb{E}\Big[\sup_{r\le t}|F_r|^2\Big] &\le 4\mathbb{E}[|F_t|^2]&&(\text{Doob})\\
&=4\left(\mathbb{E}[|F_0|^2]+\mathbb{E}[\langle F\rangle_t]\right)&&(\textbf{Proposition 7.19.})\\
&=4\mathbb{E}\Bigg[\int_0^t |\sigma(s, X_s^i)-\sigma(s, X_s^{i-1})|^2 ds\Bigg] &&(\textbf{Lemma 7.43.})\\
&\le 4K_T^2\int_0^t \mathbb{E}[|X_s^i-X_s^{i-1}|^2] ds &&(\text{Lipschitz, Fubini})\\
&\le 4K_T^2 \int_0^t g_{i-1}(s)ds &&(8.10)\end{aligned}$$

Also, using Cauchy-Schwarz we get for $H_s:=b(s, X_s^i)-b(s, X_s^{i-1})$ that

$$|G_r|^2=\Bigg|\int_0^r 1\cdot H_s ds\Bigg|^2\le \left(\int_0^r 1^2 ds\right)\left(\int_0^r |H_s|^2 ds\right)=r\int_0^r |H_s|^2 ds \le t\int_0^t |H_s|^2 ds$$

for any $0\le r\le t$. Then similarly as before, we get for $i\ge 1$ that

$$\begin{aligned} \mathbb{E}\Big[\sup_{r\le t}|G_r|^2\Big] &\le t\mathbb{E}\Bigg[\int_0^t |H_s|^2 ds\Bigg] && (\text{Cauchy-Schwarz})\\
&\le tK_T^2 \int_0^t \mathbb{E}[|X_s^i-X_s^{i-1}|^2] ds &&(\text{Lipschitz, Fubini})\\
&\le tK_T^2 \int_0^t g_{i-1}(s)ds &&(8.11)\end{aligned}$$

Since $(a+b)^2=a^2+2ab+b^2\le 2(a^2+b^2)$ for $a, b\in\mathbb{R}$, by $(8.10)$ and $(8.11)$ we have

$$\begin{aligned} g_i(t)&=\mathbb{E}\Big[\sup_{s\le t}|X_s^{i+1}-X_s^i|^2\Big]\\
&\le 2\mathbb{E}\Big[\sup_{s\le t}|F_s|^2\Big]+2\mathbb{E}\Big[\sup_{s\le t}|G_s|^2\Big]\\
&\le C(1+t)\int_0^t g_{i-1}(s)dx\end{aligned}$$

for some constant $C=C(T)>0$. Now for $i=0$, similar to $(8.10)$ and $(8.11)$ but using the boundedness of $\sigma, b$ on $[0, T]\times \mathbb{R}$ instead of the Lipschitz condition, we may show that there exists $D=D(T)>0$ such that

$$g_0(t)=\mathbb{E}\Big[\sup_{s\le t} |X_s^1-\xi|^2\Big]=\mathbb{E}\Bigg[\sup_{s\le t} \Bigg|\int_0^s \sigma(u, \xi)dB_u+\int_0^s b(u, \xi)du\Bigg|^2\Bigg]\le D(1+t)$$

Then we get for $i=1$,

$$g_1(t)=C(1+t)\int_0^t D(1+s)ds\le C(1+t)\cdot D\frac{(1+t)^2}{2}$$

for all $t\le T$. Inductively,

$$g_2(t)=C^2(1+t)^2\int_0^t D\frac{(1+s)^2}{2}ds\le C^2(1+t)^2\cdot D\frac{(1+t)^3}{3!}$$

and so on, getting

$$g_i(t)\le C^i (1+t)^i \cdot D\frac{(1+t)^{i+1}}{(i+1)!},\quad i=0, 1, 2, \ldots$$

for all $t\le T$ with $C=C(T)>0, D=D(T)>0$. Then

$$\mathbb{E}\Bigg[\sum_{i=0}^\infty\sup_{s\le T}|X_s^{i+1}-X_s^i|\Bigg]\le\sum_{i=0}^\infty g_i(T)^{1/2}<\infty$$

where the first inequality used Cauchy-Schwarz and Tornelli's theorem (Tornelli to exchange the order of expectation and infinite sum on the RHS) and the second inequality used comparison and ratio test for

$$a_i:=\frac{(C\cdot(1+T)^2){i/2}}{\sqrt{(i+1)!}}$$

Then this shows that $\sum_{i=0}^\infty \sup_{s\le T}(X_s^{i+1}-X_s^i)$ converges $\mathbb{P}$-a.s. and hence $(X_s^i)_{i\ge 0}$ is uniform Cauchy in $C([0, T])$ (under the supremum norm). Then since $C([0, T])$ is complete, there is a process $(X_t)_{t\ge 0}$ such that

$$\sup_{s\le T}|X_s-X_s^i|\overset{i\to\infty}{\longrightarrow} 0,\quad \mathbb{P}\text{-a.s.}$$

for any $T>0$ and this $X=(X_t)_{t\ge 0}$ is adapted (as it is a pointwise limit of the adapted process) and continuous (as uniform limit preserves continuity).

Now by Doob's inequality and the boundedness of $\sigma$, we get

$$\int_0^t \sigma(s, X_s^i) dB_s \overset{i\to\infty}{\longrightarrow} \int_0^t \sigma(s, X_s) dB_s, \quad\text{locally uniformly in probability}$$

Since

$$\int_0^t b(s, X_s^i) ds \overset{i\to\infty}{\longrightarrow} \int_0^t b(s, X_s)ds,\quad \mathbb{P}\text{-a.s. i.e. pointwise}$$

from

$$\int_0^t \sigma(s, X_s^i) d B_s=X_t^{i+1}-\xi-\int_0^t b(s, X_s^i)ds,\quad i=0, 1, 2, \ldots$$

we get that the limit $\lim_{i\to\infty}\int_0^t \sigma(s, X_s^i) dB_s$ exists and is $\int_0^t \sigma(s, X_s) dB_s$.

주. $\int_0^t \sigma(s, X_s^i) dB_s\to \int_0^t \sigma(s, X_s) dB_s$로의 확률수렴을 알고 있을 때 $\int_0^t b(s, X_s^i) ds \to \int_0^t b(s, X_s)ds$가 점별로 수렴함과 $X=(X_t)$가 존재함으로부터 (for all $i\ge 0$) $\int_0^t \sigma(s, X_s^i) dB_s$의 극한이 존재함을 알게 되고, 그러면 그 극한은 반드시 확률수렴값이 되어야 하므로 $\int_0^t \sigma(s, X_s^i) dB_s\to \int_0^t \sigma(s, X_s) dB_s$가 $\mathbb{P}$-a.s. 수렴이 되어야 한다고 결론 내리는 것이다.

Therefore we have an existence, and then the Lipschitz condition implies that the solution is pathwise unique by **Proposition 8.6.** before.

주. 이렇게 $\sigma, b$가 Lipschitz이고 bounded in space인 경우 $(8.1)$로 주어진 SDE 해의 존재성과 유일성을 증명하였다. 이제 $\sigma, b$가 bounded in space인 경우를 확장하여 linear growth condition을 가진 경우로 일반화해야 하지만, 이 경우는 생략하기로 한다.

For the general case when $\sigma, b$ has linear growth condition in $x$, we omit the proof. For the detailed proof, see the lecture note.
