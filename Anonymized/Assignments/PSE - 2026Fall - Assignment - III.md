# PSE - 2026Fall - Assignment - III

**Name:** Anonymous

**Student ID:** Redacted

**Date:** Oct 17, 2026

---

## 1.

![Question 1](./assets/pse-assignment3-q1.png)

Let $X$ be the household income. We have:

$$
X\sim N(900,200^2).
$$

Standardize it:

$$
Z=\frac{X-900}{200}\sim N(0,1).
$$

Write $\Phi$ for the standard normal distribution function.

### (1)

The two income limits become:

$$
\frac{600-900}{200}=-1.5,
\qquad
\frac{1200-900}{200}=1.5.
$$

Therefore:

$$
\begin{aligned}
P(600\le X\le1200)
&=P(-1.5\le Z\le1.5)\\
&=\Phi(1.5)-\Phi(-1.5)\\
&=2\Phi(1.5)-1\\
&\approx0.866386.
\end{aligned}
$$

Therefore, about $86.64\%$ of households are in the middle class.

### (2)

Let $c$ be the income cutoff. The poorest $3\%$ means:

$$
P(X<c)=0.03.
$$

After standardizing:

$$
\Phi\left(\frac{c-900}{200}\right)=0.03.
$$

The corresponding standard normal quantile is:

$$
\Phi^{-1}(0.03)\approx-1.880794.
$$

So:

$$
c=900+200\Phi^{-1}(0.03)
\approx523.84.
$$

Therefore, households with income below about $523.84$ coins will receive food stamps.

---

## 2.

![Question 2](./assets/pse-assignment3-q2.png)

The discriminant of the quadratic equation is:

$$
\Delta=4^2-4X=16-4X.
$$

There are no real roots when:

$$
\Delta<0
\quad\Longleftrightarrow\quad X>4.
$$

Thus the given condition is $P(X>4)=0.5$. Standardize $X$:

$$
1-\Phi\left(\frac{4-\mu}{\sigma}\right)=0.5.
$$

Since $\Phi(0)=0.5$ and $\Phi$ is strictly increasing:

$$
\frac{4-\mu}{\sigma}=0.
$$

Therefore, $\mu=4$.

---

## 3.

![Question 3](./assets/pse-assignment3-q3.png)

Let $X$ be the score. We have:

$$
X\sim N(72,\sigma^2),\qquad P(X>96)=0.023.
$$

Standardizing the given tail probability gives:

$$
1-\Phi\left(\frac{96-72}{\sigma}\right)=0.023.
$$

Hence:

$$
\frac{24}{\sigma}=\Phi^{-1}(0.977)
\approx1.995393,
$$

so:

$$
\sigma\approx\frac{24}{1.995393}\approx12.027704.
$$

The interval from $60$ to $84$ is symmetric about the mean $72$. Therefore:

$$
\begin{aligned}
P(60\le X\le84)
&=P\left(-\frac{12}{\sigma}\le Z\le\frac{12}{\sigma}\right)\\
&=2\Phi\left(\frac{12}{\sigma}\right)-1\\
&\approx2\Phi(0.997697)-1\\
&\approx0.681574.
\end{aligned}
$$

Therefore, the probability is about $68.16\%$.

Using the usual normal-table approximation $24/\sigma\approx2$ gives $\sigma\approx12$ and a probability of about $68.27\%$.

---

## 4.

![Question 4](./assets/pse-assignment3-q4.png)

Let $D$ be the diameter and $A$ be the area. The radius is $D/2$, so:

$$
A=\pi\left(\frac D2\right)^2=\frac{\pi D^2}{4}.
$$

Since $D$ is uniform on $(a,b)$, its density is $1/(b-a)$ there. Thus:

$$
\begin{aligned}
E(A)
&=\int_a^b\frac{\pi t^2}{4}\cdot\frac1{b-a}\,\mathrm{d}t\\
&=\frac{\pi}{4(b-a)}\left[\frac{t^3}{3}\right]_a^b\\
&=\frac{\pi(b^3-a^3)}{12(b-a)}\\
&=\frac{\pi(a^2+ab+b^2)}{12}.
\end{aligned}
$$

Therefore, the expected area is $\pi(a^2+ab+b^2)/12$.

---

## 5.

![Question 5](./assets/pse-assignment3-q5.png)

Let $U=\Phi(Z)$. For $0<u<1$, use the fact that $\Phi$ is strictly increasing:

$$
\begin{aligned}
P(U\le u)
&=P(\Phi(Z)\le u)\\
&=P(Z\le\Phi^{-1}(u))\\
&=\Phi(\Phi^{-1}(u))\\
&=u.
\end{aligned}
$$

Also, $U$ is between $0$ and $1$. Therefore, $U$ is uniform on $(0,1)$.

Its first and second moments are:

$$
\begin{aligned}
E(U)&=\int_0^1u\,\mathrm{d}u=\frac12,\\
E(U^2)&=\int_0^1u^2\,\mathrm{d}u=\frac13.
\end{aligned}
$$

Therefore:

$$
E(\Phi(Z))=\frac12,
$$

and:

$$
\operatorname{Var}(\Phi(Z))
=\frac13-\left(\frac12\right)^2
=\frac1{12}.
$$

---

## 6.

![Question 6](./assets/pse-assignment3-q6.png)

The standard normal density is:

$$
\phi(x)=\frac1{\sqrt{2\pi}}e^{-x^2/2}.
$$

### (1)

For $Y_1=|X|$, the distribution function is $0$ when $y<0$. For $y\ge0$:

$$
\begin{aligned}
F_{Y_1}(y)
&=P(|X|\le y)\\
&=P(-y\le X\le y)\\
&=\Phi(y)-\Phi(-y)\\
&=2\Phi(y)-1.
\end{aligned}
$$

Differentiate it. For $y>0$, $f_{Y_1}(y)=2\phi(y)$. Therefore:

$$
f_{Y_1}(y)=
\begin{cases}
\sqrt{\dfrac2\pi}\,e^{-y^2/2},&y>0,\\
0,&\text{otherwise}.
\end{cases}
$$

### (2)

For $Y_2=2X^2+1$, the distribution function is $0$ when $y\le1$. For $y>1$:

$$
\begin{aligned}
F_{Y_2}(y)
&=P(2X^2+1\le y)\\
&=P\left(|X|\le\sqrt{\frac{y-1}{2}}\right)\\
&=2\Phi\left(\sqrt{\frac{y-1}{2}}\right)-1.
\end{aligned}
$$

Let $r=\sqrt{(y-1)/2}$. Then $\mathrm{d}r/\mathrm{d}y=1/(4r)$, so:

$$
\begin{aligned}
f_{Y_2}(y)
&=2\phi(r)\cdot\frac1{4r}\\
&=\frac{\phi(r)}{2r}\\
&=\frac{e^{-(y-1)/4}}{2\sqrt{\pi(y-1)}}.
\end{aligned}
$$

Therefore, the density is:

$$
f_{Y_2}(y)=
\begin{cases}
\dfrac{e^{-(y-1)/4}}{2\sqrt{\pi(y-1)}},&y>1,\\
0,&\text{otherwise}.
\end{cases}
$$

---

## 7.

![Question 7](./assets/pse-assignment3-q7.png)

For an exponential random variable with rate $2$:

$$
P(X>t)=e^{-2t},\qquad t\ge0.
$$

First consider $Y_1=e^{-2X}$. For $0<y<1$:

$$
\begin{aligned}
F_{Y_1}(y)
&=P(e^{-2X}\le y)\\
&=P\left(X\ge-\frac12\ln y\right)\\
&=e^{-2(-\frac12\ln y)}\\
&=y.
\end{aligned}
$$

Next consider $Y_2=1-e^{-2X}$. For $0<y<1$:

$$
\begin{aligned}
F_{Y_2}(y)
&=P(1-e^{-2X}\le y)\\
&=P\left(X\le-\frac12\ln(1-y)\right)\\
&=1-e^{-2(-\frac12\ln(1-y))}\\
&=y.
\end{aligned}
$$

Both variables are between $0$ and $1$ with probability $1$. Their distribution functions are therefore:

$$
F_{Y_1}(y)=F_{Y_2}(y)=
\begin{cases}
0,&y\le0,\\
y,&0<y<1,\\
1,&y\ge1.
\end{cases}
$$

Therefore, both $Y_1$ and $Y_2$ follow the uniform distribution on $(0,1)$.

---

## 8.

![Question 8](./assets/pse-assignment3-q8.png)

### (1)

The joint density must integrate to $1$:

$$
\begin{aligned}
1
&=\int_0^\infty\int_0^\infty ke^{-3x-4y}\,\mathrm{d}y\,\mathrm{d}x\\
&=k\left(\int_0^\infty e^{-3x}\,\mathrm{d}x\right)
\left(\int_0^\infty e^{-4y}\,\mathrm{d}y\right)\\
&=k\cdot\frac13\cdot\frac14=\frac{k}{12}.
\end{aligned}
$$

Therefore, $k=12$.

For $x>0$ and $y>0$, the joint distribution function is:

$$
\begin{aligned}
F(x,y)
&=P(X\le x,Y\le y)\\
&=\int_0^x\int_0^y12e^{-3u-4v}\,\mathrm{d}v\,\mathrm{d}u\\
&=(1-e^{-3x})(1-e^{-4y}).
\end{aligned}
$$

If either $x\le0$ or $y\le0$, the probability is $0$. Thus:

$$
F(x,y)=
\begin{cases}
(1-e^{-3x})(1-e^{-4y}),&x>0,\ y>0,\\
0,&\text{otherwise}.
\end{cases}
$$

### (2)

Inside the support, $X+Y\le1$ gives the triangular region $0<x<1$ and $0<y\le1-x$.

So:

$$
\begin{aligned}
P(X+Y\le1)
&=\int_0^1\int_0^{1-x}12e^{-3x-4y}\,\mathrm{d}y\,\mathrm{d}x\\
&=3\int_0^1e^{-3x}\left(1-e^{-4(1-x)}\right)\,\mathrm{d}x\\
&=3\int_0^1e^{-3x}\,\mathrm{d}x
-3e^{-4}\int_0^1e^x\,\mathrm{d}x\\
&=1-e^{-3}-3e^{-4}(e-1)\\
&=1-4e^{-3}+3e^{-4}\\
&\approx0.855799.
\end{aligned}
$$

Therefore, the probability is about $85.58\%$.

---

## 9.

![Question 9](./assets/pse-assignment3-q9.png)

For a fixed $x>0$, the support requires $y>x$. Integrate over $y$:

$$
f_X(x)=\int_x^\infty e^{-y}\,\mathrm{d}y
=e^{-x}.
$$

Therefore:

$$
f_X(x)=
\begin{cases}
e^{-x},&x>0,\\
0,&\text{otherwise}.
\end{cases}
$$

For a fixed $y>0$, the support requires $0<x<y$. Integrate over $x$:

$$
f_Y(y)=\int_0^y e^{-y}\,\mathrm{d}x
=ye^{-y}.
$$

Therefore:

$$
f_Y(y)=
\begin{cases}
ye^{-y},&y>0,\\
0,&\text{otherwise}.
\end{cases}
$$

---

## 10.

![Question 10](./assets/pse-assignment3-q10.png)

Multiply the conditional density by the marginal density to get the joint density:

$$
\begin{aligned}
f_{X,Y}(x,y)
&=f_{X\mid Y}(x\mid y)f_Y(y)\\
&=\frac{3x^2}{y^3}\cdot5y^4\\
&=15x^2y,\qquad 0<x<y<1.
\end{aligned}
$$

The joint density is $0$ outside this region.

For $X>0.5$, we need $1/2<x<y<1$. Therefore:

$$
\begin{aligned}
P(X>0.5)
&=\int_{1/2}^1\int_{1/2}^{y}15x^2y\,\mathrm{d}x\,\mathrm{d}y\\
&=\int_{1/2}^1 5y\left(y^3-\frac18\right)\,\mathrm{d}y\\
&=\int_{1/2}^1\left(5y^4-\frac58y\right)\,\mathrm{d}y\\
&=\left[y^5-\frac5{16}y^2\right]_{1/2}^1\\
&=\frac{47}{64}\\
&=0.734375.
\end{aligned}
$$

Therefore, the probability is about $73.44\%$.
