# PSE 期中：完整复习文档

STA219 工程概率统计（Probability and Statistics for Engineering，PSE），2026 年秋季学期。语言：简体中文（zh-CN）。

本文以当前课堂讲义及第 1—4 次作业为主，系统讲解概念、必要推导和有代表性的例题。配套的公式与方法速查文档是[精简核心知识点](<01-core-concepts.zh-CN.md>)，知识点地图见[复习提纲](<00-review-outline.zh-CN.md>)。

**考试范围：** 第一、二章全部内容，以及第三章至讲义标注的 Page 58，包含该页（文档第 66 页）。范围包括中心极限定理（Central Limit Theorem，CLT）、二项分布的正态近似与连续性修正。Page 59 开始的最大值/最小值分布详细推导、后续多元正态分布部分及第四章超出已公布范围。

**考试条件：** 闭卷，不提供公式表；提供必要的标准正态分布概率值。可使用自备计算器，不能借用其他同学的计算器。

**使用方法：** 按章节顺序复习，每个例题先独立尝试建模，再阅读解答；根据作业编号回到原题练习。计算时注意区分精确结果和近似结果，并明确所需假设。

**记号：** $P(A)$ 表示事件概率，$\mathbb E[X]$ 表示期望，$\operatorname{Var}(X)$ 表示方差，$X\perp Y$ 表示独立。$N(\mu,\sigma^2)$ 的第二个参数是方差；指数分布和 Gamma 分布使用速率参数。$\Phi$ 表示标准正态累积分布函数。

## 1. 第一章：概率论基础

第一章将文字描述的随机情形转化为样本空间、事件和概率。解题时依次明确：可能的结果是什么？哪些结果满足题意？这些结果是否等可能？条件中给出了什么信息？

### 1.1 事件与概率运算法则

随机试验的可能结果在事先已知，但每次出现的具体结果不确定。样本点 $\omega$ 是一个基本结果；样本空间 $\Omega$ 包含全部结果；事件 $A$ 是 $\Omega$ 的子集。对三个交通灯，将红灯记为 0、绿灯记为 1，则 $\Omega=\{0,1\}^3$；恰好一个红灯对应 $\{011,101,110\}$。（讲义第 1.1 节，例 1.2。）

| 表达式 | 含义 |
| --- | --- |
| $A\cup B$ | A、B 至少一个发生 |
| $A\cap B$ | A、B 同时发生 |
| $A^c$ | A 不发生 |
| $A\setminus B=A\cap B^c$ | A 发生而 B 不发生 |
| $A\cap B=\varnothing$ | A、B 互斥 |

事件是集合，因此可以用集合恒等式转化事件。德摩根律说明：对并集取补会变成交集，对交集取补会变成并集：

$$
(A\cup B)^c=A^c\cap B^c,\qquad (A\cap B)^c=A^c\cup B^c.
$$

例如，两个事件都不发生是 $(A\cup B)^c$；恰好一个发生是 $(A\cap B^c)\cup(A^c\cap B)$。后一并集中的两部分互斥。

概率满足三个公理：$P(A)\ge0$、$P(\Omega)=1$，以及两两互斥事件的可列可加性。将样本空间分解为互斥的 $\Omega=A\cup A^c$，得到补事件公式。若 $A\subseteq B$，根据互斥分解 $B=A\cup(B\setminus A)$，得到单调性：

$$
P(A^c)=1-P(A),\qquad A\subseteq B\Longrightarrow P(B\setminus A)=P(B)-P(A),\quad P(A)\le P(B).
$$

概率公理还推出 $P(\varnothing)=0$ 与 $0\le P(A)\le1$。概率为零的事件未必是空集：例如，在区间上均匀选点时，选到指定点的概率为零，但该点仍是可能结果。

两个事件的概率相加会将交集计算两次，因此要减去一次交集。三个事件时，还需加回三重交集；多个事件按同样方式交替加减：

$$
\begin{aligned}
P(A\cup B)&=P(A)+P(B)-P(A\cap B),\\
P(A\cup B\cup C)&=P(A)+P(B)+P(C)-P(A\cap B)-P(A\cap C)-P(B\cap C)+P(A\cap B\cap C),\\
P\!\left(\bigcup_{i=1}^n A_i\right)&=\sum_{k=1}^{n}(-1)^{k+1}\!\!\sum_{1\le i_1<\cdots<i_k\le n}\!P(A_{i_1}\cap\cdots\cap A_{i_k}).
\end{aligned}
$$

**例题——电脑故障与编程语言（A1-Q1、A1-Q2）。** 设 M 表示主板故障，H 表示硬盘故障，两个事件及其交集的概率分别为 0.40、0.30 和 0.15。两者都正常的概率为：

$$
P(M^c\cap H^c)=1-P(M\cup H)=1-(0.40+0.30-0.15)=0.45.
$$

在程序员问题中，设 $J$ 表示会 Java，$P$ 表示会 Python。由 $P(J)=0.70$、$P(P)=0.60$、$P(J\cap P)=0.50$，可得两种语言都不会的概率和只会 Java 的概率都为 0.20。已知会 Python 时，会 Java 的条件概率为 $P(J\mid P)=0.50/0.60=5/6$。

### 1.2 计数与几何概型

只有在确认基本结果等可能后，才能用计数之比计算概率。有限且等可能的样本空间满足 $P(A)=|A|/|\Omega|$。乘法原理用于将分步选择的数量相乘；加法原理用于将互斥分类的数量相加。

从 $n$ 个不同对象类型中选取 $k$ 次，设 $n\ge1$、$k\ge0$ 且均为整数；无放回时还要求 $k\le n$。

| 抽样方式 | 考虑顺序 | 不考虑顺序 |
| --- | --- | --- |
| 无放回 | $n(n-1)\cdots(n-k+1)=n!/(n-k)!$ | $\binom nk=n!/[k!(n-k)!]$ |
| 有放回 | $n^k$ | $\binom{n+k-1}{k}$ |

无放回时，各步依次有 $n,n-1,\ldots,n-k+1$ 个选择；每个无序集合在有序计数中被其 $k!$ 种排列重复计数。有放回且考虑顺序时，每一步都有 $n$ 个选择。有放回且不考虑顺序时，一个多重集合对应非负整数解 $x_1+\cdots+x_n=k$。用 $k$ 个星号表示选出的对象，用 $n-1$ 条隔板分开 $n$ 类数量：从 $n+k-1$ 个位置中选择 $k$ 个放星号，即得上述组合数。这是隔板法。（A1-Q3。）

**抽样模型检查：** 对两种对象独立均匀抽两次，四个有序结果 $AA,AB,BA,BB$ 各有概率 $1/4$。三个无序多重集合 $AA,AB,BB$ 的概率分别是 $1/4,1/2,1/4$。它们并非等可能，不能直接用有利多重集合数除以 3 计算概率。

**例题——选鞋配对（A1-Q4）。** 从 $n$ 双尺码不同、左右可区分的鞋中选 $2k$ 只，$k$ 为正整数且 $2k<n$；令 $R$ 为选出的完整鞋对数。总选法为 $\binom{2n}{2k}$。若恰有 $r$ 对完整鞋，先选这 $r$ 个尺码，再从其余尺码中选 $2k-2r$ 个各取一只，最后对每个单只尺码选择左鞋或右鞋：

$$
P(R=r)
=\frac{\binom nr\binom{n-r}{\,2k-2r\,}2^{\,2k-2r}}{\binom{2n}{2k}},
\qquad r=0,1,\ldots,k.
$$

题目所求依次取 $r=k,0,1$。当 $r=k$ 时，概率为 $\binom nk/\binom{2n}{2k}$；当 $r=0$ 时，为 $\binom n{2k}2^{2k}/\binom{2n}{2k}$；当 $r=1$ 时，为 $n\binom{n-1}{2k-2}2^{2k-2}/\binom{2n}{2k}$。条件 $2k<n$ 保证上面的选法均可行。

**例题——伴侣配对（A1-Q5；讲义例 1.8）。** 随机配对四对伴侣。令 $A_i$ 表示第 $i$ 对伴侣恰好配在一起。对指定的 $j$ 对伴侣，固定这些配对后，四个人的 $4!$ 种匹配中剩余 $(4-j)!$ 种；可指定这样的集合共有 $\binom4j$ 个。由容斥原理：

$$
P\!\left(\bigcup_{i=1}^{4}A_i\right)
=\sum_{j=1}^{4}(-1)^{j+1}\binom4j\frac{(4-j)!}{4!}
=1-\frac1{2!}+\frac1{3!}-\frac1{4!}
=\frac58.
$$

对 $n$ 对伴侣，同样得到 $\sum_{j=1}^n(-1)^{j+1}/j!$；当 $n$ 增大时，该值趋于 $1-e^{-1}$。它的对立事件是一对伴侣也没有正确配在一起。

**生日模型（讲义例 1.7）。** 假设生日相互独立，且一年中 365 天等可能，则 $n$ 人中至少两人生日相同的概率为：

$$
1-\frac{365\cdot364\cdots(365-n+1)}{365^n}
=1-\prod_{j=0}^{n-1}\frac{365-j}{365},\quad 0\le n\le365.
$$

当 $n\ge366$ 时概率为 1。对立事件“所有生日都不同”比逐一计算可能重叠的相同生日情况更容易。

**几何概型。** 如果一个点按长度、面积或体积在有界区域 $\Omega$ 上均匀选取，落入子区域的概率等于该子区域相应的长度、面积或体积与 $\Omega$ 的比值。需要明确抽样机制，因为“随机”的不同含义可能产生不同分布。

**例题——两个数之和（A1-Q6）。** 将两个数建模为独立均匀抽取的 $X,Y\sim U(0,1)$。其联合样本点在单位正方形上均匀分布。事件 $X+Y\ge7/5$ 对应右上角直角三角形，两条直角边长度均为 $3/5$。因此：

$$
P(X+Y<7/5)=1-\frac12\left(\frac35\right)^2=\frac{41}{50}=0.82.
$$

上述计算采用独立均匀抽样模型；题目仅写“随机取两个数”时，需要结合课程的几何概型语境明确这一模型。边界面积为零，因此严格与非严格不等式在这里不改变概率。

**约会时间（讲义例 1.9）。** 两个人的到达时间相互独立，均匀分布于一小时内，先到者等待 15 分钟。相遇条件是 $|X-Y|\le1/4$。对立区域由两个直角三角形组成，总面积为 $(3/4)^2$，因此相遇概率为 $1-(3/4)^2=7/16$。

**Bertrand 悖论（讲义例 1.10）。** 弦长超过内接等边三角形的边长，当且仅当弦中点到圆心的距离小于半径的一半。若沿半径均匀选取中点，概率为 $1/2$；若均匀选取适当的弦角，概率为 $1/3$；若在圆盘内均匀选取中点，概率为 $1/4$。三个结果对应不同的抽样机制。

讲义盒子例题中提到的 Simpson 悖论说明：当各组权重不同时，分组内的比较方向可能在汇总后反转。解释总体比例前，应同时计算各组条件比例及其权重。

### 1.3 条件概率与贝叶斯公式

条件概率将注意力限制在与已观察事件相容的结果上，并重新归一化其概率。当 $P(B)>0$ 时：

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)},\qquad
P(A\cap B)=P(A\mid B)P(B)=P(B\mid A)P(A).
$$

最后一个涉及 $P(B\mid A)$ 的表达式还要求 $P(A)>0$。连乘公式重复使用乘法公式，要求表达式中每个条件事件的概率均为正：

$$
P(A_1\cap\cdots\cap A_n)
=P(A_1)P(A_2\mid A_1)\cdots P(A_n\mid A_1\cap\cdots\cap A_{n-1}).
$$

设 $B_1,\ldots,B_m$ 将样本空间划分为两两互斥的事件。在概率为正的各个划分事件上，将 $A$ 分解并使用乘法公式，得到全概率公式；当 $P(A)>0$ 时，反转条件可得贝叶斯公式：

$$
\begin{aligned}
P(A)&=\sum_{i=1}^{m}P(A\mid B_i)P(B_i),\\
P(B_j\mid A)&=\frac{P(A\mid B_j)P(B_j)}
{\sum_{i=1}^{m}P(A\mid B_i)P(B_i)}.
\end{aligned}
$$

当 $P(B_i)=0$ 时，该项对第一式贡献为零，可直接省去，无须定义给定零概率事件的条件概率。$P(B_j)$ 称为先验概率，$P(A\mid B_j)$ 是观察结果的似然，$P(B_j\mid A)$ 称为后验概率。

**例题——检测结果为阳性（A1-Q7；讲义例 1.13）。** 在有指定症状的人群中，患病率为 $P(D)=0.001$。按题意沿用讲义中的检测灵敏度 $P(+\mid D)=0.95$ 和假阳性率 $P(+\mid D^c)=0.001$，并将它们应用于这一有症状人群。于是：

$$
P(D\mid +)=\frac{0.95(0.001)}{0.95(0.001)+0.001(0.999)}
=\frac{950}{1949}\approx0.4874.
$$

讲义原始患病率为 $1/100000$，得到的后验概率约为 $0.00941$。即使检测特性不变，较高的先验患病率也会提高阳性后的患病概率。常见错误是将灵敏度 $0.95$ 直接当成后验概率 $P(D\mid+)$。

**例题——遇到一个男孩（A1-Q8）。** 两个孩子的性别独立，每个孩子是男孩的概率均为 $1/2$，遇到哪一个孩子也在两人中等概率选择。四个等概率性别结果记为 $BB,BG,GB,GG$，令 $E$ 表示随机遇到的孩子是男孩。这四种情况下 $E$ 的概率依次为 $1,1/2,1/2,0$。另一个孩子也是男孩，当且仅当家庭情况为 $BB$：

$$
P(E)=\tfrac14(1+\tfrac12+\tfrac12+0)=\tfrac12,\qquad
P(BB\mid E)=\frac{1\cdot(1/4)}{1/2}=\frac12.
$$

观察之后，$BB,BG,GB$ 的条件概率依次为 $1/2,1/4,1/4$，而不是各占三分之一。答案 $1/3$ 对应另一种信息：只知道家庭至少有一个男孩，而不是随机选择并观察一个孩子。

**Monty Hall 三门问题（讲义例 1.11）。** 主持人如何开门属于观察机制的一部分。若主持人知道奖品位置、总是打开未选中的一扇羊门，并在两扇羊门都可打开时等概率选择，则换门获胜概率为 2/3，不换门为 1/3。将主持人打开的特定门作为条件，使用贝叶斯公式可得到同样结论。若主持人策略不同，需要另行建模。

具体计算中，假设选手最初选择 1 号门。令 $D_i$ 表示汽车在第 $i$ 号门后，$H_2$ 表示主持人打开 2 号门。每个门后有汽车的先验概率均为 $1/3$；根据主持人策略，可得以下似然与后验概率：

$$
\begin{gathered}
P(H_2\mid D_1)=\tfrac12,\quad P(H_2\mid D_2)=0,\quad P(H_2\mid D_3)=1,\\
P(D_3\mid H_2)=\frac{1\cdot(1/3)}{(1/2)(1/3)+0\cdot(1/3)+1\cdot(1/3)}=\frac23,\qquad
P(D_1\mid H_2)=\frac13.
\end{gathered}
$$

### 1.4 独立性、条件独立性与系统可靠性

两个事件独立，当且仅当它们同时发生的概率等于各自概率的乘积。当 $P(B)>0$ 时，这等价于知道 $B$ 已发生后，$A$ 的概率保持不变：

$$
A\perp B\quad\Longleftrightarrow\quad P(A\cap B)=P(A)P(B);
\qquad P(B)>0\Longrightarrow \bigl(A\perp B\iff P(A\mid B)=P(A)\bigr).
$$

若 $A$ 与 $B$ 独立，则 $A^c$ 与 $B$、$A$ 与 $B^c$、$A^c$ 与 $B^c$ 也分别独立。若它们互斥，则 $P(A\cap B)=0$；因此仅在至少一个事件的概率为零时，它们才可能独立。两个概率均为正的互斥事件一定不独立。

两两独立只检查每一对事件的乘积关系。$A_1,\ldots,A_n$ 相互独立，则要求任意至少含两个事件的子集都满足乘积公式：

$$
P\!\left(\bigcap_{i\in I}A_i\right)=\prod_{i\in I}P(A_i),
\qquad I\subseteq\{1,\ldots,n\},\quad |I|\ge2.
$$

**两两独立与相互独立。** 抛两枚独立的公平硬币。令 $A$ 表示第一枚正面，$B$ 表示第二枚正面，$C$ 表示两个结果相同。每个事件的概率都是 $1/2$，每一对的交集概率都是 $1/4$，因此它们两两独立。但是 $P(A\cap B\cap C)=1/4$，而 $P(A)P(B)P(C)=1/8$，所以它们并非相互独立。这个例子体现了讲义例 1.15 强调的区别。

对满足 $P(C)>0$ 的事件 $C$，若下式成立，则称 $A$ 与 $B$ 在给定 $C$ 时条件独立：

$$
P(A\cap B\mid C)=P(A\mid C)P(B\mid C).
$$

独立与条件独立是不同性质。若 $A=B=C$ 且 $P(C)=1/2$，给定 $C$ 时两个事件都确定发生，因此条件独立；但不附加条件时它们并不独立。反过来，两枚公平硬币各自为正面的事件原本独立；若给定恰好出现一个正面，两事件各自的条件概率都是 $1/2$，但交集的条件概率为 0，因此不再独立。

**朴素贝叶斯示例（讲义例 1.17）。** 令 $S$ 表示垃圾邮件，$W_i$ 表示第 $i$ 个词出现。若给定 $S$ 和给定 $S^c$ 时，词语观察分别相互条件独立，令 $W=W_1\cap\cdots\cap W_n$，则：

$$
P(S\mid W)=\frac{P(S)\prod_{i=1}^nP(W_i\mid S)}
{P(S)\prod_{i=1}^nP(W_i\mid S)+P(S^c)\prod_{i=1}^nP(W_i\mid S^c)}.
$$

这里要求两个类别对应的条件概率均有定义，且 $P(W)>0$。乘积分解是建模假设，并非贝叶斯公式自动保证的结论。

**独立元件的可靠性。** 串联系统要求每个元件均正常工作；并联系统只要求至少一个元件正常工作。若各元件正常工作的概率为 $p_i$，则：

$$
R_{\mathrm{series}}=\prod_i p_i,\qquad
R_{\mathrm{parallel}}=1-\prod_i(1-p_i).
$$

这些公式适用于独立元件，或由互不重叠的独立元件集合构成的子系统。共享元件的路径通常具有共同失效因素，可按共享元件的状态分类，或使用事件运算；不能直接将这些路径当作独立事件。

**例题——五元件系统（A1-Q9）。** 原题图中元件 1、2、3 并联，接着与元件 4、5 构成的并联组串联。每个元件独立失效的概率为 $0.3$。两个并联组分别由互不重叠的独立元件组成，因此两组独立：

$$
R=[1-(0.3)^3][1-(0.3)^2]=0.973\cdot0.91=0.88543.
$$

对含共享元件的网络，一般可分别在该元件正常或失效的条件下计算较简单的条件系统，再用全概率公式合并两个结果。

#### 第一章：进入下一章前的检查

检查判断题或计算题时，确认样本空间是否等可能、条件事件的概率是否为正、是否将不互斥的并集误当成互斥，以及所谓相互独立是否对所有相关子集进行了检验。几何概型应明确均匀抽样机制并画出区域。贝叶斯问题应区分给定假设时观察到证据的概率，与观察到证据后假设成立的概率。

## 2. 第二章：随机变量与分布

本章覆盖当前第二章讲义全部内容，并选取作业 2 和作业 3 中的代表题。必要时注明讲义上印出的页码。A2-Q4 表示作业 2 第 4 题。

### 2.1 随机变量、分布与数字特征

#### 2.1.1 从随机试验到随机变量

随机变量 $X$ 将随机试验的每个结果映射为实数，从而把关于试验结果的问题转化为 $P(X\le x)$ 等概率问题。离散随机变量只有有限或可数个可能取值；本课程讨论的连续随机变量由密度描述。支撑集标识概率质量或密度可能出现的位置。

概率质量函数（Probability Mass Function，PMF）给出单点概率；概率密度函数（Probability Density Function，PDF）描述单位变量长度上的概率集中程度。连续事件的概率是密度曲线下的面积，而不是密度值本身。

$$
p_X(x)=P(X=x),\qquad p_X(x)\ge0,\quad\sum_xp_X(x)=1;
\qquad f_X(x)\ge0,\quad\int_{-\infty}^{\infty}f_X(x)\,dx=1.
$$

密度值可以大于 $1$，但概率仍在 $[0,1]$ 内。对连续随机变量，$P(X=x)=0$；只改变密度在某个点的值不会改变其分布。

#### 2.1.2 累积分布函数与端点

累积分布函数（Cumulative Distribution Function，CDF）适用于离散与连续变量：$F_X(x)=P(X\le x)$。它单调不减、右连续，在 $-\infty$ 和 $+\infty$ 处的极限分别为 $0$ 与 $1$。离散变量的 CDF 存在跳跃；有密度的变量的 CDF 由积分得到。

下列第一个公式用于离散变量，第二个用于有密度的变量。密度与 CDF 的导数几乎处处相等；在密度的每个连续点处，两者也相等。

$$
F_X(x)=\sum_{t\le x}p_X(t),\qquad F_X(x)=\int_{-\infty}^x f_X(t)\,dt,\qquad f_X(x)=F_X'(x).
$$

$a$ 处的跳跃量等于该点的概率质量。令 $F(a^-)=\lim_{x\uparrow a}F(x)$；对 $a<b$：

$$
P(X=a)=F(a)-F(a^-),\quad P(a<X\le b)=F(b)-F(a),\quad P(a\le X\le b)=F(b)-F(a^-).
$$

连续变量的端点概率为零，因此严格与非严格端点给出相同的区间概率。离散变量则可能不同：使用 CDF 前，先将事件转化为正确的整数范围。

#### 2.1.3 期望、随机变量函数与方差

期望是按概率加权的平均值，未必是随机变量实际可能取到的值。对可积函数 $g$，可直接使用 $X$ 的分布计算期望，无须先求变换后的密度。下列公式分别对应离散和连续情况。

$$
\mathbb E[g(X)]=\sum_xg(x)p_X(x),\qquad \mathbb E[g(X)]=\int_{-\infty}^{\infty}g(x)f_X(x)\,dx.
$$

有限期望公式要求绝对可积。若 $\mathbb E[X^2]<\infty$，方差与标准差（Standard Deviation，SD）衡量变量相对均值的波动：

$$
\operatorname{Var}(X)=\mathbb E[(X-\mathbb EX)^2]=\mathbb E[X^2]-(\mathbb EX)^2,\qquad \operatorname{SD}(X)=\sqrt{\operatorname{Var}(X)}.
$$

推导第二种形式时，令 $\mu=\mathbb EX$，展开 $(X-\mu)^2$ 并利用线性性质：$\mathbb E[X^2]-2\mu\mathbb EX+\mu^2=\mathbb E[X^2]-\mu^2$。期望的线性性质要求相关期望有限，不要求随机变量独立。

$$
\mathbb E[aX+b]=a\mathbb EX+b,\qquad \operatorname{Var}(aX+b)=a^2\operatorname{Var}(X),\qquad \operatorname{SD}(aX+b)=|a|\operatorname{SD}(X).
$$

一般而言，$\mathbb E[g(X)]$ 与 $g(\mathbb EX)$ 不相等；第 2.4 节的 Jensen 不等式可在 $g$ 为凸函数或凹函数时比较两者。

#### 例 2.1 — 无放回抽取中的不合格品数量（A2-Q3）

十个元件中有两个不合格、八个合格。无放回抽取，直到第一次抽到合格品。令 $X$ 为首次抽到合格品之前抽到的不合格品数量，求其方差。

支撑集是 $\{0,1,2\}$。第二次从剩余九个元件中抽取，因此第一次不合格后概率会改变：

$$
P(X=0)=\frac8{10}=\frac45,\qquad P(X=1)=\frac2{10}\frac8{9}=\frac8{45},\qquad P(X=2)=\frac2{10}\frac1{9}=\frac1{45}.
$$

$$
\mathbb EX=\frac8{45}+2\frac1{45}=\frac29,\qquad \mathbb E[X^2]=\frac8{45}+4\frac1{45}=\frac4{15},\qquad \operatorname{Var}(X)=\frac4{15}-\frac4{81}=\frac{88}{405}.
$$

三个概率之和为 1。这不是几何分布：抽到不合格品后，下一次不合格的概率发生变化。

#### 例 2.2 — 确定未知密度（A2-Q4）

已知 $0<x<1$ 上的密度为 $f(x)=ax+bx^2$，其余位置为零，且 $\mathbb EX=2/3$。求 $a$、$b$ 和 $\operatorname{Var}(X)$。归一化条件与均值条件给出两个方程：

$$
\int_0^1(ax+bx^2)\,dx=\frac a2+\frac b3=1,\qquad \int_0^1x(ax+bx^2)\,dx=\frac a3+\frac b4=\frac23.
$$

$$
a=2,\quad b=0,\qquad \mathbb E[X^2]=\int_0^1 2x^3\,dx=\frac12,\qquad \operatorname{Var}(X)=\frac12-\left(\frac23\right)^2=\frac1{18}.
$$

所得密度 $2x$ 在支撑集上非负，积分为 1。求解其他未知密度题时，也要在解出参数后检查非负性。

### 2.2 常见离散分布

#### 2.2.1 伯努利分布与二项分布

伯努利试验的成功概率为 $p$，失败概率为 $1-p$。指示变量 $I$ 在成功时满足 $I=1$，失败时取 $0$。它的期望 $p$ 就是成功概率，方差为 $p(1-p)$。

$$
P(I=i)=p^i(1-p)^{1-i},\quad i\in\{0,1\};\qquad \mathbb EI=p,\quad \operatorname{Var}(I)=p(1-p).
$$

当 $p=0$ 或 $p=1$ 时，伯努利分布与二项分布退化为相应端点处的分布。对于概率质量公式中指数为零的因子，采用组合数学约定 $0^0=1$。

$n$ 次独立试验的成功概率均为 $p$ 时，成功次数 $X\sim\operatorname{Binomial}(n,p)$。先选出哪 $k$ 次成功，再乘以每一种对应序列的概率：

$$
P(X=k)=\binom nk p^k(1-p)^{n-k},\quad k=0,1,\ldots,n;\qquad \mathbb EX=np,\quad \operatorname{Var}(X)=np(1-p).
$$

数字特征可由 $X=I_1+\cdots+I_n$ 得到：期望相加；各指示变量独立，因此方差也相加。若成功概率变化或试验相互依赖，需要另建模型。对 $P(X>k)$ 等尾概率，必要时可通过对立事件 $1-P(X\le k)$ 计算。

#### 2.2.2 几何分布与停止时间的末项

对成功概率为 $p>0$ 的独立重复试验，令 $K$ 为首次成功所需的试验次数，包含成功的那一次。记 $q=1-p$。事件 $K=k$ 表示先失败 $k-1$ 次，再成功：

$$
P(K=k)=q^{k-1}p,\quad k=1,2,\ldots;\qquad P(K>m)=q^m,\quad m=0,1,\ldots.
$$

$$
\mathbb EK=\frac1p,\qquad \operatorname{Var}(K)=\frac{1-p}{p^2}.
$$

当 $0<p<1$ 时，对几何级数 $\sum_{k\ge0}q^k=(1-q)^{-1}$ 求导，得到 $\sum_{k\ge1}kq^{k-1}=(1-q)^{-2}$，所以 $\mathbb EK=p/(1-q)^2=1/p$。再求一次导数可得 $\mathbb E[K(K-1)]=2q/p^2$；代入 $K^2=K(K-1)+K$ 即得上面的方差。$p=1$ 时 $K=1$ 必然成立，上述数字特征公式仍成立。

本课程使用**从 1 开始**的约定。首次成功前的失败次数为 $K-1$，支撑集为 $0,1,\ldots$，期望为 $q/p$。无记忆性表示，在已失败 $m$ 次后，剩余等待次数的分布与重新开始相同，前提是 $P(K>m)>0$：

$$
P(K>m+n\mid K>m)=\frac{q^{m+n}}{q^m}=q^n=P(K>n).
$$

#### 例 2.3 — 最多进行十局的比赛（A2-Q1）

每局相互独立：Fischer 获胜、Spassky 获胜及平局的概率分别为 $0.4$、$0.3$ 和 $0.3$。首次出现胜局时比赛结束；若连续十局平局，整场比赛以平局结束。令 $F$ 表示 Fischer 获胜的事件，求该事件的概率与比赛局数 $D$ 的 PMF。

Fischer 可以在前 $k-1$ 局均平局后，于第 $k$ 局获胜，其中 $k=1,\ldots,10$。将这些互斥情况求和：

$$
P(F)=\sum_{k=1}^{10}(0.3)^{k-1}(0.4)=\frac{0.4(1-0.3^{10})}{0.7}\approx0.5714252.
$$

当 $D=k<10$ 时，前 $k-1$ 局平局，第 $k$ 局由任一选手获胜。当 $D=10$ 时，只要前九局平局就一定会进行第十局，**无论第十局结果是什么**：

$$
P(D=k)=\begin{cases}0.7(0.3)^{k-1},&k=1,\ldots,9,\\(0.3)^9,&k=10,\\0,&k\notin\{1,\ldots,10\}.\end{cases}
$$

末项同时包含第十局分出胜负和第十局仍为平局的情况；若写成 $0.7(0.3)^9$，就漏掉了后者。检验时，前九项之和为 $1-(0.3)^9$，加上末项得到 1。整场比赛平局的概率为 $(0.3)^{10}$，与 $P(D=10)$ 不同。

#### 例 2.4 — 有放回与无放回试钥匙（A2-Q2）

五把钥匙中有一把正确。若失败的钥匙被标记且不再尝试，正确钥匙在随机尝试顺序中的五个位置等可能。若每次独立地从全部五把钥匙中均匀选取，则每次成功概率均为 $1/5$。因此：

$$
P(K=k)=\frac15,\quad k=1,2,3,4,5;\qquad P(K=k)=\left(\frac45\right)^{k-1}\frac15,\quad k=1,2,\ldots.
$$

第一种模型对应无放回的随机顺序；第二种是几何分布。即使使用的是同一组实体钥匙，只要每次独立地从全部五把中选择，各次尝试仍然独立。

#### 2.2.3 泊松计数、数字特征、众数与近似

泊松变量描述参数为 $\lambda>0$ 的事件次数，支撑集从零开始。其均值与方差都等于 $\lambda$：

$$
P(X=k)=e^{-\lambda}\frac{\lambda^k}{k!},\quad k=0,1,\ldots;\qquad \mathbb EX=\operatorname{Var}(X)=\lambda.
$$

推导数字特征时，对求和指标换元：$\mathbb EX=\lambda\sum_{k\ge1}e^{-\lambda}\lambda^{k-1}/(k-1)!=\lambda$，并且 $\mathbb E[X(X-1)]=\lambda^2$。由 $X^2=X(X-1)+X$，得到方差 $\lambda^2+\lambda-\lambda^2=\lambda$。

利用相邻概率比 $p_X(k+1)/p_X(k)=\lambda/(k+1)$ 可判断 PMF 的增减。若 $\lambda$ 不是整数，众数为 $\lfloor\lambda\rfloor$；若 $\lambda=m$ 是正整数，则 $m-1$ 和 $m$ 是并列众数。这处理了 A2-Q5 中参数为整数时的端点情形。

令 $X_n\sim\operatorname{Binomial}(n,\lambda/n)$，固定 $k$，以下极限给出了泊松近似的由来：

$$
P(X_n=k)=\binom nk\left(\frac\lambda n\right)^k\left(1-\frac\lambda n\right)^{n-k}\longrightarrow e^{-\lambda}\frac{\lambda^k}{k!}.
$$

因此，当 $n$ 大、$p$ 小时，可以用 Poisson$(np)$ 近似 Binomial$(n,p)$。讲义的经验条件是 $n>100$ 且 $p<0.05$。近似泊松分布的方差为 $np$，精确二项分布的方差为 $np(1-p)$；当 $1-p$ 接近 1 时，两者更接近。

#### 例 2.5 — 保险公司亏损概率（A2-Q6；第二章例题）

保险公司向 $2{,}500$ 名参保者每人收取 12 美元；每死亡一人赔付 2,000 美元，各人死亡概率为 $0.002$。按照讲义的二项分布模型，假设各人死亡相互独立。令 $X$ 为死亡人数，则总保费为 $30{,}000$ 美元，利润为 $30{,}000-2{,}000X$ 美元。亏损恰好对应 $X\ge16$；$X=15$ 时利润为零。

$$
X\sim\operatorname{Binomial}(2500,0.002),\quad np=5,\qquad P(X\ge16)=1-\sum_{k=0}^{15}\binom{2500}{k}(0.002)^k(0.998)^{2500-k}.
$$

$$
P(X\ge16)\ \approx\ 1-\sum_{k=0}^{15}e^{-5}\frac{5^k}{k!}\ \approx\ 0.0000690082.
$$

精确二项分布尾概率约为 $0.0000674484$；两者不同是因为泊松表达式采用了近似。$X=15$ 时利润恰好为零，不属于亏损。

### 2.3 常见连续分布

#### 2.3.1 均匀分布

若 $X\sim U(a,b)$ 且 $a<b$，则支撑集 $(a,b)$ 内的区间概率与区间长度成正比。其密度、CDF 与数字特征为：

$$
f_X(x)=\begin{cases}\dfrac1{b-a},&a<x<b,\\0,&x\notin(a,b),\end{cases}\qquad F_X(x)=\begin{cases}0,&x\le a,\\\dfrac{x-a}{b-a},&a<x<b,\\1,&x\ge b.\end{cases}
$$

$$
\mathbb EX=\frac{a+b}{2},\qquad \operatorname{Var}(X)=\frac{(b-a)^2}{12}.
$$

推导数字特征时，在 $a$ 到 $b$ 上分别积分 $x/(b-a)$ 与 $x^2/(b-a)$，再用二阶矩减去均值的平方。若 $a\le c<d\le b$，则 $P(c<X<d)=(d-c)/(b-a)$。长度比公式依赖于均匀模型。

#### 2.3.2 指数分布与无记忆性

对 $T\sim\operatorname{Exp}(\lambda)$，这里使用速率参数 $\lambda>0$：速率越大，平均等待时间越短。指数分布是连续分布，支撑范围为非负时间。

$$
f_T(t)=\lambda e^{-\lambda t},\quad F_T(t)=1-e^{-\lambda t},\quad P(T>t)=e^{-\lambda t}\quad(t\ge0);\qquad \mathbb ET=\frac1\lambda,\quad\operatorname{Var}(T)=\frac1{\lambda^2}.
$$

当 $t<0$ 时，CDF 为 $0$。通过分部积分可得 $\mathbb ET=1/\lambda$ 与 $\mathbb E[T^2]=2/\lambda^2$，进而得到方差。速率为 $\lambda$ 的泊松过程在时长 $t$ 内的计数服从 $N(t)\sim\operatorname{Poisson}(\lambda t)$，相邻到达之间的时间服从指数分布；速率的时间单位应与 $t$ 一致。

一阶矩和二阶矩的分部积分步骤为：

$$
\mathbb ET=\left[-te^{-\lambda t}\right]_0^\infty+\int_0^\infty e^{-\lambda t}\,dt=\frac1\lambda,\qquad \mathbb E[T^2]=\frac2\lambda\mathbb ET=\frac2{\lambda^2}.
$$

无记忆性可由指数分布的生存函数推出。已经等待 $s$ 个时间单位后，额外等待时间仍服从原来的分布：

$$
P(T>s+t\mid T>s)=\frac{P(T>s+t)}{P(T>s)}=\frac{e^{-\lambda(s+t)}}{e^{-\lambda s}}=e^{-\lambda t}=P(T>t),\quad s,t\ge0.
$$

这一性质并不表示已经经过的时间会被“退回”；它描述的是在已经等待至今的条件下，额外等待时间的分布。

#### 例 2.6 — 打印任务与时间单位（A2-Q7）

按题述每小时 3 个的速率，将打印任务建模为泊松过程。平均等待时间为 $1/3$ 小时，即 20 分钟。5 分钟等于 $1/12$ 小时，因此：

$$
P(T\le1/12)=1-e^{-3(1/12)}=1-e^{-1/4}\approx0.22120.
$$

也可以使用每分钟 $3/60$ 的速率与 5 分钟的时间。题目给出刚刚到达一个任务，意味着从下一个到达间隔的起点开始计时。

#### 2.3.3 几何与指数等待时间的联系（A2-Q8）

设 $T\sim\operatorname{Exp}(\lambda)$，将时间划分为长度为 $\Delta>0$ 的区间。第一次到达所在区间的编号为 $K=\lceil T/\Delta\rceil$；$T=0$ 的概率为零。对 $k=1,2,\ldots$：

$$
\begin{aligned}
P(K=k)&=P((k-1)\Delta<T\le k\Delta)\\
&=e^{-\lambda(k-1)\Delta}-e^{-\lambda k\Delta}\\
&=(1-e^{-\lambda\Delta})(e^{-\lambda\Delta})^{k-1}.
\end{aligned}
$$

这是支撑集为 $1,2,\ldots$、参数为 $p=1-e^{-\lambda\Delta}$ 的几何分布。对单位长度区间，$\lceil T\rceil\sim\operatorname{Geometric}(1-e^{-\lambda})$。当 $\Delta$ 很小时，$p\approx\lambda\Delta$，将连续时间速率与每个区间的成功概率联系起来。几何变量记录区间编号，指数变量记录连续时间。

#### 2.3.4 正态分布、标准化与分位点

若 $X\sim N(\mu,\sigma^2)$，第二个参数是**方差**，因此 $\sigma>0$ 才是标准差。标准化将取值转换到统一的标准正态尺度：

$$
f_X(x)=\frac1{\sigma\sqrt{2\pi}}\exp\!\left[-\frac{(x-\mu)^2}{2\sigma^2}\right],\qquad Z=\frac{X-\mu}{\sigma}\sim N(0,1).
$$

$$
\phi(z)=\frac1{\sqrt{2\pi}}e^{-z^2/2},\qquad \Phi(z)=P(Z\le z)=\int_{-\infty}^z\phi(t)\,dt,\qquad \Phi(-z)=1-\Phi(z).
$$

标准正态密度关于原点对称，因此 $\mathbb EZ=0$。由 $\phi\prime(z)=-z\phi(z)$，分部积分得到二阶矩：

$$
\mathbb E[Z^2]=\int_{-\infty}^{\infty}z^2\phi(z)\,dz=\left[-z\phi(z)\right]_{-\infty}^{\infty}+\int_{-\infty}^{\infty}\phi(z)\,dz=1.
$$

因此，由仿射变换公式，$X=\mu+\sigma Z$ 的均值为 $\mu$，方差为 $\sigma^2$。

由对称性与标准化可得 $F_X(x)=\Phi((x-\mu)/\sigma)$。$X$ 的均值和方差分别为 $\mu$ 与 $\sigma^2$。若 $\Phi(z_\alpha)=\alpha$，则 $X$ 的左尾 $\alpha$ 分位点为 $\mu+\sigma z_\alpha$；右尾概率为 $\alpha$ 对应的则是 $z_{1-\alpha}$。

$$
P(a<X<b)=\Phi\!\left(\frac{b-\mu}{\sigma}\right)-\Phi\!\left(\frac{a-\mu}{\sigma}\right),\qquad P(X>x)=1-\Phi\!\left(\frac{x-\mu}{\sigma}\right).
$$

正态变量是连续变量，将区间的严格端点改为包含端点不会改变概率。考试会提供必要的标准正态分布概率值，但标准化方法与相关公式需要自行掌握。

#### 例 2.7 — 收入区间与左尾分位点（A3-Q1）

家庭收入 $X$ 服从正态分布，均值为 900、标准差为 200。对 600 到 1,200 的区间，标准化后的端点为 $-1.5$ 和 $1.5$：

$$
P(600<X<1200)=\Phi(1.5)-\Phi(-1.5)=2\Phi(1.5)-1\approx0.86639.
$$

对收入最低的 3%，求解 $P(X\le c)=0.03$。若 $z_{0.03}=\Phi^{-1}(0.03)\approx-1.88079$，则收入阈值为：

$$
c=900+200z_{0.03}\approx523.84.
$$

因此，指定区间约占 86.64%，收入阈值约为 523.84 个货币单位。左尾分位点为负这一点很重要：它使阈值低于均值。

#### 例 2.8 — 根据事件概率反求正态均值（A3-Q2）

设 $X\sim N(\mu,\sigma^2)$，其中 $\sigma>0$。方程 $y^2+4y+X=0$ 无实根当且仅当判别式为负，即 $16-4X<0$，也就是 $X>4$。正态分布以 $\mu$ 为对称中心，因此：

$$
P(X>4)=\frac12\quad\Longrightarrow\quad\boxed{\mu=4}.
$$

先将代数条件转化为随机事件，再考虑标准化；50% 的右尾概率可直接确定均值。

#### 例 2.8A — 由正态尾概率反求标准差（A3-Q3）

设成绩 $X\sim N(72,\sigma^2)$，且 $P(X>96)=0.023$。先将右尾概率转化为左尾分位点，再使用所得标准差计算成绩位于 60 至 84 之间的概率：

$$
\Phi\!\left(\frac{96-72}{\sigma}\right)=0.977,\qquad z_{0.977}=\Phi^{-1}(0.977)\approx1.99539,\qquad \sigma=\frac{24}{z_{0.977}}\approx12.02770.
$$

$$
P(60<X<84)=\Phi\!\left(\frac{12}{\sigma}\right)-\Phi\!\left(-\frac{12}{\sigma}\right)=2\Phi\!\left(\frac{12}{\sigma}\right)-1\approx0.68157.
$$

若将题目给出的 2.3% 视为四舍五入后的百分比，查标准正态分布表可取 $z\approx2$，得到 $\sigma\approx12$ 和概率 $2\Phi(1)-1\approx0.68269$。这两个结果的微小差异来自对已知尾概率的取舍。

### 2.4 随机变量变换与函数的期望

#### 2.4.1 三类变换与先确定支撑集

设 $Y=g(X)$。讲义讨论三种情况：离散变量变为离散变量、连续变量变为离散变量、连续变量变为连续变量。首先确定 $Y$ 的可能取值，并识别同一个输出可能由多少个原始取值产生。

对离散变量 $X$，把所有原像的概率相加。若 $X$ 连续而 $Y$ 离散，则在映射到每个输出值的完整区域上对原始密度积分：

$$
p_Y(y)=\sum_{x:\,g(x)=y}p_X(x),\qquad P(Y=y)=\int_{\{x:\,g(x)=y\}}f_X(x)\,dx.
$$

当原像包含一个区间时，第二个积分可以为正：例如，把连续测量值按阈值分类后会产生离散类别。单点零概率性质 $P(X=x)=0$ 适用于每个输入点，不一定适用于输出类别。

#### 例 2.9 — 合并原像（第二章例 2.13）

设 $X$ 分别以概率 $0.2,0.3,0.1,0.4$ 取 $-1,0,1,2$，令 $Y=(X-1)^2$。原始取值 $0$ 和 $2$ 都映射到 $Y=1$，因此需要相加其概率：

$$
P(Y=0)=0.1,\qquad P(Y=1)=0.3+0.4=0.7,\qquad P(Y=4)=0.2.
$$

所得概率质量之和为 1。若只保留一个原像，将会遗漏概率。

#### 2.4.2 分布函数法与变量代换法

对连续变量 $Y$，一般从 $F_Y(y)=P(g(X)\le y)$ 出发。将该事件转化为 $X$ 的取值集合，积分或使用 $F_X$，再在可导处求导。需要写明新支撑集外的 CDF 或密度。

对可微的一对一分支，设逆函数为 $x=h(y)$ 且导数非零，逆函数导数的绝对值反映区间的压缩或拉伸。对分段单调变换，需要把原支撑集内每个满足条件的正则根 $x_i$ 的贡献相加：

$$
f_Y(y)=f_X(h(y))\left|h'(y)\right|,\qquad f_Y(y)=\sum_{x_i:\,g(x_i)=y}\frac{f_X(x_i)}{|g'(x_i)|}.
$$

递减变换时，绝对值保证密度非负。这些密度公式用于分支正则的区域，不能自动包含点质量：若 $g$ 在具有正概率的输入区域上为常数，必须单独计算相应概率质量。

#### 例 2.10 — 递减变换（第二章例 2.15）

网络速度 $X$ 在 $(2,4)$ 兆比特每秒上服从均匀分布；传输 100 兆比特文件所需时间为 $Y=100/X$ 秒。该变换递减，值域为 $(25,50)$。其逆函数为 $x=100/y$，因而 $|dx/dy|=100/y^2$：

$$
f_Y(y)=\frac12\frac{100}{y^2}=\frac{50}{y^2},\quad 25<y<50;\qquad \int_{25}^{50}\frac{50}{y^2}\,dy=1.
$$

在 $(25,50)$ 外密度为零。计算均值时，直接对 $X$ 的函数积分比再次推导公式更简洁：

$$
\mathbb EY=\mathbb E\!\left[\frac{100}{X}\right]=\frac12\int_2^4\frac{100}{x}\,dx=50\log2\approx34.6574.
$$

结果的单位是秒。均匀变量的倒数通常不服从均匀分布。

#### 例 2.11 — 非单调变换（A3-Q6）

设 $Z\sim N(0,1)$，$Y_1=|Z|$，$Y_2=2Z^2+1$。第一个变量的支撑范围为 $y\ge0$，第二个为 $y\ge1$。当 $y>0$ 时，$Z=y$ 和 $Z=-y$ 都会映射到 $Y_1=y$：

$$
f_{Y_1}(y)=\phi(y)+\phi(-y)=\sqrt{\frac2\pi}e^{-y^2/2},\qquad y>0.
$$

当 $y<0$ 时密度为零。对 $Y_2$，当 $y>1$ 时，事件 $2Z^2+1\le y$ 对应区间 $-\sqrt{(y-1)/2}\le Z\le\sqrt{(y-1)/2}$。因此：

$$
F_{Y_2}(y)=2\Phi\!\left(\sqrt{\frac{y-1}{2}}\right)-1,\qquad f_{Y_2}(y)=\frac{e^{-(y-1)/4}}{2\sqrt{\pi}\sqrt{y-1}},\qquad y>1.
$$

当 $y\le1$ 时 CDF 为 $0$，当 $y<1$ 时密度为 $0$。密度在端点处的取值不改变分布。这两个结果都依赖于平方或绝对值变换的两个分支。

#### 2.4.3 无须先求变换密度的期望计算

若题目要求的是 $\mathbb E[g(X)]$，而不是 $g(X)$ 的分布，只需在期望存在时对 $g(x)$ 按原 PMF 求和，或按原 PDF 积分。该方法有时称为“无意识统计学家法则”；第二章已经给出了这一计算规则。

#### 例 2.12 — 由随机直径求面积期望（A3-Q4）

设圆盘直径 $D\sim U(a,b)$，其中 $0\le a<b$。半径是 $D/2$，所以面积为 $A=\pi D^2/4$。先计算 $\mathbb E[D^2]$，再乘以 $\pi/4$：

$$
\mathbb E[D^2]=\frac1{b-a}\int_a^b d^2\,dd=\frac{a^2+ab+b^2}{3},\qquad \boxed{\mathbb EA=\frac\pi{12}(a^2+ab+b^2)}.
$$

若误用均值的平方，就会把 $\mathbb E[D^2]$ 替换成 $(\mathbb ED)^2$，通常漏掉正的方差项。

#### 2.4.4 概率积分变换及逆变换

若 $X$ 的 CDF $F_X$ 连续，概率积分变换给出 $U=F_X(X)\sim U(0,1)$。当 $F_X$ 在其支撑范围上严格递增且可逆时，固定 $0<u<1$ 即可理解主要推导：

$$
P(U\le u)=P(F_X(X)\le u)=P\!\left(X\le F_X^{-1}(u)\right)=F_X(F_X^{-1}(u))=u.
$$

反过来，对可逆的 CDF $F$，若 $U\sim U(0,1)$，则 $F^{-1}(U)$ 的 CDF 为 $F$。对更一般的 CDF，可使用广义逆函数 $F^{-1}(u)=\inf\{x:F(x)\ge u\}$。第二章引入的逆变换关系在范围内，第四章模拟内容则超出已公布范围。

#### 例 2.13 — 标准正态 CDF 的取值服从均匀分布（A3-Q5）

对 $Z\sim N(0,1)$，标准正态 CDF $\Phi$ 连续。因此 $U=\Phi(Z)\sim U(0,1)$，由均匀分布的数字特征可得：

$$
\mathbb E[\Phi(Z)]=\mathbb EU=\frac12,\qquad \operatorname{Var}(\Phi(Z))=\operatorname{Var}(U)=\frac1{12}.
$$

这里的随机变量是把随机输入代入 CDF 后得到的值，而不是固定数值 $z$ 处的常数 $\Phi(z)$。

#### 例 2.14 — 递减变换也服从均匀分布（A3-Q7）

设 $X\sim\operatorname{Exp}(2)$，令 $U=e^{-2X}$。忽略概率为零的端点，其值域为 $(0,1)$。由于该指数函数随 $X$ 递减，对 $0<u<1$：

$$
P(U\le u)=P\!\left(X\ge-\frac12\log u\right)=e^{-2(-\frac12\log u)}=u.
$$

因此 $U\sim U(0,1)$，且 $1-U$ 也在 $(0,1)$ 上服从均匀分布。第二个变量恰好为 $F_X(X)=1-e^{-2X}$，也可以直接使用概率积分变换。

#### 2.4.5 凸性与 Jensen 不等式

若函数 $g$ 在某区间上、任意插值点处的函数值不大于相应两个函数值的插值，则其在该区间上为凸函数。凹函数满足反向不等式。若二阶可微函数在整个区间上满足 $g^{\prime\prime}(x)\ge0$，则在该区间上为凸函数；若 $g^{\prime\prime}(x)\le0$，则为凹函数。

$$
g(tx+(1-t)y)\le tg(x)+(1-t)g(y),\qquad 0\le t\le1.
$$

若 $X$ 在该区间上取值，且相关期望存在，Jensen 不等式比较“均值的函数”与“函数的均值”。下列第一个不等式用于凸函数 $g$，第二个用于凹函数 $g$：

$$
g(\mathbb EX)\le\mathbb E[g(X)],\qquad g(\mathbb EX)\ge\mathbb E[g(X)].
$$

对可微凸函数，可以利用其在 $\mu=\mathbb EX$ 处的切线推导：$g(x)\ge g(\mu)+g\prime(\mu)(x-\mu)$。两边取期望后，最后一项为零，从而得到 $\mathbb E[g(X)]\ge g(\mu)$。一般形式还适用于并非处处可微的凸函数，例如 $|x|$。

$$
\mathbb E[X^2]\ge(\mathbb EX)^2,\qquad \mathbb E|X|\ge|\mathbb EX|,\qquad \mathbb E[\log X]\le\log\mathbb EX\quad(X>0).
$$

最后一个比较使用 $\log x$ 在 $(0,\infty)$ 上的凹性，并假设相关期望有定义。仿射函数 $g$ 取等号；严格凸或严格凹函数在 $X$ 非常数且相关期望有限时给出严格不等式。

#### 例 2.15 — 用均匀变量检查不等式

作为讲义不等式的直接示例，取 $X\sim U(0,1)$、$g(x)=\log x$。对数函数是凹函数，并且：

$$
\mathbb E[\log X]=\int_0^1\log x\,dx=-1,\qquad \log(\mathbb EX)=\log\!\left(\frac12\right)=-\log2\approx-0.6931.
$$

因此 $\mathbb E[\log X]<\log(\mathbb EX)$，方向与不等式一致。尽管 $\log x$ 在零附近趋于负无穷，但这里的积分有限。

#### 2.4.6 KL 散度与 Jensen 不等式的证明

对概率密度 $p$ 和 $q$，库尔贝克—莱布勒散度（Kullback-Leibler Divergence，KL 散度），又称相对熵，定义为：

$$
D_{\mathrm{KL}}(p\Vert q)=\int p(x)\log\frac{p(x)}{q(x)}\,dx\ge0.
$$

使用通常约定：$p=0$ 处的积分项取零；若 $q=0$ 的区域具有正的 $p$ 概率，则散度为 $+\infty$。等号成立当且仅当两个密度几乎处处相等。KL 散度衡量分布之间的差异，但一般不具有对称性。

当两个密度在共同支撑集 $S$ 上为正，且各自在该集合上积分为 1 时，讲义中的证明最直观。令 $X$ 的密度为 $p$，再设 $R=q(X)/p(X)$，则 $\mathbb E_pR=\int_Sq(x)\,dx=1$。由于 $-\log$ 为凸函数，Jensen 不等式给出：

$$
D_{\mathrm{KL}}(p\Vert q)=\mathbb E_p[-\log R]\ge-\log(\mathbb E_pR)=-\log1=0.
$$

更一般地，当支撑范围不同时，$\mathbb E_p[q(X)/p(X)]=\int_{\{p>0\}}q(x)\,dx\le1$，不一定等于 $1$。若 $q=0$ 的区域具有正的 $p$ 概率，散度为无穷大；否则所得下界仍非负。注意支撑范围才能避免对该积分作出不成立的化简。

#### 例 2.16 — 非对称的散度

作为讲义定义的示例，令 $p(x)=1$、$q(x)=2x$，两者都在 $(0,1)$ 上定义，在其他位置取零。两者均积分为 1，并在共同区间内部为正。直接积分得到：

$$
D_{\mathrm{KL}}(p\Vert q)=\int_0^1\log\frac1{2x}\,dx=1-\log2\approx0.30685,\qquad D_{\mathrm{KL}}(q\Vert p)=\int_0^1 2x\log(2x)\,dx=\log2-\frac12\approx0.19315.
$$

两个结果都非负，但数值不同。本例是对讲义定义的补充说明，非作业原题。

#### 2.4.7 讲义中简要提到的其他分布

按讲义的简要介绍识别这些模型即可：超几何变量描述从有限总体等可能地无放回抽样时的成功次数；负二项变量描述独立重复试验达到固定成功次数时的试验次数或失败次数，需看清采用哪一种约定；beta 变量在单位区间上取值。标准正态变量的平方服从自由度为 1 的卡方分布（Chi-squared Distribution）。

独立指数等待时间之和所形成的整数形状参数 Gamma 分布，在考试范围内的第三章内容中还会进一步推导。

## 3. 第三章：联合分布

本章同时研究多个随机变量。核心问题包括读取联合分布、求边缘分布和条件分布、刻画变量之间的关系，以及分析随机变量的和。考试范围至讲义标注的 Page 58，包含该页。

### 3.1 联合分布、边缘分布与条件分布

#### 两个随机变量的分布

联合累积分布函数（Cumulative Distribution Function，CDF）记录两个阈值同时满足的概率。联合概率质量函数（Probability Mass Function，PMF）用于离散变量对；联合概率密度函数（Probability Density Function，PDF）用于连续变量对：

$$
F_{XY}(x,y)=P(X\le x,Y\le y),\qquad p_{XY}(x,y)=P(X=x,Y=y),\qquad P((X,Y)\in A)=\iint_A f_{XY}(x,y)\,dx\,dy.
$$

联合 CDF 在每个坐标上单调不减且右连续；任一坐标趋于负无穷时极限为零，两个坐标都趋于正无穷时极限为 1。若存在连续的联合密度：

$$
F_{XY}(x,y)=\int_{-\infty}^{x}\int_{-\infty}^{y}f_{XY}(u,v)\,dv\,du,\qquad f_{XY}(x,y)=\frac{\partial^2}{\partial x\,\partial y}F_{XY}(x,y).
$$

混合偏导公式适用于密度连续且相应导数存在的点。

联合 PMF 或 PDF 非负，且求和或积分为 1。支撑集是可能产生概率的区域，密度在支撑集外为零。密度值不是单个点的概率。

求边缘分布时，对另一个变量求和或积分。边缘 CDF 也可通过令另一变量的阈值趋于正无穷得到：

$$
p_X(x)=\sum_y p_{XY}(x,y),\quad f_X(x)=\int_{-\infty}^{\infty}f_{XY}(x,y)\,dy,\quad F_X(x)=\lim_{y\to\infty}F_{XY}(x,y).
$$

交换 $X$ 和 $Y$ 的角色即可得到另一边缘分布。连续情形应在实际支撑集上积分；一个变量的允许范围可能依赖另一个变量。例如，对于区域 $0<x<y<1$，固定 $x$ 时有 $x<y<1$，固定 $y$ 时有 $0<x<y$。

对可积的函数 $g(X,Y)$，可直接利用联合分布计算期望：

$$
\mathbb E[g(X,Y)]=\sum_x\sum_y g(x,y)p_{XY}(x,y)\quad\text{or}\quad\iint_D g(x,y)f_{XY}(x,y)\,dx\,dy.
$$

矩形区域概率可由容斥原理得到。对 $a<b$、$c<d$：

$$
P(a<X\le b,c<Y\le d)=F_{XY}(b,d)-F_{XY}(a,d)-F_{XY}(b,c)+F_{XY}(a,c).
$$

对每个矩形，上式的值都必须非负。仅在每个变量上分别单调不减，还不足以保证它是合法的联合 CDF。对于 $X+Y\le1$ 等非矩形事件，应先将事件区域与支撑集求交，再在交集上积分。

#### 给定一个变量后的条件分布

对离散变量对，条件 PMF 等于联合概率质量除以条件变量在该取值处的概率质量。对存在联合密度的变量对，在边缘密度为正的取值处使用类似的密度比值：

$$
p_{X\mid Y}(x\mid y)=\frac{p_{XY}(x,y)}{p_Y(y)},\qquad f_{X\mid Y}(x\mid y)=\frac{f_{XY}(x,y)}{f_Y(y)},\qquad f_{XY}(x,y)=f_{X\mid Y}(x\mid y)f_Y(y).
$$

虽然连续变量 $Y$ 满足 $P(Y=y)=0$，但条件密度可以通过密度之比定义。直观上，可以先以 $y$ 附近一个很窄的区间为条件，再让区间宽度趋于零。对每个允许的固定 $y$，所得条件密度在其条件支撑集上的积分应为 1。

#### 例 3.1：归一化与三角形区域概率

**来源：** A3-Q8。设 $f_{XY}(x,y)=k e^{-(3x+4y)}$，其中 $x,y>0$；其余位置密度为零。求 $k$、联合 CDF 与 $P(X+Y\le1)$。

在第一象限归一化。所得密度可分解为 $x$ 的 Exp$(3)$ 密度与 $y$ 的 Exp$(4)$ 密度：

$$
1=k\int_0^\infty e^{-3x}\,dx\int_0^\infty e^{-4y}\,dy=\frac{k}{12},\qquad k=12,\qquad f_{XY}(x,y)=3e^{-3x}\,4e^{-4y}.
$$

因此，当 $x,y>0$ 时有下式；若任一阈值非正，则联合 CDF 为零：

$$
F_{XY}(x,y)=(1-e^{-3x})(1-e^{-4y}).
$$

事件 $X+Y\le1$ 对应第一象限中的一个三角形。先对 $y$ 积分：

$$
\begin{aligned}
P(X+Y\le1)&=\int_0^1\int_0^{1-x}12e^{-3x-4y}\,dy\,dx\\
&=\int_0^1 3e^{-3x}\bigl(1-e^{-4(1-x)}\bigr)\,dx\\
&=1-4e^{-3}+3e^{-4}\approx0.85580.
\end{aligned}
$$

$y$ 的上界是 $1-x$，不是 $1$：积分区域必须同时满足支撑集与事件条件。结果位于 $[0,1]$，符合概率的取值范围。

#### 例 3.2：边缘密度与条件密度

**来源：** A3-Q9；条件分布部分是对原题的扩展。设 $f_{XY}(x,y)=e^{-y}$，其中 $0<x<y<\infty$；其余位置密度为零。求两个边缘密度，并描述给定 $Y=y$ 时 $X$ 的分布。

$$
f_X(x)=\int_x^\infty e^{-y}\,dy=e^{-x}\quad(x>0),\qquad f_Y(y)=\int_0^y e^{-y}\,dx=ye^{-y}\quad(y>0).
$$

当 $y>0$ 时，除以 $f_Y(y)$ 并保留条件支撑范围：

$$
f_{X\mid Y}(x\mid y)=\frac{e^{-y}}{ye^{-y}}=\frac1y,\quad 0<x<y;\qquad X\mid Y=y\sim U(0,y),\quad \mathbb E[X\mid Y=y]=\frac y2.
$$

条件支撑范围会随另一个变量的观测值改变。这也直观地表明两个变量并不独立。

#### 例 3.3：由条件密度还原联合密度

**来源：** A3-Q10。设 $f_Y(y)=5y^4$，其中 $0<y<1$；给定 $Y=y$ 时，$f_{X\mid Y}(x\mid y)=3x^2/y^3$，其中 $0<x<y<1$。求 $P(X>1/2)$。

两个密度相乘，得到 $f_{XY}(x,y)=15x^2y$，范围为 $0<x<y<1$。目标区域还要求 $x>1/2$，因此 $1/2<y<1$ 且 $1/2<x<y$：

$$
P(X>1/2)=\int_{1/2}^{1}\int_{1/2}^{y}15x^2y\,dx\,dy=\frac{47}{64}=0.734375.
$$

条件密度与边缘密度相乘得到联合密度。确定积分限之前，先画出支撑区域。

### 3.2 独立性、协方差、相关系数与线性预测

#### 独立性与完整支撑集

$X$ 与 $Y$ 独立表示知道一个变量的值不会改变另一个变量的分布。联合 CDF 必须对每一对实数阈值都能分解。在离散模型中检验联合 PMF；存在联合密度时，检验联合 PDF 几乎处处是否可分解：

$$
F_{XY}(x,y)=F_X(x)F_Y(y),\qquad p_{XY}(x,y)=p_X(x)p_Y(y),\qquad f_{XY}(x,y)=f_X(x)f_Y(y).
$$

对于两个以上变量，相互独立要求联合 CDF 对所有阈值组合都能分解；两两独立本身还不够。

检验密度时应包含它为零的区域。即使在三角形区域内部有 $f_{XY}(x,y)=g(x)h(y)$，也不能自动推出整个平面上的密度可分解：支撑集限制可能将两个变量联系起来。若 $X$ 与 $Y$ 独立，则相关函数可积时，其乘积期望也可分解：

$$
X\perp Y\quad\Longrightarrow\quad \mathbb E[g(X)h(Y)]=\mathbb E[g(X)]\mathbb E[h(Y)].
$$

#### 例 3.4：补全独立变量的联合 PMF

**来源：** A4-Q1。独立变量 $X$、$Y$ 的联合 PMF 如下，求 $a,b,c$：

$$
\begin{array}{c|ccc}
&y_1&y_2&y_3\\\hline
x_1&a&1/9&c\\
x_2&1/9&b&1/3
\end{array}
$$

独立性使每个 $2\times2$ 子表的交叉乘积相等。由已知元素得到 $ab=1/81$、$bc=1/27$，因此 $b>0$。归一化给出 $a+b+c=4/9$。代入可得：

$$
a=\frac1{81b},\quad c=\frac1{27b},\quad b+\frac4{81b}=\frac49\quad\Longrightarrow\quad(9b-2)^2=0.
$$

$$
\boxed{a=\frac1{18},\qquad b=\frac29,\qquad c=\frac16.}
$$

补全后的所有概率非负且总和为 1，并且每一列中第一行的值均为第二行的一半。这两个检查都与所得结果一致。

#### 协方差与相关系数

协方差衡量两个变量相对各自均值的共同变化。相关系数用两个标准差对协方差进行标准化，因此可以不受计量单位影响地衡量线性关系的方向与强弱：

$$
\operatorname{Cov}(X,Y)=\mathbb E[(X-\mathbb EX)(Y-\mathbb EY)]=\mathbb E[XY]-\mathbb EX\,\mathbb EY,\qquad \rho_{XY}=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}.
$$

上述公式假设二阶矩有限；$\rho_{XY}$ 还要求 $\sigma_X,\sigma_Y>0$。协方差具有对称性和双线性，因此常数可以提出，和式可以逐项展开：

$$
\begin{aligned}
\operatorname{Cov}(aX+b,cY+d)&=ac\operatorname{Cov}(X,Y),\\
\operatorname{Var}(aX+bY)&=a^2\operatorname{Var}(X)+b^2\operatorname{Var}(Y)+2ab\operatorname{Cov}(X,Y),\\
\operatorname{Cov}(aX+bY,cX+dY)&=ac\operatorname{Var}(X)+bd\operatorname{Var}(Y)+(ad+bc)\operatorname{Cov}(X,Y),\\
\operatorname{Var}\!\left(\sum_i a_iX_i\right)&=\sum_i a_i^2\operatorname{Var}(X_i)+2\sum_{i<j}a_ia_j\operatorname{Cov}(X_i,X_j).
\end{aligned}
$$

只要期望存在，期望的线性性质不要求独立。将和的方差直接写成方差之和，则要求交叉协方差项为零。独立可以推出协方差为零，但仅凭协方差为零不能推出独立。

#### 例 3.5：不相关但不独立

**来源：** A4-Q4。设 $f_{XY}(x,y)=1$，其中 $|y|<x<1$ 且 $x>0$；其余位置密度为零。求均值、协方差，并判断是否独立。

支撑集是一个三角形。固定 $x$ 时，$y$ 从 $-x$ 取到 $x$；固定 $y$ 时，$x$ 从 $|y|$ 取到 $1$。因此：

$$
f_X(x)=\int_{-x}^{x}1\,dy=2x\quad(0<x<1),\qquad f_Y(y)=\int_{|y|}^{1}1\,dx=1-|y|\quad(|y|<1).
$$

由对称性可得 $\mathbb EY=0$；计算 $\mathbb E[XY]$ 时，被积函数关于 $y$ 为奇函数。直接积分得到：

$$
\mathbb EX=\int_0^1 2x^2\,dx=\frac23,\qquad \mathbb EY=0,\qquad \mathbb E[XY]=\int_0^1\int_{-x}^x xy\,dy\,dx=0,\qquad \operatorname{Cov}(X,Y)=0.
$$

进一步可得 $\operatorname{Var}(X)=1/18$、$\operatorname{Var}(Y)=1/6$，所以相关系数有定义且为零。但支撑集使 $\{X<1/4,Y>1/2\}$ 不可能发生，而两个事件分别具有正的边缘概率：

$$
P(X<1/4,Y>1/2)=0,\qquad P(X<1/4)P(Y>1/2)=\frac1{16}\cdot\frac18=\frac1{128}>0.
$$

因此，这两个变量不相关但不独立。这里比较的是具有正概率的事件区域，而不是只比较密度在某一个点上的取值。

#### 例 3.6：线性组合的相关系数

**来源：** A4-Q2。设 $X,Y\sim\operatorname{Poisson}(\lambda)$ 且相互独立，其中 $\lambda>0$，定义 $U=2X+Y$、$V=2X-Y$。由于两个变量的方差均为 $\lambda$ 且协方差为零：

$$
\operatorname{Var}(U)=5\lambda,\qquad\operatorname{Var}(V)=5\lambda,\qquad\operatorname{Cov}(U,V)=4\lambda-\lambda=3\lambda,\qquad\boxed{\rho_{UV}=\frac35}.
$$

在 A4-Q3 中，若 $X$ 为正面次数，则反面次数始终满足 $Y=n-X$。因此只要方差为正，就有 $\operatorname{Cov}(X,Y)=-\operatorname{Var}(X)$、$\rho_{XY}=-1$。若各次抛掷独立且正面概率同为 $0<p<1$，则 $\operatorname{Cov}(X,Y)=-np(1-p)$；公平硬币对应特例 $p=1/2$。

#### 相关系数为何有界：最佳线性预测

**来源：** 第三章讲义标注的第 35—36 页。用 $a+bX$ 近似 $Y$ 时，最小化均方误差（Mean Squared Error，MSE）。将均值部分与中心化部分拆开：

$$
\mathbb E[(Y-a-bX)^2]=(\mathbb EY-a-b\mathbb EX)^2+\operatorname{Var}(Y)+b^2\operatorname{Var}(X)-2b\operatorname{Cov}(X,Y).
$$

当 $\operatorname{Var}(X)>0$ 时，先取 $a=\mathbb EY-b\mathbb EX$ 消去均值平方项。对剩余的关于 $b$ 的二次式求导，得到：

$$
b_*=\frac{\operatorname{Cov}(X,Y)}{\operatorname{Var}(X)},\qquad a_*=\mathbb EY-b_*\mathbb EX,\qquad\widehat Y=\mathbb EY+b_*(X-\mathbb EX).
$$

若 $\operatorname{Var}(Y)>0$ 也成立，最小值为：

$$
\min_{a,b}\operatorname{MSE}=\operatorname{Var}(Y)-\frac{\operatorname{Cov}(X,Y)^2}{\operatorname{Var}(X)}=\operatorname{Var}(Y)(1-\rho_{XY}^2)\ge0.
$$

因此 $-1\le\rho_{XY}\le1$。$|\rho_{XY}|$ 越接近 1，最佳线性预测误差相对于 $\operatorname{Var}(Y)$ 越小；接近 $-1$ 的负相关表示很强的负线性关系。

### 3.3 条件期望与全期望公式

对固定的 $y$，条件期望是用条件分布对 $X$ 的可能取值进行加权平均的结果。它可以随 $y$ 变化；若将这个函数记为 $g(y)$，则 $\mathbb E[X\mid Y]=g(Y)$ 本身是随机变量：

$$
g(y)=\mathbb E[X\mid Y=y]=\sum_x x\,p_{X\mid Y}(x\mid y)\quad\text{or}\quad\int_{-\infty}^\infty x f_{X\mid Y}(x\mid y)\,dx.
$$

第一个表达式用于离散条件分布，第二个用于条件密度。假设 $X$ 可积。全期望公式再根据 $Y$ 的分布对条件均值取平均：

$$
\mathbb EX=\mathbb E[\mathbb E(X\mid Y)]=\sum_y\mathbb E[X\mid Y=y]p_Y(y)\quad\text{or}\quad\int\mathbb E[X\mid Y=y]f_Y(y)\,dy.
$$

若 $X$ 与 $Y$ 独立，则 $X$ 的条件分布与边缘分布相同，并且 $\mathbb E[X\mid Y]=\mathbb EX$ 几乎必然成立。对收益 $Z=h(X,Y)$，先用 $\mathbb E[Z\mid X=x]=\int h(x,y)f_{Y\mid X}(y\mid x)\,dy$ 计算，再对 $X$ 取平均。

#### 例 3.7：分段商店利润

**来源：** A4-Q6。每周进货量 $X$ 与需求量 $Y$ 相互独立，均服从 $[10,20]$ 上的均匀分布。店内库存每售出一件赚取 1,000 元；需求超过库存时，额外从其他商店采购的每件商品赚取 500 元。建立利润 $Z$ 的表达式，求 $\mathbb E[Z\mid X=x]$，再求 $\mathbb EZ$。

对作业题意的解释：500 元利润适用于额外采购的商品；后续讲义中的相同例 3.17 明确采用这一解释。此处引用后续例题仅为澄清题意，不改变已公布的考试范围。

$$
Z=\begin{cases}1000Y,&Y\le X,\\1000X+500(Y-X)=500(X+Y),&Y>X.\end{cases}
$$

由于独立，$Y\mid X=x$ 仍在 $[10,20]$ 上服从均匀分布。对 $10\le x\le20$，在 $y=x$ 处分开计算条件积分：

$$
\begin{aligned}
\mathbb E[Z\mid X=x]&=\frac1{10}\left[\int_{10}^{x}1000y\,dy+\int_x^{20}500(x+y)\,dy\right]\\
&=5000+1000x-25x^2.
\end{aligned}
$$

最后，$\mathbb EX=15$、$\mathbb E[X^2]=(10^2+10\cdot20+20^2)/3=700/3$，因此：

$$
\mathbb EZ=5000+1000\mathbb EX-25\mathbb E[X^2]=\boxed{\frac{42500}{3}\approx14166.67}.
$$

结果的单位为元/周。作为核对，当 $x=10$ 和 $x=20$ 时，条件期望分别为 12,500 元和 15,000 元。

#### 例 3.8：重新开始的试验

**来源：** 第三章例 3.11，讲义标注的第 41—42 页。矿工以相同概率选择三扇门：门 1 经 3 小时到达安全处，门 2 和门 3 分别经 5 小时和 7 小时回到起点。假设每次返回后仍按相同规则选择。求到达安全处的期望时间。

设总期望时间为 $m$，按第一次选择分类。任一回到起点的分支中，剩余期望时间仍为 $m$：

$$
m=\frac13\bigl[3+(5+m)+(7+m)\bigr]=5+\frac23m\qquad\Longrightarrow\qquad\boxed{m=15}.
$$

平均时间为 15 小时。只有回到起点的分支需要加上未知的剩余期望时间；到达安全处的分支已经结束。

### 3.4 多个随机变量的函数与随机变量之和

#### 分布函数法与卷积

若 $T=g(X,Y)$ 且变量对的联合密度为 $f_{XY}$，先考虑事件 $g(X,Y)\le t$。在该区域上对联合密度积分得到 $F_T(t)$；在 CDF 可导处对它求导，可得到密度。对于常见的 $S=X+Y$：

$$
\begin{aligned}
F_S(s)&=\int_{-\infty}^{\infty}\int_{-\infty}^{s-x}f_{XY}(x,y)\,dy\,dx,\\
f_S(s)&=\int_{-\infty}^{\infty}f_{XY}(x,s-x)\,dx,\qquad p_S(k)=\sum_xp_{XY}(x,k-x).
\end{aligned}
$$

最后一个公式用于离散变量对。若变量独立，可以将联合密度或 PMF 替换为边缘分布的乘积，得到连续与离散卷积公式。积分或求和范围必须同时满足两个变量的支撑条件。

#### 例 3.9：两个均匀变量的和

**来源：** A4-Q5。设独立的 $X,Y\sim U(0,1)$，令 $T=X+Y$。固定 $t$ 时，被积函数为 1 的条件是 $0<x<1$ 且 $0<t-x<1$，因此：

$$
f_T(t)=\int_{\max(0,t-1)}^{\min(1,t)}1\,dx,\qquad 0<t<2.
$$

$$
f_T(t)=\begin{cases}
t,&0<t\le1,\\
2-t,&1<t<2,\\
0,&t\notin(0,2).
\end{cases}
$$

密度呈三角形，必须分两段，因为允许的积分区间在 $t=1$ 处发生变化。快速检查：$\int_0^1t\,dt+\int_1^2(2-t)\,dt=1$。由独立性可得均值为 $1$、方差为 $1/6$。

#### 独立指数变量与泊松变量之和

**来源：** 第三章讲义标注的第 46—47、50 页。设 $T_1,T_2\sim\operatorname{Exp}(\lambda)$ 且相互独立，其中 $\lambda$ 为速率参数。对 $t>0$，卷积得到：

$$
f_{T_1+T_2}(t)=\int_0^t\lambda e^{-\lambda x}\lambda e^{-\lambda(t-x)}\,dx=\lambda^2te^{-\lambda t}.
$$

重复使用卷积得到整数形状参数的 Gamma 分布。若 $T_1,\ldots,T_r$ 相互独立且均服从 Exp$(\lambda)$，其中 $r\ge1$ 为整数：

$$
S_r=\sum_{i=1}^rT_i,\qquad f_{S_r}(t)=\frac{\lambda^r t^{r-1}e^{-\lambda t}}{(r-1)!}\quad(t>0),\qquad \mathbb ES_r=\frac r\lambda,\quad \operatorname{Var}(S_r)=\frac r{\lambda^2}.
$$

归纳步骤是将 $r$ 个等待时间之和的密度，再与一个指数密度卷积。$x^{r-1}$ 的积分产生下一项阶乘：

$$
f_{S_{r+1}}(t)=\frac{\lambda^{r+1}e^{-\lambda t}}{(r-1)!}\int_0^t x^{r-1}\,dx=\frac{\lambda^{r+1}t^re^{-\lambda t}}{r!},\quad t>0.
$$

这就是形状参数为 $r$、速率参数为 $\lambda$ 的 Gamma 分布；其密度在 $t<0$ 时为零。均值和方差可直接由独立等待时间的均值和方差相加得到。

对于独立的泊松变量，使用离散卷积。对非负整数 $k$：

$$
\begin{aligned}
X\sim\operatorname{Poisson}(\lambda_1),\ Y\sim\operatorname{Poisson}(\lambda_2),\ X\perp Y:\qquad
P(X+Y=k)&=e^{-(\lambda_1+\lambda_2)}\sum_{j=0}^k\frac{\lambda_1^j}{j!}\frac{\lambda_2^{k-j}}{(k-j)!}\\
&=e^{-(\lambda_1+\lambda_2)}\frac{(\lambda_1+\lambda_2)^k}{k!}.
\end{aligned}
$$

最后一步使用二项式定理，因此 $X+Y\sim\operatorname{Poisson}(\lambda_1+\lambda_2)$ 是精确结论。任意加权和未必服从泊松分布：例如 $2X$ 不可能取奇数。

#### 独立正态变量的和与线性组合

**来源：** 第三章讲义标注的第 48—49 页。正态求和结论可以由卷积得到。以标准正态为例，通过配方有：

$$
\begin{aligned}
X,Y&\sim N(0,1),\quad X\perp Y,\\
f_{X+Y}(s)&=\frac1{2\pi}\int_{-\infty}^{\infty}\exp\!\left[-\frac{x^2+(s-x)^2}{2}\right]dx\\
&=\frac{e^{-s^2/4}}{2\pi}\int_{-\infty}^{\infty}e^{-(x-s/2)^2}\,dx=\frac1{2\sqrt\pi}e^{-s^2/4}.
\end{aligned}
$$

这就是 $N(0,2)$ 的密度。更一般地，若 $X_i\sim N(\mu_i,\sigma_i^2)$ 相互独立，且系数不全为零：

$$
\sum_i a_iX_i\sim N\!\left(\sum_i a_i\mu_i,\ \sum_i a_i^2\sigma_i^2\right).
$$

这是任意数量的独立正态变量的精确分布结论。计算方差时，系数需要取平方。

#### 例 3.10：维修时间

**来源：** A4-Q7。三个相互独立的正态维修时间均值分别为 $45,50,75$ 分钟，方差分别为 $10,12,14$ 平方分钟。设总时间为 $S$，则总均值为 $170$、总方差为 $36$，标准差为 $6$：

$$
S\sim N(170,36),\qquad P(S\le180)=\Phi\!\left(\frac{180-170}{6}\right)=\Phi(5/3)\approx\boxed{0.95221}.
$$

总时间的正态分布是精确结果；上面的十进制数是标准正态概率值的数值近似。

### 3.5 中心极限定理与正态近似

#### 定理的内容

中心极限定理（Central Limit Theorem，CLT）在精确卷积不便计算时，给出标准化和的近似分布。设 $X_1,\ldots,X_n$ 独立同分布（independent and identically distributed，i.i.d.），均值 $\mu$ 有限，方差 $\sigma^2$ 有限且为正。定义 $S_n=\sum_iX_i$、$\overline X_n=S_n/n$，则：

$$
\frac{S_n-n\mu}{\sigma\sqrt n}=\frac{\sqrt n(\overline X_n-\mu)}{\sigma}\xrightarrow{d}N(0,1),\qquad n\to\infty.
$$

箭头表示依分布收敛。样本量较大时，实际计算中使用以下近似：

$$
S_n\ \overset{\mathrm{approx}}{\sim}\ N(n\mu,n\sigma^2),\qquad\overline X_n\ \overset{\mathrm{approx}}{\sim}\ N(\mu,\sigma^2/n).
$$

和的标准差为 $\sigma\sqrt n$；样本均值的标准差为 $\sigma/\sqrt n$。原始变量无须服从正态分布。若各加数本来就是相互独立的正态变量，则第 3.4 节给出的正态结论对任意样本量均为精确结果。

讲义给出 $n\ge30$ 的经验参考；实际近似误差取决于原始分布和目标概率。对存在依赖或分布不相同的变量，中心极限定理的推广需要额外条件；仅凭“存在依赖”或“分布不同”本身无法保证定理成立。

#### 例 3.11：依次使用灯泡

**来源：** A4-Q8。依次使用 40 个灯泡；每个灯泡的寿命服从均值为 25 天的指数分布。求总使用时间超过 900 天的概率。

作业给出了单个灯泡的寿命分布，但没有明确说明各灯泡寿命是否独立。下面采用常见模型，假设各灯泡寿命相互独立；结合相同的边缘分布，即得到独立同分布。

$$
\mu=25,\quad\sigma^2=25^2,\quad\mathbb ES_{40}=1000,\quad\operatorname{SD}(S_{40})=25\sqrt{40}\approx158.114.
$$

使用中心极限定理近似：

$$
P(S_{40}>900)\approx1-\Phi\!\left(\frac{900-1000}{25\sqrt{40}}\right)=\Phi(0.63246)\approx\boxed{0.73646}.
$$

独立寿命模型下，精确的和服从形状参数为 $40$、速率为 $1/25$ 的 Gamma 分布。作为可选的精度核查，可对 Gamma 密度积分，或转化为泊松到达次数：

$$
P(S_{40}>900)=e^{-36}\sum_{j=0}^{39}\frac{36^j}{j!}\approx0.72630.
$$

精确值与中心极限定理估计不同，是因为这里用正态分布近似有限个右偏变量之和。独立性会影响结果：若所有灯泡寿命都等于同一个指数随机变量 $T$，每个边缘分布的均值仍为 25，但 $P(40T>900)=e^{-0.9}\approx0.40657$。

#### 二项分布的正态近似与连续性修正

对 $X\sim\operatorname{Binomial}(n,p)$，可将 $X$ 写成 $n$ 个独立伯努利指示变量之和。其均值与标准差为：

$$
\mu=np,\qquad\sigma=\sqrt{np(1-p)},\qquad X\ \overset{\mathrm{approx}}{\sim}\ N(np,np(1-p)).
$$

讲义将 $np\ge5$、$n(1-p)\ge5$ 作为使用正态近似的经验条件；这些条件不能保证达到某个指定误差。$n$ 大且 $p$ 小时，也可考虑 Poisson$(np)$ 近似；讲义给出的经验条件为 $n>100$、$p<0.05$。对精度有要求时，应与精确二项分布比较。

对于整数型结果，先翻译题目中的事件，再将连续近似的边界移动半个单位。下表使用 $\mu=np$、$\sigma=\sqrt{np(1-p)}$：

| 离散事件 | 正态近似 |
| --- | --- |
| $P(X\le k)$ | $\Phi((k+0.5-\mu)/\sigma)$ |
| $P(X<k)=P(X\le k-1)$ | $\Phi((k-0.5-\mu)/\sigma)$ |
| $P(X\ge k)$ | $1-\Phi((k-0.5-\mu)/\sigma)$ |
| $P(X>k)=P(X\ge k+1)$ | $1-\Phi((k+0.5-\mu)/\sigma)$ |
| $P(k\le X\le l)$ | $\Phi((l+0.5-\mu)/\sigma)-\Phi((k-0.5-\mu)/\sigma)$ |

这里用连续正态曲线下的面积近似离散概率。对单点概率，应使用近似正态变量 $Y$ 的宽度为 1 的区间 $k-0.5<Y<k+0.5$。对于本身已经连续的随机变量之和，不应自动套用这种计数修正。

#### 例 3.12：截止页上的病毒问题

**来源：** 第三章例 3.14，讲义标注的 Page 58。200 个文件各自以概率 $0.2$ 独立损坏，设损坏个数为 $X$。估计损坏文件少于 50 个的概率。

$$
X\sim\operatorname{Binomial}(200,0.2),\qquad\mu=40,\qquad\sigma=\sqrt{32}.
$$

“少于 50”表示 $X\le49$，因此正态近似时的上边界取 $49.5$：

$$
P(X<50)=P(X\le49)\approx\Phi\!\left(\frac{49.5-40}{\sqrt{32}}\right)\approx\boxed{0.95346}.
$$

将标准化结果四舍五入为 1.68 后，得到约 0.9535，与讲义一致。若使用 50.5，则会近似包含“恰好损坏 50 个文件”的另一事件。

#### 例 3.13：空调用电容量

**来源：** A4-Q9。某酒店有 500 间客房，每间客房以概率 0.8 独立入住；每间客房的空调额定功率为 2 千瓦（kilowatt，kW）。假设所有入住客房同时以额定功率使用空调。求使电力足够的概率至少为 99% 所需的容量。

设 $X$ 为入住的客房数，则 $X\sim\operatorname{Binomial}(500,0.8)$，均值为 $\mu=400$，标准差为 $\sigma=\sqrt{80}$。若系统支持 $k$ 间客房，容量为 $2k$ kW，要求即为 $P(X\le k)\ge0.99$。

**带连续性修正的正态近似。** 使用标准正态分布的 0.99 分位点 $z_{0.99}\approx2.32635$：

$$
\frac{k+0.5-400}{\sqrt{80}}\ge z_{0.99}\quad\Longrightarrow\quad k\ge400+z_{0.99}\sqrt{80}-0.5\approx420.3075.
$$

向上取整得到 $k_{\mathrm{approx}}=421$，正态近似给出 $842$ kW。同一近似下，$P(X\le420)\approx0.98905$、$P(X\le421)\approx0.99189$。

**精确二项分布核查。** 若可以使用二项分布计算功能或精确计算，则直接计算离散概率：

$$
P(X\le419)\approx0.98702578<0.99,\qquad P(X\le420)\approx0.99049358\ge0.99.
$$

因此精确最小值为 $k_{\mathrm{exact}}=420$ 间客房，即 **840 kW**。842 kW 是正态近似给出的结果；近似误差可能改变整数截止值，因此两者不同。单靠正态估计不能证明精确最小值。

#### 第三章检查清单

处理联合分布时，先画支撑集，确定边缘和条件积分限，并检查归一化。计算协方差或随机变量之和时，说明是否具有独立性。使用中心极限定理时，区分精确分布与近似分布，标准化时使用标准差，并在连续性修正前写清正确的整数事件。

## 来源与练习索引

| 来源 | 范围 |
| --- | --- |
| [中文复习提纲](<00-review-outline.zh-CN.md>) | 13 个模块的考试范围与练习地图 |
| [中文精简核心知识点](<01-core-concepts.zh-CN.md>) | 定义、公式、使用条件与方法速查 |
| 第一章讲义 | 全部内容 |
| 第二章讲义 | 全部内容 |
| 第三章讲义 | 至印出的 Page 58，即文档第 66 页 |
| 作业 1 | 原始题面：A1-Q1 起 |
| 作业 2 | 原始题面：A2-Q1 起 |
| 作业 3 | 原始题面：A3-Q1 起 |
| 作业 4 | 原始题面：A4-Q1 起 |

讲义页码指幻灯片上印出的页码。A3-Q6(2) 表示作业 3 第 6 题第 2 小问。练习以原始作业题面为主要来源。
