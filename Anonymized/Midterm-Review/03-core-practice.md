# PSE Midterm Core Practice

This Probability and Statistics for Engineering (PSE) set draws mainly on representative assignment problems, with a few concept checks adapted from the lecture slides. It covers Chapters 1 and 2 and Chapter 3 through printed Page 58, including the central limit theorem. Questions are adapted and attributed to their sources.

The exam has 6 true/false questions, 6 fill-in-the-blank questions, and 6 long-answer problems. This curated study set has 6 true/false questions, 6 fill-in-the-blank questions, and 16 selected problems for topic-by-topic review. Work through Part I before consulting the solutions in Part II. The exam is closed-book; bring your own calculator. No formula sheet is provided, and necessary standard normal probabilities will be given.

Notation: A probability mass function (PMF) gives probabilities of discrete values; a probability density function (PDF) gives continuous probabilities through integration; a cumulative distribution function (CDF) gives the probability of a value at or below its argument. $\Phi$ is the standard normal CDF. Independent and identically distributed (i.i.d.) variables are mutually independent and share a distribution. The central limit theorem (CLT) describes the asymptotic normality of suitably standardized sums of i.i.d. variables. Kullback–Leibler (KL) divergence measures a difference between probability distributions.

## Coverage Map

| Outline topic | Suggested items |
| --- | --- |
| 3.1 Events and probability rules | P01 |
| 3.2 Counting and geometric probability | B1, P02–P03 |
| 3.3 Conditional probability and Bayes’ rule | P04 |
| 3.4 Independence and reliability | T1–T2, B2, P05 |
| 4.1 Random variables and moments | P06–P07 |
| 4.2 Discrete distributions and waiting times | P06, P08 |
| 4.3 Continuous distributions and normal calculations | P08–P09 |
| 4.4 Transformations, expectations, and Jensen’s inequality | P07, P10 |
| 5.1 Joint, marginal, and conditional distributions | P11 |
| 5.2 Independence, covariance, and correlation | P12 |
| 5.3 Conditional expectation and total expectation | P11, P13 |
| 5.4 Sums and exact distributions | P14 |
| 5.5 Central limit theorem and normal approximation | P15–P16 |

## Part I: Questions

### A. True/False

#### T1

**Source:** Lecture Chapter 1, independence and mutually exclusive events (adapted)

True or false? If events $A$ and $B$ are mutually exclusive and both have positive probability, then they are independent.

#### T2

**Source:** Lecture Chapter 1, conditional independence (adapted)

True or false? If $A$ and $B$ are independent, then they remain independent conditional on every event $C$ with $P(C)>0$.

#### T3

**Source:** Chapter 2 slides: continuous distributions

True or false: A probability density function (PDF) is always at most $1$ at every point.

#### T4

**Source:** Chapter 2 slides: variance and Jensen's inequality

True or false: For every random variable $X$ with finite second moment, $\mathbb E[X^2]\ge (\mathbb E[X])^2$.

#### T5

**Source:** Chapter 3, joint cumulative distribution functions

True or false: If $F_{XY}(x,y)$ is a joint cumulative distribution function (CDF), then for every real $y$, $\lim_{x\to\infty}F_{XY}(x,y)=1$.

#### T6

**Source:** Chapter 3, central limit theorem

True or false: The central limit theorem (CLT) says that, for independent and identically distributed random variables with finite positive variance, the standardized sum has exactly the standard normal distribution for every positive sample size $n$.

### B. Fill in the Blanks

#### B1

**Source:** Assignment 1, Question 3 (adapted)

Choose $k$ times from $n$ distinct types, with replacement. The number of ordered sequences is ______; the number of unordered multisets of size $k$ is ______.

#### B2

**Source:** Lecture Chapter 1, pairwise and mutual independence (adapted)

Toss two independent fair coins. Let $A$ be the event that the first coin is heads, $B$ the event that the second coin is heads, and $C$ the event that the two outcomes match. Fill in $P(A\cap B\cap C)=$ ______ and $P(A)P(B)P(C)=$ ______.

#### B3

**Source:** Adapted from Assignment 2, Q6 and Chapter 2 slides: insurance example and Poisson approximation

Let $X\sim\operatorname{Binomial}(2500,0.002)$. In the Poisson approximation $X\approx\operatorname{Poisson}(\lambda)$, the parameter is $\lambda=\underline{\qquad}$.

#### B4

**Source:** Assignment 2, Q7–Q8; Chapter 2 slides: exponential memorylessness

Let $T\sim\operatorname{Exp}(\lambda)$ with rate $\lambda>0$. For $s,t\ge0$, $P(T>s+t\mid T>s)=\underline{\qquad}$.

#### B5

**Source:** Chapter 3, joint cumulative distribution functions

Let $F_{XY}(x,y)=P(X\le x,Y\le y)$ and $a<b$, $c<d$. Fill in the expression for $P(a<X\le b,\ c<Y\le d)$ using values of $F_{XY}$.

#### B6

**Source:** Chapter 3, normal approximation and continuity correction

An integer-valued random variable $X$ is approximated by a normal distribution with mean $\mu$ and standard deviation $\sigma>0$. Let $\Phi$ be the standard normal CDF. Fill in $c$ in $P(X<50)\approx\Phi((c-\mu)/\sigma)$ using a continuity correction.

### C. Selected Problems

#### P01

**Source:** Assignment 1, Question 1 (adapted)

A computer may have a motherboard fault $M$ or a hard-drive fault $H$. Suppose $P(M)=0.40$, $P(H)=0.30$, and $P(M\cap H)=0.15$. Find the probability that (a) neither fault occurs and (b) exactly one fault occurs.

#### P02

**Source:** Assignment 1, Questions 4–5 (adapted)

There are $n$ distinct pairs of shoes, with two distinct shoes in each pair. Select $2k$ shoes uniformly without replacement, where $n,k$ are positive integers and $2k<n$. Find the probabilities of (a) selecting no complete pair and (b) selecting exactly one complete pair. (c) Separately, four couples are randomly paired for a dance using a uniformly random one-to-one matching between the four men and four women. Find the probability that at least one original couple is matched.

#### P03

**Source:** Assignment 1, Question 6 (adapted) 

Let $X$ and $Y$ be independent and uniformly distributed on $[0,1]$. Find $P(X+Y<7/5)$.

#### P04

**Source:** Assignment 1, Questions 7–8 (adapted)

(a) In a group of symptomatic patients, the probability of a disease is $0.001$. A test is positive with probability $0.95$ for a patient who has the disease, and with probability $0.001$ for a patient who does not. A randomly selected patient tests positive. Find the probability that this patient has the disease. (b) In a two-child family, each child is independently equally likely to be a boy or girl. One of the two children is selected uniformly at random, and the selected child is observed to be a boy. Find the probability that the other child is also a boy.

#### P05

**Source:** Assignment 1, Question 9

Five components fail independently, each with probability $0.3$. Components 1, 2, and 3 are connected in parallel; this subsystem is connected in series with a second subsystem consisting of components 4 and 5 in parallel. A parallel subsystem works if at least one of its components works, and the system works if both subsystems work. Find the system reliability.

#### P06

**Source:** Assignment 2, Q1

In each game Fischer wins with probability $0.4$, Spassky wins with probability $0.3$, and the game is drawn with probability $0.3$. Games are independent. Play stops at the first win or after ten games, whichever occurs first. Let $D$ be the number of games played and let $F$ be the event that Fischer wins the match.

1. Find the probability mass function (PMF) of $D$.

2. Find $P(F)$.

#### P07

**Source:** Assignment 2, Q4; parts 2–3 adapted from Chapter 2 slides on Jensen and KL divergence

A continuous random variable $X$ has density $f(x)=ax+bx^2$ on $0<x<1$, and $f(x)=0$ elsewhere. Its mean is $\mathbb E[X]=2/3$.

1. Find $a$, $b$, $\mathbb E[X^2]$, and $\operatorname{Var}(X)$.

2. Find $\mathbb E[\ln X]$ and compare it with $\ln(\mathbb E[X])$ using Jensen's inequality.

3. Put $p(x)=f(x)$ and $q(x)=1$ on $0<x<1$. Calculate the Kullback–Leibler (KL) divergence $D_{\mathrm{KL}}(p\Vert q)=\int_0^1p(x)\ln\!\bigl(p(x)/q(x)\bigr)\,dx$ and explain why it is nonnegative.

#### P08

**Source:** Adapted from Assignment 2, Q7–Q8: waiting times; Chapter 2 slides: Poisson counts

Jobs arrive according to a Poisson process with rate $3$ per hour. Let $T$ be the waiting time in hours until the first arrival, and let $N(1)$ be the number of arrivals in the next hour.

1. Find $\mathbb E[T]$ in minutes and $P(T\le1/12)$.

2. Find $P(N(1)\ge2)$.

3. Divide time into consecutive five-minute intervals and let $K$ be the number of the first interval containing an arrival, starting with interval $1$. Find the distribution and probability mass function of $K$.

#### P09

**Source:** Assignment 3, Q3

An exam score is modeled by $X\sim N(72,\sigma^2)$, where $\sigma>0$ and $P(X>96)=0.023$. Let $\Phi$ be the standard normal cumulative distribution function (CDF).

1. Find $\sigma$.

2. Find $P(60<X<84)$. You may express your answers using $\Phi$ and $\Phi^{-1}$ or use standard normal probability values.

#### P10

**Source:** Assignment 3, Q5–Q6; Chapter 2 slides: inverse-CDF sampling

Let $Z\sim N(0,1)$ with cumulative distribution function $\Phi$. Define $Y_1=|Z|$, $Y_2=2Z^2+1$, and $U=\Phi(Z)$.

1. Find the cumulative distribution function and probability density of $Y_1$.

2. Find the cumulative distribution function and probability density of $Y_2$.

3. Find the distribution, mean, and variance of $U$.

4. Let $F$ be a continuous cumulative distribution function that is strictly increasing on its support, and let $V\sim\operatorname{Uniform}(0,1)$. Show how to generate a random variable with cumulative distribution function $F$ from $V$.

#### P11

**Source:** Assignment 3, Q10; joint-CDF and expectation parts added

Suppose the marginal probability density function (PDF) of $Y$ and the conditional density of $X$ given $Y=y$ are

$$
f_Y(y)=5y^4\quad(0<y<1),\qquad f_{X\mid Y}(x\mid y)=\frac{3x^2}{y^3}\quad(0<x<y<1).
$$

The density of $Y$ is zero outside its stated support; for each $0<y<1$, the conditional density is zero outside $0<x<y$.

(a) Find the joint density of $(X,Y)$ and the marginal density of $X$.

(b) Find $P(X>1/2)$ and $P(X\le1/2,Y\le3/4)$.

(c) Find $E[X\mid Y=y]$ for $0<y<1$ and $E[X]$.

#### P12

**Source:** Assignment 4, Q2 and Q4; two independent scenarios; Chapter 3, best affine predictor

(a) A pair $(X,Y)$ has the joint density

$$
f_{XY}(x,y)=1\quad\text{for }|y|<x<1,\qquad f_{XY}(x,y)=0\quad\text{otherwise}.
$$

Calculate $\operatorname{Cov}(X,Y)$ and $\rho_{XY}$. Are $X$ and $Y$ independent? Justify your answer.

(b) In a separate scenario, let $X$ and $Y$ be independent Poisson random variables, each with parameter $\lambda>0$. Put $U=2X+Y$ and $V=2X-Y$. Find $\operatorname{Var}(U)$, $\operatorname{Var}(V)$, $\operatorname{Cov}(U,V)$, and $\rho_{UV}$.

(c) In a third scenario, $X$ and $Y$ have finite second moments and positive variances. Let $\rho$ be their correlation coefficient. Find the affine predictor $a+bX$ that minimizes $E[(Y-a-bX)^2]$, and express its minimum mean squared error in terms of $\operatorname{Var}(Y)$ and $\rho$.

#### P13

**Source:** Assignment 4, Q6; extra-unit margin clarified using the lecture example; Chapter 3, Example 3.11

Weekly stock $X$ and demand $Y$ are independent and each is uniformly distributed on $[10,20]$ in a continuous model. Each unit sold from the original stock earns 1,000 yuan of profit. If demand exceeds stock, the business buys enough additional units to satisfy demand; each additionally purchased unit earns 500 yuan of profit. Unsold original stock contributes no profit. Let $Z$ be the total profit in yuan.

(a) Express $Z$ in terms of $X$ and $Y$, and find $E[Z\mid X=x]$ for $10\le x\le20$.

(b) Use the law of total expectation to find $E[Z]$.

(c) In a separate scenario adapted from Chapter 3, Example 3.11, a trapped miner chooses one of three doors with equal probability. Door 1 leads to safety in 3 hours; doors 2 and 3 return the miner to the starting point after 5 and 7 hours, respectively. At each return, the miner independently repeats the same choice rule. Find the expected time to safety.

#### P14

**Source:** Assignment 4, Q5 and Q7; convolution and sum of normal variables; Chapter 3, sum of independent Poisson variables

(a) Let $X$ and $Y$ be independent and uniform on $[0,1]$. Find the density of $S=X+Y$ by convolution and calculate $P(S\le1/2)$.

(b) In a separate scenario, independent normal repair times $T_1,T_2,T_3$ have means $45,50,75$ minutes and variances $10,12,14$ minutes squared, respectively. For $R=T_1+T_2+T_3$, find its distribution and $P(R\le180)$. Use $\Phi(5/3)\approx0.95221$.

(c) In another separate scenario, $A$ and $B$ are independent Poisson random variables with parameters $\lambda_1>0$ and $\lambda_2>0$. Find the distribution of $A+B$.

#### P15

**Source:** Assignment 4, Q8; independence explicitly assumed for the model

A set of 40 bulbs is used one at a time. Assume their lifetimes $T_1,\ldots,T_{40}$ are independent and each follows an exponential distribution with mean 25 days. Let $S=T_1+\cdots+T_{40}$ be the total operating time. Use the central limit theorem to approximate $P(S>900)$. You may use $\Phi(4/\sqrt{40})\approx0.73646$.

#### P16

**Source:** Assignment 4, Q9; exact binomial CDF values added for comparison

A building has 500 rooms. Each room is occupied independently with probability $0.8$. Each occupied room runs a 2-kilowatt (kW) air conditioner at the same time; unoccupied rooms use no air-conditioning power. Let $N$ be the number of occupied rooms, and let capacity $C=2k$ kW serve at most $k$ occupied rooms.

(a) Use a normal approximation with continuity correction to estimate the smallest integer $k$ for which $P(N\le k)\ge0.99$, and give the corresponding capacity. Use $\Phi^{-1}(0.99)\approx2.32635$.

(b) Given the exact binomial probabilities below, determine the exact minimum capacity and compare it with the approximation.

$$
P(N\le419)=0.98702578,\qquad P(N\le420)=0.99049358.
$$

## Part II: Solutions

### A. True/False

#### T1 — Solution

**False.** Mutual exclusion gives $P(A\cap B)=0$, while $P(A)P(B)>0$. Since $P(A\cap B)\ne P(A)P(B)$, the events are dependent.

#### T2 — Solution

**False.** Toss two independent fair coins. Let $A$ be the event that the first coin is heads, $B$ the event that the second coin is heads, and $C$ the event that exactly one coin is heads. Initially $A$ and $B$ are independent, but $P(A\mid C)=P(B\mid C)=1/2$ and $P(A\cap B\mid C)=0$. Thus conditional independence fails.

#### T3 — Solution

**False.** If $X\sim\mathrm{Uniform}(0,1/2)$, then its density is $f(x)=2$ for $0<x<1/2$. A density is not a point probability; it must be nonnegative and integrate to $1$.

#### T4 — Solution

**True.** $\operatorname{Var}(X)=\mathbb E[X^2]-(\mathbb E[X])^2\ge0$. Equality holds exactly when $X=\mathbb E[X]$ almost surely. It is also Jensen's inequality for the convex function $g(x)=x^2$.

#### T5 — Solution

**False.** By continuity of probability, the limit is $F_Y(y)=P(Y\le y)$, which need not be $1$. For example, if $Y$ is standard normal and $y=0$, the limit is $1/2$.

#### T6 — Solution

**False.** The theorem states convergence in distribution as $n\to\infty$, not exact normality at each finite $n$. For example, with independent Bernoulli$(1/2)$ variables and $n=1$, the standardized sum takes only the values $-1$ and $1$.

### B. Fill in the Blanks

#### B1 — Solution

The answers are $n^k$ and $\binom{n+k-1}{k}$. The first follows from the multiplication rule; the second follows by stars and bars. Unordered multisets need not be equally likely when ordered selections are uniform.

#### B2 — Solution

The answers are $1/4$ and $1/8$. The triple intersection contains only heads–heads, and each event has probability $1/2$. Each pair has intersection probability $1/4$, so these events are pairwise independent but not mutually independent.

#### B3 — Solution

$\boxed{5}$. Use $\lambda=np=2500(0.002)=5$; the Poisson law is an approximation to the binomial law here.

#### B4 — Solution

$\boxed{e^{-\lambda t}}$. By the exponential survival function, $P(T>s+t\mid T>s)=e^{-\lambda(s+t)}/e^{-\lambda s}=e^{-\lambda t}$.

#### B5 — Solution

Apply inclusion–exclusion to the four corners:

$$
P(a<X\le b,\ c<Y\le d)=F_{XY}(b,d)-F_{XY}(a,d)-F_{XY}(b,c)+F_{XY}(a,c).
$$

#### B6 — Solution

Since $X<50$ is equivalent to $X\le49$, the corrected boundary is $c=49.5$.

### C. Selected Problems

#### P01 — Solution

For (a), apply the complement rule and inclusion–exclusion:

$$
P(M^c\cap H^c)=1-P(M\cup H)=1-(0.40+0.30-0.15)=0.45.
$$

For (b), the two cases are disjoint:

$$
P((M\cap H^c)\cup(M^c\cap H))=P(M)+P(H)-2P(M\cap H)=0.40.
$$

#### P02 — Solution

There are $\binom{2n}{2k}$ equally likely unordered selections. For (a), choose $2k$ distinct pairs and then one shoe from each:

$$
P(\text{no pair})=\frac{\binom{n}{2k}2^{2k}}{\binom{2n}{2k}}.
$$

For (b), choose the complete pair, choose $2k-2$ other pairs, and choose one shoe from each:

$$
P(\text{one pair})=\frac{\binom{n}{1}\binom{n-1}{2k-2}2^{2k-2}}{\binom{2n}{2k}}.
$$

For (c), inclusion–exclusion applies to the four events that a particular original couple is matched. For any specified $j$ couples, the probability they all match is $(4-j)!/4!$:

$$
P(\text{at least one})=\sum_{j=1}^{4}(-1)^{j+1}\binom{4}{j}\frac{(4-j)!}{4!}=1-\frac12+\frac16-\frac1{24}=\frac58.
$$

#### P03 — Solution

The point $(X,Y)$ is uniform on the unit square. Its complement lies in the uppe r-right triangle whose two legs have length $3/5$. The boundary has probability zero, so

$$
P\left(X+Y<\frac75\right)=1-\frac12\left(\frac35\right)^2=\frac{41}{50}=0.82.
$$

#### P04 — Solution

(a) Let $D$ denote disease and $+$ a positive result. By Bayes’ theorem (using the disease prevalence in this group),

$$
P(D\mid +)=\frac{0.95\cdot 0.001}{0.95\cdot 0.001+0.001\cdot 0.999}=\frac{950}{1949}\approx 0.4874.
$$

(b) Ordered family types $BB$, $BG$, $GB$, and $GG$ each have probability $1/4$. The probability of selecting a boy is respectively $1$, $1/2$, $1/2$, and $0$. Conditioning on the actual observation mechanism gives

$$
P(BB\mid \text{observed boy})=\frac{(1/4)\cdot 1}{(1/4)\cdot1+(1/4)\cdot(1/2)+(1/4)\cdot(1/2)}=\frac12.
$$

If instead the only information were that the family has at least one boy, the answer would be $1/3$; that is a different observation rule.

#### P05 — Solution

The first parallel subsystem fails only if all three components fail, with probability $0.3^3$. The second fails with probability $0.3^2$. Because the subsystems use disjoint independent components, their working events are independent, giving

$$
P(\text{system works})=(1-0.3^3)(1-0.3^2)=0.88543.
$$

#### P06 — Solution

For $d=1,\ldots,9$, the first $d-1$ games are drawn and game $d$ has a winner. Reaching game $10$ requires nine draws; its final outcome can be any of the three possibilities. Thus

$$
P(D=d)=\begin{cases}0.7(0.3)^{d-1},&d=1,\ldots,9,\\(0.3)^9,&d=10,\\0,&\text{otherwise}.\end{cases}
$$

For Fischer to win in game $d$, the preceding games are draws and he wins that game. Therefore

$$
P(F)=\sum_{d=1}^{10}(0.3)^{d-1}(0.4)=\frac{0.4}{0.7}\bigl(1-0.3^{10}\bigr)\approx0.571425.
$$

As a check, the match ends with ten draws with probability $0.3^{10}$; otherwise one of the players wins.

#### P07 — Solution

Normalization and the given mean give

$$
\frac a2+\frac b3=1,\qquad \frac a3+\frac b4=\frac23\quad\Longrightarrow\quad a=2,\ b=0.
$$

Consequently $f(x)=2x$ on $0<x<1$, and

$$
\mathbb E[X^2]=\int_0^1 2x^3\,dx=\frac12,\qquad \operatorname{Var}(X)=\frac12-\left(\frac23\right)^2=\frac1{18}.
$$

Since $\ln x$ is concave, Jensen's inequality gives

$$
\mathbb E[\ln X]=\int_0^1 2x\ln x\,dx=-\frac12\le\ln\!\left(\frac23\right)=\ln(\mathbb E[X]).
$$

For the divergence,

$$
D_{\mathrm{KL}}(p\Vert q)=\int_0^1 2x\ln(2x)\,dx=\ln2-\frac12\approx0.193147.
$$

Its nonnegativity also follows from Jensen: under $X\sim p$, set $R=q(X)/p(X)$. Here $\mathbb E_p[R]=\int_0^1q(x)\,dx=1$, and convexity of $-\ln$ gives $D_{\mathrm{KL}}(p\Vert q)=\mathbb E_p[-\ln R]\ge-\ln(\mathbb E_p[R])=0$.

#### P08 — Solution

$T\sim\operatorname{Exp}(3)$ when time is in hours, so $\mathbb E[T]=1/3$ hour $=20$ minutes and $P(T\le1/12)=1-e^{-1/4}\approx0.221199$.

Also $N(1)\sim\operatorname{Poisson}(3)$, hence

$$
P\bigl(N(1)\ge2\bigr)=1-P\bigl(N(1)=0\bigr)-P\bigl(N(1)=1\bigr)=1-4e^{-3}\approx0.800852.
$$

Five minutes is $1/12$ hour. For $k=1,2,\ldots$, the event $K=k$ is $(k-1)/12<T\le k/12$, apart from the probability-zero boundary at $T=0$. Taking the difference of survival probabilities yields

$$
P(K=k)=e^{-(k-1)/4}\bigl(1-e^{-1/4}\bigr),\qquad k=1,2,\ldots.
$$

Thus $K\sim\operatorname{Geometric}(1-e^{-1/4})$, with support starting at $1$.

#### P09 — Solution

Standardization gives $\Phi(24/\sigma)=0.977$. Treating the stated $0.023$ as exact,

$$
z=\Phi^{-1}(0.977)\approx1.995393,\qquad \sigma=\frac{24}{z}\approx12.027704.
$$

The interval is symmetric around the mean, so

$$
P(60<X<84)=2\Phi\!\left(\frac{12}{\sigma}\right)-1\approx0.681574.
$$

If a table rounds $\Phi^{-1}(0.977)$ to $2$, the common approximation is $\sigma\approx12$ and $P(60<X<84)\approx2\Phi(1)-1\approx0.682689$.

#### P10 — Solution

For $y\ge0$, $Y_1\le y$ is equivalent to $-y\le Z\le y$. Differentiate the resulting distribution function:

$$
F_{Y_1}(y)=\begin{cases}0,&y<0,\\2\Phi(y)-1,&y\ge0,\end{cases}\qquad f_{Y_1}(y)=\sqrt{\frac2\pi}e^{-y^2/2}\quad(y>0).
$$

For $y>1$, $Y_2\le y$ is equivalent to $-\sqrt{(y-1)/2}\le Z\le\sqrt{(y-1)/2}$. Therefore

$$
F_{Y_2}(y)=\begin{cases}0,&y\le1,\\2\Phi\!\left(\sqrt{\frac{y-1}{2}}\right)-1,&y>1,\end{cases}\qquad f_{Y_2}(y)=\frac{e^{-(y-1)/4}}{2\sqrt\pi\sqrt{y-1}}\quad(y>1).
$$

Both densities are zero below their respective supports; their values at the endpoints can be assigned arbitrarily. The supports are $[0,\infty)$ and $[1,\infty)$, respectively.

For $0<u<1$, $P(U\le u)=P(Z\le\Phi^{-1}(u))=u$. Hence $U\sim\operatorname{Uniform}(0,1)$, $\mathbb E[U]=1/2$, and $\operatorname{Var}(U)=1/12$.

Set $W=F^{-1}(V)$. For every real $x$, $P(W\le x)=P(V\le F(x))=F(x)$, so $W$ has the desired distribution. This is inverse-CDF sampling.

#### P11 — Solution

(a) Multiply the marginal and conditional densities, then integrate over $x<y<1$:

$$
f_{XY}(x,y)=15x^2y\quad(0<x<y<1),\qquad f_X(x)=\frac{15}{2}x^2(1-x^2)\quad(0<x<1).
$$

Both densities are zero outside their stated supports.

(b) The first probability comes from the marginal density:

$$
P(X>1/2)=\int_{1/2}^{1}\frac{15}{2}x^2(1-x^2)\,dx=\frac{47}{64}.
$$

For the joint probability, split at $y=1/2$: for smaller $y$, the condition on $X$ is automatic; for larger $y$, use the conditional CDF.

$$
P(X\le1/2,Y\le3/4)=\int_0^{1/2}5y^4\,dy+\int_{1/2}^{3/4}5y^4\left(\frac{1/2}{y}\right)^3\,dy=\frac{33}{256}.
$$

(c) Integrate the conditional density and apply the law of total expectation. Here $E[Y]=5/6$.

$$
E[X\mid Y=y]=\int_0^y x\frac{3x^2}{y^3}\,dx=\frac{3y}{4},\qquad E[X]=E[E[X\mid Y]]=\frac34\cdot\frac56=\frac58.
$$

#### P12 — Solution

(a) Integrating over the triangular support gives

$$
f_X(x)=2x\ (0<x<1),\quad f_Y(y)=1-|y|\ (|y|<1),\quad E[X]=\frac23,\quad E[Y]=E[XY]=0.
$$

Symmetry in $y$ makes both $E[Y]$ and $E[XY]$ zero. Direct integration then gives

$$
\operatorname{Cov}(X,Y)=0,\quad \operatorname{Var}(X)=\frac1{18},\quad \operatorname{Var}(Y)=\frac16,\quad \rho_{XY}=0.
$$

The variables are nevertheless dependent: the joint support excludes the event below, while its marginal probabilities are both positive.

$$
P(X<1/4,Y>1/2)=0,\qquad P(X<1/4)P(Y>1/2)=\frac1{16}\cdot\frac18=\frac1{128}>0.
$$

(b) Independence and $\operatorname{Var}(X)=\operatorname{Var}(Y)=\lambda$ give

$$
\operatorname{Var}(U)=5\lambda,\quad \operatorname{Var}(V)=5\lambda,\quad \operatorname{Cov}(U,V)=3\lambda,\quad \rho_{UV}=\frac35.
$$

(c) Write $\mu_X=E[X]$, $\mu_Y=E[Y]$, and $\sigma_{XY}=\operatorname{Cov}(X,Y)$. Expanding and minimizing the quadratic gives

$$
a=\mu_Y-b\mu_X,\qquad b=\frac{\sigma_{XY}}{\operatorname{Var}(X)},\qquad \min_{a,b}E[(Y-a-bX)^2]=\operatorname{Var}(Y)(1-\rho^2).
$$

The positive variance of $X$ makes the slope unique; the positive variance of $Y$ makes $\rho$ well-defined.

#### P13 — Solution

The profit is

$$
Z=\begin{cases}1000Y,&Y\le X,\\1000X+500(Y-X),&Y>X.\end{cases}
$$

Because $Y$ is independent of $X$, its conditional density remains $1/10$ on $[10,20]$. Thus

$$
E[Z\mid X=x]=\frac1{10}\left[\int_{10}^{x}1000y\,dy+\int_x^{20}500(x+y)\,dy\right]=5000+1000x-25x^2,\quad 10\le x\le20.
$$

Taking the expectation of this expression gives

$$
E[X]=15,\quad E[X^2]=\frac{700}{3},\quad E[Z]=5000+1000(15)-25\left(\frac{700}{3}\right)=\frac{42500}{3}\approx14166.67\text{ yuan}.
$$

The 500-yuan margin applies to each extra unit, rather than to every unit when extra stock is needed.

(c) Let $m$ be the expected remaining time at the starting point. Conditioning on the first choice gives

$$
m=\frac13[3+(5+m)+(7+m)]=5+\frac23m,\qquad m=15\text{ hours}.
$$

The expectation is finite because each independent choice has probability $1/3$ of reaching safety and every attempt takes at most 7 hours.

#### P14 — Solution

(a) The overlap of $0<x<1$ and $0<s-x<1$ has length $s$ on the first interval and $2-s$ on the second. Therefore

$$
f_S(s)=\int_{-\infty}^{\infty}f_X(x)f_Y(s-x)\,dx=\begin{cases}s,&0<s\le1,\\2-s,&1<s<2,\\0,&\text{otherwise}.\end{cases}
$$

Thus $P(S\le1/2)=\int_0^{1/2}s\,ds=1/8$.

(b) Independent normal variables have a normally distributed sum; means and variances add.

$$
R\sim N(45+50+75,\ 10+12+14)=N(170,36),\qquad P(R\le180)=\Phi\!\left(\frac{180-170}{6}\right)=\Phi(5/3)\approx0.95221.
$$

(c) For each integer $k\ge0$, independence, discrete convolution, and the binomial theorem give

$$
P(A+B=k)=e^{-(\lambda_1+\lambda_2)}\sum_{j=0}^{k}\frac{\lambda_1^j}{j!}\frac{\lambda_2^{k-j}}{(k-j)!}=e^{-(\lambda_1+\lambda_2)}\frac{(\lambda_1+\lambda_2)^k}{k!}.
$$

Thus $A+B\sim\operatorname{Poisson}(\lambda_1+\lambda_2)$.

#### P15 — Solution

An exponential lifetime has variance $25^2$. Standardizing the sum gives

$$
E[S]=40(25)=1000,\qquad \operatorname{Var}(S)=40(25^2)=25000,\qquad P(S>900)\approx1-\Phi\!\left(\frac{900-1000}{25\sqrt{40}}\right)=\Phi\!\left(\frac4{\sqrt{40}}\right)\approx0.73646.
$$

As an optional comparison, the exact distribution of the sum is Gamma with shape 40 and rate $1/25$:

$$
S\sim\operatorname{Gamma}(40,\text{ rate }1/25),\qquad P(S>900)=e^{-36}\sum_{j=0}^{39}\frac{36^j}{j!}\approx0.72630.
$$

The two values differ because the central limit theorem provides an approximation for this finite sample.

#### P16 — Solution

Here $N\sim\operatorname{Bin}(500,0.8)$. With continuity correction,

$$
\mu=500(0.8)=400,\qquad \sigma=\sqrt{500(0.8)(0.2)}=\sqrt{80},\qquad P(N\le k)\approx\Phi\!\left(\frac{k+0.5-400}{\sqrt{80}}\right).
$$

For the approximation to reach $0.99$, solve for $k$ and round up to an integer:

$$
k\ge400+2.32635\sqrt{80}-0.5\approx420.31,\qquad k_{\text{normal}}=421,\qquad C_{\text{normal}}=842\text{ kW}.
$$

The supplied exact probabilities locate the true binomial quantile:

$$
P(N\le419)<0.99\le P(N\le420),\qquad k_{\text{exact}}=420,\qquad C_{\text{exact}}=840\text{ kW}.
$$

The normal approximation overestimates the exact minimum by 2 kW in this example.

## Source Materials and Companion Review Documents

Chapter 1 lecture; Chapter 2 lecture; Chapter 3 lecture; Assignment 1; Assignment 2; Assignment 3; Assignment 4; [Review outline](<00-review-outline.md>); [Core concepts](<01-core-concepts.md>); [Complete review](<02-complete-review.md>).
