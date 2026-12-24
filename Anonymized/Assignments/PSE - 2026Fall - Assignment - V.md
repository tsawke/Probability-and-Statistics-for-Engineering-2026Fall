# PSE - 2026Fall - Assignment - V

**Name:** Anonymous

**Student ID:** Redacted

**Date:** Nov 9, 2026

---

## 1.

![Question 1](./assets/pse-assignment5-q1.png)

Here, $\lambda>0$ and $\mu>0$ are the exponential rates. Since $X$ and $Y$ are independent:

$$
\begin{aligned}
P(Z=1)
&=P(X\le Y)\\
&=\int_0^\infty P(Y\ge x)f_X(x)\,\mathrm{d}x\\
&=\int_0^\infty e^{-\mu x}\lambda e^{-\lambda x}\,\mathrm{d}x\\
&=\lambda\int_0^\infty e^{-(\lambda+\mu)x}\,\mathrm{d}x\\
&=\frac{\lambda}{\lambda+\mu}.
\end{aligned}
$$

The other possible value is $0$, so:

$$
P(Z=0)=1-\frac{\lambda}{\lambda+\mu}
=\frac{\mu}{\lambda+\mu}.
$$

Therefore, the probability mass function is:

$$
p_Z(z)=
\begin{cases}
\dfrac{\lambda}{\lambda+\mu},&z=1,\\
\dfrac{\mu}{\lambda+\mu},&z=0,\\
0,&\text{otherwise}.
\end{cases}
$$

---

## 2.

![Question 2](./assets/pse-assignment5-q2.png)

Use the transformation $(X,Y)\mapsto(X,Z)$, where $Z=X-Y$. Its inverse is $y=x-z$, and the absolute Jacobian is $1$.

The original support is $0<y<x<1$. Substituting $y=x-z$ gives:

$$
0<z<x<1.
$$

Therefore, the joint density of $X$ and $Z$ is:

$$
f_{X,Z}(x,z)=
\begin{cases}
3x,&0<z<x<1,\\
0,&\text{otherwise}.
\end{cases}
$$

For $0<z<1$, integrate over $x$:

$$
\begin{aligned}
f_Z(z)
&=\int_z^1 3x\,\mathrm{d}x\\
&=\left[\frac32x^2\right]_z^1\\
&=\frac32(1-z^2).
\end{aligned}
$$

Therefore, the probability density function is:

$$
f_Z(z)=
\begin{cases}
\dfrac32(1-z^2),&0<z<1,\\
0,&\text{otherwise}.
\end{cases}
$$

Check the total probability:

$$
\int_0^1\frac32(1-z^2)\,\mathrm{d}z
=\frac32\left(1-\frac13\right)=1.
$$

---

## 3.

![Question 3](./assets/pse-assignment5-q3.png)

For $0<p<1$, let $q=1-p$. For an integer $k\ge1$, the geometric distribution gives:

$$
P(X\le k)=\sum_{j=1}^kq^{j-1}p=1-q^k.
$$

Since $Z=\max(X,Y)$, the event $Z\le k$ means that both $X\le k$ and $Y\le k$. By independence:

$$
\begin{aligned}
P(Z\le k)
&=P(X\le k,Y\le k)\\
&=P(X\le k)P(Y\le k)\\
&=(1-q^k)^2.
\end{aligned}
$$

Subtract the distribution function at $k-1$ from that at $k$:

$$
P(Z=k)=(1-q^k)^2-(1-q^{k-1})^2.
$$

Therefore, the probability mass function is:

$$
p_Z(k)=
\begin{cases}
\left[1-(1-p)^k\right]^2-\left[1-(1-p)^{k-1}\right]^2,&k=1,2,\ldots,\\
0,&\text{otherwise}.
\end{cases}
$$

For example, $P(Z=1)=p^2$, since both variables must equal $1$. The probabilities sum to $1$ by telescoping:

$$
\sum_{k=1}^\infty P(Z=k)
=\lim_{n\to\infty}(1-q^n)^2=1.
$$

If $p=1$, both $X$ and $Y$ equal $1$ with probability $1$. Therefore, $P(Z=1)=1$ in this case.

---

## 4.

![Question 4](./assets/pse-assignment5-q4.png)

Let $T_1,T_2,T_3$ be the three independent component lifetimes. Each follows an exponential distribution with rate $\lambda>0$.

The device stops working when the first component fails. Thus:

$$
T=\min(T_1,T_2,T_3).
$$

For $t\ge0$, the device survives beyond $t$ only if all three components survive:

$$
\begin{aligned}
P(T>t)
&=P(T_1>t,T_2>t,T_3>t)\\
&=\prod_{i=1}^3P(T_i>t)\\
&=(e^{-\lambda t})^3\\
&=e^{-3\lambda t}.
\end{aligned}
$$

Therefore, $F_T(t)=1-e^{-3\lambda t}$ for $t\ge0$. Differentiate it to get:

$$
f_T(t)=
\begin{cases}
3\lambda e^{-3\lambda t},&t>0,\\
0,&\text{otherwise}.
\end{cases}
$$

Therefore, $T\sim\operatorname{Exp}(3\lambda)$.

---

## 5.

![Question 5](./assets/pse-assignment5-q5.png)

Let $U=X-Y$ and $V=XY$. The given means and variances imply:

$$
\operatorname{Cov}(X,Y)=\rho.
$$

### (1)

A linear combination of jointly normal variables is normal. The mean and variance of $U$ are:

$$
E(U)=E(X)-E(Y)=0,
$$

$$
\begin{aligned}
\operatorname{Var}(U)
&=\operatorname{Var}(X)+\operatorname{Var}(Y)-2\operatorname{Cov}(X,Y)\\
&=1+1-2\rho\\
&=2(1-\rho).
\end{aligned}
$$

Therefore, for $-1\le\rho<1$:

$$
U\sim N\bigl(0,2(1-\rho)\bigr),
$$

with density:

$$
f_U(u)=\frac1{\sqrt{4\pi(1-\rho)}}
\exp\left(-\frac{u^2}{4(1-\rho)}\right),
\qquad -\infty<u<\infty.
$$

If $\rho=1$, then $Y=X$ almost surely. Thus $U=0$ with probability $1$ and has no ordinary density.

### (2)

The zero-mean jointly normal pair $(X,Y)$ has the same distribution as $(-X,-Y)$. Both $X^2Y$ and $XY^2$ change sign under this transformation, so:

$$
E(X^2Y)=E(XY^2)=0.
$$

Since $E(U)=0$, the covariance is:

$$
\begin{aligned}
\operatorname{Cov}(U,V)
&=E(UV)-E(U)E(V)\\
&=E\bigl((X-Y)XY\bigr)\\
&=E(X^2Y)-E(XY^2)\\
&=0.
\end{aligned}
$$

To find the variance of $V$, use the representation $Y=\rho X+\sqrt{1-\rho^2}\,W$, where $W\sim N(0,1)$ is independent of $X$. Standard normal moments give $E(X^4)=3$ and $E(X^2)=E(W^2)=1$. The cross term has mean $0$ because $E(W)=0$. Hence:

$$
\begin{aligned}
E(X^2Y^2)
&=\rho^2E(X^4)+(1-\rho^2)E(X^2)E(W^2)\\
&=3\rho^2+1-\rho^2\\
&=1+2\rho^2.
\end{aligned}
$$

Also, $E(V)=E(XY)=\rho$, so:

$$
\operatorname{Var}(V)=1+2\rho^2-\rho^2=1+\rho^2.
$$

Therefore, for $\rho<1$, the correlation coefficient is:

$$
\operatorname{Corr}(U,V)
=\frac{0}{\sqrt{2(1-\rho)(1+\rho^2)}}=0.
$$

If $\rho=1$, the covariance is still $0$, but the correlation coefficient is undefined because $\operatorname{Var}(U)=0$.

---

## 6.

![Question 6](./assets/pse-assignment5-q6.png)

For the given density, $\sigma_X>0$, $\sigma_Y>0$, and $|\rho|<1$.

### (1)

First complete the square in the exponent:

$$
\frac{x^2}{\sigma_X^2}
-\frac{2\rho xy}{\sigma_X\sigma_Y}
+\frac{y^2}{\sigma_Y^2}
=\frac{\left(x-\rho\frac{\sigma_X}{\sigma_Y}y\right)^2}{\sigma_X^2}
+(1-\rho^2)\frac{y^2}{\sigma_Y^2}.
$$

For a fixed $y$, write:

$$
m_y=\rho\frac{\sigma_X}{\sigma_Y}y,
\qquad
s=\sigma_X\sqrt{1-\rho^2}>0.
$$

Substituting the completed square into the given joint density gives:

$$
f(x,y)
=\frac1{2\pi\sigma_X\sigma_Y\sqrt{1-\rho^2}}
\exp\left(-\frac{y^2}{2\sigma_Y^2}\right)
\exp\left(-\frac{(x-m_y)^2}{2s^2}\right).
$$

The marginal density of $Y$ is found by integrating over all $x$:

$$
\begin{aligned}
f_Y(y)
&=\int_{-\infty}^{\infty}f(x,y)\,\mathrm{d}x\\
&=\frac{e^{-y^2/(2\sigma_Y^2)}}{2\pi\sigma_X\sigma_Y\sqrt{1-\rho^2}}
\int_{-\infty}^{\infty}
e^{-(x-m_y)^2/(2s^2)}\,\mathrm{d}x.
\end{aligned}
$$

Use the substitution $u=(x-m_y)/s$, so $\mathrm{d}x=s\,\mathrm{d}u$. The integral becomes:

$$
\begin{aligned}
\int_{-\infty}^{\infty}e^{-(x-m_y)^2/(2s^2)}\,\mathrm{d}x
&=s\int_{-\infty}^{\infty}e^{-u^2/2}\,\mathrm{d}u\\
&=s\sqrt{2\pi}\\
&=\sigma_X\sqrt{1-\rho^2}\sqrt{2\pi}.
\end{aligned}
$$

Cancel the factors in the marginal density:

$$
\begin{aligned}
f_Y(y)
&=\frac{e^{-y^2/(2\sigma_Y^2)}}{2\pi\sigma_X\sigma_Y\sqrt{1-\rho^2}}
\cdot\sigma_X\sqrt{1-\rho^2}\sqrt{2\pi}\\
&=\frac1{\sqrt{2\pi}\sigma_Y}
\exp\left(-\frac{y^2}{2\sigma_Y^2}\right),
\qquad y\in\mathbb R.
\end{aligned}
$$

Therefore, $Y\sim N(0,\sigma_Y^2)$.

### (2)

Since $f_Y(y)>0$ for every real $y$, divide the joint density by the marginal density:

$$
\begin{aligned}
f_{X\mid Y}(x\mid y)
&=\frac{f(x,y)}{f_Y(y)}\\
&=\frac{
\dfrac1{2\pi\sigma_X\sigma_Y\sqrt{1-\rho^2}}
e^{-y^2/(2\sigma_Y^2)}e^{-(x-m_y)^2/(2s^2)}
}{
\dfrac1{\sqrt{2\pi}\sigma_Y}e^{-y^2/(2\sigma_Y^2)}
}\\
&=\frac1{\sqrt{2\pi}\,s}
\exp\left(-\frac{(x-m_y)^2}{2s^2}\right),
\qquad x\in\mathbb R.
\end{aligned}
$$

This is a normal density with mean $m_y$ and variance $s^2$. Therefore:

$$
X\mid Y=y
\sim N\left(\rho\frac{\sigma_X}{\sigma_Y}y,
\sigma_X^2(1-\rho^2)\right).
$$

The conditional mean and variance are:

$$
E(X\mid Y=y)=\rho\frac{\sigma_X}{\sigma_Y}y,
\qquad
\operatorname{Var}(X\mid Y=y)=\sigma_X^2(1-\rho^2).
$$

---

## 7.

![Question 7](./assets/pse-assignment5-q7.png)

Let $X$ and $Y$ be the two annual revenues, measured in million dollars. The given parameters are:

$$
\mu_X=4.5,\quad \mu_Y=5.5,\quad
\sigma_X=1.5,\quad \sigma_Y=2.0,\quad \rho=0.60.
$$

Thus:

$$
\operatorname{Cov}(X,Y)=0.60\times1.5\times2.0=1.8.
$$

Write $\Phi$ for the standard normal distribution function. The conditional normal result in Question 6 also applies after subtracting the means.

### (1)

Given $Y=6.5$, the conditional mean is:

$$
\begin{aligned}
E(X\mid Y=6.5)
&=\mu_X+\rho\frac{\sigma_X}{\sigma_Y}(6.5-\mu_Y)\\
&=4.5+0.60\frac{1.5}{2.0}(6.5-5.5)\\
&=4.95.
\end{aligned}
$$

The conditional variance is:

$$
\operatorname{Var}(X\mid Y=6.5)
=1.5^2(1-0.60^2)=1.44.
$$

Therefore, $X\mid Y=6.5\sim N(4.95,1.44)$, with standard deviation $1.2$. Hence:

$$
\begin{aligned}
P(X<6.5\mid Y=6.5)
&=\Phi\left(\frac{6.5-4.95}{1.2}\right)\\
&=\Phi\left(\frac{31}{24}\right)\\
&\approx0.901764.
\end{aligned}
$$

Therefore, the probability is about $90.18\%$.

### (2)

Let $D=X-Y$ and $S=X+Y$. Both are linear combinations of $X$ and $Y$, so $(D,S)$ is also jointly normal.

Their means are:

$$
E(D)=4.5-5.5=-1,
\qquad E(S)=4.5+5.5=10.
$$

Their variances and covariance are:

$$
\begin{aligned}
\operatorname{Var}(D)&=1.5^2+2.0^2-2(1.8)=2.65,\\
\operatorname{Var}(S)&=1.5^2+2.0^2+2(1.8)=9.85,\\
\operatorname{Cov}(D,S)
&=\operatorname{Cov}(X-Y,X+Y)\\
&=\operatorname{Var}(X)-\operatorname{Var}(Y)\\
&=2.25-4=-1.75.
\end{aligned}
$$

Apply the conditional normal formula to $D$ given $S=11$:

$$
\begin{aligned}
m:=E(D\mid S=11)
&=E(D)+\frac{\operatorname{Cov}(D,S)}{\operatorname{Var}(S)}(11-E(S))\\
&=-1+\frac{-1.75}{9.85}(11-10)\\
&=-\frac{232}{197}\approx-1.177665,
\end{aligned}
$$

$$
\begin{aligned}
v:=\operatorname{Var}(D\mid S=11)
&=\operatorname{Var}(D)
-\frac{[\operatorname{Cov}(D,S)]^2}{\operatorname{Var}(S)}\\
&=2.65-\frac{(-1.75)^2}{9.85}\\
&=\frac{2304}{985}\approx2.339086.
\end{aligned}
$$

Thus $D\mid S=11\sim N(m,v)$, with standard deviation $\sqrt v\approx1.529407$. The event $X>Y$ is the same as $D>0$. Therefore:

$$
\begin{aligned}
P(X>Y\mid X+Y=11)
&=P(D>0\mid S=11)\\
&=1-\Phi\left(\frac{0-m}{\sqrt v}\right)\\
&\approx1-\Phi(0.770014)\\
&\approx0.220646.
\end{aligned}
$$

Therefore, the probability is about $22.06\%$.
