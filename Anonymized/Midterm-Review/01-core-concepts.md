# PSE Midterm: Core Concepts

STA219 - Probability and Statistics for Engineering (PSE), Fall 2026. Language: en-US. Updated October 27, 2026.

**Scope:** Chapters 1 and 2 in full, plus Chapter 3 through printed Page 58, inclusive (document page 66). This includes the central limit theorem (CLT), binomial normal approximation, and continuity correction. Detailed maximum/minimum distributions, the later multivariate normal section, and Chapter 4 are beyond the cutoff.

**Use:** Recall formulas together with their conditions, then apply them to the linked assignments. The exam is closed-book: no formula sheet; necessary standard normal probability values will be supplied. In this document, normal parameters are mean and **variance**, and exponential/Gamma parameters use a **rate**.

## 1. Events and Probability Rules

An event $A$ is a subset of the sample space $\Omega$. Use $A\cup B$ for at least one event, $A\cap B$ for both, $A^c$ for the complement, and $A\setminus B=A\cap B^c$ for $A$ without $B$.

$$
(A\cup B)^c=A^c\cap B^c,\qquad (A\cap B)^c=A^c\cup B^c.
$$

Probability axioms: nonnegativity, total probability one, and countable additivity for pairwise disjoint events. Consequences:

$$
\begin{gathered}
P(\Omega)=1,\quad P(\varnothing)=0,\quad 0\le P(A)\le1,\quad P(A^c)=1-P(A),\\
A\subseteq B\ \Longrightarrow\ P(A)\le P(B),\\
P(A\cup B)=P(A)+P(B)-P(A\cap B),\\
P(A\setminus B)=P(A)-P(A\cap B).
\end{gathered}
$$

Inclusion-exclusion alternates between single events, pairwise intersections, triple intersections, and so on:

$$
P\!\left(\bigcup_{i=1}^n A_i\right)=\sum_{k=1}^n(-1)^{k+1}\!\sum_{1\le i_1<\cdots<i_k\le n}P(A_{i_1}\cap\cdots\cap A_{i_k}).
$$

**Translate first:** neither is $(A\cup B)^c$; exactly one is $(A\cap B^c)\cup(A^c\cap B)$. An event of probability zero can still contain outcomes.

**Practice:** A1-Q1, A1-Q2.

## 2. Counting and Geometric Probability

For $k$ selections from $n$ distinct objects, take integer $n\ge1$, $k\ge0$; without replacement also requires $k\le n$:

| Sampling | Order matters | Order does not matter |
| --- | --- | --- |
| Without replacement | $n!/(n-k)!$ | $\binom nk=n!/[k!(n-k)!]$ |
| With replacement | $n^k$ | $\binom{n+k-1}{k}$ |

The last entry counts multisets. Uniform ordered draws do **not** generally make those multisets equally likely. Multiply counts for successive choices; add counts for disjoint cases.

Use the following ratios for equally likely finite outcomes and uniform geometric models, respectively:

$$
P(A)=\frac{\#A}{\#\Omega},\qquad P(A)=\frac{|A|}{|\Omega|}.
$$

For geometric models, specify what is chosen uniformly, draw the feasible region, and intersect it with the event. For shoe-pair selections, choose complete pairs, choose the remaining distinct pair sizes, then choose left/right shoes. For matching or birthday problems, consider inclusion-exclusion or the complement.

**Practice:** A1-Q3-Q6.

## 3. Conditional Probability and Bayes' Rule

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)},\quad P(B)>0;\qquad P(A\cap B)=P(A\mid B)P(B).
$$

$$
P\!\left(\bigcap_{i=1}^n A_i\right)=P(A_1)\prod_{i=2}^n P\!\left(A_i\mid\bigcap_{j<i}A_j\right).
$$

The chain rule requires its conditioning events to have positive probability. If $B_1,\ldots,B_m$ form a partition, total probability and Bayes' rule give:

$$
P(A)=\sum_i P(A\mid B_i)P(B_i),\qquad P(B_j\mid A)=\frac{P(A\mid B_j)P(B_j)}{\sum_i P(A\mid B_i)P(B_i)}.
$$

Use positive-probability partition cells; Bayes' denominator must be positive. $P(B_j)$ is the prior, $P(A\mid B_j)$ the likelihood, and $P(B_j\mid A)$ the posterior. In the two-child and Monty Hall problems, model how the observation was generated before choosing the conditioning event.

**Practice:** A1-Q2(3), A1-Q7, A1-Q8.

## 4. Independence and Reliability

$$
A\perp B\ \Longleftrightarrow\ P(A\cap B)=P(A)P(B).
$$

With positive conditioning probability, independence gives $P(A\mid B)=P(A)$. Independence also holds for the corresponding complements. Mutually exclusive events with positive probabilities are dependent. Mutual independence requires factorization for **every** subset of at least two events; pairwise independence alone is weaker.

Conditional independence given $C$, with $P(C)>0$, means:

$$
P(A\cap B\mid C)=P(A\mid C)P(B\mid C).
$$

Ordinary independence and conditional independence do not imply each other in general. Naive Bayes assumes the feature likelihoods factorize given the class.

For independent components with working probabilities $p_i$:

$$
R_{\mathrm{series}}=\prod_i p_i,\qquad R_{\mathrm{parallel}}=1-\prod_i(1-p_i).
$$

For a bridge or shared-component network, condition on a suitable component's working state and apply total probability; overlapping paths generally share failures.

**Practice:** A1-Q9; lecture checks on kinds of independence.

## 5. Distribution Descriptions and Moments

A random variable maps outcomes to real numbers; its support lists the values it can take. A probability mass function (PMF) assigns point probabilities; a probability density function (PDF) assigns density; a cumulative distribution function (CDF) records the probability at or below a threshold.

$$
\begin{gathered}
p_X(x)=P(X=x)\ge0,\quad \sum_xp_X(x)=1,\\
f_X(x)\ge0,\quad \int_{-\infty}^{\infty}f_X(x)\,dx=1,\qquad F_X(x)=P(X\le x).
\end{gathered}
$$

A CDF is nondecreasing and right-continuous, with limits $0$ and $1$ at negative and positive infinity. Write $F(a^-)=\lim_{x\uparrow a}F(x)$.

$$
\begin{gathered}
P(a<X\le b)=F(b)-F(a),\quad P(a\le X\le b)=F(b)-F(a^-),\\
P(X=a)=F(a)-F(a^-).
\end{gathered}
$$

For a continuous variable with density, $F(x)=\int_{-\infty}^x f(t)\,dt$ and $F'=f$ almost everywhere; if $f$ is continuous at $x$, then $F'(x)=f(x)$. Also, $P(X=x)=0$. A density can exceed $1$; probabilities are areas.

For integrable $g(X)$, use the original distribution directly:

$$
\mathbb E[g(X)]=\sum_xg(x)p_X(x)\quad\text{or}\quad \int_{-\infty}^{\infty}g(x)f_X(x)\,dx.
$$

Variance measures squared spread; standard deviation (SD) is its square root, in the original variable's units:

$$
\begin{gathered}
\operatorname{Var}(X)=\mathbb E[X^2]-(\mathbb EX)^2,\qquad \operatorname{SD}(X)=\sqrt{\operatorname{Var}(X)},\\
\mathbb E[aX+b]=a\mathbb EX+b,\quad \operatorname{Var}(aX+b)=a^2\operatorname{Var}(X),\\
\operatorname{SD}(aX+b)=|a|\operatorname{SD}(X).
\end{gathered}
$$

Finite expectation requires absolute integrability; the variance formulas assume a finite second moment. Linearity of expectation needs no independence. Construct all terminal cases of a stopped experiment, including the last allowed trial, before normalizing or taking moments. Sampling without replacement changes the remaining composition.

**Practice:** A2-Q1-Q4.

## 6. Discrete Distributions and Arrival Models

For Bernoulli/binomial distributions, $0\le p\le1$; for the geometric distribution, $0<p\le1$; for Poisson, $\lambda>0$.

| Distribution and meaning | Support | PMF | Mean | Variance |
| --- | --- | --- | --- | --- |
| Bernoulli$(p)$: one success indicator | $x=0,1$ | $p^x(1-p)^{1-x}$ | $p$ | $p(1-p)$ |
| Binomial$(n,p)$: successes in independent trials with the same $p$ | $k=0,\ldots,n$ | $\binom nkp^k(1-p)^{n-k}$ | $np$ | $np(1-p)$ |
| Geometric$(p)$: trial of first success | $k=1,2,\ldots$ | $p(1-p)^{k-1}$ | $1/p$ | $(1-p)/p^2$ |
| Poisson$(\lambda)$: event count | $k=0,1,\ldots$ | $e^{-\lambda}\lambda^k/k!$ | $\lambda$ | $\lambda$ |

**Poisson mode:** $p_X(k+1)/p_X(k)=\lambda/(k+1)$. If $\lambda$ is not an integer, the mode is $\lfloor\lambda\rfloor$; if $\lambda=m$ is a positive integer, both $m-1$ and $m$ are modes.

**Poisson approximation:** Binomial$(n,p)$ can be approximated by Poisson$(np)$ for large $n$ and small $p$. The lecture guideline is $n>100$, $p<0.05$. Binomial variance is $np(1-p)$, whereas the approximating Poisson variance is $np$.

**Rate and waiting time:** in a Poisson process with rate $\lambda$ per time unit, the count during time $t$ is Poisson$(\lambda t)$ and the next waiting time is Exp$(\lambda)$. Convert units before inserting the parameter.

**Practice:** A2-Q1-Q3, A2-Q5-Q8.

## 7. Continuous Distributions and Normal Calculations

Assume $a<b$, $\lambda>0$, and $\sigma>0$. Densities are zero outside the stated support. For $Z\sim N(0,1)$, write $\phi$ for its density and $\Phi$ for its CDF.

| Distribution | Support | Density | Mean | Variance |
| --- | --- | --- | --- | --- |
| Uniform$(a,b)$ | $a<x<b$ | $1/(b-a)$ | $(a+b)/2$ | $(b-a)^2/12$ |
| Exp$(\lambda)$, rate parameter | $x\ge0$ | $\lambda e^{-\lambda x}$ | $1/\lambda$ | $1/\lambda^2$ |
| Normal $N(\mu,\sigma^2)$ | $x\in\mathbb R$ | $\frac{1}{\sigma\sqrt{2\pi}}e^{-(x-\mu)^2/(2\sigma^2)}$ | $\mu$ | $\sigma^2$ |

$$
F_{\mathrm U}(x)=\begin{cases}0,&x\le a,\\(x-a)/(b-a),&a<x<b,\\1,&x\ge b,\end{cases}\qquad F_{\mathrm{Exp}}(x)=\begin{cases}0,&x<0,\\1-e^{-\lambda x},&x\ge0.\end{cases}
$$

**Memorylessness:** for geometric $K$ and exponential $T$, whenever the conditioning probability is positive:

$$
P(K>m+n\mid K>m)=P(K>n),\quad m,n\in\{0,1,\ldots\};\qquad P(T>s+t\mid T>s)=P(T>t),\quad s,t\ge0.
$$

**Exact geometric/exponential link:** if $T\sim\operatorname{Exp}(\lambda)$ and $\Delta>0$, then $K=\lceil T/\Delta\rceil$ is geometric with $p=1-e^{-\lambda\Delta}$; $p\approx\lambda\Delta$ for small $\Delta$. This uses the one-based geometric convention.

$$
Z=\frac{X-\mu}{\sigma}\sim N(0,1),\quad \phi(z)=\frac{e^{-z^2/2}}{\sqrt{2\pi}},\quad \Phi(z)=\int_{-\infty}^z\phi(u)\,du,\quad \Phi(-z)=1-\Phi(z).
$$

$$
P(a<X\le b)=\Phi\!\left(\frac{b-\mu}{\sigma}\right)-\Phi\!\left(\frac{a-\mu}{\sigma}\right).
$$

If $\Phi(z_\alpha)=\alpha$, the normal lower-tail cutoff is $x_\alpha=\mu+\sigma z_\alpha$. An upper-tail probability $\alpha$ uses $z_{1-\alpha}$. Standardize with the standard deviation, not the variance.

Recognition only: hypergeometric counts successes in simple random sampling without replacement from a finite population; negative binomial counts trials until a fixed number of successes; beta models a continuous variable on the unit interval. The Gamma waiting-time result is covered in Section 12 below.

**Practice:** A2-Q7-Q8; A3-Q1-Q3.

## 8. Transformations and Jensen's Inequality

For $Y=g(X)$, determine its support first. A CDF method always starts from the event $g(X)\le y$. For discrete transformations, combine all preimages:

$$
F_Y(y)=P(g(X)\le y),\qquad p_Y(y)=\sum_{x:\,g(x)=y}p_X(x).
$$

For a piecewise monotone differentiable transformation, sum over roots $x_i$ inside the original support, at values where the inverse branches are regular:

$$
f_Y(y)=\sum_{x_i:\,g(x_i)=y}\frac{f_X(x_i)}{|g'(x_i)|};\qquad Y=aX+b:\quad f_Y(y)=\frac1{|a|}f_X\!\left(\frac{y-b}{a}\right),\ a\ne0.
$$

Two useful nonmonotone cases for continuous variables are:

$$
f_{|X|}(y)=f_X(y)+f_X(-y),\quad y>0;\qquad f_{X^2}(y)=\frac{f_X(\sqrt y)+f_X(-\sqrt y)}{2\sqrt y},\quad y>0.
$$

For standard normal $Z$, $Z^2\sim\chi_1^2$, the chi-squared distribution with one degree of freedom introduced in the transformation example.

Take $f_X=0$ outside its support. A continuous input can also produce a discrete output: compute each mass as $P(g(X)=y)$ by integrating over the corresponding input region. To find $\mathbb E[g(X)]$, use Section 5 directly; deriving the transformed density is optional.

**Probability integral transform:** if $F_X$ is continuous, $F_X(X)\sim U(0,1)$. With an invertible CDF on the support, $U\sim U(0,1)$ gives $F_X^{-1}(U)$ the CDF $F_X$.

**Jensen:** when the expectations exist, convex $g$ gives the first inequality; concave $g$ reverses it:

$$
\mathbb E[g(X)]\ge g(\mathbb EX),\qquad \mathbb E[X^2]\ge(\mathbb EX)^2,\qquad \mathbb E[\log X]\le\log\mathbb EX\quad(X>0).
$$

A twice-differentiable function is convex on an interval where its second derivative is nonnegative, and concave where it is nonpositive. Equality between a function of the mean and the mean of a function is automatic for affine functions, but not for general nonlinear functions.

**Kullback-Leibler (KL) divergence:** Jensen's inequality yields its nonnegativity. Equality holds exactly when the densities agree almost everywhere; the divergence may be infinite when the second density is zero where the first has positive mass.

$$
D_{\mathrm{KL}}(p\Vert q)=\int p(x)\log\frac{p(x)}{q(x)}\,dx\ge0.
$$

**Practice:** A3-Q4-Q7; Chapter 2, printed Pages 62-65 for Jensen/KL.

## 9. Joint, Marginal, and Conditional Distributions

$$
F_{XY}(x,y)=P(X\le x,Y\le y),\qquad F_X(x)=F_{XY}(x,+\infty),\quad F_Y(y)=F_{XY}(+\infty,y).
$$

$$
P(a<X\le b,c<Y\le d)=F_{XY}(b,d)-F_{XY}(a,d)-F_{XY}(b,c)+F_{XY}(a,c).
$$

A valid joint CDF gives nonnegative probabilities for these rectangles; increasing in each coordinate alone is insufficient. In particular, $F_{XY}(+\infty,y)=F_Y(y)$, which need not be $1$.

$$
\begin{gathered}
\sum_x\sum_y p_{XY}(x,y)=1,\quad p_X(x)=\sum_y p_{XY}(x,y),\\
\iint_D f_{XY}(x,y)\,dx\,dy=1,\quad f_X(x)=\int_{-\infty}^{\infty}f_{XY}(x,y)\,dy.
\end{gathered}
$$

Masses/densities are nonnegative; integrate the zero-extended density over its full support $D$. Obtain the other marginal by exchanging the roles of the variables.

$$
p_{X\mid Y}(x\mid y)=\frac{p_{XY}(x,y)}{p_Y(y)},\qquad f_{X\mid Y}(x\mid y)=\frac{f_{XY}(x,y)}{f_Y(y)},\qquad f_{XY}=f_{X\mid Y}f_Y.
$$

Use conditional ratios where the denominator is positive. A conditional density given $Y=y$ is meaningful even though a continuous $Y$ has $P(Y=y)=0$; it is defined through densities. For an event region $A$, integrate over $D\cap A$, splitting the region if necessary.

**Practice:** A3-Q8-Q10.

## 10. Independence, Covariance, and Correlation

Random variables are independent exactly when their joint CDF factorizes for every pair of thresholds. For discrete variables the PMF factorizes everywhere; for variables with a joint density the density factorizes almost everywhere:

$$
F_{XY}=F_XF_Y;\qquad p_{XY}=p_Xp_Y;\qquad f_{XY}=f_Xf_Y.
$$

Include the density's zero region in this check. A separable-looking expression restricted to a triangular or circular support does not by itself establish independence. For joint moments, integrate $g(x,y)f_{XY}(x,y)$ or sum $g(x,y)p_{XY}(x,y)$.

$$
\operatorname{Cov}(X,Y)=\mathbb E[XY]-\mathbb EX\,\mathbb EY,\qquad \rho_{XY}=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y},\qquad -1\le\rho_{XY}\le1.
$$

Assume finite second moments; correlation requires $\sigma_X,\sigma_Y>0$. Covariance is symmetric and bilinear, constants have zero covariance, and $\operatorname{Cov}(X,X)=\operatorname{Var}(X)$.

$$
\begin{gathered}
\operatorname{Var}(aX+bY)=a^2\operatorname{Var}(X)+b^2\operatorname{Var}(Y)+2ab\operatorname{Cov}(X,Y),\\
\operatorname{Cov}(aX+bY,cX+dY)=ac\operatorname{Var}(X)+bd\operatorname{Var}(Y)+(ad+bc)\operatorname{Cov}(X,Y),\\
\operatorname{Var}\!\left(\sum_i a_iX_i\right)=\sum_i a_i^2\operatorname{Var}(X_i)+2\sum_{i<j}a_ia_j\operatorname{Cov}(X_i,X_j).
\end{gathered}
$$

Independence implies zero covariance and, for integrable functions, $\mathbb E[g(X)h(Y)]=\mathbb E[g(X)]\mathbb E[h(Y)]$. Zero covariance alone does not imply independence. Correlation measures a **linear** relationship; $|\rho|=1$ means an affine relation holds with probability one. Positive rescaling preserves correlation; a negative rescaling of one variable flips its sign.

**Best linear prediction**, assuming positive variances: the predictor and minimum mean squared error (MSE) are:

$$
\widehat Y=\mathbb EY+\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(X)}(X-\mathbb EX),\qquad \min_{a,b}\mathbb E[(Y-a-bX)^2]=\operatorname{Var}(Y)(1-\rho_{XY}^2).
$$

For portfolio-style questions, write the variance of the weighted return, then minimize that quadratic subject to the permitted weights.

**Practice:** A4-Q1-Q4; Chapter 3 linear prediction example.

## 11. Conditional Expectation and Total Expectation

Assume the variable whose conditional expectation is taken is integrable. Calculate from its conditional distribution:

$$
g(y)=\mathbb E[X\mid Y=y]=\sum_x x\,p_{X\mid Y}(x\mid y)\quad\text{or}\quad\int x\,f_{X\mid Y}(x\mid y)\,dx.
$$

The value $g(y)$ is a number; $\mathbb E[X\mid Y]=g(Y)$ is a random variable. If $X$ and $Y$ are independent, this random variable is the constant $\mathbb EX$. The law of total expectation gives:

$$
\mathbb EX=\mathbb E[\mathbb E(X\mid Y)]=\sum_y g(y)p_Y(y)\quad\text{or}\quad\int g(y)f_Y(y)\,dy.
$$

For a payoff $Z=h(X,Y)$, fix one variable, integrate the piecewise payoff against the conditional density of the other, then average over the first. If a branch restarts the same experiment, its conditional expected duration is the time already spent plus the original unknown expectation; solve the resulting equation.

**Practice:** A4-Q6; trapped-miner slide example.

## 12. Sums: Convolution and Exact Results

For $S=X+Y$, sum or integrate along the line $x+y=s$:

$$
p_S(s)=\sum_xp_{XY}(x,s-x),\qquad f_S(s)=\int_{-\infty}^{\infty}f_{XY}(x,s-x)\,dx.
$$

Under independence, replace the joint mass/density by the product of the marginals. The integration range contains exactly the values for which both factors are supported.

$$
f_S(s)=\int f_X(x)f_Y(s-x)\,dx;\qquad X\in(a,b),\ Y\in(c,d):\quad \max(a,s-d)<x<\min(b,s-c).
$$

An empty integration interval gives zero. For two independent unit-uniform variables:

$$
X,Y\sim U(0,1),\ X\perp Y:\qquad f_{X+Y}(s)=\begin{cases}s,&0<s\le1,\\2-s,&1<s<2,\\0,&s\notin(0,2).\end{cases}
$$

**Independent normal variables:** if $X_i\sim N(\mu_i,\sigma_i^2)$, a nontrivial linear combination is exactly normal, for any sample size:

$$
\sum_i a_iX_i\sim N\!\left(\sum_i a_i\mu_i,\ \sum_i a_i^2\sigma_i^2\right).
$$

**Independent Poisson variables:** if $X_i\sim\operatorname{Poisson}(\lambda_i)$, then:

$$
\sum_i X_i\sim\operatorname{Poisson}\!\left(\sum_i\lambda_i\right).
$$

An arbitrary weighted sum need not be Poisson: $2X$ only takes even values. Independent Bernoulli variables with the same success probability sum to a binomial variable.

**Independent exponential variables with the same rate:** for $T_i\sim\operatorname{Exp}(\lambda)$ and integer $r\ge1$, their sum is Gamma with shape $r$ and rate $\lambda$:

$$
S_r=\sum_{i=1}^r T_i:\qquad f_{S_r}(s)=\frac{\lambda^r s^{r-1}e^{-\lambda s}}{(r-1)!},\ s>0;\qquad \mathbb ES_r=\frac r\lambda,\quad \operatorname{Var}(S_r)=\frac r{\lambda^2}.
$$

The Gamma density is zero outside the positive half-line. It describes the waiting time to the specified arrival number.

**Practice:** A4-Q5, A4-Q7; Chapter 3, printed Pages 43-50.

## 13. Central Limit Theorem and Normal Approximation

Let $X_1,\ldots,X_n$ be independent and identically distributed (i.i.d.), with $\mathbb EX_i=\mu$ and $0<\operatorname{Var}(X_i)=\sigma^2<\infty$. Set $S_n=\sum_iX_i$ and $\overline X_n=S_n/n$. The CLT states:

$$
\frac{S_n-n\mu}{\sigma\sqrt n}=\frac{\sqrt n(\overline X_n-\mu)}{\sigma}\xrightarrow{d}N(0,1).
$$

$$
S_n\ \overset{\mathrm{approx}}{\sim}\ N(n\mu,n\sigma^2),\qquad \overline X_n\ \overset{\mathrm{approx}}{\sim}\ N(\mu,\sigma^2/n).
$$

For a continuous total, $P(S_n>t)\approx1-\Phi((t-n\mu)/(\sigma\sqrt n))$. The summands themselves need not be normal. The lecture's $n\ge30$ guideline is a heuristic, not a universal accuracy guarantee. Non-i.i.d. generalizations require additional conditions. If the independent summands are already normal, use the exact result in Section 12.

For $X\sim\operatorname{Binomial}(n,p)$ with $0<p<1$, use a normal variable with $\mu=np$ and $\sigma=\sqrt{np(1-p)}$ when both expected successes and failures are sufficiently large. A large $n$ alone is insufficient when $p$ is extreme.

### Continuity correction: fix the integer event first

For integer $k,l$, use the following approximations with the binomial mean and standard deviation above:

| Discrete event | Normal approximation |
| --- | --- |
| $P(X\le k)$ | $\Phi((k+0.5-\mu)/\sigma)$ |
| $P(X<k)=P(X\le k-1)$ | $\Phi((k-0.5-\mu)/\sigma)$ |
| $P(X\ge k)$ | $1-\Phi((k-0.5-\mu)/\sigma)$ |
| $P(X>k)=P(X\ge k+1)$ | $1-\Phi((k+0.5-\mu)/\sigma)$ |
| $P(k\le X\le l)$ | $\Phi((l+0.5-\mu)/\sigma)-\Phi((k-0.5-\mu)/\sigma)$ |
| $P(X=k)$ | $\Phi((k+0.5-\mu)/\sigma)-\Phi((k-0.5-\mu)/\sigma)$ |

**Cutoff example:** fewer than $50$ means $X\le49$, so the corrected upper boundary is $49.5$. Apply the correction to a continuous approximating variable; it is not a change in the original discrete distribution.

**Capacity questions:** translate the requirement into $P(\text{demand}\le C)\ge\alpha$, find the appropriate lower-tail normal quantile, apply any count correction, and round to feasible units. If each occupied room uses $c$ units of power, capacity $C$ supports at most $\lfloor C/c\rfloor$ occupied rooms.

**Practice:** A4-Q8-Q9; Chapter 3, printed Pages 51-58.

## Quick Method Selection

| Problem cue | Start with |
| --- | --- |
| At least one; neither | Complement or event algebra |
| Overlapping matches or pairs | Counting plus inclusion-exclusion |
| Observed symptom, test result, selected child | Observation mechanism, total probability, then Bayes |
| Unknown distribution constants | Normalization plus given moments or independence |
| Function of a variable | Support, CDF, then derivative; or direct expectation |
| Joint density on a region | Draw support, then integrate |
| Linear combinations; correlation | Covariance bilinearity and variance expansion |
| Piecewise profit; restarting experiment | Condition on a useful variable or first step |
| Sum of a few specified variables | Exact sum result or convolution |
| Many nonnormal summands; large count | CLT or count approximation; check assumptions and endpoints |

Before finishing a solution, check the support, normalization, conditioning denominators, units, independence assumptions, variance-to-standard-deviation conversion, integer endpoints, and whether an equality should be an approximation.

## Sources and Assignment IDs

The 13 sections follow the review outline. Slide page references mean the page numbers printed on the slides. A source ID such as `A3-Q6(2)` means Assignment 3, Question 6, part 2. These notes summarize the verified scope and use the original problem statements as practice anchors.

| Source | Range |
| --- | --- |
| [Review outline](<00-review-outline.md>) | 13 review modules |
| Chapter 1 | Entire chapter |
| Chapter 2 | Entire chapter |
| Chapter 3 | Through printed Page 58 / document page 66 |
| Assignment 1 | A1-Q1-Q9 |
| Assignment 2 | A2-Q1-Q8 |
| Assignment 3 | A3-Q1-Q10 |
| Assignment 4 | A4-Q1-Q9 |
