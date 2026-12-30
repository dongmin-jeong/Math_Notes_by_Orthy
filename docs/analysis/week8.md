# Fundamental Theorem of Calculus for Lebesgue Integration

## Fucntions of bounded variation
The theorems of the preceding section apply in particular on the real line, because of the correspondence between regular Borel measures and right-continuous increasing functions (check Section 1.5). As before, we adopt the notation that if $F$ is an increasing, right continuous function on $\mathbb{R}$, $\mu_F$ is the Borel measure determined by the relation $\mu_F((a, b])=F(b)-F(a)$. Also, throughout this section the term almost everywhere will always refer to Lebesgue measure.

주 : [해석학 1, 2주차](week2.md)의 **Proposition**과 [해석학 1, 3주차](week3.md)의 **Theorem 1.16**을 참고하자.

Our first result uses the Lebesgue differentiation theorem to prove the a.e. differentiability of increasing function.

**Theorem 3.23.** Let $F:\mathbb{R}\to\mathbb{R}$ be increasing and $G(x)=F(x+)$.
- The set of points at which $F$ is discontinuous is countable.
- $F$ and $G$ are differentiable a.e. and $F'=G'$ a.e.

**proof.** The first assertion is simple (we have done this before - 해개연에서도 다루는 명제). The proof of the second assertion is quite tricky, but we omitted the theorem on the lecture.

As positive measures on $\mathbb{R}$ are related to increasing functions (1-1 correspondence given by **Theorem 1.16.**), complex measures on $\mathbb{R}$ are related to so-called functions of bounded variation.

**Definition.** If $F:\mathbb{R}\to\mathbb{C}$ and $x\in\mathbb{R}$ we define

$$T_F(x)=\sup\Bigg\{\sum_1^n |F(x_j)-F(x_{j-1})|\Bigg\}$$

for the partition $-\infty<x_0<x_1<\cdots<x_n=x$. We call $T_F(x)$ the total variation function of $F$. We observe that the sums in the definition of $T_F$ are made bigger if the additional subdivision points $x_j$ are added. Hence $T_F(x)$ is increasing with values on $[0, \infty]$ as

$$T_F(b)-T_F(a)=\sup\Bigg\{\sum_1^n |F(x_j)-F(x_{j-1})| : a=x_0<x_1<\cdots<x_n=b\Bigg\}$$

If $T_F(\infty)=\lim_{x\to\infty} T_F(x)$ is finite, we say that $F$ is of bounded variation on $\mathbb{R}$ and denote the space of all such $F$ by $BV$. More generally, $T_F(b)-T_F(a)$ is called the total variation of $F$ on $[a, b]$ and we denote $F\in BV([a, b])$ if $T_F(b)-T_F(a)$ is finite.

**Remark.** Suppose $F\in BV$. Its restriction to $[a, b]$ is in $BV([a, b])$ (obvious) and its total variation on $[a, b]$ is nothing but $T_F(b)-T_F(a)$ and this is easily verified. Conversely, if $F\in BV([a, b])$ and we set $F(x)=F(a)$ for $x<a$ and $F(x)=F(b)$ for $x>b$ (adequate truncation of $BV$) then $F\in BV$.

주 : 따라서 $BV$에서 성립하는 명제는 $BV([a, b])$에서도 성립한다.
주2 : 만약 $F$가 충분히 매끄럽다면, 다시 말해 $C^1$급이면 $F$의 total variation은 곡선의 길이다.
주3 : 처음에 Borel measure와 right-continuous increasing function 사이의 대응을 강조했는데, 여기에 집중해서 앞으로의 내용을 공부해야 할 것 같다.

**Lemma 3.26.** If $F\in BV$ is real-valued, then $T_F+F$ and $T_F-F$ are increasing.

**proof.** If $x<y$ and for given $\epsilon>0$, we may take a partition $x_0<\cdots<x_n=x$ such that

$$\sum_1^n |F(x_j)-F(x_{j-1})|\ge T_F(x)-\epsilon$$

then $\sum_1^n |F(x_j)-F(x_{j-1})|+|F(y)-F(x)|\le T_F(y)$. Hence rewriting $F(y)$ by $F(y)=(F(y)-F(x))+F(x)$ we get that

$$\begin{aligned}T_F(y)\pm F(y)&\ge \sum_1^n |F(x_j)-F(x_{j-1})|+|F(y)-F(x)|\pm F(y)\\
&\ge\sum_1^n |F(x_j)-F(x_{j-1})|+|F(y)-F(x)|\pm((F(y)-F(x))+F(x))\\
&\ge T_F(x)-\epsilon\pm F(x)\end{aligned}$$

Since $\epsilon>0$ is arbitrary, we get that $T_F(y)\pm F(y)\ge T_F(x)\pm F(x)$ for any $x<y$ and this completes the proof.

**Theorem 3.27.** These are basic properties of bounded variation function.
- $F\in BV$ iff $\text{Re}(F)\in BV$ and $\text{Im}(F)\in BV$.
- If $F:\mathbb{R}\to\mathbb{R}$ then $F\in BV$ iff $F$ is the difference of two bounded increasing functions ; for $F\in BV$ these functions may be taken to be $(T_F+F)/2$ and $(T_F-F)/2$.
- If $F\in BV$ then $F(x+)=\lim_{y\searrow x} F(y)$ and $F(x-)=\lim_{y\nearrow x} F(y)$ exist for all $x\in \mathbb{R}$ as do $F(\pm\infty)=\lim_{y\to\pm\infty} F(y)$.
- If $F\in BV$, the set of points at which $F$ is discontinuous is countable.
- If $F\in BV$ and $G(x)=F(x+)$, then $F'$ ad $G'$ exist and are equal a.e.

**proof.** For (a), note

$$\begin{aligned}|F(x_j)-F(x_{j-1})|\le |\text{Re}(F)(x_j)-\text{Re}(F)(x_{j-1})|+|\text{Im}(F)(x_j)-\text{Im}(F)(x_{j-1})|\end{aligned}$$


so $F\in BV$ if $\text{Re}(F), \text{Im}(F)\in BV$. Only if part is obvious.

Now for (b), if $F$ is the diffrence of two bounded increasing function, i.e. $F=G-H$ for bounded increasing $G,H$ on $\mathbb{R}$. Since bounded increasing function is automatically of bounded variation, $G, H\in BV$ hence its linear combination, $F=G-H\in BV$. Only if part comes from **Lemma 3.26.** ; suppose $F\in BV$ then $F=(T_F+F)/2-(T_F-F)/2$ where $T_F\pm F$ are increasing. Then for any $x<y$ we have $T_F(x)\pm F(x)\le T_F(y)\pm F(y)$ we have

$$|F(y)-F(x)|\le T_F(y)-T_F(x)\le T_F(\infty)-T_F(-\infty)<\infty$$

hence $F$ is bounded. This yields that $T_F\pm F$ is bounded, hence $F$ is a difference of two bounded increasing functions.

Then (c), (d) and (e) follow from (a), (b) and **Theorem 3.23.** so we are done.

주 : 특히 (d)와 (e)는 **Theorem 3.23**의 직접적 결과다.
주2 : (c)를 보자. (b)에 의하면 $F\in BV$는 유계단조증가함수의 차로 표현되는데, 단조증가함수는 실수의 완비성에 의하여 항상 좌 / 우극한을 가지므로 (그 둘이 같을 필요는 없지만 각각 반드시 존재한다) 모든 $x\in \mathbb{R}$에 대해 좌 / 우극한 $F(x+), F(x-)$이 존재한다.

To be more precise ; $F(x+)=\inf_{y>x} F(y), F(x-)=\sup_{y<x} F(y)$ as $F$ increases, and the infimum and supremum exist as $F$ is bounded.

**Definition.** The representation

$$F=\frac{T_F+F}{2}-\frac{T_F-F}{2}$$

for real-valued $F\in BV$ is called the Jordan decomposition of $F$ and $(T_F+F)/2$ and $(T_F-F)/2$ are called the positive and negative variations of $F$, respectively.

**Theorem 3.27.** (a, b) leads to the connection between $BV$ and the space of complex Borel measures on $\mathbb{R}$. To make this precise, we introduce the space $NBV$ defined by

$$NBV=\{F\in BV : F\text{ is right continuous and }F(-\infty)=0\}$$

which stands for the normalized $BV$. Observe that if $F\in BV$ then the function $G$ defined by $G(x)=F(x+)-F(-\infty)$ is in $NBV$ and $G'=F'$ a.e.

주 : 우리는 결국 bounded variation function, $F\in BV$와 Borel measure on $\mathbb{R}$, $\mu$를 $F=F_\mu$이고 $\mu((-\infty, x])=F(x)$이도록 대응시키고 싶다 (우리 마음 속에서 바라고 있다). 그런데 $BV$는 너무 '널널해서' 하나의 Borel measure $\mu$에 여러 개의 $F\in BV$가 대응된다. 기본적으로 $\mu((a, b])=F(b)-F(a)$로 정의되기를 바라는데, 이때 평행이동에 의해 $F$는 유일하게 결정되지 않는다. 이 대응을 일대일로 만들기 위해 조건을 맞춰준 공간이 (즉 $F(-\infty)=0$을 고정하여) 평행이동의 효과를 제거한 공간이 바로 $NBV$이다. 그런데 문제는 평행이동만이 아니다. 불연속점은 기껏해야 가산개이므로 $\mu((a, b])$에 영향을 주지 않는데, 따라서 이 가산개의 불연속점이 유일성을 해친다. 여기서 $F$를 right-continuous로 고정하여 불연속점까지 컨트롤해 준다. 이때 Borel measure $\mu$와 $F\in NBV$ 사이의 일대일 대응을 생각할 수 있다.
주2 : 우연속성이 정말 중요하다. 우연속성 덕분에 불연속점에서 $F$의 거동을 잘 제어할 수 있고, $F\in BV$가 주어졌을 때 $G(x)=F(x+)-F(-\infty)$로 정의하는 것도 그래야만 $G\in NBV$를 보장할 수 있기 때문이다. 만약 $G(x)=F(x)-F(-\infty)$로 정의하면 $G$는 우연속성을 잃을 수 있다.

Now we present the correspondence between complex Borel measure and an element in $NBV$. Before that, we first prove the lemma.

**Lemma 3.28.** If $F\in BV$ then $T_F(-\infty)=0$. If $F$ is also right continuous, then so is $T_F$ (hence if $F\in BV$ is right continuous, $T_F\in NBV$ ; that $T_F\in BV$ is obvious since it is bounded increasing function).

**proof.** For any $\epsilon>0$ and $x\in \mathbb{R}$, we may choose a partition $x_0<\cdots<x_n=x$ so that

$$\sum_{j=1}^n |F(x_j)-F(x_{j-1})|\ge T_F(x)-\epsilon$$

Note that $T_F(x)-T_F(x_0)\ge \sum_1^n|F(x_j)-F(x_{j-1})|\ge T_F(x)-\epsilon$ by definition (3.24) we see that $T_F(y)\le T_F(x_0)\le \epsilon$ for $y\le x_0$. Since our choice $\epsilon>0$ is arbitrary, $T_F(-\infty)=0$.

주 : $F\in BV$가 필요한 것은 $T_F(x)$를 양변에서 뺄 수 있어야 하기 때문이다 ($T_F(x)<\infty$ for any $x$).

Now for the second assertion, suppose $F$ is right continuous. To claim that $T_F$ is right continuous, for given $x\in\mathbb{R}$ and any $\epsilon>0$, let $\alpha=T_F(x+)-T_F(x)$. We may choose $\delta>0$ so that $|F(x+h)-F(x)|<\epsilon$ and $T_F(x+h)-T_F(x+)<\epsilon$ whenever $0<h<\delta$ (this is just a definition). For any such $h$, we may take a partition $x=x_0<\cdots<x_n=x+h$ so that

$$\sum_{j=1}^n |F(x_j)-F(x_{j-1})|\ge \frac{3}{4}[T_F(x+h)-T_F(x)]\ge \frac{3}{4}\alpha$$

hence

$$\sum_{j=2}^n |F(x_j)-F(x_{j-1})|\ge \frac{3}{4}\alpha-|F(x_1)-F(x_0)|\ge \frac{3}{4}\alpha-\epsilon$$

주 : $|F(x_1)-F(x_0)|\le\epsilon$임은 $F$가 right-continuous이므로 명백하다.

Likewise, we may find another partition $x=t_0<\cdots<t_m=x_1$ such that

$$\sum_{j=1}^m |F(t_j)-F(t_{j-1})|\ge \frac{3}{4}\alpha$$

then

$$\begin{aligned} \alpha+\epsilon&>T_F(x+h)-T_F(x)\\ &\ge \sum_{j=2}^n |F(x_j)-F(x_{j-1})|\\ &\ge \sum_{j=1}^m |F(t_j)-F(t_{j-1})|+\sum_{j=2}^n |F(x_j)-F(x_{j-1})|\ge \frac{3}{2}\alpha-\epsilon\end{aligned}$$

hence $\alpha<4\epsilon$. This proves $T_F(x+)-T_F(x)=\alpha<4\epsilon$ for any $\epsilon>0$, proving that $T_F$ is right continuous.

주 : $T_F(x_1)-T_F(x)\ge T_F(x+)-T_F(x)=\alpha$이므로 $\sum_1^m |F(t_j)-F(t_{j-1})|\ge 3\alpha/4$인 partition $x=t_0<\cdots<t_m=x_1$을 잡을 수 있다 (supremum으로 정의된 $T_F(x_1)-T_F(x)$의 특성 상).

**Theorem 3.29.** If $\mu$ is a complex Borel measure on $\mathbb{R}$ and $F(x)=\mu((-\infty, x])$ then $F\in NBV$. Conversely, if $F\in NBV$, there is a unique complex Borel measure $\mu_F$ such that $F(x)=\mu_F((-\infty, x])$. Moreover, $|\mu_F|=\mu_{T_F}$.

**proof.** If $\mu$ is a complex measure, write $\mu=(\mu_1^+-\mu_1^{-})+i(\mu_2^+-\mu_2^-)$ where $\mu_j^{\pm}$ are finite measures (by definition), which are the Jordan decomposition of signed measures $\mu_j$. Since $\mu_j^{\pm}$ are positive finite measures, $F_j^{\pm}:=\mu_j^{\pm}((-\infty, x])$ are increasing and right continuous function with $F_j^{\pm}(-\infty)=0$ and $F_j^{\pm}(\infty)=\mu_j^{\pm}(\mathbb{R})<\infty$ hence $F_j^{\pm}\in BV$ in relation with **Theorem 1.16.** of Chapter 1. Then by **Theorem 3.27.** we get that $F=(F_1^+-F_1^-)+i(F_2^+-F_2^-)\in NBV$ since $F\in BV$, $F(-\infty)=0$ by construction and $F$ is right-conitnuous.

Conversely, take any $F\in NBV$ then $\text{Re}(F)$ and $\text{Im}(F)$ can be written in the difference of two bounded increasing function, hence we may write $F=(F_1^+-F_1^-)+i(F_2^+-F_2^-)$ where each $F_j^{\pm}$ is a Jordan decomposition. Note that for $F\in BV$, the Jordan decomposition is given by $F=(T_F+F)/2-(T_F-F)/2=F^+-F^-$. As $F\in BV$, **Theorem 3.27.** (b) implies that $F^{\pm}$ is bounded increasing hence in $BV$. Also, **Lemma 3.28.** assures that $F\in BV$ implies $T_F(-\infty)=0$ and if $F$ is right continuous, so are $F^{\pm}$ hence if $F\in NBV$ then so are $F_j^{\pm}$. Since each $F_j^{\pm}$ gives rise to a measure $\mu_j^{\pm}$ as it is bounded increasing right-continuous function (again, by **Theorem 1.16.** of Chapter 1) so $F(x)=\mu_F((-\infty, x])$ where $\mu_F=(\mu_1^+-\mu_1^{-})+i(\mu_2^+-\mu_2^-)$.

주 : $F_j^{\pm}:\mathbb{R}\to\mathbb{R}$임은 명백하다 (by construction). **Theorem 1.16**을 사용하려면 increasing, right continuous여야 하는데, $NBV$면 충분하다. 마지막으로 $F=\mu_F$가 되려면 $F(-\infty)=0$ 조건이 필요한데, 이게 정확히 $NBV$의 조건이다. Boundedness는 복소측도 $\mu$가 정의되려면 각 $\mu_j^{\pm}$이 finite여야 하기 때문에 필요하다. 즉, $NBV$의 조건은 정확히 **Theorem 3.29**를 성립하게 만들기 위해 꼭 알맞다.
주2 : $|\mu_F|=\mu_{T_F}$임을 보이는 것은 Exercise 28.

**Proposition 3.30.** If $F\in NBV$ then $F'\in L^1(m)$. Moreover, $\mu_F\perp m$ iff $F'=0$ a.e. and $\mu_F\ll m$ iff $F(x)=\int_{-\infty}^x F'(t)dt$.

주 : 명백히 Lebesgue-Radon-Nikodym theorem을 사용하기 위한 발판이다. 이를 통해 미적분학의 기본정리에 닿을 수 있다.

**proof.** Since $F\in NBV$ we have a corresponding complex measure $\mu_F$ such that $F(x+h)-F(x)=\mu((x, x+h])$. Then we may write the differentiation

$$F'(x)=\lim_{h\to 0^+}\frac{F(x+h)-F(x)}{h}=\lim_{h\to 0+}\frac{\mu_F((x, x+h])}{m((x, x+h])}$$

Then by Lebesgue-Radon-Nikodym theorem and **Theorem 3.22.** (check [해석학 1, 7주차](week7.md)) we may write $d\mu_F=d\lambda+fdm$ where $m$ is a Lebesgue measure, $f$ a Radon-Nikodym derivative and $\lambda\perp m$ and

$$\lim_{h\to 0}\frac{\mu_F((x, x+h])}{m((x, x+h])}=f(x)$$

$m$-a.e. $x\in\mathbb{R}$. Hene $F'(x)=f(x)$ a.e. and since $f$, the Radon-Nikodym derivative is in $L^1(m)$ we have $F'\in L^1(m)$. Then the remainings are easy ; $\mu_F\perp m\Leftrightarrow f=0 \Leftrightarrow F'=0$ a.e. (주 : $\mu_F\perp m$이면 $d\mu_F=d\lambda+fdm$으로 나타냈을 때 절대연속 부분인 $fdm$이 영측도가 되어야 하고, 따라서 $f=0$이어야 한다). Fiinally, $\mu\ll m\Leftrightarrow \lambda=0$ hence

$$\mu_F((-\infty, x])=\int_{-\infty}^x f(t)dt=\int_{-\infty}^x F'(t)dt$$

and the converse is obvious.

주 : **Theorem 3.22**를 적용하려면 $\mu_F$가 'regular'임을 보여야 하는데, 이건 넘어가자. 교재에서는 **Theorem 1.18**을 확인하라고 언급되어 있으며, **Theorem 3.22** 앞의 remark에 regular measure의 정의가 있다.

Here, the condition $\mu_F\ll m$ can also be expressed directly in terms of $F$ (사실은 이게 먼저고, 그 뒤 측도의 절대연속 개념이 등장했다).

**Definition.** A function $F:\mathbb{R}\to\mathbb{C}$ is called absolutely continuous if for every $\epsilon>0$ there exists $\delta>0$ such that for any finite set of disjoint intervals $(a_1, b_1), \ldots, (a_N, b_N)$

$$\sum_{j=1}^N (b_j-a_j)<\delta \Rightarrow \sum_{j=1}^N |F(b_j)-F(a_j)|<\epsilon$$

More generally, $F$ is said to be absolutely continuous on $[a, b]$ if this condition is satisfied whenever the intervals $(a_j, b_j)$ all lie in $[a, b]$. Clearly, absolute continuity implies uniform continuity (take $N=1$). Observe that if $F$ is everywhere differentiable and $F'$ is bounded, then $F$ is absolutely continuous as

$$|F(b_j)-F(a_j)|\le \|F'\|_{\text{sup}}(b_j-a_j)$$

by the mean value theorem.

**Proposition 3.32.** If $F\in NBV$ then $F$ is absolutely continuous iff $\mu_F\ll m$.

주 : $\mu_F$와 $F\in NBV$ 사이의 대응이 absolute continuous로까지 이어진다. 사실은 이게 되도록 측도의 absolute continuity를 정의했다고 보는 것이 맞다.

**proof.** Suppose $\mu_F\ll m$. Recall **Theorem 3.5.** which states

**Theorem 3.5.** Let $\nu$ be a finite signed measure and $\mu$ a positive measure on $(X, \mathcal{M})$. Then $\nu\ll\mu$ if and only if for every $\epsilon>0$ there exists $\delta>0$ such that $|\nu(E)|<\epsilon$ whenever $\mu(E)<\delta$.

then since $F(x)=\mu_F((-\infty, x])$ and $|\mu_F|=\mu_{T_F}$ by **Theorem 3.29.** the absolute continuity of $F$ follows as for $E=\bigcup_1^N (a_j, b_j]$ we have $|F(b_j)-F(a_j)|\le T_F(b_j)-T_F(a_j)$.

Conversely, suppose $F$ is absolutely continuous. To claim $\mu_F\ll m$, we show that if $m(E)=0$ then $\mu_F(E)=0$ for Borel sets $E$ (as $\mu_F$ is a Borel measure). Let $\delta, \epsilon>0$ be those in the definition of absolute continuity of $F$. Take a Borel set $E$ such that $m(E)=0$ then  we may take an open set $U$ such that $E\subset U$ and $m(U)<\delta$ (check [해석학 1, 3주차](week3.md)). Since $U\subset\mathbb{R}$, we may write $U=\bigcup_1^\infty (a_k, b_k)$ where each open intervals are disjoint, then $m(U)=\sum_1^\infty (b_k-a_k)<\delta$. Then $\sum_1^N (b_{k}-a_{k})<\delta$ and $\sum_1^N |F(b_{k})-F(a_{k})|<\epsilon$ from the absolute continuity of $F$. Now let $N\to\infty$ we have $\sum_1^\infty |F(b_k)-F(a_k)|\le \epsilon$. Finally,

$$|\mu_F(E)|\le |\mu_F|(E)\le |\mu_F|(U)=\mu_{T_F}(U)=\sum_1^\infty [T_F(b_k)-T_F(a_k)]\le\epsilon$$

This implies $|\mu_F(E)|=0$ hence $\mu_F(E)=0$, proving $\mu_F\ll m$.

주 : 마지막 $\sum_1^\infty [T_F(b_k)-T_F(a_k)]\le\epsilon$ 부분이 가장 중요한데, $(b_k, a_k)$ 부분을 아무리 잘게 나눠도 그들을 모아서 만든 $U$에 대해 $m(U)<\delta$이므로 $\sum_k(\sum_j |F(x_j)-F(x_{j-1})|)<\epsilon$이고 따라서 $\sum_1^\infty [T_F(b_k)-T_F(a_k)]\le\epsilon$이 성립한다.

**Corollary 3.33.** If $f\in L^1(m)$ then the function $F(x)=\int_{-\infty}^x f(t)dt$ is in $NBV$ and is absolutely continuous, and $f=F'$ a.e. Conversely, if $F\in NBV$ is absolutely continuous, then $F'\in L^1(m)$ and $F(x)=\int_{-\infty}^x F'(t)dt$.

**proof.** $F\in NBV$, absolutely continuous $\Rightarrow$ $\mu_F\ll m$ by **Proposition 3.32.** hence $F'\in L^1(m)$ and $F(x)=\int_{-\infty}^x F'(t)dt$ by **Proposition 3.30.** Conversely, if $f\in L^1(m)$ then $\mu_F=fdm$ is a complex Borel measure hence $F\in NBV$ and since $fdm=d\mu_F\ll m$, $F$ is absolutely continuous by **Proposition 3.32.**

If we consider functions on bounded intervals, this result can be refined a bit.

**Lemma 3.34.** If $F$ is absolutely continuous on $[a, b]$ then $F\in BV([a, b])$.

기본적으로, 이건 되게 '당연해보이는' 명제다. 그림을 상상하면 명백하다.

**proof.** Let $\delta$ be as in the definition of absolute continuity, corresponding to $\epsilon=1$. Let $N$ be the greatest integer less than $\delta^{-1}(b-a)+1$. Take a partition $a=x_0<\cdots<x_n=b$ and inserting more subdivision points if neessary, we can collect at most $N$ groups of consecutive intervals such that the sum of the lengths in each group is less than $\delta$.

주 : 임의의 partition of $[a, b]$를 잡으면 각 구간의 길이 $x_j-x_{j-1}<\delta$가 안 될 수도 있다. 이를 방지하기 위하여 필요하다면 subdivision point를 더 집어넣고, 그 후 (필요하다면) 여러 개의 subinterval을 하나로 모아 만든 group (at most $N$ such groups)은 길이의 합이 $<\delta$가 되도록 만들어 줄 수 있다.

Then the sum $\sum_j |F(x_j)-F(x_{j-1})|$ over each group is at most 1 as $\sum(x_j-x_{j-1})<\delta$ and absolute continuity of $F$, it follows that the total variation of each group is at most 1. Since there are at most $N$ such groups for any partition of $[a, b]$, the total variation of $F$ on $[a, b]$ is at most $N$.

**Theorem 3.35. (Fundamental Theorem of Calculus for Lebesgue Integrals)** If $-\infty<a<b<\infty$ and $F:[a, b]\to\mathbb{C}$, the followings are equivalent.
- $F$ is absolutely continuous on $[a, b]$.
- $F(x)-F(a)=\int_a^x f(t)dt$ for some $f\in L^1([a, b], m)$.
- $F$ is differentiable a.e. on $[a, b]$, $F'\in L^1([a, b], m)$ and $F(x)-F(a)=\int_a^x F'(t)dt$.

**proof.** $(a)\Rightarrow (c)$ : We may assume $F(a)=0$ by subtracting a constant from $F$. Let $F(x)=0$ for $x<a$ and $F(x)=F(b)$ for $x>b$, then $F\in BV([a, b])$ is extended to $F\in BV$. As $F(-\infty)=0$ and $F$ is continuous, it is right continuous hence we have $F\in NBV$. Then by **Corollary 3.33.** we have $(c)$ and we are done.

$(c)\Rightarrow (b)$ : trivial

$(b)\Rightarrow (a)$ : Assume $(b)$ and extend $f\in L^1([a, b], m)$ by setting $f(t)=0$ for $t\notin [a, b]$ then $f\in L^1(m)$ hence $(a)$ follows immediately from **Corollary 3.33.**
