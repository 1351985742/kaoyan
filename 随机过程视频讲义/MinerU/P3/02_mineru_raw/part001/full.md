1.1 概率复习
1.2 随机过程的概念及其统计特性
1.3 平稳随机过程
一、平稳性定义、数字特征（均值与相关函数）
二、平稳过程的功率谱密度
三、各态历经性（时间平均代替统计平均）
1.4 平稳随机过程通过线性时不变系统
1.5 通信系统中噪声的数学模型：高斯白噪声
1.5.1 高斯随机过程
1.5.2 白噪声、高斯白噪声
1.5.3 低通噪声
1.5.4 带通噪声
1.6 接收机前端的窄带系统的输出信号
1.6.1 窄带过程
1.6.2 窄带平稳高斯过程（“噪声”的分析）
1.6.3 正弦波加窄带高斯噪声（“信号+噪声”的分析）

【定义】如果平稳随机过程 $X(t)$ 的统计平均值等于它的任一次实现的时间平均值。也就是说：对 $X(t)$ 的任意一个实现 $x(t)$ 均有

$$
(1) \underbrace {\left(a \triangleq E \left\{X (t) \right\}\right)} _ {\text {统计平均}} = \underbrace {\left(\overline {{{a}}} \triangleq \lim _ {T \to + \infty} \frac {1}{2 T} \int_ {- T} ^ {T} x (t) \mathrm{d} t (\text {时常又记为} \overline {{{x (t)}}})\right)} _ {\text {时间平均}}
$$

$$
R _ {X} (\tau) = \underbrace {\overline {{x (t) x (t + \tau)}} \triangleq \lim _ {T \to + \infty} \frac {1}{2 T} \int_ {- T} ^ {T} x (t) x (t + \tau) \mathrm{d} t} _ {\text {样本} x (t) \text {的自相关}} \tag {2}
$$

。则称该平稳随机过程具有各态历经性。

各态历经的含义: 随机过程的任一次实现都经历了随机过程的所有可能状态。因此, 在求解各种统计平均 (均值、自相关函数等) 时, 无需作无限多次的试验,用一次实现的 “时间平均” 值即可代替过程的 “统计平均” 值, 从而测量和计算可以大大简化。

注意：具有各态历经的随机过程一定平稳，反之不对。在通信中的随机信号和噪声，一般均能满足各态历经条件。

【例】设一个随机相位的余弦波为 $X(t) = A \cos (\omega_0 t + \theta)$ , 其中 $A$ 、 $\omega_0$ 均为常数, $\theta$ 是在 $(0, 2\pi)$ 内均匀分布的随机变量。请考察 $X(t)$ 是否具有各态历经性。

背景：随机过程的数字特征（均值、相关函数）是对随机过程的所有样本函数的统计平均，但实际中很难测得大量样本。那如何得到一个随机过程的数字特征？

【定义】设 $x(t)$ 是随机过程 $X(t)$ 的任意一次实现（样本函数）。它是确定的时间函数，进而可以对它求时间平均值，其时间均值和时间相关函数分别定义为：

$$
\begin{array}{r l} & {\overline {{{x (t)}}} \triangleq \lim _ {T \to + \infty} \frac {1}{2 T} \int_ {- T} ^ {T} x (t) \mathrm{d} t \qquad (\text {或记为} \overline {{{a}}})} \\ & {\overline {{{x (t) x (t + \tau)}}} \triangleq \lim _ {T \to + \infty} \frac {1}{2 T} \int_ {- T} ^ {T} x (t) x (t + \tau) \mathrm{d} t (\text {或记为} \overline {{{R (\tau)}}})} \end{array}
$$

【例】设一个随机相位的余弦波为 $X(t) = A \cos (\omega_0 t + \theta)$ , 其中 $A$ 、 $\omega_0$ 均为常数, $\theta$ 是在 $(0, 2\pi)$ 内均匀分布的随机变量。求 $X(t)$ 的均值、方差、自相关函数、功率谱、平均功率。

$$
E \big [ Y (t) \big ] = \int_ {- \infty} ^ {+ \infty} h (\tau) E \big [ X (t - \tau) \big ] \mathrm{d} \tau {\overset {X (t) \text {平稳}} {=}} \int_ {- \infty} ^ {+ \infty} h (\tau) E \big [ X (t) \big ] d \tau = a \int_ {- \infty} ^ {+ \infty} h (\tau) d \tau = a H (0)
$$

## 二、输出过程 $Y(t)$ 的自相关函数

$$
\begin{array}{r l} & {R _ {Y} (t _ {1}, t _ {1} + \tau) = E \left\{Y (t _ {1}) Y (t _ {1} + \tau) \right\}} \\ & {\qquad = E \left\{\left(\int_ {- \infty} ^ {+ \infty} h (\upsilon) X (t _ {1} - \upsilon) \mathrm{d} \upsilon\right) \left(\int_ {- \infty} ^ {+ \infty} h (\mu) X (t _ {1} + \tau - \mu) \mathrm{d} \mu\right) \right\}} \\ & {\qquad = E \left\{\left(\int_ {- \infty} ^ {+ \infty} \int_ {- \infty} ^ {+ \infty} h (\mu) h (\upsilon) X (t _ {1} + \tau - \mu) X (t _ {1} - \upsilon) \mathrm{d} \upsilon \mathrm{d} \mu\right) \right\}} \\ & {\qquad = \int_ {- \infty} ^ {+ \infty} \int_ {- \infty} ^ {+ \infty} h (\mu) h (\upsilon) E \left\{X (t _ {1} + \tau - \mu) X (t _ {1} - \upsilon) \right\} \mathrm{d} \upsilon \mathrm{d} \mu} \\ & {\qquad \frac {X (t) \text {平稳}}{\int_ {- \infty} ^ {+ \infty} \int_ {- \infty} ^ {+ \infty} h (\mu) h (\upsilon) R _ {X} (\tau - \mu + \upsilon) \mathrm{d} \upsilon \mathrm{d} \mu} {\xlongequal {\text {只与}   \tau   \text {有关}}} R _ {Y} (\tau)} \end{array}
$$

可见：若线性系统的输入过程平稳，则输出过程也平稳！

$$
\begin{array}{r l} & {P _ {Y} (\omega) = \int_ {- \infty} ^ {+ \infty} R _ {Y} (\tau) e ^ {- j \omega \tau} \mathrm{d} \tau = \int_ {- \infty} ^ {+ \infty} \left(\int_ {- \infty} ^ {+ \infty} \int_ {- \infty} ^ {+ \infty} h (\mu) h (\nu) R _ {X} (\tau - \mu + \nu) \mathrm{d} \nu \mathrm{d} \mu\right) e ^ {- j \omega \tau} \mathrm{d} \tau} \\ & {\quad \frac {\text {换元} \tau^ {\prime} = \tau - \mu + \upsilon}{\int_ {- \infty} ^ {+ \infty} \left(\int_ {- \infty} ^ {+ \infty} \int_ {- \infty} ^ {+ \infty} h (\mu) h (\nu) R _ {X} (\tau^ {\prime}) \mathrm{d} \nu \mathrm{d} \mu\right) e ^ {- j \omega (\tau^ {\prime} + \mu - \nu)} \mathrm{d} \tau^ {\prime}}} \\ & {\quad = \left(\int_ {- \infty} ^ {+ \infty} h (\mu) e ^ {- j \omega \mu} \mathrm{d} \mu\right) \bullet \left(\int_ {- \infty} ^ {+ \infty} h (\upsilon) e ^ {j \omega \upsilon} \mathrm{d} \upsilon\right) \bullet \left(\int_ {- \infty} ^ {+ \infty} R _ {X} (\tau^ {\prime}) e ^ {- j \omega \tau^ {\prime}} \mathrm{d} \tau^ {\prime}\right)} \\ & {\quad = H (\omega) H ^ {*} (\omega) P _ {X} (\omega)} \\ & {\quad = | H (\omega) | ^ {2} \cdot P _ {X} (\omega)} \end{array}
$$

即 $P_{Y}(f) = \left|H(f)\right|^{2}\cdot P_{X}(f)$

Remark: ① 计算 $R_{Y}(\tau)$ 很难。我们通常先求功率谱 $P_{Y}(\omega)$ ，对其反变换来计算 $R_{Y}(\tau)$ 。

② 上式结果其实不要求输入过程平稳。前面确定性信号我们已经推到过满足 $P_{y}(\omega) = \left|H(\omega)\right|^{2}\cdot P_{x}(\omega)$ ，我们只需对该式两边求数学期望，便可直接得到上式结果！

## 四、输出过程 $Y(t)$ 的概率分布

在已知输入过程概率分布的情况下, 总可以由 $Y(t) = \int_{-\infty}^{+\infty} h(\tau) X(t - \tau) \mathrm{d}\tau$ 来确定输出过程的概率分布。这里我们只考虑经常会遇到的一类情形:

【定理】高斯过程经过线性系统后，得到的也是高斯过程。

证明：略