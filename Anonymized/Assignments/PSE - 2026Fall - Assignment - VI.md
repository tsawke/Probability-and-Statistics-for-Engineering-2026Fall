# PSE - 2026Fall - Assignment - VI

**Name:** Anonymous

**Student ID:** Redacted

**Date:** Nov 26, 2026

---

## 1.

![Question 1](./assets/pse-assignment6-q1.png)

### (1)

Let $H_n$ be the number of heads in $n$ independent fair tosses and $T_n=n-H_n$ be the number of tails. The count difference is

$$
D_n=H_n-T_n=2H_n-n.
$$

Since $H_n\sim\operatorname{Binomial}(n,1/2)$, its variance is $n/4$. Therefore,

$$
\operatorname{Var}(D_n)=4\operatorname{Var}(H_n)=n.
$$

### (2)

Carl is right. By the law of large numbers, $H_n/n$ converges to $1/2$ in probability. The difference as a fraction of all tosses then satisfies

$$
\frac{D_n}{n}=2\frac{H_n}{n}-1\to0.
$$

The standard deviation of the count difference itself is $\sqrt n$. Also, whenever $n$ is odd, $D_n=2H_n-n$ is an odd integer. Then $P(|D_n|>1/2)=1$. Therefore, $D_n$ cannot converge to $0$ in probability.

---

## 2.

![Question 2](./assets/pse-assignment6-q2.png)

Let $\mu=E(X_i)$ and $\sigma^2=\operatorname{Var}(X_i)$. By independence, the sample mean $Y_n$ has mean $\mu$ and variance $\sigma^2/n$.

For any $\varepsilon>0$, Chebyshev's inequality gives

$$
P(|Y_n-\mu|\ge\varepsilon)
\le\frac{\sigma^2}{n\varepsilon^2}\to0.
$$

Therefore, $Y_n$ converges in probability to $\mu$ in each of the three cases.

### (1)

For the Poisson distribution with parameter $3$, $\mu=3$ and $\sigma^2=3$. Therefore, $Y_n$ converges in probability to $3$.

### (2)

The uniform distribution on $[-1,3]$ has

$$
\mu=\frac{-1+3}{2}=1,\qquad
\sigma^2=\frac{(3-(-1))^2}{12}=\frac43.
$$

Therefore, $Y_n$ converges in probability to $1$.

### (3)

The exponential distribution with rate $5$ has

$$
\mu=\frac15,\qquad \sigma^2=\frac1{25}.
$$

Therefore, $Y_n$ converges in probability to $1/5$.

---

## 3.

![Question 3](./assets/pse-assignment6-q3.png)

![Example 4.5, Chapter 4, page 11](./assets/pse-assignment6-chapter4-page11.png)

Let $R=\sqrt{-2\ln U_1}$ and $\Theta=2\pi U_2$. The inverse change of variables is

$$
u_1=e^{-r^2/2},\qquad u_2=\frac{\theta}{2\pi},
\qquad r>0,\quad 0<\theta<2\pi.
$$

The joint density of $(U_1,U_2)$ is $1$ on the unit square. The absolute Jacobian determinant of the inverse is

$$
\left|\frac{\partial(u_1,u_2)}{\partial(r,\theta)}\right|
=\left|(-r e^{-r^2/2})\frac1{2\pi}\right|
=\frac{r e^{-r^2/2}}{2\pi}.
$$

Now set $x=r\cos\theta$ and $y=r\sin\theta$. The absolute Jacobian determinant of this change is $r$, and $r^2=x^2+y^2$. The omitted origin and positive horizontal ray correspond to uniform endpoints, which have probability zero.

Apply both substitutions to the integral for the event $Z_1\le a$, $Z_2\le b$. The factors of $r$ cancel, giving

$$
\begin{aligned}
P(Z_1\le a,Z_2\le b)
&=\int_{-\infty}^a\int_{-\infty}^b
\frac{e^{-(x^2+y^2)/2}}{2\pi}\,\mathrm{d}y\,\mathrm{d}x\\
&=\left(\int_{-\infty}^a\frac{e^{-x^2/2}}{\sqrt{2\pi}}\,\mathrm{d}x\right)
\left(\int_{-\infty}^b\frac{e^{-y^2/2}}{\sqrt{2\pi}}\,\mathrm{d}y\right)\\
&=\Phi(a)\Phi(b).
\end{aligned}
$$

Here, $\Phi$ is the standard normal distribution function. Letting either bound tend to infinity gives the standard normal marginal distribution for the other variable. The joint distribution function is the product of the marginals, so $Z_1$ and $Z_2$ are independent.

---

## 4.

![Question 4](./assets/pse-assignment6-q4.png)

Draw a uniform random number $U$ from $(0,1)$ for each sample.

### (1)

Use the geometric distribution on $1,2,\ldots$, where $p$ is the success probability. For $0<p<1$, let $q=1-p$ and set

$$
K=1+\left\lfloor\frac{\ln(1-U)}{\ln q}\right\rfloor.
$$

For any integer $k\ge0$, the event $K>k$ means $\ln(1-U)/\ln q\ge k$. Since $\ln q<0$, this is equivalent to $U\ge1-q^k$. Therefore, $P(K>k)=q^k$. For $k=1,2,\ldots$, subtract consecutive tail probabilities to get

$$
P(K=k)=q^{k-1}-q^k=(1-p)^{k-1}p.
$$

If $p=1$, always return $K=1$.

### (2)

Integrating the standard Cauchy density gives

$$
F(x)=\int_{-\infty}^x\frac{1}{\pi(1+t^2)}\,\mathrm{d}t
=\frac12+\frac{\arctan x}{\pi}.
$$

To generate a sample, solve $F(X)=U$ to get

$$
X=\tan\left(\pi\left(U-\frac12\right)\right).
$$

---

## 5.

![Question 5](./assets/pse-assignment6-q5.png)

### (1)

Use $p=0.5$ in the geometric transform from Question 4. Each bar shows the observed proportion at an integer $k$. The dots show the theoretical probability mass function $P(K=k)=0.5^k$.

![Geometric histogram and theoretical probability mass function](./assets/pse-assignment6-q5-geometric.png)

The bars follow the theoretical probabilities. For example, $0.5063$ of the $10{,}000$ samples equal $1$, compared with the theoretical value $0.5$.

### (2)

Apply the Cauchy transform to another $10{,}000$ uniform draws. The histogram shows $[-10,10]$ so that the center is easy to see. Each bar height is the bin count divided by the full sample size and the bin width.

![Cauchy histogram and theoretical probability density function](./assets/pse-assignment6-q5-cauchy.png)

The histogram follows the theoretical density. The proportion outside $[-10,10]$ is $0.0652$, close to the theoretical tail probability $1-2\arctan(10)/\pi\approx0.06345$.

The code below generates both histograms. Run it from the assignment folder.

```python
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np

rng = np.random.default_rng(20261126)
n = 10_000
assets = Path("assets")
assets.mkdir(exist_ok=True)

p = 0.5
u = rng.random(n)
geom = 1 + np.floor(np.log1p(-u) / np.log1p(-p)).astype(int)
k = np.arange(1, max(geom.max(), 12) + 1)
counts, bins = np.histogram(geom, bins=np.arange(0.5, k[-1] + 1.5))

fig, ax = plt.subplots(figsize=(7, 3.5), layout="constrained")
ax.bar(k, counts / n, width=1, color="#90b8df", edgecolor="white",
       label="Simulated histogram")
ax.plot(k, p * (1 - p)**(k - 1), "o", color="#ab3d2d",
        markersize=4, label="Theoretical PMF")
ax.set(xlabel="k", ylabel="Probability", title="Geometric(0.5), n = 10,000")
ax.set_xticks(k)
ax.legend()
fig.savefig(assets / "pse-assignment6-q5-geometric.png", dpi=180)
plt.close(fig)

u = rng.random(n)
while np.any(u == 0):
    zero = u == 0
    u[zero] = rng.random(zero.sum())
cauchy = np.tan(np.pi * (u - 0.5))
counts, bins = np.histogram(cauchy, bins=np.linspace(-10, 10, 81))
heights = counts / (n * np.diff(bins))
x = np.linspace(-10, 10, 1001)

fig, ax = plt.subplots(figsize=(7, 3.5), layout="constrained")
ax.stairs(heights, bins, fill=True, color="#90b8df",
          label="Simulated histogram")
ax.plot(x, 1 / (np.pi * (1 + x*x)), color="#ab3d2d",
        label="Theoretical PDF")
ax.set(xlabel="x", ylabel="Density", title="Standard Cauchy, n = 10,000")
ax.legend()
fig.savefig(assets / "pse-assignment6-q5-cauchy.png", dpi=180)
plt.close(fig)

print(f"Geometric: n = {geom.size}, P_hat(X = 1) = {np.mean(geom == 1):.4f}")
print(f"Cauchy: n = {cauchy.size}, fraction outside [-10, 10] = "
      f"{np.mean(np.abs(cauchy) > 10):.4f}")
```

---

## 6.

![Question 6](./assets/pse-assignment6-q6.png)

![Rejection sampling rule, Chapter 4, page 17](./assets/pse-assignment6-chapter4-page17.png)

### (1)

Let $\phi_1$ be the normal density with mean $-5$ and standard deviation $1$. Let $\phi_2$ be the normal density with mean $1$ and standard deviation $0.5$. The target takes the form

$$
f^*(x)=\sqrt{2\pi}\bigl(0.6\phi_1(x)+0.2\phi_2(x)\bigr).
$$

Both densities integrate to $1$. Thus the normalizing constant is $Z=0.8\sqrt{2\pi}$, and the normalized target density is

$$
f(x)=\frac{f^*(x)}{Z}=0.75\phi_1(x)+0.25\phi_2(x).
$$

Choose a proposal that draws from each normal component with probability $1/2$.

$$
g(x)=0.5\phi_1(x)+0.5\phi_2(x).
$$

Take $M=1.2\sqrt{2\pi}$. Subtracting gives

$$
Mg(x)-f^*(x)=0.4\sqrt{2\pi}\,\phi_2(x)\ge0.
$$

So $Mg$ covers $f^*$ for every $x$. Equivalently, $1.5g$ covers the normalized density $f$.

![Proposal, scaled envelope, and unnormalized target](./assets/pse-assignment6-q6-envelope.png)

### (2)

For each proposal $X$ drawn from $g$, draw an independent uniform number $U$. Accept $X$ when $U\le f^*(X)/(Mg(X))$. Multiplying this acceptance probability by $g(x)$ gives $f^*(x)/M$, so the accepted values have the normalized density $f$. Continue until there are $500{,}000$ accepted values.

![Histogram of accepted samples and normalized theoretical density](./assets/pse-assignment6-q6-histogram.png)

The histogram follows the normalized density at both peaks. The left component has $75\%$ of the probability mass, and the right component has $25\%$.

### (3)

Average the acceptance probability over proposals to get

$$
P(\text{accept})
=\int_{-\infty}^{\infty}\frac{f^*(x)}{Mg(x)}g(x)\,\mathrm{d}x
=\frac ZM
=\frac23\approx0.666667.
$$

The run accepted $500{,}000$ values out of $750{,}507$ proposals. Therefore, the empirical acceptance proportion is $500{,}000/750{,}507\approx0.666216$.

The code generates the proposal plot, histogram, and acceptance count.

```python
from pathlib import Path

import matplotlib.pyplot as plt
import numpy as np

rng = np.random.default_rng(20261127)
n = 500_000
assets = Path("assets")
assets.mkdir(exist_ok=True)
Z = 0.8 * np.sqrt(2 * np.pi)
M = 1.2 * np.sqrt(2 * np.pi)


def f_star(x):
    return 0.6 * np.exp(-(x + 5)**2 / 2) + 0.4 * np.exp(-(x - 1)**2 / 0.5)


def g(x):
    left = np.exp(-(x + 5)**2 / 2) / np.sqrt(2 * np.pi)
    right = 2 * np.exp(-(x - 1)**2 / 0.5) / np.sqrt(2 * np.pi)
    return 0.5 * (left + right)


x = np.linspace(-10, 5, 1601)
fig, ax = plt.subplots(figsize=(7, 3.5), layout="constrained")
ax.plot(x, M * g(x), color="#1d5c91", label="Envelope $Mg(x)$")
ax.plot(x, f_star(x), "--", color="#ab3d2d", label="Target $f^*(x)$")
ax.plot(x, g(x), ":", color="#5a6672", label="Proposal $g(x)$")
ax.set(xlabel="x", ylabel="Function value", title="Rejection sampling envelope")
ax.legend()
fig.savefig(assets / "pse-assignment6-q6-envelope.png", dpi=180)
plt.close(fig)

accepted = []
kept = proposed = 0
while kept < n:
    size = min(100_000, n - kept)
    left = rng.random(size) < 0.5
    candidate = rng.normal(np.where(left, -5.0, 1.0),
                           np.where(left, 1.0, 0.5))
    ratio = f_star(candidate) / (M * g(candidate))
    hits = candidate[rng.random(size) < ratio]
    accepted.append(hits)
    kept += hits.size
    proposed += size
sample = np.concatenate(accepted)

fig, ax = plt.subplots(figsize=(7, 3.5), layout="constrained")
ax.hist(sample, bins=95, density=True, color="#90b8df",
        label="Accepted samples")
ax.plot(x, f_star(x) / Z, color="#ab3d2d", label="Theoretical PDF")
ax.set(xlabel="x", ylabel="Density", title="Rejection sampling, n = 500,000")
ax.legend()
fig.savefig(assets / "pse-assignment6-q6-histogram.png", dpi=180)
plt.close(fig)

print(f"Accepted = {sample.size:,}, proposed = {proposed:,}")
print(f"Empirical acceptance = {sample.size / proposed:.6f}")
```

---

## 7.

![Question 7](./assets/pse-assignment6-q7.png)

![Supercomputer example, Chapter 4, page 25](./assets/pse-assignment6-chapter4-page25.png)

### (1)

Let $T$ be the total time requested in a day, measured in minutes. Define $p=P(T<1440)$. On each simulated day, record $I_i=1$ if $T_i<1440$ and $I_i=0$ otherwise. Estimate $p$ using the mean $\widehat p$ of the $n$ indicators.

Determine $n$ before simulating. Since the days are independent, $\operatorname{Var}(\widehat p)=p(1-p)/n\le1/(4n)$. Chebyshev's inequality gives

$$
P(|\widehat p-p|\ge0.005)
\le\frac{1}{4n(0.005)^2}.
$$

To make this bound at most $0.05$, choose

$$
n=\left\lceil\frac{1}{4(0.05)(0.005)^2}\right\rceil
=200{,}000.
$$

This gives the required accuracy with probability at least $0.95$.

Use the setup of Example 4.8 with the parameters in this question. First draw the number of active users $A\sim\operatorname{Binomial}(200,0.4)$. Given $A=a>0$, the total task count $K$ is a sum of $a$ independent geometric variables with success probability $0.2$. This equals $a$ plus a negative binomial count of failures before the $a$-th success. Set $K=0$ when $a=0$.

Use task times that are independent of each other and of the task counts. Each time is Gamma with shape $10$ and rate $4$. Given $K=k>0$, their sum is Gamma with shape $10k$ and rate $4$, so the scale in NumPy is $1/4$. If $K=0$, set $T=0$.

Of the $200{,}000$ simulated days, $199{,}777$ have a total time under $1440$ minutes. Therefore,

$$
\widehat p=\frac{199{,}777}{200{,}000}=0.998885.
$$

### (2)

The sample mean and sample variance from the same run are

$$
\begin{aligned}
\overline T&=\frac1n\sum_{i=1}^n T_i\approx999.9976\ \text{min},\\
s_T^2&=\frac1{n-1}\sum_{i=1}^n (T_i-\overline T)^2
\approx17702.8284\ \text{min}^2.
\end{aligned}
$$

To check these estimates, $E(A)=80$ and $\operatorname{Var}(A)=48$. A geometric task count has mean $5$ and variance $20$. Taking the expectation and variance over $A$ gives

$$
E(K)=5(80)=400,\qquad
\operatorname{Var}(K)=20(80)+5^2(48)=2800.
$$

Given $K$, the total time has mean $2.5K$ and variance $0.625K$. Therefore, the theoretical values are

$$
\begin{aligned}
E(T)&=2.5(400)=1000\ \text{min},\\
\operatorname{Var}(T)&=0.625(400)+2.5^2(2800)=17750\ \text{min}^2.
\end{aligned}
$$

The code below uses one run to estimate all three quantities.

```python
from math import ceil

import numpy as np

rng = np.random.default_rng(20261128)
error = 0.005
alpha = 0.05
n = ceil(1 / (4 * alpha * error**2))

active = rng.binomial(200, 0.4, size=n)
total_tasks = np.zeros(n, dtype=int)
has_users = active > 0
failures = rng.negative_binomial(active[has_users], 0.2)
total_tasks[has_users] = failures + active[has_users]

total_time = np.zeros(n)
has_tasks = total_tasks > 0
total_time[has_tasks] = rng.gamma(10 * total_tasks[has_tasks], scale=1/4)

finished = np.count_nonzero(total_time < 24 * 60)
print(f"Days = {n:,}, days finished = {finished:,}")
print(f"Estimated probability = {finished / n:.6f}")
print(f"Sample mean = {total_time.mean():.4f} min")
print(f"Sample variance = {total_time.var(ddof=1):.4f} min^2")
```
