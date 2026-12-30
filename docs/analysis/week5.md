# Construction of Lebesgue Integration and its Applications

## Section 2.3. Integration of complex functions
We work on a fixed measure space, $(X, \mathcal{M}, \mu)$. The integral defined for $f\in L^+$ as in the previous section ([해석학 1, 4주차](week4.md)) can be extended to the general real-valued measurable function $f$ in an obvious way, that is, if $f^+, f^-\in L^+$ denote the positive and negative part of $f$ respectively and at least one of $\int f^+$ and $\int f^-$ is finite, we define

$$\int f=\int f^+-\int f^-$$

We shall be mainly concerned with the case where $\int f^+$ and $\int f^-$ are both finite. We then say that $f$ is integrable, i.e. if $\int f<\infty$. Obviously, $f$ is integrable if and only if $\int |f|<\infty$.

**Proposition 2.21.** The set of integrable real-valued functions on $X$ is a real vector space, and the integral is a linear functional on it.

**proof.** Easy to verify - comes directly from definition, $\int f=\int f^+-\int  f^-$.

Here we extend the integral of real-valued functions to the integral of complex-valued functions. If $f$ is a complex-valued measurable function, we say that $f$ is integrable if

$$\int |f|<\infty \Leftrightarrow \int |\operatorname{Re}(f)|<\infty\text{ and }\int |\operatorname{Im}f|<\infty$$

Obviously, we define $\int f=\int \operatorname{Re}f+i\int\operatorname{Im}f$. And it follows easily that the space of complex-valued integrable functions is a complex vector space and the integral is a complex linear functional on it. We denote this space by $L^1(\mu)$ or simply, $L^1$.

**Proposition 2.22.** If $f\in L^1$, then $|\int f|\le \int |f|$.

**proof.** If $f$ is real-valued, we simply get

$$\Bigg|\int f\Bigg|=\Bigg|\int f^+-\int f^-\Bigg|\le \int f^+ +\int f^-=\int |f|$$

If $f$ is complex-valued, we use the polar decomposition as $f=(\operatorname{sgn}f)|f|$ where

$$\operatorname{sgn}z=\begin{cases} z/|z| & \text{if } z\ne 0\\ 0 & \text{if }z=0\end{cases}$$

Then if $\int f\ne 0$, let $\alpha=\overline{\operatorname{sgn}(\int f)}$ then $\alpha\int f=\alpha\operatorname{sgn}(\int f)|\int f|=|\int f|$ so $\alpha\int f=\int \alpha f$ is real, hence getting

$$\Bigg|\int f\Bigg|=\int \alpha f\le \int |\alpha f|=\int |f|$$

and this proves the proposition.

**Proposition 2.23.** If $f\in L^1$, then $\{x:f(x)\ne 0\}$ is $\sigma$-finite. Suppose $f, g\in L^1$. Then $\int_E f=\int_E g$ for all $E\in \mathcal{M}$ if and only if $\int|f-g|=0$ if and only if $f=g$ a.e.

**proof.** Recall **Proposition 2.20.** and **Proposition 2.16.** in [해석학 1, 4주차](week4.md). The first assertion comes directly from **Proposition 2.20.** ; for $f\in L^+$, define $F_m=\{x : f(x)>1/m\}$ then we have $1/m\cdot\chi_{F_m}<f$ so $1/m\cdot\mu(F_m)<\int f<\infty$. Thus $\mu(F_m)<m\int f$ for each $m$, but since $m\int f<\infty$, we have $\mu(F_m)<\infty$ for each $m$. Hence $\{x : f(x)>0\}$ is $\sigma$-finite if $f\in L^+$. Now simply define $E_m=\{x : |f(x)|>1/m\}$ for $f\in L^1$ then we are done. For the second assertion, $\int |f-g|=0$ if and only if $=g$ a.e. is a direct consequence of **Proposition 2.16.** Now for the first iff, suppose $\int |f-g|=0$ then

$$\Bigg|\int_E f-\int_E g\Bigg|\le\int\chi_E|f-g|\le \int|f-g|=0$$

for any $E\in\mathcal{M}$ hence $\int_E f=\int_E g$. Conversely, if $u=\operatorname{Re}(f-g)$ and $v=\operatorname{Im}(f-g)$, and if it is false that $f=g$ a.e. (or, say $\int |f-g|\ne 0$) then at least one of $u^+, u^-, v^+, v^-$ must be nonzero on a set of positive measure. Wlog, say $E=\{x:u^+(x)>0\}$ has a positive measure then

$$\operatorname{Re}\left(\int_E f-\int_E g\right)=\int_E u^+>0$$

since $u^-=0$ on $E$. This leads to the contradiction and hence $f=g$ a.e. (likewise, we can similarly argue for the cases $u^-, v^+$ and $v^-$).

위 명제로부터, 주어진 함수를 null set에서 조작하는 것은 적분의 결과에 아무런 영향을 끼치지 않음을 알 수 있다. 즉, null set에서만 다른 함수 / 거의 모든 곳에서 같은 함수는 적분의 관점에서 같은 함수로 봐야 한다는 말이다.

With this in mind, we shall find it more convenient to redefine $L^1(\mu)$ to be the set of equivalence classes of a.e.-defined integrable functions on $X$, wehre $f$ and $g$ are considered equivalent iff $f=g$ a.e. This new $L^1(\mu)$ is still a complex vector space. But for simplicity, we shall still employ the notion $f\in L^1(\mu)$ to denote that $f$ is an a.e.-defined integrable function. This minor abuse of notation is commonly accepted and rarely causes any confusion.

This new definition of $L^1(\mu)$ has further advantages. If a function $f$ is only defined on a measurable set $E$ whose complement is null, we can naturally extend $f$ to be zero on its complement. Then we yields a natural one-to-one correspondence between $L^1(\overline{\mu})$ and $L^1(\mu)$ where $\overline{\mu}$ is an completion of $\mu$. Also, we can define a distance $\rho(f, g)=\int |f-g|$ on $L^1$ to make it a metric space only when we identify $f, g$ if $f=g$ a.e. We shall refer to convergence with respect to this metric as convergence in $L^1$.

주 : $L^1$을 equivalence class의 모임으로 정의하는 것이 오히려 당연하다 / 자연스럽다.

We now present the last of the three basic convergence theorem (the other two being the monotone convergence theorem and Fatou's lemma) and derive some useful consequences from it.

**Theorem 2.24. (Dominant Convergence Theorem)** Let $\{f_n\}\subset L^1$ satisfies

- $f_n\to f$ a.e.
- there exists a nonnegative $g\in L^1$ such that $|f_n|\le g$ a.e. for all $n$

Then $f\in L^1$ and $\int f=\lim_n \int f_n$.

**proof.** The proof is simple by Fatou's lemma. Since $f_n\to f$ a.e., it comes directly that $f$ is indeed measurable from **Proposition 2.11.** and **Proposition 2.12.**

주 : $\{f_n\}$은 가측함수열이고, 따라서 그 극한은 가측이다. 그러면 그 극한과 거의 모든 곳에서 같은 $f$ 역시 가측이다 (**Proposition 2.11**) - 라고 하고 싶지만, **Proposition 2.11**을 사용하기 위해서는 주어진 측도공간이 완비공간이어야 한다. 이 문제를 해결하기 위해 **Proposition 2.12**가 필요한데, 다음 두 경우가 있다.

- 만약 주어진 측도공간이 완비라면 바로 **Proposition 2.11**을 적용해 $f$가 가측임이 증명된다.
- 만약 주어진 측도공간이 완비가 아니라면, 그 완비화 $\overline{\mathcal{M}}$을 생각하고 이때 $f_n$은 $\overline{\mathcal{M}}$-가측함수가 되고, 따라서 $f_n$이 $f$로 a.e. 수렴할 때 **Proposition 2.11**에 의해 $f$는 $\overline{\mathcal{M}}$-가측인데, **Proposition 2.12**에 의해 $f=g$ a.e. 이면서 $\mathcal{M}$ (원래의 $\sigma$-대수)-가측인 $g$를 찾을 수 있고, 이때 $f_n\to g$ a.e. 이다. 그러면 '이름을 바꿔' $g$를 $f$로 둔갑시키면 된다 (그리고 어차피 a.e. 같은 함수는 $L^1$에서 똑같다).

따라서 결론적으로, $f_n\to f$ a.e. 이면 $f$는 항상 주어진 $\sigma$-대수에서 가측이다 (그 $\sigma$-대수가 완비든 완비가 아니든).

Since we have $g\in L^1$ such that $|f_n|\le  g$, it leads to $|f|\le g$ and hence $f\in L^1$. By taking real and imaginary parts separately, we may only consider when $f_n$ and $f$ are real-valued. Then $g+f_n\ge 0$ a.e. and $g-f_n\ge 0$ a.e. for all $n$ hence by Fatou,

$$\begin{aligned} & \int g+\int f=\int \liminf(g+f_n)\le \liminf\int (g+f_n)=\int g+\liminf\int f_n \\
& \int g-\int f=\int\liminf (g-f_n)\le\liminf\int (g-f_n)=\int g-\limsup\int f_n\end{aligned}$$

so we get

$$\limsup\int f_n\le \int f\le \liminf\int f_n$$

thus getting $\int f=\lim_n \int f_n$. Note that

$$\liminf\int(-f_n)=-\limsup \int f_n$$

comes from $\liminf (-a_n)=-\limsup a_n$, which is a basic property of $\limsup$ and $\liminf$.

**Theorem 2.25.** Suppose that $\{f_j\}$ is a sequence in $L^1$ such that $\sum_1^\infty\int|f_j|<\infty$ then $\sum_1^\infty f_j$ converges a.e. to a function in $L^1$ and $\int \sum_1^\infty f_j=\sum_1^\infty \int f_j$.

**proof.** From **Theorem 2.15.** we have $\int \sum_1^\infty |f_j|=\sum_1^\infty \int |f_j|<\infty$. Let $g=\sum_1^\infty |f_j|$ then $g\in L^1$. Since $g$ is integrable, by **Proposition 2.20** we have $g<\infty$ a.e. Then $\sum_1^\infty f_j$ absolutely converges hence converges a.e. and

$$\sum_1^n f_j\le \sum_1^n |f_j|\le \sum_1^\infty |f_j|=g\in L^1$$

hence by DCT, we have

$$\lim_{n\to\infty}\int \sum_1^n f_j=\sum_1^\infty \int f_j=\int \sum_1^\infty f_j$$

주 : **Theorem 2.15**에서는 양함수에 대해 MCT를 적용하여 무한합과 적분의 순서를 바꿀 수 있음을 보였는데(이때는 extended $\mathbb{R}$에서 성립했다), 여기서는 general $L^1$ 함수에 대해 $\sum_1^\infty \int |f_j|<\infty$가 성립하면 무한합과 적분의 순서를 바꿀 수 있음을 보인다.

**Theorem 2.26.** If $f\in L^1(\mu)$ and $\epsilon>0$, there is an integrable simple function $\phi=\sum aj\chi_{E_j}$ such that $\int |f-\phi|d\mu<\epsilon$. That is, the integrable simple functions are dense in $L^1$ in the $L^1$ metric. If $\mu$ is a Lebesgue-Stileltjes measure on $\mathbb{R}$, the set $E_j$ in the definition of $\phi$ can be taken to be finite unions of open intervals; moreover, there is a continuous function $g$ that vanishes outside a bounded interval such that $\int |f-g|d\mu<\epsilon$.

**proof.** **Theorem 2.10** : If $f:X\to [0, \infty]$ is measurable, there is a sequence $\{\phi_n\}$ of simple functions such that $0\le \phi_1\le\phi_2\le\cdots\le f, \phi_n\to f$ pointwise, and $\phi_n\to f$ uniformly on any set on which $f$ is bounded. 을 증명하기 위해 생각했던 simple function의 열 $\{\phi_n\}$을 다시 한 번 생각하고, 이리저리 식을 조작하면... 나온다.

The next theorem gives a criterion for the validity of interchanging a limit or a derivative with an integral.

**Theorem 2.27.** Suppose taht $f:X\times [a, b]\to\mathbb{C}$ and that $f(\cdot, t): X\to \mathbb{C}$ is integrable for each $t\in [a, b]$. Let $F(t)=\int_X f(x, t)d\mu(x)$.

- Suppose that there exists $g\in L^1(\mu)$ such that $|f(x, t)|\le g(x)$ for all $x, t$. If $\lim_{t\to t_0} f(x, t)=f(x, t_0)$ for every $x$, then $\lim_{t\to t_0} F(t)=F(t_0)$. In particular, if $f(x, \cdot)$ is continuous for each $x$, then $F$ is continuous.
- Suppose that $\partial f/\partial x$ exists and there is a $g\in L^1(\mu)$ such taht $|(\partial f/\partial x)(x, t)|\le g(x)$ for all $x, t$. Then $F$ is differentiable and $F'(x)=\int (\partial f/\partial x)(x, t)d\mu(x)$.

**proof.** For the first one, apply DCT to $f_n(x)=f(x, t_n)$ where $\{t_n\}$ is any sequence in $[a, b]$ converging to $t_0$, then

$$\lim_{n\to\infty}\int f_n(x)d\mu(x)=\lim_{n\to\infty}\int f(x, t_n)d\mu(x)=\lim_{t\to t_0} F(t)=\int f(x, t_0)d\mu(x)=F(t_0)$$

Note that DCT was used in the third equality.

For the second assertion, observe that

$$\frac{\partial f}{\partial t}(x, t_0)=\lim_{n\to\infty} h_n(x)\;\text{  where  }\;h_n(x)=\frac{f(x, t_n)-f(x, t_0)}{t_n-t_0}$$

for any $t_0$ and $\{t_n\}$ a sequence converging to $t_0$. Since $h_n$ is measurable, its limit, $\partial f/\partial t$ is measurable and

$$|h_n(x)|\le\sup_{t\in [a, b]}\Bigg|\frac{\partial f}{\partial t}(x, t)\Bigg|\le g(x)$$

by the mean value theorem. Then by DCT we have

$$F'(t_0)=\lim_{n\to\infty}\frac{F(t_n)-F(t_0)}{t_n-t_0}=\lim_{n\to\infty}\int h_n(x)d\mu(x)=\int\frac{\partial f}{\partial t}(x, t_0)d\mu(x)$$

주 : 마지막 식은 $F(t)=\int_X f(x, t)d\mu(x)$의 정의식으로부터 계산된다.

---

In the special case where the measure $\mu$ is Lebesgue measure on $\mathbb{R}$, the integral we have developed is called the Lebesgue integral. At this point, it is appropriate to study the relation between the Lebesgue and Riemann integrals on $\mathbb{R}$. We shall use Darboux's characterization of the Riemann integral in terms of upper and lower sums.

**Recall.** Given an interval $[a, b]$, a partition $P$ such that $a=t_0<t_1<\cdots<t_n=b$ and a bounded real-valued function $f$ on $[a, b]$, let $M_j$ and $m_j$ denote the supremum and infimum of $f$ on $[t_{j-1}, t_j]$. For the upper sum and lower sum

$$S_P f=\sum_{j=1}^n M_j(t_j-t_{j-1})\;\;\;\text{and}\;\;\;s_Pf=\sum_{j=1}^n m_j(t_{j}-t_{j-1})$$

we define the upper integral $\overline{I}=\inf_P S_P f$ and the lower integral $\underline{I}=\sup_P s_Pf$ where the infimum and supremum are taken over all partition $P$. If $\overline{I}=\underline{I}$, their common value is called the Riemann integral and denoted by $\int_a^b f(x)dx$.

**Theorem 2.28.** Let $f$ be a bounded real-valued function on $[a, b]$. If $f$ is Riemann integrable, then $f$ is Lebesgue measurable and their values are identical. $f$ is Riemann integrable if and only if $D=\{x\in [a, b] : f\text{ is discontinuous at }x\}$ has Lebesgue measure zero.

**proof.** Suppose $f$ is Riemann integrable, then for each partition $P$ of $[a, b]$, let

$$G_P=\sum_1^n M_j\chi_{(t_{j-1}, t_j]}\;\;\;\text{and}\;\;\; g_P=\sum_1^n m_j\chi_{(t_{j-1}, t_j]}$$

so that $S_Pf=\int G_P dm$ and $s_Pf=\int g_P dm$. Consider a sequence $\{P_k\}$ of partitions where $\max_j (t_j-t_{j-1})$ tends to zero and $P_{k+1}$ is a refinement of $P_k$. Then $g_{P_k}$ increases with $k$ while $G_{P_k}$ decreases with $k$. Then $\lim_{k} S_{P_k}f=\lim_k s_{P_k} f=\int_a^b f(x)dx$ since $f$ is Riemann integrable. For $G=\lim_k G_{P_k}$ and $g=\lim_{k} g_{P_k}$, we have $g\le f\le G$ by construction. Since $G$ and $g$ are measurable, by DCT,

$$\lim_{k\to\infty} \int g_{P_k} dm=\lim_{k\to\infty} s_{P_k} f=\int_a^b f(x)dx= \int g dm$$

and

$$\lim_{k\to\infty}\int G_{P_k} dm=\lim_{k\to\infty} S_{P_k}f=\int_a^b f(x)dx=\int Gdm$$

주 : 여기서 DCT를 각각 쓸 수 있는 것은 $f$가 유계고, 따라서 $G_P, g_P$가 임의의 분할 $P$에 대해 항상 유계이기 때문이다. 정확히는, $M(b-a)$로 유계이고 이건 주어진 구간 $[a, b]$에서 적분가능한 상수함수이므로 DCT를 적용할 수 있다.

Hence $\int Gdm=\int gdm=\int_a^b f(x)dx$ and $\int (G-g)dm=0$ so $G=g$ a.e. and thus $G=f$ a.e. on $[a, b]$. Since $G$ is measurable and $m$ is complete, $f$ is measurable (by **Proposition 2.11**) and

$$\int_{[a, b]}f dm=\int G dm=\int_a^b f(x)dx$$

so we are done. For the second assertion, if part comes directly from the first assertion ; by considering a continuous function $g$ on $[a, b]$ with $f=g$ on $[a, b]\setminus D$. For the only if part, we prove : if $f$ is Riemann integrable, $m(D)=0$ $\Rightarrow$ Exercise 23.

---

(Folland, p.58)

The Lebesgue theory offers two real advantages over the Riemann theory. First, much more powerful convergence theorems, such as MCT and DCT are available. Second, a wider class of function can be integrated. For example, if $R$ is the set of rational numbers in $[0, 1]$ then $\chi_R$ is not Riemann integrable, being everywhere discontinuous on $[0, 1]$, but it is Lebesgue integrable and $\int \chi_R dm=0$ ($\chi_R$ agrees a.e. with the constant function 0). It has the crucial effect that various metric spaces of functions whose metrics are defined in terms of integrals are complete when Lebesgue integrable functions are used but not when one considers only Riemann integrable functions.

## Modes of convergence
If $\{f_n\}$ is a sequence of complex-valued functions on a set $X$, the statement $f_n\to f$ as $n\to \infty$ can be taken in many different senses, for example, pointwise or uniform convergence. If $X$ is a measure space, one can also speak of a.e. convergence or convergence in $L^1$. Of course, uniform convergence implies pointwise convergence and pointwise convergence implies a.e. convergence (and not conversely in general), but these modes of convergence do not imply $L^1$ convergence or vice versa.

**Examples.**
1. $f_n=n^{-1}\chi_{(0, n)}$
2. $f_n=\chi_{(n, n+1)}$
3.  $f_n=n\chi_{[0, 1/n]}$
4. $f_n=\chi_{[j/2^k, (j+1)/2^k]}$ where $n=2^k+j$ with $0\le j<2^k$.

Note that (1), (2) and (3) converges to zero function uniformly, pointwisely and a.e. respectively, but all of them does not converge to zero function in $L^1$ sense since  $\int |f_n-0|=1$. But for (4), $\int |f_n-0|=2^{-k}$ where $n=2^k+j$ for $0\le j<2^k$ hence (4) converges to zero function in $L^1$ sense but it is not convering to zero function uniformly, pointwisely, nor a.e. on $[0, 1]$.

Here we introduce a new modes of convergence, called the convergence in measure.

**Definition.** A sequence $\{f_n\}$ of measurable complex-valued functions on $(X, \mathcal{M}, \mu)$ is called Cauchy in measure if for every $\epsilon>0$,

$$\mu(\{x: |f_n(x)-f_m(x)|\ge \epsilon\})\to 0 \text{ as }m, n\to\infty$$

and that $\{f_n\}$ converges in measure to $f$ if for every $\epsilon>0$,

$$\mu(\{x : |f_n(x)-f(x)|\ge \epsilon\})\to 0\text{ as }n\to\infty$$

For example, (1), (3) and (4) on the example converge to zero function in measure and are Cauchy in measure, while (2) does not converge to zero function in measure nor a Cauchy in measure.

**Proposition 2.29.** If $f_n\to f$ in $L^1$ then $f_n\to f$ in measure.

**proof.** Let $E_{n, \epsilon}=\{x : |f_n(x)-f(x)|\ge \epsilon\}$ then $\int |f_n-f|\ge \int_{E_{n, \epsilon}}|f_n-f|\ge \epsilon\mu(E_{n, \epsilon})$ so we have $\mu(E_{n, \epsilon})\le \epsilon^{-1}\int |f_n-f|$ and as $n\to\infty$ we have $\int|f_n-f|\to 0$ hence $\mu(E_{n, \epsilon})\to 0$ as $n\to \infty$ as desired.

Note that (1) and (3) of the above example show that the converse of **Proposition 2.29** is false.

Now we prove the completeness ;

**Theorem 2.30.** Suppose that $\{f_n\}$ is Cauchy in measure, then there is a measurable function $f$ such that $f_n\to f$ in measure, and there is a subsequence $\{f_{n_j}\}$ that converges to $f$ a.e. Moreover, if also $f_n\to g$ in measure, then $g=f$ a.e.

**proof.** 일단, 항상 그랬듯, 부분수열이 수렴할만한 '용의자'를 찾아 우리의 수열이 실제로 그것으로 수렴함을 보인다.

Choose a subsequence $\{g_j\}=\{f_{n_j}\}\subset\{f_n\}$ so that if $E_j=\{x : |g_j(x)-g_{j+1}(x)|\ge 2^{-j}\}$ then $\mu(E_j)\le 2^{-j}$. We can always find such a subsequence $\{g_j\}$ since $\{f_n\}$ is Cauchy in measure. Define $F_k=\bigcup_{j\ge k}E_j$ then

$$\mu(F_k)\le\sum_{j\ge k}2^{-j}=\frac{1}{2^k}\cdot 2=2^{1-k}$$

If $x\not\in F_k$, for $i\ge j\ge k$ we have

$$|g_j(x)-g_i(x)|\le\sum_{\ell=j}^{i-1}|g_{\ell+1}(x)-g_\ell(x)|\le\sum_{\ell=j}^{i-1}2^{-\ell}\le 2^{1-j}\;\;\;\cdots\;\;\;(a)$$

Thus $\{g_j\}$ is pointwise Cauchy on $F_k^C$ (일반적인 정의로서의 Cauchy). Now let $F=\bigcap_1^\infty F_k$ then $\mu(F)=\lim_k \mu(F_k)=0$ by continuity from above.

주 : $F_k\supset F_{k+1}$이므로 $\{F_k\}$는 감소하는데, $\mu(F_1)=\mu(\bigcup_1^\infty E_j)\le 1$이므로 continuity from above에 의하여 $\mu(F)=\lim_k 2^{1-k}=0$이 성립한다.

If we set

$$f(x)=\begin{cases} \lim_j g_j(x) & \text{ if }x\not\in F\\ 0 & \text{ if }x\in F\end{cases}$$

then $f$ is measurable. Note, since $\mu(F)=0$ we have $g_j\to f$ a.e. 

주 : $g_j\to f$ a.e. 이므로 언제나 그랬듯, **Proposition 2.11**과 **Proposition 2.12**에 의해 $f$는 가측이다.

Also, (a) shows that for $x\not\in F_k$ (then $x\not\in F$) and $j\ge k$, $|g_j(x)-f(x)|\le 2^{1-j}$ as $i\to\infty$. Hence if $j$ is large enough, for any $\epsilon>0$, $x\not\in F_k$ implies $x\not\in \{x : |g_j(x)-f(x)|\ge \epsilon\}$ hence $\mu(\{x: |g_j(x)-f(x)|\ge \epsilon\})\le \mu(F_k)\to 0$ as $k\to \infty$ for $j\ge k$, concluding $g_j\to f$ in measure. But then $f_n\to f$ in measure either ; note

$$\{x:|f_n(x)-f(x)|\ge \epsilon\}\subset\{x: |f_n(x)-g_j(x)|\ge \epsilon/2\}\cup \{x: |g_j(x)-f(x)|\ge \epsilon/2\}$$

for any $j$. The first term on the RHS goes 0 as $n\to\infty$ since $g_j=f_{n_j}$ and $\{f_n\}$ is a Cauchy sequence. The second term on the RHS goes 0 as $n\to \infty$ also since $g_j=f_{n_j}$ and $g_j\to f$ in measure.

주 : 집합의 포함관계에 대한 식은 삼각부등식 $\epsilon\le |f_n(x)-f(x)|\le |f_n(x)-g_j(x)|+|g_j(x)-f(x)|$로부터 얻는다. 우변의 두 항 중 적어도 하나는 반드시 $\epsilon/2$보다 커야 한다.
주2 : 그래서 지금까지 한 게 뭐냐? Cauchy in measure인 $\{f_n\}$은 어떤 가측함수인 $f$에 대해 converge in measure이다. 즉, 완비다.

For the uniqueness, suppose $f_n\to g$ in measure, then

$$\{x:|f(x)-g(x)|\ge \epsilon\}\subset\{x: |f(x)-f_n(x)|\ge \epsilon/2\}\cup \{x: |f_n(x)-g(x)|\ge \epsilon/2\}$$

for any $n$. Since $f_n$ converges to $f, g$ in measure, we have $\mu(\{x:|f(x)-g(x)|\ge \epsilon\})=0$.

주 : 위 식이 모든 $n$에 대해 성립하므로 $n\to \infty$인 극한을 생각하면 좌변의 집합의 측도는 0이 될 수밖에 없다.

Letting $\epsilon\to 0$, we conclude $f=g$ a.e. and this concludes the proof.

**Corollary 2.32.** If $f_n\to f$ in $L^1$, there is a subsequence $\{f_{n_j}\}$ such that $f_{n_j}\to f$ in measure a.e.

**proof.** **Proposition 2.29** and **Theorem 2.30.**

**Theorem 2.33. (Egorov)** Suppose $\mu(X)<\infty$ and $f_1, f_2, \ldots$ and $f$ are measurable complex-valued functions on $X$ such that $f_n\to f$ a.e. Then for every $\epsilon>0$ there exists $E\subset X$ such that $\mu(E)<\epsilon$ and $f_n\to f$ uniformly on $E^C$.

주 : 거의 모든 점에서 $f$로 수렴하는 함수열 $\{f_n\}$이 있을 때, 이 수렴이 고른 수렴이 되지 못하도록 만드는 점들은 사실 '굉장히 적다'. 그래서 그것들을 조금만 들어내면 a.e. 수렴은 고른 수렴이 된다..!

**proof.** Without loss of generality, we may assume that $f_n\to f$ pointwisely on all of $X$.

주 : 거의 모든 점에서 수렴하나, 전역에서 점별수렴하나, 결국 measure를 비교할거라면 둘을 구분할 이유가 없다.

For $k, n\in\mathbb{N}$ let

$$E_n(k)=\bigcup_{m=n}^\infty \{x: |f_m(x)-f(x)|\ge k^{-1}\}$$

주 : 정해진 $k$에 대해 $f_m$과 $f$의 차이가 $1/k$보다 큰 점들을 모아보겠다. 그러면 결국 measure가 0으로 갈 것이다... 또 다시 continuity from above를 사용할 것 같다.

For fixed $k$, $E_n(k)$ decreases as $n$ increases, and $\bigcap_{n=1}^\infty E_n(k)=\emptyset$ since $f_n\to f$ everywhere.

주 : $x\in \bigcap_{n=1}^\infty E_n(k)$라는 것은 모든 $n$에 대해 $x\in E_n(k)$라는 것이고, 그 말은 $n$이 아무리 커도 이 $x$에 대해 $|f_n(x)-f(x)|\ge k^{-1}$이 항상 성립한다는 것이다. 그런데 $f_n\to f$ everywhere이므로 불가능하다.
주2 : 처음의 가정처럼 $f_n\to f$ a.e. 였어도 $\mu(\bigcap_{n=1}^\infty E_n(k))=0$을 얻고, 따라서 같은 결론을 얻는다.

Since $\mu(X)<\infty$ we conclude that $\mu(\bigcap_{n=1}^\infty E_n(k))=0=\lim_n \mu(E_n(k))$ by continuity from below. Given $\epsilon>0$ and $k\in \mathbb{N}$, choose large $n_k$ so that $\mu(E_{n_k}(k))<\epsilon/2^k$. Define $E=\bigcup_{k=1}^\infty E_{n_k}(k)$ then $\mu(E)\le\sum_{k=1}^\infty E_{n_k}(k)<\epsilon$ and if $x\not\in E$ then $x\not\in E_{n_k}(k)$ for all $k$. It implies that if $m\ge n_k$ then $|f_m(x)-f(x)|<k^{-1}$ for all $k$ hence $f_n\to f$ uniformly on $E^C$.

**Note.** The type of convergence involved in the conclusion of Egorov's theorem is sometimes called almost uniform convergence.

## Product measures
Let $(X, \mathcal{M}, \mu)$ and $(Y, \mathcal{N}, \nu)$ be measure spaces. The product $\sigma$-algebra $\mathcal{M}\otimes \mathcal{N}$ is an algebra generated by $\{\pi_\alpha^{-1}(E_\alpha) : E_\alpha\in \mathcal{M}\text{ or }\mathcal{N}\}$ where if $E_\alpha\in\mathcal{M}$ then $\pi_\alpha$ is a projection $X\times Y\to X$ and if $E_\alpha\in\mathcal{N}$ then $\pi_\alpha$ is a projection $X\times Y\to Y$. We now construct a measure on $\mathcal{M}\otimes \mathcal{N}$ that is, in an obvious sense, the product of $\mu$ and $\nu$. It is our goal to define a product measure $\mu\times \nu$ and prove Fubini-Tornelli theorem in this section.

**Definition.** A (measurable) rectangle is a set of the form $A\times B$ where $A\in\mathcal{M}$ and $B\in\mathcal{N}$. Clearly, we have

$$(A\times B)\cap (E\times F)=(A\cap E)\times (B\cap F)\;\;\;\text{and}\;\;\; (A\times B)^C=(X\times B^c)\cup (A^C\times B)$$

주 : $\mathbb{R}^2$에서의 그림을 상상해보면 된다.

Then the collection $\mathcal{A}$ of finite disjoint unions of rectangles is an algebra (see **Proposition 1.7** - 혹은, 명백하다) and the $\sigma$-algebra it generates is $\mathcal{M}\otimes \mathcal{N}$.

주 : Rectangle들의 모임을 생각하면 이건 algebra가 되지 않는데, 간단히 여집합을 생각하면 rectangle이 아니기 때문이다 (그것들의 합집합이다). 따라서 그 다음으로 간단한 구조인, rectangle들의 유한합집합의 모임을 생각하면, 그제서야 algebra가 되고, 이 algebra는 $\mathcal{M}\otimes \mathcal{N}$을 생성하는 것으로 정의한 algebra $\{\pi_\alpha^{-1}(E_\alpha) : E_\alpha\in \mathcal{M}\text{ or }\mathcal{N}\}$와 비교해 볼 때 같은 집합이다. 따라서 rectangle의 유한합집합의 모임이 만드는 $\sigma$-algebra는 $\mathcal{M}\otimes \mathcal{N}$이다.

Product measure를 정의하기 위해서는, 우리가 Chapter 1에서 했던대로 premeasure on algebra를 정의하고 그것으로부터 exterior measure를 만들어, 적당한 $\sigma$-algebra로 제한하는 것을 생각한다. 그를 위해 먼저 premeasure를 정의하는데, 

Suppose $A\times B$ is a rectangle that is a (finite or countable) disjoint union of rectangles $A_j\times B_j$ then $A\times B\in\mathcal{M}\otimes \mathcal{N}$ and for $x\in X$ and $y\in Y$,

$$\chi_A(x)\chi_B(y)=\chi_{A\times B}(x, y)=\sum \chi_{A_j\times B_j}(x, y)=\sum \chi_{A_j}(x)\chi_{B_j}(y)$$

if we integrate with respect to $x$ then

$$\begin{aligned} \mu(A)\chi_B(y)=\int \chi_A(x)\chi_B(y)d\mu(x)&=\sum\int \chi_{A_j}(x)\chi_{B_j}(y)d\mu(x)\\
&=\sum \mu(A_j)\chi_{B_j}(y) \end{aligned}$$

since we can interchange the infinite sum and integral of $f\in L^+$. In the same way, integration in $y$ then yields

$$\mu(A)\nu(B)=\sum \mu(A_j)\nu(B_j)$$

It follows that if $E\in\mathcal{A}$ is the disjoint union of rectangles $A_1\times B_1, \ldots, A_n\times B_n$ and we set

$$\pi(E)=\sum_{j=1}^n \mu(A_j)\nu(B_j)$$

(with the usual convention that $0\cdot \infty=0$), then $\pi$ is well defined on $\mathcal{A}$ and is a premeasure on $\mathcal{A}$.

**Recall.** Algebra $\mathcal{A}$ 위에 정의된 $\pi : \mathcal{A}\to \mathbb{R}$ (or, $\overline{\mathbb{R}}$)가 premeasure라는 것은 $\pi(\emptyset)=0$이고 finite disjoint additivity를 만족한다는 것이다. 위에서 정의한 $\pi$는 이 두 조건을 만족한다. Well-defined임을 보이기 위해서는 조금 귀찮은 refinement argument가 필요하다. 예를 들어

$$E=\bigcup_{i=1}^n A_i\times B_i=\bigcup_{j=1}^m C_j\times D_j$$

인 두 개의 disjoint union으로의 표현이 있다고 할 때, 각 $i, j$에 대하여 $R_{i, j}=(A_i\times B_i)\cap (C_j\times D_j)=(A_i\cap C_j)\times (B_i\cap D_j)$를 생각하면 (약간의 계산 후에)

$$E=\bigcup_{i, j}R_{i, j}$$

임을 얻고, 따라서 $\pi(E)=\sum_{i, j}\mu(A_i\cap C_j)\nu(B_i\cap D_j)$을 얻는다. 이제 disjoint union 성질을 잘 활용하여 다시 $i, j$ 각각에 대한 합으로 나타내면

$$\pi(E)=\sum_i \mu(A_i)\nu(B_i)=\sum_j \mu(C_j)\nu(D_j)=\sum_{i, j}\mu(A_i\cap C_j)\nu(B_i\cap D_j)$$

를 얻고, $\pi$가 well-defined임을 확인할 수 있다.

Then a premeasure $\pi$ on $\mathcal{A}$ generates an outer measure on $X\times Y$ whose restriction to $\mathcal{M}\otimes \mathcal{N}$ is a measure that extends $\pi$. We call this measure the product of $\mu$ and $\nu$ and denote it by $\mu\times \nu$. If $\mu$ and $\nu$ are $\sigma$-finite - say, $X=\bigcup_j A_j$ and $Y=\bigcup_k B_k$ with $\mu(A_j)<\infty$ and $\nu(B_k)<\infty$ then $X\times Y=\bigcup_{j, k}A_j\times B_k$ and $(\mu\times \nu)(A_j\times B_k)=\mu(A_j)\nu(B_k)<\infty$ hence $\mu\times\nu$ is $\sigma$-finite. Then by Caratheodory, a $\sigma$-finite measure $\mu\times\nu$ is the unique measure on $\mathcal{M}\otimes \mathcal{N}$ that extends the premeasure $\pi$.

주 : $A_j\in \mathcal{M}, B_k\in\mathcal{N}$이므로 $A_j\times B_k\in\mathcal{A}$이고, 따라서 $\mu\times \nu(A_j\times B_k)=\pi(A_j\times B_k)$이다.
주2 : $\mathcal{M}\otimes\mathcal{N}$은 complete일 필요가 없고, 따라서 그 위의 measure $\mu\times \nu$ 역시 complete일 필요가 없다.

The same construction works for an finite number of factors, that is we define the product measure $\mu_1\times\cdots\mu_n$ on $\mathcal{M}_1\otimes\cdots\otimes\mathcal{M}_n$ symmetircally. Hence all of our results following have obvious extensions to products with $n$ factors, but we shall stick to the case $n=2$ for simplicity.

주 : 이렇게 만든 product measure $\mu\times \nu$ (혹은, 더 일반적으로 $\mu_1\times\cdots\times \mu_n$)은 complete measure일 필요가 없다 (각 $\mu, \nu$가 complete measure였다고 할지라도). 그래서 Lebesgue measure $m^n$ on $\mathcal{R}^n$은 product measure $m\times\cdots\times m$ on $\mathcal{B}_\mathbb{R}\otimes\cdots\otimes\mathcal{B}_\mathbb{R}$의 completion으로 주어진다.

**Definition.** Let $(X, \mathcal{M}, \mu)$ and $(Y, \mathcal{N}, \nu)$ be two measure spaces. If $E\subset X\times Y$, for $x\in X$ and $y\in Y$ we define the $x$-section $E_x$ and $y$-section $E^y$ of $E$ by

$$E_x=\{y\in Y : (x, y)\in E\}\;\;\;\text{and}\;\;\; E^y=\{x\in X : (x, y)\in E\}$$

Also, if $f$ is a function on $X\times Y$ we define the $x$-section $f_x$ and the $y$-section $f^y$ of $f$ by

$$f_x(y)=f^y(x)=f(x, y)$$

For example, $(\chi_E)_x=\chi_{E_x}$ and $(\chi_E)^y=\chi_{E^y}$.

자연스럽게, $E$가 가측일 때 (그리고, $f$가 가측일 때) 각각의 section $E_x, E^y$ (또, $f_x, f^y$)가 가측인지 궁금해진다. 그리고 이건 앞으로의 목표를 달성하는데 있어 중요하다.

**Proposition 2.34.** If $E\in\mathcal{M}\otimes \mathcal{N}$  then $E_x\in\mathcal{N}$ and $E^y\in\mathcal{M}$ for all $x\in X, y\in Y$. Similarly, if $f$ is $\mathcal{M}\otimes \mathcal{N}$-measurable, then $f_x$ is $\mathcal{N}$-measurable and $f^y$ is $\mathcal{M}$-measurable for all $x\in X, y\in Y$.

**proof.** Let $R$ be the collection of all subsets $E$ of $X\times Y$ such that $E_x\in\mathcal{N}$ for all $x$ and $E^y\in\mathcal{M}$ for all $y$. First, for a rectangle $A\times B$ we have

$$(A\times B)_x=\begin{cases} B &\text{ if }x\in A \\ \emptyset &\text{ if }x\not\in A\end{cases}$$

and similarly, $(A\times B)^y=A$ if $y\in B$ and $\emptyset$ if $y\not\in B$. Thus $A\times B\in R$. The disjoint union of $A\times B$ is also an element of $R$, hence $R$ is an algebra. Moreover, note that $(\bigcup_i E_i)_x=\bigcup_i (E_i)_x$ for arbitrary $i\in I$ and $(E^C)_x=(E_x)^C$ (likewise for $y$-section), we conclude that $R$ is indeed a $\sigma$-algebra. Therefore $\mathcal{M}\otimes\mathcal{N}\subset R$, and this proves the first claim.

주 : $R=\mathcal{M}\otimes\mathcal{N}$일 필요는 없다. Measurable sets의 $x, y$-section이 각각 measurable임을 보이면 끝이다.

The second one follows from the first because if $f$ is $\mathcal{M}\otimes\mathcal{N}$-measurable then for $B\in\mathcal{M}\otimes\mathcal{N}$, we have $(f^{-1}(B))_x=(f_x)^{-1}(B)\in\mathcal{N}$ and $(f^{-1}(B))^y=(f^y)^{-1}(B)\in\mathcal{M}$ immediately.

주 : $y\in (f_x)^{-1}(B)\Leftrightarrow f_x(y)=f(x, y)\in B \Leftrightarrow y\in (f^{-1}(B))_x$이고 $y$-section에 대해서도 똑같이 증명된다. 따라서 $x$-section과 $y$-section은 measurability를 보존한다.
