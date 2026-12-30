# Construction of the Measure and Lebesgue Integration

## Review
저번 주에 했던 내용들을 간단히 정리하자면, 핵심은
- 공간 $X$의 모든 부분집합에 자연스러운 측도를 정의하는 것이 불가능한 것임을 알고,
- 측도를 정의하기 위해 가장 기본이 되는 자연스로운 domain으로 $\sigma$-algebra를 선택하여 정의하고, 무엇이 $\sigma$-algebra를 만드는지, 어떻게 만들어지는지 등등을 공부한 뒤,
- 측도(measure)를 정의하고, 이를 construct하기 위해서
- 우리가 다룰 수 있는 간단하고 '잘 알려진' 대상인 algebra에서 측도와 비슷한 성질을 가진 premeasure를 정의하여, 이것이 '적당히 좋은'(즉, 증가하고 오른쪽에서 연속인) 함수에 대해 구간의 길이를 잘 나타낼 수 있음을 증명하고,
- $X$의 모든 부분집합에서 정의될 수 있는 outer measure로 외연을 확장한 뒤 premeasure를 활용하여 outer measure를 나타내고,
- 마침내 '안쪽의 outer measure'와 '바깥쪽의 outer measure'가 적당히 잘 작동하는 녀석들을 모아 가측집합(measurable sets)을 정의하고, 이들의 모임이 $\sigma$-algebra를 이룸을 보인 뒤
- outer measure의 가측집합족으로의 restriction이 잘 정의된 완비(complete) 측도임을 보이고(Caratheodory), premeasure에서 outer measure, 다시 outer measure에서 (complete) measure로의 construction이 premeasure의 $\sigma$-finiteness 가정 아래에서 유일함을 증명한다.

이게 바로 우리의 Story. 이렇게 일반적 상황에서 measure의 construction에 대한 이야기를 끝냈으니, 이제 할 이야기는 premeasure가 정의되는 algebra를 실수 위의 적당한 h-intervals으로, premeasure를 정의하는 함수 $F$를 $F(x)=x$로 두어 만든 Borel $\sigma$-algebra (그리고 이를 완비화해서 얻은 Lesbegue $\sigma$-algebra)위의 측도를 Lesbegue measure를 정의하는 것.

참고 : Borel $\sigma$-algebra는 완비되어있지 않다. Cantor set은 Borel $\sigma$-algebra 위의 원소이고 측도가 0인 집합의 부분집합이지만 가측이 아니다. 단, Borel $\sigma$-algebra에도 측도는 잘 정의할 수 있고, 이 측도의 완비가 바로 가측집합족에 정의된 완비 측도다. 이는 $\sigma$-algebra의 완비화 공간이 바로 Lesbegue $\sigma$-algebra이라는 것과 연결되는데, 이 내용은 Folland, Section 1.5에 나온다.

이번 주에는 Caratheodory theorem의 증명을 시작으로, 비어있는 공간을 조금만 더 채우면 벌써 1단원이 끝난다. 한 번 공부해놓지 않았으면 (비록 지금 잘 기억나지 않지만) 진짜 따라가기 벅찼을 것 같은데. 2단원에서는 가측함수(measurable function)을 공부한 뒤, Lesbegue integral의 construction을 그대로 따라갈 것 같다. Construction 과정은 Stein에서와 큰 차이가 없지 않을까?

---

3.16.(월) 수업

**Theorem 1.12. (Caratheodory)** If $\mu^*$ is an outer measure on $X$, let $\mathcal{M}$ be the collection of $\mu^*$-measurable sets then
- $\mathcal{M}$ is a $\sigma$-algebra.
- The restriction $\mu^*|_{\mathcal{M}}$ to $\mathcal{M}$ is a complete measure.

주 : Outer measure $\mu^*$의 domain은 $P(X)$이다. Restriction to $\mathcal{M}$은 따라서... 잘 정의된다.

**proof.** We divide the proof into two part.

Part 1 : Let $\mathcal{M}$ be the collection of $\mu^*$-measurable sets. Then $\mathcal{M}$ is a $\sigma$-algebra.

First, we show that $\mathcal{M}$ is algebra. That $\mathcal{M}$ is closed under completion is obvious from definition. Then it suffices to show that if $A, B\in\mathcal{M}$ then $A\cup B\in\mathcal{M}$ since then finite additivity follows immediately by induction. Take any $E\subset X$ then since $A$ is measurable, we have

$$\mu^*(E)=\mu^*(E\cap A)+\mu^*(E\cap A^C)$$

Now see $E\cap A$ as a 'new' set in $X$ then from the measurability of $B$, we get

$$\begin{align*} \mu^*(E)&=\mu^*(E\cap A)+\mu^*(E\cap A^C)\\
&= \mu^*((E\cap A)\cap B)+\mu^*((E\cap A)\cap B^C)+\mu^*((E\cap A^C)\cap B)\\
&+\mu^*((E\cap A^C)\cap B^C)\\
&\ge \mu^*(E\cap (A\cup B))+\mu^*(E\cap (A\cup B)^C)\ge \mu^*(E)
\end{align*}$$

from subadditivity, hence $\mu^*(E)=\mu^*(E\cap(A\cup B))+\mu^*(E\cap(A\cup B)^C)$. Thus $\mathcal{M}$ is an algebra.

주 : $(E\cap (A\cap B))\cup (E\cap (A\setminus B))\cup (E\cap (B\setminus A))=E$이므로 subadditivity를 쓸 수 있다.

Now we show that $\mathcal{M}$ is actually a $\sigma$-algebra. That is, we claim that $\mathcal{M}$ is closed under countable additivity. Pick $\{A_j\}$ disjoint in $\mathcal{M}$ and let $B=\bigcup_j A_j$ and $B_n=\bigcup_{j=1}^n A_j$ then for any $E\subset X$,

$$\begin{align*} \mu^*(E\cap B_n)&=\mu^*(E\cap B_n\cap A_n)+\mu^*(E\cap B_n\cap A^C_n)\\
&=\mu^*(E\cap A_n)+\mu^*(E\cap B_{n-1})\end{align*}$$

hence a simple induction shows that $\mu^*(E\cap B_n)=\sum_{j=1}^n \mu^*(E\cap A_j)$. We claim that $B$ is $\mu^*$-measurable, so we evaluate as

$$\mu^*(E)=\mu^*(E\cap B_n)+\mu^*(E\cap B^C_n)\ge \sum_{j=1}^n \mu^*(E\cap A_j)+\mu^*(E\cap B^C)$$

since $E\cap B^C_n\supset E\cap B^C$. Letting $n\to\infty$ we obtain

$$\begin{align*} \mu^*(E)&\ge \sum_{j=1}^\infty \mu^*(E\cap A_j)+\mu^*(E\cap B^C)\\
&\ge \mu^*\left(\bigcup_{j=1}^\infty E\cap A_j\right)+\mu^*(E\cap B^C)\\
&=\mu^*(E\cap B)+\mu^*(E\cap B^C)\ge \mu^*(E)\end{align*}$$

by subadditivity, hence all the inequalities above are indeed equalities, getting $B\in\mathcal{M}$, proving that $\mathcal{M}$ is a $\sigma$-algebra.

Part 2 : We claim that $\mu^*|_\mathcal{M}$ is a complete measure.

First we claim that $\mu^*|_\mathcal{M}$ is indeed a measure on $\mathcal{M}$. $\mu^*(\emptyset)=0$ is obvious from the definition of the outer measure, so it suffices to show that $\mu^*$ is countably additive on $\mathcal{M}$. Taking $E=B$ for the above inequalities, we get

$$\mu^*(B)\ge\sum_j \mu^*(A_j)\ge\mu^*(B)$$

for $B=\bigcup_j A_j$ where each $A_j\in\mathcal{M}$ is disjoint, so $\mu^*$ is countably additivie on $\mathcal{M}$. Thus $\mu^*|_\mathcal{M}$ is indeed a measure.

For the completeness, suppose $\mu^*(A)=0$. For $E\subset X$, we have

$$\mu^*(E)\le \mu^*(E\cap A)+\mu^*(E\cap A^C)\le \mu^*(E\cap A^C)\le\mu^*(E)$$

so $A$ is measurable, proving $\mathcal{M}$ is completed. Hence, $\mu^*|_\mathcal{M}$ is a complete measure and this concludes the proof.

The following theorem extends the premeasures from algebra to measure on $\sigma$-algebra.

**Theorem 1.14.** Let $\mathcal{A}\subset P(X)$ be an algebra and $\mu_0$ a premeasure on $\mathcal{A}$. Let $\mathcal{M}$ be the $\sigma$-algebra generated by $\mathcal{A}$. Then there exists a measure $\mu$ on $\mathcal{M}$ which is an extension of $\mu_0$. If $\nu$ is another measure on $\mathcal{M}$ that extends $\mu_0$, then $\nu(E)\le \mu(E)$ for all $E\in\mathcal{M}$ with equality when $\mu(E)<\infty$. However, if $\mu_0$ is $\sigma$-finite, then $\mu$ is a unique extension of $\mu_0$ on $\mathcal{M}$.

Before we give a proof of the theorem, we need following proposition as a lemma.

주 : 구조가 조금 복잡하지만, 커다란 흐름은 가장 앞에서 설명해두었다. 그 흐름을 잘 따라가고 있다.

---

**Proposition.** If $\mu_0$ is a premeasure on $\mathcal{A}$ and $\mu^*$ is an outer measure associated to $\mu_0$, then
- $\mu^*|_\mathcal{A}=\mu_0$
- every set in $\mathcal{A}$ is $\mu^*$-measurable.

**proof.** We first claim that $\mu^*|_\mathcal{A}=\mu_0$. Take $E\in \mathcal{A}$. By our construction to $\mu^*$ as

$$\mu^*(E)=\inf\{\sum_j \mu_0(A_j) : A_j\subset\mathcal{A}\;\text{and}\; E\subset \bigcup_j A_j\}$$

we have $\mu_0(E)\ge \mu^*(E)$ since $E\in\mathcal{A}$ is a cover of itself. For the converse, take a covering $\{A_j\}$ in $\mathcal{A}$ that covers $E$. Let $B_n=E\cap (A_n\setminus \bigcup_{j=1}^{n-1}A_j)\in\mathcal{A}$ (주 : $\mathcal{A}$는 algebra이므로 $B_n\in\mathcal{A}$이다). Then $\{B_n\}$ is disjoint each other and $\bigcup_n B_n=E\in\mathcal{A}$. Then from the definition of $\mu_0$, we have

$$\mu_0(E)=\mu_0(\sum_n B_n)=\sum_n \mu_0(B_n)\le\sum_j \mu_0(A_j)$$

since $B_n\subset A_n\;\Rightarrow\;\mu_0(B_n)\le \mu_0(A_n)$ by definition. Since the cover $\{A_j\}$ for $E$ was arbitrary, $\mu_0(E)\le \mu^*(E)$.

주 : 만약 $\mu_0(E)>\mu^*(E)$라면 $E$의 어떤 covering $\{A_j\}$가 존재하여 $\mu^*(E)\le\sum_j\mu_0(A_j)<\mu_0(E)$이도록 만들 수 있고, 따라서 모순이다.

Hence we concnlude that $\mu_0(E)=\mu^*(E)$ for $E\in\mathcal{A}$, concluding $\mu^*|_\mathcal{A}=\mu_0$.

주 : $\mu^*$는 애초에 잘 정의된 함수이기 때문에 여기서 더 확인해야 할 것은 없다.

Now we show that every set in $\mathcal{A}$ is $\mu^*$-measurable. As aforementioned, we only need to check $\mu^*(E)\ge \mu^*(E\cap A)+\mu^*(E\cap A^C)$ for $\mu^*(E)<\infty$ for $A\in\mathcal{A}$. Take a covering $\{B_j\}$ of $E$ in $\mathcal{A}$ so that $\sum_j\mu_0(B_j)\le \mu^*(E)+\epsilon$ then since $\mu_0$ is finite additive on $\mathcal{A}$,

$$\begin{align} \mu^*(E)+\epsilon&\ge\sum_j (\mu_0(B_j\cap A)+\mu_0(B_j\cap A^C))\\
&\ge \mu^*(E\cap A)+\mu^*(E\cap A^C) \end{align}$$

where $\{B_j\cap A\}$ is a covering of $E\cap A$ and $\{B_j\cap A^C\}$ is a covering of $E\cap A^C$.

---

**proof of the Theorem.** We divide the proof into two part.

Part 1 : There exists a measure $\mu$ on $\mathcal{M}$ whose restriction to $\mathcal{A}$ is $\mu_0$.

By the previous proposition, we can extend a premeasure $\mu_0$ in an algebra $\mathcal{A}$ to the outer measure $\mu^*$ (associated to $\mu_0$) on $P(X)$. Then from the proposition and **Caratheodory's theorem**, the collection of $\mu^*$-measurable sets is a $\sigma$-algebra which includes $\mathcal{A}$ and hence $\mathcal{M}$. Thus $\mu=\mu^*|_\mathcal{M}$ is a measure on $\mathcal{M}$ whose restriction to $\mathcal{A}$ is $\mu_0$ by the proposition.

주 : 이때 $\mathcal{M}$에서 정의된 measure $\mu$는 complete measure가 아니다. 자연스럽게 그 complete measure를 생각하게 되는데, 이때 $\mu$의 completion은 $\mu^*$-measurable sets의 collection $\mathcal{M}^*$, 즉 $\sigma$-algebra 위로의 restriction이다. 지금은 단순히 $\mathcal{M}\subset \mathcal{M}^*$인 상황이다. 이때 $\mathcal{M}$으로의 outer measure $\mu^*$의 restriction이 $\mu_0$의 $\mathcal{M}$으로의 extension이라는 것이다. 나중에 하겠지만, 이 상황에서 $\mathcal{M}$은 Borel $\sigma$-algebra, $\mathcal{M}^*$은 Lebesgue measurable sets에 대응된다.
주2 : $\mu=\mu^*|_\mathcal{M}$은 실제로 측도인데, Caratheodory theorem에 의해 $\mathcal{M}^*$은 $\sigma$-algebra이고, $\mu^*$의 $\mathcal{M}^*$으로의 restriction이 측도이다. $\mathcal{M}\subset\mathcal{M}^*$이 역시 $\sigma$-algebra이므로 $\mathcal{M}$에서의 countable union은 다시 $\mathcal{M}$의 원소이고, 이때 $\mu(E)=\mu^*|_{\mathcal{M}^*}(E)$ for $E\in\mathcal{M}$이므로 $\mu$에 대해 countable additivity가 성립한다. 따라서 $\mu$는 정말로 측도이며, $\mu|_\mathcal{A}=\mu^*|_\mathcal{A}$이므로 첫 번째 항목은 완전히 해결된다.

Part 2 : Uniqueness of the extension.

Let $E\in\mathcal{M}$ and $E\subset \bigcup_j A_j$ for $A_j\in\mathcal{A}$. Let $\nu$ be another measure on $\mathcal{M}$ that extends $\mu_0$. Then we may assume that each $\{A_j\}$ are disjoint (if not, we may let $B_1=A_1$ and $B_k=A_k\setminus \bigcup_{j=1}^{k-1}A_j$ then we get $\bigcup_j B_j=\bigcup_j A_j$ hence we re-label $\{B_j\}$ as $\{A_j\}$, done) so we have $\nu(E)\le \sum_j \nu(A_j)=\sum_j \mu_0(A_j)$ from additivity of measure $\nu$ on $\mathcal{M}$. By definition, $\mu^*(E)$ is an infimum of a sum of $\mu_0(A_j)$ where $\bigcup_jA_j$ covers $E$, we get $\nu(E)\le \mu^*(E)$. Since $\mu^*|_\mathcal{M}=\mu(E)$ for $E\in\mathcal{M}$, we get $\nu(E)\le \mu(E)$.

Now suppose $\mu(E)<\infty$. We claim that $\mu(E)\le \nu(E)+\epsilon$ for any $\epsilon>0$. Similarly, take a cover $\bigcup_j A_j$ of $E\in\mathcal{M}$ then

$$\nu\left(\bigcup_j A_j\right)=\lim_{n\to\infty}\nu\left(\bigcup_{j=1}^n A_j\right)=\lim_{n\to\infty} \mu\left(\bigcup_{j=1}^n A_j\right)=\mu\left(\bigcup_j A_j\right)$$

주 : $B_n=\bigcup_{j=1}^n A_j$는 sequence of increasing sets이므로 측도의 성질에 의하여

$$\mu\left(\bigcup_j A_j\right)=\mu\left(\bigcup_j B_j\right)=\lim_{n\to\infty} \mu(B_n)=\lim_{n\to\infty}\mu\left(\bigcup_{j=1}^n A_j\right)$$

이고, 이는 $\nu$에서도 그대로 성립한다 (둘 다 측도이므로).

Since $\mu(E)<\infty$, we may take $\{A_j\}$ carefully so that $\mu(\bigcup_j A_j)<\mu(E)+\epsilon$ by definition, hence $\mu(A\setminus E)<\epsilon$ for $A=\bigcup_j A_j$ by additivity of $\mu$. Then we get

$$\mu(E)\le \mu(A)=\nu(A)=\nu(E)+\nu(A\setminus E)\le \nu(E)+\mu(A\setminus E)<\nu(E)+\epsilon$$

since $A\setminus E\in\mathcal{M}$. Thus, $\mu(E)=\nu(E)$.

Finally, if $\mu_0$ is $\sigma$-finite then we let $X=\bigcup_j A_j$ so that $\mu_0(A_j)<\infty$ and each $A_j$ is disjoint (as before). For any $E\in\mathcal{M}$,

$$\mu(E)=\mu\left(\bigcup_j (E\cap A_j)\right)=\sum_j \mu(E\cap A_j)=\sum_j\nu(E\cap A_j)=\nu\left(\bigcup_j (E\cap A_j)\right)=\nu(E)$$

from $\mu(E)=\nu(E)$ for if $\mu(E)<\infty$ (note that $\mu(E\cap A_j)\le\mu(A_j)$ is finite). This concludes the proof.

---

이제 정말 거의 다 했다. Measure construction이 끝났고, 마지막으로 $\mathbb{R}$에서 Borel measure만 construct 해주면 된다.

## 1.5 Borel Measures on the Real Line
We are now in a position to construct a definitive theory for measuring subsets of $\mathbb{R}$ based on the idea that the measure of an interval is its length. We begin with a more general construction that yields a large family of measures on $\mathbb{R}$ whose domain is the Borel $\sigma$-algebra $\mathcal{B}_\mathbb{R}$. Such measures are called **Borel measures** on $\mathbb{R}$.

The building blocks for our theory will be the **h-intervals**. We know that the collection $\mathcal{A}$ of finite disjoint unions of h-intervals is an algera and that $\sigma$-algebra generated by $\mathcal{A}$ is $\mathcal{B}_\mathbb{R}$.

참고 : [해석학 1, 2주차](week2.md)

---

Recall :

**Proposition.** Let $F:\mathbb{R}\to\mathbb{R}$ be increasing and right continuous. If $(a_i, b_i]$ for $i=1, \cdots, n$ are disjoint h-intervals, let

$$\mu_0\left(\bigcup_{i=1}^n (a_i, b_i]\right)=\sum_{i=1}^n F(b_i)-F(a_i)$$

and $\mu_0(\emptyset)=0$. Then $\mu_0$ is a premeasure on the algebra $\mathcal{A}$.

---

**Theorem 1.16. (Structure Theorem of Borel Measure on $\mathbb{R}$)** If $F : \mathbb{R}\to\mathbb{R}$ is any increasing, right continuous function, there is a unique Borel measure $\mu_F$ on $\mathbb{R}$ such that $\mu_F((a, b])=F(b)-F(a)$ for all $a, b$. If $G$ is another such function, we have $\mu_F=\mu_G$ if and only if $F-G$ is constant. Conversely, if $\mu$ is a Borel measure on $\mathbb{R}$ that is finite on all bounded Borel sets and we define

$$F(x)=\begin{cases} \mu((0, x]) & \text{if } x>0 \\
0 & \text{if } x=0 \\
-\mu((x, 0]) & \text{if } x<0 \end{cases} $$

then $F$ is increasing and right continuous, and $\mu=\mu_F$.

**proof.** Each $F$ induces a premeasure on $\mathcal{A}$ by the previous proposition. It is clear that $F$ and $G$ induce the same premeasure if and only if $F-G$ is constant, and that these premeasures are $\sigma$-finite since $\mathbb{R}=\bigcup_{j=-\infty}^\infty (j, j+1]$.

주 : $\sigma$-finite이려면 굳이 disjoint union일 필요는 없다.

Then the first assertions follow immediately from **Theorem 1.14.**

주 : 말 그대로 'immediately follow'이다. 우리에게 주어진 algebra $\mathcal{A}$가 finite disjoint union of h-intervals이고, 여기서 정의된 premeasure는 $F$ 혹은 $G$에 의해 결정되는데 (by previous proposition), **Theorem 1.14**는 premeasure가 induce하는 outer measure를 premeasure가 정의된 algebra에 의해 만들어진 $\sigma$-algebra로 extension한 것이 존재하며, 만약 premeasure가 $\sigma$-finite인 경우 unique하다고 말한다. 따라서 $\mu_F, \mu_G$는 Borel $\sigma$-algebra 위에 정의된 Borel measure로서 존재하고, $F-G$가 상수일 때 서로 같다 (필요충분이다).

For the converse, the monotonicity of $\mu$ implies the monotonicity (that is, increasing) of $F$ and the continuity of $\mu$ from above and below implies the right continuity of $F$ for $x\ge 0$ and $x<0$, respectively.

주 : $F$가 right continuous인지 확인하려면 $h>0, F(x+h)-F(x)$를 확인하면 된다. 간단히 $x\ge 0$인 경우를 생각하면,

$$F(x+h)-F(x)=\mu(0, x+h]-\mu(0, x]=\mu(x, x+h]$$

인데, $\mu$가 Borel measure on $\mathbb{R}$이므로 additivity 등을 이용하면 실제로 continuous from above임을 보일 수 있고, 그러면 $h\to 0$일 때 $\mu(x, x+h]\to 0$이므로 $F$는 right continuous이다. $x<0$일 때도 비슷하게 보일 수 있다.

It is evident that $\mu=\mu_F$ on $\mathcal{A}$ hence $\mu=\mu_F$ on $\mathcal{B}_\mathbb{R}$ by the uniqueness in **Theorem 1.14.**

이제 정말 다 했다..!

The theory of Section 1.4 gives, for each increasing and right continuous $F$, not only the Borel measure $\mu_F$ (주 : $\mathcal{A}$로 만들어지는 $\sigma$-algebra 위에서의 측도) but a complete measure $\overline{\mu}_F$ whose domain includes $\mathcal{B}_\mathbb{R}$ (주 : $F$에 의한 premeasure로 construct되는 outer measure $\mu^*$, 그리고 $\mu^*$-measurable sets들을 모임 $\mathcal{M}$ : $\sigma$-algebra 위의 측도 - 이건 complete이다). In fact, $\overline{\mu}_F$ is just the completion of $\mu_F$ and one can show that its domain is always strictly larger than $\mathcal{B}_\mathbb{R}$. We shall usually denote this complete measure also by $\mu_F$, and is called the **Lebesgue-Stieltjes measure** associated to $F$.

For given Lebesgue-Stieltjes measure $\mu$, denote the domain of $\mu$, the collection of measurable sets by $\mathcal{M}_\mu$. If $F(x)=x$, the Lebesgue-Stieltjes measure is called the Lebesgue measure, and is denoted (specially) by $m$. The domain of $m$ is called the Lebesgue measurable sets, and is denoted by $\mathcal{L}$.

주 : 이제 우리의 목표는 $\mu_F$ on $\mathcal{B}_\mathbb{R}$의 completion이 $\overline{\mu}_F$ on $\mathcal{M}_{\mu_F}$임을 보이는 것. 이를 위하여 먼저...

For any $E\in\mathcal{M}_\mu$, we have

$$\begin{align*} \mu(E)&=\inf\{\sum_{j}[F(b_j)-F(a_j)] : E\subset\bigcup_j (a_j, b_j]\}\\
&=\inf\{\sum_j \mu(a_j, b_j] : E\subset \bigcup_j (a_j, b_j]\} \end{align*}$$

from the fact that $\mu=\mu^*|_{\mathcal{M}_\mu}$ by definition (주 : associated to $F$) and $\mu|_\mathcal{A}=\mu_0$ where $\mu_0$ is a premeasure on $\mathcal{A}$ associated to $F$.

We first observe that in the second formula for $\mu(E)$, we can replace h-intervals by open h-intervals : that is,

**Lemma 1.17.** For any $E\subset \mathcal{M}_\mu$,

$$\mu(E)=\inf\{\sum_j \mu(a_j, b_j) : E\subset \bigcup_j (a_j, b_j)\}$$

**proof.** Let us call the RHS (infimum) by $\nu(E)$. Suppose $E\subset\bigcup_{j=1}^\infty (a_j, b_j)$. Each $(a_j, b_j)$ is a countable disjoint union of h-intervals $I_j^k$ - specificalaly, $I_j^k=(c_j^k, c_j^{k+1}]$ where $c_j^1=a_j$ and $c_j^k$ increases to $b_j$ as $k\to\infty$.

주 : $c_j^k=b_j-(b_j-a_j)/k$로 두면 $I_j^k$의 countable union이 $(a_j, b_j)$가 된다.

Thus $E\subset \bigcup_{j, k=1}^\infty I_j^k$ so

$$\mu(E)\le\sum_{j, k=1}^\infty \mu(I_j^k)=\sum_{j=1}^\infty \mu(a_j, b_j)$$

and hence $\nu(E)\ge \mu(E)$. On the other hand, given $\epsilon>0$ there exists $\{(a_j, b_j]\}_{j=1}^\infty$ with $E\subset \bigcup_j (a_j, b_j]$ and $\sum_j \mu(a_j, b_j]\le\mu(E)+\epsilon$ by definition and for each $j$ there exists $\delta_j>0$ such that $F(b_j+\delta_j)-F(b_j)<\epsilon/2^j$ since $F$ is right continuous. Then we also have $E\subset\bigcup_j (a_j, b_j+\delta_j)$ and

$$\sum_j\mu(a_j, b_j+\delta_j)\le\sum_j \mu(a_j, b_j+\delta_j]\le\sum_j \mu(a_j, b_j]+\epsilon\le\mu(E)+2\epsilon$$

by motonicity, so we $\nu(E)\le\mu(E)$, concluding the proof.

**Theorem 1.18.** If $E\in \mathcal{M}_\mu$ then

$$\begin{align*} \mu(E)&=\inf\{\mu(U) : U\supset E\text{ and } U \text{ is open}\}\\
& =\sup\{\mu(K) : K\subset E\text{ and } K\text{ is compact}\}\end{align*}$$

**proof.** By the previous lemma, for any $\epsilon>0$ there exist intervals $(a_j, b_j)$ such that $E\subset\bigcup_j (a_j, b_j)$ and $\sum_j \mu(a_j, b_j)\le\mu(E)+\epsilon$. If $U=\bigcup_j (a_j, b_j)$ then $U$ is open, $U\supset E$ and $\mu(U)\le\mu(E)+\epsilon$. On the other hand, $\mu(U)\ge\mu(E)$ whenever $U\supset E$ so the first equality is true.

주 : $\mathbb{R}$의 임의의 열린 집합은 항상 열린 구간의 countable union으로 나타낼 수 있다.

For the second equality, suppose first that $E$ is bounded. If $E$ is closed, then $E$ is compact and then there is nothing to prove. Otherwise, given $\epsilon>0$ we can choose an open $U\supset\overline{E}\setminus E$. Since $\overline{E}\setminus E$ is measurable.

주 : 모든 열린 집합과 닫힌 집합은 Borel $\sigma$-algebra에 포함되는데, 닫힌 집합은 열린 집합의 여집합이기 때문이다. 따라서 $\overline{E}$는 가측집합이고, 우리의 가정에 의하여 $E\in\mathcal{M}_\mu$(Lebesgue-Stieltjes measurable sets)이므로 $\overline{E}\setminus E$는 가측집합이다.

Then from the first, we may take an open $U\supset \overline{E}\setminus E$ so that $\mu(U)\le\mu(\overline{E}\setminus E)+\epsilon$. Now let $K=\overline{E}\setminus U$ then $K$ is an intersection of two closed sets hence is closed. Since $E$ is bounded, $K$ is compact and $K\subset E$

주 : Take $x\in K$ then $x\in\overline{E}$ and $x\not\in U$. Since $U^C\subset \overline{E}^C\cup E$, $x\in U^C$ implies $x\in \overline{E}^C$ or $x\in E$. But since $x\in\overline{E}$, we conclude that $x\in E$ so $K\subset E$.

For $K=\overline{E}\setminus U$ with $K\subset E$, we have disjoint union $E\subset (E\cap U)\cup K$ so  we have $\mu(E)\le \mu(E\cap U)+\mu(K)$ then since $E$ is bounded,

$$\begin{align*} \mu(K)&\ge\mu(E)-\mu(E\cap U)=\mu(E)-[\mu(U)-\mu(U\setminus E)]\\
&\ge \mu(E)-\mu(U)+\mu(\overline{E}\setminus E)\ge \mu(E)-\epsilon \end{align*}$$

주 : $U=(E\cap U)\cup (U\setminus E)$ so $\mu(U)=\mu(E\cap U)+\mu(U\setminus E)$ from additivity. Note that $\mu(U)$ is also bounded.
주2 : By definition, $\overline{E}\setminus E\subset U\Rightarrow (\overline{E}\setminus E)\setminus E=\overline{E}\setminus E\subset U\setminus E$, 따라서 $\mu(U\setminus E)\ge \mu(\overline{E}\setminus E)$.
주3 : 마지막 부등식은 $U$의 construction에서 나온 식이다.

Hence we have $\mu(K)\le \mu(E)$ by definition and $\mu(K)\ge\mu(E)-\epsilon$ for any $\epsilon>0$ from the inequality above, $\sup\{\mu(K)\}=\mu(E)$ as desired.

주 : Infimum과 supremum의 정의에 의해 두 등식이 참임을 알 수 있다.

If $E$ is unbounded, let $E_j=E\cap (j, j+1]$. Then for any $\epsilon>0$, by the previous argument, there exist compact $K_j\subset E_j$ with $\mu(K_j)\ge \mu(E_j)-\epsilon/2^j$. Let $H_n=\bigcup_{-n}^n K_j$ then $H_n$ is compact, $H_n\subset E$, and $\mu(H_n)\ge \mu(\bigcup_{-n}^n E_j)-\epsilon$ for all $n$. (여기까지는 clear. 이제 그 다음,) Since $\mu(E)=\lim_{n\to\infty}\mu(\bigcup_{-n}^n E_j)$ by the property of the measure (the continuity from below), the result follows.

주 : 우리의 construction은 $\mu(\bigcup_{-n}^n E_j)$보다 조금 ($\epsilon$만큼) 작은 값보다는 항상 측도가 큰, $E$에 포함되는 컴팩트 집합 $H_n$이 존재함을 보인 것이다 (컴팩트 집합의 유한 합집합 / 교집합은 여전히 컴팩트지만, 무한으로 넘어가면 컴팩트성이 깨진다). 따라서 $n\to\infty$인 경우 $\bigcup_{-n}^n E_j\to E$으로 증가하며 다가가는데, 충분히 큰 $N$에 대해 $\bigcup_{-N}^N E_j$와 $E$ 사이의 오차가, 예를 들어 $\eta$로 주어진다면 우리는 그 사이에 들어갈 컴팩트 집합을 제시할 수 있다. 따라서 supremum의 정의에 의하여,

$$\mu(E)=\sup\{\mu(K) : K\subset E, K \text{ is compact}\}$$

이다. 혹은...

if $\exists N$ such that $n\ge N$ implies $\mu(E)-\mu(\bigcup_{-n}^n E_j)<\epsilon$ so $\mu(H_n)\ge (\mu(E)-\epsilon)-\epsilon$, hence getting the desired result (if $\mu(E)$ is finite). While for the case when $\mu(E)$ is infinite, as $n\to\infty$ we get $\mu(H_n)\to\infty$ hence we get the desired result.

이제 정말 끝! 마지막 하나만 남았다. 위의 두 정리는 다 이 정리를 위한 step이었다.

**Theorem 1.19. (Structure of measurable sets)** If $E\subset\mathbb{R}$, the followings are equivalent.
- $E\in\mathcal{M}_\mu$
- $E=V\setminus N_1$ where $V$ is a $G_\delta$ set and $\mu(N_1)=0$.
- $E=H\cup N_2$ where $H$ is an $F_\sigma$ set and $\mu(N_2)=0$.

Note. 열린집합의 가산교집합을 $G_\delta$, 닫힌집합의 가산합집합을 $F_\sigma$라고 한다. Borel $\sigma$-algebra는 가산합집합과 차집합에 대해 닫혀있으므로 $G_\delta, F_\sigma$는 모두 Borel $\sigma$-algebra의 원소다.

**proof.** Note that a Lebesgue Stieltjes measure $\mu$ on $\mathcal{M}_\mu$ is a complete measure. Since $G_\delta$ sets and $F_\sigma$ sets are in the Borel $\sigma$-algebra, they are measurable and from that $\mu$ is a complete measure, the second and third assertion implies the first one.

주 : Borel $\sigma$-algebra의 원소는 당연히 가측이고, $\mu$가 완비측도이므로 측도가 0인 집합은 가측이다. 따라서 그들의 합집합 혹은 차집합과의 교집합은 $\mathcal{M}_\mu$의 원소다.

Now suppose $E\in\mathcal{M}_\mu$ and $\mu(E)<\infty$. By the previous theorem, for $j\in\mathbb{N}$ we can choose an open $U_j\supset E$ and a compact $K_j\subset E$ such that

$$\mu(U_j)-1/2^j\le \mu(E)\le \mu(K_j)+1/2^j$$

Let $V=\bigcap_{j=1}^\infty U_j$ and $H=\bigcup_{j=1}^\infty K_j$, then $H\subset E\subset V$ and $\mu(V)=\mu(H)=\mu(E)<\infty$ from above, so $\mu(V\setminus E)=\mu(E\setminus H)=0$ from the additivity of the measure.

주 : 등식을 보이기 위해, 다음 과정을 거친다. 먼저 임의의 $j$에 대해 $V\subset U_j$이므로

$$\mu(V)\le\mu(U_j)\le \mu(E)+1/2^j$$

이므로 $\mu(V)\le \mu(E)+\epsilon$ for any $\epsilon>0$을 얻는다. 그런데 포함관계에 의하여 $E\subset V$이고 따라서 $\mu(E)\le\mu(V)$이므로, $\mu(V)=\mu(E)$이다.

비슷하게 임의의 $j$에 대하여 $K_j\subset H$이므로 $\mu(E)-1/2^j\le\mu(K_j)\le\mu(H)$이므로 임의의 $\epsilon>0$에 대하여 $\mu(E)\le\mu(H)+\epsilon$인데 포함관계에 의하여 $H\subset E$이고 따라서 $\mu(E)\ge\mu(H)$이므로 결과적으로 $\mu(H)=\mu(V)=\mu(E)$이다. 나머지는 자동으로 따라온다.

For the $\mu(E)=\infty$ case, we set $E_j=E\cap (j, j+1]$ for $j\in\mathbb{Z}$ and do the analogous argument to **Theorem 1.18.**

Remark. The significance of **Theorem 1.19.** is that all Borel sets, or more generally, all sets in $\mathcal{M}_\mu$ are of a resonably simple form modulo sets of measure zero. This contrasts markedly with the machinations necessary to construct the Borel sets from the open sets when null sets are not excepted.

주 : 리마크에 대한 주석. Borel $\sigma$-algebra의 구성은 사실 굉장히 복잡하다. 모든 열린집합을 포함하는 가장 작은 $\sigma$-algebra라는 것은, 열린집합의 가산합집합, 가산교집합, 이에 대응되는 닫힌집합의 가산합집합, 가산교집합 그리고 열린집합과 닫힌집합을 섞어서 만드는 가산합집합, 가산교집합... 그리고 여기서 끝나지 않고, 가산합집합, 가산교집합으로 만들어진 집합을 다시 가산합집합, 가산교집합하고... 이런 Borel 대수의 구성은 초한귀납법을 도입하고 나서야 완성된다. 그런데 **Theorem 1.19**에 의하면, 이렇게 복잡한 Borel 대수의 구성은 사실 가장 간단한 종류 중 하나인 $G_\delta$ 그리고 $F_\sigma$와 measure zero set만큼밖에 차이나지 않는, 측도론적으로 '거의 같은' 집합이다. 따라서 앞으로 가측집합을 다룰 때 복잡한 Borel 집합을 직접 다룰 필요 없이, $G_\delta, F_\sigma$ 집합만 다루면 된다는 것이다. 이 정리가 생각보다 더 많은 함의를 가지고 있었다.

**Proposition 1.20.** If $E\in\mathcal{M}_\mu$ and $\mu(E)<\infty$ then for every $\epsilon>0$ there is a set $A$ that is a finite union of open intervals such that $\mu(E\Delta A)<\epsilon$.

**proof.** We have

$$\mu(E\Delta A)=\mu((E\setminus A)\cup(A\setminus E))=\mu(E\setminus A)+\mu(A\setminus E)$$

and since $E$ is measurable, by **Theorem 1.18** we have a compact set $K\subset E$ such that

$$\mu(K)\ge\mu(E)-\epsilon$$

for any $\epsilon>0$. Also, we have a union of open intervals $\bigcup_j (a_j, b_j)=U$ such that $E\subset U$ and

$$\mu(U)\le \mu(E)+\epsilon$$

Then $U$ covers $K$ hence there exists a finite subcover $\bigcup_{j=1}^n (a_j, b_j)=V$ with the proper relabeling. We claim that this $V$ is $A$, the finite union of open intervals. Since $V\subset U$, we have $\mu(V\setminus E)\le \mu(U\setminus E)$. From $E\subset U$, we get $\mu(U\setminus E)=\mu(U)-\mu(E)\le\epsilon$ so we may take a bound $\mu(V\setminus E)\le \epsilon$. Similarly, from $K\subset V$ we get $\mu(E\setminus V)\le\mu(E\setminus K)$ while $\mu(E\setminus K)=\mu(E)-\mu(K)\le \epsilon$ by construction, hence getting $\mu(E\setminus V)\le \epsilon$. Combining these two together, we get

$$\mu(V\setminus E)+\mu(E\setminus V)=\mu(E\Delta V)\le 2\epsilon$$

as desired, so we have finite union of open intervals $A=V=\bigcup_{j=1}^n (a_j, b_j)$.

---

이 뒤에 Lebesgue measure의 invariant (ex : translation 등)과 상수배에 대해 다루고, 특히 Cantor set과 Lebesgue measure에 대해 깊게 다루는데, 이걸 교수님이 하실지 모르겠다..?

3.18.(수) 수업
이번 수업에서는 르벡 측도가 평행이동과 축소확대에 대해 상식적임을 간단히 확인하고, 가측 함수를 construct하기 위한 기본적인 선수지식을 확인한다. 특히, 곱측도를 정의하기 위해 가측공간의 곱을 정의하고, 여기서 좋은 성질들이 성립함을 확인하여 임의의 가측공간에서 $\mathbb{R}$ 혹은 $\mathbb{C}$로 가는 함수의 가측성을 정의하여 르벡 적분을 위한 발판을 마련한다.

**Theorem 1.21.** If $E\in\mathcal{L}$ then $E+s\in\mathcal{L}$ and $rE\in\mathcal{L}$ for all $s, r\in\mathbb{R}$. Moreover, $m(E+s)=m(E)$ and $m(rE)=|r|m(E)$.

**proof.** We start from the premeasure of the Lebesgue measure. On the algebra $\mathcal{A}$, the collection of finite disjoint union of h-intervals on $\mathbb{R}$ extends to the exterior measure associated with $F(x)=x$. We have seen that the exterior measure of a set is an infimum of the 'length' of open intervals covering the set and it is obvious that 'length' preserves translations and dilations. Since $m$ is a restriction of the exterior measure to $\mathcal{L}$ which is unique (since the premeasure on $X=\mathbb{R}$ is $\sigma$-finite), $m_s(E)=m(E+s)$ agree $m$ on $\mathcal{L}$ hence $m_s=m$. And it follows that $m(rE)=|r|m(E)$.

주 : 내 생각대로 써봤는데, Gemini를 활용한 검토 결과 보완해야 할 점이 많다. 먼저 $E+s$와 $rE$가 모두 가측이라는 것을 확인해야 했는데, 이 부분을 명확히 확인하지 않았으며, 사실은 암시적으로라도 언급하지 못했다. 가측이라는 것을 확실히 해야되는데, 이건 가측집합이 Borel set과 null set만큼 차이난다는 사실로부터 증명하는게 가장 좋아보인다. 다음으로 $m(E+s)=m(E), m(rE)=|r|m(E)$를 보이는 과정도 부족한데, 역시 Borel set과 null set에서 먼저 확인하고 일반적은 가측집합에 대해 성립하는 것을 보이는게 표준적인 증명인 것 같다.

**올바른 proof.** Since the collection of open intervals is invariant under translations and dilations, the same is true for $\mathcal{B}_\mathbb{R}$ (주 : Borel algebra는 collection of open sets, 혹은 collection of open intervals으로 generated인데 그 collection 자체가 translation / dilation invariant이니 그것으로 generated인 $\sigma$-algebra 역시 같은 변환에 대해 invariant이다). For $E\in\mathcal{B}_\mathbb{R}$, define $m_s(E)=m(E+s)$ and $m^r(E)=m(rE)$. Then $m_s$ and $m^r$ are indeed measures and clearly agree with $m$ and $|r|m$ on finite disjoint unions of h-intervals, hence on $\mathcal{B}_\mathbb{R}$ by **Theorem 1.14.**

주 : $m_s$와 $m^r$은 각각 $m$ 그리고 $|r|m$과 $\mathcal{A}=\{\text{finite disjoint unions of h-intervals}\}$에서 완벽히 일치한다. 그러면 $\sigma$-finite인 premeasure로 확장되는 외측도와 측도의 유일성(**Theorem 1.14.**)에 의하여 $\mathcal{B}_\mathbb{R}$에서 $m_s$와 $m^r$은 각각 $m$ 그리고 $|r|m$과 일치하는데, 이는 $\sigma$-finite인 하나의 premeasure on $\mathcal{A}$가 확장되어 얻어지는 외측도와 측도가 유일하다는게 정확히 **Theorem 1.14**에서 하는 이야기이기 때문이다.
주에 대한 주 : 여기서 $m((a, b))=m((a, b])=b-a$인데, Lebesgue measurable sets construction에서 h-intervals $m((a, b])=b-a$이고, $(a, b)=\bigcup_{j=0}^\infty (x_j, x_{j+1}]$ where $x_j=b-(b-a)/n$이므로 측도의 성질에 의해(continuity from below) $m((a, b))=b-a$이다. 따라서 $\mathcal{A}$에서 translation, dilation invariant이면 $\mathcal{A}$에 의해 만들어지는 $\mathcal{B}_\mathbb{R}$에서도 translation, dilation invariant이다.
주2 : $m_s$와 $m^r$은 실제로 측도인데, 공집합을 0으로 보냄은 명백하고 translation / dilation에 의한 가산합집합에 대해서도 disjoint additivity가 성립하기 때문이다. **Theorem 1.14**를 적용할 때는 측도끼리만 서로 비교할 수 있다.

---

다시 정리하면, $r\ne 0$인 경우 ($r=0$인 경우는 추후 보일 null set construction으로 처리된다)
- 보렐 대수는 finite disjoint union of open intervals / h-intervals로 generated인 가장 작은 $\sigma$-algebra인데, finite disjoint union of open intervals / h-intervals가 translation and dilation invariant이므로 보렐 대수 역시 translation and dilation invariant이다.
- 그런데 이건 어디까지나 집합으로서의 측면이고, 이제 문제는 보렐 대수 위에서 $m_s=m$ 그리고 $m^r=|r|m$이 성립하는지를 판단하는 것이다.
- 이를 확인하기 위하여, 먼저 대수 $\mathcal{A}=\{\text{finite disjoint union of h-intervals}\}$에서 $m_s=m$ 그리고 $m^r=|r|m$이 성립함을 확인하는데, 이건 간단하다.
- 그러면 $m_s, m^r$은 $m, |r|m$과 $\mathcal{A}$위에서 완전히 일치하고, 이들의 보렐 대수로의 extension 역시 translation / dilation이 bijection이므로 가산가법성을 만족하므로 측도이다. $\sigma$-finite인 premeasure으로 얻어지는 측도의 유일성에 의하여(**Thoerem 1.14.**) 보렐 대수 위에서도 $m_s=m$ 그리고 $m^r=|r|m$이 성립한다.

---

$\mathcal{B}_\mathbb{R}$에서 $m_s=m$ 그리고 $m^r=|r|m$이 성립함을 보인 뒤에는 임의의 null set에 대해서도 같은 결과가 성립함을 보이면 증명이 끝난다. Lebesgue measure의 completeness에 의하여 모든 null set은 Lebesgue measurable이고, 따라서 그 null set을 포함하는 적당한 null set in Borel $\sigma$-algebra를 생각할 수 있다. 그러면 당연히 null set collection 위에서도 $m_s=m$ 그리고 $m^r=|r|m$이 성립한다.

It follows that $\mathcal{L}$ is preserved by translation and dilations and that $m(E+s)=m(E)$ and $m(rE)=|r|m(E)$ for all $E\in\mathcal{L}$.

Key idea : Lebesgue measure $m$은 interval의 자연스러운 길이로 정의된 premeasure를 확장해서 얻을 수 있는 유일한 측도이기 때문에, interval에서 invariant이면 Lebesgue measurable sets에서도 invariant라는게 가장 핵심적인 아이디어다.

- 시험 준비할 때는 이 후에 언급되는 Cantor set, Cantor-Lebesgue function에 대해서도 공부해야 할 것 같다. 시험 문제로 내기 딱 좋지 않나...
- 기타 추천 문제 : p.24 4, 5 / p.27 8, 11 / p.32 18, 20 / p.39 30, 31

# Chapter 2. Integration
Given a measure space $(X, \mathcal{M}, \mu)$ and a measurable set $E\in\mathcal{M}$, it is natural to define

$$\int \chi_E(x)d\mu(x)=\mu(E)$$

where $\chi_E(x)$ is a characteristic function of $E$. More generally, we want to define an integral $\int fd\mu$ for "measurable" functions. Then, how should measurable functions be defined? Note that for a function $f:X\to Y$, the inverse image $f^{-1} : P(Y)\to P(X)$ preserves good properties, such as unions, intersections and complements. This leads to  that if $\mathcal{N}$ is a $\sigma$-algebra on $Y$ then $\mathcal{M}=\{f^{-1}(E) : E\in\mathcal{N}\}$ is also a $\sigma$-algebra on $X$.

주 : 역상이 합집합, 교집합 그리고 차집합을 보존하므로 $\mathcal{M}$은 차집합에 대해 닫혀있고, 가산합집합에 대해서도 닫혀있다. 따라서 $\mathcal{M}$은 $\sigma$-algebra이다.

In most cases, we let $X$ be the general measurable space and $Y$ be $\mathbb{R}$ or $\mathbb{C}$. If $Y=\mathbb{R}$, there is nothing to worry about. But if$Y=\mathbb{C}$, we face the problem of defining measure on $\mathbb{C}$. First, we endow a topology on $\mathbb{C}$, then define the Borel $\sigma$-algebra on $\mathbb{C}$ and construct a Lebesgue measure on $\mathbb{C}$. To do this, we introduce a concept of product $\sigma$-algebra and product measure (여기서 우리는 다시 Folland, Section 1.2로 간다).

**Definition.** Let $\{X_\alpha\}_{\alpha\in A}$ be an indexed collection of nonempty sets, $X=\prod_{\alpha\in A} X_\alpha$ and $\pi_\alpha : X\to X_\alpha$ be the coordinate projections. If $\mathcal{M}_\alpha$ is a $\sigma$-algebra on $X_\alpha$ for each $\alpha$, the **product $\sigma$-algebra** on $X$ is the $\sigma$-algebra generated by

$$\{\pi_\alpha^{-1}(E_\alpha) : E_\alpha\in\mathcal{M}_\alpha, \alpha\in A\}$$

We denote this $\sigma$-algebra by $\bigotimes_{\alpha\in A}\mathcal{M}_\alpha$. If $A=\{1, \cdots, n\}$ we also write $\bigotimes_1^n \mathcal{M}_j$ or $\mathcal{M}_1\otimes\cdots\otimes \mathcal{M}_n$.

---

주 : Product $\sigma$-algebra를 정의하기 전, 교수님은 product metric에 대해 설명하였는데, 그 정의는 다음과 같다. 이건 **Proposition 1.5**에서 나온다.

**Definition.** Let $(X_1, \rho_1)$ and $(X_2, \rho_2)$ be metric spaces. The product metric on $X_1\times X_2$ is defined by

$$\rho((x_1, x_2), (y_1, y_2))=\max\{\rho_1(x_1, y_1), \rho_2(x_2, y_2)\}$$

이렇게 정의한 product metric을 이용하여 $\mathbb{C}\simeq \mathbb{R}\times\mathbb{R}$에 norm과 distance를 주고, 그렇게 얻은 $\mathbb{C}$위의 open sets들로 생성되는 가장 작은 $\sigma$-algeb-algebra를 Borel $\sigma$-algebra on $\mathbb{C}$라고 하고 $\mathcal{B}_\mathbb{C}$로 쓴다. 비슷하게, $\mathbb{R}^n$위의 Borel $\sigma$-algebra $\mathcal{B}_{\mathbb{R}^n}$을 얻는다.

---

이후 Section 1.2로 돌아가 product $\sigma$-algebra에 대한 명제를 쭉 증명한다. 이때 $E\subset \mathcal{M}(F)$이면 $\mathcal{M}(E)\subset\mathcal{M}(F)$이라는 보조정리가 중요하게 사용된다.

**Proposition 1.3.** If $A$ is countable, then $\bigotimes_{\alpha\in A}\mathcal{M}_\alpha$ is the $\sigma$-algebra generated by $K=\{\prod_{\alpha\in A}  E_\alpha : E_\alpha\in \mathcal{M}_\alpha \}$.

주 : 이 명제에 따르면, $\mathbb{R}^2$을 생성하는 product $\sigma$-algebra는 rectangles으로 만들어진다.

**proof.** 정의에서 언급된  $\bigotimes_{\alpha\in A}\mathcal{M}_\alpha$를 생성하는 집합과 주어진 명제를 와 잘 비교하면 된다.

First, take $\prod_{\alpha\in A} E_\alpha\in K$ then we have $\prod_{\alpha\in A} E_\alpha=\bigcap_{\alpha\in A} \pi_\alpha^{-1} (E_\alpha)$ so $K\subset\bigotimes_{\alpha\in A}\mathcal{M}_\alpha$ hence $\mathcal{M}(K)\subset\bigotimes_{\alpha\in A}\mathcal{M}_\alpha$. For the converse, take one element $\pi_\alpha^{-1}(E_\alpha)$ in the generating set then $\pi_\alpha^{-1}(E_\alpha)=\prod_{a\in A} E_a$ where $E_a=E_\alpha$ for $a=\alpha$ and $E_a=X_\beta$ for $\beta\in A$ otherwise, hence $\{\pi_\alpha^{-1}(E_\alpha) : E_\alpha\in \mathcal{M}_\alpha\}\subset \mathcal{M}(K)$, concluding $\bigotimes_{\alpha\in A}\mathcal{M}_\alpha\subset\mathcal{M}(K)$, concluding the proof.

주 : 증명 과정에서 $\prod_{\alpha\in A}E_\alpha=\bigcap_{\alpha\in A}\pi_\alpha^{-1}(E_\alpha)$로 쓸 때, $A$가 countable이 아니라면 $K$의 원소가 product $\sigma$-algebra $\bigotimes_{\alpha\in A}\mathcal{M}_\alpha$에 포함됨을 보일 수 없다 ($\sigma$-algebra가 닫혀있는 대상은 countable union이지, uncountable에 대해서는 이야기 할 수 없다). $A$가 countable일 것임을 요구하는 지점은 바로 이곳. 전체적으로, '해야할 일을 하면' 되는 증명이다.

**Proposition 1.4.** Suppose that $\mathcal{M}_\alpha$ is generated by $\mathcal{E}_\alpha$ for $\alpha\in A$. Then $\bigotimes_{\alpha\in A}\mathcal{M}_\alpha$ is generated by $F_1=\{\pi_\alpha^{-1}(E_\alpha) : E_\alpha\in\mathcal{E}_\alpha, \alpha\in A\}$. If $A$ is countable and $X_\alpha\in\mathcal{E}_\alpha$ for all $\alpha$, $\bigotimes_{\alpha\in A}\mathcal{M}_\alpha$ is generated by $F_2=\{\prod_{\alpha\in A} E_\alpha : E_\alpha\in\mathcal{E}_\alpha\}$.

주 : 왜 $F_2$가 $\bigotimes_{\alpha\in A}\mathcal{M}_\alpha$를 generate함을 보일 때는 $X_\alpha\in\mathcal{E}_\alpha$ 조건이 필요한건가?

**proof.** First, from $F_1\subset\bigotimes_{\alpha\in A}\mathcal{M}_\alpha$ we have $\mathcal{M}(F_1)\subset\bigotimes_{\alpha\in A}\mathcal{M}_\alpha$. For the converse, it suffices to show that $\pi_\alpha^{-1}(E_\alpha)\in\mathcal{M}(F_1)$ for any $E_\alpha\in\mathcal{M}_\alpha$ by the property of the $\sigma$-algebra. Consider a collection $C_\alpha=\{E\subset X_\alpha : \pi_\alpha^{-1}(E)\in\mathcal{M}(F_1)\}$. If $E\in C_\alpha$ then $E^c\in C_\alpha$ since preimage preserves the complements and $\mathcal{M}(F_1)$ is a $\sigma$-algebra. Similarly, $C_\alpha$ is closed under the countable unions hence $C_\alpha$ is a $\sigma$-algebra.

주 : $\pi_\alpha : X\to X_\alpha$에 대해, $\pi_\alpha^{-1}(E_\alpha)$는 $\alpha\in A$번째 coordinate에서만 $E_\alpha$이고 나머지 $\beta\in A$에서는 $X_\beta$가 되는 $X$의 부분집합이다. 이제 그 여집합 $(\pi_\alpha^{-1}(E_\alpha))^C$를 생각하면, 똑같이 $\alpha\in A$번째 coordinate에서만 $E_\alpha^C$이고 나머지 coordinate $\beta\in A$에서는 $X_\beta$가 되는 $X$의 부분집합이어야 한다 (여집합이 되기 위해서는 $x\not\in\pi_\alpha^{-1}(E_\alpha)$이기만 하면 된다. 이건 정확히 이 조건을 만족한다). 따라서 $C_\alpha$가 여집합에 대해 닫혀있고, 비슷하게 가산합집합에 대해서도 닫혀있음을 보일 수 있다 (for fixed $\alpha\in A$). 그러면 $C_\alpha$가 $\sigma$-algebra임은 명백하다.

Since $C_\alpha$ contains $\mathcal{E}_\alpha$ (we can easily check) and hence $\mathcal{M}_\alpha$ - which is generated by $\mathcal{E}_\alpha$ - we have for any $E_\alpha\in\mathcal{M}_\alpha, \pi_\alpha^{-1}(E_\alpha)\in\mathcal{M}(F_1)$ by the definition. Hence $\bigotimes_{\alpha\in A}\mathcal{M}_\alpha\subset \mathcal{M}(F_1)$ and this proves the first assertion.

Now for the second one, if $X_\alpha\in \mathcal{E}_\alpha$ then $F_1\subset F_2$ so $\bigotimes_{\alpha\in A}\mathcal{M}_\alpha\subset\mathcal{M}(F_1)\subset\mathcal{M}(F_2)$ immediately follows. For the converse, take $\prod_{\alpha\in A}E_\alpha$ where $E_\alpha\in\mathcal{E}_\alpha$ then by **Proposition 1.3**, $\prod_{\alpha\in A}E_\alpha\in\bigotimes_{\alpha\in A}\mathcal{M}_\alpha$ so $\mathcal{M}(F_2)\subset\bigotimes_{\alpha\in A}\mathcal{M}_\alpha$, concluding the proof.

**Proposition 1.5.** Let $X_1, \cdots, X_n$ be metric spaces and let $X=\prod_1^n X_j$, equipped with the product metric. Then $\bigotimes_1^n \mathcal{B}_{X_j}\subset \mathcal{B}_X$. If the $X_j$'s are separable, then we get the equality.

주 : metric space에서 open sets을 잘 정의하여, 그것으로 만든 가장 작은 $\sigma$-algebra $\mathcal{B}_{X_j}$에 대해 그것들의 product $\sigma$-algebra는, $X=\prod X_j$에 product metric을 주어 정의한 Borel $\sigma$-algebra $\mathcal{B}_X$에 포함된다는 정리이다. 사실, product metric이 이걸 만들기 위하여 정의된 느낌이다.

**proof.** By **Proposition 1.4**, $\bigotimes_1^n \mathcal{B}_{X_j}$ is generated by the sets $\pi_j^{-1}(U_j)$ where $U_j$ is open in $X_j$ for $j=1, \cdots, n$ (the first assertion). Since $\pi_j^{-1}(U_j)$ are the open sets in $X$ by the definition of product topology, we get that $\bigotimes_1^n \mathcal{B}_{X_j}\subset \mathcal{B}_X$.

주 : 두 번째 명제, 즉 각 $X_j$가 separable이면 $\bigotimes_1^n \mathcal{B}_{X_j}=\mathcal{B}_X$라는 것은 그냥 받아들이기로 하자. 이건 지금까지의 명제들과는 결이 다르고, 다음 따름정리를 얻기 위해서 나와있다고 생각한다.

**Corollary 1.6.** $\mathcal{B}_{\mathbb{R}^n}=\bigotimes_1^n \mathcal{B}_\mathbb{R}$.

### 2.1 Measurable Functions
**Definition.** If $(X, \mathcal{M})$ and $(Y, \mathcal{N})$ are measurable spaces, a mapping $f : X\to Y$ is called $(\mathcal{M}, \mathcal{N})$**-measurable** or just **measurable** if $f^{-1}(E)\in\mathcal{M}$ for all $E\in\mathcal{N}$.

It is obvious that the composition of measurable mappings is measurable. That is, if $f : X\to Y$ is $(\mathcal{M}, \mathcal{N})$-measurable and $g : Y\to Z$ is $(\mathcal{N}, \mathcal{O})$-measurable then $g\circ f : X\to Z$ is $(\mathcal{M}, \mathcal{O})$-measurable.

주 : 가측함수의 합성이 가측임은 제일 간단하고 당연한 명제다. 그냥 그대로 따라쓰면 나온다.

**Proposition 2.1.** If $\mathcal{N}$ is generated by $\mathcal{E}$, then $f : X\to Y$ is $(\mathcal{M}, \mathcal{N})$-measurable if and only if $f^{-1}(E)\in\mathcal{M}$ for all $E\in\mathcal{E}$.

**proof.** Suppose $f^{-1}(E)\in\mathcal{M}$ for all $E\in\mathcal{E}$ then since $\mathcal{M}$ is a $\sigma$-algebra and the fact that $f^{-1}$ preserves complements and unions, $f$ is $(\mathcal{M}, \mathcal{N})$-measurable. The converse is trivial.

**Corollary 2.2.** If $X$ and $Y$ are metric (or generally, topological) spaces then every continuous $f:X\to Y$ is $(\mathcal{B}_X, \mathcal{B}_Y)$-measurable.

**proof.** $f$ is continuous if and only if every open set in $Y$ has open preimage in $X$. Since the collection of every open set generates $\mathcal{B}_Y$, simply apply the previous proposition then we are done.

주 : Open sets을 가지고 이야기하기 때문에 $X, Y$에 정의되는 $\sigma$-algebra는 Borel이 되어야 한다.

**Definition.** If $(X, \mathcal{M})$ is a measurble space, a real or complex valued function $f$ on $X$ will be called $\mathcal{M}$**-measurable**, or just **measurable** if it is $(\mathcal{M}, \mathcal{B}_\mathbb{R})$ or $(\mathcal{M}, \mathcal{B}_\mathbb{C})$ measurable. In particular, $f :\mathbb{R}\to\mathbb{C}$ is **Lebesgue** (respectively, **Borel**) **measurable** if it is $(\mathcal{L}, \mathcal{B}_\mathbb{C})$ (respectively, $(\mathcal{B}_\mathbb{R}, \mathcal{B}_\mathbb{C})$) measurable ; likewise for $f:\mathbb{R}\to\mathbb{R}$.

Note. If $f, g:\mathbb{R}\to\mathbb{R}$ are Lebesgue measurable, it does not follow that $f\circ g$ is Lebesgue measurable, even if $g$ is assumed continuous.

주 : $f, g$가 Lebesgue measurable이라는건 $(\mathcal{L}, \mathcal{B}_\mathbb{R})$-measurable이라는 것. 만약 $E\in\mathcal{B}_\mathbb{R}$에 대해 $f^{-1}(E)\not\in\mathcal{B}_\mathbb{R}$이라면 $f\circ g$가 Lebesgue measurable이 아니다. 만약 $f$가 continuous라면? 그러면 $f\circ g$는 Lebesgue measurable이다.

**Proposition 2.3.** If $(X, \mathcal{M})$ is a measurable space and $f:X\to\mathbb{R}$, the followings are equivalent.
- $f$ is $\mathcal{M}$-measurable.
- $f^{-1}((a, \infty))\in\mathcal{M}$ for all $a\in\mathbb{R}$.
- $f^{-1}([a, \infty))\in\mathcal{M}$ for all $a\in\mathbb{R}$.
- $f^{-1}((-\infty, a))\in\mathcal{M}$ for all $a\in\mathbb{R}$.
- $f^{-1}((-\infty, a])\in\mathcal{M}$ for all $a\in\mathbb{R}$.

**proof.** Note that $\{(a, \infty) : a\in \mathbb{R}\}, \{[a, \infty) : a\in \mathbb{R}\}, \{(-\infty, a) : a\in \mathbb{R}\}, \{(-\infty, a] : a\in \mathbb{R}\}$ each generates $\mathcal{B}_\mathbb{R}$, from **Proposition 1.2.** at the Section 1.2.

주 : 간단히 $(a, \infty), (b, \infty)$ for $a<b$와 같은 open ray를 생각하자. $(b, \infty)$의 여집합 $(-\infty, b]$과 $(a, \infty)$의 교집합 $(a, b]$는 $(-\infty, a]$와 $(b, \infty)$의 합집합의 교집합으로 주어지므로 open rays만 가지고 h-intervals를 만들 수 있다. 이제 h-intervals으로 Borel $\sigma$-algebra를 만들 수 있음은 명백하고, 따라서 위에 언급한 open / closed rays의 collection은 Borel $\sigma$-algebra를 생성한다.

Then by **Proposition 2.1**, the proposition is proved.

**Definition.** If $(X, \mathcal{M})$ is a measurable space, $f$ is a function on $X$, and $E\in\mathcal{M}$, we say that $f$ is **measurable on** $E$ if $f^{-1}(B)\cap E\in\mathcal{M}$ for all Borel sets $B$. Equivalently, a restriction $f|_E$ is $\mathcal{M}_E$-measurable where $\mathcal{M}_E=\{F\cap E : F\in\mathcal{M}\}$.

**Definition.** Given a set $X$, if $\{(Y_\alpha, \mathcal{N}_\alpha)\}_{\alpha\in A}$ is a family of measurable spaces and $f_\alpha:X\to Y_\alpha$ is a map for each $\alpha\in A$, there is a unique smallest $\sigma$-algebra on $X$ with respect to which the $f_\alpha$'s are all measurable, namely, the $\sigma$-algebra generated by the sets $f_\alpha^{-1}(E_\alpha)$ with $E_\alpha\in\mathcal{N}_\alpha$ and $\alpha\in A$. It is called the $\sigma$-algebra generated by $\{f_\alpha\}_{\alpha\in A}$. In particular, if $X=\prod_{\alpha\in A}Y_\alpha$, we see that the product $\sigma$-algera on $X$ is the $\sigma$-algebra generated by the coordinate maps $\pi_\alpha : X\to Y_\alpha$ (정말 그 정의 그대로다).

**Proposition 2.4.** Let $(X, \mathcal{M})$ and $(Y_\alpha, \mathcal{N}_\alpha)$ for $\alpha\in A$ be measurable spaces, $Y=\prod_{\alpha\in A}Y_\alpha$, $\mathcal{N}=\bigotimes\mathcal{N}_\alpha$ and $\pi_\alpha : Y\to Y_\alpha$ the coordinate maps. Then $f:X\to Y$ is $(\mathcal{M}, \mathcal{N})$-measurable iff $f_\alpha=\pi_\alpha\circ f$ is $(\mathcal{M}, \mathcal{N}_\alpha)$-measurable for all $\alpha$.

**proof.** We follow definitions. If $f$ is measurable, so is each $f_\alpha$ since the composition of measurable maps is measurable.

주 : $\pi_\alpha : Y\to Y_\alpha$는 $(\mathcal{N}, \mathcal{N}_\alpha)$-measurable인데, $Y$의 product measure $\mathcal{N}=\bigotimes_{\alpha\in A}\mathcal{N}_\alpha$로 정의된 이상 명백하다. 즉, $\mathcal{N}$을 generate하는 것이 $\pi_\alpha^{-1}(E_\alpha)$ for $E_\alpha\in \mathcal{N}_\alpha$의 collection인데, 이건 당연히 $\mathcal{N}$에 포함되기 때문에 증명 끝이다. 그러면 $f_\alpha$도 $(\mathcal{M}, \mathcal{N})$-measurable이다.

Conversely, if each $f_\alpha$ is measurable then for all $E_\alpha\in\mathcal{N}_\alpha$, $f^{-1}(\pi_\alpha^{-1}(E_\alpha))=f_\alpha^{-1}(E_\alpha)\in\mathcal{M}$ whence $f$ is measurable. Note that $\mathcal{N}$ is generated by $\{\pi_\alpha^{-1}(E_\alpha) : E_\alpha\in\mathcal{N}_\alpha, \alpha\in A\}$.

**Corollary 2.5.** A function $f:X\to \mathbb{C}$ is $\mathcal{M}$-measurable if and only if $\text{Re}f$ and $\text{Im}f$ are $\mathcal{M}$-measurable.

**proof.** Each coordinate function should be measurable by the previous proposition.
