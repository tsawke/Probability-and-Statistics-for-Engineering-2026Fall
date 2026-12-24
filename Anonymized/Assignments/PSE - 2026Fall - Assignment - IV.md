# PSE - 2026Fall - Assignment - IV

**Name:** Anonymous

**Student ID:** Redacted

**Date:** Oct 27, 2026

---

## 1.

![Question 1](./assets/pse-assignment4-q1.png)

Since $X$ and $Y$ are independent, the joint probabilities are products of their marginal probabilities. Therefore, the cross-products in any $2\times2$ part of the table are equal:

$$
ab=\frac19\cdot\frac19=\frac1{81},
\qquad
a\cdot\frac13=c\cdot\frac19.
$$

The second equation gives $c=3a$. Also, all probabilities sum to $1$:

$$
a+b+c+\frac19+\frac19+\frac13=1.
$$

So:

$$
a+b+c=\frac49,
\qquad
b=\frac49-4a.
$$

Substitute this into $ab=1/81$:

$$
a\left(\frac49-4a\right)=\frac1{81}
\quad\Longrightarrow\quad
(18a-1)^2=0.
$$

Therefore:

$$
a=\frac1{18},\qquad
b=\frac29,\qquad
c=\frac16.
$$

---

## 2.

![Question 2](./assets/pse-assignment4-q2.png)

For the two Poisson variables:

$$
\operatorname{Var}(X)=\operatorname{Var}(Y)=\lambda.
$$

Independence gives $\operatorname{Cov}(X,Y)=0$. Thus:

$$
\begin{aligned}
\operatorname{Var}(U)
&=\operatorname{Var}(2X+Y)=4\lambda+\lambda=5\lambda,\\
\operatorname{Var}(V)
&=\operatorname{Var}(2X-Y)=4\lambda+\lambda=5\lambda.
\end{aligned}
$$

The covariance is:

$$
\begin{aligned}
\operatorname{Cov}(U,V)
&=\operatorname{Cov}(2X+Y,2X-Y)\\
&=4\operatorname{Var}(X)-\operatorname{Var}(Y)\\
&=3\lambda.
\end{aligned}
$$

Therefore, for $\lambda>0$, the correlation coefficient is:

$$
\rho_{U,V}
=\frac{\operatorname{Cov}(U,V)}
{\sqrt{\operatorname{Var}(U)\operatorname{Var}(V)}}
=\frac{3\lambda}{5\lambda}
=\frac35.
$$

---

## 3.

![Question 3](./assets/pse-assignment4-q3.png)

Let $p$ be the probability of heads on each independent toss. Then:

$$
X\sim\operatorname{Binomial}(n,p),
\qquad
Y=n-X.
$$

The covariance is:

$$
\begin{aligned}
\operatorname{Cov}(X,Y)
&=\operatorname{Cov}(X,n-X)\\
&=-\operatorname{Var}(X)\\
&=-np(1-p).
\end{aligned}
$$

Also, $\operatorname{Var}(Y)=\operatorname{Var}(X)=np(1-p)$. Therefore, for $n\ge1$ and $0<p<1$:

$$
\rho_{X,Y}
=\frac{-np(1-p)}{\sqrt{np(1-p)\,np(1-p)}}
=-1.
$$

For a fair coin, $p=1/2$, so the answers are:

$$
\operatorname{Cov}(X,Y)=-\frac n4,
\qquad
\rho_{X,Y}=-1.
$$

---

## 4.

![Question 4](./assets/pse-assignment4-q4.png)

### (1)

The support is $0<x<1$ and $-x<y<x$. First find the marginal density of $X$:

$$
f_X(x)=\int_{-x}^{x}1\,\mathrm{d}y=2x,
\qquad 0<x<1.
$$

Therefore:

$$
E(X)=\int_0^1x(2x)\,\mathrm{d}x
=2\left[\frac{x^3}{3}\right]_0^1
=\frac23.
$$

The range of $y$ is symmetric about $0$. Hence:

$$
\begin{aligned}
E(Y)
&=\int_0^1\left(\int_{-x}^{x}y\,\mathrm{d}y\right)\mathrm{d}x=0,\\
E(XY)
&=\int_0^1x\left(\int_{-x}^{x}y\,\mathrm{d}y\right)\mathrm{d}x=0.
\end{aligned}
$$

Therefore, the covariance is:

$$
\operatorname{Cov}(X,Y)
=E(XY)-E(X)E(Y)
=0-\frac23\cdot0=0.
$$

### (2)

For $0<x<1$, the conditional density is:

$$
f_{Y\mid X}(y\mid x)
=\frac{f(x,y)}{f_X(x)}
=\begin{cases}
\dfrac1{2x},&-x<y<x,\\
0,&\text{otherwise}.
\end{cases}
$$

Both the range and the height of this density depend on $x$. Therefore, $X$ and $Y$ are dependent, even though their covariance is $0$.

---

## 5.

![Question 5](./assets/pse-assignment4-q5.png)

Use convolution for the sum of two independent variables:

$$
f_T(t)=\int_{-\infty}^{\infty}f_X(x)f_Y(t-x)\,\mathrm{d}x.
$$

Both densities equal $1$ on $(0,1)$. The integrand is $1$ when:

$$
0<x<1,\qquad 0<t-x<1.
$$

For $0<t\le1$, the overlap is $0<x<t$, so:

$$
f_T(t)=\int_0^t 1\,\mathrm{d}x=t.
$$

For $1<t<2$, the overlap is $t-1<x<1$, so:

$$
f_T(t)=\int_{t-1}^1 1\,\mathrm{d}x=2-t.
$$

Therefore, the density is:

$$
f_T(t)=
\begin{cases}
t,&0<t\le1,\\
2-t,&1<t<2,\\
0,&\text{otherwise}.
\end{cases}
$$

---

## 6.

![Question 6](./assets/pse-assignment4-q6.png)

![Question 6 continued](./assets/pse-assignment4-q6-continued.png)

### (1)

If $Y\le X$, all demand is met from the store's own stock. The profit is $1000Y$ yuan.

If $Y>X$, the first $X$ units earn $1000$ yuan each. The extra $Y-X$ units earn $500$ yuan each.

Therefore:

$$
Z=
\begin{cases}
1000Y,&Y\le X,\\
1000X+500(Y-X)=500(X+Y),&Y>X.
\end{cases}
$$

### (2)

Since $X$ and $Y$ are independent, $Y$ given $X=x$ is still uniform on $[10,20]$.

For $10\le x\le20$, split the integral at $y=x$:

$$
\begin{aligned}
E(Z\mid X=x)
&=\frac1{10}\left[
\int_{10}^{x}1000y\,\mathrm{d}y
+\int_x^{20}500(x+y)\,\mathrm{d}y
\right]\\
&=\frac1{10}\left[
500(x^2-100)+500x(20-x)+250(400-x^2)
\right]\\
&=-25x^2+1000x+5000.
\end{aligned}
$$

Therefore, the conditional expected profit is $-25x^2+1000x+5000$ yuan, for $10\le x\le20$.

### (3)

Use the law of total expectation:

$$
\begin{aligned}
E(Z)
&=E\bigl(E(Z\mid X)\bigr)\\
&=\frac1{10}\int_{10}^{20}(-25x^2+1000x+5000)\,\mathrm{d}x\\
&=\frac1{10}\left[-\frac{25}{3}x^3+500x^2+5000x\right]_{10}^{20}\\
&=\frac{42500}{3}\\
&\approx14166.67.
\end{aligned}
$$

Therefore, the expected weekly profit is about $14166.67$ yuan.

---

## 7.

![Question 7](./assets/pse-assignment4-q7.png)

Let $T=X_1+X_2+X_3$ be the total repair time, in minutes.

Since the three variables are independent and normal, their sum is also normal. Its mean and variance are:

$$
E(T)=45+50+75=170,
$$

$$
\operatorname{Var}(T)=10+12+14=36.
$$

Thus $T\sim N(170,36)$, with standard deviation $6$. Write $\Phi$ for the standard normal distribution function. Then:

$$
\begin{aligned}
P(T\le180)
&=\Phi\left(\frac{180-170}{6}\right)\\
&=\Phi\left(\frac53\right)\\
&\approx0.952210.
\end{aligned}
$$

Therefore, the probability is about $95.22\%$.

---

## 8.

![Question 8](./assets/pse-assignment4-q8.png)

![Central limit theorem, Chapter 3, page 51](./assets/pse-assignment4-chapter3-page51.png)

Assume the $40$ bulb lifetimes are independent. Let $L_i$ be the lifetime of bulb $i$, measured in days.

Each lifetime is exponential with mean $25$, so its rate is $1/25$ and:

$$
E(L_i)=25,\qquad\operatorname{Var}(L_i)=25^2=625.
$$

The total lifetime is:

$$
T=\sum_{i=1}^{40}L_i.
$$

Its mean and variance are:

$$
E(T)=40\times25=1000,
\qquad
\operatorname{Var}(T)=40\times625=25000.
$$

Use the central limit theorem to approximate $T$ by a normal variable with mean $1000$ and standard deviation $25\sqrt{40}$:

$$
\begin{aligned}
P(T>900)
&\approx1-\Phi\left(\frac{900-1000}{25\sqrt{40}}\right)\\
&=1-\Phi\left(-\frac4{\sqrt{40}}\right)\\
&=\Phi\left(\frac4{\sqrt{40}}\right)\\
&\approx0.736455.
\end{aligned}
$$

Therefore, the central limit theorem approximation is about $73.65\%$.

---

## 9.

![Question 9](./assets/pse-assignment4-q9.png)

![Continuity correction, Chapter 3, page 57](./assets/pse-assignment4-chapter3-page57.png)

Let $N$ be the number of occupied rooms. Since room occupancies are independent:

$$
N\sim\operatorname{Binomial}(500,0.8).
$$

The required power is $2N$ kW. If the available power is $2m$ kW, it can support $m$ occupied rooms. We need:

$$
P(N\le m)\ge0.99.
$$

The mean and variance are:

$$
E(N)=500\times0.8=400,
\qquad
\operatorname{Var}(N)=500\times0.8\times0.2=80.
$$

Using the normal approximation with the continuity correction from the slides:

$$
P(N\le m)\approx\Phi\left(\frac{m+0.5-400}{\sqrt{80}}\right).
$$

Since $\Phi^{-1}(0.99)\approx2.326348$, the condition becomes:

$$
\frac{m+0.5-400}{\sqrt{80}}\ge2.326348,
$$

or:

$$
m\ge400+2.326348\sqrt{80}-0.5
\approx420.3075.
$$

Round up to $m=421$. Therefore, the normal approximation suggests:

$$
2\times421=842\ \text{kW}.
$$

We can also check the exact minimum using the binomial distribution:

$$
P(N\le m)=\sum_{k=0}^{m}\binom{500}{k}(0.8)^k(0.2)^{500-k}.
$$

Evaluating this sum gives:

$$
\begin{aligned}
P(N\le419)&\approx0.987026<0.99,\\
P(N\le420)&\approx0.990494\ge0.99.
\end{aligned}
$$

Therefore, the exact minimum capacity is $2\times420=840$ kW. The $842$ kW result from the normal approximation is a slightly more conservative choice.
