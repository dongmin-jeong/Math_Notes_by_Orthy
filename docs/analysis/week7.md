# The Radon-Nikodym Theorem and Lebesgue Differentiation Theorem

## The Radon-Nikodym theorem
**Lemma 3.7.** Suppose that $\nu$ and $\mu$ are finite (positive) measures on $(X, \mathcal{M})$. Then either $\nu\perp\mu$ or there exists $\epsilon>0$ and $E\in\mathcal{M}$ such that $\mu(E)>0$ and $\nu\ge\epsilon\mu$ on $E$ - that is, $E$ is a positive set for $\nu-\epsilon\mu$.

**proof.** Let $X=P_n\cup N_n$ be a Hahn decomposition for $\nu-n^{-1}\mu$ and let $P=\bigcup_n P_n$ and $N=\bigcap_n N_n=P^C$. Then $N$ is a negative set for $\nu-n^{-1}\mu$ for all $n$.

주 : $N\subset N_n$ (for all $n$) 이니 $(\nu-n^{-1}\mu)(N)<0$이고, $F\subset N\subset N_n$이므로 $(\nu-n^{-1}\mu)(F)<0$이니 $N$은 negative set이다.

Thus $0\le \nu(N)\le n^{-1}\mu(N)$ for all $n$ so $\nu(N)=0$ (since $\nu, \mu$ are finite). Now we have two options for $P$ w.r.t. positive measure $\mu$. If $\mu(P)=0$ then $X=P\cup N$ with $P\cap N=\emptyset$ and $\mu(P)=\nu(N)=0$ so $\nu\perp\mu$. If $\mu(P)>0$ then $\mu(P_n)>0$ for some $P_n$ and then $\nu\ge n^{-1}\mu$ on $P_n$ since $P_n$ is a positive set for $\nu-n^{-1}\mu$ and this completes the proof.

Now we can prove the famous Lebesgue-Radon-Nikodym theorem. Radon-Nikodym theorem gives a complete picture of the structure of a signed measure relative to a given positive measure.

**Theorem 3.8. (Radon-Nikodym)** Let $\nu$ be a $\sigma$-finite signed measure and $\mu$ a $\sigma$-finite positive measure on $(X, \mathcal{M})$. Then there exist unique $\sigma$-finite signed measures $\lambda, \rho$ on $(X, \mathcal{M})$ such that

$$\lambda\perp \mu,\;\;\rho\ll\mu\;\;\text{and}\;\; \nu=\lambda+\rho$$

Moreoever, there is an extended $\mu$-integrable function $f:X\to\mathbb{R}$ such that $d\rho=fd\mu$ and any two such functions are equal $\mu$-a.e.

**proof.** We first prove the finite case first, and extend it to a $\sigma$-finite case. First, suppose $\nu$ and $\mu$ are finite positive measures. Let

$$\mathcal{F}=\Bigg\{f:X\to[0, \infty] : \int_E fd\mu \le \nu(E)\text{ for all }E\in\mathcal{M}\Bigg\}$$

then $\mathcal{F}$ is nonempty since $0\in\mathcal{F}$. Also, if $f, g\in\mathcal{F}$ then $h=\max(f, g)\in\mathcal{F}$ ; to show this, let $A=\{x:f(x)>g(x)\}$ and take any $E\in\mathcal{M}$. Then we have

$$\int_E hd\mu=\int_{E\cap A}fd\mu+\int_{E\setminus A}gd\mu\le\nu(E\cap A)+\nu(E\setminus A)=\nu(E)$$

주 : 여기서 $A\in\mathcal{M}$인데, $f\in\mathcal{F}$는 extended $\mu$-integrable이므로 $A$는 measurable이어야 한다. 사실 extended integrable인만큼 $\infty-\infty$ case를 따로 분류해주어야 하는데, 우리는 이미 [해석학 1, 4주차](week4.md)에서 Monotone convergence theorem을 보일 때 contable dense subset, or $\mathbb{Q}$를 통해 이 문제를 해결했다.

Now let $a=\sup\{\int fd\mu : f\in\mathcal{F}\}$ and note we have $a\le\nu(X)<\infty$ by construction. Here, we choose a sequence $\{f_n\}\subset\mathcal{F}$ so that $\int f_n d\mu\to a$. Let $g_n=\max(f_1, \ldots, f_n)$ and $f=\sup_n f_n$ then $g_n\in\mathcal{F}$ and $g_n$ increases pointwise to $f$ with $\int g_n d\mu\ge \int f_n d\mu$. It follows that $\lim_n\int g_n d\mu=a$ and by MCT we get $\int f d\mu=\lim_n \int g_n d\mu=a$. Also for each $E\in \mathcal{M}$, consider $g_n\chi_E$ and $f\chi_E$ then $g_n\chi_E$ increases pointwise to $f\chi_E$, hence again applying MCT, we get $\lim_n\int_E g_nd\mu=\int_E fd\mu$. But since $g_n\in\mathcal{F}$ we have $\int_E g_n d\mu\le \nu(E)$ for all $n$, thus getting $\int_E fd\mu=\lim_n\int_E g_nd\mu\le \nu(E)$ and this proves that $f\in\mathcal{F}$.

We claim that the measure $d\lambda=d\nu-fd\mu$ is singular w.r.t. $\mu$. Note, $\lambda$ is a positive measure since $f\in\mathcal{F}$.

주 : $d\nu=fd\mu\Leftrightarrow \nu(E)=\int_E fd\mu$ - notation이다. 따라서 $d\lambda=d\nu-fd\mu\Leftrightarrow \lambda(E)=\nu(E)-\int_E fd\mu$를 의미하고, $f\in\mathcal{F}$이므로 $\lambda$가 positive measure임을 확인할 수 있다.

Suppose $\lambda$ is not singular w.r.t. $\mu$ then by the previous lemma (note, $\lambda$ and $\mu$ are all finite positive measure), there exist $E\in\mathcal{M}$ and $\epsilon>0$ such that $\mu(E)>0$ and $\lambda\ge\epsilon\mu$ on $E$. But then

$$\epsilon\mu(E)\le\lambda(E)=\nu(E)-\int_E fd\mu \Rightarrow \int(f+\epsilon\chi_E)d\mu\le \nu(E)$$

so $f+\epsilon\chi_E\in\mathcal{F}$ and $\int (f+\epsilon\chi_E)d\mu=a+\epsilon\mu(E)>a$ so it is a contradiction. Hence we must have $\lambda\perp\mu$. Now let $\rho(E)=\int_E fd\mu$, that is, $d\rho=fd\mu$  then $\rho\ll\mu$ and $\nu=\lambda+\rho$ and this proves the existence.

For the uniqueness, if we also have $d\nu=d\lambda'+f'd\mu$ for $\mu$-integrable function $f'$ then $d\lambda-d\lambda'=(f'-f)d\mu$. Then we have following lemma.

**Lemma.** If $\lambda\perp\mu$ and $\lambda'\perp \mu$ then $\lambda\pm\lambda'\perp \mu$.  Moreover, if $\lambda_j\perp\mu_j$ then $\sum_j \lambda_j\perp\sum_j \mu_j$.

**proof.** Exercise 9.

Accepting the lemma, we have $\lambda-\lambda'\perp\mu$ while $(f'-f)d\mu\ll d\mu$ - see [해석학 1, 6주차](week6.md), Remark of **Theorem 3.5** : 측도가 0인 집합 위에서 적분하면 항상 적분이 0이다. Also, at [해석학 1, 6주차](week6.md) we noted that absolute continuity is in a sense the antithesis of mutual singularity. More precisely, for signed measure $\nu$ and positive measure $\mu$, if $\nu\perp\mu$ and $\nu\ll\mu$ then $\nu\equiv 0$. To see this, let $E, F$ be disjoint sets such that $E\cup F=X$ and $\mu(E)=|\nu|(F)=0$ then $\nu\ll\mu$ implies $|\nu|(E)=0$ whence $|\nu|\equiv 0$ and $\nu\equiv 0$. And this leads to $d\lambda-d\lambda'=(f'-f)d\mu=0$ (영측도) and hence $\lambda=\lambda'$ and $f=f'$ $\mu$-a.e. by **Proposition 2.23.**

**Proposition 2.23.** If $f\in L^1$, then $\{x:f(x)\ne 0\}$ is $\sigma$-finite. Suppose $f, g\in L^1$. Then $\int_E f=\int_E g$ for all $E\in \mathcal{M}$ if and only if $\int|f-g|=0$ if and only if $f=g$ a.e.

Thus we are done when $\mu$ and $\nu$ are finite measures.

주 : Mutual singularity의 정의를 다시 생각하면, two signed measure $\mu$ and $\nu$ on $(X, \mathcal{M})$ are called mutually singular, or that $\nu$ is singular with respect to $\mu$ (vice versa) if there exist $E, F\in\mathcal{M}$ such that $E\cap F=\emptyset$ and $E\cup F=X$ where $E$ is null for $\mu$ and $F$ is null for $\nu$ 이다. 즉 단순히 $\mu(E)=\nu(F)=0$이 아니라, $E$가 $\mu$의 null set이고 $F$가 $\nu$의 null set이 된다. 이때 $E$ is null for $\mu$ if and only if $|\mu|(E)=0$이고 따라서 위의 'antithesis' proposition에 의해 $\lambda=\lambda'$ and $f=f'$ a.e.를 얻을 수 있는 것이다.
주2 : 이제 finite measure case가 끝났다.

Now suppose $\mu$ and $\nu$ are $\sigma$-finite positive measures. Then $X$ is a countable disjoint union of $\mu$-finite sets and a countable disjoint unionf of $\nu$-finite sets. By taking intersections of these, we obtain a disjoint sequence $\{A_j\}\subset\mathcal{M}$ such that $\mu(A_j), \nu(A_j)<\infty$ and $X=\bigcup_j A_j$. For each $A_j$, define $\mu_j(E)=\mu(E\cap A_j)$ and $\nu_j(E)=\nu(E\cap A_j)$ then $\mu_j, \nu_j$ are finite measure on $X$. Hence by the reasoning above, for each $j$, we have $d\nu_j=d\lambda_j+f_jd\mu_j$ where $\lambda_j\perp\mu_j$. Note, $\mu_j(A_j^C)=\nu_j(A_j^C)=0$ so we have $\lambda_j(A_j^C)=\nu_j(A_j^C)-\int_{A_j^C}fd\mu_j=0$. Hence we may let $f_j=0$ on $A_j^C$.

주 : 전체 공간 $X$를 $\mu, \nu$가 finite measure가 되도록 '잘' 잘라서 나눠준 뒤 각각에 finite measure case를 적용했다. 이제 남은건 이걸 다시 하나로 합쳐주는 것. 그러면 당연히 우리가 해야 할 것은,

Define $\lambda=\sum_j \lambda_j$ and $f=\sum_j f_j$. We want $d\nu=d\lambda+fd\mu$. Here,

$$\nu(E)=\sum_j \nu_j(E)=\sum_j(\lambda_j(E)+\int_E f_jd\mu_j)=\lambda(E)+\sum_j\int_E f_jd\mu_j$$

note $f_j=0$ on $A_j^C$ and $\mu_j(F)=\mu(F\cap A_j)$ for $F\in\mathcal{M}$, we have $\int_E f_jd\mu_j=\int_E f_jd\mu$.

주 : 이걸 정확히 하려면, $f_j$가 indicator $\to$ simple function $\to$ nonnegative function으로 이어지는 standard machine을 돌려야 하는데, 실제로 잘 성립한다. 여기서는 일단 넘어간다.

Since each $f_j$ is nonnegative (recall the definition of $\mathcal{F}$ in the finite case) hence by MCT (and its corollary) we get

$$\sum_j\int_E f_jd\mu=\int_E\sum_j f_jd\mu$$

and hence getting $\nu(E)=\lambda(E)+\int_E fd\mu \Rightarrow d\nu=d\lambda f+d\mu$ Also, we need to verify that $\lambda\perp\mu$. To see, check Exercise 9 again. This proves the existence and the uniqueness follows from the uniqueness of each $A_j$.

Generally, for a signed measure $\nu$, we apply the $\sigma$-finite positive measure case for each $\nu^+$ and $\nu^-$ then we are done.

이제 정말 끝났다.

**Definition.** The decomposition $\nu=\lambda+\rho$ where $\lambda\perp\mu$ and $\rho\ll\mu$ is called the Lebesgue decomposition of $\nu$ w.r.t. $\mu$. Especially when $\nu\ll\mu$, Radon-Nikodym theorem says that $d\nu=fd\nu$ for some $\mu$-integrable function $f$. The function $f$ is called the Radon-Nikodym derivative and we denote $f$ by

$$f=\frac{d\nu}{d\mu}\;\;\;\Rightarrow\;\;\;d\nu=\frac{d\nu}{d\mu}d\mu$$

주 : 엄밀하게는, $d\nu/d\mu$는 $f$와 거의 모든 점에서 같은 ($\mu$-a.e.) 함수들의 class로 정의되어야 한다.

**Proposition 3.9. (Chain rule for Radon-Nikodym derivative)** Suppose that $\nu$ is a $\sigma$-finite signed measure and $\mu, \lambda$ are $\sigma$-finite measures on $(X, \mathcal{M})$ such that $\nu\ll\mu$ and $\mu\ll\lambda$. Then

- If $g\in L^1(\nu)$ then $g(d\nu/d\mu)\in L^1(\mu)$ and

$$\int g d\nu=\int g\frac{d\nu}{d\mu}d\mu$$

- We have $\nu\ll \lambda$ and

$$\frac{d\nu}{d\lambda}=\frac{d\nu}{d\mu}\frac{d\mu}{d\lambda}\;\;\;\lambda\text{-a.e.}$$

**proof.** By considering $\nu^+$ and $\nu^-$ separately, we may assume that $\nu$ is a positive measure.

주 : $\nu^+, \nu^-$ 중 하나는 finite (positive) measure이므로 subtraction에서 문제가 생기는 일은 없고, 마지막에 나온 결과를 서로 빼주면 된다. 직접 해보자.

For the first assertion, we again adopt the standard machine method. Suppose $g=\chi_E$ for $E\in\mathcal{M}$ then $\nu(E)=\int_E (d\nu/d\mu)d\mu$ by definition hence it holds when $g$ is a simple function by the linearity of the integral. Now let $g$ be a nonnegative function then we may take a sequence of simple functions, $\{\phi_n\}$ that is increasing and pointwise converging to $g$. Then $\phi_n(d\nu/d\mu)$ is increasing and pointwise converging to $g(d\nu/d\mu)$ so by MCT we get

$$\int g\frac{d\nu}{d\mu}d\mu=\lim_{n\to\infty} \int\phi_n\frac{d\nu}{d\mu}d\mu=\lim_{n\to\infty} \int \phi_n d\nu=\int gd\nu$$

Finally if $g\in L^1(\nu)$ then $\int |g|d\nu<\infty$ for nonnegative function $|g|$ so the previous work applies to conclude $\int |g|(d\nu/d\mu)d\mu=\int |g|d\nu<\infty \Rightarrow g(d\nu/d\mu)\in L^1(\mu)$. Now splitting $g=g^+-g^-$ for nonnegative function $g^+$ and $g^-$, the linearity of integral applies to prove the first assertion hence getting

$$\int g d\nu=\int g\frac{d\nu}{d\mu}d\mu$$

The fact that absolute continuity is transitive is immediate from definition. Then the second assertion follows immediately by replacing $\nu, \mu$ to $\mu, \lambda$ and setting $g=\chi_E(d\nu/d\mu)$ then $g$ is nonnegative so by the results of the first assertion, we have

$$\int \chi_E\frac{d\nu}{d\mu}d\mu=\int_E\frac{d\nu}{d\mu}d\mu=\int_E\frac{d\nu}{d\mu}\frac{d\mu}{d\lambda}d\lambda$$

for all $E\in\mathcal{M}$, hence

$$\frac{d\nu}{d\lambda}=\frac{d\nu}{d\mu}\frac{d\mu}{d\lambda}$$

$\lambda$-a.e. by **Proposition 2.23.** 

Now for the general case, note that $d(\nu_1\pm\nu_2)/d\mu=d\nu_1/d\mu\pm d\nu_2/d\mu$ for the positive measure $\nu_1, \nu_2$ by a simple application and

$$\int g d(\nu_1\pm\nu_2)=\int g d\nu_1\pm\int g d\nu_2$$

주 : 이것 역시 indicator $\to$ simple functoins $\to$ nonnegative function $\to$ $L^1(\nu)$ functions으로 진행되는 standard machine을 돌려서 얻을 수 있다.

Hence the same assertions hold for the general signed measure $\nu=\nu^+-\nu^-$.

**Corollary 3.10.** If $\mu\ll \lambda$ and $\lambda\ll\mu$ then $(d\lambda/d\mu)(d\mu/d\lambda)=1$ a.e. w.r.t. either $\lambda$ or $\mu$.

**proof.** Obvious ; $d\lambda/d\lambda=1$.

주 : $\int_E (d\lambda/d\lambda) d\lambda=\lambda(E)=\int_E 1 d\lambda$ 이므로 $d\lambda/d\lambda=1$ (a.e.)라고 쓴다.

**Proposition 3.11.** If $\mu_1, \ldots, \mu_n$ are measures on $(X, \mathcal{M})$, there is a measure $\mu$ such that $\mu_j\ll\mu$ for all $j$ - namely, $\mu=\sum_1^n \mu_j$.

**proof.** Since $\mu_i$ are positive measures, the result is immediate.

## Complex measures
**Definition.** A complex measure on a measurable space $(X, \mathcal{M})$ is a map $\nu : \mathcal{M}\to\mathbb{C}$ such that

- $\nu(\emptyset)=0$ and
- if $\{E_j\}$ is a sequence of disjoint sets in $\mathcal{M}$, then $\nu(\bigcup_j E_j)=\sum_j \nu(E_j)$ where the series converges absolutely.

In particular, infinite values are not allowed ; so a positive measure is a complex measure only if it is finite. For example, if $\mu$ is a positive measure and $f\in L^1(\mu)$ then $fd\mu$ is a complex measure.

주 : 다시 한 번 (signed measure의 정의에서 그랬듯이), disjoint additivity가 changing order에 대해 잘 작동하기 위해서는 우변의 합이 절대수렴해야한다.
주2 : Signed measure에서는 한 쪽의 $\infty$는 허용했지만, 복소수에서는 어느 종류의 무한대도 허용하지 않는다. 실수값을 가지는 signed measure에서는 한 쪽을 허용하더라도 가산가법성, 연산 등이 잘 정의되지만 복소수에서는 안된다. Finite인 것으로만 정의해주어야 체계가 잘 유지된다.
주3 : Signed measure를 이미 잘 정의한 상황에서, complex measure로까지 확장하는 것은 더 이상 어렵지 않다. 실수부와 허수부만 잘 다뤄주면 될 것 같다는 생각이 (자연스레) 들고, 실제로도 그렇다.

If $\nu$ is a complex measure, we shall write $\nu_r$ and $\nu_i$ for the real and imaginary parts of $\nu$. Thus $\nu_r$ and $\nu_i$ are signed measures that do not assume the values $\pm\infty$. The integration on $\nu$ is defined by

$$\int fd\nu=\int fd\nu_r+i\int fd\nu_i$$

for signed measure $\nu_r, \nu_i$ and thus $L^1(\nu)=L^1(\nu_r)\cap L^1(\nu_i)$. If $\nu$ and $\mu$ are complex measures, we say $\nu\perp\mu$ if $\nu_a\perp \mu_b$ for $a, b=r, i$ (respectively) and if $\lambda$ is a positive measure, we say $\nu\ll\lambda$ if $\nu_r\ll\lambda$ and $\nu_i\ll\lambda$. Also, the theorems we have studied in the previous section are generalized to the complex measures, simply applying them to the real and imaginary parts separately.

주 : Signed measure에서 complex measure로의 확장은 정말 '생각나는 그대로' 하면 된다. Signed measure에서 여러 정리들을 다루기 위해 $\nu=\nu^+-\nu^-$으로 positive measure decomposition을 한 뒤 나중에 합쳤던 것처럼, complex measure에서 정리들을 다루기 위해서는 signed measure in real and imaginary part에 대해 먼저 다룬 뒤 나중에 합쳐준다.

In particular, the Radon-Nikodym theorem also holds for complex measures.

**Theorem 3.12. (Radon-Nikodym theorem)** If $\nu$ is a complex measure and $\mu$ is a $\sigma$-finite positive measure on $(X, \mathcal{M})$, there exist a unique complex measure $\lambda$ and an unique $f\in L^1(\mu)$ up to $\mu$-a.e. such that $\lambda\perp\mu$ and $d\nu=d\lambda+fd\mu$. In particular, if $\nu\ll\mu$ then there exists an unique $f\in L^1(\mu)$ up to $\mu$-a.e. such that $d\nu=fd\mu$.

**proof.** 말했던대로, 실수부와 허수부의 signed measure에 대해 각각 Radon-Nikodym theorem을 생각한 뒤 더해주기만 하면 된다. $\nu$ : complex measure는 finite임을 기억하자.

As before, if $\nu\ll\mu$ we denote $f$ in the theorem by $d\nu/d\mu$.

**Definition.** The total variation of a complex measure $\nu$ is the positive measure $|\nu|$ determined by the property

- If $d\nu=fd\mu$ where $\mu$ is a positive measure, then $d|\nu|=|f|d\mu$.

주 : 이렇게 무성의(?)하게 정의한 대가로, well definedness를 확인해주어야 한다.

To see that the total variation is well defined, first observe it really exists. Note, every $\nu$ is of the form $fd\mu$ for some finite measure $\mu$ and some $f\in L^1(\mu)$ ; indeed, we may take $\mu=|\nu_r|+|\nu_i|$ then we easily get $\nu\ll\mu$ and thus by extended Radon-Nikodym theorem, $d\nu=fd\mu$, hence proving the existence. For the well-definedness, if $d\nu=f_1d\mu_1=f_2d\mu_2$ then we claim that $|f_1|d\mu_1=|f_2|d\mu_2$. Let $\rho=\mu_1+\mu_2$ for positive measures $\mu_1, \mu_2$ then $\mu_1\ll\rho, \mu_2\ll\rho$ and $\nu\ll\rho$. Hence applying chain rule, we get

$$f_1\frac{d\mu_1}{d\rho}d\rho=d\nu=f_2\frac{d\mu_2}{d\rho}d\rho$$

which implies, $f_1(d\mu_1/d\rho)=f_2(d\mu_2/d\rho)$ $\rho$-a.e. (정의에 따라 식을 바꾸면 바로 나온다). Then we also have

$$|f_1|\frac{d\mu_1}{d\rho}=\Bigg|f_1\frac{d\mu_1}{d\rho}\Bigg|=\Bigg|f_2\frac{d\mu_2}{d\rho}\Bigg|=|f_2|\frac{d\mu_2}{d\rho}\;\;\; \rho\text{-a.e.}$$

which implies

$$\int_E \left(|f_1|\frac{d\mu_1}{d\rho}-|f_2|\frac{d\mu_2}{d\rho}\right)d\rho=0$$

for all $E\in\mathcal{M}$ hence $\int_E |f_1|d\mu_1=\int_E |f_2|d\mu\Rightarrow |f_1|d\mu_1=|f_2|d\mu_2$ and this ends the proof.

주 : 마지막 부분에서, $f=g$ $\mu$-a.e. if and only if $\int_E f=\int_E g$ for all $E\in\mathcal{M}$임을 이용하였다. 또, 정의로부터

$$\int_E f\frac{d\mu}{d\lambda}d\lambda=\int_E fd\mu$$

임을 이용하였다 (**Theorem 3.9**, chain rule theorem - standard machine argument).
주2 : 물론, 마지막의 결론 $|f_1|d\mu_1=|f_2|d\mu_2$는 양변이 complex measure로서 같다는 것이다.
주3 : Complex measure의 total variation의 정의를 signed measure에 대해 적용한 결과는 signed measure의 total variation과 일치한다. 즉, 만약 $\nu$가 signed measure일 때 $d\nu=(\chi_P-\chi_N)d|\nu|$인데, (단, $X=P\cup N$은 Hahn decomposition) 이때 $|\chi_P-\chi_N|=1$이다.

이제, signed measure에서 성립하는 여러 정리와 명제가 complex measure에서도 잘 성립함을 확인한다.

**Proposition 3.13.** Let $\nu$ be a complex measure on $(X, \mathcal{M})$. Then,

- $|\nu(E)|\le |\nu|(E)$ for all $E\in\mathcal{M}$.
- $\nu\ll|\nu|$ and $d\nu/d|\nu|$ has absolute value 1 $|\nu|$-a.e.
- $L^1(\nu)=L^1(|\nu|)$ and if $f\in L^1(\nu)$ then $|\int f d\nu|\le \int |f|d|\nu|$.

**proof.** As in the definition of $|\nu|$, suppose $d\nu=fd\mu$ then $d|\nu|=|f|d\mu$. Then

$$|\nu(E)|=\Bigg|\int_E fd\mu\Bigg|\le \int_E |f|d\mu=|\nu|(E)$$

for positive measure $\mu$ so the first one is proved.

주 : 만약 $\nu$가 signed measure라면, $|\int fd\nu|\le \int|f|d|\nu|$가 되어야 한다 (연습문제 3번).

Followings are left as an exercise (연습문제 18번).

## Differentiation on Euclidean space
The Radon-Nikodym theorem provides an abstract notion of the "derivative" of a signed or complex measure $\nu$ w.r.t. a measure $\mu$. In this section, we analyze more deeply the special case where $(X, \mathcal{M})=(\mathbb{R}^n, \mathcal{B}_{\mathbb{R}^n})$ and $\mu=m$ is a Lebesgue measure. Here one can define a pointwise derivative of $\nu$ w.r.t. $m$ in the following way. Let $B(r, x)$ be the open ball of radius $r$ centered at $x\in\mathbb{R}^n$. Then we consider the limit

$$F(x)=\lim_{r\to 0}\frac{\nu(B(r, x))}{m(B(r, x))}$$

if exists. If $\nu\ll m$, so that $d\nu=fdm$ for some $f$ (by Radon-Nikodym) then

$$\frac{\nu(B(r, x))}{m(B(r, x))}=\frac{1}{m(B(r, x))}\int_{B(r, x)}f(y)dm(y)$$

can be perceived as an average value of $f$ on $B(r, x)$. One would hope the average value converges to $f$ as $r\to 0$, that is, $F=f$ $m$-a.e.

From this point of view, this may be regarded as a generalization of the fundamental theorem of calculus : the derivative of the indefinite integral of $f$ is $f$.

To begin with, we first prove a technical lemma.

**Lemma 3.15. (Vitali covering lemma)** Let $\mathcal{C}$ be a collection of open balls in $\mathbb{R}^n$, and let $U=\bigcup_{B\in\mathcal{C}} B$. If $c<m(U)$, there exists disjoint $B_1, \ldots, B_k\in\mathcal{C}$ such that $\sum_1^k m(B_j)>3^{-n}c$.

**proof.** Note that $U$ is a countable union of open balls, hence measurable. And then for $c<m(U)$ we have a compact set $K\subset U$ such that $c<m(K)<m(U)$.

주 : 이건 Chapter 1에서 한 내용. 임의의 컴팩트인 $K\subset U$로 $\mu(U\setminus K)<\epsilon$이 되도록 할 수 있다.

Since $K$ is compact, we have finitely many balls $A_1, \ldots, A_m$ in $\mathcal{C}$ that covers $K$. Now let $B_1$ be the largest of the $A_j$'s. Let $B_2$ be the largest of the $A_j$'s that are disjoint from $B_1$, $B_3$ be the largest of the $A_j$'s that ar edisjoint from $B_1$ and $B_2$, $\ldots$ Then since $A_j$'s are finite, we can make a list of $B_i$'s so that every $A_j$'s have intersection with some of $B_i$. Now take any $A_j$ and let $B_i\cap A_j\ne \emptyset$. By the way of our construction, the radius of $B_i$ is always larger than that of $A_j$. Let $B_i^*$ be the ball concentric with $B_i$ whose radius is three times that of $B_i$ then we must have $A_j\subsetneq B_i^*$. Then $K\subset \bigcup B_i^*$ for finite $B_i^*$'s, so

$$c<m(K)\le \sum_{i=1}^k m(B_i^*)=3^n\sum_{i=1}^k m(B_i)$$

and we are done.

주 : Greedy algorithm의 construction에 의해 논리가 전개된다.

**Definition.** A measurable function $f:\mathbb{R}^n\to\mathbb{C}$ is called locally integrable (w.r.t. Lebesgue measure) if $\int_K |f(x)|dx<\infty$ for every bounded measurable set $K\subset\mathbb{R}^n$. We denote the space of locally integrable functions by $L^1_{\text{loc}}$. For $f\in L^1_\text{loc}$, we define the average value of $f$ on $B(r, x)$ by

$$A_rf(x):=\frac{1}{m(B(r, x))}\int_{B(r, x)}f(y)dy$$

주 : $A_rf(x)$를 정의하기 위해 필요한 최소한의 조건이 locally integrable이다. 전역에서 적분 가능할 필요까지는 없다.

**Lemma 3.16.** If $f\in L^1_\text{loc}$, $A_rf(x)$ is jointly continuous in $r$ and $x$ for $r>0, x\in\mathbb{R}^n$.

**proof.** We omit here.

**Definition.** For $f\in L^1_\text{loc}$, we define its Hardy-Littlewood maximal function $Hf$ by

$$Hf:=\sup_{r>0}A_r|f|(x)=\sup_{r>0}\frac{1}{m(B(r, x))}\int_{B(r, x)}|f(y)|dy$$

Then $Hf$ is measurable since $A_r|f|$ is continuous hence measurable for $f\in L^1_\text{loc}\Rightarrow |f|\in L^1_\text{loc}$ by **Lemma 3.16.** Recall that the supremum of measurable function is again measurable.

주 : $g=\sup f_n$으로 정의된 함수 $g$에 대해, $g^{-1}((a, \infty))=\bigcup_n f_n^{-1}((a, \infty))$가 성립한다. 그러면 $\sup$은 당연히 measurable이고, 같은 방법으로 $\inf, \limsup, \liminf$ 모두 measurable임을 알 수 있다.

**Theorem 3.17.** There is a constant $C>0$ such that for all $f\in L^1$ and all $\alpha>0$,

$$m(\{x:Hf(x)>\alpha\})\le\frac{C}{\alpha}\int|f(x)|dx$$

**Remark.** 이 부등식을 Hardy-Littlewood maximal function의 weak type bound라고 한다. $Arf(x)\to f(x)$인 점별수렴 문제를 해결하기 위해서는 H-L maximal function 의 weak type bound를 보여야 한다. Stein's maximal principle에 따르면, 모든 종류의 pointwise convergence 문제는 그에 대응되는 maximal function에 대해 그 weak type bound를 보이는 것과 동치이다.

**proof.** Let $E_\alpha=\{x:Hf(x)>\alpha\}$. For each $x\in E_\alpha$ we can choose $r_x<0$ so that $Ar_x |f|(x)>\alpha$.

주 : $Hf(x)=\sup_{r>0}A_r |f|(x)$로 정의되어 있으니 $\alpha<A_{r_x}|f|(x)\le Hf(x)$가 되는 $r_x$를 항상 찾을 수 있다.

The balls $B(r_x, x)$ cover $E_\alpha$, so by the Vitali covering lemma, if $c<m(E_\alpha)$ there exist finite $x_1, \ldots, x_k\in E_\alpha$ so that the balls $B_j=B(r_x, x_j)$ are disjoint and $\sum_1^k m(B_j)>3^{-n}c$.

주 : $U=\bigcup_{x\in E_\alpha} B(r_x, x)$로 두면 $c<m(E_\alpha)<m(K)\le m(U)$인 compact $K\subset U$를 고를 수 있고, 이때 $B(r_x, x)$의 collection이 $K$를 덮으므로 유한 개의 $x_1, \ldots, x_k$를 골라 Vitali covering lemma에서 했듯이 Greedy algorithm을 적용하면 $\sum_1^k m(B_j)>3^{-n}c$가 된다.

But then

$$c<3^n\sum_{j=1}^k m(B_j)\le\frac{3^n}{\alpha}\sum_{j=1}^k \int_{B_j}|f(y)|dy\le\frac{3^n}{\alpha}\int_{\mathbb{R}^n} |f(y)|dy$$

주 : 두 번째 부등식에서는 $\alpha<A_{r_x}|f|(x)$가 사용되었다.

Thus letting $c\to m(E_\alpha)$, we obtain the desired weak type bound for $Hf$.

With this tool in hand, we now present three successively sharper versions of the fundamental differential theorem.

**Definition.** Let $\phi : \mathbb{R}^n\to\mathbb{R}$ then we define the limit supremum of $\phi(r)$ as $r\to R$ by

$$\limsup_{r\to R}\phi(r)=\lim_{\epsilon\to 0}\left(\sup_{0<|r-R|<\epsilon}\phi(r)\right)=\inf_{\epsilon>0}\left(\sup_{0<|r-R|<\epsilon}\phi(r)\right)$$

We can easily verify that

$$\lim_{r\to R}\phi(r)=c\;\;\text{   if and only if   }\;\;\limsup_{r\to R}|\phi(r)-c|=0$$

**proof.** $\lim_{r\to R}\phi(r)=c\Leftrightarrow \forall\epsilon>0, \exists\delta>0$ such that $0<|r-R|<\delta\Rightarrow |\phi(r)-c|<\epsilon$이므로, $\phi(r)\to c$라면 $\sup_{0<|r-R|<\delta}|\phi(r)-c|\le\epsilon$이다. 따라서 모든 $\delta>0$에 대해 $\sup$의 하한은 임의의 $\epsilon>0$보다 작거나 같다. 즉,

$$\inf_{\delta>0}\left(\sup_{0<|r-R|<\delta}|\phi(r)-c|\right)\le\epsilon$$

이 성립한다. 이때 $\epsilon>0$은 임의의 값이므로 결과적으로 $\limsup_{r\to R}|\phi(r)-c|=0$을 얻는다.

이다. 반대로 $\limsup_{r\to R}|\phi(r)-c|=0$이라면 임의의 $\epsilon>0$에 대해 $\sup_{0<|r-R|<\delta}|\phi(r)-c|<\epsilon$이 되도록 하는 $\delta>0$이 존재하므로 자연스럽게 $\lim_{r\to R}\phi(r)=c$를 얻는다.

**Recall. Theorem 2.41.** If $f\in L^1$ is a function $f:\mathbb{R}^n\to \mathbb{R}$ and $\epsilon>0$, there is a simple function $\phi=\sum_1^N a_j\chi_{R_j}$ where $R_j$ is the product of the intervals such that $\int |f-\phi|<\epsilon$ and $\exists$ a continuous function $g$ that vanishes outside a bounded set such that $\int |f-g|<\epsilon$.

**proof.** 이 절은 사실 그냥 넘어갔다. 그런데 $f:X\to\mathbb{R}$에 대해 생각한 Section 2.1, 2.2의 내용과 크게 다를 바 없다.

**Theorem 3.18.** If $f\in L^1_\text{loc}$ then $\lim_{r\to 0}A_r f(x)=f(x)$ for a.e. $x\in\mathbb{R}^n$.

**proof.** It suffices to show that for any $N\in\mathbb{N}$ that $A_rf(x)\to f(x)$ for a.e. $x$ with $|x|\le N$. But for $|x|\le N$ and $r\le 1$ (for small $r$) the values $A_r f(x)$ depends only on the values $f(y)$ for $|y|\le N+1$, so by replacing $f$ with $f\chi_{B(N+1, 0)}$ we may assume that $f\in L^1$.

주 : 결국 최종 목표는 거의 모든 $\mathbb{R}^n$에서 $A_rf(x)\to f(x)$임을 보이는 것인데, 각 $N\in\mathbb{N}$에 대해 $B(N, 0)$에서 $A_rf(x)\to f(x)$가 거의 모든 영역에서 성립한다면 이들의 합집합은 $\mathbb{R}^n$이 되고, 수렴이 안되는 영집합은 가산번 합집합해도 다시 영집합이므로 논리가 잘 유지된다. 따라서 전체 $\mathbb{R}^n$에서 생각하는 대신 각각의 공 $B(N, 0)$에서의 수렴만 살펴보는 것이다.
주2 : 다음으로, 우리가 관심있는 특정 공 $B(N, 0)$에서의 적분 가능성을 따지는 것은, 즉 $\int_{B(N, 0)} |f|<\infty$를 생각하는 것은 $\int |f|\chi_{B(N, 0)}<\infty$인지 생각하는 것과 같다. $g=f\chi_{B(N, 0)}$를 생각하면, $f$가 locally integrable일 때 $g\in L^1$이다. 따라서 $g\in L^1$에 대해 $|x|\le N$이면 $A_r g(x)\to g(x)$임을 보이는 것은 locally integrable인 $f$에 대해 $|x|\le N$이면 $A_rg(x)=A_rf(x)\to g(x)=f(x)$임을 보이는 것과 같다.
주3 : 논리를 마지막으로 정리하자면...

- $f\in L^1$에 대해 $A_r f\to f$가 a.e. $|x|\le N$, $\forall N\in\mathbb{N}$에 대해 성립함을 증명했다고 하자.
- 임의의 $g\in L^1_\text{loc}$를 골랐을 때, $x_0\in\mathbb{R}^n$을 하나 골라 여기서 $A_r g(x_0)\to g(x_0)$인지 관심이 있는 상황이고, 이때 $|x_0|+1\le M$인 자연수 $M$이 존재한다.
- $h(x)=g(x)$ if $|x|+1\le M$ and $h(x)=0$ otherwise라고 정의하면, $h\in L^1$이므로 $A_r h\to h$ a.e. $|x|\le M-1$이 성립한다. 그러면 같은 영역에서 $h=g$이므로 이때 $A_rg\to g$가 a.e. $|x|\le M-1$에 대해 성립한다.
- 따라서 $f\in L^1$에 대해 주어진 명제를 보이는 것은 $g\in L^1_\text{loc}$에 대해 주어진 명제가 참임을 보이는 것과 동치다.

Given $\epsilon>0$, by **Theorem 2.41.** we can find a continuous integrable function $g$ such that $\int |g(y)-f(y)|dy<\epsilon$. Continuity of $g$ implies that for every $x\in\mathbb{R}^n$ and $\delta>0$ there exists $r>0$ such that $|g(y)-g(x)|<\delta$ whenever $|y-x|<r$ and hence

$$|A_rg(x)-g(x)|=\frac{1}{m(B(r, x))}\Bigg|\int_{B(r, x)}[g(y)-g(x)]dy\Bigg|<\delta$$

thereforer $A_r(g)(x)\to g(x)$ as $r\to 0$ for every $x$. So

$$\begin{aligned} \limsup_{r\to 0}|A_rf(x)-f(x)|&=\limsup_{r\to 0}|A_r(f-g)(x)+(A_rg-g)(x)+(g-f)(x)|\\
&\le \limsup_{r\to 0}|A_r(f-g)(x)|+\limsup_{r\to 0}|(A_rg-g)(x)|+|(g-f)(x)|\\
&\le \sup_{r>0}A_r|f-g|(x)+0+|g-f|(x)\\
&=H(f-g)(x)+|f-g|(x)\end{aligned}$$

Now let

$$E_\alpha=\{x:\limsup_{r\to 0}|A_rf(x)-f(x)|>\alpha\},\;\;\;\; F_\alpha=\{x: |f-g|(x)>\alpha\}$$

then we have $E_\alpha\subset F_{\alpha/2}\cup\{x:H(f-g)(x)>\alpha/2\}$ but out choice of continuou function $g$ makes $(\alpha/2)m(F_{\alpha/2})\le\int_{F_{\alpha/2}}|f-g|<\epsilon$ so

$$m(E_\alpha)\le \frac{2\epsilon}{\alpha}+m(\{x:H(f-g)(x)>\alpha/2\})\le \frac{2\epsilon}{\alpha}+\frac{2C}{\alpha}\int |f-g|(y)dy<\frac{2\epsilon(1+C)}{\alpha}$$

Since $\epsilon>0$ was arbitrary, we have $m(E_\alpha)=0$ for all $\alpha>0$. Now let $E=\bigcup_1^\infty E_{1/n}$ then if $x\not\in E$ we have $\limsup |A_rf(x)-f(x)|=0$ with $m(E)\le \sum_n m(E_{1/n})=0$. Hence, $A_rf(x)\to f(x)$ for a.e. $x\in \mathbb{R}^n$.

주 : $\lim_{r\to 0}A_r f(x)=f(x)$를 보이고 싶지만, 좌변의 극한이 존재하는지 알 수 없기 때문에 $\limsup$을 이용하여 증명했다.

This result can be rephrased as follows : if $f\in L^1_\text{loc}$ we have

$$\lim_{r\to 0}\frac{1}{m(B(r, x))}\int_{B(r, x)}[f(y)-f(x)]dy=0\;\;\text{for a.e. }x$$

Now we prove somewhat stronger version of **Theorem 3.18.** Let us define the Lebesgue set $L_f$ of $f$ by

$$L_f=\Bigg\{x:\lim_{r\to 0}\frac{1}{m(B(r, x))}\int_{B(r, x)}|f(y)-f(x)|dy=0\Bigg\}$$

주 : 위의 remark에서 integrand가 절댓값으로 바뀌었다.

**Theorem 3.20.** If $f\in L^1_\text{loc}$, then $m((L_f)^C)=0$.

**proof.** For each $c\in\mathbb{C}$, we can apply **Theorem 3.18.** to $g_c(x)=|f(x)-c|$ to conclude that, except on a Lebesgue null set $E_c$ we have

$$\lim_{r\to 0}\frac{1}{m(B(r, x))}\int_{B(r, x)}|f(y)-c|dy=|f(x)-c|$$

주 : $f\in L^1_\text{loc}$일 때 $|f(x)-c|\in L^1_\text{loc}$임은 명백하다.

Now let $D$ be a countable dense subset of $\mathbb{C}$ and let $E=\bigcup_{c\in D}E_c$ then $m(E)=0$ and if $x\not\in E$, $\forall\epsilon>0, \exists c\in D$ with $|f(x)-c|<\epsilon$ so that $|f(y)-f(x)|<|f(y)-c|+\epsilon$. Then

$$\begin{aligned}\limsup_{r\to 0}\frac{1}{m(B(r, x))}\int_{B(r, x)}|f(y)-f(x)|dy&<\limsup_{r\to 0}\frac{1}{m(B(r, x))}\int_{B(r, x)}(|f(y)-c|+\epsilon) dy\\
&=|f(x)-c|+\epsilon\\
&<2\epsilon\end{aligned}$$

Now since $\epsilon$ was arbitrary, we get $x\in L_f$ so $(L_f)^C\subset E\Rightarrow m((L_f)^C)=0$.

Finally, we consider families of sets more general than balls. A family $\{E_r\}_{r>0}$ of Borel subsets of $\mathbb{R}^n$ is said to shrink nicely to $x\in \mathbb{R}^n$ if

- $E_r\subset B(r, x)$ for each $r$ and
- there is a constant $\alpha>0$, independent of $r$, such that $m(E_r)>\alpha m(B(r, x))$.

Here, the sets $E_r$ need not contain $x$ itself. For example, if $U$ is any Borel subset of $B(1, 0)$ such that $m(U)>0$ and $E_r=\{x+ry : y\in U\}$ then $\{E_r\}$ shirinks nicely to $x$.

주 : 간단히, $B(1, 0)=(-1, 1)\subset\mathbb{R}$이고 $U=(1/3, 1/2)$라고 하자. 그러면 $E_r=(x+r/3, x+r/2)$이고 이건 $r\to 0$일 때 $x$로 '잘' 다가간다 (shirinks nicely).
주2 : 두 번째 조건, $m(E_r)>\alpha m(B(r, x))$인 $\alpha>0$이 존재한다는 조건은 $E_r$의 '부피'가 항상 $B(r, x)$의 '부피'에 일정 비율로서 존재해야 한다는 것이다. 단순히 $m(E_r)>0$으로만 조건을 주면, 예를 들어 3차원일 때 $r<1$인 작은 $r$에 대해 $B(r, 0)\supset E_r$을 가로와 세로의 길이가 $r^2$인 $xy$ 평면 위의 직사각형으로 주면 $r\to 0$일 때 $m(E_r)/m(B(r, x))\to 0$이 된다. 이러면 나중에 문제가 생긴다. 우리가 바라는건, $m(E_r)\sim r^3$ 정도인 것이다. 이를 위해 $m(E_r)$과 $m(B(r, x))$의 차이가 상수배 정도가 되도록 조건을 준 것이다.

**Theorem 3.21. (The Lebesgue Differentiation Theorem)** Suppose $f\in L^1_\text{loc}$. For every $x\in L_f$ (in particular, almost every $x\in\mathbb{R}^n$) we havde

$$\lim_{r\to 0}\frac{1}{m(E_r)}\int_{E_r}|f(y)-f(x)|dy=0\text{ and }\lim_{r\to 0}\frac{1}{m(E_r)}\int_{E_r}f(y)dy=f(x)$$

for every family $\{E_r\}_{r>0}$ that shirinks nicely to $x$.

**proof.** For some $\alpha>0$ we have

$$\begin{aligned} \frac{1}{m(E_r)}\int_{E_r}|f(y)-f(x)|dy&\le\frac{1}{m(E_r)}\int_{B(r, x)}|f(y)-f(x)|dy\\
&\le\frac{1}{\alpha m(B(r, x))}\int_{B(r, x)}|f(y)-f(x)|dy\end{aligned}$$

hence as $r\to 0$ we get the desired results by **Theorem 3.20.**
