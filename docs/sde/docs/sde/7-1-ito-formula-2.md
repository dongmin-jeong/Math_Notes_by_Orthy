# 7.1. Ito's formula without probability (2)

**확률미분방정식 강의노트(Gerald Tratnau), 2026년 가을학기**

---

참고
- [7.1. Ito's formula without probability (1)](sde/7-1-ito-formula-1.md)

---

## The $d$-dimensional pathwise Ito-formula and covariation
From now on, let $X, Y : \mathbb{R}^+\to\mathbb{R}$ be continuous with continuous quadratic variations $\langle X\rangle, \langle Y\rangle$ along the same sequence of partitions $(\tau_n)_{n\in\mathbb{N}}$ where $(\tau_n)_{n\in\mathbb{N}}$ is any sequence as in $(\star)$ (check [7.1. Ito's formula without probability (1)](sde/7-1-ito-formula-1.md)).

**Definition.** If

$$\langle X, Y\rangle _t:=\lim_{n\to\infty} \sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}} \left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)\left(Y_{t_{i+1}^{(n)}}-Y_{t_i^{(n)}}\right)$$

exists for $t\ge 0$ then it is called the covariation of $X$ and $Y$ along $(\tau_n)_{n\in\mathbb{N}}$ and is denoted by $\langle X, Y\rangle$.

**Lemma 7.8.** The followings are equivalent.
- $\langle X, Y\rangle$ exists and is continuous along $(\tau_n)_{n\in\mathbb{N}}$.
- $\langle X+Y\rangle$ exists and is continuous along $(\tau_n)_{n\in\mathbb{N}}$.

In either case, we have the poloarization identity, i.e.

$$\langle X, Y\rangle=\frac{1}{2}(\langle X+Y\rangle-\langle X\rangle-\langle Y\rangle)$$

and if $\langle X, Y\rangle$ exists we have $|\langle X, Y\rangle|\le \langle X\rangle^{1/2}\langle Y\rangle^{1/2}$.

**proof.** Clear -> covariance와 quadratic variation의 정의식을 이용하여 비교하면 곧바로 나온다.

**Example 7.9.** Let $(X_t)_{t\ge 0}, (Y_t)_{t\ge 0}$ be independent standard Brownian motions on $(\Omega, \mathcal{F}, \mathbb{P})$. Then for any sequence of partition $(\tau_n)_{n\in\mathbb{N}}$ as in $(\star)$, there exists a subsequence $(\tau_{n_k})_{k\in\mathbb{N}}$ such that $\langle X, Y\rangle (\omega)$ exists along $(\tau_{n_k})_{k\in\mathbb{N}}$ for $\mathbb{P}$-a.e. $\omega\in\Omega$ and

$$\langle X, Y\rangle(\omega)=0,\quad \mathbb{P}\text{-a.s. }\omega\in\Omega$$

**proof.** Here we adapt

$$Z_t:=\frac{1}{\sqrt{2}}(X_t+Y_t)$$

for $t\ge 0$ then we may show that $(Z_t)_{t\ge 0}$ is also a standarad Brownian motion (see Exercise 102) then $\mathbb{P}(\langle X\rangle_t=\langle Y\rangle_t=\langle Z\rangle_t=t, \forall t\ge 0)=1$ along some subsequence $(\tau_{n_k})_{k\in\mathbb{N}}$. since for the Brownian motion $(B_t)_{t\ge 0}$ we have $\langle B\rangle_t=t, \mathbb{P}$-a.e. Therefore, we have

$$\langle X+Y\rangle_t=2\langle Z\rangle_t=2t$$

for all $t\ge 0, \mathbb{P}$-a.e. (첫 번째 등식 역시 quadratic variation의 정의식으로부터 바로 나온다) along $(\tau_{n_k})_{k\in\mathbb{N}}$. Then the polarization identity of the previous lemma applies, concluding

$$\langle X, Y\rangle_t(\omega)=0$$

along $(\tau_{n_k})_{k\in\mathbb{N}}$.

**Theorem 7.10. ($d$-dimensional pathwise Ito formula)** Let $X:\mathbb{R}^+\to\mathbb{R}^d$ with $X=(X^1, \ldots, X^d)$ be continuous with continuous covariations $\langle X^k, X^l\rangle$ for $k, l=1, \ldots, d$ along the sequence of partitions $(\tau_n)_{n\in\mathbb{N}}$ that satisfies $(\star)$. Let $(\cdot, \cdot)$ denote the Euclidean inner product on $\mathbb{R}^d$. Then for $F\in C^2(\mathbb{R}^d)$ and $t\ge 0$,

$$F(X_t)-F(X_0)=\int_0^t(\nabla F(X_s), dX_s)+\frac{1}{2}\sum_{k, l=1}^d\int_0^t\frac{\partial^2 F}{\partial x_k\partial x_l}(X_s)d\langle X^k, X^l\rangle_s$$

where

$$\int_0^t (\nabla F(X_s), dX_s):=\lim_{n\to\infty} \sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}} \left(\nabla F\left(X_{t_i^{(n)}}\right), X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)$$

is called the pathwise multidimensional Ito integral.

**proof.** Here we omit the proof ; just make sure that the formula holds.

**Remark 7.11.** Let $X=(X^1, \ldots, X^d)$ be as in **Theorem 7.10.**

(1) For $F\in C^2(\mathbb{R}^d)$ and $t\ge 0$, we have

$$
\begin{aligned}
\int_0^t (\nabla F(X_s), dX_s)
&:= \lim_{n\to\infty}
\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}}
\left(
\nabla F\left(X_{t_i^{(n)}}\right),
X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}
\right)\\
&= \lim_{n\to\infty}
\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}}
\sum_{k=1}^d
\frac{\partial F}{\partial x_k}
\left(X_{t_i^{(n)}}\right)
\left(X_{t_{i+1}^{(n)}}^k-X_{t_i^{(n)}}^k\right)\\
&= \lim_{n\to\infty}
\sum_{k=1}^d
\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}}
\frac{\partial F}{\partial x_k}
\left(X_{t_i^{(n)}}\right)
\left(X_{t_{i+1}^{(n)}}^k-X_{t_i^{(n)}}^k\right).
\end{aligned}$$

주. 세 번째 등식은 $\sum_{k=1}^d$가 유한합이므로 $\sum$끼리 위치를 교환할 수 있어 참이다.

but we cannot interchange $\sum_{k=1}^d$ with the limit, since we do not know whether for every $k$ the limit exists. However, if the $X^k$'s are semimartingales then the limit can be interchanged with the sum $\sum_{k=1}^d$ for a.e. path by choosing an adequate subsequence $(\tau_{n_k})_{k\in\mathbb{N}}$ (to see this, check **Proposition 7.45.** that will be presented below).

(2) For $F\in C^1(\mathbb{R}^d)$, the function $t\mapsto F(X_t)$ has continuous quadratic variation along $(\tau_n)_{n\in\mathbb{N}}$ and for $t\ge 0$ it equals

$$\langle F(X_t)\rangle_t=\sum_{k, l=1}^d \int_0^t \frac{\partial F}{\partial x_k}(X_s)\frac{\partial F}{\partial x_l}(X_s) d\langle X^k, X^l\rangle_s$$

**proof.** Again, we omit the proof and keep in mind that the formula holds.

**Corollary 7.12. (Ito product rule)** Let $X, Y$ be continuous with continuous quadratic variations $\langle X\rangle, \langle Y\rangle$ along $(\tau_n)_{n\in\mathbb{N}}$ that satisfies $(\star)$. Suppose $\langle X, Y\rangle$ exists and is continuous along $(\tau_n)_{n\in\mathbb{N}}$ and that there exists either

$$\lim_{n\to\infty}\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}} X_{t_i^{(n)}}\left(Y_{t_{i+1}^{(n)}}-Y_{t_i^{(n)}}\right)=:\int_0^t X_s dY_s$$

주. **Lemma 7.4.** ([7.1. Ito's formula without probability (1)](sde/7-1-ito-formula-1.md))에서 정의한 integral w.r.t. $dY_x$의 정의를 그대로 쓴 식이다.

or

$$\lim_{n\to\infty}\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}} Y_{t_i^{(n)}}\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)=:\int_0^t Y_s dX_s$$

for some $t\ge 0$. Then both of these limits exist and

$$X_tY_t -X_0Y_0=\int_0^t X_s dY_s+\int_0^t Y_s dX_s+\langle X, Y\rangle_t$$

주. 어떤 한 $t_0\ge 0$에 대해 $\int_0^{t_0} X_s dY_s$ 혹은 $\int_0^{t_0} Y_s dX_s$ 중 하나가 존재하면, 바로 그 $t_0\ge 0$에 대해 다른 적분도 존재한다는 말이다. $t_0\ge 0$에 대해 두 적분 중 하나가 존재할 때 다른 모든 $t\ge 0$에 대해서도 적분값이 존재한다는 것이 아니며, 따라서 $X_tY_t-X_0Y_0$에 관한 마지막 식 역시 바로 그 $t_0\ge 0$에 대해서만 성립한다는 것이 보장된다.

**proof.** Here we omit the proof.

**Theorem 7.13. (Time-dependent pathwise Ito formula)** Let $X$ be continuous with continuous $\langle X\rangle$ along $(\tau_n)_{n\in\mathbb{N}}$. Let $F=F(t, x)\in C^{1, 2}(\mathbb{R}^+\times\mathbb{R})$, i.e. $F:\mathbb{R}^+\times\mathbb{R}\to\mathbb{R}$ is continuously differentiable in time and two times continuously differentiable in space. Then for any $t\ge 0$,

$$F(t, X_t)-F(0, X_0)=\underbrace{\int_0^t \frac{\partial F}{\partial x}(s, X_s) dX_s}_{\text{Ito integral}}+\underbrace{\frac{1}{2}\int_0^t \frac{\partial^2 F}{\partial x^2}(s, X_s)d\langle X\rangle_s}_{\text{Ito correction term}}+\underbrace{\int_0^t \frac{\partial F}{\partial t}(s, X_s)ds}_{\text{Time-dependent term}}$$

where

$$\int_0^t \frac{\partial F}{\partial x}(s, X_s) dX_s:=\lim_{n\to\infty}\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}} \frac{\partial F}{\partial x}\left(t_i^{(n)}, X_{t_i^{(n)}}\right)\cdot\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)$$

is called the pathwise time-dependent Ito integral along $(\tau_n)_{n\in\mathbb{N}}$.

주. 기존의 Ito formula (see **Theorem 7.4.** of [7.1. Ito's formula without probability (1)](sde/7-1-ito-formula-1.md))에 time-dependent term $\int_0^t (\partial F/\partial t)(s, X_s)ds$가 추가된 형태이다.
주2. 시간 변수에 대해서는 increment의 제곱합이 0으로 수렴하므로(trivial quadratic variation) Ito correction term 없이 1차 편미분항만 남는 것이다.

**proof.** This is a special case of the following **Theorem 7.14.**

**Theorem 7.14. ($d$-dimensional time-dependent pathwise Ito formula)** Let $F=F(t, x)\in C^{1, 2}(\mathbb{R}^+\times\mathbb{R})$, i.e. $F:\mathbb{R}^+\times\mathbb{R}\to\mathbb{R}$ is continuously differentiable in time and two times continuously differentiable in space. Let $X:\mathbb{R}^+\to\mathbb{R}^d, X=(X^1, \ldots, X^d)$ be continuous with continuous covariations $\langle X^k, X^l\rangle$ for $k, l=1, \ldots, d$ along a common sequence of partition $(\tau_n)_{n\in\mathbb{N}}$ as in $(\star)$ and let $(\cdot, \cdot)$ be the Euclidean inner product on $\mathbb{R}^d$. Then for all $t\ge 0$,

$$\begin{aligned} F(t, X_t)-F(0, X_0)=&\int_0^t(\nabla_x F(s, X_s), dX_s)+\int_0^t\frac{\partial F}{\partial t}(s, X_s)ds\\&+\frac{1}{2}\sum_{k, l=1}^d \int_0^t \frac{\partial^2 F}{\partial x_k\partial x_l}(s, X_s)d\langle X^k, X^l\rangle_s\end{aligned}$$

where

$$\int_0^t (\nabla_x F(s, X_s), dX_s):=\lim_{n\to\infty}\sum_{k=1}^d \sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}} \frac{\partial F}{\partial x_k}(t_i^{(n)}, X_{t_i^{(n)}})\cdot \left(X_{t_{i+1}^{(n)}}^k-X_{t_i^{(n)}}^k\right)$$

is called the pathwise multidimensional time-dependent Ito integral along $(\tau_n)_{n\in\mathbb{N}}$.

주. Ito correction term

$$\frac{1}{2}\sum_{k, l=1}^d \int_0^t \frac{\partial^2 F}{\partial x_k\partial x_l}(s, X_s)d\langle X^k, X^l\rangle_s$$

에서 $k=l$인 대각항은 각 좌표 $X^k$ 자체의 quadratic variation에 의한 보정항이다. $k\neq l$인 비대각항은 서로 다른 좌표 $X^k, X^l$ 사이의 quadratic covariation에 의한 보정항이다. 1차원에서와 달리 다차원에서는 서로 다른 좌표 사이의 covariation을 고려해주어야 해서 위와 같은 형태의 correction term을 얻는 것이다 -> 이게 **Theorem 7.14.** 증명의 핵심 철학. 기본 틀은 **Theorem 7.10.** of [7.1. Ito's formula without probability (1)](sde/7-1-ito-formula-1.md)에서와 같이 Taylor's remainder theorem on second order를 적용하는 것이다.

**proof.** Here we omit the proof.

주. 증명은 **Theorem 7.4.** 증명을 위해 사용했던 Taylor expansion with Lagrange remainder를 이용하면 된다. 전체적인 증명의 흐름은 **Theorem 7.10.** 증명과 비슷하다.

---

이 절의 정리들은 너무 technical하다 - 증명을 보는건 가치가 있지만, 지금 반드시 그 증명을 알아야 할 필요가 없기 때문에 여기에서는 증명을 생략한다.
