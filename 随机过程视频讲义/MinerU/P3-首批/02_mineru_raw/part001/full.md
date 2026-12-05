随机过程 $X(t) = \{x(t) | x(t)$ 是样本函数 $\}$ 的任一样本 $x(t)$ 是一个确定的功率信号，它的功率谱密度为

$$
P _ {x} (f) \stackrel {\text {def}} {=} \lim _ {T \to + \infty} \frac {\left| X _ {T} (f) \right| ^ {2}}{T} (\text {其中} X _ {T} (f) \xleftarrow {F T} x (t) G _ {T} (t))
$$

【定义】将所有样本的功率谱的统计平均，即

$$
P _ {X} (f) \stackrel {\text { def }} {=} E \left\{P _ {x} (f) \right\} = \lim _ {T \rightarrow + \infty} \frac {E \left\{\left| X _ {T} (f) \right| ^ {2} \right\}}{T}
$$

称为随机过程 $X(t)$ 的功率谱密度。

该定义相当直观，但用它来计算功率谱却很难。那如何方便地求一个随机过程的功率谱 $P_{X}(f)$ 呢？对于确定性功率信号 $x(t)$ 有 $P_{x}(f) \xleftarrow{FT} R_{xx}(\tau)$ 。其实这种关系对平稳随机过程同样成立。

【定理】（维纳辛钦定理）平稳过程有： $R_{X}(\tau)\xleftarrow{FT}P_{X}(f)$

由维纳辛钦定理，可有以下结论：

(1) 平稳过程的平均功率 $R_{X}(0)=\int_{-\infty}^{+\infty}P_{X}(f)df$ ;

(2) 各态历经过程的任一样本函数的功率谱等于过程的功率谱;

(3) $P_{X}(f)\geq 0$ ，且 $P_{X}(f)$ 偶对称；

$$
x (t) \longrightarrow \boxed { \begin{array}{c} L T I \\ h (t) \\ H (f) \end{array} } \longrightarrow y (t) = x (t) * h (t)   Y (f) = F (f) X (f)
$$

则输出随机过程为

$$
Y (t) = \left\{y (t) = x (t) * h (t) = \int_ {- \infty} ^ {+ \infty} h (\upsilon) x (t - \upsilon) d \upsilon \mid x (t) \text {是所有可能的输入} \right\}
$$

即

$$
\boxed {Y (t) = X (t) * h (t) = \int_ {- \infty} ^ {+ \infty} h (\tau) X (t - \tau) \mathrm{d} \tau}
$$

下面我们讨论, 当输入随机过程 $X(t)$ 是平稳的 (均值为 $a$ , 自相关函数为 $R_{X}(\tau)$ , 功率谱密度 $P_{X}(\omega)$ ) 时, 求输出过程 $Y(t)$ 的统计特性 (均值、自相关函数、功率谱、概率分布)。