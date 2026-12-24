# PSE - 2026Fall - Assignment - VIII

**Name:** Anonymous

**Student ID:** Redacted

**Date:** Dec 19, 2026

---

## 1.

![Question 1](./assets/pse-assignment8-q1.png)

### (1)

The observations are independent and each follows $N(\mu,1)$, so $\bar X\sim N(\mu,1/n)$. For $Z\sim N(0,1)$, let $\Phi(t)=P(Z\le t)$. Write $z_a$ for the value such that $P(Z>z_a)=a$.

A Type I error occurs when we reject $H_0$ even though $\mu=2$. For $n=20$,

$$
\begin{aligned}
\alpha&=P(\bar X>2.6\mid\mu=2)\\
&=1-\Phi\left(\frac{2.6-2}{1/\sqrt{20}}\right)
=1-\Phi(0.6\sqrt{20})\approx0.003645.
\end{aligned}
$$

A Type II error occurs when we fail to reject $H_0$ even though $\mu=3$.

$$
\begin{aligned}
\beta&=P(\bar X\le2.6\mid\mu=3)\\
&=\Phi\left(\frac{2.6-3}{1/\sqrt{20}}\right)
=\Phi(-0.4\sqrt{20})\approx0.036819.
\end{aligned}
$$

Therefore, the Type I and Type II error rates are about $0.3645\%$ and $3.6819\%$, respectively.

### (2)

Keep the same rejection region. We need

$$
\Phi(-0.4\sqrt n)<0.01
\quad\Longleftrightarrow\quad
0.4\sqrt n>z_{0.01}.
$$

Since $z_{0.01}\approx2.326348$, we have

$$
n>\left(\frac{z_{0.01}}{0.4}\right)^2\approx33.8243.
$$

Therefore, the minimum sample size is $n=34$.

---

## 2.

![Question 2](./assets/pse-assignment8-q2.png)

### (1)

Let $\mu$ be the mean number of hours per week that students at this school spend watching television. We test

$$
H_0:\mu=8 \qquad\text{against}\qquad H_1:\mu<8.
$$

With $n=100$, we use the large-sample normal approximation. Under $H_0$, the test statistic $T=(\bar X-8)/(S/\sqrt{100})$ is approximately standard normal, where $S$ is the sample standard deviation.

At $\alpha=0.05$, the rejection region is

$$
T<-z_{0.05}\approx-1.644854.
$$

With $s=2$, this gives $\bar x<8-1.644854(2/10)\approx7.6710$ hours. The observed value is

$$
t=\frac{6.5-8}{2/\sqrt{100}}=-7.5.
$$

Since $-7.5<-1.644854$, we reject $H_0$. The sample supports the principal's belief that her students watch less than $8$ hours of television per week on average.

The newspaper's figure is for all middle school students in the city. A sample from this elementary school alone cannot disprove that citywide statement.

### (2)

This is a left-tailed test, so the $p$-value is

$$
P(Z\le-7.5)=\Phi(-7.5)\approx3.19\times10^{-14}.
$$

Since the $p$-value is less than $0.05$, we reject $H_0$. The conclusion is the same as in (1).

---

## 3.

![Question 3](./assets/pse-assignment8-q3.png)

Use the same left-tailed test as in Question 2. With $\sigma=2$ hours, the normal approximation gives the rejection region

$$
\bar X<8-z_{0.05}\frac{2}{\sqrt n}.
$$

When the true mean is $7.5$ hours, the power is the probability of rejecting $H_0$.

$$
\begin{aligned}
\text{Power}
&=P\left(\bar X<8-z_{0.05}\frac{2}{\sqrt n}\,\middle|\,\mu=7.5\right)\\
&\approx\Phi\left(\frac{8-7.5}{2/\sqrt n}-z_{0.05}\right)
=\Phi\left(\frac{\sqrt n}{4}-z_{0.05}\right).
\end{aligned}
$$

Since $\Phi(z_{0.10})=0.90$, we use $z_{0.10}\approx1.281552$. For a power of at least $0.90$, we need

$$
\frac{\sqrt n}{4}-z_{0.05}\ge z_{0.10},
\qquad
n\ge16(z_{0.05}+z_{0.10})^2\approx137.0216.
$$

The power is about $0.899960$ for $n=137$ and $0.901818$ for $n=138$. Therefore, the principal needs at least $138$ students.

---

## 4.

![Question 4](./assets/pse-assignment8-q4.png)

![Question 4 continued](./assets/pse-assignment8-q4-continued.png)

### (1)

We test $H_0:p_A=p_B$ against $H_1:p_A\ne p_B$. The sample proportions are $\hat p_A=180/400=0.45$ and $\hat p_B=140/400=0.35$. The observed difference is $0.10$, or $10$ percentage points.

Treat the two samples as independent. The estimated standard errors of the two sample proportions and their difference are

$$
\begin{aligned}
s_A&=\sqrt{\frac{0.45(0.55)}{400}}\approx0.024875,\\
s_B&=\sqrt{\frac{0.35(0.65)}{400}}\approx0.023848,\\
s_D&=\sqrt{s_A^2+s_B^2}=\sqrt{0.0011875}\approx0.034460.
\end{aligned}
$$

Under $H_0$, $T=(\hat p_A-\hat p_B)/s_D$ is approximately standard normal. This is a two-sided test at $\alpha=0.02$, so we reject $H_0$ if $|T|>z_{0.01}\approx2.326348$.

$$
t=\frac{0.45-0.35}{\sqrt{0.0011875}}\approx2.901905.
$$

Since $2.901905>2.326348$, we reject $H_0$. Therefore, the two towns have significantly different support rates.

### (2)

![Confidence intervals for two proportions, Chapter 5, page 49](./assets/pse-assignment8-chapter5-page49.png)

Use the formulas from Chapter 5 with the standard errors from (1). For $98\%$ confidence, each tail has probability $0.01$, so we use $z_{0.01}\approx2.326348$. The three approximate confidence intervals are

$$
\begin{aligned}
p_A:\quad &0.45\pm z_{0.01}s_A\approx[0.39213,\ 0.50787],\\
p_B:\quad &0.35\pm z_{0.01}s_B\approx[0.29452,\ 0.40548],\\
p_A-p_B:\quad &0.10\pm z_{0.01}s_D\approx[0.01983,\ 0.18017].
\end{aligned}
$$

### (3)

No. The two separate intervals overlap from $0.39213$ to $0.40548$, but we rejected $H_0$ in (1).

For the two intervals to be disjoint, the distance between their centers must exceed the sum of their margins of error. This requires

$$
|\hat p_A-\hat p_B|>z_{0.01}(s_A+s_B)\approx0.11335.
$$

The test in (1) only requires

$$
|\hat p_A-\hat p_B|>z_{0.01}\sqrt{s_A^2+s_B^2}\approx0.08017.
$$

Here, $0.08017<0.10<0.11335$. Therefore, the difference can be significant even when the two intervals overlap.

### (4)

Yes. Let $I$ be the $98\%$ confidence interval for $p_A-p_B$ in (2). It uses the same standard error as the test in (1), so

$$
0\notin I
\quad\Longleftrightarrow\quad
|\hat p_A-\hat p_B|>z_{0.01}s_D
\quad\Longleftrightarrow\quad
|T|>z_{0.01}.
$$

The lower endpoint is $0.01983>0$. Therefore, we reject $H_0$ at the $0.02$ significance level. The support rate is higher in town A.

---

## 5.

![Question 5](./assets/pse-assignment8-q5.png)

### (1)

Let $\Delta=\mu_1-\mu_2$ and $D=\bar X-\bar Y$. Since the two normal samples are independent,

$$
D\sim N\left(\Delta,\frac{16}{n}+\frac{16}{m}\right).
$$

Under $H_0$, $\Delta=0$. Hence the test statistic is

$$
T=\frac{\bar X-\bar Y}{4\sqrt{1/n+1/m}}\sim N(0,1).
$$

Since $H_1:\mu_1>\mu_2$, the rejection region at $\alpha=0.05$ is $T>z_{0.05}\approx1.644854$.

### (2)

When $\Delta=2$, the mean of $T$ is $2/(4\sqrt{1/n+1/m})$ and its variance is $1$. A Type II error occurs when $T\le z_{0.05}$.

For $n=10$ and $m=11$,

$$
\begin{aligned}
\beta&=P(T\le z_{0.05}\mid\Delta=2)\\
&=\Phi\left(z_{0.05}-\frac{2}{4\sqrt{1/10+1/11}}\right)\\
&\approx\Phi(0.500509)\approx0.691642.
\end{aligned}
$$

Therefore, the Type II error rate is about $69.16\%$.

### (3)

With $\Delta=2$, the power is

$$
1-\beta=\Phi\left(\frac{2}{4\sqrt{1/n+1/m}}-z_{0.05}\right).
$$

For a fixed total sample size $N=n+m$, we have $nm\le N^2/4$. Hence

$$
\frac1n+\frac1m=\frac{N}{nm}\ge\frac4N.
$$

The power is largest when the two sample sizes are as close as possible. To achieve at least $0.90$ power, we need

$$
z_{0.05}+z_{0.10}\le\frac{2}{4\sqrt{1/n+1/m}}\le\frac{\sqrt N}{4}.
$$

It follows that

$$
N\ge16(z_{0.05}+z_{0.10})^2\approx137.0216.
$$

For $N=137$, the best split is $68$ and $69$, giving a power of about $0.899946$. For $n=m=69$, the power is $\Phi(\sqrt{138}/4-z_{0.05})\approx0.901818$.

Therefore, the minimum total sample size is $N=138$, with $69$ observations in each group.
