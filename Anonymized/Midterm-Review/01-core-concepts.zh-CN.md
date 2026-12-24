# PSE 期中：精简核心知识点

STA219 工程概率统计（Probability and Statistics for Engineering，PSE），2026 年秋季学期。语言：zh-CN。更新日期：2026 年 10 月 27 日。

**范围：** 第一、二章全部内容，以及第三章至讲义标注的 Page 58，包含该页（文档第 66 页）。范围包括中心极限定理（Central Limit Theorem，CLT）、二项分布的正态近似与连续性修正。最大值/最小值分布的详细推导、后续的多元正态分布部分及第四章超出截止范围。

**用法：** 连同使用条件记忆公式，再用于对应作业。考试闭卷，不提供公式表；会提供必要的标准正态分布概率值。本文中正态分布的两个参数为均值与**方差**，指数分布和 Gamma 分布均使用**速率参数**。

## 1. 事件与概率运算法则

事件 $A$ 是样本空间 $\Omega$ 的子集。$A\cup B$ 表示至少一个事件发生，$A\cap B$ 表示两者都发生，$A^c$ 表示补事件，$A\setminus B=A\cap B^c$ 表示 $A$ 发生而 $B$ 不发生。

$$
(A\cup B)^c=A^c\cap B^c,\qquad (A\cap B)^c=A^c\cup B^c.
$$

概率公理：非负性、样本空间的概率为 1，以及两两互斥事件的可列可加性。常用推论：

$$
\begin{gathered}
P(\Omega)=1,\quad P(\varnothing)=0,\quad 0\le P(A)\le1,\quad P(A^c)=1-P(A),\\
A\subseteq B\ \Longrightarrow\ P(A)\le P(B),\\
P(A\cup B)=P(A)+P(B)-P(A\cap B),\\
P(A\setminus B)=P(A)-P(A\cap B).
\end{gathered}
$$

容斥原理依次对单个事件、两两交集、三重交集等交替加减：

$$
P\!\left(\bigcup_{i=1}^n A_i\right)=\sum_{k=1}^n(-1)^{k+1}\!\sum_{1\le i_1<\cdots<i_k\le n}P(A_{i_1}\cap\cdots\cap A_{i_k}).
$$

**先翻译事件：** 都不发生对应 $(A\cup B)^c$；恰好一个发生对应 $(A\cap B^c)\cup(A^c\cap B)$。概率为零的事件仍可能包含样本点。

**对应练习：** A1-Q1、A1-Q2。

## 2. 计数与几何概型

从 $n$ 个不同对象中选取 $k$ 次，取整数 $n\ge1$、$k\ge0$；无放回时还要求 $k\le n$：

| 抽样方式 | 考虑顺序 | 不考虑顺序 |
| --- | --- | --- |
| 无放回 | $n!/(n-k)!$ | $\binom nk=n!/[k!(n-k)!]$ |
| 有放回 | $n^k$ | $\binom{n+k-1}{k}$ |

右下角公式计算多重集合的数量。等可能的有序抽样通常**不会**产生等可能的无序多重集合。分步选择使用乘法原理；互斥的分类使用加法原理。

对等可能的有限样本点和均匀几何模型，分别使用下列比值：

$$
P(A)=\frac{\#A}{\#\Omega},\qquad P(A)=\frac{|A|}{|\Omega|}.
$$

几何概型中，先明确均匀选取的对象，画可行区域，再与目标事件求交。选鞋配对问题可分为：选择完整鞋对、选择其余不同尺码的鞋对、选择左鞋或右鞋。配对问题与生日问题可考虑容斥原理或对立事件。

**对应练习：** A1-Q3 至 A1-Q6。

## 3. 条件概率与贝叶斯公式

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)},\quad P(B)>0;\qquad P(A\cap B)=P(A\mid B)P(B).
$$

$$
P\!\left(\bigcap_{i=1}^n A_i\right)=P(A_1)\prod_{i=2}^n P\!\left(A_i\mid\bigcap_{j<i}A_j\right).
$$

连乘公式要求相应条件事件的概率为正。若 $B_1,\ldots,B_m$ 构成样本空间的划分，则全概率公式与贝叶斯公式为：

$$
P(A)=\sum_i P(A\mid B_i)P(B_i),\qquad P(B_j\mid A)=\frac{P(A\mid B_j)P(B_j)}{\sum_i P(A\mid B_i)P(B_i)}.
$$

对概率为正的划分事件使用条件概率；贝叶斯公式的分母必须为正。$P(B_j)$ 是先验概率，$P(A\mid B_j)$ 是似然，$P(B_j\mid A)$ 是后验概率。两孩问题和三门问题中，应先明确观察结果如何产生，再确定条件事件。

**对应练习：** A1-Q2(3)、A1-Q7、A1-Q8。

## 4. 独立性与系统可靠性

$$
A\perp B\ \Longleftrightarrow\ P(A\cap B)=P(A)P(B).
$$

条件事件概率为正时，独立性给出 $P(A\mid B)=P(A)$。对相应事件取补仍保持独立。两个概率均为正的互斥事件不独立。相互独立要求**每个**至少含两个事件的子集都满足乘积分解；仅有两两独立更弱。

在 $P(C)>0$ 时，给定 $C$ 的条件独立性表示：

$$
P(A\cap B\mid C)=P(A\mid C)P(B\mid C).
$$

一般情况下，独立与条件独立不能互相推出。朴素贝叶斯假设给定类别后，各特征的似然可以相乘分解。

若各元件独立，正常工作的概率为 $p_i$：

$$
R_{\mathrm{series}}=\prod_i p_i,\qquad R_{\mathrm{parallel}}=1-\prod_i(1-p_i).
$$

桥式或含共享元件的网络，可按某个元件是否正常工作分类，再使用全概率公式；重叠路径通常存在共同的失效因素。

**对应练习：** A1-Q9；讲义中关于不同独立性的概念题。

## 5. 分布描述与数字特征

随机变量将试验结果映射到实数，支撑集描述它可能取到的值。概率质量函数（Probability Mass Function，PMF）给出单点概率；概率密度函数（Probability Density Function，PDF）描述概率的集中程度；累积分布函数（Cumulative Distribution Function，CDF）给出不超过某个阈值的概率。

$$
\begin{gathered}
p_X(x)=P(X=x)\ge0,\quad \sum_xp_X(x)=1,\\
f_X(x)\ge0,\quad \int_{-\infty}^{\infty}f_X(x)\,dx=1,\qquad F_X(x)=P(X\le x).
\end{gathered}
$$

CDF 单调不减且右连续，在负无穷和正无穷处的极限分别为 $0$ 和 $1$。记 $F(a^-)=\lim_{x\uparrow a}F(x)$。

$$
\begin{gathered}
P(a<X\le b)=F(b)-F(a),\quad P(a\le X\le b)=F(b)-F(a^-),\\
P(X=a)=F(a)-F(a^-).
\end{gathered}
$$

有密度的连续随机变量满足 $F(x)=\int_{-\infty}^x f(t)\,dt$，且 $F'=f$ 几乎处处成立；若 $f$ 在 $x$ 连续，则 $F'(x)=f(x)$。此外，$P(X=x)=0$。密度值可以大于 $1$；概率对应面积。

当 $g(X)$ 可积时，可直接利用原始分布计算：

$$
\mathbb E[g(X)]=\sum_xg(x)p_X(x)\quad\text{or}\quad \int_{-\infty}^{\infty}g(x)f_X(x)\,dx.
$$

方差衡量平方意义下的波动；标准差（Standard Deviation，SD）为方差的平方根，与原变量具有相同的单位：

$$
\begin{gathered}
\operatorname{Var}(X)=\mathbb E[X^2]-(\mathbb EX)^2,\qquad \operatorname{SD}(X)=\sqrt{\operatorname{Var}(X)},\\
\mathbb E[aX+b]=a\mathbb EX+b,\quad \operatorname{Var}(aX+b)=a^2\operatorname{Var}(X),\\
\operatorname{SD}(aX+b)=|a|\operatorname{SD}(X).
\end{gathered}
$$

有限期望要求绝对可积；方差公式假设二阶矩有限。期望的线性性质不要求独立。对有停止规则的试验，先列全终止情况，包括最后一次允许的试验，再归一化或计算矩。无放回抽样会改变剩余对象的组成。

**对应练习：** A2-Q1 至 A2-Q4。

## 6. 离散分布与到达模型

伯努利分布与二项分布取 $0\le p\le1$；几何分布取 $0<p\le1$；泊松分布取 $\lambda>0$。

| 分布与含义 | 支撑集 | PMF | 均值 | 方差 |
| --- | --- | --- | --- | --- |
| 伯努利分布 Bernoulli$(p)$：一次成功的指示变量 | $x=0,1$ | $p^x(1-p)^{1-x}$ | $p$ | $p(1-p)$ |
| 二项分布 Binomial$(n,p)$：成功概率同为 $p$ 的独立试验中的成功次数 | $k=0,\ldots,n$ | $\binom nkp^k(1-p)^{n-k}$ | $np$ | $np(1-p)$ |
| 几何分布 Geometric$(p)$：首次成功发生在第几次试验 | $k=1,2,\ldots$ | $p(1-p)^{k-1}$ | $1/p$ | $(1-p)/p^2$ |
| 泊松分布 Poisson$(\lambda)$：事件次数 | $k=0,1,\ldots$ | $e^{-\lambda}\lambda^k/k!$ | $\lambda$ | $\lambda$ |

**泊松分布众数：** $p_X(k+1)/p_X(k)=\lambda/(k+1)$。若 $\lambda$ 不是整数，众数为 $\lfloor\lambda\rfloor$；若 $\lambda=m$ 是正整数，则 $m-1$ 与 $m$ 都是众数。

**泊松近似：** 当 $n$ 大、$p$ 小时，可用 Poisson$(np)$ 近似 Binomial$(n,p)$。讲义给出的经验条件为 $n>100$、$p<0.05$。二项分布方差为 $np(1-p)$，用于近似的泊松分布方差为 $np$。

**速率与等待时间：** 速率为每单位时间 $\lambda$ 的泊松过程中，时长 $t$ 内的次数服从 Poisson$(\lambda t)$，下一次等待时间服从 Exp$(\lambda)$。代入参数前先统一单位。

**对应练习：** A2-Q1 至 A2-Q3、A2-Q5 至 A2-Q8。

## 7. 连续分布与正态概率计算

设 $a<b$、$\lambda>0$、$\sigma>0$。密度在所列支撑范围外为零。对于 $Z\sim N(0,1)$，用 $\phi$ 表示密度，用 $\Phi$ 表示 CDF。

| 分布 | 支撑范围 | 密度 | 均值 | 方差 |
| --- | --- | --- | --- | --- |
| 均匀分布 Uniform$(a,b)$ | $a<x<b$ | $1/(b-a)$ | $(a+b)/2$ | $(b-a)^2/12$ |
| 指数分布 Exp$(\lambda)$，速率参数 | $x\ge0$ | $\lambda e^{-\lambda x}$ | $1/\lambda$ | $1/\lambda^2$ |
| 正态分布 $N(\mu,\sigma^2)$ | $x\in\mathbb R$ | $\frac{1}{\sigma\sqrt{2\pi}}e^{-(x-\mu)^2/(2\sigma^2)}$ | $\mu$ | $\sigma^2$ |

$$
F_{\mathrm U}(x)=\begin{cases}0,&x\le a,\\(x-a)/(b-a),&a<x<b,\\1,&x\ge b,\end{cases}\qquad F_{\mathrm{Exp}}(x)=\begin{cases}0,&x<0,\\1-e^{-\lambda x},&x\ge0.\end{cases}
$$

**无记忆性：** 对于几何变量 $K$ 与指数变量 $T$，当条件事件概率为正时：

$$
P(K>m+n\mid K>m)=P(K>n),\quad m,n\in\{0,1,\ldots\};\qquad P(T>s+t\mid T>s)=P(T>t),\quad s,t\ge0.
$$

**几何与指数分布的准确联系：** 若 $T\sim\operatorname{Exp}(\lambda)$ 且 $\Delta>0$，则 $K=\lceil T/\Delta\rceil$ 服从参数 $p=1-e^{-\lambda\Delta}$ 的几何分布；当 $\Delta$ 很小时，$p\approx\lambda\Delta$。这里使用从 1 开始的几何分布约定。

$$
Z=\frac{X-\mu}{\sigma}\sim N(0,1),\quad \phi(z)=\frac{e^{-z^2/2}}{\sqrt{2\pi}},\quad \Phi(z)=\int_{-\infty}^z\phi(u)\,du,\quad \Phi(-z)=1-\Phi(z).
$$

$$
P(a<X\le b)=\Phi\!\left(\frac{b-\mu}{\sigma}\right)-\Phi\!\left(\frac{a-\mu}{\sigma}\right).
$$

若 $\Phi(z_\alpha)=\alpha$，则正态分布的左尾分位点为 $x_\alpha=\mu+\sigma z_\alpha$。右尾概率为 $\alpha$ 时使用 $z_{1-\alpha}$。标准化时除以标准差，而不是方差。

概念识别：超几何分布描述从有限总体等可能地无放回抽样时的成功次数；负二项分布描述达到固定成功次数所需的试验次数；beta 分布描述单位区间上的连续变量。Gamma 等待时间分布见下文第 12 节。

**对应练习：** A2-Q7 至 A2-Q8；A3-Q1 至 A3-Q3。

## 8. 变量变换与 Jensen 不等式

对 $Y=g(X)$，先确定新变量的支撑集。分布函数法从事件 $g(X)\le y$ 出发。对离散变换，应合并所有原像的概率：

$$
F_Y(y)=P(g(X)\le y),\qquad p_Y(y)=\sum_{x:\,g(x)=y}p_X(x).
$$

对分段单调且可微的变换，在各逆分支可正常求导的取值处，对原支撑集内的所有根 $x_i$ 求和：

$$
f_Y(y)=\sum_{x_i:\,g(x_i)=y}\frac{f_X(x_i)}{|g'(x_i)|};\qquad Y=aX+b:\quad f_Y(y)=\frac1{|a|}f_X\!\left(\frac{y-b}{a}\right),\ a\ne0.
$$

连续变量的两个常用非单调变换为：

$$
f_{|X|}(y)=f_X(y)+f_X(-y),\quad y>0;\qquad f_{X^2}(y)=\frac{f_X(\sqrt y)+f_X(-\sqrt y)}{2\sqrt y},\quad y>0.
$$

对标准正态变量 $Z$，$Z^2\sim\chi_1^2$，即变量变换例题中引入的自由度为 1 的卡方分布（Chi-squared Distribution）。

在原支撑集外取 $f_X=0$。连续输入也可能产生离散输出：在相应的输入区域上积分，计算各点的概率 $P(g(X)=y)$。求 $\mathbb E[g(X)]$ 时可直接使用第 5 节公式，无须先推导变换后的密度。

**概率积分变换：** 若 $F_X$ 连续，则 $F_X(X)\sim U(0,1)$。当 CDF 在支撑范围上可逆时，对 $U\sim U(0,1)$，变量 $F_X^{-1}(U)$ 的 CDF 就是 $F_X$。

**Jensen 不等式：** 当相关期望存在时，凸函数 $g$ 满足下式；凹函数 $g$ 则取反向不等号：

$$
\mathbb E[g(X)]\ge g(\mathbb EX),\qquad \mathbb E[X^2]\ge(\mathbb EX)^2,\qquad \mathbb E[\log X]\le\log\mathbb EX\quad(X>0).
$$

二阶可微函数在二阶导数非负的区间上为凸函数，在二阶导数非正的区间上为凹函数。仿射函数总满足“函数的期望等于期望的函数”，一般非线性函数则没有这一保证。

**相对熵（Kullback-Leibler Divergence，KL 散度）：** Jensen 不等式可推出其非负性。等号成立当且仅当两个密度几乎处处相等；若第一个分布在第二个密度为零的区域上有正概率，散度可以为无穷大。

$$
D_{\mathrm{KL}}(p\Vert q)=\int p(x)\log\frac{p(x)}{q(x)}\,dx\ge0.
$$

**对应练习：** A3-Q4 至 A3-Q7；Jensen 不等式与 KL 散度见第二章讲义标注的第 62—65 页。

## 9. 联合分布、边缘分布与条件分布

$$
F_{XY}(x,y)=P(X\le x,Y\le y),\qquad F_X(x)=F_{XY}(x,+\infty),\quad F_Y(y)=F_{XY}(+\infty,y).
$$

$$
P(a<X\le b,c<Y\le d)=F_{XY}(b,d)-F_{XY}(a,d)-F_{XY}(b,c)+F_{XY}(a,c).
$$

合法的联合 CDF 必须使上述矩形概率非负；仅在每个坐标上单调不减还不够。特别地，$F_{XY}(+\infty,y)=F_Y(y)$，它未必等于 $1$。

$$
\begin{gathered}
\sum_x\sum_y p_{XY}(x,y)=1,\quad p_X(x)=\sum_y p_{XY}(x,y),\\
\iint_D f_{XY}(x,y)\,dx\,dy=1,\quad f_X(x)=\int_{-\infty}^{\infty}f_{XY}(x,y)\,dy.
\end{gathered}
$$

概率质量与密度均非负；将支撑集 $D$ 外的密度补为零后积分。交换两个变量的角色即可求另一边缘分布。

$$
p_{X\mid Y}(x\mid y)=\frac{p_{XY}(x,y)}{p_Y(y)},\qquad f_{X\mid Y}(x\mid y)=\frac{f_{XY}(x,y)}{f_Y(y)},\qquad f_{XY}=f_{X\mid Y}f_Y.
$$

条件分布的比值公式用于分母为正的取值。即使连续变量 $Y$ 满足 $P(Y=y)=0$，给定 $Y=y$ 的条件密度仍可通过密度定义。计算事件区域 $A$ 的概率时，在 $D\cap A$ 上积分，必要时分割区域。

**对应练习：** A3-Q8 至 A3-Q10。

## 10. 独立性、协方差与相关系数

随机变量独立当且仅当联合 CDF 对所有阈值都能分解。离散变量的 PMF 需处处满足分解；存在联合密度时，密度需几乎处处满足分解：

$$
F_{XY}=F_XF_Y;\qquad p_{XY}=p_Xp_Y;\qquad f_{XY}=f_Xf_Y.
$$

检验时应包含密度为零的区域。只在三角形或圆形支撑集内看起来可分离的表达式，本身不能证明独立。求联合数字特征时，对 $g(x,y)f_{XY}(x,y)$ 积分，或对 $g(x,y)p_{XY}(x,y)$ 求和。

$$
\operatorname{Cov}(X,Y)=\mathbb E[XY]-\mathbb EX\,\mathbb EY,\qquad \rho_{XY}=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y},\qquad -1\le\rho_{XY}\le1.
$$

假设二阶矩有限；相关系数要求 $\sigma_X,\sigma_Y>0$。协方差对称且具有双线性，常数与任意变量的协方差为零，并且 $\operatorname{Cov}(X,X)=\operatorname{Var}(X)$。

$$
\begin{gathered}
\operatorname{Var}(aX+bY)=a^2\operatorname{Var}(X)+b^2\operatorname{Var}(Y)+2ab\operatorname{Cov}(X,Y),\\
\operatorname{Cov}(aX+bY,cX+dY)=ac\operatorname{Var}(X)+bd\operatorname{Var}(Y)+(ad+bc)\operatorname{Cov}(X,Y),\\
\operatorname{Var}\!\left(\sum_i a_iX_i\right)=\sum_i a_i^2\operatorname{Var}(X_i)+2\sum_{i<j}a_ia_j\operatorname{Cov}(X_i,X_j).
\end{gathered}
$$

独立可推出协方差为零；当相关函数可积时，$\mathbb E[g(X)h(Y)]=\mathbb E[g(X)]\mathbb E[h(Y)]$。仅有协方差为零不能推出独立。相关系数衡量**线性**关系；$|\rho|=1$ 表示仿射关系以概率 1 成立。正比例缩放保持相关系数；对其中一个变量作负比例缩放会改变其符号。

**最佳线性预测：** 在方差为正时，预测式与最小均方误差（Mean Squared Error，MSE）为：

$$
\widehat Y=\mathbb EY+\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(X)}(X-\mathbb EX),\qquad \min_{a,b}\mathbb E[(Y-a-bX)^2]=\operatorname{Var}(Y)(1-\rho_{XY}^2).
$$

投资组合类问题中，先写出加权收益的方差，再在允许的权重范围内最小化该二次函数。

**对应练习：** A4-Q1 至 A4-Q4；第三章的线性预测例题。

## 11. 条件期望与全期望公式

假设需要求条件期望的变量可积。根据条件分布计算：

$$
g(y)=\mathbb E[X\mid Y=y]=\sum_x x\,p_{X\mid Y}(x\mid y)\quad\text{or}\quad\int x\,f_{X\mid Y}(x\mid y)\,dx.
$$

$g(y)$ 是一个数值；$\mathbb E[X\mid Y]=g(Y)$ 是随机变量。若 $X$ 与 $Y$ 独立，这个随机变量为常数 $\mathbb EX$。全期望公式给出：

$$
\mathbb EX=\mathbb E[\mathbb E(X\mid Y)]=\sum_y g(y)p_Y(y)\quad\text{or}\quad\int g(y)f_Y(y)\,dy.
$$

对收益 $Z=h(X,Y)$，先固定一个变量，对另一个变量的条件密度积分计算分段收益，再对第一个变量取平均。若某个分支重新开始相同的试验，该分支的条件期望耗时为已经花费的时间加上原来未知的总期望；据此列方程求解。

**对应练习：** A4-Q6；讲义中的矿工被困例题。

## 12. 随机变量求和：卷积与精确结论

对 $S=X+Y$，沿 $x+y=s$ 所确定的取值求和或积分：

$$
p_S(s)=\sum_xp_{XY}(x,s-x),\qquad f_S(s)=\int_{-\infty}^{\infty}f_{XY}(x,s-x)\,dx.
$$

独立时，将联合概率质量或密度替换为边缘分布的乘积。积分范围恰好是两个因子同时位于各自支撑范围内的取值。

$$
f_S(s)=\int f_X(x)f_Y(s-x)\,dx;\qquad X\in(a,b),\ Y\in(c,d):\quad \max(a,s-d)<x<\min(b,s-c).
$$

积分区间为空时，结果为零。两个独立的单位均匀变量之和满足：

$$
X,Y\sim U(0,1),\ X\perp Y:\qquad f_{X+Y}(s)=\begin{cases}s,&0<s\le1,\\2-s,&1<s<2,\\0,&s\notin(0,2).\end{cases}
$$

**独立正态变量：** 若 $X_i\sim N(\mu_i,\sigma_i^2)$，则系数不全为零的线性组合精确服从正态分布，任意样本量均成立：

$$
\sum_i a_iX_i\sim N\!\left(\sum_i a_i\mu_i,\ \sum_i a_i^2\sigma_i^2\right).
$$

**独立泊松变量：** 若 $X_i\sim\operatorname{Poisson}(\lambda_i)$，则：

$$
\sum_i X_i\sim\operatorname{Poisson}\!\left(\sum_i\lambda_i\right).
$$

任意加权和未必服从泊松分布，例如 $2X$ 仅取偶数。成功概率相同的独立伯努利变量之和服从二项分布。

**速率相同的独立指数变量：** 若 $T_i\sim\operatorname{Exp}(\lambda)$ 且 $r\ge1$ 为整数，它们的和服从形状参数为 $r$、速率为 $\lambda$ 的 Gamma 分布：

$$
S_r=\sum_{i=1}^r T_i:\qquad f_{S_r}(s)=\frac{\lambda^r s^{r-1}e^{-\lambda s}}{(r-1)!},\ s>0;\qquad \mathbb ES_r=\frac r\lambda,\quad \operatorname{Var}(S_r)=\frac r{\lambda^2}.
$$

Gamma 密度在正半轴之外为零，可描述等待到指定次数的到达事件所需的时间。

**对应练习：** A4-Q5、A4-Q7；第三章讲义标注的第 43—50 页。

## 13. 中心极限定理与正态近似

设 $X_1,\ldots,X_n$ 独立同分布（independent and identically distributed，i.i.d.），满足 $\mathbb EX_i=\mu$ 及 $0<\operatorname{Var}(X_i)=\sigma^2<\infty$。令 $S_n=\sum_iX_i$、$\overline X_n=S_n/n$，中心极限定理给出：

$$
\frac{S_n-n\mu}{\sigma\sqrt n}=\frac{\sqrt n(\overline X_n-\mu)}{\sigma}\xrightarrow{d}N(0,1).
$$

$$
S_n\ \overset{\mathrm{approx}}{\sim}\ N(n\mu,n\sigma^2),\qquad \overline X_n\ \overset{\mathrm{approx}}{\sim}\ N(\mu,\sigma^2/n).
$$

对连续型总量，$P(S_n>t)\approx1-\Phi((t-n\mu)/(\sigma\sqrt n))$。各加数本身无须服从正态分布。讲义中的 $n\ge30$ 是经验参考，不能保证所有分布下的近似精度。非独立同分布情形的推广需要额外条件。若各独立加数已经服从正态分布，直接使用第 12 节的精确结论。

对 $X\sim\operatorname{Binomial}(n,p)$，其中 $0<p<1$，当成功和失败的期望次数都足够大时，可用均值 $\mu=np$、标准差 $\sigma=\sqrt{np(1-p)}$ 的正态变量近似。$p$ 极端时，仅有较大的 $n$ 还不够。

### 连续性修正：先写对整数事件

对整数 $k,l$，使用上述二项分布的均值与标准差，进行以下近似：

| 离散事件 | 正态近似 |
| --- | --- |
| $P(X\le k)$ | $\Phi((k+0.5-\mu)/\sigma)$ |
| $P(X<k)=P(X\le k-1)$ | $\Phi((k-0.5-\mu)/\sigma)$ |
| $P(X\ge k)$ | $1-\Phi((k-0.5-\mu)/\sigma)$ |
| $P(X>k)=P(X\ge k+1)$ | $1-\Phi((k+0.5-\mu)/\sigma)$ |
| $P(k\le X\le l)$ | $\Phi((l+0.5-\mu)/\sigma)-\Phi((k-0.5-\mu)/\sigma)$ |
| $P(X=k)$ | $\Phi((k+0.5-\mu)/\sigma)-\Phi((k-0.5-\mu)/\sigma)$ |

**截止页例题：** 少于 $50$ 表示 $X\le49$，因此修正后的上界是 $49.5$。修正作用于用于近似的连续变量，原离散分布本身保持不变。

**容量问题：** 先将要求写为 $P(\text{demand}\le C)\ge\alpha$，再确定相应的左尾正态分位点，按需作计数修正，并按实际可取单位取整。若每间入住客房用电 $c$ 单位，容量 $C$ 最多支持 $\lfloor C/c\rfloor$ 间入住客房。

**对应练习：** A4-Q8 至 A4-Q9；第三章讲义标注的第 51—58 页。

## 快速选择解题方法

| 题面信号 | 优先考虑 |
| --- | --- |
| 至少一个；都不发生 | 对立事件或事件运算 |
| 重叠的匹配或配对 | 计数与容斥原理 |
| 观察到症状、检测结果、遇到某个孩子 | 观察机制、全概率公式、贝叶斯公式 |
| 分布中存在未知常数 | 归一化与已知矩条件，或独立性条件 |
| 随机变量的函数 | 支撑集、CDF、求导，或直接求期望 |
| 某区域上的联合密度 | 先画支撑区域，再积分 |
| 线性组合；相关系数 | 协方差双线性与方差展开 |
| 分段利润；试验重新开始 | 按合适的变量或第一步分类求条件期望 |
| 几个已知分布变量之和 | 和的精确分布或卷积 |
| 大量非正态加数；大计数 | 中心极限定理或计数近似，检查假设与端点 |

完成解答前，检查支撑集、归一化、条件概率分母、单位、独立性假设、方差到标准差的转换、整数端点，以及某一步应使用等号还是近似号。

## 来源与作业编号

上述 13 节与复习提纲对应。讲义页码指页面上印出的页码。`A3-Q6(2)` 表示作业 3 第 6 题第 2 小问。本文总结已核实的考试范围，以原始作业题面作为练习定位依据。

| 来源 | 范围 |
| --- | --- |
| [中文复习提纲](<00-review-outline.zh-CN.md>) | 13 个复习模块 |
| 第一章 | 全部内容 |
| 第二章 | 全部内容 |
| 第三章 | 至讲义标注的 Page 58，即文档第 66 页 |
| 作业 1 | A1-Q1 至 A1-Q9 |
| 作业 2 | A2-Q1 至 A2-Q8 |
| 作业 3 | A3-Q1 至 A3-Q10 |
| 作业 4 | A4-Q1 至 A4-Q9 |
