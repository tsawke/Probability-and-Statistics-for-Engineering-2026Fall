# PSE Midterm Complete Practice and Solutions

This Probability and Statistics for Engineering (PSE) practice collection covers all 36 main questions and their subparts in Assignments 1–4, plus lecture-based supplements. The scope is Chapters 1 and 2 and Chapter 3 through printed Page 58, including the central limit theorem. Assignment IDs are preserved; prompts are edited or translated for clarity, with lecture-example data and modeling assumptions supplied where needed. Consult the original assignment documents as the authoritative statements.

Part I contains the questions and Part II contains their solutions under matching IDs. A practice exam follows the announced structure of 6 true/false, 6 fill-in-the-blank, and 6 long-answer questions for 100 points. Its long-answer problems come from this collection and refer back to the corresponding solutions. The actual exam is closed-book; bring your own calculator. No formula sheet is provided, and necessary standard normal probability values will be supplied.

Notation: A probability mass function (PMF) gives discrete probabilities; a probability density function (PDF) yields continuous probabilities through integration; a cumulative distribution function (CDF) gives the probability of a value at or below its argument. $\Phi$ denotes the standard normal CDF. Independent and identically distributed (i.i.d.) variables are mutually independent with the same distribution. The central limit theorem (CLT) gives asymptotic normality for suitable standardized sums of i.i.d. variables. Mean squared error (MSE) is the expected squared prediction error; Kullback–Leibler (KL) divergence measures a difference between probability distributions.

## Outline Topic and Assignment Index

| Outline topic | Main assignment questions |
| --- | --- |
| 3.1 Events and probability rules | A1-Q1–Q2 |
| 3.2 Counting and geometric probability | A1-Q3–Q6 |
| 3.3 Conditional probability and Bayes’ rule | A1-Q2, Q7–Q8 |
| 3.4 Independence and reliability | A1-Q8–Q9 |
| 4.1 Random variables and moments | A2-Q1–Q4 |
| 4.2 Discrete distributions and waiting times | A2-Q1–Q3, Q5–Q8 |
| 4.3 Continuous distributions and normal calculations | A2-Q7–Q8; A3-Q1–Q3 |
| 4.4 Transformations and Jensen’s inequality | A3-Q4–Q7 |
| 5.1 Joint, marginal, and conditional distributions | A3-Q8–Q10; A4-Q1 |
| 5.2 Independence, covariance, and correlation | A4-Q1–Q4 |
| 5.3 Conditional and total expectation | A4-Q6 |
| 5.4 Sums and exact distribution results | A4-Q5, Q7–Q8 |
| 5.5 Central limit theorem and normal approximation | A4-Q8–Q9 |

Lecture supplements appear in Section 5 of Part I; the mock exam and its true/false and fill-in questions appear in Section 6.

## Part I: Questions

### 1. Assignment 1

#### A1-Q1

**Source:** Assignment 1, Question 1

After 10 years of service, 40% of computers have motherboard problems, 30% have hard-drive problems, and 15% have both. What is the probability that a randomly selected 10-year-old computer has a fully functioning motherboard and hard drive?

#### A1-Q2

**Source:** Assignment 1, Question 2

Among programmers at a firm, 70% know Java, 60% know Python, and 50% know both. A programmer is selected uniformly at random. Find the probability that the programmer (1) knows neither language, (2) knows Java but not Python, and (3) knows Java given that they know Python.

#### A1-Q3

**Source:** Assignment 1, Question 3

Derive the number of permutations and combinations when selecting with replacement. Specifically, for $n\ge1$ distinct types and $r\ge0$ selections, count (1) ordered sequences and (2) unordered selections, allowing repeated types.

#### A1-Q4

**Source:** Assignment 1, Question 4

There are $n$ pairs of shoes of different sizes, with left and right shoes distinguishable. Select $2k$ shoes uniformly without replacement, where $n,k$ are positive integers and $2k<n$. Find the probabilities of (1) exactly $k$ complete pairs, (2) no complete pair, and (3) exactly one complete pair.

#### A1-Q5

**Source:** Assignment 1, Question 5

Four male–female couples attend a party. The four men and four women are randomly paired for a dance, with all one-to-one matchings equally likely. Find the probability that at least one original couple is paired together.

#### A1-Q6

**Source:** Assignment 1, Question 6

Two numbers are randomly selected from $[0,1]$. Under the standard model in which the two selections are independent and uniform on $[0,1]$, find the probability that their sum is less than $7/5$.

#### A1-Q7

**Source:** Assignment 1, Question 7

In Chapter 1, Example 1.13, a rare disease has prevalence $1/100000$; a test has sensitivity $0.95$ and false-positive probability $0.001$. For people with a particular symptom, suppose prevalence becomes $1/1000$ while those conditional test probabilities stay the same within this group. If a symptomatic person tests positive, find their probability of having the disease and compare it with Example 1.13.

#### A1-Q8

**Source:** Assignment 1, Question 8

A family has two children. The children's genders are independent, and each child is equally likely to be a boy or girl. You meet one child chosen uniformly at random from the two and observe a boy. Find the probability that the other child is also a boy. Which reasoning is correct: (1) independence gives $1/2$; or (2) observing a boy leaves the equally likely family types $BB,BG,GB$, giving $1/3$? Explain why the other argument fails.

#### A1-Q9

**Source:** Assignment 1, Question 9

In the system shown in Assignment 1, components 1, 2, and 3 are in parallel; this group is in series with a second parallel group containing components 4 and 5. Each of the five components fails independently with probability $0.3$. A parallel group works if at least one component works; a series system works if both groups work. Find the system reliability.

### 2. Assignment 2

#### A2-Q1

**Source:** Assignment 2, Question 1

Fischer and Spassky play a chess match. The first player to win a game wins the match; after 10 successive draws the match is declared a draw. Each game is independently won by Fischer with probability $0.4$, won by Spassky with probability $0.3$, or drawn with probability $0.3$.

(1) Find the probability Fischer wins the match.

(2) Find the probability mass function of the match duration $N$, the number of games played.

#### A2-Q2

**Source:** Assignment 2, Question 2

You rent a house and receive five identical-looking keys, exactly one of which opens the front door. You try keys at random; $N$ counts trials through the first successful trial. Find the probability mass function of $N$ under each mechanism.

(1) You mark each failed key and never try it again; each trial chooses uniformly among the untried keys.

(2) At each trial, you choose independently and uniformly among all five keys.

#### A2-Q3

**Source:** Assignment 2, Question 3

There are 10 electrical elements of the same type, of which 2 are unqualified. Select one uniformly at random. If it is unqualified, discard it and select uniformly from the remaining elements; continue until a qualified element is selected. Let $X$ be the number of unqualified elements selected before the first qualified one. Find $\operatorname{Var}(X)$.

#### A2-Q4

**Source:** Assignment 2, Question 4

The density of a continuous random variable $X$ is

$$
f(x)=\begin{cases}ax+bx^2,&0<x<1,\\0,&\text{otherwise}.\end{cases}
$$

Given $E[X]=2/3$, find $\operatorname{Var}(X)$.

#### A2-Q5

**Source:** Assignment 2, Question 5

Let $X$ have a Poisson distribution with parameter $\lambda>0$. Show that its probability mass function increases monotonically up to $\lfloor\lambda\rfloor$, the largest integer not exceeding $\lambda$, and decreases thereafter. Identify the mode or modes, including the case of integer $\lambda$.

#### A2-Q6

**Source:** Assignment 2, Question 6; Chapter 2 life-insurance example

Continue the Chapter 2 life-insurance example. An insurer sells policies to 2,500 people, collecting 12 dollars from each, and pays 2,000 dollars for each death. Each person dies during the insured period with probability $0.002$; assume deaths are independent, as in the binomial model used in the slides. Calculate the probability that the insurer loses money, meaning profit is strictly less than zero. Give the exact binomial expression and a Poisson approximation.

#### A2-Q7

**Source:** Assignment 2, Question 7

Jobs are sent to a printer independently at a constant rate of 3 jobs per hour. Use the course model of a Poisson process with rate $3$ per hour.

(1) What is the expected time between jobs?

(2) A job has just arrived. What is the probability that the next job is sent within 5 minutes?

#### A2-Q8

**Source:** Assignment 2, Question 8; Chapter 2, printed Page 41

Continue the discussion on Chapter 2, printed Page 41. Explain and derive the relationship between the geometric distribution and the exponential distribution. In particular, let $T\sim\operatorname{Exp}(\lambda)$ with rate $\lambda>0$, and determine the distribution of $Y=\lceil T\rceil$. State the geometric support convention.

### 3. Assignment 3

#### A3-Q1

**Source:** Assignment 3, Question 1

In a country, household income is normally distributed with mean 900 coins and standard deviation 200 coins. (1) What proportion of households have incomes between 600 and 1,200 coins? (2) Food stamps are given to the poorest 3% of households. Find the income cutoff.

#### A3-Q2

**Source:** Assignment 3, Question 2

Let $X\sim N(\mu,\sigma^2)$, where $\sigma>0$. Suppose that the probability that $y^2+4y+X=0$ has no real roots is $0.5$. Determine $\mu$.

#### A3-Q3

**Source:** Assignment 3, Question 3

An English test score approximately follows $N(72,\sigma^2)$, with $\sigma>0$. The fraction of students scoring more than 96 is $0.023$. Find the probability that a score is between 60 and 84.

#### A3-Q4

**Source:** Assignment 3, Question 4

The diameter $D$ of a disk is uniformly distributed on $(a,b)$, where $0\le a<b$. Find the expected area of the disk.

#### A3-Q5

**Source:** Assignment 3, Question 5

Let $Z\sim N(0,1)$ and write $\Phi$ for its cumulative distribution function. Find $E[\Phi(Z)]$ and $\operatorname{Var}(\Phi(Z))$.

#### A3-Q6

**Source:** Assignment 3, Question 6

Let $X\sim N(0,1)$. Derive the probability density functions of (1) $Y_1=|X|$ and (2) $Y_2=2X^2+1$.

#### A3-Q7

**Source:** Assignment 3, Question 7

Let $X$ have an exponential distribution with rate $2$. Show that $Y_1=e^{-2X}$ and $Y_2=1-e^{-2X}$ each have a uniform distribution on $(0,1)$.

#### A3-Q8

**Source:** Assignment 3, Question 8

The joint density of $(X,Y)$ is

$$
f(x,y)=\begin{cases}ke^{-(3x+4y)},&x>0,\ y>0,\\0,&\text{otherwise}.\end{cases}
$$

(1) Determine $k$ and the joint cumulative distribution function $F(x,y)$. (2) Find $P(X+Y\le1)$.

#### A3-Q9

**Source:** Assignment 3, Question 9

The joint density of $(X,Y)$ is $f(x,y)=e^{-y}$ for $0<x<y<\infty$ and zero elsewhere. Find the marginal densities $f_X(x)$ and $f_Y(y)$.

#### A3-Q10

**Source:** Assignment 3, Question 10

The density of $Y$ is $f_Y(y)=5y^4$ for $0<y<1$ and zero elsewhere. Given $Y=y$, the conditional density of $X$ is $f_{X\mid Y}(x\mid y)=3x^2/y^3$ for $0<x<y<1$ and zero outside $0<x<y$. Find $P(X>0.5)$.

### 4. Assignment 4

#### A4-Q1

**Source:** Assignment 4, Question 1

Suppose $X$ and $Y$ are independent discrete random variables with the following joint probability mass function. Find $a$, $b$, and $c$.

$$
\begin{array}{c|ccc}
 & y_1 & y_2 & y_3\\\hline
x_1 & a & 1/9 & c\\
x_2 & 1/9 & b & 1/3
\end{array}
$$

#### A4-Q2

**Source:** Assignment 4, Question 2

Let $X$ and $Y$ be independent Poisson random variables, each with parameter $\lambda$. Put $U=2X+Y$ and $V=2X-Y$. Find the correlation coefficient between $U$ and $V$.

#### A4-Q3

**Source:** Assignment 4, Question 3

A coin is tossed $n$ times. Let $X$ and $Y$ be the numbers of heads and tails, respectively. Find their covariance and correlation coefficient.

#### A4-Q4

**Source:** Assignment 4, Question 4

The joint density of $(X,Y)$ is $f_{XY}(x,y)=1$ for $|y|<x<1$ and zero otherwise. (1) Find $E[X]$, $E[Y]$, and $\operatorname{Cov}(X,Y)$. (2) Are $X$ and $Y$ independent?

#### A4-Q5

**Source:** Assignment 4, Question 5

Let $X$ and $Y$ be independent and uniformly distributed on $(0,1)$. Find the probability density function of $T=X+Y$.

#### A4-Q6

**Source:** Assignment 4, Question 6

A store's weekly purchases $X$ and weekly customer demand $Y$ for a product are independent and both uniform on $[10,20]$. The profit per unit sold is 1,000 yuan. If demand exceeds purchases, the store orders goods from other stores, and the profit per unit is 500 yuan in this case. (1) Express weekly profit $Z$ in terms of $X$ and $Y$. (2) Find $E[Z\mid X=x]$. (3) Find $E[Z]$.

#### A4-Q7

**Source:** Assignment 4, Question 7

The times $X_1,X_2,X_3$ for three successive repair tasks are independent normal random variables with means $45,50,75$ minutes and variances $10,12,14$ minutes squared, respectively. Find the probability that all three tasks are completed within 180 minutes.

#### A4-Q8

**Source:** Assignment 4, Question 8

Forty light bulbs each have an exponential lifetime with mean 25 days. One bulb is used at a time and replaced immediately when it fails. Find the probability that their total operating time exceeds 900 days.

#### A4-Q9

**Source:** Assignment 4, Question 9

A hotel has 500 rooms, each equipped with a 2-kilowatt (kW) air conditioner. Each room is independently occupied with probability $0.8$. How many kilowatts of power are required to have enough air-conditioning power with probability at least $0.99$?

### 5. Lecture Supplements

#### S01

**Source:** Lecture Chapters 2 and 3: CDFs, jumps, and density (adapted)

A random variable $X$ takes the values $-1,0,2$ with respective probabilities $0.2,0.3,0.5$. Find its CDF $F_X$, its jump at $0$, $P(0\le X\le2)$, and $P(0<X\le2)$. Separately, a continuous variable $Y$ has density $f_Y(y)=2y$ on $0<y<1$ and zero elsewhere. Find $f_Y(3/4)$, $P(Y=3/4)$, and $P(Y>1/2)$.

#### S02

**Source:** Lecture Chapter 1: pairwise, mutual, and conditional independence (adapted)

Toss two independent fair coins. Let $A$ mean that the first is heads, $B$ that the second is heads, and $C$ that the two outcomes match. Are $A,B,C$ pairwise independent? Are they mutually independent? Now let $D$ be the event that exactly one coin is heads. Are $A$ and $B$ independent conditional on $D$? Justify each answer.

#### S03

**Source:** Lecture Chapter 2: Jensen inequality and Kullback–Leibler divergence (adapted)

Let $X$ have density $p(x)=2x$ on $(0,1)$, and let $q(x)=1$ on $(0,1)$. (a) Compute $E[\ln X]$ and compare it with $\ln E[X]$ using Jensen’s inequality. (b) Compute $D_{\mathrm{KL}}(p\Vert q)=\int_0^1p(x)\ln(p(x)/q(x))\,\mathrm{d}x$ and show its nonnegativity using Jensen’s inequality.

#### S04

**Source:** Lecture Chapter 2: inverse-CDF sampling (adapted)

Let $U\sim\operatorname{Uniform}(0,1)$ and $\lambda>0$. Use the inverse CDF method to construct a variable with exponential rate $\lambda$ from $U$, and verify its distribution.

#### S05

**Source:** Lecture Chapter 3: best affine prediction and correlation (adapted)

Suppose $X,Y$ have finite second moments, $E[X]=2$, $E[Y]=4$, $\operatorname{Var}(X)=4$, $\operatorname{Var}(Y)=9$, and correlation $\rho=1/3$. Find the affine predictor $a+bX$ minimizing $E[(Y-a-bX)^2]$ and its minimum mean squared error.

#### S06

**Source:** Lecture Chapter 3, Example 3.11: first-step expectation (adapted)

A trapped miner chooses one of three doors with equal probability. Door 1 leads to safety in 3 hours. Doors 2 and 3 return the miner to the starting point after 5 and 7 hours, respectively. At every return, the miner independently repeats the same choice rule. Find the expected time to safety.

#### S07

**Source:** Lecture Chapter 3: discrete convolution and sums of Poisson variables (adapted)

Let $A\sim\operatorname{Poisson}(2)$ and $B\sim\operatorname{Poisson}(3)$ be independent. Find the distribution of $A+B$ and compute $P(A+B\le1)$. Derive the distribution by discrete convolution.

#### S08

**Source:** Lecture Chapter 3 through printed Page 58: CLT and continuity correction (adapted)

State the independent and identically distributed central limit theorem for a finite positive variance. Then suppose $N\sim\operatorname{Binomial}(100,0.4)$. Use a normal approximation with continuity correction to estimate $P(N\ge50)$. You may use $\Phi(1.93918)\approx0.97376$. Is the result exact?

#### S09

**Source:** Lecture Chapter 2: recognition of hypergeometric, negative binomial, and beta models (adapted)

(a) A simple random sample of 4 objects is drawn without replacement from 10 objects, 3 of which are marked. Identify the count distribution and find the probability of exactly 2 marked objects. (b) Independent Bernoulli trials have success probability $0.4$. Identify the distribution of the number of trials through the second success, and find the probability that the second success occurs on trial 5. (c) A variable has beta distribution with shape parameters $2,3$. Give its density and mean.

#### S10

**Source:** Lecture Chapter 2: discrete transformations and Poisson modes (adapted)

(a) Let $X$ be equally likely to take each of $-2,-1,0,1,2$. Find the probability mass function of $Y=X^2$. (b) Let $N\sim\operatorname{Poisson}(3)$. Find all modes of $N$ and justify the answer using ratios of consecutive masses.

### 6. Timed Practice Exam

Suggested time: 120 minutes. Each true/false question is worth 2 points and each fill-in question is worth 3 points; the long-answer questions are worth 15, 10, 10, 10, 10, and 15 points, respectively. Use $\Phi^{-1}(0.99)\approx2.32635$. In the last problem, let $N$ be the number of occupied rooms; you may also use $P(N\le419)=0.98702578$ and $P(N\le420)=0.99049358$.

#### True/False (12 points)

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

True or false: If $F_{XY}(x,y)$ is a joint cumulative distribution function, then for every real $y$, $\lim_{x\to\infty}F_{XY}(x,y)=F_Y(y)$.

#### T6

**Source:** Chapter 3, central limit theorem

True or false: For independent and identically distributed random variables with finite positive variance, the standardized sum converges in distribution to the standard normal as the sample size tends to infinity.

#### Fill in the Blanks (18 points)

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

#### Long-Answer Problems (70 points)

##### M1 — A1-Q4 (15 points)

There are $n$ pairs of shoes of different sizes, with left and right shoes distinguishable. Select $2k$ shoes uniformly without replacement, where $n,k$ are positive integers and $2k<n$. Find the probabilities of (1) exactly $k$ complete pairs, (2) no complete pair, and (3) exactly one complete pair.

##### M2 — A1-Q7 (10 points)

In Chapter 1, Example 1.13, a rare disease has prevalence $1/100000$; a test has sensitivity $0.95$ and false-positive probability $0.001$. For people with a particular symptom, suppose prevalence becomes $1/1000$ while those conditional test probabilities stay the same within this group. If a symptomatic person tests positive, find their probability of having the disease and compare it with Example 1.13.

##### M3 — A2-Q4 (10 points)

The density of a continuous random variable $X$ is

$$
f(x)=\begin{cases}ax+bx^2,&0<x<1,\\0,&\text{otherwise}.\end{cases}
$$

Given $E[X]=2/3$, find $\operatorname{Var}(X)$.

##### M4 — A3-Q6 (10 points)

Let $X\sim N(0,1)$. Derive the probability density functions of (1) $Y_1=|X|$ and (2) $Y_2=2X^2+1$.

##### M5 — A4-Q4 (10 points)

The joint density of $(X,Y)$ is $f_{XY}(x,y)=1$ for $|y|<x<1$ and zero otherwise. (1) Find $E[X]$, $E[Y]$, and $\operatorname{Cov}(X,Y)$. (2) Are $X$ and $Y$ independent?

##### M6 — A4-Q9 (15 points)

A hotel has 500 rooms, each equipped with a 2-kilowatt (kW) air conditioner. Each room is independently occupied with probability $0.8$. How many kilowatts of power are required to have enough air-conditioning power with probability at least $0.99$?

## Part II: Solutions

### 1. Assignment 1

#### A1-Q1 — Solution

Let $M$ and $H$ be the motherboard and hard-drive fault events. Inclusion–exclusion and the complement rule give

$$
P(M^c\cap H^c)=1-P(M\cup H)=1-[P(M)+P(H)-P(M\cap H)]=1-(0.40+0.30-0.15)=0.45.
$$

The required probability is $0.45$.

#### A1-Q2 — Solution

Let $J$ and $P$ denote knowledge of Java and Python. The three answers are

$$
\begin{aligned}
P(J^c\cap P^c)&=1-[0.7+0.6-0.5]=0.2,\\
P(J\cap P^c)&=P(J)-P(J\cap P)=0.7-0.5=0.2,\\
P(J\mid P)&=\frac{P(J\cap P)}{P(P)}=\frac{0.5}{0.6}=\frac56.
\end{aligned}
$$

#### A1-Q3 — Solution

(1) Each of the $r$ positions has $n$ choices, so the multiplication rule gives $n^r$ ordered sequences.

(2) An unordered selection is specified by nonnegative counts $(x_1,\ldots,x_n)$ with $x_1+\cdots+x_n=r$. Represent the $r$ selected objects by stars and separate the $n$ counts with $n-1$ bars. Choosing the $r$ star positions among $r+n-1$ positions gives

$$
\binom{n+r-1}{r}=\binom{n+r-1}{n-1}.
$$

Uniformly random ordered sequences generally induce unequal probabilities on the unordered multisets, since different multiplicity patterns correspond to different numbers of sequences.

#### A1-Q4 — Solution

Let $N$ be the number of complete pairs. There are $\binom{2n}{2k}$ equally likely subsets. To obtain exactly $k$ complete pairs, choose the $k$ pairs. For no pair, choose $2k$ distinct pairs and one shoe from each. For exactly one pair, choose that pair, then $2k-2$ distinct remaining pairs and one shoe from each. Therefore

$$
\begin{aligned}
P(N=k)&=\frac{\binom nk}{\binom{2n}{2k}},\\
P(N=0)&=\frac{\binom n{2k}2^{2k}}{\binom{2n}{2k}},\\
P(N=1)&=\frac{\binom n1\binom{n-1}{2k-2}2^{2k-2}}{\binom{2n}{2k}}.
\end{aligned}
$$

When $k=1$, the first and third events coincide, as their formulas do.

#### A1-Q5 — Solution

Let $A_i$ be the event that couple $i$ is paired correctly. For a specified set of $j$ couples, the other $4-j$ women can be assigned in $(4-j)!$ ways among $4!$ possible matchings, so the joint probability is $(4-j)!/4!$. Inclusion–exclusion yields

$$
P\left(\bigcup_{i=1}^4 A_i\right)=\sum_{j=1}^4(-1)^{j+1}\binom4j\frac{(4-j)!}{4!}=1-\frac12+\frac16-\frac1{24}=\frac58.
$$

#### A1-Q6 — Solution

The pair $(X,Y)$ is uniform on the unit square. The complement of $X+Y<7/5$ is the upper-right triangle with legs $3/5$. The boundary has probability zero. Thus

$$
P(X+Y<7/5)=1-\frac12\left(\frac35\right)^2=\frac{41}{50}=0.82.
$$

The original question says “randomly” without specifying a joint distribution; independence and uniformity make the geometric model explicit.

#### A1-Q7 — Solution

Let $D$ be disease and $+$ a positive test. Applying Bayes' rule in the symptomatic group,

$$
P(D\mid +)=\frac{0.95(0.001)}{0.95(0.001)+0.001(0.999)}=\frac{950}{1949}\approx0.487429.
$$

In the lecture example, the prior is $0.00001$, so

$$
P(D\mid +)=\frac{0.95(0.00001)}{0.95(0.00001)+0.001(0.99999)}\approx0.009411.
$$

The posterior rises from about $0.94\%$ to about $48.74\%$ because the prior prevalence is higher; the test's conditional probabilities are unchanged.

#### A1-Q8 — Solution

The first answer is correct: $1/2$. If the met child is selected independently of the children's genders, the other child's gender remains an independent fair draw. To verify the observation mechanism, the ordered family types $BB,BG,GB,GG$ each have prior probability $1/4$, but the probabilities of meeting a boy in these four cases are $1,1/2,1/2,0$. Hence

$$
P(BB\mid\text{met boy})=\frac{(1/4)(1)}{(1/4)(1)+(1/4)(1/2)+(1/4)(1/2)}=\frac12.
$$

The second argument incorrectly treats $BB,BG,GB$ as equally likely after this particular observation: $BB$ is twice as likely to produce a met boy as either mixed family. The result $1/3$ instead corresponds to learning only that the family has at least one boy.

#### A1-Q9 — Solution

The first group fails only when all three of its components fail; the second fails only when both of its components fail. The groups depend on disjoint independent components, so their working events are independent. The reliability is

$$
P(\text{system works})=(1-0.3^3)(1-0.3^2)=0.973\times0.91=0.88543.
$$

### 2. Assignment 2

#### A2-Q1 — Solution

(1) For Fischer to win on game $k$, the first $k-1$ games are drawn and he wins game $k$. Summing the disjoint cases gives

$$
P(F)=\sum_{k=1}^{10}(0.3)^{k-1}(0.4)=\frac{0.4(1-0.3^{10})}{0.7}\approx0.5714251972.
$$

(2) For $k<10$, reaching the end of game $k$ requires $k-1$ draws and then either player wins. For $N=10$, nine draws suffice: the tenth game's result may be a win or a draw. Therefore

$$
p_N(k)=\begin{cases}0.7(0.3)^{k-1},&k=1,2,\ldots,9,\\(0.3)^9,&k=10,\\0,&\text{otherwise}.\end{cases}
$$

The probabilities sum to one. In particular, assigning only a win to the tenth game would omit the ten-draw outcome.

#### A2-Q2 — Solution

(1) A uniformly random ordering of the five keys places the correct key equally likely at any position:

$$
P(N=k)=\begin{cases}1/5,&k=1,2,3,4,5,\\0,&\text{otherwise}.\end{cases}
$$

(2) The independent success probability at every trial is $1/5$. The event $N=k$ requires $k-1$ failures followed by a success:

$$
P(N=k)=\begin{cases}(4/5)^{k-1}(1/5),&k=1,2,\ldots,\\0,&\text{otherwise}.\end{cases}
$$

This is a geometric distribution with parameter $1/5$ on the one-based support.

#### A2-Q3 — Solution

Only $X=0,1,2$ are possible. After both unqualified elements are removed, the next element is certainly qualified. Thus

$$
P(X=0)=\frac8{10}=\frac45,\qquad P(X=1)=\frac2{10}\frac89=\frac8{45},\qquad P(X=2)=\frac2{10}\frac19=\frac1{45}.
$$

The first two moments and variance are

$$
E[X]=\frac8{45}+\frac2{45}=\frac29,\quad E[X^2]=\frac8{45}+\frac4{45}=\frac4{15},\quad \operatorname{Var}(X)=\frac4{15}-\left(\frac29\right)^2=\frac{88}{405}\approx0.217284.
$$

#### A2-Q4 — Solution

Normalization and the given expectation give

$$
\frac a2+\frac b3=1,\qquad \frac a3+\frac b4=\frac23\quad\Longrightarrow\quad a=2,\quad b=0.
$$

The resulting density $f(x)=2x$ on $(0,1)$ is nonnegative and integrates to one. Hence

$$
E[X^2]=\int_0^1x^2(2x)\,dx=\frac12,\qquad \operatorname{Var}(X)=\frac12-\left(\frac23\right)^2=\frac1{18}.
$$

#### A2-Q5 — Solution

For consecutive probabilities,

$$
p(k)=e^{-\lambda}\frac{\lambda^k}{k!},\qquad \frac{p(k)}{p(k-1)}=\frac{\lambda}{k},\quad k\ge1.
$$

Let $m=\lfloor\lambda\rfloor$. When $1\le k\le m$, the ratio is at least 1; when $k\ge m+1$, it is strictly below 1. Thus

$$
p(0)\le p(1)\le\cdots\le p(m)>p(m+1)>p(m+2)>\cdots.
$$

If $\lambda$ is a positive integer $m$, then $p(m)=p(m-1)$ and the two modes are $m-1,m$. If $\lambda$ is not an integer, $m$ is the unique mode. When $0<\lambda<1$, the first chain contains only $p(0)$ and the mode is 0.

#### A2-Q6 — Solution

Let $X$ count deaths. The assumptions give $X\sim\operatorname{Binomial}(2500,0.002)$. The profit in dollars and the loss event are

$$
G=2500(12)-2000X=30000-2000X,\qquad G<0\iff X>15\iff X\ge16.
$$

Exactly 15 deaths give zero profit, so they do not count as a loss. The exact probability is

$$
P(G<0)=\sum_{k=16}^{2500}\binom{2500}{k}(0.002)^k(0.998)^{2500-k}\approx0.0000674484.
$$

For the lecture approximation, $X$ is approximated by a Poisson variable with parameter $\lambda=np=5$. Hence

$$
P(G<0)\approx 1-\sum_{k=0}^{15}e^{-5}\frac{5^k}{k!}\approx0.0000690082.
$$

These are approximately $0.00674484\%$ and $0.00690082\%$, respectively.

#### A2-Q7 — Solution

Let $T$ be the next interarrival time in hours. In a Poisson process this is exponential with rate 3. Consequently

$$
T\sim\operatorname{Exp}(3),\qquad E[T]=\frac13\text{ hour}=20\text{ minutes}.
$$

Five minutes equals $5/60$ hour. Its exponential distribution gives

$$
P(T\le 5/60)=1-e^{-3(5/60)}=1-e^{-1/4}\approx0.221199.
$$

The Poisson-process assumption supplies the exponential waiting-time model; an average arrival rate alone would not determine the full waiting-time distribution.

#### A2-Q8 — Solution

Since $T>0$ almost surely, $Y$ takes values $1,2,\ldots$. For $k\ge1$, using the exponential survival function,

$$
P(Y=k)=P(k-1<T\le k)=e^{-\lambda(k-1)}-e^{-\lambda k}=(e^{-\lambda})^{k-1}(1-e^{-\lambda}).
$$

Therefore, with the one-based geometric convention,

$$
p=1-e^{-\lambda},\qquad Y\sim\operatorname{Geometric}(p),\qquad \lambda=-\ln(1-p).
$$

More generally, for interval length $\Delta>0$, the interval containing the arrival is $K=\lceil T/\Delta\rceil$ and

$$
P(K=k)=e^{-\lambda\Delta(k-1)}(1-e^{-\lambda\Delta}),\qquad K\sim\operatorname{Geometric}(1-e^{-\lambda\Delta}).
$$

The exponential variable measures continuous time; the geometric variable counts the interval of first arrival. For small $\Delta$, $1-e^{-\lambda\Delta}\approx\lambda\Delta$.

### 3. Assignment 3

#### A3-Q1 — Solution

Let $X\sim N(900,200^2)$ and let $\Phi$ be the standard normal cumulative distribution function. Standardizing the two endpoints gives $-1.5$ and $1.5$, so

$$
P(600\le X\le1200)=\Phi(1.5)-\Phi(-1.5)=2\Phi(1.5)-1\approx0.866386.
$$

For the cutoff $c$, solve $P(X<c)=0.03$:

$$
c=900+200\Phi^{-1}(0.03)\approx900-200(1.880794)=523.84\text{ coins}.
$$

Thus approximately 86.64% of households fall in the stated income range, and the cutoff is approximately 523.84 coins.

#### A3-Q2 — Solution

The discriminant is $16-4X$. It is negative exactly when $X>4$. Hence

$$
P(X>4)=0.5\quad\Longleftrightarrow\quad \Phi\left(\frac{4-\mu}{\sigma}\right)=0.5.
$$

The standard normal median is zero, so $(4-\mu)/\sigma=0$ and $\mu=4$.

#### A3-Q3 — Solution

Treat the stated proportion as exact. Standardization gives

$$
\frac{24}{\sigma}=\Phi^{-1}(0.977)\approx1.995393,\qquad \sigma\approx12.027704.
$$

The requested interval is symmetric about 72, so

$$
P(60<X<84)=2\Phi\left(\frac{12}{\sigma}\right)-1\approx0.681574.
$$

If a normal table rounds the quantile to $2$, the corresponding estimates are $\sigma\approx12$ and $P(60<X<84)\approx0.682689$.

#### A3-Q4 — Solution

The area is $A=\pi D^2/4$. Averaging with the uniform density gives

$$
E[A]=\frac{\pi}{4(b-a)}\int_a^b d^2\,\mathrm{d}d=\frac{\pi(b^3-a^3)}{12(b-a)}=\frac{\pi(a^2+ab+b^2)}{12}.
$$

#### A3-Q5 — Solution

Put $U=\Phi(Z)$. For $0<u<1$, monotonicity of $\Phi$ gives

$$
P(U\le u)=P(Z\le\Phi^{-1}(u))=u.
$$

Thus $U\sim\operatorname{Uniform}(0,1)$. Its moments are

$$
E[\Phi(Z)]=\frac12,\qquad \operatorname{Var}(\Phi(Z))=\frac13-\left(\frac12\right)^2=\frac1{12}.
$$

#### A3-Q6 — Solution

For $y\ge0$, $F_{Y_1}(y)=P(-y\le X\le y)=2\Phi(y)-1$. Differentiation yields

$$
f_{Y_1}(y)=\begin{cases}\sqrt{\frac{2}{\pi}}e^{-y^2/2},&y>0,\\0,&y<0.\end{cases}
$$

For $y>1$, the second transformation has two branches:

$$
F_{Y_2}(y)=P\left(|X|\le\sqrt{\frac{y-1}{2}}\right)=2\Phi\left(\sqrt{\frac{y-1}{2}}\right)-1.
$$

For $y\le1$ the CDF is zero. Differentiating on the interior of the support gives

$$
f_{Y_2}(y)=\begin{cases}\frac{e^{-(y-1)/4}}{2\sqrt{\pi(y-1)}},&y>1,\\0,&y<1.\end{cases}
$$

Values of the densities at individual endpoints can be chosen arbitrarily.

#### A3-Q7 — Solution

The survival function is $P(X\ge t)=e^{-2t}$ for $t\ge0$. For $0<y<1$,

$$
F_{Y_1}(y)=P\left(X\ge-\tfrac12\ln y\right)=y,\qquad F_{Y_2}(y)=P\left(X\le-\tfrac12\ln(1-y)\right)=y.
$$

Both variables lie in $(0,1)$ almost surely. Their CDFs are zero at and below zero and one at and above one, so each is $\operatorname{Uniform}(0,1)$.

#### A3-Q8 — Solution

Normalization requires $1=k(1/3)(1/4)$, hence $k=12$. Integrating the density over the appropriate rectangle yields

$$
F(x,y)=\begin{cases}(1-e^{-3x})(1-e^{-4y}),&x>0,\ y>0,\\0,&\text{otherwise}.\end{cases}
$$

For the triangular region $0<x<1$ and $0<y<1-x$,

$$
P(X+Y\le1)=\int_0^1\int_0^{1-x}12e^{-3x-4y}\,\mathrm{d}y\,\mathrm{d}x=1-4e^{-3}+3e^{-4}\approx0.855799.
$$

#### A3-Q9 — Solution

For a fixed $x>0$, the support requires $y>x$; for a fixed $y>0$, it requires $0<x<y$. Thus

$$
f_X(x)=\int_x^\infty e^{-y}\,\mathrm{d}y=e^{-x}\quad(x>0),\qquad f_Y(y)=\int_0^y e^{-y}\,\mathrm{d}x=ye^{-y}\quad(y>0).
$$

Each marginal density is zero outside its stated support.

#### A3-Q10 — Solution

Multiplying the conditional and marginal densities gives

$$
f_{X,Y}(x,y)=\frac{3x^2}{y^3}\,5y^4=15x^2y,\qquad 0<x<y<1.
$$

The event $X>1/2$ restricts the support to $1/2<x<y<1$. Thus

$$
P(X>1/2)=\int_{1/2}^{1}\int_{1/2}^{y}15x^2y\,\mathrm{d}x\,\mathrm{d}y=\frac{47}{64}=0.734375.
$$

### 4. Assignment 4

#### A4-Q1 — Solution

Independence makes the two rows proportional, so their $2\times2$ cross-products are equal. Together with normalization,

$$
ab=\frac1{81},\qquad \frac a3=\frac c9,\qquad a+b+c=\frac49.
$$

Thus $c=3a$ and $b=4/9-4a$. Substituting into $ab=1/81$ gives $(18a-1)^2=0$. The resulting nonnegative joint probabilities sum to one and factor as the row and column marginals, so the unique solution is

$$
a=\frac1{18},\qquad b=\frac29,\qquad c=\frac16.
$$

#### A4-Q2 — Solution

For $\lambda>0$, independence and the Poisson variance formula give

$$
\operatorname{Var}(U)=5\lambda,\quad \operatorname{Var}(V)=5\lambda,\quad \operatorname{Cov}(U,V)=4\lambda-\lambda=3\lambda,\quad \rho_{UV}=\frac35.
$$

For $\lambda=0$, both variables are constant and the correlation coefficient is undefined.

#### A4-Q3 — Solution

The original statement does not specify fairness or independence. In every model with $n$ head-or-tail outcomes, $Y=n-X$, and hence $\operatorname{Cov}(X,Y)=-\operatorname{Var}(X)$ and $\rho_{XY}=-1$ whenever $\operatorname{Var}(X)>0$. If tosses are independent with a common head probability $p$, then

$$
X\sim\operatorname{Bin}(n,p),\qquad \operatorname{Cov}(X,Y)=-np(1-p),\qquad \rho_{XY}=-1\quad(0<p<1,\ n\ge1).
$$

For independent fair tosses the covariance is $-n/4$. If $p=0$ or $p=1$, both counts are constant and correlation is undefined.

#### A4-Q4 — Solution

Integrating over $-x<y<x$ gives $f_X(x)=2x$ for $0<x<1$, while symmetry gives $E[Y]=E[XY]=0$. Consequently,

$$
E[X]=\int_0^1 2x^2\,dx=\frac23,\qquad E[Y]=0,\qquad \operatorname{Cov}(X,Y)=0.
$$

The variables are dependent even though their covariance is zero. For instance, $P(X<1/4,Y>1/2)=0$, while $P(X<1/4)P(Y>1/2)=(1/16)(1/8)=1/128>0$.

#### A4-Q5 — Solution

By convolution, the density equals the length of the overlap of $0<x<1$ and $0<t-x<1$. Hence

$$
f_T(t)=\int_{-\infty}^{\infty}f_X(x)f_Y(t-x)\,dx=\begin{cases}t,&0<t\le1,\\2-t,&1<t<2,\\0,&\text{otherwise}.\end{cases}
$$

#### A4-Q6 — Solution

The wording permits more than one interpretation. Following the course's analogous store example, assume the 500-yuan margin applies to the additional units only. Then

$$
Z=\begin{cases}1000Y,&Y\le X,\\1000X+500(Y-X),&Y>X.\end{cases}
$$

For $10\le x\le20$, independence gives a conditional density of $1/10$ for $Y$, so

$$
E[Z\mid X=x]=\frac1{10}\left[\int_{10}^{x}1000y\,dy+\int_x^{20}500(x+y)\,dy\right]=5000+1000x-25x^2.
$$

Now $E[X]=15$ and $E[X^2]=700/3$, so the law of total expectation gives

$$
E[Z]=5000+1000E[X]-25E[X^2]=\frac{42500}{3}\approx14166.67\text{ yuan}.
$$

If instead the 500-yuan margin applies to every unit whenever $Y>X$, then $Z=500Y$ on that event, $E[Z\mid X=x]=5000+25x^2$, and $E[Z]=32500/3$ yuan. State which interpretation you use.

#### A4-Q7 — Solution

The sum is exactly normal, with means and variances added:

$$
T=X_1+X_2+X_3\sim N(170,36),\qquad P(T\le180)=\Phi\!\left(\frac{180-170}{6}\right)=\Phi(5/3)\approx0.95221.
$$

#### A4-Q8 — Solution

The original question does not state dependence; assume the 40 lifetimes are independent. For their sum $S$, the central limit theorem (CLT) gives

$$
E[S]=1000,\quad \operatorname{Var}(S)=25000,\quad P(S>900)\approx\Phi\!\left(\frac4{\sqrt{40}}\right)\approx0.73646.
$$

Under the same independence assumption, the sum has an exact Gamma distribution. Its survival probability is

$$
S\sim\operatorname{Gamma}(40,\text{ rate }1/25),\qquad P(S>900)=e^{-36}\sum_{j=0}^{39}\frac{36^j}{j!}\approx0.72630.
$$

The two numerical values differ because the CLT result is an approximation.

#### A4-Q9 — Solution

Model all occupied rooms' air conditioners as running simultaneously and the others as off. Let $N\sim\operatorname{Bin}(500,0.8)$ and let $k$ be the number of occupied rooms that capacity can support. The exact requirement is $P(N\le k)\ge0.99$. Evaluating the binomial CDF yields

$$
P(N\le419)\approx0.98702578<0.99,\qquad P(N\le420)\approx0.99049358\ge0.99.
$$

Thus the exact minimum is $k=420$, or 840 kW. For a normal approximation with continuity correction, use $\mu=400$, $\sigma=\sqrt{80}$ and $\Phi^{-1}(0.99)\approx2.32635$:

$$
P(N\le k)\approx\Phi\!\left(\frac{k+0.5-400}{\sqrt{80}}\right),\qquad k\ge400+2.32635\sqrt{80}-0.5\approx420.31.
$$

Rounding up gives $k=421$, or 842 kW. This is the approximation, while 840 kW is the exact minimum.

### 5. Lecture Supplements

#### S01 — Solution

Sum the masses up to each endpoint. The right-continuous CDF is

$$
F_X(x)=\begin{cases}0,&x<-1,\\0.2,&-1\le x<0,\\0.5,&0\le x<2,\\1,&x\ge2.\end{cases}
$$

The jump is $F_X(0)-F_X(0-)=0.3$. Including zero gives $P(0\le X\le2)=0.8$; excluding it gives $P(0<X\le2)=0.5$. For the continuous variable,

$$
f_Y(3/4)=\frac32,\qquad P(Y=3/4)=0,\qquad P(Y>1/2)=\int_{1/2}^1 2y\,\mathrm{d}y=\frac34.
$$

The density value describes local probability per unit length, not point probability.

#### S02 — Solution

Each of $A,B,C$ has probability $1/2$, and every pair intersects with probability $1/4$, so they are pairwise independent. Yet

$$
P(A\cap B\cap C)=\frac14\ne\frac18=P(A)P(B)P(C).
$$

Thus mutual independence fails. Given $D$, the only outcomes are heads–tails and tails–heads, with equal probabilities. Therefore

$$
P(A\mid D)=P(B\mid D)=\frac12,\qquad P(A\cap B\mid D)=0\ne\frac14.
$$

Hence $A$ and $B$ are not conditionally independent given $D$.

#### S03 — Solution

Direct integration gives $E[X]=2/3$ and

$$
E[\ln X]=\int_0^1 2x\ln x\,\mathrm{d}x=-\frac12\le\ln\left(\frac23\right)=\ln E[X],
$$

consistent with concavity of $\ln$. Also,

$$
D_{\mathrm{KL}}(p\Vert q)=\int_0^1 2x\ln(2x)\,\mathrm{d}x=\ln2-\frac12\approx0.193147.
$$

For $R=q(X)/p(X)$, $E_p[R]=\int_0^1q(x)\,\mathrm{d}x=1$. Convexity of $-\ln$ implies $D_{\mathrm{KL}}(p\Vert q)=E_p[-\ln R]\ge-\ln E_p[R]=0$.

#### S04 — Solution

The exponential CDF is $F(x)=1-e^{-\lambda x}$ for $x\ge0$ and zero below zero. Solving $u=F(x)$ for $x$ gives

$$
X=F^{-1}(U)=-\frac1\lambda\ln(1-U).
$$

For $x\ge0$, the map from $U$ to $X$ is increasing, so

$$
P(X\le x)=P(U\le1-e^{-\lambda x})=1-e^{-\lambda x}.
$$

The probability is zero for $x<0$, giving the desired CDF.

#### S05 — Solution

Completing the square gives the minimizing coefficients and residual error

$$
b=\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(X)},\qquad a=E[Y]-bE[X],\qquad \min E[(Y-a-bX)^2]=\operatorname{Var}(Y)(1-\rho^2).
$$

Here $\operatorname{Cov}(X,Y)=\rho(2)(3)=2$. Thus $b=1/2$, $a=3$, and the minimum error is $9(1-1/9)=8$. The predictor is $3+X/2$.

#### S06 — Solution

Let $m$ be the expected time from the starting point. Conditioning on the first door gives

$$
m=\frac13[3+(5+m)+(7+m)]=5+\frac23m,\qquad m=15\text{ hours}.
$$

The expectation is finite because each independent attempt succeeds with probability $1/3$ and lasts at most 7 hours.

#### S07 — Solution

For each integer $k\ge0$, independence and the binomial theorem give

$$
P(A+B=k)=e^{-5}\sum_{j=0}^{k}\frac{2^j}{j!}\frac{3^{k-j}}{(k-j)!}=e^{-5}\frac{5^k}{k!}.
$$

Thus $A+B\sim\operatorname{Poisson}(5)$ and $P(A+B\le1)=6e^{-5}\approx0.040428$.

#### S08 — Solution

If $X_1,\ldots,X_n$ are independent and identically distributed with mean $\mu$ and finite variance $0<\sigma^2<\infty$, then

$$
\frac{\sum_{i=1}^n X_i-n\mu}{\sigma\sqrt n}\xrightarrow{d}N(0,1)\quad\text{as }n\to\infty.
$$

For $N$, the mean is $40$ and variance is $24$. Since $N\ge50$ begins at the integer $50$, the corrected lower boundary is $49.5$:

$$
P(N\ge50)\approx1-\Phi\left(\frac{49.5-40}{\sqrt{24}}\right)\approx1-\Phi(1.93918)\approx0.02624.
$$

This is an approximation to a discrete binomial probability. The standardized binomial approaches normality as the sample size grows.

#### S09 — Solution

(a) The count is hypergeometric, so

$$
P(X=2)=\frac{\binom32\binom72}{\binom{10}4}=\frac3{10}.
$$

(b) The count is negative binomial under the trials-until-the-second-success convention. Exactly one success must occur in the first four trials and the fifth must be a success:

$$
P(T=5)=\binom41(0.4)^2(0.6)^3=0.13824.
$$

(c) The beta density is zero outside $(0,1)$. Its normalization and mean give

$$
f(x)=12x(1-x)^2\quad(0<x<1),\qquad E[X]=\frac{2}{2+3}=\frac25.
$$

#### S10 — Solution

(a) Collect the preimages: $0$ has one preimage, while $1$ and $4$ each have two. Thus

$$
P(Y=0)=\frac15,\qquad P(Y=1)=\frac25,\qquad P(Y=4)=\frac25.
$$

(b) Writing $p_k=P(N=k)$ gives $p_{k+1}/p_k=3/(k+1)$. The masses rise through $k=2$, tie at $k=2$ and $k=3$, and then decrease. Hence both $2$ and $3$ are modes.

### 6. Timed Practice Exam

#### T1 — Solution

**False.** Mutual exclusion gives $P(A\cap B)=0$, while $P(A)P(B)>0$. Since $P(A\cap B)\ne P(A)P(B)$, the events are dependent.

#### T2 — Solution

**False.** Toss two independent fair coins. Let $A$ be the event that the first coin is heads, $B$ the event that the second coin is heads, and $C$ the event that exactly one coin is heads. Initially $A$ and $B$ are independent, but $P(A\mid C)=P(B\mid C)=1/2$ and $P(A\cap B\mid C)=0$. Thus conditional independence fails.

#### T3 — Solution

**False.** If $X\sim\mathrm{Uniform}(0,1/2)$, then its density is $f(x)=2$ for $0<x<1/2$. A density is not a point probability; it must be nonnegative and integrate to $1$.

#### T4 — Solution

**True.** $\operatorname{Var}(X)=\mathbb E[X^2]-(\mathbb E[X])^2\ge0$. Equality holds exactly when $X=\mathbb E[X]$ almost surely. It is also Jensen's inequality for the convex function $g(x)=x^2$.

#### T5 — Solution

**True.** By continuity of probability, $P(X\le x,Y\le y)\to P(Y\le y)=F_Y(y)$ as $x\to\infty$.

#### T6 — Solution

**True.** This is the independent and identically distributed central limit theorem. It asserts convergence as $n\to\infty$; finite-sample exact normality requires additional conditions.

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

#### Long-Answer Solution Index

1. M1 → A1-Q4 — 15 points
2. M2 → A1-Q7 — 10 points
3. M3 → A2-Q4 — 10 points
4. M4 → A3-Q6 — 10 points
5. M5 → A4-Q4 — 10 points
6. M6 → A4-Q9 — 15 points

## Original Sources and Companion Documents

Chapter 1 lecture; Chapter 2 lecture; Chapter 3 lecture; Assignment 1; Assignment 2; Assignment 3; Assignment 4; [Review outline](<00-review-outline.md>); [Core concepts](<01-core-concepts.md>); [Complete review](<02-complete-review.md>); [Core practice](<03-core-practice.md>).
