# Ito's formula without probability (1)

**확률미분방정식 강의노트(Gerald Tratnau), 2026년 가을학기**

---

## One dimensional pathwise Ito formula
**핵심 과제 :** Brownian motion처럼 finite variation이 아닌 path에 대해서도 $\int fdX$를 정의하고, 거기에 맞는 chain rule을 만들고 싶다. 그 chain rule이 바로 Ito formula이고, Ito formula가 고전적인 chain rule과 달라지는 핵심 원인이 바로 quadratic variation $\langle X\rangle$이다.

Let $t\mapsto X_t$ be a real-valued (deterministic!) function defined on $[0, \infty)$. For convenience, we abbreviate $(X_t)_{t\ge 0}$ by $X$. Recall that $X$ is said to have finite variation, if for all $t\ge 0$

$$\text{Var}_t X:=\sup_{\tau}\sum_{\substack{t_i\in\tau\\t_{i+1}\le t}}|X_{t_{i+1}}-X_{t_i}|<\infty\quad\cdots\quad (7.1)$$

where $\tau$ is any partition $0=t_1<t_2<\cdots <t_{N(\tau)}<\infty$. Now let $(\tau_n)_{n\in\mathbb{N}}$ be a sequence of partitions satisfying $0=t_1^{(n)}<t_2^{(n)}<\cdots<t_{N(\tau_n)}^{(n)}<\infty$ with the mesh

$$|\tau_n|:=\sup_{1\le i\le N(\tau_n)-1}\Big|t_{i+1}^{(n)}-t_i^{(n)}\Big|$$

converges to zero and $t_{N(\tau_n)}^{(n)}$ converges to infinity as $n\to\infty$. For convenience, let's call these a condition $(\star)$.

주. Mesh와 $\tau_n$에 대해서는 Chapter 4를 보자: especially, **Proposition 4.6.** and so on...

**Recall.** If $X$ is continuous and of finite variation, $f\in C(\mathbb{R}):=\{f:\mathbb{R}\to\mathbb{R}\mid f\text{ is continuous}\}$ then there exists the Lebesgue-Stieltjes integral (Riemann-Stieltjes integral in this case, as $f$ is continuous) defined by

$$\int_0^t f_s dX_s:=\lim_{n\to\infty} \sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}} f_{t_i^{(n)}}\cdot\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)\quad\cdots\quad (7.2)$$

independently of the choice of $(\tau_n)_{n\in\mathbb{N}}$ and for all $t\ge 0$ (see Appendix for the review of the Lebesgue-Stieltjes integral).

주. 여기까지는 전혀 문제가 없다. 그런데 만약 $X$가 fintie variation이 아니라면 - 예를 들어 Brownian motion이라면?

Now fix a continuous and real-valued function $(X_t)_{t\ge 0}$ with the following properties:

 - $\exists$ a sequence of partitions $(\tau_n)_{n\in\mathbb{N}}$ satisfying $(\star)$ as above such that the quadratic variation along $(\tau_n)_{n\in\mathbb{N}}$ exists for all $t\ge 0$ and such that $t\mapsto \langle X\rangle_t$ is continuous on $[0, \infty)$ where the quadratic variation $\langle X\rangle_t$ is defined by

$$\langle X\rangle_t :=\lim_{n\to\infty}\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}}\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)^2\quad\cdots\quad (7.3)$$

If $(X_t)_{t\ge 0}$ is of finite variation, then $\langle X\rangle\equiv 0$ along $(\tau_n)_{n\in\mathbb{N}}$ (see **Proposition 4.6.** of the lecture note).  Therefore, $\langle X\rangle \not\equiv 0$ along $(\tau_n)_{n\in\mathbb{N}}$ implies that $(X_t)_{t\ge 0}$ is not of finite variation and hence the Lebesgue-Stieltjes (or, Riemann-Stieltjes) integral $\int_0^t f_s dX_s$ **cannot be defined in the usual measure-theoretic sense as in $(7.2)$ (key motivation!).**

---

**Remark.** Having a finite quadratic variation along $(\tau_n)_{n\in\mathbb{N}}$ as in $(7.3)$ is a weaker notion than having finite quadratic variation in the classical sense, i.e.

$$\text{Var}_t^{(2)} X:=\sup_\tau\sum_{\substack{t_i\in\tau\\t_{i+1}\le t}}|X_{t_{i+1}}-X_{t_i}|^2<\infty$$

주. 전자는 $(\star)$를 만족하는 sequence of partition $(\tau_n)_{n\in\mathbb{N}}$에 대해 $(\Delta X_i)^2$의 합이 유한한 것, 후자는 임의의 partition $\tau$ 전체에 대해 $|\Delta X_i|^2$의 합이 유한한 것이다. 전자는 특정 $(\tau_n)_{n\in\mathbb{N}}$을 따라가면서만 제곱합이 잘 수렴하면 되고, 다른 partition을 선택할 때 어떻게 되는지는 관심이 없다.
주2. 그런데, 그 'weak notion'이 앞으로 더 유용하게 된다. 후자의 경우

$$\sum_i |\Delta X_i|^2\le\left(\sup_i |\Delta X_i|\right)\sum_i |\Delta X_i|$$

이므로 mesh가 0으로 가면 반드시 0으로 수렴해 '별 의미가 없다'. 반면 전자의 경우 애초에 $(\Delta X_i)^2$의 합이 0으로 수렴하는건 특정 sequence of partition에 대해서 성립하기 때문에, 임의의 partition $\tau$에 대해 $\lim_n\sum_i(\Delta X_i)^2$이 특정 값으로 수렴할 때가 있고, 이게 바로 우리의 관심사가 된다.

---

Note that $t\mapsto \langle X\rangle_t$ is increasing by definition. Also, it is continuous (also by our assumption ; note that QV along the sequence of partitions not need to be continuous) and $\langle X\rangle_0=0$. Since there is an 1-1 correspondence (with proper normalization) between right-continuous increasing function and a Borel measure (see [[해석학 1, 3주차-2026-03-14]] or Sec 1.5 of [[해석학 1 중간 공부-2026-04-14]]), there is a distribution function of a locally finite (Borel) measure $\mu$ on $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$ such that

$$\mu((-\infty, t])=\langle X\rangle_t,\quad t\in\mathbb{R}$$

and whose support $\text{supp}(\mu)$ satisfies $\text{supp}(\mu)\subset [0, \infty)$. We denote this by

$$d\mu=d\langle X\rangle_t$$

in the Lebesgue-Stieltjes sense. Now let

$$\mu_n:=\sum_{\substack{t_i^{(n)}\in\tau_n}}\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)^2\delta_{t_i^{(n)}},\quad n\ge 1$$

 where $\delta_{t_i^{(n)}}$ denotes the Dirac measure concentrated on $t_i^{(n)}$ and $j_n$ denotes the largest index with $t_{j_n}^{(n)}\le t$, i.e.

$$j_n:=\max\{k\ge 1\mid t_k^{(n)}\le t\}$$

then we get (assuming wlog that $t_{N(\tau_n)}^{(n)}>t$ for large $n$ : since we have $(\star)$, $t_{N(\tau_n)}^{(n)}\to\infty$ as $n\to\infty$)

$$\begin{aligned}\mu_n((-\infty, t])&=\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i}^{(n)}\le t}}\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)^2\\
&=\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}}\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)^2+\left(X_{t_{j_n+1}^{(n)}}-X_{t_{j_n}^{(n)}}\right)^2\end{aligned}$$

주. $\mu_n$의 정의에 있는 $\delta_{t_i^{(n)}}$에 의해 $\mu_n((-\infty, t])$를 계산할 때 $t_i^{(n)}>t$인 항은 모두 사라진다. 정확히는,

$$\mu_n((-\infty, t])=\sum_{\substack{t_i^{(n)}\in\tau_n}}\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)^2\delta_{t_i^{(n)}}((-\infty, t])=\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i}^{(n)}\le t}}\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)^2$$

이 되기 때문이다.

Here,

$$\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}}\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)^2\to \langle X\rangle_t\quad\text{as }n\to\infty$$

and

$$\left(X_{t_{j_n+1}^{(n)}}-X_{t_{j_n}^{(n)}}\right)^2\to 0\quad\text{as }n\to\infty$$

주. 전자는 $\langle X\rangle_t$의 정의에 의해 참. 후자는 mesh $|\tau_n|$가 0으로 가므로 참.

therefore we get that $\mu_n((-\infty, t])\to \mu((-\infty, t])$ as $n\to\infty$.

따라서 우리는 $\mu_n\to \mu$ pointwise임을 얻었다. 다음 보조정리에서는 여기서 한 발 나아가, $\mu_n$이 $\mu$로 weakly converge함을 밝힌다.

**Lemma 7.2.** For any $t>0$, $\mu_n\mid_{[0, t]}$ converges to $\mu\mid_{[0, t]}$ weakly, i.e.

$$\int_0^t fd\mu_n\underset{n\to\infty}{\longrightarrow}\int_0^t f d\mu\text{ for any }f\in C([0, \infty)),\quad t>0$$

주. [[3. Sequences of random variables, (3)]]의 Weak convergence part에서 weak convergence를 정확히 위의 식으로 정의한다.

**proof.** For all $s\ge 0$, we have $(s-1/n, s]\searrow \{s\}$ as $n\to\infty$. Since $\mu((s-1, s])<\infty$, we have

$$\begin{aligned} \mu(\{s\})&=\lim_{n\to\infty}\mu((s-1/n, s])=\lim_{n\to\infty}\left(\mu((-\infty, s])-\mu((-\infty, s-1/n])\right)\\
&=\lim_{n\to\infty}\left(\langle X\rangle_s-\langle X\rangle_{s-1/n}\right)=0\end{aligned}$$

Here, the first equality is by the continuity from above and the last equality is from the continuity of the map $t\mapsto \langle X\rangle_t$. Furthermore,

$$\mu_n(\{0\})=\left(X_{t_1^{(n)}}-X_0\right)^2\underset{n\to\infty}{\longrightarrow} 0$$

since the mesh tends to 0 and $X_t$ is continuous. Note that a continuous function $f$ on $[0, t]$, the compact interval, is uniformly continuous. Then we may take a partition $0=c_0<c_1<\dots<c_m=t$ so that with

$$g:=f(0)\mathbb{1}_{\{0\}}+\sum_{k=0}^{m-1}f(c_k)\mathbb{1}_{(c_k, c_{k+1]}}$$

주. $g$는 $(c_k, c_{k+1}]$ 구간에서 $f(c_k)$의 값인 계단함수이다. 이와 같이 생긴 계단함수를 이용해 임의의 연속함수를 '충분히 잘' 근사할 수 있음은 잘 알려져 있다.

we have

$$\|f-g\|_{\infty, [0, t]}=\|f-g\|_{\sup, [0, t]}\le \max_{0\le k\le m-1}\left(\sup_{x\in [c_k, c_{k+1}]}|f(x)-f(c_k)|\right)<\epsilon$$

Now since $\mu(\{0\})=0$, we have

$$\begin{aligned} \Bigg|\int_0^t fd\mu-\int_0^t f d\mu_n\Bigg|&\le \int_0^t |f-g|d\mu+\Bigg|\int_0^t gd\mu-\int_0^t gd\mu_n\Bigg|+\int_0^t |g-f|d\mu_n\\
&\le \epsilon\langle X\rangle_t+|f(0)|\mu(\{0\})+\sum_{k=0}^{m-1}|f(c_k)|\cdot|\mu((c_k, c_{k+1}])-\mu_n((c_k, c_{k+1}])|\\&\quad\quad+\epsilon\mu_n((-\infty, t])\end{aligned}$$

and then the last expression converges to $2\epsilon\langle X\rangle_t$ as $n\to\infty$ so we are done.

주. 두 번째 부등식에서

$$\int_0^t |f-g|d\mu<\epsilon \int_0^t d\mu=\epsilon\langle X\rangle_t$$

이다. 비슷하게, $n\to\infty$이면

$$\int_0^t |g-f|d\mu_n<\epsilon\mu_n((-\infty, t])\to \epsilon\langle X\rangle_t$$

이며 $n\to\infty$일 때 마지막 부등식 우변의 $\sum_k\to 0$이므로 RHS이 $2\epsilon\langle X\rangle_t$로 수렴한다. $\epsilon>0$은 임의로 선택하였으므로, weak convergence를 얻는다.

**Lemma 7.3. (Calculating integrals with respect to $d\langle X\rangle_s$)** For $g\in C([0, \infty)$ and $t>0$, we have

$$\int_0^t g(s)d\langle X\rangle_s=\lim_{n\to\infty}\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}}g(t_i^{(n)})\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)^2\quad\cdots\quad(7.5)$$

**proof.** We have

$$ \begin{aligned}  
\int_0^t g(s)d\langle X\rangle_s  
&\overset{\text{by def.}}{=}  
\int_0^t g(s)\mu(ds)  
\overset{\text{Lemma 7.2.}}{=}  
\lim_{n\to\infty}\int_0^t g(s)\mu_n(ds)\\  
&\overset{\text{by def.}}{=}  
\lim_{n\to\infty}  
\sum_{\substack{  
t_i^{(n)}\in\tau_n\\  
t_i^{(n)}\le t  
}}  
g(t_i^{(n)})  
\left(  
X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}  
\right)^2\\  
&=  
\lim_{n\to\infty}  
\Bigg(  
\sum_{\substack{  
t_i^{(n)}\in\tau_n\\  
t_{i+1}^{(n)}\le t  
}}  
g(t_i^{(n)})  
\left(  
X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}  
\right)^2  
+  
g(t_{j_n}^{(n)})  
\left(  
X_{t_{j_n+1}^{(n)}}-X_{t_{j_n}^{(n)}}  
\right)^2  
\Bigg)
\end{aligned}$$

주. $\mu_n$을 정의할 때 이용한 Dirac measure concentrated on $t_i^{(n)}$, $\delta_{t_i^{(n)}}$에 의해 첫 번째 줄에서 두 번째 줄로 넘어갈 때 적분을 합으로 표현할 수 있었다.

then as $g(t_{j_n}^{(n)})  \left(X_{t_{j_n+1}^{(n)}}-X_{t_{j_n}^{(n)}}\right)^2$ tends to 0 where $n$ goes infinity, we get the desired result.

주. Quadratic variation $\langle X\rangle_t$에 대해 적분하기 위하여 그것과 대응하는 (finite Borel) measure $\mu$를 정의했고, 따라서 이제 문제는 $\mu$에 대한 적분으로 바뀌었다. 여기서 $\mu_n$을 정의한 것이 해결의 열쇠. 애초에 $\mu_n$을 정의할 때 Dirca $\delta$가 필수적이었고, 그 덕에 Ito calculus를 계산할 수 있게 됐다.

**Theorem 7.4. (Pathwise Ito formula)** Let $F\in C^2(\mathbb{R})$. Then for all $t\ge 0$, the pathwise Ito formula holds and is given by

$$F(X_t)-F(X_0)=\int_0^t F'(X_s)dX_s+\frac{1}{2}\int_0^t F''(X_s)d\langle X\rangle_s\quad\cdots\quad (7.6)$$

where

$$\int_0^t F'(X_s)dX_s:=\lim_{n\to\infty}\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}} F'(X_{t_i^{(n)}})\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)$$

Here, $\int_0^t F'(X_s)dX_s$ is called the pathwise Ito integral and depends on $(\tau_n)_{n\in\mathbb{N}}$.

주. $X_s$는 당연히 increasing일 필요가 없고 bounded variation일 필요도 없다. 따라서 '잘 정의되는' 두 번째 적분항 $d\langle X\rangle_s$와 달리 첫 번째 적분항 $dX_s$는 Lebesgue-Stieltjes integral이 아니다. **Theorem 7.4**의 핵심은 그럼에도 불구하고 integrand가 이급함수 $F$에 대해 $F'(X_s)$라면 적분 $\int_0^t F'(X_s)dX_s=\text{RHS}$이 잘 정의된다는 것이다.

**Note.** By the above theorem, the pathwise Ito integral

$$\int_0^t f(X_s)dX_s,\quad t\ge 0$$

exists for any $f\in C^1(\mathbb{R})$.

주. Ito integral $\int_0^t f(X_s)dX_s$에서 $dX_s$는 그저 notation이다.
주2. **Theorem 7.4**에서 정의한 Ito integral의 RHS이 본체다. RHS가 임의의 함수 $F$에 대해 수렴하는 것은 아닌데, 만약 수렴할 경우 그것을 LHS와 같은 Ito integral의 형식으로 표현하겠다는 것이다. **Theorem 7.4**는 RHS의 합이 이급함수 $F$에 대해서 존재함을 밝히는 것이고, 따라서 일급함수 역시 (pathwise) Ito integral을 가진다(존재한다). Ito integral이 pathwise라고 하는 것은 RHS가 sequence of partition $(\tau_n)_{n\in\mathbb{N}}$에 의존하기 때문이다.

**proof.** Let $\langle X\rangle_t$ exist along $(\tau_n)_{n\in\mathbb{N}}$ as in $(7.3)$.

주. 임의의 확률과정 $(X_t)_{t\ge 0}$에 대해 quadratic variation $\langle X\rangle_t$가 항상 존재하는 것은 아니다. 특정 조건을 만족해야 $(7.3)$에서와 같이 $\langle X\rangle_t$가 존재한다. 단, BM에 대해서는 항상 quadratic variation이 존재한다.

Let $t\ge 0$. We now then apply Taylor's formula with Lagrange remainder of the second order to $F$

---

**Recall.** Taylor's formula with Lagrange remainder of the second order는 학부 미적분학에서 Taylor's theorem이라고 부르는 정리다. 즉, $F\in C^{n+1}$일 때,

$$F(y)=F(x)+F'(x)(y-x)+\frac{F''(x)}{2!}(y-x)^2+\cdots+\frac{F^{(n)}(x)}{n!}(y-x)^n+\frac{F^{(n+1)}(\xi)}{(n+1)!}(y-x)^{n+1}$$

을 만족시키는 $\xi\in (x, y)$가 존재(단, $x<y$)한다는 정리이다.

---

then for all $n\in\mathbb{N}$ there exists $\theta_i^{(n)}\in (0, 1)$ such that

$$\begin{aligned}\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}}\Bigg[F\left(X_{t_{i+1}^{(n)}}\right)-&F\left(X_{t_i^{(n)}}\right)\Bigg]=\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}}F'(X_{t_i^{(n)}})\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)\\&+\frac{1}{2}\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}}F''(\underbrace{{X_{t_i^{(n)}}+\theta_i^{(n)}(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}})}}_{\text{between } X_{t_i^{(n)}}\text{ and } X_{t_{i+1}^{(n)}}})\left(X_{t_{i+1}^{(n)}}-X_{t_i^{(n)}}\right)^2\end{aligned}$$

주. $F$가 이급함수이므로 Taylor's formula with Lagrange remainder of the second order를 사용할 수 있다.

나머지는 $n\to\infty$일 때 이 식을 전개하여 정리하는 일. 그러면 LHS는 $F(X_t)-F(X_0)$이 되고, RHS는 정리될 때

$$\int_0^t F'(X_s)dX_s+\frac{1}{2}\int_0^t F''(X_s)d\langle X\rangle_s$$

을 얻는다.

**Example.** For any partition that satisfies the condition $(\star)$ and additionally satisfies $\tau_n\subset\tau_{n+1}$ for all $n$, a "typical path" of the Brownian motion, i.e. $t\mapsto B_t(\omega)$ is continuous and has quadratic variation $\langle B\rangle_t(\omega)=t$ along $(\tau_n)_{n\in\mathbb{N}}$. To be precies, let $\Omega''\subset\Omega$ be such that $\mathbb{P}(\Omega'')=1$ and such that $t\mapsto B_t(\omega), t\ge 0$ is continuous for all $\omega\in\Omega''$. Let $\tilde{\Omega}=\Omega'\cap\Omega''$ where $\Omega'$ is as in the proof of **Theorem 4.3.** Then $\mathbb{P}(\tilde{\Omega})=1$ and for any fixed $\tilde{\omega}\in\tilde{\Omega}$,

$$t\mapsto B_t(\tilde{\omega})\text{ is continuous on }[0, \infty)$$

and along $(\tau_n)_{n\ge 1}$ as in $(\star)$ with $\tau_n\subset\tau_{n+1}, n\ge 1$

$$\langle B\rangle_t(\tilde{\omega}):=\lim_{n\to\infty}\sum_{\substack{t_i^{(n)}\in\tau_n\\t_{i+1}^{(n)}\le t}} \Big(B_{t_{i+1}^{(n)}}(\tilde{\omega})-B_{t_i^{(n)}}(\tilde{\omega})\Big)^2=t,\quad\forall t\ge 0$$

Then $t\mapsto B_t(\tilde{\omega})$ is called a typical path of $(B_t)_{t\ge 0}$ and $t\mapsto\langle B\rangle_t(\tilde{\omega})$ is called the quadratic variation of a typical path of $(B_t)_{t\ge 0}$ along $(\tau_n)_{n\ge 1}$.

**Remark.** If $(X_t)_{t\ge 0}$ is of finite variation, then $\langle X\rangle_t\equiv 0$ along $(\tau_n)_{n\in\mathbb{N}}$ for any sequence of partitions $(\tau_n)$ satisfying $(7.3)$. Then the Ito formula for this classical case is

$$F(X_t)-F(X_0)=\int_0^t F'(X_s)dX_s$$

for any $t\ge 0$ and is an ordinary Riemann-Stieltjes integral. If $X_t=t$ for all $t\ge 0$ then this corresponds to the Fundamental Theorem of Calculus.

Another notation for $(7.6)$ is

$$dF(X)=F'(X)dX+\frac{1}{2}F''(X)d\langle X\rangle\quad\cdots\quad(7.7)$$

Similarly, for the classical case we write $(7.6)$ by

$$dF(X)=F'(X)dX$$

as usual.
