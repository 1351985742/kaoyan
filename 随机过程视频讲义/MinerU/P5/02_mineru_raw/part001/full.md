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

实际中, 传输的信号都是用正弦波作为载波的已调信号。当信号经过信道传输时总会收到噪声的干扰, 为减少噪声的影响, 通常在解调器前端设置一个带通滤波器, 以滤除信号频带以外的噪声。这个带通滤波器具有以下特点:

“通带中心频率 $f_{c} \gg 0$ ，且通频带宽度 $B \ll f_{c}$ ”

我们常称为窄带系统。

【定义】若随机过程 $X(t)$ 的谱密度集中在中心频率 $f_{c}$ （ $\gg 0$ ）附近相对窄的频带范围 $\Delta f$ （ $\ll f_{c}$ ）内，则称 $X(t)$ 为窄带随机过程。

一个典型的窄带随机过程的功率谱和波形如下图所示:

![](images/637492f1d499c11ef7cf02d0465c87599c2d36176765e8aed6b4bf4480e202ea.jpg)  
(a)

![](images/7284f35880297392935667352db25c421fe020a840688109dca27ced5aa15eae.jpg)

![](images/adcbe2f64f5fffb5a04c31ea0e7e3d7e7df2bc995a757a35e3e08c271cc333ff.jpg)  
(b)

可见，窄带随机过程的样本波形如同一个包络和相位随机缓变的正弦波，于是窄带随机过程 $X(t)$ 可表示为

$$
X (t) = a _ {X} (t) \cos [ \omega_ {c} t + \varphi_ {X} (t) ] (a _ {X} (t) \geq 0)
$$

其中 $\omega_{c}$ 为中心频率, $a_{X}(t)$ 、 $\varphi_{X}(t)$ 分别为随机包络和随机相位 (它们相对于载波 $\cos (\omega_{c} t)$ 的变化要缓慢得多)。

为了找到它的包络和相位的统计特性，我们对 $X(t)$ 做如下正交分解（常见处理技术）：

$$
\begin{array}{r l} {X (t) = \underbrace {a _ {X} (t) \cos \varphi_ {X} (t) \bullet} _ {\text {记为} X _ {c} (t), \text {称为}} \cos (\omega_ {c} t)} & {- \underbrace {a _ {X} (t) \sin \varphi_ {X} (t) \bullet} _ {\text {记为} X _ {s} (t), \text {称为}} \sin (\omega_ {c} t)} \\ {X (t) \text {的同相分量}} & {X (t) \text {的正交分量}} \end{array}
$$

显然， $X(t)$ 的统计特性和 $a_{X}(t)$ 、 $\varphi_{X}(t)$ （或 $X_{c}(t)$ 、 $X_{s}(t)$ ）的统计特性可相互确定。接下来我们通过先找更容易求得的 $X_{c}(t)$ 和 $X_{s}(t)$ 的统计特性，转而来找 $a_{X}(t)$ 、 $\varphi_{X}(t)$ 的统计特性。

【引理 1】对窄带过程 $X(t)$ ，它的 $X_{c}(t)$ 、 $X_{s}(t)$ 有如下的统计特性：

（1）若窄带过程 $X(t)$ 平稳且均值为0，则 $X_{c}(t)$ 、 $X_{s}(t)$ 也必然是平稳的。且

① $E\left\{X_{c}(t)\right\}=E\left\{X_{s}(t)\right\}=0$ ;

② $R_{c}(\tau)=R_{s}(\tau)$ ，即 $X_{c}(t)$ 、 $X_{s}(t)$ 有相同的自相关函数；

③ $R_{X}(0)=R_{c}(0)=R_{s}(0)$ ，即 $X(t)$ 、 $X_{c}(t)$ 、 $X_{s}(t)$ 有相同的平均功率；

④ $D\left\{X_{c}(t)\right\}=D\left\{X_{s}(t)\right\}=D\left\{X(t)\right\}$ ; （均值均为0 $\Rightarrow$ 方差等于自相关）

接下来两节中, 为了讨论简单, 在 1.6.2 节中, 我们先讨论仅仅是噪声的情况: 窄带过程 $X(t)$ 是平稳高斯。然后, 在 1.6.3 节中, 我们再讨论信号加噪声的

情况：窄带过程 $X(t)$ 是信号加窄带高斯噪声。

【引理 2】均值为 0 的窄带平稳高斯过程 $X(t)$ ，则 $X_{c}(t)$ 、 $X_{s}(t)$ 也平稳高斯，而且均值为 0，方差也相同。此外，在同一时刻上， $X_{c}$ 和 $X_{s}$ 不相关甚至统计独立，即

$$
f _ {\left(X _ {c}, X _ {s}\right)} \left(x _ {c}, x _ {s}\right) = f _ {X _ {c}} \left(x _ {c}\right) \cdot f _ {X _ {s}} \left(x _ {s}\right) = \frac {1}{2 \pi \sigma_ {X} ^ {2}} \exp \left(- \frac {x _ {c} ^ {2} + x _ {s} ^ {2}}{2 \sigma_ {X} ^ {2}}\right)
$$

Remark: 由 $\left\{ \begin{array}{l} X_{c}(t) = a_{X}(t)\cos \varphi_{X}(t) \\ X_{s}(t) = a_{X}(t)\sin \varphi_{X}(t) \end{array} \right.$ 可求得 $f_{(a_X,\varphi_X)}(a_X,\varphi_X) = f_{(X_c,X_s)}(x_c,x_s)\cdot \left|\frac{\partial(X_c,X_s)}{\partial(a_X,\varphi_X)}\right|$ 。再由联合概率密度函数求得各自一维分布，得到如下定理：

【定理 1】均值为0的窄带平稳高斯过程 $X(t)$ （方差记为 $\sigma_{X}^{2}$ ），其 $a_{X}(t)$ 、 $\varphi_{X}(t)$ 有如下的统计特性：

（1）包络 $a_{X}(t)$ 的一维分布是瑞利分布： $f_{a_X}(a) = \frac{a}{\sigma_X^2}\exp \left(-\frac{a^2}{2\sigma_X^2}\right),a\geq 0$

![](images/42ced8aac905ac5f2cf6efa958b730d533abcf3a309a4d724d7a30fda65675e5.jpg)

（2）相位 $\varphi_{X}(t)$ 服从均匀分布 $U[0,2\pi ]$ ： $f_{\varphi_X}(\varphi) = \frac{1}{2\pi},0\leq \varphi \leq 2\pi$

（3）同一时刻上， $a_{X}(t)$ 和 $\varphi_{X}(t)$ 统计独立，即 $f_{(a_{Y},\varphi_{Y})}(a,\varphi)=f_{a_{Y}}(a)\cdot f_{\varphi_{Y}}(\varphi)$

上一节我们仅分析了窄带系统输出的噪声。但实际上，带通滤波器的输出是正弦波已调信号与窄带高斯噪声的混合波形。因此，接下来我们分析已调正弦波加窄带高斯噪声的合成波的统计特性。

## 一、建模

设正弦波加窄带高斯噪声的混合波形为

$$
r (t) = A \cos (\omega_ {c} t + \theta) + n (t)
$$

其中 $n(t) = n_{c}(t)\cos (\omega_{c}t) - n_{s}(t)\sin (\omega_{c}t)$ 是均值为0、方差为 $\sigma_{n}^{2}$ 的窄带高斯噪声； $\omega_{c}$ 为确定的中心频率；假定振幅 $A$ 为确知量， $\theta$ 为正弦波的随机相位，在 $(0,2\pi)$ 上均匀分布。

$$
\begin{array}{r l} & {r (t) = \underbrace {\left[ A \cos \theta + n _ {\mathrm{c}} (t) \right]} _ {r _ {c} (t)} \cos \omega_ {\mathrm{c}} t - \underbrace {\left[ A \sin \theta + n _ {\mathrm{s}} (t) \right]} _ {r _ {s} (t)} \sin \omega_ {\mathrm{c}} t} \\ & {\qquad = a _ {r} (t) \cos (\omega_ {\mathrm{c}} t + \varphi_ {r} (t)) \quad , \text {其中} a _ {r} (t) = \sqrt {r _ {c} ^ {2} (t) + r _ {s} ^ {2} (t)} \geq 0, \varphi_ {r} (t) = \arctan \frac {r _ {s} (t)}{r _ {c} (t)} \in [ 0, 2 \pi ]} \\ & {\qquad \text {接下来的任务：我们最关心} r (t) \text {的包络} a _ {r} (t) \text {和相位} \varphi_ {r} (t) \text {的统计特性。}} \end{array}
$$

【定理1】上述正弦波加窄带高斯噪声 $r(t)$ ，其包络 $a_{r}(t)$ 、相位 $\varphi_r(t)$ 有如下的统计特性：

(1) 包络 $a_{r}(t)$ 的一维分布是广义瑞利分布，又称莱斯分布：

$$
f _ {a _ {r}} (a) = \frac {a}{\sigma_ {n} ^ {2}} \exp \left(- \frac {a ^ {2} + A ^ {2}}{2 \sigma_ {n} ^ {2}}\right) \cdot I _ {0} \left(\frac {A a}{\sigma_ {n} ^ {2}}\right), a \geq 0
$$

式中 $I_0(x) = \frac{1}{2\pi}\int_0^{2\pi}\exp [x\cos \varphi ]\mathrm{d}\varphi$ 为第一类零阶修正贝塞尔函数。该分布有两种极限情况：

① 当 $A \to 0$ （信号很小）时：信号功率和噪声功率之比 $\gamma = \frac{A^2}{2\sigma_n^2} \to 0$ ，相当于 $\frac{Aa}{\sigma_n^2}$ 值很小，于是这时 $f_{a_r}(a) \approx \frac{a}{\sigma_n^2} \exp \left(-\frac{a^2}{2\sigma_n^2}\right), a \geq 0$ ，即 $a_r(t)$ 近似为瑞利分布。② 当信噪比 $\gamma = \frac{A^2}{2\sigma_n^2}$ 很大时：有 $I_0(x) \approx \frac{e^x}{\sqrt{2\pi x}}$ ，这时 $f_{a_r}(a) \approx \frac{a}{\sigma_n^2} \exp \left(-\frac{a^2 + A^2}{2\sigma_n^2}\right) \cdot \frac{\sigma_n}{\sqrt{2\pi Aa}} \exp \left(\frac{Aa}{\sigma_n^2}\right) \approx \frac{1}{\sqrt{2\pi}\sigma_n} \exp \left(-\frac{(a - A)^2}{2\sigma_n^2}\right)$ ，即 $a_r(t)$ 近似为高斯分布 $N(A, \sigma_n^2)$ 。

可见，正弦波加窄带高斯噪声的包络分布与信噪比有关。小信噪比时，近似于瑞利分布；大信噪比时，近似于高斯分布；在一般情况下，则是莱斯分布。下图给出了不同信噪比 $\gamma$ 值时， $f_{a_r}(a)$ 的概率密度分布。

![](images/477982de50b815b3559f1950740feb71157289ba0b9a8a1cd9f971f2d6271af3.jpg)  
(a) 包络的概率密度

(2) 相位 $\varphi_{r}(t)$ 的分布比较复杂, 不再推演。容易想到, 其分布也与信噪比有关。小信噪比时, 近似于均匀分布, 它反映这时窄带高斯噪声为主的情况; 大信噪比时, $f_{\varphi_r}(\varphi)$ 主要集中在有用信号相位附近; 下图给出了不同信噪比 $\gamma$ 值时, $f_{\varphi_r}(\varphi)$ 的概率密度分布。

![](images/d138c7690e9a80c5ee058eea789b86d9766e59eab82afdfaac7764ab00d26922.jpg)  
(b) 相位的概率密度