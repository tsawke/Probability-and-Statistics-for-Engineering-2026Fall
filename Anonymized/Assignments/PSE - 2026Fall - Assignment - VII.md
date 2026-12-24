# PSE - 2026Fall - Assignment - VII

**Name:** Anonymous

**Student ID:** Redacted

**Date:** Dec 5, 2026

---

## 1.

![Question 1](./assets/pse-assignment7-q1.png)

### (1)

There are $n=10$ observations, measured in thousands of people. Their sum is $185.0$, so the sample mean is

$$
\bar x=\frac1{10}\sum_{i=1}^{10}x_i=\frac{185.0}{10}=18.5.
$$

The squared deviations from the sample mean are

$$
\sum_{i=1}^{10}(x_i-\bar x)^2
=1.69+12.96+0+1.69+0.01+13.69+10.24+7.29+4.84+18.49
=70.90.
$$

Divide by $n-1$ for the sample variance, then take the square root.

$$
s^2=\frac{70.90}{9}\approx7.8778,
\qquad s=\sqrt{\frac{70.90}{9}}\approx2.8067.
$$

Therefore, the mean and standard deviation are $18.5$ and about $2.8067$ thousand people. The variance is about $7.8778$ in squared thousands of people.

### (2)

![Sample variance and quantile definitions, Chapter 5, page 12](./assets/pse-assignment7-chapter5-page12.png)

Sort the observations to get

$$
14.8,\ 15.8,\ 16.3,\ 17.2,\ 17.2,\ 18.5,\ 18.6,\ 21.7,\ 22.1,\ 22.8.
$$

Use the Chapter 5 rule $Q_p=x_{(\lfloor np\rfloor+1)}$ when $np$ is not an integer. Here, $10(0.25)=2.5$ and $10(0.75)=7.5$. The lower and upper quartiles are the third and eighth sorted values.

$$
Q_1=16.3,\qquad Q_3=21.7.
$$

Therefore, the sample interquartile range is $Q_3-Q_1=21.7-16.3=5.4$ thousand people.

---

## 2.

![Question 2](./assets/pse-assignment7-q2.png)

### (1)

Let $M=X_{(3)}$ be the maximum and $L=X_{(1)}$ be the minimum. For $0<x<\theta$, independence gives

$$
P(M\le x)
=P(X_1\le x,X_2\le x,X_3\le x)
=\left(\frac{x}{\theta}\right)^3.
$$

The density is $3x^2/\theta^3$ on $(0,\theta)$, so

$$
E(M)=\int_0^\theta x\frac{3x^2}{\theta^3}\,\mathrm{d}x
=\frac{3\theta}{4}.
$$

Each $\theta-X_i$ is also uniform on $(0,\theta)$, and these three variables are independent. Since $L=\theta-\max_i(\theta-X_i)$, $L$ has the same distribution as $\theta-M$. Thus $E(L)=\theta-E(M)=\theta/4$.

$$
E(\widehat\theta_1)=\frac43E(M)=\theta,
\qquad
E(\widehat\theta_2)=4E(L)=\theta.
$$

Therefore, both estimators are unbiased.

### (2)

The second moment of $M$ is

$$
E(M^2)=\int_0^\theta x^2\frac{3x^2}{\theta^3}\,\mathrm{d}x
=\frac{3\theta^2}{5}.
$$

Since $L$ has the same distribution as $\theta-M$, their variances satisfy

$$
\operatorname{Var}(L)=\operatorname{Var}(M)
=\frac{3\theta^2}{5}-\left(\frac{3\theta}{4}\right)^2
=\frac{3\theta^2}{80}.
$$

Therefore,

$$
\begin{aligned}
\operatorname{Var}(\widehat\theta_1)
&=\left(\frac43\right)^2\frac{3\theta^2}{80}=\frac{\theta^2}{15},\\
\operatorname{Var}(\widehat\theta_2)
&=4^2\frac{3\theta^2}{80}=\frac{3\theta^2}{5}.
\end{aligned}
$$

$\widehat\theta_1$ is more efficient because it is unbiased and has the smaller variance.

---

## 3.

![Question 3](./assets/pse-assignment7-q3.png)

Let $X$ be the white blood cell count per liter. The mean is $\mu=7.3\times10^9$ and the standard deviation is $\sigma=0.7\times10^9$. Both endpoints are $2.1\times10^9=3\sigma$ from the mean.

Chebyshev's inequality gives

$$
P(|X-\mu|\ge3\sigma)\le\frac{1}{3^2}=\frac19.
$$

Taking the complement gives

$$
P(5.2\times10^9<X<9.4\times10^9)
\ge1-\frac19=\frac89.
$$

Therefore, the lower bound is about $88.89\%$.

---

## 4.

![Question 4](./assets/pse-assignment7-q4.png)

Write $\sigma^2=\operatorname{Var}(X)<\infty$. Each $X_k$ has mean $\mu$, so

$$
E(\widehat\mu)=\frac{2\mu}{n(n+1)}\sum_{k=1}^n k
=\frac{2\mu}{n(n+1)}\frac{n(n+1)}{2}=\mu.
$$

The sample observations are independent. Use the sum of squares in the hint to get

$$
\begin{aligned}
\operatorname{Var}(\widehat\mu)
&=\frac{4\sigma^2}{n^2(n+1)^2}\sum_{k=1}^n k^2\\
&=\frac{4\sigma^2}{n^2(n+1)^2}\frac{n(n+1)(2n+1)}{6}\\
&=\frac{2\sigma^2(2n+1)}{3n(n+1)}\longrightarrow0.
\end{aligned}
$$

For every $\varepsilon>0$, Chebyshev's inequality gives

$$
P(|\widehat\mu-\mu|\ge\varepsilon)
\le\frac{\operatorname{Var}(\widehat\mu)}{\varepsilon^2}
\longrightarrow0.
$$

Therefore, $\widehat\mu$ converges in probability to $\mu$ and is a consistent estimator.

---

## 5.

![Question 5](./assets/pse-assignment7-q5.png)

![Question 5 continued](./assets/pse-assignment7-q5-continued.png)

### (1)

The first population moment is

$$
E(X)=3\theta+7(1-\theta)=7-4\theta.
$$

Set this equal to the sample mean $\bar X$ and solve for $\theta$ to get the method of moments estimator

$$
\widehat\theta_1=\frac{7-\bar X}{4}.
$$

The observed mean is $\bar x=(5\cdot3+3\cdot7)/8=4.5$. Therefore, the estimate is $(7-4.5)/4=5/8=0.625$.

### (2)

Let $I_i$ be $1$ if $X_i=3$ and $0$ if $X_i=7$. Then $X_i=7-4I_i$, so

$$
\widehat\theta_1=\frac1n\sum_{i=1}^n I_i.
$$

Each $I_i$ has mean $\theta$ and variance $\theta(1-\theta)$. By independence,

$$
E(\widehat\theta_1)=\theta,\qquad
\operatorname{Var}(\widehat\theta_1)
=\frac{\theta(1-\theta)}{n}
=\frac{\theta(1-\theta)}8.
$$

Therefore, $\widehat\theta_1$ is unbiased.

### (3)

There are five observations of $3$ and three of $7$. The likelihood is $L(\theta)=\theta^5(1-\theta)^3$. For $0<\theta<1$, the log likelihood satisfies

$$
\begin{aligned}
\ell(\theta)&=5\ln\theta+3\ln(1-\theta),\\
\ell'(\theta)&=\frac5\theta-\frac3{1-\theta}
=\frac{5-8\theta}{\theta(1-\theta)}.
\end{aligned}
$$

The derivative is positive below $5/8$ and negative above it. The likelihood is zero at both endpoints. Therefore, the maximum likelihood estimate is $5/8=0.625$.

---

## 6.

![Question 6](./assets/pse-assignment7-q6.png)

### (1)

The given density is exponential with rate $1/\theta$, where $\theta>0$. Hence $E(X)=\theta$ and $\operatorname{Var}(X)=\theta^2$. Equating $E(X)$ to $\bar X$ gives the method of moments estimator $\widehat\theta_1=\bar X$. Its estimated value is $150/10=15$.

### (2)

By independence, $\operatorname{Var}(\widehat\theta_1)=\operatorname{Var}(\bar X)=\theta^2/10$. Therefore, the standard error is

$$
\operatorname{SE}(\widehat\theta_1)=\frac{\theta}{\sqrt{10}}.
$$

Substituting the estimate $\widehat\theta_1=15$ gives an estimated standard error of $15/\sqrt{10}\approx4.7434$.

### (3)

For a sample of size $n=10$, let $S=\sum_{i=1}^n x_i$. The likelihood and log likelihood are

$$
L(\theta)=\theta^{-n}e^{-S/\theta},
\qquad
\ell(\theta)=-n\ln\theta-\frac{S}{\theta}.
$$

The derivative is

$$
\ell'(\theta)=-\frac{n}{\theta}+\frac{S}{\theta^2}
=\frac{S-n\theta}{\theta^2}.
$$

It is positive for $\theta<S/n$ and negative for $\theta>S/n$. Therefore, the maximum likelihood estimator is $\widehat\theta_2=\bar X$, and its estimated value is $15$.

---

## 7.

![Question 7](./assets/pse-assignment7-q7.png)

### (1)

![Confidence interval with known variance, Chapter 5, page 39](./assets/pse-assignment7-chapter5-page39.png)

Treat the $64$ installation times as an independent sample. The population standard deviation is $\sigma=5$ minutes, so the standard error of the sample mean is

$$
\operatorname{SE}(\bar X)=\frac{\sigma}{\sqrt n}=\frac{5}{8}=0.625.
$$

For $n=64$, the central limit theorem gives an approximately normal sampling distribution. Using the known-standard-deviation interval with $\bar x=42$ and critical value $1.96$ gives

$$
42\pm1.96(0.625)=42\pm1.225.
$$

Therefore, the approximate $95\%$ confidence interval for the population mean is $(40.775,\ 43.225)$ minutes.

### (2)

Let $T$ be the time for one installation on the PC. Then $T\sim N(40,5^2)$. Use the two fixed endpoints from part (1), and standardize using the standard deviation of one installation, which is $5$ minutes.

$$
\begin{aligned}
P(40.775<T<43.225)
&=\Phi\left(\frac{43.225-40}{5}\right)
-\Phi\left(\frac{40.775-40}{5}\right)\\
&=\Phi(0.645)-\Phi(0.155)\\
&\approx0.178947,
\end{aligned}
$$

where $\Phi$ is the standard normal distribution function. Therefore, the probability is about $17.89\%$.

---

## 8.

![Question 8](./assets/pse-assignment7-q8.png)

![Confidence interval for two means, Chapter 5, page 47](./assets/pse-assignment7-chapter5-page47.png)

Let $\mu_A-\mu_B$ be the difference in population means. The point estimate is $\bar x_A-\bar x_B=1.64-1.62=0.02$ m.

Treat the two samples as independent. The variance of their mean difference is $\sigma_A^2/n_A+\sigma_B^2/n_B$. Estimate it using the two sample variances. The estimated standard error is

$$
\widehat{\operatorname{SE}}(\bar X_A-\bar X_B)
=\sqrt{\frac{s_A^2}{n_A}+\frac{s_B^2}{n_B}}
=\sqrt{\frac{0.2^2}{40}+\frac{0.4^2}{50}}
=\sqrt{0.0042}
\approx0.064807\ \text{m}.
$$

Use the large-sample normal interval from Chapter 5. For $90\%$ confidence, the critical value is $1.645$, giving

$$
0.02\pm1.645\sqrt{0.0042}
\approx0.02\pm0.106608.
$$

Therefore, the approximate $90\%$ confidence interval for $\mu_A-\mu_B$ is $(-0.0866,\ 0.1266)$ m. The interval includes $0$, so it does not establish which region has the higher mean.

