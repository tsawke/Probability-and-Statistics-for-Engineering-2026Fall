# PSE Midterm: Complete Review

STA219 - Probability and Statistics for Engineering (PSE), Fall 2026. Language: en-US.

This guide develops the concepts, essential derivations, and representative worked examples from the current lecture slides and Assignments 1-4. The matching compact formula and method summary is [Core Concepts](<01-core-concepts.md>); the topic map is [Review Outline](<00-review-outline.md>).

**Exam scope:** Chapters 1 and 2 in full, plus Chapter 3 through the slide labeled Page 58, inclusive (document page 66). This includes the central limit theorem (CLT), binomial normal approximation, and continuity correction. The detailed maximum/minimum distribution treatment beginning on Page 59, the later multivariate normal section, and Chapter 4 fall beyond the stated cutoff.

**Exam conditions:** Closed book. No formula sheet is provided; necessary standard normal probability values are supplied. A personal calculator is allowed; borrowing another student's calculator is not allowed.

**How to use this guide:** Work through the chapters in order, pause before each solution to attempt its setup, and use the numbered assignment references to return to the original problems. Distinguish exact results from approximations and state the assumptions that the calculation needs.

**Notation:** $P(A)$ is an event probability, $\mathbb E[X]$ is expectation, $\operatorname{Var}(X)$ is variance, and $X\perp Y$ means independence. In $N(\mu,\sigma^2)$, the second parameter is the variance; exponential and Gamma distributions use a rate parameter. $\Phi$ denotes the standard normal cumulative distribution function.

## 1. Chapter 1: Basic Ideas in Probability

Chapter 1 turns a verbal random situation into a sample space, events, and probabilities. The central questions are: What are the possible outcomes? Which outcomes satisfy the condition? Are the outcomes equally likely? What information is being conditioned on?

### 1.1 Events and Probability Rules

A random experiment has possible outcomes known in advance, but its particular outcome is uncertain. A sample point $\omega$ is one outcome; the sample space $\Omega$ contains all outcomes; an event $A$ is a subset of $\Omega$. For three traffic lights, recording red as 0 and green as 1 gives $\Omega=\{0,1\}^3$; exactly one red light is $\{011,101,110\}$. (Lecture, Section 1.1, Example 1.2.)

| Expression | Meaning |
| --- | --- |
| $A\cup B$ | At least one of A and B occurs |
| $A\cap B$ | Both A and B occur |
| $A^c$ | A does not occur |
| $A\setminus B=A\cap B^c$ | A occurs and B does not |
| $A\cap B=\varnothing$ | A and B are mutually exclusive |

An event is a set, so set identities translate statements into equivalent events. De Morgan's laws exchange a union and an intersection when taking a complement:

$$
(A\cup B)^c=A^c\cap B^c,\qquad (A\cap B)^c=A^c\cup B^c.
$$

For instance, neither event occurs is $(A\cup B)^c$; exactly one occurs is $(A\cap B^c)\cup(A^c\cap B)$. The two parts in the latter union are disjoint.

A probability law satisfies $P(A)\ge0$, $P(\Omega)=1$, and countable additivity for pairwise disjoint events. From the disjoint decomposition $\Omega=A\cup A^c$, we obtain the complement rule. If $A\subseteq B$, the disjoint decomposition $B=A\cup(B\setminus A)$ gives monotonicity:

$$
P(A^c)=1-P(A),\qquad A\subseteq B\Longrightarrow P(B\setminus A)=P(B)-P(A),\quad P(A)\le P(B).
$$

The axioms also imply $P(\varnothing)=0$ and $0\le P(A)\le1$. A probability-zero event need not be empty: for a uniform point on an interval, any specified point has probability zero but is a possible outcome.

Adding the probabilities of two events counts their overlap twice, so subtract that overlap once. For three events, add the triple overlap back; inclusion-exclusion continues this alternating pattern for more events:

$$
\begin{aligned}
P(A\cup B)&=P(A)+P(B)-P(A\cap B),\\
P(A\cup B\cup C)&=P(A)+P(B)+P(C)-P(A\cap B)-P(A\cap C)-P(B\cap C)+P(A\cap B\cap C),\\
P\!\left(\bigcup_{i=1}^n A_i\right)&=\sum_{k=1}^{n}(-1)^{k+1}\!\!\sum_{1\le i_1<\cdots<i_k\le n}\!P(A_{i_1}\cap\cdots\cap A_{i_k}).
\end{aligned}
$$

**Worked example — computers and programming languages (A1-Q1 and A1-Q2).** For a 10-year-old computer, let M be a motherboard problem and H a hard-drive problem. With probabilities 0.40, 0.30, and 0.15 for the two problems and their intersection, the probability of neither is:

$$
P(M^c\cap H^c)=1-P(M\cup H)=1-(0.40+0.30-0.15)=0.45.
$$

For the programmer question, let $J$ denote knowing Java and $P$ knowing Python. Since $P(J)=0.70$, $P(P)=0.60$, and $P(J\cap P)=0.50$, neither language and only Java both have probability 0.20. The probability of knowing Java among Python users is $P(J\mid P)=0.50/0.60=5/6$.

### 1.2 Counting and Geometric Probability

Use counting to calculate probability by a ratio only after identifying equally likely elementary outcomes. For a finite equally likely sample space, $P(A)=|A|/|\Omega|$. The multiplication principle counts a sequence of choices by multiplying their numbers; the addition principle adds counts for disjoint cases.

Select $k$ items from $n$ distinct types, with $n\ge1$ and integer $k\ge0$. Without replacement additionally requires $k\le n$.

| Sampling | Ordered selections | Unordered selections |
| --- | --- | --- |
| Without replacement | $n(n-1)\cdots(n-k+1)=n!/(n-k)!$ | $\binom nk=n!/[k!(n-k)!]$ |
| With replacement | $n^k$ | $\binom{n+k-1}{k}$ |

Without replacement, there are $n,n-1,\ldots,n-k+1$ choices at successive steps; an unordered set is counted $k!$ times by its orderings. With replacement and order, every step has $n$ choices. With replacement and no order, a multiset corresponds to nonnegative counts $x_1+\cdots+x_n=k$. Represent the $k$ objects by stars and separate the $n$ counts using $n-1$ bars: choosing the $k$ star positions among $n+k-1$ positions gives the stated binomial coefficient. This is the stars-and-bars argument. (A1-Q3.)

**Sampling-model check:** with two types and two independent uniform draws, the four ordered outcomes $AA,AB,BA,BB$ each have probability $1/4$. Their three unordered multisets $AA,AB,BB$ have probabilities $1/4,1/2,1/4$, respectively. They are not equally likely, so simply dividing favorable multiset counts by three would give the wrong probability.

**Worked example — selected shoes (A1-Q4).** Select $2k$ distinct shoes from $n$ distinct left-right pairs, with positive integer $k$ and $2k<n$, and let $R$ be the number of complete pairs. The denominator is $\binom{2n}{2k}$. To obtain exactly $r$ complete pairs, choose their $r$ sizes, choose $2k-2r$ other sizes to contribute one shoe each, and choose left or right at each of those sizes:

$$
P(R=r)
=\frac{\binom nr\binom{n-r}{\,2k-2r\,}2^{\,2k-2r}}{\binom{2n}{2k}},
\qquad r=0,1,\ldots,k.
$$

The requested cases follow by setting $r=k,0,1$. For $r=k$, the probability is $\binom nk/\binom{2n}{2k}$; for $r=0$, it is $\binom n{2k}2^{2k}/\binom{2n}{2k}$; for $r=1$, it is $n\binom{n-1}{2k-2}2^{2k-2}/\binom{2n}{2k}$. The assumption $2k<n$ ensures all displayed choices are feasible.

**Worked example — couples and matching (A1-Q5; Lecture Example 1.8).** Randomly match four couples' partners. Let $A_i$ be the event that couple $i$ is matched. For a specified set of $j$ couples, fixing those matches leaves $(4-j)!$ of the $4!$ assignments; there are $\binom4j$ such sets. Inclusion-exclusion gives:

$$
P\!\left(\bigcup_{i=1}^{4}A_i\right)
=\sum_{j=1}^{4}(-1)^{j+1}\binom4j\frac{(4-j)!}{4!}
=1-\frac1{2!}+\frac1{3!}-\frac1{4!}
=\frac58.
$$

For $n$ couples the same derivation gives $\sum_{j=1}^n(-1)^{j+1}/j!$, approaching $1-e^{-1}$ as $n$ grows. The complementary event is no correctly matched couple.

**Birthday model (Lecture Example 1.7).** If birthdays are independent and each of 365 days is equally likely, the probability of at least one shared birthday among $n$ people is:

$$
1-\frac{365\cdot364\cdots(365-n+1)}{365^n}
=1-\prod_{j=0}^{n-1}\frac{365-j}{365},\quad 0\le n\le365.
$$

For $n\ge366$ the probability is 1. The complement—all birthdays different—is easier to count than the many overlapping ways a match can occur.

**Geometric probability.** If a point is uniformly distributed with respect to length, area, or volume on a bounded region $\Omega$, the probability of a subregion is its corresponding measure divided by that of $\Omega$. Specify the sampling mechanism: different meanings of random can induce different distributions.

**Worked example — two numbers (A1-Q6).** Model the two numbers as independent uniform draws $X,Y\sim U(0,1)$. Their joint sample point is uniform in the unit square. The event $X+Y\ge7/5$ is the upper-right triangle whose two legs both have length $3/5$. Thus:

$$
P(X+Y<7/5)=1-\frac12\left(\frac35\right)^2=\frac{41}{50}=0.82.
$$

Uniform independent sampling is the model used for this calculation; the phrase 'randomly take two numbers' alone should be interpreted in the course's geometric-model context. The boundary has area zero, so strict versus non-strict inequality does not change this probability.

**Meeting times (Lecture Example 1.9).** Two arrival times are independent uniform points over one hour, and the first person waits 15 minutes. They meet when $|X-Y|\le1/4$. The complement consists of two right triangles of total area $(3/4)^2$, so the meeting probability is $1-(3/4)^2=7/16$.

**Bertrand's paradox (Lecture Example 1.10).** A random chord is longer than the side of an inscribed equilateral triangle exactly when its midpoint lies within half the circle's radius from the center. Choosing the midpoint uniformly along a radius gives $1/2$; choosing a suitable chord angle uniformly gives $1/3$; choosing the midpoint uniformly over the disk gives $1/4$. The results differ because the three sampling mechanisms differ.

Simpson's paradox, noted in the lecture's box example, illustrates that comparisons within groups can reverse after aggregation when the group weights differ. Calculate both conditional rates and their weights before interpreting an aggregate rate.

### 1.3 Conditional Probability and Bayes' Rule

Conditioning restricts attention to outcomes compatible with the observed event and renormalizes their probabilities. For $P(B)>0$:

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)},\qquad
P(A\cap B)=P(A\mid B)P(B)=P(B\mid A)P(A).
$$

The final expression involving $P(B\mid A)$ additionally requires $P(A)>0$. The chain rule applies this multiplication repeatedly, provided every conditioning event in the expression has positive probability:

$$
P(A_1\cap\cdots\cap A_n)
=P(A_1)P(A_2\mid A_1)\cdots P(A_n\mid A_1\cap\cdots\cap A_{n-1}).
$$

Let $B_1,\ldots,B_m$ partition the sample space into disjoint events. On each positive-probability cell, split $A$ by the cell and apply the multiplication rule. This yields total probability; reversing the conditioning gives Bayes' rule, provided $P(A)>0$:

$$
\begin{aligned}
P(A)&=\sum_{i=1}^{m}P(A\mid B_i)P(B_i),\\
P(B_j\mid A)&=\frac{P(A\mid B_j)P(B_j)}
{\sum_{i=1}^{m}P(A\mid B_i)P(B_i)}.
\end{aligned}
$$

Terms with $P(B_i)=0$ contribute zero to the first formula and can be omitted without defining a conditional probability on that cell. The prior is $P(B_j)$, the likelihood of the observation is $P(A\mid B_j)$, and the posterior is $P(B_j\mid A)$.

**Worked example — a positive medical test (A1-Q7; Lecture Example 1.13).** Among people with a specified symptom, disease prevalence is $P(D)=0.001$. Keep the lecture's test sensitivity $P(+\mid D)=0.95$ and false-positive rate $P(+\mid D^c)=0.001$, interpreted for this symptomatic group as stated in the assignment. Then:

$$
P(D\mid +)=\frac{0.95(0.001)}{0.95(0.001)+0.001(0.999)}
=\frac{950}{1949}\approx0.4874.
$$

The lecture's original prevalence $1/100000$ gives approximately $0.00941$. The larger prior prevalence raises the posterior even with unchanged test characteristics. The common error is to read the sensitivity $0.95$ as the posterior $P(D\mid+)$.

**Worked example — meeting a boy (A1-Q8).** The two children's genders are independent, each child is a boy with probability $1/2$, and the met child is chosen uniformly from the two children. Write the four equally likely gender pairs as $BB,BG,GB,GG$, and let $E$ be the event that the randomly selected child is a boy. The likelihoods of $E$ are $1,1/2,1/2,0$, respectively. The observed boy's sibling is also a boy exactly in the $BB$ case:

$$
P(E)=\tfrac14(1+\tfrac12+\tfrac12+0)=\tfrac12,\qquad
P(BB\mid E)=\frac{1\cdot(1/4)}{1/2}=\frac12.
$$

After the observation, the conditional probabilities of $BB,BG,GB$ are $1/2,1/4,1/4$, not three equal weights. The answer $1/3$ belongs to the different observation that the family has at least one boy, without randomly selecting and observing one child.

**Monty Hall modeling (Lecture Example 1.11).** The host's choice is part of the observation mechanism. If the host knows the prize location, always opens an unchosen goat door, and chooses uniformly when either goat door is available, then switching wins with probability 2/3 and staying with probability 1/3. Bayes' rule reproduces this result by conditioning on the host's specified opened door. A different host policy must be modeled separately.

To see the calculation, suppose the contestant initially selects door 1. Let $D_i$ denote the car behind door $i$, and $H_2$ the host opening door 2. The prior of each door is $1/3$; the host's policy gives the following likelihoods and posterior:

$$
\begin{gathered}
P(H_2\mid D_1)=\tfrac12,\quad P(H_2\mid D_2)=0,\quad P(H_2\mid D_3)=1,\\
P(D_3\mid H_2)=\frac{1\cdot(1/3)}{(1/2)(1/3)+0\cdot(1/3)+1\cdot(1/3)}=\frac23,\qquad
P(D_1\mid H_2)=\frac13.
\end{gathered}
$$

### 1.4 Independence, Conditional Independence, and Reliability

Two events are independent exactly when their joint probability equals the product of their marginal probabilities. If $P(B)>0$, this is equivalent to learning that $B$ occurred leaving the probability of $A$ unchanged:

$$
A\perp B\quad\Longleftrightarrow\quad P(A\cap B)=P(A)P(B);
\qquad P(B)>0\Longrightarrow \bigl(A\perp B\iff P(A\mid B)=P(A)\bigr).
$$

If $A$ and $B$ are independent, so are $A^c$ and $B$, $A$ and $B^c$, and $A^c$ and $B^c$. If they are mutually exclusive, $P(A\cap B)=0$; consequently, they are independent only if at least one has probability zero. Two mutually exclusive positive-probability events are dependent.

Pairwise independence checks products for pairs only. Mutual independence of $A_1,\ldots,A_n$ requires the product formula for every subset with at least two members:

$$
P\!\left(\bigcap_{i\in I}A_i\right)=\prod_{i\in I}P(A_i),
\qquad I\subseteq\{1,\ldots,n\},\quad |I|\ge2.
$$

**Pairwise versus mutual independence.** Toss two independent fair coins. Let $A$ mean the first is heads, $B$ the second is heads, and $C$ the outcomes are the same. Every event has probability $1/2$, and each pair has intersection probability $1/4$, so the events are pairwise independent. However, $P(A\cap B\cap C)=1/4$, while $P(A)P(B)P(C)=1/8$; mutual independence fails. This illustrates the distinction emphasized in Lecture Example 1.15.

Given an event $C$ with $P(C)>0$, events $A$ and $B$ are conditionally independent given $C$ if:

$$
P(A\cap B\mid C)=P(A\mid C)P(B\mid C).
$$

Ordinary independence and conditional independence are different properties. If $A=B=C$ with $P(C)=1/2$, the two events are independent conditional on $C$ because both are certain there, but they are dependent unconditionally. Conversely, two fair coins' heads events are independent until we condition on exactly one head: then their intersection has conditional probability 0 while each has conditional probability $1/2$.

**Naive Bayes illustration (Lecture Example 1.17).** Let $S$ denote spam and $W_i$ the observation that word $i$ appears. If the word observations are mutually conditionally independent given each of $S$ and $S^c$, then for $W=W_1\cap\cdots\cap W_n$:

$$
P(S\mid W)=\frac{P(S)\prod_{i=1}^nP(W_i\mid S)}
{P(S)\prod_{i=1}^nP(W_i\mid S)+P(S^c)\prod_{i=1}^nP(W_i\mid S^c)}.
$$

This assumes both class-conditional distributions are defined and $P(W)>0$. The factorization is a modeling assumption, rather than an automatic consequence of Bayes' rule.

**Reliability of independent components.** A series system works only if every component works; a parallel system works if at least one works. For component working probabilities $p_i$:

$$
R_{\mathrm{series}}=\prod_i p_i,\qquad
R_{\mathrm{parallel}}=1-\prod_i(1-p_i).
$$

Apply these formulas to independent components or to subblocks defined by disjoint sets of independent components. Paths that share a component generally share failures; condition on the shared component or use event algebra instead of treating the paths as independent.

**Worked example — five-component system (A1-Q9).** The original diagram has components 1, 2, 3 in parallel, followed in series by components 4, 5 in parallel. Each fails independently with probability $0.3$. The two parallel blocks use disjoint sets of independent components, so they are independent:

$$
R=[1-(0.3)^3][1-(0.3)^2]=0.973\cdot0.91=0.88543.
$$

For a network with a shared component, a useful generic decomposition is to condition on the shared component working or failing, calculate the simpler conditional networks, and combine the two results by total probability.

#### Chapter 1: checks before moving on

For a true/false statement or a calculation, ask whether the sample space is equally likely, the conditioning event has positive probability, a union was incorrectly treated as disjoint, and a claimed mutual independence was checked for all subsets. For geometric probability, state the uniform sampling mechanism and draw the region. For Bayes problems, distinguish the probability of the evidence under a hypothesis from the probability of the hypothesis after observing the evidence.

## 2. Chapter 2: Random Variables and Distributions

This chapter follows the current Chapter 2 lecture slides in full and uses Assignments 2 and 3 for representative problems. Printed slide page numbers are given where useful. A problem labeled A2-Q4 means Assignment 2, Question 4.

### 2.1 Random Variables, Distributions, and Moments

#### 2.1.1 From an experiment to a random variable

A random variable $X$ assigns a real number to each outcome of an experiment. It turns questions about outcomes into questions such as $P(X\le x)$. A discrete variable has finitely or countably many possible values; a continuous variable considered in this course is described by a density. The support identifies where probability mass or density can occur.

A probability mass function (PMF) gives the probability at a point, whereas a probability density function (PDF) gives probability per unit of the variable. Probabilities of continuous events are areas under the density, not the density values themselves.

$$
p_X(x)=P(X=x),\qquad p_X(x)\ge0,\quad\sum_xp_X(x)=1;
\qquad f_X(x)\ge0,\quad\int_{-\infty}^{\infty}f_X(x)\,dx=1.
$$

The density can be larger than $1$, but probabilities remain in $[0,1]$. For a continuous variable, $P(X=x)=0$; changing the density at an individual point does not change its distribution.

#### 2.1.2 The cumulative distribution function and endpoints

The cumulative distribution function (CDF) applies to both kinds of variable: $F_X(x)=P(X\le x)$. It is nondecreasing and right-continuous, with limits $0$ at $-\infty$ and $1$ at $+\infty$. For a discrete variable it has jumps; for a variable with a density it is obtained by integration.

The first formula below is for a discrete variable, and the second is for a variable with a density. A density equals the derivative of its CDF almost everywhere; equality also holds at every continuity point of the density.

$$
F_X(x)=\sum_{t\le x}p_X(t),\qquad F_X(x)=\int_{-\infty}^x f_X(t)\,dt,\qquad f_X(x)=F_X'(x).
$$

The jump at $a$ equals its point mass. Let $F(a^-)=\lim_{x\uparrow a}F(x)$; for $a<b$:

$$
P(X=a)=F(a)-F(a^-),\quad P(a<X\le b)=F(b)-F(a),\quad P(a\le X\le b)=F(b)-F(a^-).
$$

For continuous variables, endpoint probabilities vanish, so strict and non-strict endpoints have the same probability. For discrete variables they can differ: convert the event to the appropriate integer range before using a CDF.

#### 2.1.3 Expectation, functions of a variable, and variance

Expectation is a probability-weighted average, not necessarily a value that can occur. For an integrable function $g$, compute the expectation directly from the distribution of $X$; no transformed density is required. The formulas below are for the discrete and continuous cases, respectively.

$$
\mathbb E[g(X)]=\sum_xg(x)p_X(x),\qquad \mathbb E[g(X)]=\int_{-\infty}^{\infty}g(x)f_X(x)\,dx.
$$

The finite expectation formulas require absolute integrability. If $\mathbb E[X^2]<\infty$, the variance and standard deviation (SD) measure spread about the mean:

$$
\operatorname{Var}(X)=\mathbb E[(X-\mathbb EX)^2]=\mathbb E[X^2]-(\mathbb EX)^2,\qquad \operatorname{SD}(X)=\sqrt{\operatorname{Var}(X)}.
$$

To derive the second expression, expand $(X-\mu)^2$ with $\mu=\mathbb EX$ and use linearity: $\mathbb E[X^2]-2\mu\mathbb EX+\mu^2=\mathbb E[X^2]-\mu^2$. Linearity requires finite expectations and does not require independence.

$$
\mathbb E[aX+b]=a\mathbb EX+b,\qquad \operatorname{Var}(aX+b)=a^2\operatorname{Var}(X),\qquad \operatorname{SD}(aX+b)=|a|\operatorname{SD}(X).
$$

In general $\mathbb E[g(X)]$ differs from $g(\mathbb EX)$; Jensen’s inequality in Section 2.4 gives an important comparison when $g$ is convex or concave.

#### Worked example 2.1 — Sampling failures without replacement (A2-Q3)

Of ten elements, two are unqualified and eight are qualified. Draw without replacement until the first qualified element appears. Let $X$ be the number of unqualified elements drawn before that success; calculate its variance.

The support is $\{0,1,2\}$. The second draw is made from the nine remaining elements, so the probabilities change after an unsuccessful draw:

$$
P(X=0)=\frac8{10}=\frac45,\qquad P(X=1)=\frac2{10}\frac8{9}=\frac8{45},\qquad P(X=2)=\frac2{10}\frac1{9}=\frac1{45}.
$$

$$
\mathbb EX=\frac8{45}+2\frac1{45}=\frac29,\qquad \mathbb E[X^2]=\frac8{45}+4\frac1{45}=\frac4{15},\qquad \operatorname{Var}(X)=\frac4{15}-\frac4{81}=\frac{88}{405}.
$$

The three masses sum to one. This is not a geometric distribution: the failure probability changes after a failed draw.

#### Worked example 2.2 — Determine an unknown density (A2-Q4)

The density is $f(x)=ax+bx^2$ on $0<x<1$ and zero otherwise, with $\mathbb EX=2/3$. Determine $a$, $b$, and $\operatorname{Var}(X)$. Normalization and the mean give two independent equations:

$$
\int_0^1(ax+bx^2)\,dx=\frac a2+\frac b3=1,\qquad \int_0^1x(ax+bx^2)\,dx=\frac a3+\frac b4=\frac23.
$$

$$
a=2,\quad b=0,\qquad \mathbb E[X^2]=\int_0^1 2x^3\,dx=\frac12,\qquad \operatorname{Var}(X)=\frac12-\left(\frac23\right)^2=\frac1{18}.
$$

The resulting density $2x$ is nonnegative on its support and integrates to one. In other unknown-density problems, check nonnegativity after solving the equations.

### 2.2 Common Discrete Distributions

#### 2.2.1 Bernoulli and binomial distributions

A Bernoulli trial has success probability $p$ and failure probability $1-p$. For indicator $I$, $I=1$ on success and $0$ on failure. The mean $p$ is the success probability, and the variance is $p(1-p)$.

$$
P(I=i)=p^i(1-p)^{1-i},\quad i\in\{0,1\};\qquad \mathbb EI=p,\quad \operatorname{Var}(I)=p(1-p).
$$

At $p=0$ or $p=1$, the Bernoulli and binomial distributions are degenerate at the corresponding endpoint. In their mass formulas, use the combinatorial convention $0^0=1$ for a factor with exponent zero.

The number of successes in $n$ independent trials with the same success probability $p$ is $X\sim\operatorname{Binomial}(n,p)$. Choose which $k$ trials succeed, then multiply the probabilities of one such sequence:

$$
P(X=k)=\binom nk p^k(1-p)^{n-k},\quad k=0,1,\ldots,n;\qquad \mathbb EX=np,\quad \operatorname{Var}(X)=np(1-p).
$$

The moment formulas follow from $X=I_1+\cdots+I_n$: expectations add, and variances add because the indicators are independent. A changing success probability or dependent trials require another model. Use the complement when a tail such as $P(X>k)$ is easier to calculate as $1-P(X\le k)$.

#### 2.2.2 Geometric distribution and a stopping-time endpoint

For independent trials with success probability $p>0$, let $K$ be the number of trials up to and including the first success. Write $q=1-p$. The event $K=k$ is $k-1$ failures followed by a success:

$$
P(K=k)=q^{k-1}p,\quad k=1,2,\ldots;\qquad P(K>m)=q^m,\quad m=0,1,\ldots.
$$

$$
\mathbb EK=\frac1p,\qquad \operatorname{Var}(K)=\frac{1-p}{p^2}.
$$

For $0<p<1$, differentiate the geometric series $\sum_{k\ge0}q^k=(1-q)^{-1}$ to get $\sum_{k\ge1}kq^{k-1}=(1-q)^{-2}$. Thus $\mathbb EK=p/(1-q)^2=1/p$. Differentiating once more gives $\mathbb E[K(K-1)]=2q/p^2$; substituting $K^2=K(K-1)+K$ yields the variance above. At $p=1$, $K=1$ surely and the same moment formulas hold.

This course uses the **one-based** convention. The number of failures before the first success is $K-1$, with support $0,1,\ldots$ and mean $q/p$. The memoryless property says the remaining wait after $m$ failures has the same distribution as a fresh wait, provided $P(K>m)>0$:

$$
P(K>m+n\mid K>m)=\frac{q^{m+n}}{q^m}=q^n=P(K>n).
$$

#### Worked example 2.3 — A match with a ten-game cap (A2-Q1)

Each game is independently won by Fischer with probability $0.4$, won by Spassky with probability $0.3$, and drawn with probability $0.3$. The match stops at the first win or after ten draws. Let $F$ be the event that Fischer wins; find its probability and the PMF of the duration $D$.

Fischer can win game $k$ after $k-1$ draws, for $k=1,\ldots,10$. Summing these disjoint possibilities gives:

$$
P(F)=\sum_{k=1}^{10}(0.3)^{k-1}(0.4)=\frac{0.4(1-0.3^{10})}{0.7}\approx0.5714252.
$$

For $D=k<10$, the first $k-1$ games are draws and game $k$ has either winner. For $D=10$, **every** sequence with nine initial draws reaches game 10, regardless of its result:

$$
P(D=k)=\begin{cases}0.7(0.3)^{k-1},&k=1,\ldots,9,\\(0.3)^9,&k=10,\\0,&k\notin\{1,\ldots,10\}.\end{cases}
$$

The final mass includes a win in game 10 and a tenth draw; using $0.7(0.3)^9$ omits the latter. As a check, the first nine masses sum to $1-(0.3)^9$, so the PMF sums to one. The match-draw probability is $(0.3)^{10}$, which is different from $P(D=10)$.

#### Worked example 2.4 — Keys with and without replacement (A2-Q2)

Five keys contain one correct key. If unsuccessful keys are marked and never retried, each position of the correct key in the random trial order is equally likely. If every trial independently selects one of all five keys uniformly, each trial succeeds with probability $1/5$. Therefore:

$$
P(K=k)=\frac15,\quad k=1,2,3,4,5;\qquad P(K=k)=\left(\frac45\right)^{k-1}\frac15,\quad k=1,2,\ldots.
$$

The first model uses a random ordering without replacement; the second is geometric. The common physical keys do not make successive attempts dependent when each choice is independently made from all five.

#### 2.2.3 Poisson counts, moments, mode, and approximation

A Poisson variable models an event count with parameter $\lambda>0$; its support starts at zero. Its mean and variance both equal $\lambda$:

$$
P(X=k)=e^{-\lambda}\frac{\lambda^k}{k!},\quad k=0,1,\ldots;\qquad \mathbb EX=\operatorname{Var}(X)=\lambda.
$$

To derive the moments, shift the summation index: $\mathbb EX=\lambda\sum_{k\ge1}e^{-\lambda}\lambda^{k-1}/(k-1)!=\lambda$, and $\mathbb E[X(X-1)]=\lambda^2$. Since $X^2=X(X-1)+X$, the variance is $\lambda^2+\lambda-\lambda^2=\lambda$.

The ratio $p_X(k+1)/p_X(k)=\lambda/(k+1)$ shows where the PMF rises and falls. If $\lambda$ is not an integer, the mode is $\lfloor\lambda\rfloor$; if $\lambda=m$ is a positive integer, $m-1$ and $m$ are tied modes. This resolves the integer-parameter endpoint in A2-Q5.

For $X_n\sim\operatorname{Binomial}(n,\lambda/n)$ and fixed $k$, the following limit explains the Poisson approximation:

$$
P(X_n=k)=\binom nk\left(\frac\lambda n\right)^k\left(1-\frac\lambda n\right)^{n-k}\longrightarrow e^{-\lambda}\frac{\lambda^k}{k!}.
$$

Thus Binomial$(n,p)$ can be approximated by Poisson$(np)$ when $n$ is large and $p$ is small. The lecture rule of thumb is $n>100$ and $p<0.05$. The approximation has variance $np$, whereas the exact binomial variance is $np(1-p)$; it improves when $1-p$ is close to one.

#### Worked example 2.5 — An insurance loss (A2-Q6; Chapter 2 example)

An insurer collects 12 dollars from each of $2{,}500$ participants and pays 2,000 dollars for each death; each individual dies with probability $0.002$. Assume deaths are independent, as required by the binomial model used in the lecture. Let $X$ be the number of deaths. Total premium is $30{,}000$ dollars, so profit is $30{,}000-2{,}000X$ dollars. A loss occurs exactly when $X\ge16$; at $X=15$, profit is zero.

$$
X\sim\operatorname{Binomial}(2500,0.002),\quad np=5,\qquad P(X\ge16)=1-\sum_{k=0}^{15}\binom{2500}{k}(0.002)^k(0.998)^{2500-k}.
$$

$$
P(X\ge16)\ \approx\ 1-\sum_{k=0}^{15}e^{-5}\frac{5^k}{k!}\ \approx\ 0.0000690082.
$$

The exact binomial tail is approximately $0.0000674484$; the two values differ because the Poisson expression is an approximation. At $X=15$, profit is exactly zero and does not satisfy “loss.”

### 2.3 Common Continuous Distributions

#### 2.3.1 Uniform distribution

For $X\sim U(a,b)$ with $a<b$, probability is proportional to interval length within the support $(a,b)$. Its density, CDF and moments are:

$$
f_X(x)=\begin{cases}\dfrac1{b-a},&a<x<b,\\0,&x\notin(a,b),\end{cases}\qquad F_X(x)=\begin{cases}0,&x\le a,\\\dfrac{x-a}{b-a},&a<x<b,\\1,&x\ge b.\end{cases}
$$

$$
\mathbb EX=\frac{a+b}{2},\qquad \operatorname{Var}(X)=\frac{(b-a)^2}{12}.
$$

To recover these moments, integrate $x/(b-a)$ and $x^2/(b-a)$ from $a$ to $b$, then subtract the square of the mean. For $a\le c<d\le b$, $P(c<X<d)=(d-c)/(b-a)$. This length-ratio statement relies on a uniform model.

#### 2.3.2 Exponential distribution and memorylessness

For $T\sim\operatorname{Exp}(\lambda)$, use the rate parameter $\lambda>0$: larger rate means shorter average waiting time. The exponential distribution is continuous and supported on nonnegative times.

$$
f_T(t)=\lambda e^{-\lambda t},\quad F_T(t)=1-e^{-\lambda t},\quad P(T>t)=e^{-\lambda t}\quad(t\ge0);\qquad \mathbb ET=\frac1\lambda,\quad\operatorname{Var}(T)=\frac1{\lambda^2}.
$$

The CDF is $0$ for $t<0$. Integration by parts gives $\mathbb ET=1/\lambda$ and $\mathbb E[T^2]=2/\lambda^2$, hence the variance. A Poisson process with rate $\lambda$ during time $t$ has count $N(t)\sim\operatorname{Poisson}(\lambda t)$ and exponential time between consecutive arrivals; the same rate must be expressed in the same time unit as $t$.

For the first and second moments, the integration-by-parts steps are:

$$
\mathbb ET=\left[-te^{-\lambda t}\right]_0^\infty+\int_0^\infty e^{-\lambda t}\,dt=\frac1\lambda,\qquad \mathbb E[T^2]=\frac2\lambda\mathbb ET=\frac2{\lambda^2}.
$$

The memoryless property follows from the exponential survival function. Given survival for $s$ units, the additional waiting time has its original distribution:

$$
P(T>s+t\mid T>s)=\frac{P(T>s+t)}{P(T>s)}=\frac{e^{-\lambda(s+t)}}{e^{-\lambda s}}=e^{-\lambda t}=P(T>t),\quad s,t\ge0.
$$

This property does not say the elapsed time is recovered; it describes the distribution of the additional time, conditional on survival.

#### Worked example 2.6 — Printer jobs and units (A2-Q7)

Model jobs as a Poisson process with the stated rate of 3 per hour. The expected waiting time is $1/3$ hour, or 20 minutes. Five minutes is $1/12$ hour, so:

$$
P(T\le1/12)=1-e^{-3(1/12)}=1-e^{-1/4}\approx0.22120.
$$

Equivalently use rate $3/60$ per minute and time 5 minutes. The observation that a job just arrived is consistent with starting the next interarrival interval.

#### 2.3.3 Geometric and exponential waiting times (A2-Q8)

Let $T\sim\operatorname{Exp}(\lambda)$ and split time into intervals of length $\Delta>0$. The index of the first interval containing the arrival is $K=\lceil T/\Delta\rceil$; the event $T=0$ has probability zero. For $k=1,2,\ldots$:

$$
\begin{aligned}
P(K=k)&=P((k-1)\Delta<T\le k\Delta)\\
&=e^{-\lambda(k-1)\Delta}-e^{-\lambda k\Delta}\\
&=(1-e^{-\lambda\Delta})(e^{-\lambda\Delta})^{k-1}.
\end{aligned}
$$

This is a geometric PMF on $1,2,\ldots$ with $p=1-e^{-\lambda\Delta}$. For unit intervals, $\lceil T\rceil\sim\operatorname{Geometric}(1-e^{-\lambda})$. When $\Delta$ is small, $p\approx\lambda\Delta$, connecting the continuous rate to per-interval success probability. The geometric count records an interval index; the exponential variable records continuous time.

#### 2.3.4 Normal distribution, standardization, and quantiles

If $X\sim N(\mu,\sigma^2)$, the second parameter is the **variance**, so $\sigma>0$ is the standard deviation. Standardizing places values on a common standard-normal scale:

$$
f_X(x)=\frac1{\sigma\sqrt{2\pi}}\exp\!\left[-\frac{(x-\mu)^2}{2\sigma^2}\right],\qquad Z=\frac{X-\mu}{\sigma}\sim N(0,1).
$$

$$
\phi(z)=\frac1{\sqrt{2\pi}}e^{-z^2/2},\qquad \Phi(z)=P(Z\le z)=\int_{-\infty}^z\phi(t)\,dt,\qquad \Phi(-z)=1-\Phi(z).
$$

The standard normal density is symmetric, so $\mathbb EZ=0$. Since $\phi\prime(z)=-z\phi(z)$, integration by parts gives the second moment:

$$
\mathbb E[Z^2]=\int_{-\infty}^{\infty}z^2\phi(z)\,dz=\left[-z\phi(z)\right]_{-\infty}^{\infty}+\int_{-\infty}^{\infty}\phi(z)\,dz=1.
$$

Thus $X=\mu+\sigma Z$ has mean $\mu$ and variance $\sigma^2$ by the affine-transformation rules.

By symmetry and standardization, $F_X(x)=\Phi((x-\mu)/\sigma)$. The mean and variance of $X$ are $\mu$ and $\sigma^2$. If $\Phi(z_\alpha)=\alpha$, the lower-tail $\alpha$ quantile of $X$ is $\mu+\sigma z_\alpha$; an upper-tail probability $\alpha$ instead corresponds to $z_{1-\alpha}$.

$$
P(a<X<b)=\Phi\!\left(\frac{b-\mu}{\sigma}\right)-\Phi\!\left(\frac{a-\mu}{\sigma}\right),\qquad P(X>x)=1-\Phi\!\left(\frac{x-\mu}{\sigma}\right).
$$

Because normal variables are continuous, replacing an interval’s strict endpoint by an inclusive one leaves its probability unchanged. Necessary standard-normal probability values will be supplied in the exam, while the standardization and formulas need to be recalled.

#### Worked example 2.7 — Income interval and lower-tail cutoff (A3-Q1)

Household income $X$ is normal with mean 900 and standard deviation 200. For the interval from 600 to 1,200, the standardized bounds are $-1.5$ and $1.5$:

$$
P(600<X<1200)=\Phi(1.5)-\Phi(-1.5)=2\Phi(1.5)-1\approx0.86639.
$$

For the lowest 3%, solve $P(X\le c)=0.03$. If $z_{0.03}=\Phi^{-1}(0.03)\approx-1.88079$, the cutoff is:

$$
c=900+200z_{0.03}\approx523.84.
$$

Thus approximately 86.64% lie in the specified interval, and the cutoff is approximately 523.84 currency units. The negative lower-tail quantile is essential: it puts the cutoff below the mean.

#### Worked example 2.8 — Recover a normal mean from an event (A3-Q2)

Let $X\sim N(\mu,\sigma^2)$ with $\sigma>0$. The equation $y^2+4y+X=0$ has no real roots when its discriminant is negative, equivalently $16-4X<0$ or $X>4$. The normal distribution is symmetric about $\mu$, so:

$$
P(X>4)=\frac12\quad\Longrightarrow\quad\boxed{\mu=4}.
$$

Translate the algebraic condition before standardizing; the 50% upper tail identifies the mean directly.

#### Worked example 2.8A — Recover a normal standard deviation (A3-Q3)

Let the score $X\sim N(72,\sigma^2)$ and $P(X>96)=0.023$. First turn the upper tail into a lower-tail quantile; then use the resulting standard deviation to calculate the probability between 60 and 84:

$$
\Phi\!\left(\frac{96-72}{\sigma}\right)=0.977,\qquad z_{0.977}=\Phi^{-1}(0.977)\approx1.99539,\qquad \sigma=\frac{24}{z_{0.977}}\approx12.02770.
$$

$$
P(60<X<84)=\Phi\!\left(\frac{12}{\sigma}\right)-\Phi\!\left(-\frac{12}{\sigma}\right)=2\Phi\!\left(\frac{12}{\sigma}\right)-1\approx0.68157.
$$

If the given 2.3% is treated as a rounded percentage, a standard-normal table may suggest $z\approx2$, giving $\sigma\approx12$ and probability $2\Phi(1)-1\approx0.68269$. The small difference comes from rounding the input tail probability.

### 2.4 Transformations and Expectations of Functions

#### 2.4.1 Three transformations and the support-first method

Let $Y=g(X)$. There are three cases in the slides: discrete to discrete, continuous to discrete, and continuous to continuous. Begin by finding the possible values of $Y$ and identifying how many original values can produce the same output.

For discrete $X$, collect the probabilities of all preimages. For continuous $X$ and a discrete $Y$, integrate the original density over the complete region mapped to each output value:

$$
p_Y(y)=\sum_{x:\,g(x)=y}p_X(x),\qquad P(Y=y)=\int_{\{x:\,g(x)=y\}}f_X(x)\,dx.
$$

The second integral can be positive when the preimage includes an interval: for example, thresholding a continuous measurement produces discrete categories. The zero-probability property $P(X=x)=0$ applies to each input point, not necessarily to the output category.

#### Worked example 2.9 — Combine preimages (Chapter 2, Example 2.13)

Let $X$ take $-1,0,1,2$ with probabilities $0.2,0.3,0.1,0.4$, respectively, and put $Y=(X-1)^2$. The values $0$ and $2$ both map to $Y=1$, so their probabilities must be added:

$$
P(Y=0)=0.1,\qquad P(Y=1)=0.3+0.4=0.7,\qquad P(Y=4)=0.2.
$$

The resulting masses sum to one. Keeping only one preimage would lose probability.

#### 2.4.2 The CDF and change-of-variable methods

The general starting point for continuous $Y$ is $F_Y(y)=P(g(X)\le y)$. Convert that event into a set of $X$ values, integrate or use $F_X$, and differentiate where the result is differentiable. State the CDF or density outside the new support.

For a differentiable one-to-one branch with inverse $x=h(y)$ and nonzero derivative, the magnitude of the inverse derivative accounts for compression or stretching of intervals. For a piecewise monotone transformation, add contributions from every regular root $x_i$ in the original support:

$$
f_Y(y)=f_X(h(y))\left|h'(y)\right|,\qquad f_Y(y)=\sum_{x_i:\,g(x_i)=y}\frac{f_X(x_i)}{|g'(x_i)|}.
$$

For a decreasing map the absolute value keeps the density nonnegative. These density formulas apply where the branches are regular and do not account for point masses: if $g$ is constant on an input region with positive probability, calculate that mass separately.

#### Worked example 2.10 — A decreasing transformation (Chapter 2, Example 2.15)

Network speed $X$ is uniform on $(2,4)$ megabits per second; a 100-megabit file takes $Y=100/X$ seconds. The map is decreasing, and its range is $(25,50)$. Its inverse is $x=100/y$, so $|dx/dy|=100/y^2$:

$$
f_Y(y)=\frac12\frac{100}{y^2}=\frac{50}{y^2},\quad 25<y<50;\qquad \int_{25}^{50}\frac{50}{y^2}\,dy=1.
$$

Outside $(25,50)$ the density is zero. To calculate the mean, integrating a function of $X$ is shorter than deriving a second formula:

$$
\mathbb EY=\mathbb E\!\left[\frac{100}{X}\right]=\frac12\int_2^4\frac{100}{x}\,dx=50\log2\approx34.6574.
$$

The answer is in seconds. A reciprocal of a uniform variable is generally not uniform.

#### Worked example 2.11 — Nonmonotone transformations (A3-Q6)

Let $Z\sim N(0,1)$, $Y_1=|Z|$, and $Y_2=2Z^2+1$. The first support is $y\ge0$; the second is $y\ge1$. For $y>0$, both $Z=y$ and $Z=-y$ contribute to $Y_1=y$:

$$
f_{Y_1}(y)=\phi(y)+\phi(-y)=\sqrt{\frac2\pi}e^{-y^2/2},\qquad y>0.
$$

The density is zero for $y<0$. For $Y_2$, the event $2Z^2+1\le y$ is the interval $-\sqrt{(y-1)/2}\le Z\le\sqrt{(y-1)/2}$ for $y>1$. Thus:

$$
F_{Y_2}(y)=2\Phi\!\left(\sqrt{\frac{y-1}{2}}\right)-1,\qquad f_{Y_2}(y)=\frac{e^{-(y-1)/4}}{2\sqrt{\pi}\sqrt{y-1}},\qquad y>1.
$$

The CDF is $0$ for $y\le1$ and the density is $0$ for $y<1$. The endpoint value of a density does not change its distribution. These results require both branches of the square/absolute-value map.

#### 2.4.3 Expectation without first finding the transformed density

If the question asks for $\mathbb E[g(X)]$ rather than the distribution of $g(X)$, sum or integrate $g(x)$ against the original PMF or PDF, provided the expectation exists. This is sometimes called the law of the unconscious statistician; the method is already given in Chapter 2.

#### Worked example 2.12 — Expected area from a random diameter (A3-Q4)

Let the diameter be $D\sim U(a,b)$ with $0\le a<b$. The radius is $D/2$, so the area is $A=\pi D^2/4$. Calculate $\mathbb E[D^2]$ before multiplying by $\pi/4$:

$$
\mathbb E[D^2]=\frac1{b-a}\int_a^b d^2\,dd=\frac{a^2+ab+b^2}{3},\qquad \boxed{\mathbb EA=\frac\pi{12}(a^2+ab+b^2)}.
$$

Using the square of the mean instead would replace $\mathbb E[D^2]$ by $(\mathbb ED)^2$ and generally omit the positive variance term.

#### 2.4.4 Probability integral transform and its inverse

If $X$ has a continuous CDF $F_X$, the probability integral transform gives $U=F_X(X)\sim U(0,1)$. To see the main idea when $F_X$ is strictly increasing and invertible on its support, fix $0<u<1$:

$$
P(U\le u)=P(F_X(X)\le u)=P\!\left(X\le F_X^{-1}(u)\right)=F_X(F_X^{-1}(u))=u.
$$

Conversely, with an invertible CDF $F$, if $U\sim U(0,1)$ then $F^{-1}(U)$ has CDF $F$. For more general CDFs the same construction uses the generalized inverse $F^{-1}(u)=\inf\{x:F(x)\ge u\}$. The inverse relationship introduced in Chapter 2 is included even though Chapter 4 simulation is outside the announced exam range.

#### Worked example 2.13 — Normal CDF becomes uniform (A3-Q5)

For $Z\sim N(0,1)$, the standard normal CDF $\Phi$ is continuous. Therefore $U=\Phi(Z)\sim U(0,1)$, and the uniform formulas yield:

$$
\mathbb E[\Phi(Z)]=\mathbb EU=\frac12,\qquad \operatorname{Var}(\Phi(Z))=\operatorname{Var}(U)=\frac1{12}.
$$

The random variable here is the CDF value evaluated at a random input, not the constant $\Phi(z)$ at a fixed number $z$.

#### Worked example 2.14 — A decreasing transform is also uniform (A3-Q7)

Let $X\sim\operatorname{Exp}(2)$ and $U=e^{-2X}$. Its range is $(0,1)$ up to endpoints of probability zero. Because the exponential is decreasing in $X$, for $0<u<1$:

$$
P(U\le u)=P\!\left(X\ge-\frac12\log u\right)=e^{-2(-\frac12\log u)}=u.
$$

Hence $U\sim U(0,1)$ and $1-U$ is also uniform on $(0,1)$. The second variable equals $F_X(X)=1-e^{-2X}$, so the probability integral transform reaches the same result directly.

#### 2.4.5 Convexity and Jensen’s inequality

A function $g$ is convex on an interval if its value at an interpolated point is no greater than the corresponding interpolation of its values. A concave function satisfies the reverse inequality. A twice-differentiable function with $g^{\prime\prime}(x)\ge0$ throughout an interval is convex there; $g^{\prime\prime}(x)\le0$ gives concavity.

$$
g(tx+(1-t)y)\le tg(x)+(1-t)g(y),\qquad 0\le t\le1.
$$

If $X$ takes values in the interval and the relevant expectations exist, Jensen’s inequality compares the function of the mean with the mean of the function. The first inequality is for convex $g$, the second for concave $g$:

$$
g(\mathbb EX)\le\mathbb E[g(X)],\qquad g(\mathbb EX)\ge\mathbb E[g(X)].
$$

For a differentiable convex function, a useful derivation uses its tangent line at $\mu=\mathbb EX$: $g(x)\ge g(\mu)+g\prime(\mu)(x-\mu)$. Taking expectations removes the last term and gives $\mathbb E[g(X)]\ge g(\mu)$. The general inequality also covers convex functions that are not differentiable everywhere, such as $|x|$.

$$
\mathbb E[X^2]\ge(\mathbb EX)^2,\qquad \mathbb E|X|\ge|\mathbb EX|,\qquad \mathbb E[\log X]\le\log\mathbb EX\quad(X>0).
$$

The last comparison uses concavity of $\log x$ on $(0,\infty)$ and assumes the expectations are well-defined. Equality holds for affine $g$; for strictly convex or strictly concave functions it is strict when $X$ is nonconstant, assuming the expectations are finite.

#### Worked example 2.15 — Checking the inequality for a uniform variable

As a direct illustration of the lecture inequality, take $X\sim U(0,1)$ and $g(x)=\log x$. The logarithm is concave, and:

$$
\mathbb E[\log X]=\int_0^1\log x\,dx=-1,\qquad \log(\mathbb EX)=\log\!\left(\frac12\right)=-\log2\approx-0.6931.
$$

Thus $\mathbb E[\log X]<\log(\mathbb EX)$, in the correct direction. Although $\log x$ tends to negative infinity near zero, its integral here is finite.

#### 2.4.6 Kullback-Leibler divergence and a Jensen proof

For probability densities $p$ and $q$, the Kullback-Leibler (KL) divergence, also called relative entropy, is:

$$
D_{\mathrm{KL}}(p\Vert q)=\int p(x)\log\frac{p(x)}{q(x)}\,dx\ge0.
$$

Use the usual conventions: the contribution where $p=0$ is zero, while $q=0$ on a set carrying positive $p$-probability makes the divergence $+\infty$. Equality holds exactly when the densities agree almost everywhere. KL divergence measures a difference between distributions but is generally asymmetric.

The lecture proof is clearest when both densities are positive and normalized on a common support $S$. If $X$ has density $p$, put $R=q(X)/p(X)$. Then $\mathbb E_pR=\int_Sq(x)\,dx=1$. Since $-\log$ is convex, Jensen gives:

$$
D_{\mathrm{KL}}(p\Vert q)=\mathbb E_p[-\log R]\ge-\log(\mathbb E_pR)=-\log1=0.
$$

More generally, when the supports differ, $\mathbb E_p[q(X)/p(X)]=\int_{\{p>0\}}q(x)\,dx\le1$, not necessarily $1$. If $q=0$ on a region with positive $p$-probability, the divergence is infinite; otherwise the bound remains nonnegative. This support condition prevents an invalid simplification of the integral.

#### Worked example 2.16 — An asymmetric divergence

As an illustration of the lecture definition, take $p(x)=1$ and $q(x)=2x$ on $(0,1)$, both zero elsewhere. Both integrate to one and are positive on the common interior. Direct integration gives:

$$
D_{\mathrm{KL}}(p\Vert q)=\int_0^1\log\frac1{2x}\,dx=1-\log2\approx0.30685,\qquad D_{\mathrm{KL}}(q\Vert p)=\int_0^1 2x\log(2x)\,dx=\log2-\frac12\approx0.19315.
$$

Both results are nonnegative, but they differ. The example is an added illustration of the slide definition, rather than an assignment question.

#### 2.4.7 Additional distribution names in the slides

Recognize the models without treating their full theory as a separate exam unit: a hypergeometric variable counts successes in simple random sampling without replacement from a finite population; a negative-binomial variable describes repeated independent trials until a fixed number of successes, with either a trial-count or failure-count convention; and a beta variable takes values on the unit interval. A square of a standard normal variable is a chi-squared variable with one degree of freedom.

The integer-shape Gamma distribution arising from a sum of independent exponential waiting times is developed further in the in-scope Chapter 3 material.

## 3. Chapter 3: Joint Distributions

This chapter studies several random variables together. Its central questions are how to read a joint distribution, extract marginal and conditional distributions, describe dependence, and analyze sums. The examination includes material through printed slide Page 58, inclusive.

### 3.1 Joint, Marginal, and Conditional Distributions

#### A distribution for two variables

The joint cumulative distribution function (CDF) records the probability that two thresholds are met simultaneously. A joint probability mass function (PMF) applies to a discrete pair, while a joint probability density function (PDF) describes a continuous pair:

$$
F_{XY}(x,y)=P(X\le x,Y\le y),\qquad p_{XY}(x,y)=P(X=x,Y=y),\qquad P((X,Y)\in A)=\iint_A f_{XY}(x,y)\,dx\,dy.
$$

A joint CDF is nondecreasing and right-continuous in each coordinate, is zero when either coordinate tends to negative infinity, and tends to one when both tend to positive infinity. For a continuous joint density:

$$
F_{XY}(x,y)=\int_{-\infty}^{x}\int_{-\infty}^{y}f_{XY}(u,v)\,dv\,du,\qquad f_{XY}(x,y)=\frac{\partial^2}{\partial x\,\partial y}F_{XY}(x,y).
$$

The mixed-derivative formula applies at points where the density is continuous and the derivative exists.

A joint PMF or PDF is nonnegative and sums or integrates to one. The support is the region where probability can occur; density is zero outside it. A density value is not the probability of an individual point.

To obtain a marginal, remove the other variable by summing or integrating. A CDF marginal can also be obtained by letting the other threshold tend to infinity:

$$
p_X(x)=\sum_y p_{XY}(x,y),\quad f_X(x)=\int_{-\infty}^{\infty}f_{XY}(x,y)\,dy,\quad F_X(x)=\lim_{y\to\infty}F_{XY}(x,y).
$$

The roles of $X$ and $Y$ can be exchanged. For continuous variables, integrate over the actual support; the allowed range of one variable can depend on the other. For instance, the region $0<x<y<1$ gives $x<y<1$ when $x$ is fixed, and $0<x<y$ when $y$ is fixed.

For an integrable function $g(X,Y)$, calculate its expectation directly from the joint distribution:

$$
\mathbb E[g(X,Y)]=\sum_x\sum_y g(x,y)p_{XY}(x,y)\quad\text{or}\quad\iint_D g(x,y)f_{XY}(x,y)\,dx\,dy.
$$

A rectangle probability follows by inclusion-exclusion. For $a<b$ and $c<d$:

$$
P(a<X\le b,c<Y\le d)=F_{XY}(b,d)-F_{XY}(a,d)-F_{XY}(b,c)+F_{XY}(a,c).
$$

This quantity must be nonnegative for every rectangle. Separate monotonicity in each argument does not alone guarantee a valid joint CDF. For a nonrectangular event such as $X+Y\le1$, intersect that event with the support and integrate over the resulting region.

#### Condition on one variable

For a discrete pair, the conditional PMF divides joint mass by the mass of the conditioning value. For a pair with a joint density, the analogous density ratio applies wherever the marginal density is positive:

$$
p_{X\mid Y}(x\mid y)=\frac{p_{XY}(x,y)}{p_Y(y)},\qquad f_{X\mid Y}(x\mid y)=\frac{f_{XY}(x,y)}{f_Y(y)},\qquad f_{XY}(x,y)=f_{X\mid Y}(x\mid y)f_Y(y).
$$

Although $P(Y=y)=0$ for a continuous $Y$, the conditional density is meaningful as a ratio of densities. Intuitively, condition first on a narrow interval near $y$ and then shrink its width. For each fixed admissible $y$, the resulting conditional density integrates to one over its conditional support.

#### Worked example 3.1: Normalization and a triangular event

**Source: A3-Q8.** Let $f_{XY}(x,y)=k e^{-(3x+4y)}$ for $x,y>0$, and zero elsewhere. Find $k$, the joint CDF, and $P(X+Y\le1)$.

Normalize over the positive quadrant. The resulting density factors into an Exp$(3)$ density in $x$ and an Exp$(4)$ density in $y$:

$$
1=k\int_0^\infty e^{-3x}\,dx\int_0^\infty e^{-4y}\,dy=\frac{k}{12},\qquad k=12,\qquad f_{XY}(x,y)=3e^{-3x}\,4e^{-4y}.
$$

Thus, for $x,y>0$, and with value zero if either threshold is nonpositive:

$$
F_{XY}(x,y)=(1-e^{-3x})(1-e^{-4y}).
$$

The event $X+Y\le1$ is a triangle in the positive quadrant. Integrating first in $y$ gives:

$$
\begin{aligned}
P(X+Y\le1)&=\int_0^1\int_0^{1-x}12e^{-3x-4y}\,dy\,dx\\
&=\int_0^1 3e^{-3x}\bigl(1-e^{-4(1-x)}\bigr)\,dx\\
&=1-4e^{-3}+3e^{-4}\approx0.85580.
\end{aligned}
$$

The upper bound for $y$ is $1-x$, rather than $1$: the support must also satisfy the event. The result lies in $[0,1]$, as a probability must.

#### Worked example 3.2: Marginals and a conditional density

**Source: A3-Q9; conditional part is an extension.** Let $f_{XY}(x,y)=e^{-y}$ for $0<x<y<\infty$, and zero elsewhere. Find both marginals and describe the distribution of $X$ given $Y=y$.

$$
f_X(x)=\int_x^\infty e^{-y}\,dy=e^{-x}\quad(x>0),\qquad f_Y(y)=\int_0^y e^{-y}\,dx=ye^{-y}\quad(y>0).
$$

For $y>0$, divide by $f_Y(y)$ and retain the conditional support:

$$
f_{X\mid Y}(x\mid y)=\frac{e^{-y}}{ye^{-y}}=\frac1y,\quad 0<x<y;\qquad X\mid Y=y\sim U(0,y),\quad \mathbb E[X\mid Y=y]=\frac y2.
$$

The conditional support changes with the observed value of the other variable. That dependence already gives a useful way to see why the two variables are not independent.

#### Worked example 3.3: Reconstruct a joint density

**Source: A3-Q10.** Suppose $f_Y(y)=5y^4$ for $0<y<1$, and given $Y=y$, $f_{X\mid Y}(x\mid y)=3x^2/y^3$ for $0<x<y<1$. Find $P(X>1/2)$.

Multiplying the densities gives $f_{XY}(x,y)=15x^2y$ on $0<x<y<1$. The target region additionally requires $x>1/2$, so $1/2<y<1$ and $1/2<x<y$:

$$
P(X>1/2)=\int_{1/2}^{1}\int_{1/2}^{y}15x^2y\,dx\,dy=\frac{47}{64}=0.734375.
$$

A conditional density and a marginal density multiply to a joint density, not to a marginal probability. Draw the support before selecting bounds.

### 3.2 Independence, Covariance, Correlation, and Linear Prediction

#### Independence and the full support

$X$ and $Y$ are independent when knowing one does not change the distribution of the other. The joint CDF must factor for every pair of real thresholds. In a discrete model, factor the joint PMF; for a density model, factor the joint PDF almost everywhere:

$$
F_{XY}(x,y)=F_X(x)F_Y(y),\qquad p_{XY}(x,y)=p_X(x)p_Y(y),\qquad f_{XY}(x,y)=f_X(x)f_Y(y).
$$

For more than two variables, mutual independence requires joint CDF factorization for all combinations of thresholds. Pairwise independence alone is not enough.

Check the density including the region where it is zero. A formula like $f_{XY}(x,y)=g(x)h(y)$ inside a triangular region does not automatically factor on the entire plane: its support restriction may couple the variables. Under independence, integrable functions of $X$ and $Y$ also factor in expectation:

$$
X\perp Y\quad\Longrightarrow\quad \mathbb E[g(X)h(Y)]=\mathbb E[g(X)]\mathbb E[h(Y)].
$$

#### Worked example 3.4: Complete an independent joint PMF

**Source: A4-Q1.** For independent $X$ and $Y$, the joint PMF has the following entries. Find $a,b,c$:

$$
\begin{array}{c|ccc}
&y_1&y_2&y_3\\\hline
x_1&a&1/9&c\\
x_2&1/9&b&1/3
\end{array}
$$

Independence makes each $2\times2$ cross-product equal. The known entries imply $ab=1/81$ and $bc=1/27$, so $b>0$. Normalization gives $a+b+c=4/9$. Substitution yields:

$$
a=\frac1{81b},\quad c=\frac1{27b},\quad b+\frac4{81b}=\frac49\quad\Longrightarrow\quad(9b-2)^2=0.
$$

$$
\boxed{a=\frac1{18},\qquad b=\frac29,\qquad c=\frac16.}
$$

The completed table has nonnegative entries summing to one, and the first row is one-half of the second row in every column. Both checks support the result.

#### Covariance and correlation

Covariance measures joint deviation from the means. Correlation rescales covariance by both standard deviations, so it measures the direction and strength of a linear relationship without depending on measurement units:

$$
\operatorname{Cov}(X,Y)=\mathbb E[(X-\mathbb EX)(Y-\mathbb EY)]=\mathbb E[XY]-\mathbb EX\,\mathbb EY,\qquad \rho_{XY}=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}.
$$

Assume finite second moments; $\rho_{XY}$ also requires $\sigma_X,\sigma_Y>0$. Covariance is symmetric and bilinear, so constants factor out and a sum can be expanded term by term:

$$
\begin{aligned}
\operatorname{Cov}(aX+b,cY+d)&=ac\operatorname{Cov}(X,Y),\\
\operatorname{Var}(aX+bY)&=a^2\operatorname{Var}(X)+b^2\operatorname{Var}(Y)+2ab\operatorname{Cov}(X,Y),\\
\operatorname{Cov}(aX+bY,cX+dY)&=ac\operatorname{Var}(X)+bd\operatorname{Var}(Y)+(ad+bc)\operatorname{Cov}(X,Y),\\
\operatorname{Var}\!\left(\sum_i a_iX_i\right)&=\sum_i a_i^2\operatorname{Var}(X_i)+2\sum_{i<j}a_ia_j\operatorname{Cov}(X_i,X_j).
\end{aligned}
$$

Linearity of expectation never requires independence when the expectations exist. Variance addition without covariance terms requires those terms to be zero. Independence implies zero covariance, but zero covariance alone does not imply independence.

#### Worked example 3.5: Uncorrelated but dependent variables

**Source: A4-Q4.** Let $f_{XY}(x,y)=1$ for $|y|<x<1$ with $x>0$, and zero elsewhere. Find the means, covariance, and determine independence.

The support is a triangle. For fixed $x$, the variable $y$ ranges from $-x$ to $x$; for fixed $y$, the variable $x$ ranges from $|y|$ to $1$. Thus:

$$
f_X(x)=\int_{-x}^{x}1\,dy=2x\quad(0<x<1),\qquad f_Y(y)=\int_{|y|}^{1}1\,dx=1-|y|\quad(|y|<1).
$$

By symmetry, $\mathbb EY=0$, and the integrand for $\mathbb E[XY]$ is odd in $y$. Direct integration gives:

$$
\mathbb EX=\int_0^1 2x^2\,dx=\frac23,\qquad \mathbb EY=0,\qquad \mathbb E[XY]=\int_0^1\int_{-x}^x xy\,dy\,dx=0,\qquad \operatorname{Cov}(X,Y)=0.
$$

In fact, $\operatorname{Var}(X)=1/18$ and $\operatorname{Var}(Y)=1/6$, so the correlation is well defined and equals zero. However, the support makes $\{X<1/4,Y>1/2\}$ impossible, while each event has positive marginal probability:

$$
P(X<1/4,Y>1/2)=0,\qquad P(X<1/4)P(Y>1/2)=\frac1{16}\cdot\frac18=\frac1{128}>0.
$$

The variables are therefore uncorrelated but dependent. This is an event-level test over regions of positive probability, rather than a comparison at a single density point.

#### Worked example 3.6: Correlation of linear combinations

**Source: A4-Q2.** Let independent $X,Y\sim\operatorname{Poisson}(\lambda)$, with $\lambda>0$, and define $U=2X+Y$, $V=2X-Y$. Since each variable has variance $\lambda$ and their covariance is zero:

$$
\operatorname{Var}(U)=5\lambda,\qquad\operatorname{Var}(V)=5\lambda,\qquad\operatorname{Cov}(U,V)=4\lambda-\lambda=3\lambda,\qquad\boxed{\rho_{UV}=\frac35}.
$$

In A4-Q3, the number of tails is always $Y=n-X$ when $X$ counts heads. Hence $\operatorname{Cov}(X,Y)=-\operatorname{Var}(X)$ and $\rho_{XY}=-1$ whenever the variance is positive. If tosses are independent with a common heads probability $0<p<1$, then $\operatorname{Cov}(X,Y)=-np(1-p)$; a fair coin is the special case $p=1/2$.

#### Why correlation is bounded: best linear prediction

**Source: Chapter 3, printed Pages 35-36.** To approximate $Y$ by $a+bX$, minimize the mean squared error (MSE). Separate the mean and centered parts:

$$
\mathbb E[(Y-a-bX)^2]=(\mathbb EY-a-b\mathbb EX)^2+\operatorname{Var}(Y)+b^2\operatorname{Var}(X)-2b\operatorname{Cov}(X,Y).
$$

For $\operatorname{Var}(X)>0$, first choose $a=\mathbb EY-b\mathbb EX$ to eliminate the squared mean term. Differentiating the remaining quadratic in $b$ gives:

$$
b_*=\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(X)},\qquad a_*=\mathbb EY-b_*\mathbb EX,\qquad\widehat Y=\mathbb EY+b_*(X-\mathbb EX).
$$

If $\operatorname{Var}(Y)>0$ as well, the minimum is:

$$
\min_{a,b}\operatorname{MSE}=\operatorname{Var}(Y)-\frac{\operatorname{Cov}(X,Y)^2}{\operatorname{Var}(X)}=\operatorname{Var}(Y)(1-\rho_{XY}^2)\ge0.
$$

Consequently $-1\le\rho_{XY}\le1$. The closer $|\rho_{XY}|$ is to one, the smaller the best linear prediction error relative to $\operatorname{Var}(Y)$; a negative value near $-1$ represents a strong negative linear relationship.

### 3.3 Conditional Expectation and the Law of Total Expectation

For a fixed $y$, the conditional expectation is the weighted average of the possible values of $X$ using the conditional distribution. It may vary with $y$; writing that function as $g(y)$ gives $\mathbb E[X\mid Y]=g(Y)$, itself a random variable:

$$
g(y)=\mathbb E[X\mid Y=y]=\sum_x x\,p_{X\mid Y}(x\mid y)\quad\text{or}\quad\int_{-\infty}^\infty x f_{X\mid Y}(x\mid y)\,dx.
$$

The first expression applies to a discrete conditional distribution and the second to a conditional density. Assume $X$ is integrable. The law of total expectation averages this conditional mean over the distribution of $Y$:

$$
\mathbb EX=\mathbb E[\mathbb E(X\mid Y)]=\sum_y\mathbb E[X\mid Y=y]p_Y(y)\quad\text{or}\quad\int\mathbb E[X\mid Y=y]f_Y(y)\,dy.
$$

If $X$ and $Y$ are independent, the conditional distribution of $X$ is its marginal distribution, and $\mathbb E[X\mid Y]=\mathbb EX$ almost surely. For a payoff $Z=h(X,Y)$, use $\mathbb E[Z\mid X=x]=\int h(x,y)f_{Y\mid X}(y\mid x)\,dy$ and then average over $X$.

#### Worked example 3.7: A piecewise store profit

**Source: A4-Q6.** Weekly stock $X$ and demand $Y$ are independent and uniform on $[10,20]$. A stocked unit earns 1,000 yuan; when demand exceeds stock, each additionally sourced unit earns 500 yuan. Formulate the profit $Z$, find $\mathbb E[Z\mid X=x]$, and then find $\mathbb EZ$.

Interpretation of the assignment: the 500-yuan margin applies to the additional sourced units; the identical later lecture Example 3.17 makes this interpretation explicit. That later slide is used here only to clarify the wording, and does not extend the announced examination scope.

$$
Z=\begin{cases}1000Y,&Y\le X,\\1000X+500(Y-X)=500(X+Y),&Y>X.\end{cases}
$$

Independence ensures that $Y\mid X=x$ remains uniform on $[10,20]$. For $10\le x\le20$, split the conditional integral at $y=x$:

$$
\begin{aligned}
\mathbb E[Z\mid X=x]&=\frac1{10}\left[\int_{10}^{x}1000y\,dy+\int_x^{20}500(x+y)\,dy\right]\\
&=5000+1000x-25x^2.
\end{aligned}
$$

Finally, $\mathbb EX=15$ and $\mathbb E[X^2]=(10^2+10\cdot20+20^2)/3=700/3$, so:

$$
\mathbb EZ=5000+1000\mathbb EX-25\mathbb E[X^2]=\boxed{\frac{42500}{3}\approx14166.67}.
$$

The amount is in yuan per week. As checks, the conditional means at $x=10$ and $x=20$ are 12,500 and 15,000, respectively.

#### Worked example 3.8: A restarting experiment

**Source: Chapter 3, Example 3.11, printed Pages 41-42.** A miner chooses among three doors with equal probability. Door 1 leads to safety in 3 hours; doors 2 and 3 return the miner to the starting point in 5 and 7 hours. Assume the same choice rule applies after each return. Find the expected time to safety.

Let $m$ be the expected total time and condition on the first choice. After either return, the remaining expected time is again $m$:

$$
m=\frac13\bigl[3+(5+m)+(7+m)\bigr]=5+\frac23m\qquad\Longrightarrow\qquad\boxed{m=15}.
$$

The expected time is 15 hours. The additional unknown expectation belongs only to the branches that return to the starting point; it is not added to the escape branch.

### 3.4 Functions of Multiple Variables and Their Sums

#### CDF method and convolution

If $T=g(X,Y)$ and the pair has joint density $f_{XY}$, start from the event $g(X,Y)\le t$. Integrating the joint density over that region gives $F_T(t)$; differentiating gives a density where the CDF is differentiable. For the common case $S=X+Y$:

$$
\begin{aligned}
F_S(s)&=\int_{-\infty}^{\infty}\int_{-\infty}^{s-x}f_{XY}(x,y)\,dy\,dx,\\
f_S(s)&=\int_{-\infty}^{\infty}f_{XY}(x,s-x)\,dx,\qquad p_S(k)=\sum_xp_{XY}(x,k-x).
\end{aligned}
$$

The last formula applies to a discrete pair. Under independence, replace the joint density or PMF by the product of the marginals; these are the continuous and discrete convolution formulas. Integration or summation limits must satisfy both supports simultaneously.

#### Worked example 3.9: The sum of two uniform variables

**Source: A4-Q5.** Let independent $X,Y\sim U(0,1)$ and $T=X+Y$. For a fixed $t$, the integrand is one precisely when $0<x<1$ and $0<t-x<1$. Consequently:

$$
f_T(t)=\int_{\max(0,t-1)}^{\min(1,t)}1\,dx,\qquad 0<t<2.
$$

$$
f_T(t)=\begin{cases}
t,&0<t\le1,\\
2-t,&1<t<2,\\
0,&t\notin(0,2).
\end{cases}
$$

The density is triangular, and both pieces are needed because the allowable interval changes at $t=1$. A quick check gives $\int_0^1t\,dt+\int_1^2(2-t)\,dt=1$. The mean is $1$ and the variance is $1/6$ by independence.

#### Sums of independent exponential and Poisson variables

**Source: Chapter 3, printed Pages 46-47 and 50.** Let independent $T_1,T_2\sim\operatorname{Exp}(\lambda)$, using the rate parameter $\lambda$. For $t>0$, convolution gives:

$$
f_{T_1+T_2}(t)=\int_0^t\lambda e^{-\lambda x}\lambda e^{-\lambda(t-x)}\,dx=\lambda^2te^{-\lambda t}.
$$

Repeating convolution gives the integer-shape Gamma result. If $T_1,\ldots,T_r$ are independent Exp$(\lambda)$ variables, with integer $r\ge1$:

$$
S_r=\sum_{i=1}^rT_i,\qquad f_{S_r}(t)=\frac{\lambda^r t^{r-1}e^{-\lambda t}}{(r-1)!}\quad(t>0),\qquad \mathbb ES_r=\frac r\lambda,\quad \operatorname{Var}(S_r)=\frac r{\lambda^2}.
$$

To see the induction step, convolve the density for $r$ waiting times with one more exponential density. The integral of $x^{r-1}$ produces the next factorial:

$$
f_{S_{r+1}}(t)=\frac{\lambda^{r+1}e^{-\lambda t}}{(r-1)!}\int_0^t x^{r-1}\,dx=\frac{\lambda^{r+1}t^re^{-\lambda t}}{r!},\quad t>0.
$$

This is a Gamma distribution with shape $r$ and rate $\lambda$; its density is zero for $t<0$. Its mean and variance follow directly by adding those of the independent waiting times.

For independent Poisson variables, use discrete convolution. For a nonnegative integer $k$:

$$
\begin{aligned}
X\sim\operatorname{Poisson}(\lambda_1),\ Y\sim\operatorname{Poisson}(\lambda_2),\ X\perp Y:\qquad
P(X+Y=k)&=e^{-(\lambda_1+\lambda_2)}\sum_{j=0}^k\frac{\lambda_1^j}{j!}\frac{\lambda_2^{k-j}}{(k-j)!}\\
&=e^{-(\lambda_1+\lambda_2)}\frac{(\lambda_1+\lambda_2)^k}{k!}.
\end{aligned}
$$

The last equality is the binomial theorem, so $X+Y\sim\operatorname{Poisson}(\lambda_1+\lambda_2)$ exactly. An arbitrary weighted sum need not be Poisson: $2X$ cannot take odd values.

#### Sums and linear combinations of independent normal variables

**Source: Chapter 3, printed Pages 48-49.** The normal result follows from convolution. In the standard-normal case, completing the square yields:

$$
\begin{aligned}
X,Y&\sim N(0,1),\quad X\perp Y,\\
f_{X+Y}(s)&=\frac1{2\pi}\int_{-\infty}^{\infty}\exp\!\left[-\frac{x^2+(s-x)^2}{2}\right]dx\\
&=\frac{e^{-s^2/4}}{2\pi}\int_{-\infty}^{\infty}e^{-(x-s/2)^2}\,dx=\frac1{2\sqrt\pi}e^{-s^2/4}.
\end{aligned}
$$

This is the density of $N(0,2)$. More generally, for independent $X_i\sim N(\mu_i,\sigma_i^2)$ and coefficients not all zero:

$$
\sum_i a_iX_i\sim N\!\left(\sum_i a_i\mu_i,\ \sum_i a_i^2\sigma_i^2\right).
$$

This is an exact distributional result for any number of independent normal variables. Square the coefficients when computing the variance.

#### Worked example 3.10: Repair times

**Source: A4-Q7.** Three independent normal repair times have means $45,50,75$ minutes and variances $10,12,14$ minutes squared. Let $S$ be their total. The total has mean $170$ and variance $36$, so its standard deviation is $6$:

$$
S\sim N(170,36),\qquad P(S\le180)=\Phi\!\left(\frac{180-170}{6}\right)=\Phi(5/3)\approx\boxed{0.95221}.
$$

The normal distribution for the total is exact; the displayed decimal is a numerical rounding of the standard-normal probability.

### 3.5 Central Limit Theorem and Normal Approximation

#### What the theorem says

The central limit theorem (CLT) gives an approximate distribution for a standardized sum when exact convolution is inconvenient. Let $X_1,\ldots,X_n$ be independent and identically distributed (i.i.d.), with finite mean $\mu$ and finite, positive variance $\sigma^2$. Define $S_n=\sum_iX_i$ and $\overline X_n=S_n/n$. Then:

$$
\frac{S_n-n\mu}{\sigma\sqrt n}=\frac{\sqrt n(\overline X_n-\mu)}{\sigma}\xrightarrow{d}N(0,1),\qquad n\to\infty.
$$

The arrow denotes convergence in distribution. For large samples, the practical approximations are:

$$
S_n\ \overset{\mathrm{approx}}{\sim}\ N(n\mu,n\sigma^2),\qquad\overline X_n\ \overset{\mathrm{approx}}{\sim}\ N(\mu,\sigma^2/n).
$$

The sum has standard deviation $\sigma\sqrt n$; the sample mean has standard deviation $\sigma/\sqrt n$. The original variables need not be normally distributed. If the summands are independent normal variables, Section 3.4 gives an exact normal result at any sample size.

The lecture uses $n\ge30$ as a rule of thumb; the actual approximation error depends on the underlying distribution and the target probability. Generalizations to dependent or non-identically distributed variables need additional hypotheses; neither dependence nor unequal distributions alone guarantees the CLT.

#### Worked example 3.11: Sequential light bulbs

**Source: A4-Q8.** Forty bulbs are used one after another; each has an exponential lifetime with mean 25 days. Find the probability that their total lifetime exceeds 900 days.

The assignment specifies the marginal lifetime distribution but does not explicitly state independence. For the following standard model, assume the bulb lifetimes are independent; their common distribution then makes them i.i.d.

$$
\mu=25,\quad\sigma^2=25^2,\quad\mathbb ES_{40}=1000,\quad\operatorname{SD}(S_{40})=25\sqrt{40}\approx158.114.
$$

The CLT approximation is:

$$
P(S_{40}>900)\approx1-\Phi\!\left(\frac{900-1000}{25\sqrt{40}}\right)=\Phi(0.63246)\approx\boxed{0.73646}.
$$

The exact independent-lifetime model gives a Gamma sum with shape $40$ and rate $1/25$. As an optional accuracy check, integrate the Gamma density or count Poisson arrivals:

$$
P(S_{40}>900)=e^{-36}\sum_{j=0}^{39}\frac{36^j}{j!}\approx0.72630.
$$

The exact value and the CLT estimate differ because a normal approximation is being used for a finite, right-skewed sum. Independence is consequential: if all lifetimes were the same exponential random variable $T$, each marginal would still have mean 25, but $P(40T>900)=e^{-0.9}\approx0.40657$.

#### Binomial normal approximation and continuity correction

For $X\sim\operatorname{Binomial}(n,p)$, write $X$ as a sum of $n$ independent Bernoulli indicators. Its mean and standard deviation are:

$$
\mu=np,\qquad\sigma=\sqrt{np(1-p)},\qquad X\ \overset{\mathrm{approx}}{\sim}\ N(np,np(1-p)).
$$

The lecture uses $np\ge5$ and $n(1-p)\ge5$ as guidelines for the normal approximation. They do not guarantee a specified error. For large $n$ and small $p$, a Poisson$(np)$ approximation is another option; the lecture gives $n>100$, $p<0.05$ as a rule of thumb. Compare against the exact binomial model when precision matters.

For integer outcomes, translate the verbal condition first, then move the continuous approximating boundary by half a unit. The following approximations use $\mu=np$ and $\sigma=\sqrt{np(1-p)}$:

| Discrete event | Normal approximation |
| --- | --- |
| $P(X\le k)$ | $\Phi((k+0.5-\mu)/\sigma)$ |
| $P(X<k)=P(X\le k-1)$ | $\Phi((k-0.5-\mu)/\sigma)$ |
| $P(X\ge k)$ | $1-\Phi((k-0.5-\mu)/\sigma)$ |
| $P(X>k)=P(X\ge k+1)$ | $1-\Phi((k+0.5-\mu)/\sigma)$ |
| $P(k\le X\le l)$ | $\Phi((l+0.5-\mu)/\sigma)-\Phi((k-0.5-\mu)/\sigma)$ |

These are approximations of discrete probabilities by areas under a continuous normal curve. For a one-point probability, use the width-one interval $k-0.5<Y<k+0.5$ for the approximating normal variable $Y$. Do not apply this count correction automatically to a sum that is already continuous.

#### Worked example 3.12: The cutoff-slide virus problem

**Source: Chapter 3, Example 3.14, printed Page 58.** Each of 200 files is independently damaged with probability $0.2$. Let $X$ be the number damaged. Estimate the probability that fewer than 50 files are damaged.

$$
X\sim\operatorname{Binomial}(200,0.2),\qquad\mu=40,\qquad\sigma=\sqrt{32}.
$$

“Fewer than 50” means $X\le49$, so use $49.5$ as the upper boundary for the normal approximation:

$$
P(X<50)=P(X\le49)\approx\Phi\!\left(\frac{49.5-40}{\sqrt{32}}\right)\approx\boxed{0.95346}.
$$

Rounding the standardized value to 1.68 gives approximately 0.9535, as in the slides. Using 50.5 would correspond to the different event that includes 50 damaged files.

#### Worked example 3.13: Air-conditioning capacity

**Source: A4-Q9.** A hotel has 500 rooms, occupied independently with probability 0.8; each room has an air conditioner rated at 2 kilowatts (kW). Assume every occupied room simultaneously uses its air conditioner at that rating. Find the capacity needed for at least 99% probability of sufficient power.

Let $X$ be the number of occupied rooms. Then $X\sim\operatorname{Binomial}(500,0.8)$, with $\mu=400$ and $\sigma=\sqrt{80}$. If the system supports $k$ occupied rooms, its capacity is $2k$ kW and the condition is $P(X\le k)\ge0.99$.

**Normal approximation with continuity correction.** Use the 0.99 standard-normal quantile $z_{0.99}\approx2.32635$:

$$
\frac{k+0.5-400}{\sqrt{80}}\ge z_{0.99}\quad\Longrightarrow\quad k\ge400+z_{0.99}\sqrt{80}-0.5\approx420.3075.
$$

Rounding up gives $k_{\mathrm{approx}}=421$ and a normal-approximation answer of $842$ kW. Under the same approximation, $P(X\le420)\approx0.98905$ and $P(X\le421)\approx0.99189$.

**Exact binomial check.** When a binomial calculator or exact computation is available, evaluate the discrete probabilities instead:

$$
P(X\le419)\approx0.98702578<0.99,\qquad P(X\le420)\approx0.99049358\ge0.99.
$$

Thus the exact minimum is $k_{\mathrm{exact}}=420$ rooms, or **840 kW**. The 842 kW answer is the result of the normal approximation; it differs because approximation error can change an integer cutoff. A normal estimate by itself does not certify the exact minimum.

#### Chapter 3 checklist

For a joint distribution, draw its support, determine marginal and conditional bounds, and check normalization. For covariance or a sum, state whether independence is available. For a CLT problem, distinguish an exact distribution from an approximation, use a standard deviation rather than a variance, and identify the correct integer event before continuity correction.

## Sources and Practice References

| Source | Scope |
| --- | --- |
| [Review outline](<00-review-outline.md>) | 13-module scope and practice map |
| [Core Concepts](<01-core-concepts.md>) | Compact definitions, formulas, conditions, and method selection |
| Chapter 1 slides | Entire chapter |
| Chapter 2 slides | Entire chapter |
| Chapter 3 slides | Through printed Page 58, document page 66 |
| Assignment 1 | Original statements: A1-Q1 onward |
| Assignment 2 | Original statements: A2-Q1 onward |
| Assignment 3 | Original statements: A3-Q1 onward |
| Assignment 4 | Original statements: A4-Q1 onward |

Slide references use the page numbers printed on the slides. An ID such as A3-Q6(2) means Assignment 3, Question 6, part 2. The assignment problems remain the primary source for practice.
