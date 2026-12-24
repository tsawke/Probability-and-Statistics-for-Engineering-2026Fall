# PSE - 2026Fall - Assignment - II

**Name:** Anonymous

**Student ID:** Redacted

**Date:** Sep 30, 2026

---

## 1.

![Question 1](./assets/pse-assignment2-q1.png)

### (1)

For Fischer to win on game $k$, the first $k-1$ games must be draws. Then Fischer wins the next game. So:

$$
P(\text{Fischer wins on game }k)=0.3^{k-1}\times0.4,
\qquad k=1,\ldots,10.
$$

These events do not overlap. Add their probabilities:

$$
\begin{aligned}
P(\text{Fischer wins the match})
&=\sum_{k=1}^{10}0.3^{k-1}\times0.4\\
&=0.4\frac{1-0.3^{10}}{1-0.3}\\
&=\frac47(1-0.3^{10})\\
&=0.5714251972.
\end{aligned}
$$

Therefore, the probability is about $0.571425$.

### (2)

Let $N$ be the number of games played. It can take the values $1,2,\ldots,10$.

For $k<10$, the match ends on game $k$ if the first $k-1$ games are draws and game $k$ has a winner:

$$
P(N=k)=0.3^{k-1}(0.4+0.3)=0.7\times0.3^{k-1}.
$$

For $N=10$, only the first $9$ games need to be draws. The match ends after game $10$ whatever its result is:

$$
P(N=10)=0.3^9.
$$

Therefore, the probability mass function (PMF) is:

$$
p_N(k)=
\begin{cases}
0.7\times0.3^{k-1},&k=1,2,\ldots,9,\\
0.3^9,&k=10,\\
0,&\text{otherwise}.
\end{cases}
$$

Check the total:

$$
\sum_{k=1}^{9}0.7\times0.3^{k-1}+0.3^9
=(1-0.3^9)+0.3^9=1.
$$

---

## 2.

![Question 2](./assets/pse-assignment2-q2.png)

Let $N$ be the number of trials, including the successful trial.

### (1)

Since a failed key is not used again, we are trying the five keys in a random order. The correct key is equally likely to be in any of the five positions.

For example:

$$
\begin{aligned}
P(N=1)&=\frac15,\\
P(N=2)&=\frac45\cdot\frac14=\frac15,\\
P(N=3)&=\frac45\cdot\frac34\cdot\frac13=\frac15.
\end{aligned}
$$

The same cancellation gives $1/5$ for the fourth and fifth positions. Therefore:

$$
p_N(k)=
\begin{cases}
\dfrac15,&k=1,2,3,4,5,\\
0,&\text{otherwise}.
\end{cases}
$$

### (2)

Each trial chooses independently from all five keys. The success probability is $1/5$ each time.

To succeed on trial $k$, fail $k-1$ times first, then choose the correct key:

$$
P(N=k)=\left(\frac45\right)^{k-1}\frac15.
$$

Therefore, $N$ has a geometric distribution with parameter $1/5$:

$$
p_N(k)=
\begin{cases}
\left(\dfrac45\right)^{k-1}\dfrac15,&k=1,2,\ldots,\\
0,&\text{otherwise}.
\end{cases}
$$

---

## 3.

![Question 3](./assets/pse-assignment2-q3.png)

There are $8$ qualified elements and $2$ unqualified elements. So $X$ can only be $0,1,2$.

Find their probabilities one by one:

$$
\begin{aligned}
P(X=0)&=\frac8{10}=\frac45,\\
P(X=1)&=\frac2{10}\cdot\frac89=\frac8{45},\\
P(X=2)&=\frac2{10}\cdot\frac19\cdot\frac88=\frac1{45}.
\end{aligned}
$$

After drawing both unqualified elements, the next one must be qualified.

The first and second moments are:

$$
\begin{aligned}
E(X)&=0\cdot\frac45+1\cdot\frac8{45}+2\cdot\frac1{45}
=\frac29,\\
E(X^2)&=0^2\cdot\frac45+1^2\cdot\frac8{45}+2^2\cdot\frac1{45}
=\frac4{15}.
\end{aligned}
$$

Therefore, the variance is:

$$
\begin{aligned}
\operatorname{Var}(X)
&=E(X^2)-[E(X)]^2\\
&=\frac4{15}-\left(\frac29\right)^2\\
&=\frac{88}{405}\approx0.217284.
\end{aligned}
$$

---

## 4.

![Question 4](./assets/pse-assignment2-q4.png)

The probability density function must integrate to $1$:

$$
\int_0^1(ax+bx^2)\,dx
=\frac a2+\frac b3=1.
$$

We also know that $E(X)=2/3$:

$$
\int_0^1x(ax+bx^2)\,dx
=\frac a3+\frac b4=\frac23.
$$

Multiply both equations by $12$:

$$
\begin{cases}
6a+4b=12,\\
4a+3b=8.
\end{cases}
$$

Twice the first equation minus three times the second gives $-b=0$. So:

$$
b=0,\qquad a=2.
$$

Thus $f(x)=2x$ on $(0,1)$. Now calculate:

$$
E(X^2)=\int_0^1x^2\cdot2x\,dx
=2\left[\frac{x^4}{4}\right]_0^1=\frac12.
$$

Therefore, the variance is:

$$
\operatorname{Var}(X)
=\frac12-\left(\frac23\right)^2
=\frac1{18}.
$$

---

## 5.

![Question 5](./assets/pse-assignment2-q5.png)

For $\lambda>0$, the Poisson probability mass function is:

$$
p_X(k)=e^{-\lambda}\frac{\lambda^k}{k!},
\qquad k=0,1,2,\ldots.
$$

Compare two neighboring terms. For $k\ge1$:

$$
\frac{p_X(k)}{p_X(k-1)}
=\frac{e^{-\lambda}\lambda^k/k!}
{e^{-\lambda}\lambda^{k-1}/(k-1)!}
=\frac{\lambda}{k}.
$$

Let $m=\lfloor\lambda\rfloor$, the largest integer not exceeding $\lambda$.

For $1\le k\le m$, we have $k\le\lambda$, so $\lambda/k\ge1$. Hence:

$$
p_X(0)\le p_X(1)\le\cdots\le p_X(m).
$$

For $k\ge m+1$, we have $k>\lambda$, so $\lambda/k<1$. Hence:

$$
p_X(m)>p_X(m+1)>p_X(m+2)>\cdots.
$$

Therefore, the probabilities increase up to $\lfloor\lambda\rfloor$ and decrease after it.

If $\lambda=m$ is a positive integer, then $p_X(m)=p_X(m-1)$. These two values share the maximum. Otherwise, $m$ is the only maximum point.

For $\lambda=0$, $P(X=0)=1$ and all other probabilities are $0$, so the conclusion also holds.

---

## 6.

![Question 6](./assets/pse-assignment2-q6.png)

![Life-insurance example, Chapter 2 - Part 1, page 30](./assets/pse-assignment2-chapter2-part1-page30.png)

![Solution of the example, Chapter 2 - Part 1, page 31](./assets/pse-assignment2-chapter2-part1-page31.png)

The life-insurance example is numbered Example 2.8 in these slides.

Let $X$ be the number of deaths among the $2500$ participants. As in the example:

$$
X\sim\operatorname{Binomial}(2500,0.002).
$$

The company collects $12$ dollars from each participant. Its total income is:

$$
2500\times12=30000\ \text{dollars}.
$$

Each death costs the company $2000$ dollars. So the profit is:

$$
G=30000-2000X.
$$

The company loses money when:

$$
G<0
\quad\Longleftrightarrow\quad
X>15
\quad\Longleftrightarrow\quad
X\ge16.
$$

Exactly $15$ deaths gives zero profit, so this case is not included.

The exact probability is:

$$
\begin{aligned}
P(G<0)
&=P(X\ge16)\\
&=1-\sum_{k=0}^{15}\binom{2500}{k}(0.002)^k(0.998)^{2500-k}\\
&\approx0.0000674484.
\end{aligned}
$$

We can also use the Poisson approximation from the slides. Since $n$ is large and $p$ is small:

$$
\lambda=np=2500\times0.002=5.
$$

Thus:

$$
\begin{aligned}
P(G<0)
&\approx1-\sum_{k=0}^{15}e^{-5}\frac{5^k}{k!}\\
&\approx0.0000690082.
\end{aligned}
$$

Therefore, the probability is about $0.00674\%$ from the binomial formula, or $0.00690\%$ using the Poisson approximation.

---

## 7.

![Question 7](./assets/pse-assignment2-q7.png)

Model the arrivals as a Poisson process with rate $\lambda=3$ jobs per hour. Let $T$ be the time between jobs, measured in hours.

Then $T$ has an exponential distribution with rate $3$:

$$
P(T>t)=e^{-3t},\qquad t\ge0.
$$

### (1)

The expected waiting time is:

$$
E(T)=\frac1\lambda=\frac13\ \text{hour}=20\ \text{minutes}.
$$

### (2)

Five minutes is $5/60=1/12$ hour. Therefore:

$$
\begin{aligned}
P\left(T\le\frac1{12}\right)
&=1-e^{-3(1/12)}\\
&=1-e^{-1/4}\\
&\approx0.221199.
\end{aligned}
$$

Therefore, the probability is about $22.12\%$.

---

## 8.

![Question 8](./assets/pse-assignment2-q8.png)

![Chapter 2, page 41](./assets/pse-assignment2-chapter2-page41.png)

Let $X$ follow an exponential distribution with rate $\lambda>0$:

$$
X\sim\operatorname{Exp}(\lambda).
$$

Its distribution function is:

$$
F_X(x)=
\begin{cases}
0,&x<0,\\
1-e^{-\lambda x},&x\ge0.
\end{cases}
$$

Round $X$ up to the next integer:

$$
Y=\lceil X\rceil.
$$

Since $X>0$ with probability $1$, $Y$ takes values $1,2,\ldots$.

For any integer $k\ge1$, $Y=k$ means that $X$ falls in $(k-1,k]$. Therefore:

$$
\begin{aligned}
P(Y=k)
&=P(k-1<X\le k)\\
&=F_X(k)-F_X(k-1)\\
&=(1-e^{-\lambda k})-(1-e^{-\lambda(k-1)})\\
&=e^{-\lambda(k-1)}-e^{-\lambda k}\\
&=(e^{-\lambda})^{k-1}(1-e^{-\lambda}).
\end{aligned}
$$

Let:

$$
p=1-e^{-\lambda}.
$$

Then $1-p=e^{-\lambda}$, so:

$$
p_Y(k)=
\begin{cases}
(1-p)^{k-1}p,&k=1,2,\ldots,\\
0,&\text{otherwise}.
\end{cases}
$$

This is the probability mass function of a geometric distribution.

Therefore, the relationship is:

$$
X\sim\operatorname{Exp}(\lambda)
\quad\Longrightarrow\quad
\lceil X\rceil\sim\operatorname{Geometric}(1-e^{-\lambda}).
$$

The parameters satisfy:

$$
p=1-e^{-\lambda},\qquad \lambda=-\ln(1-p).
$$

$X$ measures the continuous waiting time. $Y$ counts the unit intervals up to the first event.
