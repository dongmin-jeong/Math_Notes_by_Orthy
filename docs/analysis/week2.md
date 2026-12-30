# Construction of the Measure (1)

## Chapter 1. Measures
In this chapter, we form the basic concepts of measure theory, develop a general procedure for constructing nontrivial examples of measures, and apply this procedure to construct measures on the real line.

Our goal is to construct a "Lesbegue measure" $\mu : \mathcal{M}\to [0, \infty]$ so that $\mu(A)$ represents a "length" of $A\in \mathcal{M}$.

### 1.1 Introduction
이 부분은 OT때 한 부분. 여기서 가장 중요한 부분은, 우리가 기대하는 "measure" function이 만족해야 할 다음 조건이 $\mathcal{M}=P(\mathbb{R})$에서는 불가능하다는 것이다. 이 조건은 다음과 같다.

For a measure function $\mu : \mathcal{M}\to[0, \infty]$, we expect $\mu$ satisfies following properties :
- $\mu(\bigcup_i E_i)=\sum_i \mu(E_i)$ where $E_1, E_2, \cdots$ is a finite or infinite sequence of disjoint sets
- If $E$ is congruent to $F$ (that is, if $E$ can be transformed into $F$ by translations, rotations and reflections), then $\mu(E)=\mu(F)$.
- $\mu(Q)=1$ where $Q\subset\mathbb{R}^n$ is the unit cube.

But we know, that these conditions are mutually inconsistent for $\mathcal{M}=P(\mathbb{R})$ (also for the power set of $\mathbb{R}^n$ with the similar argument). This will be shown at the following proposition.

**Proposition.** If we assume the axiom of choice, there does not exist a function $m:P(\mathbb{R})\to [0, \infty]$ satisfying the expected conditions above.

**proof.** We construct a "pathological" set (which is called the Vitali set) on $\mathbb{R}$. Suppose there exists a function $m$ satisfying the conditions above. Then we clearly have $A\subset B\Rightarrow m(A)\le m(B)$ from disjoint additivity. Now define an equivalence relation on $\mathbb{R}$ as :

$$x, y\in [0, 1]\;\text{and}\; x\sim y \;\text{if and only if}\; x-y\in\mathbb{Q}$$

One can easily check that the relation $\sim$ is actually an equivalence relation. Then the equivalence relation gives a natural partition of $[0, 1]$, denoted by

$$[0, 1]=\bigcup_\alpha E_\alpha$$

where each $E_\alpha$ is disjoint. Now from the axiom of choice, we may take $x_\alpha\in E_\alpha$ and then let $N=\{x_\alpha\}_\alpha$ and define $N_k$ to be $N_k=N+r_k$ where $\{r_k\}$ is an enumeration(나열) of all rationals in $[-1, 1]$. Clearly, each $N_k$ is disjoint and from the congruency, we have

$$m\left(\bigcup_k N_k\right)=\sum_k m(N_k)$$

But from construction, we have

$$[0, 1]\subseteq \bigcup_k N_k\subseteq [-1, 2]$$

Hence, $1\le \sum_k m(N_k)\le 3$ but this is impossible. Hence there is no such function $m$.

- 제대로 disjoint 성질을 활용하려면 처음에 $x, y\in [0, 1)$을 골라야 한다. 이때 (그리고 Folland 교재에서도 이렇게 정의되어 있다) unit cube는 $Q=\{(x_1, \cdots, x_n)\in\mathbb{R}^n : 0\le x_j<1, j=1, \cdots, n\}$으로 정의한다. 그러면 유리수의 enumeration도 $\mathbb{Q}\cap [-1, 1)$으로 들어가줘야 할 것 같다 (역시, Folland에서도 이렇게 정의되어 있다).

따라서 우리가 원하는 조건을 조금 완화해야 할 필요성을 알게 된다. 첫 번째로, countable disjoint set에 대한 조건을 finite disjoint로 완화하는 것을 고려해 볼 수 있지만, $n\ge 3$에서 똑같은 역설을 마주함을 알게 된다 (이것을 Banach-Tarski paradox라고 한다). 결국 $\mathbb{R}$의 모든 부분집합에 "measure"를 정의하려는 시도가 너무 커다란 바람임을 알게 되고, 실수의 몇몇 "병리적" 부분집합을 제외한 잘 다룰 수 있는 집합에 대해서 measure를 정의하게 된다.

### 1.2 $\sigma$-Algebras
3.9.(월)
**Definition.** Let $X\ne\emptyset$. An **algebra** of sets on $X$ is a nonempty collection $\mathcal{A}$ of subsets of $X$ that is closed under finite unions and complements. A **$\sigma$-algebra** is an algebra that is closed under countable unions and complements.

**Facts.**
(1) Algebra is closed under finite intersections - $\bigcap_j E_j=(\bigcup _j E_j^C)^C$이므로 명백하다. Respectively, $\sigma$-algebra is closed under countable intersections.
(2) If $\mathcal{A}$ is an algebra of $X$ then $\emptyset, X\in \mathcal{A}$ - if $E\in\mathcal{A}$ then $E^C\in\mathcal{A}$ so from the closedness we have $E\cap E^C=\emptyset, E\cup E^C=X\in \mathcal{A}$.
(3) The intersection of any family of $\sigma$-algebras of $X$ is again a $\sigma$-algebra of $X$ - 명백하다.

**Example.** If $X$ is uncountable, then

$$\mathcal{A}=\{E\subset X : E\text{ is countable or }E^C\text{ is countable}\}$$

is a $\sigma$-algebra, called the $\sigma$-algebra of countable or co-countable sets.

주 : $\mathcal{A}$가 실제로 $\sigma$-algebra임은 어렵지 않게 보일 수 있다. $E$가 가산이면 그 complement $E^C$에 대해 $(E^C)^C=E$가 가산이므로 $E^C\in\mathcal{A}$이고, 반대의 경우도 마찬가지이므로 complement에 대한 닫힘은 명백하다. 다음으로 가산합집합에 대한 닫힘은 각 $\{E_i\}$가 모두 가산이면 가산합집합도 가산이므로 끝, 가산이 아닌 $E_k$가 있다면 $(\bigcup E_i)^C=\bigcap E_i^C\subset E_k^C$이므로 가산합집합이 co-countable이고 따라서 $\mathcal{A}$의 원소이니 끝. 즉, $\mathcal{A}$는 complement와 가산합집합에 닫혀있으므로 $\sigma$-algebra이다.

이 $\sigma$-algebra의 원소는 정확히 두 집합 : countable / co-countable이다. 여기에는 아주 자연스러운 measure

$$\mu(E)=\begin{cases} 0 & \text{if}\;E\;\text{is countable}\\
1 & \text{if }E\text{ is co-countable}\end{cases}$$

가 있고 (실제로 measure이다 : Disjoint additivity에서 적어도 하나의 $E_i$가 co-countable인 경우만 고려하면 되는데, 만약 두 개 있다고 가정하면 disjoint assumption에서 모순이어서 co-countable인 집합은 하나밖에 없음을 알 수 있다), $\sigma$-algebra of countable or co-countable sets은 Borel algebra나 Lesbegue algebra에 비해 굉장히 작은 $\sigma$-algebra이다. 즉, 이 $\sigma$-algebra는 measure theory에서 minimal example로 자주 활용된다.

**Definition.** Let $X$ be a set and $E\subseteq P(X)$. The $\sigma$-algebra generated by $E$, denoted by $\mathcal{M}(E)$ is the smallest $\sigma$-algebra containing $E$, that is, the intersection of all $\sigma$-algebras containing $E$. Since there is at least one such $\sigma$-algebra, which is $P(X)$ and from (3) of **Facts**, the definition is well defined.

**Lemma 1.** If $E\subset \mathcal{M}(F)$ then $\mathcal{M}(E)\subset\mathcal{M}(F)$.

**proof.** $\mathcal{M}(F)$ is a $\sigma$-algebra containing $E$, hence contains $\mathcal{M}(E)$ by definition.

주 : $E$는 family of subsets of $X$이다. 이 집합족 $E$에 의해 생성되는 가장 작은 $\sigma$-algebra가 바로 $\mathcal{M}(E)$이다. $E\subset\mathcal{M}(E)$라고 쓰는건 무척 자연스럽다.

If $X$ is any metric space, or more generally any topological space, the $\sigma$-algebra generated by the family of open sets in $X$ is called the **Borel $\sigma$-algebra** on $X$ and is denoted by $\mathcal{B}_X$. Its members are called **Borel sets**.

Note : There is a standard terminology for the levels in the hierachy of the Borel sets. A countable intersection of open sets is called a $G_\delta$ set ; a countable union of closed sets is called an $F_\sigma$ set : a countable union of $G_\delta$ sets is called a $G_{\delta\sigma}$ set ; a countable intersection of $F_\sigma$ sets is called an $F_{\sigma\delta}$ set (굳이 알 필요 있나 싶긴하다).

**Proposition.** $\mathcal{B}_\mathbb{R}$ is generated by each of the following :
- the open intervals $E_1=\{(a, b) : a<b\}$
- the closed intervals $E_2$
- the half-open intervals $E_3=\{(a, b] : a<b\}$ or $E_4=\{[a, b) : a<b\}$
- the open rays $E_5$ or $E_6$
- the closed rays $E_7$ or $E_8$ (rays는 $\infty$ 방향, $-\infty$ 방향 총 2개다)
 
**proof.** The elements of $E_j$ for $j\ne 3, 4$ are open or closed, and the elements of $E_3$ and $E_4$ are $G_\delta$ sets. All of these are Borel sets, so by **Lemma 1.**, $E_j\subset \mathcal{B}_\mathbb{R}$ hence $\mathcal{M}(E_j)\subset \mathcal{B}_\mathbb{R}$. This proves one direction. For the other direction, note that every open set in $\mathbb{R}$ is a countable union of open intervals. For the family of open sets, $F$, $\mathcal{B}_\mathbb{R}=\mathcal{M}(F)$ and since $F\subset \mathcal{M}(E_1)$ we get that $\mathcal{B}_\mathbb{R}\subset \mathcal{M}(E_1)$. Since all open intervals lie in $\mathcal{M}(E_j)$ for $j\ge 2$, $\mathcal{M}(E_1)\subset\mathcal{M}(E_j)$ by the lemma for $j\ge 2$ hence we get the desired result.

주 : $\mathcal{M}(E_j)$ 안에 $(a, b)$가 있도록 가산합집합을 잘 조절해 줄 수 있다. construction은 canonical.
주2 : Folland 교재에는 여기까지 다룬 이후 product $\sigma$-algebra와 elementary family of $X$에 대해 다루는데, 교수님은 이 설명은 제외하셨다 $\to$ 나중에 나오게 된다. [해석학 1, 5주차](week5.md) 참고.

### 1.3 Measures
**Definition.** Let $X$ be a set equipped with a $\sigma$-algebra $\mathcal{M}$. A **measure** on $\mathcal{M}$ is a function $\mu : \mathcal{M}\to [0, \infty]$ such that

- $\mu(\emptyset)=0$
- if $\{E_j\}_{j=1, \cdots}$ is a sequence of disjoint sets in $\mathcal{M}$, then $\mu(\bigcup_j E_j)=\sum_j \mu(E_j)$.

주 : 이 조건을 만족하는 'measure'는 당연히 유일하지 않다. 예를 들어 $\mu(E)=0$ for all $E\in\mathcal{M}$ 역시 measure의 조건을 만족한다. 그렇지만 당연히, 우리가 이걸 원하는건 아니다.

**Definitions.** If $X$ is a set with a $\sigma$-algebra $\mathcal{M}$, $(X, \mathcal{M})$ is called a **measurable space** and the sets in $\mathcal{M}$ is called **measurale sets**. If $\mu$ is a measure on $(X, \mathcal{M})$ then $(X, \mathcal{M}, \mu)$ is called a **measure space**.

주 : 우리의 관심은 주로 $X=\mathbb{R}$ 그리고 $\mathcal{M}=\mathcal{B}_\mathbb{R}$인 상황에 있다. 이때 measure $\mu$를 Borel measure라고 한다.
주2 : Folland 교재에서는 finite, $\sigma$-finite, semifinite measure에 대해서도 정의하고 다루는데 - 역시 교수님은 건너뛰셨다. 특히 대부분의 measure는 $\sigma$-finite인데, 이건 대개 다루기 쉽다고 한다. 정확히는, $X=\bigcup_j E_j$에 대해 $E_j\in\mathcal{M}$이고 $\mu(E_j)<\infty$인 measure $\mu$를 $\sigma$-finite measure라고 한다. non-$\sigma$-finite measure는 여러 문제를 해결하는데 있어 pathological examples를 construct하는데 중요하게 사용된다고 한다.

The basic properties of measures are summarized in the following theorem.

**Theorem 1.8.** Let $(X, \mathcal{M}, \mu)$ be a measure space.
- If $E, F\in\mathcal{M}$ and $E\subset F$  then $\mu(E)\le \mu(F)$ : Monotonicity
- If $\{E_j\}\subset \mathcal{M}$ then $\mu(\bigcup_j E_j)\le \sum_j \mu(E_j)$ : Subadditivity
- If $\{E_j\}_j\subset \mathcal{M}$ and $E_1\subset E_2\subset \cdots$, then $\mu(\bigcup_j E_j)=\lim_j \mu(E_j)$.
- If $\{E_j\}_j\subset \mathcal{M}$ and $E_1\supset E_2\supset \cdots$ and $\mu(E_1)<\infty$ then $\mu (\bigcap _j E_j)=\lim_j \mu(E_j)$.

주 : 마지막 명제에서 $\mu(E_1)<\infty$라는 안전장치가 필요하다. 간단히 $E_j=[j, \infty)$로 잡는다면 이 집합열 $\{E_j\}$은 조건을 만족하는데 $\bigcap_j E_j=\emptyset$이므로 LHS equals 0, RHS equals $\infty$이므로 명제가 성립하지 않는다.

**proof.** First, from the disjoint additivity, we have

$$F=E\cup (F\setminus E) \Rightarrow \mu(F)=\mu(E)+\mu(F\setminus E)$$

Then from the non-negativity, we have $\mu(F)\ge\mu(E)$.

Next, let $F_1=E_1$ and $F_k=E_k\setminus (\bigcup_{j=1}^{k-1} E_j)$ (주 : $F_i$들은 서로 disjoint이도록 잡는다) then

$$\bigcup_i^n F_i=\bigcup_j^n E_j$$

for all $n$ hence we get

$$\mu\left(\bigcup_j E_j\right)=\mu\left(\bigcup_i F_i\right)=\sum_i \mu(F_i)\le \sum_j \mu(E_j)$$

주 : 우리가 사용할 수 있는 성질은 measure의 정의, 그러니까 measure는 음이 아니고 서로소인 집합에 대해 합집합의 measure와 전체 measure의 합이 같다는 것밖에 없다. (c), (d)를 해결하려면 어떻게든 이 tools 안에 대상을 집어넣어야 한다.

Next, set $E_0=\emptyset$ then

$$\mu\left(\bigcup_{j=1}^\infty E_j\right)=\sum_{j=1}^\infty \mu(E_j\setminus E_{j-1})=\lim_{n\to\infty}\sum_{j=1}^n \mu(E_j\setminus E_{j-1})=\lim_{n\to \infty}\mu(E_n)$$

as desired.

Finally, let $F_k=E_1\setminus E_k$ for $k\ge 1$ then $F_1\subset F_2\subset F_3\subset\cdots$ and $\mu(F_k)+\mu(E_k)=\mu(E_1)$. Note we have

$$\bigcup_{j=1}^\infty F_j=\bigcup_j (E_1\cap E_j^C)=E_1\cap\left(\bigcup_j E_j^C\right)=E_1\setminus \left(\bigcap_j E_j\right)$$

From the former proposition, we have $\bigcup_{j=1}^\infty F_j=\lim_{j\to\infty}\mu(F_j)$ hence

$$\mu(E_1)=\lim_{j\to \infty}\mu(F_j)+\mu\left(\bigcap_{j=1}^\infty E_j\right)=\lim_{j\to\infty}[\mu(E_1)-\mu(E_j)]+\mu\left(\bigcap_{j=1}^\infty E_j\right)$$

Since $\mu(E_1)<\infty$, we get the desired result, concluding the theorem.

**Remark.** The condition $\mu(E_1)<\infty$ of the last proposition could be replaced by $\mu(E_n)<\infty$ for some $n$, as the first $n-1$ $E_j$ can be discarded from the sequence without affecting the intersection (주 : 일반성을 잃지 않고 $E_n=E'_1$인 새로운 sequence를 만들어 논증할 수 있다는 것이다).

**Definition.** If $(X, \mathcal{M}, \mu)$ is a measure space, a set $E\in\mathcal{M}$ such that $\mu(E)=0$ is called a **null** set. By subadditivity, any countable union of null sets is a null set. If a statement about points $x\in X$ is true except for $x$ in some null set, we say that it is true **almost everywhere** (or for short, a.e.).

Note that it is possible that for $E\in\mathcal{M}$ such that $\mu(E)=0$, we have $F\subset E$ where $F\notin \mathcal{M}$. However, if $F\in\mathcal{M}$, we must have $\mu(F)=0$ from monotonicity. A measure whose domain includes all subsets of null sets is called **complete**.

주 : 이 completeness라는게 생각보다 중요하다. null set의 부분집합의 measure가 0이 안된다는건... 절대 용납될 수 없다 (measure를 정의하는 이유가 적분의 올바른 정의를 달성하기 위함임을 고려하면 말이다). 우리가 원하는 '좋은' measure는 반드시 complete여야 한다.

Completeness can sometimes obviate annoying technical points, and it can always be achieved by enlarging the domain of $\mu$ as

**Theorem 1.9.** Suppose that $(X, \mathcal{M}, \mu)$ is a measure space. Let $\mathcal{N}=\{N\in\mathcal{M} : \mu(N)=0\}$ and $\overline{\mathcal{M}}=\{E\cup F : E\in \mathcal{M}\text{ and } F\subset N\text{ for some } N\in\mathcal{N}\}$. Then $\overline{\mathcal{M}}$ is a $\sigma$-algebra, and there is a unique extension $\overline{\mu}$ of $\mu$ to a complete measure on $\overline{\mathcal{M}}$.

주 : null set의 부분집합들만 포함시켜서 extension을 얻지 않는 이유는? 그렇게 하면 $\sigma$-algebra가 안되니까.

**proof.** Since $\mathcal{M}, \mathcal{N}$ are closed under countable unions, so is $\overline{\mathcal{M}}$.

We are left to show that $\overline{\mathcal{M}}$ is closed under completion. Take $E\in\mathcal{M}$ and $F\subset N_0\in\mathcal{N}$. We claim that $(E\cup F)^C=E^C\cap F^C\in\overline{\mathcal{M}}$. Here, we may assume that $E\cap N=\emptyset$ since otherwise we replace $F$ and $N$ by $F\setminus E$ and $N\setminus E$. Then $E\cup F=(E\cup N)\cap (N^C\cup F)$.

주 : 이건 그림을 상상해보면 된다. $E\cap N=\emptyset$이므로 그림을 잘 그려볼 수 있다.

So $(E\cup F)^C=(E\cup N)^C\cup (N^C\cup F)^C=(E\cup N)^C\cup (N\setminus F)$. But $(E\cup N)^C\in\mathcal{M}$ since $\mathcal{M}$ is $\sigma$-algebra and $N\setminus F\subset N\in\mathcal{N}$, we have $(E\cup F)^C\in\overline{\mathcal{M}}$, as desired.

Now we construct an extension $\overline{\mu}$ of $\mu$. If $E\cup F\in\overline{\mathcal{M}}$ as above, we set $\overline{\mu}(E\cup F)=\mu(E)$. This is well defined since if $E_1\cup F_1=E_2\cup F_2$ for $F_j\subset N_j\in\mathcal{N}$, $E_1\subset E_2\cup F_2$ so

$$\mu(E_1)\le \mu(E_2\cup F_2)\le \mu(E_2)+\mu(F_2)=\mu(E_2)$$

from subadditivity. Likewise, we get $\mu(E_1)\ge \mu(E_2)$. Then the well-defined measure $\overline{\mu}$ is a measure on $\overline{\mathcal{M}}$.

주 : disjoint additivity는 $(E_1\cup F_1)\cup (E_2\cup F_2)=(E_1\cup E_2)\cup (F_1\cup F_2)$이므로 well-defined임에서 정리된다. $\overline{\mu}(\emptyset)=0$는 당연하다. 따라서 $\overline{\mu}$는 indeed a measure on $\overline{\mathcal{M}}$.

In addition, $\overline{\mu}$ is the only measure on $\overline{\mathcal{M}}$ that extends $\mu$.

주 : 이제 $\mu$의 다른 extension on $\overline{\mathcal{M}}$, $\nu$가 있다고 가정해본 뒤 $\overline{\mu}=\nu$임을 보이면 된다. $E\in\mathcal{M}$에 대해 $F\subset N\in\mathcal{N}$을 $E\cap F=\emptyset$이도록 잡을 수 있고, 이때 $\nu(E\cup F)$가 어떻게 정의되어야 하느냐..? 만약 $\nu\ne \overline{\mu}$라면 $\nu (E\cup F)=\nu(E)+\nu(F)\ne \nu(E)$이므로 $\nu(F)\ne 0$인데, 이는 모순이다.

The measure $\overline{\mu}$ is called a **completion** of $\mu$ and $\overline{\mathcal{M}}$ is called a **completion** of $\mathcal{M}$.

**Definition.** Let $X$ be a set. If $\mathcal{A}\subset P(X)$ is an algebra, a function $\mu_0 : \mathcal{A}\to [0, \infty]$ is called a **premeasure** if

- $\mu_0(\emptyset)=0$
- if $\{A_i\}$ is a seq. of disjoint sets in $\mathcal{A}$ such that $\bigcup_i A_i\in\mathcal{A}$ then $\mu_0(\bigcup_i A_i)=\sum_i \mu_0(A_i)$.

주 : 우리는 구간 $(a, b]$의 길이, 혹은 'measure'가 $b-a$가 되어야 한다고 믿는다. 이러한 단순한 구간들의 모임은 $\sigma$-algebra만큼 복잡하지는 않은 simple algebra structure를 이룬다. premeasure는 이런 간단한 도형들의 'measure'를 수학적으로 선언하기 위해 고안된 개념이다. 특히, Caratheodory 정리에 의해 적당히 좋은 성질을 가진 premeasure는 unique measure로 extension 할 수 있는데, 이는 외측도(exterior measure)가 르벡 측도로 확장되는 과정을 암시한다.

**Proposition.** Consider sets of the form $(a, b], (a, \infty), \emptyset$ where $-\infty<a<b<\infty$. These sets are called h-intervals. Now define

$$\mathcal{A}=\{\text{finite disjoint unions of h-intervals}\}$$

Then $\mathcal{A}$ is an algebra.

주 : 이 내용은 Folland 교재에 **elementary family**라는 개념으로 소개되어 있다(check Folland, p.23 : Elementary family)

**proof.** Here we omit the proof.

Note we have proved that $\mathcal{B}_{\mathbb{R}}$ is generated by the h-intervals ($=E_4$). So, $\sigma$-algebra generated by $\mathcal{A}$ is the Borel algebra.

**Proposition.** Let $F:\mathbb{R}\to\mathbb{R}$ be increasing and right continuous. If $(a_i, b_i]$ for $i=1, \cdots, n$ are disjoint h-intervals, let

$$\mu_0\left(\bigcup_{i=1}^n (a_i, b_i]\right)=\sum_{i=1}^n F(b_i)-F(a_i)$$

and $\mu_0(\emptyset)=0$. Then $\mu_0$ is a premeasure on the algebra $\mathcal{A}$.

주 : 정확히는, 우리는 여기서 $F$가 identity이기를 원한다. 그러면 뭐가 나오냐...

---

3.11. (수) 수업

이번 수업에서의 큰 그림은
-  algebra에서 정의된 premeasure에 대해 '적당히' 좋은 함수 $F$가 있으면 h-interval의 finite union을 '좋은' 방법으로 나타낼 수 있음을 보이고,
- 다루기 쉬운 algebra에서의 premeasure라는 데이터를 이용해 outer measure를 '좋은' 형태의 동치인 정의로 확장한 뒤
- outer measure를 이용한 Caratheodory의 정의를 통해 가측집합(measurable set)을 정의하여 outer measure의 collection of measurable sets으로의 restriction이 measure임을 보이며
- 마지막으로 이 measure는 outer measure와 associated인 premeasure의 unique extension (up to something ; but indeed unique if the premeasure is $\sigma$-finite)임을 보이는 것이다.
진짜 일반적인 상황에서의 construction of measure인데, 결국 우리는 나중에 이 measure를 가지고 여러 적분을 하며 Radon-Nikodym theorem 등을 다룰 것이기 때문에, 이게 다 도움이 된다.

우리의 시작은 위에서 state한 proposition의 증명. 다시 정리하자면,
- $\sigma$-algebra보다 다루기 쉽고 더 rough한 algebra 위에서 '어느 정도' measure의 특성을 모방하는 premeasure를 정의하고
- 얘를 통해 outer measure $\mu^*$를 정의하는데
- 우리는 그 전에, Lesbegue measure에 대한 준비과정으로써 h-intervals의 finite disjoint union으로 만든 algebra인 $\mathcal{A}$에서 적당한 premeasure를 '좋은' 방식으로 정의할 수 있음을 보이는 것이다. 이게 바로 직전의 proposition에서 하고자 하는 내용.
이제 본격적으로 **Proposition**의 증명을 공부한다.

---

**proof.** We want to show that $\mu_0$ defined by

$$\mu_0\left(\bigcup_{i=1}^\infty (a_i, b_i]\right)=\sum_{i=1}^n F(b_i)-F(a_i)$$

with $\mu_0(\emptyset)=0$ is indeed a premeasure on the algebra $\mathcal{A}$ where $\mathcal{A}$ is

$$\mathcal{A}=\{\text{finite disjoint union of h-intervals}\}$$

주 : $\mathcal{A}$의 정의에 의해, $\mu_0$는 $\mathcal{A}$의 임의의 원소에 대해 정의되어 있다. 문제는, 이게 well defined냐는 것이다. well-defined임을 보이고 나면, premeasure임을 보이기 위해 countable union of disjoint elements of $\mathcal{A}$가 다시 $\mathcal{A}$의 원소라면 $\mu_0$ of countable union = countable sum of $\mu_0$임을 보이면 증명이 끝난다. 원래라면, $a=-\infty$ or $b=\infty$인 경우도 모두 다 고려해줘야 하지만... 편의상 여기서는 $-\infty<a<b<\infty$인 경우만 증명하도록 하자 (교수님도 이때만 다룸).

Part 1 : well-definedness

First, for h-interval $(a, b]\in\mathcal{A}$ we may represent $(a, b]$ as $(a, b]=\bigcup_{r=1}^k (a_r, b_r]$ where each of $(a_r, b_r]$ is disjoint each other : that is, by letting $a=a_1<b_1=a_2<b_2=a_3<\cdots<b_k=b$. Then $\mu_0(a, b]=\sum_{r=1}^k F(b_r)-F(a_r)=F(b_k)-F(a_1)=F(b)-F(a)$. Now suppose $\{I_i\}_{i=1}^n$ and $\{J_j\}_{j=1}^m$ represent same element in $\mathcal{A}$ where $I_i$ and $J_j$ are disjoint h-intervals. That is,

$$\bigcup_{i=1}^n I_i=\bigcup_{j=1}^m J_j=A\in\mathcal{A}$$

we claim that $\mu_0(\bigcup_i I_i)=\mu_0(\bigcup_j J_j)$. But this is easy since

$$\sum_{i=1}^n \mu_0(I_i)=\sum_{i=1}^n\left(\sum_{j=1}^m \mu_0(I_i\cap J_j)\right)=\sum_{j=1}^m\left(\sum_{i=1}^n \mu_0(I_i\cap J_j)\right)=\sum_{j=1}^m \mu_0(J_j)$$

by the note above that we may write $\mu_0(a, b]=F(b)-F(a)$. Hence, $\mu_0$ is well defined.

주 : 제일 먼저 h-interval 하나에 대해 $\mu_0$의 함숫값을 결정해놓지 않았다면 이 construction이 한참 돌아가야 한다. 다 이유가 있다...

Part 2 : Premeasure

Now it remains to show that if $\{I_j\}_{j=1}^\infty$ are disjoint h-intervals with $\bigcup_j I_j\in\mathcal{A}$ then

$$\mu_0\left(\bigcup_j I_j\right)=\sum_j \mu_0(I_j)$$

to conclude the proof. Here, it suffices to assume that $\bigcup_j I_j$ is h-intervals of the form $(a, b]$ since the element of $\mathcal{A}$ is finite disjoint union of h-intervals and $\mu_0$ has finite additivity by definition. So, suppose

$$\bigcup_{j=1}^\infty I_j=(a, b]$$

As aforementioned, we assume both $a, b$ are finite (주 : 하나라도 infinite인 경우는..? 일단 증명하다보면 실마리가 나올 것 같다). Now for short, write $\bigcup_j I_j=I=(a, b]$.

First we show that $\mu_0(\bigcup_j I_j)\ge \sum_{j=1}^\infty \mu_0(I_j)$. From finite additivity of $\mu_0$ with respect to the h-intervals, we have

$$\mu_0(I)=\mu_0\left(\bigcup_{j=1}^n I_j\right)+\mu_0\left(I\setminus \bigcup_{j=1}^n I_j\right)\ge \mu_0\left(\bigcup_{j=1}^n I_j\right)=\sum_{j=1}^n \mu_0(I_j)$$

주 : $I=\bigcup_{j=1}^\infty I_j\in \mathcal{A}$이고, $I_j$의 finite union인 $\bigcup_{j=1}^n I_j\in\mathcal{A}$임은 당연하다. 따라서 $I\setminus \bigcup_{j=1}^n I_j$는 $\mathcal{A}$의 원소들의 여집합의 교집합이므로 다시 $\mathcal{A}$의 원소이고, 따라서 적절한 disjoint h-intervals에 대해

$$I\setminus\bigcup_{j=1}^n I_j =\bigcup_{k=1}^p J_k$$

로 나타낼 수 있다. 그러면 $I=(\bigcup_n I_j)\cup(\bigcup_p J_k)$이므로 finite additivity of $\mu_0$에 의해

$$\mu_0(I)=\mu_0\left(\bigcup_n I_j\right)+\mu_0\left(\bigcup_p J_k\right)=\mu_0\left(\bigcup_{j=1}^n I_j\right)+\mu_0\left(I\setminus \bigcup_{j=1}^n I_j\right)$$

로 쓸 수 있는 것이다.

Then we get $\mu_0(I)\ge \sum_{j=1}^n \mu_0 (I_j)$ hence taking $n\to \infty$, we get desired results.

For the converse, fix $\epsilon>0$ and we will prove $\mu_0(I)<\sum_{j=1}^\infty\mu_0(I_j)+2\epsilon$. Since $F$ is right continuous, we may take $\delta>0$ such that $0<F(a+\delta)-F(a)<\epsilon$. Write $I_j=(a_j, b_j]$ and for each $j$, take $\delta_j>0$ so that $F(b_j+\delta_j)-F(b_j)<\epsilon/2^j$.

주 : 처음에 $I=(a, b]$로 가정했으니, 이때 $b_j=a_{j+1}$이 된다. 꼭 이래야 되냐? 이게 안되어도 상관없지 않냐? 그러면 $I$가 원하는 꼴이 안되고, 그 경우는 어차피 $I=$ h-interval인 경우로 환원됨을 이야기했으니, 이렇게 가정해도 문제없다.

Then we get a covering $\{(a_j, b_j+\delta_j)\}_{j=1}^\infty$ for a compact set $[a+\delta, b]$ thus getting a finite subcover $\bigcup_{j=1}^N (a_j, b_j+\delta_j)$ so that $b_j+\delta_j\in (a_{j+1}, b_{j+1}+\delta_{j+1})$ for $j=1, \cdots, N-1$ by adequately discarding and relabeling original $(a_j, b_j+\delta_j)$. Then we have, from the fact that $F$ is increasing,

$$\begin{align} \mu_0(I)&=F(b)-F(a)\\
&<F(b)-F(a+\delta)+\epsilon\\
&<F(b_N+\delta_N)-F(a_1)+\epsilon\\
&=F(b_N+\delta_N)-F(a_N)+\sum_{j=1}^{N-1}(F(a_{j+1})-F(a_j))+\epsilon\\
&<F(b_N+\delta_N)-F(a_N)+\sum_{j=1}^{N-1}(F(b_j+\delta_j)-F(a_j))+\epsilon\\
&<\sum_{j=1}^N (F(b_j)+\epsilon/2^j-F(a_j))+\epsilon\\
&<\sum_{j=1}^N \mu_0(I_j)+\sum_{j=1}^N \epsilon/2^j+\epsilon\\
&<\sum_{j=1}^\infty \mu_0(I_j)+2\epsilon \end{align}$$

where the last inequality is from $n\to\infty$.

주 : 지금까지의 construction에서 이게 다 된다. 특히 $F$가 increasing이라는 것과 right continuous라는게 굉장히 중요하게 사용됐다.

As a result, we finally get

$$\mu_0\left(\bigcup_{j=1}^\infty I_j\right)=\sum_j{j=1}^\infty\mu_0(I_j)$$

hence $\mu_0$ is a premeasure, concluding the proof.

---

길다 길어... well definedness부터 각종 assumption과 construction이 쉽지 않았다. 이제 드디어 outer measure를 도입한다.

**Definition.** Outer measure $\mu^*$ on $X$ is a function $\mu^* : P(X)\to [0, \infty]$ satisfying
- $\mu^*(\emptyset)=0$
- $\mu^*(A)\le \mu^*(B)$ if $A\subseteq B$ : Monotonicity
- $\mu^*(\bigcup_j A_j)\le \sum_j \mu^*(A_j)$ : Subadditivity

For an outer measure $\mu^*$, we can give a precise formula for $\mu^*$ by

**Proposition.** Take any $E\subset P(X)$ so that $\emptyset, X\in E$ and define $\rho : E\to [0, \infty]$ be such $\rho(\emptyset)=0$. For any $A\subset X$, define

$$\mu^*(A)=\inf\{\sum_j \rho(E_j) : E_j\subset E\;\text{and}\; A\subset \bigcup_j E_j\}$$

then $\mu^*$ is an outer measure.

주 : 대부분의 상황에서, 우리는 $E$가 어떤 algebra가 되고 $\rho$가 그 algebra 위의 premeasure가 되기를 바란다. 그러면 우리가 다루기 쉬운 algebra 위에서 적당히 measure처럼 행동하는 녀석으로 outer measure를 정의할 수 있게 되는 셈이다.

**proof.** We check whether $\mu^*$ satisfies the definitions of the outer measure. Obviously, we have $\mu^*(\emptyset)=0$ since empty set covers empty set. Also, monotonicity is easy since if $\{E_j\}$ is a cover of $B$ then it is also a cover of $A\subset B$ hence by the property of infimum, $\mu^*(A)\le \mu^*(B)$. Thus we need to show the subadditivity.

Let $\{A_j\}_{j=1}^\infty\subset P(X)$ and $\epsilon>0$ are given sets. For each $j$, we have a covering $\{E_j^k\}_{k=1}^\infty\subset E$ that covers $A_j$, that is, $A_j\subset \bigcup_k E_j^k$ with the property that $\sum_k \rho(E_j^k)\le \mu^*(A_j)+\epsilon/2^j$ also by the property of infimum. Then

$$\bigcup_{j=1}^\infty A_j\subset \bigcup_{j, k} E_j^k$$

hence $\{E_j^k\}_{j, k}$ is a covering for $\bigcup_j A_j$, and then we get $\mu^*(\bigcup_j A_j)\le \sum_{j, k} \rho(E_j^k)$. Since we have

$$\sum_{j, k}\rho(E_j^k)=\sum_{j}\left(\sum_k \rho(E_j^k)\right)\le \sum_j\left(\mu^*(A_j)+\epsilon/2^j\right)=\sum_j \mu^*(A_j)+\epsilon$$

by our construction, we get the subadditivity

$$\mu^*\left(\bigcup_j A_j\right)\le \sum_{j, k}\rho(E_j^k)\le\sum_j \mu^*(A_j)+\epsilon \;\Rightarrow\; \mu^*\left(\bigcup_j A_j\right)\le \sum_j\mu^*(A_j)$$

hence concluding the proof.

외측도까지 정의하면 이제 드디어 가측집합(measurable sets)을 정의할 수 있다.

**Definition.** A set $A\subset X$ is called $\mu^*$-measurable if

$$\mu^*(E)=\mu^*(E\cap A)+\mu^*(E\cap A^C)$$

for all $E\subset X$.

주 : Outer measure의 subadditivity로부터, 한쪽 부등식 $\mu^*(E)\le\mu^*(E\cap A)+\mu^*(E\cap A^C)$은 자명하다. 반대쪽 부등식에서 $\mu^*(E)=\infty$인 경우는 증명할 것이 없고, 따라서 우리는 $\mu^*(E)<\infty$인 경우 $\mu^*(E)\ge\mu^*(E\cap A)+\mu^*(E\cap A^C)$가 성립하는지만 판단하면 $A$가 $\mu^*$-measurable인지 안다.

**Theorem. (Caratheodory)** If $\mu^*$ is an outer measure on $X$, let $\mathcal{M}$ be the collection of $\mu^*$-measurable sets then
- $\mathcal{M}$ is a $\sigma$-algebra.
- The restriction $\mu^*|_{\mathcal{M}}$ to $\mathcal{M}$ is a complete measure.

주 : Outer measure $\mu^*$의 domain은 $P(X)$이다. Restriction to $\mathcal{M}$은 따라서... 잘 정의된다.

Before we prove Caratheodory's theorem, we first show the following theorem. The following theorem extends the premeasures from algebra to measure on $\sigma$-algebra.

**Theorem.** Let $\mathcal{A}\subset P(X)$ be an algebra and $\mu_0$ a premeasure on $\mathcal{A}$. Let $\mathcal{M}$ be the $\sigma$-algebra generated by $\mathcal{A}$. Then there exists a measure $\mu$ on $\mathcal{M}$ which is an extension of $\mu_0$. If $\nu$ is another measure on $\mathcal{M}$ that extends $\mu_0$, then $\nu(E)\le \mu(E)$ for all $E\in\mathcal{M}$ with equality when $\mu(E)<\infty$. However, if $\mu_0$ is $\sigma$-finite, then $\mu$ is a unique extension of $\mu_0$ on $\mathcal{M}$.

Before we give a proof of the theorem, we need following proposition as a lemma.

주 : 구조가 조금 복잡하지만, 커다란 흐름은 가장 앞에서 설명해두었다. 그 흐름을 잘 따라가고 있다.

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

**proof of the Theorem.** We divide the proof into two part.

Part 1 : There exists a measure $\mu$ on $\mathcal{M}$ whose restriction to $\mathcal{A}$ is $\mu_0$.

By the previous proposition, we can extend a premeasure $\mu_0$ in an algebra $\mathcal{A}$ to the outer measure $\mu^*$ (associated to $\mu_0$) on $P(X)$. Then from **Caratheodory's theorem**, the collection $\mathcal{M}$ of $\mu^*$-measurable sets is a $\sigma$-algebra and the restriction of $\mu^*$ to $\mathcal{M}$ is a complete measure. That is, $\mu=\mu^*|_\mathcal{M}$ is a complete measure. Since $\mu^*$ is associated with $\mu_0$ we get $\mu|_\mathcal{A}=\mu_0$, so we have a measure on $\mathcal{M}$ whose restriction to $\mathcal{A}$ is $\mu_0$.

주 : 조금 잘못된 부분이 있다. [해석학 1, 3주차](week3.md)를 참고할 것.

Part 2 : Uniqueness of the $\mu_0$-extension. $\to$ Next week.

**proof of the Caratheodory's theorem** $\to$ Next week.

# Summary
Stein에서와는 완전히 다른 전개임을 다시 느낀다. Stein에서는 먼저 every open set in $\mathbb{R}^n$ is a countable union of open intervals in $\mathbb{R}^n$을 증명하고, almost disjoint라는 개념을 도입해 measure의 motivation을 준 뒤 바로 exterior measure를 정의하였는데, Folland 교재에서는 measure, premeasure, completion of measure 등 조금 더 일반적인 세팅에서 들어가는 느낌. Stein에서 나중에 증명하는 명제들을 먼저 증명하기도 한다. 처음 읽었다면 많이 힘들었을 수도 있겠다는 생각이다.

잘 찾아보면 여기에 나온 모든 명제와 정리가 Folland 교재에 있다. 순서대로 Chapter 1을 '잘' 읽어보면 된다.

---

이번 주차 강의의 핵심 내용은 다음과 같다.
- 왜 측도를 모든 집합에 정의할 수 없는지 이해하기 : 측도가 가질 것으로 기대하는 몇 가지 성질을 모두 만족하는 함수는 집합의 전체 부분집합들의 모임 위에 없음을 보인다.
- 따라서 측도를 정의할 집합의 구조를 선택하는데, 그 최소한의 구조로 $\sigma$-algeb를 선택한다. 이후 algebra와 $\sigma$-algebra에 대해 공부하고, 대표적인 $\sigma$-algebra인 Borel algebra에 대해 공부한다.
- $\sigma$-algebra 위의 '길이' 함수인 측도(measure)를 정의하고, 측도가 가지는 기본 성질을 공부한 뒤 null set과 completeness argument를 생각해본다.
- 다음으로 측도를 구성하는 전략을 생각한다. 우리는 측도를 구성하기 위해 가장 단순한 집합족인 algebra 위에서 premeasure를 생각하고, 이를 이용해 outer measure on $P(X)$를 정의한 뒤, 가측 집합(measurable sets)을 정의하여 가측 집합의 집합족으로 outer measure를 restriction한 것으로 measure를 정의한다.

이것으로 measure construction에 대한 내용은 잘 정리한 것 같다.
