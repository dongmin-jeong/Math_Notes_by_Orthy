# Isoperimetric Inequality

Our goal in this chapter is to prove the isoperimetric inequality. Isoperimetirc inequality is related to the problem of finding which shape has the largest area among all the shapes with a fixed perimeter. Formally, it is stated as

**Theorem 5.1. (Isoperimetric inequality)** Suppose that $\Omega$ is a bounded open subset of $\mathbb{R}^2$ and that its boundary $\overline{\Omega}\setminus\Omega$ is a rectifiable curve $\Gamma$ whose length is denoted by $\ell(\Gamma)$. Then

$$4\pi m(\Omega)\le \ell(\Gamma)^2$$

where $m(\Omega)$ denotes the Lebesgue measure of $\Omega$, i.e. the area of $\Omega$.

The key ingredient of the proof is the Brunn-Minkowski's inequality. From now on, we define

$$A+B=\{a+b : a\in A, b\in B\}$$

---

**Definition.** Let $\gamma$ be a parametrized curve in the plane by $z(t)=(x(t), y(t))$ with $a\le t\le b$. Let $x(t), y(t)$ be real-valued continuous functions on $[a, b]$. Then $\gamma$ is said to be rectifiable if there exists $M<\infty$ such that for any partition $a=t_0<t_1<\cdots<t_N=b$ of $[a, b]$,

$$\sum_{j=1}^N |z(t_j)-z(t_{j-1})|\le M$$

주 : '곡선의 길이'가 유한한 곡선을 rectifiable curve라고 부른다.

Here, the length $L(\gamma)$ of the curve is defined as the supremum of the sum, i.e.

$$L(\gamma)=\sup\sum_{j=1}^N |z(t_j)-z(t_{j-1})|$$

Note that the definition of the rectifiable curve looks similar to that for bounded variation functions.

**Recall.** If $F:\mathbb{R}\to\mathbb{C}$ and $x\in\mathbb{R}$ we define

$$T_F(x)=\sup\Bigg\{\sum_1^n |F(x_j)-F(x_{j-1})|\Bigg\}$$

for the partition $-\infty<x_0<x_1<\cdots<x_n=x$. We call $T_F(x)$ the total variation function of $F$. We observe that the sums in the definition of $T_F$ are made bigger if the additional subdivision points $x_j$ are added. Hence $T_F(x)$ is increasing with values on $[0, \infty]$ hence

$$T_F(b)-T_F(a)=\sup\Bigg\{\sum_1^n |F(x_j)-F(x_{j-1})| : a=x_0<x_1<\cdots<x_n=b\Bigg\}$$

If $T_F(\infty)=\lim_{x\to\infty} T_F(x)$ is finite, we say that $F$ is of bounded variation on $\mathbb{R}$ and denote the space of all such $F$ by $BV$. More generally, $T_F(b)-T_F(a)$ is called the total variation of $F$ on $[a, b]$ and we denote $F\in BV([a, b])$ if $T_F(b)-T_F(a)$ is finite.

**Proposition 5.1.** $F:[a, b]\to\mathbb{C}$ defined by $F(t)=x(t)+iy(t)$ is of bounded variation if and only if the curve $z(t)=(x(t), y(t))$ is rectifiable.

**proof.** $F$ is of bounded variation if the supremum above, defining $T_F(b)-T_F(a)$ is finite. As $|F(x_j)-F(x_{j-1})|=|z(x_j)-z(x_{j-1})|$, this is equivalent to the definition of the rectifiable curve hence we get the proposition.

Here we state the Brunn-Minkowski's inequality, which aforementioned to be the key ingredient of proving isoperimetric inequality.

**Theorem 5.2. (Brunn-Minkowski)** Let $d\ge 2$. Suppose $A, B\subset \mathbb{R}^d$ are measurable and $A+B$ is also measurable. Then

$$m(A+B)^{1/d}\ge m(A)^{1/d}+m(B)^{1/d}$$

If we assume Brunn-Minkowski, the proof of the isoperimetirc inequality is almost immediate.

**sketch of Theorem 5.1.** For small $\delta$, it is conceivable that

$$m(\Omega+B(\delta))=m(\Omega)+\delta\cdot\ell(\Gamma)+o(\delta)\;\;\;\cdots\;\;\;(a)$$

then by Brunn-inkowski, we have

$$m(\Omega+B(\delta))\ge \left(m(\Omega)^{1/2}+m(B(\delta)\right)^{1/2})^2=m(\Omega)+m(B(\delta))+2\sqrt{m(\Omega)m(B(\delta))}$$

Combining this two together, we get

$$\delta\ell(\Gamma)+o(\delta)\ge \pi\delta^2+2\delta\sqrt{\pi m(\Omega)}$$

hence dividing both sides by $\delta$ and letting $\delta\to 0$, we finally get

$$\ell(\Gamma)\ge 2\sqrt{\pi m(\Omega)} \Rightarrow 4\pi m(\Omega)\le \ell(\Gamma)^2$$

so we are done.

---

In the sketch above, we glossed over the problem of equality (a). In the following section, we prove (a) by the fundamental theorem of calculus for Lebesgue integral (see [해석학 1, 8주차](week8.md)) and prove the Brunn-Minkowski's inequality. Recall that the fundamental theorem holds if and only if the function is absolutely continuous. Here, the curve $\Gamma$ needs not be absolutely continuous ; but we can always reparametrize the curve so that it is absolutely continuous (arc-length parametrization).

## Rectifiable curve
**Theorem 5.3.** Suppose $(x(t), y(t))$ is a curve defined on $a\le t\le b$. If $x(t), y(t)$ are absolutely continuous, the curve is rectifiable and the length is

$$\ell=\int_a^b (x'(t)^2+y'(t)^2)^{1/2}dt$$

To prove the theorem, we need following proposition.

**Proposition 5.2.** Suppose $F$ is complex-valued and absolutely continuous function on $[a, b]$ Then

$$T_F([a, b])=\int_a^b |F'(t)|dt$$

**proof.** Let $a=t_0<t_1<\cdots<t_N=b$ a partition, then

$$\begin{aligned} \sum_{j=1}^N |F(t_j)-F(t_{j-1})|&=\sum\Bigg|\int_{t_{j-1}}^{t_j} F'(t)dt\Bigg|\\
&\le \sum\int_{t_{j-1}}^{t_j} |F'(t)|dt\\
&=\int_a^b|F'(t)|dt\end{aligned}$$

so we have one side of the inequality. Note, the first equality above holds since $F$ is absolutely continuous.

주 : $F$가 absolutely continuous이므로 FTC를 적용하여 $F(t_j)-F(t_{j-1})=\int_{t_{j-1}}^{t_j}F'(t)$로 쓸 수 있다. $F$가 absolutely continuous이면 미분 가능하다 (**Theorem 3.35.**).

Conversely, we want

$$T_F([a, b])\ge \int_a^b |F'(t)|dt-2\epsilon$$

Recall **Theorem 2.41.** of [해석학 1, 6주차](week6.md).

**Theorem 2.41.** If $f\in L^1(m)$ and $\epsilon>0$, there is a simple function $\phi=\sum_1^N a_j\chi_{R_j}$ where each $R_j$ is a product of intervals, such that $\int|f-\phi|<\epsilon$ and there is a continuous function $g$ that vanishes outside a bounded set such that $\int |f-g|<\epsilon$.

The proof is just a simple modification of the proof of **Theorem 2.41.** Since $F$ is absolutely continuous, it is differentiable on $[a, b]$ hence for $F'\in L^1([a, b])$ we may find a simple function $g=\sum_j a_j\chi_{R_j}$ where $R_j$ is a rectangle and $\int_a^b |F'-g|<\epsilon$. Define $h=F'-g$ and set

$$G(x)=\int_a^x g(t)dt,\;\; H(x)=\int_a^x h(t)dt$$

then $F=G+H$ and then

$$T_G([a, b])=\sup\sum \Bigg|\int_{t_{j-1}}^{t_j} g(t)dt\Bigg|\le\sup\sum \Bigg|\int_{t_{j-1}}^{t_j} F'(t)dt\Bigg|+\sup\sum\Bigg|\int_{t_{j-1}}^{t_j} h(t)dt\Bigg|$$

Hence we get

$$T_G([a, b])\le T_F([a, b])+T_H([a, b]) \Rightarrow T_F([a, b])\ge T_G([a,b])-T_H([a, b])$$

Now applying the first step to $H$, we obtain

$$T_H([a, b])\le \int_a^b |H'(t)|dt=\int_a^b |h(t)|dt<\epsilon$$

by our choice so we have $T_F([a, b])\ge T_G([a, b])-\epsilon$.

주 : $h\in L^1([a,b])$에 대해 $H(x)=\int_a^x h(t)dt$로 정의되었으므로 $T_H([a, b])\le \int_a^b |H'(t)|dt$가 성립한다.

Since $\epsilon>\int_a^b |F'-g|\ge \int_a^b |F'|-\int_a^b |g|$, we have $\int_a^b |g|\ge \int_a^b |F'|-\epsilon$ so if we prove

$$T_G(a, b)\ge \int_a^b |g(t)|dt$$

then we are done. But this is easy as $g$ is a simple function ; for the parition of $a=t_0<\cdots<t_N=b$ where $g$ is contant on each $(t_{j-1}, t_j)$, we have

$$T_G([a, b])\ge \sum_{j=1}^N |G(t_j)-G(t_{j-1})|=\sum_{t_{j-1}}^{t_j}|g(t)|dt=\int_a^b |g(t)|dt$$

so we have the desired result, getting

$$T_F([a, b])\ge \int_a^b |g(t)|dt-\epsilon\ge \int_a^b |F'(t)|dt-2\epsilon$$

and this concludes the proof of the proposition.

**proof of Theorem 5.3.** Note that $(x(t), y(t))$ is rectifiable if and only if $F(t)=x(t)+iy(t)$ is absolutely continuous. But if $x(t), y(t)$ are absolutely continuous then so is $F$, hence the curve is rectifiable. Also, since $F$ is absolutely continuous, by the previous proposition we get

$$\ell(\Gamma)=T_F([a, b])=\int_a^b |F'(t)|dt=\int_a^b (x(t)^2+y(t)^2)^{1/2}dt$$

so we are done.

Now we claim that every rectifiable curve $(x(t), y(t))$ can be reparametrized so that $x(t), y(t)$ be absolutely continuous.

주 : 사실, rectifiable curve인 것이 각각의 좌표를 실수부 / 허수부로 하는 복소값 함수의 절대연속성과 동치이고 복소값 함수가 절대연속인 것은 실수부 / 허수부가 절대연속인 것과 동치이므로 주어진 reparametrization이 가능할 것임은 명백하다.

**Definition.** Let $t\mapsto z(t)$ be a rectifiable curve. Let $L(A, B)$ denote the length function and for $t\in [a, b]$, set $s=s(t)=L(a, t)$. Then $s:[a, b]\to [0, L]$ is a continuous increasing function. The arclength parametrization of the curve is given by $\tilde{z}(s)=z(t)$ for $s=s(t)$. Then we have

$$|\tilde{z}(s_1)-\tilde{z}(s_2)|\le |s_1-s_2|$$

for $s_1, s_2\in [0, L]$.

주 : 식의 좌변은 $\tilde{z}(s_1)$과 $\tilde{z}(s_2)$ 사이의 직선 거리, 우변 $|s_1-s_2|$는 $\tilde{z}(s_1)$과 $\tilde{z}(s_2)$를 잇는 곡선의 자체의 길이이므로 부등식이 항상 성립한다. Arclength parametrization은 곡선의 길이가 빠르고 느리게 변하는 정도에 따라 parametrization 정도를 조절해주는 것인데, 이러면 자연스레 위의 부등식이 '나올 수밖에' 없다.

Then $\tilde{z}(s)$ is Lipschitz continuous hence is absolutely continuous.

**Theorem 5.4.** Let $(x(t), y(t)), a\le t\le b$ be a rectifiable curve with length $L$. Consider the arclength parametrization $\tilde{z}(s)=(\tilde{x}(s), \tilde{y}(s))$. Then $\tilde{x}, \tilde{y}$ are absolutely continuous, $|tilde{z}'(s)|=1$ for a.e. $s\in [0, L]$ and

$$L=\int_0^L (\tilde{x}'(s)^2+\tilde{y}'(s)^2)^{1/2}ds$$

**proof.** Since $\tilde{z}$ is absolutely continuous, so are $\tilde{x}, \tilde{y}$. From Lipschitz continuity, we have $|\tilde{z}'(s)|\le 1$ a.e. from the mean value theorem (note, an absolutely continuous function is differentiable a.e.). That

$$L=\int_0^L (\tilde{x}'(s)^2+\tilde{y}'(s)^2)^{1/2}ds=\int_0^L |\tilde{z}'(s)|ds$$

is immediate from **Proposition 5.2.** and then $|\tilde{z}'(s)|\ge 1$ a.e. hence we have $|\tilde{z}'(s)|=1$ a.e.

## Minkowski content
**Definition.** For a compact set $K\subset \mathbb{R}^2$, define $\delta$-neighborhood of $K$ by

$$K^\delta:=\{x\in\mathbb{R}^2 : d(x, K)<\delta\}$$

We say $K$ has Minkowski content if the following limit exists.

$$\lim_{\delta\to 0}\frac{m(K^\delta)}{2\delta}$$

주 : $K$가 rectifiable curve일 때, $M(K)$는 $K$의 length가 '되어야만' 할 것 같다.

And if the limit exists, we denote it by $M(K)$. For convenience, we also introduce

$$M^*(K)=\limsup_{\delta\to 0}\frac{m(K^\delta)}{2\delta},\;\; M_*(K)=\liminf_{\delta\to 0}\frac{m(K^\delta)}{2\delta}$$

주 : Isoperimetric inequality의 증명은 $M^*(K)$의 상한을 생각하는 것으로 충분하다. 그렇지만 수업에서는 완결성을 위하여 $M_*(K)$의 하한을 증명하고, 이 둘이 같음을 보여 $M(K)$의 존재성을 밝힌다.

**Proposition 5.3.** Suppose $\Gamma=\{z(t):a\le t\le b\}$ is a rectifiable curve with length $L$, then

$$M^*(\Gamma)\le L$$

**Proposition 5.4.** Suppose $\Gamma=\{z(t):a\le t\le b\}$ is a simple curve, i.e. a curve that does not intersect to itself. If $\Gamma$ is rectifiable, then

$$M_*(\Gamma)\ge L$$

and hence if $\Gamma$ is a simple rectifiable curve, we have $M(\Gamma)=L$.

주 : Simple curve는 parametrization이 injective인 곡선으로 생각할 수 있다.
주2 : **Proposition 5.4**는 quasi-simple rectifiable curve, 즉 교차점이 유한 개인 곡선으로 확장할 수 있다. 따라서 자기 자신과의 교차점이 유한한 곡선은 Minkowski content가 자기 자신의 길이다.

**Idea of Proposition 5.3.** 먼저 주어진 곡선 $\Gamma$를 arclength parametrize한다. 제일 핵심이 되는 아이디어는 곡선 $\Gamma$를 접선 벡터에 의한 $\delta$-box, 그러니까 접선 벡터에 평행인 변을 가지고 높이가 $2\delta$가 되는 직사각형 박스로 둘러싸는 것이다. 국소적으로 $\Gamma$의 $\delta$-neighborhood를 직사각형 박스로 근사하여 그 넓이의 상한을 줄여나가는 것인데, 문제는 이게 $\Gamma$ 위의 모든 점에서 잘 되는건 아니라는 것이다. 이 근사를 잘 성공시키려면 고른수렴 여부가 핵심적으로 필요한데, Egorov's theorem (see [해석학 1, 5주차](week5.md))에 의하여 우리는 근사가 잘 안되는 점들이 '거의 없다'는걸 알게 된다.

**proof detail.** 방학 중에 다시 한 번 리뷰하는 것으로 하자.

의외로 **Proposition 5.4**의 증명은 더 간단하다. 다만 간추려서 소개하고, 자세한 증명은 Stein, Real Analysis Chapter 4에 있으니 역시 방학 중에 리뷰하는 것으로 하자.

**proof of Proposition 5.4.** Note, for any curve $\Gamma=\{z(t) : a\le t\le b\}$ and $\Delta=|z(b)-z(a)|$, we have $m(\Gamma^\delta)\ge 2\delta\Delta$ (Stein, Real Analysis ; **Lemma 4.6.** of Chapter 4).

주 : 이 명제는 기하학적으로 이해해 볼 수 있다. 그림을 상상하면 꽤 명백한데, 문제는 $\Gamma$가 pathological한 모양일 때는 어떻게 다루냐는 것이다. Stein 교재에 자세한 증명이 나와있다고 한다.

Now take a partition $P$ of $[a, b]$ by $a=t_0<\cdots<t_N=b$ and define

$$L_P=\sum_{j=1}^N |z(t_j)-z(t_{j-1})|$$

Then we may take a closed intervals $I_j=[a_j, b_j]\subset (t_{j-1}, t_j)$ so that

$$\sum_{j=1}^N |z(b_j)-z(a_j)|\ge L_P-\epsilon$$

주 : 이건 Lebesgue measure의 construction 과정에서부터 여러 번 해왔던 테크닉. Measurable set을 inner compact set으로 근사할 수 있다. 단, 정확히는 이 사실과 함께 $z$의 연속성이 필요하다. 정의역에서의 근사를 공역의 '좋은' 근사로 옮겨주려면 $z$의 연속성이 명백히 필요하다.

Now define $\Gamma_j=\{z(t):t\in I_j\}$ then since $\Gamma$ is simple, $\Gamma_j$'s are disjoint. Then we may take $\delta>0$ so small that $(\Gamma_j)^\delta$ is disjoint each other. Then

$$\Gamma^\delta\supset \bigcup_{j=1}^N (\Gamma_j)^\delta$$

then by the lemma, we have

$$m(\Gamma^\delta)\ge\sum_j m(\Gamma_j^\delta)\ge 2\delta\sum_j |z(b_j)-z(a_j)|\Rightarrow \frac{m(\Gamma^\delta)}{2\delta}\ge L_P-\epsilon$$

Taking $\delta\to 0$, we finally have $M_*(\Gamma)\ge L_P-\epsilon$ for any partition $P$ and $\epsilon>0$. Hence we get $M_*(\Gamma)\ge L$ and this finishes the proof.

주 : **Proposition 5.3.** 증명의 리뷰만 다시 하면 될 것 같다.

## Brunn-Minkowski's inequality
Let $A, B\subset \mathbb{R}^d$ are measurable. Recall that, the Brunn-Minkowski's inequality is to ask

$$m(A+B)^{1/d}\ge m(A)^{1/d}+m(B)^{1/d}$$

if $A+B$ is also measurable, for $d\ge 2$. More generally, we consider the condition of $\alpha$ so that

$$m(A+B)^\alpha\ge m(A)^\alpha+m(B)^\alpha$$

for all measurable subsets $A, B\subset \mathbb{R}^d$. We first consider the simple case and this gives the lower bound of $\alpha$.

주 : 일반적으로 $\alpha$가 차원 $d$와 무슨 관계가 있는지 먼저 밝혀내겠다는 뜻이다. 아래에서 간단한 예시를 통해 반드시 $\alpha\ge 1/d$여야 한다는 것을 알 수 있다. 그리고 일반적으로 $\alpha=k$에서 부등식이 참이면 $\alpha=k'>k$에서도 부등식이 참임을 보일 수 있다 (간단히 $\alpha=1$일 때와 $\alpha=2$일 때를 생각해보자). 따라서 하한에서 부등식이 참이 되면 그보다 큰 모든 $\alpha$에서 참이고, 우리는 $\alpha=1/d$에서 부등식이 참임을 보이면 충분하다 (Brunn-Minkowski).
주2 : 앞서 관찰했듯이, Brunn-Minkowski inequality는 isoperimetric inequality의 해결에서 무척 핵심적인 역할을 한다. 사실 isoperimetric inequality의 증명에서 전개를 해 나갈 때, 유일하게 등장하는 부등식이 바로 Brunn-Minkowski inequality이다 (나머지는 모두 등식으로 전개된다).

---

Let $A$ be a convex set and take $B=\lambda A=\{\lambda x : x\in A\}$. Then we may write

$$A+B=(1+\lambda)A$$

since $A$ is convex.

주 : $(1+\lambda)A\in A+B$는 명백하다. $y\in A+B$를 잡으면 $y=a+\lambda b$ for $a, b\in A$로 쓸 수 있는데, 이때 $c=\frac{1}{1+\lambda}(a+\lambda b)$로 두면 convexity에 의하여 $c\in A$이고 $y=(1+\lambda)c=(1+\lambda)A$이니 끝이다.

Then $m(A+B)=m((1+\lambda)A)=(1+\lambda)^d m(A)$ and $m(A)+m(B)=(1+\lambda^d)m(A)$ hence

$$m(A+B)^\alpha\ge m(A)^\alpha+m(B)^\alpha\Rightarrow (1+\lambda)^{d\alpha}\ge 1+\lambda^{d\alpha}$$

and this is true only $d\alpha\ge 1\Rightarrow \alpha\ge 1/d$. Hence we consider the case $\alpha=1/d$ and this is the Brunn-Minkowski's inequality. And in particular, if $A$ is convex and $B=\lambda A$ we have

$$m(A+B)^{1/d}=m(A)^{1/d}+m(B)^{1/d}$$

**Theorem 5.5.** (Stein, Real Analysis, Problem 8 of Chapter 1) Suppose $A, B\subset\mathbb{R}^d$ are open sets of finite positive measures. Brunn-Minkowski's inequality is equality for $A, B$ if and only if there exists $\delta\ge 0$ and $h\in \mathbb{R}^d$ such that $A=\delta B+h$.

주 : Isoperimetric inequality의 유일한 부등식이 Brunn-Minkowski's inequality라는 remark를 떠올릴 때, 이 정리는 isoperimetirc inequality가 등식이 되려면 $\Omega=\eta B(\delta)+h$ for some $\eta\ge 0$ and $h\in\mathbb{R}^d$꼴이어야 함을 말하고 있다 ($\Omega$는 주어진 영역, $B(\delta)$는 반지름이 $\delta$인 공). 따라서 isoperimetric inequality가 등식이 되는 유일한 때는 $\Omega$가 원일 때고, 이는 우리의 직관과 맞다.

**proof.** We omit here.

We now prove the Brunn-Minkowski's inequality.

**Theorem 5.2. (Brunn-Minkowski)** Suppose $A, B\subset\mathbb{R}^d$ are measurable and $A+B$ is also measurable. Then

$$m(A+B)^{1/d}\ge m(A)^{1/d}+m(B)^{1/d}\;\;\;\cdots\;\;\;(b)$$

증명의 전략은 먼저 $A, B$가 rectangle일 때 부등식 (b)가 성립함을 보이고, $A, B$가 measurable임을 이용하여 $A, B$를 union of almost disjoint rectangles으로 근사하는 것이다 (항상 그래왔듯이).

**proof.** First, let $A, B$ be rectangles with sidelengths $\{a_j\}$ and $\{b_j\}$ where $j$ ranges over from 1 to $d$. Then $A+B$ is a rectangle whose sidelengths are $\{a_j+b_j\}$. But

$$\prod_{j=1}^d (a_j+b_j)^{1/d}\ge\left(\prod_{j=1}^d a_j\right)^{1/d}+\left(\prod_{j=1}^d b_j\right)^{1/d}$$

is immediate from AM-GM inequality (산술-기하 평균 부등식) hence $m(A+B)^{1/d}\ge m(A)^{1/d}+m(B)^{1/d}$.

주 : 정확히는 $a_j/(a_j+b_j), b_j/(a_j+b_j)$ 각각에 산술-기하 평균 부등식을 적용하는 것이다. 이들 각각에 산술-기하 평균 부등식을 적용한 뒤 더하면 기하평균 항이 1이 되어 위의 부등식을 얻게 된다.

Now suppose $A, B$ are the union of finitely many rectangles whose interiors are disjoint, i.e. the union of almost disjoint rectangles. We use an inductino on the total number of rectangles in $A, B$. Note that the measure is preserved under any translation. Then we can choose a pair of disjoint rectangles $R_1, R_2$ in the collection making up $A$ so that $R_1, R_2$ are separated by a coordinate hyperplane, $\{x_j=0\}$, i.e. for example, the $j$th coordinate of $R_1$ is $\le 0$ and the $j$th coordinate of $R_2$ is $\ge 0$. Now write

$$A_-=A\cap \{x_j\le 0\},\;\; A_+=A\cap \{x_j\ge 0\}$$

then $A_+, A_-$ are nonempty disjoint sets whose union is $A$. Define $B_{\pm}$ in a similar way, and translate $B$ so that

$$\frac{m(B_+)}{m(B)}=\frac{m(A_+)}{m(A)}$$

then we automatically have

$$\frac{m(B_-)}{m(B)}=\frac{m(A_-)}{m(A)}$$

Now let $n$ be the total number of rectangles consisting $A, B$. Then the total number of rectangles in $A_+, B_+$ or $A_-, B_-$ are all less than $n$. Also note that $A+B\supset (A_++B_+)\sqcup (A_-+B_-)$  (간단히 한쪽 포함관계만 살펴보면 명백하다). By induction on $n$, we have

$$\begin{aligned} m(A+B)&\ge m(A_++B_+)+m(A_-+B_-)\\
&\ge (m(A_+)^{1/d}+m(B_+)^{1/d})^d+(m(A_-)^{1/d}+m(B_-)^{1/d})^d\\
&\ge m(A_+)\left(1+\left(\frac{m(B)}{m(A)}\right)^{1/d}\right)^d+m(A_-)\left(1+\left(\frac{m(B)}{m(A)}\right)^{1/d}\right)^d\\
&=m(A)\left(1+\left(\frac{m(B)}{m(A)}\right)^{1/d}\right)^d=(m(A)^{1/d}+m(B)^{1/d})^d\end{aligned}$$

by our construction hence we have $m(A+B)^{1/d}\ge m(A)^{1/d}+m(B)^{1/d}$.

If $A, B$ are open sets with finite measure then there are unions of disjoint rectangles $A_\epsilon\subset A$ and $B_\epsilon\subset B$ such that $m(A)\le m(A_\epsilon)+\epsilon$ and $m(B)\le m(B_\epsilon)+\epsilon$. Since $A+B\supset A_\epsilon+B_\epsilon$, we have

$$\begin{aligned} m(A+B)&\ge m(A_\epsilon+B_\epsilon)\ge (m(A_\epsilon)^{1/d}+m(B_\epsilon)^{1/d})^d\\ &\ge \left((m(A)-\epsilon)^{1/d}+(m(B)-\epsilon)^{1/d}\right)^d\end{aligned}$$

and taking $\epsilon\to 0$, we get desired result. Generally, we approximate measurable sets by open sets and do the similar approximation to end the proof. This concludes the proof of Brunn-Minkowski's inequality.

주 : 가장 핵심이 되는 아이디어는 finite union of almost disjoint rectangles의 경우를 증명하는 것. 이때 almost disjoint rectangles를 적절히 나누고 적절히 평행이동하여 $A=A_+\sqcup A_-$와 $B=B_+\sqcup B_-$를 정의한 뒤 $m(B_+)/m(B)=m(A_+)/m(A)$가 되도록 만들어 주는 것이 핵심이었다. 그 뒤는 induction argument로 거의 바로 해결된다.

---

Now we can prove the isoperimetric inequality. As we have shown before, for rectifiable curve $\Gamma$, $M^*(\Gamma)\le \ell(\Gamma)$ so it suffices to prove $M^*(\Gamma)^2\ge 4\pi m(\Omega)$. We remain to show that

$$m(\Omega+B(\delta))=m(\Omega)+\delta\cdot\ell(\Gamma)+o(\delta)$$

주 : 단, 우리의 증명에서 정확히 이 식을 보이는건 아니고 이와 비슷한 명제를 보인다.

For the proof, define

$$\begin{aligned} &\Omega_+(\delta)=\{x\in\mathbb{R}^2 : d(x, \overline{\Omega})<\delta\}\\
&\Omega_-(\delta)=\{x\in\mathbb{R}^2 : d(x, \Omega^c) \ge \delta\}\\
&\Gamma^\delta=\{x : d(x, \Gamma)<\delta\}\end{aligned}$$

where $\Gamma=\partial\Omega$. Then $m(\Gamma^\delta)=m(\Omega_+(\delta))-m(\Omega_-(\delta))$.

주 : 그림을 생각해보면, $\Omega_+(\delta)$는 $\Omega$를 둘러싸며 밖에서 $\delta$-neighborhood를 주는 영역, $\Omega_-(\delta)$는 $\Omega$의 내부로 $\delta$-neighborhood만큼을 제한 영역, $\Gamma^\delta$는 경계 $\Gamma$를 따라 양쪽으로 펼쳐진 $\delta$-neighborhood다. Measure 0인 경계선 등을 제하면 위 측도에 대한 등식이 성립함을 확인할 수 있다.

We now estimate $m(\Omega_+(\delta))$ and $m(\Omega_-(\delta))$ using Brunn-Minkowski. Let $D(\delta)$ denote a ball of radius $\delta$ centered at the origin, then

$$\Omega_+(\delta)\supset \Omega+D(\delta)\;\;\;\text{and}\;\;\; \Omega\supset \Omega_-(\delta)+D(\delta)$$

주 : 그림을 잘 상상해보면...

Then by Brunn-Minkowski,

$$\begin{aligned} &m(\Omega_+(\delta))\ge (m(\Omega)^{1/2}+m(D(\delta))^{1/2})^2\ge m(\Omega)+2\delta\sqrt{\pi}\cdot m(\Omega)^{1/2}\\
&m(\Omega)\ge (m(\Omega_-(\delta))^{1/2}+m(D(\delta))^{1/2})^2\ge m(\Omega_-(\delta))+2\delta\sqrt{\pi}\cdot m(\Omega_-(\delta))^{1/2} \end{aligned}$$

hence $m(\Omega_+(\delta))-m(\Omega_-(\delta))\ge 2\delta\sqrt{\pi}(m(\Omega)^{1/2}+m(\Omega_-(\delta))^{1/2})$. Then as $m(\Gamma^\delta)=m(\Omega_+(\delta))-m(\Omega_-(\delta))$, we have $m(\Gamma^\delta)\ge 2\delta\sqrt{\pi}(m(\Omega)^{1/2}+m(\Omega_-(\delta))^{1/2})$. Divide both sides by $2\delta$ and take $\delta\to 0$, we obtain

$$M^*(\Gamma)\ge 2\sqrt{\pi\cdot m(\Omega)} \Rightarrow M^*(\Gamma)^2\ge 4\pi\cdot m(\Omega)$$

and we are done.

주 : $a_n\le C$일 때 $\limsup a_n\le C$이고, $b_n\ge D$일 때 $\liminf b_n\ge D$이다. 보통은 부등호에 방향에 따라서 이렇게 $\limsup, \liminf$를 결정하고, 위에서도 $\delta\to 0$일 때 $M_*(\Gamma)\ge 2\sqrt{\pi m(\Omega)}$가 되는데, 어차피 $\limsup\ge \liminf$라서 $M^*(\Gamma)\ge M_*(\Gamma)\ge 2\sqrt{\pi m(\Omega)}$이므로 결론은 같고, 증명 끝이다.
주2 : $\Gamma=\partial \Omega$가 simple closed curve일 때의 isoperimetric inequality의 증명은 더 간단하다. 이 경우 Fourier analysis를 이용하여 문제를 해결할 수 있는데, 이건 Stein, Fourier Analysis, Theorem 1.1. of Chapter 4에 있다. 우리가 증명한 것은 $\Gamma$가 rectifiable curve이고 $\Omega$가 일반적인 measurable set일 때로 범위를 확장한 것이다.
