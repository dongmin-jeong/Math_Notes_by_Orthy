# Elements of the Functional Analysis: Fourier Series

## Applications to Fourier series
### The $L^1$ theory
**Definition.** For $f\in L^1([-\pi, \pi])$, the $n$th Fourier coefficient is defined by

$$\hat{f}(n):=\frac{1}{2\pi}\int_{-\pi}^\pi f(x)e^{-inx}dx$$

Then $\hat{f}$ is automatically a bounded function as

$$|\hat{f}(n)|\le\frac{1}{2\pi}\int_{-\pi}^\pi |f(x)|dx<\infty$$

In fact, we know even more.

**Theorem 6.17. (Riemann-Lebesgue lemma)** Let $f\in L^1([-\pi, \pi])$, then

$$\lim_{|n|\to\infty}|\hat{f}(n)|=0$$

To prove the theorem, we need following lemma.

**Lemma 6.1.** Suppose $f\in L^1(\mathbb{R}^n)$, then $\|f_h-f\|_1\to 0$ as $h\to 0$ where $f_h(x):=f(x-h)$.

**proof.** For the $L^1$ norm $\|\cdot\|_1$, $\|f_h-f\|_1$ is defined to be

$$\|f_h-f\|_1=\int_{\mathbb{R}^n}|f(x-h)-f(x)|dx$$

If $g$ is compactly supported continuous function, that $\|g_h-g\|_1\to 0$ as $h\to 0$ ; this is easy since $g$ is uniformly continuous on its compact support and then $\|g_h-g\|_\text{sup}\to 0$ as $h\to 0$ hence $\|g_h-g\|_1\to 0$ as $h\to 0$. Note that for any integrable function $f\in L^1(\mathbb{R}^n)$, we can approximate $f$ by compactly supported continuous function $g$ so that $\|f-g\|_1<\epsilon$ for any $\epsilon>0$. Hence we can always take small $h$ so that

$$\|f_h-f\|_1\le \|f_h-g_h\|_1+\|g_h-g\|_1+\|g-f\|_1<3\epsilon$$

hence getting $\|f_h-f\|_1\to 0$ as $h\to 0$.

**proof of Theorem 6.17.** 핵심은 $n$이 커질 때 $e^{-ixn}$ 항의 oscillation에 의한 'cancellation'이 점점 많이 생긴다는 아이디어다. 서로 cancel되는 항이 많아지다보니 $\|\hat{f}(n)|\to 0$ as $|n|\to \infty$가 되는 것이다.
$\Rightarrow$ 이 아이디어를 $f$를 '조금' 옮겨서 만든 함수 $f_h$와 $f$의 값을 비교하는 것으로 구현한다. $h=\pi/n$으로 두고 $|n|\to\infty$이면 $f$와 $f_h$의 크기는 거의 같지만 oscillation에 의해 부호가 반대가 되고, 따라서 적분이 잘 cancel되어 $\hat{f}(n)\to 0$이 될 것이다.

For convenience, let us think of $f$ as a $2\pi$-periodic function on $\mathbb{R}$. Then

$$\begin{aligned} \int_{-\pi}^\pi f(x-h)e^{-inx}dx&=\int_{-\pi-h}^{\pi-h} f(y)e^{-in(y+h)}dy\\
&=e^{-inh}\int_{-\pi-h}^{\pi-h}f(y)e^{-iny}dy\\
&=e^{-inh}\int_{-\pi}^\pi f(y)e^{-iny}dy \end{aligned}$$

where the last equality is due to the periodicity of $f$. Now let $h=\pi/n$ then $e^{-inh}=-1$ hence for all $n$, we have

$$2\hat{f}(n)=\frac{1}{2\pi}\int_{-\pi}^\pi (f(x)-f(x-h))e^{-inx}dx$$

Now as $|n|\to\infty$, we get $h\to 0$ then by the previous lemma,

$$\lim_{|n|\to\infty} |2\hat{f}(n)|\le \lim_{|n|\to\infty}\frac{1}{2\pi}\int_{-\pi}^\pi|f(x)-f(x-h)|dx=0$$

so we are done.

Fourier analysis에서의 핵심 질문은 함수와 푸리에 계수 사이의 일대일 대응이 존재하냐는 것이다. 앞으로 우리는 이를 확인하기 위해 공부한다.

Motivated by Riemann-Lebesgue lemma, define $B\subset\mathbb{C}$ as follow (then the Fourier coefficients of $f\in L^1([-\pi, \pi])$ 'lives' in $B$).

$$B:=\{(a_n)_n : |a_n|\to 0\text{ as }|n|\to\infty\}$$

We can verify that $B$ is indeed a Banach space under the sup-norm, $\|(a_n)_n\|_B=\sup_n |a_n|$. Now define $T:L^1\to B$ by $T(f)=\{\hat{f}(n)\}_n$ then $T$ is linear by definition. Then we can verify that $T$ is injective but is not surjective. In the proof of the latter one, that $T$ is not surjective, we use the open mapping theorem (see **Theorem 5.10.** of [해석학 1, 11주차](week11.md)).

**Theorem 6.18.** $T: L^1\to B$ is injective. In particular, if $\hat{f}(n)=0$ for all $n$ then $f=0$.

**Theorem 6.19.** $T:L^1\to B$ is not surjective. In other words, there exists a sequence $\{a_n\}_n$ of complex numbers with $|a_n|\to 0$ as $|n|\to\infty$ that is not the Fourier coefficients of $L^1$ functions.

Both theorem needs some preliminaries. We first prove **Theorem 6.18.** (the uniqueness).

**Definition.** We say that $\{K_\delta\}_{\delta>0}:\mathbb{R}\to\mathbb{R}$ is an approximation to the identity if
- $\int_\mathbb{R} K_\delta(x)dx=1$
- $|K_\delta(x)|\le A/\delta$ for all $\delta>0$, i.e. $K_\delta(x)=O(1/\delta)$.
- $|K_\delta(x)|\le A\delta/|x|^2$ for all $\delta>0$ and $x\in\mathbb{R}$.

For example, the Poisson kernel for the disc is an approximation to the identity, given by

$$\frac{1}{2\pi}P_r(x):=\frac{1}{2\pi}\frac{1-r^2}{1-2r\cos x+r^2}\chi_{|x|\le \pi}$$

where $r=1-\delta$. Another example of of the approximation to the identity is a collection of $F_\delta$ where $F_\delta$ denotes the rectangles whose vertices are $(-\delta/2, 0), (\delta/2, 0), (\delta/2, 1/\delta)$ and $(-\delta/2, 1/\delta)$ (밑변은 $x$축 위의 길이 $\delta$인 변, 높이가 $1/\delta$이며 $y$축에 대칭인 직사각형).

주 : Poisson kernel for the disc, $P_{1-\delta}(x)/2\pi$가 실제로 approximation to the identity인 것을 확인하는 계산은 생략하자 (렉쳐노트에도 생략되어 있다). 계산은 식을 적절히 조작해서 확인할 수 있다.

**Definition.** The convolution $f*g$ for $f, g\in L^1$ is defined by

$$(f*g)(x):=\int f(x-y)g(y)dy$$

Then $f*g$ is well defined and $f*g\in L^1$ as

$$\iint |f(x-y)g(y)|dydx=\iint |f(x-y)||g(y)|dxdy=\int|f|\int|g|=\|f\|_1\|g\|_1<\infty$$

주 : 첫 번째 등식은 Tornelli theorem이다. $f, g$가 모두 적분 가능하므로 $|f|, |g|$는 적분이 유한한 nonnegative function이고 따라서 Tornelli theorem에 의하여 적분의 순서를 바꿀 수 있다. 그러면

$$\iint |f(x-y)||g(y)|dxdy=\int|g(y)|\left(\int |f(x-y)|dx\right)dy=\|f\|_1\|g\|_1$$

이므로 $\int |(f*g)(x)|dx<\infty$이고 따라서 $(f*g)(x)<\infty$ for a.e. $x$이니 거의 모든 $x\in\mathbb{R}$에 대해 $(f*g)(x)$가 잘 정의되고, 적분가능하다.

**Theorem 6.20.** If $\{K_\delta\}_{\delta>0}$ is an approximation to the identity and $f\in L^1(\mathbb{R})$ then

$$(f*K_\delta)(x)\to f(x)$$

as $\delta\to 0$ for a.e. $x$.

주 : Stein, Fourier Analysis 교재를 공부할 때 이 내용을 했던 것 같은데, 그때는 $f$를 연속함수로 뒀던 것 같다. 연속함수라면 모든 $x$에 대해 수렴하며, 당시에는 $\{K_\delta\}$를 good kernel이라고 불렀다.

The Lebesgue differentiation theorem is a special case of **Theorem 6.20.** Recall, the Lebesgue set $L_f$ is defined by

$$L_f:=\Bigg\{x\in\mathbb{R} : \lim_{r\to 0}\frac{1}{m(B(r, x))}\int_{B(r, x)}|f(y)-f(x)|dy=0\Bigg\}$$

then we have shown that $m((L_f)^C)=0$ (see **Theorem 3.20.** of [[해석학 1, 7주차-2026-04-16]]). Also, we have the following lemma.

**Lemma 6.2.** Suppose that $f\in L^1(\mathbb{R})$. Let $x\in L_f$ and define

$$A(r)=\frac{1}{r}\int_{|y|\le r}|f(x-y)-f(x)|dy$$

for $r>0$. Then $A(r)$ is a continuous function of $r>0$ and $A(r)\to 0$ as $r\to 0$. Moreover, $A(r)$ is a bounded function.

**proof.** That $A(r)\to 0$ as $r\to 0$ is immediate from $x\in L_f$ and the definition of $A(r)$ with the simple change of variables, $x-y=u$ then

$$\lim_{r\to 0}\frac{1}{2r}\int_{|y-x|\le r}|f(y)-f(x)|dy=\lim_{r\to 0}\frac{1}{2r}\int_{|u|\le r}|f(x-u)-f(x)|du=\lim_{r\to 0}\frac{A(r)}{2}$$

For the continuity, let

$$F(r)=\int_{|y|\le r}|f(x-y)-f(x)|dy$$

then $A(r)=F(r)/r$ hence it suffices to show that $F(r)$ is continuous on $r>0$. Then we may show that $\lim_{r_j\to r}F(r_j)=F(r)$ by applying the dominated convergence theorem. Finally for the boundedness, if $0<r<1$ there is nothing to prove (since $A(r)$ is continuous). If $r>1$ then

$$|A(r)|\le \frac{1}{r}\int_{|y|\le r} |f(x-y)|dy+\frac{1}{r}\int_{|y|\le r} |f(x)|dy\le \int_\mathbb{R} |f(x-y)|dy+2|f(x)|<\infty$$

so we are done.

**proof of Theorem 6.20.** We claim that $(f*K_\delta)(x)\to f(x)$ as $\delta\to 0$ for a.e. $x$. Write

$$|(f*K_\delta)(x)-f(x)|\le\int |f(x-y)-f(x)|\cdot|K_\delta(y)|dy=\int_{|y|\le \delta}+\sum_{k=0}^\infty \int_{2^k\delta<|y|\le 2^{k+1}\delta}$$

The first term is bounded since

$$\int_{|y|\le\delta} |f(x-y)-f(x)||K_\delta(y)|dy\le \frac{c}{\delta}\int_{|y|\le\delta} |f(x-y)-f(x)|dy= cA(\delta)$$

with the property of the approximation to the identity, $|K_\delta(y)|\le c/\delta$ for all $\delta>0$. Now each term in the infinite sum is estimated similarly ;

$$\begin{aligned} \int_{2^k\delta<|y|\le 2^{k+1}\delta} |f(x-y)-f(x)||K_\delta(y)|dy &\le\frac{c\delta}{(2^k\delta)^2}\int_{|y|\le 2^{k+1}\delta}|f(x-y)-f(x)|dy\\
&\le \frac{c'}{2^k}\frac{1}{2^{k+1}\delta}\int_{|y|\le 2^{k+1}\delta}|f(x-y)-f(x)|dy=\frac{c'}{2^k}A(2^{k+1}\delta)\end{aligned}$$

Putting this together, we get

$$|(f*K_\delta)(x)-f(x)|\le cA(\delta)+c'\sum_{k=0}^\infty\frac{A(2^{k+1}\delta)}{2^k}$$

and since $A(r)\to 0$ as $r\to 0$, we find that the RHS tends to 0 as $\delta\to 0$ so we are done.

Now we can prove the uniqueness theorem. The natural idea is to show that

$$\sum_{n=-N}^N \hat{f}(n)e^{inx}\to f(x)\;\;\text{  for a.e.  }x\text{  as  } N\to\infty\text{ and }r\to 1^-$$

But this is not always the case (반례가 존재). To resolve this problem, we define a similar sum and this proves the theorem.

주 : 푸리에 역변환의 discrete analogy처럼 보인다.

**Theorem 6.18.** $T: L^1\to B$ is injective. In particular, if $\hat{f}(n)=0$ for all $n$ then $f=0$.

**proof.** The desired result follows from

$$\sum_{n=-\infty}^\infty \hat{f}(n)r^{|n|}e^{inx}\to f(x)$$

for a.e. $x$ as $r\to 1^-$ (여기서 $r^{|n|}$이 'smoother' 역할을 해줘서, 위에서의 반례를 제거해준다). First, recall the identity

$$\sum_{n=-\infty}^\infty r^{|n|}e^{iny}=P_r(y)=\frac{1-r^2}{1-2r\cos y+r^2}$$

주 : 좌변을 등비급수로 전개하면 Poisson kernel $P_r(y)$에 대한 식을 얻을 수 있다.

Note that $\{P_r(y)\}_{r>0}$ is an approximation to the identity for $r=1-\delta$. For $f\in L^1([-\pi, \pi])$, we consider $f$ as a $2\pi$-periodic function on $\mathbb{R}$. Then it suffices to show that

$$\sum_{n=-\infty}^\infty \hat{f}(n)r^{|n|}e^{inx}=\frac{1}{2\pi}\int_{-\pi}^\pi f(x-y)P_r(y)dy$$

for a.e. $x$ then since $P_r(y)$ is an approximation to the identity, by **Theorem 2.20.**, the RHS tends to $f(x)$ as $r\to 1^-$ so we are done. The claim is proved easily by applying the dominated convergence theorem for the RHS ;

$$\begin{aligned}\frac{1}{2\pi}\int_{-\pi}^\pi f(x-y)\sum_{n=-\infty}^\infty r^{|n|}e^{iny}dy&=\sum_{n=-\infty}^\infty r^{|n|}\frac{1}{2\pi}\int_{-\pi}^\pi f(x-y)e^{iny}dy\\
&=\sum_{n=-\infty}^\infty \hat{f}(n)r^{|n|}e^{inx}\end{aligned}$$

by the change of variables, $x-y=u$. Then this proves injectivity of $T$, as $\hat{f}(n)=0$ for all $n$ implies $f=0$.

주 : 첫 번째 등식은 DCT에 의해 참인데, integrand인 $f(x-y)r^{|n|}e^{iny}$에 대해 $r<1$이고 $f$가 유계이므로 $\sum_n\int|f(x-y)r^{|n|}e^{iny}|=\sum_n\int|f(x-y)|r^{|n|}<\infty$이고, $\sum_n f(x-y)e^{iny}r^{|n|}$도 적분가능하므로 **Theorem 2.25.** of [[해석학 1, 5주차-2026-04-11]]에 의하여 적분과 무한합의 순서를 바꿀 수 있다.

Now we show that $T$ is not surjective. First, we need the following lemma.

**Lemma 6.3.** For any $N\ge 1$ we have

$$\Bigg\|\sum_{n=-N}^N e^{inx}\Bigg\|_{L^1([-\pi, \pi])}\ge c\log N$$

**proof.** Here we omit the proof (just a typical manipulation of integrals).

**Theorem 6.19.** $T:L^1\to B$ is not surjective. In other words, there exists a sequence $\{a_n\}_n$ of complex numbers with $|a_n|\to 0$ as $|n|\to\infty$ that is not the Fourier coefficients of $L^1$ functions.

**proof.** $T:L^1\to B$ is linear and is bounded as

$$\|T(f)\|_\text{sup}=\sup|\hat{f}(n)|\le \frac{1}{2\pi}\int_{-\pi}^\pi |f(x)|dx=\|f\|_{L_1} \Rightarrow \|T\|\le 1$$

hence $T$ is continuous (note, a linear map between normed vector sapces is continuous if and only if it is bounded). We have shown that $T$ is injective. Now suppose $T$ is surjective then $T$ is bijective. Here we apply **Corollary 5.11.** of [[해석학 1, 11주차-2026-05-16]] which was direct from the open mapping theorem. Then we have $T^{-1}\in L(B, L^1)$ hence $T^{-1}$ is bounded, concluding

$$c\|f\|_{L^1}\le \|T(f)\|_\infty\le \|f\|_{L^1}\;\;\;\cdots\;\;\;(a)$$

for all $f\in L^1$. Now using **Lemma 6.3.** take $f$ as the Dirichlet kernel, i.e.

$$f(x)=D_N(x)=\sum_{|n|\le N}e^{inx}$$

then the lemma implies $\|f\|_{L^1}\to\infty$ as $N\to\infty$. Then we must have $\|T(f)\|_\infty\to\infty$ from (a). But the Fourier coefficients of $f$ is either 0 or 1, hence

$$T(f)=\{\hat{f}(n)\}\Rightarrow \|T(f)\|_\text{sup}=\sup|\hat{f}(n)|=1$$

This is a contradiction, thus $T$ is not surjective.

## The $L^2$ theory
The key result is that there is one-to-one correspondence between $L^2$ and $\ell^2$. This is just a corollary of what we have proved so far. Recall that $L^2$ and $\ell^2$ are both the Hilbert spaces.

**Theorem 6.22.** Let $f\in L^2([-\pi, \pi])$. Then we have the Parseval's relation,

$$\sum_{n=-\infty}^\infty |\hat{f}(n)|^2=\frac{1}{2\pi}\int_{-\pi}^\pi |f(x)|^2 dx$$

and the mapping $f\mapsto \{\hat{f}(n)\}$ is a unitary corrrespondence between $L^2([-\pi, \pi])$ and $\ell^2(\mathbb{Z})$. Moreover, the Fourier series of $f$ converges to $f$ in the $L^2$-norm, i.e.

$$\frac{1}{2\pi}\int_{-\pi}^\pi |f(x)-S_N(f)(x)|^2 dx\to 0$$

as $N\to\infty$ where

$$S_N(f)=\sum_{|n|\le N}\hat{f}(n)e^{inx}$$

**proof.** By [[해석학 1, 11주차-2026-05-16]], it suffices to show that $\{e^{inx}\}$ is an orthonormal basis for $L^2([-\pi, \pi])$ then since

$$\langle f(x), e^{inx}\rangle=\frac{1}{2\pi}\int_{-\pi}^\pi f(x)e^{-inx}dx=\hat{f}(n)$$

the Parseval's relation and that the mapping $f\mapsto \{\hat{f}(n)\}=\{\langle f(x), e^{inx}\rangle\}$ is unitary follows immediately. The last assertion is immediate from the third assertion of **Theorem 6.15.** of [[해석학 1, 11주차-2026-05-16]].

$\{e^{inx}\}$ is an orthonormal basis for $L^2([-\pi, \pi])$ if $\|e^{inx}\|=1$ and $\langle f(x), e^{inx}\rangle=0$ for all $n$ implies $f=0$. But both are immediate and especially, the latter is a consequence of the injectivity of $T:L^1\to B$ as $L^2\subset L^1$ and $\ell^2(\mathbb{Z})\subset B$.

주 : 여기서 $L^2, L^1$은 모두 $[-\pi, \pi]$로 제한된 공간, 즉 $L^2([-\pi, \pi])$와 $L^1([-\pi, \pi])$를 가리킨다 (일반적으로는 $L^2\subset L^1$이 아니고, finite measure를 가진 $E$에 대해서면 $L^2(E)\subset L^1(E)$이다). 이때 $L^2([-\pi, \pi])\subset L^1([-\pi, \pi])$는 Cauchy-Schwarz inequality로부터 얻는데,

$$\int_{-\pi}^\pi |f(x)|dx\le \left(\int_{-\pi}^\pi |f(x)|^2dx\right)^{1/2}\left(\int_{-\pi}^\pi 1dx\right)^{1/2}$$

이기 때문이다.
주2 : [[해석학 1, 11주차-2026-05-16]]에서 Hilbert space에 대해 정리한 내용으로 Fourier series의 수렴에 관한 문제를 한 번에 해결했다. 특히, $\{e^{inx}\}$가 orthonormal basis임을 보이기 위해 $L^1$ theory의 injectivity 내용이 필요했던 것이다.

## Divergence of Fourier series
**Proposition 6.11.** Let $\mathcal{B}_\text{conti}$ denote a normed space of continuous functions on $[-\pi, \pi]$ with the sup-norm. Then $\mathcal{B}_\text{conti}$ is a Banach space.

**proof.** Sup-norm convergence $\Leftrightarrow$ uniform convergence임을 기억하자. $\mathcal{B}_\text{conti}$ 안의 임의의 코시수열 $\{f_n\}$을 생각하면, 각 $x$에 대해 $\{f_n(x)\}$가 $\mathbb{C}$의 코시수열이므로 수렴한다. 이때 $f(x)=\lim_n f_n(x)$로 정의하면 $f$는 잘 정의된 함수이고, $f_n$은 $f$로 고르게 수렴하므로 $f\in\mathcal{B}_\text{conti}$이다. 따라서 $\mathcal{B}_\text{conti}$는 Banach space.

**Theorem 6.23.** The followings are true.
- Given any $x_0\in [-\pi, \pi]$, there is a continuous function whose Fourier series diverges at $x_0$.
- In fact, the set of continuous functions whose Fourier series diverges on a dense set in $[-\pi, \pi]$ is generic in $\mathcal{B}_\text{conti}$.

주 : A set is called generic if its complement is of the first category.
주2 : 따라서, 두 번째 명제가 말하는 것은 $\mathcal{B}_\text{conti}$의 대부분의 함수는 $[-\pi, \pi]$의 dense set에서 그 Fourier series가 발산한다는 것이다.

**proof.** Considering $f\in \mathcal{B}_\text{conti}$ as $2\pi$-periodic function on $\mathbb{R}$, we may assume $x_0=0$. Let $\ell_N$ be the linear functional on $\mathcal{B}_\text{conti}$ defined by

$$\ell_N(f)=S_N(f)(0)=\frac{1}{2\pi}\int_{-\pi}^\pi f(-y)D_N(y)dy$$

Here, note that

$$S_N(f)(x)=\sum_{|n|\le N}\hat{f}(n)e^{inx} \Rightarrow S_N(f)(0)=\sum_{|n|\le N}\hat{f}(n)=\frac{1}{2\pi}\int_{-\pi}^\pi f(-y)D_N(y)dy$$

with the Dirichlet kernel

$$D_N(y)=\sum_{|n|\le N}e^{iny}$$

Now suppose there is no continuous function whose Fourier series diverges at $x_0=0$ then

$$\sup_N |\ell_N(f)|=\sup_N |S_N(f)(0)|<\infty$$

for any $f\in\mathcal{B}_\text{conti}$. Since $\mathcal{B}$ is a Banach space and each $\ell_N$ is a linear functional on $\mathcal{B}$, by the uniform boundedness principle (see **Theorem 5.13.** of [[해석학 1, 11주차-2026-05-16]]) we get $\sup_N \|\ell_N\|<\infty$ in the sense of the operator norm. Now we claim that $\ell_N$ is continuous for all $N$ and $\|\ell_N\|\to \infty$ as $N\to\infty$. The continuity follows from

$$|\ell_N(f)|\le\frac{1}{2\pi}\int_{-\pi}^\pi |f(-y)||D_N(y)|dy\le L_N\|f\|$$

for

$$L_N=\frac{1}{2\pi}\int_{-\pi}^\pi |D_N(y)|dy$$

and in fact, we may show that

$$\|\ell_N\|=\sup_{f\in \mathcal{B}}\frac{|\ell_N(f)|}{\|f\|}=L_N$$

then $\ell_N$ is continuous and $\|\ell_N\|\to\infty$ as $N\to\infty$ ; by **Lemma 6.3.** we have $L_N=\|D_N(x)\|_{L^1}\ge c\log N$ hence $\|\ell_N\|\to \infty$ as $N\to\infty$. This contradicts to the uniform boundedness theorem, hence we get a contradiction $\Rightarrow$ there is a continuous function whose Fourier series diverges at $x_0=0$.

For the second item of the theorem, fix a countable dense set $E \subset [-\pi,\pi]$. For each $x \in E$, let $\ell_{N,x}$ be the continuous linear functional on $\mathcal{B}_{\text{conti}}$ defined by

$$\ell_{N,x}(f) = S_N(f)(x)$$

Since translation by $x$ is an isometry on $\mathcal{B}_{\text{conti}}$, we have $\|\ell_{N,x}\| = \|\ell_N\| = L_N$ for all $N$. In particular, $\sup_N \|\ell_{N,x}\| = \infty$.

Now for each $m \ge 1$, let

$$F_{x,m}
:=
\left\{
f \in \mathcal{B}_{\text{conti}} :
\sup_N |\ell_{N,x}(f)| \le m
\right\}$$

Since each $\ell_{N,x}$ is continuous, $F_{x,m}$ is closed. We claim that $F_{x,m}$ has empty interior. Indeed, suppose that $F_{x,m}$ contains an open ball of radius $r>0$ centered at $f_0$. Then for any $h \in \mathcal{B}_{\text{conti}}$ with $\|h\| \le 1$, both $f_0$ and $f_0 + \frac{r}{2}h$ belong to $F_{x,m}$. Hence for all $N$,

$$\frac{r}{2}|\ell_{N,x}(h)|
=
\left|
\ell_{N,x}\left(f_0+\frac{r}{2}h\right)-\ell_{N,x}(f_0)
\right|
\le 2m$$

It follows that $\|\ell_{N,x}\| \le 4m/r$ for all $N$, a contradiction. Thus $F_{x,m}$ is nowhere dense.

Therefore the set of $f$ for which $(S_N(f)(x))_N$ is bounded is $\bigcup_{m=1}^{\infty} F_{x,m}$, which is of the first category. Then since $E$ is countable, the set

$$\bigcap_{x\in E}
\left\{
f \in \mathcal{B}_{\text{conti}} :
\sup_N |S_N(f)(x)| = \infty
\right\}$$

is generic in $\mathcal{B}_{\text{conti}}$. For every $f$ in this intersection, its Fourier series diverges at every point of $E$. Since $E$ is dense in $[-\pi,\pi]$, the set of continuous functions whose Fourier series diverges on a dense set contains a generic set, and hence is itself generic.
