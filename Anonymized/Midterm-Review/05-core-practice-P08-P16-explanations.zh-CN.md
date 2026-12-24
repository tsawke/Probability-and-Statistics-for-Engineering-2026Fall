# PSE 期中精简练习 P08–P16：中文详细讲解

本文整理 P08–P16 的题意、关键概念、推导与答案，依据精简练习题及本次复习中的讲解编写。部分小问根据课件增加或改编，题目来源见各节；涉及不同场景的小问分别处理。

原题与参考解答见 [精简练习题中文版](03-core-practice.zh-CN.md)；期中范围为 Chapter 1、2 全章以及 Chapter 3 印刷第 58 页（含）之前。

## P08：泊松过程中的等待时间和到达次数

**题目来源：**Assignment 2 第 7–8 题及 Chapter 2 课件，经过改编与扩展。

任务按照速率为每小时 3 个的泊松过程（Poisson process）到达。令 $T$ 为从现在到第一个任务到达的等待时间，单位是小时；令 $N(1)$ 为未来一小时内到达的任务数。题目要求求等待时间、到达数量，以及把时间分段后第一次有到达的区间编号。

这里的速率 $\lambda=3$ 表示平均每小时到达 3 个任务。在任意长度为 $t$ 小时的区间内，到达次数服从 $\operatorname{Poisson}(\lambda t)$；不重叠区间的到达次数相互独立。

### 1. 等待时间的期望与 5 分钟内到达的概率

泊松过程中，等到首次到达的时间服从指数分布（exponential distribution）：

$$
T\sim\operatorname{Exp}(3),\qquad E[T]=\frac1{3}\text{ 小时}=\boxed{20\text{ 分钟}}.
$$

直观地说，长期平均每小时到达 3 次，对应的平均间隔为 $60/3=20$ 分钟。这是平均等待时间，单次实际等待时间可以比 20 分钟长，也可以更短。

由于 $T$ 以小时计，$1/12$ 小时正好是 5 分钟。指数分布的累积分布函数（cumulative distribution function，CDF）为 $P(T\le t)=1-e^{-\lambda t}$，所以：

$$
P(T\le 1/12)=1-e^{-3(1/12)}=\boxed{1-e^{-1/4}\approx0.2212}.
$$

也可以从反面理解：5 分钟内至少有一个任务到达的概率，等于 1 减去这 5 分钟内没有任务到达的概率 $e^{-1/4}$。

### 2. 一小时内至少到达两个任务

一小时内的平均到达数为 $\lambda t=3\cdot1=3$，因此 $N(1)\sim\operatorname{Poisson}(3)$。至少两个的补集是零个或一个：

$$
\begin{aligned}
P(N(1)\ge2)&=1-P(N(1)=0)-P(N(1)=1)\\
&=1-e^{-3}-3e^{-3}\\
&=\boxed{1-4e^{-3}\approx0.8009}.
\end{aligned}
$$

这里用的是泊松概率公式 $P(N(1)=k)=e^{-3}3^k/k!$。参数 3 是该一小时区间内的平均到达数；$k$ 是所问的实际到达个数。

### 3. 第一个有到达的五分钟区间

把时间分成连续的五分钟区间，令 $K$ 为第一次有任务到达的区间编号，从 1 开始。把“某一段至少到达一个任务”视为成功，则每段成功概率为：

$$
p=1-e^{-1/4},\qquad 1-p=e^{-1/4}.
$$

泊松过程在不重叠区间内的到达次数独立，所以各段是否成功也相互独立，且每段成功概率相同。故 $K$ 服从取值从 1 开始的几何分布（geometric distribution）：

$$
\boxed{K\sim\operatorname{Geom}(1-e^{-1/4})}.
$$

事件 $K=k$ 表示前 $k-1$ 段均无到达，第 $k$ 段至少有一个到达。其概率质量函数（probability mass function，PMF）是：

$$
\boxed{P(K=k)=e^{-(k-1)/4}(1-e^{-1/4}),\qquad k=1,2,\ldots.}
$$

例如 $K=3$ 表示前 10 分钟无任务、第 10–15 分钟至少有一个任务；概率为 $e^{-1/2}(1-e^{-1/4})\approx0.1342$。一段中即使到达多个任务，也只算作这一段成功。

## P09：用尾部概率反推正态分布的标准差

**题目来源：**Assignment 3 第 3 题，整理题增加了显式求标准差的小问。

考试成绩 $X\sim N(72,\sigma^2)$，其中 $\sigma>0$，并且 $P(X>96)=0.023$。求 $\sigma$ 及 $P(60<X<84)$。

标准正态随机变量 $Z\sim N(0,1)$ 的累积分布函数记为 $\Phi(z)=P(Z\le z)$；$\Phi^{-1}(u)$ 则给出满足 $\Phi(z)=u$ 的分位数 $z$。

### 1. 由右尾概率求标准差

先把“超过 96”的右尾概率变成左侧累计概率：

$$
P(X\le96)=1-0.023=0.977.
$$

由于 $Z=(X-72)/\sigma\sim N(0,1)$：

$$
\Phi\left(\frac{96-72}{\sigma}\right)=0.977,
\qquad
\frac{24}{\sigma}=\Phi^{-1}(0.977).
$$

因此：

$$
\boxed{\sigma=\frac{24}{\Phi^{-1}(0.977)}\approx12.0277}.
$$

直观上，96 比平均分 72 高 24 分；在标准正态分布中，左侧累计概率为 0.977 的位置大约是 $z=1.995$，因此这 24 分约为两个标准差，$\sigma$ 约为 12。

### 2. 求 60 到 84 分之间的概率

两个边界都要减均值并除以标准差：

$$
\begin{aligned}
P(60<X<84)
&=P\left(-\frac{12}{\sigma}<Z<\frac{12}{\sigma}\right)\\
&=\Phi\left(\frac{12}{\sigma}\right)-\Phi\left(-\frac{12}{\sigma}\right)\\
&=\boxed{2\Phi\left(\frac{12}{\sigma}\right)-1\approx0.681574}.
\end{aligned}
$$

最后一步利用标准正态分布的对称性 $\Phi(-z)=1-\Phi(z)$。以上数值把题目给出的 0.023 视为精确值；若查表把 $\Phi^{-1}(0.977)$ 近似为 2，则会得到 $\sigma\approx12$、概率约 0.6827。

## P10：随机变量变换与逆累积分布函数抽样

**题目来源：**Assignment 3 第 5–6 题及 Chapter 2 课件；逆累积分布函数抽样为课件补充内容。

设 $Z\sim N(0,1)$，其累积分布函数（cumulative distribution function，CDF）为 $\Phi$，概率密度函数（probability density function，PDF）为 $\phi(z)=e^{-z^2/2}/\sqrt{2\pi}$。定义：

$$
Y_1=|Z|,\qquad Y_2=2Z^2+1,\qquad U=\Phi(Z).
$$

前两问可用 CDF 方法：从 $F_Y(y)=P(Y\le y)$ 出发，将关于 $Y$ 的不等式改写成关于 $Z$ 的不等式，得到 CDF 后再求导得到密度。

### 1. $Y_1=|Z|$

绝对值不小于 0，故 $F_{Y_1}(y)=0$（$y<0$）。当 $y\ge0$ 时：

$$
\begin{aligned}
F_{Y_1}(y)&=P(|Z|\le y)=P(-y\le Z\le y)\\
&=\Phi(y)-\Phi(-y)=2\Phi(y)-1.
\end{aligned}
$$

因此：

$$
\boxed{F_{Y_1}(y)=\begin{cases}0,&y<0,\\2\Phi(y)-1,&y\ge0,\end{cases}
\quad f_{Y_1}(y)=\begin{cases}2\phi(y),&y>0,\\0,&y<0.\end{cases}}
$$

密度前的 2 来自两个分支：例如 $|Z|$ 在 2 附近，可能由 $Z$ 在 2 附近或 $Z$ 在 $-2$ 附近产生，而标准正态密度在这两个位置相同。单独边界点的密度值可任意指定，不改变概率。

### 2. $Y_2=2Z^2+1$

由于 $Z^2\ge0$，$Y_2\ge1$，故 $F_{Y_2}(y)=0$（$y<1$）。当 $y\ge1$ 时：

$$
\begin{aligned}
F_{Y_2}(y)&=P(2Z^2+1\le y)\\
&=P\left(-\sqrt{\frac{y-1}{2}}\le Z\le\sqrt{\frac{y-1}{2}}\right)\\
&=\boxed{2\Phi\left(\sqrt{\frac{y-1}{2}}\right)-1}.
\end{aligned}
$$

在 $y>1$ 处对 CDF 使用链式法则求导。令 $r=\sqrt{(y-1)/2}$，则 $dr/dy=1/(4r)$：

$$
f_{Y_2}(y)=2\phi(r)\frac1{4r}
=\boxed{\frac{\phi\left(\sqrt{(y-1)/2}\right)}{2\sqrt{(y-1)/2}}},\qquad y>1.
$$

等价写法是 $f_{Y_2}(y)=e^{-(y-1)/4}/(2\sqrt\pi\sqrt{y-1})$（$y>1$）；$y<1$ 时密度为 0。

### 3. $U=\Phi(Z)$

对 $0<u<1$，$\Phi$ 严格递增，所以：

$$
P(U\le u)=P(\Phi(Z)\le u)=P(Z\le\Phi^{-1}(u))=u.
$$

这正是 $(0,1)$ 上均匀分布的 CDF，因此：

$$
\boxed{U\sim U(0,1),\qquad E[U]=\frac12,\qquad\operatorname{Var}(U)=\frac1{12}.}
$$

这一结论是概率积分变换（probability integral transform）：连续随机变量代入它自己的 CDF 后，得到 $(0,1)$ 上的均匀变量。

### 4. 从均匀变量生成目标分布

若 $V\sim U(0,1)$，目标 CDF $F$ 连续且在其支撑区间上严格递增，令：

$$
\boxed{W=F^{-1}(V)}.
$$

检验它的 CDF：

$$
P(W\le x)=P(F^{-1}(V)\le x)=P(V\le F(x))=F(x).
$$

所以 $W$ 有目标分布。这个方法叫逆 CDF 抽样（inverse CDF sampling）。例如指数分布 $F(x)=1-e^{-\lambda x}$（$x\ge0$）的反函数为 $F^{-1}(u)=-\ln(1-u)/\lambda$，故 $W=-\ln(1-V)/\lambda$ 服从速率为 $\lambda$ 的指数分布。

## P11：联合密度、边缘密度与条件期望

**题目与来源。** 本题以 Assignment 3 第 10 题为基础，额外增加了联合累积分布和期望相关的小问。已知随机变量 $Y$ 的边缘概率密度函数（marginal probability density function，边缘 PDF）和给定 $Y=y$ 时 $X$ 的条件概率密度函数（conditional probability density function，条件 PDF）为：

$$
f_Y(y)=5y^4\quad(0<y<1),\qquad f_{X\mid Y}(x\mid y)=\frac{3x^2}{y^3}\quad(0<x<y<1).
$$

在各自给定的范围外，相应密度为零。题目要求联合密度、$X$ 的边缘密度、两个概率和两个期望。

### 先看取值范围

$0<x<y<1$ 是联合支撑集（support），即联合密度非零的区域。固定 $y$ 时，$x$ 从 $0$ 到 $y$；固定 $x$ 时，$y$ 从 $x$ 到 $1$。例如给定 $Y=0.6$，则对应的 $X$ 只能在 $(0,0.6)$ 中取值。这一点决定后面所有积分的上下限。

### (a) 联合密度和 $X$ 的边缘密度

由条件密度的定义，在 $f_Y(y)>0$ 时，$f_{X\mid Y}(x\mid y)=f_{X,Y}(x,y)/f_Y(y)$。因此将条件密度乘以 $Y$ 的边缘密度：

$$
f_{X,Y}(x,y)=f_{X\mid Y}(x\mid y)f_Y(y)=\frac{3x^2}{y^3}\cdot5y^4=15x^2y,\qquad 0<x<y<1.
$$

该范围之外联合密度为零。要得到 $X$ 的边缘密度，就将联合密度对 $y$ 积分掉。由于固定 $x$ 时有 $x<y<1$，所以：

$$
f_X(x)=\int_x^1 15x^2y\,dy=15x^2\left[\frac{y^2}{2}\right]_x^1=\boxed{\frac{15}{2}x^2(1-x^2)},\qquad 0<x<1.
$$

在 $(0,1)$ 之外，$f_X(x)=0$。积分下限是 $x$，因为支撑集要求 $y>x$。

### (b) 两个概率

第一问只涉及 $X$，因此直接用边缘密度：

$$
\begin{aligned}
P(X>1/2)&=\int_{1/2}^1\frac{15}{2}x^2(1-x^2)\,dx\\
&=\frac{15}{2}\left[\frac{x^3}{3}-\frac{x^5}{5}\right]_{1/2}^1=\boxed{\frac{47}{64}}\approx0.7344.
\end{aligned}
$$

第二个事件同时要求 $X\leq1/2$ 和 $Y\leq3/4$，还必须满足原来的 $0<x<y<1$。按 $y$ 分两段：当 $0<y\leq1/2$ 时，$0<x<y$；当 $1/2<y\leq3/4$ 时，$0<x<1/2$。因此：

$$
\begin{aligned}
P(X\leq1/2,Y\leq3/4)
&=\int_0^{1/2}\int_0^y15x^2y\,dx\,dy+\int_{1/2}^{3/4}\int_0^{1/2}15x^2y\,dx\,dy\\
&=\int_0^{1/2}5y^4\,dy+\int_{1/2}^{3/4}\frac58y\,dy\\
&=\frac1{32}+\frac{25}{256}=\boxed{\frac{33}{256}}.
\end{aligned}
$$

对连续联合密度模型，区域边界上的概率为零，因此这些积分使用严格或非严格不等号不会改变结果。

### (c) 条件期望与全期望

给定 $Y=y$ 后，对 $X$ 的条件密度求期望。由于固定 $y$ 时 $0<x<y$，有：

$$
\begin{aligned}
E[X\mid Y=y]&=\int_0^y x\,f_{X\mid Y}(x\mid y)\,dx\\
&=\frac3{y^3}\int_0^yx^3\,dx=\boxed{\frac{3y}{4}},\qquad0<y<1.
\end{aligned}
$$

例如，给定 $Y=0.8$ 时，$X$ 的条件平均值是 $3(0.8)/4=0.6$。若 $Y$ 仍是随机变量，则 $E[X\mid Y]=3Y/4$。由全期望公式（law of total expectation）：

$$
E[X]=E[E[X\mid Y]]=E\left[\frac{3Y}{4}\right]=\frac34E[Y].
$$

再根据 $Y$ 的边缘密度求 $E[Y]$：

$$
E[Y]=\int_0^1y\cdot5y^4\,dy=5\left[\frac{y^6}{6}\right]_0^1=\frac56,\qquad \boxed{E[X]=\frac34\cdot\frac56=\frac58}.
$$

**本题方法。** 条件密度乘以边缘密度得到联合密度；对不关心的变量积分得到边缘密度；先确定支撑集再写积分上下限；最后可用 $E[X]=E[E[X\mid Y]]$ 求总体平均。

## P12：协方差、不相关与线性预测

**题目与来源。** (a)、(b) 基于 Assignment 4 的第 4 题和第 2 题，(c) 是依据 Chapter 3 课件补充的最优仿射预测。三小问是三个独立场景，不要把一个场景的分布带入另一个场景。

### (a) 协方差为零是否意味着独立？

给定 $f_{X,Y}(x,y)=1$，范围为 $|y|<x<1$；其余位置密度为零。可以将支撑集写成：

$$
0<x<1,\qquad -x<y<x.
$$

协方差公式为 $\operatorname{Cov}(X,Y)=E[XY]-E[X]E[Y]$。对每个固定的 $x$，$y$ 的取值区间关于 $0$ 对称，而 $y$ 与 $xy$ 分别是关于 $y$ 的奇函数，因此：

$$
E[Y]=\int_0^1\int_{-x}^x y\,dy\,dx=0,\qquad E[XY]=\int_0^1\int_{-x}^x xy\,dy\,dx=0.
$$

于是：

$$
\boxed{\operatorname{Cov}(X,Y)=0},\qquad \boxed{\rho_{XY}=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}=0}.
$$

两个标准差均为正；例如可算得 $\operatorname{Var}(X)=1/18$、$\operatorname{Var}(Y)=1/6$。然而 $X$ 和 $Y$ 不独立：若 $X<1/4$，支撑集要求 $|Y|<X<1/4$，所以事件 $X<1/4$ 与 $|Y|>1/2$ 不可能同时发生。两个事件各自都有正概率；若独立，它们的交集概率应是两个正概率的乘积，与实际交集概率为零矛盾。

因此，本题中 $X,Y$ 不相关但不独立。相关系数为零只说明没有线性相关；支撑集限制体现了它们之间仍存在依赖。

### (b) 独立泊松变量的线性组合

在另一个场景中，$X,Y$ 独立且都服从参数为 $\lambda>0$ 的泊松分布。令 $U=2X+Y$、$V=2X-Y$。泊松分布的方差是参数本身，所以 $\operatorname{Var}(X)=\operatorname{Var}(Y)=\lambda$；独立性给出 $\operatorname{Cov}(X,Y)=0$。

根据方差的缩放与加法公式：

$$
\operatorname{Var}(U)=4\operatorname{Var}(X)+\operatorname{Var}(Y)=\boxed{5\lambda},\qquad \operatorname{Var}(V)=4\operatorname{Var}(X)+\operatorname{Var}(Y)=\boxed{5\lambda}.
$$

利用协方差的双线性，以及 $\operatorname{Cov}(X,X)=\operatorname{Var}(X)$：

$$
\begin{aligned}
\operatorname{Cov}(U,V)&=\operatorname{Cov}(2X+Y,2X-Y)\\
&=4\operatorname{Var}(X)-2\operatorname{Cov}(X,Y)+2\operatorname{Cov}(Y,X)-\operatorname{Var}(Y)\\
&=4\lambda-\lambda=\boxed{3\lambda}.
\end{aligned}
$$

于是相关系数为：

$$
\boxed{\rho_{UV}=\frac{3\lambda}{\sqrt{5\lambda}\sqrt{5\lambda}}=\frac35}.
$$

尽管 $X$ 和 $Y$ 相互独立，$U$ 和 $V$ 都由相同的两个变量构成，二者的协方差需要单独计算。

### (c) 最优仿射预测与最小均方误差

第三个场景中，我们希望用 $a+bX$ 预测 $Y$。因为它由 $X$ 的倍数加常数构成，所以称为仿射预测（affine prediction）。预测误差为 $Y-a-bX$；我们选择 $a,b$ 使均方误差（mean squared error，MSE）$E[(Y-a-bX)^2]$ 尽量小。有限二阶矩及正方差保证下面的计算有意义且分母非零。

令 $\mu_X=E[X]$、$\mu_Y=E[Y]$，将误差拆成中心化部分与常数部分：

$$
Y-a-bX=(Y-\mu_Y)-b(X-\mu_X)+(\mu_Y-a-b\mu_X).
$$

前两项的期望为零，因此平方后取期望，得到：

$$
E[(Y-a-bX)^2]=(\mu_Y-a-b\mu_X)^2+\operatorname{Var}(Y)-2b\operatorname{Cov}(X,Y)+b^2\operatorname{Var}(X).
$$

对于固定的 $b$，令第一项为零便得到最优截距 $a=\mu_Y-b\mu_X$。接着对剩余关于 $b$ 的二次式配方：

$$
\operatorname{Var}(Y)-2b\operatorname{Cov}(X,Y)+b^2\operatorname{Var}(X)
=\operatorname{Var}(X)\left(b-\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(X)}\right)^2+\operatorname{Var}(Y)-\frac{\operatorname{Cov}(X,Y)^2}{\operatorname{Var}(X)}.
$$

因为 $\operatorname{Var}(X)>0$，平方项在 $b=\operatorname{Cov}(X,Y)/\operatorname{Var}(X)$ 时达到零。所以：

$$
\boxed{b^*=\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(X)}},\qquad \boxed{a^*=E[Y]-b^*E[X]}.
$$

最优预测可以写成：

$$
\boxed{\widehat Y=E[Y]+\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(X)}(X-E[X])}.
$$

从 $Y$ 的均值出发，利用 $X$ 偏离自身均值的程度调整预测。记 $\rho=\operatorname{Cov}(X,Y)/(\sigma_X\sigma_Y)$，则 $\operatorname{Cov}(X,Y)^2/\operatorname{Var}(X)=\rho^2\operatorname{Var}(Y)$，最小均方误差为：

$$
\boxed{\min_{a,b}E[(Y-a-bX)^2]=\operatorname{Var}(Y)(1-\rho^2)}.
$$

当 $\rho=0$ 时，最优斜率为零，最佳仿射预测就是 $E[Y]$；当 $|\rho|=1$ 时，最小均方误差为零。

## P13：库存利润、全期望与递归

**题目与来源。** (a)、(b) 基于 Assignment 4 第 6 题，题目明确假设额外购进的商品每件利润为 500 元；(c) 是依据 Chapter 3 例 3.11 改编的独立场景。周库存 $X$、需求 $Y$ 独立，且各自服从 $U(10,20)$。每件从原库存售出的商品盈利 1000 元；若需求超过库存，需要补购以满足全部需求，每件补购商品盈利 500 元。未售出的原库存不贡献利润。

### (a) 写利润并求条件期望

若 $Y\leq X$，卖出 $Y$ 件原库存商品，利润为 $1000Y$；若 $Y>X$，先卖出 $X$ 件原库存，再卖出 $Y-X$ 件补购商品。因此：

$$
\boxed{Z=\begin{cases}1000Y,&Y\leq X,\\1000X+500(Y-X),&Y>X.\end{cases}}
$$

求 $E[Z\mid X=x]$ 时先固定库存 $x$，再根据不同需求 $y$ 计算利润并取平均。由于库存与需求独立，给定 $X=x$ 后，$Y$ 仍服从 $U(10,20)$，条件密度为 $1/10$。利润在 $y=x$ 处改变表达式，所以：

$$
\begin{aligned}
E[Z\mid X=x]&=\int_{10}^{x}1000y\cdot\frac1{10}\,dy+\int_x^{20}[1000x+500(y-x)]\cdot\frac1{10}\,dy\\
&=50(x^2-100)+50x(20-x)+25(400-x^2)\\
&=\boxed{5000+1000x-25x^2},\qquad10\leq x\leq20.
\end{aligned}
$$

例如，若库存为 10，条件平均利润为 12500 元；若库存为 20，平均需求 15 件都来自原库存，条件平均利润为 15000 元。积分采用 $Y$ 的密度是因为我们先固定 $X$，然后对随机需求取平均。

### (b) 用全期望公式求总体利润

全期望公式给出 $E[Z]=E[E[Z\mid X]]$。根据上一问：

$$
E[Z]=5000+1000E[X]-25E[X^2].
$$

对于 $X\sim U(10,20)$，$E[X]=15$，且：

$$
E[X^2]=\int_{10}^{20}x^2\frac1{10}\,dx=\frac{700}{3}.
$$

因此：

$$
\boxed{E[Z]=5000+1000(15)-25\left(\frac{700}{3}\right)=\frac{42500}{3}\text{ 元}\approx14166.67\text{ 元}}.
$$

### (c) 矿工的递归期望

另一个场景中，矿工等概率选择三扇门：第一扇在 3 小时后通向安全处；第二、三扇分别在 5、7 小时后返回起点。每次返回后，矿工独立地重复相同的选择规则。

令 $m$ 为从起点开始到达安全处的期望时间。按第一次选择分类：选择第一扇耗时 $3$；选择第二扇耗时 $5$ 后回到起点，剩余期望时间再次是 $m$；第三扇同理是 $7+m$。三种情况等概率，所以：

$$
m=\frac13(3)+\frac13(5+m)+\frac13(7+m).
$$

整理得 $3m=15+2m$，因此：

$$
\boxed{m=15\text{ 小时}}.
$$

递归中重新出现 $m$，是因为返回后未来过程与最初相同。先把每条路径已经花费的时间写出来，再加上对应的剩余期望，可以避免漏算返程时间。

## P14：独立随机变量的和

本题有三个独立场景，分别考查连续变量之和的卷积、独立正态变量之和，以及独立泊松变量之和。

### (a) 两个均匀变量之和：卷积与积分区间

**题意。** 设 $X,Y$ 相互独立，且均服从 $U(0,1)$。令 $S=X+Y$，求 $S$ 的密度及 $P(S\leq 1/2)$。

两个变量的密度均为

$$
f_X(x)=f_Y(x)=\begin{cases}1,&0<x<1,\\0,&\text{其他情况}.\end{cases}
$$

由于 $X,Y$ 独立，它们的和的密度可以通过**卷积**（convolution）计算：

$$
f_S(s)=\int_{-\infty}^{\infty}f_X(x)f_Y(s-x)\,dx.
$$

这里的想法是：如果总和是 $s$，当第一个变量取值为 $x$ 时，第二个变量对应取值为 $s-x$。我们对所有可能的 $x$ 累加贡献。

被积函数不为零，需要同时满足 $0<x<1$ 和 $0<s-x<1$。第二个条件也可以写成 $s-1<x<s$。因此真正的积分范围是两个区间的交集：

$$
\max(0,s-1)<x<\min(1,s).
$$

每个有效位置上 $f_X(x)f_Y(s-x)=1$，所以卷积积分就是这个交集的长度。将 $s$ 分段：

当 $0<s<1$，交集为 $(0,s)$，因此 $f_S(s)=\int_0^s1\,dx=s$。当 $1\leq s<2$，交集为 $(s-1,1)$，因此 $f_S(s)=\int_{s-1}^1 1\,dx=2-s$。$S$ 不会落在 $[0,2]$ 之外。

$$
\boxed{f_S(s)=\begin{cases}s,&0<s<1,\\2-s,&1\leq s<2,\\0,&\text{其他情况}.\end{cases}}
$$

现在对 $0$ 到 $1/2$ 积分，注意这个区间对应密度的第一段：

$$
P\left(S\leq\frac12\right)=\int_0^{1/2}s\,ds=\left[\frac{s^2}{2}\right]_0^{1/2}=\boxed{\frac18}.
$$

### (b) 三个独立正态维修时间之和

**题意。** 独立的正态变量 $T_1,T_2,T_3$ 的均值分别为 $45,50,75$ 分钟，方差分别为 $10,12,14$ 平方分钟。求 $R=T_1+T_2+T_3$ 的分布及 $P(R\leq180)$。

独立正态变量的和仍然**精确地**服从正态分布；均值相加，独立变量的方差也相加：

$$
E[R]=45+50+75=170,\qquad \operatorname{Var}(R)=10+12+14=36.
$$

正态分布记号的第二个参数是方差，所以 $R\sim N(170,36)$，标准差则是 $\sqrt{36}=6$。设 $Z=(R-170)/6\sim N(0,1)$，并令 $\Phi(z)=P(Z\leq z)$ 为标准正态累积分布函数（cumulative distribution function，CDF），则

$$
P(R\leq180)=\Phi\left(\frac{180-170}{6}\right)=\Phi\left(\frac53\right)\approx\boxed{0.95221}.
$$

这个正态分布结果来自正态变量的性质，不需要通过中心极限定理近似。

### (c) 两个独立泊松变量之和

**题意。** 设 $A\sim\operatorname{Poisson}(\lambda_1)$、$B\sim\operatorname{Poisson}(\lambda_2)$，且 $A,B$ 相互独立，求 $A+B$ 的分布。

独立泊松变量之和仍是泊松变量，参数相加：

$$
\boxed{A+B\sim\operatorname{Poisson}(\lambda_1+\lambda_2)}.
$$

可以用离散卷积验证。若 $k=0,1,2,\ldots$，那么总数为 $k$ 时，$A$ 可能取 $0,1,\ldots,k$，剩下的 $k-i$ 由 $B$ 提供。独立性允许将联合概率拆成乘积：

$$
\begin{aligned}
P(A+B=k)&=\sum_{i=0}^kP(A=i)P(B=k-i)\\
&=e^{-(\lambda_1+\lambda_2)}\sum_{i=0}^k\frac{\lambda_1^i}{i!}\frac{\lambda_2^{k-i}}{(k-i)!}\\
&=\frac{e^{-(\lambda_1+\lambda_2)}}{k!}\sum_{i=0}^k\binom{k}{i}\lambda_1^i\lambda_2^{k-i}\\
&=\frac{e^{-(\lambda_1+\lambda_2)}(\lambda_1+\lambda_2)^k}{k!}.
\end{aligned}
$$

最后一步使用二项式定理，所得恰好是参数 $\lambda_1+\lambda_2$ 的泊松概率公式。

## P15：用中心极限定理近似总寿命

**题意。** 40 个灯泡依次使用，寿命 $T_1,\ldots,T_{40}$ 相互独立，每个都服从均值为 25 天的指数分布。令总使用时间 $S=T_1+\cdots+T_{40}$，用中心极限定理近似 $P(S>900)$。

对于速率参数为 $\lambda$ 的指数分布，有 $E[T_i]=1/\lambda$、$\operatorname{Var}(T_i)=1/\lambda^2$。本题均值为 25 天，因此 $\lambda=1/25$（每天），且

$$
E[T_i]=25,\qquad \operatorname{Var}(T_i)=25^2=625,\qquad \operatorname{SD}(T_i)=25.
$$

这里 $\operatorname{SD}$ 是 standard deviation（标准差）。40 个寿命之和的均值是 $40\times25=1000$ 天；由独立性，方差是 $40\times625$，标准差是 $25\sqrt{40}$ 天。

由于 $T_i$ 独立同分布，且均值和方差有限，中心极限定理（central limit theorem，CLT）允许用正态分布近似这个和：

$$
S\approx N(1000,40\cdot625).
$$

因此

$$
\begin{aligned}
P(S>900)&\approx P\left(Z>\frac{900-1000}{25\sqrt{40}}\right)\\
&=P\left(Z>-\frac4{\sqrt{40}}\right)\\
&=\Phi\left(\frac4{\sqrt{40}}\right)\\
&\approx\boxed{0.73646}.
\end{aligned}
$$

第三行利用标准正态分布关于 0 的对称性。这里是正态**近似**，因为单个寿命是指数分布。总寿命 $S$ 本身是连续变量，所以这里不需要对 900 加减 $0.5$；连续性修正用于以连续分布近似离散计数。

## P16：用概率要求反推容量

**题意。** 酒店有 500 个房间，每个房间独立地以概率 $0.8$ 入住；每个入住房间使用 2 千瓦（kilowatt，kW）空调。令 $N$ 为入住房间数，如果容量 $C=2k$ 千瓦，则最多能供应 $k$ 个房间。要求供电充足的概率至少为 $0.99$。

每个房间可以视为一次伯努利试验：入住为成功，概率 $p=0.8$。因为有 500 次独立试验，所以

$$
N\sim\operatorname{Bin}(500,0.8),\qquad \mu=np=400,\qquad \sigma=\sqrt{np(1-p)}=\sqrt{80}.
$$

容量为 $2k$ 千瓦时，供电充足恰好对应 $N\leq k$。因此问题是找到最小的整数 $k$，使得

$$
P(N\leq k)\geq0.99.
$$

### (a) 正态近似和连续性修正

这里 $np=400$、$n(1-p)=100$，都满足课件中的经验条件。用均值 $400$、方差 $80$ 的正态分布近似二项分布。

$N$ 只能取整数。事件 $N\leq k$ 包含整数 $k$，因此连续性修正把正态曲线的上界放在 $k+0.5$：

$$
P(N\leq k)\approx\Phi\left(\frac{k+0.5-400}{\sqrt{80}}\right).
$$

令近似概率至少为 $0.99$。题目给出 $\Phi^{-1}(0.99)\approx2.32635$，因为 $\Phi$ 单调递增：

$$
\begin{aligned}
\frac{k+0.5-400}{\sqrt{80}}&\geq2.32635,\\
k&\geq400+2.32635\sqrt{80}-0.5\\
&\approx420.31.
\end{aligned}
$$

$k$ 必须是整数，因此向上取整得到 $k_{\text{近似}}=421$。每个房间对应 2 千瓦，所以

$$
\boxed{C_{\text{近似}}=2(421)=842\text{ kW}}.
$$

### (b) 用精确二项概率比较

题目提供的两个精确累积概率为

$$
P(N\leq419)=0.98702578<0.99,\qquad P(N\leq420)=0.99049358\geq0.99.
$$

累积概率随着 $k$ 增大而不减，所以满足要求的精确最小整数是 $k_{\text{精确}}=420$。对应容量为

$$
\boxed{C_{\text{精确}}=2(420)=840\text{ kW}}.
$$

正态近似给出 842 千瓦，精确二项计算给出 840 千瓦；相差 2 千瓦，反映了近似误差。近似值可用于估计，题目给出了精确概率时则应以精确比较判断最小容量。
