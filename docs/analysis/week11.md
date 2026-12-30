# Elements of the Functional Analysis: Baire Category Theorem and Hilbert Spaces

## Baire category theorem
참고 : Kahn, 'Introduction to topology'에서의 Baire category theorem

**Definition.** Let $S\subset X$ be a subset where $X$ is not necessarily a metric space. Let $O$ be an open set of $X$. Then $S$ is said dense in $O$ if $O\subset \overline{S}$, i.e. $O\cap \overline{S}=O$. Conversely, $S$ is said not dense in $O$ if $O\cap \overline{S}$ is a proper subset of $O$. If $S$ is not dense in any open set in $X$, $S$ is said nowhere dense. We define $S$ is of the first category if $S$ is the union of a countable family of sets $S_i$, each of which is nowhere dense. Finally, if $S$ is not of the first category, we say $S$ is of the second category.

**Theorem 6.2. (Baire category theorem)** Let $X$ be a complete metric space. Then any open set $O\subset X$ is of the second category.

**proof.** $O$가 first category임을 가정하고 nowhere dense인 $S_i$에 대해 $O=\bigcup_i S_i$라고 쓴 뒤, 감소하는 (nested) 열린집합의 중심점으로 이루어진 점열 $\{c_n\}$을 생각한다. $\{c_n\}$이 코시열임을 보인 뒤 그 극한을 $c$로 둘 때 $c\in O$와 $c\notin O$ 두 경우 모두 모순을 얻음을 보여 $O$가 first category가 아님을, 즉 second category임을 보인다.

---

**Definition.** A subspace $A\subset X$ is dense if $O\cap A\ne\emptyset$ for every nonempty open subset $O\subset X$. $A\subset X$ is said to be nowhere dense in $X$ if $\text{int}(\overline{A})=\emptyset$.

**Proposition.** Let $A$ be a nonempty set. Then $A$ is nowhere dense if and only if $A$ is not dense in any open set in $X$.

**proof.** Suppose $\text{int}(\overline{A})=\emptyset$ but $A$ is dense in some open set $O\subset X$ then $O\cap\overline{A}=O$ hence $\overline{A}\subset O$. So for any $x\in\overline{A}$ there exists open $U\ni x$ such that $U\subset O$ then $x\in U\cap \overline{A}\subset\overline{A}$. Note $U\cap\overline{A}$ is open in $\overline{A}$ hence $x\in\text{int}(\overline{A})$ - a contradiction, thus if $\text{int}(\overline{A})=\emptyset$ then $A$ is not dense in any open set in $X$. Conversely, suppose $A$ is not dense in any open set in $X$. If $\text{int}(\overline{A})\ne\emptyset$, take $x\in\text{int}(\overline{A})$ then there exists open set $O$ such that $x\in O\subset \text{int}(\overline{A})$ hence $O\cap\text{int}(\overline{A})=O$ - a contradiction. Thus if $A$ is not dense in any open set in $X$ then $A$ is nowhere dense.

주 : Kahn의 정의와 Folland의 정의가 동치임을 보였다.

**Theorem 5.9. (Baire category theorem)** Let $X$ be a complete metric space. If $\{U_n\}_1^\infty$ is a sequence of open dense subsets of $X$, then $\bigcap_1^\infty U_n$ is dense in $X$.

**proof.** We claim that any open subset of $X$ is of the second category if and only if for any sequence of open dense subset $\{U_n\}$ of $X$, $\bigcap U_n$ is dense in $X$.

주 : Any open subset of $X$ is of the second category $\Rightarrow$ $X$ is of the second category.

Suppose any open subset of $X$ is of the second category and consider $U_n^C$. Since $U_n^C$ is closed, $\text{int}(\overline{U_n^C})=\text{int}(U_n^C)=\emptyset$ hence $U_n^C$ is nowhere dense. Define $G=\bigcap_n U_n$ and suppose $G$ is not dense in $X$, i.e. there exists open $O$ such that $O\cap G=\emptyset$ then $O\subset G^C=\bigcup_n U_n^C$ wehre $G^C$ is a countable union of nowhere dense subset, implying $G^C$ is of the first category. But since $G$ is a subspace of $X$ containing an open set, it must be a second category - a contradiction. Hence $G$ is dense in $X$ and this completes the one side. Conversely, suppose for any sequence of open dense subset $\{U_n\}$ of $X$, $\bigcap U_n$ is dense in $X$. Take any open subset $O$ of $X$ and suppose $O=\bigcup_n E_n$ where $\{E_n\}$ is a sequence of nowhere dense sets in $X$. Then $\text{int}(\overline{E_n})=\emptyset$ hence $\overline{E_n}^c$ is open dense subset since $\text{int}(A^C)=\overline{A}^c\Rightarrow \overline{\overline{E_n}^c}=\text{int}(\overline{E_n})^C=X$. By assumption, $\bigcap_n \overline{E_n}^c=(\bigcup_n \overline{E_n})^C$ is dense in $X$. But $O=\bigcup_n E_n\subset \bigcup_n \overline{E_n}$ hence $O$ is disjoint to $(\bigcup_n\overline{E_n})^C$ but this is a contradiction, hence $O$ is of the second category. This completes the proof.

주 : Baire category theorem은 종종 '존재성'을 증명하는데 활용된다. BCT의 철학은 기본적으로 '짚더미에서 바늘을 찾기 힘들다면, 사실 이 짚더미의 대부분이 바늘로 이루어져 있음'을 알려주는 것이다. 위상수학에서 제1범주(first category / Meager set)는 nowhere dense subset의 countable union이니 '빈약하고 작은' 집합이다. 그에 비해 제2범주(second category / Residual / Generic)는 제1범주가 아닌 집합으로, '대부분을 차지하는 거대한' 집합이다. 존재성 증명에서, BCT를 이용하면 constructive한 방법을 이용하지 않아도 증명을 마무할 수 있다. 먼저 용의자 집합 $X$를 만들고 거리를 잘 정의하여 완비거리공간이 되도록 한다. 당므으로 우리가 원하는 성질 $P$를 가지지 않은 원소들의 집합을 정의한 뒤, 이것이 제1범주임을 보인다. 그러면 $X$는 제2범주이므로 성질 $P$를 가지는 $X$의 원소는 반드시 존재하게 된다. 특히, nowhere differentiable function의 존재성은 BCT에 의해 쉽게 증명된다.
주2 : 물론, nowhere differentiable function의 존재성은 Weierstrass에 의해 처음으로 밝혀졌지만, BCT를 이용하면 $C[0, 1]$에서 differentiable function의 모임이 제1범주이며, nowhere differentiable function의 모임이 제2범주가 됨을 보일 수 있다. 즉, 거의 모든 연속함수는 nowhere differentiable인 것이다.

## Consequences of Baire category theorem
Here we present three corollaries of the Baire category theroem ; the open mapping theorem, the closed graph theorem and the uniform boundedness theorem. The latter two are simple corollaries of the open mapping theorem.

**Definition.** If $X$ and $Y$ are topological spaces, a map $f:X\to Y$ is called open if $f(U)$ is open in $Y$ whenever $U$ is open in $X$. If $X$ and $Y$ are metric spaces, this is equivalent to requiring that if $B$ is a ball centered at $x\in X$ then $f(B)$ contains a ball centered at $f(x)$. Specializing still further, if $X$ and $Y$ are normed vector spaces and $f$ is linear, then $f$ commutes with translations and dilation ; hence it suffices to require that $f(B)$ contains a ball centered at $0\in Y$ when $B$ is the ball of radius $1$ centered at $0\in X$.

주 : $f:X\to Y$에서 $X, Y$가 normed vector space라면 translation에 의해 $0\in X$를 포함하는 공 $B_r$에 대해 $f(B_r)$에 포함되는, $0\in Y$를 중심으로 갖는 공이 있으면 $f$가 open이다. 이제 dilation에 의해 $B_r$의 반지름 $r$을 1로 normalize하면, $f(B_r)$도 normalize되므로 마지막 명제를 얻는다.

**Theorem 5.10. (Open mapping theorem)** Let $\mathcal{X}$ and $\mathcal{Y}$ be Banach spaces. If $T\in L(\mathcal{X}, \mathcal{Y})$ is surjective, it is open.

**proof.** Let $B_r$ denote the ball of radius $r$ about $0\in X$. By the preceding remark it suffices to show that $T(B_1)$ contains a ball about $0\in \mathcal{Y}$. Since we may write $\mathcal{X}=\bigcup_1^\infty B_n$ and $T$ is surjective, we have $\mathcal{Y}=\bigcup_1^\infty T(B_n)$. Since $\mathcal{Y}$ is complete and the map $y\mapsto ny$ is a homeomorphism of $\mathcal{Y}$ that maps $T(B_1)$ to $T(B_n)$, the Baire's theorem implies that $T(B_1)$ cannot be nowhere dense.

주 : $T(B_1)$이 nowhere dense라면, $T(B_1)\cong T(B_n)$이므로 $\mathcal{Y}$가 first category인데 BCT에 의해 이는 모순이다. 따라서 $T(B_1)$은 nowhere dense가 아니다.

That is, there exists $y_0\in\mathcal{Y}$ and $r>0$ such that the ball $B(4r, y_0)$ is contained in $\overline{T(B_1)}$ (바로 이 열린집합 $B(4r, y_0)$에 대해 $T(B_1)$은 dense가 되는 $r, y_0$이 존재한다). Now pick $y_1=Tx_1\in T(B_1)$ such that $\|y_1-y_0\|<2r$ then $B(2r, y_1)\subset B(4r, y_0)\subset\overline{T(B_1)}$ so if $\|y\|<2r$ then $y=(y+y_1)-y_1$ then $y+y_1\in B(2r, y_1)\subset \overline{T(B_1)}$ and $-y_1\in\overline{T(B_1)}$ so $y\in 2\overline{T(B_1)}=\overline{T(B_2)}$. Dividing both sides by 2, we conclude that if $\|y\|<r$ then $y\in\overline{T(B_1)}$, that is, there is a ball of radius $r$ about $0\in\mathcal{Y}$ contained in $\overline{T(B_1)}$. If we could replace $\overline{T(B_1)}$ by $T(B_1)$ then the proof would be complete.

Note that $\|y\|<r/2^n\Rightarrow y\in \overline{T(B_{1/2^n})}$ from the linearity of $T$. First suppose $\|y\|<r/2$ then since $B(r/2, 0)\subset \overline{T(B_{1/2})}$ there exists $x_1\in T(B_{1/2})$ such that $\|y-Tx_1\|<r/4$. Then there is $x_2\in B_{1/4}$ such that $\|(y-Tx_1)-Tx_2\|<r/8$. Inductively, we may find $x_n\in B_{1/2^n}$ such that $\|y-\sum_1^n Tx_j\|<r/2^{n+1}$. Since $\mathcal{X}$ is complete, $\sum_1^\infty x_n$ converges if and only if it absolutely converges. Since $\sum_1^\infty \|x_n\|<\sum_1^\infty 2^{-n}=1$, the sum converges absolutely hence $x=\sum_1^\infty x_n\in \mathcal{X}$ with $\|x\|<1$, i.e. $x\in B_1$. As $\|y-\sum_1^n Tx_i\|\to 0$ as $n\to \infty$, we have $y=\sum_1^\infty Tx_i=T(\sum x_i)=Tx$ for $x\in B_1$. That is, if $\|y\|<r/2$ then $y\in T(B_1)$ so we are done.

주 : Open mapping theorem 증명의 핵심은 $T(B_1)$이 nowhere dense가 아니어서 $\text{int}(\overline{T(B_1)})\ne\emptyset$이니  $B(4r, y_0)\subset\overline{T(B_1)}$가 되는 $r, y_0\in Y$가 존재한다는 것이다. 그 뒤로는 그냥 해석학 테크닉이다.
주2 : $\mathcal{X}$가 Banach인 것은 $x\in\mathcal{X}$의 존재성을 위해, $\mathcal{Y}$가 Banach인 것은 BCT를 적용하기 위해 필요했다.

**Corollary 5.11.** If $\mathcal{X}$ and $\mathcal{Y}$ are Banach spaces and $T\in L(\mathcal{X}, \mathcal{Y})$ is bijective, then $T$ is an isomorphism, i.e. $T^{-1}\in L(\mathcal{Y}, \mathcal{X})$.

**proof.** $T$가 surjective이므로 open mapping인데, injective이므로 역함수 $T^{-1}$이 존재하여 연속이다. 따라서 $T$가 homeomorphism(isomorphism)이 된다.

**Definition.** If $\mathcal{X}$ and $\mathcal{Y}$ are normed vector spaces and $T$ is a linear map from $\mathcal{X}$ to $\mathcal{Y}$, we define the graph of $T$ to be $\Gamma(T)=\{(x, y)\in \mathcal{X}\times\mathcal{Y} : y=Tx\}$. Obviously, $\Gamma(T)$ is a subspace since $T$ is linear. We say that $T$ is closed if $\Gamma(T)$ is a closed subspace of $\mathcal{X}\times\mathcal{Y}$. Clearly, if $T$ is continuous (equivalently, bounded) then $T$ is closed (주 : 집합 안의 수열의 극한이 다시 그 집합의 원소가 되는 것은 거리공간에서 닫힌 집합과 동치이다. 함수가 연속이면 함수는 수열의 극한을 보존하니 $\Gamma(T)$가 닫힌집합이 되고 따라서 $T$는 닫혀있다) but the converse is generally not true. However, if $\mathcal{X}$ and $\mathcal{Y}$ are Banach spaces then the converse is also true.

**Theorem 5.12. (Closed graph theorem)** If $\mathcal{X}$ and $\mathcal{Y}$ are Banach spaces and $T:\mathcal{X}\to\mathcal{Y}$ is a closed linear map, then $T$ is bounded.

**proof.** Let $\pi_1$ and $\pi_2$ be the projection of $\Gamma(T)$ onto $\mathcal{X}$ and $\mathcal{Y}$, i.e. $\pi_1(x, Tx)=x$ and $\pi_2(x, Tx)=Tx$. Then since the projection is continuous, $\pi_1\in L(\Gamma(T), \mathcal{X})$ and $\pi_2\in L(\Gamma(T), \mathcal{Y})$. Note that $\mathcal{X}\times\mathcal{Y}$ is complete, hence so is $\Gamma(T)$, a closed subspace from the closedness of $T$. Note that $\pi_1$ is bijective, so by the corollary of the open mapping theorem, $\pi_1^{-1}\in L(\mathcal{X}, \Gamma(T))$. But then $T=\pi_2\circ\pi_1^{-1}\in L(\mathcal{X}, \mathcal{Y})$ so we are done.

주 : 따라서 $\mathcal{X}, \mathcal{Y}$가 Banach space일 때 $T:\mathcal{X}\to\mathcal{Y}$가 closed map이면 $x_n\to x$일 때 $Tx_n\to Tx$임을 알 수 있다.

**Theorem 5.13. (Uniform boundedness principle)** Suppose that $\mathcal{X}, \mathcal{Y}$ are normed vector spaces and $\mathcal{A}\subset L(\mathcal{X}, \mathcal{Y})$. If $\sup_{T\in\mathcal{A}}\|Tx\|<\infty$ for all $x$ in some nonmeager subset of $\mathcal{X}$, then $\sup_{T\in\mathcal{A}}\|T\|<\infty$. Moreover, if $\mathcal{X}$ is a Banach space and $\sup_{T\in\mathcal{A}}\|Tx\|<\infty$ for all $x\in \mathcal{X}$ then $\sup_{T\in\mathcal{A}}\|T\|<\infty$.

주 : 제1범주집합을 meager set이라 한다. Nonmeager set은 제2범주집합, 즉 '충분히 큰' 집합이다.

**proof.** We omit the proof.

## Hilbert spaces
The most important Banach spaces, and the ones on which the most refined analysis can be done, are the Hilbert spaces. Hilbert space is a direct generalization of finite dimensional Euclidean space.

**Definition.** Let $\mathcal{H}$ be a complex vector space. An inner product on $\mathcal{H}$ is a map $\mathcal{H}\times\mathcal{H}\to\mathbb{C}$ with $(x, y)\mapsto \langle x, y\rangle$ such that
- $\langle ax+by, z\rangle=a\langle x, z\rangle+b\langle y, z\rangle$ for all $x, y, z\in\mathcal{H}$ and $a, b\in\mathbb{C}$.
- $\langle x, y\rangle=\overline{\langle y, x\rangle}$ for all $x, y\in \mathcal{H}$.
- $\langle x, x\rangle\in (0, \infty)$ for all nonzero $x\in\mathcal{H}$.

A complex vector space equipped with an inner product is called a pre-Hilbert space. If $\mathcal{H}$ is a pre-Hilbert space, for $x\in\mathcal{H}$ we define $\|x\|=\sqrt{\langle x, x\rangle}$. Then $\|\cdot\|$ is indeed a norm and to check this, we need the Schwarz inequality.

**Proposition 5.19. (Schwarz inequality)** For all $x, y\in\mathcal{H}$ we have $|\langle x, y\rangle|\le \|x\|\|y\|$ with equality iff $x$ and $y$ are linearly dependent.

**proof.** $|x-\lambda y|^2=\langle x-\lambda y, x-\lambda y\rangle \ge 0$임을 이용한다. 이때 상수 $\lambda$를 적절히 택해주면 Schwarz inequality를 얻는다.

**Proposition 5.20.** The function $x\mapsto \|x\|$ is a norm on $\mathcal{H}$.

**proof.** That $\|x\|=0$ iff $x=0$ and $\|\lambda x\|=|\lambda|\cdot\|x\|$ are obvious. By Schwarz, we have

$$\|x+y\|^2=\langle x+y, x+y\rangle=\|x\|^2+2\text{Re}\langle x, y\rangle+\|y\|^2\le\|x\|^2+2\|x\|\|y\|+\|y\|^2=(\|x\|+\|y\|)^2$$

so we are done.

**Definition.** A complete pre-Hilbert space with respect to the norm $\|x\|=\sqrt{\langle x, x\rangle}$ is called a Hilbert space.

주 : Pre-Hilbert space에는 inner product에 의해 정의된 norm만 있다. 이 norm이 complete이기까지 해야 Hilbert space가 된다.
주2 : 따라서 $\text{Hilbert space }\subset\text{ Normed space }\subset\text{ Metric space}$이다.

---

여기서부터는 Lecture note를 따라간다. 이 전까지는 Folland 교재를 보고 공부했기 때문에, 이후로 numbering이 달라진다 (주의).

**Examples.** (1) $\mathbb{C}^n$ is a finite dimensional Hilbert space.

(2) Let $(X, \mathcal{M}, \mu)$ be a measure space. Define

$$L^2(\mu):=\{\text{measurable functions } f:X\to\mathbb{C}\text{ s.t. }\int|f|^2d\mu<\infty\}$$

and let the inner product on $L^2(\mu)$ be

$$\langle f, g\rangle=\int f\overline{g}d\mu$$

then $L^2(\mu)$ is a Hilbert space.

주 : 적분이 선형적이고 $\int |f|^2 d\mu=0$ iff $f=0$ a.e.이므로 $\langle f, g\rangle$은 실제로 내적이다. 또, 내적으로 정의된 norm $\|f\|=\sqrt{\langle f, f\rangle}=(\int |f|^2d\mu)^{1/2}$에 대해 임의의 코시 수열이 수렴한다 $\to$ 이걸 실제로 확인하는건 Stein, Real Analysis에서 / 혹은 $L^p$ space theory에서 배우는데 이건 우리의 수업 범위가 아니다.

(3) Let $A$ be any nonempty set. Define

$$\ell^2(A):=\{\text{all function } f:A\to\mathbb{C}\text{ s.t. } \sum_{\alpha\in A}|f(\alpha)^2<\infty\}$$

and let the inner product on $\ell^2(A)$ be

$$\langle f, g\rangle=\sum_{\alpha\in A}f(\alpha)\overline{g}(\alpha)$$

then $\ell^2(A)$ is a Hilbert space.

주 : 내적임은 다시 한 번 명백하다. 완비 공간인지 보이는 것이 문제인데, 이것도 지금은 어려워보인다.

The key property of Hilbert space is the parallelogram law.

**Theorem 6.10.** For all $x, y\in\mathcal{H}$,

$$\|x+y\|^2+\|x-y\|^2=2(\|x\|^2+\|y\|^2)$$

**proof.** Just expand $\|x\pm y\|$, that is,

$$\|x\pm y\|^2=\langle x\pm y, x\pm y\rangle=\|x\|^2\pm 2\text{Re}\langle x, y\rangle+\|y\|^2$$

And then $\|x+y\|^2+\|x-y\|^2=2(\|x\|^2+\|y\|^2)$ as desired.

**Theorem 6.11.** Let $V$ be a normed vector space with the norm $\|\cdot\|$ satisfying the parallelogram law. Then there is a unique inner pdocut $\langle ,\rangle$ on $V$ such that $\langle ,\rangle^{1/2}$ coincides with the given norm on $V$.

주 : Norm이 parallelogram law를 만족시키면 inner product를 정의할 수 있다는 정리이다. 일반적으로 inner product space는 normed space지만 그 역은 안되는데, inner product가 있으면 그에 대응하는 norm을 $\|x\|=\langle x, x\rangle^{\frac{1}{2}}$으로 정의할 수 있는 반면 norm에서 정의되는 '자연스러운' inner product는 없다 (정확히는, 모든 norm이 inner product에서 오는 norm인 것은 아니다). 그러나 어떤 norm이 parallelogram law를 만족한다면 그 norm은 inner product를 정의할 수 있다 (다시 말해, 그 norm은 사실 inner product에서 온 norm이다). 이때 norm으로부터 inner product를 복원하기 위하여

$$\langle x, y\rangle=\frac{1}{4}\left(\|x+y\|^2-\|x-y\|^2+i\|x+iy\|^2-i\|x-iy\|^2\right)$$

을 사용하고, 이때 linearity를 보장해주는 것이 바로 paralellogram law이다.
주2 : Norm은 '길이'에 대한 개념이지만 inner product는 '길이'와 더불어 벡터가 결합하는 방식, 다시 말해 일종의 '각도'라는 개념도 포함하고 있다. Parallelogram law는 norm에 대해 벡터가 어떻게 결합해야 하는지에 대한 정보를 추가해주고, 이게 바로 inner product를 만들어주는 셈이다.

**proof.** We omit the proof.

**Definition.** If $x, y\in \mathcal{H}$ we say that $x$ is orthogonal to $y$ and write $x\perp y$ if $\langle x, y\rangle=0$. If $E\subset \mathcal{H}$, we define

$$E^\perp =\{x\in \mathcal{H}:\langle x, y\rangle=0\text{ for all }y\in E\}$$

and call $E^\perp$ the orthogonal complement of $E$.

**Proposition 6.7.** If $x_n\to x$ and $y_n\to y$, then $\langle x_n, y_n\rangle \to \langle x, y\rangle$. Hence $E^\perp$ is a closed set.

**proof.** We claim that $\langle x_n, y_n\rangle\to \langle x, y\rangle$ for $\langle , \rangle\in \mathbb{C}$, a complete metric space. As always,

$$\begin{aligned} |\langle x_n, y_n\rangle-\langle x, y\rangle|&\le |\langle x_n, y_n\rangle-\langle x, y_n\rangle|+|\langle x, y_n\rangle-\langle x, y\rangle|\\
&=|\langle x_n-x, y_n\rangle|+|\langle x, y_n-y\rangle|\\
&\le \|y_n\|\|x-x_n\|+\|x\|\|y-y_n\|\end{aligned}$$

from Schwarz inequality. As $x_n\to x$ and $y_n\to y$, the RHS tends to zero and we are done.

주 : 그러면 $\{x_n\}\subset E^\perp$를 고를 때 $x_n\to x$라고 하면, $\langle x_n, y\rangle\to \langle x, y\rangle$ for any $y\in E$이므로 $\langle x, y\rangle=0$ for any $y\in E$, 따라서 $x\in E^\perp$가 된다.

**Theorem 6.12. (Orthogonal projection theorem)** If $M$ is a closed subspace of $\mathcal{H}$, then $\mathcal{H}=M\oplus M^\perp$. That is, $x\in\mathcal{H}$ can be expressed uniquely as $x=y+z$ where $y\in M$ and $z\in M^\perp$. Moreover, $y, z$ are determined as the unique elements of $M$ and $M^\perp$ whose distance to $x$ is minimal.

To prove the orthogonal projection theorem, we need some basic settings.

**Theorem 6.13. (Pythagorean theorem)** If $x_1, \ldots, x_n\in\mathcal{H}$ and $x_j\perp x_k$ for $j\ne k$, then

$$\Bigg\|\sum_{j=1}^n x_j\Bigg\|^2=\sum_{j=1}^n \|x_j\|^2$$

**proof.** Expand LHS as the inner product, then

$$\Bigg\|\sum_{j=1}^n x_j\Bigg\|^2=\langle \sum_{j=1}^n x_j, \sum_{j=1}^n x_j\rangle=\sum_{j=1}^n \|x_j\|^2$$

as $x_j\perp x_k$ for $j\ne k$.

**proof of the Theorem 6.12.** Take $x\in \mathcal{H}$ and define $\delta=\inf\{\|x-y\| : y\in M\}$ then we may take a sequence $\{y_n\}$ in $M$ such that $\|x-y_n\|\to \delta$.

주 : $\delta$가 $\|x-y\|$의 infimum으로 정의되었으므로 $\|x-y_n\|\to \delta$인 $M$ 안의 수열 $\{y_n\}$을 잡을 수 있다 (만약 그런 $\{y_n\}$을 잡을 수 없다면 $\delta$가 infimum이 아닌 것이다).

We claim that $\{y_n\}$ is Cauchy ; by the paralellogram law,

$$2(\|y_n-x\|^2+\|y_m-x\|^2)=\|y_n-y_m\|^2+\|y_n+y_m-2x\|^2$$

and since $(y_n+y_m)/2\in M$, we have

$$\begin{aligned} \|y_n-y_m\|^2&=2\|y_n-x\|^2+2\|y_m-x\|^2-4\|(y_n+y_m)/2-x\|^2\\
&\le 2\|y_n-x\|^2+2\|y_m-x\|^2-4\delta^2\end{aligned}$$

Now let $n, m\to\infty$ then RHS tends to zero, so $\{y_n\}$ is Cauchy. Define the limit $\lim_n y_n=y$ then since $M$ is closed, $y\in M$ and $\|x-y\|=\delta$. Now let $z=x-y$ and we claim $z\in M^\perp$, that is, for any $u\in M$ we have $\langle z, u\rangle =0$.

Take $u\in M$ then by multiplying some scalar, we may assume $\langle z, u\rangle\in\mathbb{R}$. Now define $f:\mathbb{R}\to\mathbb{R}$ by

$$f(t)=\|z+tu\|^2=\langle z+tu, z+tu\rangle=\|z\|^2+2t\langle z, u\rangle+t^2\|u\|^2$$

Then since $f(t)=\|x+(tu-y)\|^2$, $f(t)$ has minimum at $t=0$ as $tu-y\in M$ and then $\|x-y\|=\delta$ is the minimum. Hence $f'(0)=2\langle z, u\rangle=0$ so $z\in M^\perp$. Here, $z$ is the unique element in $M^\perp$ closest to $x$, i.e. that makes $\|x-z\|$ minimum ; take $z'\in M^\perp$ then by Pythagorean theorem,

$$\|x-z'\|^2=\|x-z\|^2+\|z-z'\|^2\ge \|x-z\|^2$$

as $x-z=y\in M$ and $z-z'\in M^\perp$ so we are done. Likewise, we may show that $y$ is the unique element in $M$ closest to $x$. For the uniqueness, suppose $x=y+z=y'+z'$ for $y'\in M$ and $z'\in M^\perp$ then $y-y'=z'-z\in M\cap M^\perp$ so we must have

$$\langle y-y', y-y'\rangle=\langle z'-z, z'-z\rangle=0$$

hence $y=y'$ and $z=z'$ so we are done.

**Definition.** Let $\mathcal{H}=M\oplus M^\perp$. Then one has the natural projection of $f\in \mathcal{H}$ by $P_M(f)=g$ where $f=g+h$ for $g\in M$ and $h\in M^\perp$. The mapping $P_M : \mathcal{H}\to M$ is called the orthogonal projection onto $M$ and satisfies
- $f\mapsto P_M(f)$ is linear.
- $P_M(f)=f$ whenever $f\in M$.
- $P_M(f)=0$ whenever $f\in M^\perp$.
- $\|P_M(f)\|\le \|f\|$ for all $f\in \mathcal{H}$.

주 : $P_M$의 성질로 제시된 위의 네 성질은 모두 명백하다.
주2 : **Theorem 6.12**에 의해 $P_M : \mathcal{H}\to M$은 잘 정의되었다 (well-defined).

**Remark.** If $y\in\mathcal{H}$, $f_y(x)=\langle x, y\rangle$ defines a bounded linear functional on $\mathcal{H}$ as $|\langle x, y\rangle|\le \|y\|\|x\|$ (Schwarz inequality). To be more precise, we may show that $\|f_y\|=\|y\|$. So for $\mathcal{H}^*=L(\mathcal{H}, \mathbb{C})$, the dual of $\mathcal{H}$, the map $y\mapsto f_y$ from $\mathcal{H}$ to $\mathcal{H}^*$ is an isometry. The following theorem shows that this isometry is indeed surjective, hence bijective.

**Theorem 6.14. (Riesz representation theorem)** If $f\in\mathcal{H}^*$, there is a unique $y\in \mathcal{H}$ such that $f(x)=\langle x, y\rangle$ for all $x\in\mathcal{H}$.

**proof.** We use the orthogonal projection theorem. Assume that $f$ is nonzero functional in $\mathcal{H}^*$ (if $f$ is identically zero, just let $y=0$ then we are done). Define

$$M=\{x\in\mathcal{H} : f(x)=0\}$$

then $M$ is a proper closed subspace of $\mathcal{H}$ as $f$ is bounded $\Leftrightarrow$ continuous. So there is $M^\perp$, which is not trivial by **Theorem 6.12.** Take $z\in M^\perp$ with $\|z\|=1$ (scaling해주면 된다). Define $u=f(x)z-f(z)x$ then $u\in M$ as $f(u)=0$. So

$$0=\langle u, z\rangle=f(x)\|z\|-f(z)\langle x, z\rangle=f(x)-\langle x, \overline{f(z)}z\rangle$$

Now let $y=\overline{f(z)}z$ then $f(x)=\langle x, y\rangle$. For the uniqueness, suppose $\langle x, y\rangle=\langle x, y'\rangle$ for all $x\in\mathcal{H}$. Taking $x=y-y'$, we have $\langle y-y', y\rangle-\langle y-y', y'\rangle=\langle y-y', y-y'\rangle=0$ hence $y=y'$.

주 : 완전히 constructive한 명제였다.

**Definition.** A subset $\{u_\alpha\}_{\alpha\in A}$ of $\mathcal{H}$ is called orthonormal if $\|u_\alpha\|=1$ for all $\alpha$ and $u_\alpha\perp u_\beta$ whenever $\alpha\ne \beta$.

**Theorem 6.15.** If $\{u_\alpha\}_\alpha$ is an orthonormal set in $\mathcal{H}$, the followings are equivalent.
- If $\langle x, u_\alpha\rangle=0$ for all $\alpha$ then $x=0$.
- (Parseval) $\|x\|^2=\sum_\alpha|\langle x, u_\alpha\rangle|^2$ for all $x\in\mathcal{H}$.
- For each $x\in\mathcal{H}, x=\sum_\alpha \langle x, u_\alpha\rangle u_\alpha$ where the sum has only countably many nonzero terms and converges in the norm.

An orthonormal set having the properties above is called an orthonormal basis for $\mathcal{H}$. To prove the theorem, we need the Bessel's inequality.

**Theorem 6.16. (Bessel)** If $\{u_\alpha\}$ is an orthonormal set in $\mathcal{H}$, then for any $x\in\mathcal{H}$,

$$\sum_{\alpha\in A}|\langle x, u_\alpha\rangle|^2\le \|x\|^2$$

In particular, $\{\alpha : \langle x, u_\alpha\rangle\ne 0\}$ is countable.

**proof.** It suffices to prove the inequality for any finite subset $F\subset A$.

주 : 임의의 finite set $F\subset A$에서 부등식이 참이라면, 부분합의 극한 / 혹은 부분합의 supremum으로 정의되는 $\sum_{\alpha\in A}$에서도 부등식이 참이 된다.

We have

$$\begin{aligned} 0&\le \Bigg\|x-\sum_{\alpha\in F}\langle x, u_\alpha\rangle u_\alpha\Bigg\|^2\\
&=\|x\|^2-2\text{Re}\langle x, \sum_{\alpha\in F}\langle x, u_\alpha\rangle u_\alpha\rangle +\Bigg\|\sum_{\alpha\in F}\langle x, u_\alpha\rangle u_\alpha\Bigg\|^2 \end{aligned}$$

Here, $\|\sum_{\alpha\in F}\langle x, u_\alpha\rangle u_\alpha\|^2=\sum_{\alpha\in F}\|\langle x, u_\alpha\rangle u_\alpha\|^2=\sum_{\alpha\in F}|\langle x, u_\alpha\rangle|^2$ by Pythagorean theorem and $\langle x, \sum_{\alpha\in F}\langle x, u_\alpha\rangle u_\alpha\rangle=\sum_{\alpha\in F}|\langle x, u_\alpha\rangle|^2$ so

$$0\le \|x\|^2-\sum_{\alpha\in F}|\langle x, u_\alpha\rangle|^2\Rightarrow \sum_{\alpha\in F}|\langle x, u_\alpha\rangle|^2\le \|x\|^2$$

so we are done.

**proof of Theorem 6.15.** $(2)\Rightarrow (1)$ : Obvious.

$(1)\Rightarrow (3)$ : From Bessel's inequality, $\{\alpha : \langle x, u_\alpha\rangle\ne 0\}$ is countable for orthonormal set $\{u_\alpha\}\in \mathcal{H}$. For $x\in\mathcal{H}$, let $\alpha_1, \alpha_2, \ldots$ be the enumeration of $\alpha$ for which $\langle x, u_\alpha\rangle \ne 0$. Then also by Bessel, $\sum|\langle x, u_{\alpha_j}\rangle |^2\le \|x\|^2<\infty$. Now by Pythagorean theorem,

$$\Bigg\|\sum_{j=n}^m \langle x, u_{\alpha_j}\rangle u_{\alpha_j}\Bigg\|^2=\sum_{j=n}^m |\langle x, u_{\alpha_j}\rangle|^2 \to 0$$

as $n, m\to\infty$.

주 : 수렴하는 수열은 반드시 코시수열이다. $\mathcal{H}$는 완비공간이므로 코시 수열은 수렴한다.

Since $\mathcal{H}$ is complete, $\sum\langle x, u_{\alpha_j}\rangle u_{\alpha_j}$ converges, i.e. $\sum\langle x, u_{\alpha_j}\rangle u_{\alpha_j}\in \mathcal{H}$. Now let $y=x-\sum\langle x, u_{\alpha_j}\rangle u_{\alpha_j}$ and $y_k=x-\sum_1^k\langle x, u_{\alpha_j}\rangle u_{\alpha_j}$ then $y_k\to y$ so $\langle y_k, u_\alpha\rangle\to \langle y, u_\alpha\rangle$. But as $\langle y_k, u_\alpha\rangle\to 0$ for any $\alpha\in A$, we conclude $\langle y, u_\alpha\rangle =0$ for all $\alpha$ hence by (1), $y=\alpha$. This proves that $x=\sum_j \langle x, u_{\alpha_j}\rangle u_{\alpha_j}=\sum_\alpha \langle x, u_\alpha\rangle u_\alpha$.

주 : $\alpha=\alpha_i$ for some $i$라면, 즉 $\alpha$가 $\langle x, u_{\alpha_j}\rangle\ne 0$인 enumeration에 들어간다면 $k\ge i$인 순간부터 $\langle y_k, u_{\alpha_i}\rangle =0$이므로 $\langle y_k, u_{\alpha_j}\rangle\to 0$이다. 만약 $\alpha$가 $\langle x, u_{\alpha_j}\rangle\ne 0$인 enumeration에 들어가지 않는다면 그 즉시 $\langle y_k, u_\alpha\rangle=0$ for all $k$이므로 증명할 것이 없다.

$(3)\Rightarrow (2)$ : By Pythagorean theorem,

$$\|x\|^2-\sum_{j=1}^n |\langle x, u_{\alpha_j}\rangle|^2=\Bigg\|x-\sum_{j=1}^n \langle x, u_{\alpha_j}\rangle u_{\alpha_j}\Bigg\|^2$$

주 : $x-\sum_j\langle x, u_{\alpha_j}\rangle u_{\alpha_j}\perp \sum_j\langle x, u_{\alpha_j}\rangle u_{\alpha_j}$이다 (내적 계산해보면 바로 나온다). 그러면 Pythagorean theorem에 의하여 $\|x\|^2=\|x-\sum_j\|^2+\|\sum_j\|^2$가 된다.

Then (3) implies RHS tends to 0 as $n\to\infty$, hence LHS tends to 0 as $n\to\infty$. So we get (2), the Parseval's identity.

**Example.** Let $\mathcal{H}=L^2$ on $\mathbb{R}/\mathbb{Z}$ and define $u_\alpha=e^{2\pi i\alpha}$ for $\alpha\in\mathbb{Z}$. Then the collection $\{u_\alpha\}$ is an orthonormal basis for $\mathcal{H}$ and (2) of **Theorem 6.15.** is precisely the Parseval's identity for Fourier series.

이 다음 자연스러운 질문은, 그러면 임의의 Hilbert space에 orthonormal basis가 항상 존재하냐는 것이다. 답은 그렇다, 이고 증명은 언제나 그렇듯 Zorn's lemma를 이용한다.

**Proposition 6.8.** Every Hilbert space has an orthonormal basis.

**proof.** We omit the proof here.

**Definition.** Let $\mathcal{H}$ be the Hilbert space. $\mathcal{H}$ is  said to be separable if it has a countable dense subset.

**Proposition 6.9.** A Hilbert space $\mathcal{H}$ is separable if and only if it has a countable orthonormal basis, in which case every orthonormal basis for $\mathcal{H}$ is countable.

**proof.** We also omit the proof.

**Definition.** If $\mathcal{H}_1, \mathcal{H}_2$ are Hilbert spaces with inner products $\langle, \rangle_1$ and $\langle, \rangle_2$, an unitary map from $\mathcal{H}_1$ to $\mathcal{H}_2$ is an invertible (that is, one-to-one onto) linear map $U:\mathcal{H}_1\to\mathcal{H}_2$ that preserves the inner products, i.e. $\langle Ux, Uy\rangle_2=\langle x, y\rangle_1$ for all $x, y\in \mathcal{H}_1$. Hence, every unitary map is an isometry as

$$\|Ux\|_2=\langle Ux, Ux\rangle_1=\langle x, x\rangle_2=\|x\|_2$$

**Remark.** Every surjective linear isometry is unitary (Folland, Exercise 55 of Chapter 5).

**Proposition 6.10.** Let $\{u_\alpha\}_{\alpha\in A}$ be an orthonormal basis for the Hilbert space $\mathcal{H}$. Then the correspondence $x\mapsto \hat{x}$ defined by $\hat{x}(\alpha)=\langle x, u_\alpha\rangle$ is a unitary map from $\mathcal{H}$ to $\ell^2(A)$.

**proof.** The map $x\mapsto \hat{x}$ is linear as $\widehat{ax+by}(\alpha)=\langle ax+by, u_\alpha\rangle=a\hat{x}(\alpha)+b\hat{y}(\alpha)$ hence $ax+by\mapsto a\hat{x}+b\hat{y}$. The map is also an isometry, as

$$\langle x, x\rangle=\|x\|^2=\sum_{\alpha\in A} |\langle x, u_\alpha\rangle|^2=\sum_{\alpha\in A} |\hat{x}(\alpha)|^2=\langle \hat{x}, \hat{x}\rangle$$

where the second equality is from Parseval's identity. So by the previous remark, it suffices to show that the map $x\mapsto \hat{x}$ is surjective. Take $f\in \ell^2(A)$ then $\sum_\alpha |f(\alpha)|^2<\infty$. By Pythagorean theorem, for the partial sum we have

$$\Bigg\|\sum_\alpha f(\alpha)u_\alpha\Bigg\|^2=\sum_\alpha \|f(\alpha)u_\alpha\|^2$$

hence the sequence of partial sums is Cauchy. From completeness of $\mathcal{H}$ we have $x=\sum_\alpha f(\alpha)u_\alpha\in\mathcal{H}$ and by definition, $\hat{x}=f$. This proves surjectivity and concludes the proof.
