# PSE - 2026Fall - Assignment - I

**Name:** Anonymous

**Student ID:** Redacted

**Date:** Sep 12, 2026

---

## 1.

![image-20260912104954258](./assets/image-20260912104954258.png)

Let $M$ be the event that the motherboard has problems and $H$ be the event that the hard drive has problems.

We have:

$$
P(M)=0.40,\qquad P(H)=0.30,\qquad P(M\cap H)=0.15.
$$

Inclusion-exclusion rule:

$$
\begin{aligned}
P(M^c\cap H^c)
&=1-P(M\cup H)\\
&=1-\left[P(M)+P(H)-P(M\cap H)\right]\\
&=1-(0.40+0.30-0.15)\\
&=0.45.
\end{aligned}
$$

Therefore, the probability is:

$$
45\%
$$

---

## 2.

![image-20260919195030058](./assets/image-20260919195030058.png)

Let $J$ be the event that a programmer knows Java and $P$ be the event that a programmer knows Python.

We have:

$$
P(J)=0.70,\qquad P(P)=0.60,\qquad P(J\cap P)=0.50.
$$

### (1)

Inclusion-exclusion rule:

$$
\begin{aligned}
P(J^c\cap P^c)
&=1-P(J\cup P)\\
&=1-\left[P(J)+P(P)-P(J\cap P)\right]\\
&=1-(0.70+0.60-0.50)\\
&=0.20.
\end{aligned}
$$

Therefore, the probability is:

$$
20\%
$$

### (2)

The probability that a programmer knows Java but not Python is:

$$
\begin{aligned}
P(J\cap P^c)
&=P(J)-P(J\cap P)\\
&=0.70-0.50\\
&=0.20.
\end{aligned}
$$

Therefore, the probability is:

$$
20\%
$$

### (3)

Conditional probability formula:

$$
\begin{aligned}
P(J\mid P)
&=\frac{P(J\cap P)}{P(P)}\\
&=\frac{0.50}{0.60}\\
&=\frac{5}{6}.
\end{aligned}
$$

Therefore, the probability is:

$$
\frac{5}{6}\approx 83.33\%
$$

---

## 3.

![image-20260919195132308](./assets/image-20260919195132308.png)

Suppose we select $r$ objects from $n$ distinct objects with replacement.

For permutations with replacement, each of the $r$ selections has $n$ choices.

Multiplication rule:

$$
n\times n\times\cdots\times n=n^r.
$$

Therefore, the number of permutations with replacement is:

$$
n^r.
$$

For combinations with replacement, let $x_i$ be the number of times the $i$-th object is selected.

We have:

$$
x_1+x_2+\cdots+x_n=r,
$$

where:

$$
x_i\ge 0.
$$

There are $r$ stars and $n-1$ bars.

Stars and bars formula:

$$
\binom{n+r-1}{r}.
$$

---

## 4.

![image-20260919195142337](./assets/image-20260919195142337.png)

There are $n$ pairs of shoes, so there are $2n$ shoes in total.

We select $2k$ shoes. The total number of possible selections is:

$$
\binom{2n}{2k}.
$$

### (1)

To form exactly $k$ pairs, choose $k$ complete pairs from the $n$ pairs.

The number of favorable selections is:

$$
\binom{n}{k}.
$$

Therefore, the probability is:

$$
P(\text{exactly }k\text{ pairs})
=
\frac{\binom{n}{k}}{\binom{2n}{2k}}.
$$

### (2)

If no pair is formed, the $2k$ shoes must come from $2k$ different pairs.

The number of ways to choose $2k$ distinct pairs is:

$$
\binom{n}{2k}.
$$

Choose one shoe from each selected pair.

Multiplication rule:

$$
2^{2k}
$$

Therefore, the probability is:

$$
P(\text{no pair})
=
\frac{\binom{n}{2k}2^{2k}}{\binom{2n}{2k}}.
$$

### (3)

To form exactly one pair, the number of choices for the complete pair is:

$$
n
$$

The remaining $2k-2$ shoes must come from distinct pairs among the remaining $n-1$ pairs. The number of ways to choose these pairs is:

$$
\binom{n-1}{2k-2}.
$$

Choose one shoe from each of these pairs.

Multiplication rule:

$$
2^{2k-2}.
$$

Therefore, the probability is:

$$
P(\text{exactly one pair})
=
\frac{
n\binom{n-1}{2k-2}2^{2k-2}
}{
\binom{2n}{2k}
}.
$$

---

## 5.

![image-20260919195153694](./assets/image-20260919195153694.png)

There are $4$ males and $4$ females.

The total number of possible pairings is:

$$
4!=24.
$$

Let $A_i$ be the event that the $i$-th original couple is paired together.

Let $N$ be the number of pairings in which at least one original couple is together.

Inclusion-exclusion rule:

$$
\begin{aligned}
N
&=\binom41 3!
-\binom42 2!
+\binom43 1!
-\binom44 0!\\
&=4\times6-6\times2+4-1\\
&=15.
\end{aligned}
$$

Therefore, the probability is:

$$
\begin{aligned}
P(\text{at least one couple})
&=\frac{15}{24}\\
&=\frac58.
\end{aligned}
$$

Therefore, the probability is:

$$
62.5\%
$$

---

## 6.

![image-20260919195208377](./assets/image-20260919195208377.png)

Let $X$ and $Y$ be two independent random numbers uniformly selected from $[0,1]$.

The required probability is:

$$
P\left(X+Y<\frac75\right).
$$

The sample space is the unit square:

$$
0\le X\le1,\qquad 0\le Y\le1.
$$

Consider the complement:

$$
X+Y\ge\frac75.
$$

The boundary line is:

$$
X+Y=\frac75
$$

It intersects the boundaries of the unit square at:

$$
\left(\frac25,1\right)
\qquad\text{and}\qquad
\left(1,\frac25\right).
$$

The complementary region is a right triangle with leg length:

$$
1-\frac25=\frac35.
$$

Therefore:

$$
\begin{aligned}
P\left(X+Y\ge\frac75\right)
&=\frac12\cdot\frac35\cdot\frac35\\
&=\frac9{50}.
\end{aligned}
$$

Complement rule:

$$
\begin{aligned}
P\left(X+Y<\frac75\right)
&=1-\frac9{50}\\
&=\frac{41}{50}.
\end{aligned}
$$

Therefore, the probability is:

$$
82\%
$$

---

## 7.

![image-20260919195219132](./assets/image-20260919195219132.png)

![image-20260919195825055](./assets/image-20260919195825055.png)

![image-20260919195830011](./assets/image-20260919195830011.png)

Let $A$ be the event that the test reports a positive result and $B$ be the event that a person has the disease.

From Example 1.13:

$$
P(A\mid B)=0.95,\qquad P(A\mid B^c)=0.001.
$$

For people with the specified symptom, we have:

$$
P(B)=\frac{1}{1000}=0.001,
\qquad
P(B^c)=0.999.
$$

Bayes' theorem:

$$
\begin{aligned}
P(B\mid A)
&=\frac{P(A\mid B)P(B)}
{P(A\mid B)P(B)+P(A\mid B^c)P(B^c)}\\
&=\frac{0.95\times0.001}
{0.95\times0.001+0.001\times0.999}\\
&=\frac{0.00095}{0.001949}\\
&\approx0.4874.
\end{aligned}
$$

Therefore, the probability is:

$$
48.74\%
$$

In Example 1.13, the probability is approximately:

$$
0.94\%.
$$

Therefore, the probability in this problem is much higher than that in Example 1.13.

This is because the prior probability of having the disease increases from:

$$
\frac{1}{100000}
$$

to:

$$
\frac{1}{1000}.
$$

Although the test accuracy remains unchanged, a positive result is much more likely to correspond to an actual case when the disease is more common in the population being tested.

---

## 8.

![image-20260919195307214](./assets/image-20260919195307214.png)

Label the two children as child 1 and child 2. Let $B$ denote a boy and $G$ denote a girl.

The possible gender combinations are:

$$
\{BB,BG,GB,GG\},
$$

Each outcome has probability:

$$
\frac14.
$$

Suppose one of the two children is selected randomly with equal probability, and the selected child is a boy.

Let $E$ be the event that the selected child is a boy.

For a $BB$ family:

$$
P(E\mid BB)=1.
$$

For a $BG$ or $GB$ family:

$$
P(E\mid BG)=P(E\mid GB)=\frac12.
$$

For a $GG$ family:

$$
P(E\mid GG)=0.
$$

Total probability rule:

$$
\begin{aligned}
P(E)
&=P(E\mid BB)P(BB)
+P(E\mid BG)P(BG)\\
&\quad+P(E\mid GB)P(GB)
+P(E\mid GG)P(GG)\\
&=1\cdot\frac14
+\frac12\cdot\frac14
+\frac12\cdot\frac14\\
&=\frac12.
\end{aligned}
$$

The other child is also a boy only when the family is $BB$.

Bayes' theorem:

$$
\begin{aligned}
P(BB\mid E)
&=\frac{P(E\mid BB)P(BB)}{P(E)}\\
&=\frac{1\cdot\frac14}{\frac12}\\
&=\frac12.
\end{aligned}
$$

Therefore, opinion (1) is correct.

Opinion (2) is incorrect because, after observing a randomly selected boy, the following outcomes are not equally likely:

$$
BB,\quad BG,\quad GB
$$

For a $BB$ family, whichever child is selected is a boy, while for a $BG$ or $GB$ family, the probability of selecting a boy is only $\frac12$.

Thus, after observing a boy:

$$
P(BB\mid E)=\frac12,
$$

The other two conditional probabilities are:

$$
P(BG\mid E)=P(GB\mid E)=\frac14.
$$

The probability $\frac13$ corresponds to a different condition: we only know that the family has at least one boy, rather than randomly meeting one child and observing that this child is a boy.

---

## 9.

![image-20260919195317501](./assets/image-20260919195317501.png)

Each component fails with probability:

$$
0.3.
$$

Therefore, each component works with probability:

$$
0.7.
$$

Components $1$, $2$, and $3$ are connected in parallel.

This subsystem fails only when all three components fail:

$$
P(\text{left subsystem fails})=(0.3)^3.
$$

Therefore:

$$
\begin{aligned}
P(\text{left subsystem works})
&=1-(0.3)^3\\
&=0.973.
\end{aligned}
$$

Components $4$ and $5$ are also connected in parallel.

This subsystem fails only when both components fail:

$$
P(\text{right subsystem fails})=(0.3)^2.
$$

Therefore:

$$
\begin{aligned}
P(\text{right subsystem works})
&=1-(0.3)^2\\
&=0.91.
\end{aligned}
$$

The two subsystems are connected in series, so both subsystems must work.

Multiplication rule for independent events:

$$
\begin{aligned}
P(\text{system works})
&=0.973\times0.91\\
&=0.88543.
\end{aligned}
$$

Therefore, the system reliability is:

$$
88.543\%
$$
