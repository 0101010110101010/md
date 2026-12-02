- 重点<!-- markmap: foldAll -->
  - [ ] 考研数学啊赞学长  反常积分敛散性判断，一个视频让他变成送分题
  - [ ] 二元函数极限不会求？1h全面入门到精通 学渣救星  一高数
  - 核心计算型 75+
    - 常用等式与不等式
      - 常用等式
        $$
        \begin{aligned}
        & a^n - b^n = (a - b)(a^{n-1} + a^{n-2}b + \cdots + ab^{n-2} + b^{n-1}) \\
        & \sqrt a - \sqrt b = \frac{a - b}{\sqrt{a} + \sqrt{b}} \\
        & \sqrt[3]{a} - \sqrt[3]{b} = \frac{{a} - {b}}{\sqrt[3]{a^2} + \sqrt[3]{ab} + \sqrt[3]{b^2}} \\
        & 1 + 2^2 + 3^2 + \cdots + n^2 = \frac{n(n+1)(2n+1)}{6} \\
        & a = \ln e ^a = e ^{ln^a} \\
        & a^b= e^{b \ln a}(a>0) \\
        & \arctan x + \arctan \frac{1}{x} = \frac{\pi}{2} (x>0)\\
        & \arcsin x + \arccos {x} = \frac{\pi}{2} (0 \le x \le 1)\\
        \end{aligned}
        $$
      - 常用不等式
        $$
        \begin{aligned}
        & \sin x < x < \tan x (0 < x < \frac{\pi}{2}) \\
        & - \left|x \right| < \left|\sin x \right| < \left|x \right| \\
        & \arctan x < x < \arcsin x (0 < x < \frac{\pi}{2}) \\
        & \ln (1 + x) < x < e^x - 1 \\
        & \big||a| - |b|\big| \le |a \pm b| \le |a| + |b| \\
        & \sqrt{ab} \le \frac{a + b}{2} \le \sqrt{\frac{a^2 + b^2}{2}} (a, b > 0) \\
        & \sqrt[3]{abc} \le \frac{a + b + c}{3} \le \sqrt{\frac{a^2 + b^2 + c^2}{3}} (a, b, c > 0) \\
        & 0 < a < x < b, 0 < c<y<d  \to \frac{c}{b} < \frac{y}{x} \to \frac{d}{a} \\
        & |x| < a \to - a < x < a
        \end{aligned}
        $$
    - 函数极限计算
    - 导数定义与计算
    - 不定积分与定积分
    - 微分方程求解
  - 专项总结型 110+
    - 导数应用
    - 泰勒公式
    - 变上限积分 
    - 广义积分
    - 多元函数的极限和导数
    - 重积分计算
    - 几何与物理应用
    - 无穷级数(仅数一数三)
  - 拔高挑战型 130+
    - 中值定理证明
      - 连续函数介值定理
      - 微分中值定理
        - 罗尔
        - 拉格朗日
        - 柯西
      - 积分中值定理
    - 傅立叶级数(仅数学一)
    - 曲线曲面积分(仅数学一)

- 高数<!-- markmap: foldAll -->
    - 高中数学基础
        - 0.1 函数基础知识
            - 什么是函数
              函数定义：设数集 $ D \subset R $, 则称映射 $ f: D \rightarrow R $ 为定义在 $ D $上的函数,通常简记为 $ y = f(x)，x \in D $,其中 $ x $ 称为自变量, $ y $ 称为因变量，$D$ 称为定义域，对每个 $ x \in D $, 按对应法则 $f$ ，总有唯一确定的值$ y $ 与之对应。
            - 理解特殊形式的函数:隐函数、参数函数
            - 反函数相关概念
              反函数定义：设函数 $f:D \rightarrow f(D)$ 是单射，则它存在逆映射 $f^{-1}:f(D) \rightarrow D$，称此映射$f^{-1}$为 $f$ 的反函数，按此定义，对每个 $y \in f(D)$, 有唯一确定的值 $x \in D$ 与之对应，即 $f(x) = y$,于是有 $f^{-1}(y) = x$
              反函数的图像性质：一个函数和反函数之间的曲线是关于直线 $y = x$ 对称的
            - 幂函数,指数函数,对数函数，三角函数，反三角函数
            - 基本初等函数和常数进行四则运算和复合
            - 奇偶性
            - 单调性
            - 有界性
            - 周期性
            - 求函数的定义域
              | 名称 | 形式 | 定义域 |
              | --- | --- | --- |
              | 幂函数 | $ y=x^a $ | 需要根据a的值来具体确定，比如：<br> $x^2,x^5,\cdots $,则 $x \in R$ <br> $x^{-1},x^{-2},\cdots $,则 $x \neq 0$ <br> $x^{\frac{1}{2}},x^{\frac{1}{4}},\cdots $,则 $x \geq 0$|
              | 指数函数 | $ y=a^x (a>0)$ |  $x \in R $|
              | 对数函数 | $ y=log_a^x$ |  $x > 0 $|
              | 三角函数 | $ y=\sin x, y=\cos x $ |  $x \in R $|
              | 三角函数 | $ y=\tan x= \frac{\sin x}{\cos x} $ |  $x \ne (k + \frac{1}{2} )\pi, k \in Z$|
              | 反三角函数 | $ y=\arcsin x, y = \arccos x$ |  $x \in [-1,1] $|
              | 反三角函数 | $ y=\arctan x$ |  $x \in R $|
        - 0.2 三角函数与反三角函数
            - $\arcsin(x) \quad \arccos(x) \quad \arctan(x)$
            - 基本公式：
              $\sin^2(x) + \cos^2(x) = 1$, $\tan^2(x) + 1 = \sec^2(x) $
              $\cos(A-B) = \cos A \cos B + \sin A \sin B $, $\cos(A+B) = \cos A \cos B - \sin A \sin B$
              $\cos(A-B - \frac{\pi}{2} + \frac{\pi}{2}) = \cos A \cos B + \sin A \sin B $
              $\cos(\frac{\pi}{2} + A-B - \frac{\pi}{2}) = \cos A \cos B + \sin A \sin B $
              $\cos(D -B - \frac{\pi}{2}) = \cos (D - \frac{\pi}{2}) \cos B + \sin (D - \frac{\pi}{2}) \sin B $
              $\cos(D -B - \frac{\pi}{2}) = \sin D \cos B - \cos D \sin B $
              $\sin(A-B) = \sin A \cos B - \cos A \sin B $, $\sin(A+B) = \sin A \cos B + \cos A \sin B$
              $\tan(A+B) = \frac{\tan A + \tan B}{1 - \tan A \tan B}$, $\tan(A-B) = \frac{\tan A - \tan B}{1 + \tan A \tan B}$
              倍角公式与半角公式：
              $\sin(2x) = 2 \sin(x) \cos(x)$, $\cos(2x) = \cos^2(x) - \sin^2(x) = 2 \cos^2(x) - 1 = 1 - 2\sin^2(x)$
              $\cos^2(\frac{x}{2}) = \frac{1 + \cos(x)}{2}$,
              $\sin^2(\frac{x}{2}) = \frac{1 - \cos(x)}{2}$

              和差化积：
              $\sin(A) + \sin(B) = 2 \sin(\frac{A+B}{2}) \cos(\frac{A-B}{2})$
              $\sin(A) - \sin(B) = 2 \cos(\frac{A+B}{2}) \sin(\frac{A-B}{2})$
              $\cos(A) + \cos(B) = 2 \cos(\frac{A+B}{2}) \cos(\frac{A-B}{2})$
              $\cos(A) - \cos(B) = 2 \sin(\frac{A+B}{2}) \sin(\frac{A-B}{2})$
              积化和差：
              $\sin(A) \cos(B) = \frac{sin(A + B) + sin(A - B)}{2}$
              $\cos(A) \sin(B) = \frac{sin(A + B) + sin(A - B)}{2}$
              $\cos(A) \cos(B) = \frac{cos(A + B) + cos(A - B)}{2}$
              $\sin(A) \sin(B) = \frac{cos(A + B) - cos(A - B)}{2}$
        - 0.3 指数函数与对数函数
            - $ a = e^{\ln(a)}, a^b = e^{b\ln(a)} \quad (a>0)$
            - 对数的性质：
              $\ln(a \times b) = \ln(a) + \ln(b)$, $\ln(\frac{a}{b}) = \ln(a) - \ln(b)$
              $\ln(a^b) = b\ln(a)$, $\ln{a^n}{M} = \frac{\ln{a}{M}}{n} $
              $\log{a}{b} = \frac{\ln{a}}{\ln{b}}$

              $ \boxed{ a^{\log{a}{b}} = b (a>0, a\ne 1,b>0) } $
              $ \boxed{ a = e^{ln(a)}, a^b =e^{b\ln(a)} } $
        - 0.4 排列组合与二项式定理
            - 复习排列数、组合数的运算
            - 巩固二项式定理，将其进行推广
              二项式定理：$(a+b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k$                   
        - 0.5 常用代数公式
            - 等比数列 等差数列 平方数列求和
              等差数列求和：$S_n = \frac{n(a_1 + a_n)}{2} = a_1n + \frac{n(n-1)d}{2}$
              等比数列求和：$S_n = \frac{a_1(1-q^n)}{1-q}$
              平方数列求和：$S_n = \frac{n(n+1)(2n+1)}{6} = 1 + 2^2 + 3^2 + \cdots + n^2$
            - n次方差 n次方和 n次方差根
              $a^n - b^n = (a-b)(a^{n-1} + a^{n-2}b + a^{n-3}b^2 + \cdots + b^{n-1}) n \in N^* $
              $ \frac{a^{n-1} \times (1 - (\frac{b}{a})^{n})}{1- \frac{b}{a}}$
              $ \frac{a^{n} \times (1 - (\frac{b}{a})^{n})}{a- b}$
              $a^n + b^n = (a+b)(a^{n-1} - a^{n-2}b + a^{n-3}b^2 - \cdots - ab^{n-2}+ b^{n-1}) n \in (2N^* + 1)$
              $\sqrt{a^n} - \sqrt{b^n} = \frac{(\sqrt{a} - \sqrt{b})(\sqrt{a} + \sqrt{b})}{\sqrt{a} + \sqrt{b}} = \frac{a - b}{\sqrt{a} + \sqrt{b}}$
              $\sqrt[3]{a} - \sqrt[3]{b} = \frac{(\sqrt[3]{a} - \sqrt[3]{b})(\sqrt[3]{a^2} + \sqrt[3]{ab} + \sqrt[3]{b^2})}{\sqrt[3]{a^2} + \sqrt[3]{ab} + \sqrt[3]{b^2}} = \frac{a - b}{\sqrt[3]{a^2} + \sqrt[3]{ab} + \sqrt[3]{b^2}}$
        - 0.6 极坐标
            - 理解极点 极轴 极径 极角
            - 清楚极坐标与直角坐标的转换
    - 微积分核心思想
        - 极限
        - 微分
        - 积分
    - 数列与函数极限
      - 数列极限的基本定义
        - 数列极限的定义
          - $\lim_{n \to \infty} a_n = A \Leftrightarrow \forall \epsilon > 0, \exists N \in \mathbb{N}, \forall n > N, |a_n - A| < \epsilon$
          - 设$\{x_n\}$为一数列，如果存在常数$a$,对于任意给定的正数$\epsilon$（无论它多么小）,总存在正整数$N$,使得当$n > N$时,不等式$|x_n-a| < \epsilon$都成立，那么就称常数$a$为数列$\{x_n\}$的极限，或者说数列$\{x_n\}$收敛于常数$a$，记作$\lim_{n \to \infty} x_n = a$ 或者 $x_n \to a (n \to \infty)$
        - 函数极限的基本定义
          - 懂得 $ x \to 0 $ 和 $x \to a$ 的区别，以及 $\lim$ 算符 
            - 设$f(x)$在点$x_0$的某一去心邻域内有定义，如果存在常数$A$,对于任意给定的正数$\epsilon$,总存在正数$\delta$,使得当$x$满足不等式$|x - x_0| < \delta$时,$|f(x)-a| < \epsilon$成立，那么就称常数$A$就叫做函数$f(x)$当 $x$ 趋近于$x_0$时的极限，记作$\lim_{x \to x_0} f(x) = A$ 或者 $f(x) \to A (x \to x_0)$
        - 明晰无穷小的高阶、低阶、同阶、等价等概念
          - 下面的 $\alpha$ 和 $\beta$ 都是在同一个自变量的变化过程中的无穷小，且 $\alpha \ne 0$ :
          如果 $\lim \frac{\beta}{\alpha} = 0$,那么就说 $\beta$ 是比 $\alpha$ 高阶的无穷小，记作 $\beta = o(\alpha)$
          如果 $\lim \frac{\beta}{\alpha} = \infty$,那么就说 $\beta$ 是比 $\alpha$ 低阶的无穷小
          如果 $\lim \frac{\beta}{\alpha} = c \ne 0$,那么就说 $\beta$ 与 $\alpha$ 是同阶无穷小
          如果 $\lim \frac{\beta}{\alpha^k} = c \ne 0,k > 0$,那么就说 $\beta$ 与 $\alpha$ 的$k$阶同阶无穷小
          如果 $\lim \frac{\beta}{\alpha} = 1$,那么就说 $\beta$ 与 $\alpha$ 是等价无穷小,记作 $\alpha \sim \beta$
      - 性质
        - 唯一性：如果数列$\{x_n\}$收敛于$a$，则其极限唯一
        - 有界性：如果数列$\{x_n\}$收敛，那么它一定有界
        - 保号性：如果 $lim_{n \to \infty} {x_n} = a$, 且$a > 0$, 那么存在正整数 $N$，当 $n > N$ 时，$x_n > 0$
          - 极限大于0 ， 函数大于0（极限代表精准）
          - 函数大于0，极限大于等于0（函数代表范围）
        - 子列收敛：如果数列$\{x_n\}$收敛于$a$，那么它的任一子数列也收敛于$a$
      - 极限运算法则
        - 
        - ==极限"存在 / 不存在"与四则运算的关系==（同一自变量变化过程下讨论；"存在"均指有限常数极限）
          - 两个极限都==存在==（A、B 为常数，除法时还需 B≠0）：
            - 加、减、乘、除的极限都==存在==（即上面的四则运算法则成立）
          - 一个==存在==、一个==不存在==（设存在的那个极限为常数 c，且 c 有限；不存在的那个记为 g）：
            - 加、减：结果==一定不存在==
              - 反证：若 $\lim(f\pm g)$ 存在，则 $g=(f\pm g)\mp f$ 的极限也存在，与"g 不存在"矛盾
            - 乘、除：结果==分情况==，==关键区别就在"存在的那个极限 c 是否为 0"==
              - **乘法**
                - 若 **c = 0**（存在的极限为 0）：积 $f\cdot g\to 0$ ==一定存在==（0 乘任何量，极限仍为 0）
                - 若 **c ≠ 0**：积 $f\cdot g$ ==一定不存在==（反证：若 $f\cdot g$ 存在，则 $g=(f\cdot g)/f\to (\text{存在})/c$ 也存在，矛盾）
              - **除法**（讨论 $f/g$）
                - 分子 $f$ 存在、分母 $g$ 不存在：
                  - c = 0 时，$f/g\to 0$ 存在（0 ÷ 震荡量 = 0）
                  - c ≠ 0 时，$f/g$ 不存在（反证同上）
                - 分子 $g$ 不存在、分母 $f$ 存在且极限 c≠0：则 $g/f$ 与 $g$ 同"存在性" → 不存在；若分母极限 c=0，则 $g/f$ 趋于无穷（非正常极限，通常意义下不存在）
              - 一句话：==一个存在、一个不存在时，乘/除"是否一定存在"完全取决于那个存在的极限是不是 0==
          - 两个都==不存在==：
            - 加、减、乘、除：结果==都不一定==（可能存，也可能不存）
              - 加减存例：$f(x)=\sin\frac1x,\ g(x)=-\sin\frac1x$，二者均不存在，但 $f+g=0$ 存在
              - 加减不存例：$f(x)=g(x)=\sin\frac1x$，均不存在，$f+g=2\sin\frac1x$ 仍不存在
              - 乘除存例：$f(x)=g(x)=\frac1x\ (x\to0)$ 二者均不存在（趋于无穷），但 $f/g=1$ 的极限==存在==；而 $f\cdot g=1/x^2$ 仍不存在
        - ==反常积分 收敛/发散 与加、减法的性质==（本质：敛散性 = 极限是否存在；判敛总思路：先"拆"再"判"）
          - ==一、按积分区间拆分（切区间）==——在奇点 / 无穷端点处切开，使每段只含"一个奇点"，写成 $\int=\int_1+\int_2$（两段是==独立极限==）
            ==三段敛散判定（区间拆分的关键）==：子积分各自独立取极限，==不存在相互抵消==，故比函数拆分更干净
              - 情况1（两段==都收敛==）：$\int_1,\int_2$ 均收敛 → 整体 ==一定收敛==（且 $= \int_1+\int_2$）
              - 情况2（==一个收敛、一个发散==）：设 $\int_1$ 收敛、$\int_2$ 发散 → 整体 ==一定发散==
              - 情况3（两段==都发散==）：整体 ==一定发散==（两极限各自独立，不可能像函数拆分那样"$\infty-\infty$ 抵消"；如 $\int_{-1}^{1}\frac1x$ 拆成两段均发散 → 整体发散）
          - ==二、按被积函数拆分（拆函数）==——把 $f=f_1\pm f_2$，据两部分敛散判整体
            - 情况1（两个都收敛）：$\int f_1,\int f_2$ 均收敛 → $\int(f_1\pm f_2)$ ==一定收敛==，且 $=\int f_1\pm\int f_2$（线性性）
            - 情况2（一个收敛、一个发散）：设 $\int f_1$ 收敛、$\int f_2$ 发散 → $\int(f_1\pm f_2)$ ==一定发散==（反证：若收敛则 $\int f_2=\int(f_1\pm f_2)\mp\int f_1$ 也收敛，矛盾）
              - 与"极限：存在+不存在→加减一定不存在"逻辑一致（敛散本质即极限是否存在）
            - 情况3（两个都发散）：结果==不一定==，==不可把 $+\infty$ 与 $-\infty$ 当数相减抵消==
              - 收敛例：$\int_1^{+\infty}\frac1x$ 与 $\int_1^{+\infty}\!\left(-\frac1x\right)$ 均发散，但 $\int\left(\frac1x-\frac1x\right)=\int0=0$ 收敛
              - 发散例：$\int_1^{+\infty}\frac1x$ 与自身均发散，则 $\int\left(\frac1x+\frac1x\right)=\int\frac2x$ 仍发散
              - 正部/负部分解（最稳妥）：$f=f^+-f^-$（$f^+=\max(f,0),\ f^-=\max(-f,0)$），$\int f$ 收敛 $\iff$ $\int f^+$ 与 $\int f^-$ 同时收敛；任一个发散到 $+\infty$ 则原积分发散（条件收敛即正、负部各自发散、靠震荡抵消）
          - ==被积函数"趋于 0"与收敛的关系==（常考易错点："广义积分有值 ⇒ 被积函数趋于 0"需加条件才成立）
            - 正确结论（极限存在时）：若 $\lim\limits_{x\to+\infty}f(x)=A$ 存在，且 $\int_a^{+\infty}f$ 收敛，则==必有 $A=0$==
              - 等价说法：若 $\lim\limits_{x\to+\infty}f(x)=A\neq0$（或 $\pm\infty$），则 $\int_a^{+\infty}f$ ==一定发散==（非零常数级别的"尾巴"，面积必无穷）
            - 误区1（$f\to0$ 不是充分条件）：$f(x)\to0$ 推不出积分收敛。反例：$f(x)=\frac1x\to0$，但 $\int_1^{+\infty}\frac1x\,\mathrm{d}x$ 发散（$p=1$ 临界）
            - 误区2（收敛推不出 $f\to0$，无附加条件时不成立）：积分收敛也推不出被积函数趋于 0。反例：在 $x=n$ 处造高为 $1$、宽为 $\frac1{n^2}$ 的窄三角尖峰，各峰面积 $\sim\frac1{n^2}$ 可求和收敛 $\Rightarrow\int f$ 收敛，但 $f(n)=1\not\to0$
            - 补充（加"单调性"就成立）：若 $f(x)$ ==单调== 且 $\int_a^{+\infty}f$ 收敛，则必有 $f(x)\to0$
            - 一句话：收敛只要求"总面积有限"，允许局部出现越来越窄的尖峰；只有"极限存在"或"单调"时，才能说"收敛 $\Rightarrow$ 被积函数趋于 0"
          - 补充（绝对收敛）：$\int|f|$ 收敛 $\Rightarrow$ $\int f$ 收敛；但 $\int f$ 收敛 $\nRightarrow$ $\int|f|$ 收敛（可能条件收敛，如 $\int_1^{+\infty}\frac{\sin x}{x}\,\mathrm{d}x$）
          - 实战顺序：==先按区间拆分==隔离所有奇点（无穷端点、瑕点）→ ==再按被积函数拆分==（正部负部 / 与 $\frac1{x^p}$ 比较）逐段判敛
        - ==有界/无界 与加、减、乘的关系==（同一自变量变化过程下讨论；"有界"指该过程中函数有界，"无界"指无界）
          - 加、减：
            - 有界 ± 有界 = ==有界==
            - 无界 ± 有界 = ==无界==（有界量改变不了无界性：$|f\pm g|\ge |f|-|g|$，有界项被控制）
            - 无界 ± 无界 = ==不一定==（可抵消：$x+(-x)=0$ 有界；$x+x=2x$ 无界）
          - 乘：
            - 有界 × 有界 = ==有界==
            - 有界 × 无界 = ==不一定==，==唯一看"有界因子是不是 0"为分界==
              - 【有界因子恒等于 0】若 $f(x)\equiv 0$（真正的 0，不是"趋于 0"）：则 $f\cdot g\equiv 0$，结果==一定是有界（就是 0）==
              - 【有界因子趋于 0 但不恒为 0】若==有界函数只是趋于 0==（如 $x\to\infty$ 时 $\frac1x\to0$ 有界）：结果==不定== —— ① 有界例：$x$ 无界、$\frac1x$ 有界且$\to0$，则 $x\cdot\frac1x=1$ 有界；② 无界例：$x$ 无界、$\frac1{\sqrt x}$ 有界且$\to0$，则 $x\cdot\frac1{\sqrt x}=\sqrt x\to\infty$ 无界
              - 【有界因子与 0 保持距离】若==有界函数与 0 保持距离==（$|f|\ge c>0$，如常数 2、3）：则 无界 × 该有界 = ==一定无界==（有界项乘不"压住"无界项）
            - 无界 × 无界 = ==不一定==（反例：$x$ 与 $\frac1x$ 在 $x\to0$ 时都无界，但 $x\cdot\frac1x=1$ 有界）
        - 如果 $\lim f(x) = A, \lim g(x) = B$,注意A和B都是常数，那么 
          $\lim(f(x) \pm g(x)) = \lim f(x) \pm \lim g(x) = A \pm B$
          $\lim(f(x) \cdot g(x)) = \lim f(x) \cdot \lim g(x) = A \cdot B$
          $若又有B\ne 0,则$ $\lim(\frac{f(x)}{g(x)}) = \frac{A}{B}$
          复合函数外层函数连续，lim符号可以放到内层的函数体上
          复合函数内层函数极限存在且邻域内不能取等号(x_0 邻域中心不考虑)
            - 即要求内层 $g(x)$ 在去心邻域内 $\neq$ 极限值 $a$，防止它一路"贴着" $a$（如恒等于 $a$）而绕开外层在 $a$ 处的行为，使复合极限无法再由外层极限决定
        - ==两个特殊极限==
          - 推导 $\lim_{x\to 0} \frac{\sin x}{x} = 1 $ 和 $\lim_{n\to \infty} (1 + \frac{1}{x}) = e$
          - 掌握极限准则：夹逼准则、单调有界准则
            - 夹逼准则：在 $x_0$ 的某去心邻域内，存在 $g(x) < f(x) < h(x)$, 且满足 $\lim_{x \to x_0} g(x) = \lim_{x \to x_0} h(x) = A$, 则 $\lim_{x \to x_0} f(x) = A$
              - 裂项相消
              - 定积分
            - 单调有界准则
              $$
              a_1 = \sqrt2,a_{n+1} = \sqrt{2 + a_n}， 证明\lim_{n \to \infty} a_n 存在并求值 \\
              设f(x) = \sqrt{2+x} , f'(x) = \frac{1}{2\sqrt{2+x}}, |f'(x)| < \frac{1}{2}, f(2) = 2.\\
              |a_n -2| = |f(a_{n-1}) - f(2)| = |(a_{n-1} - 2)f'(\epsilon)|  < \frac{1}{2}|a_{n-1} - 2| \\
              |a_n - 2| < \frac{1}{2^{n-1}}|a_{1} - 2|,接着应用极限定义，带入a_1 算出n ，用\epsilon语言描述
              $$
            - 数列极限
              - 含有递推式$a_{n+1} = f(a_{n})$
                - 单调有界
                  - 单调
                    - **求导法**
                      $$
                      \begin{align*}
                      & a_{n+1} = f(a_n) \quad y=f(x) \\
                      & f'(x) \ge 0 单调 
                      \begin{cases}
                        a_1 < a_2 & \{a_n\}\text{增} \\
                        a_1 > a_2 & \{a_n\}\text{减}
                      \end{cases} \\
                      & f'(x) \le 0 不单调，单调有界法失效
                      \end{align*}
                      $$
                    - **作差作比**
                      - 作差
                        $$
                        \begin{align*}
                        & a_{n+1} - a_n
                        \begin{cases}
                          和0做比较 & \{ > 0\text{增}\}\{ < 0\text{减}\} \\
                          和a_n - a_{n-1}做比较 & \{同号则单调\}\{异号则不单调\}
                        \end{cases} \\
                        \end{align*}
                        $$
                      - 作比
                        $$
                        \begin{align*}
                        & \frac{a_{n+1} }{ a_n} 
                        \begin{cases}
                          > 1 & \{a_n\}\text{增} \\
                          < 1 & \{a_n\}\text{减}
                        \end{cases} \\
                        \end{align*}
                        $$
                  - 有界
                    - 分离常数法
                    - 数学归纳法
                    - 常见不等式
                      - $$
                        \begin{align*}
                        & a^2 + b^2 \ge 2ab \\
                        & \frac{a_1 + a_2 \cdots + a_n}{n} \le \sqrt[n]{a_1 a_2 \cdots a_n} \\
                        \end{align*}
                        $$
                    - 根据第一问条件
                - 先斩后奏
                  - 草纸上算出极限A
                  - $0 \le |a_{n+1} -A| = |f(a_n)-f(A)| \le k|a_n - A| \le k^2 |a_{n-1}  - A| \le \cdots \le k^n |a_1 - A|$
                - 构造新数列(适用于$a_{n+2}a_{n+1}a_{n}$三项之间的关系）
              - 求$n$项和数列极限
              - 例题
                - $设a_n>0,a_{n+1} = \frac{2(1+a_n)}{2+a_n}(n=1,2,\cdots)证明\lim_{n \to \infty} a_n存在并求极限$
                - $设a_1 = \sqrt{b}\quad a_{n+1} = \sqrt{b + a_n} (n=1,2,\cdots)证明\lim_{n \to \infty} a_n存在并求极限$
          - 推广到更多极限结果
        - 洛必达法则
          当满足以下三点条件时：
          $$
          则有：\lim_{x \to a} \frac{f(x)}{g(x)} = \lim_{x \to a} \frac{f'(x)}{g'(x)}
          $$
           - $$
             当 x \to a 时，函数 f(x) 以及 g(x) 都趋于 0
             $$
           - $$
             在点a的某去心邻域内，函数f'(x) 以及 g'(x) 都存在且g'(x) \ne 0
             $$
           - $$
             \lim_{x\to a} \frac{f'(x)}{g'(x)} 存在(或为无穷大)
             $$
        - 拉格朗日中值定理
          - 特点：一个函数减去另外一个函数
          
        - 泰勒公式
          - $$
            \begin{align*}
            & f(x) = f(a) + f'(a)(x-a) + \frac{f''(a)}{2!}(x-a)^2 + \cdots + \frac{f^{(n)}(a)}{n!}(x-a)^n + R_n(x) \\
            & e^x = 1+x+\frac{x^2}{2!} + \frac{x^3}{3!} + \frac{x^4}{4!} + \cdots + \frac{x^n}{n!} + R_n(x) \\
            & \ln(1+x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \frac{x^4}{4} + \cdots + \frac{x^n}{n} + R_n(x) \\
            & \frac{1}{1+x} = 1 - x + x^2 - x^3 + \cdots + x^n + R_n(x) \\
            & \frac{1}{1-x} = 1 + x + x^2 + x^3 + \cdots + x^n + R_n(x) \\
            & \frac{1}{1+x^2} = 1 - x^2 + x^4 - x^6 + \cdots + x^n + R_n(x) \\
            & \arctan x = x - \frac{1}{3}x^3 + \frac{1}{5}x^5 - \frac{1}{7}x^7 + \cdots + x^n + R_n(x) \\
            & \sin x = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \frac{x^7}{7!} + \cdots + \frac{x^{2n+1}}{2n+1!} + R_n(x) \\
            & \cos x = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \frac{x^6}{6!} + \cdots + \frac{x^{2n}}{2n!} + R_n(x) \\
            & \tan x = x + \frac{1}{3}x^3 + \frac{2}{15}x^5 + \frac{17}{315}x^7 + \cdots + R_n(x) \\
            \end{align*}
            $$
        - 掌握常用的等价无穷小代换
          |||
          |---|---|
          |$\tan x$|$x$|
          |$\arcsin x$|$x$|
          |$a^x - 1$|$x\ln{a}$|
          |$(1 + x)^a - 1$|$ax$|
          
      - ==极限求解思路==
        - 求解极限三步骤：代入、分类、化解(抓致0因子,抓大头，泰勒展开，洛必达)
      - 例题
        - 掌握无穷大变量的大小关系
            $$
            \begin{align*}
            \lim_{x \to 0} \frac{\ln(\cos x)}{x^2}
            &= \lim_{x \to 0} \ln(\cos x)^{\frac{1}{x^2}}\\
            &= \lim_{x \to 0} \ln(1 + \cos x - 1)^{\frac{1}{x^2}}\\
            &= \lim_{x \to 0} \ln(1 + \cos x - 1)^{(\cos x - 1)\frac{1}{x^2(\cos x - 1)}}\\
            &= \lim_{x \to 0} \frac{1}{x^2(\cos x - 1)}\\
            \end{align*}
            $$ 
            $$
            \begin{align*}
            \lim_{x \to 0} (\cos x)^{\frac{1}{x^2}}
            &= \lim_{x \to 0} e^{{\frac{1}{x^2}}\ln {(1 + \cos x - 1)}}\\
            &= \lim_{x \to 0} e^{{\frac{\cos x - 1}{x^2}}\ln {(1 + \cos x - 1)^{\frac{1}{\cos x - 1}}}}\\
            &= e^{-\frac{1}{2}}
            \end{align*}
            $$ 
            $$
            \begin{align*}
            \lim_{x \to 0} (\cos x)^{\frac{1}{x^2}}
            &= \lim_{x \to 0} (1 + \cos x - 1)^{\frac{1}{\cos x - 1}\frac{\cos x - 1}{x^2}} \\
            &= \lim_{x \to 0} e^{\frac{\cos x - 1}{x^2}} \\
            &= e^{-\frac{1}{2}}
            \end{align*}
            $$ 
        - $$
          \begin{align*}
          \lim_{x \to 0} \frac{\sin 3x}{\arcsin x} &= \lim_{x \to 0} \frac{3x}{x} \\
          &= 3
          \end{align*} \text{(等价无穷小替换)}
          $$
        - $$
          \begin{align*}
          \lim_{x \to 0} \frac{\tan 3x}{\sqrt{1 + x} - 1} &= \lim_{x \to 0} \frac{x}{\frac{1}{2}x} \\
          &= 2
          \end{align*} \text{(等价无穷小替换)}
          $$
        - $$
          \begin{align*}
          \lim_{x \to 3} \frac{e^{x -3} - 1}{\sin(2x - 6)} &= \lim_{x \to 0} \frac{x - 3}{2x - 6} \\
          &= \frac{1}{2}
          \end{align*} \text{(等价无穷小替换)}
          $$
        - $$
          \begin{align*}
          \lim_{x \to 0} \frac{ln{(\cos x})}{x^2} &= \lim_{x \to 0} \frac{ln(1 + \cos x - 1)}{x^2} \\
          &= \lim_{x \to 0} \frac{\cos x - 1}{x^2} \\
          &= \lim_{x \to 0} \frac{-\frac{x^2}{2}}{x^2} \\
          &= -\frac{1}{2} \\
          \end{align*} \text{(等价无穷小替换)}
          $$
        - $$
          \begin{align*}
          \lim_{x \to 1} \frac{\cos (\frac{\pi}{2}x)}{x - 1} &= \lim_{x \to 1} \frac{\cos (\frac{\pi}{2}(x - 1 + 1))}{x - 1} \\
          &= \lim_{x \to 1} \frac{\cos (\frac{\pi}{2}(x - 1) + \frac{\pi}{2}))}{x - 1} \\
          &= \lim_{x \to 1} \frac{-\sin (\frac{\pi}{2}(x-1))}{x - 1} \\
          &= \lim_{x \to 1} \frac{-\frac{\pi}{2}(x-1)}{x - 1} \\
          &= -\frac{\pi}{2} \\
          &= 令t=x-1 x = t+1 \lim_{t \to 0} \frac{\cos(\frac{\pi}{2}(t-1))}{t}
          \end{align*} \text{(等价无穷小替换)}
          $$
        - $$
          \begin{align*}
          \lim_{x \to \infty} x\sin(\frac{1}{x})&= \lim_{x \to \infty} x\frac{1}{x} \\
          &= 1
          \end{align*} \text{(等价无穷小替换)}
          $$
        - $$
          \begin{align*}
          \lim_{x \to 0} \frac{\tan x - \sin x}{x^3} &= \lim_{x \to 0} \frac{\tan x(1 - \cos x)}{x^3} \\
          &= \frac{1}{2}
          \end{align*} \text{(等价无穷小替换)}
          $$
        - $$
          \begin{align*}
          \lim_{x \to 2}\left( \frac{1}{x - 2} - \frac{4}{x^2 - 4} \right)
              &= \lim_{x \to 2}\left( \frac{x + 2}{x^2 - 4} - \frac{4}{x^2 - 4} \right) \\
              &= \lim_{x \to 2} \frac{x - 2}{x^2 - 4} \\
              &= \lim_{x \to 2} \frac{1}{x + 2} \\
              &= \frac{1}{4}
          \end{align*}
          $$
        - $$
          \begin{align*}
          \lim_{x \to 2}\left( \frac{x^2 - 5x + 6}{x^2 - 4} \right)
          &= \lim_{x \to 2}\left( \frac{(x-2)(x-3)}{(x-2)(x+2)} \right) \\
          &= \lim_{x \to 2}\left( \frac{x-3}{x+2} \right) \\
          &= \frac{2-3}{2+2} \\
          &= -\frac{1}{4}
          \end{align*}
          $$
        - $$
          \begin{align*}
          \lim_{x \to 1}\left( \frac{\sqrt{3-x} - \sqrt{1+x}}{x^2 +x - 2} \right) 
          &= \lim_{x \to 1}\left( \frac{(\sqrt{3-x} - \sqrt{1+x})\left( {\sqrt{3-x} + \sqrt{1+x}} \right)}{(x^2 +x - 2)\left( {\sqrt{3-x} + \sqrt{1+x}} \right)} \right) \\
          &= \lim_{x \to 1}\left( \frac{2 - 2x}{(x - 1)(x+2)\left( {\sqrt{3-x} + \sqrt{1+x}} \right)} \right) \\
          &= \lim_{x \to 1}\left( \frac{-2 (x -1)}{(x - 1)(x+2)\left( {\sqrt{3-x} + \sqrt{1+x}} \right)} \right) \\
          &= \lim_{x \to 1}\left( \frac{-2}{(x+2)\left( {\sqrt{3-x} + \sqrt{1+x}} \right)} \right) \\
          &=  \frac{-\sqrt{2}}{6} 
          \end{align*}
          $$
        - $$
          \begin{align*}
          \lim_{x \to +\infty}\left( \sqrt{x^2 + x}  - x\right) 
          &= \lim_{x \to +\infty}\left( \frac{x}{\sqrt{x^2 + x}  + x}\right) 
          &= \lim_{x \to +\infty}\left( \frac{1}{\sqrt{1 + \frac{1}{x}}  + 1}\right) 
          &= \frac{1}{2}
          \end{align*}
          $$
        - $$
          \begin{align*}
          \lim_{x \to \infty} \frac{5x^2 + 6x}{7x^2 + 8x}
          &= \frac{5}{7}
          \end{align*}
          $$
        - $$
          \begin{align*}
          \lim_{x \to \infty} \left( 1 + \frac{1}{x} \right) \left(2 - \frac{1}{x^2} \right)
          &= 2
          \end{align*}
          $$
        - $$
          \begin{align*}
          \lim_{x \to 0} \frac{\left(1 + x \right)^3 - 1}{x} 
          &= \lim_{x \to 0} \frac{\left(1 + 3x + 3x^3 + x^3  - 1\right)}{x} \\
          &= \lim_{x \to 0} \left(3 + 3x + x^2 \right)  \\
          &= 3 
          \end{align*}
          $$
        - $$
          \begin{align*}
          \lim_{x \to 0} \frac{ \sqrt{1 + x} - 1}{x} 
          &= \lim_{x \to 0} \frac{x}{x (\sqrt{1 + x} + 1)}  \\
          &= \lim_{x \to 0} \frac{1}{(\sqrt{1 + x} + 1)}  \\
          &= \frac{1}{2} 
          \end{align*}
          $$
        - $$
          \begin{align*}
          \lim_{x \to 3} \frac{x^2 - 5x + 6}{x^2 - 6x + 9}
          &= \lim_{x \to 3} \frac{(x-3)(x-2)}{(x-3)(x-3)}
          &= \lim_{x \to 3} \frac{(x-2)}{(x-3)}
          &= \infty 
          \end{align*}
          $$
    - 函数连续性
      - 连续函数的定义1:
        - 设函数 $f(x)$ 在点 $x_0 = a$ 的邻域内有定义，如果 $\lim_{x \to a} f(x) = f(a)$，则称 $f(x)$ 在 $x = a$ 处连续。
      - 连续函数的定义2:
        - 设函数 $f(x)$ 在点 $x = a$ 的邻域内有定义，如果 $\lim_{\Delta x \to a^-} f(x_0 + \Delta x) - f(x_0) = 0$，则称 $f(x)$ 在 $x = a$ 处连续。
      - 可去间断点：$\lim_{x \to a^-}f(x) = \lim_{x \to a^+}f(x) \ne f(x)$
      - 跳跃间断点：$\lim_{x \to a^-}f(x) \ne \lim_{x \to a^+}f(x)$
      - 无穷间断点：$\lim_{x \to a_0}f(x) = \infty$
      - 震荡间断点
      - 性质
        - 有界性与最大值最小值定理：在闭区间上连续的函数在该区间上有界且一定能取得它的最大值和最小值
        - 零点定理：设函数$f(x)$在闭区间$[a,b]$上连续，且$f(a)f(b)<0$，则$f(x)$在$(a,b)$上一定有零点$\xi$,且$f(\xi) = 0$
        - 介值定理：设函数$f(x)$在闭区间$[a,b]$上连续，且在这区间的端点取不同的函数值：$f(a) = A, f(b)=B$，则对于A与B之间的任意一个$C$ ，在闭区间$[a,b]$内至少存在一个点$\xi$，使得$f(\xi) = C(a < \xi < b)$
      - 例题
        - $$
          \begin{align*}
          求 f(x) = \frac{x^2 -1}{x^2 - 3x + 2} 间断点
          \end{align*}
          $$
    - 求渐近线
      - **垂直渐近线**（铅直渐近线）：若 $\lim_{x \to x_0} f(x) = \infty$，则 $x = x_0$ 是垂直渐近线
        - 找法：分母为零但分子不为零的点（函数的无定义点），如 $f(x) = \dfrac{1}{x-1}$，$x=1$ 为垂直渐近线
        - 需要分别检查 $x \to x_0^-$ 和 $x \to x_0^+$，只要一侧趋于 $\infty$ 就算
      - **水平渐近线**：若 $\lim_{x \to +\infty} f(x) = b$ 或 $\lim_{x \to -\infty} f(x) = b$，则 $y = b$ 是水平渐近线
        - 需要左右两侧（$+\infty$ 和 $-\infty$）分别检查，两侧渐近线可以不同
        - 分子分母同次有理函数：水平渐近线 $y = \dfrac{\text{最高次系数比}}{}$
      - **斜渐近线**：若 $\lim_{x \to \infty} \dfrac{f(x)}{x} = a \ (a \neq 0)$ 且 $\lim_{x \to \infty}\big[f(x) - ax\big] = b$，则 $y = ax + b$ 是斜渐近线
        - 找法：先求斜率 $a = \lim_{x \to \infty} \dfrac{f(x)}{x}$，再求截距 $b = \lim_{x \to \infty}\big[f(x) - ax\big]$
        - 水平渐近线是斜渐近线 $a = 0$ 的特例；存在水平渐近线时就不会再有斜渐近线
      - **做题步骤**：
        - 0. **求定义域**：先确定 $f(x)$ 的定义域（分母 $\neq 0$、根号内 $\ge 0$、$\ln$ 真数 $> 0$ 等），无定义点即垂直渐近线的候选
        - 1. 找无定义点，逐个检查 $\lim f(x) = \infty$？→ 垂直渐近线
        - 2. 分别求 $\lim_{x \to \pm\infty} f(x)$ → 水平渐近线
        - 3. 若 $x \to \infty$ 时 $f(x)$ 无水平极限，再求 $a = \lim \frac{f(x)}{x}$、$b = \lim[f(x)-ax]$ → 斜渐近线
    - 导数与微分
      - 导数基本定义
        定义
        $$
        dy/dx=\lim_{\Delta x \to 0}\frac{\Delta y}{\Delta x}
        $$
      - 导数性质
        可导一定连续，连续不一定可导
      - 导数基本运算
        - $$
          \begin{align*}
          \frac {\Delta y}{\Delta x} &= \lim_{\Delta x \to 0} \frac{\sin (x + \Delta x) - \sin x}{\Delta x} \\
          &= \lim_{\Delta x \to 0} \frac{\sin x \cos \Delta x + \cos x \sin \Delta x - \sin x}{\Delta x}\\
          &= \lim_{\Delta x \to 0} \frac{\sin x (\cos \Delta x - 1 )+ \cos x \sin \Delta x}{\Delta x}\\
          &= \lim_{\Delta x \to 0} \frac{-2\sin x \sin^2 \frac{\Delta x}{2} + \cos x \sin \Delta x}{\Delta x}\\
          &= \lim_{\Delta x \to 0} \frac{-2\sin x \sin^2 \frac{\Delta x}{2}}{\Delta x} + \lim_{\Delta x \to 0} \frac{\cos x \sin \Delta x}{\Delta x}\\
          &= \lim_{\Delta x \to 0} -\frac{\sin x \sin^2 \frac{\Delta x}{2}}{\frac{\Delta x}{2}} + \lim_{\Delta x \to 0} \frac{\cos x \sin \Delta x}{\Delta x}\\
          &= \lim_{\Delta x \to 0} -\sin x \sin \frac{\Delta x}{2} + \lim_{\Delta x \to 0} \frac{\cos x \sin \Delta x}{\Delta x}\\
          &= \cos x \\
          \end{align*}
          $$
        - $$
          \begin{align*}
          \frac {\Delta y}{\Delta x} &= \lim_{\Delta x \to 0} \frac{\cos (x + \Delta x) - \cos x}{\Delta x} \\
          &= \lim_{\Delta x \to 0} \frac{\cos x \cos \Delta x - \sin x \sin \Delta x - \cos x}{\Delta x}\\
          &= \lim_{\Delta x \to 0} \frac{\cos x (\cos \Delta x - 1 )- \sin x \sin \Delta x}{\Delta x}\\
          &= \lim_{\Delta x \to 0} \frac{-2\cos x \sin^2 \frac{\Delta x}{2} - \sin x \sin \Delta x}{\Delta x}\\
          &= \lim_{\Delta x \to 0} \frac{-2\cos x \sin^2 \frac{\Delta x}{2}}{\Delta x} - \lim_{\Delta x \to 0} \frac{\sin x \sin \Delta x}{\Delta x}\\
          &= \lim_{\Delta x \to 0} \frac{-\cos x \sin^2 \frac{\Delta x}{2}}{\frac{\Delta x}{2}} - \lim_{\Delta x \to 0} \frac{\sin x \sin \Delta x}{\Delta x}\\
          &= \lim_{\Delta x \to 0} -\cos x \sin \frac{\Delta x}{2} - \lim_{\Delta x \to 0} \frac{\sin x \sin \Delta x}{\Delta x}\\
          &= -\sin x \\
          \end{align*}
          $$
        - $$
          \begin{align*}
          \frac {\Delta y}{\Delta x} &= \lim_{\Delta x \to 0} \frac{e^{x + \Delta x} - e^x}{\Delta x} \\
          &= \lim_{\Delta x \to 0} \frac{e^{x}(e^{\Delta x} - 1)}{\Delta x}\\
          &= e^{x}
          \end{align*}
          $$
        - $$
          \begin{align*}
          \frac {\Delta y}{\Delta x} &= \lim_{\Delta x \to 0} \frac{a^{x + \Delta x} - a^x}{\Delta x} \\
          &= \lim_{\Delta x \to 0} \frac{a^{x}(a^{\Delta x} - 1)}{\Delta x}\\
          &= \lim_{\Delta x \to 0} \frac{a^{x}(e^{{\Delta x}ln a} - 1)}{\Delta x}\\
          &= a^{x}\ln a
          \end{align*}
          $$
        - $$
          \begin{align*}
          \frac {\Delta y}{\Delta x} &= \lim_{\Delta x \to 0} \frac{a^{x + \Delta x} - a^x}{\Delta x} \\
          &= \lim_{\Delta x \to 0} \frac{a^{x}(a^{\Delta x} - 1)}{\Delta x}\\
          &= \lim_{\Delta x \to 0} \frac{a^{x}(e^{{\Delta x}ln a} - 1)}{\Delta x}\\
          &= a^{x}\ln a
          \end{align*}
          $$
        - $$
          \begin{align*}
          \frac {\Delta y}{\Delta x} &= \lim_{\Delta x \to 0} \frac{\log_a^{x + \Delta x} - \log_a^x}{\Delta x} \\
          &= \lim_{\Delta x \to 0} \frac{\log_a^{1 + \frac{\Delta x}{x}}}{\Delta x} \\
          &= \lim_{\Delta x \to 0} \frac{\log_a^{(1 + \frac{\Delta x}{x})^{\frac{x}{\Delta x}\times{\frac{\Delta x}{x}}}}}{\Delta x} \\
          &= \lim_{\Delta x \to 0} \frac{{\frac{\Delta x}{x}}\log_a^{(1 + \frac{\Delta x}{x})^{\frac{x}{\Delta x}}}}{\Delta x} \\
          &= \lim_{\Delta x \to 0} \frac{{\frac{1}{x}}\log_a^{(1 + \frac{\Delta x}{x})^{\frac{x}{\Delta x}}}}{1} \\
          &= \lim_{\Delta x \to 0} {\frac{1}{x}}\log_a^{(1 + \frac{\Delta x}{x})^{\frac{x}{\Delta x}}} \\
          &= {\frac{1}{x}}\log_a^{e} \\
          &= {\frac{1}{x\ln^a}} \\
          \end{align*}
          $$
        - $$
          \begin{align*}
          \frac {\Delta y}{\Delta x} &= \lim_{\Delta x \to 0} \frac{(x+ \Delta x)^{n} - x^n}{\Delta x} \\
          &= \lim_{\Delta x \to 0} \frac{x^n + nx^{n -1}\Delta x - x^n}{\Delta x}\\
          &= nx^{n -1}
          \end{align*}
          $$
      - 基本求导公式
        - 常数：$(C)' = 0$
        - 幂函数：$(x^n)' = n x^{n-1}$
        - 三角函数：
          $(\sin x)' = \cos x$,
          $(\cos x)' = -\sin x$,
          $(\tan x)' = \sec^2 x$,
          乘除法法则
          $(\cot x)' = -\csc^2 x$,
          $(\sec x)' = \sec x \tan x$,
          $(\csc x)' = -\csc x \cot x$
        - 指数函数：$(a^x)' = a^x \ln a$，$(e^x)' = e^x$
        - 对数函数：$(\log_a x)' = \frac{1}{x \ln a}$，$(\ln |x|)' = \frac{1}{x}$
        - 反三角函数：
          $(\arcsin x)' = \frac{1}{\sqrt{1 - x^2}}$,
          $x = \sin y$,
          $(\arccos x)' = -\frac{1}{\sqrt{1 - x^2}}$,
          $(\arctan x)' = \frac{1}{1 + x^2}$,
          $x = \tan y$,
          $(\operatorname{arccot} x)' = -\frac{1}{1 + x^2}$
      - 运算法则
        如果函数$f(x)$与$g(x)$各自存在导数，则有：
        $$
        \begin{align*}
        & [f(x) \pm g(x)]' = f'(x) + g'(x) \\
        & \left[f(x) \cdot g(x) \right]' = f'(x)g(x) + f(x)g'(x) \\
        & 连乘每个项单独求个导 加在一起,多项相乘也一样 \\
        & (uvw)' = u'vw + uv'w + uvw'\\
        & \left[\frac{f(x)}{g(x)}\right]' = \frac{f'(x)g(x) - f(x)g'(x)}{g^2(x)} (g(x)\ne 0)
        \end{align*}
        $$
        
      - 复合函数求导
        如果函数$f(x)$ 与 $g(x)$ 各自存在导数，则有：$[f(g(x))]' = f'(g(x))\cdot g'(x)$
      - 隐函数求导
      - 参数方程求导
      - 反函数求导
        - 已知$y=f(x)$,且$f(x)$有对应的反函数$g(x)=f^{-1}(x)$,有$x=g(y)$,试用$g(x)、g'(x)、g''(x)$来分别表示$\frac{\mathrm{d}y}{\mathrm{d}x}$和$\frac{\mathrm{d}^2y}{\mathrm{d}x^2}$ 
      - 高阶导数
        - 奇偶性
        - 公式法，找规律
        - 莱布尼茨公式：如果函数$u(x)、v(x)$分别具有n阶导数，那么两者乘积的$n$阶导数为如下形式：
          $$
          \begin{align*}
          [u(x)\cdot v(x)]^{(n)} = C_n^0u^nv + C_n^1u^{(n-1)}v' + C_n^2u^{(n-2)}v'' + \cdots + C_n^{n-1}u'v^{(n-1)} + C_n^nvu^{(n)}
          \end{align*}
          $$
        - 泰勒展开
      - 例题
        - $$
          \begin{align*}
          & y = \frac{e^x}{x^2} + ln3 \\
          & y' = e^xx^{-2} - e^x2x^{-3} \\
          & y' = \frac{e^xx^{2} - e^x2x^{1}}{x^4}
          \end{align*}
          $$
        - $$
          \begin{align*}
          & y = x^2\ln x\cos x \\
          & y' = 2x\ln x\cos x + x^2(\ln x \cos x)' \\
          & y' = 2x\ln x\cos x + x^2(\frac{1}{x}\cos x - \ln x\sin x) \\
          连乘每个项单独求个导
          \end{align*}
          $$
        - 判断函数$y = \sqrt[3]{x}\sin x$ 在 $x =0$ 处是否可导
          $$
          \begin{align*}
          lim_{x \to 0} \frac{\sqrt[3]x - 0}{x}&= \\
          &= lim_{x \to 0} \sqrt[3]{x^2}
        - 已知函数$f(x)$在$x=0$处可导，且$f(0)=1$，$f'(0)=2$，求$lim_{x \to 0} \frac{f(x) - e^x}{\sin x}$
          $$
          \begin{align*}
          =& lim_{x \to 0} \frac{f(x) - e^x}{\sin x} \\
          =& lim_{x \to 0} \frac{f(x) - e^x}{x} \frac{x}{\sin x}\\
          =& lim_{x \to 0} \frac{f(x) - 1 - (e^x - 1)}{x} \frac{x}{\sin x}\\
          =& lim_{x \to 0} (\frac{f(x) - 1}{x} - \frac{e^x - 1}{x} )\frac{x}{\sin x}\\
          =& lim_{x \to 0} (2 - 1)1 \\
          =& 1
          \end{align*}
          $$
        - 已知连续函数$f(x)$有 $lim_{x \to 1} \frac{f(x)}{x^3 -1 } = 1$, 求 $x=1$处的函数切线
          $$
          \begin{align*}
          =& lim_{x \to 1} \frac{f(x)}{x^3 -1 } = 1\\
          =& lim_{x \to 1} \frac{f(x)}{(x - 1)(x^2 + x + 1) } = 1\\
          =& lim_{x \to 1} \frac{f(x) - f(1)}{(x - 1)(x^2 + x + 1) } = 1\\
          =& lim_{x \to 1} \frac{f(x) - f(1)}{(x - 1)} \frac{1}{(x^2 + x + 1) } = 1\\
          =& lim_{x \to 1} \frac{f(x) - f(1)}{(x - 1)} \frac{1}{3} = 1\\
          =& lim_{x \to 1} \frac{f(x) - f(1)}{(x - 1)} = 3\\
          (1,0)
          \end{align*}
          $$
    - 导数与微分的应用
      - 基于微分的近似计算
        $$
        \begin{align*}
        & \mathrm{d}y = y'\mathrm{d}x \\
        & \mathrm{d}(u\pm v) = \mathrm{d}u \pm \mathrm{d}v \\
        & \mathrm{d}(Cu) = C\mathrm{d}u \\
        & \mathrm{d}(uv) =  v\mathrm{d}u + u\mathrm{d}v \\
        & \mathrm{d}\left(\frac{u}{v}\right) = \frac{v\mathrm{d}u - u{\mathrm{d}v}}{v^2} (v\ne 0)
        \end{align*}
        $$
      - 相关变化率问题
        - 列等式，然后注入动态信息
        - 一个路灯高为5.4m，人高1.8m， 当人以2m/s的速度径直朝远离路灯的方向移动时，人影子头顶部分的移动速度时多少？
          $$
          \begin{align*}
          & \frac {\mathrm{d}x_1}{\mathrm{d}t} = 2 \\
          & \frac{x_2}{x_2 - x_1} = 3 \\
          & {x_2} = 3x_2 - 3x_1 \\
          & \frac{2}{3}{x_2} = x_1 \\
          & \frac{2}{3}\frac {\mathrm{d}x_2}{\mathrm{d}t} = 2 \\
          & \frac {\mathrm{d}x_2}{\mathrm{d}t} = 3 \\
          \end{align*}
          $$
      - 切线
        - 给的点在曲线上
        - 给的点不在曲线上 曲线的斜率 = 两点式斜率
        - 过两条曲线的切线 曲线的斜率 = 两点式斜率
      - 函数单调性 凹凸性
        - 步骤
          导数存在或者不存在
          求正负
          一阶导数为0 ，二阶导数正负
        - 单调性
          - 驻点
          - 极值点
            - 一阶导数导数为0或者不存在
              $$
              \begin{align*}
              & 设函数f(x)在点x_0的某邻域U(x_0)内有定义，如果对于去心邻域内的任一x，有 \\
              & f(x) < f(x_0) 或 f(x) > f(x_0) \\
              & 那么就称f(x_0)是函数f(x)的一个极大值 或 极小值 \\
              & 函数f(x)在点x_0 处可导，且在该点处取得极值，则有f'(x_0) = 0 \\
              & 判断极值点的方法： \\
              & 一阶导数：在某一点处一阶导数为0，且在该点左右区间的导数异号 \\
              & 二阶导数：在某一点处一阶导数为0，二阶导为正则取极小值，二阶导为负则取极大值 \\
              \end{align*}
              $$
          - 最值点
        - 凹凸性
          - 拐点
            - $$
              \begin{align*}
              & 设f(x) 在[a,b]上连续，在(a,b)内具有一阶和二阶导数，那么 \\
              & 1.若在(a,b)内f''(x) > 0, 则f(x)在[a,b]上的图形是凹的 \\
              & 2.若在(a,b)内f''(x) < 0, 则f(x)在[a,b]上的图形是凸的 \\
              & 如果曲线y=f(x)在经过点(x_0,f(x_0))时，曲线的凹凸性改变了，那么就称点(x_0,f(x_0))为这曲线的拐点
              \end{align*}
              $$
        - $$
          \begin{align*}
          & 设函数 y=f(x) 在[a,b] 上连续，在(a,b)内可导 \\
          & 如果在(a,b)内f'(x) \ge 0, 则称f(x)在[a,b]上单调递增 \\
          & 如果在(a,b)内f'(x) \le 0, 则称f(x)在[a,b]上单调递减 \\
          \end{align*}
          $$
      - 曲率(数12)
        - **定义**：曲率 $K$ 描述曲线弯曲的程度，越大弯得越厉害
          - 直线：$K = 0$（不弯）
          - 圆：$K = \dfrac{1}{r}$（半径越小，弯得越厉害）
        - **曲率公式**（$y = f(x)$ 显式方程）：
          $$K = \frac{|y''|}{\left(1 + y'^2\right)^{3/2}}$$
        - **参数方程** $\begin{cases} x = x(t) \\ y = y(t) \end{cases}$ 的曲率：
          $$K = \frac{|x'y'' - y'x''|}{\left(x'^2 + y'^2\right)^{3/2}}$$
        - **曲率半径**：$R = \dfrac{1}{K} \ (K \neq 0)$，即与该点弯曲程度相同的圆（密切圆）的半径
          - $R$ 越大，曲线越平坦；$R$ 越小，弯得越急
        - **曲率中心与密切圆**：过该点且与曲线在该点相切、曲率相同的圆，圆心称为曲率中心
    - 不定积分
      - 积分的本质以及牛顿-莱布尼茨公式
        - $$
          \begin{align*}
          & \int_a^b f(x) \, dx = F(b) - F(a) \\
          & \text{其中 } F(x) \text{ 是 } f(x) \text{ 的原函数}
          \end{align*}
          $$
      - 不定积分的基本求解方法
        $$
        \begin{align*}
        & \int k \,\mathrm{d}x = kx + C \\
        & \int x^\mu \,\mathrm{d}x = \frac{x^{\mu+1}}{\mu+1} + C \quad (\mu \neq -1) \\
        & \int \frac{1}{x} \,\mathrm{d}x = \ln|x| + C \\
        & \int e^x \,\mathrm{d}x = e^x + C \\
        & \int a^x \,\mathrm{d}x = \frac{a^x}{\ln a} + C \\
        & \int \sin x \,\mathrm{d}x = -\cos x + C \\
        & \int \cos x \,\mathrm{d}x = \sin x + C \\
        & \int \sec^2 x \,\mathrm{d}x = \tan x + C \\
        & \int \csc^2 x \,\mathrm{d}x = -\cot x + C \\
        & \int \sec x \tan x \,\mathrm{d}x = \sec x + C \\
        & \int \csc x \cot x \,\mathrm{d}x = -\csc x + C \\
        & \int \sec x \,\mathrm{d}x = \ln|\sec x + \tan x| + C \\
        & \int \csc x \,\mathrm{d}x = \ln|\csc x - \cot x| + C \\
        & \int \frac{1}{\sqrt{1 - x^2}} \,\mathrm{d}x = \arcsin x + C \\
        & \int \frac{1}{1 + x^2} \,\mathrm{d}x = \arctan x + C \\

        & \int [f(x) \pm g(x)] \,\mathrm{d}x = \int f(x) \,\mathrm{d}x \pm \int g(x) \,\mathrm{d}x \\
        & \int kf(x)\mathrm d x = k \int f(x) \mathrm d x(x \ne 0) \\

        & \int \frac{1}{x^2 + a^2} \mathrm d x \\
        &= \frac{1}{a^2}\int \frac{1}{(\frac{x}{a})^2 + 1} \mathrm d x \\
        &= \frac{1}{a} \arctan(\frac{x}{a}) + C \\
        & \int \frac{1}{\sqrt {a^2 - x^2}} \mathrm d x \\
        &=\frac{1}{|a|} \int \frac{1}{\sqrt {1 - (\frac{x}{a})^2}} \mathrm d x \\ 
        &= \arcsin\frac{x}{|a|} + C \\
        & \int \frac{1}{\sqrt{x^2 + a^2}} \,\mathrm d x = \ln\!\left|x + \sqrt{x^2 + a^2}\right| + C \\
        & \int \frac{1}{\sqrt{x^2 - a^2}} \,\mathrm d x = \ln\!\left|x + \sqrt{x^2 - a^2}\right| + C \quad (|x| > |a|) \\
        & \int \frac{1}{x^2 - a^2} \,\mathrm d x = \frac{1}{2a}\ln\left|\frac{x-a}{x+a}\right| + C
        \end{align*}
        $$
      - 凑微分法：找到一部分作为另一部分的导数
        - $\mathrm d y = y' \mathrm d x$
        - $$
          \begin{align*}
          & 三角积分函数中的凑微分小技巧，若被积函数表达式R(\sin x, \cos x)存在下列条件： \\
          & R(-\sin x, \cos x) = -R(\sin x, \cos x), 凑出\sin x \mathrm d x = -\mathrm d \cos x \\
          & R(\sin x, -\cos x) = -R(\sin x, \cos x), 凑出\cos x \mathrm d x = \mathrm d \sin x \\
          & R(-\sin x, -\cos x) = R(\sin x, \cos x), 凑出\sec^2 x \mathrm d x = \mathrm d \tan x

          \end{align*}
          $$
      - 有关根号的常见处理：第二类换元法
        - $$
          \begin{align*}
          & \sqrt {2x + 1} = t \\
          & \sqrt[3] {x} = t \\
          & \sqrt {e^x + 1} = t \\
          \end{align*}
          $$
        - 三角代换（利用直角三角形，新老变量取值范围要写出来）：
          $$
          \begin{array}{c|c|c|c}
          \text{被积函数含} & \text{令 } x = & \mathrm{d}x = & \text{根号化为} \\
          \hline
          \sqrt{a^2 - x^2} & a\sin\theta & a\cos\theta\,\mathrm{d}\theta & a\cos\theta \\
          \sqrt{a^2 + x^2} & a\tan\theta & a\sec^2\theta\,\mathrm{d}\theta & a\sec\theta \\
          \sqrt{x^2 - a^2} & a\sec\theta & a\sec\theta\tan\theta\,\mathrm{d}\theta & a\tan\theta
          \end{array}
          $$
        - 直角三角形示意图：

          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 840 200">
            <defs>
              <marker id="arrow" markerWidth="6" markerHeight="6" refX="6" refY="3" orient="auto">
                <path d="M0,0 L6,3 L0,6 Z" fill="#333"/>
              </marker>
            </defs>

            <!-- 第1个: sqrt(a^2-x^2) -->
            <g transform="translate(40,20)">
              <polygon points="0,140 200,140 200,60" fill="#FFD700" stroke="#333" stroke-width="2"/>
              <rect x="185" y="140" width="15" height="15" fill="#fff" stroke="#333" stroke-width="1" transform="rotate(0,192,147)"/>
              <path d="M 0,140 L 15,125" fill="none" stroke="#333" stroke-width="1.5"/>
              <text x="100" y="160" text-anchor="middle" font-size="16">√(a²-x²)</text>
              <text x="210" y="100" text-anchor="start" font-size="16">x</text>
              <text x="80" y="85" text-anchor="middle" font-size="16">a</text>
              <text x="15" y="130" text-anchor="middle" font-size="14" fill="#666">θ</text>
              <text x="100" y="180" text-anchor="middle" font-size="12" fill="#888" font-style="italic">x = a sinθ</text>
              <text x="100" y="195" text-anchor="middle" font-size="13" font-weight="bold">√(a²-x²) 型</text>
            </g>

            <!-- 第2个: sqrt(a^2+x^2) -->
            <g transform="translate(320,20)">
              <polygon points="0,140 160,140 160,70" fill="#FFD700" stroke="#333" stroke-width="2"/>
              <rect x="145" y="140" width="15" height="15" fill="#fff" stroke="#333" stroke-width="1"/>
              <path d="M 0,140 L 15,128" fill="none" stroke="#333" stroke-width="1.5"/>
              <text x="80" y="160" text-anchor="middle" font-size="16">a</text>
              <text x="170" y="105" text-anchor="start" font-size="16">x</text>
              <text x="60" y="85" text-anchor="middle" font-size="16">√(a²+x²)</text>
              <text x="15" y="130" text-anchor="middle" font-size="14" fill="#666">θ</text>
              <text x="80" y="180" text-anchor="middle" font-size="12" fill="#888" font-style="italic">x = a tanθ</text>
              <text x="80" y="195" text-anchor="middle" font-size="13" font-weight="bold">√(a²+x²) 型</text>
            </g>

            <!-- 第3个: sqrt(x^2-a^2) -->
            <g transform="translate(600,20)">
              <polygon points="0,140 130,140 130,75" fill="#FFD700" stroke="#333" stroke-width="2"/>
              <rect x="115" y="140" width="15" height="15" fill="#fff" stroke="#333" stroke-width="1"/>
              <path d="M 0,140 L 15,128" fill="none" stroke="#333" stroke-width="1.5"/>
              <text x="65" y="160" text-anchor="middle" font-size="16">a</text>
              <text x="140" y="110" text-anchor="start" font-size="16">√(x²-a²)</text>
              <text x="45" y="85" text-anchor="middle" font-size="16">x</text>
              <text x="15" y="130" text-anchor="middle" font-size="14" fill="#666">θ</text>
              <text x="65" y="180" text-anchor="middle" font-size="12" fill="#888" font-style="italic">x = a secθ</text>
              <text x="65" y="195" text-anchor="middle" font-size="13" font-weight="bold">√(x²-a²) 型</text>
            </g>
          </svg>
      - 分部积分：用于处理多种类型函数组合搭配
        - $$
          \int u\mathrm d v = uv - \int v\mathrm d u
          $$
      - 特定类型的积分：有理分式积分
        - 变真分式
        - 拆分母 留数法 （乘分母，分母为0）
      - 例题
        - $$
          \begin{align*}
          & \int e^x(3 - \frac{e^{-x}}{\sqrt{x}}) \mathrm d x \\
          &= \int 3e^x - \frac{1}{\sqrt{x}} \mathrm d x \\
          &= 3\int e^x\mathrm d x - \int\frac{1}{\sqrt{x}} \mathrm d x \\
          &= 3e^x - 2x^{\frac{1}{2}} + C\\
          \end{align*}
          $$
        - $$
          \begin{align*}
          & \int \cos^{2}\frac{x}{2} \mathrm d x \\
          &= \int \frac{\cos x + 1}{2} \mathrm d x \\
          &= \int \frac{\cos x}{2} \mathrm d x  + \int \frac{1}{2} \mathrm d x \\
          &= \frac{\sin x}{2} + \frac{x}{2} + C
          \end{align*}
          $$
        - $$
          \begin{align*}
          & \int \frac{1}{3x + 2} \mathrm d x \\
          &= \frac{1}{3} \int \frac{1}{3x + 2} \cdot 3 \mathrm d x \\
          &= \frac{1}{3} \ln|3x + 2| + C
          \end{align*}
          $$
        - $$
          \begin{align*}
          & \int \frac{3x - 1}{x^2 - 2x - 3} \mathrm d x \\
          &=  \int \frac{2x - 2 + x + 1}{x^2 - 2x - 3} \mathrm d x \\
          &=  \int \frac{2x - 2}{x^2 - 2x - 3} \mathrm d x + \int \frac{x + 1}{x^2 - 2x - 3} \mathrm d x \\
          &=  \ln|x^2 - 2x - 3| + \int \frac{1}{x - 3} \mathrm d x + C \\
          &=  \ln|x^2 - 2x - 3| + \ln|x - 3| + C\\
          \end{align*}
          $$
        - $$
          \begin{align*}
          & \int \frac{1}{x^2 + 4x + 5} \mathrm d x \\
          &=  \int \frac{1}{(x+2)^2 + 1} \mathrm d x \\
          &= \arctan (2+x) + C
          \end{align*}
          $$
        - $$
          \begin{align*}
          & \int \frac{1}{x^2 + a^2} \mathrm d x \\
          &= \frac{1}{a^2}\int \frac{1}{(\frac{x}{a})^2 + 1} \mathrm d x \\
          &= \frac{1}{a} \arctan(\frac{x}{a}) + C
          \end{align*}
          $$
        - $$
          \begin{align*}
          & \int \frac{1}{\sqrt {a^2 - x^2}} \mathrm d x \\
          &=\frac{1}{|a|} \int \frac{1}{\sqrt {1 - (\frac{x}{a})^2}} \mathrm d x \\ 
          &= \arcsin\frac{x}{|a|} + C
          \end{align*}
          $$
    - 定积分
      - 定积分的含义与基本性质
        - 与变量无关
      - 定积分运算
        - 奇偶性
        - $$
          \int_a^{b} f(x) \,\mathrm{d}x 
          =\int_a^{b} f(a+b-x) \,\mathrm{d}x 
          $$
        - 轮换对称性
          - **公式**：
            $$\int_a^b f(x)\,\mathrm{d}x = \int_a^b f(a+b-x)\,\mathrm{d}x$$
          - **推导**：令 $t = a + b - x$，则 $\mathrm{d}t = -\mathrm{d}x$，积分限 $x:a\to b$ 变为 $t:b\to a$，换序后回到 $[a,b]$：
            $$\int_a^b f(x)\,\mathrm{d}x = -\int_b^a f(a+b-t)\,\mathrm{d}t = \int_a^b f(a+b-t)\,\mathrm{d}t$$
          - **核心技巧：与自身相加**
            $$2I = \int_a^b\big[f(x) + f(a+b-x)\big]\,\mathrm{d}x$$
            若 $f(x) + f(a+b-x)$ 恰为常数或简单函数，立刻解出 $I$
          - **适用特点**：
            - 区间 $[a,b]$ 有限，被积函数复杂、直接求原函数困难
            - 被积函数关于区间中点有对称/互补关系时最有效（常见 $\sin$、$\cos$、$\ln$、$\arctan$ 混合式）
            - 常用特例：$[0,1]$ 用 $f(1-x)$，$[0,\pi]$ 用 $f(\pi-x)$，$[-\pi,\pi]$ 用 $f(-x)$（退化为奇偶性）
            - 典型例：$\displaystyle\int_0^\pi \frac{x\sin x}{1+\cos^2 x}\,\mathrm{d}x$，相加后 $\dfrac{x\sin x}{1+\cos^2x}+\dfrac{(\pi-x)\sin x}{1+\cos^2x}=\dfrac{\pi\sin x}{1+\cos^2x}$ 直接可积
        - 华莱士（Wallis）公式（点火公式）
          $$
          \int_0^{\frac{\pi}{2}} \sin^n x \,\mathrm{d}x 
          = \int_0^{\frac{\pi}{2}} \cos^n x \,\mathrm{d}x 
          = 
          \begin{cases}
            \displaystyle \frac{n-1}{n} \cdot \frac{n-3}{n-2} \cdots \frac{1}{2} \cdot \frac{\pi}{2}, & n \text{ 为偶数} \\[8pt]
            \displaystyle \frac{n-1}{n} \cdot \frac{n-3}{n-2} \cdots \frac{2}{3} \cdot 1, & n \text{ 为奇数}
          \end{cases}
          $$
        - 引力
          - **万有引力定律**：两质点质量 $m_1,m_2$，相距 $r$，引力大小 $F = G\dfrac{m_1m_2}{r^2}$（$G$ 为引力常量），方向沿两质点连线
        - 变力做功
        - 压强（液体静压力）
          - **基础公式**：压强 $P = \rho g h$
            - $\rho$ 液体密度，$g$ 重力加速度，$h$ 到液面的深度
            - 液体内部压强只与深度有关，同一深度压强处处相等
          - **压力**：$F = P \cdot S$（压强 × 面积）
            - 若受压面水平（各处深度相同）：直接 $F = \rho g h S$
            - 若受压面竖直浸入液体（各处深度不同）：需用**微元法**
          - **微元法**：将受力面切成水平薄片，深度 $x$ 处厚度 $\mathrm{d}x$，压强 $\rho g x$，微元压力
            $$\mathrm{d}F = \rho g x \cdot l(x)\,\mathrm{d}x$$
            总压力
            $$F = \rho g \int_a^b x \cdot l(x)\,\mathrm{d}x$$
            - $l(x)$ 为深度 $x$ 处薄片的水平宽度，$[a, b]$ 为受压面的深度范围
          - **适用特点**：
            - 典型题：竖直矩形/梯形闸门、水坝受水压力
            - 关键三步：定深度函数 $x$、定宽度函数 $l(x)$、定积分限 $[a, b]$
            - 注意坐标系：常取液面为原点、向下为 $x$ 轴正向
            - 单位：$\rho$（kg/m³）、$g$ = 9.8 m/s²（有时取 10）、深度（m）→ 压力（N）
      - 变上限积分 基本上就是求导数
        - $$
          \int_0^x f(t) \mathrm{d}t = f(x) \\
          \int_0^x e^{t^2} \mathrm{d}t \quad S'(x)=e^{x^2} \\
          \int_0^{\sin x} e^{t} \mathrm{d}t \quad S'(x)=e^{\sin x}\cos x \\
          \int_0^{x} xe^{t} \mathrm{d}t \quad S'(x)=x'\int_0^{x} xe^{t} \mathrm{d}t + x\left(\int_0^{x} xe^{t} \mathrm{d}t \right)'\\
          \int_0^x \sin(x+t)\mathrm d t \quad u=x+t \quad \int_x^{2x} \sin(u)\mathrm d u \quad S'=2\sin 2x - \sin x
          $$
      - 广义积分
        - $$
          \int_a^b f(x) \,\mathrm{d}x \quad a,b固定，存在c \in [a,b]使得 \lim_{x\to c} f(x)= \infty \\
          \int_a^{+\infty} f(x) \,\mathrm{d}x  \\
          \int_{-\infty}^a f(x) \,\mathrm{d}x  \\
          \int_{-\infty}^{+\infty} f(x) \,\mathrm{d}x  \\
          $$
        - 指数函数与对数函数的广义积分
          - **指数函数**（无穷区间型）
            - $\displaystyle\int_0^{+\infty} e^{-ax}\,\mathrm{d}x = \frac{1}{a} \ (a>0)$，收敛
            - $\displaystyle\int_{-\infty}^{0} e^{ax}\,\mathrm{d}x = \frac{1}{a} \ (a>0)$，收敛
            - $\displaystyle\int_0^{+\infty} e^{ax}\,\mathrm{d}x$（$a>0$）发散（$e^{ax}\to+\infty$）
            - $\displaystyle\int_{-\infty}^{+\infty} e^{-x^2}\,\mathrm{d}x = \sqrt{\pi}$（高斯/泊松积分）
            - $\displaystyle\int_0^{+\infty} x^n e^{-x}\,\mathrm{d}x = n!$（$\Gamma$ 函数）
          - **对数函数**（瑕积分型，$x=0$ 为瑕点）
            - $\displaystyle\int_0^1 \ln x\,\mathrm{d}x = -1$，收敛（$\ln x$ 在 $0$ 处增长极慢，是可积的弱奇点）
            - 对数弱奇性：$\ln x$ 在 $x\to 0^+$ 时比任何幂函数 $x^{-\alpha}\ (\alpha>0)$ 都弱，故 $\displaystyle\int_0^1 x^\alpha \ln x\,\mathrm{d}x$ 在 $\alpha > -1$ 时恒收敛
            - $\displaystyle\int_1^{+\infty} \frac{1}{x\ln x}\,\mathrm{d}x$ 发散（$\ln\ln x \to +\infty$），而 $\displaystyle\int_1^{+\infty} \frac{1}{x(\ln x)^p}\,\mathrm{d}x$ 在 $p>1$ 时收敛
          - **适用特点**：
            - 指数型：判据是**衰减速度**——$e^{-ax}$（$a>0$）指数衰减必收敛，比任何幂函数都快
            - 对数型：$x=0$ 处是**弱奇点**（收敛），$x\to+\infty$ 处增长**最慢**（单独 $\ln x$ 发散）
        - 定义法
        - 和标杆函数比，瑕点处极限为常数，然后替换为标杆函数判敛散性
        - 比较判别法（判断敛散性的核心工具）
          - **收敛方向**：若 $0 \le f(x) \le g(x)$ 且 $\int g$ 收敛，则 $\int f$ 收敛
            - "比收敛的还小，必收敛"
          - **发散方向**：若 $f(x) \ge g(x) \ge 0$ 且 $\int g$ 发散，则 $\int f$ 发散
            - "比发散的还大，必发散"
          - **两个前提**：
            - 非负性：$f \ge 0$；$f$ 有正有负时改用绝对收敛判别（$\int|f|$ 收敛 $\Rightarrow$ $\int f$ 收敛）
            - 方向不能反：比收敛的大 → 无法判断；比发散的小 → 无法判断
          - **常用标杆**：
            - 指数标杆：$e^{-ax}$（$a>0$）——指数衰减比任何幂函数都快，含 $e$ 的被积函数用它
            - 幂标杆：$\dfrac{1}{x^p}$——用 $p$ 积分判据，$\int_1^{+\infty}\frac{1}{x^p}$ 在 $p>1$ 收敛，$\int_0^1\frac{1}{x^p}$ 在 $p<1$ 收敛
        - $p$ 积分的敛散性（$x^p$ 的广义积分判据）
          $$
          \begin{aligned}
          &\int_0^1 \frac{1}{x} \,\mathrm{d}x \quad &\text{发散（} \ln x \to -\infty \text{）}\\[4pt]
          &\int_0^1 \frac{1}{x^2} \,\mathrm{d}x \quad &\text{发散（} -\frac{1}{x} \to \infty \text{）}\\[4pt]
          &\int_0^1 \frac{1}{\sqrt{x}} \,\mathrm{d}x \quad &p=\tfrac{1}{2}<1,\ \text{收敛}=2\\[4pt]
          &\int_1^{+\infty} \frac{1}{x} \,\mathrm{d}x \quad &\text{发散（} \ln x \to +\infty \text{）}\\[4pt]
          &\int_1^{+\infty} \frac{1}{x^2} \,\mathrm{d}x \quad &p=2>1,\ \text{收敛}=1\\[4pt]
          &\int_1^{+\infty} \frac{1}{\sqrt{x}} \,\mathrm{d}x \quad &p=\tfrac{1}{2}<1,\ \text{发散（} 2\sqrt{x} \to +\infty \text{）}
          \end{aligned}
          $$
        - 偶倍奇零要积分收敛才能用
      - 积分应用 旋转体体积与面积
          $$
          \begin{aligned}
          &\int_a^b \pi f^2(x) \mathrm{d}x\\[4pt]
          \end{aligned}
          $$
      - 利用定积分进行数列求和
        $$
        \begin{aligned}
        &\int_3^5 x^2 \mathrm{d}x = \\[4pt]
        \end{aligned}
        $$
    - 常微分方程
      - ==微分方程分类总览==
        - 按阶数分：一阶 / 二阶 / 高阶
        - 在每一阶内按线性/非线性分
        - 只有线性方程才分齐次/非齐次
        - 结构：
          - 一阶方程
            按照线性、可分离变量、齐次方式考虑，其中13考虑xy颠倒
            - 线性：$y' + P(x)y = Q(x)$
              - 齐次（$Q(x)=0$）：通解 $y = Ce^{-\int P(x)\mathrm{d}x}$
              - 非齐次（$Q(x)\neq 0$）：通解公式（常数变易法）
            - 非线性
              - 可分离变量：$y' = f(x)g(y)$
              - 齐次方程：$y' = f(\frac{y}{x})$（令 $u = \frac{y}{x}$）
                - **替换**：令 $u = \dfrac{y}{x}$，即 $y = ux$
                - **求导**（乘积法则）：对 $y = ux$ 两边关于 $x$ 求导
                  $$y' = u + xu'$$
                - **代入**原方程（$y' = f(u)$）：
                  $$u + xu' = f(u) \ \Rightarrow\ xu' = f(u) - u$$
                - **分离变量**：
                  $$\frac{\mathrm{d}u}{f(u) - u} = \frac{\mathrm{d}x}{x}$$
                  两边积分得关于 $u$ 的通解，最后用 $u = \dfrac{y}{x}$ 代回
              - 伯努利方程：$y' + P(x)y = Q(x)y^n$（令 $z = y^{1-n}$）
              - 欧拉方程（只有数一）
              - 全微分方程
          - 二阶方程
            - 可降阶（非线性特殊解法）
              - 缺 $y$ 型：$y'' = f(x, y')$ → 令 $y'=p$，$y''=p'$
              - 缺 $x$ 型：$y'' = f(y, y')$ → 令 $y'=p$，$y''=p\frac{\mathrm{d}p}{\mathrm{d}y}$
            - 线性
              - 常系数齐次：$y''+py'+qy=0$ → 特征方程 $r^2+pr+q=0$
              - 常系数非齐次：$y''+py'+qy=f(x)$ → $y = y_h + y_p$
          - 高阶方程
        - 注意区分：一阶线性齐次（$y'+P(x)y=0$）≠ 齐次方程（$y'=f(y/x)$），是两回事
      - 一阶微分方程
        - 分离变量法 一阶线性齐次微分方程(考虑分母$y$为0)
          $$
          \begin{aligned}
          & y' = 2xy \\
          & \frac{\mathrm{d}y}{\mathrm{d}x} = 2xy \\
          & \frac{\mathrm{d}y}{y} = 2x\mathrm{d}x \\
          & \int\frac{\mathrm{d}y}{y} = \int 2x\mathrm{d}x \\
          & \ln |y| = x^2 + C  \\
          & |y| = e^{x^2 + C} \\
          & y = Ce^{x^2} \\
          \end{aligned}
          $$
          $$
          \boxed{
          \begin{aligned}
          & y' = P(x)y \\
          & y = Ce^{\int P(x)\mathrm{d}x}
          \end{aligned}
          }
          $$
        - 一阶线性齐次微分方程（$Q(x) = 0$ 的情形）
          - **形式**：$y' + P(x)y = 0$，即右端为 $0$ 的是齐次
          - **通解**：$y = Ce^{-\int P(x)\,\mathrm{d}x}$（上面 boxed 公式是 $y' = P(x)y$ 记法，两者等价，$P$ 差一符号）
          - **解法**：就是分离变量，$\dfrac{\mathrm{d}y}{y} = -P(x)\,\mathrm{d}x$ 两边积分
        - 一阶线性非齐次微分方程
          $$
          \begin{aligned}
          & y' + P(x)y = Q(x)\\
          & y = e^{-\int P(x)\mathrm{d}x} \left[\int {Q(x)e^{\int P(x)\mathrm{d}x}}\mathrm{d}x + C\right] \\[6pt]
          \end{aligned}
          $$
          
          **推导过程：**
          $$
          \boxed{
          \begin{aligned}
          &\frac {(e^{\int P(x)\mathrm{d}x} y)'}{e^{\int P(x)\mathrm{d}x}} = Q(x) \\[4pt]
          &{(e^{\int P(x)\mathrm{d}x} y)'} = e^{\int P(x)\mathrm{d}x}Q(x) \\[4pt]
          &(e^{\int P(x)\mathrm{d}x} y) = \int e^{\int P(x)\mathrm{d}x}Q(x) \,\mathrm{d}x + C \\[4pt]
          &y = e^{-\int P(x)\mathrm{d}x} \left[\int {Q(x)e^{\int P(x)\mathrm{d}x}}\,\mathrm{d}x + C\right]
          \end{aligned}
          }
          $$
          
          **说明：**
          1. 积分因子 $e^{\int P(x)\mathrm{d}x}$ 中，$\int P(x)\mathrm{d}x$ **不加绝对值**也不加常数，因为 $e^{\ln|f(x)|} = |f(x)|$ 带绝对值反而麻烦，且积分因子只需一个特解，正负号可被后续常数 $C$ 吸收。
          2. 通解公式推导中，积分因子里的 $\int P(x)\mathrm{d}x$ **不加 $C$**；最终结果中的 $C$ 来自右边积分，已经够用。
        - 一阶线性非齐次微分方程
          $$
          \begin{aligned}
          &u = \frac{y}{x} \\
          &ax + by + C = U
          \end{aligned}
          $$
      - 二阶微分方程
        - $$
          \begin{aligned}
          &y'' = f(x)
          \end{aligned}
          $$
        - 可降阶的微分方程
          $$
          \begin{aligned}
          &y'' = f(x,y') \\
          &y'' = f(y,y')
          \end{aligned}
          $$
          - $$
            \begin{aligned}
            &(1+x^2)y'' = 2xy' \\
            &令 y'=p, \frac{\mathrm{d}y}{\mathrm{d}x} = p, y'' = \frac{\mathrm{d}p}{\mathrm{d}x} = p'\\
            &(1+x^2)y'' = 2xp \\
            &(1+x^2)p' = 2xp \\
            \end{aligned}
            $$
          - $$
            \begin{aligned}
            &2yy'' + (y')^2 = 0 \\
            &令 y'=p , \frac{\mathrm{d}p}{\mathrm{d}x} = y'' = \frac{\mathrm{d}p}{\mathrm{d}y}\frac{\mathrm{d}y}{\mathrm{d}x}\\
            &2y\frac{\mathrm{d}p}{\mathrm{d}y}p + p^2 = 0 \\
            \end{aligned}
            $$
        - 二阶常系数线性齐次微分方程
          $$
          \begin{aligned}
          &y'' + py' + qy = 0 \\
          &r^2 + pr + q = 0
          \end{aligned}
          $$
          令判别式 $\Delta = p^2 - 4q$，通解分三种情况：
          $$
          y = \begin{cases}
          C_1 e^{r_1 x} + C_2 e^{r_2 x}, & \Delta > 0 \quad (r_1 \neq r_2) \\[6pt]
          (C_1 + C_2 x) e^{r x},           & \Delta = 0 \quad (r_1 = r_2 = r) \\[6pt]
          e^{\alpha x}(C_1 \cos \beta x + C_2 \sin \beta x), & \Delta < 0 \quad (r = \alpha \pm \beta i)
          \end{cases}
          $$
        - 三阶常系数线性齐次微分方程
          $$
          y''' + ay'' + by' + cy = 0 \ \Rightarrow\ r^3 + ar^2 + br + c = 0
          $$
          特征根的组合对应通解（重根每次多乘一个 $x$）：
          $$
          y = \begin{cases}
          C_1 e^{r_1 x} + C_2 e^{r_2 x} + C_3 e^{r_3 x}, & \text{三个不同实根} \\[6pt]
          C_1 e^{r_1 x} + e^{\alpha x}(C_2 \cos \beta x + C_3 \sin \beta x), & \text{一实根 + 一对共轭复根} \\[6pt]
          (C_1 + C_2 x) e^{r x} + C_3 e^{r_3 x}, & \text{二重实根 } r + \text{单根 } r_3 \\[6pt]
          (C_1 + C_2 x + C_3 x^2) e^{r x}, & \text{三重实根}
          \end{cases}
          $$
          **记忆规律**（$n$ 阶推广）：$k$ 重特征根 $r$ 贡献 $(C_1 + C_2 x + \cdots + C_k x^{k-1})\,e^{rx}$，不同根互不干扰、线性叠加
        - 性齐次微分方程
          $$
          y = y_1 \quad y=y_2 都是某个微分方程的解
          y = \begin{cases}
          y = y_1 + y_2 \\[6pt]
          y = Cy_1 \\[6pt]
          y = ay_1 + by_2 \\[6pt]
          \end{cases} \\
          $$
        - 二阶常系数线性非齐次微分方程
          $$
          \begin{aligned}
          &y'' + py' + qy = f(x)
          \end{aligned}
          $$
          解的结构：$y = y_h + y_p$，其中 $y_h$ 为齐次通解，$y_p$ 为非齐次特解。

          待定系数法求 $y_p$（根据 $f(x)$ 形式设解）：
          $$
          \begin{array}{c|c}
          f(x) \text{ 的形式} & y_p \text{ 的试设形式} \\
          \hline
          e^{\lambda x}                      & A e^{\lambda x} \\
          P_n(x)                             & Q_n(x) \\
          P_n(x) e^{\lambda x}               & Q_n(x) e^{\lambda x} x^{\lambda等于通解几个值}\\
          A \cos \beta x + B \sin \beta x    & x^k\big(M \cos \beta x + N \sin \beta x\big) \\
          e^{\alpha x}(A \cos \beta x + B \sin \beta x) & x^k\, e^{\alpha x}(M \cos \beta x + N \sin \beta x)
          \end{array}
          $$
          注意：若 $y_p$ 的试设形式与齐次解 $y_h$ 的项**重合**（只设置幂公式，比如ax+b， 或者单独一个b），则乘以 $x$（或 $x^k$）以提高次数。
    - 中值定理
      - 等式证明，构造函数，把东西移动到一边,有零点（介值定理，零点定理，罗尔定理）
      - 不等式找导数
        - 一个点是0， 其余递增递减
        - 两端为0，在x轴上方，利用凹凸性
        - 以动至静，改为变上限
        - 积分中值定理
      - 连续函数介值定理（闭区间上连续函数的性质，前提只需"连续"）
        - **有界性与最值定理**：$f$ 在 $[a,b]$ 连续 ⇒ $f$ 有界且必取到最大值 $M$ 和最小值 $m$
        - **介值定理**：$f$ 在 $[a,b]$ 连续，则对介于 $m$ 与 $M$ 之间（即 $f(a)$ 与 $f(b)$ 之间）的任何数 $C$，$\exists\,\xi \in [a,b]$ 使 $f(\xi) = C$
          - 通俗：连续函数从 $f(a)$ 变到 $f(b)$ 必须"路过"中间每一个值，图像不会跳
        - **零点定理（零值定理）**：$f(a) \cdot f(b) < 0$ ⇒ $\exists\,\xi \in (a,b)$ 使 $f(\xi) = 0$
          - 介值定理取 $C = 0$ 的特例，用于证明方程有根
          - 结合单调性可进一步证明根的**唯一性**
        - 推论：连续函数把区间映成区间（值域是区间）
      - 微分中值定理（前提需要"可导"）
        - **罗尔定理（Rolle）**
          - 条件：$f(x)$ 在 $[a,b]$ 连续、$(a,b)$ 可导、$f(a) = f(b)$
          - 结论：$\exists\,\xi \in (a,b)$，使 $f'(\xi) = 0$
          - 几何：两端点等高的光滑曲线内必有水平切线
          - 步骤：
            - （注意条件很可能是两端相等的结论，结论是导函数为0的点）
            - 移项构造函数
            - 求原函数
              - 解微分方程，c为什么则原函数就是什么
            - 原函数两端相等
            - 利用罗尔定理流程证明成立
        - **拉格朗日中值定理（Lagrange）**
          - 条件：$f(x)$ 在 $[a,b]$ 连续、$(a,b)$ 可导
          - 结论：$\exists\,\xi \in (a,b)$，使 $\dfrac{f(b)-f(a)}{b-a} = f'(\xi)$
          - 几何：弦的斜率 = 某点切线斜率；罗尔是它 $f(a)=f(b)$ 的特例
          - 推论：$f'(x) \equiv 0 \Rightarrow f(x) \equiv C$；$f'(x)>0$ 增、$<0$ 减
        - **柯西中值定理（Cauchy）**
          - 条件：$f,g$ 在 $[a,b]$ 连续、$(a,b)$ 可导、$g'(x) \neq 0$
          - 结论：$\exists\,\xi \in (a,b)$，使 $\dfrac{f(b)-f(a)}{g(b)-g(a)} = \dfrac{f'(\xi)}{g'(\xi)}$
          - 取 $g(x)=x$ 即退化为拉格朗日；是洛必达法则的理论基础
        - **证明题常见套路**：
          - 欲证 $f'(\xi) = 0$：构造 $F(x)$ 满足罗尔条件（两端点值相等）
          - 欲证 $f'(\xi) = k$（$k$ 为常数）：作辅助函数 $F(x) = f(x) - kx$ 后用罗尔
          - 待证式子分母是差值乘积：先猜柯西（两函数比），再猜拉格朗日
          - 常用辅助函数：$F(x) = f(x)e^{\pm g(x)}$、$F(x) = f(x) - f(a) - \frac{f(b)-f(a)}{b-a}(x-a)$
      - 积分中值定理（前提只需"连续"）
        - **积分中值定理（第一）**：$f$ 在 $[a,b]$ 连续，则 $\exists\,\xi \in [a,b]$，使
          $$\int_a^b f(x)\,\mathrm{d}x = f(\xi)\,(b-a)$$
          - 几何：曲边梯形面积 = 某个矩形面积（以 $f(\xi)$ 为高）
          - 等价写法：$\overline{f} = \dfrac{1}{b-a}\int_a^b f(x)\,\mathrm{d}x = f(\xi)$，即平均值 = 某点函数值
        - **推广的积分中值定理**：$f$ 连续、$g$ 在 $[a,b]$ 不变号且可积，则 $\exists\,\xi \in [a,b]$，使
          $$\int_a^b f(x)g(x)\,\mathrm{d}x = f(\xi)\int_a^b g(x)\,\mathrm{d}x$$
          - 取 $g(x) \equiv 1$ 即退化为第一积分中值定理
          - 作用：把"带权积分的值"替换成"某点函数值 × 积分"，常用于证明题和求极限
        - **与微分中值的区别**：微分中值给出的是**导数** $f'(\xi)$，积分中值给出的是**函数值** $f(\xi)$
  - 空间向量与解析几何（仅数学一）
    - 向量点乘（内积）
      $$
      \vec{a} \cdot \vec{b} = a_x b_x + a_y b_y + a_z b_z
      $$
      $$
      \vec{a} \cdot \vec{b} = |\vec{a}| |\vec{b}| \cos \theta
      $$
      结果为一个**数**，用于判断夹角、求投影长度。
    - 向量叉乘（外积）
      $$
      \vec{a} \times \vec{b} =
      \begin{vmatrix}
      \vec{i} & \vec{j} & \vec{k} \\
      a_x & a_y & a_z \\
      b_x & b_y & b_z
      \end{vmatrix}
      = (a_y b_z - a_z b_y,\; a_z b_x - a_x b_z,\; a_x b_y - a_y b_x)
      $$
      或 $|\vec{a} \times \vec{b}| = |\vec{a}| |\vec{b}| \sin \theta$，
      方向满足**右手定则**，垂直于 $\vec{a}$ 和 $\vec{b}$ 所在平面。
      结果为一个**向量**，用于求法向量、面积、力矩。
    - 几何意义对比

      |  | 点乘 $\cdot$ | 叉乘 $\times$ |
      |---|---|---|
      | 结果类型 | 标量 | 向量 |
      | 公式 | $\lVert\vec{a}\rVert \lVert\vec{b}\rVert \cos\theta$ | $\lVert\vec{a}\rVert \lVert\vec{b}\rVert \sin\theta$ |
      | $\theta=90^\circ$ | $=0$（垂直判定） | 最大 |
      | $\theta=0^\circ$   | 最大 | $=0$（平行判定） |
    - 平面的点法式方程
      - 已知平面 $\pi$ 上一点 $M_0(x_0, y_0, z_0)$ 及法向量 $\vec{n} = (A, B, C)$，则平面方程为：

        $$A(x - x_0) + B(y - y_0) + C(z - z_0) = 0$$

        展开得**一般式**：$Ax + By + Cz + D = 0$，其中法向量即为 $\vec{n} = (A, B, C)$。
    - 平面的截距式方程
      - 平面在 $x, y, z$ 轴上的截距分别为 $a, b, c$（$abc \neq 0$），则方程为：

        $$\frac{x}{a} + \frac{y}{b} + \frac{z}{c} = 1$$

        适用于已知三轴截距时快速写出平面方程。

        **推导原理**：

        截距 $a, b, c$ 意味着平面过三点 $(a, 0, 0), (0, b, 0), (0, 0, c)$。设平面一般式 $Ax + By + Cz + D = 0$，代入三点：

        $$\begin{aligned}
        (a, 0, 0) &\text{ 代入：} & A \cdot a + D &= 0 &\Rightarrow A &= -\frac{D}{a} \\[4pt]
        (0, b, 0) &\text{ 代入：} & B \cdot b + D &= 0 &\Rightarrow B &= -\frac{D}{b} \\[4pt]
        (0, 0, c) &\text{ 代入：} & C \cdot c + D &= 0 &\Rightarrow C &= -\frac{D}{c}
        \end{aligned}$$

        将 $A, B, C$ 代回一般式：

        $$-\frac{D}{a}x - \frac{D}{b}y - \frac{D}{c}z + D = 0$$

        $$\Rightarrow D\left(-\frac{x}{a} - \frac{y}{b} - \frac{z}{c} + 1\right) = 0$$

        平面不通过原点时 $D \neq 0$（若 $D=0$ 则平面过原点，截距全为零无意义），两边除以 $D$ 整理得：

        $$\frac{x}{a} + \frac{y}{b} + \frac{z}{c} = 1$$

        > **注意**：截距是**有符号的**，不是距离。例如截距 $a = -3$ 表示平面与 $x$ 轴负半轴相交。
    - 两平面的夹角
      - 设两平面 $\pi_1: A_1x + B_1y + C_1z + D_1 = 0$，$\pi_2: A_2x + B_2y + C_2z + D_2 = 0$，
        法向量分别为 $\vec{n}_1 = (A_1, B_1, C_1)$，$\vec{n}_2 = (A_2, B_2, C_2)$。

        两平面的夹角 $\theta$（锐角）由法向量夹角确定：

        $$\cos\theta = \frac{|\vec{n}_1 \cdot \vec{n}_2|}{\lVert\vec{n}_1\rVert \, \lVert\vec{n}_2\rVert}
        = \frac{|A_1A_2 + B_1B_2 + C_1C_2|}{\sqrt{A_1^{2} + B_1^{2} + C_1^{2}} \, \sqrt{A_2^{2} + B_2^{2} + C_2^{2}}}$$

        - **垂直**：$A_1A_2 + B_1B_2 + C_1C_2 = 0$
        - **平行**：$\displaystyle\frac{A_1}{A_2} = \frac{B_1}{B_2} = \frac{C_1}{C_2}$
    - 空间平面向坐标面的投影面积
      - 设空间平面面积为 $S$，法向量 $\vec{n} = (A, B, C)$，$\alpha, \beta, \gamma$ 为法向量与 $x, y, z$ 轴的夹角。

        法向量的方向余弦：

        $$\cos\alpha = \frac{A}{\sqrt{A^{2}+B^{2}+C^{2}}},\quad
          \cos\beta = \frac{B}{\sqrt{A^{2}+B^{2}+C^{2}}},\quad
          \cos\gamma = \frac{C}{\sqrt{A^{2}+B^{2}+C^{2}}}$$

        投影面积等于原面积乘以平面与投影面夹角的余弦（即法向量与投影面垂直轴的夹角余弦的绝对值）：

        $$\begin{aligned}
        S_{xy} &= S \cdot |\cos\gamma| = S \cdot \frac{|C|}{\sqrt{A^{2}+B^{2}+C^{2}}} \quad &\text{（向 }xOy\text{ 面投影）} \\[6pt]
        S_{yz} &= S \cdot |\cos\alpha| = S \cdot \frac{|A|}{\sqrt{A^{2}+B^{2}+C^{2}}} \quad &\text{（向 }yOz\text{ 面投影）} \\[6pt]
        S_{zx} &= S \cdot |\cos\beta| = S \cdot \frac{|B|}{\sqrt{A^{2}+B^{2}+C^{2}}} \quad &\text{（向 }zOx\text{ 面投影）}
        \end{aligned}$$

        且有关系：$S^{2} = S_{xy}^{2} + S_{yz}^{2} + S_{zx}^{2}$（类比勾股定理在三维空间的推广）。
    - 点到平面的距离
      - 点 $P_0(x_0, y_0, z_0)$ 到平面 $\pi: Ax + By + Cz + D = 0$ 的距离：

        $$d = \frac{|Ax_0 + By_0 + Cz_0 + D|}{\sqrt{A^{2} + B^{2} + C^{2}}}$$

        **推导**：设 $P_1(x_1, y_1, z_1)$ 为平面上一点，则 $Ax_1 + By_1 + Cz_1 + D = 0$。
        距离为 $\overrightarrow{P_1P_0}$ 在法向量 $\vec{n} = (A, B, C)$ 上的投影长度：

        $$d = \frac{|\overrightarrow{P_1P_0} \cdot \vec{n}|}{\lVert\vec{n}\rVert} = \frac{|A(x_0 - x_1) + B(y_0 - y_1) + C(z_0 - z_1)|}{\sqrt{A^{2} + B^{2} + C^{2}}}$$

        利用 $Ax_1 + By_1 + Cz_1 = -D$ 代入即得公式。

        > 分子不加绝对值时，结果的正负号可判断点位于平面的哪一侧。
    - 空间直线的方程
      - **一般式（交面式）**：两平面交线

        $$\begin{cases}
        A_1x + B_1y + C_1z + D_1 = 0 \\
        A_2x + B_2y + C_2z + D_2 = 0
        \end{cases}$$

        方向向量为两法向量的叉乘：$\vec{s} = \vec{n}_1 \times \vec{n}_2$

      - **参数式**：过点 $M_0(x_0, y_0, z_0)$，方向向量 $\vec{s} = (m, n, p)$

        $$\begin{cases}
        x = x_0 + mt \\
        y = y_0 + nt \\
        z = z_0 + pt
        \end{cases} \quad (t \in \mathbb{R})$$

      - **点向式（对称式）**：由参数式消去 $t$

        $$\frac{x - x_0}{m} = \frac{y - y_0}{n} = \frac{z - z_0}{p}$$

        其中 $m, n, p$ 为直线的**方向数**，$\vec{s} = (m, n, p)$ 为**方向向量**。若某一分量为 $0$（如 $m=0$），则对应分子也为 $0$，理解为 $x = x_0$。
  - 多元函数微分学
    - 多元函数极限
      - 典型形式：$\displaystyle\lim_{(x,y)\to(0,0)} \frac{x^a y^b}{x^m + y^n}$（分子是乘积 $x^a y^b$）
      - **判据一：若 $m$ 或 $n$ 为奇数，则极限不存在**
        - 原理：$x^m + y^n = 0$（如 $n$ 奇数时 $y = -\sqrt[n]{x^m}$）存在穿过原点的实曲线，沿这条曲线分母为零、函数无定义或无界，故极限不存在
        - 本质：能构造两条路径给出不同的极限（或其中一条趋于 $\infty$）
      - **判据二：$m,n$ 均为偶数（分母恒正）时，看 $\dfrac{a}{m} + \dfrac{b}{n}$ 与 $1$ 的关系**
        - $\dfrac{a}{m} + \dfrac{b}{n} > 1$：**极限存在，且等于 $0$**
          - 证明思路（Young 不等式）：$\dfrac{|x|^a|y|^b}{(x^m+y^n)^{a/m+b/n}}$ 有界，再乘 $(x^m+y^n)^{\,a/m+b/n-1} \to 0$，夹逼得极限 $0$
        - $\dfrac{a}{m} + \dfrac{b}{n} = 1$：**极限不存在**（沿曲线 $x^m = y^n$ 的比值 $\dfrac{x^a y^b}{(x^m+y^n)}$ 取中间值，且沿 $y=kx^{m/n}$ 依赖 $k$，如 $\dfrac{xy}{x^2+y^2}$）
        - $\dfrac{a}{m} + \dfrac{b}{n} < 1$：**极限不存在**（沿坐标轴趋于 $\infty$，如 $\dfrac{x}{x^2+y^2}$）
      - 判断"极限不存在"的方法——找两条极限不同的路径：
        - 沿 $x$ 轴（$y=0$，需 $b > 0$）：$\dfrac{x^a \cdot 0}{x^m + 0} = 0$
        - 沿 $y$ 轴（$x=0$，需 $a > 0$）：$\dfrac{0}{y^n} = 0$
          - 若 $a = 0$ 或 $b = 0$（分子不含某变量），坐标轴路径退化为 $\dfrac{x^a}{x^m}$ 或 $\dfrac{y^b}{y^n}$，再按 $a$ 与 $m$、$b$ 与 $n$ 的大小比较（$< $ 无界、$=$ 得 $1$、$>$ 得 $0$）
        - 沿 $y = kx$：若结果依赖 $k$，则极限不存在（如 $\dfrac{xy}{x^2+y^2}$ 沿 $y=kx$ 得 $\dfrac{k}{1+k^2}$）
        - 沿曲线路径 $y = x^{m/n}$：让分母 $x^m$ 与 $y^n$ 同阶，再比较分子阶数
      - 例：$\dfrac{xy}{x^2 + y}$（$n = 1$ 为奇数）
        - 沿 $y = kx$：$\dfrac{kx^2}{x^2 + kx} = \dfrac{kx}{x + k} \to 0$
        - 沿 $y = -x^2 + x^3$：分母 $x^2 - x^2 + x^3 = x^3$，$\dfrac{x(-x^2+x^3)}{x^3} = -1 + x \to -1$
        - 两条路径极限不同（$0$ 与 $-1$）⇒ 极限不存在
    - 连续（多元函数）
      - **定义**：$f(x,y)$ 在 $(x_0, y_0)$ 连续 ⟺ 满足三条
        1. $f(x_0, y_0)$ 存在（该点有定义）
        2. $\displaystyle\lim_{(x,y)\to(x_0,y_0)} f(x,y)$ 存在
        3. 极限值等于函数值：$\displaystyle\lim_{(x,y)\to(x_0,y_0)} f(x,y) = f(x_0, y_0)$
      - **等价写法**（增量形式）：$\lim_{\Delta x \to 0,\ \Delta y \to 0} \big[f(x_0+\Delta x, y_0+\Delta y) - f(x_0, y_0)\big] = 0$
      - **与一元连续的区别**：
        - 一元连续只看左右两个方向；多元要求**沿任意路径**趋于 $(x_0,y_0)$ 极限都相同
        - 多元函数极限存在要求强得多——上面多元函数极限判据就是为它服务的
      - **性质**：连续函数的和、差、积、商（分母不为 0）、复合仍连续（与一元相同）
      - **有界闭区域上的性质**：连续 ⇒ 有界、取到最值、一致连续（与闭区间一元情况类比）
    - 偏导数
      - 存在用极限定义来判断
    - 全微分
      - **五大概念关系**（二元函数）：

        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 470">
          <!-- 偏导数连续 -->
          <rect x="160" y="10" width="160" height="50" rx="8" fill="#e8f5e9" stroke="#2e7d32" stroke-width="2"/>
          <text x="240" y="40" text-anchor="middle" font-size="15" fill="#2e7d32" font-weight="bold">偏导数连续</text>
          <!-- 可全微分 -->
          <rect x="160" y="130" width="160" height="50" rx="8" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/>
          <text x="240" y="160" text-anchor="middle" font-size="15" fill="#1565c0" font-weight="bold">可全微分</text>
          <!-- 连续 -->
          <rect x="60" y="250" width="130" height="50" rx="8" fill="#fff3e0" stroke="#e65100" stroke-width="2"/>
          <text x="125" y="280" text-anchor="middle" font-size="15" fill="#e65100" font-weight="bold">连续</text>
          <!-- 极限存在（连续 ⇒ 极限存在） -->
          <rect x="60" y="370" width="130" height="50" rx="8" fill="#f3e5f5" stroke="#6a1b9a" stroke-width="2"/>
          <text x="125" y="400" text-anchor="middle" font-size="15" fill="#6a1b9a" font-weight="bold">极限存在</text>
          <!-- 箭头：连续 → 极限存在 -->
          <line x1="125" y1="300" x2="125" y2="368" stroke="#1565c0" stroke-width="2" marker-end="url(#arrowBlue)"/>
          <text x="135" y="340" font-size="12" fill="#1565c0">⇒</text>
          <!-- 偏导数存在 -->
          <rect x="290" y="250" width="140" height="50" rx="8" fill="#fce4ec" stroke="#c62828" stroke-width="2"/>
          <text x="360" y="280" text-anchor="middle" font-size="15" fill="#c62828" font-weight="bold">偏导数存在</text>
          <!-- 箭头：偏导连续 → 可全微分 -->
          <line x1="240" y1="60" x2="240" y2="125" stroke="#2e7d32" stroke-width="2" marker-end="url(#arrowGreen)"/>
          <text x="260" y="95" font-size="12" fill="#2e7d32">充分条件</text>
          <!-- 箭头：可全微分 → 连续 -->
          <line x1="195" y1="180" x2="135" y2="245" stroke="#1565c0" stroke-width="2" marker-end="url(#arrowBlue)"/>
          <text x="130" y="215" font-size="12" fill="#1565c0">⇒</text>
          <!-- 箭头：可全微分 → 偏导存在 -->
          <line x1="285" y1="180" x2="345" y2="245" stroke="#1565c0" stroke-width="2" marker-end="url(#arrowBlue)"/>
          <text x="330" y="215" font-size="12" fill="#1565c0">⇒</text>
          <!-- 双向交叉线：连续 ⇏ 偏导存在 -->
          <line x1="190" y1="275" x2="290" y2="275" stroke="#999" stroke-width="1.5" stroke-dasharray="6,3"/>
          <text x="200" y="269" font-size="11" fill="#999">互不蕴含</text>
          <text x="250" y="269" font-size="11" fill="#999">✗</text>
          <!-- 箭头定义 -->
          <defs>
            <marker id="arrowGreen" markerWidth="10" markerHeight="7" refX="10" refY="3.5" orient="auto">
              <polygon points="0 0, 10 3.5, 0 7" fill="#2e7d32"/>
            </marker>
            <marker id="arrowBlue" markerWidth="10" markerHeight="7" refX="10" refY="3.5" orient="auto">
              <polygon points="0 0, 10 3.5, 0 7" fill="#1565c0"/>
            </marker>
          </defs>
        </svg>

        | 反例 | 说明 |
        |---|---|
        | 偏导存在但不可微 | $f(x,y)=\begin{cases}\frac{xy}{x^{2}+y^{2}},&(x,y)\neq(0,0)\\0,&(0,0)\end{cases}$：偏导存在但不连续，更不可微 |
        | 可微但偏导不连续 | $f(x,y)=\begin{cases}(x^{2}+y^{2})\sin\frac{1}{\sqrt{x^{2}+y^{2}}},&(x,y)\neq(0,0)\\0,&(0,0)\end{cases}$ |
        | 偏导存在但不连续 | 同上第一个反例，偏导存在说明不了连续性 |

      - **可微条件**（二元函数 $z = f(x, y)$）：

        - **必要条件**：偏导数 $f_x, f_y$ 存在（但反之不成立）
        - **充分条件**：偏导数 $f_x, f_y$ 连续 $\Rightarrow$ 可微
        - **充要条件（定义）**：全增量可表示为

          $$\Delta z = f_x\Delta x + f_y\Delta y + o(\rho)$$

          其中 $\rho = \sqrt{(\Delta x)^2 + (\Delta y)^2}$，即

          $$\lim_{(\Delta x, \Delta y) \to (0,0)} \frac{\Delta z - (f_x\Delta x + f_y\Delta y)}{\sqrt{(\Delta x)^2 + (\Delta y)^2}} = 0$$

      -   函数 $z = f(x, y)$ 在点 $(x, y)$ 可微，则全微分为：

          $$dz = \frac{\partial z}{\partial x}\,dx + \frac{\partial z}{\partial y}\,dy$$

          推广到 $n$ 元函数 $u = f(x_1, x_2, \ldots, x_n)$：

          $$du = \frac{\partial u}{\partial x_1}dx_1 + \frac{\partial u}{\partial x_2}dx_2 + \cdots + \frac{\partial u}{\partial x_n}dx_n$$

          > 偏导数连续 $\Rightarrow$ 函数可微 $\Rightarrow$ 偏导数存在，反方向不成立。
    - 方向导数（数二不考不要求：方向导数、梯度、散度、旋度）
      - 函数 $z = f(x, y)$ 在点 $P_0(x_0, y_0)$ 沿单位向量 $\vec{l} = (\cos\alpha, \cos\beta)$ 的方向导数：

        $$\frac{\partial f}{\partial l}\bigg|_{P_0} = f_x(x_0, y_0)\cos\alpha + f_y(x_0, y_0)\cos\beta$$

        用**梯度** $\nabla f = \left(\dfrac{\partial f}{\partial x}, \dfrac{\partial f}{\partial y}\right)$ 表示为：

        $$\frac{\partial f}{\partial l} = \nabla f \cdot \vec{l}$$

        推广到 $n$ 元函数：$\displaystyle\frac{\partial f}{\partial l} = \nabla f \cdot \vec{l} = \sum_{i=1}^{n} \frac{\partial f}{\partial x_i}\cos\theta_i$

        > 梯度 $\nabla f$ 的方向是函数值**增长最快**的方向，梯度模长即为最大方向导数 $\lVert\nabla f\rVert$。
    - 多元复合函数求导
      - 用xy解出uv,求出原方程
        直接求导数$f'1$
      - **链式法则图**（变量依赖关系）：
        **情况 1**：$z = f(u, v),\ u = u(t),\ v = v(t)$

        <svg width="300" height="180" xmlns="http://www.w3.org/2000/svg">
          <!-- z -->
          <rect x="120" y="10" width="50" height="36" rx="6" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/>
          <text x="145" y="33" text-anchor="middle" font-size="16" fill="#1565c0" font-weight="bold">z</text>
          <!-- u -->
          <rect x="40" y="90" width="50" height="36" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
          <text x="65" y="113" text-anchor="middle" font-size="16" fill="#e65100" font-weight="bold">u</text>
          <!-- v -->
          <rect x="200" y="90" width="50" height="36" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
          <text x="225" y="113" text-anchor="middle" font-size="16" fill="#e65100" font-weight="bold">v</text>
          <!-- t -->
          <rect x="120" y="155" width="50" height="25" rx="6" fill="#e8f5e9" stroke="#2e7d32" stroke-width="1.5"/>
          <text x="145" y="172" text-anchor="middle" font-size="15" fill="#2e7d32" font-weight="bold">t</text>
          <!-- lines z-u, z-v, u-t, v-t -->
          <line x1="130" y1="46" x2="60" y2="88" stroke="#555" stroke-width="1.2"/>
          <line x1="160" y1="46" x2="225" y2="88" stroke="#555" stroke-width="1.2"/>
          <line x1="65" y1="126" x2="135" y2="153" stroke="#555" stroke-width="1.2"/>
          <line x1="225" y1="126" x2="155" y2="153" stroke="#555" stroke-width="1.2"/>
          <!-- derivative labels -->
          <text x="72" y="68" font-size="11" fill="#c62828">∂z/∂u</text>
          <text x="180" y="68" font-size="11" fill="#c62828">∂z/∂v</text>
          <text x="72" y="148" font-size="11" fill="#c62828">du/dt</text>
          <text x="232" y="148" font-size="11" fill="#c62828">dv/dt</text>
          <!-- formula -->
          <text x="150" y="195" text-anchor="middle" font-size="13" fill="#333">每条路径相乘，各路相加</text>
        </svg>

        $$ \frac{dz}{dt} = \frac{\partial z}{\partial u}\frac{du}{dt} + \frac{\partial z}{\partial v}\frac{dv}{dt} $$
        **情况 2**：$z = f(u, v),\ u = u(x, y),\ v = v(x, y)$

        <svg width="380" height="200" xmlns="http://www.w3.org/2000/svg">
          <!-- z -->
          <rect x="155" y="5" width="50" height="36" rx="6" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/>
          <text x="180" y="28" text-anchor="middle" font-size="16" fill="#1565c0" font-weight="bold">z</text>
          <!-- u -->
          <rect x="50" y="80" width="50" height="36" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
          <text x="75" y="103" text-anchor="middle" font-size="16" fill="#e65100" font-weight="bold">u</text>
          <!-- v -->
          <rect x="260" y="80" width="50" height="36" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
          <text x="285" y="103" text-anchor="middle" font-size="16" fill="#e65100" font-weight="bold">v</text>
          <!-- x (shared) -->
          <rect x="100" y="155" width="40" height="28" rx="6" fill="#e8f5e9" stroke="#2e7d32" stroke-width="1.5"/>
          <text x="120" y="174" text-anchor="middle" font-size="15" fill="#2e7d32" font-weight="bold">x</text>
          <!-- y (shared) -->
          <rect x="220" y="155" width="40" height="28" rx="6" fill="#e8f5e9" stroke="#2e7d32" stroke-width="1.5"/>
          <text x="240" y="174" text-anchor="middle" font-size="15" fill="#2e7d32" font-weight="bold">y</text>
          <!-- lines z→u, z→v -->
          <line x1="165" y1="41" x2="72" y2="78" stroke="#555" stroke-width="1.2"/>
          <line x1="195" y1="41" x2="285" y2="78" stroke="#555" stroke-width="1.2"/>
          <!-- lines u→x, u→y -->
          <line x1="65" y1="116" x2="113" y2="153" stroke="#555" stroke-width="1.2"/>
          <line x1="82" y1="116" x2="233" y2="153" stroke="#555" stroke-width="1.2"/>
          <!-- lines v→x, v→y -->
          <line x1="278" y1="116" x2="128" y2="153" stroke="#555" stroke-width="1.2"/>
          <line x1="295" y1="116" x2="247" y2="153" stroke="#555" stroke-width="1.2"/>
          <!-- labels -->
          <text x="92" y="63" font-size="11" fill="#c62828">∂z/∂u</text>
          <text x="204" y="63" font-size="11" fill="#c62828">∂z/∂v</text>
          <text x="78" y="133" font-size="10" fill="#c62828">∂u/∂x</text>
          <text x="145" y="133" font-size="10" fill="#c62828">∂u/∂y</text>
          <text x="212" y="133" font-size="10" fill="#c62828">∂v/∂x</text>
          <text x="284" y="133" font-size="10" fill="#c62828">∂v/∂y</text>
          <!-- formula annotations -->
          <text x="10" y="27" font-size="12" fill="#333">z → x 共 2 条路径</text>
          <text x="10" y="44" font-size="12" fill="#c62828">z→u→x, z→v→x</text>
        </svg>

        $$\frac{\partial z}{\partial x} = \frac{\partial z}{\partial u}\frac{\partial u}{\partial x} + \frac{\partial z}{\partial v}\frac{\partial v}{\partial x}$$
        $$\frac{\partial z}{\partial y} = \frac{\partial z}{\partial u}\frac{\partial u}{\partial y} + \frac{\partial z}{\partial v}\frac{\partial v}{\partial y}$$
        > **口诀**：分叉相加，链上相乘。从因变量到自变量，每条路径上的偏导相乘，各路径结果求和。
    - $$
      \begin{align*}
      & w = f(x+y+z, xyz) ,\frac{\partial w}{\partial x}, \frac{\partial^2w}{\partial x \partial z} \\
      & \frac{\partial w}{\partial x} = f_1' \times 1 + f_2' \times yz\\
      & \frac{\partial^2 w}{\partial x\partial z} = \frac{\partial(f_{1}')}{\partial z} + \frac{\partial(f_2')}{\partial z} \times yz + f_2'y\\
      \end{align*}
      $$
    - 隐函数
      - 1 一元函数（全微分变形）
        由 $F(x, y) = 0$ 确定 $y = y(x)$，则：

        $$\frac{dy}{dx} = -\frac{F'_x}{F'_y} \quad (F'_y \neq 0)$$

      - 2 多元函数
        由 $F(x, y, z) = 0$ 确定 $z = z(x, y)$，则：

        $$\frac{\partial z}{\partial x} = -\frac{F'_x}{F'_z},\quad \frac{\partial z}{\partial y} = -\frac{F'_y}{F'_z} \quad (F'_z \neq 0)$$

      - 3 方程组
        由 $\begin{cases} F(x, y, u, v) = 0 \\ G(x, y, u, v) = 0 \end{cases}$ 确定 $u, v$ 为 $x, y$ 的函数。

        利用**雅可比行列式** $J = \dfrac{\partial(F, G)}{\partial(u, v)} = \begin{vmatrix} F'_u & F'_v \\ G'_u & G'_v \end{vmatrix} \neq 0$：

        $$\frac{\partial u}{\partial x} = -\frac{1}{J}\frac{\partial(F, G)}{\partial(x, v)},\quad
          \frac{\partial v}{\partial x} = -\frac{1}{J}\frac{\partial(F, G)}{\partial(u, x)}$$

      - > **梯度与法向量**（梯度、散度、旋度为数一内容，数二不考；法向量概念可顺带了解）：对于隐式曲面 $F(x, y, z) = 0$，梯度 $\nabla F = (F'_x, F'_y, F'_z)$ 即为曲面在该点的**法向量**。将显式 $z = f(x, y)$ 改写为 $F = f(x, y) - z = 0$，则 $\nabla F = (f_x, f_y, -1)$ 亦是法向量。而对 $z = f(x, y)$ 直接求 $\nabla f = (f_x, f_y)$，它是 $xy$ 平面内的**最速上升方向**，不是法向量。
    - 函数多元极值
      - 无条件
        **必要条件**：解 $\begin{cases} f_x(x,y) = 0 \\ f_y(x,y) = 0 \end{cases}$ 得驻点。

        **充分条件**：记 $A = f_{xx}''$, $B = f_{xy}''$, $C = f_{yy}''$，判别式 $\Delta = AC - B^2$，
        在驻点 $(x_0, y_0)$ 处：

        | $\Delta = AC - B^2$ | $A$ | 结论 |
        |---|---|---|
        | $\Delta > 0$ | $A > 0$ | **极小值** |
        | $\Delta > 0$ | $A < 0$ | **极大值** |
        | $\Delta < 0$ | — | **无极值**（鞍点） |
        | $\Delta = 0$ | — | 无法判定，需另法 |
      - 有条件（拉格朗日乘数法）
        **一个约束**：求 $z = f(x, y)$ 在 $\varphi(x, y) = 0$ 下的极值。

        构造拉格朗日函数 $L(x, y, \lambda) = f(x, y) + \lambda\,\varphi(x, y)$，
        解方程组：

        $$\begin{cases}
        L_x = f_x + \lambda\varphi_x = 0 \\
        L_y = f_y + \lambda\varphi_y = 0 \\
        L_\lambda = \varphi(x, y) = 0
        \end{cases}$$

        解出驻点 $(x_0, y_0)$，代入 $f$ 比较即得条件极值。

        **多个约束**：求 $u = f(x, y, z)$ 在 $\varphi_1 = 0,\ \varphi_2 = 0$ 下的极值：

        $$L(x, y, z, \lambda, \mu) = f + \lambda\varphi_1 + \mu\varphi_2$$

        对 $x, y, z, \lambda, \mu$ 分别求偏导令其为 $0$，联立求解。
    - 空间曲线的切线和法平面 显式得切，隐式得法
      - 参数方程形式
        设空间曲线 $\Gamma: \begin{cases} x = x(t) \\ y = y(t) \\ z = z(t) \end{cases}$ 在 $t = t_0$ 对应点 $M_0(x_0, y_0, z_0)$。

        **切向量**：$\vec{T} = (x'(t_0),\, y'(t_0),\, z'(t_0))$

        **切线方程**（点向式）：
        $$\frac{x - x_0}{x'(t_0)} = \frac{y - y_0}{y'(t_0)} = \frac{z - z_0}{z'(t_0)}$$

        若某分量导数为 $0$，如 $x'(t_0) = 0$，则切线方程为 $\begin{cases} x = x_0 \\ \dfrac{y - y_0}{y'(t_0)} = \dfrac{z - z_0}{z'(t_0)} \end{cases}$（理解：对应分母为 $0$ 时分子也应为 $0$）。

        **法平面方程**（以切向量为法向量）：
        $$x'(t_0)(x - x_0) + y'(t_0)(y - y_0) + z'(t_0)(z - z_0) = 0$$

        > **几何理解**：切向量 $\vec{T}$ 是曲线在 $M_0$ 处的方向向量；法平面是过 $M_0$ 且以 $\vec{T}$ 为法向量的平面。

      - 一般方程形式（两曲面交线）
        设空间曲线 $\Gamma: \begin{cases} F(x, y, z) = 0 \\ G(x, y, z) = 0 \end{cases}$，曲线为两曲面的交线。

        **切向量**为两曲面法向量的叉积：
        $$\vec{T} = \nabla F \times \nabla G = \begin{vmatrix}
        \vec{i} & \vec{j} & \vec{k} \\
        F'_x & F'_y & F'_z \\
        G'_x & G'_y & G'_z
        \end{vmatrix}_{M_0}$$

        记 $\vec{T} = (A, B, C)$，其中：
        $$A = \begin{vmatrix} F'_y & F'_z \\ G'_y & G'_z \end{vmatrix},\quad
          B = \begin{vmatrix} F'_z & F'_x \\ G'_z & G'_x \end{vmatrix},\quad
          C = \begin{vmatrix} F'_x & F'_y \\ G'_x & G'_y \end{vmatrix}$$

        **切线方程**：
        $$\frac{x - x_0}{A} = \frac{y - y_0}{B} = \frac{z - z_0}{C}$$

        **法平面方程**：
        $$A(x - x_0) + B(y - y_0) + C(z - z_0) = 0$$

        > **几何理解**：曲面 $F=0$ 在 $M_0$ 的法向量为 $\nabla F$，曲面 $G=0$ 的法向量为 $\nabla G$。曲线的切线同时垂直于两个法向量，故切向量为 $\nabla F \times \nabla G$。
  - 重积分
    - 题目
      - 二重积分计算
        - 利用直角坐标计算
        - 利用极坐标计算
        - 平移不变性
        - 椭圆化圆
        - 交换积分次序
        - 对称性
        - 奇偶性
        - 轮换对称性
        - 分部积分
        - 形心公式
    - 二重积分直角坐标系运算
      - 投影, $\mathrm dx \mathrm dy(\mathrm d\sigma)$ 表示每个颗粒，$f(x,y)$ 表示属性 
        - 例：计算 $\displaystyle \iint_D xy \,\mathrm{d}x\mathrm{d}y$，$D: 0 \le x \le 1,\ 1 \le y \le 2$

          $$
          \begin{aligned}
          \iint_D xy \,\mathrm{d}x\mathrm{d}y
          &= \int_1^2 \int_0^1 xy \,\mathrm{d}x\mathrm{d}y \\[4pt]
          &= \int_1^2 \left[ \frac{1}{2}x^2 y \right]_0^1 \mathrm{d}y \\[4pt]
          &= \int_1^2 \frac{1}{2}y \,\mathrm{d}y \\[4pt]
          &= \left[ \frac{1}{4}y^2 \right]_1^2 \\[4pt]
          &= \frac{1}{4}(4 - 1) = \frac{3}{4}
          \end{aligned}
          $$
      - 1 画图 2 切割 3 二重积分改为二次积分 4 计算 (刀左右切一次，左侧是左右限，右侧是上下限，可以全部算每个轴左右界限，不必考虑上下)
      - 三维坐标系中，计算物体投影，比如xoy平面，则把没有z的表达式画出来，就可以了，然后把z有关的两个方程找出来，画出上盖和下底
    - 极坐标
      - 积分时候，左边是角度，右边是长度，直角坐标 → 极坐标转换过程：

        $$
        \begin{cases}
        x = r\cos\theta \\[2pt]
        y = r\sin\theta
        \end{cases}
        \qquad
        \mathrm{d}x\mathrm{d}y = r\,\mathrm{d}r\mathrm{d}\theta
        $$

        $$
        \iint_D f(x,y)\,\mathrm{d}x\mathrm{d}y
        = \iint_{D'} f(r\cos\theta,\ r\sin\theta) \cdot r \,\mathrm{d}r\mathrm{d}\theta
        $$

        > **注意**：千万不要漏掉 $r$（雅可比行列式 $|J| = r$），这是极坐标变换最容易扣分的地方。

        **$r$ 的含义：**
        1. **几何角度**：极坐标下面积微元是一个小扇形格，径向宽 $\mathrm{d}r$，弧长 $r\mathrm{d}\theta$，面积 $= r\,\mathrm{d}r\mathrm{d}\theta$。半径越大，同样的 $\mathrm{d}\theta$ 扫过的弧长越长，$r$ 补偿这个效应。
        2. **代数角度**：变量替换的雅可比行列式 $|J| = \begin{vmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{vmatrix} = r$，面积元素必须乘上 $|J|$。
    - 被积函数关于轴对称，考虑值是否为0 
    - 二重积分对称性
      - **轮换对称性**：积分区域 $D$ 关于 $y = x$ 对称时，将被积函数中 $x$ 与 $y$ 互换，积分值不变。

        $$
        \iint_D f(x,y)\,\mathrm{d}\sigma = \iint_D f(y,x)\,\mathrm{d}\sigma
        $$

        常用技巧：当 $D$ 关于 $y=x$ 对称时，

        $$
        \iint_D f(x,y)\,\mathrm{d}\sigma
        = \frac{1}{2} \iint_D \big[f(x,y) + f(y,x)\big] \,\mathrm{d}\sigma
        $$

        特殊用法（偶函数）：

        $$
        \iint_D x^2 \,\mathrm{d}\sigma = \iint_D y^2 \,\mathrm{d}\sigma
        \quad\Longrightarrow\quad
        \iint_D x^2 \,\mathrm{d}\sigma 
        = \frac{1}{2} \iint_D (x^2 + y^2) \,\mathrm{d}\sigma
        $$

        > **注意**：轮换对称性要求积分区域 $D$ 关于 $y=x$ 对称，即 $(x,y)\in D \iff (y,x)\in D$。
    - 三重积分（数二不考）
      - **直角坐标系**
      - **柱坐标系**（三重积分常用变换）

        $$
        \begin{cases}
        x = \rho\cos\theta \\[2pt]
        y = \rho\sin\theta \\[2pt]
        z = z
        \end{cases}
        \qquad
        \mathrm{d}x\mathrm{d}y\mathrm{d}z = \rho \,\mathrm{d}\rho\mathrm{d}\theta\mathrm{d}z
        $$

        | 变量 | 含义 | 范围 |
        |------|------|------|
        | $\rho$ | $xy$ 平面投影到原点的距离 | $[0, +\infty)$ |
        | $\theta$ | $xy$ 平面投影与 $x$ 轴夹角 | $[0, 2\pi]$ |
        | $z$ | 竖坐标（不变） | $(-\infty, +\infty)$ |

        完整变换：

        $$
        \iiint_\Omega f(x,y,z)\,\mathrm{d}x\mathrm{d}y\mathrm{d}z
        = \iiint_{\Omega'} f(\rho\cos\theta,\ \rho\sin\theta,\ z) \cdot \rho \,\mathrm{d}\rho\mathrm{d}\theta\mathrm{d}z
        $$

        > **注意**：柱坐标本质是 $xy$ 平面用极坐标、$z$ 轴不变，体积元素 $\rho$ 就是极坐标的面积元素。
      - **球坐标系**（三重积分常用变换）

        $$
        \begin{cases}
        x = r\sin\varphi\cos\theta \\[2pt]
        y = r\sin\varphi\sin\theta \\[2pt]
        z = r\cos\varphi
        \end{cases}
        \qquad
        \mathrm{d}x\mathrm{d}y\mathrm{d}z = r^2 \sin\varphi \,\mathrm{d}r\mathrm{d}\varphi\mathrm{d}\theta
        $$

        | 变量 | 含义 | 范围 |
        |------|------|------|
        | $r$ | 点到原点的距离（径向） | $[0, +\infty)$ |
        | $\varphi$ | 与 $z$ 轴正方向的夹角（天顶角） | $[0, \pi]$ |
        | $\theta$ | $xy$ 平面投影与 $x$ 轴夹角（方位角） | $[0, 2\pi]$ |

        完整变换：

        $$
        \iiint_\Omega f(x,y,z)\,\mathrm{d}x\mathrm{d}y\mathrm{d}z
        = \iiint_{\Omega'} f(r\sin\varphi\cos\theta,\ r\sin\varphi\sin\theta,\ r\cos\varphi) \cdot r^2\sin\varphi \,\mathrm{d}r\mathrm{d}\varphi\mathrm{d}\theta
        $$

        > **注意**：球坐标体积元素是 $r^2\sin\varphi$，极坐标面积元素是 $r$，两者容易混淆。

        **$r^2\sin\varphi$ 的推导（雅可比行列式）：**

        $$
        \begin{aligned}
        J &= \frac{\partial(x,y,z)}{\partial(r,\varphi,\theta)}
        = \begin{vmatrix}
        \frac{\partial x}{\partial r} & \frac{\partial x}{\partial \varphi} & \frac{\partial x}{\partial \theta} \\[6pt]
        \frac{\partial y}{\partial r} & \frac{\partial y}{\partial \varphi} & \frac{\partial y}{\partial \theta} \\[6pt]
        \frac{\partial z}{\partial r} & \frac{\partial z}{\partial \varphi} & \frac{\partial z}{\partial \theta}
        \end{vmatrix} \\[8pt]
        &= \begin{vmatrix}
        \sin\varphi\cos\theta & r\cos\varphi\cos\theta & -r\sin\varphi\sin\theta \\
        \sin\varphi\sin\theta & r\cos\varphi\sin\theta &  r\sin\varphi\cos\theta \\
        \cos\varphi            & -r\sin\varphi        & 0
        \end{vmatrix} \\[8pt]
        \end{aligned}
        $$

        按第三行展开：

        $$
        \begin{aligned}
        |J| &= \cos\varphi \cdot 
        \begin{vmatrix} r\cos\varphi\cos\theta & -r\sin\varphi\sin\theta \\ r\cos\varphi\sin\theta & r\sin\varphi\cos\theta \end{vmatrix}
        \;+\; r\sin\varphi \cdot
        \begin{vmatrix} \sin\varphi\cos\theta & -r\sin\varphi\sin\theta \\ \sin\varphi\sin\theta & r\sin\varphi\cos\theta \end{vmatrix} \\[6pt]
        &= \cos\varphi \cdot r^2\sin\varphi\cos\varphi + r\sin\varphi \cdot r\sin\varphi \\[4pt]
        &= r^2\sin\varphi(\cos^2\varphi + \sin^2\varphi) \\[4pt]
        &= r^2\sin\varphi
        \end{aligned}
        $$

        > 直观理解：$r^2$ 是球面的面积缩放因子，$\sin\varphi$ 是因为越靠近 $z$ 轴（$\varphi \to 0$ 或 $\pi$），同样的 $\mathrm{d}\theta$ 扫过的弧长越短，体积微元越小。

        **几何推导（三边正交法）：**

        体积微元 $\mathrm{d}V$ 的三个正交边长：

        | 边 | 长度 | 说明 |
        |----|------|------|
        | 径向厚度 | $\mathrm{d}r$ | 沿半径方向直接变化 |
        | 经线弧长 | $r\,\mathrm{d}\varphi$ | 半径 × 天顶角微变 |
        | 纬线弧长 | $r\sin\varphi\,\mathrm{d}\theta$ | 纬线圈半径 $r\sin\varphi$ × 方位角微变 |

        三者相乘得体积元素：

        $$
        \mathrm{d}V = \mathrm{d}r \cdot (r\,\mathrm{d}\varphi) \cdot (r\sin\varphi\,\mathrm{d}\theta)
        = r^2\sin\varphi \,\mathrm{d}r\mathrm{d}\varphi\mathrm{d}\theta
        $$

        最终替换到三重积分：

        $$
        \begin{aligned}
        \iiint_\Omega f(x,y,z)\,\mathrm{d}V
        &\downarrow \ \mathrm{d}V = r^2\sin\varphi \,\mathrm{d}r\mathrm{d}\varphi\mathrm{d}\theta \\[4pt]
        \iiint_{\Omega'} f(r\sin\varphi\cos\theta,\ r\sin\varphi\sin\theta,\ r\cos\varphi) \cdot r^2\sin\varphi \,\mathrm{d}r\mathrm{d}\varphi\mathrm{d}\theta
        \end{aligned}
        $$
    - 积分应用
      - 空间曲面的面积

        $$
        S = \iint_D \sqrt{1 + \left(\frac{\partial z}{\partial x}\right)^2 + \left(\frac{\partial z}{\partial y}\right)^2} \,\mathrm{d}x\mathrm{d}y
        $$

        曲面 $z = z(x,y)$ 在区域 $D$ 上的表面积，本质是曲面微元 $\sqrt{1+z_x'^2+z_y'^2}\,\mathrm{d}x\mathrm{d}y$ 求和。

        **被积函数推导（法向量与 $z$ 轴的夹角）：**

        曲面微元 $\mathrm{d}S$（斜）与它在 $xy$ 平面的投影 $\mathrm{d}x\mathrm{d}y$（平）满足：

        $$
        \mathrm{d}S = \frac{\mathrm{d}x\mathrm{d}y}{|\cos\gamma|}
        $$

        其中 $\gamma$ 是曲面法向量 $\vec{n}$ 与 $z$ 轴正方向 $(0,0,1)$ 的夹角。

        曲面 $z = z(x,y)$ 的法向量：$\vec{n} = (-z_x',\ -z_y',\ 1)$

        $$
        \cos\gamma = \frac{\vec{n} \cdot (0,0,1)}{|\vec{n}| \cdot 1}
        = \frac{1}{\sqrt{(z_x')^2 + (z_y')^2 + 1}}
        $$

        代入：

        $$
        \mathrm{d}S = \frac{\mathrm{d}x\mathrm{d}y}{\frac{1}{\sqrt{1 + z_x'^2 + z_y'^2}}}
        = \sqrt{1 + z_x'^2 + z_y'^2} \;\mathrm{d}x\mathrm{d}y
        $$

        > 直观：曲面越"陡"（$z_x',z_y'$ 越大），法向量越偏离 $z$ 轴，$\cos\gamma$ 越小，同样的投影面积对应越大的真实曲面面积。
      - 平面区域绕直线旋转的体积（视为圆柱，微元是底面积，被积函数是长度）

        平面区域 $D$ 绕直线 $L$ 旋转，记点 $(x,y)$ 到 $L$ 的距离为 $r(x,y)$：

        $$
        V = 2\pi \iint_D r(x,y) \,\mathrm{d}\sigma
        $$

        其中 $r(x,y)$ 是点到转轴 $L: Ax+By+C=0$ 的距离：

        $$
        r(x,y) = \frac{|Ax + By + C|}{\sqrt{A^2 + B^2}}
        $$

        特例——绕 $x$ 轴旋转（$y = f(x)$ 在 $[a,b]$ 上）：

        $$
        V = \pi \int_a^b [f(x)]^2 \,\mathrm{d}x
        $$
      - 转动惯量

        $$
        I = \iint_D \rho(x,y) \cdot r^2(x,y) \,\mathrm{d}\sigma
        $$

        $r(x,y)$ 是点 $(x,y)$ 到转轴的距离，$\rho(x,y)$ 是面密度。

        **推导过程（微元法）：**

        **1. 质点**：一个质量为 $m$ 的质点，到转轴的距离为 $r$，其转动惯量定义为

        $$
        I = m r^2
        $$

        转动惯量衡量物体旋转时"抗拒角加速度"的能力，$r^2$ 说明质量离轴越远，惯性越大。

        **为什么是 $mr^2$？**

        由转动定律导出。质点在半径 $r$ 处以角加速度 $\alpha$ 转动：

        $$
        \text{切向加速度：}\ a = r\alpha \qquad
        \text{切向力：}\ F = ma = m \cdot r\alpha
        $$

        力矩 = 力 × 力臂：

        $$
        \tau = F \cdot r = m r\alpha \cdot r = mr^2 \cdot \alpha
        $$

        类比 $\tau = I \alpha$（转动版 $F=ma$），得 $I = mr^2$。

        > $r^2$ 中的两个 $r$ 来源不同：一个来自 $a = r\alpha$（加速度 → 角加速度），一个来自 $\tau = Fr$（力 → 力矩）。

        **2. 微元分割**：将平面区域 $D$ 细分为无数个面积微元 $\mathrm{d}\sigma$，每个微元看作一个质点：

        $$
        \mathrm{d}m = \rho(x,y) \cdot \mathrm{d}\sigma \qquad
        \mathrm{d}I = r^2 \cdot \mathrm{d}m = r^2(x,y) \cdot \rho(x,y) \cdot \mathrm{d}\sigma
        $$

        其中 $\rho(x,y)$ 是面密度（单位面积的质量），$r(x,y)$ 是该微元到转轴的距离。

        **3. 累加（积分）**：将所有微元的转动惯量求和，即二重积分：

        $$
        I = \sum \mathrm{d}I \;\longrightarrow\; I = \iint_D r^2(x,y) \cdot \rho(x,y) \,\mathrm{d}\sigma
        $$

        **各轴的具体形式：**

        $$
        I_x = \iint_D y^2 \rho \,\mathrm{d}\sigma, \qquad
        I_y = \iint_D x^2 \rho \,\mathrm{d}\sigma, \qquad
        I_O = \iint_D (x^2 + y^2) \rho \,\mathrm{d}\sigma
        $$

        > $I_O = I_x + I_y$（平面区域绕原点 = 绕 $x$ 轴 + 绕 $y$ 轴），因为 $r^2 = x^2 + y^2$。
  - 曲线积分曲面积分（数一）
    - 第一类曲线积分（对弧长）

      $$
      \int_L f(x,y) \,\mathrm{d}s
      $$

      弧长微元 $\mathrm{d}s = \sqrt{(\mathrm{d}x)^2 + (\mathrm{d}y)^2}$：
      - $y = y(x)$：$\displaystyle \mathrm{d}s = \sqrt{1 + (y')^2}\,\mathrm{d}x$
      - 参数形式：$\displaystyle \mathrm{d}s = \sqrt{[x'(t)]^2 + [y'(t)]^2}\,\mathrm{d}t$

      > **无方向性**：与积分路径方向无关，$\int_{AB} f\,\mathrm{d}s = \int_{BA} f\,\mathrm{d}s$。
    - 第二类曲线积分（对坐标）

      $$
      \int_L P(x,y)\,\mathrm{d}x + Q(x,y)\,\mathrm{d}y
      $$

      参数形式（$x = x(t),\ y = y(t)$）：

      $$
      \int_L P\,\mathrm{d}x + Q\,\mathrm{d}y
      = \int_\alpha^\beta \big[P \cdot x'(t) + Q \cdot y'(t)\big] \,\mathrm{d}t
      $$

      > **有方向性**：反向积分变号，$\int_{AB} = -\int_{BA}$。

      **两类积分的关系：**

      $$
      \int_L P\,\mathrm{d}x + Q\,\mathrm{d}y
      = \int_L (P\cos\alpha + Q\cos\beta)\,\mathrm{d}s
      $$

      其中 $(\cos\alpha,\cos\beta)$ 是曲线切向量的方向余弦。
    - 格林公式（Green）

      $$
      \oint_L P\,\mathrm{d}x + Q\,\mathrm{d}y
      = \iint_D \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right) \mathrm{d}x\mathrm{d}y
      $$

      要求 $L$ 为正向闭曲线、$D$ 内 $P,Q$ 有一阶连续偏导。

      **推导过程（小网格法）：**

      将区域 $D$ 划分为若干小矩形网格 $\Delta x \times \Delta y$，取其中一个网格：

      <pre>
       Q(x,y) ↖           ↗ Q(x+Δx, y)
                ┌────────┐
           P ↓  │ 网格   │ P ↑
                └────────┘
       Q(x,y+Δy) ↙    ↘ Q(x+Δx, y+Δy)
         方向：逆时针（正向）
      </pre>

      小网格上的环流量（四个边绕一圈）：

      $$
      \Delta\Gamma 
      = P(x,y)\Delta x \;+\; Q(x+\Delta x,y)\Delta y \;-\; P(x,y+\Delta y)\Delta x \;-\; Q(x,y)\Delta y
      $$

      > 解释：下边 $P\Delta x$（向右）+ 右边 $Q\Delta y$（向上）− 上边 $P\Delta x$（向左抵消）− 左边 $Q\Delta y$（向下抵消）

      重新排列，对 $P$ 项用垂直差、对 $Q$ 项用水平差：

      $$
      \begin{aligned}
      \Delta\Gamma 
      &= -\big[P(x,y+\Delta y) - P(x,y)\big]\Delta x \;+\; \big[Q(x+\Delta x,y) - Q(x,y)\big]\Delta y \\[4pt]
      &\approx -\frac{\partial P}{\partial y}\Delta y \cdot \Delta x \;+\; \frac{\partial Q}{\partial x}\Delta x \cdot \Delta y \\[4pt]
      &= \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right) \Delta x \Delta y
      \end{aligned}
      $$

      将所有小网格的环流量求和：

      - **内部边**：相邻网格共用边方向相反，互相抵消
      - **边界边**：只有最外层 $L$ 的边不被抵消

      故 $\displaystyle \sum\Delta\Gamma = \oint_L P\,\mathrm{d}x + Q\,\mathrm{d}y$，取极限 $\Delta x,\Delta y \to 0$：

      $$
      \oint_L P\,\mathrm{d}x + Q\,\mathrm{d}y
      = \iint_D \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right) \mathrm{d}x\mathrm{d}y
      $$
    - 积分与路径无关

      若在单连通区域 $D$ 内满足：

      $$
      \frac{\partial Q}{\partial x} = \frac{\partial P}{\partial y}
      $$

      则 $\int_L P\,\mathrm{d}x + Q\,\mathrm{d}y$ 在 $D$ 内**与路径无关**，等价于：

      1. $\displaystyle \oint_L P\,\mathrm{d}x + Q\,\mathrm{d}y = 0$（任意闭曲线积分为零）
      2. 存在势函数 $u(x,y)$，使得 $\mathrm{d}u = P\,\mathrm{d}x + Q\,\mathrm{d}y$，即 $\displaystyle \frac{\partial u}{\partial x} = P,\ \frac{\partial u}{\partial y} = Q$
      3. $\displaystyle \int_{A}^{B} P\,\mathrm{d}x + Q\,\mathrm{d}y = u(B) - u(A)$（类似牛顿-莱布尼茨公式）

      > **充分必要条件**：$\frac{\partial Q}{\partial x} = \frac{\partial P}{\partial y}$（格林公式直接推出）。
    - 第一类曲面积分（对面积）

      $$
      \iint_\Sigma f(x,y,z) \,\mathrm{d}S
      $$

      面积微元（$z = z(x,y)$）：

      $$
      \mathrm{d}S = \sqrt{1 + \left(\frac{\partial z}{\partial x}\right)^2 + \left(\frac{\partial z}{\partial y}\right)^2} \,\mathrm{d}x\mathrm{d}y
      $$

      参数形式（$\vec{r} = \vec{r}(u,v)$）：

      $$
      \mathrm{d}S = \left|\frac{\partial \vec{r}}{\partial u} \times \frac{\partial \vec{r}}{\partial v}\right| \mathrm{d}u\mathrm{d}v
      $$

      > **无方向性**：与曲面侧无关，只与面积有关（类比第一类曲线积分）。
    - 第二类曲面积分（对坐标）要不要加负号，算面的朝向和垂直于面的轴方向夹角，锐角为正，钝角为负

      $$
      \iint_\Sigma P\,\mathrm{d}y\mathrm{d}z + Q\,\mathrm{d}z\mathrm{d}x + R\,\mathrm{d}x\mathrm{d}y
      $$

      曲面 $\Sigma$：$z = z(x,y)$，取上侧，$R$ 项投影到 $xy$ 平面：

      $$
      \iint_\Sigma R(x,y,z)\,\mathrm{d}x\mathrm{d}y
      = \iint_{D_{xy}} R(x,y,z(x,y))\,\mathrm{d}x\mathrm{d}y
      $$

      > **有方向性**：取上侧为正、下侧为负（类比第二类曲线积分）。
    - 两类曲面积分的关系

      $$
      \iint_\Sigma P\,\mathrm{d}y\mathrm{d}z + Q\,\mathrm{d}z\mathrm{d}x + R\,\mathrm{d}x\mathrm{d}y
      = \iint_\Sigma (P\cos\alpha + Q\cos\beta + R\cos\gamma)\,\mathrm{d}S
      $$

      其中 $(\cos\alpha,\cos\beta,\cos\gamma)$ 是曲面单位外法向量的方向余弦。
    - 高斯公式（Gauss / 散度定理）

      $$
      \oiint_{\Sigma} P\,\mathrm{d}y\mathrm{d}z + Q\,\mathrm{d}z\mathrm{d}x + R\,\mathrm{d}x\mathrm{d}y
      = \iiint_\Omega \left(\frac{\partial P}{\partial x} + \frac{\partial Q}{\partial y} + \frac{\partial R}{\partial z}\right) \mathrm{d}x\mathrm{d}y\mathrm{d}z
      $$

      $\Sigma$ 为闭曲面取外侧，$\Omega$ 是 $\Sigma$ 围成的空间区域。
    - 斯托克斯公式（Stokes）

      $$
      \oint_L P\,\mathrm{d}x + Q\,\mathrm{d}y + R\,\mathrm{d}z
      = \iint_\Sigma 
      \begin{vmatrix} 
      \mathrm{d}y\mathrm{d}z & \mathrm{d}z\mathrm{d}x & \mathrm{d}x\mathrm{d}y \\[2pt]
      \frac{\partial}{\partial x} & \frac{\partial}{\partial y} & \frac{\partial}{\partial z} \\[2pt]
      P & Q & R
      \end{vmatrix}
      $$

      $L$ 是曲面 $\Sigma$ 的边界曲线，方向满足右手法则。
  - 无穷级数（仅数一数三）
    - 常数项级数
      $\displaystyle\sum_{n=1}^{\infty} a_n$，部分和 $S_n = \sum_{k=1}^{n} a_k$，若 $\lim_{n\to\infty} S_n = S$ 存在，则级数**收敛**于 $S$。
      - **收敛必要条件**：$\lim_{n\to\infty} a_n = 0$（反之不成立，如调和级数 $\sum\frac{1}{n}$ 发散）。

      - **常见级数**：
        - $p$-级数 $\displaystyle\sum\frac{1}{n^p}$：$p > 1$ 收敛，$p \le 1$ 发散
        - 几何级数 $\displaystyle\sum_{n=0}^{\infty} ar^n$：$|r| < 1$ 收敛于 $\frac{a}{1-r}$，$|r| \ge 1$ 发散

      - **判别法**（正项级数）：
        - ==比值判别法==：$\displaystyle\lim_{n\to\infty}\left|\frac{a_{n+1}}{a_n}\right| = \rho$，$\rho<1$ 收敛，$\rho>1$ 发散，$\rho=1$ 方法失效
        - 比较判别法（与已知收敛/发散级数比较）
          - **放缩形式**：$0 \le a_n \le b_n$（$n$ 充分大）$\quad
          \begin{cases}
            \sum b_n \text{ 收敛} \Rightarrow \sum a_n \text{ 收敛} \\[4pt]
            \sum a_n \text{ 发散} \Rightarrow \sum b_n \text{ 发散}
          \end{cases}$
          - ==极限形式==：$\displaystyle\lim_{n\to\infty} \frac{a_n}{b_n} = l \quad
          \begin{cases}
            0 < l < +\infty, & \sum a_n \text{ 与 } \sum b_n \text{ 同敛散} \\[4pt]
            l = 0, & \sum b_n \text{ 收敛} \Rightarrow \sum a_n \text{ 收敛} \\[4pt]
            l = +\infty, & \sum b_n \text{ 发散} \Rightarrow \sum a_n \text{ 发散}
          \end{cases}$
        - 根值判别法：$\displaystyle\lim_{n\to\infty}\sqrt[n]{|a_n|} = \rho$
      - 交错级数判别法（Leibniz）：$a_n$ 单调递减趋于 $0$ 则 $\sum(-1)^{n-1}a_n$ 收敛
      - **绝对收敛与条件收敛**：
        - **绝对收敛**：把每一项取绝对值后，级数仍然收敛。这意味着一开始就收敛得"很稳"——正负项再怎么排列，和都不变。就像攒够了一笔钱，怎么花都够用。
        - **条件收敛**：原级数收敛，但取绝对值后就发散了。这种收敛靠的是正负项互相抵消——一旦打乱顺序，和可能变成任何数！就像一个天平，左边和右边刚好平衡，但随便动一个砝码就翻了。
        - 例子：$1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} + \cdots$（交错调和级数），原级数收敛到 $\ln 2$，但取绝对值后变成 $\sum\frac{1}{n}$（调和级数）就发散了 → **条件收敛**。而 $1 - \frac{1}{4} + \frac{1}{9} - \cdots$，取绝对值后是 $\sum\frac{1}{n^2}$（$p=2$）仍然收敛 → **绝对收敛**。
    - 幂级数
      $\displaystyle\sum_{n=0}^{\infty} a_n (x - x_0)^n$，收敛半径 $R$：

      $$R = \lim_{n\to\infty} \left|\frac{a_n}{a_{n+1}}\right| \quad\text{或}\quad R = \frac{1}{\lim_{n\to\infty}\sqrt[n]{|a_n|}}$$

      - $|x - x_0| < R$：**绝对收敛**
      - $|x - x_0| > R$：**发散**
      - 端点处需单独判别

      - **泰勒级数**（$x_0 = 0$ 时为麦克劳林级数）：
        $$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(x_0)}{n!}(x - x_0)^n$$
        **常用展开**：
        $$\begin{aligned}
        e^x &= \sum_{n=0}^{\infty} \frac{x^n}{n!} \quad (-\infty < x < \infty) \\[4pt]
        \sin x &= \sum_{n=0}^{\infty} (-1)^n \frac{x^{2n+1}}{(2n+1)!} \\[4pt]
        \cos x &= \sum_{n=0}^{\infty} (-1)^n \frac{x^{2n}}{(2n)!} \\[4pt]
        \ln(1+x) &= \sum_{n=1}^{\infty} (-1)^{n-1} \frac{x^n}{n} \quad (-1 < x \le 1) \\[4pt]
        \frac{1}{1-x} &= \sum_{n=0}^{\infty} x^n \quad (|x| < 1)
        \end{aligned}$$

        幂级数在收敛区间内可**逐项求导**和**逐项积分**，收敛半径不变。

        **为什么 $e^x$、$\sin x$、$\cos x$ 可以代入任意值？** 因为分母有 $n!$，收敛半径 $R=+\infty$：

        $$R = \lim_{n\to\infty} \left|\frac{a_n}{a_{n+1}}\right| = \lim_{n\to\infty} \frac{(n+1)!}{n!} = +\infty$$

        $n!$ 的增长速度碾压任何 $x^n$——不管 $x$ 多大，$n$ 足够大时 $\frac{x^n}{n!} \to 0$，余项必趋于 $0$。

        对比：$\ln(1+x)$ 分母只有 $n$ 没有阶乘，$R=1$；$\frac{1}{1-x}$ 连 $n$ 都没有，$R=1$。**分母有阶乘 $\Rightarrow$ 全实数轴收敛；没阶乘 $\Rightarrow$ 只在收敛半径内能用。**
    - 傅立叶级数（仅数学一）
      周期 $2\pi$ 的函数 $f(x)$ 可展开为：

      $$f(x) = \frac{a_0}{2} + \sum_{n=1}^{\infty} \bigl(a_n \cos nx + b_n \sin nx\bigr)$$

      其中傅立叶系数：

      $$\begin{aligned}
      a_n &= \frac{1}{\pi}\int_{-\pi}^{\pi} f(x)\cos nx\,dx \quad (n = 0, 1, 2, \ldots) \\[4pt]
      b_n &= \frac{1}{\pi}\int_{-\pi}^{\pi} f(x)\sin nx\,dx \quad (n = 1, 2, \ldots)
      \end{aligned}$$

      - $f(x)$ 为**偶函数** $\Rightarrow$ $b_n = 0$，得**余弦级数**
      - $f(x)$ 为**奇函数** $\Rightarrow$ $a_n = 0$，得**正弦级数**

      周期为 $2l$ 时，将积分区间和三角函数参数换为 $\frac{n\pi x}{l}$ 即可。

      **狄利克雷收敛定理**：若 $f(x)$ 在一个周期内分段单调且只有有限个第一类间断点，则傅立叶级数收敛于 $\frac{f(x^+) + f(x^-)}{2}$。
    - 例题
      - $$
        \begin{aligned}
        \sum_{n=0}^{+\infty} 3^n\sin\frac{\pi}{4^n}
        \end{aligned}
        $$ 
      - $$
        \begin{aligned}
        \sum_{n=0}^{+\infty} \frac{x^{2n+1}}{2n + 1}
        \end{aligned}
        $$ 
      - **例**：将 $\sin x$ 展开成 $x - \frac{\pi}{4}$ 的幂级数。
        $$
        \begin{aligned}
        & t = x - \frac{\pi}{4} \\
        & \sin x= \sin(x+ \frac{\pi}{4}) \\
        & \sin(x+ \frac{\pi}{4}) = \sin x \cos {\frac{\pi}{4}} + sin {\frac{\pi}{4}} \cos x
        \end{aligned}
        $$ 
- 线性代数
  - $f(ax) = af(x) \quad f(x+y) = f(x)+f(y)$
  - 线性方程组
    $m$ 个方程、$n$ 个未知数的线性方程组：$A\vec{x} = \vec{b}$，其中 $A$ 为 $m \times n$ 系数矩阵。
    - 定义
      - **行阶梯形**：通过初等行变换化为如下形式——① 零行在非零行下方；② 每行第一个非零元（主元）的列标随行递增；③ 主元下方全为零。例如 $\begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 4 \\ 0 & 0 & 0 \end{pmatrix}$
      - **行最简形**：在行阶梯形基础上进一步要求：① 主元全为 $1$；② 主元所在列的其余元素全为 $0$。例如 $\begin{pmatrix} 1 & 0 & -5 \\ 0 & 1 & 4 \\ 0 & 0 & 0 \end{pmatrix}$。行最简形是唯一的，可直接读出解。
    - 性质
      - **齐次方程组** $A\vec{x} = \vec{0}$：
        $$
        \begin{cases}
          \text{仅有零解（唯一解）}, & r(A) = n \text{（列满秩）} \\[4pt]
          \text{有无穷多非零解}, & r(A) < n，\text{基础解系含 } n - r(A) \text{ 个向量}
        \end{cases}
        $$
      - **非齐次方程组** $A\vec{x} = \vec{b}$：
        $$
        \begin{cases}
          \text{无解}, & r(A) \neq r(A \mid \vec{b}) \\[6pt]
          \text{唯一解}, & r(A) = r(A \mid \vec{b}) = n \\[6pt]
          \text{无穷多解}, & r(A) = r(A \mid \vec{b}) < n
        \end{cases}
        $$
        **解的结构**：$\vec{x} = \vec{x}_h + \vec{x}_p$（非齐次通解 = 齐次通解 + 非齐次特解）
        - **解的运算性质**：
          | 组合 | 结果 |
          |------|------|
          | 齐次解 + 齐次解 | 齐次解 ✓ |
          | 齐次解 $\times$ 常数 | 齐次解 ✓ |
          | 非齐次解 + 齐次解 | 非齐次解 ✓ |
          | 非齐次解 $-$ 非齐次解 | 齐次解 ✓ |
          | 非齐次解 + 非齐次解 | 不是原方程的解 ❌ |
    - 步骤
      - **如何从行最简形直接写出解（三步口诀）**：
        - **找主元列 → 定主变量**：主元所在列的变量写在左边
        - **非主元列 → 自由变量**：剩下的变量取任意常数 $t_1, t_2, \ldots$
        - **反解**：把自由变量移到右边，系数取相反数即为基础解系向量；常数项抄下来即为特解
      - **单自由变量示例**：增广矩阵 $(A \mid b) = \left(\begin{array}{ccc|c} 1 & 0 & 2 & 3 \\ 0 & 1 & -1 & 4 \\ 0 & 0 & 0 & 0 \end{array}\right)$，主变量 $x_1,x_2$，自由变量 $x_3=t$，解得 $\begin{pmatrix} x_1 \\ x_2 \\ x_3 \end{pmatrix} = \begin{pmatrix} 3 \\ 4 \\ 0 \end{pmatrix} + t\begin{pmatrix} -2 \\ 1 \\ 1 \end{pmatrix}$（特解 + 基础解系）
      - **主元不挨着的示例**：增广矩阵 $(A \mid b) = \left(\begin{array}{cccc|c} 1 & 3 & 0 & 2 & 5 \\ 0 & 0 & 1 & -1 & 4 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right)$，主元在第 1 和 3 列，主变量 $x_1,x_3$，自由变量 $x_2=t_1,\ x_4=t_2$，反解：$x_1 = 5 - 3t_1 - 2t_2,\ x_3 = 4 + t_2$，$\begin{pmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{pmatrix} = \begin{pmatrix} 5 \\ 0 \\ 4 \\ 0 \end{pmatrix} + t_1\begin{pmatrix} -3 \\ 1 \\ 0 \\ 0 \end{pmatrix} + t_2\begin{pmatrix} -2 \\ 0 \\ 1 \\ 1 \end{pmatrix}$
        - **规律不变**：自由变量列对应的系数反号填到主变量行，自由变量行仍填"自己位置=1、其他=0"
        - 特解定位置，自由变量取负号，空位补01
    - 公式
      - **克拉默法则**（$A$ 为 $n$ 阶方阵且 $\det A \neq 0$）：$\displaystyle x_i = \frac{\det A_i}{\det A}$，其中 $A_i$ 为用 $\vec{b}$ 替换 $A$ 第 $i$ 列所得矩阵。
  - 矩阵运算
    - **加减**：$A \pm B = (a_{ij} \pm b_{ij})$（同型矩阵逐元素相加减）
    - **数乘**：$kA = (k \cdot a_{ij})$（常数 $k$ 乘每个元素）
    - **矩阵乘法**：$A_{m\times s} \cdot B_{s\times n} = C_{m\times n}$，$c_{ij} = \sum_{k=1}^{s} a_{ik}b_{kj}$（左列数 = 右行数才能乘）
      - **满足的运算律**：
        $$
        \begin{cases}
          (AB)C = A(BC) & \text{结合律} \\[4pt]
          A(B+C) = AB + AC & \text{左分配律} \\[4pt]
          (A+B)C = AC + BC & \text{右分配律} \\[4pt]
          k(AB) = (kA)B = A(kB) & \text{数乘结合律}
        \end{cases}
        $$
      - **不满足的规律（易错）**：
        - 不满足交换律：一般 $AB \neq BA$
        - $AB = 0 \nRightarrow A=0$ 或 $B=0$（有非零的零因子）
        - $AB = AC \nRightarrow B=C$（消去律不总成立，除非 $A$ 可逆）
        - $(A+B)^2 \neq A^2 + 2AB + B^2$（因 $AB \neq BA$，正确应为 $A^2 + AB + BA + B^2$）
    - **转置** $(A^T)_{ij} = a_{ji}$，性质：
      $$
      \begin{cases}
        (A^T)^T = A \\[4pt]
        (A+B)^T = A^T + B^T \\[4pt]
        (kA)^T = kA^T \\[4pt]
        (AB)^T = B^T A^T
      \end{cases}
      $$
    - **方阵的幂**：$A^k = A \cdot A \cdots A$（$k$ 个），$A^0 = I$，$(A^k)^T = (A^T)^k$
    - **特殊矩阵**：零矩阵 $O$、单位矩阵 $I$、对角矩阵 $\text{diag}(\lambda_1,\ldots,\lambda_n)$、对称矩阵 $A=A^T$、反对称矩阵 $A=-A^T$
    - **和差与积的「转置 / 逆 / 伴随」对照**（重点：==和差只有转置能拆==）
      ==内练一口气，外练筋骨皮==

      | 运算 | 对和 $A+B$ | 对积 $AB$（对照） |
      |------|------------|------------------|
      | 转置 | $(A+B)^T = A^T + B^T$ ✅ | $(AB)^T = B^T A^T$ |
      | 逆 | ==无公式==，$\ne A^{-1}+B^{-1}$ | $(AB)^{-1} = B^{-1}A^{-1}$ |
      | 伴随 | ==无公式==，$\ne A^*+B^*$ | $(AB)^* = B^* A^*$ |

      - 记忆：==和差没公式，乘积有公式（但要反序）==
      - **转置**：线性运算，$(A+B)^T=A^T+B^T$、$(kA)^T=kA^T$ 都成立，是三者里唯一能直接拆的；乘积必须换序
      - **逆 $(A+B)^{-1}$**：
        - 反例：$A=B=I \Rightarrow (2I)^{-1}=\frac12 I$，而 $A^{-1}+B^{-1}=2I$，不等
        - 连存在性都无必然联系：$A,B$ 可逆 $\nRightarrow A+B$ 可逆（取 $B=-A$）；$A+B$ 可逆 $\nRightarrow A,B$ 可逆（$A=\mathrm{diag}(1,0),B=\mathrm{diag}(0,1)\Rightarrow A+B=I$）
        - 唯一可用恒等式（$A,B,A^{-1}+B^{-1}$ 均可逆）：$A^{-1}+B^{-1}=A^{-1}(A+B)B^{-1}$，故
          $$(A^{-1}+B^{-1})^{-1}=B(A+B)^{-1}A=A(A+B)^{-1}B,\quad (A+B)^{-1}=B^{-1}(A^{-1}+B^{-1})^{-1}A^{-1}$$
        - 拓展（数二不考）：秩 1 修正 Sherman–Morrison $\displaystyle (A+uv^T)^{-1}=A^{-1}-\frac{A^{-1}uv^TA^{-1}}{1+v^TA^{-1}u}$
      - **伴随 $(A+B)^*$**：
        - 反例（$n=3$，$A=B=I$，用 $(kA)^*=k^{n-1}A^*$）：$(2I_3)^*=4I_3$，而 $A^*+B^*=2I_3$，不等
        - 唯一关系（$A+B$ 可逆时）：$(A+B)^*=|A+B|\,(A+B)^{-1}$；且 $|A+B| \ne |A|+|B|$（$A=B=I_2$：$|2I_2|=4 \ne 2$）
        - 成套公式：$(kA)^*=k^{n-1}A^*$、$(AB)^*=B^*A^*$、$(A^T)^*=(A^*)^T$、$\displaystyle (A^{-1})^*=(A^*)^{-1}=\frac{A}{|A|}$
        - 小例外：$n=2$ 时 $(A+B)^*=A^*+B^*$ 恰好成立（二阶伴随 $A^*=\mathrm{tr}(A)I-A$ 是线性的），$n\ge3$ 不成立，别把特例当通式
    - ==**矩阵等价**==：$A$ 与 $B$ 等价 $\iff$ 存在可逆矩阵 $P,Q$ 使 $B = PAQ$

      等价具有：反身性（$A \sim A$）、对称性（$A \sim B \iff B \sim A$）、传递性（$A \sim B,\ B \sim C \implies A \sim C$）。

      **充要条件**：$A$ 与 $B$ 等价 $\iff$ $A$ 与 $B$ 有相同的秩 $\iff$ $A$ 与 $B$ 可通过初等变换互化。

      **标准形**：任意 $m \times n$ 矩阵 $A$ 等价于

      $$
      \begin{pmatrix} I_r & O \\ O & O \end{pmatrix}_{m \times n}, \quad r = \operatorname{rank}(A)
      $$

      即存在可逆 $P,Q$，使得 $PAQ = \begin{pmatrix} I_r & O \\ O & O \end{pmatrix}$。

      > **注意区分**：等价（秩相同，$B = PAQ$）→ 相似（特征值相同，$B = P^{-1}AP$）→ 合同（二次型，$B = C^TAC$），三者的共同特征：都是等价关系。
    - ==**初等矩阵**==：单位矩阵 $I$ 经过**一次**初等变换得到的矩阵

      三种初等变换对应三类初等矩阵：

      | 类型 | 变换操作 | 初等矩阵 | 行列式 |
      |------|----------|----------|--------|
      | 倍乘 | 第 $i$ 行乘 $k \neq 0$ | $E_i(k)$：$I$ 的 $(i,i)$ 位置改为 $k$ | $k$ |
      | 倍加 | 第 $i$ 行加 $j$ 行的 $k$ 倍 | $E_{ij}(k)$：$I$ 的 $(i,j)$ 位置补 $k$ | $1$ |
      | 互换 | 交换第 $i$ 行与第 $j$ 行 | $E_{ij}$：交换 $I$ 的 $i,j$ 两行 | $-1$ |

      核心性质：

      - **左乘行变、右乘列变**：$E_{ij}(k) A$ 将 $A$ 的第 $j$ 行乘 $k$ 加到第 $i$ 行；$A E_{ij}(k)$ 将 $A$ 的第 $i$ 列乘 $k$ 加到第 $j$ 列。
      - 初等矩阵均可逆，逆矩阵仍为初等矩阵：
        $$E_i(k)^{-1} = E_i(\tfrac{1}{k}),\qquad E_{ij}(k)^{-1} = E_{ij}(-k),\qquad E_{ij}^{-1} = E_{ij}$$

      > 任意可逆矩阵 $A$ 可分解为有限个初等矩阵的乘积：$A = E_1 E_2 \cdots E_k$。
    - ==**秩的不等式**==：$r(A) + r(B) -n \leq r(AB) \leq \min(r(A), r(B))$
    - **舒尔（Schur）定理**（矩阵论拓展，数二不考，仅供理解"对角化"的位置）
      - **Schur 分解（酉相似三角化）**：任意复方阵 $A$ 都可酉相似于一个**上三角矩阵**
        $$U^{H}AU = T = \begin{pmatrix}\lambda_1 & * & \cdots & * \\ & \lambda_2 & \ddots & \vdots \\ & & \ddots & * \\ O & & & \lambda_n\end{pmatrix}$$
        其中 $U$ 为酉矩阵（$U^HU = I$），$T$ 的对角元恰是 $A$ 的全部特征值
      - **实数版**：$A$ 为实矩阵且特征值全为实数时，可取**正交矩阵** $Q$ 使 $Q^TAQ = T$（实上三角）
      - **意义**：并非所有矩阵都能相似对角化，但**都能酉相似三角化**；$T$ 恰为对角阵 $\iff A$ 是**正规矩阵**（$A^HA = AA^H$，实对称、正交、酉矩阵都是）
      - **推论**：由 $T$ 上三角直接得 $\sum\lambda_i = \operatorname{tr}(A)$、$\prod\lambda_i = |A|$（上三角的迹与行列式只由对角元决定）
      - **Schur 不等式**：$\displaystyle\sum_{i=1}^{n}|\lambda_i|^2 \leq \sum_{i,j}|a_{ij}|^2 = \lVert A\rVert_F^2 = \operatorname{tr}(A^HA)$，等号 $\iff A$ 为正规矩阵
      - 注：分块矩阵行列式里的"**Schur 补**"（$\det\begin{pmatrix}A&B\\C&D\end{pmatrix} = |A|\cdot|D - CA^{-1}B|$）是同名不同物，别混淆
    - ==$r(A^TA) = r(A)$==
    - ==**和矩阵的秩**==：$r(A + B) \leq r(A) + r(B)$
      - **左右拼接 $r(A \mid B)$**（行数相同并排拼）：$r(A + B) \leq r(A \mid B) \leq r(A) + r(B)$
      - **上下拼接** $\displaystyle r\begin{pmatrix}A\\ B\end{pmatrix}$（列数相同上下叠）：同样 $r(A + B) \leq r\begin{pmatrix}A\\ B\end{pmatrix} \leq r(A)+r(B)$
    - ==**求逆矩阵的方法**==
      $A$ 可逆 $\iff |A| \neq 0$，逆矩阵记为 $A^{-1}$，满足 $AA^{-1} = A^{-1}A = I$。
      **方法一：伴随矩阵法**

      $$
      A^{-1} = \frac{1}{|A|} A^*, \qquad A^* = \begin{pmatrix}
      A_{11} & A_{21} & \cdots & A_{n1} \\
      A_{12} & A_{22} & \cdots & A_{n2} \\
      \vdots  & \vdots  & \ddots & \vdots  \\
      A_{1n} & A_{2n} & \cdots & A_{nn}
      \end{pmatrix}
      $$

      其中 $A_{ij}$ 是 $a_{ij}$ 的代数余子式。注意 $A^*$ 是**转置**排列的：$(i,j)$ 位置是 $A_{ji}$。

      > 适用于低阶（2 阶、3 阶）方阵，高阶矩阵计算量太大。

      **方法二：初等变换法（最常用）**

      $$
      (A \mid I) \xrightarrow{\text{初等行变换}} (I \mid A^{-1})
      $$

      将 $A$ 和 $I$ 并排拼接，仅用**行变换**把左边消成 $I$，右边即得 $A^{-1}$。若左边化不出 $I$（出现全零行），则 $A$ 不可逆。

      **方法三：分块矩阵求逆**
        对角分块：$\displaystyle \begin{pmatrix} A & O \\ O & B \end{pmatrix}^{-1} = \begin{pmatrix} A^{-1} & O \\ O & B^{-1} \end{pmatrix}$
        三角分块：$\displaystyle \begin{pmatrix} A & C \\ O & B \end{pmatrix}^{-1} = \begin{pmatrix} A^{-1} & -A^{-1}CB^{-1} \\ O & B^{-1} \end{pmatrix}$
  - 行列式
    $n$ 阶方阵 $A$ 的行列式记为 $|A|$ 或 $\det(A)$。
    （定义、动静结合、特殊行列式）
    - **定义（全排列 / 逆序数定义，莱布尼茨公式）**：设 $A=(a_{ij})_{n\times n}$，则
      $$|A|=\sum_{j_1j_2\cdots j_n}(-1)^{\tau(j_1j_2\cdots j_n)}\,a_{1j_1}a_{2j_2}\cdots a_{nj_n}$$
      - 求和遍历 $1,2,\ldots,n$ 的**全部 $n!$ 个排列** $j_1j_2\cdots j_n$ ⇒ 共 $n!$ 项
      - 每项从**每行、每列各取一个**元素相乘（行标固定为 $1,\ldots,n$，列标恰为一个排列）
      - 符号 $(-1)^{\tau}$：$\tau$ 是该列标排列的**逆序数**，偶排列取 $+$、奇排列取 $-$
      - $|A|$ 是一个**数**（标量），不是矩阵；也不要与绝对值混淆（一阶时 $|a_{11}|=a_{11}$，可为负）
      - 低阶特例（对角线法则）：
        $$\begin{vmatrix}a_{11}&a_{12}\\a_{21}&a_{22}\end{vmatrix}=a_{11}a_{22}-a_{12}a_{21}$$
        $$\begin{vmatrix}a_{11}&a_{12}&a_{13}\\a_{21}&a_{22}&a_{23}\\a_{31}&a_{32}&a_{33}\end{vmatrix}=a_{11}a_{22}a_{33}+a_{12}a_{23}a_{31}+a_{13}a_{21}a_{32}-a_{13}a_{22}a_{31}-a_{11}a_{23}a_{32}-a_{12}a_{21}a_{33}$$
        - 主对角线方向三项取 $+$，副对角线方向三项取 $-$；==$n\ge 4$ 不适用对角线法则==，只能用定义 / 按行展开 / 性质
      - 等价写法：也可按第一行递归定义 $|A|=\sum_j(-1)^{1+j}a_{1j}M_{1j}$，与全排列定义等价
      - 呼应：这 $n!$ 项正是"拉普拉斯展开分组原理"中按"前 $k$ 行用了哪 $k$ 列"分组的对象
    - **基本性质**：
      - 交换两行（列），行列式变号
      - 某行（列）乘 $k$，行列式乘 $k$；$|kA| = k^n|A|$
      - 某行（列）的 $k$ 倍加到另一行（列），行列式不变
      - 两行（列）成比例 $\Rightarrow$ $|A| = 0$
      - $|AB| = |A|\cdot|B|$，$|A^{-1}| = |A|^{-1}$
      - $|A^T| = |A|$
    - **按行（列）展开定理**：
      - **余子式 $M_{ij}$**：划去 $A$ 的第 $i$ 行和第 $j$ 列，剩下元素按原顺序构成的 $n-1$ 阶行列式。
      - **代数余子式 $A_{ij}$**：$A_{ij} = (-1)^{i+j} M_{ij}$（加上符号 $+/-$，棋盘格从左上角 $(1,1)$ 开始为正）。
      - 按第 $i$ 行展开：$\displaystyle |A| = \sum_{j=1}^{n} a_{ij} A_{ij}$
      - 按第 $j$ 列展开：$\displaystyle |A| = \sum_{i=1}^{n} a_{ij} A_{ij}$
      - **异行展开为零**：$\displaystyle \sum_{j=1}^{n} a_{ij} A_{kj} = 0$（$i \neq k$），即某行乘另一行的代数余子式之和为零。
      - **拉普拉斯展开（按 $k$ 行 / $k$ 列展开）**：上面"按一行展开"是 $k=1$ 的特例；可推广到一次选多行
        - 选定 $k$ 行 $i_1<\cdots<i_k$，从 $n$ 列中任取 $k$ 列 $j_1<\cdots<j_k$，则
          $$|A|=\sum_{1\le j_1<\cdots<j_k\le n}(-1)^{(i_1+\cdots+i_k)+(j_1+\cdots+j_k)}\;M\cdot M^*$$
          - $M$：这 $k$ 行 $k$ 列**交叉处**构成的 $k$ 阶子式
          - $M^*$：**划去**这 $k$ 行 $k$ 列后，剩余元素按原顺序组成的 $n-k$ 阶**互补子式**
          - 共 $\mathrm{C}_n^k$ 项；符号只由"行号之和 + 列号之和"的奇偶决定，与元素无关
    - **特殊行列式**：
      - 爪型行列式中爪消除边爪，然后利用上下三角行列式去计算
      - 三角行列式 = 对角元乘积
      - 范德蒙行列式：$\displaystyle |V| = \prod_{1 \le i < j \le n} (x_j - x_i)$
        例（$n=3$）：$\begin{vmatrix}
        1 & 1 & 1 \\
        x_1 & x_2 & x_3 \\
        x_1^2 & x_2^2 & x_3^2
        \end{vmatrix} = (x_2-x_1)(x_3-x_1)(x_3-x_2)$
        数值例：$x_1=1,x_2=2,x_3=4$，则行列式 $=(2-1)(4-1)(4-2)=1\times3\times2=6$
      - **主对角线 $a$，其余 $b$ 的行列式**：
        $$D_n = \begin{vmatrix}
        a & b & b & \cdots & b \\
        b & a & b & \cdots & b \\
        b & b & a & \cdots & b \\
        \vdots & \vdots & \vdots & \ddots & \vdots \\
        b & b & b & \cdots & a
        \end{vmatrix}$$
        **解法**：将第 $2,3,\ldots,n$ 列都加到第 $1$ 列，提出公因子 $a + (n-1)b$，再将第 $1$ 行的 $(-1)$ 倍加到其余各行，化为三角行列式：
        $$D_n = \bigl[a + (n-1)b\bigr](a-b)^{n-1}$$
      - **递推型行列式**（按行或列展开得递推关系）：
        按第 $1$ 行（或第 $1$ 列）展开，建立 $D_n$ 与 $D_{n-1}$、$D_{n-2}$ 的递推式，再求通项。
        - **三对角行列式**：$\begin{vmatrix}
          a & b & & & \\
          c & a & b & & \\
            & \ddots & \ddots & \ddots & \\
            & & c & a & b \\
            & & & c & a
          \end{vmatrix}_{n\times n}$，按第 $1$ 行展开得 $D_n = a D_{n-1} - bc D_{n-2}$。
        - 若为常系数线性递推，解特征方程 $\lambda^2 = a\lambda - bc$，得 $D_n = C_1\lambda_1^n + C_2\lambda_2^n$（$\lambda_1 \neq \lambda_2$），代入 $D_1, D_2$ 定系数。
  - 向量空间（数二只考线性相关性与秩；公理、子空间、基变换坐标变换仅数学一）
    - 向量空间（线性空间）$V$：对加法和数乘封闭的非空集合。→ 抽象定义仅数学一，数二不需要
    - **八条公理**（仅数学一）：加法交换律、结合律、零元、负元；数乘结合律、分配律（两条）、单位元 $1 \cdot \alpha = \alpha$。
    - **子空间**（仅数学一）：非空子集 $W \subseteq V$ 对加法和数乘封闭即为子空间。
    - **线性相关与无关**（数二考 ✓）：$\sum k_i \alpha_i = 0$ 仅有零解 $\iff$ 线性无关；有非零解 $\iff$ 线性相关。
    - **基与维数**（仅数学一）：极大线性无关组称为基，基向量的个数为维数 $\dim V$。任意 $n+1$ 个 $n$ 维向量必线性相关。
    - **坐标**（仅数学一）：取基 $\alpha_1,\ldots,\alpha_n$，任意向量 $\beta = x_1\alpha_1 + \cdots + x_n\alpha_n$，$(x_1,\ldots,x_n)^T$ 即 $\beta$ 的坐标。
    - **基变换与坐标变换**（仅数学一）：从基 $A$ 到基 $B$ 的过渡矩阵 $P$ 满足 $B = AP$，坐标变换 $y = P^{-1} x$。
    - **秩的重要关系**：
      $$\operatorname{rank}(A) = \operatorname{rank}(A^T) = \operatorname{rank}(A^TA) = \operatorname{rank}(AA^T)$$
    - **解空间维度**：齐次方程组 $Ax=0$ 解空间维数 $= n - \operatorname{rank}(A)$（未知数个数 − 秩）。
  - 特征值与相似

    - **特征值与特征向量**：$A\vec{x} = \lambda\vec{x}$（$\vec{x} \neq \vec{0}$）
      - 特征方程 $|\lambda I - A| = 0$ 求特征值
      - 代入 $(\lambda I - A)\vec{x} = 0$ 求特征向量
    - **两个重要概念**：
      - **代数重数**：特征方程 $|\lambda I - A| = 0$ 中 $\lambda_0$ 作为根的**重数**。例如 $(\lambda - 2)^3(\lambda - 5) = 0$，则 $\lambda = 2$ 的代数重数为 $3$，$\lambda = 5$ 的代数重数为 $1$
      - **几何重数**：特征值 $\lambda_0$ 对应的特征子空间 $V_{\lambda_0} = \{\vec{x} \mid A\vec{x} = \lambda_0\vec{x}\}$ 的**维数**，即 $(\lambda_0 I - A)\vec{x} = 0$ 解空间的维数 $= n - \operatorname{rank}(\lambda_0 I - A)$
      - **关系**：$1 \leq$ 几何重数 $\leq$ 代数重数（不可能为 $0$，至少有 $1$ 个特征向量）
    - **特征值的性质**：
      - $\sum\lambda_i = \operatorname{tr}(A)$（迹），$\prod\lambda_i = |A|$（行列式）
      - $A$ 可逆 $\iff$ 所有特征值 $\neq 0$；若 $A$ 可逆，则 $A^{-1}$ 的特征值为 $\frac{1}{\lambda}$
      - $A$ 与 $A^T$ 特征值相同
      - 若 $\lambda$ 是 $A$ 的 $k$ 重特征值（代数重数），则 $\lambda$ 的几何重数 $\leq k$，即最多有 $k$ 个线性无关的特征向量
    - **特征向量的性质**：
      - **不同特征值的特征向量线性无关**：$\lambda_1 \neq \lambda_2 \implies \vec{x}_1, \vec{x}_2$ 线性无关；推广到 $k$ 个互异特征值，对应 $k$ 个特征向量整体线性无关
      - **同一特征值的特征向量**：构成特征子空间 $V_\lambda = \{\vec{x} \mid A\vec{x} = \lambda\vec{x}\}$，其维数 = 几何重数 $\leq$ 代数重数
      - **不同特征值拼起来不再是特征向量**
      - **特征向量是否还是特征向量（常见判定）**（$A\vec{x} = \lambda\vec{x}$ 前提下）：

        | 新矩阵 | $\vec{x}$ 仍是特征向量？ | 特征值 |
        |--------|:---:|------|
        | $k\vec{x}\ (k \neq 0)$ | ✓ | $\lambda$（不变） ==k不为0可回推==|
        | $A^m$ | ✓ | $\lambda^m$ |
        | $A^{-1}$（$A$ 可逆时） | ✓ | $1/\lambda$ ==无条件可回推== |
        | $A^*$（伴随矩阵，$A$ 可逆时） | ✓ | $\|A\|/\lambda$ ==A 可逆可回推==|
        | $aA + kI$ | ✓ | $a\lambda + k$ |
        | $f(A)$（$f$ 为多项式） | ✓ | $f(\lambda)$ |
        | $A^T$ | ✗（一般不再是） | $\lambda$ ==不变==，与 $A$ 的特征值完全相同（含重数） |
        | $B = P^{-1}AP$（相似变换） | ✗ | $P^{-1}\vec{x}$ 才是，特征值 $\lambda$ |
    - **相似对角化**：$A \sim \Lambda \iff P^{-1}AP = \Lambda = \operatorname{diag}(\lambda_1,\ldots,\lambda_n)$
      - $n$ 阶方阵可对角化 $\iff$ 有 $n$ 个线性无关的特征向量 $\iff$ 每个特征值的几何重数 = 代数重数
      - **实对称矩阵**必可正交对角化：$Q^TAQ = \Lambda$，$Q$ 为正交矩阵
    - **相似不变性**：$A \sim B$ 则 $|A|=|B|$、$\operatorname{tr}(A)=\operatorname{tr}(B)$、特征值相同、秩相同
    - **实对称矩阵的特殊性质**（$A = A^T$，$A \in \mathbb{R}^{n \times n}$）：
      - **特征值全为实数**（不会出现复特征值）
      - **不同特征值的特征向量正交**：$\lambda_1 \neq \lambda_2 \implies \vec{x}_1 \perp \vec{x}_2$（不仅线性无关，更强：正交）
      - **一定可以正交对角化**：存在正交矩阵 $Q$（$Q^TQ = I$）使 $Q^TAQ = \Lambda = \operatorname{diag}(\lambda_1,\ldots,\lambda_n)$
      - **几何重数 = 代数重数**：不会出现几何重数小于代数重数的情况，每个 $k$ 重特征值恰好有 $k$ 个正交的特征向量
      - **秩 = 非零特征值个数**：$\operatorname{rank}(A) =$ 非零特征值的个数（含重数）
      - **做题 4 步（正交对角化）**：
        1. **求特征值**：解 $|\lambda I - A| = 0$，得 $\lambda_1,\lambda_2,\ldots,\lambda_n$
        2. **求特征向量**：对每个 $\lambda_i$，解 $(\lambda_i I - A)\vec{x} = 0$，得基础解系
        3. **正交化**：同一特征值的特征向量组若不止一个，用施密特正交化使其两两正交（不同特征值的自动正交，无需处理）
        4. **单位化**：将所有正交向量除以各自的模长，得单位正交向量，按列排成 $Q$，则 $Q^TAQ = \Lambda$
  - 二次型

    - **定义**：$f(x_1,\ldots,x_n) = x^T A x$，其中 $A$ 为实对称矩阵。
    - **做题步骤**：
      1. **写出对称矩阵 $A$**：平方项系数放主对角线，交叉项系数平分到对应位置。如 $f = x_1^2 + 4x_1x_2 + 3x_2^2$ → $A = \begin{pmatrix} 1 & 2 \\ 2 & 3 \end{pmatrix}$
      2. **求特征值**：解 $|\lambda I - A| = 0$，得 $\lambda_1,\lambda_2,\ldots,\lambda_n$。
      3. **求特征向量并正交单位化**：得正交矩阵 $Q$，使 $Q^T A Q = \Lambda$。
      4. **写出标准形**：$f = \lambda_1 y_1^2 + \lambda_2 y_2^2 + \cdots + \lambda_n y_n^2$，其中 $x = Qy$。
      5. **判定正定性**：所有 $\lambda_i > 0$ → 正定；所有 $\lambda_i < 0$ → 负定；有正有负 → 不定。
    - **标准形**：$x^T A x = \lambda_1 y_1^2 + \lambda_2 y_2^2 + \cdots + \lambda_n y_n^2$
    - **惯性定理**：标准形中正项、负项、零项个数唯一确定（正负惯性指数不变）。
    - **化标准形的两种方法**：
      - **正交变换法** $x = Qy$（$Q$ 为正交阵）：
        对实对称矩阵 $A$ 作正交对角化 $Q^T A Q = \Lambda$，则 $f = x^T A x = (Qy)^T A (Qy) = y^T \Lambda y = \lambda_1 y_1^2 + \cdots + \lambda_n y_n^2$。正交变换不改变几何形状（保距变换）。
      - **配方法**（无需特征值，直接配方）：
        每次选一个平方项 $x_i^2$，将所有含 $x_i$ 的项配成完全平方；若无平方项，先用 $x_1 = y_1+y_2, x_2 = y_1-y_2$ 造出平方项再配。变换矩阵 $C$ 可逆但不一定正交，最终 $f = d_1 z_1^2 + \cdots + d_n z_n^2$。
        例：$f = x_1^2 + 2x_1x_2 + 3x_2^2 = (x_1+x_2)^2 + 2x_2^2$，令 $y_1=x_1+x_2, y_2=x_2$，得 $f = y_1^2 + 2y_2^2$。
      - **合同变换方法**
    - **正定性判定**：
      - $A$ 正定 $\iff$ 所有特征值 $> 0$ $\iff$ 各阶顺序主子式 $> 0$
      - $A$ 负定 $\iff$ 所有特征值 $< 0$ $\iff$ 奇数阶主子式 $< 0$，偶数阶 $> 0$
    - **合同**：$A$ 与 $B$ 合同 $\iff$ 存在可逆 $C$ 使 $B = C^T A C$。合同保持正负惯性指数不变。
    - **正定二次型与正定矩阵**：
      - **正定二次型**：对任意非零向量 $\vec{x} \neq \vec{0}$，恒有 $f(\vec{x}) = \vec{x}^T A \vec{x} > 0$。
      - **正定矩阵**：若 $A$ 满足正定二次型，则 $A$ 称为正定矩阵。
      - **充要条件**（以下等价）：
        $$
        \begin{cases}
          \text{所有特征值 } \lambda_i > 0 \\
          \text{各阶顺序主子式 } > 0 \text{（Sylvester 定理）} \\
          \text{存在可逆矩阵 } P \text{ 使 } A = P^T P \\
          \text{$A$ 与单位矩阵 $I$ 合同}
        \end{cases}
        $$
      - **性质**：正定矩阵的行列式 $> 0$，对角元 $> 0$，可逆，逆矩阵也正定。
      - **半正定**：$\vec{x}^T A \vec{x} \ge 0$（允许为 $0$），特征值 $\ge 0$，主子式 $\ge 0$。
  - 施密特正交化（Schmidt Orthogonalization）
    将线性无关向量组 $\alpha_1, \alpha_2, \ldots, \alpha_n$ 化为正交向量组 $\beta_1, \beta_2, \ldots, \beta_n$：

    $$\begin{aligned}
    \beta_1 &= \alpha_1 \\[4pt]
    \beta_2 &= \alpha_2 - \frac{(\alpha_2, \beta_1)}{(\beta_1, \beta_1)} \beta_1 \\[4pt]
    \beta_3 &= \alpha_3 - \frac{(\alpha_3, \beta_1)}{(\beta_1, \beta_1)} \beta_1 - \frac{(\alpha_3, \beta_2)}{(\beta_2, \beta_2)} \beta_2 \\[4pt]
    &\ \ \vdots \\[4pt]
    \beta_n &= \alpha_n - \sum_{i=1}^{n-1} \frac{(\alpha_n, \beta_i)}{(\beta_i, \beta_i)} \beta_i
    \end{aligned}$$

    其中 $(\alpha, \beta)$ 表示内积（点乘）。

    再**单位化**得标准正交基：$\displaystyle e_i = \frac{\beta_i}{\lVert\beta_i\rVert}$
  - 特征值与特征向量
    设 $A$ 为 $n$ 阶方阵，若 $A\vec{x} = \lambda\vec{x}$（$\vec{x} \neq \vec{0}$），则 $\lambda$ 为**特征值**，$\vec{x}$ 为对应的**特征向量**。

    由 $|\lambda E - A| = 0$ 求特征值，代入 $(\lambda E - A)\vec{x} = 0$ 求特征向量。

    - 特征值之和等于迹：$\sum\lambda_i = \operatorname{tr}(A)$
    - 特征值之积等于行列式：$\prod\lambda_i = |A|$
    - 不同特征值对应的特征向量线性无关
  - 矩阵相似对角化
    若 $A$ 有 $n$ 个线性无关的特征向量，则 $A$ 可对角化：

    $$P^{-1}AP = \Lambda = \begin{pmatrix}
    \lambda_1 & & \\
    & \ddots & \\
    & & \lambda_n
    \end{pmatrix}$$

    其中 $P$ 的列为对应的特征向量。**实对称矩阵必定可对角化**，且存在正交矩阵 $Q$ 使 $Q^{-1}AQ = \Lambda$。
  - 二次型
    $n$ 元二次齐次多项式 $f(\vec{x}) = \vec{x}^T A \vec{x}$（$A$ 为实对称矩阵）。

    通过正交变换 $\vec{x} = Q\vec{y}$ 化为**标准形**：

    $$f = \lambda_1 y_1^2 + \lambda_2 y_2^2 + \cdots + \lambda_n y_n^2$$

    正定判定：$A$ 的特征值全为正 $\Leftrightarrow$ 各阶顺序主子式 $> 0$。
- 计算机<!-- markmap: foldAll -->
  - 数据结构 45
    - 0 绪论
      - 数据结构的基本概念
        - 数据
          - 数据项(类似于变量)
          - 数据元素(类似于结构体)
          - 数据对象(元素的集合)
          - 数据结构(元素的关系)
      - 数据结构的三要素
        - 逻辑结构
          - 集合结构
          - 线性结构 1 - 1
          - 树形结构 1 - n
          - 图状结构 n - n
        - 数据的运算
        - 物理结构(存储结构)
          - 顺序存储
          - 链式存储
          - 索引存储
          - 散列存储
      - 算法的基本概念
        - 什么是算法
        - 算法的五个特性
          - 有穷性
          - 确定性
          - 可行性
          - 输入
          - 输出
        - 好算法的特质 
          - 正确性
          - 可读性
          - 健壮性
          - 高效率和低存储
      - 时间复杂度
      - 空间复杂度
    - 1 线性表
      - 定义(逻辑结构)：$n$ 个**相同特性**数据元素的**有限序列** $(a_1,a_2,\ldots,a_n)$。除首元素外每个有唯一前驱，除尾元素外每个有唯一后继。$n=0$ 为空表。
      - 基本操作(运算)：
        - 构造操作：**InitList(&L)**（初始化，分配空间）、**DestroyList(&L)**（销毁，释放空间）、**ClearList(&L)**（置空，逻辑清空不释放）。
        - **InsertList(&L, i, e)**：在第 $i$ 个位置插入元素 $e$，顺序表需移动后续元素 $O(n)$，单链表 $O(1)$（已知位置）。
        - **DeleteList(&L, i, &e)**：删除第 $i$ 个位置的元素，用 $e$ 返回被删值，顺序表需移动后续元素 $O(n)$，单链表 $O(1)$（已知位置）。
        - **GetElem(L, i, &e)**：按位置查找，获取第 $i$ 个元素用 $e$ 返回，顺序表 $O(1)$，单链表 $O(n)$。
        - **LocateElem(L, e)**：按值查找，返回第一个等于 $e$ 的元素位置，顺序表 $O(n)$，单链表 $O(n)$。
        - **ListLength(L)**：求表长，返回表中元素个数，顺序表 $O(1)$，单链表需遍历 $O(n)$。
        - **PrintList(L)**：打印表，依次输出所有元素，顺序表和单链表均为 $O(n)$。
        - **Empty(L)**：判空，表空返回真，否则返回假，$O(1)$。
        - 空间：顺序表预分配可能浪费，单链表动态有指针开销
      - 物理存储：
        - ==**顺序存储**==（顺序表）：地址连续，随机存取 $O(1)$，插入删除需移动元素 $O(n)$。
          - **静态分配**：数组大小编译期确定，容量不可变。
            ```cpp
            #include <stdio.h>
            #define MaxSize 100
            typedef struct {
                ElemType data[MaxSize];  // 静态数组
                int length;              // 当前表长
            } SqList;
            ```
            - 初始化：
              ```cpp
              void InitList(SqList &L) {
                  L.length = 0;
              }
              ```
            - 插入：检查是否满以及 $i$ 合法性，从末尾到 $i$ 依次后移，放入新元素，`length++`。
              ```cpp
              bool InsertList(SqList &L, int i, ElemType e) {
                  if (i < 1 || i > L.length + 1)  // i 非法
                      return false;
                  if (L.length >= MaxSize)        // 表满
                      return false;
                  for (int j = L.length; j >= i; j--)
                      L.data[j] = L.data[j - 1];  // 后移
                  L.data[i - 1] = e;               // 放入
                  L.length++;
                  return true;
              }
              ```
              - 时间复杂度：
                - **最好** $O(1)$：插入表尾（$i = n+1$），无需移动元素
                - **最坏** $O(n)$：插入表头（$i = 1$），所有 $n$ 个元素后移
                - **平均** $O(n)$：设 $p_i$ 为插入到第 $i$ 个位置的等概率，$p_i = \frac{1}{n+1}$，需移动 $n-i+1$ 个元素，期望移动次数 $\displaystyle\sum_{i=1}^{n+1}\frac{1}{n+1}(n-i+1)=\frac{1}{n+1}\cdot\frac{n(n+1)}{2}=\frac{n}{2}$
            - 删除：检查是否空及 $i$ 合法性，取出 $i$ 位置值，$i+1$ 到末尾依次前移，`length--`。
              ```cpp
              bool DeleteList(SqList &L, int i, ElemType &e) {
                  if (i < 1 || i > L.length)       // i 非法
                      return false;
                  e = L.data[i - 1];               // 取值
                  for (int j = i; j < L.length; j++)
                      L.data[j - 1] = L.data[j];   // 前移
                  L.length--;
                  return true;
              }
              ```
              - 时间复杂度：
                - **最好** $O(1)$：删除表尾（$i = n$），无需移动元素
                - **最坏** $O(n)$：删除表头（$i = 1$），所有 $n-1$ 个元素前移
                - **平均** $O(n)$：等概率 $p_i = \frac{1}{n}$，期望移动次数 $\displaystyle\sum_{i=1}^{n}\frac{1}{n}(n-i)=\frac{1}{n}\cdot\frac{n(n-1)}{2}=\frac{n-1}{2}$
            - 按位查找：随机存取，直接通过下标访问。
              ```cpp
              bool GetElem(SqList L, int i, ElemType &e) {
                  if (i < 1 || i > L.length)       // i 非法
                      return false;
                  e = L.data[i - 1];               // 下标 = i - 1
                  return true;
              }
              ```
              - 时间复杂度：$O(1)$
            - 按值查找：遍历比较，返回第一个匹配位置（0 表示未找到）。
              ```cpp
              int LocateElem(SqList L, ElemType e) {
                  for (int i = 0; i < L.length; i++)
                      if (L.data[i] == e)
                          return i + 1;            // 返回位序(从1开始)
                  return 0;                         // 未找到
              }
              ```
              - 时间复杂度：
                - **最好** $O(1)$：第一个元素即命中
                - **最坏** $O(n)$：未找到或最后一个
                - **平均** $O(n)$：设等概率 $p_i = \frac{1}{n}$（查找各位置及未找到共 $n+1$ 种结果），期望比较次数 $\displaystyle\sum_{i=1}^{n}\frac{1}{n}\cdot i + \frac{1}{n}\cdot n = \frac{n+1}{2}+1 = \frac{n+3}{2}$（若只计成功查找则为 $\frac{n+1}{2}$）
            - 求表长：
              ```cpp
              int ListLength(SqList L) {
                  return L.length;      // 直接返回 length
              }
              ```
              - 时间复杂度：$O(1)$
            - 判空：
              ```cpp
              bool Empty(SqList L) {
                  return L.length == 0;
              }
              ```
              - 时间复杂度：$O(1)$
            - 打印表：
              ```cpp
              void PrintList(SqList L) {
                  for (int i = 0; i < L.length; i++)
                      printf("%d ", L.data[i]);
                  printf("\n");
              }
              ```
              - 时间复杂度：$O(n)$
            - 置空（逻辑清空，不释放空间）：
              ```cpp
              void ClearList(SqList &L) {
                  L.length = 0;
              }
              ```
              - 时间复杂度：$O(1)$
            - 销毁（静态分配无动态空间，无需 `free`）：
              ```cpp
              void DestroyList(SqList &L) {
                  // 静态数组由系统回收，无需手动释放
                  L.length = 0;
              }
              ```
              - 时间复杂度：$O(1)$
            - 优点：代码简单，无需内存分配
            - 缺点：MaxSize 需预估，开太大浪费空间，开太小不够用
          - **动态分配**：运行时分配空间，容量可扩展。
            ```cpp
            #include <stdio.h>
            #include <stdlib.h>
            #define InitSize 100
            typedef struct {
                ElemType *data;   // 指向动态分配数组的指针
                int MaxSize;      // 最大容量
                int length;       // 当前表长
            } SeqList;
            ```
            - 初始化：
              ```cpp
              void InitList(SeqList &L) {
                  L.data = (ElemType*)malloc(InitSize * sizeof(ElemType));
                  L.MaxSize = InitSize;
                  L.length = 0;
              }
              ```
            - 扩容：表满时用 `realloc` 或重新 `malloc` 一块更大的空间，数据拷贝过去，释放旧空间，更新 `MaxSize`（通常扩为原来的 $2$ 倍）。
              ```cpp
              void IncreaseSize(SeqList &L, int len) {
                  ElemType *p = L.data;
                  L.data = (ElemType*)malloc((L.MaxSize + len) * sizeof(ElemType));
                  for (int i = 0; i < L.length; i++)
                      L.data[i] = p[i];       // 拷贝旧数据
                  L.MaxSize += len;            // 更新最大容量
                  free(p);                     // 释放旧空间
              }
              ```
            - 插入删除操作逻辑与静态分配相同，多了扩容判断
            - 销毁（动态分配需释放堆空间）：
              ```cpp
              void DestroyList(SeqList &L) {
                  free(L.data);         // 释放堆区数组
                  L.data = NULL;        // 指针置空，防止野指针
                  L.MaxSize = 0;
                  L.length = 0;
              }
              ```
              - 时间复杂度：$O(1)$
            - 求表长、判空、打印、置空与静态分配相同（`ListLength` 返回 `L.length`、`Empty` 判断 `length == 0` 等）
            - 优点：容量可按需扩展，避免预判空间
            - 缺点：`malloc`/`realloc` 有时间开销，可能需移动大块数据
        - ==**链式存储**==（链表）：结点 $=$ 数据域 $+$ 指针域，不要求连续空间，插入删除 $O(1)$（已知位置），查找需遍历 $O(n)$。分为单链表、双链表、循环链表、静态链表。
          - **单链表**：
            - **单链表结点定义**：
              ```cpp
              typedef struct LNode {
                  ElemType data;          // 数据域
                  struct LNode *next;     // 指针域
              } LNode, *LinkList;
              ```
            - **头结点**：不存储数据（或存长度），统一空表与非空表操作，方便在表头插入删除。不带头结点则需特殊处理。
            - 初始化：
              - 不带头结点：`L = NULL`（空表）。
              - 带头结点：
                ```cpp
                bool InitList(LinkList &L) {
                    L = (LNode*)malloc(sizeof(LNode));
                    if (L == NULL) return false;   // 分配失败
                    L->next = NULL;
                    return true;
                }
                ```
            - 建表（带头结点）：
              - **头插法**：每次新结点插入到表头（头结点之后），读入顺序与链表顺序**相反**，$O(n)$。
                ```cpp
                LinkList List_HeadInsert(LinkList &L) {
                    L = (LNode*)malloc(sizeof(LNode));
                    L->next = NULL;
                    LNode *s; ElemType x;
                    while (/* 读取x */) {
                        s = (LNode*)malloc(sizeof(LNode));
                        s->data = x;
                        s->next = L->next;
                        L->next = s;
                    }
                    return L;
                }
                ```
              - **尾插法**：每次新结点插入到表尾，需尾指针 `r`，读入顺序与链表顺序**相同**，$O(n)$。
                ```cpp
                LinkList List_TailInsert(LinkList &L) {
                    L = (LNode*)malloc(sizeof(LNode));
                    LNode *s, *r = L;    // r 指向尾结点
                    ElemType x;
                    while (/* 读取x */) {
                        s = (LNode*)malloc(sizeof(LNode));
                        s->data = x;
                        r->next = s;
                        r = s;           // r 指向新的尾结点
                    }
                    r->next = NULL;
                    return L;
                }
                ```
            - 插入（带头结点，在第 $i$ 个位置插 $e$）：用 `GetElem` 找到第 $i-1$ 个结点 $p$，再调用 `InsertNextNode` 后插。
              ```cpp
              bool InsertList(LinkList &L, int i, ElemType e) {
                  if (i < 1) return false;
                  LNode *p = GetElem(L, i - 1);      // 找第 i-1 个结点
                  if (p == NULL) return false;
                  return InsertNextNode(p, e);        // 后插
              }
              ```
              - 时间复杂度：
                - **最好** $O(1)$：插入表头（$i = 1$），仅需一次 `p = L` 即找到前驱
                - **最坏** $O(n)$：插入表尾（$i = n+1$），需遍历 $n$ 个结点找到第 $n$ 个结点
                - **平均** $O(n)$：等概率 $p_i = \frac{1}{n+1}$，查找前驱需比较 $i-1$ 次，期望 $\displaystyle\sum_{i=1}^{n+1}\frac{1}{n+1}(i-1)=\frac{1}{n+1}\cdot\frac{n(n+1)}{2}=\frac{n}{2}$
            - 插入（不带头结点）：$i=1$ 时需特殊处理，修改头指针 `L` 本身；$i>1$ 时找到第 $i-1$ 个结点后调用 `InsertNextNode`。
              ```cpp
              bool InsertList(LinkList &L, int i, ElemType e) {
                  if (i < 1) return false;
                  if (i == 1) {                        // 插入表头，特殊处理
                      LNode *s = (LNode*)malloc(sizeof(LNode));
                      s->data = e;
                      s->next = L;
                      L = s;
                      return true;
                  }
                  LNode *p = L;
                  int j = 1;                           // 从第1个结点开始
                  while (p != NULL && j < i - 1) {     // 找第 i-1 个结点
                      p = p->next;
                      j++;
                  }
                  if (p == NULL) return false;
                  return InsertNextNode(p, e);         // 后插
              }
              ```
              - **带头结点 vs 不带头结点**：带头结点统一了所有位置的插入逻辑，无需对 $i=1$ 特殊处理，代码更简洁。
              - **InsertNextNode(&p, e)**：在已知结点 `*p` 之后插入元素 $e$，$O(1)$。
                ```cpp
                bool InsertNextNode(LNode *p, ElemType e) {
                    if (p == NULL) return false;
                    LNode *s = (LNode*)malloc(sizeof(LNode));
                    if (s == NULL) return false;      // 分配失败
                    s->data = e;
                    s->next = p->next;
                    p->next = s;
                    return true;
                }
                ```
              - **InsertPriorNode(&p, e)**：在已知结点 `*p` 之前插入元素 $e$。由于单链表无法直接找到前驱，先执行后插，再交换 `p` 与新结点的 `data`，同样 $O(1)$。
                ```cpp
                bool InsertPriorNode(LNode *p, ElemType e) {
                    if (p == NULL) return false;
                    LNode *s = (LNode*)malloc(sizeof(LNode));
                    if (s == NULL) return false;
                    s->next = p->next;
                    p->next = s;                  // 后插
                    s->data = p->data;            // 交换数据
                    p->data = e;
                    return true;
                }
                ```
            - 删除（带头结点，删除第 $i$ 个位置，用 `e` 返回）：用 `GetElem` 找第 $i-1$ 个结点 $p$，再删除其后继。
              ```cpp
              bool DeleteList(LinkList &L, int i, ElemType &e) {
                  if (i < 1) return false;
                  LNode *p = GetElem(L, i - 1);      // 找第 i-1 个结点
                  if (p == NULL || p->next == NULL) return false;
                  LNode *q = p->next;                // q 指向被删结点
                  e = q->data;
                  p->next = q->next;
                  free(q);
                  return true;
              }
              ```
              - 时间复杂度：
                - **最好** $O(1)$：删除表头（$i = 1$），`p = L` 即找到前驱，无需遍历
                - **最坏** $O(n)$：删除表尾（$i = n$），需遍历 $n$ 个结点找到第 $n-1$ 个结点
                - **平均** $O(n)$：等概率 $p_i = \frac{1}{n}$，查找前驱需比较 $i-1$ 次，期望 $\displaystyle\sum_{i=1}^{n}\frac{1}{n}(i-1)=\frac{1}{n}\cdot\frac{n(n-1)}{2}=\frac{n-1}{2}$
            - **DeleteNode(&p, &e)**：删除指定结点 `*p`，用 `e` 返回被删值。将其后继数据复制到自身，再删后继，$O(1)$。
              ```cpp
              bool DeleteNode(LNode *p, ElemType &e) {
                  if (p == NULL || p->next == NULL) return false;  // 尾结点无法用此法
                  LNode *q = p->next;        // q 是后继
                  e = p->data;               // 返回 p 的值
                  p->data = q->data;         // 后继数据复制到 p
                  p->next = q->next;         // 跳过 q
                  free(q);
                  return true;
              }
              ```
              - 注意：若 `p` 是尾结点（`p->next == NULL`），则无法用此法，需从头遍历找前驱。
            - 查找：
              - 按位查找：
                ```cpp
                LNode* GetElem(LinkList L, int i) {
                    if (i < 0) return NULL;
                    LNode *p = L;
                    int j = 0;
                    while (p != NULL && j < i) {
                        p = p->next;
                        j++;
                    }
                    return p;    // 返回第 i 个结点指针，i=0 返回头结点
                }
                ```
                - 时间复杂度：$O(n)$
              - 按值查找：
                ```cpp
                LNode* LocateElem(LinkList L, ElemType e) {
                    LNode *p = L->next;              // 跳过头结点
                    while (p != NULL && p->data != e)
                        p = p->next;
                    return p;    // 找到返回结点指针，否则返回 NULL
                }
                ```
                - 时间复杂度：$O(n)$
            - 求表长（带头结点）：遍历计数，$O(n)$。
              ```cpp
              int ListLength(LinkList L) {
                  int len = 0;
                  LNode *p = L->next;
                  while (p != NULL) {
                      len++;
                      p = p->next;
                  }
                  return len;
              }
              ```
            - 判空（带头结点）：`L->next == NULL`，$O(1)$。
            - 逆置（原地翻转）：逐个头插法思想，$O(n)$。
              ```cpp
              void ReverseList(LinkList &L) {
                  LNode *p = L->next, *q;
                  L->next = NULL;
                  while (p != NULL) {
                      q = p->next;       // 暂存后继
                      p->next = L->next; // 头插
                      L->next = p;
                      p = q;
                  }
              }
              ```
            - 优缺点：
              - 优点：不需要连续空间，插入删除 $O(1)$（已知位置），动态分配不浪费
              - 缺点：查找需遍历 $O(n)$，指针域额外占用空间
          - **双链表**：每个结点有两个指针 `prior` 和 `next`，可双向遍历，但指针开销更大。
            - 结点定义：
              ```cpp
              typedef struct DNode {
                  ElemType data;
                  struct DNode *prior, *next;
              } DNode, *DLinkList;
              ```
            - 初始化（带头结点）：
              ```cpp
              bool InitDLinkList(DLinkList &L) {
                  L = (DNode*)malloc(sizeof(DNode));
                  if (L == NULL) return false;
                  L->prior = NULL;
                  L->next = NULL;
                  return true;
              }
              ```
            - 判空：
              ```cpp
              bool Empty(DLinkList L) {
                  return L->next == NULL;
              }
              ```
              - 时间复杂度：$O(1)$
            - 销毁（释放所有结点，包括头结点）：
              ```cpp
              void DestroyList(DLinkList &L) {
                  DNode *p = L, *q;
                  while (p != NULL) {
                      q = p->next;
                      free(p);
                      p = q;
                  }
                  L = NULL;
              }
              ```
              - 时间复杂度：$O(n)$
            - 插入（在 `*p` 之后插入 `*s`）：修改 4 根指针，注意顺序。
              ```cpp
              bool InsertNextDNode(DNode *p, DNode *s) {
                  if (p == NULL || s == NULL) return false;
                  s->next = p->next;        // ① s 后继
                  if (p->next != NULL)
                      p->next->prior = s;   // ② 原后继的前驱
                  s->prior = p;             // ③ s 前驱
                  p->next = s;              // ④ p 后继
                  return true;
              }
              ```
              - 时间复杂度：$O(1)$
            - 删除（删除 `*p` 的后继结点 `*q`）：修改 2 根指针。
              ```cpp
              bool DeleteNextDNode(DNode *p, ElemType &e) {
                  if (p == NULL || p->next == NULL) return false;
                  DNode *q = p->next;        // q 是被删结点
                  e = q->data;
                  p->next = q->next;         // 跳过 q
                  if (q->next != NULL)
                      q->next->prior = p;    // q 后继的前驱
                  free(q);
                  return true;
              }
              ```
              - 时间复杂度：$O(1)$
            - 遍历（从表头到尾）：
              ```cpp
              void Traverse(DLinkList L) {
                  DNode *p = L->next;
                  while (p != NULL) {
                      // 访问 p->data
                      p = p->next;
                  }
              }
              ```
              - 时间复杂度：$O(n)$
            - 双链表优点：可双向遍历，找前驱 $O(1)$，删除指定结点无需复制数据
            - 双链表缺点：每个结点多一个指针，存储密度更低
          - **循环链表**：表中最后一个结点的指针域指向头结点，整个链表形成一个环。
            - **循环单链表**：
              - 结点定义同单链表，区别在于表尾 `next` 指向头结点。
              - 初始化（带头结点）：
                ```cpp
                bool InitCLinkList(LinkList &L) {
                    L = (LNode*)malloc(sizeof(LNode));
                    if (L == NULL) return false;
                    L->next = L;       // 头结点 next 指向自身
                    return true;
                }
                ```
              - 判空：
                ```cpp
                bool Empty(LinkList L) {
                    return L->next == L;
                }
                ```
                - 时间复杂度：$O(1)$
              - 判表尾：当前结点 `p->next == L` 时为表尾。
              - 遍历：
                ```cpp
                void Traverse(LinkList L) {
                    LNode *p = L->next;
                    while (p != L) {     // p != L 作为结束条件
                        // 访问 p->data
                        p = p->next;
                    }
                }
                ```
                - 时间复杂度：$O(n)$
              - 循环单链表优点：从任意结点出发都可遍历全表，合并两个表只需修改两个尾结点指针 $O(1)$。
              - 循环单链表缺点：无 `NULL` 标记，遍历时需注意循环结束条件，否则会死循环。
            - **循环双链表**：
              - 结点定义同双链表，区别在于头结点的 `prior` 指向尾结点，尾结点的 `next` 指向头结点。
              - 初始化（带头结点）：
                ```cpp
                bool InitCDLinkList(DLinkList &L) {
                    L = (DNode*)malloc(sizeof(DNode));
                    if (L == NULL) return false;
                    L->prior = L;       // 头结点的 prior 指向自身
                    L->next = L;        // 头结点的 next 指向自身
                    return true;
                }
                ```
              - 判空：
                ```cpp
                bool Empty(DLinkList L) {
                    return L->next == L;
                }
                ```
                - 时间复杂度：$O(1)$
              - 判表尾（`*p` 是否为最后一个结点）：
                ```cpp
                bool isTail(DLinkList L, DNode *p) {
                    return p->next == L;
                }
                ```
                - 时间复杂度：$O(1)$
              - 插入（在 `*p` 之后插入 `*s`，无需判断 `p->next` 是否为 `NULL`）：
                ```cpp
                bool InsertNextDNode(DNode *p, DNode *s) {
                    if (p == NULL || s == NULL) return false;
                    s->next = p->next;
                    p->next->prior = s;   // 必有后继（至少是头结点）
                    s->prior = p;
                    p->next = s;
                    return true;
                }
                ```
                - 时间复杂度：$O(1)$
              - 删除（删除 `*p` 的后继结点，无需判断后继是否为 `NULL`）：
                ```cpp
                bool DeleteNextDNode(DNode *p, ElemType &e) {
                    if (p == NULL || p->next == p) return false;
                    DNode *q = p->next;
                    e = q->data;
                    p->next = q->next;
                    q->next->prior = p;
                    free(q);
                    return true;
                }
                ```
                - 时间复杂度：$O(1)$
              - 遍历：
                ```cpp
                void Traverse(DLinkList L) {
                    DNode *p = L->next;
                    while (p != L) {     // p != L 作为结束条件
                        // 访问 p->data
                        p = p->next;
                    }
                }
                ```
                - 时间复杂度：$O(n)$
              - 循环双链表优点：插入删除代码统一（无需判 `NULL`），双向 + 循环更灵活。
              - 循环双链表缺点：指针开销更大（两个指针域），存储密度较低。
          - **静态链表**：用数组描述链式结构，每个结点包含数据域和游标（`cur`，存下一结点在数组中的下标），插入删除与单链表一致，但无需动态分配。
            - 结点定义：
              ```cpp
              #define MaxSize 50
              typedef struct {
                  ElemType data;
                  int cur;    // 游标，指向下一结点在数组中的下标
              } SLinkList[MaxSize];   // 等价于 struct Node a[MaxSize]
              ```
            - 空闲结点与头结点：数组中未被使用的结点组成空闲链表，`cur = -1` 表示表尾（也有教材用 `0` 表示空指针）。头结点下标为 `0`。
            - 初始化（把所有结点的 `cur` 连成空闲链表）：
              ```cpp
              void InitSLinkList(SLinkList a) {
                  for (int i = 0; i < MaxSize - 1; i++)
                      a[i].cur = i + 1;   // 每个结点指向下一个
                  a[MaxSize - 1].cur = -1; // 末尾为空
              }
              ```
            - 分配空闲结点：
              ```cpp
              int MallocNode(SLinkList a) {
                  int p = a[0].cur;        // 第一个空闲结点
                  if (p != -1)
                      a[0].cur = a[p].cur; // 头结点指向下一个空闲结点
                  return p;
              }
              ```
            - 释放结点（把结点 `p` 归还空闲链表）：
              ```cpp
              void FreeNode(SLinkList a, int p) {
                  a[p].cur = a[0].cur;     // 头插回空闲链表
                  a[0].cur = p;
              }
              ```
            - 按位置查找第 $i$ 个结点：
              ```cpp
              int GetElem(SLinkList a, int i) {
                  int p = a[0].cur;        // 从第一个数据结点开始
                  int j = 1;
                  while (p != -1 && j < i) {
                      p = a[p].cur;
                      j++;
                  }
                  return p;   // 返回结点下标，-1 表示不存在
              }
              ```
              - 时间复杂度：$O(n)$
            - 插入（在第 $i$ 个位置插入 `e`）：
              ```cpp
              bool InsertSList(SLinkList a, int i, ElemType e) {
                  int q = MallocNode(a);
                  if (q == -1) return false;   // 空间已满
                  a[q].data = e;
                  int p = 0;                   // 从头结点开始找前驱
                  int j = 0;
                  while (p != -1 && j < i - 1) {
                      p = a[p].cur;
                      j++;
                  }
                  if (p == -1) { FreeNode(a, q); return false; } // 位置非法
                  a[q].cur = a[p].cur;
                  a[p].cur = q;
                  return true;
              }
              ```
              - 时间复杂度：$O(n)$
            - 删除（删除第 $i$ 个结点，用 `e` 返回被删值）：
              ```cpp
              bool DeleteSList(SLinkList a, int i, ElemType &e) {
                  int p = 0;                 // 从头结点开始找前驱
                  int j = 0;
                  while (p != -1 && j < i - 1) {
                      p = a[p].cur;
                      j++;
                  }
                  if (p == -1 || a[p].cur == -1) return false;
                  int q = a[p].cur;          // q 是被删结点
                  e = a[q].data;
                  a[p].cur = a[q].cur;
                  FreeNode(a, q);
                  return true;
              }
              ```
              - 时间复杂度：$O(n)$
            - 静态链表优点：无需动态分配内存，结点位置固定，适合不支持指针的语言（如早期 BASIC、FORTRAN）。
            - 静态链表缺点：容量固定（`MaxSize`）不能扩展；游标代替指针，逻辑上仍是顺序存取，查找仍需 $O(n)$；不便于表长变化大的场景。
        - 顺序表 vs 链表对比：
          - 逻辑结构：两者都是线性结构，元素之间都是一对一的线性关系，逻辑上完全相同。
          - 存储结构：
            - 顺序表：顺序存储，逻辑上相邻的元素在物理地址上也相邻，占用连续存储空间，存储密度大（$=1$），支持随机存取 $O(1)$；空间预分配/动态分配，可能浪费或需扩容搬运。
            - 链表：链式存储，逻辑上相邻的元素在物理地址上不一定相邻，通过指针链接，占用非连续空间，存储密度低（有指针开销），仅支持顺序存取 $O(n)$；空间动态分配，按需申请。
          - 基本操作：
            - 初始化：顺序表设置 `length = 0`（动态分配需 `malloc`）；链表分配头结点（带头结点）或置 `NULL`（不带头结点）
            - 插入：顺序表后移元素 $O(n)$（平均 $\frac{n}{2}$）；链表改指针 $O(1)$（已知位置，找前驱仍需 $O(n)$）
            - 删除：顺序表前移元素 $O(n)$（平均 $\frac{n-1}{2}$）；链表改指针 $O(1)$（已知位置）
            - 按位查找：顺序表下标直接访问 $O(1)$；链表从头遍历 $O(n)$
            - 按值查找：两者都需遍历比较，$O(n)$
            - 求表长：顺序表返回 `length` $O(1)$；链表需遍历计数 $O(n)$（带头结点表）
            - 判空：顺序表判断 `length == 0` $O(1)$；链表判断 `L->next == NULL`（带头结点）或 `L == NULL`（不带头结点）$O(1)$
            - 销毁：顺序表置空即可（动态分配需 `free`）；链表逐结点 `free` $O(n)$
          - 适用场景：表长固定且查找多 → 顺序表；表长变化大且插入删除多 → 链表；频繁取第 $i$ 个 → 顺序表
    - 2 栈和队列
      - 栈
        - 逻辑结构（定义）：**后进先出（LIFO）** 的受限线性表，只允许在一端（栈顶 `top`）插入和删除，另一端为栈底（`bottom`）。$n=0$ 为空栈。
        - 基本操作（运算）：
          - **InitStack(&S)**：初始化空栈
          - **StackEmpty(S)**：判空，空栈返回真
          - **Push(&S, e)**：入栈，元素 $e$ 压入栈顶
          - **Pop(&S, &e)**：出栈，栈顶元素弹出并用 $e$ 返回
            - 出栈序列个数（卡特兰数）：$n$ 个不同元素依次入栈，可能的出栈序列共有 $\displaystyle\frac{1}{n+1}\binom{2n}{n}=\frac{(2n)!}{(n+1)!\cdot n!}$ 种
              - 例：$n=3$ 时有 $\frac{1}{4}\binom{6}{3}=5$ 种，合法出栈序列为 $123, 132, 213, 231, 321$；而 $312$ 非法（$3$ 出栈时 $2$ 必在其上）
          - **GetTop(S, &e)**：读栈顶，仅读取不弹出
          - **DestroyStack(&S)**：销毁栈
        - 存储结构：
          - 顺序栈（数组 + 栈顶指针）：
            - 结点定义：
              ```cpp
              #define MaxSize 50
              typedef struct {
                  ElemType data[MaxSize];
                  int top;            // 栈顶指针，指向栈顶元素
              } SqStack;
              ```
            - 初始化（`top = -1` 表示空栈）：
              ```cpp
              void InitStack(SqStack &S) {
                  S.top = -1;
              }
              ```
            - 判空：
              ```cpp
              bool StackEmpty(SqStack S) {
                  return S.top == -1;
              }
              ```
              - 时间复杂度：$O(1)$
            - 入栈（先判栈满，`top` 加一后赋值）：
              ```cpp
              bool Push(SqStack &S, ElemType e) {
                  if (S.top == MaxSize - 1)   // 栈满（上溢）
                      return false;
                  S.data[++S.top] = e;
                  return true;
              }
              ```
              - 时间复杂度：$O(1)$
            - 出栈（先判栈空，取值后 `top` 减一）：
              ```cpp
              bool Pop(SqStack &S, ElemType &e) {
                  if (S.top == -1)            // 栈空（下溢）
                      return false;
                  e = S.data[S.top--];
                  return true;
              }
              ```
              - 时间复杂度：$O(1)$
            - 读栈顶：
              ```cpp
              bool GetTop(SqStack S, ElemType &e) {
                  if (S.top == -1) return false;
                  e = S.data[S.top];
                  return true;
              }
              ```
              - 时间复杂度：$O(1)$
            - 缺点：容量固定可能溢出；可用"共享栈"让两个栈共用一个数组，各自从两端向中间生长
          - 链栈（单链表实现，头插头删，不带头结点）：
            - 结点定义：
              ```cpp
              typedef struct SNode {
                  ElemType data;
                  struct SNode *next;
              } SNode, *LiStack;
              ```
            - 初始化（空栈 `S = NULL`）：
              ```cpp
              void InitStack(LiStack &S) {
                  S = NULL;
              }
              ```
            - 判空：
              ```cpp
              bool StackEmpty(LiStack S) {
                  return S == NULL;
              }
              ```
              - 时间复杂度：$O(1)$
            - 入栈（头插法）：
              ```cpp
              bool Push(LiStack &S, ElemType e) {
                  SNode *p = (SNode*)malloc(sizeof(SNode));
                  if (p == NULL) return false;
                  p->data = e;
                  p->next = S;
                  S = p;              // 新结点成为栈顶
                  return true;
              }
              ```
              - 时间复杂度：$O(1)$
            - 出栈（头删法）：
              ```cpp
              bool Pop(LiStack &S, ElemType &e) {
                  if (S == NULL) return false;
                  SNode *p = S;
                  e = p->data;
                  S = S->next;
                  free(p);
                  return true;
              }
              ```
              - 时间复杂度：$O(1)$
            - 优点：不会栈满（除非内存耗尽），容量动态扩展
        - 应用：
          - 括号匹配：扫描表达式，遇左括号 `(` `[` `{` 入栈，遇右括号时栈顶应为其匹配的左括号，否则不匹配；扫描结束栈空则全部匹配。
            - 实现：
              ```cpp
              bool BracketMatch(char str[], int n) {
                  SqStack S;
                  InitStack(S);
                  for (int i = 0; i < n; i++) {
                      if (str[i] == '(' || str[i] == '[' || str[i] == '{')
                          Push(S, str[i]);        // 左括号入栈
                      else if (str[i] == ')' || str[i] == ']' || str[i] == '}') {
                          if (StackEmpty(S)) return false;    // 右括号多
                          char top;
                          Pop(S, top);
                          if (!(top == '(' && str[i] == ')' ||
                                top == '[' && str[i] == ']' ||
                                top == '{' && str[i] == '}'))
                              return false;       // 类型不匹配
                      }
                  }
                  return StackEmpty(S);            // 栈空则全匹配
              }
              ```
              - 时间复杂度：$O(n)$
          - 表达式求值（中缀转后缀 + 后缀求值）后缀先算输入流左边的，前缀先算输入流右边的：
            - 中缀转后缀（从左到右扫描，操作数直接输出；运算符入栈，遇右括号弹出至左括号；栈顶优先级高于或等于当前运算符时弹出）：
              ```cpp
              int Priority(char op) {     // 优先级
                  if (op == '+' || op == '-') return 1;
                  if (op == '*' || op == '/') return 2;
                  return 0;
              }
              void InfixToPostfix(char infix[], int n, char postfix[], int &k) {
                  SqStack S;
                  InitStack(S);
                  k = 0;
                  for (int i = 0; i < n; i++) {
                      char c = infix[i];
                      if (c >= '0' && c <= '9') {          // 操作数直接输出
                          postfix[k++] = c;
                      } else if (c == '(') {
                          Push(S, c);
                      } else if (c == ')') {
                          while (!StackEmpty(S) && S.data[S.top] != '(') {
                              Pop(S, postfix[k++]);        // 弹出直到左括号
                          }
                          char t; Pop(S, t);               // 弹出 '('
                      } else {                             // 运算符
                          while (!StackEmpty(S) && S.data[S.top] != '(' &&
                                 Priority(S.data[S.top]) >= Priority(c))
                              Pop(S, postfix[k++]);
                          Push(S, c);
                      }
                  }
                  while (!StackEmpty(S))                   // 剩余运算符出栈
                      Pop(S, postfix[k++]);
                  postfix[k] = '\0';
              }
              ```
            - 后缀表达式求值（从左到右扫描，操作数入栈，遇运算符弹出两个操作数计算后压回）：
              ```cpp
              int EvalPostfix(char postfix[]) {
                  SqStack S;
                  InitStack(S);
                  for (int i = 0; postfix[i] != '\0'; i++) {
                      char c = postfix[i];
                      if (c >= '0' && c <= '9') {
                          Push(S, c - '0');                // 数字入栈
                      } else {
                          int a, b;
                          Pop(S, b);                       // 先出栈的是右操作数
                          Pop(S, a);                       // 后出栈的是左操作数
                          int r;
                          if (c == '+') r = a + b;
                          else if (c == '-') r = a - b;
                          else if (c == '*') r = a * b;
                          else r = a / b;
                          Push(S, r);
                      }
                  }
                  int res;
                  Pop(S, res);
                  return res;
              }
              ```
              - 时间复杂度：$O(n)$
          - 其他应用：递归转非递归、函数调用与返回、进制转换
      - 队列
        - 逻辑结构（定义）：**先进先出（FIFO）**的受限线性表，只允许在队尾（`rear`）插入、队头（`front`）删除。$n=0$ 为空队列。
        - 基本操作（运算）：
          - **InitQueue(&Q)**：初始化空队列
          - **QueueEmpty(Q)**：判空，空队列返回真
          - **EnQueue(&Q, e)**：入队，元素 $e$ 插入队尾
          - **DeQueue(&Q, &e)**：出队，队头元素删除并用 $e$ 返回
          - **GetHead(Q, &e)**：读队头元素，不删除
        - 存储结构：
          - 循环队列（顺序存储，解决"假溢出"）：
            - 结点定义（牺牲一个存储单元区分队空与队满）：
              ```cpp
              #define MaxSize 50
              typedef struct {
                  ElemType data[MaxSize];
                  int front, rear;    // 队头、队尾指针
              } SqQueue;
              ```
            - 初始化（`front = rear = 0`）：
              ```cpp
              void InitQueue(SqQueue &Q) {
                  Q.front = Q.rear = 0;
              }
              ```
            - 判空：
              ```cpp
              bool QueueEmpty(SqQueue Q) {
                  return Q.front == Q.rear;
              }
              ```
              - 时间复杂度：$O(1)$
            - 队满判断：`(Q.rear + 1) % MaxSize == Q.front`
            - 入队：
              ```cpp
              bool EnQueue(SqQueue &Q, ElemType e) {
                  if ((Q.rear + 1) % MaxSize == Q.front)  // 队满
                      return false;
                  Q.data[Q.rear] = e;
                  Q.rear = (Q.rear + 1) % MaxSize;        // 队尾指针循环后移
                  return true;
              }
              ```
              - 时间复杂度：$O(1)$
            - 出队：
              ```cpp
              bool DeQueue(SqQueue &Q, ElemType &e) {
                  if (Q.front == Q.rear)                   // 队空
                      return false;
                  e = Q.data[Q.front];
                  Q.front = (Q.front + 1) % MaxSize;       // 队头指针循环后移
                  return true;
              }
              ```
              - 时间复杂度：$O(1)$
            - 读队头（仅读取，不删除）：
              ```cpp
              bool GetHead(SqQueue Q, ElemType &e) {
                  if (Q.front == Q.rear)       // 队空
                      return false;
                  e = Q.data[Q.front];         // 队头元素
                  return true;
              }
              ```
              - 时间复杂度：$O(1)$
            - 队列长度（队中元素个数）：$(Q.rear - Q.front + MaxSize) \% MaxSize$
              - 推导：设 $f=front$，$r=rear$，$M=MaxSize$，$r \in [0,M-1]$，每入队一个元素 $r$ 循环加一。
                - 无回绕（$r \ge f$）：元素个数 $= r - f$
                - 有回绕（$r < f$）：$r$ 先走到 $M-1$ 又回到 $0$，元素个数 $= r + M - f$
                - 统一公式：$(r - f + M) \% M$（当 $r \ge f$ 时等于 $r-f$；当 $r < f$ 时等于 $r+M-f$）
              - 例：$M=8$，入队 $3$ 个后 $f=0,r=3$，个数 $=3$；再出队 $2$ 个 $f=2,r=3$，个数 $=1$；再入队 $6$ 个 $r$ 回绕到 $1$（$3+6=9 \to 9\%8=1$），$f=2,r=1$，个数 $=(1-2+8)\%8=7$
          - 链队列（带头结点，`front` 指向头结点）：
            - 结点定义：
              ```cpp
              typedef struct LNode {
                  ElemType data;
                  struct LNode *next;
              } LNode;
              typedef struct {
                  LNode *front, *rear;    // 队头、队尾指针
              } LinkQueue;
              ```
            - 初始化：
              ```cpp
              void InitQueue(LinkQueue &Q) {
                  Q.front = Q.rear = (LNode*)malloc(sizeof(LNode));
                  Q.front->next = NULL;
              }
              ```
            - 判空：
              ```cpp
              bool QueueEmpty(LinkQueue Q) {
                  return Q.front == Q.rear;
              }
              ```
              - 时间复杂度：$O(1)$
            - 入队（尾插法）：
              ```cpp
              bool EnQueue(LinkQueue &Q, ElemType e) {
                  LNode *p = (LNode*)malloc(sizeof(LNode));
                  if (p == NULL) return false;
                  p->data = e;
                  p->next = NULL;
                  Q.rear->next = p;       // 新结点链到队尾
                  Q.rear = p;             // 更新队尾指针
                  return true;
              }
              ```
              - 时间复杂度：$O(1)$
            - 出队（头删法）：
              ```cpp
              bool DeQueue(LinkQueue &Q, ElemType &e) {
                  if (Q.front == Q.rear) return false;    // 队空
                  LNode *p = Q.front->next;
                  e = p->data;
                  Q.front->next = p->next;
                  if (Q.rear == p)         // 队列中只有一个结点
                      Q.rear = Q.front;    // 置队尾 = 头结点
                  free(p);
                  return true;
              }
              ```
              - 时间复杂度：$O(1)$
        - 队列的应用：树的层次遍历、图的广度优先搜索（BFS）、操作系统进程调度（就绪队列）、打印机缓冲、消息队列
      - 树的层次遍历 图的广度优先遍历 队列
      - 函数调用 表达式求值 栈
      - 矩阵压缩
        - 压缩存储原理：多个值相同的元素只分配一个存储空间，零元素不分配空间，目的是节省存储空间。
        - 特殊矩阵：
          - 对称矩阵（$a_{ij} = a_{ji}$）：只存下三角（含主对角线），按行优先存入一维数组 $B[0..n(n+1)/2-1]$。
            - 下标映射（下三角区 $i \ge j$）：$a_{ij}$ 存入 $B[k]$，$k = \dfrac{i(i-1)}{2} + (j-1)$
            - 上三角区（$i < j$）：$k = \dfrac{j(j-1)}{2} + (i-1)$（交换 $i,j$ 用下三角公式）
            - 例：$n=4$ 对称矩阵，$a_{32}$ 的下三角存储下标 $k = \frac{3\times2}{2} + 1 = 4$（从 0 开始）
          - 三角矩阵：只存上三角或下三角，另加一个常量存储对角线下/上方的相同元素。
            - 下三角矩阵（下三角 + 主对角线下方的常量 $c$）：共 $\dfrac{n(n+1)}{2}+1$ 个元素
              - 下三角区（$i \ge j$）：$k = \dfrac{i(i-1)}{2} + (j-1)$
              - 上三角区（$i < j$，即常量区）：$k = \dfrac{n(n+1)}{2}$
            - 上三角矩阵（上三角 + 主对角线上方的常量 $c$）：共 $\dfrac{n(n+1)}{2}+1$ 个元素
              - 上三角区（$i \le j$）：$k = \dfrac{(i-1)(2n-i+2)}{2} + (j-i)$
              - 下三角区（$i > j$，即常量区）：$k = \dfrac{n(n+1)}{2}$
          - 对角矩阵（带状矩阵）：非零元素集中在主对角线及其上下共 $d$ 条对角线内，只存带状区。
            - 三对角矩阵（$d=1$）：主对角线 + 上、下两条对角线，共 $3n-2$ 个非零元素
            - 三对角矩阵按行优先存入一维数组，下标映射（主对角线两侧）：
              - $|i-j| \le 1$ 时，$a_{ij}$ 存入 $B[k]$，$k = 2i + j - 3$
              - 已知 $k$ 反求行号：$i = \left\lfloor \dfrac{k+2}{3} \right\rfloor + 1$
        - 稀疏矩阵：非零元素很少（$\le 5\%$），只存非零元素的值、行号、列号。
          - 三元组表示法：
            ```cpp
            typedef struct {
                int row, col;   // 行号、列号（从 0 或 1 开始）
                ElemType value; // 非零元素值
            } Triple;
            typedef struct {
                Triple data[MaxSize]; // 三元组表
                int n, m, len;        // 行数、列数、非零元素个数
            } TSMatrix;
            ```
            - 优点：节省空间（$3 \times len$ 个单元 vs $n \times m$）
            - 缺点：访问元素需按行扫描三元组表，不能随机存取
          - 十字链表法：每个非零元素结点含 5 个域（行、列、值、行指针、列指针），行链表和列链表交叉成十字，便于插入删除。
      - 双端队列（Deque）
        - 逻辑结构（定义）：允许在**两端**插入和删除的线性表，是栈和队列的推广。
          - 输出受限的双端队列：两端都可入队，但只有一端（如左端）可出队
          - 输入受限的双端队列：两端都可出队，但只有一端（如左端）可入队
        - 与栈、队列的关系：栈（一端插入一端删除）和队列（一端插入另一端删除）都是双端队列的**特例**
        - 基本操作（运算）：
          - **InitDeque(&D)**：初始化
          - **DequeEmpty(D)**：判空
          - **PushFront(&D, e) / PushBack(&D, e)**：左端/右端入队
          - **PopFront(&D, &e) / PopBack(&D, &e)**：左端/右端出队
        - 存储结构（基于循环数组实现，双端循环队列）：
          - 结点定义（`front` 指向队头，`rear` 指向队尾后一个位置）：
            ```cpp
            #define MaxSize 50
            typedef struct {
                ElemType data[MaxSize];
                int front, rear;    // 队头、队尾指针
            } Deque;
            ```
          - 初始化（`front = rear = 0`）：
            ```cpp
            void InitDeque(Deque &D) {
                D.front = D.rear = 0;
            }
            ```
          - 判空：
            ```cpp
            bool DequeEmpty(Deque D) {
                return D.front == D.rear;
            }
            ```
            - 时间复杂度：$O(1)$
          - 队满判断：`(D.rear + 1) % MaxSize == D.front`（牺牲一个单元）
          - 左端入队（`front` 循环前移）：
            ```cpp
            bool PushFront(Deque &D, ElemType e) {
                if ((D.rear + 1) % MaxSize == D.front)  // 队满
                    return false;
                D.front = (D.front - 1 + MaxSize) % MaxSize; // front 前移
                D.data[D.front] = e;
                return true;
            }
            ```
            - 时间复杂度：$O(1)$
          - 右端入队（`rear` 循环后移）：
            ```cpp
            bool PushBack(Deque &D, ElemType e) {
                if ((D.rear + 1) % MaxSize == D.front)  // 队满
                    return false;
                D.data[D.rear] = e;
                D.rear = (D.rear + 1) % MaxSize;        // rear 后移
                return true;
            }
            ```
            - 时间复杂度：$O(1)$
          - 左端出队：
            ```cpp
            bool PopFront(Deque &D, ElemType &e) {
                if (D.front == D.rear)                  // 队空
                    return false;
                e = D.data[D.front];
                D.front = (D.front + 1) % MaxSize;
                return true;
            }
            ```
            - 时间复杂度：$O(1)$
          - 右端出队：
            ```cpp
            bool PopBack(Deque &D, ElemType &e) {
                if (D.front == D.rear)                  // 队空
                    return false;
                D.rear = (D.rear - 1 + MaxSize) % MaxSize; // rear 前移
                e = D.data[D.rear];
                return true;
            }
            ```
            - 时间复杂度：$O(1)$
        - 应用：滑动窗口最大值（单调双端队列）、Linux 内核任务队列等
    - 3 串
      - 逻辑结构（定义）：由零个或多个字符组成的**有限序列**，$S = 'a_1a_2\ldots a_n'$，$n$ 为串长，$n=0$ 为空串。串是特殊的线性表，元素是单个字符。
        - 子串与主串：串中任意个连续字符组成的子序列称为子串，包含子串的串称为主串
        - 位置：字符在串中的序号（从 1 开始）
        - 空格串与空串：空格串是含空格的串（串长 $>0$），空串不含任何字符（串长 $=0$）
        - 串相等：两个串长度相等且对应位置字符相同
      - 基本操作（运算）：
        - **StrAssign(&T, chars)**：赋值，把串 `chars` 赋给 `T`
        - **StrCopy(&T, S)**：复制，`T` 复制为 `S`
        - **StrEmpty(S)**：判空
        - **StrLength(S)**：求串长
        - **ClearString(&S)**：清空串
        - **DestroyString(&S)**：销毁串（堆分配时释放 `ch` 空间并置 `NULL`，静态分配则 `length = 0`）
        - **Concat(&T, S1, S2)**：串连接
        - **SubString(&Sub, S, pos, len)**：求子串，返回 `S` 中第 `pos` 个字符起长度为 `len` 的子串
        - **Index(S, T)**：定位，求子串 `T` 在主串 `S` 中首次出现的位置（无则返回 0）
        - **Replace(&S, T, V)**：替换子串
        - **StrCompare(S, T)**：比较大小（按字典序）
      - 存储结构：
        - 定长顺序存储（静态数组，长度可能截断）：
          ```cpp
          #define MaxLen 255
          typedef struct {
              char ch[MaxLen + 1];   // 0 号单元存串长（或不用）
              int length;            // 串长
          } SString;
          ```
          - 求串长：
            ```cpp
            int StrLength(SString S) {
                return S.length;
            }
            ```
            - 时间复杂度：$O(1)$
          - 求子串（返回 `S` 中第 `pos` 个字符起长度为 `len` 的子串）：
            ```cpp
            bool SubString(SString &Sub, SString S, int pos, int len) {
                if (pos < 1 || pos > S.length || len < 0 || pos + len - 1 > S.length)
                    return false;              // 参数非法
                for (int i = 0; i < len; i++)
                    Sub.ch[i] = S.ch[pos - 1 + i];
                Sub.length = len;
                return true;
            }
            ```
            - 时间复杂度：$O(len)$
          - 串比较（按字典序）：
            ```cpp
            int StrCompare(SString S, SString T) {
                for (int i = 0; i < S.length && i < T.length; i++)
                    if (S.ch[i] != T.ch[i])
                        return S.ch[i] - T.ch[i];   // 第一个不同字符决定大小
                return S.length - T.length;         // 前缀相同则长度决定
            }
            ```
            - 时间复杂度：$O(n)$
          - 串连接（`Concat(&T, S1, S2)`，结果存入 `T`，超长截断）：
            ```cpp
            bool Concat(SString &T, SString S1, SString S2) {
                int len = S1.length + S2.length;
                if (len > MaxLen) return false;     // 超出容量
                for (int i = 0; i < S1.length; i++)
                    T.ch[i] = S1.ch[i];
                for (int i = 0; i < S2.length; i++)
                    T.ch[S1.length + i] = S2.ch[i];
                T.length = len;
                return true;
            }
            ```
            - 时间复杂度：$O(n)$
          - 定位（`Index(S, T)`，朴素匹配）：找子串 `T` 在主串 `S` 中首次出现的位置。
            ```cpp
            int Index(SString S, SString T) {
                int i = 1, j = 1;
                while (i <= S.length && j <= T.length) {
                    if (S.ch[i - 1] == T.ch[j - 1]) { ++i; ++j; }
                    else { i = i - j + 2; j = 1; }   // 主串回溯，模式串从头
                }
                if (j > T.length) return i - T.length; // 返回起始位置
                return 0;
            }
            ```
            - 时间复杂度：$O(nm)$（最坏）
          - 清空串：
            ```cpp
            void ClearString(SString &S) {
                S.length = 0;
            }
            ```
            - 时间复杂度：$O(1)$
          - 销毁串（静态数组由系统回收，逻辑清空即可）：
            ```cpp
            void DestroyString(SString &S) {
                S.length = 0;
            }
            ```
            - 时间复杂度：$O(1)$
          - 优点：随机存取单个字符 $O(1)$，空间紧凑
          - 缺点：长度固定，超过 `MaxLen` 会被截断（可能非法截断）
        - 堆分配存储（动态数组，按需分配）：
          ```cpp
          typedef struct {
              char *ch;              // 按串长分配存储区
              int length;            // 串长
          } HString;
          ```
          - 初始化（分配空间）：
            ```cpp
            void InitString(HString &S) {
                S.ch = NULL;
                S.length = 0;
            }
            ```
            - 时间复杂度：$O(1)$
          - 赋值（`StrAssign`）：
            ```cpp
            void StrAssign(HString &S, const char *chars) {
                if (S.ch) free(S.ch);              // 释放旧空间
                int len = strlen(chars);
                S.ch = (char*)malloc((len + 1) * sizeof(char));
                strcpy(S.ch, chars);               // 复制（含 '\0'）
                S.length = len;
            }
            ```
            - 时间复杂度：$O(n)$
          - 求子串（需动态分配新空间）：
            ```cpp
            bool SubString(HString &Sub, HString S, int pos, int len) {
                if (pos < 1 || pos > S.length || len < 0 || pos + len - 1 > S.length)
                    return false;
                if (Sub.ch) free(Sub.ch);
                Sub.ch = (char*)malloc((len + 1) * sizeof(char));
                for (int i = 0; i < len; i++)
                    Sub.ch[i] = S.ch[pos - 1 + i];
                Sub.ch[len] = '\0';
                Sub.length = len;
                return true;
            }
            ```
            - 时间复杂度：$O(len)$
          - 串连接（动态分配，无截断问题）：
            ```cpp
            bool Concat(HString &T, HString S1, HString S2) {
                if (T.ch) free(T.ch);
                T.ch = (char*)malloc((S1.length + S2.length + 1) * sizeof(char));
                for (int i = 0; i < S1.length; i++)
                    T.ch[i] = S1.ch[i];
                for (int i = 0; i < S2.length; i++)
                    T.ch[S1.length + i] = S2.ch[i];
                T.ch[S1.length + S2.length] = '\0';
                T.length = S1.length + S2.length;
                return true;
            }
            ```
            - 时间复杂度：$O(n)$
          - 销毁串（释放堆空间并置空）：
            ```cpp
            void DestroyString(HString &S) {
                free(S.ch);                // 释放堆区空间
                S.ch = NULL;               // 防止野指针
                S.length = 0;
            }
            ```
            - 时间复杂度：$O(1)$
          - 优点：长度可动态变化，无截断问题
          - 缺点：需管理堆空间，操作有 `malloc`/`free` 开销
        - 块链存储（链式，一个结点存多个字符）：
          - 结点含 `data`（如 4 个字符）和 `next` 指针，末尾不足用 `#` 填充
          - 结点定义：
            ```cpp
            #define NodeSize 4            // 每个结点存 4 个字符
            typedef struct SNode {
                char data[NodeSize];      // 字符块
                struct SNode *next;       // 指向下一结点
            } SNode, *String;
            ```
          - 优点：长度可变，插入删除方便
          - 缺点：存储密度低（指针开销），单个字符随机存取 $O(n)$
      - 模式匹配：
        - 朴素模式匹配（BF 算法）：主串从第 1 个位置起逐位与模式串比较，失配则主串指针回溯到下一位置。
          - 最好 $O(m)$（首字符即不匹配）、最坏 $O(nm)$（每次比较到最后一个字符才失败）
        - KMP 算法：主串指针**不回溯**，利用 `next` 数组让模式串右移。
          - `next` 数组**只依赖模式串本身，与主串无关**，因此可以在匹配之前独立求出（预处理阶段）。
            - 完整流程：① 预处理：`get_next(T, next)` 求 next 数组 $O(m)$，只依赖模式串，可提前算好 → ② 匹配：`Index_KMP` 扫描主串 $O(n)$，过程中直接查表，不再重复计算
            - 对比朴素匹配：每次失配主串都要回溯、模式串从头再来，最坏 $O(nm)$；KMP 把"模式串如何跳"提前算好存表，匹配时查表，主串指针不回溯
          - `next[j]`：模式串第 $j$ 个字符失配时，模式串应跳到第 `next[j]` 个位置继续比较
            - $next[1] = 0$，$next[j]$ 为 $p_1\ldots p_{j-1}$ 中相等前后缀的最大长度 $+1$
            - 例：`ababaa` 的 next 为 $0,1,1,2,3,4$
          - 求 next 数组：
            ```cpp
            void get_next(SString T, int next[]) {
                int i = 1, j = 0;
                next[1] = 0;
                while (i < T.length) {
                    if (j == 0 || T.ch[i] == T.ch[j]) {
                        ++i; ++j;
                        next[i] = j;
                    } else {
                        j = next[j];
                    }
                }
            }
            ```
          - KMP 匹配过程：
            ```cpp
            int Index_KMP(SString S, SString T, int next[]) {
                int i = 1, j = 1;
                while (i <= S.length && j <= T.length) {
                    if (j == 0 || S.ch[i] == T.ch[j]) { ++i; ++j; }
                    else j = next[j];     // 主串 i 不回溯，只移动模式串
                }
                if (j > T.length) return i - T.length; // 匹配成功
                return 0;
            }
            ```
          - 时间复杂度：求 next $O(m)$，匹配 $O(n)$，总 $O(n+m)$
    - 4 数与二叉树
      - 树的基本概念
        - 逻辑结构（定义）：$n$（$n \ge 0$）个结点的**有限集合**，有且仅有一个根结点，其余结点划分为 $m$ 个互不相交的子树（一对多，有唯一前驱、多个后继）。
          - 度：结点拥有的子树个数；树的度为各结点度的最大值
          - 叶结点（终端结点）：度为 0 的结点；分支结点（非终端结点）：度 $>0$
          - 结点关系：双亲（父）、孩子（子）、兄弟、祖先、子孙、堂兄弟
          - 结点的层次：从根开始定义，根为第 1 层，根的孩子为第 2 层，依此类推（个别教材从 0 开始）
          - 结点的深度：从根结点**自顶向下**逐层累加，根结点深度为 1；即从根到该结点所经路径上的结点总数
          - 结点的高度：从叶结点**自底向上**逐层累加，叶结点高度为 1；即从该结点到其最远叶结点的最长路径上的结点总数
          - 树的深度（高度）：树中所有结点深度的最大值，也等于根结点的高度
            - 关系：树的深度 $=$ 树的高度 $=$ 最大层次 $=$ 最深结点的深度 $=$ 根结点的高度
            - 例：根结点（第 1 层）深度 1、高度 3；第 3 层的叶结点深度 3、高度 1（取 3 层树为例）
          - 有序树 vs 无序树：孩子结点是否有次序
          - 森林：$m$（$m \ge 0$）棵互不相交的树的集合
        - 树的性质：
          - 结点数 $=$ 总度数 $+ 1$
          - 度为 $m$ 的树第 $i$ 层至多有 $m^{i-1}$ 个结点
          - 高度为 $h$ 的 $m$ 叉树至多有 $\dfrac{m^h - 1}{m - 1}$ 个结点
          - $n$ 个结点的 $m$ 叉树最小高度为 $\lceil \log_m(n(m-1)+1) \rceil$
      - 二叉树
        - 逻辑结构（定义）：每个结点至多有两棵子树，子树有左右之分（有序树）。
          - 满二叉树：每层都满，高度 $h$ 有 $2^h - 1$ 个结点
          - 完全二叉树：除最后一层外每层都满，最后一层结点从左到右连续排列
          - 二叉排序树、平衡二叉树（后面章节）
        - 性质：
          - 第 $i$ 层至多有 $2^{i-1}$ 个结点
          - 高度 $h$ 至多 $2^h - 1$ 个结点；$n$ 个结点二叉树最小高度 $\lceil \log_2(n+1) \rceil$
          - 叶结点数 $n_0 = n_2 + 1$（$n_2$ 为度为 2 的结点数）
          - 完全二叉树：编号为 $i$ 的结点，左孩子 $2i$，右孩子 $2i+1$，双亲 $\lfloor i/2 \rfloor$
        - 存储结构：
          - 顺序存储（数组，适合完全二叉树）：
            ```cpp
            #define MaxSize 100
            typedef struct {
                ElemType data[MaxSize];  // 从下标 1 开始存根
                int n;                   // 结点个数
            } SqBiTree;
            ```
            - 完全二叉树直接按下标映射；一般二叉树需补空结点，浪费空间
          - 链式存储（二叉链表）：
            ```cpp
            typedef struct BiTNode {
                ElemType data;
                struct BiTNode *lchild, *rchild;  // 左右孩子指针
            } BiTNode, *BiTree;
            ```
            - $n$ 个结点的二叉链表有 $n+1$ 个空链域（线索二叉树利用之）
        - 由遍历序列构造二叉树(前中，后中，层中)需要中来确定左右子树
        - 遍历：(一条线绕一圈，三次经过一个节点，对应三种遍历)
          - 先序遍历（根左右）：
            ```cpp
            void PreOrder(BiTree T) {
                if (T != NULL) {
                    visit(T);            // 访问根
                    PreOrder(T->lchild); // 遍历左子树
                    PreOrder(T->rchild); // 遍历右子树
                }
            }
            ```
          - 中序遍历（左根右）：
            ```cpp
            void InOrder(BiTree T) {
                if (T != NULL) {
                    InOrder(T->lchild);
                    visit(T);
                    InOrder(T->rchild);
                }
            }
            ```
          - 后序遍历（左右根）：
            ```cpp
            void PostOrder(BiTree T) {
                if (T != NULL) {
                    PostOrder(T->lchild);
                    PostOrder(T->rchild);
                    visit(T);
                }
            }
            ```
            - 三种遍历时间复杂度均为 $O(n)$；已知先序+中序（或后序+中序）可唯一确定二叉树，先序+后序不能唯一确定
          - 层次遍历（用队列）：
            ```cpp
            void LevelOrder(BiTree T) {
                LinkQueue Q;
                InitQueue(Q);
                if (T != NULL) EnQueue(Q, T);
                while (!QueueEmpty(Q)) {
                    BiTNode *p;
                    DeQueue(Q, p);
                    visit(p);
                    if (p->lchild != NULL) EnQueue(Q, p->lchild);
                    if (p->rchild != NULL) EnQueue(Q, p->rchild);
                }
            }
            ```
            - 时间复杂度 $O(n)$
        - 线索二叉树：利用 $n+1$ 个空链域存放前驱/后继线索。
          ```cpp
          typedef struct ThreadNode {
              ElemType data;
              struct ThreadNode *lchild, *rchild;
              int ltag, rtag;   // 0 表示孩子指针，1 表示线索
          } ThreadNode, *ThreadTree;
          ```
          - 中序线索化（递归）：
            ```cpp
            ThreadNode *pre = NULL;   // 全局变量，指向当前访问结点的前驱
            void InThread(ThreadTree &p) {
                if (p != NULL) {
                    InThread(p->lchild);        // 线索化左子树
                    if (p->lchild == NULL) {    // 左孩子为空
                        p->lchild = pre;        // 指向前驱线索
                        p->ltag = 1;
                    }
                    if (pre != NULL && pre->rchild == NULL) {
                        pre->rchild = p;        // 前驱的右孩子为空
                        pre->rtag = 1;          // 指向当前结点（后继线索）
                    }
                    pre = p;                    // 更新前驱
                    InThread(p->rchild);        // 线索化右子树
                }
            }
            void CreateInThread(ThreadTree T) {
                pre = NULL;
                if (T != NULL) {
                    InThread(T);
                    pre->rchild = NULL;         // 最后一个结点右孩子置空
                    pre->rtag = 1;
                }
            }
            ```
            - 时间复杂度：$O(n)$（每个结点访问一次）
            - 中序找后继：
              ```cpp
              ThreadNode *InOrderNext(ThreadNode *p) {
                  if (p->rtag == 1) return p->rchild;   // 右链是线索 → 直接是后继
                  p = p->rchild;                        // 否则：右子树最左下结点
                  while (p->ltag == 0) p = p->lchild;
                  return p;
              }
              ```
              - 时间复杂度：$O(1)$（最坏 $O(h)$）
            - 中序找前驱：
              ```cpp
              ThreadNode *InOrderPre(ThreadNode *p) {
                  if (p->ltag == 1) return p->lchild;   // 左链是线索 → 直接是前驱
                  p = p->lchild;                        // 否则：左子树最右下结点
                  while (p->rtag == 0) p = p->rchild;
                  return p;
              }
              ```
              - 时间复杂度：$O(1)$（最坏 $O(h)$）
            - 中序线索遍历（从头到尾，不递归不占栈）：
              ```cpp
              void InOrderTraverse(ThreadTree T) {
                  ThreadNode *p = T;
                  while (p->ltag == 0) p = p->lchild;   // 找中序第一个结点（最左下）
                  while (p != NULL) {
                      visit(p);
                      p = InOrderNext(p);               // 反复沿后继走
                  }
              }
              ```
              - 时间复杂度：$O(n)$，空间 $O(1)$
          - 先序线索化（递归）：
            ```cpp
            ThreadNode *pre = NULL;   // 全局变量，指向当前访问结点的前驱
            void PreThread(ThreadTree &p) {
                if (p != NULL) {
                    if (p->lchild == NULL) {    // 左孩子为空
                        p->lchild = pre;        // 指向前驱线索
                        p->ltag = 1;
                    }
                    if (pre != NULL && pre->rchild == NULL) {
                        pre->rchild = p;        // 前驱的右孩子为空
                        pre->rtag = 1;          // 指向当前结点（后继线索）
                    }
                    pre = p;                    // 更新前驱
                    if (p->ltag == 0)           // ★先序需要判断，防止线索干扰递归
                        PreThread(p->lchild);   // 左孩子非空才递归
                    if (p->rtag == 0)
                        PreThread(p->rchild);
                }
            }
            void CreatePreThread(ThreadTree T) {
                pre = NULL;
                if (T != NULL) {
                    PreThread(T);
                    pre->rchild = NULL;         // 最后一个结点右孩子置空
                    pre->rtag = 1;
                }
            }
            ```
            - 与中序的区别：先序**先访问根再递归**，且递归左子树前必须判断 `ltag == 0`（左链可能是刚建的线索，不能当作孩子递归，否则死循环）
            - 时间复杂度：$O(n)$（每个结点访问一次）
            - 先序找后继（先序后继很简单，可直接 $O(1)$）：
              ```cpp
              ThreadNode *PreOrderNext(ThreadNode *p) {
                  if (p->rtag == 1) return p->rchild;   // 右链是线索 → 直接是后继
                  if (p->ltag == 0) return p->lchild;   // 有左孩子 → 后继是左孩子
                  return p->rchild;                     // 无左孩子 → 后继是右孩子
              }
              ```
              - 时间复杂度：$O(1)$
            - 先序线索遍历（从根开始沿后继走即可）：
              ```cpp
              void PreOrderTraverse(ThreadTree T) {
                  for (ThreadNode *p = T; p != NULL; p = PreOrderNext(p))
                      visit(p);
              }
              ```
              - 时间复杂度：$O(n)$，空间 $O(1)$
            - 先序找前驱：较复杂。`ltag == 1` 时 `lchild` 是前驱；`ltag == 0` 时（有左孩子）**无法直接得到**，需借助父结点指针（三叉链表）：
              - 若自己是父的左孩子：前驱是父结点
              - 若自己是父的右孩子：前驱是父结点左子树的最右下结点（无左子树则前驱是父）
          - 后序线索化（递归）：
            ```cpp
            ThreadNode *pre = NULL;   // 全局变量，指向当前访问结点的前驱
            void PostThread(ThreadTree &p) {
                if (p != NULL) {
                    PostThread(p->lchild);      // 先递归左右子树（此时不会碰线索，
                    PostThread(p->rchild);      // 因为孩子还没被改成线索）
                    if (p->lchild == NULL) {    // 左孩子为空
                        p->lchild = pre;        // 指向前驱线索
                        p->ltag = 1;
                    }
                    if (pre != NULL && pre->rchild == NULL) {
                        pre->rchild = p;        // 前驱的右孩子为空
                        pre->rtag = 1;          // 指向当前结点（后继线索）
                    }
                    pre = p;                    // 更新前驱
                }
            }
            void CreatePostThread(ThreadTree T) {
                pre = NULL;
                if (T != NULL) {
                    PostThread(T);
                    pre->rchild = NULL;         // 最后一个结点右孩子置空
                    pre->rtag = 1;
                }
            }
            ```
            - 与中序的区别：后序**先递归完左右子树再访问根**，递归时孩子还没变成线索，所以无需判断 `ltag/rtag`
            - 注意：后序线索二叉树中，**找后继可能失败**（需借助父结点或三叉链表），因为结点的右链可能被占作线索
            - 时间复杂度：$O(n)$（每个结点访问一次）
            - 后序找前驱（可直接 $O(1)$）：
              ```cpp
              ThreadNode *PostOrderPre(ThreadNode *p) {
                  if (p->ltag == 1) return p->lchild;   // 左链是线索 → 直接是前驱
                  if (p->rtag == 0) return p->rchild;   // 有右孩子 → 前驱是右孩子
                  return p->lchild;                     // 无右孩子 → 前驱是左孩子
              }
              ```
              - 时间复杂度：$O(1)$
            - 后序找后继：**不能直接得到**，需借助父结点指针（三叉链表）：
              - 若自己是父的右孩子：后继是父结点
              - 若自己是父的左孩子且父无右孩子：后继是父结点
              - 若自己是父的左孩子且父有右孩子：后继是父右子树的最左下结点
            - 后序线索遍历：由于找后继依赖父指针，需用三叉链表实现（二叉链表无法 $O(1)$ 完成），故后序线索化主要用于找前驱
          - 中序线索化后，可 $O(n)$ 中序遍历、$O(1)$ 找前驱/后继
          - 三种线索化下找前驱/后继对比表：

            | 线索化类型 | 找前驱 | 找后继 | 遍历实现 | 是否需父指针 |
            |:---:|:---:|:---:|:---:|:---:|
            | 中序线索化 | $O(1)$ 直接 | $O(1)$ 直接 | $O(n)$，不需栈 | 不需要 |
            | 先序线索化 | 困难（需父指针） | $O(1)$ 直接 | $O(n)$，不需栈 | 找前驱时需要 |
            | 后序线索化 | $O(1)$ 直接 | 困难（需父指针） | 无法用二叉链表 $O(1)$ 遍历 | 找后继时需要 |

            - 结论：**中序线索化最实用**（前驱、后继、遍历都 $O(1)$/简单）；先序方便找后继、后序方便找前驱；两者的另一方向都需要父指针（三叉链表）
      - 树与森林
        - 树的存储
          - 双亲表示法：顺序存储，每个结点存 `data` 和双亲下标 `parent`，根结点 `parent = -1`。
            ```cpp
            #define MAX_TREE_SIZE 100
            typedef struct {
                ElemType data;
                int parent;          // 双亲在数组中的下标，根为 -1
            } PTNode;
            typedef struct {
                PTNode nodes[MAX_TREE_SIZE];
                int n;               // 结点个数
            } PTree;
            ```
            - 优点：找双亲 $O(1)$；缺点：找孩子需遍历全表 $O(n)$
          - 孩子表示法：顺序存储结点 + 每个结点挂一个孩子链表。
            ```cpp
            typedef struct CNode {   // 孩子链表结点
                int child;           // 孩子在数组中的下标
                struct CNode *next;
            } CNode;
            typedef struct {
                ElemType data;
                CNode *firstchild;   // 指向第一个孩子
            } CTBox;
            typedef struct {
                CTBox nodes[MAX_TREE_SIZE];
                int n, r;            // 结点数、根的位置
            } CTree;
            ```
            - 优点：找孩子方便；缺点：找双亲需遍历所有孩子链表 $O(n)$（可加 parent 域优化）
          - 孩子兄弟表示法（左孩子右兄弟，二叉树表示法）：
            ```cpp
            typedef struct CSNode {
                ElemType data;
                struct CSNode *firstchild, *nextsibling;  // 第一个孩子、右兄弟
            } CSNode, *CSTree;
            ```
            - 优点：树转二叉树方便，易找孩子/兄弟；缺点：找双亲需遍历 $O(n)$
        - 树与二叉树的转换：孩子兄弟法，左孩子右兄弟一一对应；森林加虚拟根后同理
        - 树（森林）的遍历：先根遍历 = 对应二叉树先序，后根遍历 = 对应二叉树中序，层次遍历
          - 对应关系表（通过孩子兄弟法转换）：

            | 树/森林的遍历 | 对应二叉树遍历 |
            |:---|:---|
            | 树的先根遍历 | 二叉树先序遍历 |
            | 树的后根遍历 | 二叉树中序遍历 |
            | 森林的先序遍历 | 二叉树先序遍历 |
            | 森林的中序遍历 | 二叉树中序遍历 |
            | 树的层次遍历 | 无直接对应（逐层） |

          - 原理：孩子兄弟法转换规则为**左孩子 = 第一个孩子，右孩子 = 下一个兄弟**，故树先根（根→子树们）对应二叉树先序（根→左→右），树后根（子树们→根）对应二叉树中序（左→根→右）
          - 注意：树没有"中序遍历"（孩子不止两个，无法定义左-根-右）；森林先序 = 第一棵树根 → 其子树们 → 第二棵树根 → ...，加虚拟根后同树
      - 哈夫曼树
        - 定义：带权路径长度（WPL）最小的二叉树，权值大的结点离根近
        - 构造：每次取权值最小的两棵树合并，重复直到一棵树
        - 特点：不唯一；只有度为 0 和 2 的结点；$n$ 个叶子共有 $2n-1$ 个结点
        - 哈夫曼编码：前缀编码，无歧义解码，数据压缩（如 ZIP）
      - 二叉排序树（BST）
        - 逻辑结构（定义）：左子树所有结点值 < 根结点值 < 右子树所有结点值（左小右大），中序遍历得到**递增有序序列**。
          - 结点定义：
            ```cpp
            typedef struct BSTNode {
                ElemType data;
                struct BSTNode *lchild, *rchild;
            } BSTNode, *BSTree;
            ```
        - 查找（类似折半，沿一条路径走）：
          ```cpp
          BSTNode *BSTSearch(BSTree T, ElemType key) {
              while (T != NULL && T->data != key) {
                  if (key < T->data) T = T->lchild;   // 比根小去左子树
                  else T = T->rchild;                 // 比根大去右子树
              }
              return T;    // 找到返回结点，否则 NULL
          }
          ```
          - 时间复杂度：最好 $O(\log n)$（平衡树），最坏 $O(n)$（单支树）
        - 插入（新结点总是插到叶子位置）：
          ```cpp
          bool BSTInsert(BSTree &T, ElemType e) {
              if (T == NULL) {
                  T = (BSTNode*)malloc(sizeof(BSTNode));
                  T->data = e;
                  T->lchild = T->rchild = NULL;
                  return true;
              }
              if (e == T->data) return false;          // 关键字重复，插入失败
              if (e < T->data) return BSTInsert(T->lchild, e);
              else return BSTInsert(T->rchild, e);
          }
          ```
          - 时间复杂度：$O(h)$（$h$ 为树高）
        - 构造（反复插入）：
          ```cpp
          void CreateBST(BSTree &T, ElemType a[], int n) {
              T = NULL;
              for (int i = 0; i < n; i++)
                  BSTInsert(T, a[i]);
          }
          ```
          - 相同关键字序列不同插入顺序 → 不同形态的 BST
        - 删除：
          - 叶结点：直接删除
          - 只有一棵子树：用子树顶替
          - 有两棵子树：用**左子树最大值**或**右子树最小值**（中序直接前驱/后继）替换被删结点，再删该替换结点（转化为前两种）
        - 查找效率分析：
          - 平均查找长度（ASL）取决于树的高度,成功查找长度,失败查找长度
          - 最好：平衡树 $O(\log n)$；最坏：有序序列插入成单支树 $O(n)$
      - 平衡二叉树（AVL）: 左右子树高度差（平衡因子）绝对值 $\le 1$，且左右子树都是平衡二叉树。
        - 平衡因子：结点左子树高度 - 右子树高度，取值为 -1, 0, 1
        - 旋转方式代码实现（右旋 / 左旋，旋转后要更新平衡因子）：
          - 右旋（LL，以失衡结点 `A` 的左孩子 `B` 为轴，`B` 上升为根）：
            ```cpp
            // 右旋：LL 型调整，传入失衡结点 A，返回新根 B
            AVLNode *rotateRight(AVLNode *A) {
                AVLNode *B = A->lchild;     // B = A 的左孩子
                A->lchild = B->rchild;      // B 的右子树挂到 A 的左
                B->rchild = A;              // A 成为 B 的右孩子
                updateHeight(A);            // 先更新低的 A，再更新 B
                updateHeight(B);
                return B;                   // 返回新子树根
            }
            ```
          - 左旋（RR，以失衡结点 `A` 的右孩子 `B` 为轴，`B` 上升为根）：
            ```cpp
            // 左旋：RR 型调整，传入失衡结点 A，返回新根 B
            AVLNode *rotateLeft(AVLNode *A) {
                AVLNode *B = A->rchild;     // B = A 的右孩子
                A->rchild = B->lchild;      // B 的左子树挂到 A 的右
                B->lchild = A;              // A 成为 B 的左孩子
                updateHeight(A);
                updateHeight(B);
                return B;                   // 返回新子树根
            }
            ```
          - 失衡调整（插入后从插入点向上找第一个失衡结点，以其为根的子树调整）：
            - **LL**：左孩子的左子树插入 → 对失衡结点 `A` 右单旋（`rotateRight(A)`）

              颜色：==红=失衡结点A==、==橙=旋转中父子关系变化结点==、==蓝=父子关系不变结点==、==绿=新插入结点==、粗描边=旋转后的新根
              变化结点：==B==（升为根）、==Z==（移到 A 左）、==A==（成为 B 右孩子）；不变结点：`X`、`D`；新插入：==Y==

              <svg viewBox="0 0 780 340" xmlns="http://www.w3.org/2000/svg">
                <defs><marker id="arr" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto"><polygon points="0 0, 10 3.5, 0 7" fill="#495057"/></marker></defs>
                <text x="180" y="24" text-anchor="middle" font-size="17" font-weight="bold" fill="#333">旋转前（BF(A)=+2）</text>
                <text x="560" y="24" text-anchor="middle" font-size="17" font-weight="bold" fill="#333">右旋后（B 升为根）</text>
                <line x1="150" y1="70" x2="80" y2="160" stroke="#adb5bd" stroke-width="2"/><line x1="150" y1="70" x2="220" y2="160" stroke="#adb5bd" stroke-width="2"/>
                <line x1="80" y1="160" x2="35" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="80" y1="160" x2="130" y2="250" stroke="#adb5bd" stroke-width="2"/>
                <line x1="35" y1="250" x2="20" y2="310" stroke="#adb5bd" stroke-width="2"/>
                <line x1="290" y1="165" x2="322" y2="165" stroke="#495057" stroke-width="2.5" marker-end="url(#arr)"/>
                <circle cx="150" cy="70" r="20" fill="#ff8787" stroke="#c92a2a" stroke-width="2.5"/><text x="150" y="70" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">A</text>
                <circle cx="80" cy="160" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="80" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">B</text>
                <circle cx="35" cy="250" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="35" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">X</text>
                <circle cx="20" cy="310" r="18" fill="#8ce99a" stroke="#2b8a3e" stroke-width="2"/><text x="20" y="310" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold">Y</text>
                <circle cx="130" cy="250" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="130" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">Z</text>
                <circle cx="220" cy="160" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="220" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">D</text>
                <line x1="560" y1="70" x2="480" y2="160" stroke="#adb5bd" stroke-width="2"/><line x1="560" y1="70" x2="640" y2="160" stroke="#adb5bd" stroke-width="2"/>
                <line x1="480" y1="160" x2="440" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="640" y1="160" x2="610" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="640" y1="160" x2="680" y2="250" stroke="#adb5bd" stroke-width="2"/>
                <circle cx="560" cy="70" r="22" fill="#ffa94d" stroke="#e8590c" stroke-width="4"/><text x="560" y="70" text-anchor="middle" dominant-baseline="central" font-size="17" font-weight="bold">B</text>
                <circle cx="480" cy="160" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="480" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">X</text>
                <circle cx="440" cy="250" r="18" fill="#8ce99a" stroke="#2b8a3e" stroke-width="2"/><text x="440" y="250" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold">Y</text>
                <circle cx="640" cy="160" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="640" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">A</text>
                <circle cx="610" cy="250" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="610" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">Z</text>
                <circle cx="680" cy="250" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="680" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">D</text>
                <text x="390" y="330" text-anchor="middle" font-size="13" fill="#666">红=失衡结点A　橙=旋转中父子关系变化结点　蓝=父子关系不变结点　绿=新插入</text>
              </svg>
            - **RR**：右孩子的右子树插入 → 对失衡结点 `A` 左单旋（`rotateLeft(A)`）

              颜色：==红=失衡结点A==、==橙=旋转中父子关系变化结点==、==蓝=父子关系不变结点==、==绿=新插入结点==、粗描边=旋转后的新根
              变化结点：==B==（升为根）、==Z==（移到 A 右）、==A==（成为 B 左孩子）；不变结点：`X`、`D`；新插入：==Y==

              <svg viewBox="0 0 780 340" xmlns="http://www.w3.org/2000/svg">
                <defs><marker id="arr2" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto"><polygon points="0 0, 10 3.5, 0 7" fill="#495057"/></marker></defs>
                <text x="180" y="24" text-anchor="middle" font-size="17" font-weight="bold" fill="#333">旋转前（BF(A)=-2）</text>
                <text x="560" y="24" text-anchor="middle" font-size="17" font-weight="bold" fill="#333">左旋后（B 升为根）</text>
                <line x1="150" y1="70" x2="80" y2="160" stroke="#adb5bd" stroke-width="2"/><line x1="150" y1="70" x2="220" y2="160" stroke="#adb5bd" stroke-width="2"/>
                <line x1="220" y1="160" x2="175" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="220" y1="160" x2="265" y2="250" stroke="#adb5bd" stroke-width="2"/>
                <line x1="265" y1="250" x2="305" y2="310" stroke="#adb5bd" stroke-width="2"/>
                <line x1="290" y1="165" x2="322" y2="165" stroke="#495057" stroke-width="2.5" marker-end="url(#arr2)"/>
                <circle cx="150" cy="70" r="20" fill="#ff8787" stroke="#c92a2a" stroke-width="2.5"/><text x="150" y="70" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">A</text>
                <circle cx="80" cy="160" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="80" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">D</text>
                <circle cx="220" cy="160" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="220" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">B</text>
                <circle cx="175" cy="250" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="175" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">Z</text>
                <circle cx="265" cy="250" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="265" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">X</text>
                <circle cx="305" cy="310" r="18" fill="#8ce99a" stroke="#2b8a3e" stroke-width="2"/><text x="305" y="310" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold">Y</text>
                <line x1="560" y1="70" x2="480" y2="160" stroke="#adb5bd" stroke-width="2"/><line x1="560" y1="70" x2="640" y2="160" stroke="#adb5bd" stroke-width="2"/>
                <line x1="480" y1="160" x2="440" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="480" y1="160" x2="520" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="640" y1="160" x2="680" y2="250" stroke="#adb5bd" stroke-width="2"/>
                <circle cx="560" cy="70" r="22" fill="#ffa94d" stroke="#e8590c" stroke-width="4"/><text x="560" y="70" text-anchor="middle" dominant-baseline="central" font-size="17" font-weight="bold">B</text>
                <circle cx="480" cy="160" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="480" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">A</text>
                <circle cx="440" cy="250" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="440" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">D</text>
                <circle cx="520" cy="250" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="520" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">Z</text>
                <circle cx="640" cy="160" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="640" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">X</text>
                <circle cx="680" cy="250" r="18" fill="#8ce99a" stroke="#2b8a3e" stroke-width="2"/><text x="680" y="250" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold">Y</text>
                <text x="390" y="330" text-anchor="middle" font-size="13" fill="#666">红=失衡结点A　橙=旋转中父子关系变化结点　蓝=父子关系不变结点　绿=新插入</text>
              </svg>
            - **LR**：左孩子的右子树插入 → 先对 `A->lchild` 左旋（变 LL），再对 `A` 右旋：`A->lchild = rotateLeft(A->lchild); return rotateRight(A);`

              颜色：==红=失衡结点A==、==橙=旋转中父子关系变化结点==、==蓝=父子关系不变结点==、==绿=新插入结点==、粗描边=旋转后的新根
              变化结点：==C==（最终升为根）、==B==、==X==、==A==；不变结点：`W`、`D`；新插入：==Y==（插入点也可为 X，旋转方式相同）

              <svg viewBox="0 0 780 350" xmlns="http://www.w3.org/2000/svg">
                <defs><marker id="arr3" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto"><polygon points="0 0, 10 3.5, 0 7" fill="#495057"/></marker></defs>
                <text x="150" y="24" text-anchor="middle" font-size="15" font-weight="bold" fill="#333">失衡前（BF(A)=+2）</text>
                <text x="390" y="24" text-anchor="middle" font-size="15" font-weight="bold" fill="#333">第一步：对 B 左旋</text>
                <text x="640" y="24" text-anchor="middle" font-size="15" font-weight="bold" fill="#333">第二步：对 A 右旋</text>
                <line x1="120" y1="70" x2="55" y2="160" stroke="#adb5bd" stroke-width="2"/><line x1="120" y1="70" x2="185" y2="160" stroke="#adb5bd" stroke-width="2"/>
                <line x1="55" y1="160" x2="15" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="55" y1="160" x2="95" y2="250" stroke="#adb5bd" stroke-width="2"/>
                <line x1="95" y1="250" x2="62" y2="320" stroke="#adb5bd" stroke-width="2"/><line x1="95" y1="250" x2="130" y2="320" stroke="#adb5bd" stroke-width="2"/>
                <line x1="240" y1="170" x2="272" y2="170" stroke="#495057" stroke-width="2.5" marker-end="url(#arr3)"/>
                <line x1="480" y1="170" x2="512" y2="170" stroke="#495057" stroke-width="2.5" marker-end="url(#arr3)"/>
                <circle cx="120" cy="70" r="20" fill="#ff8787" stroke="#c92a2a" stroke-width="2.5"/><text x="120" y="70" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">A</text>
                <circle cx="55" cy="160" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="55" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">B</text>
                <circle cx="15" cy="250" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="15" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">W</text>
                <circle cx="95" cy="250" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="95" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">C</text>
                <circle cx="62" cy="320" r="18" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="62" y="320" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold">X</text>
                <circle cx="130" cy="320" r="18" fill="#8ce99a" stroke="#2b8a3e" stroke-width="2"/><text x="130" y="320" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold">Y</text>
                <circle cx="185" cy="160" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="185" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">D</text>
                <line x1="360" y1="70" x2="320" y2="160" stroke="#adb5bd" stroke-width="2"/><line x1="360" y1="70" x2="425" y2="160" stroke="#adb5bd" stroke-width="2"/>
                <line x1="320" y1="160" x2="285" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="320" y1="160" x2="360" y2="250" stroke="#adb5bd" stroke-width="2"/>
                <line x1="285" y1="250" x2="250" y2="320" stroke="#adb5bd" stroke-width="2"/><line x1="285" y1="250" x2="300" y2="320" stroke="#adb5bd" stroke-width="2"/>
                <circle cx="360" cy="70" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="360" y="70" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">A</text>
                <circle cx="320" cy="160" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="320" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">C</text>
                <circle cx="285" cy="250" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="285" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">B</text>
                <circle cx="250" cy="320" r="18" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="250" y="320" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold">W</text>
                <circle cx="300" cy="320" r="18" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="300" y="320" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold">X</text>
                <circle cx="360" cy="250" r="20" fill="#8ce99a" stroke="#2b8a3e" stroke-width="2"/><text x="360" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">Y</text>
                <circle cx="425" cy="160" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="425" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">D</text>
                <line x1="640" y1="70" x2="580" y2="160" stroke="#adb5bd" stroke-width="2"/><line x1="640" y1="70" x2="700" y2="160" stroke="#adb5bd" stroke-width="2"/>
                <line x1="580" y1="160" x2="545" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="580" y1="160" x2="590" y2="250" stroke="#adb5bd" stroke-width="2"/>
                <line x1="700" y1="160" x2="670" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="700" y1="160" x2="730" y2="250" stroke="#adb5bd" stroke-width="2"/>
                <circle cx="640" cy="70" r="22" fill="#ffa94d" stroke="#e8590c" stroke-width="4"/><text x="640" y="70" text-anchor="middle" dominant-baseline="central" font-size="17" font-weight="bold">C</text>
                <circle cx="580" cy="160" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="580" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">B</text>
                <circle cx="545" cy="250" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="545" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">W</text>
                <circle cx="590" cy="250" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="590" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">X</text>
                <circle cx="700" cy="160" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="700" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">A</text>
                <circle cx="670" cy="250" r="20" fill="#8ce99a" stroke="#2b8a3e" stroke-width="2"/><text x="670" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">Y</text>
                <circle cx="730" cy="250" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="730" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">D</text>
                <text x="390" y="342" text-anchor="middle" font-size="13" fill="#666">红=失衡结点A　橙=旋转中父子关系变化结点　蓝=父子关系不变结点　绿=新插入</text>
              </svg>
            - **RL**：右孩子的左子树插入 → 先对 `A->rchild` 右旋（变 RR），再对 `A` 左旋：`A->rchild = rotateRight(A->rchild); return rotateLeft(A);`

              颜色：==红=失衡结点A==、==橙=旋转中父子关系变化结点==、==蓝=父子关系不变结点==、==绿=新插入结点==、粗描边=旋转后的新根
              变化结点：==C==（最终升为根）、==A==、==X==、==B==；不变结点：`W`、`D`；新插入：==Y==（插入点也可为 X，旋转方式相同）

              <svg viewBox="0 0 780 350" xmlns="http://www.w3.org/2000/svg">
                <defs><marker id="arr4" markerWidth="10" markerHeight="7" refX="9" refY="3.5" orient="auto"><polygon points="0 0, 10 3.5, 0 7" fill="#495057"/></marker></defs>
                <text x="150" y="24" text-anchor="middle" font-size="15" font-weight="bold" fill="#333">失衡前（BF(A)=-2）</text>
                <text x="390" y="24" text-anchor="middle" font-size="15" font-weight="bold" fill="#333">第一步：对 B 右旋</text>
                <text x="640" y="24" text-anchor="middle" font-size="15" font-weight="bold" fill="#333">第二步：对 A 左旋</text>
                <line x1="120" y1="70" x2="60" y2="160" stroke="#adb5bd" stroke-width="2"/><line x1="120" y1="70" x2="185" y2="160" stroke="#adb5bd" stroke-width="2"/>
                <line x1="185" y1="160" x2="150" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="185" y1="160" x2="225" y2="250" stroke="#adb5bd" stroke-width="2"/>
                <line x1="150" y1="250" x2="118" y2="320" stroke="#adb5bd" stroke-width="2"/><line x1="150" y1="250" x2="185" y2="320" stroke="#adb5bd" stroke-width="2"/>
                <line x1="240" y1="170" x2="272" y2="170" stroke="#495057" stroke-width="2.5" marker-end="url(#arr4)"/>
                <line x1="480" y1="170" x2="512" y2="170" stroke="#495057" stroke-width="2.5" marker-end="url(#arr4)"/>
                <circle cx="120" cy="70" r="20" fill="#ff8787" stroke="#c92a2a" stroke-width="2.5"/><text x="120" y="70" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">A</text>
                <circle cx="60" cy="160" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="60" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">D</text>
                <circle cx="185" cy="160" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="185" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">B</text>
                <circle cx="150" cy="250" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="150" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">C</text>
                <circle cx="118" cy="320" r="18" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="118" y="320" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold">X</text>
                <circle cx="185" cy="320" r="18" fill="#8ce99a" stroke="#2b8a3e" stroke-width="2"/><text x="185" y="320" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold">Y</text>
                <circle cx="225" cy="250" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="225" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">W</text>
                <line x1="360" y1="70" x2="310" y2="160" stroke="#adb5bd" stroke-width="2"/><line x1="360" y1="70" x2="415" y2="160" stroke="#adb5bd" stroke-width="2"/>
                <line x1="415" y1="160" x2="350" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="415" y1="160" x2="480" y2="250" stroke="#adb5bd" stroke-width="2"/>
                <line x1="480" y1="250" x2="440" y2="320" stroke="#adb5bd" stroke-width="2"/><line x1="480" y1="250" x2="520" y2="320" stroke="#adb5bd" stroke-width="2"/>
                <circle cx="360" cy="70" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="360" y="70" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">A</text>
                <circle cx="310" cy="160" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="310" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">D</text>
                <circle cx="415" cy="160" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="415" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">C</text>
                <circle cx="480" cy="250" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="480" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">B</text>
                <circle cx="350" cy="250" r="18" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="350" y="250" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold">X</text>
                <circle cx="520" cy="320" r="18" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="520" y="320" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold">W</text>
                <circle cx="440" cy="320" r="20" fill="#8ce99a" stroke="#2b8a3e" stroke-width="2"/><text x="440" y="320" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">Y</text>
                <line x1="640" y1="70" x2="580" y2="160" stroke="#adb5bd" stroke-width="2"/><line x1="640" y1="70" x2="700" y2="160" stroke="#adb5bd" stroke-width="2"/>
                <line x1="580" y1="160" x2="545" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="580" y1="160" x2="595" y2="250" stroke="#adb5bd" stroke-width="2"/>
                <line x1="700" y1="160" x2="670" y2="250" stroke="#adb5bd" stroke-width="2"/><line x1="700" y1="160" x2="730" y2="250" stroke="#adb5bd" stroke-width="2"/>
                <circle cx="640" cy="70" r="22" fill="#ffa94d" stroke="#e8590c" stroke-width="4"/><text x="640" y="70" text-anchor="middle" dominant-baseline="central" font-size="17" font-weight="bold">C</text>
                <circle cx="580" cy="160" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="580" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">A</text>
                <circle cx="545" cy="250" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="545" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">D</text>
                <circle cx="595" cy="250" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="595" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">X</text>
                <circle cx="700" cy="160" r="20" fill="#ffa94d" stroke="#e8590c" stroke-width="2"/><text x="700" y="160" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">B</text>
                <circle cx="670" cy="250" r="20" fill="#8ce99a" stroke="#2b8a3e" stroke-width="2"/><text x="670" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">Y</text>
                <circle cx="730" cy="250" r="20" fill="#a5d8ff" stroke="#1c7ed6" stroke-width="2"/><text x="730" y="250" text-anchor="middle" dominant-baseline="central" font-size="16" font-weight="bold">W</text>
                <text x="390" y="342" text-anchor="middle" font-size="13" fill="#666">红=失衡结点A　橙=旋转中父子关系变化结点　蓝=父子关系不变结点　绿=新插入</text>
              </svg>
            - 记忆：**LL 右旋、RR 左旋**；LR 是"先左后右"、RL 是"先右后左"（字母顺序即旋转顺序的镜像）
            - 说明：上面为 SVG 图（红=失衡结点 A、橙=旋转中父子关系变化结点、蓝=父子关系不变结点、绿=新插入结点、粗描边=旋转后的新根）；若预览不渲染 SVG，可参考下方文字版
          - 插入主流程（递归插入后回溯调整）：
            ```cpp
            AVLNode *AVLInsert(AVLNode *&T, ElemType e) {
                if (T == NULL) {                    // 插入新结点
                    T = (AVLNode*)malloc(sizeof(AVLNode));
                    T->data = e;
                    T->lchild = T->rchild = NULL;
                    T->height = 1;
                    return T;
                }
                if (e < T->data)      T->lchild = AVLInsert(T->lchild, e);
                else if (e > T->data) T->rchild = AVLInsert(T->rchild, e);
                else return T;                      // 重复关键字不插入
                updateHeight(T);
                // 计算平衡因子，按四种情况调整
                int bf = getHeight(T->lchild) - getHeight(T->rchild);
                if (bf > 1 && e < T->lchild->data) {        // LL
                    return rotateRight(T);
                } else if (bf > 1 && e > T->lchild->data) { // LR
                    T->lchild = rotateLeft(T->lchild);
                    return rotateRight(T);
                } else if (bf < -1 && e > T->rchild->data) {// RR
                    return rotateLeft(T);
                } else if (bf < -1 && e < T->rchild->data) {// RL
                    T->rchild = rotateRight(T->rchild);
                    return rotateLeft(T);
                }
                return T;                           // 平衡则直接返回
            }
            ```
        - 性质：$n$ 个结点 AVL 树高 $O(\log n)$，查找 $O(\log n)$
    - 5 图
      - 基本概念
        - 定义：图 $G=(V,E)$，$V$ 为顶点集、$E$ 为边集；边集可为空($E=\varnothing$，可以为空表空树不可以为空图，一定有点）
        - 有向图/无向图：边有方向 / 边无方向（无向边 = 两条有向边）
        - 弧（有向边）：有序对 $\langle v_i, v_j \rangle$；起点 $v_i$ 为==弧尾==，终点 $v_j$ 为==弧头==，箭头指向弧头
        - 无向边：无序对 $(v_i, v_j)$，两个端点地位相同；$\langle v_i, v_j \rangle \ne \langle v_j, v_i \rangle$，但 $(v_i, v_j) = (v_j, v_i)$
        - 无向完全图：任意两顶点之间都有边，$n$ 顶点共 $\frac{n(n-1)}{2}$ 条边，记为 $K_n$；每顶点度 $n-1$
        - 有向完全图：任意两顶点之间==双向==都有弧，$n$ 顶点共 $n(n-1)$ 条边（比无向多一倍）；每顶点入度 = 出度 = $n-1$
        - 简单图：==无重复边==、==无自环==（顶点到自身的边）的图；数据结构课程默认讨论的都是简单图
        - 多重图：==允许重边==（两顶点间多条平行边）、==允许自环==的图；如地铁线路、通信网络；多重图不满足握手定理的边数上限 $n(n-1)/2$
        - 带权图/网：边或弧上附有权值的图（权值表示距离、代价、时间等）；权值通常 $\ge 0$；==带权路径长度== = 路径上所有边权值之和；最短路径问题就是求带权路径长度最小的路径
        - 顶点的度：无向图 $TD(v)$；有向图 $ID(v)$ 入度 + $OD(v)$ 出度；==握手定理==：$\sum TD(v)=2|E|$
        - 连通图/连通分量（无向图）：任意两顶点间都有路径为==连通图==；==连通分量==为极大连通子图；$n$ 顶点连通图至少 $n-1$ 条边；非连通图有多个连通分量
        - 强连通图/强连通分量（有向图）：任意两顶点==互相可达==（$v_i\to v_j$ 和 $v_j\to v_i$ 都有路径）为==强连通图==；==强连通分量==为极大强连通子图；$n$ 顶点强连通图至少 $n$ 条边（构成一个环）；有向图中每个顶点自身也构成一个强连通分量
        - 弱连通/单向连通（有向图）：忽略方向后连通为==弱连通==；任意两顶点至少一个方向可达为==单向连通==
        - 子图/生成子图：顶点集和边集都是原图子集的图为==子图==；==生成子图==为包含原图==全部顶点==的子图（边可有删减）；生成子图概念不要求连通
        - 生成树：连通图的极小连通子图，含 $n$ 顶点、$n-1$ 条边；非连通图的各连通分量生成树组成生成森林
        - 路径：顶点序列 $v_0,v_1,\dots,v_m$ 且 $(v_{i-1},v_i)$ 都是边；路径上边的数目 $m$ 为==路径长度==
        - 简单路径：路径上==顶点不重复==；否则存在重复顶点则不是简单路径
        - 回路/环：路径首尾顶点相同 $v_0 = v_m$；==简单回路==：除首尾外其他顶点不重复的回路
        - 距离：两点间==最短路径长度== $d(v_i,v_j)$；==无路径则距离为 $\infty$==；无向图距离具有对称性 $d(v_i,v_j)=d(v_j,v_i)$，有向图不一定
        - 稀疏图/稠密图：$|E| \ll n(n-1)/2$ 为稀疏图
      - 三要素：逻辑结构 = 多对多的非线性结构；数据的运算 = 遍历、求路径/最短路径、连通性判断、MST 等；存储结构 = 邻接矩阵（顺序）/邻接表（链式）
      - 存储结构
        - 邻接矩阵（顺序存储，适合稠密图）
          ```cpp
          #define MaxVertexNum 100
          typedef struct {
              char Vex[MaxVertexNum];                 // 顶点表
              int Edge[MaxVertexNum][MaxVertexNum];   // 邻接矩阵，1 表示相邻
              int vexnum, arcnum;                     // 顶点数、边数
          } MGraph;   // 无向图矩阵关于主对角线对称；空间 O(n^2)
          ```
        - 邻接矩阵求路径数：$A^k$ 中元素 $a_{ij}^{(k)}$ ==从 $v_i$ 到 $v_j$ 长度恰为 $k$ 的路径数目==
          - 原理：$(A^2)_{ij}=\sum_t a_{it}a_{tj}$，先到中间点 $v_t$ 再到 $v_j$，即长度 2 的路径数；同理 $A^k=A^{k-1}A$ 递推
          - $a_{ii}^{(k)}$ 为==长度 $k$ 的回路==数目；$\sum_i a_{ii}^{(k)}$ = 长度为 $k$ 的回路总数
          - 应用：求任意长度路径数；$B=A+A^2+\cdots+A^{n-1}$ 的非零元素位置给出==可达矩阵==（判连通性）
        - 邻接表（链式存储，适合稀疏图）
          ```cpp
          typedef struct ArcNode {    // 边表结点
              int adjvex;             // 该边指向的顶点下标
              struct ArcNode *next;   // 下一条边
              // int weight;          // 网（带权图）再加权值域
          } ArcNode;
          typedef struct VNode {      // 顶点表结点
              char data;
              ArcNode *first;         // 第一条边
          } VNode;
          typedef struct {
              VNode vertices[MaxVertexNum];
              int vexnum, arcnum;
          } ALGraph;                  // 空间 O(n+e)
          ```
        - 十字链表（有向图专用）：把==邻接表 + 逆邻接表合并==到一套结构中，一条弧只存一次
          - 示意图：以有向图 $V_0\!\to\!V_1,\ V_0\!\to\!V_2,\ V_1\!\to\!V_0,\ V_1\!\to\!V_2,\ V_2\!\to\!V_0$ 共 5 条弧为例（按 head 分列：同列 headvex 相同；
            按 tail 分行：绿线=出边链 firstout/tlink，紫线=入边链 firstin/hlink，红 ✕=NULL；tailvex 域与 firstout 同色、headvex 域与 firstin 同色）

            <svg viewBox="-70 -40 1050 645" xmlns="http://www.w3.org/2000/svg">
              <defs>
                <marker id="arrowG" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#2e7d32"/></marker>
                <marker id="arrowP" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#6a1b9a"/></marker>
                <marker id="arrowB" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#495057"/></marker>
              </defs>
              <rect x="15" y="445" width="950" height="150" rx="8" fill="#f8f9fa" stroke="#ced4da" stroke-width="1"/>
              <text x="32" y="467" font-size="15" font-weight="bold" fill="#333">图例：</text>
              <rect x="82" y="453" width="20" height="18" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/><text x="92" y="466" font-size="10" fill="#1565c0" font-weight="bold">V0</text><rect x="106" y="453" width="20" height="18" fill="#ffebee" stroke="#c62828" stroke-width="1.5"/><text x="116" y="466" font-size="10" fill="#c62828" font-weight="bold">V1</text><rect x="130" y="453" width="20" height="18" fill="#fff9c4" stroke="#f9a825" stroke-width="1.5"/><text x="140" y="466" font-size="10" fill="#f9a825" font-weight="bold">V2</text><text x="160" y="467" font-size="14" font-weight="bold" fill="#333">顶点结点 VexNode（data/firstin/firstout）</text>
              <rect x="400" y="453" width="18" height="18" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/><text x="424" y="467" font-size="14" font-weight="bold" fill="#333">弧结点 ArcBox（tailvex/headvex/tlink/hlink/info）</text>
              <line x1="82" y1="490" x2="120" y2="490" stroke="#2e7d32" stroke-width="3"/><text x="128" y="495" font-size="14" font-weight="bold" fill="#333">出边链 tlink</text>
              <line x1="260" y1="490" x2="298" y2="490" stroke="#6a1b9a" stroke-width="3" stroke-dasharray="5,3"/><text x="306" y="495" font-size="14" font-weight="bold" fill="#333">入边链 hlink</text>
              <text x="430" y="497" font-size="18" font-weight="bold" fill="#d32f2f">✕</text><text x="450" y="495" font-size="14" font-weight="bold" fill="#333">NULL（红色✕=空指针）</text>
              <rect x="82" y="503" width="18" height="18" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5"/><text x="106" y="517" font-size="14" font-weight="bold" fill="#333">tailvex 域（与 firstout 同色）</text><rect x="292" y="503" width="18" height="18" fill="#e1bee7" stroke="#6a1b9a" stroke-width="1.5"/><text x="316" y="517" font-size="14" font-weight="bold" fill="#333">headvex 域（与 firstin 同色）</text>
              <text x="32" y="535" font-size="14" font-weight="bold" fill="#555">按 head 分列：每列 headvex 相同（列顶 head=0/1/2 标注）；按 tail 分行：tlink 横向串联同尾弧、hlink 纵向串联同头弧。firstout 指出边链头、firstin 指入边链头。</text>
              <text x="32" y="555" font-size="14" font-weight="bold" fill="#555">结点内格子与下方结构体字段一一对应：顶点三格 data/firstin/firstout；弧结点五格 tailvex/headvex/tlink/hlink/info。</text>
              <text x="32" y="575" font-size="14" font-weight="bold" fill="#555">颜色对应：tailvex 域与顶点 firstout 同色（出边体系）、headvex 域与 firstin 同色（入边体系）；域内数值为顶点下标。</text>
              <rect x="20" y="15" width="90" height="100" rx="6" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/>
              <line x1="20" y1="45" x2="110" y2="45" stroke="#1565c0" stroke-width="1"/>
              <line x1="20" y1="80" x2="110" y2="80" stroke="#1565c0" stroke-width="1"/>
              <text x="65" y="36" text-anchor="middle" font-size="16" font-weight="bold" fill="#1565c0">V0</text>
              <text x="65" y="59" text-anchor="middle" font-size="9" font-weight="bold" fill="#2e7d32">firstout</text>
              <text x="65" y="73" text-anchor="middle" font-size="12" font-weight="bold" fill="#2e7d32">→</text>
              <text x="65" y="94" text-anchor="middle" font-size="9" font-weight="bold" fill="#6a1b9a">firstin</text>
              <text x="65" y="108" text-anchor="middle" font-size="12" font-weight="bold" fill="#6a1b9a">←</text>
              <rect x="20" y="150" width="90" height="100" rx="6" fill="#ffebee" stroke="#c62828" stroke-width="1.5"/>
              <line x1="20" y1="180" x2="110" y2="180" stroke="#c62828" stroke-width="1"/>
              <line x1="20" y1="215" x2="110" y2="215" stroke="#c62828" stroke-width="1"/>
              <text x="65" y="171" text-anchor="middle" font-size="16" font-weight="bold" fill="#c62828">V1</text>
              <text x="65" y="194" text-anchor="middle" font-size="9" font-weight="bold" fill="#2e7d32">firstout</text>
              <text x="65" y="208" text-anchor="middle" font-size="12" font-weight="bold" fill="#2e7d32">→</text>
              <text x="65" y="229" text-anchor="middle" font-size="9" font-weight="bold" fill="#6a1b9a">firstin</text>
              <text x="65" y="243" text-anchor="middle" font-size="12" font-weight="bold" fill="#6a1b9a">←</text>
              <rect x="20" y="285" width="90" height="100" rx="6" fill="#fff9c4" stroke="#f9a825" stroke-width="1.5"/>
              <line x1="20" y1="315" x2="110" y2="315" stroke="#f9a825" stroke-width="1"/>
              <line x1="20" y1="350" x2="110" y2="350" stroke="#f9a825" stroke-width="1"/>
              <text x="65" y="306" text-anchor="middle" font-size="16" font-weight="bold" fill="#f9a825">V2</text>
              <text x="65" y="329" text-anchor="middle" font-size="9" font-weight="bold" fill="#2e7d32">firstout</text>
              <text x="65" y="343" text-anchor="middle" font-size="12" font-weight="bold" fill="#2e7d32">→</text>
              <text x="65" y="364" text-anchor="middle" font-size="9" font-weight="bold" fill="#6a1b9a">firstin</text>
              <text x="65" y="378" text-anchor="middle" font-size="12" font-weight="bold" fill="#6a1b9a">←</text>
              <text x="290" y="11" text-anchor="middle" font-size="13" font-weight="bold" fill="#6a1b9a">head=0</text>
              <text x="470" y="11" text-anchor="middle" font-size="13" font-weight="bold" fill="#6a1b9a">head=1</text>
              <text x="650" y="11" text-anchor="middle" font-size="13" font-weight="bold" fill="#6a1b9a">head=2</text>
              <rect x="400" y="15" width="140" height="95" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <rect x="401" y="16" width="68" height="34" rx="3" fill="#c8e6c9"/>
              <rect x="471" y="16" width="68" height="34" rx="3" fill="#e1bee7"/>
              <rect x="401" y="51" width="68" height="34" rx="3" fill="#c8e6c9"/>
              <rect x="471" y="51" width="68" height="34" rx="3" fill="#e1bee7"/>
              <line x1="470" y1="15" x2="470" y2="50" stroke="#e65100" stroke-width="1"/>
              <line x1="400" y1="50" x2="540" y2="50" stroke="#e65100" stroke-width="1"/>
              <line x1="400" y1="85" x2="540" y2="85" stroke="#e65100" stroke-width="1"/>
              <text x="435" y="33" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">tailvex</text>
              <text x="505" y="33" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">headvex</text>
              <text x="435" y="46" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">0</text>
              <text x="505" y="46" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">1</text>
              <text x="435" y="68" text-anchor="middle" font-size="9" font-weight="bold" fill="#2e7d32">tlink</text>
              <text x="435" y="81" text-anchor="middle" font-size="11" font-weight="bold" fill="#2e7d32">→</text>
              <text x="505" y="68" text-anchor="middle" font-size="9" font-weight="bold" fill="#6a1b9a">hlink</text>
              <text x="505" y="81" text-anchor="middle" font-size="13" font-weight="bold" fill="#d32f2f">✕</text>
              <text x="470" y="102" text-anchor="middle" font-size="9" font-weight="bold" fill="#aaa">info</text>
              <rect x="580" y="15" width="140" height="95" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <rect x="581" y="16" width="68" height="34" rx="3" fill="#c8e6c9"/>
              <rect x="651" y="16" width="68" height="34" rx="3" fill="#e1bee7"/>
              <rect x="581" y="51" width="68" height="34" rx="3" fill="#c8e6c9"/>
              <rect x="651" y="51" width="68" height="34" rx="3" fill="#e1bee7"/>
              <line x1="650" y1="15" x2="650" y2="50" stroke="#e65100" stroke-width="1"/>
              <line x1="580" y1="50" x2="720" y2="50" stroke="#e65100" stroke-width="1"/>
              <line x1="580" y1="85" x2="720" y2="85" stroke="#e65100" stroke-width="1"/>
              <text x="615" y="33" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">tailvex</text>
              <text x="685" y="33" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">headvex</text>
              <text x="615" y="46" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">0</text>
              <text x="685" y="46" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">2</text>
              <text x="615" y="68" text-anchor="middle" font-size="9" font-weight="bold" fill="#2e7d32">tlink</text>
              <text x="615" y="81" text-anchor="middle" font-size="13" font-weight="bold" fill="#d32f2f">✕</text>
              <text x="685" y="68" text-anchor="middle" font-size="9" font-weight="bold" fill="#6a1b9a">hlink</text>
              <text x="685" y="81" text-anchor="middle" font-size="11" font-weight="bold" fill="#6a1b9a">↓</text>
              <text x="650" y="102" text-anchor="middle" font-size="9" font-weight="bold" fill="#aaa">info</text>
              <rect x="220" y="150" width="140" height="95" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <rect x="221" y="151" width="68" height="34" rx="3" fill="#c8e6c9"/>
              <rect x="291" y="151" width="68" height="34" rx="3" fill="#e1bee7"/>
              <rect x="221" y="186" width="68" height="34" rx="3" fill="#c8e6c9"/>
              <rect x="291" y="186" width="68" height="34" rx="3" fill="#e1bee7"/>
              <line x1="290" y1="150" x2="290" y2="185" stroke="#e65100" stroke-width="1"/>
              <line x1="220" y1="185" x2="360" y2="185" stroke="#e65100" stroke-width="1"/>
              <line x1="220" y1="220" x2="360" y2="220" stroke="#e65100" stroke-width="1"/>
              <text x="255" y="168" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">tailvex</text>
              <text x="325" y="168" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">headvex</text>
              <text x="255" y="181" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">1</text>
              <text x="325" y="181" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">0</text>
              <text x="255" y="203" text-anchor="middle" font-size="9" font-weight="bold" fill="#2e7d32">tlink</text>
              <text x="255" y="216" text-anchor="middle" font-size="11" font-weight="bold" fill="#2e7d32">→</text>
              <text x="325" y="203" text-anchor="middle" font-size="9" font-weight="bold" fill="#6a1b9a">hlink</text>
              <text x="325" y="216" text-anchor="middle" font-size="11" font-weight="bold" fill="#6a1b9a">↓</text>
              <text x="290" y="237" text-anchor="middle" font-size="9" font-weight="bold" fill="#aaa">info</text>
              <rect x="580" y="150" width="140" height="95" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <rect x="581" y="151" width="68" height="34" rx="3" fill="#c8e6c9"/>
              <rect x="651" y="151" width="68" height="34" rx="3" fill="#e1bee7"/>
              <rect x="581" y="186" width="68" height="34" rx="3" fill="#c8e6c9"/>
              <rect x="651" y="186" width="68" height="34" rx="3" fill="#e1bee7"/>
              <line x1="650" y1="150" x2="650" y2="185" stroke="#e65100" stroke-width="1"/>
              <line x1="580" y1="185" x2="720" y2="185" stroke="#e65100" stroke-width="1"/>
              <line x1="580" y1="220" x2="720" y2="220" stroke="#e65100" stroke-width="1"/>
              <text x="615" y="168" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">tailvex</text>
              <text x="685" y="168" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">headvex</text>
              <text x="615" y="181" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">1</text>
              <text x="685" y="181" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">2</text>
              <text x="615" y="203" text-anchor="middle" font-size="9" font-weight="bold" fill="#2e7d32">tlink</text>
              <text x="615" y="216" text-anchor="middle" font-size="13" font-weight="bold" fill="#d32f2f">✕</text>
              <text x="685" y="203" text-anchor="middle" font-size="9" font-weight="bold" fill="#6a1b9a">hlink</text>
              <text x="685" y="216" text-anchor="middle" font-size="13" font-weight="bold" fill="#d32f2f">✕</text>
              <text x="650" y="237" text-anchor="middle" font-size="9" font-weight="bold" fill="#aaa">info</text>
              <rect x="220" y="285" width="140" height="95" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <rect x="221" y="286" width="68" height="34" rx="3" fill="#c8e6c9"/>
              <rect x="291" y="286" width="68" height="34" rx="3" fill="#e1bee7"/>
              <rect x="221" y="321" width="68" height="34" rx="3" fill="#c8e6c9"/>
              <rect x="291" y="321" width="68" height="34" rx="3" fill="#e1bee7"/>
              <line x1="290" y1="285" x2="290" y2="320" stroke="#e65100" stroke-width="1"/>
              <line x1="220" y1="320" x2="360" y2="320" stroke="#e65100" stroke-width="1"/>
              <line x1="220" y1="355" x2="360" y2="355" stroke="#e65100" stroke-width="1"/>
              <text x="255" y="303" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">tailvex</text>
              <text x="325" y="303" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">headvex</text>
              <text x="255" y="316" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">2</text>
              <text x="325" y="316" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">0</text>
              <text x="255" y="338" text-anchor="middle" font-size="9" font-weight="bold" fill="#2e7d32">tlink</text>
              <text x="255" y="351" text-anchor="middle" font-size="13" font-weight="bold" fill="#d32f2f">✕</text>
              <text x="325" y="338" text-anchor="middle" font-size="9" font-weight="bold" fill="#6a1b9a">hlink</text>
              <text x="325" y="351" text-anchor="middle" font-size="13" font-weight="bold" fill="#d32f2f">✕</text>
              <text x="290" y="372" text-anchor="middle" font-size="9" font-weight="bold" fill="#aaa">info</text>
              <line x1="110" y1="73" x2="401" y2="73" stroke="#2e7d32" stroke-width="2" marker-end="url(#arrowG)"/>
              <text x="120" y="66" font-size="11" font-weight="bold" fill="#2e7d32">firstout</text>
              <line x1="459" y1="67" x2="581" y2="67" stroke="#2e7d32" stroke-width="2" marker-end="url(#arrowG)"/>
              <text x="465" y="60" font-size="11" font-weight="bold" fill="#2e7d32">tlink</text>
              <line x1="110" y1="208" x2="221" y2="208" stroke="#2e7d32" stroke-width="2" marker-end="url(#arrowG)"/>
              <text x="120" y="201" font-size="11" font-weight="bold" fill="#2e7d32">firstout</text>
              <line x1="289" y1="203" x2="581" y2="203" stroke="#2e7d32" stroke-width="2" marker-end="url(#arrowG)"/>
              <text x="295" y="196" font-size="11" font-weight="bold" fill="#2e7d32">tlink</text>
              <line x1="110" y1="343" x2="221" y2="343" stroke="#2e7d32" stroke-width="2" marker-end="url(#arrowG)"/>
              <text x="120" y="336" font-size="11" font-weight="bold" fill="#2e7d32">firstout</text>
              <polyline points="20,108 -50,108 -50,-34 325,-34 325,151" fill="none" stroke="#6a1b9a" stroke-width="2" stroke-dasharray="4,3" marker-end="url(#arrowP)"/>
              <text x="-46" y="96" font-size="11" font-weight="bold" fill="#6a1b9a">firstin</text>
              <polyline points="325,220 325,321" fill="none" stroke="#6a1b9a" stroke-width="2" stroke-dasharray="4,3" marker-end="url(#arrowP)"/>
              <text x="333" y="275" font-size="11" font-weight="bold" fill="#6a1b9a">hlink</text>
              <polyline points="20,243 -35,243 -35,-28 505,-28 505,16" fill="none" stroke="#6a1b9a" stroke-width="2" stroke-dasharray="4,3" marker-end="url(#arrowP)"/>
              <text x="-31" y="231" font-size="11" font-weight="bold" fill="#6a1b9a">firstin</text>
              <polyline points="20,378 -20,378 -20,-22 685,-22 685,16" fill="none" stroke="#6a1b9a" stroke-width="2" stroke-dasharray="4,3" marker-end="url(#arrowP)"/>
              <text x="-16" y="366" font-size="11" font-weight="bold" fill="#6a1b9a">firstin</text>
              <polyline points="685,85 685,186" fill="none" stroke="#6a1b9a" stroke-width="2" stroke-dasharray="4,3" marker-end="url(#arrowP)"/>
              <text x="693" y="140" font-size="11" font-weight="bold" fill="#6a1b9a">hlink</text>
              <rect x="780" y="25" width="185" height="360" rx="8" fill="#ffffff" stroke="#adb5bd" stroke-width="1"/>
              <text x="872" y="52" text-anchor="middle" font-size="15" font-weight="bold" fill="#333">原图（5 条弧）</text>
              <circle cx="800" cy="90" r="24" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/><text x="800" y="95" text-anchor="middle" font-size="14" font-weight="bold" fill="#1565c0">V0</text>
              <circle cx="800" cy="335" r="24" fill="#ffebee" stroke="#c62828" stroke-width="2"/><text x="800" y="340" text-anchor="middle" font-size="14" font-weight="bold" fill="#c62828">V1</text>
              <circle cx="945" cy="210" r="24" fill="#fff9c4" stroke="#f9a825" stroke-width="2"/><text x="945" y="215" text-anchor="middle" font-size="14" font-weight="bold" fill="#f9a825">V2</text>
              <path d="M 820,110 C 900,140 900,290 820,315" fill="none" stroke="#495057" stroke-width="1.5" marker-end="url(#arrowB)"/>
              <text x="888" y="215" text-anchor="middle" font-size="10" font-weight="bold" fill="#495057">V0→V1</text>
              <path d="M 822,80 C 860,60 890,120 924,190" fill="none" stroke="#495057" stroke-width="1.5" marker-end="url(#arrowB)"/>
              <text x="870" y="92" text-anchor="middle" font-size="10" font-weight="bold" fill="#495057">V0→V2</text>
              <path d="M 820,316 C 880,310 890,160 825,112" fill="none" stroke="#495057" stroke-width="1.5" marker-end="url(#arrowB)"/>
              <text x="848" y="240" text-anchor="middle" font-size="10" font-weight="bold" fill="#495057">V1→V0</text>
              <path d="M 822,352 C 880,360 900,280 925,232" fill="none" stroke="#495057" stroke-width="1.5" marker-end="url(#arrowB)"/>
              <text x="892" y="322" text-anchor="middle" font-size="10" font-weight="bold" fill="#495057">V1→V2</text>
              <path d="M 923,206 C 900,170 880,120 822,104" fill="none" stroke="#495057" stroke-width="1.5" marker-end="url(#arrowB)"/>
              <text x="905" y="140" text-anchor="middle" font-size="10" font-weight="bold" fill="#495057">V2→V0</text>
            </svg>
          - 弧结点：==tailvex==（弧尾）、==headvex==（弧头）、==hlink==（指向下一个弧头相同的弧）、==tlink==（指向下一个弧尾相同的弧）、==info==（权值等附加信息）
          - 顶点结点：==data==（数据）、==firstin==（指向第一条入边）、==firstout==（指向第一条出边）
          ```cpp
          typedef struct ArcBox {     // 弧结点
              int tailvex, headvex;   // 弧尾、弧头顶点下标
              struct ArcBox *hlink;   // 指向下一个弧头相同的弧（同列）
              struct ArcBox *tlink;   // 指向下一个弧尾相同的弧（同行）
              // InfoType info;        // 权值等附加信息
          } ArcBox;
          typedef struct VexNode {    // 顶点结点
              char data;
              ArcBox *firstin;        // 第一条入边
              ArcBox *firstout;       // 第一条出边
          } VexNode;
          typedef struct {
              VexNode xlist[MaxVertexNum];
              int vexnum, arcnum;     // 顶点数、弧数
          } OLGraph;                  // 空间 O(n+e)
          ```
          - 求度：==出度==沿 firstout 走 tlink 链，==入度==沿 firstin 走 hlink 链，都只需 O(1) 起步、O(度) 数完，克服邻接表求入度困难的缺点
          - 空间复杂度：**O(n+e)**。顶点结点 n 个（每个含 data/firstin/firstout，O(1)）+ 弧结点 e 个（每个含 tailvex/headvex/tlink/hlink/info，O(1)），各占一份
            - ==一条弧只存一个结点==：十字链表是"邻接表（出边）+ 逆邻接表（入边）"的合并，若分开建两套链表需 2n+2e 个结点，十字链表约省一半弧结点空间
            - 对比邻接矩阵 O(n²)：稀疏图（$e \ll n^2$）下优势明显；代价是弧结点含 tlink/hlink 两个指针，指针开销比邻接表略大，但换来入度也能 O(度) 直接求
          - 应用：适合需频繁求入度/出度或做边的增删的有向图；每条弧仅一个结点，无冗余
        - 邻接多重表（无向图专用）：无向图的邻接表改进，==每条边只存一个边结点==（邻接表中无向边要存两遍）
          - 示意图：以无向图 $V_0V_1,\ V_0V_2,\ V_0V_3,\ V_1V_2$ 共 4 条边为例
            （每条边一个结点：ivex 格淡蓝、jvex 格淡红；
            ilink 从 ivex 侧引出=蓝实线，串联同 ivex 的边；
            jlink 从 jvex 侧引出=红虚线，串联同 jvex 的边；
            红 ✕=NULL；firstedge 指向顶点的第一条关联边）

            <svg viewBox="0 0 980 620" xmlns="http://www.w3.org/2000/svg">
              <defs>
                <marker id="arrowI" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#1565c0"/></marker>
                <marker id="arrowJ" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#c62828"/></marker>
                <marker id="arrowF" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#495057"/></marker>
              </defs>
              <rect x="15" y="530" width="950" height="90" rx="8" fill="#f8f9fa" stroke="#ced4da" stroke-width="1"/>
              <text x="32" y="552" font-size="15" font-weight="bold" fill="#333">图例：</text>
              <rect x="82" y="538" width="20" height="18" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/><text x="92" y="551" font-size="10" fill="#1565c0" font-weight="bold">V0</text><text x="106" y="553" font-size="14" font-weight="bold" fill="#333">顶点结点 VexBox（data/firstedge）</text>
              <rect x="400" y="538" width="18" height="18" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/><text x="424" y="553" font-size="14" font-weight="bold" fill="#333">边结点 EBox（ivex/jvex/ilink/jlink/info）</text>
              <line x1="82" y1="572" x2="120" y2="572" stroke="#1565c0" stroke-width="3"/><text x="128" y="577" font-size="14" font-weight="bold" fill="#333">ilink 链（同 ivex）</text>
              <line x1="270" y1="572" x2="308" y2="572" stroke="#c62828" stroke-width="3" stroke-dasharray="5,3"/><text x="316" y="577" font-size="14" font-weight="bold" fill="#333">jlink 链（同 jvex）</text>
              <line x1="500" y1="572" x2="538" y2="572" stroke="#495057" stroke-width="2.5"/><text x="546" y="577" font-size="14" font-weight="bold" fill="#333">firstedge</text>
              <text x="640" y="579" font-size="18" font-weight="bold" fill="#d32f2f">✕</text><text x="660" y="577" font-size="14" font-weight="bold" fill="#333">NULL（红 ✕=空指针）</text>
              <text x="32" y="600" font-size="14" font-weight="bold" fill="#555">每条边只存一个结点：ilink 从 ivex 侧引出（蓝实线）串联同 ivex 的边（如 i=0 链：边(0,1)→(0,2)→(0,3)），jlink 从 jvex 侧引出（红虚线）串联同 jvex 的边（如 j=2 链：边(1,2)→(0,2)）。</text>
              <text x="32" y="617" font-size="14" font-weight="bold" fill="#555">空间 O(n+e)：顶点 n 个 + 边 e 个，每条边仅存一次；对比无向图邻接表（每条边存两遍）约省一半边结点，删边/找关联边也更快。</text>
              <rect x="20" y="15" width="90" height="95" rx="6" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/>
              <line x1="20" y1="70" x2="110" y2="70" stroke="#1565c0" stroke-width="1"/>
              <text x="65" y="51" text-anchor="middle" font-size="16" font-weight="bold" fill="#1565c0">V0</text>
              <text x="65" y="86" text-anchor="middle" font-size="9" font-weight="bold" fill="#495057">firstedge</text>
              <text x="65" y="100" text-anchor="middle" font-size="12" font-weight="bold" fill="#495057">→</text>
              <rect x="20" y="140" width="90" height="95" rx="6" fill="#ffebee" stroke="#c62828" stroke-width="1.5"/>
              <line x1="20" y1="195" x2="110" y2="195" stroke="#c62828" stroke-width="1"/>
              <text x="65" y="176" text-anchor="middle" font-size="16" font-weight="bold" fill="#c62828">V1</text>
              <text x="65" y="211" text-anchor="middle" font-size="9" font-weight="bold" fill="#495057">firstedge</text>
              <text x="65" y="225" text-anchor="middle" font-size="12" font-weight="bold" fill="#495057">→</text>
              <rect x="20" y="265" width="90" height="95" rx="6" fill="#fff9c4" stroke="#f9a825" stroke-width="1.5"/>
              <line x1="20" y1="320" x2="110" y2="320" stroke="#f9a825" stroke-width="1"/>
              <text x="65" y="301" text-anchor="middle" font-size="16" font-weight="bold" fill="#f9a825">V2</text>
              <text x="65" y="336" text-anchor="middle" font-size="9" font-weight="bold" fill="#495057">firstedge</text>
              <text x="65" y="350" text-anchor="middle" font-size="12" font-weight="bold" fill="#495057">→</text>
              <rect x="20" y="390" width="90" height="95" rx="6" fill="#e1bee7" stroke="#6a1b9a" stroke-width="1.5"/>
              <line x1="20" y1="445" x2="110" y2="445" stroke="#6a1b9a" stroke-width="1"/>
              <text x="65" y="426" text-anchor="middle" font-size="16" font-weight="bold" fill="#6a1b9a">V3</text>
              <text x="65" y="461" text-anchor="middle" font-size="9" font-weight="bold" fill="#495057">firstedge</text>
              <text x="65" y="475" text-anchor="middle" font-size="12" font-weight="bold" fill="#495057">→</text>
              <rect x="400" y="15" width="160" height="95" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <rect x="401" y="16" width="68" height="34" rx="3" fill="#e3f2fd"/>
              <rect x="471" y="16" width="68" height="34" rx="3" fill="#ffebee"/>
              <line x1="470" y1="15" x2="470" y2="50" stroke="#e65100" stroke-width="1"/>
              <line x1="400" y1="50" x2="560" y2="50" stroke="#e65100" stroke-width="1"/>
              <line x1="400" y1="85" x2="560" y2="85" stroke="#e65100" stroke-width="1"/>
              <text x="435" y="28" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">ivex</text>
              <text x="505" y="28" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">jvex</text>
              <text x="435" y="43" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">0</text>
              <text x="505" y="43" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">1</text>
              <text x="435" y="66" text-anchor="middle" font-size="9" font-weight="bold" fill="#1565c0">ilink</text>
              <text x="435" y="79" text-anchor="middle" font-size="11" font-weight="bold" fill="#1565c0">↓</text>
              <text x="505" y="66" text-anchor="middle" font-size="9" font-weight="bold" fill="#c62828">jlink</text>
              <text x="505" y="79" text-anchor="middle" font-size="13" font-weight="bold" fill="#d32f2f">✕</text>
              <text x="480" y="93" text-anchor="middle" font-size="9" font-weight="bold" fill="#aaa">info</text>
              <rect x="400" y="140" width="160" height="95" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <rect x="401" y="141" width="68" height="34" rx="3" fill="#e3f2fd"/>
              <rect x="471" y="141" width="68" height="34" rx="3" fill="#ffebee"/>
              <line x1="470" y1="140" x2="470" y2="175" stroke="#e65100" stroke-width="1"/>
              <line x1="400" y1="175" x2="560" y2="175" stroke="#e65100" stroke-width="1"/>
              <line x1="400" y1="210" x2="560" y2="210" stroke="#e65100" stroke-width="1"/>
              <text x="435" y="153" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">ivex</text>
              <text x="505" y="153" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">jvex</text>
              <text x="435" y="168" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">1</text>
              <text x="505" y="168" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">2</text>
              <text x="435" y="191" text-anchor="middle" font-size="9" font-weight="bold" fill="#1565c0">ilink</text>
              <text x="435" y="204" text-anchor="middle" font-size="13" font-weight="bold" fill="#d32f2f">✕</text>
              <text x="505" y="191" text-anchor="middle" font-size="9" font-weight="bold" fill="#c62828">jlink</text>
              <text x="505" y="204" text-anchor="middle" font-size="11" font-weight="bold" fill="#c62828">↓</text>
              <text x="480" y="218" text-anchor="middle" font-size="9" font-weight="bold" fill="#aaa">info</text>
              <rect x="400" y="265" width="160" height="95" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <rect x="401" y="266" width="68" height="34" rx="3" fill="#e3f2fd"/>
              <rect x="471" y="266" width="68" height="34" rx="3" fill="#ffebee"/>
              <line x1="470" y1="265" x2="470" y2="300" stroke="#e65100" stroke-width="1"/>
              <line x1="400" y1="300" x2="560" y2="300" stroke="#e65100" stroke-width="1"/>
              <line x1="400" y1="335" x2="560" y2="335" stroke="#e65100" stroke-width="1"/>
              <text x="435" y="278" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">ivex</text>
              <text x="505" y="278" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">jvex</text>
              <text x="435" y="293" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">0</text>
              <text x="505" y="293" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">2</text>
              <text x="435" y="316" text-anchor="middle" font-size="9" font-weight="bold" fill="#1565c0">ilink</text>
              <text x="435" y="329" text-anchor="middle" font-size="11" font-weight="bold" fill="#1565c0">↓</text>
              <text x="505" y="316" text-anchor="middle" font-size="9" font-weight="bold" fill="#c62828">jlink</text>
              <text x="505" y="329" text-anchor="middle" font-size="13" font-weight="bold" fill="#d32f2f">✕</text>
              <text x="480" y="343" text-anchor="middle" font-size="9" font-weight="bold" fill="#aaa">info</text>
              <rect x="400" y="390" width="160" height="95" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <rect x="401" y="391" width="68" height="34" rx="3" fill="#e3f2fd"/>
              <rect x="471" y="391" width="68" height="34" rx="3" fill="#ffebee"/>
              <line x1="470" y1="390" x2="470" y2="425" stroke="#e65100" stroke-width="1"/>
              <line x1="400" y1="425" x2="560" y2="425" stroke="#e65100" stroke-width="1"/>
              <line x1="400" y1="460" x2="560" y2="460" stroke="#e65100" stroke-width="1"/>
              <text x="435" y="403" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">ivex</text>
              <text x="505" y="403" text-anchor="middle" font-size="9" font-weight="bold" fill="#666">jvex</text>
              <text x="435" y="418" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">0</text>
              <text x="505" y="418" text-anchor="middle" font-size="12" font-weight="bold" fill="#333">3</text>
              <text x="435" y="441" text-anchor="middle" font-size="9" font-weight="bold" fill="#1565c0">ilink</text>
              <text x="435" y="454" text-anchor="middle" font-size="13" font-weight="bold" fill="#d32f2f">✕</text>
              <text x="505" y="441" text-anchor="middle" font-size="9" font-weight="bold" fill="#c62828">jlink</text>
              <text x="505" y="454" text-anchor="middle" font-size="13" font-weight="bold" fill="#d32f2f">✕</text>
              <text x="480" y="468" text-anchor="middle" font-size="9" font-weight="bold" fill="#aaa">info</text>
              <polyline points="401,68 355,68 355,318 401,318" fill="none" stroke="#1565c0" stroke-width="2" marker-end="url(#arrowI)"/>
              <polyline points="401,318 355,318 355,443 401,443" fill="none" stroke="#1565c0" stroke-width="2" marker-end="url(#arrowI)"/>
              <polyline points="539,193 580,193 580,318 539,318" fill="none" stroke="#c62828" stroke-width="2" stroke-dasharray="4,3" marker-end="url(#arrowJ)"/>
              <polyline points="110,100 401,100" fill="none" stroke="#495057" stroke-width="2" marker-end="url(#arrowF)"/>
              <text x="120" y="92" font-size="11" font-weight="bold" fill="#495057">firstedge</text>
              <polyline points="110,225 401,225" fill="none" stroke="#495057" stroke-width="2" marker-end="url(#arrowF)"/>
              <text x="120" y="217" font-size="11" font-weight="bold" fill="#495057">firstedge</text>
              <polyline points="110,350 401,350" fill="none" stroke="#495057" stroke-width="2" marker-end="url(#arrowF)"/>
              <text x="120" y="342" font-size="11" font-weight="bold" fill="#495057">firstedge</text>
              <polyline points="110,475 401,475" fill="none" stroke="#495057" stroke-width="2" marker-end="url(#arrowF)"/>
              <text x="120" y="467" font-size="11" font-weight="bold" fill="#495057">firstedge</text>
              <rect x="780" y="25" width="185" height="360" rx="8" fill="#ffffff" stroke="#adb5bd" stroke-width="1"/>
              <text x="872" y="52" text-anchor="middle" font-size="15" font-weight="bold" fill="#333">原图（4 顶点 4 边）</text>
              <line x1="800" y1="90" x2="800" y2="330" stroke="#495057" stroke-width="1.5"/><text x="788" y="215" text-anchor="end" font-size="10" font-weight="bold" fill="#495057">V0-V1</text>
              <line x1="800" y1="90" x2="935" y2="90" stroke="#495057" stroke-width="1.5"/><text x="867" y="80" text-anchor="middle" font-size="10" font-weight="bold" fill="#495057">V0-V3</text>
              <line x1="800" y1="330" x2="935" y2="330" stroke="#495057" stroke-width="1.5"/><text x="867" y="352" text-anchor="middle" font-size="10" font-weight="bold" fill="#495057">V1-V2</text>
              <line x1="800" y1="90" x2="935" y2="330" stroke="#495057" stroke-width="1.5"/><text x="875" y="205" text-anchor="middle" font-size="10" font-weight="bold" fill="#495057">V0-V2</text>
              <circle cx="800" cy="90" r="24" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/><text x="800" y="95" text-anchor="middle" font-size="14" font-weight="bold" fill="#1565c0">V0</text>
              <circle cx="935" cy="90" r="24" fill="#e1bee7" stroke="#6a1b9a" stroke-width="2"/><text x="935" y="95" text-anchor="middle" font-size="14" font-weight="bold" fill="#6a1b9a">V3</text>
              <circle cx="800" cy="330" r="24" fill="#ffebee" stroke="#c62828" stroke-width="2"/><text x="800" y="335" text-anchor="middle" font-size="14" font-weight="bold" fill="#c62828">V1</text>
              <circle cx="935" cy="330" r="24" fill="#fff9c4" stroke="#f9a825" stroke-width="2"/><text x="935" y="335" text-anchor="middle" font-size="14" font-weight="bold" fill="#f9a825">V2</text>
            </svg>
          - 边结点：==ivex、jvex==（两个端点）、==ilink==（指向下一条依附于 ivex 的边）、==jlink==（指向下一条依附于 jvex 的边）、==info==（权值）
          - 顶点结点：==data==（数据）、==firstedge==（指向第一条依附于该顶点的边）
          ```cpp
          typedef struct EBox {     // 边结点
              int ivex, jvex;       // 边的两个端点
              struct EBox *ilink;   // 指向下一条依附于 ivex 的边
              struct EBox *jlink;   // 指向下一条依附于 jvex 的边
              // InfoType info;      // 权值等附加信息
          } EBox;
          typedef struct VexBox {   // 顶点结点
              char data;
              EBox *firstedge;      // 第一条依附于该顶点的边
          } VexBox;
          ```
          - 空间复杂度：**O(n+e)**（顶点 n 个 data/firstedge + 边 e 个 ivex/jvex/ilink/jlink/info，各一份）；对比无向图邻接表（每条边要存两遍）约省一半边结点空间，且删边只需改两端指针
          - 优点：删边、找某顶点所有关联边方便；每条边仅存一次，节省空间、避免重复修改
        - 对比表格
          | 存储结构 | 空间复杂度(有向) | 空间复杂度(无向) | 求度 | 判相邻 | 找邻边 | 删顶点 | 删边 | 遍历(DFS/BFS) | 表示是否唯一 | 适合 |
          |---|---|---|---|---|---|---|---|---|---|---|
          | 邻接矩阵 | O(n²) | O(n²)（对称，可只存上/下三角省一半） | 无向/有向 O(n) | O(1) | O(n)（扫一行，==较方便==） | O(n²)（删行列整体重构，==不方便==） | O(1)（直接置 0，==方便==） | O(n²) | ==唯一== | 稠密图 |
          | 邻接表 | O(n+e) | O(n+2e)（每条边存 2 个边表结点） | 无向 O(1)、有向入度 O(n+e) | O(度) | O(度)（顺着边表走，==方便==） | O(n+e)（删顶点表项并清理各边表，==较麻烦==） | O(度)（链表删除，==较方便==） | O(n+e) | 不唯一 | 稀疏图 |
          | 十字链表 | O(n+e) | —（不适用于无向图） | 出度/入度均 O(度) | O(度)（沿出边链） | O(度)（出边走 firstout/tlink，入边走 firstin/hlink，==方便==） | O(n+e)（同时清理出、入两套链，==较麻烦==） | O(1)（改 tlink、hlink 前驱指针，==方便==） | O(n+e) | 不唯一 | 有向图，需频繁求入度出度 |
          | 邻接多重表 | —（不适用于有向图） | O(n+e) | O(度) | O(度) | O(度)（沿 firstedge 边链，==方便==） | O(n+e)（删顶点并清理其边链，==较麻烦==） | O(1)（改两端顶点的 ilink/jlink，==方便==） | O(n+e) | 不唯一 | 无向图，删边/找关联边方便 |
        - ==找邻边/删改是否方便==：==找邻边==——矩阵 O(n) 扫一行（简单但慢）、三种链表结构都 O(度) 顺着链走（快，且十字链表入边/出边、多重表从任一端点都能找）；==删顶点==——矩阵 O(n²) 重构最差、链表结构 O(n+e)（要清理关联边，十字链表要清两套链、多重表要清边链两端）；==删边==——矩阵 O(1) 置 0、十字链表与邻接多重表 O(1) 改前驱指针最方便（边只存一份、一次改完），邻接表 O(度) 需先查找
        - ==空间复杂度分有向/无向==：邻接矩阵有无向都 O(n²)，但无向图矩阵对称、可压缩存一半；邻接表==无向图每条边在两端顶点各存一个边表结点（共 2e 个），有向图每条弧只存一个边表结点（e 个）==，故无向记 O(n+2e)、有向记 O(n+e)；十字链表==仅用于有向图==（n 顶点结点 + e 弧结点）；邻接多重表==仅用于无向图==（n 顶点结点 + e 边结点）
        - ==表示是否唯一==：邻接矩阵==唯一确定==（顶点编号固定则矩阵唯一）；邻接表、十字链表、邻接多重表均==不唯一==——链表内结点次序可任意（取决于插入顺序），同一张图可有多种等价表示，但表示的图唯一
        - 复杂度分析要点
          - ==邻接矩阵==：空间固定 O(n²)，与边数无关；判相邻 O(1)、找邻边 O(n)；无向图矩阵==对称==，可只存上三角省一半空间；遍历全图 O(n²)（边密集时 n² 与 n+e 同量级，故稠密图用矩阵）
          - ==邻接表==：空间 O(n+e)，随边数增长（注意：==无向图每条边要存两遍，实际为 O(n+2e)==）；判相邻需遍历链表 O(度)；有向图求==入度==需遍历所有顶点表 O(n+e)；遍历全图 O(n+e)（每条边只走一次，故稀疏图用邻接表）
          - 选择原则：边数 $e \approx n^2$ 用邻接矩阵，$e \ll n^2$ 用邻接表；顶点多边少（稀疏）时邻接表空间优势明显
        - 优缺点对比
          - ==邻接矩阵==
            - 优点：判相邻 O(1)、求度/找邻边实现简单（数组下标直接访问）；结构清晰易实现；方便用矩阵运算（如 $A^k$ 求路径数）
            - 缺点：空间 O(n²) 固定浪费，稀疏图大量存 0；增删顶点需整体改动矩阵；无向图矩阵冗余（对称存两遍，可优化存三角）
          - ==邻接表==
            - 优点：空间 O(n+e) 随边数伸缩，稀疏图省空间；方便快速找某点的所有邻边 O(度)；增删边方便（链表插入/删除）
            - 缺点：判相邻需遍历链表 O(度) 较慢；求有向图入度困难 O(n+e)；链表指针域额外开销（每条边多存 next），结构较复杂、实现易错
      - 基本操作
        - 图的 ADT 基本操作（教材常用）
          - ==顶点操作==
            - LocateVex(G,v)：按值定位顶点下标，O(n)
            - GetVex / PutVex：读 / 改顶点值
            - FirstAdjVex / NextAdjVex：依次取 v 的第一个 / 下一个邻边，配合遍历找邻边（==FirstNeighbor/NextNeighbor 即 FirstAdjVex/NextAdjVex 的别名==，见查询操作）
          - ==结构操作==
            - InsertVex / DeleteVex：插入 / 删除顶点
            - ==AddEdge / DeleteEdge==：加边 / 删边（无向图常用叫法）
            - InsertArc / DeleteArc：插入 / 删除弧（有向图常用叫法，与 AddEdge/DeleteEdge 本质相同，只是习惯用词不同）
            - CreateGraph / DestroyGraph：建图 / 销毁图
          - ==查询操作==
            - 判空 / 判满
            - 求顶点数 / 边数
            - 求某顶点的度
            - ==Adjacent(G,v,w)==：判相邻，v、w 之间是否有边/弧（也叫 Edge / ExistEdge）
            - ==GetEdgeValue(G,v,w)==：读取边 (v,w) 的权值（无边返回 ∞ 或约定值；邻接表需先沿边表找到该边）
            - ==SetEdgeValue(G,v,w,val)==：设置边 (v,w) 的权值（带权图/网图用；邻接表需先找到该边再改）
            - ==Neighbors(G,v)==：找 v 的所有邻点，返回邻点集合/数组（与 FirstAdjVex/NextAdjVex 等价，只是批量返回）
            - ==FirstNeighbor(G,x)==：返回 x 的第一个邻接顶点，无邻接顶点或 x 不存在则返回 -1（与 FirstAdjVex 等价，王道教材叫法）
            - ==NextNeighbor(G,x,y)==：返回 x 的邻接顶点中 ==y 之后的下一个==邻接顶点；y 是 x 的最后一个邻接顶点或无则返回 -1（与 NextAdjVex 等价，王道教材叫法）
        - 各结构下基本操作的复杂度速查（与对比表格一致）
          | 操作 | 邻接矩阵 | 邻接表 | 十字链表 | 邻接多重表 |
          |---|---|---|---|---|
          | 判相邻 | O(1) | O(度) | O(度) | O(度) |
          | 求度 | O(n) | 无向 O(1)、有向入度 O(n+e) | 出度/入度均 O(度) | O(度) |
          | 找邻边 | O(n) | O(度) | O(度) | O(度) |
          | 插边/删边 | O(1) | O(度) | O(1) | O(1) |
          | 插顶点 | O(n)（扩行列） | O(1)（表尾插入） | O(1) | O(1) |
          | 删顶点 | O(n²)（整体重构） | O(n+e) | O(n+e) | O(n+e) |
        - 典型实现示例（无向图）
          ```cpp
          /* ============ 邻接矩阵（完整） ============ */
          // 建图：读 n 个顶点、e 条边
          void CreateGraph(MGraph &G, int n, int e) {
              G.vexnum = n; G.arcnum = e;
              for (int i = 0; i < n; i++) std::cin >> G.Vex[i];          // 读顶点
              for (int i = 0; i < n; i++)
                  for (int j = 0; j < n; j++) G.Edge[i][j] = 0;          // 矩阵清零
              for (int k = 0; k < e; k++) {
                  int i, j; std::cin >> i >> j;                          // 读一条边 (i,j)
                  G.Edge[i][j] = G.Edge[j][i] = 1;                       // 无向图对称置 1
              }                                                          // O(n²+e)
          }
          // 判相邻 + 加边 + 删边
          bool Adjacent(MGraph G, int v, int w) { return G.Edge[v][w] != 0; }   // O(1)
          bool Edge(MGraph G, int i, int j) { return G.Edge[i][j] != 0; }        // O(1)
          void AddEdge(MGraph &G, int i, int j) { G.Edge[i][j] = G.Edge[j][i] = 1; G.arcnum++; } // O(1)
          void DeleteEdge(MGraph &G, int i, int j) { G.Edge[i][j] = G.Edge[j][i] = 0; G.arcnum--; } // O(1)
          void InsertArc(MGraph &G, int i, int j) { AddEdge(G, i, j); }          // 有向图叫法，本质同 AddEdge
          // 读/写边权：带权图（网）中 Edge 存权值；无权图权值即 1
          int GetEdgeValue(MGraph G, int v, int w) { return G.Edge[v][w]; }   // O(1)，无边约定返回 0/∞
          void SetEdgeValue(MGraph &G, int v, int w, int val) {               // O(1)
              G.Edge[v][w] = G.Edge[w][v] = val;                             // 无向图对称赋值
          }
          // 求顶点 v 的度（无向图：扫一行）
          int Degree(MGraph G, int v) {
              int cnt = 0;
              for (int j = 0; j < G.vexnum; j++) cnt += G.Edge[v][j];   // O(n)
              return cnt;
          }
          // 找 v 的第一个/下一个邻点：配合遍历
          int FirstAdjVex(MGraph G, int v) {
              for (int j = 0; j < G.vexnum; j++) if (G.Edge[v][j]) return j; // O(n)
              return -1;
          }
          int FirstNeighbor(MGraph G, int x) { return FirstAdjVex(G, x); }   // 别名，等价
          // NextNeighbor：返回 x 的邻点中 y 之后的下一个（从 y+1 列继续扫）
          int NextNeighbor(MGraph G, int x, int y) {
              for (int j = y + 1; j < G.vexnum; j++)
                  if (G.Edge[x][j]) return j;                               // O(n)
              return -1;                                                    // 无下一个邻点
          }
          int NextAdjVex(MGraph G, int v, int w) { return NextNeighbor(G, v, w); } // 别名，等价
          // Neighbors：收集 v 的所有邻点（无向图扫第 v 行即可）
          int Neighbors(MGraph G, int v, int res[]) {
              int k = 0;
              for (int j = 0; j < G.vexnum; j++)
                  if (G.Edge[v][j]) res[k++] = j;                        // O(n)
              return k;                                                  // 返回邻点个数
          }
          // 删顶点：删除下标 v 的行列（后面的行列整体前移），O(n²)
          void DeleteVex(MGraph &G, int v) {
              for (int i = v; i < G.vexnum - 1; i++) G.Vex[i] = G.Vex[i + 1];
              for (int i = v; i < G.vexnum - 1; i++)                       // 行前移
                  for (int j = 0; j < G.vexnum; j++) G.Edge[i][j] = G.Edge[i + 1][j];
              for (int j = v; j < G.vexnum - 1; j++)                       // 列前移
                  for (int i = 0; i < G.vexnum; i++) G.Edge[i][j] = G.Edge[i][j + 1];
              G.vexnum--;
          }

          /* ============ 邻接表（完整） ============ */
          // 建图：n 个顶点、e 条边（头插法，边表逆序）
          void CreateGraph(ALGraph &G, int n, int e) {
              G.vexnum = n; G.arcnum = e;
              for (int i = 0; i < n; i++) { std::cin >> G.vertices[i].data; G.vertices[i].first = NULL; }
              for (int k = 0; k < e; k++) {
                  int i, j; std::cin >> i >> j;                            // 读一条边 (i,j)
                  ArcNode *p = new ArcNode; p->adjvex = j;                 // 无向图插两端
                  p->next = G.vertices[i].first; G.vertices[i].first = p;
                  p = new ArcNode; p->adjvex = i;
                  p->next = G.vertices[j].first; G.vertices[j].first = p;
              }                                                            // O(n+e)
          }
          // Adjacent 判相邻（无向图只需查一端；有向图沿弧尾查出边）
          bool Adjacent(ALGraph G, int v, int w) {
              for (ArcNode *p = G.vertices[v].first; p; p = p->next)
                  if (p->adjvex == w) return true;                         // O(度)
              return false;
          }
          // 求顶点 v 的度（无向图）
          int Degree(ALGraph G, int v) {
              int cnt = 0;
              for (ArcNode *p = G.vertices[v].first; p; p = p->next) cnt++; // O(度)
              return cnt;
          }
          // 找 v 的第一个邻点（配合 DFS/BFS 用）
          int FirstAdjVex(ALGraph G, int v) {
              return G.vertices[v].first ? G.vertices[v].first->adjvex : -1; // O(1)
          }
          int FirstNeighbor(ALGraph G, int x) { return FirstAdjVex(G, x); }  // 别名，等价
          // NextNeighbor：返回 x 的邻点中 y 之后的下一个（沿边表找到 y 后继续走）
          int NextNeighbor(ALGraph G, int x, int y) {
              ArcNode *p = G.vertices[x].first;
              while (p && p->adjvex != y) p = p->next;                      // 先找到 y
              if (p && p->next) return p->next->adjvex;                     // O(度)
              return -1;                                                    // y 是最后一个或无
          }
          int NextAdjVex(ALGraph G, int v, int w) { return NextNeighbor(G, v, w); } // 别名，等价
          // 读/写边权：邻接表需先沿边表找到该边（ArcNode 中增 info/weight 域存权值）
          int GetEdgeValue(ALGraph G, int v, int w) {                        // O(度)
              for (ArcNode *p = G.vertices[v].first; p; p = p->next)
                  if (p->adjvex == w) return p->weight;                      // 找到返回权值
              return INF;                                                    // 无边返回约定值 INF
          }
          void SetEdgeValue(ALGraph &G, int v, int w, int val) {             // O(度)
              for (ArcNode *p = G.vertices[v].first; p; p = p->next)
                  if (p->adjvex == w) { p->weight = val; return; }           // 找到即改
              // 边不存在：可报错或自动补插（此处略）
          }
          // Neighbors：收集 v 的所有邻点（沿边表走一遍）
          int Neighbors(ALGraph G, int v, int res[]) {
              int k = 0;
              for (ArcNode *p = G.vertices[v].first; p; p = p->next)
                  res[k++] = p->adjvex;                                     // O(度)
              return k;                                                  // 返回邻点个数
          }
          // 加边 (i,j)：无向图两端各插一个边表结点（头插法）
          void AddEdge(ALGraph &G, int i, int j) {
              ArcNode *p = new ArcNode; p->adjvex = j;
              p->next = G.vertices[i].first; G.vertices[i].first = p;      // 头插 O(1)
              p = new ArcNode; p->adjvex = i;
              p->next = G.vertices[j].first; G.vertices[j].first = p;
              G.arcnum++;
          }
          void InsertArc(ALGraph &G, int i, int j) { AddEdge(G, i, j); }   // 有向图叫法，本质同 AddEdge
          // 删边 (i,j)：无向图需从 i、j 两个边表各摘一次
          void DeleteArc(ALGraph &G, int i, int j) {
              ArcNode *p = G.vertices[i].first, *pre = NULL;
              while (p && p->adjvex != j) { pre = p; p = p->next; }        // 先找到
              if (p) {                                                     // O(度)
                  if (pre) pre->next = p->next; else G.vertices[i].first = p->next;
                  delete p;
              }
              p = G.vertices[j].first; pre = NULL;                         // 再删 j 表里的 i
              while (p && p->adjvex != i) { pre = p; p = p->next; }
              if (p) {
                  if (pre) pre->next = p->next; else G.vertices[j].first = p->next;
                  delete p;
              }
              G.arcnum--;
          }
          ```
        - ==Adjacent 各结构实现思路==：矩阵直接查 `Edge[v][w]` O(1)；邻接表沿 v 的边表找 w（有向图沿 firstout/tlink 出边链）O(度)；十字链表沿 firstout 出边链找 w O(度)；邻接多重表沿 firstedge 边链看 ivex/jvex 是否等于 w O(度)
        - ==Neighbors 各结构实现思路==：矩阵扫第 v 行收集非零列 O(n)；邻接表沿 v 边表收集 adjvex O(度)；十字链表收集出边走 firstout/tlink、入边走 firstin/hlink O(度)；邻接多重表沿 firstedge 边链收集另一端（ivex/jvex 中不等于 v 的那个）O(度)。==返回集合即度的大小==，与求度/FirstAdjVex 同源
        - 选择原则：判相邻为主/边密集 → 邻接矩阵；需频繁增删边、求度、找邻边 → 链式结构；==无向图删边 → 邻接多重表 O(1)、有向图求入度 → 十字链表 O(度)==，这是两种改进结构各自的用武之地
      - 遍历
        - ==深度优先搜索 DFS==（类似树的先序遍历，递归 / 栈实现，不依赖 STL）
          ```cpp
          #define MaxVertexNum 100
          int visited[MaxVertexNum];                 // 访问标记数组（0/1，全局）
          int visit(int v) { /* 访问顶点 v 的操作，按需实现 */ return 0; }

          // DFS 从顶点 v 出发的连通分量遍历
          void DFS(ALGraph G, int v) {
              ArcNode *p;
              visit(v);
              visited[v] = 1;                        // 访问后标记
              for (p = G.vertices[v].first; p; p = p->next)
                  if (!visited[p->adjvex])
                      DFS(G, p->adjvex);             // 递归访问未访问的邻点
          }   // 时间 O(n+e)（邻接表）/ O(n^2)（邻接矩阵）；空间 O(n)（递归栈）

          // DFS 遍历全图（处理非连通：对每个未访问顶点都调用一次）
          void DFSTraverse(ALGraph G) {
              int i;
              for (i = 0; i < G.vexnum; i++) visited[i] = 0;   // 标记清零
              for (i = 0; i < G.vexnum; i++)
                  if (!visited[i]) DFS(G, i);                  // 遍历每个连通分量
          }   // 对非连通图生成 ==生成森林==
          ```
        - ==广度优先搜索 BFS==（类似树的层序遍历，数组循环队列实现，不依赖 STL）
          ```cpp
          // BFS 从顶点 v 出发的连通分量遍历
          void BFS(ALGraph G, int v) {
              int queue[MaxVertexNum];               // 数组实现循环队列
              int front = 0, rear = 0;               // 队空条件：front == rear
              ArcNode *p;
              visit(v);
              visited[v] = 1;
              queue[rear] = v;                       // 入队
              rear = (rear + 1) % MaxVertexNum;
              while (front != rear) {                // 队不空
                  int u = queue[front];              // 出队
                  front = (front + 1) % MaxVertexNum;
                  for (p = G.vertices[u].first; p; p = p->next)
                      if (!visited[p->adjvex]) {
                          visit(p->adjvex);
                          visited[p->adjvex] = 1;
                          queue[rear] = p->adjvex;   // 入队
                          rear = (rear + 1) % MaxVertexNum;
                      }
              }
          }   // 时间 O(n+e) / O(n^2)；空间 O(n)（队列）

          // BFS 遍历全图（处理非连通，思路同 DFSTraverse）
          void BFSTraverse(ALGraph G) {
              int i;
              for (i = 0; i < G.vexnum; i++) visited[i] = 0;
              for (i = 0; i < G.vexnum; i++)
                  if (!visited[i]) BFS(G, i);
          }
          ```
        - 非连通图遍历结果边构成==生成森林==；连通图（从一个顶点出发）则得==生成树==
      - 生成树与生成森林
        - ==生成树==：连通图的==包含全部顶点的极小连通子图==，$n$ 个顶点、==$n-1$ 条边==；加一条边必成回路，减一条边必不连通（==极大无回路、极小连通==）
        - ==广度优先生成树==：由 BFS 遍历产生的生成树。遍历过程中==每个顶点首次入队所经过的那条边==（从出队顶点指向该顶点）构成树边，共 $n-1$ 条
          - 树根 = BFS 起点；树上从根到顶点 u 的路径 = ==原图中根到 u 的最短路径（按边数计）==
          - 由数组循环队列实现，层序推进，故生成树==高度较小==（相对 DFS 生成树更"宽"）
          - ==不唯一==：起点不同、或邻接表中边表结点次序不同，都会得到不同的广度优先生成树
        - ==深度优先生成树==：由 DFS 遍历产生，树边是==递归深入首次访问未访问顶点所经过的边==；非连通图多次调用 DFS 得到==生成森林==
        - 两者对比
          | 对比项 | 深度优先生成树 | 广度优先生成树 |
          |---|---|---|
          | 产生方式 | DFS 递归深入（栈） | BFS 层序推进（队列） |
          | 树边 | 首次递归访问所经的边 | 首次入队所经的边 |
          | 形态 | 树高较大、偏"深" | 树高较小、偏"宽" |
          | 等价用途 | 判回路、求连通分量、拓扑排序 | ==求无权图单源最短路径（按边数）== |
          | 唯一性 | 不唯一（依赖起点与边表次序） | 不唯一（依赖起点与边表次序） |
        - 说明：==只有连通图才有生成树==，非连通图对应==生成森林==（每个连通分量一棵树）；$n$ 顶点图的生成森林边数为 $n-c$（$c$ 为连通分量数）
      - 应用
        - ==最小生成树 MST==：连通无向带权图的极小生成子图（$n$ 顶点、$n-1$ 边、权值和最小，不唯一）
          - ==Prim（加点）==：任选起点，每次并入"到已选点集距离最近"的顶点；$O(n^2)$，适合稠密图
          - ==Kruskal（加边）==：按权值从小到大选边，用并查集判断不构成回路；$O(e\log e)$，适合稀疏图
        - ==最短路径==
          - 适用情况速查
            | 算法 | 问题类型 | ==有权图== | ==无权图== | 负权边 | ==负权回路== | 时间复杂度 |
            |---|---|---|---|---|---|---|
            | BFS | 单源 | ==不支持== | ==支持==（等价边权全 1） | 不支持 | 不支持 | $O(n+e)$ |
            | Dijkstra | 单源 | ==支持==（仅非负权） | 支持（边权全 1） | ==不支持==（结果错误） | ==不支持==（结果错误） | $O(n^2)$ |
            | Floyd | 多源 | ==支持== | 支持 | 支持 | ==不支持==（结果无效；对角元 $\text{dist}[i][i]<0$ 可辅助判断） | $O(n^3)$ |
            | Bellman-Ford | 单源 | ==支持== | 支持 | ==支持== | ==能检测==（第 $n$ 轮仍可松弛即存在负环） | $O(ne)$ |
            - ==负权回路（负环）==：==环上边权之和为负==，沿环绕行一圈总权值减小；源点可达时无限绕行使路径权值和 ==趋向 $-\infty$==，==最短路径不存在==
            - ==负权边 ≠ 负权回路==：有负权边不一定有负环；最短路径上不可能有负环，也==不可能有重复顶点==；故无负环时最短路径最多 $n-1$ 条边（Bellman-Ford 松弛 $n-1$ 轮的依据）
          - ==BFS==（==仅无权图==单源）：$O(n+e)$；==层号即最短距离==（按边数计），见广度优先生成树
            - ==为什么带权图不行==：BFS 按"边数最少"分层，假设每条边代价相同；带权时边数少的路径总权未必最小（反例：1 条权 100 的边 vs 3 条权 1 的边）
          - ==Dijkstra==（单源，一个起点到其余各点）：贪心，每次确定一个最短路径顶点
            - ==适用有权图（非负权）==；也可用于无权图（等价于边权全为 1）
            - ==不能含负权边==：贪心基于"已确定顶点的距离不再变小"，负权会使已出队的顶点距离被后续更新，破坏正确性
            - $O(n^2)$（稠密图适用）；堆优化 $O(e\log n)$（稀疏图适用）
          - ==Floyd==（多源，任意两点之间）：动态规划，逐步允许中间顶点
            - ==适用有权图==（含负权边），也适用无权图
            - ==允许负权==，但==图中不能有负环==（负环上路径可无限变小，最短路径无意义）
            - $O(n^3)$；可同时求任意两点间最短路径长度与中转点
          - ==Bellman-Ford==（单源）：对==所有边==松弛 $n-1$ 轮
            - ==允许负权边==，是唯一能处理负权的单源算法；第 $n$ 轮若仍能松弛则说明==存在负环==
            - $O(ne)$，效率低于 Dijkstra，仅在有负权边时使用
          - 代码实现（C/C++ 通用写法，邻接矩阵存带权图；$n$ 顶点、$e$ 边）
            ```cpp
            #define INF 0x3f3f3f3f                    // 无穷大（不可达）
            #define MAXV 100
            typedef struct {
                int Edge[MAXV][MAXV];                 // 邻接矩阵，Edge[i][j] = 边权（无边为 INF）
                int vexnum, arcnum;
            } MGraph;
            ```
          - BFS 求无权图单源最短距离（$O(n+e)$，邻接表版）
            ```cpp
            // dist[] 存起点 v0 到各点的最短边数（不可达为 -1），path[] 存前驱
            void BFS_MIN_Distance(ALGraph G, int v0, int dist[], int path[]) {
                int queue[MAXV], front = 0, rear = 0;
                ArcNode *p;
                int i;
                for (i = 0; i < G.vexnum; i++) { dist[i] = -1; path[i] = -1; }
                dist[v0] = 0;
                queue[rear++] = v0;                   // 起点入队
                while (front < rear) {
                    int u = queue[front++];
                    for (p = G.vertices[u].first; p; p = p->next) {
                        int w = p->adjvex;
                        if (dist[w] == -1) {          // 未访问
                            dist[w] = dist[u] + 1;    // 层号即最短距离
                            path[w] = u;              // 记录前驱
                            queue[rear++] = w;
                        }
                    }
                }
            }
            ```
          - Dijkstra（单源，非负权，$O(n^2)$）
            ```cpp
            // dist[]：v0 到各点最短路径长度；path[]：前驱顶点（回溯路径）；vis[]：是否已确定
            void Dijkstra(MGraph G, int v0, int dist[], int path[]) {
                int vis[MAXV];                        // vis[i]=1 表示 i 的最短距离已确定
                int i, j, u, min;
                for (i = 0; i < G.vexnum; i++) {      // 初始化
                    vis[i] = 0;                       // 初始都不确定
                    dist[i] = G.Edge[v0][i];          // 直达距离
                    path[i] = (dist[i] < INF) ? v0 : -1;
                }
                vis[v0] = 1; dist[v0] = 0; path[v0] = -1;
                for (i = 1; i < G.vexnum; i++) {      // 每轮确定一个顶点，共 n-1 轮
                    min = INF; u = -1;
                    for (j = 0; j < G.vexnum; j++)    // 选未确定中距离最小的 u
                        if (!vis[j] && dist[j] < min) { min = dist[j]; u = j; }
                    if (u == -1) break;               // 剩余顶点均不可达
                    vis[u] = 1;                       // 确定 u（并入最终集合）
                    for (j = 0; j < G.vexnum; j++)    // 用 u 松弛其余顶点
                        if (!vis[j] && dist[u] + G.Edge[u][j] < dist[j]) {
                            dist[j] = dist[u] + G.Edge[u][j];
                            path[j] = u;
                        }
                }
            }   // 每轮 O(n) 选最小 + O(n) 松弛 → O(n^2)
            // 注：语义上的 final 集合此处用 vis[] 表示，因为 final 是 C++11 关键字，不能作标识符
            ```
          - Floyd（多源，允许负权不可有负环，$O(n^3)$）
            ```cpp
            // dist[i][j]：i 到 j 的最短长度；path[i][j]：i→j 路径上 j 的前驱（-1 表示直达）
            void Floyd(MGraph G, int dist[][MAXV], int path[][MAXV]) {
                int i, j, k;
                for (i = 0; i < G.vexnum; i++)        // 初始化为邻接矩阵
                    for (j = 0; j < G.vexnum; j++) {
                        dist[i][j] = G.Edge[i][j];
                        path[i][j] = (i != j && dist[i][j] < INF) ? i : -1;
                    }
                for (k = 0; k < G.vexnum; k++)        // 逐步允许 k 作为中间点
                    for (i = 0; i < G.vexnum; i++)
                        for (j = 0; j < G.vexnum; j++)
                            if (dist[i][k] + dist[k][j] < dist[i][j]) {
                                dist[i][j] = dist[i][k] + dist[k][j];
                                path[i][j] = path[k][j];
                            }
            }   // 三重循环必须 k 在最外层（动态规划按阶段推进）
            ```
          - Bellman-Ford（单源，允许负权、可判负环，$O(ne)$）
            ```cpp
            // 返回 1 表示成功；返回 0 表示存在从 v0 可达的负环
            typedef struct { int a, b, w; } Edge;     // 边集数组：a→b 权 w
            int BellmanFord(MGraph G, Edge edges[], int v0, int dist[], int path[]) {
                int i, k, a, b, w, flag;
                for (i = 0; i < G.vexnum; i++) { dist[i] = INF; path[i] = -1; }
                dist[v0] = 0;
                for (k = 1; k < G.vexnum; k++) {      // 对所有边松弛 n-1 轮
                    flag = 0;
                    for (i = 0; i < G.arcnum; i++) {
                        a = edges[i].a; b = edges[i].b; w = edges[i].w;
                        if (dist[a] < INF && dist[a] + w < dist[b]) {
                            dist[b] = dist[a] + w;
                            path[b] = a;
                            flag = 1;
                        }
                    }
                    if (!flag) return 1;              // 本轮无松弛，提前结束
                }
                for (i = 0; i < G.arcnum; i++) {      // 第 n 轮：仍能松弛则有负环
                    a = edges[i].a; b = edges[i].b; w = edges[i].w;
                    if (dist[a] < INF && dist[a] + w < dist[b]) return 0;
                }
                return 1;
            }
            ```
          - 选用原则：==无权图求最短距离 → BFS==（最快）；==非负权 → Dijkstra==；==含负权边 → Bellman-Ford==；==需任意两点间 → Floyd==
        - ==有向无环图 DAG 的应用==（AOV 网、AOE 网、描述表达式，三者均==要求图无环==）
          - ==DAG==（Directed Acyclic Graph）：==无环的有向图==；==有环则拓扑排序/关键路径均无法进行==（AOV、AOE 网的定义本身即要求无环）
          - ==拓扑排序==（==AOV 网==，Activity On Vertex）：==顶点表示活动==，==有向边表示活动的先后制约关系==（$v_i \to v_j$ 表示 $v_i$ 必须先于 $v_j$ 完成）
            - 算法：每轮取一个==入度为 0== 的顶点输出，并删去其所有出边（后继顶点入度减 1）；重复至空
            - ==结果不唯一==（入度为 0 的顶点可能多个）；==有环则无法拓扑排序==（剩余顶点入度均非 0）
            - ==判环方法==：拓扑排序输出的顶点数 ==少于图顶点总数 → 图中存在环==
            - 时间复杂度 $O(n+e)$；基于邻接表实现，需维护入度数组与栈/队列
          - ==逆拓扑排序==（==出度为 0 优先==）：拓扑排序的"反向版本"，每轮取==出度为 0== 的顶点输出，并删去其所有入边（前驱顶点出度减 1）
            - 等价说法：==将拓扑序列逆序输出==，或对图的==所有边反向后做普通拓扑排序==
            - 实现：基于==逆邻接表==（存入边）维护出度数组，或对==原图做 DFS==，按==顶点==退栈先后==记录，得到的==逆序==即为拓扑序列==
            - ==结果同样不唯一==；有环时同样无法完成
            - ==用途==：==关键路径中求 $vl$（事件最迟发生时间）==必须沿逆拓扑序从汇点倒推；也可用于求"哪些活动能影响某事件"等逆向分析问题
            - 时间复杂度 $O(n+e)$
          - ==关键路径==（==AOE 网==，Activity On Edge）：==顶点表示事件==、==有向边表示活动==、==边权 ==$d$== 表示活动的持续时间==（即完成该活动所需时间，也记作 $\text{dut}$）；通常==一个源点（入度 0，工程开始）、一个汇点（出度 0，工程结束）==
            - 核心量（活动 $a_i$ 由弧 $\langle v_j, v_k\rangle$ 表示，其持续时间为 $d$）
              | 量 | 含义 | 求法 |
              |---|---|---|
              | ==$d$== | ==活动的持续时间==（弧的权值） | 题目给出 |
              | $ve(j)$ | 事件 $v_j$ 的==最早==发生时间 | 从源点按==拓扑序==正向求：$ve(j)=\max\{ve(i)+d_{ij}\}$ |
              | $vl(k)$ | 事件 $v_k$ 的==最迟==发生时间 | 从汇点按==逆拓扑序==倒推：$vl(k)=\min\{vl(j)-d_{kj}\}$ |
              | $e(i)$ | 活动 $a_i$ 的==最早开始==时间 | $e(i)=ve(j)$（==弧尾事件的 ve==） |
              | $l(i)$ | 活动 $a_i$ 的==最迟开始==时间 | $l(i)=vl(k)-d$（==弧头事件的 vl 减去持续时间==） |
              | $l(i)-e(i)$ | 活动的==时间余量== | 余量为 0 ⇒ 关键活动 |
            - ==易混辨析：$d$ ≠ 时间余量==（两者是完全不同的量，数值上也无必然关系）
              | 对比 | ==$d$（持续时间）== | ==$l-e$（时间余量）== |
              |---|---|---|
              | 含义 | 完成该活动==需要花==多少时间 | 该活动==可以推迟多久开工==而不影响总工期 |
              | 来源 | 题目给定的弧权，==固定不变== | 由 $ve$/$vl$ 推算得出 |
              | 作用 | 参与计算 $ve$、$vl$、$l$ | 判定==关键活动==（为 0 即关键） |
              - 举例：某活动 $d=3$（要干 3 天），$e=5$、$l=6$ ⇒ 时间余量 $=6-5=1$（可推迟 1 天开工，第 9 天完成，工期不变）；此处 $d=3$ 与余量 $=1$ 无关
              - ==关键活动余量为 0==（一刻不能拖）；==非关键活动余量 > 0==（有缓冲）
            - 初值：$ve(\text{源点})=0$；$vl(\text{汇点})=ve(\text{汇点})$（==汇点最迟 = 最早==，总工期不变）
            - ==余量 $l-e=0$ 的活动为==关键活动====，关键路径上所有活动均为关键活动
            - ==关键路径 = 从源点到汇点的==最长路径==（决定最短工期）；缩短工期只能==缩短关键活动==（且关键路径可能变为多条）
            - 时间复杂度 $O(n+e)$；需先在 DAG 上做==拓扑排序==（求 ve）+ ==逆拓扑排序==（求 vl）
          - ==描述表达式==（含公共子式的算术表达式）：用 DAG 描述，==共享公共子表达式==以节省存储空间
            - 为什么用 DAG 而不是二叉树
              | 对比 | 二叉树描述表达式 | ==DAG 描述表达式== |
              |---|---|---|
              | 结构 | 每个运算符/操作数一个结点 | 公共子式==只存一份==，被多个父结点共享 |
              | 重复子式 | ==重复出现、各存各的== | ==合并为一个顶点==，多个入边指向它 |
              | 顶点数 | 随表达式长度线性增长 | ==更少==（等于不同子式数 + 不同操作数个数） |
              | 求值 | 可能重复计算相同子式 | ==可共享计算结果==，避免重复计算 |
            - 经典例子：==$((a+b)*(b*(c+d))+(c+d)*e)*((c+d)*e)$==
              - 二叉树：$(c+d)$ 出现 2 次、$(c+d)*e$ 出现 2 次，均重复存储
              - DAG：$(c+d)$ 与 $(c+d)*e$ ==各合并为一个顶点==，被两处父结点共同指向
            - 构建方法：==自底向上==逐层生成（对表达式树后序/递归），每生成一个子表达式前先检查==是否已存在"运算符 + 左运算对象 + 右运算对象"三者完全相同==的顶点
              - 若存在 → ==不再新建，令本结点指针指向该已有顶点==（实现共享）
              - 若不存在 → 新建顶点
              - 故 DAG 中==同一顶点可有多个前驱（入度 > 1）==，这是与表达式树（每结点入度恒为 1）的关键区别
            - 结构特征：==叶子顶点 = 操作数==（无出边）；==内部顶点 = 运算符==（出边指向其运算对象或子表达式顶点）；==无环==
            - 考点：给定表达式画 DAG 并指出哪些子式被共享；求顶点/边数；与表达式二叉树对比空间节省；DAG 上求值可复用子式结果
          - 三者对比
            | 对比项 | AOV 网 | AOE 网 | 描述表达式 |
            |---|---|---|---|
            | 顶点含义 | ==活动== | ==事件== | ==运算符或操作数== |
            | 边含义 | 活动的先后制约 | ==活动==（带权=持续时间） | 运算符→运算对象 |
            | 是否带权 | 通常不带权 | ==带权== | 不带权 |
            | 求解目标 | 拓扑序列（可行执行顺序） | ==关键路径、最短工期== | 表达式的值 / 共享子式 |
            | 共同前提 | ==均为 DAG，有环则无解== | | |
    - 6 查找
      - 查找的基本概念
        - ==查找==：在数据集合中寻找满足某种条件的数据元素的过程（常见条件：关键字等于给定值）
        - ==查找表==：同一类型数据元素构成的集合（可进行查找、插入、删除等操作）
          - ==静态查找表==：只做==查找==操作，不增删（顺序查找、折半查找、散列查找）
          - ==动态查找表==：查找的同时可能==插入/删除==（二叉排序树、平衡二叉树、B 树、散列）
        - ==关键字==：标识数据元素的数据项的值；==主关键字==可唯一标识、==次关键字==可能对应多个元素
        - ==平均查找长度 ASL==（==衡量查找算法效率的核心指标==）：为确定某元素位置所进行的==关键字比较次数的期望值==
          $$\text{ASL}=\sum_{i=1}^{n} P_i C_i$$
          - $P_i$ = 查找第 $i$ 个元素的概率（==等概率==时 $P_i=\frac{1}{n}$）；$C_i$ = 找到第 $i$ 个元素所需的==比较次数==
          - ==查找成功 ASL==（元素在表中）与==查找失败 ASL==（元素不在表中）==必须分别计算==，考点常只问其一，务必看清题干问哪个
            - ==成功==：对==表中的 $n$ 个元素==各自比较次数求平均，==分母为 $n$==
              $$\text{ASL}_{\text{成功}}=\sum_{i=1}^{n} P_i C_i \quad(\text{等概率 }=\frac{1}{n}\sum_{i=1}^{n} C_i)$$
            - ==失败==：对所有==可能的失败情况==（==失败结点==，通常共 $n+1$ 种）各自比较次数求平均，==分母为失败情况数==
              $$\text{ASL}_{\text{失败}}=\sum_{j} P_j C'_j \quad(\text{等概率 }=\frac{1}{\text{失败情况数}}\sum_{j} C'_j)$$
            - ==两者分母不同==（$n$ vs 失败情况数），这是最容易算错的地方
          - 常见算法的成功/失败 ASL
            | 算法 | 成功 ASL | 失败 ASL |
            |---|---|---|
            | ==顺序查找== | $\frac{n+1}{2}$ | $n$（无哨兵）/ $n+1$（含哨兵判定） |
            | ==折半查找== | $\approx\log_2(n+1)-1$（按判定树层号加权） | 按==失败结点父层==加权（满树时 $=\lceil\log_2(n+1)\rceil$） |
            | ==分块查找== | $\frac{b+1}{2}+\frac{s+1}{2}$（索引顺序） | 块内需==比完 $s$ 个==才判失败 |
            | ==散列表== | 拉链 $1+\frac{\alpha}{2}$ | 拉链 $\approx\alpha$；线性探测 $\frac12\left(1+\frac{1}{(1-\alpha)^2}\right)$ |
          - ==ASL 越小，查找效率越高==；ASL 同时反映时间复杂度量级
      - ==顺序查找==（线性查找，适用于==顺序表或链表==，元素可无序）
        - 思想：从头到尾逐个比较关键字，相等则查找成功
        - ==哨兵优化==：在下标 0（或 n）处预置待查关键字作为哨兵，==省去每轮的下标越界判断==，循环内只比较关键字
          ```cpp
          // 顺序查找（下标 0 置哨兵），返回下标；返回 0 表示查找失败
          int Search_Seq(int a[], int n, int key) {
              a[0] = key;                       // 哨兵
              int i = n;                        // 从后往前
              while (a[i] != key) i--;
              return i;                         // 0 即失败
          }   // 时间 O(n)
          ```
        - ASL（$n$ 个元素、等概率）
          - ==查找成功==：$\text{ASL}=\frac{1+2+\cdots+n}{n}=\frac{n+1}{2}$，即 $O(n)$
          - ==查找失败==：需比较 $n+1$ 次（比完整个表 + 哨兵），$\text{ASL}=n+1$
        - 优缺点：==对存储结构无要求==（顺序表、链表皆可）、==元素不必有序==、插入删除方便；但 ==$n$ 大时效率低==
      - ==折半查找==（二分查找，==仅适用于==有序的==顺序表==，不能用于链表）
        - 思想：与中间元素比较，相等则成功；否则按大小在左/右半区继续，区间逐步折半
          ```cpp
          // 折半查找（升序表），返回下标；返回 -1 表示查找失败
          int Search_Bin(int a[], int n, int key) {
              int low = 0, high = n - 1, mid;
              while (low <= high) {             // 区间非空
                  mid = (low + high) / 2;
                  if (a[mid] == key) return mid;
                  else if (a[mid] < key) low = mid + 1;   // 去右半区
                  else high = mid - 1;                     // 去左半区
              }
              return -1;
          }   // 时间 O(log2 n)
          ```
        - ==判定树==：折半查找过程可画成一棵==平衡二叉判定树==
          - 结点 = 表中元素，==树高 $h=\lceil\log_2(n+1)\rceil$==（表中元素个数为 $n$）
          - 判定树==平衡==（任意两结点层次差 $\le 1$），但==不一定是满二叉树==；失败结点为方形外部结点
          - 某元素的==比较次数 = 它在判定树中的层数==
        - ASL（==必须分成功与失败分别计算==，$n$ 为表中元素个数）
          - ==查找成功==：$\text{ASL}_{\text{成功}}=\frac{1}{n}\sum_{i=1}^{n} l_i$（$l_i$ = 第 $i$ 个元素在判定树中的==层数==，根为第 1 层）
            - 判定树为==满二叉树==（$n=2^h-1$）时精确值：
              $$\text{ASL}_{\text{成功}}=\frac{1}{n}\left(1\times 1+2\times 2+3\times 4+\cdots+h\times 2^{h-1}\right)=\frac{n+1}{n}\log_2(n+1)-1$$
            - $n$ 较大时近似：$\text{ASL}_{\text{成功}}\approx\log_2(n+1)-1$，即 $O(\log_2 n)$
          - ==查找失败==：比较到==判定树的失败结点==（方形外部结点）为止，比较次数 ==失败结点父结点所在层数==
            - 判定树为满二叉树时：失败结点共 $n+1$ 个，均在第 $h+1$ 层，故
              $$\text{ASL}_{\text{失败}}=\frac{(n+1)\cdot h}{n+1}=h=\lceil\log_2(n+1)\rceil$$
            - 非满时需按判定树==逐个失败结点==按其父层加权求和（==常考手工计算==）
          - ==成功与失败的比较次数都 $\le$ 树高 $h=\lceil\log_2(n+1)\rceil$==，故复杂度均为 $O(\log_2 n)$
          - 举例（$n=11$，元素下标 $1\sim 11$，判定树高 4）：各层结点数 1、2、4、4
            - ==成功==：$\text{ASL}=\dfrac{1\times1+2\times2+3\times4+4\times4}{11}=\dfrac{33}{11}=3$（==各层结点数 × 层号==求和 ÷ $n$）
            - ==失败==：共 $n+1=12$ 个失败结点——==4 个==挂在==第 3 层==结点（如 a[1] 的左空孩子，比较 3 次）、==8 个==挂在==第 4 层==结点（4 个叶结点各 2 个空孩子，比较 4 次）
              $$\text{ASL}_{\text{失败}}=\frac{4\times3+8\times4}{12}=\frac{44}{12}=\frac{11}{3}$$
            - ==结论==：失败 ASL 分子是 ==失败结点个数 × 其父层号== 之和，分母是 ==失败结点总数 $n+1$==
        - 优缺点：==效率高==；但==要求有序 + 顺序存储==，==插入删除需移动元素== $O(n)$，故==适合静态查找表==
        - 注意：折半查找==不一定比顺序查找快==（$n$ 很小时，顺序查找的常数因子更小）
      - ==分块查找==（索引顺序查找,一般选择题不考代码，兼顾顺序查找的"插入删除方便"与折半查找的"高效"
        - 结构：把表分成若干==块==，==块内无序、块间有序==（第 $i$ 块的最大关键字 < 第 $i+1$ 块的最小关键字）；另建==索引表==记录每块的==最大关键字==与==块起始地址==
        - 查找过程：==先查索引表==（确定所在块，顺序或折半）→ ==再在块内顺序查找==
        - ASL（$n$ 个元素、分 $b$ 块、每块 $s$ 个，$n=b\cdot s$；==成功与失败要分别算==）
          - ==查找成功==：ASL = ==索引表的平均查找长度== + ==块内的平均查找长度==
            - 索引==顺序==查找索引表：$\text{ASL}_{\text{成功}}=\dfrac{b+1}{2}+\dfrac{s+1}{2}$
            - 索引==折半==查找索引表：$\text{ASL}_{\text{成功}}=\lceil\log_2(b+1)\rceil+\dfrac{s+1}{2}$
            - 记忆：前半是==定块==代价、后半是==块内顺序找==代价
          - ==查找失败==（元素不在表中）
            - 情形一：==索引表中即可判定不属于任何块==（如待查值大于所有块最大关键字）
              - 索引顺序查：比较 $b$ 次（查完整个索引表）；索引折半查：比较 $\lceil\log_2(b+1)\rceil$ 次
            - 情形二：==落入某一块内但块中无此元素==（最常见考法）
              - ==索引查找 + 块内查完 $s$ 个元素==：索引顺序查时 $\text{ASL}_{\text{失败}}=\dfrac{b+1}{2}+s$
              - 若还要求==走出块尾==再判失败，则再加 1（按题目约定，需注意==是否计算越界判断==）
            - ==注意==：块内无序 ⇒ 判定"该块没有"必须==比完块内全部 $s$ 个元素==，这是与折半查找失败的关键差异
          - ==最优分块==：取 $s=\sqrt{n}$（即 $b=\sqrt{n}$）时成功 ASL 最小，$\text{ASL}_{\min}\approx\sqrt{n}+1$
      - 树型查找（BST / AVL 详见"4 数与二叉树"，此处只记查找效率）
        - ==二叉排序树 BST==：查找效率==取决于树的形态==
          - 最好：==平衡==时树高 $\approx\log_2 n$，查找 $O(\log_2 n)$
          - 最坏：插入序列==有序==时==退化成单支链表==，树高 $n$，查找 $O(n)$
          - ==平均==查找长度与判定树同数量级时 $O(\log_2 n)$
        - ==平衡二叉树 AVL==：通过旋转保持平衡，==树高恒为== $O(\log_2 n)$，查找==稳定== $O(\log_2 n)$（避免 BST 退化）
      - ==B 树与 B+ 树==（多路平衡查找树，==适合磁盘等外存查找==，减少 I/O 次数）
        - ==$m$ 阶 B 树==的定义（$m$ 为结点的==最大分支数==）
          - 每个结点==最多 $m$ 棵子树==、==最多 $m-1$ 个关键字==
          - ==除根结点外==，所有非叶结点==至少 $\lceil m/2\rceil$ 棵子树==、==至少 $\lceil m/2\rceil-1$ 个关键字==
          - 若==根结点不是叶子==，则==至少 2 棵子树==
          - 所有==叶结点在同一层==，且==不带信息==（代表查找失败的==外部结点/失败结点==）
          - 结点内关键字==递增有序==；$k_i$ 两侧的指针所指子树的关键字范围介于相邻关键字之间
        - 高度与关键字数
          - $n$ 个关键字的 $m$ 阶 B 树，高度范围：$\log_m(n+1)\le h\le \log_{\lceil m/2\rceil}\frac{n+1}{2}+1$
          - ==B 树的"高度"通常不计最底层失败结点==（注意题干约定）
        - ==B+ 树==（B 树的变体，==数据库索引常用==）
          - 结点的==子树个数 = 关键字个数==（B 树为关键字数 + 1）
          - ==所有关键字都出现在叶结点==，叶结点按关键字顺序用==指针链成链表==，支持==顺序查找==
          - ==非叶结点仅作索引==（只含子树中最大/最小关键字），==不存储实际记录==
          - 查找==必须走到叶结点==，路径长度稳定；而 B 树==可能在非叶结点命中即结束==
        - B 树与 B+ 树对比
          | 对比项 | B 树 | ==B+ 树== |
          |---|---|---|
          | 关键字与子树数 | 关键字数 = 子树数 − 1 | ==关键字数 = 子树数== |
          | 关键字分布 | 分布在各层结点，==不重复== | ==全部在叶结点==，非叶层==重复出现作索引== |
          | 查找终点 | 命中即停，==路径长度不定== | ==必须到叶结点==，路径长度固定 |
          | 顺序查找 | 不支持（需中序遍历整树） | ==支持==（叶结点链表） |
          | 适用场景 | 单次随机查找 | ==数据库索引、范围查询== |
        - B 树的插入与删除（考点：结点==关键字个数超出==上界或==低于下界==时的处理）
          - 插入：先插入到叶结点；若关键字数 $>m-1$ 则==分裂==（中间关键字上移，可能使父结点继续分裂，直到根，==树高 +1==）
          - 删除：若删除后关键字数 $<\lceil m/2\rceil-1$ 则==借位==（向兄弟借）或==合并==（与兄弟合并，父结点关键字下移，可能使树高 −1）
          - 插入实例（3 阶，上界 2 个关键字）：依次插入 $\{1,2,3,4,5,6,7\}$，演示==叶结点上溢分裂==与==向上传播使树高 +1==
            - 插入 $1,2$：根结点 $[1,2]$（2 个关键字，合法）
            - 插入 $3$：叶将变 $[1,2,3]$（$3>2$ 上溢）⇒ ==分裂==：中位数 $2$ 上移为根，左右各成叶 $[1]$、$[3]$；此时 根$[2]$ 子女 $[1]$、$[3]$
            - 插入 $4,5$：落到右子树；$[3]\to[3,4]$（合法），再插 $5$ 变 $[3,4,5]$ 上溢 ⇒ 中位数 $4$ 上移，父 $[2]$ 收 $4$ 成 $[2,4]$（合法），右子分裂为 $[3]$、$[5]$；此时 根$[2,4]$ 子女 $[1]$、$[3]$、$[5]$
            - 插入 $6$：最右子 $[5]\to[5,6]$（合法）
            - 插入 $7$：最右子 $[5,6]$ 加 $7$ 变 $[5,6,7]$ 上溢 ⇒ 中位数 $6$ 上移；父 $[2,4]$ 收 $6$ 变 $[2,4,6]$ 也上溢 ⇒ ==父结点继续分裂==：中位数 $4$ 上移为==新根==，原父分裂为 $[2]$、$[6]$；最终 根$[4]$ 子女 $[2]$、$[6]$，其中 $[2]$ 子女 $[1]$、$[3]$，$[6]$ 子女 $[5]$、$[7]$
            - 要点：==插入只在叶结点发生==；上溢从叶向父逐层==分裂==，直到==根分裂==才使==树高 +1==（本例根分裂 2 次，树高 +2）

              <svg viewBox="0 0 980 540" xmlns="http://www.w3.org/2000/svg">
                <rect width="100%" height="100%" fill="#ffffff"/>
                <text x="247" y="32" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">插入 1,2：根 [1,2]</text>
                <text x="737" y="32" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">插入 3：首次分裂，根 [2]</text>
                <text x="247" y="282" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">插入 4,5：根 [2,4]</text>
                <text x="737" y="282" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">插入 6,7：根 [4]（树高 +1）</text>
                <rect x="212" y="113" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
                <text x="230" y="130" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">1</text>
                <text x="264" y="130" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">2</text>
                <line x1="737" y1="112" x2="640" y2="168" stroke="#495057" stroke-width="1.2"/>
                <line x1="737" y1="112" x2="834" y2="168" stroke="#495057" stroke-width="1.2"/>
                <rect x="702" y="78" width="70" height="34" rx="4" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
                <text x="737" y="95" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">2</text>
                <rect x="605" y="168" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
                <text x="640" y="185" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">1</text>
                <rect x="799" y="168" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
                <text x="834" y="185" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">3</text>
                <line x1="247" y1="362" x2="130" y2="418" stroke="#495057" stroke-width="1.2"/>
                <line x1="247" y1="362" x2="247" y2="418" stroke="#495057" stroke-width="1.2"/>
                <line x1="247" y1="362" x2="364" y2="418" stroke="#495057" stroke-width="1.2"/>
                <rect x="212" y="328" width="70" height="34" rx="4" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
                <text x="230" y="345" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">2</text>
                <text x="264" y="345" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">4</text>
                <rect x="95" y="418" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
                <text x="130" y="435" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">1</text>
                <rect x="212" y="418" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
                <text x="247" y="435" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">3</text>
                <rect x="329" y="418" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
                <text x="364" y="435" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">5</text>
                <line x1="737" y1="337" x2="640" y2="383" stroke="#495057" stroke-width="1.2"/>
                <line x1="737" y1="337" x2="834" y2="383" stroke="#495057" stroke-width="1.2"/>
                <line x1="640" y1="417" x2="600" y2="453" stroke="#495057" stroke-width="1.2"/>
                <line x1="640" y1="417" x2="680" y2="453" stroke="#495057" stroke-width="1.2"/>
                <line x1="834" y1="417" x2="795" y2="453" stroke="#495057" stroke-width="1.2"/>
                <line x1="834" y1="417" x2="875" y2="453" stroke="#495057" stroke-width="1.2"/>
                <rect x="702" y="303" width="70" height="34" rx="4" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
                <text x="737" y="320" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">4</text>
                <rect x="605" y="383" width="70" height="34" rx="4" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
                <text x="640" y="400" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">2</text>
                <rect x="799" y="383" width="70" height="34" rx="4" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
                <text x="834" y="400" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">6</text>
                <rect x="565" y="453" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
                <text x="600" y="470" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">1</text>
                <rect x="645" y="453" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
                <text x="680" y="470" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">3</text>
                <rect x="760" y="453" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
                <text x="795" y="470" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">5</text>
                <rect x="840" y="453" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
                <text x="875" y="470" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">7</text>
                <text x="490" y="520" text-anchor="middle" font-size="13" fill="#666">实线描边 = 分支节点（有子结点）　虚线描边 = 叶子节点（无子结点）</text>
              </svg>
          - 删除实例（3 阶，用最小树演示==借位==与==合并使树高 −1==）：
            - 起始（树高 1）：根 [4]，两叶子子女 [1,2]、[5,6]
            - 删除 5：[5,6] ⇒ [6]（1 关键字，合法）
            - 删除 6：叶子 [6] 空（0<最小 1）；左兄弟 [1,2] 有 2 关键字（>最小，可借）→ ==借位（旋转）==：父关键字 4 下移填进 [6] ⇒ [6]=[4]；兄弟 [1,2] 最大关键字 2 上移为父新关键字 ⇒ 父 [2]、兄弟 [1]；此时 根[2]，子女 [1]、[4]
            - 删除 1：叶子 [1] 空；右兄弟 [4] 仅 1 关键字（=最小，不能借）→ ==合并==：父关键字 2 下移，[1](空)+[2]+[4] ⇒ 叶子 [2,4]（2 关键字）；根 [2] 失唯一关键字、仅剩 1 子女 [2,4] ⇒ ==该子女提升为新根==，树高 1→0
            - 最终：单一根 [2,4]（一个叶子结点）

              <svg viewBox="0 0 980 540" xmlns="http://www.w3.org/2000/svg">
              <defs>
                <marker id="arrowDel" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#495057"/></marker>
              </defs>
              <rect width="100%" height="100%" fill="#ffffff"/>
              <text x="247" y="32" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">起始（树高1）：根 [4]，子女 [1,2]、[5,6]</text>
              <text x="737" y="32" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">删除 5：[5,6] → [6]</text>
              <text x="247" y="282" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">删除 6：借位（旋转）→ 根 [2]</text>
              <text x="737" y="282" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">删除 1：合并 → 根 [2,4]（树高 1→0）</text>
              <line x1="247" y1="114" x2="130" y2="170" stroke="#495057" stroke-width="1.2"/>
              <line x1="247" y1="114" x2="364" y2="170" stroke="#495057" stroke-width="1.2"/>
              <rect x="212" y="80" width="70" height="34" rx="4" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <text x="247" y="97" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">4</text>
              <rect x="95" y="170" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
              <text x="130" y="187" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">1</text>
              <text x="164" y="187" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">2</text>
              <rect x="329" y="170" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
              <text x="364" y="187" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">5</text>
              <text x="398" y="187" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">6</text>
              <line x1="737" y1="114" x2="640" y2="170" stroke="#495057" stroke-width="1.2"/>
              <line x1="737" y1="114" x2="834" y2="170" stroke="#495057" stroke-width="1.2"/>
              <rect x="702" y="80" width="70" height="34" rx="4" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <text x="737" y="97" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">4</text>
              <rect x="605" y="170" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
              <text x="640" y="187" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">1</text>
              <text x="674" y="187" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">2</text>
              <rect x="799" y="170" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
              <text x="834" y="187" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">6</text>
              <line x1="247" y1="364" x2="130" y2="420" stroke="#495057" stroke-width="1.2"/>
              <line x1="247" y1="364" x2="364" y2="420" stroke="#495057" stroke-width="1.2"/>
              <rect x="212" y="330" width="70" height="34" rx="4" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <text x="247" y="347" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">2</text>
              <rect x="95" y="420" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
              <text x="130" y="437" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">1</text>
              <rect x="329" y="420" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
              <text x="364" y="437" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">4</text>
              <rect x="702" y="330" width="70" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5" stroke-dasharray="5,3"/>
              <text x="737" y="347" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">2</text>
              <text x="771" y="347" text-anchor="middle" dominant-baseline="central" font-size="14" font-weight="bold" fill="#333">4</text>
              <text x="490" y="520" text-anchor="middle" font-size="13" fill="#666">实线描边 = 分支节点（有子结点）　虚线描边 = 叶子节点（无子结点）</text>
              </svg>
            - ==实例对照==：同一组关键字 $\{1,2,3,4,5,6,7,8,9,10\}$ 分别建 ==3 阶 B 树==与 ==3 阶 B+ 树==
          - 3 阶的约束：结点==最多 3 棵子树、2 个关键字==；非根结点==至少 2 棵子树、1 个关键字==

            <svg viewBox="0 0 980 620" xmlns="http://www.w3.org/2000/svg">
              <defs>
                <marker id="arrowBp" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M 0 0 L 10 5 L 0 10 z" fill="#495057"/></marker>
              </defs>
              <rect x="15" y="18" width="450" height="255" rx="8" fill="#f8f9fa" stroke="#ced4da" stroke-width="1"/>
              <text x="240" y="42" text-anchor="middle" font-size="16" font-weight="bold" fill="#e65100">3 阶 B 树（关键字分布在各层）</text>
              <rect x="180" y="58" width="120" height="34" rx="4" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <text x="215" y="80" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">4</text>
              <text x="265" y="80" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">8</text>
              <line x1="240" y1="68" x2="240" y2="92" stroke="#e65100" stroke-width="1"/>
              <line x1="165" y1="92" x2="360" y2="92" stroke="#495057" stroke-width="1"/>
              <line x1="195" y1="92" x2="195" y2="112" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <line x1="240" y1="92" x2="240" y2="112" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <line x1="330" y1="92" x2="330" y2="112" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <rect x="155" y="112" width="80" height="34" rx="4" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/>
              <text x="180" y="134" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">1</text>
              <text x="215" y="134" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">2</text>
              <line x1="200" y1="122" x2="200" y2="134" stroke="#1565c0" stroke-width="1"/>
              <rect x="280" y="112" width="80" height="34" rx="4" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/>
              <text x="305" y="134" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">6</text>
              <text x="340" y="134" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">7</text>
              <line x1="325" y1="122" x2="325" y2="134" stroke="#1565c0" stroke-width="1"/>
              <line x1="140" y1="180" x2="440" y2="180" stroke="#495057" stroke-width="1"/>
              <line x1="180" y1="146" x2="180" y2="180" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <line x1="215" y1="146" x2="215" y2="180" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <line x1="305" y1="146" x2="305" y2="180" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <line x1="340" y1="146" x2="340" y2="180" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <rect x="150" y="180" width="110" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5"/>
              <text x="170" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">3</text>
              <text x="205" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">5</text>
              <rect x="290" y="180" width="110" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5"/>
              <text x="310" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">9</text>
              <text x="345" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">10</text>
              <text x="30" y="235" font-size="13" font-weight="bold" fill="#555">要点：查 8 在根结点命中即停（1 次 I/O）；查 3 需走根→叶（3 次 I/O）</text>
              <text x="30" y="255" font-size="13" font-weight="bold" fill="#555">每个关键字只出现一次；叶层方框为关键字，下方横线为指针</text>
              <rect x="500" y="18" width="465" height="255" rx="8" fill="#f8f9fa" stroke="#ced4da" stroke-width="1"/>
              <text x="732" y="42" text-anchor="middle" font-size="16" font-weight="bold" fill="#6a1b9a">3 阶 B+ 树（关键字全在叶结点）</text>
              <rect x="650" y="58" width="160" height="34" rx="4" fill="#f3e5f5" stroke="#6a1b9a" stroke-width="1.5"/>
              <text x="690" y="80" text-anchor="middle" font-size="14" font-weight="bold" fill="#6a1b9a">4</text>
              <text x="760" y="80" text-anchor="middle" font-size="14" font-weight="bold" fill="#6a1b9a">8</text>
              <text x="782" y="80" font-size="10" fill="#6a1b9a">索引</text>
              <line x1="730" y1="68" x2="730" y2="92" stroke="#6a1b9a" stroke-width="1"/>
              <line x1="645" y1="92" x2="880" y2="92" stroke="#495057" stroke-width="1"/>
              <line x1="690" y1="92" x2="690" y2="112" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <line x1="775" y1="92" x2="775" y2="112" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <line x1="860" y1="92" x2="860" y2="112" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <rect x="640" y="112" width="100" height="34" rx="4" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <text x="665" y="134" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">2</text>
              <text x="715" y="134" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">4</text>
              <rect x="760" y="112" width="100" height="34" rx="4" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <text x="785" y="134" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">6</text>
              <text x="835" y="134" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">8</text>
              <rect x="880" y="112" width="60" height="34" rx="4" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
              <text x="910" y="134" text-anchor="middle" font-size="14" font-weight="bold" fill="#333">10</text>
              <line x1="620" y1="180" x2="955" y2="180" stroke="#495057" stroke-width="1"/>
              <line x1="665" y1="146" x2="665" y2="180" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <line x1="715" y1="146" x2="715" y2="180" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <line x1="785" y1="146" x2="785" y2="180" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <line x1="835" y1="146" x2="835" y2="180" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <line x1="910" y1="146" x2="910" y2="180" stroke="#495057" stroke-width="1.2" marker-end="url(#arrowBp)"/>
              <rect x="600" y="180" width="60" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5"/>
              <text x="615" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">1</text>
              <text x="645" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">2</text>
              <rect x="672" y="180" width="60" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5"/>
              <text x="687" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">3</text>
              <text x="717" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">4</text>
              <rect x="744" y="180" width="60" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5"/>
              <text x="759" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">5</text>
              <text x="789" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">6</text>
              <rect x="816" y="180" width="60" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5"/>
              <text x="831" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">7</text>
              <text x="861" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">8</text>
              <rect x="888" y="180" width="60" height="34" rx="4" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5"/>
              <text x="903" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">9</text>
              <text x="933" y="202" text-anchor="middle" font-size="13" font-weight="bold" fill="#333">10</text>
              <text x="515" y="230" font-size="13" font-weight="bold" fill="#555">叶结点间用链表相连（绿色虚线），支持顺序查找与范围查询</text>
              <text x="515" y="252" font-size="13" font-weight="bold" fill="#555">查 8 也必须走到叶结点，路径长度固定（3 次 I/O）</text>
              <line x1="662" y1="197" x2="670" y2="197" stroke="#2e7d32" stroke-width="2" stroke-dasharray="3,2"/>
              <line x1="734" y1="197" x2="742" y2="197" stroke="#2e7d32" stroke-width="2" stroke-dasharray="3,2"/>
              <line x1="806" y1="197" x2="814" y2="197" stroke="#2e7d32" stroke-width="2" stroke-dasharray="3,2"/>
              <line x1="878" y1="197" x2="886" y2="197" stroke="#2e7d32" stroke-width="2" stroke-dasharray="3,2"/>
              <rect x="15" y="290" width="950" height="300" rx="8" fill="#ffffff" stroke="#adb5bd" stroke-width="1"/>
              <text x="490" y="318" text-anchor="middle" font-size="16" font-weight="bold" fill="#333">两棵树的结构对照（同一组关键字 1~10）</text>
              <text x="35" y="348" font-size="14" font-weight="bold" fill="#333">B 树：</text>
              <text x="105" y="348" font-size="14" fill="#555">根 [4, 8]；第二层 [1,2]、[6,7]；第三层（叶）[3,5]、[9,10]　——共 3 层</text>
              <text x="105" y="372" font-size="14" fill="#555">关键字 4、8 在根结点，其余 8 个分布在下层，每个关键字只出现 1 次</text>
              <text x="105" y="396" font-size="14" fill="#555">非叶结点的关键字同时也是实际记录，命中即返回，故查找路径长度不定</text>
              <text x="35" y="428" font-size="14" font-weight="bold" fill="#333">B+ 树：</text>
              <text x="105" y="428" font-size="14" fill="#555">根 [4, 8]（索引）；第二层 [2,4]、[6,8]、[10]（索引）；第三层（叶）[1,2] [3,4] [5,6] [7,8] [9,10]</text>
              <text x="105" y="452" font-size="14" fill="#555">叶结点包含全部 10 个关键字，非叶层的 4、8、2、6、10 重复出现，仅作索引不存记录</text>
              <text x="105" y="476" font-size="14" fill="#555">查找必须到叶结点，所有关键字查找路径等长（均为 3 层），I/O 次数稳定</text>
              <text x="35" y="510" font-size="14" font-weight="bold" fill="#333">关键差异一眼看懂：</text>
              <rect x="105" y="520" width="18" height="18" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/><text x="132" y="535" font-size="14" fill="#555">= 索引层（B+ 树不存记录）</text>
              <rect x="330" y="520" width="18" height="18" fill="#c8e6c9" stroke="#2e7d32" stroke-width="1.5"/><text x="357" y="535" font-size="14" fill="#555">= 叶结点（B+ 树存全部关键字 + 记录）</text>
              <rect x="660" y="520" width="18" height="18" fill="#f3e5f5" stroke="#6a1b9a" stroke-width="1.5"/><text x="687" y="535" font-size="14" fill="#555">= B+ 树非叶索引层</text>
              <text x="35" y="565" font-size="14" font-weight="bold" fill="#c62828">结论：B 树结点存记录（查得快但路径不定），B+ 树记录全在叶层（路径等长、支持顺序与范围查询）</text>
            </svg>
          - 对照小结
            | 观察点 | ==3 阶 B 树== | ==3 阶 B+ 树== |
            |---|---|---|
            | 查找 8 | ==根结点命中即停==，1 次 I/O | ==必须到叶结点==，3 次 I/O |
            | 查找路径 | 各关键字==路径长度不定== | ==所有关键字等长==（均 3 层） |
            | 关键字总数 | 10 个（==各出现一次==） | 叶层 10 个 + 非叶层==重复 5 个== |
            | 非叶结点 | ==存记录== | ==仅索引，不存记录== |
            | 范围查询 [3,7] | 需==中序遍历==整树 | 沿叶链表==扫一段==即可 |
            | 相同阶下 | 结点可容纳==更多分支==（关键字占一格子） | 非叶层==关键字更小==、同样结点能放==更多索引项== ⇒ ==树更矮== |
      - ==散列表==（Hash 表，==关键字与存储地址直接映射==，理想情况 $O(1)$）
        - 基本概念
          - ==散列函数==：$\text{Addr}=H(key)$，把关键字映射为存储地址
          - ==冲突/同义词==：不同关键字映射到==同一地址==（$H(k_1)=H(k_2)$），这两个关键字互为==同义词==；==冲突不可避免==，只能==减少==并==妥善处理==
          - ==装填因子== $\alpha=\frac{\text{表中记录数}}{\text{散列表长度}}$；==$\alpha$ 越大越易冲突==，查找效率越低（通常取 $\alpha\approx 0.7$ 左右）
        - ==散列函数的构造方法==
          | 方法 | 公式/做法 | 适用与特点 |
          |---|---|---|
          | ==直接定址法== | $H(key)=a\cdot key+b$ | 关键字==连续==；==无冲突==，但空间浪费大 |
          | ==除留余数法== | $H(key)=key \bmod p$ | ==最常用==；$p$ 取==不大于表长的最大质数==，冲突少且分布均匀 |
          | ==数字分析法== | 取关键字中==分布均匀==的若干位 | 已知关键字各位分布规律时 |
          | ==平方取中法== | 取 $key^2$ 的==中间几位== | 关键字各位分布不均时，平方后中间位受全体影响 |
          | ==折叠法== | 分割后==叠加求和== | 关键字位数很多时 |
        - ==冲突处理方法==
          - ==开放定址法==：$H_i=(H(key)+d_i)\bmod m$，$d_i$ 为增量序列（==表未满时总能找到位置==，但==不能随便物理删除==）
            | 方法 | 增量 $d_i$ | 特点 |
            |---|---|---|
            | ==线性探测法== | $0,1,2,\dots,m-1$ | 实现简单；但易产生==聚集（堆积）==，同义词与非同义词争夺同一位置，查找链变长 |
            | ==平方探测法==（二次探测） | $0^2,1^2,-1^2,2^2,-2^2,\dots$ | ==减轻聚集==；但==不能探测到表中所有位置==（表长 $m$ 为 $4k+3$ 的质数时可探测全部） |
            | ==双散列法== | $i\times H_2(key)$ | 用第二个散列函数生成步长，==分布最均匀== |
            | ==伪随机序列法== | 伪随机数序列 | 借助随机数 |
            - ==注意==：开放定址法删除元素只能做==删除标记==（逻辑删除），否则会==截断后续同义词的查找路径==
          - ==拉链法==（链接法/链地址法）：把==所有同义词==存在==同一个单链表==中，散列表存各链表头指针
            - ==无聚集现象==；==删除方便==（直接改指针）；结点空间==动态分配==；但指针有额外空间开销
        - 查找效率（==成功与失败分别计算==，$\alpha$ 为装填因子）
          - ==查找成功==（理论近似值）
            - ==拉链法==：$\text{ASL}_{\text{成功}}\approx 1+\dfrac{\alpha}{2}$
            - ==开放定址（线性探测）==：$\text{ASL}_{\text{成功}}\approx \dfrac{1}{2}\left(1+\dfrac{1}{1-\alpha}\right)$
          - ==查找失败==（探测至==空位置/空指针==为止）
            - ==拉链法==：$\text{ASL}_{\text{失败}}\approx \alpha$（在空链表上比较 0 次，需按各链表长度加权；==若约定比较一次空指针则为 $\alpha+e^{-\alpha}$==）
            - ==开放定址（线性探测）==：$\text{ASL}_{\text{失败}}\approx \dfrac{1}{2}\left(1+\dfrac{1}{(1-\alpha)^2}\right)$
          - ==结论==：ASL 只与==装填因子 $\alpha$== 有关，与表长 $m$ 无直接关系；==$\alpha$ 越小 ASL 越小==，故散列表==不宜装得太满==
          - ==考试常用做法==：不套公式，而是==对每个关键字逐一数比较次数==求平均（成功：装入每个元素所需探测次数 / $n$；失败：从==各地址==出发探测到空位的次数 / $m$）
        - 优缺点：==理想 $O(1)$== 查找、插入、删除；但==关键字无序==（不支持顺序查找与范围查询）、有==冲突开销==、需==预先估计表长==
      - 查找算法对比
        | 查找方法 | 存储要求 | 有序要求 | 查找复杂度 | 插入删除 | 适用 |
        |---|---|---|---|---|---|
        | ==顺序查找== | 顺序表/链表 | 无 | $O(n)$ | $O(1)$（表尾/链表） | 任何表，==$n$ 小== |
        | ==折半查找== | ==顺序表== | ==必须有序== | $O(\log_2 n)$ | $O(n)$（移动元素） | ==静态==查找表 |
        | ==分块查找== | 顺序表/链表 + 索引 | ==块间有序== | $O(\sqrt{n})$ | 块内方便 | 折中方案 |
        | ==BST 查找== | 链式 | 树形有序 | 平均 $O(\log_2 n)$、==最坏 $O(n)$== | $O(\log_2 n)$ | ==动态==查找表 |
        | ==AVL 查找== | 链式 | 树形有序 | ==稳定== $O(\log_2 n)$ | $O(\log_2 n)$ | ==动态==查找表 |
        | ==B/B+ 树== | 多路平衡 | 结点内有序 | $O(\log_m n)$ | $O(\log_m n)$ | ==磁盘等外存、数据库索引== |
        | ==散列表== | 数组(+链) | 无 | ==理想 $O(1)$==、取决于 $\alpha$ | ==理想 $O(1)$== | ==无需顺序查找==的大表 |
    - 7 排序
      - 排序的基本概念
        - ==排序==：把==无序==序列按关键字调整为==有序==序列（递增/递减）的操作
        - ==稳定性==：若待排序序列中==存在多个关键字相等==的元素，排序后==它们的相对次序保持不变==，则该算法==稳定==；否则==不稳定==
          - 举例：序列 $[2_a,1,2_b]$，稳定排序结果 $[1,2_a,2_b]$，不稳定则可能为 $[1,2_b,2_a]$
          - ==稳定性是算法的性质==，与具体实现写法有关（同样的算法调整比较/交换条件可改变稳定性）
          - ==不稳定的算法==：==希尔、快速、堆、简单选择==（记忆：=="希快堆选"不稳定==）
        - ==排序方式==
          - ==内部排序==：排序期间==全部数据都在内存==中（本章重点）
          - ==外部排序==：数据太大无法一次装入内存，排序时需==内外存交换==（多路归并、败者树、置换-选择）
        - ==性能评价==：==时间复杂度==、==空间复杂度==、==稳定性==、==比较次数与移动次数==
        - 排序算法总览
          | 算法 | ==平均==时间 | ==最好==时间 | ==最坏==时间 | 空间 | ==稳定性== | 一趟后特点 |
          |---|---|---|---|---|---|---|
          | ==直接插入排序== | $O(n^2)$ | $O(n)$（已有序） | $O(n^2)$ | $O(1)$ | ==稳定== | 前部==有序== |
          | ==折半插入排序== | $O(n^2)$ | $O(n\log n)$（查找） | $O(n^2)$ | $O(1)$ | ==稳定== | 前部有序 |
          | ==希尔排序== | $O(n^{1.3})$ 左右 | — | $O(n^2)$ | $O(1)$ | ==不稳定== | 分组基本有序 |
          | ==冒泡排序== | $O(n^2)$ | $O(n)$（已有序） | $O(n^2)$ | $O(1)$ | ==稳定== | ==最大/小值==到位 |
          | ==简单选择排序== | $O(n^2)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | ==不稳定== | ==最大/小值==到位 |
          | ==堆排序== | $O(n\log_2 n)$ | $O(n\log_2 n)$ | $O(n\log_2 n)$ | $O(1)$ | ==不稳定== | ==最大/小值==到位 |
          | ==快速排序== | $O(n\log_2 n)$ | $O(n\log_2 n)$ | ==$O(n^2)$==（有序时） | $O(\log_2 n)$（递归栈） | ==不稳定== | ==枢轴==到位 |
          | ==归并排序== | $O(n\log_2 n)$ | $O(n\log_2 n)$ | $O(n\log_2 n)$ | ==$O(n)$== | ==稳定== | 局部有序段 |
          | ==基数排序== | $O(d(n+r))$ | $O(d(n+r))$ | $O(d(n+r))$ | ==$O(r)$== | ==稳定== | 按位分配 |
            - $d$ = 关键字位数、$r$ = 基数（如十进制 $r=10$）
      - ==插入排序==：每趟把一个待排序元素==插入到前面已排好序的子序列==中的合适位置
        - ==直接插入排序==（顺序查找插入位置）
          ```cpp
          // 升序，a[0] 可作暂存；此处用 temp 暂存
          void InsertSort(int a[], int n) {
              int i, j, temp;
              for (i = 1; i < n; i++) {              // 从第二个元素起
                  if (a[i] < a[i - 1]) {             // 逆序才需移动
                      temp = a[i];
                      for (j = i - 1; j >= 0 && a[j] > temp; j--)
                          a[j + 1] = a[j];           // 元素后移
                      a[j + 1] = temp;               // 插入
                  }
              }
          }   // 时间 O(n^2)，空间 O(1)，==稳定==
          ```
          - 最好（==已有序==）：只需比较 $n-1$ 次、==移动 0 次==，$O(n)$
          - 最坏（==逆序==）：比较与移动均 $O(n^2)$
          - ==稳定==：因为相等时不移动（`a[j] > temp` 才后移）
        - ==折半插入排序==：用==折半查找==确定插入位置（减少==比较==次数至 $O(n\log n)$），但==移动==次数不变，==整体仍 $O(n^2)$==；==稳定==
        - ==希尔排序==（==缩小增量排序==）：取增量 $d$ 把表==分成若干子表==分别==直接插入排序==，逐步缩小 $d$ 直至 ==1==
          ```cpp
          void ShellSort(int a[], int n) {
              int i, j, temp, d;
              for (d = n / 2; d >= 1; d /= 2)        // 增量逐步减半
                  for (i = d; i < n; i++)            // 对各子表插入排序
                      if (a[i] < a[i - d]) {
                          temp = a[i];
                          for (j = i - d; j >= 0 && a[j] > temp; j -= d)
                              a[j + d] = a[j];
                          a[j + d] = temp;
                      }
          }   // 空间 O(1)，==不稳定==（跨子表交换打破相对次序）
          ```
          - ==仅适用于顺序存储==（需按增量随机访问），==链表不适用==
          - 增量序列常取 $n/2, n/4,\dots,1$（也有取 $d_k=2^k+1$ 等方案）；==最后一个增量必须为 1==
      - ==交换排序==：通过==两两比较并交换==逆序对来排序
        - ==冒泡排序==：每趟从前往后==相邻比较交换==，一趟后==最大值沉到末尾==
          ```cpp
          void BubbleSort(int a[], int n) {
              int i, j, temp, flag;
              for (i = 0; i < n - 1; i++) {          // 最多 n-1 趟
                  flag = 0;                          // 本趟是否发生交换
                  for (j = 0; j < n - 1 - i; j++)    // 已到位的不参与
                      if (a[j] > a[j + 1]) {
                          temp = a[j]; a[j] = a[j + 1]; a[j + 1] = temp;
                          flag = 1;
                      }
                  if (!flag) return;                 // 无交换 ⇒ 已有序，提前结束
              }
          }   // 空间 O(1)，==稳定==（相等不交换）
          ```
          - 最好（==已有序==）：一趟即结束，$O(n)$；最坏（逆序）：$O(n^2)$
        - ==⚠️ 非常重要== ==快速排序==（==分治==）：选一个==枢轴 pivot==，一趟划分把表分成==左小右大==两部分，再递归处理
          - ==一趟排序==：对序列做==一次完整的划分/遍历==，是算法向"有序"推进的==一个基本步==。快排中==一趟 = 一趟划分（Partition）==——把==整张表的所有元素==都==只处理一次==（逐一与枢轴比较并归位到左/右侧），最后把枢轴放到==最终位置==，表被分为"左 ≤ 枢轴 ≤ 右"两块（枢轴此后不再移动）；对比：冒泡的一趟 = 相邻比较交换一遍，使一个最值"浮"到端点；插入的一趟 = 把第 $i$ 个元素插入已排序前缀。
          ```cpp
          // 一趟划分：返回枢轴最终位置
          int Partition(int a[], int low, int high) {
              int pivot = a[low];                    // 取首元素为枢轴
              while (low < high) {
                  while (low < high && a[high] >= pivot) high--;   // 右端找小
                  a[low] = a[high];
                  while (low < high && a[low] <= pivot) low++;     // 左端找大
                  a[high] = a[low];
              }
              a[low] = pivot;                        // 枢轴落位
              return low;
          }
          void QuickSort(int a[], int low, int high) {
              if (low < high) {
                  int p = Partition(a, low, high);
                  QuickSort(a, low, p - 1);
                  QuickSort(a, p + 1, high);
              }
          }   // 平均空间 O(log2 n)（递归栈），==不稳定==
          ```
          - 时间分析：==递归树深度== × 每层处理量
            - 最好/平均：每次划分==较均衡==，递归深度 $O(\log_2 n)$，==$O(n\log_2 n)$==
            - 最坏：==初始有序或逆序==时每次划分==极不均衡==（一侧为空），递归深度 $n$，==$O(n^2)$==
            - 空间最坏 $O(n)$（递归栈）
          - ==是所有内部排序算法中==平均性能最优====；==适用于顺序存储==
          - 优化：枢轴==三者取中==（首/中/尾）、==随机选==枢轴；==小数组改用插入排序==
      - ==选择排序==：每趟在==待排序部分选出最小（大）元素==，与待排序列首位交换
        - ==简单选择排序==
          ```cpp
          void SelectSort(int a[], int n) {
              int i, j, min, temp;
              for (i = 0; i < n - 1; i++) {          // n-1 趟
                  min = i;
                  for (j = i + 1; j < n; j++)        // 找最小元素下标
                      if (a[j] < a[min]) min = j;
                  if (min != i) {
                      temp = a[i]; a[i] = a[min]; a[min] = temp;
                  }
              }
          }   // 比较 O(n^2) 固定，移动 O(n)，空间 O(1)，==不稳定==
          ```
          - ==不稳定==的例子：$[2_a,2_b,1]$，选最小 1 与首位 $2_a$ 交换得 $[1,2_b,2_a]$，两个 2 次序颠倒
          - ==比较次数与初始状态无关==：恒为 $\frac{n(n-1)}{2}$，故==最好 = 最坏 = 平均 = $O(n^2)$==
        - ==堆排序==（利用==堆==这种完全二叉树结构）
          - ==大根堆==：==父结点关键字 $\ge$ 子结点==（$a[i]\ge a[2i]$ 且 $a[i]\ge a[2i+1]$），堆顶为==最大值==；==小根堆==反之
          - 基本操作
            - ==建堆==：从最后一个==非叶结点== $\lfloor n/2\rfloor$ 起，向前依次==向下调整==，时间 $O(n)$
            - ==向下调整==（筛选）：把结点与其==较大的孩子==比较交换，直到满足堆性质
            - ==插入==：放到堆尾后==向上调整== $O(\log_2 n)$
            - ==删除堆顶==：用堆尾元素替换堆顶后==向下调整== $O(\log_2 n)$
          - 排序过程：==建大根堆== → 重复 $n-1$ 次：==堆顶与堆尾交换==（最大值到位）→ ==缩小堆范围并向下调整==
          - 性能：==最好 = 最坏 = 平均 = $O(n\log_2 n)$==；空间 $O(1)$；==不稳定==；==适合取前 k 个最大/小元素==
          - ==顺序存储==，利用完全二叉树的下标关系 $i \leftrightarrow 2i, 2i+1$
      - ==归并排序==（==分治==）：把两个或多个==已有序==的子序列==合并==成一个有序序列
        - ==二路归并==：两两合并相邻有序段，段长逐趟翻倍（1→2→4→…）
          ```cpp
          // 合并 a[low..mid] 与 a[mid+1..high] 到 b[]，再拷回 a[]
          void Merge(int a[], int b[], int low, int mid, int high) {
              int i = low, j = mid + 1, k = low;
              while (i <= mid && j <= high)
                  b[k++] = (a[i] <= a[j]) ? a[i++] : a[j++];   // ==相等取左侧== ⇒ 稳定
              while (i <= mid) b[k++] = a[i++];
              while (j <= high) b[k++] = a[j++];
              for (i = low; i <= high; i++) a[i] = b[i];
          }
          void MergeSort(int a[], int b[], int low, int high) {
              if (low < high) {
                  int mid = (low + high) / 2;
                  MergeSort(a, b, low, mid);         // 先分
                  MergeSort(a, b, mid + 1, high);
                  Merge(a, b, low, mid, high);       // 后并
              }
          }   // 时间 O(n log2 n)，空间 O(n)，==稳定==
          ```
          - ==趟数== $\lceil\log_2 n\rceil$；每趟合并总比较 $O(n)$
          - ==最好 = 最坏 = 平均 = $O(n\log_2 n)$==（与初始状态无关）
          - ==稳定==（合并时相等取左侧元素）
          - ==缺点==：需==辅助数组 $O(n)$==，是唯一一个辅助空间为 $O(n)$ 的比较类排序
      - ==基数排序==（==不基于比较==，基于==关键字各位的分配与收集==）
        - 思想：按关键字==位权递增顺序==（从==低位到高位==）依次进行=="分配"和"收集"==
          - ==分配==：按==当前位的取值==把元素放入 $r$ 个队列（$r$ 为基数，十进制 $r=10$）
          - ==收集==：按队列顺序==依次出队==，形成新序列
          - 重复 $d$ 趟（$d$ = 关键字的最大位数）
        - ==最高位优先 MSD== / ==最低位优先 LSD==（常用 ==LSD==，从个位开始）
        - 性能：时间 ==$O(d(n+r))$==、空间 ==$O(r)$==（$r$ 个队列）、==稳定==
          - 每趟分配 $O(n)$、收集 $O(r)$，共 $d$ 趟
          - ==当 $d$ 较小、$n$ 较大时效率高==；$d$ 很大时不如比较类排序
        - 适用：==关键字可分解成若干位==（整数、字符串）；==不适用浮点数==
      - 排序算法的选择
        - ==$n$ 较小==（如 $n\le 50$）：==直接插入==或==简单选择==（简单、常数小；若基本有序用==直接插入==/冒泡）
        - ==$n$ 较大==：==快速排序==（平均最优）；若==要求最坏也是 $O(n\log n)$== 或==要求稳定== → ==归并排序==；若==辅助空间必须 $O(1)$== → ==堆排序==
        - ==初始基本有序==：==直接插入==、==冒泡==（可到 $O(n)$）；==避免快速排序==（退化为 $O(n^2)$）
        - ==要求稳定==：==直接插入、折半插入、冒泡、归并、基数==；==希尔、快速、堆、简单选择==不稳定
        - ==关键字为整数且位数少、$n$ 大==：==基数排序==
        - ==取前 $k$ 个最大/小==：==堆排序==（不必排完全序，$O(n\log k)$）
      - 外部排序（了解）
        - ==归并排序==是外部排序的基础：先生成若干==有序归并段==，再==多路归并==
        - ==置换-选择排序==：生成==长度不等==的初始归并段（可突破内存容量限制）
        - ==最佳归并树==（==哈夫曼树思想==）：归并段长度不等时，==长度短的先归并==可使总 I/O 次数最少
        - ==败者树==：用==树形结构==对 $k$ 路归并的==关键字比较次数==优化，从 $k-1$ 次降到 $\lceil\log_2 k\rceil$ 次
        - 核心指标：==减少磁盘 I/O 次数==（增大归并路数 $k$、减少归并趟数）
    - 8 时间复杂度
      - ==线性表（顺序表 vs 链表）==
        | 操作 | 顺序表 | 链表 |
        |------|--------|------|
        | 按下标访问 | $O(1)$ | $O(n)$ |
        | 查找（值） | $O(n)$ | $O(n)$ |
        | 插入/删除（已知位置） | $O(n)$（移动元素） | $O(1)$（改指针） |
        - 考法：==给场景选结构==（频繁访问 → 顺序表，频繁插删 → 链表）；顺序表插入删除的==移动次数==计算
      - ==栈与队列==：入/出栈、入/出队均 $O(1)$；循环队列判空判满与元素个数；栈的应用（括号匹配、表达式求值、递归转非递归）；队列是 BFS 的基础
      - ==串 · KMP==：朴素匹配 $O(nm)$ → ==KMP $O(n+m)$==（主串指针不回溯）；考点：next 数组手推、为何是线性
      - ==树与二叉树==
        - 遍历（先/中/后/层序）$O(n)$；线索二叉树找前驱/后继 $O(1)$（有线索时）
        - BST 查找 $O(h)$（平衡 $O(\log n)$，最坏 $O(n)$ 退化成链）
        - AVL 查找/插入/删除 $O(\log n)$
        - 哈夫曼树：WPL 最小，构造 $O(n\log n)$；并查集路径压缩后近似 $O(1)$
      - ==图（复杂度大户）==
        | 算法 | 复杂度 |
        |------|--------|
        | DFS / BFS | 邻接矩阵 $O(n^2)$，邻接表 $O(n+e)$ |
        | Prim | $O(n^2)$（朴素）/ $O(e\log n)$（堆优化） |
        | Kruskal | $O(e\log e)$（排序边） |
        | Dijkstra | $O(n^2)$ / $O((n+e)\log n)$ |
        | Floyd | $O(n^3)$ |
        | 拓扑排序 / 关键路径 | $O(n+e)$ |
        - 考法：选算法、手算过程、判稠密/稀疏（==Prim 适合稠密、Kruskal 适合稀疏==）
      - ==查找==
        | 结构 | 查找复杂度 |
        |------|------------|
        | 顺序查找 | $O(n)$ |
        | 折半查找（有序） | $O(\log n)$（判定树高度） |
        | 分块查找 | $O(\sqrt n)$ 量级 |
        | B 树 / B+ 树 | $O(\log n)$（多层，看磁盘 I/O 次数） |
        | 散列表 | 理想 $O(1)$，冲突时看处理方式与装填因子（ASL） |
      - ==排序==（内部排序的详细复杂度见本章"排序"一节 5900–5965 行）：
        - ==内部排序==：插入/希尔/冒泡/快排/堆排/归并/基数——重点记==最好/最坏/平均==与==稳定性==（总表见排序章）；总纲不重复列，考查点在"给场景选算法"（见上"排序算法的选择"）
        - ==外部排序==：归并趟数 $\lceil\log_k n\rceil$、磁盘 I/O 次数、败者树比较次数（$k-1$ 降到 $\lceil\log_2 k\rceil$）
      - ==408 三种出题方式==：
        - ① ==给场景选结构==：频繁插删 + 查找 → 权衡链表/树/散列表
        - ② ==给算法问最坏/平均==：快排最坏 $O(n^2)$、堆排始终 $O(n\log n)$、BST 退化 $O(n)$
        - ③ ==结合具体数据算==：KMP 的 next、B 树高度、遍历序列、哈夫曼 WPL、归并趟数
    - 算法 45
      - 算法基础
      - 分治策略
      - 动态规划
      - 贪心算法
      - 图算法
      - 查找算法
      - 排序算法
      - 数据结构与算法的应用
  - 计算机组成原理 45
    - ==计算机系统概论==：
      硬件五大部件（==运算器、控制器、存储器、输入、输出==）；
      ==冯·诺依曼==特点
      （==五大部件组成，
      指令数据同存、
      按址访问、
      指令数据二进制表示，
      指令由操作码和序地址码组成，
      存储程序，
      以运算器为中心==）
      - 冯·诺依曼结构图

        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 980 540" font-family="-apple-system,Segoe UI,Microsoft YaHei,sans-serif">
          <rect width="100%" height="100%" fill="#ffffff"/>
          <defs>
            <marker id="aData" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#1565c0"/></marker>
            <marker id="aDataRev" markerWidth="10" markerHeight="10" refX="2" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M8,0 L0,3 L8,6 Z" fill="#1565c0"/></marker>
            <marker id="aCtrl" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#c62828"/></marker>
            <marker id="aCtrlRev" markerWidth="10" markerHeight="10" refX="2" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M8,0 L0,3 L8,6 Z" fill="#c62828"/></marker>
          </defs>
          <text x="490" y="30" text-anchor="middle" font-size="22" font-weight="bold" fill="#222">冯·诺依曼结构（存储程序计算机）</text>
          <text x="490" y="50" text-anchor="middle" font-size="13" fill="#666">运算器居中 · 输入在左 · 输出在右 · 存储器在上 · 控制器在下</text>
          <line x1="400" y1="110" x2="400" y2="420" stroke="#1565c0" stroke-width="3" marker-start="url(#aData)" marker-end="url(#aData)"/>
          <line x1="490" y1="110" x2="490" y2="232" stroke="#1565c0" stroke-width="3" marker-start="url(#aDataRev)" marker-end="url(#aData)"/>
          <line x1="400" y1="270" x2="410" y2="270" stroke="#1565c0" stroke-width="3"/>
          <line x1="205" y1="267" x2="410" y2="270" stroke="#1565c0" stroke-width="3" marker-start="url(#aData)" marker-end="url(#aData)"/>
          <line x1="570" y1="270" x2="775" y2="267" stroke="#1565c0" stroke-width="3" marker-start="url(#aData)" marker-end="url(#aData)"/>
          <line x1="490" y1="420" x2="490" y2="308" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5" marker-start="url(#aCtrlRev)" marker-end="url(#aCtrl)"/>
          <line x1="600" y1="452" x2="600" y2="112" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5" marker-start="url(#aCtrlRev)" marker-end="url(#aCtrl)"/>
          <line x1="400" y1="452" x2="135" y2="300" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5" marker-start="url(#aCtrlRev)" marker-end="url(#aCtrl)"/>
          <line x1="580" y1="452" x2="850" y2="300" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5" marker-start="url(#aCtrlRev)" marker-end="url(#aCtrl)"/>
          <rect x="380" y="45" width="220" height="65" rx="8" fill="#fff3e0" stroke="#e65100" stroke-width="2"/>
          <text x="490" y="80" text-anchor="middle" font-size="18" fill="#bf360c">存储器</text>
          <text x="490" y="100" text-anchor="middle" font-size="13" fill="#bf360c">（指令+数据）</text>
          <rect x="55" y="235" width="150" height="64" rx="8" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/>
          <text x="130" y="273" text-anchor="middle" font-size="18" fill="#0d47a1">输入设备</text>
          <rect x="410" y="232" width="160" height="76" rx="8" fill="#e8f5e9" stroke="#2e7d32" stroke-width="2"/>
          <text x="490" y="270" text-anchor="middle" font-size="18" fill="#1b5e20">运算器</text>
          <rect x="775" y="235" width="150" height="64" rx="8" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/>
          <text x="850" y="273" text-anchor="middle" font-size="18" fill="#0d47a1">输出设备</text>
          <rect x="400" y="420" width="180" height="64" rx="8" fill="#e8f5e9" stroke="#2e7d32" stroke-width="2"/>
          <text x="490" y="458" text-anchor="middle" font-size="18" fill="#1b5e20">控制器</text>
          <text x="640" y="175" text-anchor="middle" font-size="13" fill="#1565c0" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">数据总线（蓝·双向）：存储器—运算器—控制器</text>
          <text x="700" y="285" text-anchor="middle" font-size="13" fill="#c62828" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">控制总线（红·虚线·由控制器发出）</text>
          <line x1="70" y1="510" x2="110" y2="510" stroke="#1565c0" stroke-width="3"/>
          <text x="118" y="515" font-size="14" fill="#444">实线蓝 = 数据线</text>
          <line x1="260" y1="510" x2="300" y2="510" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5"/>
          <text x="308" y="515" font-size="14" fill="#444">虚线红 = 控制线</text>
        </svg>
      - 主存储器中心结构

        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 980 540" font-family="-apple-system,Segoe UI,Microsoft YaHei,sans-serif">
          <rect width="100%" height="100%" fill="#ffffff"/>
          <defs>
            <marker id="aData" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#1565c0"/></marker>
            <marker id="aDataRev" markerWidth="10" markerHeight="10" refX="2" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M8,0 L0,3 L8,6 Z" fill="#1565c0"/></marker>
            <marker id="aCtrl" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#c62828"/></marker>
            <marker id="aCtrlRev" markerWidth="10" markerHeight="10" refX="2" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M8,0 L0,3 L8,6 Z" fill="#c62828"/></marker>
          </defs>
          <text x="490" y="30" text-anchor="middle" font-size="22" font-weight="bold" fill="#222">现代计算机结构（以存储器为核心）</text>
          <text x="490" y="50" text-anchor="middle" font-size="13" fill="#666">存储器居中，运算器 / 控制器 / 输入 / 输出均围绕存储器交换数据</text>
          <line x1="490" y1="152" x2="490" y2="245" stroke="#1565c0" stroke-width="3" marker-start="url(#aDataRev)" marker-end="url(#aData)"/>
          <line x1="490" y1="315" x2="490" y2="410" stroke="#1565c0" stroke-width="3" marker-end="url(#aData)"/>
          <line x1="225" y1="280" x2="405" y2="280" stroke="#1565c0" stroke-width="3" marker-end="url(#aData)"/>
          <line x1="575" y1="280" x2="755" y2="280" stroke="#1565c0" stroke-width="3" marker-end="url(#aData)"/>
          <line x1="395" y1="152" x2="395" y2="445" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5" marker-start="url(#aCtrlRev)" marker-end="url(#aCtrl)"/>
          <line x1="395" y1="152" x2="415" y2="152" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5"/>
          <line x1="395" y1="445" x2="405" y2="445" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5"/>
          <line x1="515" y1="410" x2="515" y2="315" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5" marker-start="url(#aCtrlRev)" marker-end="url(#aCtrl)"/>
          <line x1="405" y1="425" x2="160" y2="300" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5" marker-start="url(#aCtrlRev)" marker-end="url(#aCtrl)"/>
          <line x1="575" y1="425" x2="820" y2="300" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5" marker-start="url(#aCtrlRev)" marker-end="url(#aCtrl)"/>
          <rect x="405" y="245" width="170" height="70" rx="8" fill="#fff3e0" stroke="#e65100" stroke-width="2.5"/>
          <text x="490" y="278" text-anchor="middle" font-size="18" fill="#bf360c">存储器</text>
          <text x="490" y="300" text-anchor="middle" font-size="13" fill="#bf360c">（核心·主存）</text>
          <rect x="415" y="82" width="150" height="70" rx="8" fill="#e8f5e9" stroke="#2e7d32" stroke-width="2"/>
          <text x="490" y="123" text-anchor="middle" font-size="18" fill="#1b5e20">运算器</text>
          <rect x="405" y="410" width="170" height="70" rx="8" fill="#e8f5e9" stroke="#2e7d32" stroke-width="2"/>
          <text x="490" y="451" text-anchor="middle" font-size="18" fill="#1b5e20">控制器</text>
          <rect x="75" y="248" width="150" height="64" rx="8" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/>
          <text x="150" y="286" text-anchor="middle" font-size="18" fill="#0d47a1">输入设备</text>
          <rect x="755" y="248" width="150" height="64" rx="8" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/>
          <text x="830" y="286" text-anchor="middle" font-size="18" fill="#0d47a1">输出设备</text>
          <text x="490" y="345" text-anchor="middle" font-size="13" fill="#1565c0" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">数据总线（蓝·双箭头）：各部件 ↔ 存储器</text>
          <text x="490" y="372" text-anchor="middle" font-size="13" fill="#c62828" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">控制总线（红·虚线·由控制器发出，双箭头）</text>
          <line x1="70" y1="510" x2="110" y2="510" stroke="#1565c0" stroke-width="3"/>
          <text x="118" y="515" font-size="14" fill="#444">实线蓝 = 数据线</text>
          <line x1="260" y1="510" x2="300" y2="510" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5"/>
          <text x="308" y="515" font-size="14" fill="#444">虚线红 = 控制线</text>
        </svg>
      - 主存储器（主存）内部结构

        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 980 540" font-family="-apple-system,Segoe UI,Microsoft YaHei,sans-serif">
          <rect width="100%" height="100%" fill="#ffffff"/>
          <defs>
            <marker id="mData" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#1565c0"/></marker>
            <marker id="mDataRev" markerWidth="10" markerHeight="10" refX="2" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M8,0 L0,3 L8,6 Z" fill="#1565c0"/></marker>
            <marker id="mCtrl" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#c62828"/></marker>
            <marker id="mCtrlRev" markerWidth="10" markerHeight="10" refX="2" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M8,0 L0,3 L8,6 Z" fill="#c62828"/></marker>
          </defs>
          <text x="490" y="30" text-anchor="middle" font-size="22" font-weight="bold" fill="#222">主存储器（主存）内部结构</text>
          <text x="490" y="50" text-anchor="middle" font-size="13" fill="#666">CPU 经 MAR/地址总线选址、MDR/数据总线读写，控制总线发读/写命令</text>
          <line x1="215" y1="125" x2="430" y2="117" stroke="#1565c0" stroke-width="3" marker-end="url(#mData)"/>
          <line x1="515" y1="145" x2="515" y2="176" stroke="#1565c0" stroke-width="3" marker-end="url(#mData)"/>
          <line x1="735" y1="345" x2="645" y2="278" stroke="#1565c0" stroke-width="3" marker-start="url(#mDataRev)" marker-end="url(#mData)"/>
          <line x1="215" y1="415" x2="735" y2="362" stroke="#1565c0" stroke-width="3" marker-start="url(#mDataRev)" marker-end="url(#mData)"/>
          <line x1="820" y1="455" x2="820" y2="395" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5" marker-start="url(#mCtrlRev)" marker-end="url(#mCtrl)"/>
          <rect x="55" y="95" width="160" height="60" rx="8" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/>
          <text x="135" y="123" text-anchor="middle" font-size="18" fill="#0d47a1">MAR</text>
          <text x="135" y="144" text-anchor="middle" font-size="13" fill="#0d47a1">地址寄存器</text>
          <rect x="55" y="385" width="160" height="60" rx="8" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/>
          <text x="135" y="413" text-anchor="middle" font-size="18" fill="#0d47a1">MDR</text>
          <text x="135" y="434" text-anchor="middle" font-size="13" fill="#0d47a1">数据寄存器</text>
          <rect x="430" y="90" width="170" height="55" rx="8" fill="#fff3e0" stroke="#e65100" stroke-width="2"/>
          <text x="515" y="123" text-anchor="middle" font-size="17" fill="#bf360c">地址译码器</text>
          <rect x="395" y="176" width="250" height="208" rx="8" fill="#f1f8e9" stroke="#2e7d32" stroke-width="2.5"/>
          <text x="520" y="210" text-anchor="middle" font-size="18" fill="#1b5e20">存储体（存储矩阵）</text>
          <line x1="420" y1="252" x2="620" y2="252" stroke="#a5d6a7" stroke-width="1.5"/>
          <line x1="420" y1="286" x2="620" y2="286" stroke="#a5d6a7" stroke-width="1.5"/>
          <line x1="420" y1="320" x2="620" y2="320" stroke="#a5d6a7" stroke-width="1.5"/>
          <line x1="420" y1="354" x2="620" y2="354" stroke="#a5d6a7" stroke-width="1.5"/>
          <line x1="520" y1="225" x2="520" y2="354" stroke="#a5d6a7" stroke-width="1.5"/>
          <text x="520" y="372" text-anchor="middle" font-size="13" fill="#33691e">每行一个存储单元（字）· 由地址译码选中</text>
          <rect x="735" y="330" width="170" height="65" rx="8" fill="#e8f5e9" stroke="#2e7d32" stroke-width="2"/>
          <text x="820" y="360" text-anchor="middle" font-size="17" fill="#1b5e20">读写电路</text>
          <text x="320" y="108" text-anchor="middle" font-size="13" fill="#1565c0" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">地址总线（单向·选单元）</text>
          <text x="475" y="168" text-anchor="middle" font-size="13" fill="#1565c0" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">地址选中</text>
          <text x="475" y="470" text-anchor="middle" font-size="13" fill="#1565c0" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">数据总线（双向·CPU ↔ 主存）</text>
          <text x="830" y="478" text-anchor="middle" font-size="13" fill="#c62828" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">读/写 控制总线（来自控制器）</text>
          <line x1="70" y1="510" x2="110" y2="510" stroke="#1565c0" stroke-width="3"/>
          <text x="118" y="515" font-size="14" fill="#444">实线蓝 = 数据/地址线</text>
          <line x1="260" y1="510" x2="300" y2="510" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5"/>
          <text x="308" y="515" font-size="14" fill="#444">虚线红 = 控制线</text>
        </svg>
      - 运算器（ALU）内部结构

        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 980 740" font-family="-apple-system,Segoe UI,Microsoft YaHei,sans-serif">
          <rect width="100%" height="100%" fill="#ffffff"/>
          <defs>
            <marker id="uData" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#1565c0"/></marker>
            <marker id="uDataRev" markerWidth="10" markerHeight="10" refX="2" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M8,0 L0,3 L8,6 Z" fill="#1565c0"/></marker>
            <marker id="uCtrl" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#c62828"/></marker>
            <marker id="uCtrlRev" markerWidth="10" markerHeight="10" refX="2" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M8,0 L0,3 L8,6 Z" fill="#c62828"/></marker>
          </defs>
          <text x="490" y="30" text-anchor="middle" font-size="22" font-weight="bold" fill="#222">运算器（ALU）内部结构</text>
          <text x="490" y="50" text-anchor="middle" font-size="13" fill="#666">ALU 为运算核心，ACC/MQ/X/通用寄存器组经数据线与 ALU 交换，控制器发控制信号</text>
          <!-- 寄存器框 -->
          <rect x="400" y="140" width="150" height="70" rx="8" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/>
          <text x="475" y="168" text-anchor="middle" font-size="16" fill="#0d47a1">ACC</text>
          <text x="475" y="186" text-anchor="middle" font-size="11" fill="#0d47a1">累加寄存器</text>
          <text x="475" y="202" text-anchor="middle" font-size="10" fill="#37474f">加/减：结果　乘：部分积　除：被除数·余数</text>
          <rect x="575" y="140" width="150" height="70" rx="8" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/>
          <text x="650" y="168" text-anchor="middle" font-size="16" fill="#0d47a1">MQ</text>
          <text x="650" y="186" text-anchor="middle" font-size="11" fill="#0d47a1">乘商寄存器</text>
          <text x="650" y="202" text-anchor="middle" font-size="10" fill="#37474f">乘：乘数·收部分积　除：商</text>
          <polygon points="382,265 568,265 590,287 590,335 360,335 360,287" fill="#e8f5e9" stroke="#2e7d32" stroke-width="2.5"/>
          <text x="475" y="293" text-anchor="middle" font-size="18" fill="#1b5e20">ALU 算术逻辑单元</text>
          <text x="475" y="311" text-anchor="middle" font-size="12" fill="#1b5e20">加：A+B　减：A+[−B]补</text>
          <text x="475" y="327" text-anchor="middle" font-size="12" fill="#1b5e20">乘：累加+移位　除：试减+移位</text>
          <rect x="405" y="395" width="140" height="60" rx="8" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/>
          <text x="475" y="423" text-anchor="middle" font-size="16" fill="#0d47a1">X</text>
          <text x="475" y="440" text-anchor="middle" font-size="11" fill="#0d47a1">乘：被乘数　除：除数</text>
          <rect x="720" y="300" width="180" height="60" rx="8" fill="#e8f5e9" stroke="#2e7d32" stroke-width="2"/>
          <text x="810" y="328" text-anchor="middle" font-size="16" fill="#1b5e20">通用寄存器组</text>
          <text x="810" y="346" text-anchor="middle" font-size="12" fill="#1b5e20">R0…Rn</text>
          <!-- 数据连线（双箭头） -->
          <line x1="475" y1="210" x2="475" y2="265" stroke="#1565c0" stroke-width="2.5" marker-start="url(#uDataRev)" marker-end="url(#uData)"/>
          <line x1="475" y1="335" x2="475" y2="395" stroke="#1565c0" stroke-width="2.5" marker-start="url(#uDataRev)" marker-end="url(#uData)"/>
          <line x1="550" y1="175" x2="575" y2="175" stroke="#1565c0" stroke-width="2.5" marker-start="url(#uDataRev)" marker-end="url(#uData)"/>
          <line x1="590" y1="300" x2="720" y2="330" stroke="#1565c0" stroke-width="2.5" marker-start="url(#uDataRev)" marker-end="url(#uData)"/>
          <!-- 交互说明 -->
          <text x="462" y="240" text-anchor="end" font-size="12.5" fill="#1565c0" stroke="#ffffff" stroke-width="3" paint-order="stroke">ACC↔ALU</text>
          <text x="508" y="368" text-anchor="start" font-size="12.5" fill="#1565c0" stroke="#ffffff" stroke-width="3" paint-order="stroke">ALU↔X</text>
          <text x="562" y="128" text-anchor="middle" font-size="12.5" fill="#1565c0" stroke="#ffffff" stroke-width="3" paint-order="stroke">MQ↔ACC</text>
          <text x="655" y="288" text-anchor="middle" font-size="12.5" fill="#1565c0" stroke="#ffffff" stroke-width="3" paint-order="stroke">通用组↔ALU</text>
          <!-- 控制线 -->
          <line x1="810" y1="360" x2="810" y2="455" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5" marker-start="url(#uCtrlRev)" marker-end="url(#uCtrl)"/>
          <text x="640" y="470" text-anchor="middle" font-size="13" fill="#c62828" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">控制总线（来自控制器·双向）</text>
          <text x="490" y="525" text-anchor="middle" font-size="16" font-weight="bold" fill="#222">各寄存器在加减乘除中存放的数</text>
          <rect x="120" y="540" width="760" height="170" rx="6" fill="#fafafa" stroke="#90a4ae" stroke-width="1.5"/>
          <line x1="280" y1="540" x2="280" y2="710" stroke="#90a4ae" stroke-width="1.2"/>
          <line x1="430" y1="540" x2="430" y2="710" stroke="#90a4ae" stroke-width="1.2"/>
          <line x1="580" y1="540" x2="580" y2="710" stroke="#90a4ae" stroke-width="1.2"/>
          <line x1="730" y1="540" x2="730" y2="710" stroke="#90a4ae" stroke-width="1.2"/>
          <line x1="120" y1="583" x2="880" y2="583" stroke="#90a4ae" stroke-width="1.2"/>
          <line x1="120" y1="625" x2="880" y2="625" stroke="#90a4ae" stroke-width="1.2"/>
          <line x1="120" y1="667" x2="880" y2="667" stroke="#90a4ae" stroke-width="1.2"/>
          <text x="200" y="569" text-anchor="middle" font-size="15" font-weight="bold" fill="#37474f">寄存器</text>
          <text x="355" y="569" text-anchor="middle" font-size="15" font-weight="bold" fill="#1b5e20">加</text>
          <text x="505" y="569" text-anchor="middle" font-size="15" font-weight="bold" fill="#1b5e20">减</text>
          <text x="655" y="569" text-anchor="middle" font-size="15" font-weight="bold" fill="#1b5e20">乘</text>
          <text x="805" y="569" text-anchor="middle" font-size="15" font-weight="bold" fill="#1b5e20">除</text>
          <text x="200" y="611" text-anchor="middle" font-size="15" font-weight="bold" fill="#0d47a1">ACC</text>
          <text x="355" y="611" text-anchor="middle" font-size="12" fill="#333">被加数 → 结果（和）</text>
          <text x="505" y="611" text-anchor="middle" font-size="12" fill="#333">被减数 → 结果（差）</text>
          <text x="655" y="611" text-anchor="middle" font-size="12" fill="#333">部分积（末态=高位积）</text>
          <text x="805" y="611" text-anchor="middle" font-size="12" fill="#333">被除数 → 余数</text>
          <text x="200" y="653" text-anchor="middle" font-size="15" font-weight="bold" fill="#0d47a1">MQ</text>
          <text x="355" y="653" text-anchor="middle" font-size="12" fill="#333">—</text>
          <text x="505" y="653" text-anchor="middle" font-size="12" fill="#333">—</text>
          <text x="655" y="653" text-anchor="middle" font-size="12" fill="#333">乘数 → 收部分积</text>
          <text x="805" y="653" text-anchor="middle" font-size="12" fill="#333">商</text>
          <text x="200" y="695" text-anchor="middle" font-size="15" font-weight="bold" fill="#0d47a1">X</text>
          <text x="355" y="695" text-anchor="middle" font-size="12" fill="#333">加数</text>
          <text x="505" y="695" text-anchor="middle" font-size="12" fill="#333">减数（求补）</text>
          <text x="655" y="695" text-anchor="middle" font-size="12" fill="#333">被乘数</text>
          <text x="805" y="695" text-anchor="middle" font-size="12" fill="#333">除数</text>
          <line x1="70" y1="718" x2="110" y2="718" stroke="#1565c0" stroke-width="3"/>
          <text x="118" y="723" font-size="14" fill="#444">实线蓝 = 数据线</text>
          <line x1="260" y1="718" x2="300" y2="718" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5"/>
          <text x="308" y="723" font-size="14" fill="#444">虚线红 = 控制线</text>
        </svg>
      - 控制器（CU）核心：PC · IR · CU

        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 980 380" font-family="-apple-system,Segoe UI,Microsoft YaHei,sans-serif">
          <rect width="100%" height="100%" fill="#ffffff"/>
          <defs>
            <marker id="kData" markerWidth="10" markerHeight="10" refX="5" refY="3" orient="auto"><path d="M0,0 L8,3 L0,6 Z" fill="#1565c0"/></marker>
            <marker id="kDataRev" markerWidth="10" markerHeight="10" refX="3" refY="3" orient="auto"><path d="M8,0 L0,3 L8,6 Z" fill="#1565c0"/></marker>
            <marker id="kCtrl" markerWidth="10" markerHeight="10" refX="5" refY="3" orient="auto"><path d="M0,0 L8,3 L0,6 Z" fill="#c62828"/></marker>
            <marker id="kCtrlRev" markerWidth="10" markerHeight="10" refX="3" refY="3" orient="auto"><path d="M8,0 L0,3 L8,6 Z" fill="#c62828"/></marker>
          </defs>
          <!-- 标题 -->
          <text x="490" y="42" text-anchor="middle" font-size="17" font-weight="bold" fill="#263238">控制器（CU）核心：PC · IR · CU</text>
          <!-- 部件 -->
          <rect x="180" y="120" width="180" height="70" rx="8" fill="#e3f2fd" stroke="#1565c0" stroke-width="2.5"/>
          <text x="270" y="150" text-anchor="middle" font-size="18" fill="#0d47a1">PC</text>
          <text x="270" y="170" text-anchor="middle" font-size="12" fill="#37474f">程序计数器（存下一条指令地址）</text>
          <rect x="620" y="120" width="180" height="70" rx="8" fill="#e3f2fd" stroke="#1565c0" stroke-width="2.5"/>
          <text x="710" y="150" text-anchor="middle" font-size="18" fill="#0d47a1">IR</text>
          <text x="710" y="170" text-anchor="middle" font-size="12" fill="#37474f">指令寄存器（存当前指令）</text>
          <rect x="400" y="250" width="180" height="70" rx="8" fill="#e8f5e9" stroke="#2e7d32" stroke-width="2.5"/>
          <text x="490" y="280" text-anchor="middle" font-size="18" fill="#1b5e20">CU</text>
          <text x="490" y="300" text-anchor="middle" font-size="12" fill="#37474f">控制单元（发控制信号）</text>
          <!-- PC→IR 取指（蓝双箭头） -->
          <line x1="360" y1="155" x2="620" y2="155" stroke="#1565c0" stroke-width="2.5" marker-start="url(#kDataRev)" marker-end="url(#kData)"/>
          <text x="490" y="145" text-anchor="middle" font-size="12.5" fill="#1565c0" stroke="#ffffff" stroke-width="3" paint-order="stroke">取指：PC 所指指令 → IR</text>
          <!-- CU→PC / CU→IR 控制线（红虚线双箭头） -->
          <line x1="450" y1="250" x2="270" y2="190" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5" marker-start="url(#kCtrlRev)" marker-end="url(#kCtrl)"/>
          <line x1="530" y1="250" x2="710" y2="190" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5" marker-start="url(#kCtrlRev)" marker-end="url(#kCtrl)"/>
          <text x="335" y="225" text-anchor="middle" font-size="12" fill="#c62828" stroke="#ffffff" stroke-width="3" paint-order="stroke">PC+1 / 取指</text>
          <text x="645" y="225" text-anchor="middle" font-size="12" fill="#c62828" stroke="#ffffff" stroke-width="3" paint-order="stroke">译码</text>
          <!-- 图例 -->
          <line x1="210" y1="345" x2="250" y2="345" stroke="#1565c0" stroke-width="2.5"/>
          <text x="258" y="350" font-size="13" fill="#444">实线蓝 = 数据线</text>
          <line x1="430" y1="345" x2="470" y2="345" stroke="#c62828" stroke-width="2.5" stroke-dasharray="8,5"/>
          <text x="478" y="350" font-size="13" fill="#444">虚线红 = 控制线（CU 发出）</text>
        </svg>
      - 控制器（CU）核心：PC · IR · CU

        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 980 470" font-family="-apple-system,Segoe UI,Microsoft YaHei,sans-serif">
          <rect width="100%" height="100%" fill="#ffffff"/>
          <defs>
            <marker id="arrUp" markerWidth="12" markerHeight="12" refX="6" refY="10" orient="auto"><path d="M6,0 L12,10 L0,10 Z" fill="#455a64"/></marker>
          </defs>
          <text x="500" y="30" text-anchor="middle" font-size="17" font-weight="bold" fill="#263238">计算机系统的层次结构</text>
          <!-- 左侧翻译/解释箭头（自顶向下表示逐层建立在下层之上） -->
          <line x1="100" y1="80" x2="100" y2="410" stroke="#455a64" stroke-width="2" stroke-dasharray="6,4" marker-start="url(#arrUp)"/>
          <text x="100" y="62" text-anchor="middle" font-size="12" fill="#455a64">翻译/解释</text>
          <!-- 各层（自顶向下：应用程序 → 微指令） -->
          <rect x="140" y="55" width="760" height="52" rx="6" fill="#ede7f6" stroke="#5e35b1" stroke-width="2"/>
          <text x="520" y="77" text-anchor="middle" font-size="16" font-weight="bold" fill="#5e35b1">应用程序级（最上层）</text>
          <text x="520" y="96" text-anchor="middle" font-size="11" fill="#37474f">用户程序：最终都归约为底层硬件执行</text>
          <rect x="140" y="119" width="760" height="52" rx="6" fill="#fce4ec" stroke="#ad1457" stroke-width="2"/>
          <text x="520" y="141" text-anchor="middle" font-size="16" font-weight="bold" fill="#ad1457">高级语言级</text>
          <text x="520" y="160" text-anchor="middle" font-size="11" fill="#37474f">C / Java / Python 等，由编译或解释程序翻译</text>
          <rect x="140" y="183" width="760" height="52" rx="6" fill="#fff8e1" stroke="#f9a825" stroke-width="2"/>
          <text x="520" y="205" text-anchor="middle" font-size="16" font-weight="bold" fill="#f57f17">汇编语言级</text>
          <text x="520" y="224" text-anchor="middle" font-size="11" fill="#37474f">汇编指令，由汇编程序翻译为机器语言</text>
          <rect x="140" y="247" width="760" height="52" rx="6" fill="#e8f5e9" stroke="#2e7d32" stroke-width="2"/>
          <text x="520" y="269" text-anchor="middle" font-size="16" font-weight="bold" fill="#1b5e20">操作系统级</text>
          <text x="520" y="288" text-anchor="middle" font-size="11" fill="#37474f">系统调用接口，由机器指令解释实现</text>
          <rect x="140" y="311" width="760" height="52" rx="6" fill="#e3f2fd" stroke="#1565c0" stroke-width="2"/>
          <text x="520" y="333" text-anchor="middle" font-size="16" font-weight="bold" fill="#0d47a1">机器语言级（传统机器级）</text>
          <text x="520" y="352" text-anchor="middle" font-size="11" fill="#37474f">机器指令，CPU 可直接执行（指令集 ISA）</text>
          <rect x="140" y="375" width="760" height="52" rx="6" fill="#eceff1" stroke="#546e7a" stroke-width="2"/>
          <text x="520" y="397" text-anchor="middle" font-size="16" font-weight="bold" fill="#37474f">微指令级（最底层 · 硬件）</text>
          <text x="520" y="416" text-anchor="middle" font-size="11" fill="#37474f">由微程序解释机器指令，硬件直接执行</text>
        </svg>
      - 性能指标
        - ==内存性能指标==
          - ==MAR（Memory Address Register，地址寄存器）==：存放 CPU 要访问的==存储单元地址==，其位数决定可寻址空间（可寻址 2^MAR位数 个单元）
          - ==MBR（Memory Buffer Register，缓冲寄存器 / MDR）==：存放 CPU 与内存之间==读/写的数据==（指令或操作数），位数 = 存储字长
        - ==CPU 性能指标==
          - ==主频（Clock Rate / 时钟频率 f）==：CPU 内部==时钟信号频率==，单位 Hz；==时钟周期 T = 1/f==，主频越高单个周期越短、潜在算得越快（实际性能还受 CPI、并行度制约）
          - ==CPI（Cycles Per Instruction，每条指令周期数）==：执行一条指令平均需要的==时钟周期数==，越小效率越高
          - ==IPS（Instructions Per Second，每秒指令数）==：一秒内完成的==指令数==，==IPS = 主频 / CPI==，越大吞吐越强
          - ==FLOPS（Floating-point Operations Per Second，每秒浮点运算次数）==：衡量==科学计算 / 数值性能==，常用 K/M/G/T/P FLOPS
            - ==数量级前缀==：K（千）= 10³，M（兆）= 10⁶，G（吉）= 10⁹，T（太）= 10¹²，P（拍）= 10¹⁵；即 MFLOPS=10⁶、GFLOPS=10⁹、TFLOPS=10¹²、PFLOPS=10¹⁵ 次浮点/秒
        - ==数据通路带宽（Bandwidth / Data Path Width）==：
          ==数据总线==一次能并行传送的信息位数（bit），即单位时间（通常一次总线事务）内可传输的最大数据量；
          ==带宽 ∝ 总线位宽 × 总线频率==，位宽越宽、主频越高，吞吐越强
        - ==吞吐量（Throughput）==：
          系统在==单位时间内处理请求 / 完成任务的数量==（或数据量）；
          整机吞吐量受==主频、CPI、指令复杂度、并行度==共同制约，
          常与 IPS、带宽联动（吞吐率 = 完成任务数 / 时间）
        - ==基准程序（Benchmark）==：
          衡量 / 对比计算机性能的==标准化测试程序==，而非纸上指标；
          常用==SPEC（CPU 整型/浮点）、Geekbench、Linpack（HPL，测 GFLOPS）==等。
          注意==跑分 ≠ 真实应用==——不同负载指令混合不同、CPI 随之变化，故以==实际业务场景的基准==为准
    - ==数据的表示与运算== <!-- markmap: foldAll -->
      - ==数制==：==基数 R==
        （进位计数制的底，如二进制的基数为 2、十进制为 10），
        每个数位权值为 Rⁱ；
        - ==按权展开==：十进制数 = Σ(位值 × Rⁱ)。
        - 除基取余,乘积取整（自创：最大补全法）
          - 二/八/十/十六转换；
      - ==BCD== 二进制编码十进制
        - ==8421 码==（==有权码==，最常用）：4 位权值依次为 8、4、2、1；0~9 表示为 0000~1001，1010~1111 为==非法码==；每 4 位表 1 位十进制，逢十进一
        - ==2421 码==（==有权码==）：4 位权值为 2、4、2、1；==关于 9 自补==（0 与 9、1 与 8… 互为按位取反），便于十进制补码运算
        - ==余3码==（==无权码==）：在 8421 码基础上==加 3==（即 +0011），0→0011、9→1100；同样==关于 9 自补==，便于十进制减法（如 8421 中 1010~1111 在余3码中仍为非法）
      - ==字符与字符串== <!-- markmap: foldAll -->
        - ==ASCII 码==：==7 位==编码（常用 8 位存储，最高位补 0 / 作奇偶校验），共 128 个字符；
          =='0'=48(30H)、'A'=65(41H)、'a'=97(61H)==，空格=32(20H)；大写字母+32=小写字母
        - ==汉字编码==：==输入码==（拼音/五笔）→ ==机内码==（存储处理用，如 GB2312/GBK，
          ==双字节且每字节最高位为 1==以区别于 ASCII）→ ==字形码==（点阵，用于显示/打印输出）；
          ==区位码(0-93) + 2020H = 国标码，国标码 + 8080H = 机内码==
        - ==Unicode / UTF-8==：
          ==Unicode== 为字符集（给每个符号唯一编号，如 U+4E2D「中」）；
          ==UTF-8== 为其==变长（1~4 字节）==编码实现，==兼容 ASCII==（英文 1 字节、中文通常 3 字节）
        - ==字符串==：
          字符的==连续序列==，在主存中==按字节连续存放==（低地址→高地址顺序存储）；
          C 语言以 =='\0'（ASCII 0）作结束标志==；
          多字节数据涉及==大端/小端（字节序）==——大端：高位字节存低地址；小端：低位字节存低地址
      - ==定点数== 
        ==原码、反码、补码、移码==；补码加减、==溢出判断==（双符号位/进位） 
        - ==定点表示==：小数点==位置固定==——==定点小数==（纯小数，小数点固定在符号位之后，|x| < 1）与==定点整数==（纯整数，小数点固定在最低位之后）；机器中==不存储小数点==，仅由==约定==决定其位置
          - ==按符号位分类==：定点数分为==无符号数==与==有符号数==两类
          - ==无符号数（Unsigned）==：==所有位均为数值位==，==没有符号位==，只能表示==非负数==；n 位无符号整数的表示范围 ==0 ~ 2ⁿ − 1==（如 8 位：0~255）；常用于==地址、长度、计数、逻辑运算==等不出现负值的场合
          - ==有符号数（Signed）==：==最高位作符号位==（0 正、1 负），其余为数值位；原码 / 反码 / 补码 / 移码都是==有符号数的不同编码方式==（范围见各条）；既能表示正也能表示负，是数值运算（加减乘除）的主要对象

            以 **4 位**为例，四种编码逐值对照（原 / 反码范围 −7~+7，补 / 移码范围 −8~+7）：

            | 真值(十) | 真值(二) | 原码 | 反码 | 补码 | 移码 |
            |:---:|:---:|:---:|:---:|:---:|:---:|
            | −8 | −1000 | — | — | 1000 | 0000 |
            | −7 | −0111 | 1111 | 1000 | 1001 | 0001 |
            | −6 | −0110 | 1110 | 1001 | 1010 | 0010 |
            | −5 | −0101 | 1101 | 1010 | 1011 | 0011 |
            | −4 | −0100 | 1100 | 1011 | 1100 | 0100 |
            | −3 | −0011 | 1011 | 1100 | 1101 | 0101 |
            | −2 | −0010 | 1010 | 1101 | 1110 | 0110 |
            | −1 | −0001 | 1001 | 1110 | 1111 | 0111 |
            | −0 | −0000 | 1000 | 1111 | 0000 | 1000 |
            | +0 | +0000 | 0000 | 0000 | 0000 | 1000 |
            | +1 | +0001 | 0001 | 0001 | 0001 | 1001 |
            | +2 | +0010 | 0010 | 0010 | 0010 | 1010 |
            | +3 | +0011 | 0011 | 0011 | 0011 | 1011 |
            | +4 | +0100 | 0100 | 0100 | 0100 | 1100 |
            | +5 | +0101 | 0101 | 0101 | 0101 | 1101 |
            | +6 | +0110 | 0110 | 0110 | 0110 | 1110 |
            | +7 | +0111 | 0111 | 0111 | 0111 | 1111 |

            > 注：**原 / 反码 0 有两种编码**（+0 / −0），且**无法表示 −8**；**补码 0 唯一**、并**多表示一个 −8**（1000）；**移码 = 补码符号位取反**，真值随编码单调递增，便于比较大小。

            同样以 **4 位定点小数**（符号位 + 3 位小数，小数点在符号位之后，步长 2⁻³ = 0.125）为例：

            | 真值(十) | 真值(二) | 原码 | 反码 | 补码 | 移码 |
            |:---:|:---:|:---:|:---:|:---:|:---:|
            | −1.000 | −1.000 | — | — | 1.000 | 0.000 |
            | −0.875 | −0.111 | 1.111 | 1.000 | 1.001 | 0.001 |
            | −0.750 | −0.110 | 1.110 | 1.001 | 1.010 | 0.010 |
            | −0.625 | −0.101 | 1.101 | 1.010 | 1.011 | 0.011 |
            | −0.500 | −0.100 | 1.100 | 1.011 | 1.100 | 0.100 |
            | −0.375 | −0.011 | 1.011 | 1.100 | 1.101 | 0.101 |
            | −0.250 | −0.010 | 1.010 | 1.101 | 1.110 | 0.110 |
            | −0.125 | −0.001 | 1.001 | 1.110 | 1.111 | 0.111 |
            | −0.0 | −0.000 | 1.000 | 1.111 | 0.000 | 1.000 |
            | +0.0 | +0.000 | 0.000 | 0.000 | 0.000 | 1.000 |
            | +0.125 | +0.001 | 0.001 | 0.001 | 0.001 | 1.001 |
            | +0.250 | +0.010 | 0.010 | 0.010 | 0.010 | 1.010 |
            | +0.375 | +0.011 | 0.011 | 0.011 | 0.011 | 1.011 |
            | +0.500 | +0.100 | 0.100 | 0.100 | 0.100 | 1.100 |
            | +0.625 | +0.101 | 0.101 | 0.101 | 0.101 | 1.101 |
            | +0.750 | +0.110 | 0.110 | 0.110 | 0.110 | 1.110 |
            | +0.875 | +0.111 | 0.111 | 0.111 | 0.111 | 1.111 |

            > 注：定点小数范围——原 / 反码 **−(1−2⁻³) ~ +(1−2⁻³)** 即 **−0.875 ~ +0.875**；补码 **−1 ~ +0.875**（可表示 **−1**，对应 1.000），且 **0 唯一**；移码同补码范围。小数补码负数也可用「**−1 + 真值分数**」理解（如 1.001 = −1 + 0.125 = −0.875）。
        - ==原码（Sign-Magnitude）==：==符号位 + 绝对值的二进制==（0 正、1 负）。n+1 位定点整数范围 ==−(2ⁿ−1) ~ +(2ⁿ−1)==；定点小数 ==−(1−2⁻ⁿ) ~ +(1−2⁻ⁿ)==；==0 有两种编码==（+0 = 0000、−0 = 1000）；缺点：==符号位不参与运算==，加减需先判符号、再决定加减，硬件复杂
        - ==反码（One's Complement）==：==正数同原码==；==负数 == 符号位为 1、数值位逐位取反==。范围同原码；==0 也有两种编码==（+0 = 0000、−0 = 1111）；存在==循环进位==问题，实际很少直接使用
        - ==补码（Two's Complement）==：==正数同原码==；==负数 = 反码 + 1==（等效按 ==模 2ⁿ⁺¹== 取补，即 ==2ⁿ⁺¹ − |x|==）；==0 的表示唯一（0000）==；定点整数范围 ==−2ⁿ ~ +(2ⁿ−1)==（==比原码多表示一个 −2ⁿ==），定点小数 ==−1 ~ +(1−2⁻ⁿ)==（可表示 ==−1==）；==符号位参与运算、进位自然丢弃== ⇒ ==减法可化为加法，加减法统一==，这是补码被广泛采用的根本原因
        - ==移码（Biased / Offset Binary）==：==补码的符号位取反==（数值位不变）；==0 唯一==，范围同补码 ==−2ⁿ ~ +(2ⁿ−1)==；特点是==真值增大时移码也单调增大== ⇒ 可直接按==无符号数比较大小==，故==专门用于浮点数的阶码==（便于对阶比较）
        - ==原码加减乘除==：==符号位不参与运算、符号与数值分开处理==
          加减须先==判符号==、乘除==符号异或==定结果符：
          - ==加法（Addition）==：==同号相加==：数值位直接相加、结果符同操作数，数值最高位进位则**溢出**；==异号相加（实为减）==：先==比较绝对值大小==、用大减小数（==|A| − |B|==），结果符取绝对值较大者（0 参与即另一数）。例（+5）+（−3）→ 异号、5>3、符取 +、数值 5−3 = 2 ⇒ ==+2==
          - ==减法（Subtraction）==：==A − B = A + (−B)==，将==减数符号位取反==得 [−B]原，再按==原码加法==规则执行；等价直接==比较绝对值==：==|A| ≥ |B|== 结果符同 A、数值 ==|A| − |B|==，==|A| < |B|== 结果符反、数值 ==|B| − |A|==。例（+5）−（+3）→ 异号加、5>3、符取 +、数值 2 ⇒ ==+2==
          - ==乘法（Multiplication）==：==符号位 = 两操作数符号异或==（同号正、异号负）；==数值位 = 两绝对值按无符号数相乘==。一位乘：从乘数最低位起，当前位 ==1 则部分积加被乘数绝对值、0 不加==，每步==部分积算术右移一位==、乘数同步右移，==n 位需 n 次"加 + 移"==（符号不参与数值运算）。例（+5）×（−3）：符 = 0⊕1 = 1（负）、数值 15 ⇒ ==−15==
            acc 处理每一位后右移，mq 存乘数，乘积低位 x放被乘数
          - ==除法（Division）==：==符号位异或==定==商符==；==数值位取绝对值相除==，两种求商算法：
            acc == 被除数余数 mq 商x除数
            - ==恢复余数法（Restoring）==：每步先==试减 R − 除数==，==R ≥ 0 则商 1、不恢复==，直接==左移一位==进入下一步；==R < 0 则商 0，并 R + 除数 把余数加回恢复原值==后再左移。直观但负余数需额外"恢复"一步、较慢
            - ==加减交替法（不恢复余数法）==：
              上商后 ==R − 除数==，
              ==余数 < 0 则商 0、下一步 先左移（移入下一位）再 + 除数==；
              ==余数 ≥ 0 则商 1、下一步 先左移再 − 除数==（省去恢复步骤），==异号商 0、同号商 1==，末位==恒置 1== 校正；是恢复余数法的优化，省掉恢复步、速度快。例（+15）÷（−3）：符 = 0⊕1 = 1（负）、数值 5 ⇒ ==−5==

        - ==补码加减乘除==：
          - ==[A + B]补 = [A]补 + [B]补==（符号位一起参与相加，最高位进位==自然丢弃==）
          - ==[A − B]补 = [A]补 + [−B]补==，其中 ==[−B]补 = 将 [B]补 连同符号位一起全部取反后 + 1==（称"求补"）
          - 例（4 位补码）：[5]补 = 0101、[−3]补 = 1101 → 0101 + 1101 = ==1==0010，==丢掉最高进位 1== → 0010 = ==+2== ✓（即 5 − 3 = 2）
          - ==乘法（Multiplication）==：
            - ==原码一位乘法==：==符号位单独异或==定结果符号，==数值位 == 被乘数依乘数每位**部分积累加 + 右移**——当前位为 1 加被乘数、为 0 不加，每步==部分积与乘数逻辑右移一位（高位补 0）==；n 位需 n 次加 / 移，硬件简单但**符号不参与**
            - ==补码一位乘法（Booth 算法）==：==符号位参与运算==，依乘数**相邻两位 y_i、y_{i−1}** 之差操作——==00 / 11 不加、01 加 [A]补、10 减 [A]补（即加 [−A]补）==，每步部分积与乘数==算术右移==；**统一处理正负数、符号自然正确**
          - ==除法（Division）==：
            - ==补码除法（加减交替法）==：==符号位参与==，按余数与除数**同号则减、异号则加**，每步==左移一位==、上商（余数 ≥0 商 1、<0 商 0），末位需**校正（恒置1法：末位商恒置为 1，再据末位余数符号校正）**；可直接对补码运算
        - ==移位运算（Shift）==：
          - ==逻辑移位（Logical）==：左移 / 右移**两端都补 0**，空位填 0、**移出位丢弃**；用于==无符号数 / 逻辑数据==，左移 ≈ ×2ⁿ、右移 ≈ ÷2ⁿ（仅对无符号数数值正确，有符号数右移会破坏符号）
          - ==算术移位（Arithmetic）==：用于==有符号数，符号位始终保持不变==，按编码不同规则有别（补位依原 / 反 / 补码而不同）：
            - ==原码算术移位==：符号位不变，==数值位左移补 0、右移补 0==；左移 ≈ ×2（溢出则丢高位），右移 ≈ ÷2（丢低位、损失精度）
            - ==反码算术移位==：==正数同原码==；负数 ==数值位左移补 1、右移补 1==（负数数值位是反码，空位补 1 才保持真值，左移 ≈ ×2）
            - ==补码算术移位==：==正数同原码==；负数 ==左移补 0、右移补符号位（符号扩展，补 1）==，左移 ≈ ×2（溢出则丢高位）、右移 ≈ ÷2（不丢符号、向下取整）；原理：负数补码 ==从最低位（右）起第一个 1 及其右边同原码数值位、该 1 左边（高位）取反==（记忆：**"最后一个 1 的后半部分同原码，前半部同补码"**），故右移空位补符号位（补 1）即可保持真值，是硬件实际采用的方式
          - ==循环移位（Rotate / Circular）==：移出的位==回收到另一端==，**不丢信息**；分==小循环（不含进位 CF）==与==大循环（含进位位 CF，连同 CF 一起转）==，常用于位操作、多字长数据拼接、加解密等
        - ==符号扩展（Sign Extension）==：将 n 位有符号数扩展到更宽字长（m 位）且**真值不变**，扩展的**高位补位依编码而不同**：
          - ==原码符号扩展==：==符号位不变==，扩展的**数值位高位补 0**（仅数值部分扩展，符号单独保留）
          - ==反码符号扩展==：==正数同原码（补 0）==；负数 ==扩展高位补 1==（因负数数值位是反码，高位补 1 才保持真值）
          - ==补码符号扩展==：==扩展高位全部填符号位==（正数补 0、负数补 1），**统一用符号位副本填充**、无需区分正负——这正是补码算术右移「符号扩展补 1」的依据，硬件最简洁
          - ==定点小数扩展==：定点小数（符号位 . 小数位）扩展字长时，**符号位不变**、在**小数低位补 0** 以扩展精度；原码 / 补码小数低位补 0（如正数 `0.101`=+0.625 扩到 8 位 = `0.101 0000`），**反码负数小数低位补 1**；补码小数在符号位侧仍按补码规则（高位补符号位），即「高位补符号位 + 低位补 0」，例：`1.100`（−0.5）扩 8 位 = `1.100 0000`（高位补 1、低位补 0）✓
        - ==边界对齐（Alignment）==：数据在内存中存放时**首地址须是对齐值的整数倍**（如 4 字节 int 的地址须为 4 的倍数），否则发生**非对齐（misaligned）访问**：
          - ==对齐规则（结构体）==：① ==成员对齐==——每个成员的**偏移地址是其大小（或对齐值）的整数倍**，不满足则在其前**填充（padding）**；② ==整体对齐==——**结构体总大小是其最大成员对齐值的整数倍**，末尾补齐
          - ==举例==：`struct{ char a; int b; short c; }` ⇒ a 偏移 0、b 补 3 字节后偏移 4、c 偏移 8，==总大小 12==（末尾再补 2 字节凑齐 4 的倍数）
          - ==为何要对齐==：CPU / 总线按**字（多个字节）**访存，==对齐数据一次访存即可取出==；==未对齐需跨字拆分再拼接==，==降低速度、甚至触发硬件异常==（部分架构不支持非对齐访问）——本质是==以空间换时间==
          - ==说明==：==按字节编址、按字 / 对齐边界访问==效率最高；可用 `#pragma pack` / `__attribute__((packed))` 强制**紧凑存放（取消填充）**以省空间，代价是访问变慢
        - ==大小端（Endianness）==：多字节数据在内存中==各字节的存放顺序==，分大端、小端两种：
          - ==大端序（Big-Endian）==：==高位字节存放在低地址==（==最高有效字节 MSB 在前==），符合人类书写习惯；如 ==网络字节序（TCP/IP）==、SPARC / PowerPC 等传统采用
          - ==小端序（Little-Endian）==：==低位字节存放在低地址==（==最低有效字节 LSB 在前==）；==x86 / x86-64 及 ARM（默认）== 采用，利于低精度运算与类型截断
          - ==举例（32 位 0x12345678 存于地址 0x1000）== ⇒ ==大端：12 34 56 78==（按地址由低到高）、==小端：78 56 34 12==（恰好相反）
          - ==要点==：==只影响多字节数据的字节排列顺序==，==不改变单字节数据，也不改变数值本身的二进制值==；==跨平台通信 / 文件存储须统一字节序==（如网络序 ↔ 主机序转换 htons / ntohl），否则出现"字节序不一致"的错误
        - ==强制类型转换（Type Conversion）==：不同数据类型间的相互转换，核心是==扩展（加长）/ 截断（缩短）/ 重解释（同长换码）==，以及由此带来的==精度丢失与溢出==：
          - ==短整型 → 长整型（扩展）==：==有符号数（补码）按符号扩展==（高位补符号位），==无符号数按零扩展==（高位补 0）；两者==真值均保持不变==
          - ==长整型 → 短整型（截断）==：==直接截取低位、丢弃高位==（保留低 n 位），==可能改变真值、发生溢出或符号翻转==（如 int → short）
          - ==有符号 ↔ 无符号（同字长）==：==位模式不变、仅改变解释方式==——同一二进制串按有 / 无符号解读==数值可能突变==（如 1111：有符号 = −1、无符号 = 15）；C 语言隐式转换即按此规则
          - ==整型 ↔ 浮点型==：==int → float== 可能因==尾数位数不足丢精度==（大整数不能精确表示）；==float → int== 则==截断小数部分（向零取整）==，==超出整数范围时结果未定义 / 溢出==
          - ==存储编码说明（是否用补码）==：==机器中有符号整数一律以补码存储==（故符号扩展、截断都按==补码位模式==处理），==无符号整数直接以无符号二进制存储==（相当于"正数原码"，无补码概念）；==类型转换本身不产生新编码==，只是对==同一串计算机内部码（补码 / 无符号二进制）==做==扩展、截断或重新解释==。注意：==浮点数不用补码==，采用 ==IEEE 754==（符号位 + 移码阶码 + 原码尾数）⇒ ==int ↔ float 是真正的数值换算==、需按规格化重新编码，而非位模式复用
        - ==溢出判断（三种方法）==：
          - ==上溢（正溢 / Overflow）与下溢（负溢 / Underflow）==：
            结果**超出当前字长可表示范围**即发生溢出，分两种
            ==上溢出（正溢）==：结果**大于最大正数**（正向越界），如==两正数相加却得负==（符号位由 0 变 1）；
            ==下溢出（负溢）==：结果**小于最小负数**（负向越界），如==两负数相加却得正==（符号位由 1 变 0）。
            双符号位中分别记作 ==01（上溢）== 与 ==10（下溢）==
          - ==① 单符号位（模 2 补码，结果符号异常，离散公式）==：==溢出 OF = ¬(A_s ⊕ B_s) · (A_s ⊕ S_s) = A_s B_s S_s' + A_s' B_s' S_s==（A_s、B_s 为两操作数符号位，S_s 为结果符号位；后者为前式的与或展开）；即仅当==操作数同号==且==结果符号与操作数相反==才溢出——只有 **正 + 正** 与 **负 + 负** 会溢出，**正 + 负（异号）永不溢出**（结果绝对值 ≤ 较大操作数绝对值，不会越界）
          - ==② 进位异或法（离散逻辑公式）==：==溢出标志 OF = C_f ⊕ C_d = ¬C_f·C_d + C_f·¬C_d==，其中 ==C_f== 为**符号位的进位输出**、==C_d== 为**最高数值位向符号位的进位输入**；**直接用进位位区分上下溢**：==上溢（正溢）= ¬C_f · C_d==（正加正：符号位无进位、最高数值位有进位），==下溢（负溢）= C_f · ¬C_d==（负加负：符号位有进位、最高数值位无进位）；二者相异（⊕ = 1）即溢出，相同（= 0）无溢出（结果恰为 0 时亦无溢出）
          - ==③ 双符号位（变形补码 / 模 4 补码）==：用==两位符号位 S₁S₂==——==00 = 正（无溢）、11 = 负（无溢）、01 = 正溢（上溢）、10 = 负溢（下溢）==；判据 ==S₁ ⊕ S₂ = 1 ⇒ 溢出==，且 ==S₁ 仍是结果的正确符号==（最高符号位参与运算，第二符号位丢进位）
      - ==浮点数（Floating-Point）==
        以==符号 + 阶码 + 尾数==表示，兼顾==范围大与相对精度稳定==（小数点位置浮动）：
        - ==IEEE 754 格式==：==1 位符号 S + 移码阶码 E + 原码尾数 M==
          - ==单精度 float（32 位）==：==S 1 位 + E 8 位（偏移量 127）+ M 23 位==
          - ==双精度 double（64 位）==：==S 1 位 + E 11 位（偏移量 1023）+ M 52 位==
          - ==扩展精度 long double（平台相关）==：==位数依实现而定==——
            - ==x86（x87 FPU）==：==80 位 = S 1 位 + E 15 位（偏移量 16383）+ M 64 位==（十进制有效位 ≈ 18~19 位），内存对齐后占 ==12 / 16 字节==
            - ==IEEE 754 quad（binary128）==：==128 位 = S 1 位 + E 15 位（偏移量 16383）+ M 112 位==，精度与范围最高
            - ==Windows / MSVC==：==long double 与 double 相同（64 位）==，并非真正的扩展精度
        - ==阶码用移码（偏置）==：==E = 真实阶码 + 偏移量==，便于==按无符号数直接比较大小==、简化对阶
        - ==尾数隐含最高位 1==：规格化数形如 ==1.M==，==整数位的 1 隐含不存储== ⇒ 实际尾数精度 ==24 / 53 位==
        - ==真值公式==：==x = (−1)^S × 1.M × 2^(E − 偏移量)==
        - ==特殊值==：==E 全 0== ⇒ M=0 为 ==±0==、M≠0 为==非规格化数==（下溢区；==隐含最高位为 0（即 0.M）而非 1==，value = (−1)^S × 0.M × 2^(1−偏移量)，==例（float）`0 00000000 000…001` = 2^(−23) × 2^(1−127) = 2^(−23) × 2^(−126) = +2^(−149)（最小正浮点数），用于平滑衔接 0 与最小正规数 2^(−126)==）；==E 全 1== ⇒ M=0 为 ==±∞==、M≠0 为 ==NaN==（非法运算）
        - ==定点 vs 浮点==：定点==小数点位置固定==（范围小、精度均一、实现简单、速度快）；浮点==小数点浮动==（范围大、相对精度稳定、硬件复杂）
        - ==规格化（Normalization）==：使尾数满足==规格化形式==（保证 ==1/2 ≤ |M| < 1==、有效位最多），==判据随编码而异==：
          - ==原码规格化==：==尾数最高数值位必为 1==（与符号位无关）——正数 ==0.1xxx…==、负数 ==1.1xxx…==；不满足则==左移直至最高数值位为 1==（阶码相应减 1）
          - ==补码规格化==：==符号位与最高数值位相反== 即为规格化——正数 ==0.1xxx…==、负数 ==1.0xxx…==（负数补码最高数值位为 0，故与符号位相异）
          - ==左规（向左规格化）==：尾数运算后出现 ==0.0xxx…（正）/ 1.1xxx…（负）== 等未规格化形式，则==尾数左移、阶码减 1==，反复进行直至满足规格化判据
          - ==右规（向右规格化）==：尾数求和进位致 ==|M| ≥ 1==（双符号位 ==01.xxx / 10.xxx== 溢出）时，==尾数右移一位、阶码加 1==，通常一次即可
          - ==浮点溢出（只看阶码）==：==浮点数溢出完全由阶码决定==（尾数进位用右规解决、不算浮点溢出）：
            - ==上溢（Overflow）==：==阶码 > 最大阶码== ⇒ 数的绝对值过大、超出表示范围，==报"浮点溢出"==，IEEE 754 默认结果为 ==±∞==
            - ==下溢（Underflow）==：==阶码 < 最小阶码== ⇒ 数的绝对值过小、趋于 0，==一般按机器零（0）处理==、不报错；IEEE 754 经 ==非规格化数== 平滑过渡到 0
          - ==是否区分正负==：==浮点的上溢 / 下溢只按阶码大小判定、不区分正负==——正负由==符号位 S 单独决定==，故 ==正数绝对过大 = 正上溢（+∞）、负数绝对过大 = 负上溢（−∞）==，==上溢 / 下溢都可带 ± 号==（结果符号随原数符号）
          - ==与定点溢出的区别==：定点溢出看结果**数值位 / 符号位**异常（如两正相加得负）；==浮点溢出只看阶码==，==尾数进位只需右规（尾数右移、阶码加 1）、不视为溢出==。注意 ==术语含义不同==：==定点「正溢 / 负溢」按结果正负方向区分==，==浮点「上溢 / 下溢」按阶码（绝对值）大小区分==，不可混用
        - ==浮点加减运算步骤==：浮点加减须依次经过五步（==对阶 → 求和 → 规格化 → 舍入 → 溢出判断==）：
          - ==① 对阶==：==小阶向大阶看齐==——将==阶码较小者的尾数右移==（每右移一位、阶码加 1），使两数阶码相等，==避免"大数吃小数"丢精度==
          - ==② 尾数求和 / 差==：对阶后==尾数按定点加减规则求和或差==（补码相加），结果可能产生进位
          - ==③ 规格化==：结果==非规格化（0.0xxx / 1.1xxx）则左规==（尾数左移、阶码减 1）；==尾数进位溢出（01.xxx / 10.xxx）则右规==（尾数右移、阶码加 1），使尾数满足 ==1/2 ≤ |M| < 1==
          - ==④ 舍入==：右规 / 对阶的右移会丢弃低位，须==舍入==——常见 ==0 舍 1 入法==、==恒置 1 法==、==就近舍入（IEEE 754 默认，就近取偶）==
          - ==⑤ 溢出判断==：==只看阶码==——==阶码上溢 ⇒ 浮点溢出（±∞）==，==阶码下溢 ⇒ 按机器零处理==（尾数进位已由右规解决、不算溢出）
        - ==强制类型转换（浮点 ↔ 整数）==：==浮点与整数编码完全不同==（浮点 = 符号 + 移码阶码 + 原码尾数；整数 = 补码 / 无符号二进制），故转换须==按数值真正重新编码==、不能复用位模式：
          - ==浮点 → 整数（float / double → int）==：==截断小数部分、向零取整==（3.9 → 3、−3.9 → −3，C 语言直接截断）；==超出整数可表示范围时结果未定义（溢出）==
          - ==整数 → 浮点（int → float / double）==：先把绝对值==规格化成 1.M × 2^E==，再写入 ==S / 移码阶码 / 尾数==；==int → float 可能因尾数仅 23 位而丢精度==（> 2²⁴ 的整数不能精确表示），==int → double（52 位尾数）通常可精确==（> 2⁵³ 仍会丢）
          - ==整数 → 浮点步骤==：① 定符号 → S；② 绝对值==规格化==为 1.M × 2^E；③ ==阶码 E + 偏移量== 写入阶码字段；④ ==尾数 M 存入（隐含的 1 不存）==；==舍入可能引入误差==
          - ==边界 / 异常==：==±∞、NaN 转整数结果未定义==；==超范围浮点转整数 ⇒ 溢出==；==大整数转浮点 ⇒ 精度丢失==（这正是浮点"不能精确表示所有整数"的原因）
      - ==校验码== <!-- markmap: foldAll -->
        - ==码字（Code Word）==：由若干==二进制代码位==组成的一个==基本编码单位==，是==信息位 + 校验位（冗余位）==的组合；==码字长度 n = 信息位 k + 校验位 r==。所有码字构成==编码集合==，其中==合法码字==（有效编码）之间的最小差异即==码距==，其余为==非法码字（禁用码）==；检错原理：出错后若落入==非法码字==则可检出，若误变为另一==合法码字==则漏检
        - ==码距（Hamming Distance）==：==两个码字之间的距离==——把两个码字==逐位比较，取值不同的位数==，即 ==d(x,y) = Σ(xᵢ ⊕ yᵢ)==（==异或后 1 的个数==）；如 0011 与 0001 仅第 3 位不同，距离 = 1；1010 与 0101 逐位全反，距离 = 4。一种编码的==码距==是==所有合法码字之间距离的最小值==。==码距 d== 与检纠错能力：==检 e 位错需 d ≥ e+1==；==纠 t 位错需 d ≥ 2t+1==；检 e 纠 t（e>t）需 d ≥ e+t+1
        - ==奇偶校验（Parity）==：在 ==k 位信息位==后附加 ==1 位校验位==，使==整个码字（信息位 + 校验位，共 k+1 位）==中 ==1 的个数==为==奇数（奇校验）==或==偶数（偶校验）==
          - ==1 的个数包括校验位本身==——校验位的取值正是由==信息位中 1 的个数的奇偶性==反推得出（奇校验：信息位 1 的个数为偶则校验位置 1，为奇则置 0；偶校验反之）
          - ==发送 / 存储的单位是含校验位的整个码字==（k+1 位），接收端对==整个码字==重新统计 1 的个数判断奇偶是否符合约定
          - ==码距 = 2==（指==含校验位后==的码字之间的最小距离）：==只能检 1 位错、不能纠错==；==检不出偶数位错==（2 位同时出错时 1 的奇偶性不变，与合法码字无异）；无法定位错误位置，故常用于==低速/短距离==或==仅提示重传==的场景
        - ==海明码（Hamming Code）==：==多重奇偶校验==，==检 2 位错、纠 1 位错==（码距 = 3）；校验位放在 ==2ⁱ 位置（1、2、4、8…）==，每个校验位负责==位号二进制中对应位为 1==的那些位；==出错位数 = 各校验组结果（指错字）拼接==，取反即纠正
          - ==奇校验还是偶校验==：==通常为偶校验==（教材/考试默认）——每个校验位使其==所在校验组（含该校验位自身）==内 ==1 的个数为偶数==；无错时各组校验结果 ==全 0==，指错字 = 0。也可用==奇校验==（组内 1 的个数为奇数，无错时各组结果为全 1），==两者纠错能力相同==，仅指错字的==0/1 约定相反==；故做题时==先确认题目约定的校验方式==，==默认按偶校验==
          - ==指错字（Syndrome）==：把各校验组（P₁、P₂、P₄…）的校验结果==按高位到低位（或约定的顺序）拼接==得到的二进制数，其==值 = 出错位的编号==；该位==取反即完成纠正==（纠错对象可以是==信息位或校验位本身==，均能纠）
          - ==计算示例：信息位 1010，偶校验==
            - ==① 求校验位个数 r==：满足 ==2ʳ ≥ k + r + 1==（k=4 为信息位位数）；试 r=3：2³=8 ≥ 4+3+1=8 ==成立==，故 ==r=3==，码字总长 ==n = k+r = 7==
            - ==② 排位==：校验位 P₁/P₂/P₄ 放在位号 ==1/2/4==（即 2⁰/2¹/2²）；信息位 D₁D₂D₃D₄ = ==1/0/1/0== 依次填入位号 ==3/5/6/7==；于是位号 1~7 = P₁、P₂、D₁(1)、P₄、D₂(0)、D₃(1)、D₄(0)
            - ==③ 分组求校验位==：Pi 负责==位号二进制中第 i 位为 1==的位。注意 =="含自身"有两层含义，易混==：
              - ==位号归属上"含自身"（成立）==：Pi 自己所在的位号（P₁=位1、P₂=位2、P₄=位4）其二进制也满足"第 i 位为 1"，故 ==Pi 所在的位属于它自己的校验组==（位1=001 第0位为1→属P₁组；位2=010 第1位为1→属P₂组；位4=100 第2位为1→属P₄组）。==检错时是对含 P 的完整码字统计该组奇偶==
              - ==求 Pi 的值时不含 P 的既有值（你的理解对）==：此时 Pi 是未知量，做法是把 ==Pi 当作未知数列入方程==，令"==组内所有位（含 Pi 位）异或 = 0=="（偶校验）==反解==；==等价简便算法：Pi = 该组所有信息位按位异或==（只异或信息位，==不把 P 自己算进去==），两者结果一致
              - P₁ 管位 ==1、3、5、7== = P₁、1、0、0 → P₁⊕1⊕0⊕0 = 0 → ==P₁ = 1==（简便法：信息位 1⊕0⊕0 = ==1==，一致）
              - P₂ 管位 ==2、3、6、7== = P₂、1、1、0 → P₂⊕1⊕1⊕0 = 0 → ==P₂ = 0==（简便法：1⊕1⊕0 = ==0==，一致）
              - P₄ 管位 ==4、5、6、7== = P₄、0、1、0 → P₄⊕0⊕1⊕0 = 0 → ==P₄ = 1==（简便法：0⊕1⊕0 = ==1==，一致）
            - ==④ 得完整海明码==（位号 1→7）：P₁ P₂ D₁ P₄ D₂ D₃ D₄ = ==1 0 1 1 0 1 0==
            - ==⑤ 检错与纠错==：设==位 6==（D₃）出错，收到 ==1 0 1 1 0 0 0==；重新分组校验（偶校验应全 0）：组 P₁(位1,3,5,7)=1⊕1⊕0⊕0===0 正常==；组 P₂(位2,3,6,7)=0⊕1⊕0⊕0===1 异常==；组 P₄(位4,5,6,7)=1⊕0⊕0⊕0===1 异常==；==指错字 = P₄P₂P₁ = 110₂ = 6== → ==第 6 位出错==，将其==取反（0→1）即纠正==

              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 980 650" font-family="-apple-system,Segoe UI,Microsoft YaHei,sans-serif">
                <rect width="100%" height="100%" fill="#ffffff"/>
                <text x="490" y="34" text-anchor="middle" font-size="18" font-weight="bold" fill="#263238">海明码分组（7 位码字 P₁P₂D₁P₄D₂D₃D₄ · 三圆文氏图）</text>
                <text x="490" y="58" text-anchor="middle" font-size="12.5" fill="#546e7a">每个圆 = 一个校验组；圆内数字 = 位号，其下为位号的二进制——哪几位为 1，该位就属于哪几个组</text>
                <!-- 三个校验组圆 -->
                <circle cx="420" cy="230" r="115" fill="#1565c0" fill-opacity="0.13" stroke="#1565c0" stroke-width="2.5"/>
                <circle cx="560" cy="230" r="115" fill="#2e7d32" fill-opacity="0.13" stroke="#2e7d32" stroke-width="2.5"/>
                <circle cx="490" cy="350" r="115" fill="#e65100" fill-opacity="0.13" stroke="#e65100" stroke-width="2.5"/>
                <!-- 组标签 -->
                <text x="300" y="145" text-anchor="middle" font-size="18" font-weight="bold" fill="#1565c0">P₁</text>
                <text x="300" y="163" text-anchor="middle" font-size="11" fill="#1565c0">位 1,3,5,7</text>
                <text x="680" y="145" text-anchor="middle" font-size="18" font-weight="bold" fill="#2e7d32">P₂</text>
                <text x="680" y="163" text-anchor="middle" font-size="11" fill="#2e7d32">位 2,3,6,7</text>
                <text x="490" y="492" text-anchor="middle" font-size="18" font-weight="bold" fill="#e65100">P₄</text>
                <text x="490" y="510" text-anchor="middle" font-size="11" fill="#e65100">位 4,5,6,7</text>
                <!-- 位号（数字 + 位号二进制） -->
                <g text-anchor="middle" font-weight="bold">
                  <text x="345" y="200" font-size="21" fill="#263238" stroke="#ffffff" stroke-width="4" paint-order="stroke">1</text>
                  <text x="345" y="218" font-size="11" fill="#546e7a" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">001</text>
                  <text x="490" y="182" font-size="21" fill="#263238" stroke="#ffffff" stroke-width="4" paint-order="stroke">3</text>
                  <text x="490" y="200" font-size="11" fill="#546e7a" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">011</text>
                  <text x="635" y="200" font-size="21" fill="#263238" stroke="#ffffff" stroke-width="4" paint-order="stroke">2</text>
                  <text x="635" y="218" font-size="11" fill="#546e7a" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">010</text>
                  <text x="490" y="262" font-size="21" fill="#263238" stroke="#ffffff" stroke-width="4" paint-order="stroke">7</text>
                  <text x="490" y="280" font-size="11" fill="#546e7a" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">111</text>
                  <text x="445" y="296" font-size="21" fill="#263238" stroke="#ffffff" stroke-width="4" paint-order="stroke">5</text>
                  <text x="445" y="314" font-size="11" fill="#546e7a" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">101</text>
                  <text x="535" y="296" font-size="21" fill="#263238" stroke="#ffffff" stroke-width="4" paint-order="stroke">6</text>
                  <text x="535" y="314" font-size="11" fill="#546e7a" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">110</text>
                  <text x="490" y="424" font-size="21" fill="#263238" stroke="#ffffff" stroke-width="4" paint-order="stroke">4</text>
                  <text x="490" y="442" font-size="11" fill="#546e7a" stroke="#ffffff" stroke-width="3.5" paint-order="stroke">100</text>
                </g>
                <!-- 说明 -->
                <rect x="100" y="530" width="780" height="106" rx="8" fill="#f5f5f5" stroke="#90a4ae" stroke-width="2"/>
                <text x="490" y="556" text-anchor="middle" font-size="13" fill="#37474f">规则：Pi 管「位号二进制中第 i 位为 1」的所有位（含自身位号）· 例：位 5 = 101 → 属 P₁、P₄</text>
                <text x="290" y="584" text-anchor="middle" font-size="13" font-weight="bold" fill="#1565c0">P₁ 组：位 1、3、5、7</text>
                <text x="490" y="584" text-anchor="middle" font-size="13" font-weight="bold" fill="#2e7d32">P₂ 组：位 2、3、6、7</text>
                <text x="690" y="584" text-anchor="middle" font-size="13" font-weight="bold" fill="#e65100">P₄ 组：位 4、5、6、7</text>
                <text x="490" y="608" text-anchor="middle" font-size="12.5" fill="#37474f">检错：各组分别偶校验（组内 1 的个数为偶）→ 指错字 = P₄P₂P₁，其值即出错位号；全 0 则无错</text>
                <text x="490" y="628" text-anchor="middle" font-size="12.5" fill="#37474f">求 Pi：Pi = 该组所有信息位按位异或（等价于令「组内全部位含 Pi 异或 = 0」反解）</text>
              </svg>
        - ==CRC 循环冗余校验==：在 ==k 位信息位==后附加 ==r 位校验位==，构成 ==n = k+r 位==码字；收发双方约定==生成多项式 G(x)==，发送端用==模 2 除法==（异或，不借位）求余数作校验位；接收端==余数若为 0 则无错==；==可检多位错、突发错==，广泛用于==磁盘/网络==；纠错需配合重传（ARQ）
          - ==计算示例：信息位 101001，G(x) = x³ + x² + 1==
            - ==① 定参数==：G(x) = x³+x²+1 → 其系数位串为 ==1101==（最高次 ==r = 3==）⇒ ==校验位 3 位==；信息位 ==k = 6==（==101001==）；码字总长 n = k+r = ==9==
            - ==② 信息位左移 r 位==（末尾补 r 个 0）：101001 → ==101001000==
            - ==③ 模 2 除法求余数==（÷ ==1101==）：规则 ==首位为 1 → 商 1 并异或除数；为 0 → 商 0、异或 0000==
              - ==⊕0000 就是"不变"==：因为 ==x ⊕ 0 = x==，所以 ==0111 ⊕ 0000 = 0111==，余数==原样保留==；它表示这一步 =="不够除、什么都不减"==（当前最高次低于除数最高次），写出来只是==让每一步的形式统一==，实际==等价于跳过==
              - 每次异或后 ==去掉首位==，再 ==移入下一位==（异或即不进位不借位）
              - 载入前 4 位 ==1010==：首位 1 → ⊕1101 = ==0111== → 去首位 ==111==
              - 移入 d₅ = 0 → ==1110==：首位 1 → ⊕1101 = ==0011== → 去首位 ==011==
              - 移入 d₆ = 1 → ==0111==：首位 0 → ⊕0000 = ==0111== → 去首位 ==111==
              - 移入 d₇ = 0 → ==1110==：首位 1 → ⊕1101 = ==0011== → 去首位 ==011==
              - 移入 d₈ = 0 → ==0110==：首位 0 → ⊕0000 = ==0110== → 去首位 ==110==
              - 移入 d₉ = 0 → ==1100==：首位 1 → ⊕1101 = ==0001== → 去首位 ==001==
              - ==余数 = 001==（3 位 = r 位）⇒ ==校验位 FCS = 001==
            - ==④ 得发送码字==：信息位 + 校验位 = 101001 + 001 = ==101001001==
            - ==⑤ 接收端检错==：用收到的 ==101001001== 同样 ÷1101 做模 2 除（末位为 1，最后一步 ==1101 ⊕ 1101 = 0000==）→ ==余数 = 000 → 无错==；==余数非 0 则有错==。注意 ==CRC 余数不能定位出错位置==，故只检错、配合 ==重传（ARQ）==
        - 考点提示：==奇偶校验（1 位、检错）→ 海明码（2ᵏ ≥ n+k+1、纠 1 检 2）→ CRC（2^r ≥ K+R+1）（模 2 除、检多位）==，检纠错能力随==码距==与==冗余位==增加而增强
      - ==加法器实现（Adder）==：ALU 的核心部件，==加法是一切算术运算的基础==（减法 = 加补码、乘法 = 加 + 移、除法 = 加减 + 移）：
        - ==一位全加器（FA）==：输入==两个加数 A、B 及低位进位 C_in==，输出==本位和 S、向高位进位 C_out==：==S = A ⊕ B ⊕ C_in==、==C_out = AB + (A ⊕ B)C_in==
        - ==串行（行波）进位加法器==：n 个全加器==级联、进位逐级传递==，==结构简单，但进位延迟与位长成正比、速度慢==
        - ==先行进位（超前进位）加法器（CLA）==：由==进位生成 Gᵢ = Aᵢ·Bᵢ== 与==进位传递 Pᵢ = Aᵢ ⊕ Bᵢ== 推出 ==Cᵢ₊₁ = Gᵢ + Pᵢ·Cᵢ==，==展开后各位进位可并行求出==；==速度快、代价是电路复杂==
        - ==分组并行进位==：折中方案——==组内并行（CLA）、组间串行或并行==（如 4 位一组），兼顾速度与成本
    - ==指令系统==
      - ==指令格式==：
        - 指令分为 操作码 地址码 两部分
        - 根据地址码数目不同分类
          - 零地址指令
            - 不需要操作数
            - 操作数默认放置在栈顶
          - 一地址指令
          - 二地址指令
          - 三地址指令
          - 四地址指令
        - 根据指令长度分类
          - 一条指令的总长度
          - 定长指令字结构
          - 变长指令字结构
        - 根据操作码的长度不同分类
          - 定长操作码结构
          - ==变长操作码结构（扩展操作码）==：
            ==操作码字段长度随指令不同而变==，
            用「==扩展==」办法把不用的编码借给更长的操作码，
            ==在不加长指令字的前提下表示更多指令==
            - ==扩展原理==：
              ==把一部分编码保留为「扩展标志」（通常取全 1）==，
              其后再接若干位构成更长的操作码。例（4 位一段）：
              - ==4 位操作码==：==可编 15 条==（0000 ~ 1110），==留 1111 作扩展==
              - ==8 位操作码==：在 1111 后再接 4 位，==再加 15 条==（1111 0000 ~ 1111 1110），留 1111 1111 继续扩展
              - ==12 位操作码==：==再加 15 条== …… ==每多一段加 15 条==（总指令数 = 15 × 段数）
            - ==设计原则==：
              ① ==使用频繁的指令用短操作码、不频繁的用长操作码==；
              ② ==短码不能是长码的前缀==（否则译码产生歧义）
              ==已被定义为操作码的编码，不能再作为更长操作码的前缀==
            - ==与定长操作码对比==：
              ==定长==译码简单、但==指令条数固定为 2ⁿ==；
              ==变长==灵活、==能表示更多指令==，但==译码复杂、需逐层判断长度==
            - ==适用==：==变长操作码多用于 CISC==（指令多、格式灵活），==定长多用于 RISC==
        - 根据操作类型分类
          - 数据传送
            - LOAD
            - STORE
          - 算数逻辑运算
          - 位移操作
          - 转移操作
          - 输入输出操作
      - ==寻址方式==：
        - 指令寻址
          - 顺序寻址
          - 跳跃寻址
        - 数据寻址
          - 本条指令地址码指明的地址，地址码包含，寻址特征:指明怎么找，形式地址:表明 地址值
          - 10种寻址特征
            - 偏移寻址
              - 相对寻址 pc + a = ea
              - 基址寻址 br + a = ea br由操作系统管理 base
              - 变址寻址 ix + a = ea ix由程序员管理 index
            - 堆栈寻址
            - 隐含寻址:指令中的地址是默认的，不显式给出 
            - 立即寻址:指令中的地址 是操作数
            - 直接寻址:指令中的地址即为真实内存地址
            - 间接寻址:指令中的地址为 真实地址 的地址，即在内存中跳了一下
            - 寄存器寻址:指令中的地址 指向一个寄存器
            - 寄存器间接寻址:指令中的地址 指向一个寄存器,寄存器中的值为内存中的地址
      - ==CISC 与 RISC== 区别
        - ==对比表==：

          | ==对比维度== | ==CISC（复杂指令集）== | ==RISC（精简指令集）== |
          | --- | --- | --- |
          | ==指令系统== | ==复杂、庞大== | ==简单、精简== |
          | ==指令数目== | ==多==（一般 > 200 条） | ==少==（一般 < 100 条） |
          | ==指令字长== | ==不固定、变长== | ==固定、定长== |
          | ==寻址方式== | ==多== | ==少== |
          | ==可访存指令== | ==不加限制，多数指令可直接访存== | ==只有 LOAD / STORE 可访存== |
          | ==各种指令执行时间== | ==相差悬殊（复杂指令耗时长）== | ==绝大多数在一个时钟周期内完成== |
          | ==各种指令执行频度== | ==相差悬殊（常用指令占比高）== | ==相差不大（各指令频度均衡）== |
          | ==通用寄存器数量== | ==较少== | ==较多== |
          | ==目标代码== | ==难以优化、代码较短== | ==可优化、代码较长== |
          | ==控制方式== | ==绝大多数为微程序控制== | ==绝大多数为硬布线控制== |
          | ==流水线== | ==难以实现流水线== | ==便于实现流水线== |
          | ==单条指令功能== | ==可完成复杂操作、多步访存== | ==只完成一个基本操作== |
          | ==主频 / 功耗== | ==主频低、功耗高== | ==主频高、功耗低== |
          | ==代表机型== | ==x86（Intel / AMD）== | ==ARM、MIPS、RISC-V、PowerPC== |
    - ==存储系统== <!-- markmap: foldAll -->
      - 存储系统基本概念
        - 层次结构：==寄存器-Cache—主存—辅存-外存==；==SRAM/DRAM==、刷新
        - 主存和辅存数据交换：硬件+操作系统 完成
        - 主存和cache数据交换： 硬件 完成
        - 性能指标
          - 存取容量
          - 单位成本
          - 存储速度
        - 存取方式（按==存取方式==对存储器分类）：
          - ==RAM（随机存取存储器）==：==任一单元的存取时间与所在位置无关==，可任意随机读写；
            分 ==SRAM（触发器存储、快、贵，用于 Cache）== 与 ==DRAM（电容存储、需定时刷新、集成度高，用于主存）==
          - ==SAM（顺序存取存储器）==：==按顺序读写、存取时间与位置有关==，须从当前位置逐一移到目标（如==磁带==），速度慢
          - ==DAM（直接存取存储器）==：==先直接定位到目标存储区（如磁道）、再在该区内顺序查找==（如==磁盘==），介于随机与顺序之间
          - ==CAM（内容可寻址 / 相联存储器）==：==按内容（而非地址）并行访问==、一次比较所有单元找出匹配项；用于 ==Cache 相联映射、TLB、路由表== 等
      - ==主存储器的基本组成==
        - 半导体元件的原理
          - MOS
          - 电容
          - 译码器 - 地址总线
          - 数据线
          - 片选线
          - 读写控制线
        - 存储芯片的基本原理
        - 如何实现不同的寻址方式
      - ==SRAM 与 DRAM==：
        - ==SRAM（静态）==：用==双稳态触发器==存储——==快、功耗大、集成度低、无需刷新==，用于 ==Cache==
        - ==DRAM（动态）==：用==电容==存电荷——==慢、集成度高、便宜、需定时刷新==，用于==主存==
          - ==为何要刷新==：电容会==漏电==，须在电荷消失前（典型 ==2ms 刷新周期==）==按行读出并重写==（读出即刷新）以保持数据，==以"行"为单位==刷新
          - ==集中刷新==：
            在刷新周期内==集中一段时间连续刷新所有行==、其余时间全部用于读写；
            ==优点：读写不被刷新打断==，
            ==缺点：存在"死时间（死区）"==，刷新期间不能访存（死时间 ≈ 行数 × 存取周期）
          - ==分散刷新==：
            ==每个存取周期拆成"读写 + 刷新一行"两段==；
            ==优点：无死区、无停顿==，
            ==缺点：存取周期被拉长、系统速度下降，且刷新过于频繁==
          - ==异步刷新==：
            ==把刷新周期（2ms）均分给各行==（如 2ms ÷ 128 ≈ 15.6μs），
            ==每隔一个间隔刷新一行==、一个周期内刷完所有行；
            ==兼顾前两者（既无明显死区又不过频），最常用==
      - ==只读存储器 ROM==：==非易失（断电不丢失）==、正常只读；发展类型：==MROM（掩膜）→ PROM（一次编程）→ EPROM（紫外擦除）→ EEPROM（电擦除）→ Flash（闪存）==
      - ==主存储器与 CPU 的连接==
        - ==控制线说明（CS / CE / WE / OE / WR）==：存储芯片的==控制信号==（除地址线、数据线外），多为==低电平有效==（符号带横线，如 C̄S̄）：
          - ==CS（Chip Select，片选）==：==选中该芯片==，仅被选中的芯片才能读写，一般由==高位地址译码产生==
          - ==CE（Chip Enable，芯片使能）==：与 CS 同义，==使能芯片工作==（部分芯片用 CE 命名）
          - ==WE（Write Enable，写使能）==：==控制写操作==（低有效），允许把数据写入芯片
          - ==WR（Write，写信号）==：==写控制信号==（低有效，写作 W̄R），作用同 WE
          - ==OE（Output Enable，输出使能）==：==读操作时允许芯片输出数据==到数据总线（低有效），避免==总线冲突==
          - ==配对关系==：==CS / CE 决定"选哪片"==；==WE / WR 与 OE 决定"读还是写"==——写时 WE / WR 有效、OE 无效；读时 OE 有效、WE / WR 无效
        - 单块存储芯片与cpu的连接 
          - 数据总线
          - 地址总线
          - 控制总线
            - 片选线
            - 读控制线
            - 写控制线
        - 多块存储芯片与cpu的连接 
          - 位扩展法
            - 增加主存的存储字长
            - ==示例图==（位扩展法：两片 16K×4 芯片 → 16K×8 存储器）：

              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 430" font-family="-apple-system,Segoe UI,Microsoft YaHei,sans-serif">
                <rect width="100%" height="100%" fill="#ffffff"/>
                <defs>
                  <marker id="ah" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto">
                    <path d="M0,0 L7,3 L0,6 Z" fill="#5f6368"/>
                  </marker>
                </defs>
                <text x="360" y="24" text-anchor="middle" font-size="15" font-weight="bold" fill="#263238">位扩展法示意：两片 16K×4 芯片 → 16K×8 存储器</text>

                <!-- CPU -->
                <rect x="20" y="150" width="130" height="130" rx="8" fill="#e8f0fe" stroke="#1a73e8" stroke-width="2"/>
                <text x="85" y="212" text-anchor="middle" font-size="15" font-weight="bold" fill="#1a73e8">CPU</text>
                <text x="85" y="234" text-anchor="middle" font-size="11" fill="#5f6368">16K×8</text>

                <!-- 芯片 1 -->
                <rect x="430" y="45" width="270" height="120" rx="8" fill="#e6f4ea" stroke="#34a853" stroke-width="2"/>
                <text x="565" y="95" text-anchor="middle" font-size="14" font-weight="bold" fill="#188038">芯片1  16K×4</text>
                <text x="565" y="122" text-anchor="middle" font-size="12" fill="#5f6368">数据位 D0 ~ D3</text>

                <!-- 芯片 2 -->
                <rect x="430" y="265" width="270" height="120" rx="8" fill="#e6f4ea" stroke="#34a853" stroke-width="2"/>
                <text x="565" y="315" text-anchor="middle" font-size="14" font-weight="bold" fill="#188038">芯片2  16K×4</text>
                <text x="565" y="342" text-anchor="middle" font-size="12" fill="#5f6368">数据位 D4 ~ D7</text>

                <!-- 数据线（绿，按位拆给两片） -->
                <line x1="150" y1="200" x2="250" y2="200" stroke="#34a853" stroke-width="2"/>
                <line x1="250" y1="72" x2="250" y2="352" stroke="#34a853" stroke-width="2"/>
                <line x1="250" y1="72" x2="430" y2="72" stroke="#34a853" stroke-width="2" marker-end="url(#ah)"/>
                <line x1="250" y1="352" x2="430" y2="352" stroke="#34a853" stroke-width="2" marker-end="url(#ah)"/>
                <text x="158" y="193" font-size="11" fill="#188038">D0~D7</text>
                <text x="300" y="66" font-size="11" fill="#188038">D0~D3</text>
                <text x="300" y="368" font-size="11" fill="#188038">D4~D7</text>

                <!-- 地址线（蓝，两片共用） -->
                <line x1="150" y1="170" x2="243" y2="170" stroke="#1a73e8" stroke-width="2"/>
                <path d="M243,170 A7,7 0 0 1 257,170" fill="none" stroke="#1a73e8" stroke-width="2"/>
                <line x1="257" y1="170" x2="320" y2="170" stroke="#1a73e8" stroke-width="2"/>
                <line x1="320" y1="105" x2="320" y2="325" stroke="#1a73e8" stroke-width="2"/>
                <line x1="320" y1="105" x2="430" y2="105" stroke="#1a73e8" stroke-width="2" marker-end="url(#ah)"/>
                <line x1="320" y1="325" x2="430" y2="325" stroke="#1a73e8" stroke-width="2" marker-end="url(#ah)"/>
                <text x="182" y="163" font-size="11" fill="#1a73e8">A0~A13</text>

                <!-- 控制线（红，两片同时有效） -->
                <line x1="150" y1="250" x2="243" y2="250" stroke="#ea4335" stroke-width="2"/>
                <path d="M243,250 A7,7 0 0 1 257,250" fill="none" stroke="#ea4335" stroke-width="2"/>
                <line x1="257" y1="250" x2="313" y2="250" stroke="#ea4335" stroke-width="2"/>
                <path d="M313,250 A7,7 0 0 1 327,250" fill="none" stroke="#ea4335" stroke-width="2"/>
                <line x1="327" y1="250" x2="380" y2="250" stroke="#ea4335" stroke-width="2"/>
                <line x1="380" y1="130" x2="380" y2="300" stroke="#ea4335" stroke-width="2"/>
                <line x1="380" y1="130" x2="430" y2="130" stroke="#ea4335" stroke-width="2" marker-end="url(#ah)"/>
                <line x1="380" y1="300" x2="430" y2="300" stroke="#ea4335" stroke-width="2" marker-end="url(#ah)"/>
                <text x="158" y="243" font-size="11" fill="#ea4335">CS / WE</text>

                <!-- 图例 -->
                <line x1="30" y1="402" x2="56" y2="402" stroke="#1a73e8" stroke-width="2"/>
                <text x="62" y="406" font-size="11" fill="#5f6368">地址线（两片共用）</text>
                <line x1="196" y1="402" x2="222" y2="402" stroke="#34a853" stroke-width="2"/>
                <text x="228" y="406" font-size="11" fill="#5f6368">数据线（按位拆给两片）</text>
                <line x1="392" y1="402" x2="418" y2="402" stroke="#ea4335" stroke-width="2"/>
                <text x="424" y="406" font-size="11" fill="#5f6368">控制线（两片同时有效）</text>
              </svg>
          - 字扩展法
            - ==示例图==（字扩展法：3-8 译码器产生片选，两片 16K×8 → 32K×8 存储器）：

              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 650" font-family="-apple-system,Segoe UI,Microsoft YaHei,sans-serif">
                <rect width="100%" height="100%" fill="#ffffff"/>
                <defs>
                  <marker id="ah2" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto">
                    <path d="M0,0 L7,3 L0,6 Z" fill="#5f6368"/>
                  </marker>
                </defs>
                <text x="450" y="28" text-anchor="middle" font-size="15" font-weight="bold" fill="#263238">字扩展法示意：3-8 译码器产生片选，两片 16K×8 芯片 → 32K×8 存储器</text>

                <!-- CPU -->
                <rect x="20" y="120" width="120" height="130" rx="8" fill="#e8f0fe" stroke="#1a73e8" stroke-width="2"/>
                <text x="80" y="180" text-anchor="middle" font-size="15" font-weight="bold" fill="#1a73e8">CPU</text>
                <text x="80" y="202" text-anchor="middle" font-size="11" fill="#5f6368">32K×8</text>

                <!-- 3-8 译码器 -->
                <rect x="340" y="280" width="150" height="140" rx="8" fill="#fff3e0" stroke="#f57c00" stroke-width="2"/>
                <text x="415" y="343" text-anchor="middle" font-size="15" font-weight="bold" fill="#e65100">3-8</text>
                <text x="415" y="366" text-anchor="middle" font-size="15" font-weight="bold" fill="#e65100">译码器</text>

                <!-- 芯片1 -->
                <rect x="660" y="70" width="200" height="110" rx="8" fill="#e6f4ea" stroke="#34a853" stroke-width="2"/>
                <text x="760" y="120" text-anchor="middle" font-size="14" font-weight="bold" fill="#188038">芯片1  16K×8</text>
                <text x="760" y="144" text-anchor="middle" font-size="12" fill="#5f6368">由 Y0 选中（低半区）</text>

                <!-- 芯片2 -->
                <rect x="660" y="420" width="200" height="110" rx="8" fill="#e6f4ea" stroke="#34a853" stroke-width="2"/>
                <text x="760" y="470" text-anchor="middle" font-size="14" font-weight="bold" fill="#188038">芯片2  16K×8</text>
                <text x="760" y="494" text-anchor="middle" font-size="12" fill="#5f6368">由 Y1 选中（高半区）</text>

                <!-- 地址线（蓝，两片共用） -->
                <line x1="140" y1="160" x2="620" y2="160" stroke="#1a73e8" stroke-width="2"/>
                <line x1="620" y1="115" x2="620" y2="490" stroke="#1a73e8" stroke-width="2"/>
                <line x1="620" y1="115" x2="660" y2="115" stroke="#1a73e8" stroke-width="2" marker-end="url(#ah2)"/>
                <line x1="620" y1="490" x2="660" y2="490" stroke="#1a73e8" stroke-width="2" marker-end="url(#ah2)"/>
                <text x="150" y="153" font-size="11" fill="#1a73e8">A0~A13（两片共用）</text>

                <!-- 数据线（绿，两片共用） -->
                <line x1="140" y1="195" x2="613" y2="195" stroke="#34a853" stroke-width="2"/>
                <path d="M613,195 A7,7 0 0 1 627,195" fill="none" stroke="#34a853" stroke-width="2"/>
                <line x1="627" y1="195" x2="640" y2="195" stroke="#34a853" stroke-width="2"/>
                <line x1="640" y1="145" x2="640" y2="460" stroke="#34a853" stroke-width="2"/>
                <line x1="640" y1="145" x2="660" y2="145" stroke="#34a853" stroke-width="2" marker-end="url(#ah2)"/>
                <line x1="640" y1="460" x2="660" y2="460" stroke="#34a853" stroke-width="2" marker-end="url(#ah2)"/>
                <text x="150" y="188" font-size="11" fill="#188038">D0~D7（两片共用）</text>

                <!-- 高位地址送入译码器 -->
                <line x1="140" y1="230" x2="300" y2="230" stroke="#1a73e8" stroke-width="2"/>
                <line x1="300" y1="230" x2="300" y2="350" stroke="#1a73e8" stroke-width="2"/>
                <line x1="300" y1="350" x2="340" y2="350" stroke="#1a73e8" stroke-width="2" marker-end="url(#ah2)"/>
                <text x="222" y="223" font-size="11" fill="#1a73e8">A14~A16</text>

                <!-- Y0 → 芯片1 片选（跨过地址/数据总线用跳线弧） -->
                <line x1="415" y1="280" x2="415" y2="202" stroke="#ea4335" stroke-width="2"/>
                <path d="M415,202 A7,7 0 0 0 415,188" fill="none" stroke="#ea4335" stroke-width="2"/>
                <line x1="415" y1="188" x2="415" y2="167" stroke="#ea4335" stroke-width="2"/>
                <path d="M415,167 A7,7 0 0 0 415,153" fill="none" stroke="#ea4335" stroke-width="2"/>
                <line x1="415" y1="153" x2="415" y2="85" stroke="#ea4335" stroke-width="2"/>
                <line x1="415" y1="85" x2="660" y2="85" stroke="#ea4335" stroke-width="2" marker-end="url(#ah2)"/>
                <text x="422" y="250" font-size="11" fill="#ea4335">Y0</text>

                <!-- Y1 → 芯片2 片选 -->
                <line x1="415" y1="420" x2="415" y2="515" stroke="#ea4335" stroke-width="2"/>
                <line x1="415" y1="515" x2="660" y2="515" stroke="#ea4335" stroke-width="2" marker-end="url(#ah2)"/>
                <text x="422" y="480" font-size="11" fill="#ea4335">Y1</text>

                <!-- 其余译码输出 Y2~Y7 -->
                <line x1="490" y1="320" x2="520" y2="320" stroke="#ea4335" stroke-width="2"/>
                <line x1="490" y1="340" x2="520" y2="340" stroke="#ea4335" stroke-width="2"/>
                <line x1="490" y1="360" x2="520" y2="360" stroke="#ea4335" stroke-width="2"/>
                <line x1="490" y1="380" x2="520" y2="380" stroke="#ea4335" stroke-width="2"/>
                <line x1="490" y1="400" x2="520" y2="400" stroke="#ea4335" stroke-width="2"/>
                <text x="524" y="345" font-size="11" fill="#9e9e9e">Y2~Y7（未用，可再扩展至 8 片）</text>

                <!-- 说明 -->
                <text x="450" y="565" text-anchor="middle" font-size="12" fill="#37474f">字扩展：地址线 A0~A13、数据线 D0~D7 两片并联共用（同时有效）；片选由 3-8 译码器产生</text>
                <text x="450" y="587" text-anchor="middle" font-size="12" fill="#37474f">3 位高位地址 A14~A16 → 译码出 Y0~Y7，任一时刻只选中一片：Y0→芯片1、Y1→芯片2 → 容量翻倍</text>

                <!-- 图例 -->
                <line x1="150" y1="620" x2="176" y2="620" stroke="#1a73e8" stroke-width="2"/>
                <text x="182" y="624" font-size="11" fill="#5f6368">地址线（两片共用）</text>
                <line x1="330" y1="620" x2="356" y2="620" stroke="#34a853" stroke-width="2"/>
                <text x="362" y="624" font-size="11" fill="#5f6368">数据线（两片共用）</text>
                <line x1="510" y1="620" x2="536" y2="620" stroke="#ea4335" stroke-width="2"/>
                <text x="542" y="624" font-size="11" fill="#5f6368">片选（译码输出，每片独立）</text>
              </svg>
            - 线选法(cs 每个存储体对应一条选线，类似于独热码)
            - 片选法(38译码器)
          - 字位扩展法
        - 译码器知识补充
      - ==双端口 RAM 与多模块存储器== <!-- markmap: foldAll -->
        - ==存取周期（Memory Access Cycle）==:==连续两次独立访存所需的最小时间间隔==，= ==存取时间 T_A + 恢复时间==(读出后重写 / 刷新)，故 ==存取周期 > 存取时间==：

          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 400" font-family="-apple-system,Segoe UI,Microsoft YaHei,sans-serif">
            <rect width="100%" height="100%" fill="#ffffff"/>
            <defs>
              <marker id="ax" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto">
                <path d="M0,0 L8,3 L0,6 Z" fill="#607d8b"/>
              </marker>
            </defs>
            <text x="450" y="30" text-anchor="middle" font-size="15" font-weight="bold" fill="#263238">存取周期 = 存取时间 + 恢复时间（连续两次访存的最小间隔）</text>

            <!-- 时间轴 -->
            <line x1="90" y1="330" x2="860" y2="330" stroke="#607d8b" stroke-width="2" marker-end="url(#ax)"/>
            <text x="866" y="334" font-size="12" fill="#607d8b">t</text>

            <!-- 存取时间 条 -->
            <rect x="130" y="240" width="290" height="52" fill="#e8f0fe" stroke="#1a73e8" stroke-width="2"/>
            <text x="275" y="271" text-anchor="middle" font-size="13" fill="#1a73e8">存取时间 T_A（读出数据）</text>

            <!-- 恢复时间 条 -->
            <rect x="420" y="240" width="180" height="52" fill="#fff3e0" stroke="#f57c00" stroke-width="2"/>
            <text x="510" y="264" text-anchor="middle" font-size="12" fill="#e65100">恢复时间</text>
            <text x="510" y="281" text-anchor="middle" font-size="11" fill="#e65100">（重写 / 刷新）</text>

            <!-- 下一次存取 -->
            <rect x="600" y="240" width="240" height="52" fill="#f5f5f5" stroke="#9e9e9e" stroke-width="2" stroke-dasharray="6,4"/>
            <text x="720" y="271" text-anchor="middle" font-size="12" fill="#757575">下一次存取（最早 t₂ 开始）</text>

            <!-- 存取周期 大括号 -->
            <path d="M130,196 L130,182 L600,182 L600,196" fill="none" stroke="#2e7d32" stroke-width="2"/>
            <text x="365" y="172" text-anchor="middle" font-size="13" font-weight="bold" fill="#2e7d32">存取周期 T_M</text>

            <!-- 时刻刻度线 -->
            <line x1="130" y1="240" x2="130" y2="340" stroke="#90a4ae" stroke-width="1.5" stroke-dasharray="4,3"/>
            <line x1="420" y1="240" x2="420" y2="340" stroke="#90a4ae" stroke-width="1.5" stroke-dasharray="4,3"/>
            <line x1="600" y1="240" x2="600" y2="340" stroke="#90a4ae" stroke-width="1.5" stroke-dasharray="4,3"/>
            <text x="130" y="356" text-anchor="middle" font-size="12" fill="#607d8b">t₀</text>
            <text x="420" y="356" text-anchor="middle" font-size="12" fill="#607d8b">t₁</text>
            <text x="600" y="356" text-anchor="middle" font-size="12" fill="#607d8b">t₂</text>

            <!-- 说明 -->
            <text x="450" y="386" text-anchor="middle" font-size="12" fill="#37474f">存取周期 T_M = T_A + 恢复时间 ≥ 存取时间 T_A；DRAM 因破坏性读出、需重写，恢复时间更长</text>
          </svg>
        - ==双端口 RAM==：
          有==两个独立读写端口(数据、地址、控制总线)==、
          ==允许两个部件并行访问== 同一存储器，提高带宽
          - 支持同时读
          - 不支持同时写
          - 同时读写时候，可写不可读
        - ==多模块（多体）存储器==：
          用多个存储体提高访存速度 / 带宽，分两类：
          - ==单体多字存储器==：
            ==只有一个存储体、共用一套读写电路==，
            ==一次存取并行读出多个连续字==（存储字长 = m 个 CPU 字）
            - ==一套读写电路==（共用地址译码 + 读写电路）
            - ==特点==：靠「一次取多字」提高==单次访存数据量==；
              ==要求地址连续==、==不能并发处理不连续地址==
          - ==多体并行存储器==：
            ==由 m 个独立存储体组成、每体各有一套读写电路==，可并行 / 流水工作
            - ==多套读写电路==（每体各有 MAR / MDR 与读写电路）
            - ==高位交叉（利于扩容）==：==高位地址表示不同存储体==，
              连续地址落在同一体内 → 主要用于==容量扩展==
            - ==低位交叉（利于提速）==：==低位地址表示不同存储体==，
              连续地址分散到不同体 → ==多体流水、带宽 ≈ m / T_M==，用于==提高访存速度==
          - ==单体多字 vs 多体并行（对照表）==：

            | 方式 | 存储体 | 读写电路 | 提速原理 | 关键限制 |
            |:---:|:---:|:---:|:---:|:---:|
            | ==单体多字== | ==1 个== | ==一套== | 一次并行取多个**连续**字（增大单次访存数据量） | 地址须**连续** |
            | ==多体并行（低位交叉）== | ==m 个独立体== | ==m 套== | 各体**并行 / 流水**访问（提高并发，带宽 ≈ m/T_M） | 需**交叉编址** |
      - ==Cache 的基本概念和原理==：
        因 ==CPU 与主存速度差距大==，利用 ==局部性原理（时间局部性 + 空间局部性）== 在二者间设 ==高速小容量缓存==；
        以 ==块（行）== 为单位交换，==命中率 H 越高、平均访问时间越短==
        - ==命中率 H==：==CPU 访存时在 Cache 中命中的比例==；==未命中率 = 1 − H==（H 越高越好）
        - ==平均访问时间 T_a（Cache—主存层次）==：设 ==T_c = Cache 访问时间==、==T_m = 主存访问时间==
          - ==先访 Cache、未命中再访主存==（常用）：==T_a = H·T_c + (1−H)·(T_c + T_m) = T_c + (1−H)·T_m==
          - ==Cache 与主存同时访问==（命中取 Cache、未命中取主存，T_m > T_c）：==T_a = H·T_c + (1−H)·T_m==
          - ==规律==：==H ↑ ⇒ T_a ↓==，且 ==T_a 介于 T_c 与 T_m 之间==（H=1 时 T_a = T_c，H=0 时 T_a = T_m）
        - ==访问效率 e = T_c / T_a==：==e 越接近 1、Cache 效果越好==（即 T_a 越接近 T_c 越好）
      - ==Cache 与主存的映射方式==：
        - 有效位（是否放入cache）
        - 标记（内存页面编号）
        - ==直接映射==：(内存页号%cache行数, 内存页号末尾对应的 cache行标号可以省略 )主存块 → ==唯一 Cache 行==，==硬件简单、冲突多==
          - 内存页号标记_cache行号_cache行内地址

            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 250" font-family="Consolas, monospace">
              <rect x="0" y="0" width="720" height="250" fill="#fafafa"/>
              <text x="20" y="22" font-size="12.5" fill="#1e3a8a">直接映射：主存块 i → Cache 行 (i mod 4)，每主存块固定对应唯一 Cache 行（硬件简单、易冲突）</text>
              <text x="30" y="46" font-size="12" fill="#444">主存（块号）</text>
              <rect x="30" y="54" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="68" font-size="12" fill="#075985">B0</text>
              <rect x="30" y="76" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="90" font-size="12" fill="#075985">B1</text>
              <rect x="30" y="98" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="112" font-size="12" fill="#075985">B2</text>
              <rect x="30" y="120" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="134" font-size="12" fill="#075985">B3</text>
              <rect x="30" y="142" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="156" font-size="12" fill="#075985">B4</text>
              <rect x="30" y="164" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="178" font-size="12" fill="#075985">B5</text>
              <rect x="30" y="186" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="200" font-size="12" fill="#075985">B6</text>
              <rect x="30" y="208" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="222" font-size="12" fill="#075985">B7</text>
              <text x="560" y="46" font-size="12" fill="#444">Cache（4 行）</text>
              <rect x="560" y="54" width="140" height="18" fill="#dcfce7" stroke="#22c55e"/><text x="566" y="68" font-size="12" fill="#14532d">行0 ← B0,B4</text>
              <rect x="560" y="100" width="140" height="18" fill="#dcfce7" stroke="#22c55e"/><text x="566" y="114" font-size="12" fill="#14532d">行1 ← B1,B5</text>
              <rect x="560" y="146" width="140" height="18" fill="#dcfce7" stroke="#22c55e"/><text x="566" y="160" font-size="12" fill="#14532d">行2 ← B2,B6</text>
              <rect x="560" y="192" width="140" height="18" fill="#dcfce7" stroke="#22c55e"/><text x="566" y="206" font-size="12" fill="#14532d">行3 ← B3,B7</text>
              <line x1="130" y1="63" x2="560" y2="63" stroke="#ef4444" stroke-width="1.5"/>
              <line x1="130" y1="151" x2="560" y2="63" stroke="#ef4444" stroke-width="1.5"/>
              <line x1="130" y1="85" x2="560" y2="109" stroke="#22c55e" stroke-width="1.5"/>
              <line x1="130" y1="173" x2="560" y2="109" stroke="#22c55e" stroke-width="1.5"/>
              <line x1="130" y1="107" x2="560" y2="155" stroke="#3b82f6" stroke-width="1.5"/>
              <line x1="130" y1="195" x2="560" y2="155" stroke="#3b82f6" stroke-width="1.5"/>
              <line x1="130" y1="129" x2="560" y2="201" stroke="#eab308" stroke-width="1.5"/>
              <line x1="130" y1="217" x2="560" y2="201" stroke="#eab308" stroke-width="1.5"/>
            </svg>
        - ==组相联映射==：(内存页号%分组数)==组间直接、组内全相联==，==兼顾灵活与成本==（常用）
          - 内存页号标记_组号_cache行内地址

            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 250" font-family="Consolas, monospace">
              <rect x="0" y="0" width="720" height="250" fill="#fafafa"/>
              <text x="20" y="22" font-size="12.5" fill="#1e3a8a">组相联：组间直接（块号 mod 组数），组内全相联；兼顾灵活与成本（最常用，如 2 路组相联）</text>
              <text x="30" y="46" font-size="12" fill="#444">主存（块号）</text>
              <rect x="30" y="54" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="68" font-size="12" fill="#075985">B0</text>
              <rect x="30" y="76" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="90" font-size="12" fill="#075985">B1</text>
              <rect x="30" y="98" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="112" font-size="12" fill="#075985">B2</text>
              <rect x="30" y="120" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="134" font-size="12" fill="#075985">B3</text>
              <rect x="30" y="142" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="156" font-size="12" fill="#075985">B4</text>
              <rect x="30" y="164" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="178" font-size="12" fill="#075985">B5</text>
              <rect x="30" y="186" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="200" font-size="12" fill="#075985">B6</text>
              <rect x="30" y="208" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="222" font-size="12" fill="#075985">B7</text>
              <!-- 组0 -->
              <rect x="540" y="50" width="170" height="64" fill="#fef9c3" stroke="#eab308"/>
              <text x="548" y="66" font-size="12" fill="#854d0e">组0（块 0,2,4,6）</text>
              <rect x="560" y="72" width="130" height="16" fill="#dcfce7" stroke="#22c55e"/><text x="566" y="84" font-size="11" fill="#14532d">行0（组内任选）</text>
              <rect x="560" y="92" width="130" height="16" fill="#dcfce7" stroke="#22c55e"/><text x="566" y="104" font-size="11" fill="#14532d">行1（组内任选）</text>
              <!-- 组1 -->
              <rect x="540" y="130" width="170" height="64" fill="#fef9c3" stroke="#eab308"/>
              <text x="548" y="146" font-size="12" fill="#854d0e">组1（块 1,3,5,7）</text>
              <rect x="560" y="152" width="130" height="16" fill="#dcfce7" stroke="#22c55e"/><text x="566" y="164" font-size="11" fill="#14532d">行2（组内任选）</text>
              <rect x="560" y="172" width="130" height="16" fill="#dcfce7" stroke="#22c55e"/><text x="566" y="184" font-size="11" fill="#14532d">行3（组内任选）</text>
              <line x1="130" y1="63" x2="540" y2="80" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="107" x2="540" y2="80" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="151" x2="540" y2="80" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="195" x2="540" y2="80" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="85" x2="540" y2="160" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="129" x2="540" y2="160" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="173" x2="540" y2="160" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="217" x2="540" y2="160" stroke="#64748b" stroke-width="1.5"/>
            </svg>
        - ==全相联映射==：（前一部分表示页号,后一部分表示业内地址 )任意块 → ==任意行==，==灵活、块冲突少，但比较器多、成本高==
          - 内存页号标记_cache行内地址

            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 260" font-family="Consolas, monospace">
              <rect x="0" y="0" width="720" height="260" fill="#fafafa"/>
              <text x="20" y="22" font-size="12.5" fill="#1e3a8a">全相联：任意主存块 → 任意 Cache 行；最灵活、块冲突少，但需并行比较所有行标记、比较器多、成本高</text>
              <text x="30" y="46" font-size="12" fill="#444">主存（块号）</text>
              <rect x="30" y="54" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="68" font-size="12" fill="#075985">B0</text>
              <rect x="30" y="76" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="90" font-size="12" fill="#075985">B1</text>
              <rect x="30" y="98" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="112" font-size="12" fill="#075985">B2</text>
              <rect x="30" y="120" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="134" font-size="12" fill="#075985">B3</text>
              <rect x="30" y="142" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="156" font-size="12" fill="#075985">B4</text>
              <rect x="30" y="164" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="178" font-size="12" fill="#075985">B5</text>
              <rect x="30" y="186" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="200" font-size="12" fill="#075985">B6</text>
              <rect x="30" y="208" width="100" height="18" fill="#e0f2fe" stroke="#0ea5e9"/><text x="38" y="222" font-size="12" fill="#075985">B7</text>
              <rect x="540" y="40" width="172" height="192" fill="#fef9c3" stroke="#eab308"/>
              <text x="548" y="56" font-size="12" fill="#854d0e">整片 Cache = 1 个大组（任意放）</text>
              <rect x="560" y="64" width="140" height="18" fill="#dcfce7" stroke="#22c55e"/><text x="566" y="78" font-size="12" fill="#14532d">行0</text>
              <rect x="560" y="110" width="140" height="18" fill="#dcfce7" stroke="#22c55e"/><text x="566" y="124" font-size="12" fill="#14532d">行1</text>
              <rect x="560" y="156" width="140" height="18" fill="#dcfce7" stroke="#22c55e"/><text x="566" y="170" font-size="12" fill="#14532d">行2</text>
              <rect x="560" y="202" width="140" height="18" fill="#dcfce7" stroke="#22c55e"/><text x="566" y="216" font-size="12" fill="#14532d">行3</text>
              <line x1="130" y1="63" x2="560" y2="73" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="85" x2="560" y2="165" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="107" x2="560" y2="119" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="129" x2="560" y2="211" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="151" x2="560" y2="165" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="173" x2="560" y2="73" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="195" x2="560" y2="211" stroke="#64748b" stroke-width="1.5"/>
              <line x1="130" y1="217" x2="560" y2="119" stroke="#64748b" stroke-width="1.5"/>
              <text x="300" y="252" font-size="11" fill="#444">映射无规律（任意块→任意行），需并行比较所有行标记 → 比较器多</text>
            </svg>

      - ==Cache 替换算法==：
        ==仅当映射到同一行的块冲突时使用==（==直接映射无需替换==）：
        - ==FIFO（先进先出）==：替换==最早调入==的块，未考虑使用频率
        - ==LRU（最近最少使用 / Least Recently Used）==：
          替换==最久未被访问==的块，符合局部性、命中率高（常用）
          - ==思想==：给每个块按==最近一次访问时间==排序，==最久没被访问==的那块最先淘汰（"用进废退"）
          - ==实现① 计数器（时间戳）法==：
            每行设一个==计数器==（==值越小 = 越近使用，0 = 刚用过==），
            ==替换时选计数器值最大（最久未用）的行==；
            ==命中某行（设其原值为 c）时==：
            - ==① 将该行计数器置 0==（标记为最近使用）
            - ==② 只把"计数器值比 c 小"的那些行 +1==（==并非全部行都 +1==）——它们本就比它更新，被它"挤"老一位
            - ==③ 计数器值比 c 大的行保持不变==
            - ==效果==：==计数器始终是 0 ~ n−1 的一个排列==（不会无限增大）；
              若改为"每行记录全局时刻"，即==时间戳法==，替换时选==时刻最早（最久未用）==的行
          - ==实现② 堆栈法==：用一个小**栈**（栈顶 = 最近使用）存放各 Cache 行号；==命中就把该行移到栈顶==；==替换时淘汰栈底（最久未用）==
          - ==实现③ 矩阵法==：用 n×n 的==访问次序矩阵==记录两两访问先后，硬件较易实现（多用于组相联）
          - ==步骤示例==（3 行 Cache，访问块号序列 ==1、2、3、1、4、2==）：

            | 访问块号 | 是否命中 | 动作 | Cache 内容（左 = 最近使用 → 右 = 最久未用） |
            |:---:|:---:|:---:|:---:|
            | 1 | 缺失 | 装入 1 | 1 |
            | 2 | 缺失 | 装入 2 | 2 1 |
            | 3 | 缺失 | 装入 3（已满） | 3 2 1 |
            | 1 | ==命中== | 将 1 提到最前 | ==1== 3 2 |
            | 4 | 缺失 | 淘汰最久未用的 2 | 4 1 3 |
            | 2 | 缺失 | 淘汰最久未用的 3 | 2 4 1 |

          - ==命中率==：命中 1 次 / 共 6 次 = ==1/6 ≈ 16.7%==；==可见 LRU 总把"最近用过的"保留，符合时间局部性==
        - ==LFU（最不经常使用 / Least Frequently Used）==：
          替换==访问次数最少==的块
          - ==思想==：给每行设一个==访问计数==，==命中即 +1==；==替换时选计数最小（用得最少）的行==，以保护"常用块"
          - ==与 LRU 的区别==：==LRU 看"最近一次"访问==（时间维度），==LFU 看"累计访问次数"==（频率维度）
          - ==缺点==：计数==不会随时间"老化"==——==曾经频繁、如今不再用的块，计数仍很大，会长期占着 Cache 不被淘汰==（"历史热点"问题），==与新近使用无关、不符合时间局部性==
          - ==改良（LFU-Aging）==：==每隔一段时间把各计数器右移一位（减半）==，让旧的高频块"褪色"、权重下降，从而可被淘汰
          - ==步骤示例==（3 行 Cache，访问序列 ==1、2、3、1、2、1、4==）：

            | 访问块号 | 是否命中 | 动作 | Cache 行（访问计数） |
            |:---:|:---:|:---:|:---:|
            | 1 | 缺失 | 装入 1 | 1(1) |
            | 2 | 缺失 | 装入 2 | 1(1) 2(1) |
            | 3 | 缺失 | 装入 3（已满） | 1(1) 2(1) 3(1) |
            | 1 | ==命中== | 1 计数 → 2 | 1(2) 2(1) 3(1) |
            | 2 | ==命中== | 2 计数 → 2 | 1(2) 2(2) 3(1) |
            | 1 | ==命中== | 1 计数 → 3 | 1(3) 2(2) 3(1) |
            | 4 | 缺失 | 淘汰计数最小的 3 | 1(3) 2(2) 4(1) |

          - ==命中率==：命中 3 次 / 共 7 次 = ==3/7 ≈ 42.9%==
        - ==随机（Random）==：随机选择，硬件简单
      - ==Cache 写策略==：
        - ==写命中==：
          ==写直达（write-through，同时写 Cache 与主存）==；
          ==写回（write-back，只写 Cache、置脏位，替换时才写回主存）==
        - ==写不命中==：
          ==写分配（先调入该块再写，通常配写回）==；
          ==非写分配（不调入、直接写主存，通常配写直达）==
        - 各级cache：全写，非写分配
        - cache-主存：写回，写分配
      - ==页式存储器==：
        把 ==主存与外存都划成固定大小的页==，程序按页调入；
        ==页表== 记录 ==逻辑页号 → 物理页号==，==缺页时产生缺页中断== 调入，页满则按替换算法淘汰
        - 逻辑地址：虚地址，程序员视角看到的地址
        - 物理地址：实地址，实际在主存中的地址
        - 页表基地址
        - TLB
      - ==虚拟存储器==：
        ==主存—辅存== 层次，使程序可用空间==逻辑上远大于实际主存==：
        - ==页式==：以==页==为单位、页表映射（最常用）
        - ==段式==：以==逻辑段==为单位，便于共享与保护
        - ==段页式==：先分段、段内再分页，兼顾两者
        - ==地址转换==：==虚地址 → 实地址== 由页表 / 段表完成，用 ==TLB（快表）== 加速

    - ==中央处理器 CPU==
      - cpu的功能和结构
        - 指令控制
        - 操作控制
        - 时间控制
        - 数据加工
        - ==中断处理==
        - ==寄存器==
          - cpu内部总线
          - 专用数据通路
        - ==控制器==
          - 程序计数器
          - 指令寄存器
          - 指令译码器
          - 微操作信号发生器
          - 时序系统
          - 存储器地址寄存器
        - ==运算器==
          - 算数逻辑单元
          - 通用寄存器组
          - 暂存寄存器
          - 累加寄存器
          - psw
          - 移位器
      - 指令执行过程
        - ==指令周期（Instruction Cycle）==：
          ==CPU 取出并执行一条指令所需的全部时间==，
          由若干==机器周期（CPU 周期）== 组成，
          机器周期又由若干 ==时钟周期（节拍 T）== 组成
          - ==层次关系==：
            ==指令周期 ⊇ 机器周期 ⊇ 时钟周期==；
            ==时钟周期 = 1 / 主频==（最小时间单位），
            一个机器周期含若干时钟周期，
            一个指令周期含若干机器周期
          - ==四个子周期（阶段）==：
            - ==① 取指周期（Fetch）==：
              按 ==PC== 从主存==取指令==送入 ==IR==，并 ==PC + 1==
              - ==作用==：==按 PC 取出当前指令送入 IR==，并使 ==PC 指向下一条指令==；==所有指令共同、必有此阶段==
              - ==微操作步骤==（单总线结构，按节拍顺序）：
                - ==① (PC) → MAR==：把==指令地址==送地址寄存器 MAR
                - ==② MAR → 主存，发读命令==：主存按地址读出==指令==
                - ==③ 主存 → MDR==：读出的指令送==数据寄存器 MDR==
                - ==④ (MDR) → IR==：指令送==指令寄存器 IR==
                - ==⑤ (PC) + 1 → PC==：PC 加 1（增量 = ==指令字长 / 编址单位==），指向下一条指令
                - ==⑥ (IR) 操作码 → CU 译码==：控制器==译码==，判断后续进入 ==间址 / 执行== 周期
              - ==说明==：==PC + 1 可与访存并行==（不同结构安排不同）；==多总线结构下部分微操作可合并==（如 PC→MAR 与 PC+1 同时进行）
            - ==② 间址周期（Indirect）==：
              若为==间接寻址==，据形式地址取出==操作数的有效地址==（可多次间址）
              - ==作用==：当指令采用==间接寻址==时，==取操作数的有效地址 EA==（==仅间接寻址指令才有此周期==）
              - ==关键==：指令==地址码 A 不是操作数地址==，而是=="操作数地址的地址"==——需==再访存一次==才能拿到有效地址
              - ==微操作步骤==（单总线结构）：
                - ==① (IR) 地址码 → MAR==：把 IR 中的==形式地址 A== 送 MAR
                - ==② MAR → 主存，发读命令==：按 A 读出==一个地址==
                - ==③ 主存 → MDR==：读出内容即==有效地址 EA==
                - ==④ (MDR) → IR 地址码==：==用 EA 替换形式地址 A==，执行周期再按 EA 取操作数
              - ==数据流==：==IR(地址码) → MAR → 主存 → MDR → IR(地址码)==
              - ==说明==：==一次间址==只需一轮；==多次间址==则重复本周期多轮（每轮取下一级地址）；由标志触发器 ==IND== 标记
            - ==③ 执行周期（Execute）==：
              ==执行指令规定的操作==（取数 / 运算 / 存数等）
            - ==④ 中断周期（Interrupt）==：
              若有中断请求且允许，==响应中断==（保存断点 PC、转中断服务程序）
              - ==触发条件==：==一条指令执行结束后==，==有中断请求且 CPU 允许（开中断）==才进入（==按需出现，不是每条指令都有==）
              - ==本质==：其中的操作由==隐指令==完成——==不是程序中的指令==，而是==硬件自动执行==的一组微操作
              - ==三步核心操作==：
                - ==① 保存断点==：把==当前 PC（下条指令地址）== 写入主存（栈 / 特定单元）：==(PC) → MDR → 主存（写）==
                - ==② 关中断==：置 ==EINT = 0==，==禁止响应新中断==，保护现场不被再次打断
                - ==③ 转服务程序==：把==中断向量（服务程序入口地址）送 PC==：==向量地址 → PC==
              - ==微操作步骤==（单总线结构，典型）：
                - ==① (PC) → MDR==：断点送数据寄存器 MDR
                - ==② (SP) − 1 → SP，SP → MAR==（或某固定单元 → MAR）：定位保存断点的地址
                - ==③ MDR → 主存，发写命令==：==保存断点==
                - ==④ 置 0 → EINT==：==关中断==
                - ==⑤ 向量地址 → PC==：==取下一条（服务程序）入口、转去执行==
              - ==数据流==：==PC → MDR → 主存（保存断点）==；==向量地址 → PC（转服务程序）==
              - ==与子程序调用的区别==：中断由==隐指令 + 硬件==完成、==随机发生==；子程序调用由 ==CALL 指令==显式完成、==程序指定==
          - ==如何区分这四类周期==：设 ==4 个标志触发器 FE（取指）、IND（间址）、EX（执行）、INT（中断）==，与==时序信号==配合控制各周期
          - ==取指周期的数据流（典型）==：==(PC) → MAR → 主存（读）→ MDR（指令）→ IR==，同时 ==(PC) + 1 → PC==
          - ==特点==：==不同指令的指令周期长短可不同==（执行阶段耗时不同）；==取指周期一定存在==，而==间址 / 中断周期可有可无==
        - 数据流
          - 见上面 ==微操作步骤==
        - ==指令执行方案==：
          ==按"指令之间能否重叠执行"分两类==
          ==单指令周期、多指令周期都是"串行（顺序）执行"==（==一条指令完全执行完，才开始下一条==）；
          ==流水线是"重叠（并行）执行"==（多条指令同时处于不同阶段）
          - ==单指令周期==：
            ==所有指令都在一个固定长度的指令周期内完成==
            （==按最慢指令的耗时统一设计==）
            - ==执行方式==：
              ==指令串行（顺序）执行==——==取指 / 间址 / 执行 / 中断全部做完，才开始下一条==，==指令之间不重叠==
            - ==做法==：采用==定长机器周期==，==每条指令都分配相同数目的机器周期==
            - ==优点==：==时序规整、控制简单==（不必为不同指令判断耗时）
            - ==缺点==：==效率低==——==快指令也必须"等满"最慢指令的时间==，浪费时间
            - ==对比==：==多指令周期==让各指令按需分配周期数（灵活、但控制复杂）；==流水线==让多条指令重叠执行（提高吞吐率）
          - ==多指令周期==：
            ==不同指令的指令周期长度不同==，
            ==按各指令的实际需要分配机器周期数==
            - ==执行方式==：
              ==仍是串行（顺序）执行==——==一条指令完全执行完才取下一条==，==只是各指令耗时不同、指令之间依然不重叠==
            - ==做法==：采用==不定长机器周期==（各机器周期长短也可不同），==每条指令用几个机器周期由其实际需要决定==
            - ==优点==：==时间利用合理、效率较高==（快指令早完成，不必等满最长指令）
            - ==缺点==：==控制复杂==（需区分指令类型、控制各周期长短）
          - ==流水线（Pipeline）==：
            ==把指令执行划分为若干阶段==
            （如 取指 → 译码 → 执行 → 访存 → 写回），
            ==多条指令在不同阶段重叠执行==
            - ==执行方式==：
              ==非串行、重叠（并行）执行==——==多条指令同时处在流水线的不同阶段==：
              ==第 i 条还在执行时，第 i+1 条已开始取指==
            - ==做法==：==各阶段由独立部件衔接==，==每个时钟周期推进一级==，多条指令同时在流水线上"错峰"执行
            - ==优点==：==提高吞吐率==（单位时间完成更多指令）；理想 k 段流水线执行 n 条指令，时间 ≈ ==(k + n − 1) 个时钟周期==
            - ==缺点==：==存在冒险（相关）==——==结构相关、数据相关、控制相关==，需用停顿 / 转发（旁路）/ 分支预测等处理；==单条指令的执行（延迟）并不变短==
      - 数据通路的功能和基本结构
        - CPU内部单总线结构
          - ==内部总线==：==CPU 芯片内部==连接各寄存器、ALU 等部件的==公共数据通路==
            - ==特点==：单总线结构下==只有一条内部总线==，==同一时刻只允许一个部件发送、一个部件接收==，多个数据传送必须==分时进行==
            - ==扩展==：按总线条数分 ==单总线 / 双总线 / 三总线结构==——==条数越多可同时进行的传送越多、速度越快，但成本越高==
          - ==系统总线==：==连接 CPU 与主存、I/O 接口==的总线（==CPU 与外部的通路==），与"CPU 内部总线"相对
            - ==三部分==：==数据总线 DB==（宽度 = 机器字长 / 存储字长，==双向==）、==地址总线 AB==（==单向、由 CPU 发出==，宽度决定寻址范围）、==控制总线 CB==（读写、中断、DMA 等控制信号）
          - ==寄存器之间数据传送==：==单总线结构下，任何传送都由"out / in 控制信号"控制==；==每步分两行明确写出==：=="××寄存器内容传送到总线（××out 有效）"==与=="总线内容传送到××寄存器（××in 有效）"==
            - ==约束==：==同一时刻只允许一个 out 有效==（否则总线冲突），==in 可同时多个有效==
            - ==例：PC → BUS → MAR==：
              - ==PC 的内容传送到总线==，==PCout 有效==
              - ==总线内容传送到 MAR==，==MARin 有效==
            - ==特点==：==只用 out / in 控制门即可描述全部传送==（无需额外暂存部件）；==结构简单、成本低，但一次只传一个数据、速度慢==
          - 主存与CPU之间的数据传送
            - (PC) -> BUS -> MAR xxxxx有效,功能xxxx
            - 1 -> R xxxxx有效,功能xxxx
            - MEM(MAR) -> MDR xxxxx有效,功能xxxx
            - MDR -> BUS -> IR xxxxx有效,功能xxxx
          - 执行算数运算或逻辑运算
            - Ad(IR) -> BUS -> MAR xxxxx有效,功能xxxx
            - 1 -> R cu发出命令
            - MEM(MAR) -> 数据线 -> MDR ****有效,功能xxxx
            - MDR -> BUS -> Y
            - (ACC) + (Y) -> Z
            - Z -> ACC
            
        - ==CPU 内部多总线结构==：
          CPU 内部设==两条以上总线==，==不同总线可同时传送、提高并行度==
          - ==双总线 / 三总线==：如 ALU 的==两输入与输出各占一条总线== ⇒ ==一个节拍即可完成双操作数运算==
          - ==优点==：==可多组同时传送、速度快==；==缺点==：==总线多、连线多、成本高、控制复杂==
        - ==专用数据通路方式==：
          ==各寄存器与 ALU 之间用专用连线（不经公共总线）==，
          ==每对部件各自独立通路、可并行传送==
          - ==优点==：==速度最快、无总线冲突==；
            ==缺点==：==连线繁多、结构复杂、不易扩展、成本高==（早期 / 简单 CPU 采用）
      - 控制器的功能和工作原理
        - 硬布线
          - 设计步骤
            - 分析每个阶段的微操作序列
              - 取指
                - PC -> MAR
                  1 -> R
                - MEM(MAR) -> MDR
                  PC + 1 -> PC
                - MDR -> IR
                  OP(IR) -> ID
              - 间指
                - IR(地址码) -> MAR
                  1 -> R
                - MEM(MAR) -> MDR
                - MDR -> IR(地址码)
              - 执行
                - 各个指令互不相同
                  - ==CLA==（累加器清零，隐含寻址）
                    - ==0 -> ACC==
                  - ==LDA A==（取数到累加器，直接寻址）
                    - ==A -> MAR==
                    - ==1 -> R==
                    - ==MEM(MAR) -> MDR==
                    - ==MDR -> ACC==
                  - ==JMP X==（无条件转移，直接寻址）
                    - ==Ad(IR) -> PC==
                  - ==BAN X==（分支指令，设结果为负则转移，直接寻址）
                    - ==① 测试 ACC 的符号位（隐含：ACC < 0 ?）==
                      - ==若 ACC < 0（结果为负）：X -> PC==
                      - ==若 ACC >= 0（结果非负）：PC 不变，顺序执行==
              - 中断
                - PC -> MDR
                - SP -> MAR
                - MDR -> MEM(MAR)
                - 0 -> EINT
                - 向量地址 -> PC
            - 选择cpu的控制方式
              - 定长机器周期 还是 不定长机器周期
              - 每个机器安排几个节拍
            - 安排微操作时序
              - 原则
                - 前后不可以随意更改
                - 被控不同的微操作尽量安在一个节拍内完成
                - 占用时间短的微操作尽量安排在一个节拍内完成
            - 电路设计
              - 确定每个微命令的逻辑表达式，并电路实现
        - ==微程序==
          - ==基本概念==
            - ==微命令==：==控制器发出的、控制部件完成一个基本操作的命令==（如 `PC -> MAR`）
            - ==微操作==：==微命令对应的、部件执行的最小操作==；==微命令与微操作一一对应==
            - ==微指令==：==一个节拍（或一个机器周期）内发出的若干微命令的集合==，==一条微指令含多个微命令==
            - ==微程序==：==若干条微指令组成的有序序列==，==一条机器指令对应一段微程序==
            - ==微地址==：==存放微指令的控制存储器（CM）的地址==
            - ==控制存储器 CM==：==存放全部微程序的只读存储器==，==位于 CPU 内==
            - ==微周期==：==从 CM 取出一条微指令并执行完所需的时间==（==通常一个时钟周期==）
          - ==组成与结构==
            - ==微指令由操作控制字段 + 顺序控制字段组成==：
              - ==操作控制字段（微命令字段）==：==给出本微指令要发的微命令==
              - ==顺序控制字段（下地址字段）==：==指出下一条微指令的地址==
            - ==微地址形成方式==（==下条微指令地址的来源==）：
              - ==① 由微指令下地址字段直接给出==：==微指令中顺序控制字段直接指明下条微地址==
              - ==② 由 (CMAR) + 1 形成==：==CMAR 为微地址寄存器，执行完一条微指令自动加 1==，==指向 CM 中连续存放的下一条微指令==，==即微程序的顺序执行==（==与取指后 `PC + 1 -> PC` 类比==）
              - ==③ 由硬件直接产生微程序入口地址==：==根据机器指令的操作码，经硬件译码电路直接生成该指令微程序的首地址==
                - ==即「操作码 → 微程序入口」的映射由硬件完成==
                - ==实现方式==：==用操作码作地址去查「微地址表 / 入口地址表」（==如 ROM==）==，==或由操作码直接拼接成微地址==
              - ==④ 由判别测试（测试网络）产生转移地址==：==依据状态标志 / 判别字段，经测试网络（转移逻辑）形成下条微地址==
                - ==测试网络：====由微指令的判别字段选择测试条件（如进位、零标志、中断请求等）==，==把测试结果与下地址字段结合，形成条件转移的微地址==
                - ==即微程序的「条件分支」==
              - ==⑤ 由微程序转移逻辑（非测试类）形成==：==如按顺序计数器、循环计数等硬件逻辑改变微地址==
              - ==小结==：==② 是「顺序」==；==①③④⑤ 是「跳转 / 分支」==；==其中 ③ 解决「机器指令 → 微程序入口」==，==④ 解决「微程序内部条件转移」==
              - ==★ 教材经典三分法（另一种分类角度）==：
                - ==① 计数器方式（增量方式）==：==微地址由 (CMAR) + 1 顺序产生==，==转移时再改写 CMAR== ⇒ ==对应上面的 ②==
                - ==② 断定方式（断定法）==：==由判别测试结果决定下条微地址==，==下地址字段给出「候选地址 / 转移目标」==，==测试网络据此断定真正的下条微地址== ⇒ ==对应上面的 ④==
                - ==③ 下地址字段直接给出==：==微指令的顺序控制字段直接指明下条微地址== ⇒ ==对应上面的 ①==
                - ==三者关系==：==计数器方式管「顺序」==；==断定方式管「条件分支」==；==下地址字段管「无条件跳转」==
                - ==考点提示==：==若题目问「断定方式是什么」==，==答案就是「由测试（判别）结果断定下条微指令地址」==，==即上一条 ④==
          - ==编码方式（微指令格式）==
            - ==水平型微指令==：==一条微指令可定义并执行多个并行的微命令==
              - ==特点==：==并行能力强、微程序短、执行速度快==；==但微指令字长、编写困难==
              - ==水平编码==：==① 直接编码（一位一命令，不译码、速度最快、字长最长）==；==② 字段直接编码（分段译码，字长较短）==；==③ 字段间接编码（进一步译码，字长更短、速度更慢）==
            - ==垂直型微指令==：==一条微指令只能定义并执行一个微命令==
              - ==特点==：==微指令短、编写简单、易入门==；==但并行性差、微程序长、执行速度慢==
            - ==混合型==：==介于两者之间，兼顾并行性与字长==
            - ==对比速记==：==水平型 = 微指令长、微程序短、速度快==；==垂直型 = 微指令短、微程序长、速度慢==
          - ==微指令的编码与译码==
            - ==直接编码（不译码）==：==操作控制字段的每一位直接对应一个微命令== ⇒ ==速度最快，n 个微命令需 n 位==
            - ==字段直接编码==：==将控制字段分成若干段，每段经译码后产生若干微命令== ⇒ ==字长缩短，但需译码、速度稍慢==
              - ==分段原则==：==① 互斥的微命令分在同一段（同一节拍不会同时出现）==；==② 相容的微命令分在不同段（可并行发出）==；==③ 每段留一个编码表示「不操作」==
            - ==字段间接编码==：==某字段的译码结果还需与另一字段配合才能确定微命令== ⇒ ==字长更短，但译码更复杂==
          - ==静态微程序 与 动态微程序==
            - ==静态微程序（静态微程序设计）==：==微程序一经编制好就固定存放在控制存储器 CM 中==，==机器运行期间不能改变==
              - ==特点==：==CM 为只读存储器（ROM）==，==内容出厂即定、不可写入==
              - ==优点==：==结构简单、速度快、可靠性高==
              - ==缺点==：==不灵活，==指令系统一旦确定就无法修改 / 扩充==
              - ==实现==：==用 ROM（掩膜 ROM / PROM）作控制存储器==
              - ==适用==：==绝大多数通用 CPU==
            - ==动态微程序（动态微程序设计）==：==微程序在运行时可以改变==，==即允许在机器运行中修改 CM 的内容==
              - ==特点==：==CM 为可写存储器（==如 EPROM、EEPROM、==可写控制存储器 WCS==）==，==可由用户重新写入微程序==
              - ==优点==：==灵活，==可通过改写微程序来改变 / 扩充指令系统==（==即「仿真」其他机器指令系统==）
              - ==缺点==：==结构复杂、成本高、速度略慢==
              - ==实现==：==用可写控制存储器 WCS（Writable Control Store）==，==本质是 RAM 加电池或 EEPROM==
              - ==应用==：==用于「仿真」——==在同一台机器上运行其他机器的指令系统==（==如用微程序模拟另一台计算机==）
            - ==对比表==：

              | ==对比维度== | ==静态微程序== | ==动态微程序== |
              | --- | --- | --- |
              | ==CM 类型== | ==只读存储器 ROM== | ==可写控制存储器 WCS== |
              | ==能否修改== | ==不可改，出厂固定== | ==可在运行中修改== |
              | ==灵活性== | ==低== | ==高，可扩充指令系统== |
              | ==速度 / 成本== | ==快、成本低== | ==略慢、成本高== |
              | ==典型用途== | ==通用 CPU== | ==指令系统仿真、可扩展机== |
            - ==考点提示==：==静态对应 ROM、动态对应 WCS==；==动态微程序的核心价值是「仿真 / 可扩展」==
          - ==微程序控制的基本原理==
            - ==一条机器指令的执行 = 执行对应的一段微程序==
            - ==取指微程序是公用的==（==所有指令都先执行取指微程序==），==再由操作码转入各自微程序==
            - ==各条机器指令对应的微程序都存放在 CM 中==，==用微地址寻址==
          - ==微程序控制与硬布线的对比==
            - ==微程序控制==：==设计规整、易修改扩展、灵活==；==但速度较慢==（==需多次访问 CM==）——==CISC 常用==
            - ==硬布线控制==：==速度最快、无 CM 访问开销==；==但电路复杂、不易修改扩展==——==RISC 常用==
            - ==一条微指令对应一个机器周期（或节拍）==；==一条机器指令对应一段微程序==；==一条汇编指令对应一条机器指令==
      - 指令流水线
        - ==基本概念==
          - ==定义==：==把指令的执行过程分成若干阶段（子过程）==，==各阶段在时间上重叠进行==，==从而缩短指令的总执行时间、提高吞吐率==
          - ==类比==：==与工厂装配流水线相同==，==每个部件专注一段工序，产品连续流动==
          - ==核心思想==：==时间重叠 + 功能部件并行==，==同一时刻不同指令处于不同阶段==
        - ==流水线的分类==
          - ==按完成的功能==：==单功能流水线、多功能流水线==
          - ==按同一时间内各段能否联通==：==静态流水线==（同一时间只能按一种功能连接）、==动态流水线==（同一时间可多种功能连接）
          - ==按是否有反馈回路==：==线性流水线、非线性流水线==
          - ==按级别==：==部件级、处理机级、处理机间级流水线==
        - ==流水线的性能指标==
          - ==吞吐率 TP==：==单位时间内完成的指令条数==，==TP = n / T_k==（n 为指令数，T_k 为完成 n 条指令总时间）
            - ==最大吞吐率 TP_max = 1 / Δt==（Δt 为最慢一段的时钟周期）
          - ==加速比 S==：==S = 不用流水线的时间 / 用流水线的时间==
            - ==理想加速比 S_max = k==（k 为流水段数）
          - ==效率 E==：==E = 有效面积 / 总面积==，==理想情况 E_max → 1==
          - ==三者关系==：==E = S / k==
        - ==流水线中的三类相关（冒险）==
          - ==结构相关（资源相关）==：==多条指令争夺同一硬件资源==（如同时访存）
            - ==解决==：==① 让存储器分体（指令 / 数据分开，即指令 Cache + 数据 Cache）==；==② 停顿一拍（插入气泡）==
          - ==数据相关==：==后一条指令用到前一条指令还未写回的结果==
            - ==种类==：==RAW（写后读，真相关）==、==WAR（读后写）==、==WAW（写后写）==
            - ==解决==：==① 数据旁路 / 转发（bypass / forward）==；==② 停顿（插气泡）==；==③ 编译调度（指令重排）==
          - ==控制相关==：==转移指令等改变了 PC，导致已取出的指令作废==
            - ==解决==：==① 分支预测（静态 / 动态）==；==② 延迟转移（延迟槽）==；==③ 提前计算出转移地址==
        - ==指令流水线的时空图==
          - ==横轴表示时间（节拍）==，==纵轴表示各指令的执行过程（流水段）==
          - ==用方格表示每条指令在各节拍处于哪个阶段==，==斜线形状体现重叠==
          - ==用于计算吞吐率、加速比、效率==
        - ==超标量、超流水、超长指令字 VLIW==
          - ==超标量==：==一个时钟周期内并发发射多条指令==（==多条流水线并行==，需多个功能部件）
          - ==超流水==：==把流水段进一步细分==，==一个时钟周期内分时发射多次==（==段数更多、节拍更快==）
          - ==超长指令字 VLIW==：==由编译器把多个可并行操作打包成一条超长指令==，==硬件简单、依赖编译器==
        - ==★ 经典五段流水线（MIPS 五级流水）==
          - ==五段划分（从取指到写回）==：
            - ==IF（Instruction Fetch，取指）==：==按 PC 取指令，同时 PC + 1（或 +4）==
            - ==ID（Instruction Decode，译码 / 取数）==：==译码指令、读寄存器、准备操作数==
            - ==EX（Execute，执行）==：==ALU 运算（算术 / 逻辑 / 计算访存地址）==
            - ==MEM（Memory，访存）==：==访问数据存储器（仅 LOAD / STORE 用到）==
            - ==WB（Write Back，写回）==：==把结果写回通用寄存器==
          - ==每段执行时间==：==设为 Δt（=1 个时钟周期）==，==一条指令总时间 = 5Δt（尚未流水）==
          - ==时空图（形象理解）==：
            - ==横轴 = 时钟周期（1,2,3,…）==，==纵轴 = 各条指令==
            - ==第 i 条指令在第 j 拍进入第 (j - i + 1) 段==
            - ==同一时刻，5 条指令分别处于 IF/ID/EX/MEM/WB==（==理想满载==）
          - ==五段流水的性能（理想、不考虑相关）==：
            - ==执行 n 条指令总时间 T_k = (k + n - 1) × Δt = (5 + n - 1)Δt==
            - ==吞吐率 TP = n / T_k = n / [(n + 4)Δt]==，==TP_max = 1/Δt（n → ∞）==
            - ==加速比 S = 5n Δt / [(n + 4)Δt] = 5n / (n + 4)==，==S_max = 5（k = 5）==
            - ==效率 E = S / k = n / (n + 4)==，==E_max → 1==
          - ==满载时空图的样子（以 5 条指令为例）==：
            - ==1 拍：I1-IF==
            - ==2 拍：I1-ID，I2-IF==
            - ==3 拍：I1-EX，I2-ID，I3-IF==
            - ==4 拍：I1-MEM，I2-EX，I3-ID，I4-IF==
            - ==5 拍：I1-WB，I2-MEM，I3-EX，I4-ID，I5-IF==
            - ==6 拍起：每拍都完成 1 条指令（满载吞吐）= 斜率为 1 的山峰状图==
          - ==五段流水的相关问题（常考）==：
            - ==数据相关（RAW）==：==如 `ADD R1,R2,R3` 后紧跟 `SUB R4,R1,R5`==，==需等 R1 写回==
              - ==解决：数据旁路（forward），把 EX 结果直接送到下条指令的 EX 输入==；==或停顿 1 拍==
            - ==控制相关==：==转移指令在 EX 段才算出地址，而 IF 已取了后续指令==
              - ==解决：分支预测 + 提前算地址（把转移判断提到 ID 段）==
            - ==结构相关==：==IF 与 MEM 都要访存== ⇒ ==指令 / 数据 Cache 分离==
          - ==考点提示==：==五段流水线的公式 T_k = (k + n - 1)Δt 必背==，==k 为段数、n 为指令数==；==理想 S_max = k、TP_max = 1/Δt==
          - ==五级流水线数据通路图（SVG）==：

              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 850 420" font-family="微软雅黑, Arial, sans-serif">
                <rect x="0" y="0" width="850" height="420" fill="#ffffff"/>
                <text x="425" y="30" font-size="20" font-weight="bold" text-anchor="middle" fill="#222">五级流水线数据通路（IF → ID → EX → MEM → WB）</text>
                <text x="425" y="52" font-size="12" text-anchor="middle" fill="#666">段间由流水段寄存器（锁存器）分隔，各段并行工作，每段 1 个时钟周期</text>
                <defs>
                  <marker id="ar" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#333"/></marker>
                  <marker id="arb" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#1976D2"/></marker>
                  <marker id="arp" markerWidth="8" markerHeight="8" refX="7" refY="3" orient="auto"><path d="M0,0 L7,3 L0,6 z" fill="#E91E63"/></marker>
                </defs>
                <path d="M585 100 L585 74 L425 74 L425 100" fill="none" stroke="#E91E63" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#arp)"/>
                <text x="505" y="66" font-size="11" text-anchor="middle" fill="#E91E63">数据旁路（转发）：解决 RAW 数据相关</text>
                <rect x="40" y="100" width="130" height="180" rx="6" fill="#E8F5E9" stroke="#4CAF50" stroke-width="2"/>
                <text x="105" y="126" font-size="15" font-weight="bold" text-anchor="middle" fill="#2E7D32">IF 取指</text>
                <rect x="55" y="145" width="100" height="42" rx="4" fill="#fff" stroke="#4CAF50"/>
                <text x="105" y="170" font-size="12" text-anchor="middle" fill="#333">PC + 4</text>
                <rect x="55" y="200" width="100" height="42" rx="4" fill="#fff" stroke="#4CAF50"/>
                <text x="105" y="225" font-size="12" text-anchor="middle" fill="#333">指令存储器</text>
                <rect x="200" y="100" width="130" height="180" rx="6" fill="#E3F2FD" stroke="#2196F3" stroke-width="2"/>
                <text x="265" y="126" font-size="15" font-weight="bold" text-anchor="middle" fill="#1565C0">ID 译码 / 取数</text>
                <rect x="215" y="145" width="100" height="42" rx="4" fill="#fff" stroke="#2196F3"/>
                <text x="265" y="170" font-size="12" text-anchor="middle" fill="#333">寄存器堆 · 读</text>
                <rect x="215" y="200" width="100" height="42" rx="4" fill="#fff" stroke="#2196F3"/>
                <text x="265" y="225" font-size="12" text-anchor="middle" fill="#333">译码 / 符号扩展</text>
                <rect x="360" y="100" width="130" height="180" rx="6" fill="#FFF3E0" stroke="#FF9800" stroke-width="2"/>
                <text x="425" y="126" font-size="15" font-weight="bold" text-anchor="middle" fill="#E65100">EX 执行</text>
                <rect x="390" y="150" width="70" height="70" rx="4" fill="#fff" stroke="#FF9800"/>
                <text x="425" y="192" font-size="14" font-weight="bold" text-anchor="middle" fill="#333">ALU</text>
                <rect x="520" y="100" width="130" height="180" rx="6" fill="#F3E5F5" stroke="#9C27B0" stroke-width="2"/>
                <text x="585" y="126" font-size="15" font-weight="bold" text-anchor="middle" fill="#6A1B9A">MEM 访存</text>
                <rect x="540" y="150" width="90" height="70" rx="4" fill="#fff" stroke="#9C27B0"/>
                <text x="585" y="192" font-size="12" text-anchor="middle" fill="#333">数据存储器</text>
                <rect x="680" y="100" width="130" height="180" rx="6" fill="#FFEBEE" stroke="#F44336" stroke-width="2"/>
                <text x="745" y="126" font-size="15" font-weight="bold" text-anchor="middle" fill="#C62828">WB 写回</text>
                <rect x="700" y="150" width="90" height="70" rx="4" fill="#fff" stroke="#F44336"/>
                <text x="745" y="192" font-size="11" text-anchor="middle" fill="#333">寄存器堆 · 写</text>
                <rect x="177" y="110" width="16" height="160" fill="#ECEFF1" stroke="#607D8B" stroke-width="1.5"/>
                <text x="185" y="190" font-size="10" text-anchor="middle" fill="#455A64" transform="rotate(-90 185 190)">IF/ID</text>
                <rect x="337" y="110" width="16" height="160" fill="#ECEFF1" stroke="#607D8B" stroke-width="1.5"/>
                <text x="345" y="190" font-size="10" text-anchor="middle" fill="#455A64" transform="rotate(-90 345 190)">ID/EX</text>
                <rect x="497" y="110" width="16" height="160" fill="#ECEFF1" stroke="#607D8B" stroke-width="1.5"/>
                <text x="505" y="190" font-size="10" text-anchor="middle" fill="#455A64" transform="rotate(-90 505 190)">EX/MEM</text>
                <rect x="657" y="110" width="16" height="160" fill="#ECEFF1" stroke="#607D8B" stroke-width="1.5"/>
                <text x="665" y="190" font-size="10" text-anchor="middle" fill="#455A64" transform="rotate(-90 665 190)">MEM/WB</text>
                <line x1="170" y1="190" x2="198" y2="190" stroke="#333" stroke-width="2" marker-end="url(#ar)"/>
                <line x1="330" y1="190" x2="358" y2="190" stroke="#333" stroke-width="2" marker-end="url(#ar)"/>
                <line x1="490" y1="190" x2="518" y2="190" stroke="#333" stroke-width="2" marker-end="url(#ar)"/>
                <line x1="650" y1="190" x2="678" y2="190" stroke="#333" stroke-width="2" marker-end="url(#ar)"/>
                <line x1="50" y1="305" x2="800" y2="305" stroke="#333" stroke-width="2.5" marker-end="url(#ar)"/>
                <text x="425" y="325" font-size="12" text-anchor="middle" fill="#333">指令 / 数据流向：每个时钟周期前进一段</text>
                <path d="M745 280 L745 345 L265 345 L265 282" fill="none" stroke="#1976D2" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#arb)"/>
                <text x="505" y="362" font-size="11" text-anchor="middle" fill="#1976D2">写回通路：结果在 WB 段写回寄存器堆（与 ID 段读的是同一个寄存器堆）</text>
                <text x="425" y="392" font-size="11" text-anchor="middle" fill="#777">流水段寄存器锁存上一段的结果与控制信号，使各段同时工作；理想满载时每周期流出 1 条指令（TP_max = 1/Δt，S_max = 5）</text>
              </svg>

              - ==五类指令在五段流水中的执行过程==（==以典型 MIPS 指令为例==）：
                - ==① 运算类指令==（==如 `ADD Rd, Rs, Rt`（寄存器-寄存器）==）
                  - IF：==取指令，PC + 4==
                  - ID：==读 Rs、Rt，译码==
                  - EX：==ALU 计算 Rs + Rt==
                  - MEM：==空段（no-op），不访问存储器==
                  - WB：==把 ALU 结果写回 Rd==
                  - ==特点：==MEM 段空转 1 拍==
                - ==② LOAD 指令==（==如 `LW Rt, offset(Rs)`==）
                  - IF：==取指令，PC + 4==
                  - ID：==读 Rs，译码，符号扩展 offset==
                  - EX：==ALU 计算有效地址 Rs + offset==
                  - MEM：==按地址从数据存储器读出数据==
                  - WB：==把读出的数据写回 Rt==
                  - ==特点：==五段全用，WB 写回的是"内存数据"==
                - ==③ STORE 指令==（==如 `SW Rt, offset(Rs)`==）
                  - IF：==取指令，PC + 4==
                  - ID：==读 Rs、Rt，译码，符号扩展 offset==
                  - EX：==ALU 计算有效地址 Rs + offset==
                  - MEM：==把 Rt 的数据写入数据存储器==
                  - WB：==空段（no-op），不写寄存器==
                  - ==特点：==WB 段空转 1 拍==
                - ==④ 条件转移指令==（==如 `BEQ Rs, Rt, offset`==）
                  - IF：==取指令，PC + 4==
                  - ID：==读 Rs、Rt，译码==
                  - EX：==ALU 比较 Rs 与 Rt（是否相等），并算出转移目标地址 PC + 4 + (offset×4)==（==在 EX 段才知是否转移==）
                  - MEM：==把 EX 算出的目标地址写回 PC（真正修改取指地址）；若 Rs≠Rt 则 PC 保持原 PC + 4==
                  - WB：==空段==
                  - ==特点：====转移判断在 EX 段完成，比"理想 ID 段判断"晚 1 拍== ⇒ ==分支指令后的 1 条指令已被取出（可能被废）==，==这正是控制相关/分支延迟的来源==；现代 CPU 用分支预测 + 提前算地址缓解
                - ==⑤ 无条件转移指令==（==如 `J target`==或 `JAL`）
                  - IF：==取指令==
                  - ID：==译码，取出 26 位立即数 target==
                  - EX：==（组合逻辑）拼出新 PC（高 4 位 PC + target×4）==
                  - MEM：==空段==
                  - WB：==空段（==若是 JAL，则在 WB（或 ID）把返回地址 PC+4 写入 $ra）==
                  - ==特点：====一定转移，目标地址在 ID 段即可确定==，==控制相关更早化解==；==JAL 才需要写回（写 $ra）==
                - ==填空速记==：==运算 = IF·ID·EX·(空)·WB==；==LOAD = IF·ID·EX·MEM·WB==；==STORE = IF·ID·EX·MEM·(空)==；==条件转移 = 判断在 EX==；==无条件转移 = 目标在 ID==
        - ==考点提示==
          - ==流水线只提高吞吐率、不缩短单条指令的执行时间==
          - ==理想情况下 S_max = k、E_max → 1、TP_max = 1/Δt==
          - ==结构 / 数据 / 控制相关是选择题高频考点==，==尤其数据旁路与分支预测==
    - ==总线==：
      - 概述
        - 基本概念
          - ==总线定义==：
            ==总线是一组能为多个部件分时共享的公共信息传输线路==，
            ==用于在各部件之间传送地址、数据和控制信号==
            - ==共享==：==多个部件共用同一组连线==；==分时==：==同一时刻只允许 1 个主设备占用总线（靠仲裁互斥）==
            - ==三大信号线==：==地址线（传地址）、数据线（传数据）、控制线（传命令 / 时序 / 应答）==；==有的教材合称"地址总线 / 数据总线 / 控制总线"==
            - ==本质==：==总线是"互连 + 传输"的硬件规范==，==与"点对点专线"相对==（==专线独占、不共享==）
            - ==考点提示==：==总线核心特征是「共享 + 分时」==；==只要提到"共享公共传输线"即为总线==，==与之对比的是点对点连接==
          - ==总线特性
            （四大特性，描述总线接口规范）==：
            - ==① 机械特性==：==总线在机械连接上的标准==，==包括插头/插座的几何尺寸、引脚数、排列顺序、形状等==（==物理形状层面==）
            - ==② 电气特性==：==总线上信号的电平范围、传输方向、负载能力==，==如信号高/低电平定义、驱动能力、输入/输出方向（单向/双向）==（==电平与方向层面==）
            - ==③ 功能特性==：==每根信号线的具体功能定义==，==如地址线、数据线、读/写命令线、中断请求线各起什么作用==（=="线干嘛用"层面==）
            - ==④ 时间特性（时序特性）==：==信号之间有效的时间顺序关系==，==如地址先稳定、再发读命令、数据在何时有效（建立/保持时间）==，==规定信号出现的先后与时长==（==时序层面==）
            - ==速记==：==机械=形状/引脚、电气=电平/方向、功能=线的作用、时间=先后时序==；==四特性是"总线标准"必须约定的全部内容==
          - ==主设备（Master）==：==获得总线控制权的设备==，==能主动发起总线事务、控制总线操作（发出地址、命令）==（==如 CPU、DMA 控制器==）
          - ==从设备（Slave）==：==只能响应主设备请求的设备==，==被动接收地址与命令、被主设备读 / 写==（==如内存、I/O 接口==）
          - ==主从关系==：==一次总线传输只能有 1 个主设备==（==多个主设备需经仲裁竞争）==，==但可同时有 1 个或多个从设备被寻址==
          - ==主设备 ↔ 从设备==：==主设备发出"从设备地址 + 读/写命令"==，==被寻址的从设备响应并返回（读）或接收（写）数据==
          - ==考点提示==：==主设备"主动"、从设备"被动"==；==总线仲裁解决"谁当主设备"的问题==（==见下方「仲裁」节点==）；==DMA 也是一种主设备（可不经 CPU 直接控制总线）==
        - 总线分类及经典结构
          - ==按功能层次（所处位置）分类==：
            - ==① 片内总线==：==芯片内部各部件间的总线==（==如 CPU 内 ALU 与寄存器间==），==连接距离最短==
            - ==② 系统总线（板级总线）==：
              ==连接计算机各主要功能部件（CPU、内存、I/O 接口）的总线==，
              ==又分三类信号线==：
              - ==数据总线 DB==：==双向，传送数据==，==位数 = 机器字长 / 数据通路宽度==
              - ==地址总线 AB==：==单向（CPU/主设备→从设备），传送地址==，==位数决定可寻址空间大小==
              - ==控制总线 CB==：==双向，传送读/写、中断、应答等控制信号==
            - ==③ 通信总线（外总线）==：==计算机系统之间或系统与外部设备间的总线==（==如 USB、PCIe、以太网==），==用于长距离通信==
            - ==速记==：==片内（芯片内）< 系统（板级）< 通信（机器间）==，==由近及远三层==
          - ==按系统结构层次分类
            （另一种常见分法）==：
            - ==系统总线（System Bus）==：
              ==连接 CPU、主存、I/O 接口等"核心功能部件"的总线==，==是计算机系统的主躯干==，
              ==通常即指主板级并行/串行总线（如前端总线 FSB、早期 ISA、现代 PCIe 根 Complex）==，==传送地址/数据/控制三类信号==
            - ==局部总线（Local Bus）==：
              ==位于 CPU 与高速外设（如显卡、网卡）之间的"短距离高速专用总线"==，==不经系统总线中转、直接挂接高速设备==，
              ==带宽/速率高于普通系统总线==（==典型如 VESA 局部总线、PCI 局部总线==）；
              ==作用是让高速外设绕过慢速系统总线、直接与 CPU 高速交换数据==
            - ==设备总线（Device Bus / I/O 总线）==：
              ==连接中低速 I/O 设备与系统、或设备与设备之间的总线==，==速率低于系统总线==，
              ==用于挂接键盘、磁盘、打印机等外设==（==典型如 ISA、EISA、USB 控制器侧的 I/O 总线==），==常经"桥"挂到系统总线上==
            - ==通讯总线（通信总线 / 外总线）==：
              ==用于计算机系统之间、或系统与远程外部设备之间的长距离通信总线==，
              ==跨越机箱/物理距离==（==典型如 RS-232、USB、以太网、IEEE 1394==），==强调"机间/远距互连"==
            - ==四者关系速记==：
              ==局部总线（CPU↔高速设备，最快）→ 系统总线（CPU↔主存/核心部件，主干）→ 设备总线（核心↔中低速外设）→ 通讯总线（机器↔机器/远距，最远）==，
              ==由内而外、由快到慢、由近及远==
          - ==按数据传输格式分类==：
            - ==并行总线==：==多位数据同时传（多条数据线）==，==速度快、距离短、线多（==如早期 ISA、PCI==）
            - ==串行总线==：==一位一位分时传（少量线）==，==速度依频率、距离长、线少、抗干扰强（==如 USB、SATA、PCIe、串口==）
            - ==趋势==：==高速总线多用串行（==如 PCIe 由并行 PCI 演进为串行==），==因高频下并行线间串扰严重==
          - ==经典系统总线结构==：
            - ==单总线结构==：==所有部件挂一条总线==，==结构简单但带宽瓶颈（==各设备争用、易冲突==）
            - ==双总线结构==：==如「CPU-主存总线」+「I/O 总线」分离==，==提速（==存储与 I/O 互不挤占==）
            - ==三总线结构==：==如「CPU-主存总线 + I/O 总线 + DMA 总线」==，==进一步解耦、提升吞吐==（==但硬件复杂、桥接成本高==）
            - ==桥（Bridge）==：==连接不同速率/类型总线的部件==（==如北桥连 CPU-内存、南桥连低速 I/O==）
          - ==考点提示==：==系统总线 = DB+AB+CB==；==地址总线单向、数据总线双向==；==并行快但线多、串行省线抗扰强==
        - 性能指标
          - ==总线传输周期==：==完成一次完整总线传输所需的总时间==，
            ==等于若干个总线时钟周期之和（m × 总线时钟周期）==，
            ==与「总线时钟周期」不同：一个是单次传输总时长，一个是最小节拍==；
            ==一个总线事务通常分为四个阶段==：
            - ==① 申请==：==总线仲裁，主设备请求并取得总线控制权==
            - ==② 寻址==：==主设备发出从设备地址与读 / 写命令==
            - ==③ 传输==：==数据在主设备与从设备之间传送==
            - ==④ 结束==：==撤销信号、释放总线，总线传输周期 = 上述四阶段耗时之和==
          - ==总线时钟周期==：==总线工作时的最小时间单位==，==同步总线由此时钟节拍驱动==，==其倒数 = 时钟频率==
          - ==工作频率==：==总线实际有效数据传输对应的等效频率==，==常作为带宽公式中的 f 使用==，==单位 Hz==
          - ==时钟频率==：==总线时钟的基准快慢==，==单位 Hz==，==其倒数 = 总线时钟周期==；==与「工作频率」常混用==
          - ==总线宽度==：==数据总线的位数（一次并行传送的二进制位数）==，==通常 = 机器字长 / 存储字长==，==单位 bit（==换算字节需 ÷8==）
          - ==总线带宽==：==单位时间总线可传送的数据量（B/s 或 MB/s）==，==带宽 = (总线宽度 ÷ 8) × 工作频率==；
            ==若一次传输占 T 个总线时钟周期==，==则 带宽 = (总线宽度 ÷ 8) × 时钟频率 ÷ T==；==突发传送省去重复选址、有效带宽更高==
          - ==总线复用==：==同一组物理线分时传送多种信号（如地址/数据复用 AD 线）==，==可省信号线数但需时序切换、降低有效带宽==
          - ==信号线数==：==总线全部信号线的总条数（地址线 + 数据线 + 控制线）==，==与「总线宽度（仅数据位）」不同==，==信号线数 ≥ 总线宽度==
      - 仲裁
        - ==为什么需要仲裁==：==总线上可同时连接多个能成为主设备的部件==，==但某一时刻只能有 1 个主设备控制总线==，==需由仲裁逻辑决定"谁获得总线使用权"==
        - ==仲裁分类==：==集中式仲裁、分布式仲裁==
        - ==集中式仲裁（由单一中央仲裁器裁决）==：
          - ==① 链式查询（菊花链）==：
            ==BG（总线同意）信号沿设备链串行传递==，==离仲裁器近的设备优先级高==
            - ==优点==：==结构简单、线数少（仅需 BG 一根串行线）==
            - ==缺点==：==优先级固定、对电路故障敏感（链断则后续设备全失效）==、
              ==优先级低的设备可能长期得不到总线（不公平）==
          - ==② 计数器定时查询==：
            ==仲裁器用计数器产生一个设备编号、经「设备地址线」（共 log₂n 根）广播==，
            ==各设备把自己的编号与地址线比较==，
            ==编号匹配且提出请求的设备获得总线==（==不使用 BG 线==）
            - ==优点==：==优先级可用计数器初值灵活设置（轮询=公平）==
            - ==缺点==：==需 log₂(n) 根设备地址线，线数多于链式==
          - ==③ 独立请求==：==每个设备各有自己的 BR（请求）与 BG（同意）线连到仲裁器==
            - ==优点==：==响应最快、可独立编程优先级==
            - ==缺点==：==线数最多（2n 根）、硬件最复杂==
        - ==链形查询的三种信号（必记）==：
          - ==BR（Bus Request，总线请求）==：==各主设备向仲裁器发出的"请求使用总线"信号（==链式/独立请求中都有==）==
          - ==BG（Bus Grant，总线同意）==：==仲裁器发出的"批准"信号==（==链式中串行传递、独立请求中每设备一根==）
          - ==BS（Bus Busy，总线忙）==：==由当前获得总线的主设备（设备）发出==（==不是仲裁器==），==表示"总线正被占用"==；==仲裁器见 BS 有效即不再分配总线；==主设备用完总线后撤销 BS、释放总线、仲裁器才能再授权给其他设备==
          - ==链式查询中的协作==：==某设备收到 BG 且自己有请求时==，==截住 BG（不再往后传）并立即置 BS== ⇒ ==仲裁器看到 BS 有效就知道总线已分配==，==直到该主设备撤 BS 才允许下一轮授权==
        - ==分布式仲裁==：
          ==无集中仲裁器==，
          ==各设备把自身优先级放到仲裁总线上"自举"比较==，
          ==优先级高者胜出获得总线==
          - ==特点==：
            ==不依赖单一仲裁器、可靠性高、结构分散==；
            ==典型如以太网式竞争（但与"并行仲裁"思路一致）==
        - ==三种集中式仲裁速记表==：

          | ==方式== | ==优先级== | ==线数== | ==特点== |
          | --- | --- | --- | --- |
          | ==链式查询== | ==固定（近者高）== | ==最少（1 根 BG）== | ==简单、故障敏感、不公平== |
          | ==计数器查询== | ==可设（轮询公平）== | ==log₂n 地址线== | ==公平、线数居中== |
          | ==独立请求== | ==可编程== | ==2n 根== | ==最快、最复杂== |
        - ==总线占用与释放==：==主设备取得总线后「占用—传输—释放」==，==释放后仲裁器再分配下次使用权==；==传输期间其他主设备需等待（由仲裁保证互斥）==
      - 总线周期四个阶段
        - ==① 申请分配阶段==：
          ==需要使用总线的主设备向总线仲裁器发出总线请求 BR==，
          ==仲裁器按优先级/策略裁决，把总线控制权交给某主设备==（==若总线空闲则立即分配，否则排队等待==）；
          ==本阶段只解决"谁先用总线"，尚未传送数据==
        - ==② 寻址阶段==：
          ==获得控制权的主设备把"从设备地址"放到地址总线上、把"读/写命令"放到控制总线上==，
          ==选中目标从设备并告知其操作类型==（==此时数据总线尚未传数据==）
        - ==③ 传输阶段==：
          ==主设备与选中的从设备之间通过数据总线交换数据==：
          - ==读操作==：==从设备把数据放到数据总线、主设备接收==
          - ==写操作==：==主设备把数据放到数据总线、从设备接收并写入==
          - ==可单字传送，也可突发（Burst）连续传多个数据（只需一次寻址）==
        - ==④ 结束阶段==：
          ==主设备撤除地址/命令/数据等总线信号、置 BS 无效（释放总线忙）==，
          ==把总线控制权交还仲裁器==，==总线进入空闲、可供其他主设备申请==；
          ==一次总线事务到此结束==
        - ==四阶段对照（SVG 图）==：

          <svg xmlns="http://www.w3.org/2000/svg" width="960" height="300" viewBox="0 0 960 300" font-family="-apple-system, Segoe UI, sans-serif" font-size="12">
            <rect x="0" y="0" width="960" height="300" fill="#fafbfc"/>
            <text x="480" y="28" text-anchor="middle" font-size="16" font-weight="bold" fill="#222">总线周期 · 四个阶段</text>
            <defs>
              <marker id="arw" markerWidth="10" markerHeight="10" refX="7" refY="3" orient="auto">
                <path d="M0,0 L7,3 L0,6 Z" fill="#555"/>
              </marker>
            </defs>
            <!-- ① 申请分配 -->
            <rect x="20" y="50" width="210" height="220" rx="8" fill="#eaf3fd" stroke="#4a90d9" stroke-width="1.5"/>
            <rect x="20" y="50" width="210" height="30" rx="8" fill="#4a90d9"/>
            <rect x="20" y="68" width="210" height="12" fill="#4a90d9"/>
            <text x="125" y="71" text-anchor="middle" font-size="14" font-weight="bold" fill="#fff">① 申请分配</text>
            <text x="32" y="108" fill="#333" font-weight="bold">谁动作：</text>
            <text x="32" y="126" fill="#333">主设备 → 仲裁器</text>
            <text x="32" y="152" fill="#333" font-weight="bold">做什么：</text>
            <text x="32" y="170" fill="#333">发 BR 请求，仲裁器</text>
            <text x="32" y="188" fill="#333">裁决并分配控制权</text>
            <text x="32" y="214" fill="#333" font-weight="bold">数据总线：</text>
            <text x="32" y="232" fill="#333">空闲（未传数据）</text>
            <!-- ② 寻址 -->
            <rect x="250" y="50" width="210" height="220" rx="8" fill="#eafaf0" stroke="#3bb273" stroke-width="1.5"/>
            <rect x="250" y="50" width="210" height="30" rx="8" fill="#3bb273"/>
            <rect x="250" y="68" width="210" height="12" fill="#3bb273"/>
            <text x="355" y="71" text-anchor="middle" font-size="14" font-weight="bold" fill="#fff">② 寻址</text>
            <text x="262" y="108" fill="#333" font-weight="bold">谁动作：</text>
            <text x="262" y="126" fill="#333">主设备</text>
            <text x="262" y="152" fill="#333" font-weight="bold">做什么：</text>
            <text x="262" y="170" fill="#333">地址→地址总线</text>
            <text x="262" y="188" fill="#333">命令→控制总线</text>
            <text x="262" y="206" fill="#333">选中目标从设备</text>
            <text x="262" y="232" fill="#333" font-weight="bold">数据总线：</text>
            <text x="262" y="250" fill="#333">空闲（仅地址/命令）</text>
            <!-- ③ 传输 -->
            <rect x="480" y="50" width="210" height="220" rx="8" fill="#fff6e5" stroke="#e9a23b" stroke-width="1.5"/>
            <rect x="480" y="50" width="210" height="30" rx="8" fill="#e9a23b"/>
            <rect x="480" y="68" width="210" height="12" fill="#e9a23b"/>
            <text x="585" y="71" text-anchor="middle" font-size="14" font-weight="bold" fill="#fff">③ 传输</text>
            <text x="492" y="108" fill="#333" font-weight="bold">谁动作：</text>
            <text x="492" y="126" fill="#333">主设备 ↔ 从设备</text>
            <text x="492" y="152" fill="#333" font-weight="bold">做什么：</text>
            <text x="492" y="170" fill="#333">经数据总线交换</text>
            <text x="492" y="188" fill="#333">数据（读/写）</text>
            <text x="492" y="206" fill="#333">可突发连续传送</text>
            <text x="492" y="232" fill="#333" font-weight="bold">数据总线：</text>
            <text x="492" y="250" fill="#333">传送数据</text>
            <!-- ④ 结束 -->
            <rect x="710" y="50" width="210" height="220" rx="8" fill="#fdeef0" stroke="#d95668" stroke-width="1.5"/>
            <rect x="710" y="50" width="210" height="30" rx="8" fill="#d95668"/>
            <rect x="710" y="68" width="210" height="12" fill="#d95668"/>
            <text x="815" y="71" text-anchor="middle" font-size="14" font-weight="bold" fill="#fff">④ 结束</text>
            <text x="722" y="108" fill="#333" font-weight="bold">谁动作：</text>
            <text x="722" y="126" fill="#333">主设备</text>
            <text x="722" y="152" fill="#333" font-weight="bold">做什么：</text>
            <text x="722" y="170" fill="#333">撤除总线信号</text>
            <text x="722" y="188" fill="#333">置 BS 无效</text>
            <text x="722" y="206" fill="#333">释放总线控制权</text>
            <text x="722" y="232" fill="#333" font-weight="bold">数据总线：</text>
            <text x="722" y="250" fill="#333">空闲（撤销）</text>
            <!-- 箭头 -->
            <line x1="232" y1="160" x2="248" y2="160" stroke="#555" stroke-width="2" marker-end="url(#arw)"/>
            <line x1="462" y1="160" x2="478" y2="160" stroke="#555" stroke-width="2" marker-end="url(#arw)"/>
            <line x1="692" y1="160" x2="708" y2="160" stroke="#555" stroke-width="2" marker-end="url(#arw)"/>
          </svg>
      - 操作和定时
        - ==总线操作==：
          ==主从设备之间为实现一次数据传输而按约定顺序执行的各种操作（发地址、发命令、读/写数据、应答等）==，
          ==具体步骤即上方「总线周期四阶段」==
        - ==总线定时（总线通信控制 / 定时方式）==：
          ==规定在总线事务中"各信号何时有效、何时被采样"的时序规则==，
          ==解决主从设备之间"何时发、何时收"的配合问题==，
          ==核心是协调双方节拍、保证数据可靠传送==
          - ==① 同步定时（同步通信）==：
            ==由统一的总线时钟（CLK）驱动==，
            ==所有信号变化都发生在固定时钟节拍上
            （如 T1 发地址、T2 发命令、T3 传数据、T4 结束）==
            - ==特点==：==控制简单、传输速度快、无需握手信号==
            - ==缺点==：==主从设备必须严格同频==；==慢设备只能被迫按最快节拍等待==，==不能适配速度差异大的设备==
          - ==② 异步定时（异步通信）==：
            ==不依赖统一时钟==，
            ==靠"请求 Req / 应答 Ack"握手信号协调双方节奏==，
            ==一方就绪才发信号、对方应答后再继续==
            - ==不互锁==：==主设备发请求后，不论从设备是否就绪，延时固定时间即操作==（==最简单、可靠性低==）
            - ==半互锁==：==主发请求，从就绪后回送应答，主收到应答才撤请求==（==单向互锁==）
            - ==全互锁==：==主发请求 → 从应答 → 主撤请求 → 从撤应答==，==双方每步都互相等待确认==（==最可靠但最慢==）
            - ==优点==：==能自动适配速度差异极大的设备==；==缺点==：==控制逻辑复杂、传输稍慢==
          - ==同步 vs 异步：谁更快？==：
            - ==单笔传输：
              同步更快==——==同步无握手开销、节拍固定紧凑==，==每笔延迟小==；
              ==异步每步都要"请求→应答"往返==，==单笔多了握手延迟、更慢==
            - ==整体效率：
              异步更优（混合快慢设备时）==——==同步的总线时钟必须迁就最慢设备==，==等于把整条总线锁死在最慢者速度上、慢设备每周期空等==；
              ==异步按各设备真实速度自适应==，==不被最慢者拖累、总线利用率更高==
            - ==一句话==：==同步"单笔快但被最慢拖后腿"，异步"单笔慢但谁快谁慢都自适应"==；==设备速度一致时同步占优，速度差异大时异步占优==
          - ==③ 半同步定时==：
            ==以统一时钟为基准节拍==，==但允许慢设备拉低"WAIT（等待）"信号插入若干等待周期==，
            ==兼具同步的简洁与异步的灵活==（==时钟驱动 + 可等待，是同步与异步的折中==）
          - ==④ 分离式通信（分离事务）==：
            ==把一次总线事务拆分为「请求子周期」和「响应子周期」两段==，
            ==中间把总线释放给别的主设备使用==，==从设备准备数据期间总线不空占==
            - ==目的==：==消除"主设备空等从设备准备"的总线浪费==，==显著提升总线利用率与吞吐==
              （==适合从设备慢、准备时间长的场景==）
        - ==同步 vs 异步速记==：
          ==同步=统一时钟、简单快但僵化；异步=握手应答、灵活可靠但慢；半同步=时钟+WAIT 等待；
          分离式=拆两段、空档期释放总线==（==四类从"统一节拍"到"完全解耦"逐步灵活==）
      - 标准
        - ==总线标准（总线规范）==：==对总线电气、机械、功能、时间四特性的统一约定==，
          ==使不同厂商的部件能互换互连==（==典型如 ISA、PCI、PCIe、USB、AGP、RS-232、IEEE 1394 等==）
        - ==经典并行总线标准（早期板级）==：
          - ==ISA（工业标准总线）==：==早期 PC 系统总线==，==速率低、已淘汰==
          - ==PCI（外围部件互连）==：==32/64 位并行系统总线==，==即插即用、共享带宽==，==曾为主流板级总线==
          - ==AGP==：==专用于显卡的加速图形接口==，==点对点、独占带宽==
        - ==现代高速串行总线标准==：
          - ==PCIe（PCI Express）==：
            ==由并行 PCI 演进为高速串行==，==采用差分信号 + 通道（lane）捆绑==，==全双工、独享带宽、可热插拔==，
            是当前主流（==取代 PCI/AGP==）
          - ==USB（通用串行总线）==：
            ==外部设备通用串行接口==，==支持热插拔、即插即用、可供电、星型集线拓扑==
          - ==IEEE 1394（FireWire）==：
            ==高速串行通信总线==，==支持等时传输（音视频）==，==常用于早期数码设备==
        - ==通信/外总线及其他==：
          - ==RS-232 / RS-485==：==串行通信接口标准==（==RS-232 点对点、RS-485 差分多节点==）
          - ==SATA / SCSI==：==磁盘存储设备接口标准==
          - ==I²C / SPI==：==芯片间低速串行总线==（==嵌入式常用==）
        - ==速记==：
          ==并行总线（ISA/PCI）已被串行高速总线（PCIe/USB）取代==；
          ==系统总线偏板级（PCIe）、通信总线偏机器间/外设（USB、RS-232、以太网）==；
          ==总线标准 = 让不同部件"按同一套规则"互连==
        - ==各总线标准总览表==：

          | 名称 | 系统总线 / 其他 | 串行 / 并行 | 具体说明 |
          | --- | --- | --- | --- |
          | ==ISA== | ==系统总线== | ==并行== | ==早期 PC 系统总线（亦作 I/O 设备总线），已淘汰== |
          | PCI | 系统总线 | 并行 | 32/64 位并行板级系统总线，即插即用、共享带宽 |
          | FSB | 系统总线 | 并行 | 前端总线，CPU 与北桥之间的系统总线 |
          | AGP | 局部总线 | 并行 | 显卡专用点对点高速局部总线，独占带宽 |
          | VESA | 局部总线 | 并行 | 早期 CPU 与高速外设间的局部总线 |
          | ==PCIe== | ==系统总线== | ==串行== | ==现代高速串行系统总线（亦作高速局部总线），全双工独享带宽== |
          | ==USB== | ==通讯/设备总线== | ==串行== | ==通用串行外设总线，兼设备总线与通讯总线，支持热插拔/供电== |
          | IEEE 1394 | 通讯总线 | 串行 | 高速串行通信总线，支持等时传输（音视频） |
          | RS-232 / RS-485 | 通讯总线 | 串行 | 串行通信接口，机器/外设间通信（485 差分多节点） |
          | SATA / SCSI | 设备总线 | SATA 串行 / SCSI 并行 | 磁盘存储设备接口标准 |
          | IDE / ATA | 设备总线 | 并行 | IDE（集成驱动电子设备）即 ATA（AT 附件），硬盘/光驱并行接口标准（PATA），后由串行 SATA 取代 |
          | I²C / SPI | 设备总线 | 串行 | 芯片间低速串行总线（嵌入式常用） |
    - ==输入输出 I/O==
      - ==I/O 接口（I/O 控制器）==：
        ==介于 CPU/总线与外围设备之间、协调双方速度/格式差异的电路==，
        ==CPU 不直接操作设备、而是通过接口中的"端口"间接控制设备==
        - ==I/O 端口==：
          ==接口中可被 CPU 直接读写的寄存器==，==分三类==：
          - ==数据端口==：==缓冲输入/输出数据==
          - ==状态端口==：==反映设备当前状态（==如"就绪/忙/错误"==）==
          - ==控制端口==：==CPU 向设备发出的命令/控制字==
        - ==两种编址方式==：
          - ==统一编址（存储器映射 I/O）==：
            ==把 I/O 端口当作内存单元编址==，==用普通访存指令访问端口==；
            ==优点==：==不需专门 I/O 指令、编程灵活==；
            ==缺点==：==占用内存地址空间==
          - ==独立编址（I/O 映射 I/O）==：
            ==I/O 端口单独编址、与内存地址空间无关==，==用专门 IN/OUT 指令访问==；
            ==优点==：==不占内存空间、指令含义清晰==；
            ==缺点==：==需专门 I/O 指令、地址线少==（==x86 即独立编址==）
      - ==I/O 方式（按 CPU 介入程度由低到高）==：
        ==程序查询 → 程序中断 → DMA → 通道 → 外围处理机==
        - ==① 程序查询方式==：
          ==CPU 主动循环"读状态端口、判就绪、再传数据"==，
          ==传送全程 CPU 被独占、一直在查询等待==；
          ==实现简单、但 CPU 利用率最低（==踏步等待==）==
          - ==流程图（SVG）==：

            <svg xmlns="http://www.w3.org/2000/svg" width="520" height="420" viewBox="0 0 520 420" font-family="-apple-system, Segoe UI, sans-serif" font-size="13">
              <defs>
                <marker id="arr2" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto">
                  <path d="M0,0 L8,3 L0,6 Z" fill="#444"/>
                </marker>
              </defs>
              <rect x="0" y="0" width="520" height="420" fill="#fafbfc"/>
              <!-- 启动设备 -->
              <rect x="180" y="20" width="160" height="42" rx="8" fill="#e3f2fd" stroke="#1e88e5" stroke-width="1.5"/>
              <text x="260" y="45" text-anchor="middle" fill="#0d47a1" font-weight="bold">CPU 启动设备</text>
              <line x1="260" y1="62" x2="260" y2="92" stroke="#444" stroke-width="2" marker-end="url(#arr2)"/>
              <!-- 读状态端口 -->
              <rect x="170" y="92" width="180" height="42" rx="8" fill="#e8f5e9" stroke="#43a047" stroke-width="1.5"/>
              <text x="260" y="117" text-anchor="middle" fill="#1b5e20" font-weight="bold">读状态端口</text>
              <line x1="260" y1="134" x2="260" y2="164" stroke="#444" stroke-width="2" marker-end="url(#arr2)"/>
              <!-- 判就绪 菱形 -->
              <polygon points="260,164 380,206 260,248 140,206" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.5"/>
              <text x="260" y="202" text-anchor="middle" fill="#e65100" font-weight="bold">设备就绪?</text>
              <text x="260" y="220" text-anchor="middle" fill="#e65100" font-size="11">（查状态位）</text>
              <!-- 未就绪 回读状态 -->
              <line x1="140" y1="206" x2="96" y2="206" stroke="#444" stroke-width="2" marker-end="url(#arr2)"/>
              <text x="80" y="190" text-anchor="middle" fill="#444" font-size="11">否</text>
              <line x1="96" y1="206" x2="96" y2="113" stroke="#444" stroke-width="2" marker-end="url(#arr2)"/>
              <line x1="96" y1="113" x2="170" y2="113" stroke="#444" stroke-width="2" marker-end="url(#arr2)"/>
              <text x="60" y="160" text-anchor="middle" fill="#888" font-size="10" transform="rotate(-90 60 160)">循环查询（CPU 踏步等待）</text>
              <!-- 就绪 传数据 -->
              <line x1="260" y1="248" x2="260" y2="276" stroke="#444" stroke-width="2" marker-end="url(#arr2)"/>
              <text x="372" y="222" text-anchor="middle" fill="#444" font-size="11">是</text>
              <rect x="180" y="276" width="160" height="42" rx="8" fill="#e8f5e9" stroke="#43a047" stroke-width="1.5"/>
              <text x="260" y="301" text-anchor="middle" fill="#1b5e20" font-weight="bold">传送一个数据</text>
              <line x1="260" y1="318" x2="260" y2="348" stroke="#444" stroke-width="2" marker-end="url(#arr2)"/>
              <!-- 判完成 菱形 -->
              <polygon points="260,348 380,390 260,432 140,390" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.5"/>
              <text x="260" y="386" text-anchor="middle" fill="#e65100" font-weight="bold">全部完成?</text>
              <line x1="380" y1="390" x2="430" y2="390" stroke="#444" stroke-width="2" marker-end="url(#arr2)"/>
              <text x="440" y="394" text-anchor="middle" fill="#444" font-size="11">是</text>
              <text x="452" y="390" text-anchor="middle" fill="#1b5e20" font-weight="bold" font-size="12">结束</text>
              <!-- 未完成 回到读状态 -->
              <line x1="260" y1="432" x2="260" y2="460" stroke="#bbb" stroke-width="1.5" stroke-dasharray="4"/>
              <line x1="140" y1="390" x2="100" y2="390" stroke="#444" stroke-width="2" marker-end="url(#arr2)"/>
              <text x="84" y="374" text-anchor="middle" fill="#444" font-size="11">否</text>
              <line x1="100" y1="390" x2="100" y2="113" stroke="#444" stroke-width="2" marker-end="url(#arr2)"/>
              <line x1="100" y1="113" x2="170" y2="113" stroke="#444" stroke-width="2" marker-end="url(#arr2)"/>
            </svg>
        - ==② 程序中断方式==：
          ==CPU 启动设备后转去干别的事==，==设备就绪时向 CPU 发中断请求==，
          ==CPU 响应后暂停当前程序、转去执行中断服务程序完成一次数据传送==；
          ==CPU 与 I/O 并行、利用率提高==，==但每传一批/一个数据都要中断一次、仍有较多中断开销==
        - ==③ DMA 方式（直接存储器存取）==：
          ==在主存与设备之间直接成块传送数据、不需 CPU 逐字干预==，
          ==由 DMA 控制器接管总线、以"周期窃取"方式占用总线==；==仅传送开始/结束需 CPU 介入==，==适合高速大批量数据（==如磁盘==）==
        - ==④ 通道方式==：
          ==专门设置"通道处理器"执行通道程序、统一管理多台设备的数据传送==，
          ==CPU 只需发"启动通道"命令、之后基本不干预==；==比 DMA 更独立、可管理多设备并发==
      - ==中断系统==：
        - ==中断概念==：==CPU 在程序运行中遇突发事件、暂停现行程序转去处理、处理完再返回原程序继续==；==其实质是"程序切换 + 现场保护恢复"==
        - ==中断源==：==引起中断的事件/设备==（==如 I/O 完成、定时器、故障、自愿中断（访管/系统调用）==）
        - ==中断分类==：
          - ==内部中断（异常）/ 外部中断==：==内部=CPU 执行指令引发（==除零、缺页、访管==）；外部=来自 CPU 之外（==I/O、时钟==）==
          - ==可屏蔽中断 / 不可屏蔽中断（NMI）==：==可屏蔽可被关中断屏蔽；NMI 紧急、不可屏蔽（==如掉电、硬件故障==）==
          - ==向量中断 / 非向量中断==：==向量中断=硬件直接给出服务程序入口（==中断向量表==）；非向量=软件查询入口==
        - ==中断向量==：==中断服务程序的入口地址（或入口地址指针）==；==所有中断向量按号排列成"中断向量表"==，==CPU 据中断类型号查表得入口==
        - ==中断响应条件==：==① 有中断请求；② CPU 允许中断（==中断允许触发器 EINT=1，即开中断==）；③ 一条指令执行完、且无更紧急的不可屏蔽中断==
        - ==单重中断 / 多重中断==：
          ==单重=响应后关中断、本次处理中不响应新中断==；
          ==多重（嵌套）=响应后可再开中断、高优先级可打断低优先级==
          - ==嵌套过程流程图（SVG）==：

            <svg xmlns="http://www.w3.org/2000/svg" width="600" height="400" viewBox="0 0 600 400" font-family="-apple-system, Segoe UI, sans-serif" font-size="13">
              <defs>
                <marker id="arrx" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto">
                  <path d="M0,0 L8,3 L0,6 Z" fill="#444"/>
                </marker>
              </defs>
              <rect x="0" y="0" width="600" height="400" fill="#fafbfc"/>
              <text x="300" y="24" text-anchor="middle" font-size="15" font-weight="bold" fill="#222">多重中断（嵌套）时间轴示意</text>

              <!-- 主程序 -->
              <rect x="60" y="50" width="90" height="28" rx="6" fill="#bbdefb" stroke="#1e88e5" stroke-width="1.2"/>
              <text x="105" y="69" text-anchor="middle" font-size="12" fill="#0d47a1">主程序运行</text>
              <rect x="450" y="50" width="110" height="28" rx="6" fill="#bbdefb" stroke="#1e88e5" stroke-width="1.2"/>
              <text x="505" y="69" text-anchor="middle" font-size="12" fill="#0d47a1">恢复运行</text>
              <text x="16" y="69" font-size="12" font-weight="bold" fill="#0d47a1">主程序</text>

              <!-- 低 ISR -->
              <rect x="150" y="170" width="340" height="28" rx="6" fill="#c8e6c9" stroke="#43a047" stroke-width="1.2"/>
              <text x="320" y="189" text-anchor="middle" font-size="12" fill="#1b5e20">低优先级 ISR（被高优先级打断）</text>
              <text x="16" y="189" font-size="12" font-weight="bold" fill="#1b5e20">低 ISR</text>

              <!-- 高 ISR -->
              <rect x="220" y="300" width="200" height="28" rx="6" fill="#ffccbc" stroke="#fb8c00" stroke-width="1.2"/>
              <text x="320" y="319" text-anchor="middle" font-size="12" fill="#e65100">高优先级嵌套执行</text>
              <text x="16" y="319" font-size="12" font-weight="bold" fill="#e65100">高 ISR</text>

              <!-- 四段箭头 -->
              <line x1="140" y1="78" x2="140" y2="168" stroke="#444" stroke-width="1.5" marker-end="url(#arrx)"/>
              <line x1="210" y1="198" x2="210" y2="298" stroke="#444" stroke-width="1.5" marker-end="url(#arrx)"/>
              <line x1="380" y1="328" x2="380" y2="198" stroke="#444" stroke-width="1.5" marker-end="url(#arrx)"/>
              <line x1="500" y1="198" x2="500" y2="78" stroke="#444" stroke-width="1.5" marker-end="url(#arrx)"/>

              <!-- 编号标签 -->
              <text x="150" y="128" font-size="12" font-weight="bold" fill="#444">① 低中断请求进入低 ISR</text>
              <text x="220" y="258" font-size="12" font-weight="bold" fill="#444">② 更高优先级请求嵌套进入</text>
              <text x="390" y="270" font-size="12" font-weight="bold" fill="#444">③ 高 ISR 返回继续低 ISR</text>
              <text x="390" y="138" font-size="12" font-weight="bold" fill="#444">④ 低 ISR 返回恢复主程序</text>

            </svg>
          - ==单重中断 vs 多重中断 · 隐指令 vs 服务程序步骤（对照表）==：

            | 执行环节 | 中断隐指令（硬件自动） | 中断服务程序（软件） | 单重中断 | 多重中断 |
            | --- | --- | --- | --- | --- |
            | ==关中断== | 响应瞬间硬件自动置 EINT=0 | （已由隐指令完成） | 全程保持关中断 | 保护现场后再"开中断"，允许被更高优先级打断 |
            | 保存断点 | 硬件把 PC（返回地址）自动压栈/存特定单元 | （已由隐指令完成） | 保存主程序断点 | 保存主程序断点；嵌套时还要再保存"低 ISR 断点" |
            | 引出 ISR | 按中断向量号把服务程序入口装入 PC | （已由隐指令完成） | 转入对应 ISR | 同左 |
            | 保护现场 / 置屏蔽字 | （隐指令不做） | 保存通用寄存器；写中断屏蔽字 | 屏蔽字屏蔽全部中断 | 屏蔽字屏蔽同级/低级，只允许更高级打入 |
            | ==开中断== | （隐指令不做） | 执行开中断指令(EINT=1) | 不执行，保持关 | 必须执行，否则无法嵌套 |
            | 中断服务（数据处理） | （隐指令不做） | 执行真正的数据传送 / 处理 | 执行 | 执行 |
            | ==关中断（恢复现场前）== | （隐指令不做） | 恢复现场/屏蔽字前再次关中断，防止恢复过程被新中断打断 | 不执行（全程已关） | 执行（恢复前再次关中断） |
            | 恢复现场 / 屏蔽字 | （隐指令不做） | 恢复寄存器、恢复屏蔽字 | 恢复 | 恢复（含被嵌套的低 ISR 现场） |
            | ==开中断（返回前）== | （隐指令不做） | 执行开中断指令(EINT=1) | 不执行，全程已关 | 执行（返回前开中断） |
            | 中断返回 | （隐指令不做） | 弹出断点、IRET 返回原程序 | 直接返回主程序 | 先返回低 ISR、再返回主程序（逐层出栈） |
        - ==中断处理过程（典型步骤）==：
          - ==关中断==（==屏蔽其它中断，保护现场不被破坏==）
          - ==保存断点==（==把返回地址压栈/存特定单元==）
          - ==引出中断服务程序（找到 ISR 入口地址）==：
            ==CPU 据中断源确定服务程序入口==，==有两种实现方式==：
            - ==软件查询法（非向量中断）==：
              ==CPU 进入一个公共的"中断查询程序"，
              用软件依次读各设备的中断请求状态位、按固定优先级顺序判断"是谁中断了"==，==找到后跳转到对应 ISR==；
              ==硬件简单（无需向量地址生成电路）、但查表由程序逐个比较、速度慢、响应延迟随设备数增加==，==优先级由查询顺序固定决定==
            - ==中断向量法（向量中断）==：
              ==由硬件直接给出"中断向量"
              即该中断源对应的服务程序入口地址（或指向入口的指针）==，
              ==硬件把中断类型号送上总线、CPU 据号查"中断向量表"得入口并装入 PC==；
              ==速度快（硬件一步定位）、各级可独立编程优先级==，==现代计算机普遍采用此方式==
          - ==保护现场 / 置屏蔽字==（==保存通用寄存器、设置本次中断的屏蔽==）
          - ==中断服务（开中断）==（==执行真正的数据传送/处理，多重中断时开中断以允许嵌套==）
          - ==恢复现场 / 恢复屏蔽字==
          - ==开中断 / 中断返回==（==弹出断点、返回原程序==）
        - ==中断屏蔽==：==用"中断屏蔽字"屏蔽低优先级中断==，==实现中断优先级与嵌套==；==高优先级可置屏蔽位屏蔽同级/低级==
        - ==中断优先级原则
          （同时有多个中断请求时谁先响应）==：
          - ==① 不可屏蔽中断(NMI) 最高==：==掉电、硬件故障等紧急事件必须立即响应，不能被关中断屏蔽==
          - ==② 内部异常/故障 次之==：==如指令错、除零、缺页、访管（系统调用）==，==多为运行中必须处理的正确性/保护性事件==
          - ==③ 可屏蔽 I/O 中断 依设备优先级==：==紧迫/高速设备 > 普通/低速设备（==如磁盘/时钟 > 键盘/打印机==）==；==通常"输入 > 输出"（输入怕丢失数据）==
          - ==判优实现==：==由硬件排队器（链式/菊花链）或按中断类型号顺序在向量表中查询完成==，==优先级判定发生在"中断响应"阶段、由硬件自动裁决==
      - ==DMA 方式详解==：
        - ==DMA 控制器（DMAC）组成==：
           ==主存地址寄存器、字计数器、数据缓冲、控制/状态寄存器、中断机构==
          - ==DMAC 结构图（SVG）==：

            <svg xmlns="http://www.w3.org/2000/svg" width="640" height="410" viewBox="0 0 640 410" font-family="-apple-system, Segoe UI, sans-serif" font-size="12">
              <defs>
                <marker id="dma" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto">
                  <path d="M0,0 L8,3 L0,6 Z" fill="#444"/>
                </marker>
              </defs>
              <rect x="0" y="0" width="640" height="380" fill="#fafbfc"/>
              <text x="320" y="24" text-anchor="middle" font-size="15" font-weight="bold" fill="#222">DMA 控制器（DMAC）结构</text>

              <!-- 主存 -->
              <rect x="40" y="150" width="120" height="70" rx="8" fill="#e3f2fd" stroke="#1e88e5" stroke-width="1.3"/>
              <text x="100" y="176" text-anchor="middle" font-size="13" font-weight="bold" fill="#0d47a1">主存</text>
              <text x="100" y="196" text-anchor="middle" font-size="11" fill="#1565c0">MEM</text>

              <!-- 系统总线 -->
              <rect x="200" y="150" width="60" height="20" rx="4" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.2"/>
              <text x="230" y="164" text-anchor="middle" font-size="10" fill="#e65100">系统总线</text>
              <rect x="200" y="195" width="60" height="20" rx="4" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.2"/>
              <text x="230" y="209" text-anchor="middle" font-size="10" fill="#e65100">总线</text>

              <!-- DMAC 外框 -->
              <rect x="290" y="60" width="310" height="270" rx="10" fill="#f6f8fa" stroke="#90a4ae" stroke-width="1.3"/>
              <text x="320" y="82" font-size="13" font-weight="bold" fill="#37474f">DMAC</text>

              <!-- 内部寄存器 -->
              <rect x="320" y="100" width="130" height="34" rx="6" fill="#e8f5e9" stroke="#43a047" stroke-width="1.2"/>
              <text x="385" y="121" text-anchor="middle" font-size="11" fill="#1b5e20">主存地址寄存器 MAR</text>
              <rect x="320" y="150" width="130" height="34" rx="6" fill="#e8f5e9" stroke="#43a047" stroke-width="1.2"/>
              <text x="385" y="171" text-anchor="middle" font-size="11" fill="#1b5e20">字计数器 WC</text>
              <rect x="320" y="200" width="130" height="34" rx="6" fill="#e8f5e9" stroke="#43a047" stroke-width="1.2"/>
              <text x="385" y="221" text-anchor="middle" font-size="11" fill="#1b5e20">数据缓冲寄存器</text>
              <rect x="320" y="250" width="130" height="34" rx="6" fill="#e8f5e9" stroke="#43a047" stroke-width="1.2"/>
              <text x="385" y="271" text-anchor="middle" font-size="11" fill="#1b5e20">控制/状态寄存器</text>
              <rect x="470" y="150" width="110" height="34" rx="6" fill="#ffe0b2" stroke="#fb8c00" stroke-width="1.2"/>
              <text x="525" y="171" text-anchor="middle" font-size="11" fill="#e65100">中断机构</text>

              <!-- DMA 请求/响应 -->
              <rect x="470" y="250" width="110" height="34" rx="6" fill="#fce4ec" stroke="#d81b60" stroke-width="1.2"/>
              <text x="525" y="271" text-anchor="middle" font-size="11" fill="#880e4f">HRQ / HLDA</text>

              <!-- I/O 设备 -->
              <rect x="470" y="309" width="110" height="20" rx="4" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.2"/>
              <text x="525" y="323" text-anchor="middle" font-size="10" fill="#e65100">I/O 设备接口</text>

              <!-- 连线 -->
              <line x1="160" y1="185" x2="200" y2="185" stroke="#444" stroke-width="1.5" marker-end="url(#dma)"/>
              <line x1="260" y1="185" x2="320" y2="185" stroke="#444" stroke-width="1.5" marker-end="url(#dma)"/>
              <line x1="525" y1="284" x2="525" y2="309" stroke="#444" stroke-width="1.5" marker-end="url(#dma)"/>
              <line x1="525" y1="184" x2="525" y2="250" stroke="#444" stroke-width="1.5" stroke-dasharray="4" marker-end="url(#dma)"/>
              <text x="540" y="225" font-size="9" fill="#888">总线请求</text>

              <!-- 底部说明 -->
              <rect x="20" y="340" width="600" height="62" rx="8" fill="#fff8e1" stroke="#fbc02d" stroke-width="1.2"/>
              <text x="36" y="360" font-size="11" fill="#5d4037">MAR 每传一字自动+1；WC 每传一字−1，减到 0 发中断。</text>
              <text x="36" y="380" font-size="11" fill="#5d4037">HRQ=DMAC 向 CPU 的总线请求，HLDA=CPU 的总线响应（让出总线）。</text>
              <text x="36" y="400" font-size="11" fill="#5d4037">数据通路：主存 ↔ 系统总线 ↔ 数据缓冲 ↔ 设备接口（不经 CPU，DMAC 直控）。</text>
            </svg>
        - ==DMA 传送三阶段==：
          - ==预处理==：==CPU 给 DMAC 设主存首址、字计数、传送方向等参数、启动 DMAC==（==CPU 介入==）
          - ==数据传送==：==DMAC 接管总线、主存↔设备直接成块传==，==以"周期窃取"占用总线（==盗用一个/几个总线周期==）==；==CPU 让出总线但不停程序（==或短暂等待==）==
          - ==后处理==：==计数为 0 时 DMAC 发中断请求==，==CPU 介入做结束处理（==校验、善后==）==
        - ==DMA vs 中断（必记）==：
          ==中断=设备就绪后 CPU 介入、每次传一个/批数据、靠程序传送；
          DMA=DMAC 直接接管总线、成块传送、仅始末需 CPU、不靠中断程序搬数据==；
          ==DMA 适合高速大批量、中断适合中低速/单笔==
          - ==DMA 与中断 对比表==：

            | ==对比维度== | ==中断方式== | ==DMA 方式== |
            | --- | --- | --- |
            | ==数据通路== | ==设备 ↔ 接口缓冲 ↔ CPU（靠 CPU 执行程序搬数据）== | ==设备 ↔ 主存（DMAC 直连，不经 CPU）== |
            | ==CPU 参与度== | ==每次传送都需 CPU 执行中断服务程序、逐字/逐批搬== | ==仅预处理/后处理需 CPU，成块传送由 DMAC 完成== |
            | ==总线占用== | ==不长期占用总线（仅响应瞬间）== | ==传送期间周期性/阶段性占用总线== |
            | ==并行度== | ==CPU 与设备"准备"并行、"传送"不并行== | ==CPU 与数据传送真正并行== |
            | ==适用场景== | ==中低速设备、单笔/少量、需复杂处理== | ==高速大批量（如磁盘读写）== |
            | ==响应开销== | ==每次传送都中断一次，开销大== | ==仅首/尾各中断一次，开销小== |
        - ==DMA 传送期间 CPU 与 DMAC 的三种总线占用方式==：
          ==解决"传送数据时 CPU 与 DMAC 如何共享总线"==
          - ==① 停止 CPU 访存（独占方式）==：
            ==DMAC 申请到总线后、CPU 在整个数据块传送期间暂停一切访存（不取指、不访存）==，==DMAC 独占总线连续成块传==；
            ==控制最简单、但 CPU 长时间停工、总线利用率低==（==适合高速设备、块很大时==）
          - ==② 周期挪用 / 周期窃取（最常用）==：
            ==DMAC 只在需要传送的那一瞬间"偷"一个总线周期、传完立即归还==，==CPU 绝大多数时间照常工作==；
            ==仅当 CPU 与 DMAC 同时争总线时 DMAC 优先、CPU 等一拍==，==对 CPU 影响最小、效率最高==
          - ==③ CPU 与 DMA 交替访存（透明 DMA / 分时方式）==：
            ==把每个总线周期硬性拆成两半、CPU 用前半、DMAC 用后半（==如 C1 归 CPU、C2 归 DMAC==）==，==二者完全不冲突、无需申请/归还总线==；
            ==需总线周期可均匀拆分、硬件最复杂、CPU 不察觉 DMA 进行（=="透明"==）==
          - ==三者对比速记==：
            ==停止访存=简单但 CPU 停工、利用率低；周期挪用=按需偷周期、最常用最高效；交替访存=硬拆周期、透明无冲突但硬件最复杂==
      - ==通道方式详解==：
        - ==通道类型==：
          - ==字节多路通道==：==为多个低速设备服务、轮流穿插传一个字节==（==各设备轮询、提高利用率==）
          - ==数组多路通道==：==为多个中速设备服务、每次连传一组（一个数据块）后换设备==（==兼顾多路与批量==）
          - ==选择通道==：==独占通道、一次只服务一台高速设备、连续传完整个数据块再让出==（==如磁盘==）
        - ==通道程序==：==由通道指令组成的、放在主存中由通道执行==，==指令含"操作码/计数/内存地址/标志"==，==标志决定是否链式到下条==
      - ==考点提示==：==五种 I/O 方式按 CPU 介入递减、并行度递增==；==统一/独立编址区别==；==中断响应三条件、处理七步骤==；==DMA 三阶段与中断的对比、周期窃取==；==中断向量表查表寻址==
  - 计算机体系结构
  - 操作系统 35
    - 计算机系统概述
      - ==OS 概念==：==控制和管理软硬件资源、合理组织工作流程、为用户/程序提供便利接口的系统软件==，==是最基本的系统软件==
      - ==四大特征==：
        - ==并发==：==多个事件在同一时段内发生（最基础特征，区别于并行）==
        - ==共享==：==资源可被多进程共用（互斥共享 / 同时访问）==
        - ==虚拟==：==时分复用 / 空分复用，把物理实体变为逻辑上多个==
        - ==异步==：==进程以不可预知的速度走走停停地推进==
      - ==五大功能==：
        - ==进程/处理机管理==
        - ==存储器管理==
        - ==文件管理==
        - ==设备管理==
        - ==提供用户接口==
      - ==运行模式==：
        - ==用户态（目态）==：==执行非特权指令==
        - ==内核态（管态）==：==可执行特权指令（如 I/O、开关中断）==
        - ==用户态→内核态==：==靠中断/异常/系统调用"陷入"==
        - ==内核态→用户态==：==靠"中断返回"==
      - ==内核体系结构：大内核 vs 微内核==：
        - ==大内核（宏内核，单体内核）==：==把进程管理、内存、文件、设备驱动等全部功能都放在内核态、紧密耦合成一个整体==：
          - ==优点==：==模块间直接函数调用、性能高、通信开销小==
          - ==缺点==：==内核庞大、耦合度高、一处出错易使整个系统崩溃、难移植维护==
          - ==代表==：==Linux、UNIX、Windows（主流桌面/服务器 OS 多为大内核）==
        - ==微内核（客户/服务器结构）==：==只把最基础功能（进程调度、地址空间、IPC 通信）放在内核态，其余（文件、设备、网络等）作为用户态服务进程、经"消息传递"通信==：
          - ==优点==：==内核小、可靠性高（某服务崩了不影响内核）、易移植扩展、安全性好==
          - ==缺点==：==频繁的用户态↔内核态消息传递、上下文切换多、性能较低==
          - ==代表==：==Mach、QNX、Minix、鸿蒙（HarmonyOS）微内核设计==
        - ==二者对比速记==：==大内核=功能全在内核、快但臃肿易崩；微内核=只留最核心、稳但靠消息通信、慢一点==；==趋势是"微内核思想 + 性能优化"折中==
      - ==中断和异常（中断/异常是 CPU 由用户态陷入内核态的核心机制）==：
        - ==概念==：==CPU 在执行程序时遇突发事件，暂停当前程序、转去处理、处理完再返回继续==；==是 OS 实现并发、设备驱动、系统调用的基础==
        - ==中断 vs 异常（陷入）==：
          - ==中断（外部中断 / 异步中断）==：==来自 CPU 外部、与当前指令无关、可屏蔽==；==如 I/O 完成、时钟到时、按键==；==发生时机"异步"==
          - ==异常（内部中断 / 同步中断 / 陷入 trap）==：==由 CPU 执行指令引发、与当前指令强相关==；==如除零、非法指令、缺页、访管（trap 指令）→ 系统调用==；==发生时机"同步"==
          - ==本质区别==：==中断=外因、异步、可屏蔽；异常=内因、同步、不可屏蔽（或按类型）==；==二者统称"中断"、都经同一套"中断响应/处理"流程进入内核==
        - ==按"信号来源"分类：外中断 vs 内中断==：
          - ==外中断（中断 / 异步中断，来自 CPU 外部）==：==与当前执行指令无关，可屏蔽、异步发生==：
            - ==可屏蔽中断（INTR）==：==普通 I/O 设备请求、时钟中断等==，==可被关中断（EINT=0）屏蔽、优先级较低==
            - ==不可屏蔽中断（NMI）==：==掉电、硬件故障等紧急事件==，==不可屏蔽、必须立即响应==
            - ==典型外中断源==：==I/O 接口完成、时钟到时、键盘/鼠标按键、网卡收包、定时器==
          - ==内中断（异常 / 同步中断 / 陷入 trap，来自 CPU 内部）==：==由正在执行的指令引发，同步发生==：
            - ==故障（Fault）==：==执行前/中检测到的可恢复错误，返回后重新执行该指令==（==如缺页、除零、非法地址==）
            - ==陷阱（Trap / 陷入）==：==有意主动引发、用于系统调用/调试，返回后执行下一条指令==（==如 int / syscall / 断点指令==）
            - ==终止（Abort）==：==严重错误、无法恢复，须终止进程==（==如硬件故障、非法指令组合==）
            - ==典型内中断源==：==除零、溢出、缺页、访存越界、非法指令、访管指令（系统调用）、断点==
          - ==分类速记==：==外中断=CPU 之外、异步、可屏蔽（NMI 例外）；内中断=指令执行引发、同步、分故障/陷阱/终止==；==内中断中"陷阱"即实现系统调用的途径==
        - ==中断处理过程（典型步骤）==：
          - ==① 关中断==：==硬件自动置关中断，保护现场不被破坏==
          - ==② 保存断点==：==硬件把返回地址（PC）压栈/存特定单元==
          - ==③ 引出中断服务程序==：==据中断向量号查中断向量表、装入 PC，转入 ISR==
          - ==④ 保护现场 / 置屏蔽字==：==软件保存通用寄存器、设置本次中断屏蔽==
          - ==⑤ 开中断（多重中断时）==：==执行开中断、允许更高优先级嵌套==
          - ==⑥ 中断服务（执行处理）==：==完成真正的数据传送 / 错误处理==
          - ==⑦ 恢复现场 / 屏蔽字==：==恢复寄存器、恢复屏蔽字==
          - ==⑧ 开中断 + 中断返回==：==开中断、弹出断点、IRET 返回原程序==
        - ==中断向量与中断向量表==：
          - ==中断向量==：==中断服务程序的入口地址（或入口指针）==
          - ==中断向量表==：==所有中断向量按类型号排列的表==，==CPU 据中断类型号查表得入口==（==对应计组"中断向量法"==）
        - ==中断优先级与嵌套==：
          - ==判优原则==：==NMI > 内部异常 > 可屏蔽 I/O；高速/急迫设备 > 低速设备；输入 > 输出==
          - ==单重中断==：==全程关中断，本次不响应新中断==
          - ==多重中断（嵌套）==：==开中断 + 设屏蔽字、只允许更高优先级打断，断点层层入栈/出栈==
      - ==系统调用==：==用户程序请求内核服务的接口，是用户态进入内核态的唯一合法途径==
        - ==调用过程==：==传参 → 执行访管指令(trap)陷入内核 → 内核执行服务 → 返回结果==
      - ==OS 发展/分类==：
        - ==手工操作==
        - ==批处理（单道/多道）==
        - ==分时（时间片、交互）==
        - ==实时（硬/软实时，及时性优先）==
        - ==网络/分布式/个人==
    - 进程管理
      - ==进程==：==程序的一次执行过程，是资源分配和独立运行的基本单位==；
        ==组成：PCB + 程序段 + 数据段==；==PCB 是进程存在的唯一标志==
        - ==进程五大特性==：
          - ==动态性（最基本的特性）==：==进程是程序的一次"执行过程"，有生命周期（创建→就绪→运行→阻塞→终止），程序是静态的、进程是动态的是二者根本区别==
          - ==并发性==：==多个进程在同一时段内交替/同时执行==，==是 OS 引入进程的目的（提高资源利用率）==，==区别于"并行"（同一时刻多 CPU 真正同时）==
          - ==独立性==：==进程是独立获得资源、独立调度的基本单位==，==各进程地址空间相互独立、不互相干扰==
          - ==异步性==：==各进程按不可预知的速度走走停停地推进==，==因资源共享与调度而"异步"，需靠同步机制保证结果可再现==
          - ==结构性==：==进程有固定组成结构==，==由 PCB（进程控制块，进程存在的唯一标志）+ 程序段 + 数据段 构成==；==PCB 含进程状态、优先级、寄存器现场、资源清单等==
        - ==进程 vs 程序==：==程序=静态指令集合、可长期保存、无生命周期；进程=程序的动态执行、有生灭、是资源分配单位==
      - ==进程状态==：
        - ==进程三态状态转换图==：

          <svg xmlns="http://www.w3.org/2000/svg" width="960" height="560" viewBox="0 0 960 560">
            <rect x="0" y="0" width="960" height="560" fill="#ffffff"/>
            <defs>
              <marker id="aD" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#37474f"/></marker>
              <marker id="aR" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#c62828"/></marker>
              <marker id="aG" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#2e7d32"/></marker>
              <marker id="aP" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#6a1b9a"/></marker>
              <marker id="aS" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#546e7a"/></marker>
            </defs>
            <text x="480" y="34" text-anchor="middle" font-size="22" font-weight="bold" fill="#263238">进程状态转换图（含挂起态）</text>
            <rect x="40" y="90" width="140" height="60" rx="14" fill="#f3e5f5" stroke="#6a1b9a" stroke-width="2.5" stroke-dasharray="6 4"/>
            <rect x="280" y="90" width="140" height="60" rx="14" fill="#e3f2fd" stroke="#1565c0" stroke-width="2.5"/>
            <rect x="540" y="90" width="140" height="60" rx="14" fill="#fff3e0" stroke="#ef6c00" stroke-width="2.5"/>
            <rect x="780" y="90" width="140" height="60" rx="14" fill="#f3e5f5" stroke="#6a1b9a" stroke-width="2.5" stroke-dasharray="6 4"/>
            <rect x="540" y="330" width="140" height="60" rx="14" fill="#fce4ec" stroke="#ad1457" stroke-width="2.5"/>
            <rect x="280" y="470" width="140" height="60" rx="14" fill="#e8eaf6" stroke="#3949ab" stroke-width="2.5" stroke-dasharray="6 4"/>
            <rect x="540" y="470" width="140" height="60" rx="14" fill="#fce4ec" stroke="#ad1457" stroke-width="2.5" stroke-dasharray="6 4"/>
            <path d="M180,120 L280,120" fill="none" stroke="#6a1b9a" stroke-width="2.5" marker-end="url(#aP)"/>
            <path d="M420,108 L540,108" fill="none" stroke="#37474f" stroke-width="2.5" marker-end="url(#aD)"/>
            <path d="M540,132 L420,132" fill="none" stroke="#37474f" stroke-width="2.5" marker-end="url(#aD)"/>
            <path d="M680,120 L780,120" fill="none" stroke="#6a1b9a" stroke-width="2.5" marker-end="url(#aP)"/>
            <path d="M610,150 L610,330" fill="none" stroke="#c62828" stroke-width="2.5" marker-end="url(#aR)"/>
            <path d="M540,360 L350,150" fill="none" stroke="#2e7d32" stroke-width="2.5" marker-end="url(#aG)"/>
            <path d="M340,152 L340,468" fill="none" stroke="#546e7a" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#aS)"/>
            <path d="M360,468 L360,152" fill="none" stroke="#546e7a" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#aS)"/>
            <path d="M595,392 L595,468" fill="none" stroke="#546e7a" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#aS)"/>
            <path d="M625,468 L625,392" fill="none" stroke="#546e7a" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#aS)"/>
            <path d="M150,150 L320,468" fill="none" stroke="#546e7a" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#aS)"/>
            <path d="M540,150 L340,468" fill="none" stroke="#546e7a" stroke-width="2" stroke-dasharray="5 4" marker-end="url(#aS)"/>
            <path d="M540,500 L420,500" fill="none" stroke="#2e7d32" stroke-width="2.5" marker-end="url(#aG)"/>
            <text x="230" y="112" text-anchor="middle" font-size="12" fill="#6a1b9a">新建</text>
            <text x="480" y="98" text-anchor="middle" font-size="12" fill="#37474f">进程调度 / 被选中</text>
            <text x="480" y="152" text-anchor="middle" font-size="12" fill="#37474f">时间片到 / 被抢占</text>
            <text x="730" y="112" text-anchor="middle" font-size="12" fill="#6a1b9a">运行结束</text>
            <text x="638" y="246" font-size="12" fill="#c62828">请求资源 / 等待事件(I/O)</text>
            <text x="445" y="262" text-anchor="middle" font-size="12" fill="#2e7d32">事件发生 / I/O 完成</text>
            <text x="312" y="320" text-anchor="middle" font-size="12" fill="#546e7a">挂起</text>
            <text x="388" y="320" text-anchor="middle" font-size="12" fill="#546e7a">激活</text>
            <text x="582" y="433" font-size="12" fill="#546e7a">挂起</text>
            <text x="652" y="433" font-size="12" fill="#546e7a">激活</text>
            <text x="180" y="320" font-size="12" fill="#546e7a">创建即挂起</text>
            <text x="450" y="320" font-size="12" fill="#546e7a">换出挂起</text>
            <text x="480" y="520" text-anchor="middle" font-size="12" fill="#2e7d32">事件发生 / I/O 完成</text>
            <text x="110" y="116" text-anchor="middle" font-size="18" font-weight="bold" fill="#4a148c">创建态</text>
            <text x="110" y="138" text-anchor="middle" font-size="11" fill="#6a1b9a">新建</text>
            <text x="350" y="116" text-anchor="middle" font-size="18" font-weight="bold" fill="#0d47a1">就绪</text>
            <text x="350" y="138" text-anchor="middle" font-size="11" fill="#1565c0">Ready</text>
            <text x="610" y="116" text-anchor="middle" font-size="18" font-weight="bold" fill="#e65100">运行</text>
            <text x="610" y="138" text-anchor="middle" font-size="11" fill="#ef6c00">Running</text>
            <text x="850" y="116" text-anchor="middle" font-size="18" font-weight="bold" fill="#4a148c">终止态</text>
            <text x="850" y="138" text-anchor="middle" font-size="11" fill="#6a1b9a">退出</text>
            <text x="610" y="362" text-anchor="middle" font-size="18" font-weight="bold" fill="#808e4f">阻塞</text>
            <text x="610" y="382" text-anchor="middle" font-size="11" fill="#ad1457">Blocked / 等待</text>
            <text x="350" y="496" text-anchor="middle" font-size="18" font-weight="bold" fill="#3949ab">就绪挂起</text>
            <text x="350" y="516" text-anchor="middle" font-size="11" fill="#3949ab">Suspend</text>
            <text x="610" y="496" text-anchor="middle" font-size="18" font-weight="bold" fill="#ad1457">阻塞挂起</text>
            <text x="610" y="516" text-anchor="middle" font-size="11" fill="#ad1457">Suspend</text>
          </svg>
        - ==进程控制==：
          ==OS 用"原语"对进程生命周期进行控制，实现状态切换==；
          ==原语是若干条指令构成的程序段，执行期间不可中断（用关/开中断保证原子性）==；
          ==进程控制就是状态转换图里各箭头的"执行者"==
          - ==创建原语==：==为新进程分配 PCB、资源，置为创建态后转入就绪态==（==对应 创建态→就绪==）
          - ==终止（撤消）原语==：==回收进程占用的资源、撤销 PCB，从运行/就绪/阻塞转入终止态==（==对应 →终止态==）；==若被撤消进程还有子孙进程，通常级联终止整棵子进程树（防其沦为无人回收的孤儿）==；==特例：UNIX/Linux 中父进程先死，子进程变"孤儿"被 init（PID 1）收养并由其回收，而非直接被杀==
          - ==阻塞原语==：==进程自身主动调用，运行态→阻塞态（如等 I/O、等资源），主动放弃 CPU==（==对应 运行→阻塞==）
          - ==唤醒原语==：==由其他进程调用，阻塞态→就绪态==；==阻塞与唤醒必须"成对"出现，且阻塞是自身调用、唤醒是他人调用==
          - ==切换原语==：==运行态→就绪态（或反之），保存当前进程现场、恢复另一进程现场==（==对应 就绪↔运行 的现场切换==）
        - ==进程组织方式==：
          ==OS 把所有进程的 PCB 组织起来以便管理，核心是 PCB 的链接/索引结构==；
          ==与"进程组成（PCB+程序段+数据段）"不同，组织方式指多个 PCB 间的管理结构==
          - ==链接方式==：==按进程状态把 PCB 链成多个队列==；==就绪队列（指向所有就绪进程）、阻塞队列按等待原因分设多个（如等待I/O、等待打印机）==，==各队列用队首/队尾指针串接，状态改变即脱链/入链==
          - ==索引方式==：==按进程状态建立若干"索引表"，表项存对应 PCB 的地址指针==；==就绪索引表、阻塞索引表（按等待事件分表）==，==另设状态表首指针指向当前索引表==，==通过查表定位 PCB，比链接方式查找更快但占用额外表空间==

      - ==进程调度==：
        - ==调度层次==：
          - ==作业调度（高级调度）==：==决定"哪些作业从外存进入内存"==；==频率最低、周期长（分钟/小时级）==；==调入时创建 PCB 入就绪队列、作业结束后撤销 PCB==；==面向"作业/进程"的"生灭"==
          - ==内存调度（中级调度）==：==决定"哪些进程暂时调出内存（挂起）、何时再调入"==；==核心是**挂起/激活**，在内存紧张时把阻塞/就绪进程换出到外存（挂起态），腾出空间，待资源/内存宽裕再换入==；==引入"挂起就绪/挂起阻塞"态，进程仍在但不在内存==；==频率介于高级与低级之间，缓解内存压力、提高内存利用率==；==与"对换（swapping）"密切相关==
          - ==进程调度（低级调度）==：==决定"就绪队列中哪个进程获得 CPU"==；==频率最高（毫秒级、最频繁）==；==是三类中唯一必须有的调度==；==对应进程状态图里 就绪↔运行 的切换==
        - ==调度算法==:==FCFS、SJF/SPF、HRRN、RR、优先级调度、多级反馈队列==<!-- markmap: foldAll -->
          - ==FCFS 先来先服务（First-Come, First-Served）==
            | 项目 | 内容 |
            | --- | --- |
            | 算法思想 | 按到达先后依次服务，先到先得 |
            | 算法规则 | 就绪/后备队列按 FIFO 排队，每次选队首投入运行 |
            | 用于作业调度还是进程调度 | 作业调度、进程调度均可 |
            | 抢占式 / 非抢占式 | 非抢占 |
            | 优缺点 | 优：简单、公平、易实现；缺：convoy 效应（长作业后的短作业等待久）、平均带权周转时间大 |
            | 是否会导致饥饿 | 不会 |

          - ==SJF/SPF 短作业优先（Shortest Job/Process First，抢占式 SRTN=Shortest Remaining Time Next）==

            | 项目 | 内容 |
            | --- | --- |
            | 算法思想 | 优先调度"预计运行时间最短"者，追求最小平均等待/周转 |
            | 算法规则 | 每次选预计运行时间最短者；抢占式即 SRTN（运行时新来更短者则抢占） |
            | 用于作业调度还是进程调度 | 作业调度(SJF)、进程调度(SPF/SRTN) |
            | 抢占式 / 非抢占式 | 非抢占；抢占式=SRTN |
            | 优缺点 | 优：平均等待/周转时间最短、带权周转最优；缺：需预知运行时间、长作业可能长期等待 |
            | 是否会导致饥饿 | 会（长作业可能饿死） |

          - ==HRRN 高响应比优先（Highest Response Ratio Next）==

            | 项目 | 内容 |
            | --- | --- |
            | 算法思想 | 以动态响应比兼顾等待时间与服务时间 |
            | 算法规则 | 响应比 R=1+等待时间/要求服务时间，每次调度前计算并选 R 最大者 |
            | 用于作业调度还是进程调度 | 主要用于作业调度 |
            | 抢占式 / 非抢占式 | 非抢占 |
            | 优缺点 | 优：长作业等待越久 R 越大，缓解饥饿；缺：需估计服务时间、每次调度都要重算 R、开销略大 |
            | 是否会导致饥饿 | 不会（等待越久越优先） |

          - ==RR 时间片轮转（Round Robin）==

            | 项目 | 内容 |
            | --- | --- |
            | 算法思想 | 公平地让各就绪进程轮流使用一个时间片的 CPU |
            | 算法规则 | 就绪队列 FIFO，分配一个时间片 q；用完即剥夺并排到队尾；阻塞/提前结束则立即让出 |
            | 用于作业调度还是进程调度 | 进程调度（分时系统） |
            | 抢占式 / 非抢占式 | 抢占（时间片到） |
            | 优缺点 | 优：公平、响应快、无饥饿；缺：时间片过大退化为 FCFS、过小则上下文切换开销大、平均周转未必好 |
            | 是否会导致饥饿 | 不会 |

          - ==优先级调度（Priority Scheduling）==

            | 项目 | 内容 |
            | --- | --- |
            | 算法思想 | 按紧迫程度，优先级高者先调度 |
            | 算法规则 | 给进程/作业设优先级，调度选最高者；支持静态/动态优先级 |
            | 用于作业调度还是进程调度 | 作业调度、进程调度均可 |
            | 抢占式 / 非抢占式 | 均可（抢占：运行中有更高优先级则立即抢占；非抢占：直到主动放弃） |
            | 优缺点 | 优：灵活、区分紧急程度、可用于实时；缺：低优先级可能长期得不到 CPU、有优先级反转问题 |
            | 是否会导致饥饿 | 会（低优先级可能饿死，可用老化 ageing 缓解） |

          - ==多级反馈队列（Multilevel Feedback Queue, MFQ）==

            | 项目 | 内容 |
            | --- | --- |
            | 算法思想 | 多队列分级、时间片递增，按进程行为动态调整所在队列 |
            | 算法规则 | 设 N 个优先级递减队列（时间片递增）；新进程入最高队列按 RR 运行；用完时间片未结束则降级入队尾；阻塞唤醒回原级；仅上级队列空才调度下级；**到达最后（最低）队列后不再降级，留在最低队列按 FCFS / 最大时间片轮转，时间片用完仍回到该队尾** |
            | 用于作业调度还是进程调度 | 进程调度 |
            | 抢占式 / 非抢占式 | 抢占（高优先级队列可抢占低队列） |
            | 优缺点 | 优：I/O 型(短、常阻塞)留高队列响应快、CPU 型(长)下沉得更多时间片，兼顾响应与吞吐；缺：实现复杂、队列数/时间片等参数需调优 |
            | 是否会导致饥饿 | 一般不会（极端情况可能） |
        - ==评价指标==（==设各作业提交时刻为 t_sub、完成时刻为 t_fin、实际运行时间为 t_run==）：
          - ==CPU 利用率==：==CPU 利用率 = CPU 忙碌时间 / 总经过时间==；==越高越好==
          - ==吞吐量==：==吞吐量 = 单位时间内完成的作业（进程）数 = 完成作业数 / 总经过时间==；==越高越好==
          - ==周转时间 T==：==周转时间 = 作业完成时刻 − 作业提交时刻 = t_fin − t_sub==；==也等于"等待时间 + 运行时间(+I/O时间)"==；==越小越好==
          - ==平均周转时间==：==平均周转时间 = (T₁+T₂+…+Tₙ) / n==（==各作业周转时间之和 / 作业数==）
          - ==带权周转时间 W==：==带权周转时间 = 周转时间 / 实际运行时间 = T / t_run==（==≥1，剔除运行时间长短影响，便于长短作业横向比较==）；==越小越好==
          - ==平均带权周转时间==：==平均带权周转时间 = (W₁+W₂+…+Wₙ) / n==；==Scheduler 优劣常用此衡量==
          - ==等待时间==：==等待时间 = 进程/作业 在就绪队列(及阻塞前)中等待被调度的时间==；==对作业常 = 周转时间 − 运行时间 − I/O 操作时间==；==越小越好==
          - ==响应时间==：==响应时间 = 从用户提交请求到系统首次产生响应（开始响应、并非完成）的时间==；==交互式系统关注==
        - ==不能进行进程调度/切换的情况==：==以下场景不可剥夺当前进程 CPU、不可切换==：
          - ==处理中断的过程中==：==中断处理需一气呵成，期间不能调度切换（否则现场错乱）==
          - ==进程在 OS 内核临界区中==：==内核临界区是 OS 保护自身数据结构（如就绪队列）的关键区，运行其间不可调度，否则破坏内核一致性==；==注意：进程在自己的"用户临界区"内是可以调度的，只有"内核临界区"才禁止调度==
          - ==需完全屏蔽中断的原子操作/原语执行中==：==如加锁、关中断、原语执行期间，调度会破坏原子性==
          - ==中断还未返回到用户态/刚陷入内核时==：==通常要等回到安全点（如即将返回用户态前）才允许调度切换==
          - ==准则==：=="不能调度"的前提是该操作不可打断且涉及内核共享数据；普通用户程序运行、时间片到、主动阻塞时均可正常调度==
      - ==进程通信==：
        - ==共享存储==：==在内存开辟一块共享区，多个进程映射后直接读写==；==低级方式（共享数据结构，如有限缓冲区）、高级方式（共享存储区，可存任意量）==；==需配同步互斥机制（不能边写边读）==
        - ==消息传递==：==进程间以"消息"为单位，通过 send/recv 交换，由 OS 内核中转，不共享内存==；==直接通信（指明收发方，如 send(P,msg)/recv(Q,msg)）、间接通信（经由"信箱 mailbox"中转，解耦收发双方）==
        - ==管道通信==：==连接读/写进程的一个共享文件（pipe 文件），采用"先进先出"==；==半双工（同一时刻单向）、容量有限、写满则写进程阻塞、读空则读进程阻塞==；==无名管道（父子/兄弟进程间，随进程消亡）、命名管道 FIFO（无亲缘关系进程也可，以文件名标识）==
        - ==其它方式==：==信号（Signal，异步事件通知，如 kill -9）、套接字 Socket（最常用于网络通信/跨主机进程通信）==；==以上只列进程通信主干，同步互斥另有专门小节==
      - ==进程同步与互斥==：
        - ==临界资源 / 临界区==：
          ==一次仅允许一个进程使用的资源==；==访问临界资源的代码段即临界区==，
          ==原则：空闲让进、忙则等待、有限等待、让权等待==
        - ==临界区的 4 个区==（==进程访问临界资源的完整代码结构==）：
          - ==① 进入区（Entry Section）==：==在进入临界区前，检查可否进入、并设置"正在访问"标志（申请资源/加锁），若不能则等待==；==实现"空闲让进、忙则等待"==
          - ==② 临界区（Critical Section）==：==真正访问共享临界资源的代码段，每次只允许一个进程执行==；==必须尽量短、不在其中执行 I/O 或长循环==
          - ==③ 退出区（Exit Section）==：==访问结束后，清除"正在访问"标志、释放资源（解锁/唤醒等待者）==；==将临界权交还给下一个等待者==
          - ==④ 剩余区（Remainder Section）==：==进程其余的、与临界资源无关的代码==；==在此可执行任意非临界操作，不影响互斥==
        - ==进程互斥的软件实现方法==（==纯用户态代码、不依赖硬件中断或指令==）：
          - ==① 单标志法（turn 轮转）==：==用 turn 指示"该谁进"，进程在退出区把 turn 让给对方==；==严格交替进入==；==缺点：必须轮流、若一方不用则另一方也进不去，违背"空闲让进"==
          - ==② 双标志先检查法==：==每个进程各有 flag[i]，进入前先检查对方 flag 是否为 false，再置自己 flag[i]=true==；==缺点：检查与置位不是原子操作，两进程可能同时通过检查、同时进入，违背"忙则等待"==
          - ==③ 双标志后检查法==：==先置自己 flag[i]=true、再检查对方 flag==；==缺点：可能出现双方都发现对方未进、都置位后互相等待，谁都进不去，违背"有限等待"（会"饥饿"）==
          - ==④ Peterson 算法==：==结合前两者——置 flag[i]=true 同时把 turn 设为 j，循环等待直到 (flag[j]==false 或 turn==i)==；==正确实现前三个原则（空闲让进、忙则等待、有限等待），但仍为忙等（自旋），**未实现"让权等待"**==
        - ==进程互斥的硬件实现方法==（==借助原子硬件机制，比纯软件更可靠==）：
          - ==① 中断屏蔽（关 / 开中断）==：==进入临界区前"关中断"、退出时"开中断"，期间不会被调度切换==；==只适用于单 CPU（多核下其他核仍可进入）、临界区须极短==；==权限高、一般仅 OS 内核使用==
          - ==② TestAndSet / TSL 指令（测试并置位）==：==一条原子指令"读出锁原值并置 1"，循环测试直到读到 0 才进入==；==原子性由硬件保证，支持多临界区；缺点是忙等（自旋）==
          - ==③ Swap / XCHG 指令（交换）==：==原子交换两变量（如 key 与 lock），循环直到 key=0 才进入==；==与 TSL 本质相同，也是忙等==
          - ==④ 硬件指令的局限==：==以上均"忙等"，进程占用 CPU 自旋、浪费；且不支持"让权等待"（不能阻塞挂起）==；==真正让权等待仍需信号量 / 管程==
        - ==信号量 PV==：
          ==P(S) 申请资源（S--，<0 则阻塞）、V(S) 释放资源（S++，≤0 则唤醒）==；
          ==实现互斥（初值1）与同步（初值0，前V后P）==
          - ==整型信号量（Integer Semaphore）==：
            - ==用一个整数 S 表示资源数，仅能通过原子 P/V 操作访问==；
            - ==P 操作：`while(S<=0); S--;` 即"自旋检查、不为正就一直循环"；V 操作：`S++`==；
            - ==缺点：P 操作中是"忙等"（自旋），未实现"让权等待"，进程占着 CPU 空转等待==；
            - ==优点：实现简单、原子性由关中断 / 原子指令保证==
          - ==记录型信号量（Record / Struct Semaphore）==：
            - ==用结构 `struct{ int value; PCB* queue; }` 表示：value 为资源数，queue 为等待该信号的进程阻塞队列==；
            - ==P 操作：`value--; if(value<0){ 把本进程加入 queue 并阻塞（block）}`==（==value<0 的绝对值 = 等待进程数==）；
            - ==V 操作：`value++; if(value<=0){ 从 queue 唤醒一个进程（wakeup）}`==；
            - ==关键：P 中 value<0 时进程**主动阻塞挂起、让出 CPU**，实现"让权等待"，不再忙等==；
            - ==整型信号量是记录型"去掉阻塞队列、改为自旋"的退化形式==
          - ==① 用信号量实现进程互斥==：
            - ==设互斥信号量 `mutex=1`（表示临界资源可用一次）==；
            - ==进入区 `P(mutex)`、退出区 `V(mutex)`==；
            - ==P/V 必须成对、且 P 在前 V 在后，临界区夹在中间==；
            - ==若有多类临界资源则各设一个 mutex，避免死锁==
          - ==② 用信号量实现进程同步==：
            - ==设同步信号量初值 `S=0`，表达"某事件未发生"==；
            - ==规则：**前 V 后 P**
            - "事件源"在动作完成后 `V(S)` 发信号，
            - "等待方"在需要该事件时 `P(S)` 阻塞等待==；
            - ==例：缓冲区，生产者生产后置 `V(full)`、消费者取前 `P(full)`；
            - 消费者消费后置 `V(empty)`、生产者生产前 `P(empty)`==
          - ==③ 用信号量实现进程的前驱关系==：
            - ==前驱关系（前驱图）表示"进程 A 完成后 B 才能开始"==；
            - ==为每个前驱边设一个信号量 `初值=0`，在**前驱节点**执行完处 `V(边)`，在**后继节点**开始处 `P(边)`==；
            - ==例：S1→S2、S1→S3，则 S2/S3 开头各 `P(a)/P(b)`，S1 结尾 `V(a); V(b)`；
            - ==多前驱需全部 P 到齐（AND 同步）才算就绪==
        - ==经典同步问题==：睡眠理发师（==均用信号量实现==）
          - ==生产者-消费者问题（Producer-Consumer）==：
            - ==一组生产者向有限缓冲区（n 个槽）放产品，一组消费者取产品；需同时保证"互斥访问缓冲区"与"空/满时正确等待"==
            - ==信号量设置==：`mutex=1`（互斥访问缓冲区）、`empty=n`（空槽数，初值=缓冲区大小）、`full=0`（已满产品数，初值=0）
            - ==生产者伪代码==：`P(empty); P(mutex); 向缓冲区放入产品; V(mutex); V(full);`（==先 P(empty) 再 P(mutex)，顺序不能反，否则可能死锁==）
            - ==消费者伪代码==：`P(full); P(mutex); 从缓冲区取走产品; V(mutex); V(empty);`
            - ==关键考点==：==`mutex` 与 `empty/full` 二者缺一不可——`mutex` 管"缓冲区互斥"、`empty/full` 管"同步（满则生产者等、空则消费者等）"==；
              ==P 操作顺序必须先同步信号量后互斥信号量，否则两进程可形成死锁==；
              ==若缓冲区为 1（n=1）则 `mutex` 可省（由 `empty/full` 已隐含互斥）==；==多生产者/多消费者时 `in`/`out` 指针及缓冲区操作必须置于 `mutex` 临界区内==
            - ==多生产者-多消费者 小结==
              （==一组以上生产者、一组以上消费者并发==）：
              - ==与"单生产者-单消费者"的区别==：
                ==单对单时缓冲区存取天然成对、无需额外互斥也可（n=1 更明显）；
                多对多时多个生产者可能同时写、多个消费者同时读，==**`mutex` 不可省略**，否则会覆盖/漏读同一槽位==
              - ==`in` / `out` 指针必须受 `mutex` 保护==：==多个生产者竞争 `in`、多个消费者竞争 `out`，自增与读缓冲区都要放在临界区内，否则指针错乱、产品丢失或重复消费==
              - ==`empty` / `full` 是"计数信号量"、天然支持多者==：==不区分是哪个进程 P/V，只计空/满槽数，因此多生产者多消费者共用同一组 `empty/full/mutex` 即可，不需为每个进程单独设信号量==
              - ==`V` 操作可随意、但 `P` 顺序仍"先同步后互斥"==：==因多进程并发，`P(empty)` 在前可避免"都占着 mutex 却无空槽"的死锁；`V` 谁先谁后无影响==
              - ==缓冲容量 n 决定并发上限==：==n 越大可并行堆积的产品越多、吞吐越高，但占用内存越多；n=1 退化为"交替 handshake"模型==
              - ==① 多个生产者（同质、并发）==：
                ==多个**同种**生产者进程，都向同一缓冲区放**无差别**产品，消费者不挑类型==；
                ==信号量仍为 `mutex=1`、`empty=n`、`full=0` 各一个，所有生产者/消费者共用==；
                ==关键是 `in/out` 指针与缓冲区读写都在 `mutex` 临界区内，避免覆盖与重复消费==；==这是"数量上的并发"==
              - ==② 多类生产者（异质、专向）==
                （==经典题：父亲放苹果、母亲放橘子，儿子只吃橘子、女儿只吃苹果，盘子容量=1==）：
                ==生产者/消费者**类型不同、产品有类型区分**，消费者只消费特定类型==；
                ==信号量按类型拆分：`mutex=1`（盘子互斥）、`apple=0`、`orange=0`，`empty` 由 `mutex` 隐含（n=1 时无需单独 empty/full）==；
                ==父亲：`P(mutex); 放苹果; V(apple)`；母亲：`P(mutex); 放橘子; V(orange)`；
                女儿：`P(apple); 吃苹果; V(mutex)`；儿子：`P(orange); 吃橘子; V(mutex)`==；
                ==要点：即使 n=1 仍需 `mutex`（父亲母亲共享盘子需互斥写）；
                同步信号量要**按产品类型分别设置**，消费者 `P` 的是自己那类产品的信号量==；==这是"类型上的区分"，比"多个同质"更复杂==
          - ==吸烟者问题（Cigarette Smokers）==：
            - ==一个供应者（agent）不断在桌上放**两种**材料，
              三种材料为烟草、纸、胶水；三个吸烟者各**固定拥有一种**材料（吸烟者1有烟草、吸烟者2有纸、吸烟者3有胶水），
              ==每人都无限拥有自己那一种材料（取之不尽），故"能否吸烟"只取决于桌上是否出现另外两种材料==，只有拿到桌上另两种才能卷好烟吸==；
              ==桌上同时最多放一组材料，某吸烟者吸完后供应者才放下一组==
            - ==信号量设置==：`offer1=offer2=offer3=0`（分别对应"拿到烟草/纸/胶水即可开始"的吸烟者，初值0），`finish=0`（吸烟者吸完通知供应者再放，保证桌上只有一组）
            - ==供应者伪代码==：`P(finish); 随机选两种材料放上桌; 若缺烟草→V(offer1); 若缺纸→V(offer2); 若缺胶水→V(offer3);`（==每组材料恰好唤醒一个缺第三种材料的吸烟者==）
            - ==吸烟者 i 伪代码（以有烟草的吸烟者1为例）==：`P(offer1); 取桌上纸与胶水; V(finish); 卷烟、吸烟;`（==吸烟者2对应 `P(offer2)`、吸烟者3对应 `P(offer3)`==）
            - ==关键考点==：==本质是"多类专向"模型（与上一条父亲/母亲/儿子/女儿同构）——`offer1/2/3` 就是按**类型拆分**的同步信号量，
              每个吸烟者只 `P` 自己那类==；==`finish` 充当"桌上只能有一组材料"的互斥/同步闸门，防止供应者连续放而吸烟者来不及取==；
              ==无需另设 `mutex`：因桌上同一时刻只有一组、且只有一个吸烟者会被唤醒去取，不存在并发写冲突==；
              ==考点常问"去掉 `finish` 会怎样"——会允许多组材料堆积、吸烟者可能取到不匹配的两种，逻辑错乱==
            - ==小结==：
              ==吸烟者问题 = 生产者-消费者"多类专向"版的变体：
              供应者是特殊生产者（一次给两种）、吸烟者是特殊消费者（只认自己缺的那种）；
              掌握 `offer_i` + `finish` 模板即可==
          - ==读者-写者问题（Readers-Writers）==：
            - ==多个进程共享一个文件/数据；**读者**只读取、**写者**会修改；
              规则：==读读可并发（多个读者同时读）、读写互斥、写写互斥==
              （==核心：读者不阻塞读者，但任何写者必须与所有读者及其他写者互斥==）
            - ==信号量设置==：`rw=1`（读写/写写互斥的"写锁"，初值1）、`mutex=1`（保护读者计数 `count` 的互斥，初值1）；`count=0`（当前正在读的读者数，初值0）
            - ==读者伪代码==：`P(mutex); if(count==0) P(rw); count++; V(mutex); 读取; P(mutex); count--; if(count==0) V(rw); V(mutex);`
              （==第一个读者"加写锁"、最后一个读者"解写锁"，中间读者只增减计数==）
            - ==写者伪代码==：`P(rw); 写入; V(rw);`（==写者简单：拿 rw 锁即可，天然与读者、其他写者互斥==）
            - ==关键考点==：==`mutex` 只保护 `count` 变量（避免多读者同时改计数竞态），`rw` 才是真正的"读写互斥锁"==；
              ==第一个读者 `P(rw)` 一旦成功，后续读者无需再 P(rw) 即可并发读——这就是"读读共享"的实现关键==；
              ==注意：经典写法**写者可能饥饿**——只要不断有读者到达，写者就一直拿不到 rw，长期饿死==
            - ==写者优先（升级版）==：
              ==为解决写者饥饿，引入 `w=1`（写者排队锁）与 `r=1`（读者等待锁）==；
              ==写者 `P(w); P(rw); 写入; V(rw); V(w)`；
              读者 `P(w); P(r); if(count==0)P(rw); count++; V(r); V(w); 读取; P(r); count--; if(count==0)V(rw); V(r)`==；
              ==`w` 让写者"插队"优先于后续读者，
              `r` 保证同一时刻只有一类读者在判定首读者，避免读者间重复 P(rw)==；
              ==另有"读写公平"版：所有进程先 `P(queue)` 排队，谁先到谁先执行，避免任一方饥饿==
            - ==小结==：==读者-写者 = "读读并发、读写/写写互斥"的典型，与生产者-消费者最大区别是**读者之间不互斥、可共享**；
              模板是 `count` + `mutex` + `rw`，写者饥饿则升级为"写者优先"或"公平队列"==
          - ==哲学家进餐问题（Dining Philosophers）==：
            - ==5 个哲学家围圆桌，每人左右各一支筷子（共 5 支），
              ==想吃饭必须先同时拿起左右两支筷子；拿到两支才能吃，吃完放回两支==；
              ==难点：若每人都先拿左筷再拿右筷，5 人同时拿左筷后都在等右筷 → 死锁==
            - ==信号量设置==：`chopstick[0..4]=1`（每支筷子一支信号量，初值1，表示"可用"）；`mutex=1`（可选的"拿筷互斥"，用于破坏"同时拿"的环路）
            - ==错误写法（会死锁）==：`P(chopstick[i]); P(chopstick[(i+1)%5]); 吃; V(chopstick[(i+1)%5]); V(chopstick[i]);`（==5 人同时各拿左筷，全部阻塞等右筷 → 循环等待死锁==）
            - ==解法① 互斥拿筷（最多 4 人同时拿）==：==引入 `mutex`，拿两支筷子前先 `P(mutex)`、拿完 `V(mutex)`，使"拿左右筷"成为原子整体==；==简单但并发度下降（一次只有一人能拿筷）==；==或更优：限制**同时最多 4 人**进餐（信号量 `room=4`），必有一人能拿到两支，破坏死锁必要条件==
            - ==解法② 奇数偶数错位==：==奇数号哲学家先拿左后拿右、偶数号先拿右后拿左==；==打破"所有人同方向"的环路，避免循环等待==；==无需额外 mutex，并发度较高==
            - ==解法③ 一次拿两支（AND 信号量 / Swait）==：==用 `Swait(chopstick[i], chopstick[(i+1)%5])` 原子地同时申请两支，不全则都不拿==；==最直观，从根本上消除"持一候一"的死锁可能==
            - ==关键考点==：
              ==本质是"多进程循环等待共享资源（筷子）"的典型死锁场景，
              考点是**如何破坏死锁四必要条件之一**（最常用：
              ①限制并发数 4<5 破坏"请求并保持"环路、
              ②奇偶错位破坏循环等待、
              ③AND 信号量原子申请）==；
              ==题目常问"上述哪种会死锁、哪种并发度最高"——错误写法死锁、AND 信号量最安全、奇偶错位并发度最高==
        - ==管程（Monitor）==：
          - ==把**共享变量**和对其的**操作（过程）**封装成一个抽象数据类型，==由**编译器**保证同一时刻只有一个进程能进入管程、即自动实现互斥==；==是比信号量更高级的同步工具，避免程序员手动 P/V 出错==
          - ==组成==：==① 局部共享变量（管程内私有，外部不能直接访问）；② 对共享变量操作的过程（procedure/方法）；③ 初始化代码；④ **条件变量 condition**（用于进程在管程内"等某事发生"）==
          - ==条件变量与操作==：==条件变量 `condition x`，只能做 `x.wait()` 与 `x.signal()`==；==`x.wait()`：调用进程**释放管程、挂起**到 x 的等待队列（实现"让权等待"）；`x.signal()`：唤醒 x 队列上一个等待进程==；==注意：条件变量**没有值、不计数**，与信号量不同——signal 时若无等待者则"丢失"（不像 V 操作会累加）==
          - ==signal 的两种语义==：==① Hansen 语义（管程内 signal 后立即让出管程，被唤醒者马上执行）；② Hoare 语义（signal 后调用者立即挂起、被唤醒者优先执行，结束后调用者再继续）；==教材常用 Hansen 式（signal 在过程末尾）==；==若担心"丢失 wakeup"，常用 `x.signal()` 改为 `if empty then ...` 或改用"广播" `x.broadcast()`==
          - ==管程 vs 信号量==：==信号量需程序员自己配平 P/V、易漏写导致死锁或忙等；管程由编译器保证互斥、只暴露 wait/signal，==**不易出错、可读性高**==；==代价：依赖语言/编译器支持（如 Java `synchronized`、`ReentrantLock` + `Condition`，Go `sync` 等），底层本质仍可能用信号量/锁实现==
          - ==用管程改写生产者-消费者（示例）==：==管程内维护 `count` 与条件 `notFull`、`notEmpty`==；==生产者：`if(count==N) notFull.wait(); 放入; count++; notEmpty.signal();`==；==消费者：`if(count==0) notEmpty.wait(); 取走; count--; notFull.signal();`==；==进入/退出管程的互斥由编译器自动加锁，无需手写 mutex==
      - ==死锁==：
        - ==四个必要条件==
          (==死锁产生的充分必要条件，**四者必须同时成立**才会出现死锁==)
          - ==① 互斥条件（Mutual Exclusion）==
            - ==资源**只能被一个进程独占使用**，其他进程想用时必须等待==；
            - ==例==：打印机、临界区、信号量保护的资源；
            - ==典型破坏法==：若资源可共享（如只读文件），则不会因此死锁
          - ==② 不可剥夺条件（No Preemption）==
            - ==进程**已获得的资源不能被强制夺走**，只能由它自己主动释放==；
            - ==例==：常驻内存的不可换出资源、或进程持有期间不愿放弃的锁，都属此类
            - ==典型破坏法==：若 OS 能强行剥夺（如优先级高者抢低者资源），此条件即被破==；
          - ==③ 请求并保持 / 持有等待（Hold and Wait）==
            - ==进程**已持有至少一个资源、同时又去申请新的资源**，而新资源被占、自己又**不释放已持有的**，于是边等边占、越积越多==；
            - ==例==：哲学家先拿了左筷、再申请右筷时阻塞，但左筷不放
            - ==典型破坏法==：一次性申请全部所需资源、或申请新资源前先释放旧资源
          - ==④ 循环等待条件（Circular Wait）==：
            - ==存在一条**进程—资源的环形等待链**：P1 等 P2 占的资源、P2 等 P3 占的……Pn 又等 P1 占的，形成闭环==；
            - ==例==：5 哲学家各拿左筷等右筷，构成环形
            - ==典型破坏法==：给所有资源**统一编号、按递增顺序申请**，使不可能出现"反向"等待，从而打破环
        - ==预防==：==破坏四条件之一==（如一次性申请全部资源破坏"请求保持"、按顺序申请破坏"循环等待"）
        - ==避免==：==不预先破坏条件，而是**在资源分配前判断"分配后是否仍处于安全状态"，安全才分、否则让进程等待**==；
          典型算法是银行家算法（Banker's Algorithm），需事先知道每个进程的最大资源需求
          - ==核心数据结构（设 n 个进程、m 类资源）==：
            - ==`Max[i][j]`==：==进程 i 对资源 j 的**最大需求**==
            - ==`Allocation[i][j]`==：==进程 i **已分配**到的资源 j 数量==
            - ==`Need[i][j] = Max[i][j] − Allocation[i][j]`==：==进程 i **还需**的资源 j 数量（即"尚缺多少"）==
            - ==`Available[j]`==：==系统**当前可用**的资源 j 数量（未分配出去的）==
          - ==安全性算法（判断当前是否安全）==：
            - ① 令 `Work = Available`、设所有进程 `Finish=false`；
            - ② 找一满足 `Need[i] ≤ Work` 且 `Finish[i]=false` 的进程 i；
            - ③ 若找到，则假定它运行完释放资源：`Work = Work + Allocation[i]`、`Finish[i]=true`，回到②；
            - ④ 若找不到但仍有 `Finish=false`，则**不安全**；若全部 `Finish=true`，则找到一条**安全序列**，系统安全
          - ==资源请求算法（进程 i 请求 `Request[i]`）==：
            - ① 若 `Request[i] > Need[i]`，报错（超出最大需求，拒绝）；
            - ② 若 `Request[i] > Available`，进程 i **阻塞等待**（资源不足）；
            - ③ 否则**试探分配**：`Available -= Request[i]`、`Allocation[i] += Request[i]`、`Need[i] -= Request[i]`；
            - ④ 对试探后的状态跑**安全性算法**，安全则真正分配、否则**撤销试探**（回滚），让 i 等待
          - ==关键考点==：==银行家算法的前提是"已知各进程最大需求 Max"，且进程数/资源数相对固定==；
            ==它**避免死锁但不预防**——通过永不进入不安全状态来绕开死锁，而非破坏四条件==；
            ==代价：需预知最大需求（不现实）、计算开销大、资源利用率偏低（偏保守）==；
            ==考点常考"给定 Allocation/Max/Available 判断安全性 / 某请求能否批准"的手算题==
        - ==检测与解除==：
          ==允许死锁发生，但**定期进行死锁检测**，发现后**主动解除**==；
          ==适用于"无法预知最大需求、用预防/避免代价太高"的场景（如通用 OS）==
          - ==检测 — 资源分配图（Resource-Allocation Graph, RAG）==：
            ==图中有两类顶点：进程结点 P、资源结点 R；
            ==两类边：==**分配边** `R → P`（资源已分给该进程）、**请求边** `P → R`（进程正申请该资源）==；
            ==若图中存在**环**且涉及的资源结点**每类只有 1 个实例**，则环 ⇒ 死锁（有环必死锁）==；
            ==若资源有**多实例**，有环**未必**死锁（环只是必要非充分），需用算法进一步判断==

            <svg xmlns="http://www.w3.org/2000/svg" width="640" height="360" viewBox="0 0 640 360">
              <rect width="640" height="360" fill="#ffffff"/>
              <defs>
                <marker id="ra" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#2b6cb0"/></marker>
                <marker id="rr" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#dd6b20"/></marker>
              </defs>
              <!-- 标题 -->
              <text x="20" y="34" font-family="sans-serif" font-size="17" font-weight="bold" fill="#333">资源分配图 RAG（单实例 → 有环即死锁）</text>
              <!-- 进程结点（圆角矩形，蓝色） -->
              <rect x="90" y="150" width="90" height="50" rx="12" fill="#eef3fb" stroke="#2b6cb0" stroke-width="2.5"/>
              <text x="135" y="181" font-family="sans-serif" font-size="16" font-weight="bold" fill="#2b6cb0" text-anchor="middle">P1</text>
              <rect x="270" y="150" width="90" height="50" rx="12" fill="#eef3fb" stroke="#2b6cb0" stroke-width="2.5"/>
              <text x="315" y="181" font-family="sans-serif" font-size="16" font-weight="bold" fill="#2b6cb0" text-anchor="middle">P2</text>
              <rect x="450" y="150" width="90" height="50" rx="12" fill="#eef3fb" stroke="#2b6cb0" stroke-width="2.5"/>
              <text x="495" y="181" font-family="sans-serif" font-size="16" font-weight="bold" fill="#2b6cb0" text-anchor="middle">P3</text>
              <!-- 资源结点（正方形，橙色；方框内标注实例个数） -->
              <rect x="180" y="60" width="46" height="46" fill="#fffaf0" stroke="#dd6b20" stroke-width="2.5"/>
              <text x="203" y="83" font-family="sans-serif" font-size="14" font-weight="bold" fill="#dd6b20" text-anchor="middle">R1</text>
              <text x="203" y="99" font-family="sans-serif" font-size="10" fill="#dd6b20" text-anchor="middle">×1</text>
              <rect x="360" y="60" width="46" height="46" fill="#fffaf0" stroke="#dd6b20" stroke-width="2.5"/>
              <text x="383" y="83" font-family="sans-serif" font-size="14" font-weight="bold" fill="#dd6b20" text-anchor="middle">R2</text>
              <text x="383" y="99" font-family="sans-serif" font-size="10" fill="#dd6b20" text-anchor="middle">×1</text>
              <rect x="540" y="60" width="46" height="46" fill="#fffaf0" stroke="#dd6b20" stroke-width="2.5"/>
              <text x="563" y="83" font-family="sans-serif" font-size="14" font-weight="bold" fill="#dd6b20" text-anchor="middle">R3</text>
              <text x="563" y="99" font-family="sans-serif" font-size="10" fill="#dd6b20" text-anchor="middle">×1</text>
              <!-- 分配边 R -> P （蓝，实线） -->
              <line x1="203" y1="106" x2="135" y2="150" stroke="#2b6cb0" stroke-width="2.5" marker-end="url(#ra)"/>
              <line x1="383" y1="106" x2="315" y2="150" stroke="#2b6cb0" stroke-width="2.5" marker-end="url(#ra)"/>
              <line x1="563" y1="106" x2="495" y2="150" stroke="#2b6cb0" stroke-width="2.5" marker-end="url(#ra)"/>
              <!-- 请求边 P -> R （橙，虚线，构成环） -->
              <line x1="180" y1="175" x2="383" y2="106" stroke="#dd6b20" stroke-width="2.5" stroke-dasharray="6,4" marker-end="url(#rr)"/>
              <line x1="360" y1="175" x2="563" y2="106" stroke="#dd6b20" stroke-width="2.5" stroke-dasharray="6,4" marker-end="url(#rr)"/>
              <line x1="540" y1="175" x2="203" y2="106" stroke="#dd6b20" stroke-width="2.5" stroke-dasharray="6,4" marker-end="url(#rr)"/>
              <!-- 环标注 -->
              <text x="320" y="320" font-family="sans-serif" font-size="13" text-anchor="middle" fill="#c53030">环：P1→R2→P2→R3→P3→R1→P1 ⇒ 三进程死锁</text>
              <!-- 图例 -->
              <line x1="30" y1="335" x2="70" y2="335" stroke="#2b6cb0" stroke-width="2.5"/>
              <text x="78" y="340" font-family="sans-serif" font-size="12" fill="#555">分配边 R→P</text>
              <line x1="200" y1="335" x2="240" y2="335" stroke="#dd6b20" stroke-width="2.5" stroke-dasharray="6,4"/>
              <text x="248" y="340" font-family="sans-serif" font-size="12" fill="#555">请求边 P→R（虚线）</text>
              <text x="360" y="340" font-family="sans-serif" font-size="12" fill="#555">框内 ×N = 该类资源实例数；多实例时画 N 个点</text>
            </svg>
          - ==检测 — 死锁检测算法（多实例，类银行家逆向）==：
            - ① `Work = Available`，`Finish[i]=true` 若进程 i 的 `Allocation=0`（已无资源，不可能参与死锁）；
            - ② 找一 `Request[i] ≤ Work` 且 `Finish[i]=false` 的进程 i，令 `Work += Allocation[i]`、`Finish[i]=true`，重复；
            - ③ 若仍有 `Finish=false` 的进程，则**这些进程处于死锁**（它们互相等待、谁也跑不完）；
            - ==本质：能向前推进的先让它结束释放资源，剩下的就是"谁都动不了"的死锁集合==
          - ==解除 — 方法==：==检测到死锁后，从死锁进程中"打破环"==：
            - ==① 终止进程（Process Termination）==：
              - ==直接 kill 死锁中的一个或多个进程、释放其资源==；
              - ==策略：终止全部死锁进程（简单但损失大），或**逐个终止**直到死锁解除（每次终止后重新检测，损失较小但耗时）==；
              - ==优先挑"代价小"的：已运行时间短、剩余工作量少、优先级低、未写盘/易回滚的进程==
            - ==② 资源剥夺（Resource Preemption）==：
              - ==强行从死锁进程**夺走**部分资源、分配给其他死锁进程以打破环==；
              - ==需处理：被剥夺进程要**回滚**到安全点重来、避免饿死（同一进程反复被剥夺）==
          - ==关键考点==：
            - "检测 + 解除" vs "预防/避免"：
            - 前者允许死锁、开销在检测与恢复，后者从不进入死锁但资源利用率低；
            - ==检测频率权衡——太频繁浪费 CPU、太稀疏则死锁持续久==；
            - ==选择题常考：单实例资源 → 看 RAG 有无环即判死锁；多实例 → 必须用检测算法、有环不一定死锁==
      - ==线程==：
        ==CPU 调度的基本单位、同进程内线程共享地址空间与资源==；
        ==进程是资源分配基本单位、线程是调度基本单位==；
        ==线程比进程切换开销小（同进程内线程切换不切地址空间）==；
        ==线程也有就绪/阻塞/运行等状态==；==TCB（线程控制块）记录线程状态、寄存器、栈指针等==
        - ==线程的实现方式==：
          - ==用户级线程 ULT==：
            ==由用户态线程库（如早期 POSIX 线程库）在用户空间管理，OS 不可见==；
            ==优点：切换快（不需陷入内核）、可定制调度==；
            ==缺点：一个线程阻塞则整个进程被阻塞（内核只看到进程）、无法利用多核并行==
          - ==内核级线程 KLT==：
            ==由 OS 内核直接管理、调度，线程是内核可调度实体==；
            ==优点：一个线程阻塞不影响同进程其他线程、可多核并行==；
            ==缺点：切换需陷入内核、开销较大==
          - ==组合方式==：==多路复用——多个用户级线程映射到少量内核级线程上==（==兼顾效率与并发，现代系统常用==）
        - ==多线程模型==
          (==用户级线程 ULT 与内核级线程 KLT 的映射关系==)
          - ==多对一模型==：==多个 ULT 映射到 1 个 KLT==；
            ==并发度低、一线程阻塞全阻塞，但切换快==（==即纯用户级线程，已少用==）
          - ==一对一模型==：==每个 ULT 对应 1 个 KLT==；
            ==并发好、可多核并行==，==但线程数受内核限制、开销大==（==Windows、Linux 默认采用==）
          - ==多对多模型==：==N 个 ULT 映射到 M 个 KLT（N≥M）==；
            ==兼顾并发与开销、可多核并行、且单线程阻塞不致全阻塞==（==Solaris 等采用==）
            ==线程实现方式对比==：
            | 实现方式 | 管理者 | OS 是否可见 | 切换开销 | 能否多核并行 | 一线程阻塞的影响 | 典型 |
            | --- | --- | --- | --- | --- | --- | --- |
            | 用户级线程 ULT | 用户态线程库 | 否（只看到进程） | 小（不陷入内核） | 否 | 整进程被阻塞 | 早期线程库 |
            | 内核级线程 KLT | OS 内核 | 是（调度实体） | 大（系统调用） | 是 | 不影响同进程其他线程 | Windows / Linux |
            | 组合方式 | 用户库 + 内核 | 部分 | 中 | 是 | 视映射而定 | 现代系统 |
            ==多线程模型对比==：
            | 模型 | 映射关系 | 特点 | 代表系统 |
            | --- | --- | --- | --- |
            | 多对一 | N 个 ULT → 1 个 KLT | 切换快、并发低、一线程阻塞全阻塞 | 纯 ULT（已少用） |
            | 一对一 | 1 个 ULT → 1 个 KLT | 可并行、开销大、线程数受内核限制 | Windows / Linux |
            | 多对多 | N 个 ULT → M 个 KLT（N≥M） | 兼顾并发与开销、单线程阻塞不致全阻塞 | Solaris 等 |
    - 内存管理
      - ==基础知识 小结==：
        - ==逻辑地址 vs 物理地址==：
          - ==逻辑地址（Logical Address / 虚地址）==：
            ==程序编译/链接后生成、CPU 执行指令所使用的地址==，
            ==是"相对于 0 起始"的进程内部地址，由"段号/页号 + 段内/页内偏移"组成==；
            ==每个进程都有自己独立的逻辑地址空间，进程彼此互不可见、互不干扰==；
            ==用户/程序员看到的地址都是逻辑地址==
          - ==物理地址（Physical Address / 实地址）==：
            ==真正加载到内存芯片上的、由地址总线寻址的实际地址==，
            ==是内存条中具体存储单元的编号==；
            ==只有 OS / 硬件（MMU）能看到，进程无法直接使用==；
            ==所有进程的物理地址空间共享同一根内存总线、必须互不重叠（靠地址变换隔离）==
          - ==二者关系==：
            ==逻辑地址经"地址变换机构（MMU）"映射到物理地址后才访存==；
            ==运行时同一逻辑地址在不同进程、甚至同一进程不同时刻，可对应不同物理地址（由页表/段表决定）==；
            ==没有地址变换时（如早期无 OS 的裸机），逻辑地址直接等于物理地址==
        - ==地址转换（Address Translation / 重定位）==：
          ==把逻辑地址翻译成物理地址的过程，也称"重定位"==；
          ==目的是让进程用统一的 0 基逻辑地址编程，而实际装在内存任意位置==
          - ==静态重定位（装入时重定位）==：
            ==程序装入内存时一次性把逻辑地址改成物理地址==；
            ==优点：运行时无需硬件支持、地址已固定；
            缺点：装入后不能移动（不能内存紧凑）、不能换出、必须连续装入==
          - ==动态重定位（运行时重定位）==：
            ==地址变换推迟到**指令执行时**由硬件（MMU + 重定位寄存器/页表）实时完成==；
            ==逻辑地址 + 基址寄存器 = 物理地址（连续分配情形），或 查页/段表得页框/基址（非连续分配）==；
            ==优点：程序可装入内存任意位置、可移动/换出/共享、支持虚拟存储；
            缺点：需 MMU 硬件支持==；==现代 OS 一律采用动态重定位==
        - ==三种装入方式（程序进入内存的方式）==：
          - ==① 绝对装入（Absolute Loading）==：
            ==编译/链接时**直接生成最终物理地址**，装入时原样放到该物理位置==；
            ==要求程序已知且固定占用某内存区==；
            ==优点：装入最简单、无需重定位；
            缺点：只能装在指定位置、多道程序下无法共存、程序不能移动==；
            ==仅适用于早期单道、无 OS 的裸机系统==
          - ==② 可重定位装入（静态重定位装入）==：
            ==编译生成 0 基逻辑地址，
            ==装入内存时由装入程序一次性把逻辑地址"加上起始物理地址"改造成物理地址==（即"装入时重定位"）==；
            ==优点：程序可装入内存任意空闲区；
            缺点：装入后地址已固定、不能移动/紧凑/换出、必须连续装入==；==对应上一节"静态重定位"==
          - ==③ 动态运行时装入（动态重定位装入）==：
            ==装入时**不改地址**，保持逻辑地址，指令真正执行时才由 MMU 实时变换为物理地址==；
            ==程序可装内存任意位置、可在运行中被移动/换出/换入、支持共享与虚拟存储==；
            ==缺点：必须硬件 MMU 支持、实现较复杂==；==对应上一节"动态重定位"，**现代多道程序 OS 一律采用**==
        - ==三种链接方式
          （目标模块拼成完整装入模块的方式）==：
          - ==① 静态链接（Static Linking）==：
            ==在**程序运行前**，由链接程序把多个目标模块和库函数**一次性**拼装成一个完整的、不可再分的装入模块（逻辑地址已统一编排）==；
            ==之后不再拆开==；
            ==优点：运行时无需再链接、加载简单；
            缺点：模块更新须重新链接、装入模块体积大、多个程序共用同一库会重复占用内存==
          - ==② 装入时动态链接（Load-time Dynamic Linking）==：
            ==各目标模块**分别保存、未预先链接**；在程序装入内存时，由装入程序边装入边把需要的模块/库**即时链接**进来==；
            ==优点：比静态链接灵活、可只链接装入用到的部分；缺点：仍须在装入阶段完成全部链接、装入较慢、不能运行时按需加载==
          - ==③ 运行时动态链接（Run-time Dynamic Linking）==：
            ==模块/库**在装入时也不链接**，直到程序**执行到**某外部模块调用点、发现尚未链接时，才由 OS 当场链接并调入==；
            ==优点：不用的模块永不加载、节省内存与装入时间、便于共享同一动态库（如 .dll / .so）、易于更新==；
            ==缺点：首次调用有链接开销、实现复杂、需运行时链接器支持==；==现代 OS 多采用（共享库/动态库即此机制）==
      - ==内存保护（Memory Protection）==：
        - ==保证**各进程只能访问自己的内存空间**、不能越界改写 OS 或其他进程，是内存管理的基本安全职能==；
          ==常配合地址变换（MMU）在"逻辑地址→物理地址"途中一并检查==
        - ==① 上、下限寄存器（界限寄存器）==：
          ==为每个进程设置一对寄存器：下限地址、上限地址==；
          ==MMU 每次访存时比较物理地址是否落在 [下限, 上限] 区间内，越界则触发保护中断（如 SIGSEGV）==；
          ==主要用于**连续分配**内存（进程占一段连续区），简单高效==；
          ==缺点：仅适合连续区、进程移动后须更新上下限==
        - ==② 基址 + 限长寄存器（重定位 + 界限）==：
          ==基址寄存器存进程内存区起始物理地址、限长寄存器存该区长度==；
          ==物理地址 = 逻辑地址 + 基址；同时检查 逻辑地址 < 限长，越界即报错==；
          ==进程移动只需改基址/限长，比上下限更灵活==；
          ==仍是连续分配下的常用硬件保护手段==；
          ==（逻辑地址本身不超限，则换算出的物理地址必在进程区内）==
        - ==③ 基于页表/段表的访问权限保护==：
          ==非连续分配（分页/分段）下，保护信息放在**页表项 / 段表项**中==；
          ==页表项含 R/W/X（读/写/执行）权限位、段表项含 基址+限长+权限==；
          ==每次访问检查：是否越界（段内偏移 > 限长）、是否越权（如向只读页写、执行不可执行页）==；
          ==缺页/越权时由 MMU 抛出异常交 OS 处理==；
          ==这是分页/分段/虚拟内存时代的主要保护方式==
      - ==内存空间的扩充==：
        - ==当物理内存不足、又要让程序"看起来"拥有比实际更大的内存，OS 用以下手段"扩充"可用内存空间==；
          ==早期靠覆盖/交换，现代主要靠虚拟存储==
        - ==① 覆盖（Overlay）==：
          ==把程序按调用关系分成若干段，同一时刻只把"当前需要"的段装入内存，不用的段可暂存辅存、需要时再换入覆盖原区==；
          ==典型：主程序 + 互斥的子功能段，运行时互相覆盖同一块内存==；
          ==优点：在小内存机器上能运行大于内存的程序；
          缺点：**必须由程序员手动划分覆盖结构**（编程复杂）、只能用于"不会同时执行的模块"、已淘汰==

          <svg xmlns="http://www.w3.org/2000/svg" width="680" height="400" viewBox="0 0 680 400">
            <rect width="680" height="400" fill="#ffffff"/>
            <defs>
              <marker id="ov" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#2b6cb0"/></marker>
            </defs>
            <!-- 标题 -->
            <text x="20" y="30" font-family="sans-serif" font-size="17" font-weight="bold" fill="#333">覆盖（Overlay）原理：互斥模块共用同一内存区</text>
            <!-- 内存区 -->
            <rect x="40" y="60" width="240" height="300" rx="6" fill="#eef3fb" stroke="#2b6cb0" stroke-width="2.5"/>
            <text x="160" y="84" font-family="sans-serif" font-size="14" font-weight="bold" fill="#2b6cb0" text-anchor="middle">内存（小）</text>
            <!-- 常驻：主程序 -->
            <rect x="60" y="100" width="200" height="56" rx="4" fill="#bee3f8" stroke="#2b6cb0" stroke-width="1.5"/>
            <text x="160" y="133" font-family="sans-serif" font-size="14" fill="#2b6cb0" text-anchor="middle">常驻：主程序 A</text>
            <!-- 覆盖区（虚线框） -->
            <rect x="60" y="170" width="200" height="170" rx="4" fill="#fffaf0" stroke="#dd6b20" stroke-width="2" stroke-dasharray="6,4"/>
            <text x="160" y="192" font-family="sans-serif" font-size="12" fill="#dd6b20" text-anchor="middle">覆盖区（同一块内存）</text>
            <rect x="72" y="205" width="176" height="48" rx="4" fill="#fed7aa" stroke="#dd6b20" stroke-width="1.5"/>
            <text x="160" y="234" font-family="sans-serif" font-size="13" fill="#9c4221" text-anchor="middle">模块 B / C / D（互斥）</text>
            <rect x="72" y="265" width="176" height="40" rx="4" fill="#fff5eb" stroke="#dd6b20" stroke-width="1"/>
            <text x="160" y="290" font-family="sans-serif" font-size="12" fill="#9c4221" text-anchor="middle">同一时刻仅装入其一</text>
            <!-- 辅存 -->
            <rect x="420" y="60" width="220" height="300" rx="6" fill="#f0fff4" stroke="#319795" stroke-width="2.5"/>
            <text x="530" y="84" font-family="sans-serif" font-size="14" font-weight="bold" fill="#319795" text-anchor="middle">辅存 / 磁盘</text>
            <rect x="440" y="100" width="180" height="44" rx="4" fill="#c6f6d5" stroke="#319795" stroke-width="1.5"/>
            <text x="530" y="127" font-family="sans-serif" font-size="13" fill="#285e61" text-anchor="middle">模块 B（暂存）</text>
            <rect x="440" y="160" width="180" height="44" rx="4" fill="#c6f6d5" stroke="#319795" stroke-width="1.5"/>
            <text x="530" y="187" font-family="sans-serif" font-size="13" fill="#285e61" text-anchor="middle">模块 C（暂存）</text>
            <rect x="440" y="220" width="180" height="44" rx="4" fill="#c6f6d5" stroke="#319795" stroke-width="1.5"/>
            <text x="530" y="247" font-family="sans-serif" font-size="13" fill="#285e61" text-anchor="middle">模块 D（暂存）</text>
            <!-- 调入箭头：辅存->覆盖区 -->
            <line x1="440" y1="122" x2="270" y2="229" stroke="#2b6cb0" stroke-width="2" marker-end="url(#ov)"/>
            <line x1="440" y1="182" x2="270" y2="229" stroke="#2b6cb0" stroke-width="2" stroke-dasharray="5,4" marker-end="url(#ov)"/>
            <line x1="440" y1="242" x2="270" y2="229" stroke="#2b6cb0" stroke-width="2" stroke-dasharray="5,4" marker-end="url(#ov)"/>
            <!-- 图例/说明 -->
            <text x="20" y="385" font-family="sans-serif" font-size="12" fill="#555">说明：主程序 A 常驻；B/C/D 互斥、不同时执行，运行时按需从辅存调一者覆盖该区，让大于内存的程序得以运行</text>
          </svg>
        - ==② 交换 / 对换（Swapping）==：
          ==当内存紧张时，OS 把**整个暂时不运行的进程**换出到外存（磁盘交换区）、腾出空间给别的进程；待其就绪再换入内存==；
          ==对应前文"中级调度（内存调度）"的挂起/激活==；
          ==优点：提高内存利用率、支持多道程序并发度；
          缺点：换入换出有 I/O 开销、进程在内存与外存间整体移动、粒度为整个进程==；
          ==交换 ≠ 虚拟存储：交换是整进程级、虚拟存储是页/段级==

          <svg xmlns="http://www.w3.org/2000/svg" width="680" height="400" viewBox="0 0 680 400">
            <rect width="680" height="400" fill="#ffffff"/>
            <defs>
              <marker id="sw1" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#c53030"/></marker>
              <marker id="sw2" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#2f855a"/></marker>
            </defs>
            <text x="20" y="30" font-family="sans-serif" font-size="17" font-weight="bold" fill="#333">交换（Swapping）：整进程在内存 ↔ 磁盘交换区之间整体移动</text>
            <!-- 内存 -->
            <rect x="40" y="60" width="280" height="300" rx="6" fill="#eef3fb" stroke="#2b6cb0" stroke-width="2.5"/>
            <text x="180" y="84" font-family="sans-serif" font-size="14" font-weight="bold" fill="#2b6cb0" text-anchor="middle">内存</text>
            <rect x="60" y="100" width="240" height="50" rx="4" fill="#bee3f8" stroke="#2b6cb0" stroke-width="1.5"/>
            <text x="180" y="131" font-family="sans-serif" font-size="13" fill="#2b6cb0" text-anchor="middle">进程 P1（运行中·常驻）</text>
            <rect x="60" y="166" width="240" height="50" rx="4" fill="#bee3f8" stroke="#2b6cb0" stroke-width="1.5"/>
            <text x="180" y="197" font-family="sans-serif" font-size="13" fill="#2b6cb0" text-anchor="middle">进程 P2（运行中·常驻）</text>
            <rect x="60" y="232" width="240" height="50" rx="4" fill="#fed7aa" stroke="#dd6b20" stroke-width="1.5"/>
            <text x="180" y="263" font-family="sans-serif" font-size="13" fill="#9c4221" text-anchor="middle">空闲区（P3 换出后腾出）</text>
            <rect x="60" y="298" width="240" height="48" rx="4" fill="#fed7aa" stroke="#dd6b20" stroke-width="1.5"/>
            <text x="180" y="327" font-family="sans-serif" font-size="13" fill="#9c4221" text-anchor="middle">空闲区</text>
            <!-- 磁盘：文件区 + 交换区 -->
            <rect x="420" y="60" width="220" height="300" rx="6" fill="#f0fff4" stroke="#319795" stroke-width="2.5"/>
            <text x="530" y="84" font-family="sans-serif" font-size="14" font-weight="bold" fill="#319795" text-anchor="middle">磁盘</text>
            <!-- 文件区 -->
            <rect x="438" y="100" width="184" height="120" rx="4" fill="#e6fffa" stroke="#319795" stroke-width="1.5"/>
            <text x="530" y="122" font-family="sans-serif" font-size="13" font-weight="bold" fill="#285e61" text-anchor="middle">文件区</text>
            <rect x="450" y="134" width="160" height="34" rx="4" fill="#c6f6d5" stroke="#319795" stroke-width="1"/>
            <text x="530" y="156" font-family="sans-serif" font-size="12" fill="#285e61" text-anchor="middle">用户文件 / 程序文件</text>
            <rect x="450" y="176" width="160" height="34" rx="4" fill="#c6f6d5" stroke="#319795" stroke-width="1"/>
            <text x="530" y="198" font-family="sans-serif" font-size="12" fill="#285e61" text-anchor="middle">（一般不参与交换）</text>
            <!-- 交换区（对换区） -->
            <rect x="438" y="234" width="184" height="110" rx="4" fill="#fffaf0" stroke="#dd6b20" stroke-width="2"/>
            <text x="530" y="258" font-family="sans-serif" font-size="13" font-weight="bold" fill="#dd6b20" text-anchor="middle">交换区（对换区）</text>
            <rect x="450" y="270" width="160" height="50" rx="4" fill="#fed7aa" stroke="#dd6b20" stroke-width="1.5"/>
            <text x="530" y="301" font-family="sans-serif" font-size="12" fill="#9c4221" text-anchor="middle">进程 P3（挂起·已换出）</text>
            <!-- 换出箭头：P3 内存->交换区 红 -->
            <line x1="300" y1="257" x2="438" y2="295" stroke="#c53030" stroke-width="2.5" marker-end="url(#sw1)"/>
            <text x="355" y="262" font-family="sans-serif" font-size="12" fill="#c53030" text-anchor="middle">换出</text>
            <!-- 换入箭头：交换区->内存 绿 -->
            <line x1="438" y1="320" x2="300" y2="322" stroke="#2f855a" stroke-width="2.5" marker-end="url(#sw2)"/>
            <text x="378" y="350" font-family="sans-serif" font-size="12" fill="#2f855a" text-anchor="middle">换入</text>
            <!-- 说明 -->
            <text x="20" y="385" font-family="sans-serif" font-size="12" fill="#555">粒度=整个进程；内存紧张时把暂不运行的 P3 整进程换出到磁盘「交换区」（非文件区），腾出空间，待其就绪再整体换入</text>
          </svg>
        - ==③ 虚拟存储（Virtual Memory）==：
          ==现代最主力的"扩充"手段，基于局部性原理，把进程地址空间放在辅存、只把当前用到的部分页/段装入内存==；
          ==需要访问未装入部分时由缺页/缺段中断调页==；
          ==优点：进程可用空间 ≈ 辅存大小、多道程序并发度大、各进程地址空间独立且可共享；==
          ==缺点：缺页有性能代价、需 MMU + 页/段表硬件==；
          ==虚拟存储是"覆盖 + 交换"思想的自动化、细粒度（页/段级）升级版==
          - ==原理==：
            ==基于局部性原理（时间/空间局部性）、用辅存做"逻辑大内存"==，
            ==只装入部分程序即可运行==；
            ==三种实现方式区别仅在"调进调出的基本单位"不同（页 / 段 / 段内页）==
          - ==三种实现方式==：
            - ==① 请求分页存储管理（最常用）==：
              ==以**页**为基本单位，按需调入/调出==；
              ==无外部碎片、有内部碎片；页面调入/调出对程序员透明==；
              ==现代 OS 主流采用==；
              ==请求分页系统需三个关键机构协同工作==
              - ==页表机制==：
                ==请求分页的页表项不只是"页号→页框号"，还须增加若干**标志位与字段**，
                使 OS 能在地址变换时判断页是否在内存、是否被改过、缺页时去哪调页==；
                ==页表本身仍在内存、由 OS 维护（见上方快表 TLB 加速查表）==；
                ==请求分页页表项的关键扩充字段有==
                - ==存在位 / 状态位 P==：==标记该页当前是否在内存==；==地址变换时若发现存在位=0，说明页不在内存 → 触发缺页中断==；==是请求分页"按需调入"的核心判据==
                - ==访问位 / 引用位 A==：==记录该页最近是否被访问过（读或写）==；==供页面置换算法参考，淘汰"最久未访问"的页（如 LRU / CLOCK 依据它）==；==由硬件在访问时置位、OS 定期清零==
                - ==修改位 / 脏位 M==：==标记该页调入内存后是否被改写过==；==换出时若修改位=0（干净）可直接丢弃，=1（脏）须写回辅存以免丢失==；==避免无谓的写盘开销==
                - ==外存地址==：==指出该页在**辅存（磁盘）上的存放位置**（通常是外存块号）==；==缺页中断时 OS 凭此字段把页从磁盘调入内存==；==这是请求分页"按需调入"能找到来源页的关键，也是与基本分页页表最本质的差别之一==（注：基本分页的通用保护位/存取控制位在请求分页中通常归入段表或更上层，本页表项以 P/A/M/外存地址四字段为准）
              - ==缺页中断机构==：
                ==访问某页时，地址变换发现其**存在位=0（不在内存）**→ 硬件触发**缺页中断** → 转入 OS 缺页中断处理程序==；
                ==OS 依页表的外存地址字段找到该页在辅存的位置、分配一空闲页框、把页调入内存、修改页表存在位与页框号，再令进程重新执行被中断的指令==；
                ==若内存满则需按**页面置换算法**选一页换出==；
                ==评价指标：缺页率（缺页次数 / 总访问次数）==
                - ==页面置换算法==：==当内存无空闲页框、必须淘汰一页时选用，目标是最少缺页==；==常用算法有==
                  - ==OPT（最佳置换）==：==向后看、选"将来最久不会被访问"的页淘汰==；==理论缺页率最低、但需预知未来，实际无法实现，仅作衡量基准==
                  - ==FIFO（先进先出）==：==选驻留内存最久的页淘汰==；==实现简单，但可能与程序局部性相悖、且**可能出现 Belady 异常**（分配页框增多反而缺页率上升）==
                  - ==LRU（最近最久未使用）==：==选"最近最久未被访问"的页淘汰==；==基于局部性原理、性能接近 OPT，是常用优选；但需硬件/软件维护访问时序、开销较大==
                  - ==CLOCK（时钟 / 二次机会）==：==LRU 的近似：把页排成环、用访问位做"二次机会"扫描，遇到访问位=0 者淘汰、=1 则清零后跳过的页==；==性能接近 LRU、开销小，是 LRU 的常见工程实现==
                  - ==改进型时钟置换算法（改进 CLOCK）==：==在 CLOCK 基础上**同时考虑访问位和修改位**，把页分成四类（访问位,修改位）组合==；==扫描优先级由高到低==：
                    ==① (0,0) 既没访问又没改过——最优淘汰；
                    ② (0,1) 没访问但改过——淘汰前需写回；
                    ③ (1,0) 访问过但没改；
                    ④ (1,1) 既访问又改过==；
                    ==第一轮找 (0,0) 直接淘汰，找不到则把遇到的访问位清 0 再扫第二轮找 (0,1)，仍找不到则重复清位直到找到==；
                    ==相比简单 CLOCK，它优先淘汰"未修改"页，减少换出时的写盘开销（写回辅存代价高），是实际系统（如 UNIX/Linux）常用的置换策略==
                - ==抖动（颠簸）==：==若并发进程过多、每个进程分到的页框太少，刚换出的页马上又要用 → 频繁缺页/换页，CPU 大量时间花在调页上、有效利用率骤降==；==应控制并发进程数、为每个进程分配足够**驻留集（工作集）**以缓解==
              - ==地址变换机构==：
                ==在基本分页地址变换基础上增加"存在位判断"==——==查页表/TLB 得到页表项后，
                先看存在位：存在位=1 → 正常取页框号 b、物理地址 = b×页大小 + W；存在位=0 → 不发物理地址、转而触发缺页中断==；
                ==页表机制与缺页中断机构由此被地址变换机构串起来==；==该机构通常仍由 MMU 硬件 + TLB 加速完成==
              - ==页面分配策略==：
                ==请求分页系统里"给进程分配多少页框、何时/从哪调页、如何防抖动"的一揽子策略==；
                ==核心目标是：在有限内存下让各进程缺页率尽量低、CPU 利用率尽量高==
                - ==驻留集（Resident Set）==：
                  ==进程**当前驻留在内存**的页集合==；
                  ==驻留集过小 → 频繁缺页、易抖动；过大 → 能并发的进程数下降、内存利用率低==；
                  ==页面分配与置换策略就是决定"驻留集固定还是可变、缺页时从哪换"==
                - ==页面分配与置换策略（三种组合）==：
                  - ==固定分配局部置换==：
                    ==进程分到的页框数**固定**，缺页时**只从本进程自身驻留集中**选一页换出==；
                    ==实现简单、不影响他进程，但缺页率可能偏高（无法借用空闲页框）==
                  - ==可变分配全局置换==：
                    ==进程页框数**可变**，系统维护全局空闲页框链表，缺页时从**全局空闲或其他进程**借一页框、把被置换页换出==；
                    ==灵活、缺页率低，但可能抢走忙进程的页框、不公平==
                  - ==可变分配局部置换==：
                    ==页框数可变、但缺页时**仍只在本进程空间内**换出==；
                    ==先按缺页率增减该进程的页框配额（缺页多给加、少则回收），再局部置换==；
                    ==兼顾公平与缺页率，是实际系统常用方案==
                - ==调入页面的时机==：
                  - ==请求调页（Demand Paging）==：
                    ==只有"访问到且不在内存"的页才调入==；
                    ==最常用、最省内存，但进程启动/缺页瞬间开销大==
                  - ==预调页（Prepaging）==：
                    ==根据局部性，在运行前或每次缺页时**批量预取**接下来很可能用到的若干相邻页==；
                    ==减少后续缺页、适合启动阶段，但预测不准会预取无用页、浪费 I/O==
                - ==从何处调页（调页来源）==：==页来自辅存的两类区域==
                  ==① 文件区（磁盘文件/可执行映像/共享库）：只读页可直接从原文件重读，无需写回；
                  ② 对换区（swap）：进程换出的已修改页专放此处，读写更快==；
                  ==典型做法：未修改页从**文件区**调入、修改页换出时写入**对换区**、再需时从对换区调回，兼顾速度与正确性==
                - ==抖动（Thrashing，上下文）==：
                  ==当并发进程过多、各进程驻留集小于其**工作集**时，刚换出的页立刻又要用，反复缺页/换页，CPU 大量时间耗在调页、有效利用率骤降==；
                  ==属页面分配策略要解决的性能病态，靠控制并发数 + 按工作集分配驻留集来消除==
                - ==工作集（Working Set）==：
                  ==进程在**最近一段时间窗口 Δ 内实际访问过的页集合**==；
                  ==工作集大小随程序局部性变化、反映"近期真正需要"的页数==；
                  ==工作集模型：OS 跟踪每进程工作集、保证其**驻留集 ≥ 工作集**，即可从根本上避免抖动==；
                  ==是确定"该给进程分配多少页框"的理论依据==
            - ==② 请求分段存储管理==：
              ==以**段**为基本单位，按需调入/调出==；
              ==访问的段不在内存 → 触发**缺段中断** → OS 调入该段==；
              ==段长可变、按逻辑意义划分，易实现共享与保护（如共享代码段）==；
              ==但有**外部碎片**（段间零散空闲）、无内部碎片==；
              ==适合按逻辑模块组织、便于动态增长（堆栈）==；
              ==实际中较少单独使用==
            - ==③ 请求段页式存储管理==：
              ==先分段、段内再分页，以**段**为单位管理、**段内以页**调入/调出==；
              ==兼具分段的共享/保护便利与分页无外部碎片的优点==；
              ==地址 = 段号 : 段内页号 : 页内偏移；查表两次（段表→页表）==；
              ==代价：两次查表开销大、需维护段表 + 页表==；
              ==是三者中最完整、也是开销最大的实现==
        - ==三者对比小结==：
          ==覆盖=手动、模块级、已被淘汰；
          交换=OS 自动、进程级整体移动、粒度粗；
          虚拟存储=OS 自动、页/段级、粒度细、现代标准==；
          ==三者的共同本质都是"用更大的辅存来'假装'更大的内存"，区别在**自动化程度与换入换出的粒度**==
      - ==内存空间的分配与回收==：
        ==分配=进程装入时 OS 从空闲内存中切出一块给它；
        回收=进程结束/换出时 OS 把那块内存收回为空闲==；
        ==按内存是否连续分为两大类==
        ==连续分配==（进程占一段连续内存区）
        ==非连续分配==（进程分散装入多个不连续分区）
        - ==连续分配==：
          ==进程装入时分配**一段连续**的物理内存区，结束时整段回收==；
          ==所有分区首尾相接、互不重叠==；
          ==缺点：会产生外部碎片、进程大小受限于最大连续空闲区==；
          ==按分区划分方式分三种==
          - ==① 单一连续分配==：
            ==内存**不分区**，整块（除 OS 占用外）只给一个用户进程独占==；
            ==无外部碎片概念（只有一道程序）==；
            ==优点：最简单、无需复杂分配算法；
            缺点：仅支持单道程序、内存利用率极低、程序不能大于用户区==；
            ==早期无 OS / 单用户系统用==
          - ==② 固定分区分配==：
            ==内存**预先划分**为若干固定大小的分区（大小可相等或不等），每个分区装一个进程==；
            ==OS 用**分区说明表**记录每个分区：分区号、起始地址、大小、状态（已分配/空闲），分配时查表找空闲分区==；
            ==分配：有空闲分区则装入、无则等待==；
            ==优点：支持多道、管理简单；缺点：分区内"程序小于分区"会留下**内部碎片**，且分区总数固定、并发进程数受限==；
            ==内部碎片是固定分区的固有代价==
          - ==③ 动态分区分配（可变分区）==：
            ==分区**按需动态创建**，进程装入时按其实际需要划出一块、进程结束即回收合并==；
            ==无内部碎片、但反复分配/回收会产生**外部碎片**（小空闲块零散分布、总和够却拼不成一个连续大块）==；
            ==空闲区用**空闲分区链/表**管理，分配时按算法从链中选一块==

            - ==分配算法（从空闲链选区的策略）==：
              - ==首次适应（First Fit）==：
                ==从链首开始找，**第一个**够大的空闲区就分配==；
                ==优点：最简单、通常最快；
                缺点：低地址区被频繁切割、留下大量小碎片==
              - ==最佳适应（Best Fit）==：
                ==找**能满足且最小**的空闲区，尽量不浪费==；
                ==优点：保留大块；
                缺点：留下极多难以利用的细小外部碎片、查找稍慢==
              - ==最坏适应（Worst Fit）==：
                ==挑**最大**的空闲区分配，切下用掉的剩大块==；
                ==优点：减少细碎碎片；
                缺点：大块被快速消耗、后续大进程难申请==
              - ==邻近适应（Next Fit）==：
                ==从上次分配位置继续向后找，循环扫描==；
                ==是首次适应的变体，使碎片分布更均匀、但性能与首次适应接近==
            - ==四种分配算法对比（表格）==：

              | 算法 | 策略 | 优点 | 缺点 |
              | --- | --- | --- | --- |
              | ==首次适应==（First Fit） | 从空闲链**链首**开始，找**第一个**够大的空闲区分配 | 实现最简单、通常查找最快 | 低地址区被频繁切割，留下大量难以利用的小碎片 |
              | ==最佳适应==（Best Fit） | 找**能满足且最小**的空闲区，尽量不浪费 | 保留大块空闲区，减少大块浪费 | 留下极多细碎外部碎片、查找稍慢 |
              | ==最坏适应==（Worst Fit） | 挑**最大**的空闲区分配，切下用掉部分后剩大块 | 减少细碎碎片，剩余块仍较大 | 大块被快速消耗，后续大进程难申请 |
              | ==邻近适应==（Next Fit） | 从上次分配位置继续向后**循环扫描** | 碎片分布更均匀、性能与首次适应接近 | 仍是首次适应变体，均衡性有限 |

            - ==回收与拼接（紧凑）==：
              ==进程结束回收时，若相邻有空闲区则**合并**成更大空闲块==；
              ==外部碎片过多导致无法分配时，OS 做**紧凑（Compaction）**：移动所有进程使零散空闲拼成一大块连续区**（需动态重定位支持）**==
          - ==三种连续分配管理方式对比（表格）==：

            | 方式 | 分区划分 | 多道支持 | 碎片 | 优点 | 缺点 | 适用场景 |
            | --- | --- | --- | --- | --- | --- | --- |
            | ==① 单一连续分配== | 内存**不分区**，整块给用户进程独占 | 不支持（单道） | 无外部碎片（仅一道程序） | 最简单、无需复杂分配算法 | 仅单道、利用率极低、程序不能大于用户区 | 早期无 OS / 单用户系统 |
            | ==② 固定分区分配== | **预先**划分若干固定大小分区（可等/不等），一分区一进程 | 支持 | **内部碎片**（程序 < 分区） | 支持多道、管理简单 | 内部碎片、分区数固定、并发进程数受限 | 早期多道批处理 |
            | ==③ 动态分区分配== | 分区**按需动态创建**、结束即回收合并 | 支持 | **外部碎片**（无内部碎片） | 无内部碎片、利用率高 | 反复分配/回收产生外部碎片，需紧凑 | 现代通用多道系统 |
        - ==非连续分配==：
          - ==分页存储==：==进程按页（固定大小）分配、内存按页框（帧）分配==，==地址=页号+页内偏移==，==页表记录页号→页框号==；==无外部碎片、有内部碎片==
            ==快表 TLB==：
            ==TLB（Translation Lookaside Buffer）是集成在 **CPU/MMU 内部**的**专用硬件高速缓存（cache）**，缓存近期用过的页表项==；
            ==地址变换先查 TLB（命中免访内存页表）、未命中再查内存中的慢表（页表）并把该项装入 TLB==；
            ==页表本身存于主存、由 OS 维护，TLB 只是其高速副本==；==有效加速地址变换，是下方"基本地址变换机构"的关键加速部件==
            - ==两级页表（解决"页表太大、需连续内存"）==：
              - ==问题背景==：
                ==单级页表必须把整张页表连续存放在内存中==；
                ==进程地址空间越大、页越小，页表项越多==，
                ==例如 32 位地址、4KB 页 → 页号占 20 位 → 页表有 $2^{20}$ 项、每项 4B，连续占用 4MB==；
                ==且多数进程只用到地址空间很小一部分，单级页表却要为"全部可能页号"预留连续空间，浪费严重、还难找到连续大块==
              - ==思路==：
                ==把"页号"再拆成两级==——==一级页号（外层/页目录）指向"二级页表"，二级页号在对应二级页表里查页框号==；
                ==各二级页表本身可离散存放、不要求连续，只在用到的部分才分配==；
                ==4MB 页表被拆成 1 个页目录（4KB）+ 若干 4KB 的二级页表，按需分配、节省连续内存==
              - ==地址结构==：
                ==逻辑地址 = 一级页号（页目录索引） + 二级页号（页表索引） + 页内偏移==；
                ==查表两次：先以一级页号查页目录得二级页表基址，再以二级页号查二级页表得页框号，最后 + 偏移==；
                ==若某段地址空间未用，对应二级页表根本不建，省内存==
              - ==代价与加速==：
                ==地址变换从 1 次访存变 2 次查表（访页目录 + 访二级页表），慢一倍==；
                ==故更依赖 TLB：TLB 命中时直接得页框号、免去两次访存==；
                ==64 位系统地址空间更大，常扩展为**多级页表**（如 4 级）==
              - ==要点小结==：
                ==两级页表 = 用"离散 + 按需"换掉"一整块连续页表"；
                核心收益是页表本身可不连续、按使用分配；代价是多一次查表、靠 TLB 弥补==
          - <svg xmlns="http://www.w3.org/2000/svg" width="700" height="400" viewBox="0 0 700 400">
              <rect width="700" height="400" fill="#ffffff"/>
              <defs>
                <marker id="bt" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto" markerUnits="strokeWidth"><path d="M0,0 L8,3 L0,6 Z" fill="#2b6cb0"/></marker>
              </defs>
              <text x="20" y="28" font-family="sans-serif" font-size="16" font-weight="bold" fill="#333">基本地址变换机构（两级页表）：逻辑地址 → 先查 TLB →（未命中）查页目录→二级页表 → 物理地址</text>
              <!-- 逻辑地址：分为三部分 一级页号P1 | 二级页号P2 | 页内偏移W -->
              <rect x="250" y="56" width="220" height="56" rx="6" fill="#eef3fb" stroke="#2b6cb0" stroke-width="2.5"/>
              <line x1="323" y1="56" x2="323" y2="112" stroke="#2b6cb0" stroke-width="1.5"/>
              <line x1="397" y1="56" x2="397" y2="112" stroke="#2b6cb0" stroke-width="1.5"/>
              <text x="286" y="80" font-family="sans-serif" font-size="14" font-weight="bold" fill="#2b6cb0" text-anchor="middle">一级页号 P1</text>
              <text x="360" y="80" font-family="sans-serif" font-size="14" font-weight="bold" fill="#2b6cb0" text-anchor="middle">二级页号 P2</text>
              <text x="433" y="80" font-family="sans-serif" font-size="14" font-weight="bold" fill="#2b6cb0" text-anchor="middle">页内偏移 W</text>
              <text x="360" y="100" font-family="sans-serif" font-size="11" fill="#555" text-anchor="middle">逻辑地址（三级划分）</text>
              <!-- 页表（两级：页目录 + 二级页表） -->
              <rect x="40" y="170" width="200" height="200" rx="6" fill="#fffaf0" stroke="#dd6b20" stroke-width="2.5"/>
              <text x="140" y="192" font-family="sans-serif" font-size="14" font-weight="bold" fill="#dd6b20" text-anchor="middle">页表（两级）</text>
              <line x1="40" y1="206" x2="240" y2="206" stroke="#dd6b20" stroke-width="1"/>
              <!-- 页目录（上层） -->
              <text x="95" y="224" font-family="sans-serif" font-size="11" fill="#9c4221" text-anchor="middle">页目录</text>
              <text x="95" y="240" font-family="sans-serif" font-size="11" fill="#555" text-anchor="middle">一级页号</text>
              <text x="190" y="240" font-family="sans-serif" font-size="11" fill="#555" text-anchor="middle">二级页表基址</text>
              <text x="95" y="258" font-family="sans-serif" font-size="13" fill="#333" text-anchor="middle">1</text>
              <text x="190" y="258" font-family="sans-serif" font-size="13" fill="#333" text-anchor="middle">B</text>
              <line x1="40" y1="270" x2="240" y2="270" stroke="#dd6b20" stroke-width="1" stroke-dasharray="4,3"/>
              <!-- 二级页表（下层） -->
              <text x="95" y="288" font-family="sans-serif" font-size="11" fill="#9c4221" text-anchor="middle">二级页表</text>
              <text x="95" y="304" font-family="sans-serif" font-size="11" fill="#555" text-anchor="middle">二级页号</text>
              <text x="190" y="304" font-family="sans-serif" font-size="11" fill="#555" text-anchor="middle">页框号</text>
              <text x="95" y="322" font-family="sans-serif" font-size="13" fill="#c53030" text-anchor="middle">7</text>
              <text x="190" y="322" font-family="sans-serif" font-size="13" fill="#c53030" text-anchor="middle">b</text>
              <text x="95" y="350" font-family="sans-serif" font-size="11" fill="#888" text-anchor="middle">...</text>
              <text x="190" y="350" font-family="sans-serif" font-size="11" fill="#888" text-anchor="middle">...</text>
              <!-- 快表 TLB -->
              <rect x="455" y="168" width="210" height="144" rx="6" fill="#fefcbf" stroke="#b7791f" stroke-width="2.5"/>
              <text x="560" y="192" font-family="sans-serif" font-size="14" font-weight="bold" fill="#b7791f" text-anchor="middle">快表 TLB</text>
              <text x="560" y="212" font-family="sans-serif" font-size="11" fill="#744210" text-anchor="middle">硬件 cache，缓存页表项</text>
              <text x="560" y="232" font-family="sans-serif" font-size="11" fill="#744210" text-anchor="middle">（页号 → 页框号）</text>
              <!-- ① 先查 TLB -->
              <line x1="470" y1="112" x2="552" y2="168" stroke="#2f855a" stroke-width="2.5" marker-end="url(#bt)"/>
              <text x="515" y="140" font-family="sans-serif" font-size="12" fill="#2f855a" text-anchor="middle">① 先查 TLB</text>
              <!-- ② TLB 命中 → 物理地址 -->
              <line x1="470" y1="312" x2="385" y2="332" stroke="#2f855a" stroke-width="2.5" stroke-dasharray="5,4" marker-end="url(#bt)"/>
              <text x="430" y="320" font-family="sans-serif" font-size="11" fill="#2f855a" text-anchor="middle">② 命中→直接得 b</text>
              <!-- ③ TLB 未命中 → 查慢表 -->
              <line x1="455" y1="240" x2="245" y2="240" stroke="#c53030" stroke-width="2" stroke-dasharray="5,4" marker-end="url(#bt)"/>
              <text x="350" y="232" font-family="sans-serif" font-size="11" fill="#c53030" text-anchor="middle">③ 未命中→查慢表</text>
              <!-- ④ 慢表结果装入 TLB -->
              <line x1="245" y1="272" x2="455" y2="272" stroke="#dd6b20" stroke-width="2" stroke-dasharray="5,4" marker-end="url(#bt)"/>
              <text x="350" y="288" font-family="sans-serif" font-size="11" fill="#dd6b20" text-anchor="middle">④ 装入 TLB</text>
              <!-- P1 → 页目录 -->
              <line x1="286" y1="112" x2="120" y2="178" stroke="#2b6cb0" stroke-width="2" marker-end="url(#bt)"/>
              <text x="178" y="150" font-family="sans-serif" font-size="11" fill="#2b6cb0" text-anchor="middle">P1→页目录</text>
              <!-- P2 → 二级页表 -->
              <line x1="360" y1="112" x2="120" y2="258" stroke="#2b6cb0" stroke-width="2" marker-end="url(#bt)"/>
              <text x="250" y="186" font-family="sans-serif" font-size="11" fill="#2b6cb0" text-anchor="middle">P2</text>
              <!-- 页框号 b 出二级页表 -->
              <text x="270" y="326" font-family="sans-serif" font-size="13" font-weight="bold" fill="#c53030">b</text>
              <line x1="240" y1="322" x2="350" y2="320" stroke="#c53030" stroke-width="2" marker-end="url(#bt)"/>
              <!-- 物理地址 -->
              <rect x="250" y="320" width="220" height="56" rx="6" fill="#e6fffa" stroke="#319795" stroke-width="2.5"/>
              <line x1="350" y1="320" x2="350" y2="376" stroke="#319795" stroke-width="1.5"/>
              <text x="300" y="344" font-family="sans-serif" font-size="15" font-weight="bold" fill="#319795" text-anchor="middle">页框号 b</text>
              <text x="415" y="344" font-family="sans-serif" font-size="15" font-weight="bold" fill="#319795" text-anchor="middle">页内偏移 W</text>
              <text x="360" y="364" font-family="sans-serif" font-size="11" fill="#555" text-anchor="middle">物理地址 = b × 页大小 + W</text>
              <!-- W 直连 -->
              <line x1="433" y1="112" x2="433" y2="320" stroke="#319795" stroke-width="1.5" stroke-dasharray="5,4" marker-end="url(#bt)"/>
              <text x="452" y="220" font-family="sans-serif" font-size="11" fill="#319795">W 不变</text>
            </svg>
          - ==分段存储==：==按逻辑意义（代码/数据/栈）分段、段长可变==，==地址=段号+段内偏移==，==段表记录基址/限长==；==便于共享保护、有外部碎片==
          - ==段页式==：==先分段、段内再分页==，==兼具分段逻辑清晰与分页无外碎片的优点、但地址变换需两次查表、开销大==；
            ==地址形式 = **段号 S : 段内页号 P : 页内偏移 W**==
            ==（用户/程序员看到**二维**：段号+段内偏移；段内偏移又被硬件拆成"页号+页内偏移"，最终落到内存仍是一维页框）==；
            ==查表两次：先以段号查段表得该段的页表基址，再以页号查段内页表得页框号，最后 + 页内偏移==；
            ==无外部碎片（页级）、共享保护方便（段级），代价是两次查表 + 额外段表/页表空间==
            - ==分页 vs 分段 详细对比（表格）==：

              | 对比维度 | ==分页存储（Paging）== | ==分段存储（Segmentation）== |
              | --- | --- | --- |
              | ==划分单位== | 页（固定大小，如 4KB），与逻辑无关 | 段（变长，按逻辑意义如代码/数据/栈划分） |
              | ==划分依据== | **物理**角度，为方便内存管理、消除外部碎片 | **逻辑**角度，为用户/程序员可见的信息模块 |
              | ==段/页长== | 固定、相等 | 不固定、各段长度不同 |
              | ==地址结构== | 一维：页号 + 页内偏移（对用户透明） | 二维：段号 : 段内偏移（用户须区分段） |
              | ==地址维数== | 对用户**一维** | 对用户**二维** |
              | ==表结构== | 页表（页号→页框号） | 段表（段号→段基址+段限长） |
              | ==碎片== | 有**内部碎片**（页内未用部分）、无外部碎片 | 有**外部碎片**（段间零散空闲）、无内部碎片 |
              | ==共享与保护== | 页是物理单位，共享/保护不自然，需按页设权限 | 段是逻辑单位，易于按段共享（如共享代码段）、保护 |
              | ==动态增长== | 页固定，进程增长=加页，较自然 | 段可动态扩长，适合堆栈等变长数据 |
              | ==换入换出粒度== | 页（固定小粒度） | 段（可能很大，整体换入换出） |
              | ==用户是否感知== | 否，由硬件自动拆分 | 是，程序员/编译器须按段编址 |
              | ==典型用途== | 现代 OS 主流内存管理、虚拟存储基础 | 便于模块化、共享保护（常与分页结合成段页式） |
              | ==共同点== | 二者都**非连续分配**、都靠地址变换机构（MMU）+ 表实现"逻辑→物理"映射 | 同左 |

            - ==三种方式的地址维度对比（表格）==：

              | 存储管理方式 | 用户/程序员视角地址 | 内存物理视角地址 | 地址维数说明 |
              | --- | --- | --- | --- |
              | ==分页存储== | ==一维==线性地址（整体一个连续编号，页号+页内偏移由**硬件自动拆分**，对用户透明） | 页框号 + 页内偏移 | 对用户**一维**，无需关心分页 |
              | ==分段存储== | ==二维==：==段号 : 段内偏移==（用户按逻辑段编址，须显式区分段） | 段基址 + 段内偏移 | 对用户**二维** |
              | ==段页式== | ==二维==：==段号 : 段内偏移==（先分段，用户视角同分段） | 段号→页号 + 页内偏移（段内再分页，最终落成一维页框） | 用户**二维**、内存**一维** |
    - 文件管理
      - ==文件==：==一组有意义的信息集合==；
      - ==文件系统层次结构==：
        ==把文件系统自顶向下分成若干层，每层只调用下层、为上层服务，便于分工、移植与维护==；
        ==典型从用户到磁盘的层次如下（自下而上也可看作"调用栈"）==：
        - ==用户接口层（应用程序接口层）==：
          - ==最上层，提供 create/delete/open/close/read/write 等系统调用给用户程序==；
          - ==把用户"按名存取"的请求翻译成下层能处理的标准操作==；
          - ==对应前面"向上提供的基本接口"==
        - ==文件目录层==：
          - ==负责**按文件名查找到文件对应的 FCB / inode**：路径解析、目录查找、权限预检查==；
          - ==即把"路径名"映射成"文件的 inode 号 / 控制块"==；
          - ==包含前面讲的单级/两级/树形/无环图目录与目录检索==
        - ==存取控制 / 文件保护层==：
          - ==在真正读写前，依据 ACL、rwx、口令等**校验本次操作是否被允许**（读?写?执行?）==；
          - ==不通过则拒绝，是 8336 文件保护在此处的落点==；
          - ==在目录层之后、逻辑文件系统之前把关==
        - ==逻辑文件系统层==：
          - ==负责**文件逻辑结构到"逻辑块号"的管理**：维护文件偏移 ↔ 逻辑块号 的换算、记录文件长度/当前位置==；
          - ==把用户的"读第 N 字节 / 写 M 字节"转成对"第 K 个逻辑块"的请求==；
          - ==不涉及具体物理盘块在哪==
        - ==文件物理 / 物理分配层==：
          - ==负责**逻辑块号 → 物理盘块号 的映射与空间管理**：
            - 管理连续/链接/索引等物理结构、
            - 维护 inode 中的地址指针（直接/一次间接/…）、
            - 分配与回收空闲块（位示图/空闲表/链表/成组链接）==；
            - ==即前面"文件物理结构"与"空闲块管理"所在层==
        - ==设备管理 / I/O 控制层==：
          - ==最下层，把"物理盘块号 + 读写命令"交给**设备驱动与中断处理**，
          - 真正与磁盘控制器对话：发命令、 DMA、通道、中断、缓冲==；
          - ==向上屏蔽硬件差异，文件系统的其余层不必关心具体磁盘型号==
      - ==向上提供的基本接口==：
        ==文件系统对上层（用户程序 / OS 其他部分）提供的一组**系统调用接口**，
        让用户"无需关心盘块细节"就能建/删/打开/关/读/写文件==；
        ==这些接口是"按名存取"对外的统一入口，
        下层所有目录、FCB/inode、盘块分配都被封装在背后==
        - ==create（创建文件）==：==在指定目录下建立文件：
          - ① 分配并初始化一个 FCB / inode（填文件名、长度置 0、时间、权限等）；
          - ② 在目录项里登记"文件名 → inode 指针"；
          - ③ 暂不分配或预分配少量数据块==；
          - ==成功后该文件"存在"但内容为空，等待 write 写入==；
          - ==注意：create 只建结构，不打开文件句柄==
        - ==delete（删除文件）==：==回收文件占用的资源：
          - ① 释放文件的数据块（交还空闲块管理，如位示图/成组链接）；
          - ② 删除目录项、回收 FCB / inode==；
          - ==若文件被硬链接引用（link count > 1），只把计数 −1、不真删，计数归零才真正释放；软链接目标被删则软链接变悬空==；
          - ==删除前通常要求文件已 close，避免正在打开时误删引发不一致==
        - ==open（打开文件）==：==在使用文件前必须先打开：
          - ① 沿目录/路径找到目标文件的 FCB / inode；
          - ② 把它的关键管理信息**读入内存的"打开文件表"（系统打开表 + 每进程打开表）**，建立"文件路径 ⇄ 内存表项"映射；
          - ③ 返回给用户一个**文件描述符 fd（或句柄）**==；
          - ==此后 read/write 只凭 fd 即可，不必每次都查目录、访盘找 inode，从而提速==；
          - ==open 还可带打开方式（只读/读写/创建/追加），供后续保护检查用==
        - ==close（关闭文件）==：==用完文件时关闭：
          - ① 撤销该进程的"打开文件表"表项、回收 fd；
          - ② 把内存中改动过的文件信息**写回磁盘**（如文件长度、修改时间、修改位、引用计数）；
          - ③ 若系统打开表的引用计数也归零，则释放该 inode 的内存副本==；
          - ==及时 close 可释放资源、避免打开表耗尽、并保证修改落盘==
        - ==read（读文件）==：==按"文件描述符 fd + 读偏移 + 长度"从文件取数据到用户缓冲区==：
          - ==① 用 fd 查打开文件表找到 inode；
          - ② 据 inode 的地址指针（直接/间接/索引）把逻辑偏移**映射成物理盘块号**；
          - ③ 把对应盘块读入、按偏移截取所需字节送入用户缓冲区，并更新打开表中的当前读写指针==；
          - ==无读权限或偏移越界则报错==
        - ==write（写文件）==：==按"文件描述符 fd + 写偏移 + 长度"把用户缓冲区数据写入文件==：
          - ==① 同样经 fd → inode 定位；
          - ② 若目标位置尚无数据块，则先**分配新盘块**（更新 inode 地址/或索引块）；
          - ③ 把数据写入盘块、更新文件长度、置"修改位 M"、刷新时间；
          - ④ 写指针后移==；
          - ==写权限不足、盘满（无空闲块）则失败==；
          - ==缓冲/延迟写策略下数据未必立即落盘，故需 close 或 flush 保证持久化==
      - ==目录结构==：
        ==目录本身是"文件名→文件"的映射表，实现"按名存取"==；
        ==目录项的核心就是**文件控制块（FCB）**，记录文件的标识与管理信息==
        - ==文件控制块（FCB，File Control Block）==：
          ==操作系统为**每个文件**建立的管理数据结构，是文件存在的标志==；
          ==主要内容==：
          ==文件名、文件物理地址（盘块号/索引块）、文件长度、文件类型/存取权限、属主、创建/修改/访问时间等==；
          ==检索文件时先查目录找到 FCB，才能据其中的物理地址去读文件数据==；
          ==FCB 常集中存放在目录文件中==
        - ==目录结构（按目录组织方式演进）==：
          - ==单级目录结构==：
            ==整个系统**只有一张目录表**，所有文件都在同一级==；==最简单==；
            ==缺点：文件名不能重名、无分组/权限隔离、查找慢、不适合多用户==；
            ==早期单用户系统用==
          - ==两级目录结构==：
            ==分为**主文件目录（MFD，按用户）** + **用户文件目录（UFD，每用户一张）**==；
            ==不同用户目录隔离、允许同名==；
            ==缺点：仍局限于"用户级"、用户内部无层次、文件多了仍难管理==；
            ==向多用户迈进一步==
          - ==多级目录结构（树形目录）==：
            ==目录可层层嵌套成树，根目录下有子目录、子目录再含文件/子目录==；
            ==路径分绝对路径（从根开始）与相对路径（从当前目录开始）==；
            ==优点：层次清晰、允许同名（不同目录）、权限可分级、适合多用户多文件==；
            ==**缺点：不便于实现文件的共享**——树形中每个文件只有唯一父目录，要想让另一目录也能访问同一文件，只能复制（浪费空间、两副本易不一致）或靠"链接"；
            ==因此纯树形结构跨目录共享不便，需逐级查目录（配合索引节点加速），这正是引入"无环图目录结构"的原因==；
            ==现代 OS（Windows/Linux）普遍采用树形目录，文件共享改用硬链接/软链接（见 8331 无环图与 8335 文件共享）实现==
          - ==无环图目录结构==：
            ==在树形基础上允许**目录/文件被多个父目录引用（共享）**，但**不允许成环**（避免死循环与计数混乱）==；
            ==实现共享常用**硬链接/共享链**，并用**引用计数**记录被链接次数、归零才真正删除==；
            ==兼得树形的清晰与文件共享的便利==；
            ==是实际系统（含 UNIX 链接）的常见形态==
        - ==索引节点（inode，对 FCB 的优化）==：==把 FCB 拆成两部分==
          - ==① **目录项**只留"文件名 + 指向 inode 的指针"（很紧凑，目录文件变小、查目录快）；
          - ② **索引节点 inode** 存放除文件名外的全部文件描述信息（长度/权限/时间/物理地址块指针等）==；
            ==文件数据块只通过 inode 的地址指针定位，不依赖目录项本身==；
            ==好处==：==目录项变短 → 同一盘块能放更多目录项、减少查目录的磁盘 I/O；
            多个硬链接可指向同一 inode（引用计数管理共享）；
            ==是 UNIX/Linux 等系统的标准实现==
      - ==文件保护==：
        ==防止未授权用户**访问/篡改/破坏**文件，核心是保证"谁能对文件做什么"受控==；
        ==按安全强度从低到高有三类手段，常组合使用==：
        - ==口令保护==：
          ==为文件设一个口令，访问时核对口令==；
          ==实现最简单、开销小==；
          ==缺点：口令集中存放易泄露、且只有"有/无"判断、不能细粒度区分读/写/执行，安全性弱==；
          ==适合轻量、低安全需求场景==
        - ==加密保护==：
          ==对文件内容加密（如异或/DES/AES），只有持有密钥者才能解密还原==；
          ==即使文件被非法复制出去，无密钥也看不懂==；
          ==安全性高、与 OS 权限无关==；
          ==缺点：加解密消耗 CPU、需妥善管理密钥==；
          ==适合保护"内容机密性"==
        - ==访问控制==：
          ==主流做法，用**访问控制表（ACL）/ 访问矩阵**按"用户（或用户组）× 文件"规定权限（读 R / 写 W / 执行 X / 增删等）==；
          ==常结合**文件主/同组/其他**三级（UNIX 的 rwx 九位权限）实现==；
          ==优点：可细粒度到"某用户对某文件的具体操作"、灵活、便于审计==；
          ==缺点：表项多时占用空间与管理成本上升==；
          ==是实际系统（UNIX/Linux/Windows）最常用的保护机制==
      - ==文件共享==：
        ==多个用户/进程能访问**同一个文件**（而不必各存一份副本）==；
        ==共享的关键问题：如何既让多方可见同一文件、又能正确管理"谁在用、何时删除"==；
        ==实现方式主要有两种==——==硬链接**和**软链接（符号链接）==，二者机制与代价不同==
        - ==硬链接（Hard Link）==：
          - ==在**另一个目录项里再登记一个指向同一 inode 的指针**，使同一文件拥有多个"名字/入口"==；
          - ==多个硬链接共享**同一个 inode、同一份数据块**，对任一名字的修改其他名字都可见==；
          - ==用**引用计数（link count）**记录被链接次数：删除一个名字只是计数 −1，计数归零才真正释放 inode 与数据块==；
          - ==优点：真正共享同一数据、无额外开销、链接失效不影响文件==；
          - ==局限：==只能在同一文件系统内、不能跨盘/跨 FS，且**不能对目录建硬链接**（避免目录树成环）==
        - ==软链接 / 符号链接（Symbolic Link）==：
          - ==新建一个**特殊的"链接文件"**，其内容只保存**目标文件的路径名**（不指向 inode 本身）==；
          - ==访问软链接时 OS 先读到路径、再据此去查找真正的目标文件==；
          - ==优点：==可**跨文件系统、可链接目录、灵活性高**==；
          - ==局限：==链接文件本身占空间、需多一次路径解析；**若目标被删除，软链接变成"悬空链接"**（指向不存在的路径）、访问会失败==；
          - ==与硬链接对比==：==硬链接是"多个名字指向同一 inode/数据"，软链接是"一个名字指向另一名字（路径）"==
        - ==共享的访问控制衔接==：
          ==无论硬链接还是软链接，最终对文件的操作权限仍由**文件保护（8336）的访问控制（rwx）**决定==；
          ==即"链接"解决"能不能找到同一文件"，"保护"解决"找到后能不能读/写/执行"==；
          ==二者配合才构成完整可用的文件共享方案==
      - 逻辑结构（用户角度的内的数据方式）
        - 无结构（流文件）
        - 有结构（定长记录，变长记录）
          - ==顺序文件==：
            - 链式结构
              - 无法随机存取，从链开头查找
            - ==顺序结构==
              - 物理上可以顺序或者链式存储
              - 可变长记录
                - 无法随机存取，从链开头查找
              - 定长记录
                - 可以实现随机存取，单个记录长度L， 则index*L
                - 采用串结构（关键字无关），无法快速查找
                - 采用顺序结构（关键字排序），可以快速找关键字对应的记录
          - ==索引文件==：
            ==为文件建立一张**索引表**，每项记录"关键字→对应记录的物理地址"，记录本身可离散存放==；
            ==访问时先查索引表（可按关键字二分/哈希定位）再据地址直接取记录==；
            ==优点：支持按关键字**直接存取**、增删改只需改索引、记录可离散==；
            ==缺点：额外占索引空间、索引本身也需维护==；
            ==适合按关键字频繁检索、记录变长的场景==
          - ==索引顺序文件==：
            ==顺序文件与索引文件的结合==：
            ==记录仍按关键字顺序存放，但把记录分组、为每组建**稀疏索引**（每组只记首记录地址）==；
            ==访问先查稀疏索引定位到组、再在组内顺序查找==；
            ==优点：兼得顺序存放的高效与索引的检索加速、索引量远小于全索引==；
            ==缺点：组内仍需顺序查、维护较顺序文件复杂==；
            ==是数据库/ISAM 等大量数据检索的常用折中结构==
      - 物理结构（操作系统角度数据在外存组织方式）
        ==非空闲磁盘块进行管理（已分配块如何组织成文件）==：
          - ==连续==：==文件占**一组连续磁盘块**，FCB 记起始块号+长度==；==优点：顺序读写快、易直接定位==；==缺点：易产生外部碎片、文件难动态增长==
          - ==链接==：==文件各块用"指针"串成链，离散存放==；
            - ==隐式链接（默认）==：
              ==每块的尾部存**指向下一块的指针**（指针在块内）==；
              ==优点：离散、无外部碎片、易增删==；
              ==缺点：只能顺序访问、指针损坏则链断、只存数据略降利用率==
            - ==显式链接==：
              ==把所有"块→下一块"的指针集中放到**一张 FAT 表**（文件分配表）中，块内不存指针==；
              ==优点：顺序/随机访问都快、 FAT 常驻内存查找快、链表断了也不丢数据==；
              ==缺点：FAT 本身占内存空间（盘越大 FAT 越大）==；
              ==典型如 FAT 文件系统==
            - ==链接方式分类讨论（隐式 vs 显式）==：
              | ==对比维度== | ==隐式链接== | ==显式链接（FAT）== |
              | --- | --- | --- |
              | ==指针存放位置== | 指针写在**每个数据块的块内尾部** | 所有"块→下一块"指针集中放在**独立的 FAT 表**中，块内不存指针 |
              | ==随机访问能力== | 只能**顺序**访问，要找到第 i 块须从头逐块沿链遍历 | 查 FAT 表可直接定位第 i 块，**随机访问快** |
              | ==容错性== | 任一块的指针损坏，后续整条链**全部丢失** | FAT 表独立于数据块，单块损坏**不影响其他块**，且 FAT 可备份 |
              | ==空间利用率== | 每块要留出指针位，**降低单块数据容量** | 块内全用于数据，利用率高；代价是 FAT 表额外占内存 |
              | ==查找位置== | 指针分散在盘上各块，需多次访盘读块才能串链 | FAT 常驻内存，查链基本不访盘 |
              | ==典型系统== | 多用于教材原理说明，**实际较少单独使用** | 典型如 **FAT12 / FAT16 / FAT32** 文件系统 |
          - ==索引==：
            ==为每个文件建一张**索引块**，集中记录该文件所有盘块号==；
            ==优点：支持随机访问、无外部碎片、文件可很大==；
            ==缺点：小文件也占一个索引块、大文件需多级/链式索引==；
            ==典型如 UNIX 的 inode 多级索引==；
            ==当文件很大、单个索引块装不下全部盘块号时，有以下三种组织方式==：
            - ==链接方案（Unix 早期做法）==：
              ==若一个索引块放不下文件所有盘块号，就**用多个索引块，并把它们用指针链起来**（第一个索引块末尾指向第二个索引块……）==；
              ==访问时需顺序遍历索引块链才能定位目标盘块==；
              ==优点：实现简单、能支持任意大文件==；
              ==缺点：索引块本身离散、查找某块要沿链多次读盘、效率随文件增大而下降，且一个索引块损坏会丢失后续全部映射==
            - ==（链接方案图示）==：

              <svg xmlns="http://www.w3.org/2000/svg" width="720" height="400" viewBox="0 0 720 400" font-family="-apple-system, Segoe UI, sans-serif" font-size="13" style="background:#ffffff">
                <defs>
                  <marker id="arrL" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto">
                    <path d="M0,0 L8,3 L0,6 Z" fill="#444"/>
                  </marker>
                </defs>
                <rect x="0" y="0" width="720" height="400" fill="#ffffff"/>
                <rect x="280" y="18" width="160" height="38" rx="8" fill="#e3f2fd" stroke="#1e88e5" stroke-width="1.5"/>
                <text x="360" y="42" text-anchor="middle" fill="#0d47a1" font-weight="bold">FCB / 索引结点</text>
                <line x1="360" y1="56" x2="360" y2="86" stroke="#444" stroke-width="2" marker-end="url(#arrL)"/>

                <rect x="250" y="86" width="220" height="64" rx="6" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.5"/>
                <text x="360" y="106" text-anchor="middle" fill="#e65100" font-weight="bold">索引块 1</text>
                <text x="360" y="126" text-anchor="middle" fill="#e65100" font-size="11">盘块号: b0  b1  …  bk-1</text>
                <text x="360" y="142" text-anchor="middle" fill="#e65100" font-size="11">末尾指针 → 索引块 2</text>
                <line x1="360" y1="150" x2="360" y2="180" stroke="#444" stroke-width="2" marker-end="url(#arrL)"/>

                <rect x="250" y="180" width="220" height="64" rx="6" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.5"/>
                <text x="360" y="200" text-anchor="middle" fill="#e65100" font-weight="bold">索引块 2</text>
                <text x="360" y="220" text-anchor="middle" fill="#e65100" font-size="11">盘块号: bk  …  b2k-1</text>
                <text x="360" y="236" text-anchor="middle" fill="#e65100" font-size="11">末尾指针 → 索引块 3</text>
                <line x1="360" y1="244" x2="360" y2="274" stroke="#444" stroke-width="2" marker-end="url(#arrL)"/>

                <rect x="250" y="274" width="220" height="58" rx="6" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.5"/>
                <text x="360" y="296" text-anchor="middle" fill="#e65100" font-weight="bold">索引块 3 …</text>
                <text x="360" y="314" text-anchor="middle" fill="#e65100" font-size="11">盘块号: …  末尾指针 → NULL</text>

                <rect x="520" y="102" width="196" height="216" fill="#ffffff"/>
                <text x="540" y="118" fill="#444" font-size="12">每个索引块存一批</text>
                <text x="540" y="136" fill="#444" font-size="12">数据块号，末尾</text>
                <text x="540" y="154" fill="#444" font-size="12">再用指针链到</text>
                <text x="540" y="172" fill="#444" font-size="12">下一个索引块</text>
                <text x="540" y="300" fill="#888" font-size="11">查找需沿链逐块读盘</text>
              </svg>

            - ==多层索引（多级索引）==：
              ==采用**多级索引结构**：一级索引块中不直接存数据块号，而是存"二级索引块"的地址；二级索引块再存真正的数据块号（文件更大时可再加三级）==；
              ==访问需逐级查表（如二级索引需 2 次访盘定位）==；
              ==优点：逻辑清晰、**空间利用率高**，支持极大文件且地址连续可算==；
              ==缺点：小文件也要为其各级索引块开销、访问深层块需多次读索引，层数越多延迟越大==
            - ==（多层索引图示）==：

              <svg xmlns="http://www.w3.org/2000/svg" width="720" height="420" viewBox="0 0 720 420" font-family="-apple-system, Segoe UI, sans-serif" font-size="13" style="background:#ffffff">
                <defs>
                  <marker id="arrM" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto">
                    <path d="M0,0 L8,3 L0,6 Z" fill="#444"/>
                  </marker>
                </defs>
                <rect x="0" y="0" width="720" height="420" fill="#ffffff"/>
                <rect x="290" y="18" width="160" height="38" rx="8" fill="#e3f2fd" stroke="#1e88e5" stroke-width="1.5"/>
                <text x="370" y="42" text-anchor="middle" fill="#0d47a1" font-weight="bold">FCB / 索引结点</text>
                <line x1="370" y1="56" x2="370" y2="86" stroke="#444" stroke-width="2" marker-end="url(#arrM)"/>

                <rect x="270" y="86" width="200" height="54" rx="6" fill="#e8f5e9" stroke="#43a047" stroke-width="1.5"/>
                <text x="370" y="106" text-anchor="middle" fill="#1b5e20" font-weight="bold">一级索引块</text>
                <text x="370" y="126" text-anchor="middle" fill="#1b5e20" font-size="11">每项存二级索引块地址</text>

                <line x1="310" y1="140" x2="130" y2="186" stroke="#444" stroke-width="2" marker-end="url(#arrM)"/>
                <line x1="370" y1="140" x2="370" y2="186" stroke="#444" stroke-width="2" marker-end="url(#arrM)"/>
                <line x1="430" y1="140" x2="610" y2="186" stroke="#444" stroke-width="2" marker-end="url(#arrM)"/>

                <rect x="40" y="186" width="180" height="50" rx="6" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.5"/>
                <text x="130" y="206" text-anchor="middle" fill="#e65100" font-weight="bold">二级索引块 1</text>
                <text x="130" y="224" text-anchor="middle" fill="#e65100" font-size="11">盘块号 …</text>
                <rect x="280" y="186" width="180" height="50" rx="6" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.5"/>
                <text x="370" y="206" text-anchor="middle" fill="#e65100" font-weight="bold">二级索引块 2</text>
                <text x="370" y="224" text-anchor="middle" fill="#e65100" font-size="11">盘块号 …</text>
                <rect x="520" y="186" width="180" height="50" rx="6" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.5"/>
                <text x="610" y="206" text-anchor="middle" fill="#e65100" font-weight="bold">二级索引块 3</text>
                <text x="610" y="224" text-anchor="middle" fill="#e65100" font-size="11">盘块号 …</text>

                <line x1="130" y1="236" x2="130" y2="286" stroke="#444" stroke-width="1.5" marker-end="url(#arrM)"/>
                <line x1="370" y1="236" x2="370" y2="286" stroke="#444" stroke-width="1.5" marker-end="url(#arrM)"/>
                <line x1="610" y1="236" x2="610" y2="286" stroke="#444" stroke-width="1.5" marker-end="url(#arrM)"/>

                <rect x="60" y="286" width="140" height="40" rx="6" fill="#f3e5f5" stroke="#8e24aa" stroke-width="1.5"/>
                <text x="130" y="311" text-anchor="middle" fill="#4a148c" font-size="11">数据块 …</text>
                <rect x="300" y="286" width="140" height="40" rx="6" fill="#f3e5f5" stroke="#8e24aa" stroke-width="1.5"/>
                <text x="370" y="311" text-anchor="middle" fill="#4a148c" font-size="11">数据块 …</text>
                <rect x="540" y="286" width="140" height="40" rx="6" fill="#f3e5f5" stroke="#8e24aa" stroke-width="1.5"/>
                <text x="610" y="311" text-anchor="middle" fill="#4a148c" font-size="11">数据块 …</text>

                <rect x="120" y="344" width="500" height="26" fill="#ffffff"/>
                <text x="370" y="362" text-anchor="middle" fill="#888" font-size="11">一级索引块逐级引出多个二级索引块，二级索引块再指向真正的数据块</text>
              </svg>

            - ==混合索引（UNIX inode 典型方案）==：
              ==把"直接地址"与"多级间接地址"**混合**放在同一索引结点中==
              ==例如 UNIX inode 同时含：
              若干**直接地址**（直接指向数据块，小文件零额外开销）、
              **一次间接**地址（指向一层索引块）、
              **二次间接**地址（指向二层索引块）、
              甚至**三次间接**地址==；
              ==小文件走直接地址最快；大文件逐级走间接地址扩展==；
              ==优点：兼得直接访问的快与多层索引的大，小文件不浪费、大文件能扩展，是实际系统最优折中==；
              ==典型如 UNIX/Linux ext 系列文件系统的 inode 地址组织==
            - ==（混合索引图示 · UNIX inode）==：

              <svg xmlns="http://www.w3.org/2000/svg" width="760" height="340" viewBox="0 0 760 340" font-family="-apple-system, Segoe UI, sans-serif" font-size="13" style="background:#ffffff">
                <defs>
                  <marker id="arrH" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto">
                    <path d="M0,0 L8,3 L0,6 Z" fill="#444"/>
                  </marker>
                </defs>
                <rect x="0" y="0" width="760" height="340" fill="#ffffff" stroke="#e0e0e0" stroke-width="1"/>

                <!-- inode 结点 -->
                <rect x="30" y="40" width="250" height="210" rx="8" fill="#e3f2fd" stroke="#1e88e5" stroke-width="1.5"/>
                <text x="155" y="60" text-anchor="middle" fill="#0d47a1" font-weight="bold">索引结点 inode</text>
                <line x1="30" y1="72" x2="280" y2="72" stroke="#90caf9" stroke-width="1"/>
                <text x="42" y="98" fill="#0d47a1" font-size="12">直接地址 (×N)：</text>
                <text x="42" y="118" fill="#0d47a1" font-size="12">一次间接：</text>
                <text x="42" y="148" fill="#0d47a1" font-size="12">二次间接：</text>
                <text x="42" y="178" fill="#0d47a1" font-size="12">三次间接：</text>
                <line x1="30" y1="128" x2="280" y2="128" stroke="#bbdefb" stroke-width="1"/>
                <line x1="30" y1="158" x2="280" y2="158" stroke="#bbdefb" stroke-width="1"/>
                <line x1="30" y1="188" x2="280" y2="188" stroke="#bbdefb" stroke-width="1"/>
                <text x="42" y="208" fill="#90a4ae" font-size="10">（直接地址直接指向数据块；</text>
                <text x="42" y="224" fill="#90a4ae" font-size="10">间接层数越多支持文件越大）</text>

                <!-- 直接地址 -> 数据块 -->
                <line x1="280" y1="92" x2="340" y2="92" stroke="#444" stroke-width="2" marker-end="url(#arrH)"/>
                <rect x="340" y="72" width="120" height="40" rx="6" fill="#f3e5f5" stroke="#8e24aa" stroke-width="1.5"/>
                <text x="400" y="97" text-anchor="middle" fill="#4a148c" font-size="11">数据块</text>

                <!-- 一次间接 -> 一级索引块 -> 数据块 -->
                <line x1="280" y1="118" x2="340" y2="150" stroke="#444" stroke-width="2" marker-end="url(#arrH)"/>
                <rect x="340" y="130" width="130" height="42" rx="6" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.5"/>
                <text x="405" y="156" text-anchor="middle" fill="#e65100" font-weight="bold" font-size="11">一级索引块</text>
                <line x1="470" y1="151" x2="510" y2="151" stroke="#444" stroke-width="2" marker-end="url(#arrH)"/>
                <rect x="510" y="131" width="120" height="40" rx="6" fill="#f3e5f5" stroke="#8e24aa" stroke-width="1.5"/>
                <text x="570" y="156" text-anchor="middle" fill="#4a148c" font-size="11">数据块</text>

                <!-- 二次间接 -> 二级索引块 -> 一级索引块 -> 数据块 -->
                <line x1="280" y1="158" x2="340" y2="250" stroke="#444" stroke-width="2" marker-end="url(#arrH)"/>
                <rect x="340" y="230" width="130" height="42" rx="6" fill="#fff8e1" stroke="#f9a825" stroke-width="1.5"/>
                <text x="405" y="256" text-anchor="middle" fill="#f57f17" font-weight="bold" font-size="11">二级索引块</text>
                <line x1="470" y1="251" x2="510" y2="251" stroke="#444" stroke-width="2" marker-end="url(#arrH)"/>
                <rect x="510" y="231" width="130" height="40" rx="6" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.5"/>
                <text x="575" y="256" text-anchor="middle" fill="#e65100" font-size="11">一级索引块</text>
                <line x1="640" y1="251" x2="680" y2="251" stroke="#444" stroke-width="2" marker-end="url(#arrH)"/>
                <rect x="680" y="231" width="70" height="40" rx="6" fill="#f3e5f5" stroke="#8e24aa" stroke-width="1.5"/>
                <text x="715" y="256" text-anchor="middle" fill="#4a148c" font-size="11">数据</text>

                <rect x="170" y="300" width="420" height="26" fill="#ffffff"/>
                <text x="380" y="318" text-anchor="middle" fill="#888" font-size="11">小文件走直接地址零额外开销；大文件逐级经一次/二次/三次间接扩展</text>
              </svg>

          - ==三种文件物理结构对比总结==：

            | ==方式== | ==思想== | ==目录项内容（FCB 记什么）== | ==优点== | ==缺点== |
            | --- | --- | --- | --- | --- |
            | ==连续（顺序）分配== | 文件占有**一组连续磁盘块**，数据顺序连续存放 | ==起始块号 + 文件长度（块数）== | 顺序读写速度快、易直接定位、可据偏移直接算出块号（支持随机访问） | 易产生外部碎片、文件难以动态增长、删除/移动易留空洞 |
            | ==链接分配== | 文件各块用**指针**串成链、离散存放（隐式：指针在块内；显式：集中放 FAT 表） | ==起始块号 + 文件长度==（首块起即可沿链串出全部块） | 无外部碎片、易增删、文件可动态增长、支持离散存放；显式链接还能快速随机访问 | 隐式只能顺序访问、指针损坏则链断；指针占空间、降低块利用率；FAT 表占内存 |
            | ==索引分配== | 为每个文件建一张**索引块**，集中记录该文件所有盘块号（大文件用链接/多级/混合索引扩展） | ==索引块地址==（指向索引块，索引块再记录全部数据块号） | 支持随机访问、无外部碎片、文件可很大 | 小文件也浪费一个索引块；大文件需多级/链式索引，增加访盘与空间开销 |

      - ==空闲磁盘块进行管理（未分配块如何记录以供分配）==：
          - 存储空间的划分与初始化：
            ==磁盘在使用前要先**划分并初始化**为"文件卷"，
            再在卷内分出管理区与数据区，方能分配文件==：
            - ==文件卷（逻辑卷）的概念==：
              ==文件卷 = 磁盘（或分区）经格式化后的**可独立管理的逻辑存储单位**（又称逻辑卷 / 卷），一个物理盘可含多个卷==；
              ==卷是文件系统管理的"容器"，所有文件与目录都在某个卷内==
            - ==目录区与文件区==：
              ==每个卷再划分为两部分——
              **目录区**存放 FCB / 目录结构（记录文件名、地址、属性等元数据）；
              **文件区**存放文件的实际数据块==；==目录区与文件区可连续也可离散，系统通过目录区找到文件在文件区的位置==
          - 几种管理方法
            - ==空闲表法==：==用一张表记录每个连续空闲区的**起始块号+块数**==；==分配/回收时合并相邻空闲区==；==适合连续分配、但同连续文件的碎片问题==
            - ==位示图法（Bitmap）==：==用一比特位图表示每块"空闲/已用"，0/1 标记==；==优点：紧凑、易找连续空闲块、常驻内存查找快==；==最常用==
            - ==空闲链表法==：==把所有空闲块链成链表==；==分配时从链上取、回收时挂回==；
              ==实现简单，但需磁盘 I/O 遍历==；==按链中结点粒度分两种，注意区别==：
              - ==空闲盘块链（以"块"为最小单位）==：
                ==链表中**每个结点就是一个空闲盘块**，结点里只存"指向下一个空闲块"的指针==；
                ==分配一次取走一整块、回收一次挂回一整块==；
                ==粒度最细、最灵活，但空闲块多时链很长、遍历慢==
              - ==空闲盘区链（以"盘区"为最小单位）==：
                ==链表中**每个结点是一段连续的空闲盘区**，结点里存"本盘区的起始块号 + 块数 + 下一段指针"==；
                ==分配时从某盘区切出所需块数（剩余部分更新该盘区结点、为 0 则删结点）；
                回收时若与已有盘区相邻就合并、否则新建结点==；
                ==粒度较粗、链更短、更省遍历、且天然利于分配连续空间，但要处理合并/切割==
            - ==成组链接法==：
              ==UNIX 改进方案：把空闲块**分组**，
              每组首块存"本组块号+下一组指针"，兼顾位示图紧凑与链表灵活==；
              ==分配/回收只需改少量块、效率高==
              - ==基本结构（分组 + 链）==：
                ==把空闲盘块按固定大小（如每组 100 块）分成若干组==；
                ==除最后一组外，每个组的**第一个块**作为"组长块"，它里面存放（a）本组其余空闲块的块号列表、（b）指向下一组组长块的指针==；
                ==最后一组的组长块里只存块号列表、下一组指针为空==；
                ==系统用一个专用变量记住"当前组（第一组）的组长块号"==；
                ==这样所有组像链表一样串起来，但每组内部是紧凑的块号数组，兼具链表灵活与位示图紧凑==
              - ==如何分配一块==：
                ==查当前组（第一组）的组长块：若组里还有空闲块，直接从"块号列表"里取出一个块号即可（不必访问下一组）==；
                ==当本组块被取光（列表为空）时，就按组长块里的"下一组指针"把下一组的组长块读入、成为新的当前组，原组长块本身也被分配出去==；
                ==典型从"栈顶"取块，平均每次分配只需 1 次访盘==
              - ==如何分配连续空闲空间==：
                ==成组链接以块为单位分配，但可连续从同一组依次取多个相邻块号，
                从而也能满足连续分配需求（只是不能像盘区链那样保证整段预连续，需按组就地取）==
              - ==如何回收一块==：
                ==把归还块号加入"当前组"的块号列表==；
                ==若当前组已满（达到每组上限），则先把当前组长块自身作为数据写回磁盘、其内容变为"新组"，
                再让该归还块成为新组的第一个块、并以"下一组指针"指向旧组长块，形成新的一组==；
                ==回收同样平均只需 1 次访盘，且自然处理分组与衔接，无需像位示图那样整表扫、也不像普通链表那样长链遍历==

              - ==（成组链接法结构图示）==：

                <svg xmlns="http://www.w3.org/2000/svg" width="720" height="420" viewBox="0 0 720 420" font-family="-apple-system, Segoe UI, sans-serif" font-size="13" style="background:#ffffff">
                  <defs>
                    <marker id="arrG" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto">
                      <path d="M0,0 L8,3 L0,6 Z" fill="#444"/>
                    </marker>
                  </defs>
                  <rect x="0" y="0" width="720" height="420" fill="#ffffff" stroke="#e0e0e0" stroke-width="1"/>

                  <!-- 当前组变量 -->
                  <rect x="40" y="20" width="190" height="40" rx="8" fill="#e3f2fd" stroke="#1e88e5" stroke-width="1.5"/>
                  <text x="135" y="45" text-anchor="middle" fill="#0d47a1" font-weight="bold">当前组（系统变量）</text>
                  <line x1="135" y1="60" x2="135" y2="98" stroke="#444" stroke-width="2" marker-end="url(#arrG)"/>

                  <!-- 组长块1 -->
                  <rect x="40" y="98" width="190" height="150" rx="6" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.5"/>
                  <text x="135" y="120" text-anchor="middle" fill="#e65100" font-weight="bold">组长块 1</text>
                  <line x1="40" y1="130" x2="230" y2="130" stroke="#fbc171" stroke-width="1"/>
                  <text x="135" y="150" text-anchor="middle" fill="#e65100" font-size="11">块号列表: b1 b2 b3 … b99</text>
                  <text x="135" y="170" text-anchor="middle" fill="#e65100" font-size="11">（本组其余空闲块号）</text>
                  <text x="135" y="200" text-anchor="middle" fill="#e65100" font-size="11">下一组指针 → 组长块 2</text>

                  <line x1="230" y1="173" x2="265" y2="173" stroke="#444" stroke-width="2" marker-end="url(#arrG)"/>

                  <!-- 组长块2 -->
                  <rect x="265" y="98" width="190" height="150" rx="6" fill="#fff3e0" stroke="#fb8c00" stroke-width="1.5"/>
                  <text x="360" y="120" text-anchor="middle" fill="#e65100" font-weight="bold">组长块 2</text>
                  <line x1="265" y1="130" x2="455" y2="130" stroke="#fbc171" stroke-width="1"/>
                  <text x="360" y="150" text-anchor="middle" fill="#e65100" font-size="11">块号列表: c1 c2 c3 … c99</text>
                  <text x="360" y="170" text-anchor="middle" fill="#e65100" font-size="11">（本组其余空闲块号）</text>
                  <text x="360" y="200" text-anchor="middle" fill="#e65100" font-size="11">下一组指针 → 组长块 3</text>

                  <line x1="455" y1="173" x2="490" y2="173" stroke="#444" stroke-width="2" marker-end="url(#arrG)"/>

                  <!-- 组长块3（最后一组） -->
                  <rect x="490" y="98" width="190" height="150" rx="6" fill="#fff8e1" stroke="#f9a825" stroke-width="1.5"/>
                  <text x="585" y="120" text-anchor="middle" fill="#f57f17" font-weight="bold">组长块 3（最后一组）</text>
                  <line x1="490" y1="130" x2="680" y2="130" stroke="#f9d17a" stroke-width="1"/>
                  <text x="585" y="150" text-anchor="middle" fill="#f57f17" font-size="11">块号列表: d1 d2 d3 …</text>
                  <text x="585" y="170" text-anchor="middle" fill="#f57f17" font-size="11">（本组其余空闲块号）</text>
                  <text x="585" y="200" text-anchor="middle" fill="#f57f17" font-size="11">下一组指针: 空(NULL)</text>

                  <rect x="70" y="290" width="580" height="26" fill="#ffffff"/>
                  <text x="360" y="308" text-anchor="middle" fill="#888" font-size="11">每组组长块存"本组块号列表 + 下一组指针"，组与组像链表一样串起来；当前组取空时下一组组长块成为新当前组</text>

                  <text x="135" y="372" text-anchor="middle" fill="#888" font-size="10">分配：从当前组列表取块；回收：块号加回当前组，满则新建一组</text>
                </svg>
            - ==空闲磁盘块管理方法总结==：
              | ==方法== | ==如何记录 / 组织空闲块== | ==如何分配磁盘块== | ==如何回收磁盘块== |
              | --- | --- | --- | --- |
              | ==空闲表法== | 用一张表记录每个**连续空闲区**的「起始块号 + 块数」 | 按请求大小查表，从某空闲区取出所需块数，剩余部分更新表项 | 把归还区作为新空闲区插入表中，并与相邻空闲区**合并**（改表项） |
              | ==位示图法== | 用一比特位图，第 i 位对应第 i 块，**0=空闲、1=已用** | 扫描位图找 0 位（可连续可离散），置 1 并据位号算出盘块号 | 把对应位的 1 改回 0 即可，简单直接 |
              | ==空闲链表法== | 所有空闲块用指针**链成链表**（空闲盘块链 / 空闲盘区链） | 从链表头取下所需块（或一组块） | 把回收块挂回链表头/尾，改指针即可 |
              | ==成组链接法== | 空闲块**分组**，每组首块存「本组块号列表 + 下一组指针」（UNIX 方式） | 从当前组取块；当前组取空时，按首块指针**跳到下一组**继续取 | 回收时挂回当前组；组满则新建一组并由首块记录新组指针 |
    - 输入输出（I/O）管理
      - ==分类（按不同角度对 I/O 设备归类）==
        - ==按使用特性分类==
          - ==存储设备==：==外存，如磁盘、磁带，用于存放信息（断电不丢失）==
          - ==I/O 设备（人机交互设备）==：
            - ==输入设备==：==键盘、鼠标、扫描仪等，把外部信息送入计算机==
            - ==输出设备==：==显示器、打印机等，把结果呈现给人==
            - ==交互式设备==：==终端，既可输入又可输出==
          - ==网络设备（通信设备）==：==网卡、调制解调器等，用于计算机之间通过网络交换信息（如以太网卡、无线网卡）==
        - ==按传输速率分类==
          - ==低速设备==：==键盘、鼠标，每秒几~几百字节==
          - ==中速设备==：==行式打印机、激光打印机，每秒几千~几万字节==
          - ==高速设备==：==磁盘、光盘，每秒数百 KB 以上==
        - ==按信息交换单位分类==
          - ==块设备==：==以固定大小数据块为单位交换，如磁盘，可寻址、常配 DMA、独立 I/O==
          - ==字符设备==：==以字符为单位、不可寻址、常中断驱动，如打印机、串口、鼠标==
      - ==I/O 控制器（设备控制器）==
        - 功能
          - 接受识别CPU发出的命令（==命令译码，把指令转为设备动作==）
          - 向CPU报告设备的状态（==就绪/忙/出错等状态写入状态寄存器==）
          - 数据交换（==在 CPU 与设备间暂存、缓冲、传送数据==）
          - 地址识别（==识别 I/O 端口/寄存器地址，路由到对应寄存器==）
        - 组成
          - CPU与控制器的接口（==数据/控制/状态寄存器，供 CPU 读写==）
          - I/O逻辑（==内部控制与译码电路，协调命令、时序与中断==）
          - 控制器与设备的接口（==信号转换与电气匹配，连接具体设备==）
        - 编址
          - ==内存映射 I/O==：==把控制器寄存器映射到内存地址空间，CPU 用普通访存指令（load/store）读写，不区分内存与 I/O==（==优点：指令通用；缺点：占用内存地址、Cache 一致性需注意==）
          - ==独立编址 I/O（I/O 端口）==：==控制器寄存器使用独立 I/O 地址空间，CPU 用专用指令（IN / OUT）访问==（==优点：不占内存空间、地址线少；缺点：需专用指令==）
      - ==I/O 控制方式==（==按 CPU 介入递减==，==与计组的 I/O 方式一致，OS 层侧重管理与缓冲==）

        | ==方式== | ==完成一次读写操作的流程== | ==CPU 干预的频率== | ==数据传送调度单位== | ==数据的流向== | ==主要优缺点== |
        | --- | --- | --- | --- | --- | --- |
        | ==程序查询方式== | ==发命令→CPU 循环轮询状态寄存器→就绪才传送→传送完再查== | ==极高（传送全程忙等，每个字节都干预）== | ==每次一个字/字节== | ==设备 ⇄ CPU 寄存器 ⇄ 内存（经 CPU 中转）== | ==优：实现简单、实时可控；缺：CPU 利用率最低、并行度差== |
        | ==程序中断方式== | ==发 I/O 请求→CPU 转去执行别的进程→设备就绪发中断→CPU 转中断处理程序传数据== | ==高（每次传一个字/块都中断一次 CPU）== | ==每次一个字/一块== | ==设备 ⇄ CPU 寄存器 ⇄ 内存（仍经 CPU 中转）== | ==优：CPU 不必忙等、利用率提升；缺：每字中断、上下文切换开销大== |
        | ==DMA 方式== | ==CPU 设好内存起址/块数/方向→DMA 控制器接管总线批量传→整块传完发一次中断== | ==低（仅起始设置与结束中断，中间不干预）== | ==每次一块（多个连续字）== | ==设备 ⇄ 内存（直接，不经 CPU 中转）== | ==优：CPU 基本解放、块传送高效；缺：仍需 CPU 初始化、仅连续块== |
        | ==通道方式== | ==CPU 发 I/O 指令→通道执行通道程序独立管多台设备→完成一批 I/O 才中断 CPU== | ==极低（仅启动与整批结束中断）== | ==每次一批（多块/多设备）== | ==设备 ⇄ 内存（通道独立调度，不经 CPU）== | ==优：CPU 介入最少、并行度最高、可同时管多设备；缺：硬件成本高、结构复杂== |
      - ==I/O 核心子系统==
        - 中间三层
          - ==I/O 调度==：==对多个进程的 I/O 请求排队并决定服务顺序，改善系统整体性能==（==目标：高吞吐、公平、低响应时间；常用算法：FCFS、SSTF/SCAN 等磁盘调度、优先级调度==）
          - ==设备保护==：==防止进程越权访问设备，像文件保护一样基于"所有者/权限"做检查==（==系统按逻辑设备号鉴权，无权限的进程访问设备时被拒绝，避免互相干扰或破坏==）
          - 设备独立性软件，==设备分配==：
            - ==设备分配时应该考虑的因素==
              - ==设备固有属性==（==按是否可同时被多个进程使用分类，决定分配策略==）
                - ==独占设备==：==同一时刻只能分配给一个进程，如打印机、磁带机==（==分配策略：独占使用，用完释放；易造成等待==）
                - ==共享设备==：==可让多个进程"交替/并发"使用、宏观共享，如磁盘==（==分配策略：按请求调度，I/O 调度算法决定服务顺序==）
                - ==虚拟设备==：==用 SPOOLing 把独占设备"虚拟"成可共享的逻辑设备，如假脱机打印队列==（==分配策略：进程只往磁盘队列写，后台慢慢消费，无人真正独占物理设备==）
              - ==设备分配算法==：==常用先来先服务 FCFS、或按进程优先级调度==
              - ==分配的安全性==（==指分配设备后进程是否会长期持有资源而引发死锁==）
                - ==安全方式==：==进程申请到设备后立即启动 I/O 并阻塞等待，不长期持有、用完即放，不会形成环路等待==（==不会死锁，但设备可能短暂闲置==）
                - ==不安全方式==：==进程保留已分配的设备、继续申请别的设备（可能持有多台资源），效率高但一旦形成循环等待就会死锁==（==需配合死锁预防/避免，如有序分配、静态分配==）
              - ==设备独立性（无关性）==：==用户用逻辑设备名申请，系统再映射到具体物理设备，便于换硬件、灵活调度==
            - ==静态分配和动态分配==
              - ==静态分配==：==进程运行前一次性分配它所需的全部设备，运行结束才全部释放==（==优点：绝不会死锁；缺点：设备长期闲置、利用率低==）
              - ==动态分配==：==进程运行中按需要逐步申请/释放设备==（==优点：设备利用率高；缺点：可能因循环等待导致死锁，需配预防/避免策略==）
            - ==设备分配管理中的数据结构==（==四类表逐级指向==）
              - ==系统设备表 SDT==：==登记系统全部设备，每项含设备类型/标识符/状态/驱动程序入口，并指向该设备的 DCT==
              - ==设备控制表 DCT==：==每个设备一张，含设备类型/标识符、设备状态（忙/闲）、指向 COCT 的控制器指针、重复执行次数、中断向量号==
              - ==控制器控制表 COCT==：==每个控制器一张，含控制器状态、指向 CHCT 的通道指针、等待队列==
              - ==通道控制表 CHCT==：==每个通道一张，含通道状态、等待队列==（==SDT→DCT→COCT→CHCT 形成"设备—控制器—通道"的隶属链==）

                <svg width="920" height="300" viewBox="0 0 920 300" style="background:#ffffff" xmlns="http://www.w3.org/2000/svg">
                  <rect x="0" y="0" width="920" height="300" fill="#ffffff"/>
                  <rect x="20" y="30" width="190" height="240" rx="6" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/>
                  <rect x="20" y="30" width="190" height="28" rx="6" fill="#1565c0"/>
                  <text x="115" y="49" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="bold">系统设备表 SDT</text>
                  <text x="32" y="82" fill="#0d47a1" font-size="11">设备类型</text>
                  <text x="32" y="112" fill="#0d47a1" font-size="11">设备标识符</text>
                  <text x="32" y="142" fill="#0d47a1" font-size="11">设备状态（忙 / 闲）</text>
                  <text x="32" y="172" fill="#0d47a1" font-size="11">驱动程序入口</text>
                  <text x="32" y="202" fill="#0d47a1" font-size="11">→ 指向 DCT</text>
                  <text x="32" y="248" fill="#888" font-size="10">（系统全部设备）</text>
                  <path d="M210 200 L244 200" stroke="#444" stroke-width="2" fill="none"/>
                  <path d="M244 200 L236 196 L236 204 Z" fill="#444"/>
                  <rect x="250" y="30" width="190" height="240" rx="6" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/>
                  <rect x="250" y="30" width="190" height="28" rx="6" fill="#1565c0"/>
                  <text x="345" y="49" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="bold">设备控制表 DCT</text>
                  <text x="262" y="82" fill="#0d47a1" font-size="11">设备类型</text>
                  <text x="262" y="112" fill="#0d47a1" font-size="11">设备标识符</text>
                  <text x="262" y="142" fill="#0d47a1" font-size="11">设备状态（忙 / 闲）</text>
                  <text x="262" y="172" fill="#0d47a1" font-size="11">重复执行次数</text>
                  <text x="262" y="202" fill="#0d47a1" font-size="11">中断向量号</text>
                  <text x="262" y="232" fill="#0d47a1" font-size="11">→ 指向 COCT</text>
                  <text x="262" y="248" fill="#888" font-size="10">（每设备一张）</text>
                  <path d="M440 232 L474 200" stroke="#444" stroke-width="2" fill="none"/>
                  <path d="M474 200 L466 196 L466 204 Z" fill="#444"/>
                  <rect x="480" y="30" width="190" height="240" rx="6" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/>
                  <rect x="480" y="30" width="190" height="28" rx="6" fill="#1565c0"/>
                  <text x="575" y="49" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="bold">控制器控制表 COCT</text>
                  <text x="492" y="82" fill="#0d47a1" font-size="11">控制器状态（忙 / 闲）</text>
                  <text x="492" y="112" fill="#0d47a1" font-size="11">等待队列</text>
                  <text x="492" y="142" fill="#0d47a1" font-size="11">→ 指向 CHCT</text>
                  <text x="492" y="248" fill="#888" font-size="10">（每控制器一张）</text>
                  <path d="M670 140 L704 140" stroke="#444" stroke-width="2" fill="none"/>
                  <path d="M704 140 L696 136 L696 144 Z" fill="#444"/>
                  <rect x="710" y="30" width="190" height="240" rx="6" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/>
                  <rect x="710" y="30" width="190" height="28" rx="6" fill="#1565c0"/>
                  <text x="805" y="49" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="bold">通道控制表 CHCT</text>
                  <text x="722" y="82" fill="#0d47a1" font-size="11">通道状态（忙 / 闲）</text>
                  <text x="722" y="112" fill="#0d47a1" font-size="11">等待队列</text>
                  <text x="722" y="248" fill="#888" font-size="10">（每通道一张）</text>
                  <rect x="70" y="278" width="780" height="18" fill="#ffffff"/>
                  <text x="460" y="292" text-anchor="middle" fill="#888" font-size="11">SDT → DCT → COCT → CHCT 构成"设备—控制器—通道"逐级隶属链</text>
                </svg>
            - ==设备分配的步骤==（==自底向上逐层申请：设备→控制器→通道，都空闲才成功==）
              - ==① 查 SDT/DCT==：==按逻辑设备名在 SDT 找到对应 DCT，看设备是否空闲；忙则把进程 PCB 挂入该设备等待队列==
              - ==② 分配控制器==：==由 DCT 找到 COCT，查控制器空闲否；忙则等待，否则分配并置忙==
              - ==③ 分配通道==：==由 COCT 找到 CHCT，查通道空闲否；忙则等待，否则分配并置忙==
              - ==④ 启动 I/O==：==三层资源都到手后，将命令与参数写入设备控制器，启动本次 I/O==
            - ==设备分配步骤的改进方法==（==原"设备→控制器→通道"顺序易形成环路等待死锁==）
              - ==逆序分配==：==改为"先分配通道→再控制器→最后设备"的自顶向下顺序，减少形成环的可能==
              - ==按固定序申请（有序分配）==：==给所有设备类型编号，要求进程按编号递增顺序申请资源，破坏"环路等待"条件，预防死锁==
              - ==改用静态分配==：==运行前一次性分齐所需设备，从根上避免运行期争用死锁==（==代价是利用率下降==）
          - 设备独立性软件，==缓冲技术==（==缓解 CPU 与 I/O 速度不匹配、减少对 CPU 中断次数、提高并行度==）
            - ==引入原因==：==CPU 与 I/O 设备速度悬殊，若 CPU 每产生/消费一块数据都必须等慢速设备，CPU 大量空闲==；==在内存开一块"缓冲"暂存，让 CPU 与设备可部分并行==
            - ==单缓冲==：==系统在主存开一块缓冲==（==典型流程：设备→缓冲→CPU 顺序交替；任一时刻 CPU 与设备只有一个在工作，并行度有限；常用于低速字符设备==）

              <svg width="640" height="240" viewBox="0 0 640 240" style="background:#ffffff" xmlns="http://www.w3.org/2000/svg">
                <rect x="0" y="0" width="640" height="240" fill="#ffffff"/>
                <rect x="30" y="90" width="120" height="60" rx="6" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/>
                <text x="90" y="125" text-anchor="middle" fill="#0d47a1" font-size="13" font-weight="bold">I/O 设备</text>
                <rect x="260" y="90" width="120" height="60" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
                <text x="320" y="120" text-anchor="middle" fill="#e65100" font-size="13" font-weight="bold">单块缓冲</text>
                <text x="320" y="138" text-anchor="middle" fill="#888" font-size="10">（主存）</text>
                <rect x="490" y="90" width="120" height="60" rx="6" fill="#e8f5e9" stroke="#2e7d32" stroke-width="1.5"/>
                <text x="550" y="125" text-anchor="middle" fill="#1b5e20" font-size="13" font-weight="bold">CPU</text>
                <path d="M150 110 L256 110" stroke="#444" stroke-width="2" fill="none"/>
                <path d="M256 110 L248 106 L248 114 Z" fill="#444"/>
                <path d="M380 110 L486 110" stroke="#444" stroke-width="2" fill="none"/>
                <path d="M486 110 L478 106 L478 114 Z" fill="#444"/>
                <rect x="30" y="180" width="580" height="20" fill="#ffffff"/>
                <text x="320" y="196" text-anchor="middle" fill="#888" font-size="11">阶段1：设备→缓冲；阶段2：缓冲→CPU（两者顺序交替，不能真正并行）</text>
              </svg>

              <svg width="640" height="180" viewBox="0 0 640 180" style="background:#ffffff" xmlns="http://www.w3.org/2000/svg">
                <rect x="0" y="0" width="640" height="180" fill="#ffffff"/>
                <rect x="40" y="10" width="560" height="22" fill="#ffffff"/>
                <text x="320" y="27" text-anchor="middle" fill="#444" font-size="13" font-weight="bold">单缓冲工作时序（设备与 CPU 顺序交替，无重叠）</text>
                <text x="60" y="68" fill="#1565c0" font-size="12">设备</text>
                <rect x="120" y="55" width="180" height="20" fill="#bbdefb" stroke="#1565c0"/>
                <text x="210" y="70" text-anchor="middle" fill="#0d47a1" font-size="10">设备→缓冲（第一批）</text>
                <rect x="300" y="55" width="180" height="20" fill="#eeeeee" stroke="#bbb"/>
                <text x="390" y="70" text-anchor="middle" fill="#888" font-size="10">空闲（等 CPU）</text>
                <rect x="480" y="55" width="120" height="20" fill="#bbdefb" stroke="#1565c0"/>
                <text x="540" y="70" text-anchor="middle" fill="#0d47a1" font-size="10">→缓冲</text>
                <text x="60" y="100" fill="#2e7d32" font-size="12">CPU</text>
                <rect x="120" y="87" width="180" height="20" fill="#eeeeee" stroke="#bbb"/>
                <text x="210" y="102" text-anchor="middle" fill="#888" font-size="10">空闲（等设备）</text>
                <rect x="300" y="87" width="180" height="20" fill="#c8e6c9" stroke="#2e7d32"/>
                <text x="390" y="102" text-anchor="middle" fill="#1b5e20" font-size="10">缓冲→CPU（第一批）</text>
                <rect x="480" y="87" width="120" height="20" fill="#c8e6c9" stroke="#2e7d32"/>
                <text x="540" y="102" text-anchor="middle" fill="#1b5e20" font-size="10">→CPU</text>
                <rect x="40" y="130" width="560" height="18" fill="#ffffff"/>
                <text x="320" y="144" text-anchor="middle" fill="#888" font-size="10">设备忙时 CPU 闲、CPU 忙时设备闲，任一时段只有一个在工作（灰=空闲）</text>
                <rect x="40" y="152" width="560" height="18" fill="#ffffff"/>
                <text x="320" y="166" text-anchor="middle" fill="#444" font-size="11" font-weight="bold">结论：单缓冲两段不重叠，整段耗时 = 设备时间 + CPU 时间</text>
              </svg>
            - ==双缓冲==：==开两块缓冲交替使用==（==一块被 CPU 读时，另一块可被设备填充，CPU 与设备可真正并行；提高吞吐，但仍限于一对生产/消费者的简单场景==）

              <svg width="640" height="300" viewBox="0 0 640 300" style="background:#ffffff" xmlns="http://www.w3.org/2000/svg">
                <rect x="0" y="0" width="640" height="300" fill="#ffffff"/>
                <rect x="40" y="10" width="560" height="22" fill="#ffffff"/>
                <text x="320" y="27" text-anchor="middle" fill="#444" font-size="13" font-weight="bold">工作时序对比：单缓冲（上） vs 双缓冲（下）</text>
                <text x="20" y="68" fill="#0d47a1" font-size="12" font-weight="bold">单</text>
                <text x="60" y="68" fill="#1565c0" font-size="12">设备</text>
                <rect x="120" y="55" width="120" height="20" fill="#bbdefb" stroke="#1565c0"/>
                <text x="180" y="70" text-anchor="middle" fill="#0d47a1" font-size="10">设备→缓冲</text>
                <rect x="240" y="55" width="120" height="20" fill="#eeeeee" stroke="#bbb"/>
                <rect x="360" y="55" width="120" height="20" fill="#bbdefb" stroke="#1565c0"/>
                <text x="420" y="70" text-anchor="middle" fill="#0d47a1" font-size="10">设备→缓冲</text>
                <text x="60" y="100" fill="#2e7d32" font-size="12">CPU</text>
                <rect x="120" y="87" width="120" height="20" fill="#eeeeee" stroke="#bbb"/>
                <rect x="240" y="87" width="120" height="20" fill="#c8e6c9" stroke="#2e7d32"/>
                <text x="300" y="102" text-anchor="middle" fill="#1b5e20" font-size="10">缓冲→CPU</text>
                <rect x="360" y="87" width="120" height="20" fill="#eeeeee" stroke="#bbb"/>
                <rect x="120" y="118" width="360" height="14" fill="#ffffff"/>
                <text x="320" y="129" text-anchor="middle" fill="#888" font-size="10">单缓冲：设备忙完 CPU 才忙，两段不重叠（灰=空闲）</text>
                <text x="20" y="172" fill="#0d47a1" font-size="12" font-weight="bold">双</text>
                <text x="60" y="172" fill="#1565c0" font-size="12">设备</text>
                <rect x="120" y="159" width="120" height="20" fill="#bbdefb" stroke="#1565c0"/>
                <text x="180" y="174" text-anchor="middle" fill="#0d47a1" font-size="10">→缓冲A</text>
                <rect x="240" y="159" width="120" height="20" fill="#bbdefb" stroke="#1565c0"/>
                <text x="300" y="174" text-anchor="middle" fill="#0d47a1" font-size="10">→缓冲B</text>
                <rect x="360" y="159" width="120" height="20" fill="#bbdefb" stroke="#1565c0"/>
                <text x="420" y="174" text-anchor="middle" fill="#0d47a1" font-size="10">→缓冲A</text>
                <text x="60" y="204" fill="#2e7d32" font-size="12">CPU</text>
                <rect x="120" y="191" width="120" height="20" fill="#eeeeee" stroke="#bbb"/>
                <rect x="240" y="191" width="120" height="20" fill="#c8e6c9" stroke="#2e7d32"/>
                <text x="300" y="206" text-anchor="middle" fill="#1b5e20" font-size="10">读缓冲A</text>
                <rect x="360" y="191" width="120" height="20" fill="#c8e6c9" stroke="#2e7d32"/>
                <text x="420" y="206" text-anchor="middle" fill="#1b5e20" font-size="10">读缓冲B</text>
                <rect x="120" y="222" width="360" height="14" fill="#ffffff"/>
                <text x="320" y="233" text-anchor="middle" fill="#888" font-size="10">双缓冲：设备填 B 的同时 CPU 读 A，两段重叠并行</text>
                <rect x="40" y="248" width="560" height="20" fill="#ffffff"/>
                <text x="320" y="263" text-anchor="middle" fill="#444" font-size="11" font-weight="bold">结论：同样 2 批数据，双缓冲总耗时明显短于单缓冲</text>
              </svg>
            - ==循环缓冲==：
              ==多个大小相等的缓冲块首尾连成环==
              （==设 in/out 指针循环复用，适合生产者—消费者速度不均、需连续流式传输的场景，如音频/视频采集==）
              - ==生产者—消费者约束（取/填的正确规则）==：
                ==循环缓冲本质是"有界缓冲"的 PV 同步问题，关键不是"满了才取、空了才填"，而是==：
                - ==取数据（消费者，如 CPU / 读进程）==：==只要缓冲区"非空"（有已填好的数据块）就能取，不必等填满；取走后该块变为空、可供生产者再填==
                - ==填数据（生产者，如 I/O 设备 / 写进程）==：==只要缓冲区"非满"（还有空块）就能填，不必等清空；填满一块后该块变为"满"、可供消费者取==
                - ==两个等待条件==：==缓冲区"空"（无数据）时消费者阻塞等待 full 信号==；==缓冲区"满"（无空块）时生产者阻塞等待 empty 信号==（==用 empty / full 两个信号量 + 互斥量实现，避免同时改指针==）
                - ==常见误解澄清==：=="缓冲区满了才可以取数据、空了才可以填数据"只对单/双缓冲（一块=一个数据块）近似成立；多块成环时是"边填边取、部分重叠"，绝不傻等彻底满/彻底空==
            - ==缓冲池==：
              ==系统维持一个由多个空闲缓冲块组成、供多进程共享的缓冲队列==
              （==进程按需从池中取块、用完归还，统一管理、利用率最高；常用于多进程并发 I/O 的通用系统==）
              - ==三类队列==：
                ==缓冲池把所有缓冲块按状态挂在三条队列上==：
                ==① 空缓冲队列 emq（全空闲，待分配）==、
                ==② 输入队列 inq（装满输入数据、待进程取走）==、
                ==③ 输出队列 outq（装满输出数据、待设备取走）==
              - ==工作缓冲区（工作区）==：
                ==进程并不直接操作队列里的缓冲块，而是从队列取一个块、挂到"工作缓冲区"使用，用完再归还队列==；
                ==按用途分四种==：
                ==收容输入 hin（设备→缓冲，写入 inq）==、
                ==提取输入 sin（进程从 inq 取块读数据）==、
                ==收容输出 hout（进程写数据→缓冲，写入 outq）==、
                ==提取输出 sout（设备从 outq 取块输出）==

                <svg width="700" height="320" viewBox="0 0 700 320" style="background:#ffffff" xmlns="http://www.w3.org/2000/svg">
                  <rect x="0" y="0" width="700" height="320" fill="#ffffff"/>

                  <!-- 缓冲池标题 -->
                  <rect x="250" y="14" width="200" height="26" rx="6" fill="#ede7f6" stroke="#5e35b1" stroke-width="1.5"/>
                  <text x="350" y="32" text-anchor="middle" fill="#4a148c" font-size="13" font-weight="bold">缓冲池（多块共享）</text>

                  <!-- 三条队列 -->
                  <rect x="40" y="70" width="180" height="40" rx="6" fill="#e8f5e9" stroke="#2e7d32" stroke-width="1.5"/>
                  <text x="130" y="95" text-anchor="middle" fill="#1b5e20" font-size="12" font-weight="bold">空缓冲队列 emq</text>
                  <rect x="260" y="70" width="180" height="40" rx="6" fill="#fff3e0" stroke="#e65100" stroke-width="1.5"/>
                  <text x="350" y="95" text-anchor="middle" fill="#e65100" font-size="12" font-weight="bold">输入队列 inq</text>
                  <rect x="480" y="70" width="180" height="40" rx="6" fill="#e3f2fd" stroke="#1565c0" stroke-width="1.5"/>
                  <text x="570" y="95" text-anchor="middle" fill="#0d47a1" font-size="12" font-weight="bold">输出队列 outq</text>

                  <!-- 四个工作缓冲区 -->
                  <rect x="60" y="150" width="180" height="40" rx="6" fill="#fce4ec" stroke="#c2185b" stroke-width="1.5"/>
                  <text x="150" y="175" text-anchor="middle" fill="#880e4f" font-size="12" font-weight="bold">收容输入 hin</text>
                  <rect x="460" y="150" width="180" height="40" rx="6" fill="#fce4ec" stroke="#c2185b" stroke-width="1.5"/>
                  <text x="550" y="175" text-anchor="middle" fill="#880e4f" font-size="12" font-weight="bold">提取输入 sin</text>
                  <rect x="60" y="220" width="180" height="40" rx="6" fill="#e0f7fa" stroke="#00838f" stroke-width="1.5"/>
                  <text x="150" y="245" text-anchor="middle" fill="#006064" font-size="12" font-weight="bold">收容输出 hout</text>
                  <rect x="460" y="220" width="180" height="40" rx="6" fill="#e0f7fa" stroke="#00838f" stroke-width="1.5"/>
                  <text x="550" y="245" text-anchor="middle" fill="#006064" font-size="12" font-weight="bold">提取输出 sout</text>

                  <!-- 外部角色 -->
                  <rect x="290" y="150" width="120" height="40" rx="6" fill="#fffde7" stroke="#f9a825" stroke-width="1.5"/>
                  <text x="350" y="175" text-anchor="middle" fill="#f57f17" font-size="12" font-weight="bold">进程（CPU）</text>

                  <!-- 箭头：设备→hin→inq -->
                  <path d="M350 110 L150 150" stroke="#444" stroke-width="1.6" fill="none"/>
                  <path d="M150 150 L156 147 L156 153 Z" fill="#444"/>
                  <path d="M240 150 L262 110" stroke="#444" stroke-width="1.6" fill="none"/>
                  <path d="M262 110 L257 112 L255 106 Z" fill="#444"/>
                  <!-- inq→sin→进程 -->
                  <path d="M350 110 L550 150" stroke="#444" stroke-width="1.6" fill="none"/>
                  <path d="M550 150 L544 147 L544 153 Z" fill="#444"/>
                  <path d="M460 175 L412 175" stroke="#444" stroke-width="1.6" fill="none"/>
                  <path d="M412 175 L420 171 L420 179 Z" fill="#444"/>
                  <!-- 进程→hout→outq -->
                  <path d="M290 200 L150 220" stroke="#444" stroke-width="1.6" fill="none"/>
                  <path d="M150 220 L156 217 L156 223 Z" fill="#444"/>
                  <path d="M240 220 L262 110" stroke="#444" stroke-width="1.6" fill="none"/>
                  <path d="M262 110 L257 112 L255 106 Z" fill="#444"/>
                  <!-- outq→sout→设备 -->
                  <path d="M570 110 L350 150" stroke="#444" stroke-width="1.6" fill="none"/>
                  <path d="M350 150 L356 147 L356 153 Z" fill="#444"/>
                  <path d="M460 245 L350 130" stroke="#444" stroke-width="1.6" fill="none"/>
                  <path d="M350 130 L345 132 L343 126 Z" fill="#444"/>

                  <rect x="40" y="290" width="620" height="18" fill="#ffffff"/>
                  <text x="350" y="304" text-anchor="middle" fill="#888" font-size="10.5">设备经 hin 写入 inq，进程经 sin 读出；进程经 hout 写入 outq，设备经 sout 取走（emq 提供可分配的空块）</text>
                </svg>
          - 用户层， ==SPOOLing（假脱机）==：==用磁盘/缓冲区把独占设备"虚拟"成共享设备==，==典型：打印假脱机，进程输出先入磁盘队列、后台慢慢打印==；==提高设备利用率、实现独占设备共享==
      - ==I/O 软件层次==（==从上到下、逐层屏蔽实现细节==）
        - ==用户层 I/O==：==用户进程通过库函数 / 系统调用接口（如 read/write、printf）发起 I/O 请求，并做格式化等处理==
        - ==设备独立性软件（与设备无关软件）==：==向用户屏蔽设备差异：统一命名/逻辑设备号、保护、缓冲管理、出错处理、分配/释放独立逻辑设备==
        - ==设备驱动程序==：==针对具体硬件设备的"厂商代码"：把通用 I/O 请求翻译成设备专属命令、设置控制器寄存器、发起 I/O==
        - ==中断处理程序==：==响应设备中断，做现场保存/恢复、读状态/数据、唤醒等待进程，尽量短小==（==常与驱动程序配合==）
        - ==硬件==：==设备与 I/O 控制器，真正执行 electrical 动作、产生中断==
  - 计算机网络 25
    - ==整体结构（体系结构）==
      - ==OSI 七层模型（法定标准，理论参考）==：
        - ==① 物理层==：==比特(bit)传输；主要任务：①规定机械/电气/功能/规程四大特性 ②定义传输速率(数据率/比特率，如 10/100/1000 Mb/s) ③比特同步(收发时钟一致、判定 bit 边界) ④比特编码(线路编码：NRZ、曼彻斯特、4B/5B 等将 0/1 转为信号波形) ⑤通信方式(单工/半双工/全双工)==；==典型协议/标准：RS-232、RJ-45、IEEE 802.3(物理部分)、IEEE 802.11(物理部分)、USB 物理规范==
        - ==② 数据链路层==：==帧(frame)传输，成帧、差错控制、流量控制、介质访问控制（MAC）==；==典型协议：以太网(IEEE 802.3)、PPP、HDLC、Wi-Fi(IEEE 802.11 MAC)、ARP(介于二层与三层)、交换机工作在二层==
        - ==③ 网络层==：==分组/包(packet)传输，路由选择、分组转发、拥塞控制==；==典型协议：IP(IPv4/IPv6)、ICMP、IGMP、路由协议 RIP/OSPF/BGP、ARP 寻址也在本层范畴==
        - ==④ 传输层==：==报文段(segment)传输，端到端可靠/不可靠交付、复用分用、流量与差错控制==；==典型协议：TCP(面向连接、可靠)、UDP(无连接、高效)、SCTP、端口号用于复用分用==
        - ==⑤ 会话层==：==建立/管理/终止会话（对话控制、同步）==；==典型协议：NetBIOS、RPC、PPTP、SOCKS(会话管理)、SSH(会话部分)==
        - ==⑥ 表示层==：==数据格式转换、加密解密、压缩解压缩==；==典型协议：SSL/TLS(加密部分)、JPEG/MPEG(编码格式)、ASCII/Unicode、ASN.1、gzip==
        - ==⑦ 应用层==：==报文(message)传输，直接为用户应用提供网络服务==；==典型协议：HTTP/HTTPS、FTP、SMTP/POP3/IMAP、DNS、DHCP、Telnet、SNMP、SSH(应用部分)、WebSocket==
      - ==TCP / IP 四层模型（事实标准，实际使用）==：==网络接口层→网际层(IP)→传输层(TCP/UDP)→应用层==（==常记作"网络接口、网际、传输、应用"==）
      - ==五层原理体系（教学折中）==：==物理层→数据链路层→网络层→传输层→应用层==（==综合 OSI 与 TCP/IP，考试最常用==）
      - ==各层核心功能与数据单位==：==物理层(比特 bit)、数据链路层(帧 frame)、网络层(分组/包 packet)、传输层(报文段 segment)、应用层(报文 message)==；==对等层间"虚拟通信"，实际数据逐层封装/解封装==（==首部逐层相加，下层层层包裹==）
      - ==两大通信模型对照==：==电路交换（建立连接、独占、恒定时延）==、==分组交换（存储转发、共享、可能排队时延，又分数据报与虚电路）==；==报文交换（整报存储转发，已少用）==
      - ==数据封装与解封装过程（逐层加首部）==：==发送方从应用层向下，每层加本层首部（传输层加 TCP/UDP 头、网络层加 IP 头、链路层加 MAC 头+帧尾），到物理层变比特流；接收方自底向上逐层剥去首部还原==（==对等层仅靠首部实现"虚拟通信"，真实数据只在物理层传输==）
    - ==物理层==
      - ==通信基础==
        - ==基本概念==
          - ==四大特性==：==机械特性(接口形状/引脚排列)、电气特性(电压/电流/速率)、功能特性(引脚信号含义)、规程特性(事件顺序/工作流程)==
          - ==通信方式==：==单工(单向)、半双工(双向交替)、全双工(双向同时)==；==方向划分，由信道能否同时双向决定==
          - ==传输方式==：==串行(数据一位位依次传，适合远距离/单线) vs 并行(多位同时传，短距离高速如内部总线)==；==按数据位同时传输数量划分==
          - ==时钟协调==：==同步传输(收发共用时钟、连续发送、效率高) vs 异步传输(每字符/帧加起始停止位、独立时钟、实现简单)==；==按收发时钟对齐方式划分==
        - ==码元 / 速率 / 波特 / 带宽==
          - ==码元(Symbol)==：==一个固定时长的信号波形，承载若干比特；一个码元携带的比特数 = log₂V（V 为码元可取的离散电平/状态数，如 V=4 则每码元 2 bit）==
          - ==速率(数据率)==：==即比特率，单位时间内传输的比特数，单位 b/s(bps)；需区分"码元速率"与"比特速率"，比特率 = 波特率 × log₂V==
          - ==波特(Baud)==：==码元传输速率(码元率/调制速率)的单位，1 波特 = 每秒传输 1 个码元；波特率越高占用带宽越大==
          - ==带宽(Bandwidth)==：==原指信道能通过的频率范围(Hz，最高频减最低频)；数字通信中也用来表示"最高数据率"(b/s)；奈奎斯特最高波特率 = 2W（W 为 Hz 带宽）==
          - ==四者关系==：==比特率(b/s) = 波特率(Baud) × log₂V；奈奎斯特：最大波特率 = 2×带宽(Hz)；带宽既是频率概念(Hz)，也是数字通信里"最高数据率"的代称==
        - ==失真与信号损伤==
          - ==四大决定因素==：==失真/出错程度由以下四点共同决定==
            - ==① 码元传输速率==：==速率越高、码元波形越密、越易时域重叠(码间串扰)；需在奈奎斯特 2W 波特上限内==
            - ==② 信号传输距离==：==距离越长、衰减与失真越严重，需中继器/放大器补偿==
            - ==③ 噪声干扰==：==噪声越强、信噪比 S/N 越低、越易误判，限制香农极限容量==
            - ==④ 传输媒体质量==：==媒体越好(如光纤)、带宽大且抗干扰强、失真越小；质量差则衰减大、串扰多==
          - ==码间串扰(ISI)==：==失真使前后码元波形在时域重叠，接收端难以判定码元边界==；==奈奎斯特准则即给出"无码间串扰"的最大码元速率上限(2W 波特)，需配合合适波形/均衡==
        - ==两个公式（信道容量）==
          - ==奈奎斯特准则（无噪信道容量）==：==无噪条件下最大码元速率 = 2W 波特（W 为信道带宽 Hz）==；==最大数据率 = 2W·log₂V bps（V 为码元电平数，电平越多每码元携带比特越多）==；==仅考虑码间串扰上限，不涉噪声==
          - ==香农定理（有噪信道容量）==：==有噪信道极限数据率 C = W·log₂(1+S/N) bps（W 带宽、S/N 信噪比功率比）==；==信噪比(dB) = 10log₁₀(S/N)，需先换算回比值再代入公式==；==带宽与信噪比可互换提升容量==
        - ==编码与调制==：==四类信号变换及所用技术==
          - ==数字 → 数字（编码/线路编码）==：==把比特流变成传输波形；解决"0/1 如何变波形"与时钟同步问题==；==常用编码如下==
            - ==不归零码 NRZ==：==整个比特周期内电平保持不变(1 高 0 低)，无跳变；最简单但无自带时钟、长连 0/1 时易失同步、不含直流分量问题==
            - ==反向不归零码 NRZI==：==遇"1"电平翻转、遇"0"保持不变（翻转规则也可相反），用电平跳变而非绝对电平代表数据；消除了 NRZ 中连续 1 的同步盲区、抗干扰优于 NRZ，常用于 USB、磁盘记录等==
            - ==归零码 RZ==：==每个比特周期前半段表示电平、后半段回归零电平；有跳变便于提取时钟，但带宽加倍、效率低==
            - ==曼彻斯特编码==：==每个比特周期中间必有一次跳变(1=高→低，0=低→高)，跳变兼作数据与时钟；自带时钟、无直流、用于传统以太网；开销大(每比特两次跳变)==
            - ==差分曼彻斯特==：==每比特开始处是否跳变表示数据(有跳变=0、无跳变=1)，中间固定跳变仅作时钟；抗干扰比曼彻斯特更强，常用于令牌环==
            - ==4B/5B 编码==：==成块编码(块码)，将每 4 位数据映射成 5 位码组，多出 1 位用于保证码流中 0/1 分布合理、避免出现过长连 0/1，从而便于时钟同步；效率 80%(4/5)，常与 NRZI 配合，用于百兆/千兆以太网(100BASE-TX、FDDI)等==
          - ==数字 → 模拟（调制/带通调制）==：==把数字比特搬上载波，用 ASK(调幅)、FSK(调频)、PSK(调相)、QAM(幅相组合) 等；用于无线/电话线等模拟信道==
          - ==模拟 → 数字（信源编码/PCM）==：==把模拟信号转数字，用 采样(奈奎斯特采样定理≥2倍最高频)→量化→编码(PCM 脉冲编码调制) 三步；常用 PCM、DM(增量调制)==
          - ==模拟 → 模拟（模拟调制）==：==把模拟信号搬移到不同频段，用 AM(调幅)、FM(调频)、PM(调相)；用于广播、传统无线通信==
          - ==基带 vs 宽带==：==基带传输(数字信号直接传、占全部带宽、如以太网)；宽带传输(频分复用载波、多路并行、如 ADSL/有线电视)==；==本质区别在是否用载波调制==
        - ==数据交换方式三种==
          - ==① 电路交换==：==通信前先建立一条专用物理通路、全程独占、通信结束释放；时延恒定、无冲突，但建立期空闲浪费、不适合突发数据==；==过程分三步==
            - ==第一步：建立连接（电路建立）==：==主叫向网络发出呼叫请求，沿途各交换节点按路由分配一条固定链路/时隙，逐段建立物理连接，直达被叫；建立期间不传数据，存在呼叫建立时延==
            - ==第二步：数据传输==：==专用通路建立后，双方独占该端到端信道连续传输数据；路径固定、时延恒定、无排队、无冲突，数据按序到达==
            - ==第三步：释放连接（电路拆除）==：==通信结束，任一方发出释放请求，沿途节点逐段收回所占资源、断开连接；通路归还网络供他人使用==
          - ==② 报文交换==：==整报文存储转发，无需建立连接；已少用，时延大、缓冲要求高==
          - ==③ 分组交换==：==报文分片成分组、存储转发、共享链路；可能排队时延，又分数据报（无连接、独立路由）与虚电路（面向连接、预定路径）==；==两种方式详述如下==
            - ==数据报方式（Datagram）==：==无连接、每个分组独立携带完整目的地址、各自独立选路==；==各分组可能经不同路径、按不同顺序到达，接收方需按序号重组==；==优点：灵活、某节点故障可绕行、生存性强；缺点：无序到达需重组、不保证带宽与时延==；==典型：IP 网络、因特网==
            - ==虚电路方式（Virtual Circuit）==：==面向连接，通信前先建立一条逻辑虚电路(预定路径、分配虚电路号)，之后所有分组沿同一条虚电路有序传输，仅携带虚电路号无需完整地址==；==通信结束拆除虚电路==；==优点：分组按序到达、路径固定时延可预期、开销小(首部短)；缺点：建立/拆除开销、虚电路故障则通信中断、不如数据报灵活==；==典型：X.25、帧中继、ATM==
          - ==三种交换方式优缺点对比==：
            - ==① 电路交换==
              - ==优点==：建立后时延恒定、无排队；独占通路、无冲突、数据按序到达；适合持续大流量（如语音）；建立后传输开销小
              - ==缺点==：需先建立连接、有建立时延且建立期链路空闲浪费；任一节点/链路故障则通信中断；不适合突发数据、信道利用率低；连接管理复杂、资源被长期占用
            - ==② 报文交换==
              - ==优点==：无需建立连接、灵活；逐节点检错重传、易差错控制；利用率高于电路交换；适合早期电报类业务
              - ==缺点==：整报文存储转发，对节点缓存要求高；时延大、不可预测；长报文头部开销大、转发慢；今已少用
            - ==③ 分组交换==
              - ==优点==：共享链路、利用率高，适合突发；分组独立转发、可多路径、生存性强；分组小、缓存要求低、转发快；分数据报(灵活)/虚电路(有序)两类
              - ==缺点==：有排队时延、网络拥塞时增大；分组可能失序、需重组；每分组都带首部、总开销较大；数据报无连接、虚电路需建立
      - ==传输介质==
        - ==导向传输介质==：==双绞线(STP/UTP，常用 Cat5e/Cat6，成本低)、同轴电缆(基带/宽带)、光纤(单模/多模，速率高、衰减小、抗电磁干扰强)==
        - ==非导向传输介质==：==信号通过自由空间传播、无需物理线缆；灵活但易受干扰、需考虑多径与衰减；常见方式如下==
          - ==微波(Microwave)==：==高频电磁波、直线传播、需视距(可加中继站)；带宽大、用于长途干线/卫星链路==
          - ==无线电(Radio)==：==利用电磁波全向传播，覆盖广、穿透性好；用于 Wi-Fi、蜂窝移动、广播==
          - ==红外(Infrared)==：==红外光通信、短距离、需视距、不受无线电干扰；用于遥控器、旧式红外局域网==
          - ==激光(Laser)==：==利用激光束定向传输、带宽极高；需精确对准、受天气(雨雾)影响大==
      - ==物理层设备==
        - ==中继器(Repeater)==：==再生放大信号、延伸传输距离；仅物理层，不能隔离冲突域，不增智==
        - ==集线器(Hub)==：==多端口中继器，共享带宽、半双工；所有端口处于同一冲突域，连接的设备越多冲突越严重==
      - ==性能指标（速率 / 带宽 / 吞吐量）==
        - ==速率（数据率 / 比特率）==：==单位时间内传输的数据量，单位 b/s（bps）、kb/s、Mb/s 等（注意 k=10^3，按十进制）==；==指某信道或链路"额定"能达到的最高传输速度，是理想上限==
        - ==带宽（Bandwidth）==：==原指信号频率范围（Hz），网络中指"最高数据率"，即链路可支持的最大速率，单位也是 b/s==；==带宽越大表示通路越宽、单位时间内可传更多比特==（==与速率常混用，均指最大传输能力==）
        - ==吞吐量（Throughput）==：==单位时间内实际成功传输的数据量，单位 b/s 或 B/s==；==受带宽、实际负载、协议开销、拥塞等限制，吞吐量 ≤ 带宽==（==例如 100Mb/s 链路忙时实际吞吐可能仅几十 Mb/s==）
        - ==三者关系==：==带宽/速率是"能力上限"，吞吐量是"实际跑出来的量"；实际吞吐量 = min(链路带宽, 端到端瓶颈带宽) 再扣除协议首部、冲突、排队等开销==
        - ==时延（Delay / Latency）==：==数据从链路一端到另一端所经历的总时间==（==总时延 = 发送时延 + 传播时延 + 处理时延 + 排队时延==）
          - ==① 发送时延（传输时延）==：==结点把全部数据"推上"链路所花时间==（==发送时延 = 数据帧长度(bit) ÷ 发送速率(b/s)，发送速率即信道带宽(链路额定最高数据率)；与信道长度无关，只取决于数据量和发送速率==）
          - ==② 传播时延==：==电磁波/信号在信道上跑完这段距离的时间==（==传播时延 = 信道长度(m) ÷ 信号传播速度(≈2×10⁸ m/s，光速的 2/3)==；与数据量无关，只取决于距离与介质）
          - ==③ 处理时延==：==路由器/交换机收到分组后，做检错、查路由表、决定转发端口所花时间==（==一般很小，取决于设备性能与路由表规模==）
          - ==④ 排队时延==：==分组在路由器/交换机输入或输出缓存中等待被处理/转发的时间==（==随网络负载变化最大，负载越重排队越久；是时延中最不确定的一项==）
          - ==易混点==：==发送时延看"数据量×发送速率"，传播时延看"距离×速度"，二者成因不同不可混==；==总时延是四项相加，但"高速链路（大带宽）只减小发送时延，不改变传播时延"==
        - ==时延带宽积（时延带宽积 = 传播时延 × 带宽）==：==链路中"正在路上"的 bit 数量（管道容积），反映链路可同时容纳多少在途数据==；==值越大说明可"填满管道"连续发送、适合流水线/滑动窗口提升利用率==（==计算公式：时延带宽积 = 传播时延 × 带宽 = 信道长度(m) ÷ 信号传播速度(≈2×10⁸ m/s) × 带宽(b/s)，单位 bit==）
        - ==往返时间 RTT（Round-Trip Time）==：==数据从发送方到接收方、再收到确认（ACK）回来的总时间==；==TCP 中有效吞吐 ≈ 窗口大小 / RTT，RTT 越大有效数据率越低；常与超时重传时间 RTO 关联==（==计算公式：RTT ≈ 传播时延×2 + 处理时延 + 排队时延；有效吞吐 ≈ 窗口大小(字节) ÷ RTT；RTO 一般取略大于 RTT（如 RTO ≈ RTT + 安全余量）==）
        - ==利用率==：==信道利用率 = 有数据通过的时间 / 总时间（0~1）==；==网络利用率 = 全网络信道利用率的加权平均==；==注：信道利用率并非越高越好，根据排队论，负载趋近 1 时时延按 1/(1-U) 激增（"利用率越高、时延越大"）==
    - ==数据链路层==
      - ==功能（核心机制）==
        - ==三个基本问题==
          - ==① 封装成帧==：==发送端把网络层交来的 IP 数据报加首部(帧头)和尾部(帧尾,含校验)封装成帧==；==帧定界用特殊控制字符或标志位标识帧起止；MTU(最大传送单元)限制单帧数据量、过长需分片==；==常见帧定界(组帧)方法如下==
            - ==字符计数法==：==帧头部用一个计数字段标明本帧的字符/字节数，接收方据此确定帧长、找到帧尾==；==优点：简单、不需特殊定界符；缺点：计数字段一旦出错(比特翻转)整帧后续全部错位、无法恢复，很少单独使用==
            - ==字符填充的首尾定界符法==：==用特定控制字符(如 DLE STX 起始、DLE ETX 结束)标识帧的首尾==；==若数据中出现与定界符相同的字符，发送端插入转义字符(DLE)进行"字符填充"，接收端再删去==；==代表：BSC(面向字符)、PPP 异步方式==
            - ==零比特填充的首尾标志法==：==用特定比特串标志(如 HDLC 的 01111110)标识帧首尾==；==发送时每出现连续 5 个 1 就插入 1 个 0(零比特填充)，接收方再删除，保证标志串不会在数据中误现==；==面向比特，代表 HDLC、PPP 同步方式==
            - ==违规编码法==：==利用物理层编码中"不会出现在正常数据"的违规信号(如曼彻斯特编码中既非高→低也非低→高的违规电平)作帧定界==；==代表：IEEE 802.3(以太网)在物理层用违规码定界帧，简单且无需填充==
          - ==② 差错控制==：==链路层负责发现/纠正传输差错；注意：链路层只检错/纠错，不保证可靠交付，可靠靠上层协议(如 TCP)==；==差错分两类==
            - ==位错(比特错)==：==单个/少量比特在传输中翻转(0↔1)，由噪声引起；按处理方式分检错编码与纠错编码两类==
              - ==检错编码==：==只检测是否出错、不纠正；代表：奇偶校验(简单、只能检奇数位错)、CRC 循环冗余校验(多项式模2运算、检错能力强、广泛用于链路层)==；==检错后靠重传恢复，唯一处理手段如下==
                - ==重传帧==：==接收端 CRC 校验失败或超时未收到确认时，请求发送端重传该帧（由可靠传输协议 ARQ 的确认/超时机制驱动）；检错编码本身不纠错，纠正错误的唯一方式就是把帧重新发一遍==
              - ==纠错编码(前向纠错 FEC)==：==发送端加入冗余、接收端无需重传即可定位并纠正错误比特==；==代表：海明码(可纠 1 位错并检 2 位错，408 重点)==；==代价是冗余多、带宽开销大，适合重传代价高的链路==
            - ==帧错==：==帧层面出错，分三种：帧丢失(整帧未到)、帧重复(收到多份同一帧)、帧失序(到达顺序错乱)==；==靠可靠传输协议(停止-等待/GBN/SR)的序号、确认、超时重传机制处理==
          - ==③ 透明传输==：==无论数据内容如何都能原样传输、不被误判为控制信息==；==实现：字符填充(异步/面向字符)、比特填充即零比特填充(面向比特如 HDLC，每 5 个 1 后插 0)、加转义字符==
        - ==流量控制（Flow Control）==：==控制发送方速率、使其不超过接收方处理能力，防止接收缓存溢出丢帧；
          - 靠滑动窗口机制实现（接收方用"窗口大小/可接收序号"通告发送方）==；
            - ==停止-等待(Stop-and-Wait)==：==发送窗口=1、接收窗口=1，发一帧后必须等收到确认(ACK)才能发下一帧==；==细节如下==
              - ==发送过程==：==发送方发出一帧即停止，启动超时计时器；收到 ACK 才发下一帧，超时未收到则重传该帧==
              - ==确认与序号==：==用 0/1 交替序号区分新帧与重传帧，ACK 也带序号；防止接收方把重传的旧帧误认成新帧==
              - ==特点==：==最简单、无错序；但因每发一帧都要等确认，信道利用率极低(仅当传播时延远小于发送时延时可用)==
              - ==适用==：==链路质量好、时延小或低速链路；是 GBN/SR 在窗口=1 时的特例==
            - 滑动窗口(连续发送、按接收方窗口限流)；
              - ==后退 N 帧协议 GBN(Go-Back-N)==：==发送窗口 >1、接收窗口 =1；可连续发送多个帧，但接收方只按序接收、出错或超时时 sender 重传该帧及其之后所有已发未确认帧("后退 N 帧")==；==细节如下==
                - ==窗口约束==：==发送窗口大小 ≤ 2ⁿ - 1（n 为序号位数），否则接收方无法区分新旧帧；接收窗口固定为 1==
                - ==确认方式==：==累计确认(ACK n 表示 n 及之前全部正确收到)；某帧出错则其后续帧虽可能已到达，但接收方一律丢弃、不缓存，且每丢弃一个错序帧就再回一次 ACK(重复确认)==；==典型：帧2丢失后，到达的帧3、帧4被丢弃并各回一次 ACK 1，发送方迟迟等不到 ACK 2 即触发超时后退 N 帧重传==
                - ==出错处理==：==超时未收到 ACK 或收到否定/失序时，发送方从出错的帧开始全部重传(即使后续帧已正确发送)==；==因此信道好时效率高，丢包多时大量重传浪费带宽==
                - ==特点==：==实现简单(接收方无需缓存)、但重传开销大；适合低误码率链路==
                - ==示意图（含帧丢失）==：

                  <svg xmlns="http://www.w3.org/2000/svg" width="900" height="700" font-family="Segoe UI, Microsoft YaHei, sans-serif">
                    <defs>
                      <marker id="arrBlue" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto"><path d="M0,0 L8,3 L0,6 Z" fill="#1f6feb"/></marker>
                      <marker id="arrGreen" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto"><path d="M0,0 L8,3 L0,6 Z" fill="#2da44e"/></marker>
                      <marker id="arrRed" markerWidth="10" markerHeight="10" refX="8" refY="3" orient="auto"><path d="M0,0 L8,3 L0,6 Z" fill="#cf222e"/></marker>
                    </defs>
                    <text x="450" y="34" text-anchor="middle" font-size="22" font-weight="bold">Go-Back-N (GBN) 含帧丢失场景</text>
                    <text x="450" y="58" text-anchor="middle" font-size="13" fill="#555">发送窗口 Wt&gt;1，接收窗口 Wr=1，仅累计确认、只按序接收</text>
                    <line x1="270" y1="90" x2="270" y2="620" stroke="#999" stroke-width="1.5"/>
                    <line x1="630" y1="90" x2="630" y2="620" stroke="#999" stroke-width="1.5"/>
                    <text x="270" y="80" text-anchor="middle" font-size="14" font-weight="bold">发送方</text>
                    <text x="630" y="80" text-anchor="middle" font-size="14" font-weight="bold">接收方</text>
                    <line x1="270" y1="120" x2="630" y2="120" stroke="#1f6feb" stroke-width="2" marker-end="url(#arrBlue)"/>
                    <text x="450" y="114" text-anchor="middle" font-size="13" fill="#1f6feb">帧 0</text>
                    <line x1="270" y1="158" x2="630" y2="158" stroke="#1f6feb" stroke-width="2" marker-end="url(#arrBlue)"/>
                    <text x="450" y="152" text-anchor="middle" font-size="13" fill="#1f6feb">帧 1</text>
                    <line x1="270" y1="196" x2="450" y2="196" stroke="#cf222e" stroke-width="2" stroke-dasharray="6 4"/>
                    <text x="360" y="190" text-anchor="middle" font-size="13" fill="#cf222e">帧 2（丢失）</text>
                    <text x="450" y="202" text-anchor="middle" font-size="18" fill="#cf222e" font-weight="bold">✗</text>
                    <line x1="270" y1="234" x2="630" y2="234" stroke="#8a8a8a" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#arrBlue)"/>
                    <text x="450" y="228" text-anchor="middle" font-size="13" fill="#8a8a8a">帧 3（非按序→丢弃）</text>
                    <line x1="270" y1="272" x2="630" y2="272" stroke="#8a8a8a" stroke-width="2" stroke-dasharray="6 4" marker-end="url(#arrBlue)"/>
                    <text x="450" y="266" text-anchor="middle" font-size="13" fill="#8a8a8a">帧 4（非按序→丢弃）</text>
                    <line x1="630" y1="312" x2="270" y2="312" stroke="#2da44e" stroke-width="2" marker-end="url(#arrGreen)"/>
                    <text x="450" y="306" text-anchor="middle" font-size="13" fill="#2da44e">ACK 0（累计：≤0 已收）</text>
                    <line x1="630" y1="344" x2="270" y2="344" stroke="#2da44e" stroke-width="2" marker-end="url(#arrGreen)"/>
                    <text x="450" y="338" text-anchor="middle" font-size="13" fill="#2da44e">ACK 1（累计：≤1 已收）</text>
                    <line x1="630" y1="376" x2="270" y2="376" stroke="#2da44e" stroke-width="2" stroke-dasharray="5 3" marker-end="url(#arrGreen)"/>
                    <text x="450" y="370" text-anchor="middle" font-size="13" fill="#2da44e">ACK 1（重复确认 ×2：帧3、帧4 错序各回一次）</text>
                    <text x="662" y="332" font-size="12" fill="#444">接收方只按序收帧，</text>
                    <text x="662" y="349" font-size="12" fill="#444">帧2未到→3、4虽到也丢弃，</text>
                    <text x="662" y="366" font-size="12" fill="#444">每个错序帧都回重复 ACK 1</text>
                    <circle cx="270" cy="424" r="9" fill="none" stroke="#cf222e" stroke-width="2"/>
                    <line x1="270" y1="415" x2="270" y2="421" stroke="#cf222e" stroke-width="2"/>
                    <line x1="270" y1="415" x2="275" y2="418" stroke="#cf222e" stroke-width="2"/>
                    <text x="290" y="428" font-size="13" fill="#cf222e" font-weight="bold">帧 2 超时（未等到 ACK 2）</text>
                    <line x1="270" y1="474" x2="630" y2="474" stroke="#cf222e" stroke-width="2" marker-end="url(#arrRed)"/>
                    <text x="450" y="468" text-anchor="middle" font-size="13" fill="#cf222e">重传 帧 2</text>
                    <line x1="270" y1="506" x2="630" y2="506" stroke="#cf222e" stroke-width="2" marker-end="url(#arrRed)"/>
                    <text x="450" y="500" text-anchor="middle" font-size="13" fill="#cf222e">重传 帧 3</text>
                    <line x1="270" y1="538" x2="630" y2="538" stroke="#cf222e" stroke-width="2" marker-end="url(#arrRed)"/>
                    <text x="450" y="532" text-anchor="middle" font-size="13" fill="#cf222e">重传 帧 4</text>
                    <text x="662" y="510" font-size="12" fill="#cf222e">后退 N 帧：</text>
                    <text x="662" y="527" font-size="12" fill="#cf222e">从出错帧起全部重传</text>
                    <line x1="630" y1="588" x2="270" y2="588" stroke="#2da44e" stroke-width="3" marker-end="url(#arrGreen)"/>
                    <text x="450" y="582" text-anchor="middle" font-size="14" font-weight="bold" fill="#2da44e">ACK 4（累计确认：≤4 全部已收）</text>
                    <rect x="80" y="628" width="740" height="48" fill="#f6f8fa" stroke="#d0d7de"/>
                    <line x1="100" y1="652" x2="140" y2="652" stroke="#1f6feb" stroke-width="2" marker-end="url(#arrBlue)"/>
                    <text x="150" y="656" font-size="12" fill="#333">数据帧(发送→接收)</text>
                    <line x1="320" y1="652" x2="360" y2="652" stroke="#2da44e" stroke-width="2" marker-end="url(#arrGreen)"/>
                    <text x="370" y="656" font-size="12" fill="#333">ACK(累计确认，含重复)</text>
                    <line x1="560" y1="652" x2="600" y2="652" stroke="#cf222e" stroke-width="2" marker-end="url(#arrRed)"/>
                    <text x="610" y="656" font-size="12" fill="#333">重传帧 / 丢失</text>
                  </svg>
              - ==选择重传协议 SR(Selective Repeat)==：==发送窗口>1、接收窗口>1；可连续发送、接收方按序+乱序都能收(缓存错序帧)，仅重传真正出错/超时的帧==；==细节如下==
                - ==窗口约束==：==发送窗口 = 接收窗口 ≤ 2ⁿ⁻¹（n 为序号位数），即两者相等且不超过序号空间的一半；否则接收方无法区分重传旧帧与新帧==
                - ==确认方式==：==逐帧确认(非累计)，每正确收到一个帧就单独回一个 ACK(如 ACK 2 只确认帧2)；接收方收到错序帧不丢弃、先缓存，待前面缺失的帧补齐后再按序上交==
                - ==出错处理==：==仅重传超时/出错的单帧(选择性重传)，已正确到达的帧绝不重发；因此丢失一帧只重传那一帧，不会像 GBN 那样连累后续==；==发送方需记录每帧的确认状态(哪个已确认、哪个待重传)==
                - ==特点==：==重传开销最小、信道利用率高、适合误码率较高的链路；代价是接收方要缓存乱序帧、发送方需逐帧管理确认，实现比 GBN 复杂==
          - ==链路层 vs 传输层 流量控制 对比==：
            - ==控制范围==：==链路层＝单条直连链路的两端(点到点)；传输层(TCP)＝端到端整条路径(跨多跳/多网络)==
            - ==实现机制==：==链路层＝停止-等待(窗口=1)或滑动窗口，接收方 ACK 通告窗口；传输层＝接收窗口 rwnd，发送方约束"未确认字节数 ≤ rwnd"==
            - ==窗口单位==：==链路层＝以"帧"为单位；传输层＝以"字节"为单位(字节流)==
            - ==与可靠传输关系==：==链路层＝与差错控制/ARQ 共用滑动窗口与确认；传输层＝流量控制(rwnd)与拥塞控制(cwnd)协同，取 min==
            - ==一句话总结==：==链路层在单链路上限流、防接收方缓存溢出丢帧；传输层在 TCP 连接上端到端限流、按接收方通告窗口动态调速==

        - ==可靠传输协议==：==停止-等待 ARQ、后退 N 帧 GBN、选择重传 SR（滑动窗口、连续 ARQ）==；==发送窗口/接收窗口大小关系==（==GBN 接收窗口=1；SR 接收窗口>1==）
        - ==介质访问控制 MAC（共享信道）==：==信道划分（FDM/TDM/WDM/CDMA）==、==随机访问（ALOHA、CSMA、CSMA/CD 以太网用、CSMA/CA 无线用）==、==轮询（令牌环、令牌总线）==
      - ==应用（典型网络/协议）==
        - ==两种链路==
          - ==局域网 LAN==：==小范围、高带宽、低误码；以太网(IEEE 802.3)、MAC 地址(48 位)、ARP 地址解析、VLAN(虚拟局域网，隔离广播域)、交换机(数据链路层, 自学习转发)==；==按信道访问控制方式分两类==
            - ==静态划分信道==：==预先把信道固定划分为若干子信道、用户独享(不会冲突)==；
              - ==方式：频分 FDM、
              - 时分 TDM、
              - 波分 WDM、
              - 码分 CDMA==；
              - ==统计时分复用 STDM(Statistic TDM)==：==在 TDM 基础上"按需动态分配时隙"——各用户不固定占用时隙，只在有数据要发时才分配空闲时隙，并在时隙中加地址/标记区分所属用户；集中器(Concentrator)常用==；==相比固定 TDM 可显著提高信道利用率(避免用户空闲时浪费时隙)，但需额外开销携带地址信息、实现稍复杂==
              - ==优点：无冲突、公平；缺点：用户空闲时子信道浪费、利用率低，局域网中较少采用==
            - ==动态划分信道(动态媒体接入)==：==信道不预先固定分配，按需使用==；
              - ==随机访问（Random Access，各站自由竞争信道，冲突后按规则重发）==：
                - ==ALOHA==：==最早、最简单的随机访问协议，用户有数据就发、不侦听信道，冲突则等待随机时间重发==；
                  - ==纯 ALOHA==：==任意时刻都可发送，冲突概率最高，信道最大利用率仅约 18.4%==；
                  - ==时隙 ALOHA(Slotted ALOHA)==：==把时间划分为离散时隙，规定只能在每个时隙起点发送，使冲突只可能发生在同一时隙内，利用率提升到约 36.8%(=1/e)==；
                  - 特点：实现简单、无需同步(纯)/需同步(时隙)，但效率低，适用于负载轻、站点分散的场景
                - ==CSMA(载波侦听多路访问，发送前先"听"信道)==：==站点发送前先侦听信道是否空闲，空闲才发送，减少冲突==；
                  - ==三种 CSMA 对比==：

                    | 类型 | 信道==空闲==时 | 信道==忙==时 | 优点 | 缺点 |
                    |---|---|---|---|---|
                    | ==1-坚持== | 立刻发送(概率 1) | ==一直侦听==，坚持等到空闲立即发 | 空闲立即被利用，利用率高 | 多站同时发→冲突概率高 |
                    | ==非坚持== | 直接发送 | 随机推迟一段后再侦听(不坚持等) | 冲突概率低 | 可能浪费刚空闲的信道、利用率略降 |
                    | ==p-坚持== | 以概率 p 发，否则推迟到下一时隙再试 | ==一直侦听==，等到空闲后在下一时隙按概率 p 发 | 1-坚持与非坚持的折中 | 概率需调优，实现稍复杂 |

                  - ==1-坚持 CSMA==：==站点有数据要发时即持续侦听信道，信道忙则一直侦听直到变空闲立刻发送(概率 1)，冲突后退避随机时间再重发==；
                  - ==非坚持 CSMA==：==信道空闲直接发送，忙则随机推迟一段时间后再侦听(不持续坚持，错开重发)==；
                  - ==p-坚持 CSMA==：==用于时分信道，空闲以概率 p 发送、否则下一时隙再以 p 尝试；是 1-坚持与非坚持折中==；
                - ==CSMA/CD(带冲突检测，以太网 IEEE 802.3 用)==：==在 CSMA 基础上"边发边听"，一旦检测到冲突立即中止发送、发出阻塞信号并退避重发==；
                  - ==核心机制==：==载波侦听 + 冲突检测 + 二进制指数退避==；
                  - ==二进制指数退避算法(Binary Exponential Backoff)详解==：
                    - ==触发时机==：==发送中检测到冲突(或发送失败)，立即中止发送并发送阻塞信号，然后执行退避后才重发==；
                    - ==基本参数==：==以太网取争用期(端到端往返时延)近似为 51.2 μs，记为 1 个==时隙(Slot Time)==；退避时间 = r × 争用期，r 为 [0, 2ᵏ −1] 内的==均匀随机整数====；
                    - ==k 的取法(重传次数)==：==第 1 次重传 k=1；第 2 次 k=2；…；第 i 次 k=min(i, 10)==（即 k 从 1 递增，==最大取 10==，第 11 次及以后都按 k=10 计算）==；
                    - ==退避窗口随冲突次数指数级扩大==：==r 的取值范围 0~(2ᵏ−1)，故冲突越多、可选随机区间越大、站点分散重发的概率越高，越不容易再次相撞==；
                    - ==重传上限==：==连续重传 16 次仍失败，则判定此帧发送失败、向上层报告错误并丢弃==；
                    - ==为何"二进制指数"==：==退避窗口大小 = 2ᵏ，k 为已冲突/重传次数，窗口随次数呈==2 的指数增长==，故得名；兼顾了初期快速重试与后期避免拥塞==；
                    - ==示例==：==第 1 次冲突后 k=1，r∈[0,1]，退避 0 或 1 个争用期；第 3 次冲突后 k=3，r∈[0,7]，退避 0~7 个争用期；第 11 次后 k=10，r∈[0,1023]==；
                  - ==关键约束：帧传输时延 ≥ 2×传播时延(争用期)==，故规定了最小帧长(以太网 64 字节)，短帧未发完就可能错过冲突检测==；
                  - 适用：==有线共享介质(总线/集线器)，半双工，冲突可检测==；
                - ==CSMA/CA(带冲突避免，无线用)==：==无线环境难以检测冲突("隐蔽站"问题)，故改为"避免"：发送前先侦听、用 RTS/CTS 预约信道、随机退避计时后再发==；
                  - ==核心机制==：==载波侦听 + 随机退避(避免同时发) + RTS/CTS 握手预约(减少隐蔽站冲突)==；
                  - 适用：==无线局域网(802.11 Wi-Fi)，因无法可靠检测冲突而用"避免"代替"检测"==；
              - 轮询：令牌环、令牌总线
              - ==优点：空闲信道可被他人使用、利用率高；缺点：可能冲突，需冲突处理/协调==
          - ==无线网络 WLAN(IEEE 802.11 / Wi-Fi)==：==小范围、移动通信、免布线；MAC 采用 CSMA/CA(详见上文"动态媒体接入"中的 CSMA/CA)==；==关键特征如下==
            - ==拓扑结构==：==基础设施模式(Station 经 AP 接入点联网，AP 同时兼桥接/路由) 与 自组织模式(Ad hoc，各站直接互联、无 AP)==；
            - ==隐蔽站 & 暴露站问题==：==隐蔽站＝两站都能与 AP 通信却互相听不到，同时发→AP 处冲突(802.11 用 RTS/CTS 缓解)==；==暴露站＝一站能听到邻站但二者距离远、互不干扰，却误判信道忙而不敢发，降低利用率==；
            - ==MAC 关键机制==：==CSMA/CA + 帧间间隔 IFS(如 SIFS 最短、DIFS 用于竞争) + 随机退避 + RTS/CTS 预约 + ACK 确认==；==发送前先 DIFS+退避后侦听，收到数据必须回 ACK(否则发送方重发)==；
            - ==三类帧==：==管理帧(信标 Beacon、Probe、认证/关联)、控制帧(RTS/CTS/ACK)、数据帧==；==站点接入 AP 需经 扫描(Scan)→认证(Authenticate)→关联(Associate) 三阶段==；
            - ==与以太网对比==：==以太网用 CSMA/CD(有线可检测冲突)、802.11 用 CSMA/CA(无线难检测冲突故改为"避免")；以太网无 ACK、WLAN 必须 ACK；二者帧格式与 MAC 子层均不同==；
          - ==广域网 / 点对点链路==：==长距离、跨运营商、点对点专线为主，误码率高于 LAN；典型协议 PPP、HDLC==；==关键内容如下==
            - ==PPP 点对点协议(应用最广)==：
              - ==组成==：==LCP(链路控制协议，建立/协商/测试链路) + NCP(网络控制协议，如 IPCP 协商分配 IP 地址)==；
              - ==特点==：==无 MAC 地址、无共享介质、不冲突，故==不用 CSMA/CD==；==支持多协议封装、身份认证(PAP/CHAP)、透明传输(字节/零比特填充)、FCS 检错但默认不重传(不可靠)==；
              - ==建链状态机==：==Dead → Establish(LCP 协商) → Authenticate(PAP/CHAP 可选) → Network(NCP 配 IP) → Open(传数据) → Terminate(拆链)==；
              - ==常见应用==：==拨号上网、PPPoE 宽带接入、路由器串口/专线互联==；
            - ==HDLC 高级数据链路控制==：
              - ==特征==：==ISO 标准、面向比特、==零比特填充(标志 01111110 定界)实现透明传输==、面向连接且可靠(有确认与重传)==；
              - ==三种站==：==主站(发命令、控制链路)、从站(只响应)、组合站(兼具主从，用于对等通信)==；
              - ==三种帧==：==信息帧 I(承载数据，带 N(S)/N(R) 序号)、监督帧 S(流量/差错控制，如 RR/RNR/REJ)、无编号帧 U(建/拆链，如 SABM/DISC)==；
              - ==与 PPP 区别==：==HDLC 面向连接、可靠(确认重传)；PPP 默认不可靠、无确认、更简洁且专为承载 IP 设计==；
        - ==链路层设备==
          - ==交换机(Switch)==：==数据链路层设备，基于 MAC 地址表自学习并转发帧、隔离冲突域、可划分 VLAN；每个端口独立冲突域==；
            - ==冲突域==：==交换机每个端口是独立的冲突域（全双工、端口间并发不冲突）==
            - ==广播域==：==默认所有端口同属一个广播域，广播帧会泛洪到全部端口；要隔离广播域需划分 VLAN 或经路由器/三层交换机==
          - ==网桥(Bridge)==：==早期二层互连设备，连接两个 LAN 段、按 MAC 过滤转发；功能为交换机前身；与交换机都隔离冲突域、默认不隔离广播域==
          - ==集线器 vs 交换机==：==集线器属物理层、所有端口同一冲突域、共享带宽；交换机属数据链路层、按端口隔离冲突域、独享带宽==；
            - ==冲突==：==集线器所有端口同一冲突域，多机同发必冲突；交换机每端口独立冲突域==
            - ==广播域==：==二者默认都只有一个广播域，只有经 VLAN/路由器才隔离==
    - ==网络层==
      - 概述和功能

      - 转发
        - 硬件 路由 转发表
        - 协议
          - IP
          - ==IPv6(基本首部，固定 40 字节)==：

            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 360" font-family="Consolas, Microsoft YaHei, monospace" font-size="12">
              <text x="360" y="22" text-anchor="middle" font-size="14" font-weight="bold">IPv6 基本首部（固定 40 字节，无分片/校验和/选项）</text>
              <rect x="20" y="50" width="85" height="30" fill="#e3f2fd" stroke="#1565c0"/>
              <text x="62.5" y="70" text-anchor="middle" fill="#0d47a1">版本 4b</text>
              <rect x="105" y="50" width="170" height="30" fill="#fff3e0" stroke="#e65100"/>
              <text x="190" y="70" text-anchor="middle" fill="#e65100">通信量等级 8b</text>
              <rect x="275" y="50" width="425" height="30" fill="#e8f5e9" stroke="#2e7d32"/>
              <text x="487.5" y="70" text-anchor="middle" fill="#1b5e20">流标号 20b</text>
              <rect x="20" y="88" width="340" height="30" fill="#ede7f6" stroke="#4527a0"/>
              <text x="190" y="108" text-anchor="middle" fill="#4527a0">有效载荷长度 16b</text>
              <rect x="360" y="88" width="170" height="30" fill="#ede7f6" stroke="#4527a0"/>
              <text x="445" y="108" text-anchor="middle" fill="#4527a0">下一个首部 8b</text>
              <rect x="530" y="88" width="170" height="30" fill="#ede7f6" stroke="#4527a0"/>
              <text x="615" y="108" text-anchor="middle" fill="#4527a0">跳数限制 8b</text>
              <rect x="20" y="126" width="680" height="96" fill="#f1f8e9" stroke="#558b2f"/>
              <text x="360" y="178" text-anchor="middle" fill="#33691e">源地址 128 位（16 字节）</text>
              <rect x="20" y="234" width="680" height="96" fill="#f1f8e9" stroke="#558b2f"/>
              <text x="360" y="286" text-anchor="middle" fill="#33691e">目的地址 128 位（16 字节）</text>
              <rect x="14" y="338" width="692" height="18" fill="#ffffff" stroke="none"/>
              <text x="20" y="351" font-size="11" fill="#444">说明：IPv6 去掉分片字段(仅源站分片)、去掉首部校验和、去掉选项(改由扩展首部实现)；下一个首部指上层协议或扩展首部</text>
            </svg>
          - ==IPv6 地址表示==：==8 组 4 位十六进制(冒号分隔)，如 2001:0db8::1；零压缩::(连续 0 段只写一次)、前导 0 可省==
          - ==IPv6 地址分类==：==单播(全球单播 2000::/3、链路本地 fe80::/10)、组播(ff00::/8，无广播)、任播(Anycast，最近节点收)==；==取消了 IPv4 的广播，用组播代替==
          - ==IPv6 与 IPv4 关键区别(考点)==：==① 地址 128 位(IPv4 32 位)；② 固定 40 字节基本首部、无分片/校验和/选项(改扩展首部)；③ 首部定长、路由器不分包(仅源站分片)、不重算校验和→转发更快；④ 内置 IPSec、即插即用(无 NAT)；⑤ ICMPv6 统一差错+NDP(替代 ARP)==
          - ==IPv6 过渡技术==：==双栈(IPv4/IPv6 共存)、隧道(6to4/Teredo，IPv6 包封装进 IPv4)、协议翻译(NAT64)==
          - ==DHCP(动态主机配置协议)==：==主机上线自动分配 IP，免手工配置；特点如下==
            - ==动态分配==：==IP 地址由服务器按需分配、主机下线可收回，提高地址利用率(对比静态分配)==
            - ==租期 Lease==：==分配的 IP 有有效期，到期前客户端需续租，超时未续则地址被回收重新分配==
            - ==基于 UDP / C-S 模式==：==服务器用 67 端口、客户端用 68 端口，报文封装在 UDP 之上==
            - ==中继代理==：==跨网段时由 DHCP 中继代理转发广播请求，使一台服务器可服务多个子网==
            - ==获取四步 DORA==：==Discover(广播找服务器) → Offer(服务器回可用 IP) → Request(客户端确认要该 IP) → ACK(服务器确认授权)==
          - ==ICMP(网际控制报文协议)==：==网络层"差错与控制"协议，封装在 IP 数据报内(协议号 1)，不传输用户数据，只发控制/差错报文；要点如下==
            - ==核心作用==：==主机/路由器互通状态信息：报告差错(目的不可达、超时)、测试连通性(ping)、路径探测(traceroute)==
            - ==常见报文类型==：==回送请求/应答(Echo, ping 用，type 8/0)、目的不可达(3)、超时(TTL 减到 0, type 11)、重定向(5)、时间戳(13/14)==
            - ==会发送差错报文的情况==：
              - ==目的不可达(类型 3)==：==路由器/主机无法交付数据报时(如网络不可达、主机不可达、端口不可达、需分片但 DF 位禁止分片等)==
              - ==超时(类型 11)==：==路由器转发时 TTL 减到 0(数据报寿命耗尽)；或分片在限定时间内未到齐、无法重组==
              - ==参数出错(类型 12)==：==IP 首部字段非法/校验和错，路由器无法处理该数据报==
              - ==重定向(类型 5)==：==路由器发现发送方应走更优下一跳时，通知主机更新路由==
              - ==源点抑制(类型 4)==：==路由器拥塞时请求发送方降速(现代基本弃用)==
            - ==不发送 ICMP 差错报文的情况(关键考点)==：
              - ==对 ICMP 差错报文本身不再生成差错==：==防止差错报文引发无限嵌套/广播风暴(即差错报文不触发差错报文)==
              - ==对分片的非首片不发送差错==：==ICMP 差错需携带原 IP 首部+前 8 字节，非首片无完整上层信息，故只对首片报错==
              - ==对具有多播/广播地址的数据报不发送差错==：==避免向整个广播域大量回送差错，造成网络风暴==
              - ==对具有特殊地址的数据报不发送差错==：==如"0.0.0.0"(本网络)、"127.x"(环回)、"网络号+全 1 主机"(广播)等地址，回送差错无意义且危险==
            - ==询问报文(查询报文，与差错报文并列的另一大类)==：
              - ==回送请求/应答(Echo, type 8 / 0)==：==ping 使用——请求方发 Echo Request，目的回 Echo Reply，测连通性与往返时延 RTT==
              - ==时间戳请求/应答(Timestamp, type 13 / 14)==：==用于估算源与目的间时钟差/网络时延==
              - ==地址掩码请求/应答(Address Mask, type 17 / 18)==：==主机向路由器询问所在子网掩码(现多被 DHCP 取代)==
              - ==路由器询问/通告(Router Solicitation/Advertisement, type 10 / 9)==：==主机发现可用路由器、路由器定期通告自身存在(现多被动态路由协议取代)==
              - ==特点==：==询问报文是"一问一答"成对出现、用于主动探测/配置，不表示网络出错；差错报文则是由异常事件被动触发==
            - ==典型应用==：==ping(用 Echo 测连通)、traceroute/ping -t(借 TTL 超时逐跳探测路径)==；==注意 ICMP 不属于 TCP/UDP，是独立网络层协议==
        - ==IPv4 分组首部格式（固定 20 字节 + 可变选项）==：

          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 330" font-family="Consolas, Microsoft YaHei, monospace" font-size="12">
            <text x="360" y="20" text-anchor="middle" font-size="14" font-weight="bold">IPv4 数据报首部（32 位/行，固定 20 字节）</text>
            <rect x="20" y="40" width="85" height="34" fill="#e3f2fd" stroke="#1565c0"/>
            <text x="62.5" y="61" text-anchor="middle" fill="#0d47a1">版本 4b</text>
            <rect x="105" y="40" width="85" height="34" fill="#e3f2fd" stroke="#1565c0"/>
            <text x="147.5" y="61" text-anchor="middle" fill="#0d47a1">首部长度 4b</text>
            <rect x="190" y="40" width="170" height="34" fill="#fff3e0" stroke="#e65100"/>
            <text x="275" y="61" text-anchor="middle" fill="#e65100">区分服务 8b(TOS/DS)</text>
            <rect x="360" y="40" width="340" height="34" fill="#e8f5e9" stroke="#2e7d32"/>
            <text x="530" y="61" text-anchor="middle" fill="#1b5e20">总长度 16b</text>
            <rect x="20" y="78" width="340" height="34" fill="#e8f5e9" stroke="#2e7d32"/>
            <text x="190" y="99" text-anchor="middle" fill="#1b5e20">标识 16b（分片同组同值）</text>
            <rect x="360" y="78" width="63.75" height="34" fill="#fce4ec" stroke="#ad1457"/>
            <text x="391.9" y="99" text-anchor="middle" fill="#ad1457">标志 3b</text>
            <rect x="423.75" y="78" width="276.25" height="34" fill="#fce4ec" stroke="#ad1457"/>
            <text x="561.9" y="99" text-anchor="middle" fill="#ad1457">片偏移 13b</text>
            <rect x="20" y="116" width="170" height="34" fill="#ede7f6" stroke="#4527a0"/>
            <text x="105" y="137" text-anchor="middle" fill="#4527a0">TTL 8b</text>
            <rect x="190" y="116" width="170" height="34" fill="#ede7f6" stroke="#4527a0"/>
            <text x="275" y="137" text-anchor="middle" fill="#4527a0">协议 8b</text>
            <rect x="360" y="116" width="340" height="34" fill="#ede7f6" stroke="#4527a0"/>
            <text x="530" y="137" text-anchor="middle" fill="#4527a0">首部校验和 16b</text>
            <rect x="20" y="154" width="680" height="34" fill="#f1f8e9" stroke="#558b2f"/>
            <text x="360" y="175" text-anchor="middle" fill="#33691e">源 IP 地址 32b（4 字节）</text>
            <rect x="20" y="192" width="680" height="34" fill="#f1f8e9" stroke="#558b2f"/>
            <text x="360" y="213" text-anchor="middle" fill="#33691e">目的 IP 地址 32b（4 字节）</text>
            <rect x="20" y="230" width="680" height="34" fill="#f5f5f5" stroke="#9e9e9e" stroke-dasharray="4 3"/>
            <text x="360" y="251" text-anchor="middle" fill="#616161">选项（可变，最长 40 字节）+ 填充</text>
            <rect x="14" y="283" width="692" height="20" fill="#ffffff" stroke="none"/>
            <text x="20" y="297" font-size="11" fill="#444">说明：总长度 = 首部 + 数据；标识/标志/片偏移用于分片重组；TTL 每跳减 1；协议指上层(1=ICMP 6=TCP 17=UDP)</text>
          </svg>
        - 网络层编址
          - 基本编址形式
            - ==五类网络（IPv4 分类编址 A/B/C/D/E，按首个字节高位划分）==：
              - ==A 类==：==首位 0，网络号 8 位(首位 0，可用 7 位)，主机号 24 位；范围 1.0.0.0~126.255.255.255；单网主机 2²⁴−2 ≈ 1600 万；用于大型网络==
              - ==B 类==：==前两位 10，网络号 16 位，主机号 16 位；范围 128.0.0.0~191.255.255.255；单网主机 2¹⁶−2 ≈ 6.5 万；用于中型网络==
              - ==C 类==：==前三位 110，网络号 24 位，主机号 8 位；范围 192.0.0.0~223.255.255.255；单网主机 2⁸−2 = 254；用于小型网络==
              - ==D 类==：==前四位 1110，范围 224.0.0.0~239.255.255.255；==多播地址==（组播），无网络/主机之分，用于一对多通信==
              - ==E 类==：==前四位 1111，范围 240.0.0.0~255.255.255.254；==保留地址==，供实验/研究，不分配使用==
              - ==A/B/C 类网络数与主机数汇总==：

                | 类别 | 首字节范围 | 网络号位数 | 可用网络数 | 主机号位数 | 每网最大主机数(2ⁿ−2) | 网络地址范围(起~止) |
                |---|---|---|---|---|---|---|
                | ==A 类== | 1 ~ 126 | 8 位(首位固定 0，可用 7 位) | 2⁷−2 = ==126== | 24 位 | 2²⁴−2 = ==16,777,214== | 1.0.0.0 ~ 126.0.0.0 |
                | ==B 类== | 128 ~ 191 | 16 位(前 2 位固定 10，可用 14 位) | 2¹⁴ = ==16,384== | 16 位 | 2¹⁶−2 = ==65,534== | 128.0.0.0 ~ 191.255.0.0 |
                | ==C 类== | 192 ~ 223 | 24 位(前 3 位固定 110，可用 21 位) | 2²¹ = ==2,097,152== | 8 位 | 2⁸−2 = ==254== | 192.0.0.0 ~ 223.255.255.0 |

                - ==A 类网络数减 2==：去掉 0.0.0.0(全 0 网络)和 127.0.0.0/8(回环)，故 2⁷−2 = 126；B、C 类网络号高位已固定、无此扣减，直接 2¹⁴ / 2²¹
                - ==每网主机数减 2==：去掉"网络地址"(主机全 0)与"广播地址"(主机全 1)，故为 2ⁿ−2
              - ==特殊 IP 地址==：

                | 地址 / 范围 | 类别 | 用途 / 说明 |
                |---|---|---|
                | ==10.0.0.0/8== | A 类私网 | 私有地址，仅在内部网络使用，不可在公网路由；常用于企业内网 |
                | ==172.16.0.0/12== | B 类私网 | 私有地址，涵盖 172.16.0.0~172.31.255.255；用于中型私网 |
                | ==192.168.0.0/16== | C 类私网 | 私有地址，常用于家庭/小型局域网(如 192.168.1.0/24) |
                | ==127.0.0.0/8== | 回环地址 | 本机回送，==127.0.0.1== 即 localhost，用于本机进程间通信，不发包到网络 |
                | ==0.0.0.0/0== | 全 0 / 默认 | 表示"本网络"或默认路由(0.0.0.0 作源表示本机未分配地址；作目的表默认路由) |
                | ==255.255.255.255== | 受限广播 | 本网广播，路由器不转发，只在本网段送达所有主机 |
                | ==网络号 + 全 1 主机== (如 192.168.1.255) | 定向广播 | 向指定网络广播；现代常禁用以防广播风暴/安全 |
                | ==网络号 + 全 0 主机== (如 192.168.1.0) | 网络地址 | 代表"这个网络本身"，不分配给主机(主机数因此减 2) |
              - ==注意==：==分类编址(A/B/C/D/E)已被 CIDR 取代，但仍是 408 常考基础；主机数均减 2(去掉网络地址和广播地址)==
          - ==子网划分与子网掩码==：==从主机号借若干位作"子网号"，把单个网络切成多个小子网，解决 IP 浪费、便于管理==；==要点：子网掩码(如 255.255.255.0)与 IP 按位与得网络地址；借 n 位→2ⁿ 个子网，每子网主机数 = 2^(原主机位−n) − 2==；==例：C 类 192.168.1.0/24 借 2 位→4 个子网(/.26)，每子网 62 台==
          - ==CIDR(无分类域间路由，Classless)==：==取消 A/B/C 固定分类，改用"IP 地址/前缀长度"(如 192.168.0.0/20)表示网络；核心：地址 = 网络前缀 + 主机号，前缀任意长度==；==要点：路由聚合(超网)——把多个连续小网合成一个大前缀路由，缩减路由表；如 192.168.0.0/24~192.168.7.0/24 可聚为 192.168.0.0/21==；==与子网划分相反(子网是向主机借位，CIDR 是合并网络)==；==最大优势：按需分配、减少地址浪费、抑制路由表膨胀==
        - 网络地址转换NAT
        - IPV6
        - 移动IP
      - 路由选择
        - ==路由表(转发依据)==：==路由器按"目的 IP"查表决定从哪个接口、发给哪个下一跳；现代用"最长前缀匹配"选最精确条目==；==典型表项字段：目的网络 / 子网掩码 / 下一跳 / 出接口==：

          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 250" font-family="Consolas, Microsoft YaHei, monospace" font-size="12">
            <text x="360" y="20" text-anchor="middle" font-size="14" font-weight="bold">路由表示例（最长前缀匹配）</text>
            <rect x="20" y="38" width="180" height="28" fill="#1565c0"/>
            <text x="110" y="57" text-anchor="middle" fill="#fff">目的网络</text>
            <rect x="200" y="38" width="120" height="28" fill="#1565c0"/>
            <text x="260" y="57" text-anchor="middle" fill="#fff">掩码/前缀</text>
            <rect x="320" y="38" width="170" height="28" fill="#1565c0"/>
            <text x="405" y="57" text-anchor="middle" fill="#fff">下一跳</text>
            <rect x="490" y="38" width="210" height="28" fill="#1565c0"/>
            <text x="595" y="57" text-anchor="middle" fill="#fff">出接口</text>
            <rect x="20" y="66" width="180" height="26" fill="#e3f2fd" stroke="#bbb"/>
            <text x="110" y="83" text-anchor="middle">192.168.1.0</text>
            <rect x="200" y="66" width="120" height="26" fill="#e3f2fd" stroke="#bbb"/>
            <text x="260" y="83" text-anchor="middle">/24</text>
            <rect x="320" y="66" width="170" height="26" fill="#e3f2fd" stroke="#bbb"/>
            <text x="405" y="83" text-anchor="middle">直接交付</text>
            <rect x="490" y="66" width="210" height="26" fill="#e3f2fd" stroke="#bbb"/>
            <text x="595" y="83" text-anchor="middle">eth0</text>
            <rect x="20" y="92" width="180" height="26" fill="#fff3e0" stroke="#bbb"/>
            <text x="110" y="109" text-anchor="middle">10.0.0.0</text>
            <rect x="200" y="92" width="120" height="26" fill="#fff3e0" stroke="#bbb"/>
            <text x="260" y="109" text-anchor="middle">/8</text>
            <rect x="320" y="92" width="170" height="26" fill="#fff3e0" stroke="#bbb"/>
            <text x="405" y="109" text-anchor="middle">10.1.1.1</text>
            <rect x="490" y="92" width="210" height="26" fill="#fff3e0" stroke="#bbb"/>
            <text x="595" y="109" text-anchor="middle">eth1</text>
            <rect x="20" y="118" width="180" height="26" fill="#e8f5e9" stroke="#bbb"/>
            <text x="110" y="135" text-anchor="middle">0.0.0.0</text>
            <rect x="200" y="118" width="120" height="26" fill="#e8f5e9" stroke="#bbb"/>
            <text x="260" y="135" text-anchor="middle">/0</text>
            <rect x="320" y="118" width="170" height="26" fill="#e8f5e9" stroke="#bbb"/>
            <text x="405" y="135" text-anchor="middle">203.0.113.1</text>
            <rect x="490" y="118" width="210" height="26" fill="#e8f5e9" stroke="#bbb"/>
            <text x="595" y="135" text-anchor="middle">eth2(默认)</text>
            <rect x="14" y="160" width="692" height="22" fill="#ffffff" stroke="none"/>
            <text x="20" y="176" font-size="11" fill="#444">查表：目的 IP 与每条掩码按位与，匹配且"前缀最长"者胜；全 0(/0) 即默认路由，兜底转发</text>
            <text x="20" y="205" font-size="11" fill="#444">示例：目的 10.2.3.4 → 与 /8 匹配(命中 10.0.0.0/8)，走 eth1→下一跳 10.1.1.1；目的 8.8.8.8 → 只匹配 /0 默认路由</text>
          </svg>

        - 路由选择算法
          - 静态路由
          - 动态路由
            - 距离向量路由
            - 链路状态路由
        - 路由协议
          - 自治系统内IGP
            - ==RIP(路由信息协议)==：==IGP 内部网关协议，典型的距离向量(DV)算法；要点如下==
              - ==度量==：==以"跳数(Hop Count)"为代价，每经一个路由器 +1；最大跳数 15，==16 视为不可达==== 
              - ==交换内容==：==路由器周期性(默认 30s)向邻居广播/组播整个路由表("传闻路由")；邻居据收到的表更新自身==
              - ==算法与收敛==：==Bellman-Ford(距离向量)；慢收敛、易出现路由环路；用==水平分割、毒性逆转、触发更新、抑制计时器==等机制防环==
              - ==路由更新步骤(距离向量迭代)==：
                - ==① 初始化==：==每个路由器仅知直连网络，距离=0(直连跳数 0)，其余置为不可达(16)==
                - ==② 交换==：==每 30s 向邻居发送自己的完整路由表(目的网络 + 距离 + 下一跳)==
                - ==③ 更新(收到邻居表)==：==对收到的每条目的，按下列规则处理==
                  - ==先 +1==：==新距离 = 邻居报的距离 + 1(加上自己到该邻居这一跳)==
                  - ==下一跳记为邻居==：==本条若有更新，下一跳一律填为发来路由表的邻居 N==
                  - ==表中没有该目的==：==直接加入新条目(目的 / 下一跳 N / 新距离)==
                  - ==表中已有且下一跳就是 N==：==直接更新(无条件采用邻居的值，哪怕距离变大——因为可能是邻居改路或该路由失效)==
                  - ==表中已有但下一跳不是 N==：==才比较大小：仅当 新距离 < 原距离 时更新，否则保留原条目==
                - ==④ 触发更新==：==某网络不可达或度量变优时，不必等 30s，立即广播通知邻居(加快收敛、配合毒性逆转防环)==
                - ==⑤ 收敛==：==经若干轮交换，全网路由表达到一致(所有可达网络距离最短且下一跳确定)即收敛完成==
              - ==版本==：==RIPv1 有类(不携子网掩码)、RIPv2 无类(携掩码、支持 CIDR/VLSM、组播 224.0.0.9)==；==基于 UDP 端口 520====
              - ==优缺点==：==优点：实现简单、开销小，适合小型网络；缺点：跳数限制(15)使网络规模受限、收敛慢、易环==
            - ==OSPF(开放最短路径优先)==：==IGP 内部网关协议，典型的链路状态(LS)路由协议；基于 Dijkstra(SPF)、分层 Area/骨干 Area 0、触发更新、收敛快无环；==传输层==：==直接封装在 IP 中(协议号 89)，==不是 UDP 也不是 TCP==(RIP 才用 UDP 520、BGP 才用 TCP 179)==；自带 Hello/LSAck 等可靠机制无需传输层可靠性；==优点==：==收敛快、无环、支持大型分层网络、度量(Cost=带宽)合理；==缺点==：==实现复杂、路由器与网络开销大==
          - 自治系统外BGP
            - BGP
          - ==IP组播==：=="一对多"高效通信：源只发一份，路由器按需复制转发给组成员；==用 D 类地址(224.0.0.0~239.255.255.255)==标识组，==只适用于 UDP==；本地组成员管理用 ==IGMP==(主机向路由器报告加入/离开组)，跨网络转发靠组播路由协议；常见保留地址 224.0.0.1(所有主机)、224.0.0.2(所有路由器)、224.0.0.5/6(OSPF)。==注意==：==组播地址不是某主机 IP，而是一组接收者的"组号"==
            - ==硬件组播(组播 MAC 映射)==：==以太网中 D 类 IP 组播地址要映射成 MAC 组播地址(以 01-00-5E 开头)==；==映射规则==：==MAC 组播地址 = 01-00-5E(前 24 位) + 第 24 位(0 位起算，即第 4 字节最高位)固定 0 + IP 组播地址的==低 23 位==(即 IP 后 23 位填入 MAC 的后 3 字节)==；==问题==：==D 类地址共 28 位可组播空间，只取低 23 位映射，==5 位未参与映射==，故一个组播 MAC 地址会对应 2⁵=32 个 IP 组播地址==；接收主机收到后需==网卡+软件(IGMP)双重过滤==，丢弃非本组的组播帧
    - ==传输层==
      - ==熟知名端口与对应应用(常用)==：
        - ==端口范围==：==熟知端口 0~1023、注册端口 1024~49151、动态/私有端口 49152~65535；端口为 16 位软件端口==
        - ==常用端口对照表==：

          | 端口 | 协议 | 应用 | 备注 |
          |---|---|---|---|
          | 20/21 | TCP | FTP | 21 控制连接、20 数据连接 |
          | 22 | TCP | SSH | 安全远程登录 |
          | 23 | TCP | Telnet | 远程登录(明文，不安全) |
          | 25 | TCP | SMTP | 发邮件 |
          | 53 | TCP/UDP | DNS | UDP 查、TCP 区传送 |
          | 67/68 | UDP | DHCP | 67 服务器、68 客户端 |
          | 69 | UDP | TFTP | 简单文件传输 |
          | 80 | TCP | HTTP | 万维网 |
          | 110 | TCP | POP3 | 收邮件 |
          | 143 | TCP | IMAP | 收邮件(更优) |
          | 161/162 | UDP | SNMP | 网络管理 |
          | 179 | TCP | BGP | 自治系统间路由 |
          | 443 | TCP | HTTPS | HTTP+SSL/TLS |
          | 520 | UDP | RIP | 内部路由 |
      - ==UDP==：==无连接、不可靠、首部小(8 字节)、支持广播/多播、适合实时音视频==
        - ==UDP 首部(固定 8 字节)==：

          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 470" font-family="Consolas, monospace">
            <rect x="0" y="0" width="720" height="470" fill="#fafafa"/>
            <!-- 伪首部标题 -->
            <rect x="14" y="10" width="692" height="26" fill="#f3e8ff" stroke="#a855f7"/>
            <text x="20" y="29" font-size="13" fill="#6b21a8">伪首部 Pseudo Header（仅参与校验和计算，<tspan fill="#b91c1c">不实际传输</tspan>，IPv4 可选 / IPv6 必算）</text>
            <!-- 伪首部 行1 源IP -->
            <rect x="14" y="44" width="692" height="34" fill="#f3e8ff" stroke="#a855f7"/>
            <text x="20" y="66" font-size="13" fill="#6b21a8">源 IP 地址（32 位 / 4 字节）</text>
            <!-- 伪首部 行2 目的IP -->
            <rect x="14" y="86" width="692" height="34" fill="#f3e8ff" stroke="#a855f7"/>
            <text x="20" y="108" font-size="13" fill="#6b21a8">目的 IP 地址（32 位 / 4 字节）</text>
            <!-- 伪首部 行3 零+协议 -->
            <rect x="14" y="128" width="692" height="34" fill="#f3e8ff" stroke="#a855f7"/>
            <text x="20" y="150" font-size="13" fill="#6b21a8">保留(8 位,置 0) + 协议号(8 位 = 17)（共 16 位 / 2 字节）</text>
            <!-- 伪首部 行4 UDP长度 -->
            <rect x="14" y="170" width="692" height="34" fill="#f3e8ff" stroke="#a855f7"/>
            <text x="20" y="192" font-size="13" fill="#6b21a8">UDP 总长度（16 位 / 2 字节，首部+数据）</text>
            <!-- UDP首部标题 -->
            <rect x="14" y="216" width="692" height="26" fill="#dbeafe" stroke="#3b82f6"/>
            <text x="20" y="235" font-size="13" fill="#1e3a8a">UDP 首部 Header（固定 8 字节，实际传输）</text>
            <!-- 行1 源端口 -->
            <rect x="14" y="250" width="692" height="34" fill="#dbeafe" stroke="#3b82f6"/>
            <text x="20" y="272" font-size="13" fill="#1e3a8a">源端口 Source Port（16 位 / 2 字节）</text>
            <!-- 行2 目的端口 -->
            <rect x="14" y="292" width="692" height="34" fill="#dbeafe" stroke="#3b82f6"/>
            <text x="20" y="314" font-size="13" fill="#1e3a8a">目的端口 Destination Port（16 位 / 2 字节）</text>
            <!-- 行3 长度 -->
            <rect x="14" y="334" width="692" height="34" fill="#dcfce7" stroke="#22c55e"/>
            <text x="20" y="356" font-size="13" fill="#14532d">长度 Length（16 位 / 2 字节，首部+数据总长，最小 8）</text>
            <!-- 行4 校验和 -->
            <rect x="14" y="376" width="692" height="34" fill="#fef9c3" stroke="#eab308"/>
            <text x="20" y="398" font-size="13" fill="#713f12">校验和 Checksum（16 位 / 2 字节，覆盖伪首部+UDP首部+数据）</text>
            <!-- 底部说明白底 -->
            <rect x="14" y="424" width="692" height="34" fill="#ffffff" stroke="none"/>
            <text x="20" y="446" font-size="11" fill="#444">校验和范围 = 伪首部(12B) + UDP首部(8B) + 数据(不足偶数字节补 0)；伪首部含 IP 地址仅用于校验、不传输</text>
          </svg>

          - ==校验和计算(二进制反码求和 / Internet 校验和)==：
            - ==① 拼接数据==：==伪首部(12B) + UDP首部(8B，校验和字段先置 0) + 数据；按 16 位(2 字节)为单位划分，总字节为奇数时末尾补一个全 0 字节凑偶(仅计算用，不发送)==
            - ==② 反码求和==：==各 16 位字作无符号数全相加；出现进位则把溢出的最高位 1 回加到最低位(循环进位)，反复直到无进位==
            - ==③ 取反得校验和==：==把上一步的和按位取反(反码)，即得校验和字段值，填入 UDP 首部 Checksum==
            - ==④ 接收方验证==：==把"伪首部 + 首部(校验和按 0) + 数据"同样反码求和，结果应为全 1(0xFFFF)；非全 1 即出错，UDP 直接丢弃(IPv4)/丢弃并回 ICMP(IPv6)==
            - ==易错点==：==求和是反码(ones' complement)不是补码、进位要回卷；校验和字段自身先置 0；伪首部含 IP 地址可检出"送错主机"==

      - ==TCP==：==面向连接、可靠、字节流、全双工；三次握手建立连接、四次挥手释放连接==；
        - ==TCP 首部(固定 20 字节，含选项最大 60 字节)==：

          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 310" font-family="Consolas, monospace">
            <rect x="0" y="0" width="720" height="310" fill="#fafafa"/>
            <!-- 行1 源/目的端口 -->
            <rect x="14" y="14" width="346" height="34" fill="#dbeafe" stroke="#3b82f6"/>
            <text x="20" y="36" font-size="13" fill="#1e3a8a">源端口 Source Port（16 位 / 2 字节）</text>
            <rect x="372" y="14" width="334" height="34" fill="#dbeafe" stroke="#3b82f6"/>
            <text x="378" y="36" font-size="13" fill="#1e3a8a">目的端口 Destination Port（16 位 / 2 字节）</text>
            <!-- 行2 序号 -->
            <rect x="14" y="56" width="692" height="34" fill="#dcfce7" stroke="#22c55e"/>
            <text x="20" y="78" font-size="13" fill="#14532d">序号 Sequence Number（32 位 / 4 字节，本报文段首字节的字节流编号）</text>
            <!-- 行3 确认号 -->
            <rect x="14" y="98" width="692" height="34" fill="#dcfce7" stroke="#22c55e"/>
            <text x="20" y="120" font-size="13" fill="#14532d">确认号 Acknowledgment Number（32 位 / 4 字节，期望收到的下一字节序号，ACK=1 才有效）</text>
            <!-- 行4 数据偏移/保留/控制位/窗口 -->
            <rect x="14" y="140" width="120" height="34" fill="#fef9c3" stroke="#eab308"/>
            <text x="20" y="162" font-size="12" fill="#713f12">数据偏移 4b</text>
            <rect x="142" y="140" width="120" height="34" fill="#fef9c3" stroke="#eab308"/>
            <text x="148" y="162" font-size="12" fill="#713f12">保留 6b</text>
            <rect x="270" y="140" width="180" height="34" fill="#fee2e2" stroke="#ef4444"/>
            <text x="276" y="162" font-size="12" fill="#991b1b">控制位 URG·ACK·PSH·RST·SYN·FIN 6b</text>
            <rect x="458" y="140" width="248" height="34" fill="#dbeafe" stroke="#3b82f6"/>
            <text x="464" y="162" font-size="12" fill="#1e3a8a">窗口 Window（16 位 / 2 字节，流量控制）</text>
            <!-- 行5 校验和/紧急指针 -->
            <rect x="14" y="182" width="346" height="34" fill="#fef9c3" stroke="#eab308"/>
            <text x="20" y="204" font-size="12" fill="#713f12">校验和 Checksum（16 位 / 2 字节，含伪首部）</text>
            <rect x="372" y="182" width="334" height="34" fill="#dbeafe" stroke="#3b82f6"/>
            <text x="378" y="204" font-size="12" fill="#1e3a8a">紧急指针 Urgent Pointer（16 位，URG=1 时有效）</text>
            <!-- 行6 选项 -->
            <rect x="14" y="224" width="692" height="34" fill="#f3e8ff" stroke="#a855f7"/>
            <text x="20" y="246" font-size="12" fill="#6b21a8">选项 Options（可变 0~40 字节） + 填充 Padding（凑 4 字节整数倍）；MSS/窗口扩大/时间戳/选择确认 SACK</text>
            <!-- 底部说明白底 -->
            <rect x="14" y="270" width="692" height="30" fill="#ffffff" stroke="none"/>
            <text x="20" y="290" font-size="11" fill="#444">数据偏移=首部长度(单位 4 字节)，故首部最小 20B、最大 60B；校验和算法同 UDP(伪首部+首部+数据反码求和)，对 TCP 必算</text>
          </svg>

        - ==连接管理==：
          - ==TCP 三次握手（建立连接）==：

            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 270" font-family="Consolas, monospace">
              <rect x="0" y="0" width="720" height="270" fill="#fafafa"/>
              <rect x="55" y="12" width="140" height="28" fill="#dbeafe" stroke="#3b82f6"/>
              <text x="73" y="31" font-size="13" fill="#1e3a8a">客户端 Client</text>
              <rect x="525" y="12" width="140" height="28" fill="#dcfce7" stroke="#22c55e"/>
              <text x="543" y="31" font-size="13" fill="#14532d">服务器 Server</text>
              <!-- 纵向生命线 -->
              <line x1="125" y1="50" x2="125" y2="242" stroke="#94a3b8" stroke-dasharray="4 4"/>
              <line x1="595" y1="50" x2="595" y2="242" stroke="#94a3b8" stroke-dasharray="4 4"/>
              <!-- 客户端状态(竖线上长条，高度=该状态持续时间) -->
              <rect x="80" y="50" width="90" height="46" fill="#bfdbfe" stroke="#3b82f6"/>
              <rect x="80" y="96" width="90" height="80" fill="#fef08a" stroke="#eab308"/>
              <rect x="80" y="176" width="90" height="66" fill="#bbf7d0" stroke="#22c55e"/>
              <!-- 服务器状态 -->
              <rect x="550" y="50" width="90" height="46" fill="#bbf7d0" stroke="#22c55e"/>
              <rect x="550" y="96" width="90" height="80" fill="#fef08a" stroke="#eab308"/>
              <rect x="550" y="176" width="90" height="66" fill="#bbf7d0" stroke="#22c55e"/>
              <!-- 报文(横向，仅标报文内容，绘于状态条之上) -->
              <line x1="125" y1="96" x2="595" y2="96" stroke="#ef4444" stroke-width="2"/>
              <polygon points="595,96 583,91 583,101" fill="#ef4444"/>
              <text x="250" y="90" font-size="12" fill="#991b1b">① SYN=1, seq=x</text>
              <line x1="595" y1="136" x2="125" y2="136" stroke="#ef4444" stroke-width="2"/>
              <polygon points="125,136 137,131 137,141" fill="#ef4444"/>
              <text x="220" y="130" font-size="12" fill="#991b1b">② SYN=1, ACK=1, seq=y, ack=x+1</text>
              <line x1="125" y1="176" x2="595" y2="176" stroke="#ef4444" stroke-width="2"/>
              <polygon points="595,176 583,171 583,181" fill="#ef4444"/>
              <text x="235" y="170" font-size="12" fill="#991b1b">③ ACK=1, seq=x+1, ack=y+1</text>
              <!-- 状态文字(居中于长条) -->
              <text x="125" y="77" font-size="12" fill="#1e40af" text-anchor="middle">CLOSED</text>
              <text x="125" y="141" font-size="12" fill="#854d0e" text-anchor="middle">SYN_SENT</text>
              <text x="125" y="214" font-size="12" fill="#14532d" text-anchor="middle">ESTABLISHED</text>
              <text x="595" y="77" font-size="12" fill="#14532d" text-anchor="middle">LISTEN</text>
              <text x="595" y="141" font-size="12" fill="#854d0e" text-anchor="middle">SYN_RCVD</text>
              <text x="595" y="214" font-size="12" fill="#14532d" text-anchor="middle">ESTABLISHED</text>
              <text x="20" y="262" font-size="11" fill="#444">双方确认收/发能力正常、协商初始序号(ISN)；SYN 洪泛攻击需 SYN Cookie 防御</text>
            </svg>

            - ==① SYN==：==客户端 CLOSED→SYN_SENT，发 SYN=1、seq=x(随机初始序号)==
            - ==② SYN+ACK==：==服务器 LISTEN→SYN_RCVD，回 SYN=1、ACK=1、seq=y、ack=x+1==
            - ==③ ACK==：==客户端 SYN_SENT→ESTABLISHED，发 ACK=1、seq=x+1、ack=y+1；服务器收后 ESTABLISHED==
            - ==作用==：==双方确认彼此"收/发能力正常"、协商初始序号(ISN)、分配资源；==SYN 洪泛攻击==(伪造 SYN 占半连接队列)需 SYN Cookie 防御==
          - ==TCP 四次挥手（释放连接）==：

            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 320" font-family="Consolas, monospace">
              <rect x="0" y="0" width="720" height="320" fill="#fafafa"/>
              <rect x="55" y="12" width="140" height="28" fill="#dbeafe" stroke="#3b82f6"/>
              <text x="73" y="31" font-size="13" fill="#1e3a8a">主动方 Active</text>
              <rect x="525" y="12" width="140" height="28" fill="#dcfce7" stroke="#22c55e"/>
              <text x="543" y="31" font-size="13" fill="#14532d">被动方 Passive</text>
              <!-- 纵向生命线 -->
              <line x1="125" y1="50" x2="125" y2="300" stroke="#94a3b8" stroke-dasharray="4 4"/>
              <line x1="595" y1="50" x2="595" y2="300" stroke="#94a3b8" stroke-dasharray="4 4"/>
              <!-- 主动方状态长条(高度=状态持续时间) -->
              <rect x="80" y="50" width="90" height="44" fill="#bbf7d0" stroke="#22c55e"/>
              <rect x="80" y="94" width="90" height="34" fill="#fef08a" stroke="#eab308"/>
              <rect x="80" y="128" width="90" height="68" fill="#fef08a" stroke="#eab308"/>
              <rect x="80" y="196" width="90" height="54" fill="#fef08a" stroke="#eab308"/>
              <rect x="80" y="250" width="90" height="50" fill="#bfdbfe" stroke="#3b82f6"/>
              <!-- 被动方状态长条 -->
              <rect x="550" y="50" width="90" height="44" fill="#bbf7d0" stroke="#22c55e"/>
              <rect x="550" y="94" width="90" height="68" fill="#fef08a" stroke="#eab308"/>
              <rect x="550" y="162" width="90" height="34" fill="#fef08a" stroke="#eab308"/>
              <rect x="550" y="196" width="90" height="104" fill="#bfdbfe" stroke="#3b82f6"/>
              <!-- 报文(横向，仅标报文内容，绘于状态条之上) -->
              <line x1="125" y1="94" x2="595" y2="94" stroke="#ef4444" stroke-width="2"/>
              <polygon points="595,94 583,89 583,99" fill="#ef4444"/>
              <text x="260" y="88" font-size="12" fill="#991b1b">① FIN=1, seq=u</text>
              <line x1="595" y1="128" x2="125" y2="128" stroke="#ef4444" stroke-width="2"/>
              <polygon points="125,128 137,123 137,133" fill="#ef4444"/>
              <text x="255" y="122" font-size="12" fill="#991b1b">② ACK=1, ack=u+1</text>
              <line x1="595" y1="162" x2="125" y2="162" stroke="#ef4444" stroke-width="2"/>
              <polygon points="125,162 137,157 137,167" fill="#ef4444"/>
              <text x="235" y="156" font-size="12" fill="#991b1b">③ FIN=1, seq=w, ack=u+1</text>
              <line x1="125" y1="196" x2="595" y2="196" stroke="#ef4444" stroke-width="2"/>
              <polygon points="595,196 583,191 583,201" fill="#ef4444"/>
              <text x="255" y="190" font-size="12" fill="#991b1b">④ ACK=1, ack=w+1</text>
              <!-- 状态文字(居中于长条) -->
              <text x="125" y="73" font-size="12" fill="#14532d" text-anchor="middle">ESTABLISHED</text>
              <text x="125" y="113" font-size="12" fill="#854d0e" text-anchor="middle">FIN_WAIT_1</text>
              <text x="125" y="162" font-size="12" fill="#854d0e" text-anchor="middle">FIN_WAIT_2</text>
              <text x="125" y="223" font-size="12" fill="#854d0e" text-anchor="middle">TIME_WAIT</text>
              <text x="125" y="278" font-size="12" fill="#1e40af" text-anchor="middle">CLOSED</text>
              <text x="595" y="73" font-size="12" fill="#14532d" text-anchor="middle">ESTABLISHED</text>
              <text x="595" y="129" font-size="12" fill="#854d0e" text-anchor="middle">CLOSE_WAIT</text>
              <text x="595" y="180" font-size="12" fill="#854d0e" text-anchor="middle">LAST_ACK</text>
              <text x="595" y="250" font-size="12" fill="#1e40af" text-anchor="middle">CLOSED</text>
              <text x="20" y="312" font-size="11" fill="#444">全双工需双向各关一次；被动方收 FIN 后可能仍有数据要发，故 ACK 与 FIN 分两次(四次)；主动方 TIME_WAIT 等 2MSL</text>
            </svg>

            - ==① FIN==：==主动方 ESTABLISHED→FIN_WAIT_1，发 FIN=1、seq=u==
            - ==② ACK==：==被动方→CLOSE_WAIT，回 ACK=1、ack=u+1；主动方收后 FIN_WAIT_2(半关闭，仍可收)==
            - ==③ FIN==：==被动方数据发完→LAST_ACK，发 FIN=1、seq=w、ack=u+1==
            - ==④ ACK==：==主动方→TIME_WAIT(等 2MSL 防旧报文+确保对方收到 ACK)→CLOSED；被动方收 ACK→CLOSED==
            - ==为什么四次==：==TCP 全双工，关闭需双向各关一次；被动方收到 FIN 后可能还有数据要发，故 ACK 与 FIN 分两次==
        - ==可靠传输==：
          - ==序号与确认==：==每字节编序号，确认号=期望收到的下一字节(seq)；累计确认，超时或收到重复 ACK 触发重传==
          - ==超时重传(RTO)==：==未按时收到确认即重发；RTO 随 RTT 动态估算(指数加权移动平均)==
          - ==快重传==：==收到 3 个重复 ACK 即认为报文丢失，不等超时就重传(提高吞吐)==
          - ==校验和 + 重排去重==：==校验和检错丢弃；接收方按序号重组、丢弃重复段==
        - ==流量控制(点对点、抑制发送方)==：
          - ==基于接收窗口 rwnd==：==接收方在 ACK 首部"窗口"字段通告当前可用缓存，发送方窗口 ≤ rwnd，防止淹没接收方==
          - ==零窗口处理==：==rwnd=0 时发送方停止发送并启动==持续计时器==，周期性发==窗口探测报文==探活==
        - ==拥塞控制(全局、防网络过载)==：
          - ==拥塞窗口 cwnd + 发送窗口=min(cwnd, rwnd)==：==发送方维护 cwnd 随网络状况增减==
          - ==慢开始==：==cwnd 从 1 开始，每收一轮确认==指数增长==(×2)，到==慢开始门限 ssthresh==停止==
          - ==拥塞避免==：==cwnd ≥ ssthresh 后改为==每轮 +1(线性增长)==，拥塞前缓慢爬升==
          - ==拥塞发生==：==超时→判定严重拥塞：ssthresh=cwnd/2、cwnd=1，重回慢开始；==3 个重复 ACK→快重传并进入快恢复==
          - ==快恢复==：==ssthresh=cwnd/2、cwnd=ssthresh(或直接 +3)，转而执行拥塞避免(不回到 1)；==Reno 用快恢复，Tahoe 无==
      - ==端口==：==软件端口(16 位)，熟知端口 0~1023、注册端口、临时端口；复用与分用==
    - ==应用层==
      - ==DNS(域名系统)==：==域名→IP 的分布式数据库；==端口 53，查询用 UDP、区传送用 TCP==；==递归查询(主机→本地 DNS 代查到底) / 迭代查询(本地 DNS 逐级问根/TLD/权威)==；==层级==：根(. )→ 顶级域 TLD(com./cn./org.)→ 权威(Authoritative)→ 主机；==记录类型==：==A(域名→IPv4)、AAAA(→IPv6)、CNAME(别名)、MX(邮件)、NS(授权域名服务器)、PTR(反向)==
        - ==解析过程(典型)==：==主机查本地 DNS → 本地向根(返回 TLD 服务器) → 向 TLD(返回权威服务器) → 向权威(返回目标 IP) → 本地缓存并返回主机==
        - ==缓存==：==各级服务器按 TTL 缓存，减少查询延迟与根服务器压力==
      - ==HTTP / HTTPS==：==请求/响应模型、==无状态==(靠 Cookie/Session 维持)；==HTTP 方法==：==GET/POST/PUT/DELETE、状态码 1xx~5xx(200 成功、301 重定向、404 未找到、500 服务端错)==；==HTTPS==：==HTTP + SSL/TLS 加密(端口 443)，含==证书认证 + 对称密钥协商==，防窃听/篡改/冒充==
        - ==HTTP 与连接==：==HTTP/1.0 默认非持久连接，HTTP/1.1 默认持久连接(Keep-Alive)、支持管线化；HTTP/2 多路复用；==Cookie== 存在客户端、==Session== 存在服务端
      - ==FTP / TFTP==：==FTP 使用==两条 TCP 连接==：==控制连接(端口 21，全程保持) + 数据连接(端口 20，传文件时建立、主动/被动 PASV 模式)==；==匿名/授权登录、二进制/ASCII 传输模式==；==TFTP 基于 UDP、端口 69、简单停等、用于无盘启动/小文件下发、不可靠需应用层补==
      - ==电子邮件==：==SMTP(发)、POP3/IMAP(收)、MIME(多媒体)==
        - ==组成结构(邮件 = 信封 + 首部 + 正文)==：
          - ==信封 Envelope==：==由邮件系统传输用，含实际收发件人地址(MAIL FROM / RCPT TO)，==用户不可见、由 SMTP 命令生成==
          - ==首部 Header==：==用户可见的元信息，关键字:字段 形式——==From(发件人)、To(收件人)、Subject(主题)、Date(日期)、Cc(抄送)、Reply-To、Message-ID== 等，空行与正文分隔
          - ==正文 Body==：==实际内容；纯文本 ASCII，非文本/附件靠 MIME 编码后放入正文
        - ==信息格式与 MIME 扩展==：
          - ==RFC 822 基本格式==：==仅支持 7 位 ASCII 文本，结构为"首部字段 + 空行 + 正文"==
          - ==MIME(多用途网际邮件扩充)==：==让邮件可带非 ASCII 文本、图片/音频/视频/附件；新增首部字段==：==MIME-Version、Content-Type(类型/子类型，如 text/html、multipart/mixed 多部分)、Content-Transfer-Encoding(Base64/Quoted-Printable 编码)==；==仍套在 SMTP+RFC822 之上，不另起协议==
        - ==收发协议分工==：==SMTP(端口 25，推/发，ASCII+ MIME 编码) → 服务器；POP3(端口 110，下载到本地、简单)/ IMAP(端口 143，服务器端管理、多端同步) 拉/收==
      - ==万维网 WWW==：==URL、HTML、静态/动态页面==
      - ==DHCP==：==动态分配 IP（广播Discover-Offer-Request-ACK）==
      - ==P2P / 网络管理 SNMP==
    - ==重要专题与计算==
      - ==时延与信道利用率==：==总时延=发送+传播+处理+排队；RTT；信道利用率与滑动窗口关系==
      - ==滑动窗口与流量/拥塞控制==：==发送窗口上限=min(拥塞窗口, 接收窗口)；GBN/SR 窗口取值范围==
      - ==CRC 与校验==：==生成多项式、模2除法、FCS 帧检验序列==
      - ==子网划分与 CIDR 计算==：==给定 IP 与掩码求网络号/主机范围/可用地址数；VLSM、路由聚合==
      - ==网络安全基础==：==对称加密/非对称加密、数字签名、报文摘要、中间人攻击、防火墙、DoS；SSL/TLS 握手==
      - ==协议对比与易混点==：==电路交换 vs 分组交换；TCP vs UDP；CSMA/CD vs CSMA/CA；IPv4 vs IPv6；RIP vs OSPF==
- ==政治（101 思想政治理论，满分100 / 3h）==
  - ==大纲考查模块（5 部分，约 100 个专题点，逐点背）==
    - ==马原（约24%，28点）==
      - ==哲学（16点）==
        1. 唯物论：物质、意识、实践
        2. 世界的物质统一性
        3. 辩证法总特征：联系、发展
        4. 对立统一规律（矛盾）
        5. 质量互变规律
        6. 否定之否定规律
        7. 五对范畴：现象与本质
        8. 原因与结果、必然与偶然
        9. 可能与现实、内容与形式
        10. 认识论：实践决定认识
        11. 感性认识与理性认识
        12. 真理、价值与真理标准
        13. 唯物史观：社会存在与社会意识
        14. 生产力与生产关系
        15. 经济基础与上层建筑
        16. 人民群众与杰出人物
      - ==政经（8点）==
        1. 商品二因素：使用价值、价值
        2. 劳动二重性：具体、抽象
        3. 价值规律与货币职能
        4. 剩余价值：绝对、相对
        5. 资本有机构成与积累
        6. 资本循环与周转
        7. 垄断资本主义
        8. 国家垄断资本主义
      - ==科社（4点）==
        1. 科学社会主义的诞生
        2. 无产阶级革命与专政
        3. 社会主义发展道路
        4. 共产主义基本特征
    - ==毛中特（约30%，含新思想，29点）==
      - ==毛泽东思想（6点）==
        1. 新民主主义革命性质与对象
        2. 革命动力与领导权
        3. 农村包围城市道路
        4. 三大法宝：统一战线、武装斗争、党建
        5. 社会主义改造：三大改造
        6. 社会主义建设初步探索
      - ==中特理论体系（5点）==
        1. 邓小平理论：社会主义本质
        2. 社会主义初级阶段理论
        3. 改革开放与市场经济
        4. 三个代表重要思想
        5. 科学发展观
      - ==新思想（18点）==
        1. 十个明确、十四个坚持
        2. 十三个方面成就
        3. 中国式现代化特征
        4. 中国式现代化本质要求
        5. 新发展理念：创新、协调、绿色、开放、共享
        6. 新发展格局与高质量发展
        7. 共同富裕
        8. 全过程人民民主
        9. 全面深化改革
        10. 全面依法治国
        11. 全面从严治党
        12. 习近平经济思想
        13. 习近平法治思想
        14. 习近平文化思想
        15. 习近平生态文明思想
        16. 习近平强军思想
        17. 习近平外交思想
        18. 人类命运共同体
    - ==史纲（约14%，21点）==
      - ==旧民主主义革命（5点）==
        1. 鸦片战争与中国半殖民地化
        2. 太平天国农民战争
        3. 洋务运动与自强求富
        4. 戊戌变法与维新思潮
        5. 辛亥革命与共和建立
      - ==新民主主义革命（6点）==
        1. 五四运动与马克思主义传播
        2. 中国共产党成立
        3. 第一次国共合作与北伐
        4. 土地革命战争
        5. 抗日战争与统一战线
        6. 解放战争与新中国成立
      - ==社会主义革命与建设（3点）==
        1. 新中国成立与政权巩固
        2. 三大改造与制度确立
        3. 建设探索与曲折
      - ==改革开放与新时代（3点）==
        1. 十一届三中全会与改革开放
        2. 中国特色社会主义道路
        3. 新时代历史性成就
      - ==四个选择（4点）==
        1. 选择了马克思主义
        2. 选择了中国共产党
        3. 选择了社会主义道路
        4. 选择了改革开放
    - ==思修 / 德法（约16%，13点）==
      - ==思想修养（6点）==
        1. 人生观：目的、态度、价值
        2. 价值观与核心价值观
        3. 理想信念与中国精神
        4. 爱国主义与民族精神
        5. 社会公德与职业道德
        6. 家庭美德与个人品德
      - ==法治部分（7点）==
        1. 宪法：根本法与原则
        2. 公民基本权利与义务
        3. 民法典：总则、物权、合同
        4. 人格权、婚姻、继承、侵权
        5. 刑法：犯罪构成与刑罚
        6. 行政法与诉讼法基础
        7. 法治思维与权利义务观
    - ==时政 + 当代（约16%，9点）==
      - ==时政（4点）==
        1. 重要会议与文件（二十大、两会）
        2. 重大科技与工程成就
        3. 重要外交事件与倡议
        4. 国内重大政策与纪念活动
      - ==当代（5点）==
        1. 经济全球化与区域一体化
        2. 世界多极化与大国关系
        3. 联合国与全球治理
        4. 非传统安全威胁
        5. 中国外交与人类命运共同体
- 英语二（30天速成高分计划，满分100 / 3h）
  - ==目标拆解（分值权重）==：阅读A 40 + 阅读B 10 = ==50（命根，决定上限）==；写作 25（小10+大15）；翻译 15；完形 10（最后做、性价比低）
  - ==总策略==：==词汇从真题里背（复现率最高）==；阅读用精读法；写作背模板；翻译练整段通顺；完形靠语感捡分
  - ==阶段一 打底（Day 1-10）词汇+阅读入门==
    - 每日：精读英语二真题阅读 1-2 篇（2010 起顺做）+ 抄背生词；APP 刷"真题词书" 30min
    - 目标：熟悉 4 类题型套路（细节/主旨/推断/态度），词汇量上来
    - 第10天：做一套早年真题自测，定位弱项
  - ==阶段二 强化（Day 11-20）阅读+翻译+新题型==
    - 每日：真题阅读 2 篇精读 + 阅读B 新题型专项（多项对应/小标题）+ 每周 3 次英译汉整段练习
    - 重点：阅读错题归类复盘；翻译求"中文通顺"而非字对字硬译
    - 第20天：再模考一套，对比阶段一成绩
  - ==阶段三 写作+套卷（Day 21-27）==
    - 小作文：背 6 类应用文模板（建议/道歉/通知/投诉/邀请/求职）
    - 大作文：背图表作文模板（描述数据→分析原因→总结）+ 高频数据表达（上升/占比/对比）
    - 每周 2 套完整模考（严格 3h 计时，练节奏）
  - ==阶段四 冲刺（Day 28-30）==
    - 每天 1 套近年真题/模拟（2021-2025 优先），全真计时
    - 复盘错题本 + 背熟写作模板 + 完形技巧（逻辑连接词、固定搭配）
    - 考前一天只做轻量保温，调作息
  - ==每日时间分配参考==：阅读精读 70-80min / 单词 30min / 翻译或写作 30min / 错题 20min
  - ==救命技巧==：阅读==先题后文、定位句精读==；完形最后做、答案分布较均衡；作文模板+书写工整多拿分
  - ==小作文 6 类应用文模板（~100词，10分）==
    - ==通用结构==：Dear ___ , / 目的句（I am writing to...）/ 2-3 点展开 / 结尾句（I would appreciate...）/ Yours sincerely, + 署名
    - ==建议信==：I am writing to express my view on...; I would suggest that...; I hope my suggestions help.
    - ==道歉信==：I am writing to apologize for...; Please accept my sincere apology; I will... to make up.
    - ==投诉信==：I am writing to complain about...; I request a prompt solution; I look forward to your reply.
    - ==邀请信==：I would like to invite you to...; The event will be held at...; Your presence would honor us.
    - ==求职/申请信==：I am applying for the position of...; I am qualified because...; I enclose my résumé for review.
    - ==通知==：Notice / This is to inform that...; All are welcome to attend; For details contact...
  - ==大作文 图表模板（~150词，15分）三段式==
    - ==第一段 描述数据==：The chart/line/bar/pie shows/illustrates... from X to Y. / As is shown, ... increased rose/dropped significantly.
    - ==第二段 分析原因==：Several factors account for this. First, ...; Moreover, ...; What's more, ... (经济/社会/政策/观念等角度)
    - ==第三段 总结展望==：In conclusion, the trend is likely to continue; It is advisable that... / we should...
    - ==高频数据表达==：上升 rise/increase/climb/soar；下降 decline/fall/drop/plunge；占比 account for/make up；对比 in contrast/on the contrary；平稳 remain stable
  - ==英语二高频核心词表（真题复现率最高，分组背）==
    - ==阅读态度词==：positive, negative, neutral, skeptical, optimistic, pessimistic, critical, approving, objective, biased
    - ==逻辑连接词==：however, nevertheless, therefore, furthermore, consequently, whereas, nonetheless, likewise
    - ==经济商业==：inflation, recession, revenue, profit, consumption, economy, market, corporation, investment, stimulate
    - ==社会教育==：individual, community, phenomenon, curriculum, compulsory, upbringing, inequality, welfare, circumstance
    - ==科技环境==：technology, innovation, sustainable, emission, renewable, pollution, digital, artificial, significant
    - ==写作万能动词/名词==：improve, enhance, promote, reflect, indicate, illustrate, phenomenon, consequence, measure, tendency
- 学习
  - 第一遍过知识点
  - 第二遍过全局结构
  - 第三遍过习题
  - 第四遍过考点
  - 第五遍过考点下的习题
- 方法
  - 返工
    - 计划
    - 习惯
    - 失误
  - 0 - 100
    - 先给后要
      - 用技能换信任
      - 用信息换位置
      - 用资源换联盟
    - 建系统不建团队
      - 明确利益分配
      - 最小最战单元进行授权
      - 建立信息流通机制
      - 建立退出机制
  - 整体局部的分类和关系(图形表示)
    - 目标
      - 宏观
      - 微观
    - 过程
      - 实践(微观)
        - 方案
        - 检错
        - 纠错
      - 认识(宏观)
      - 再实践(宏观)
    - 结果
      - 定义
      - 性质
      - 公式
      - 方法
- 书籍
  - [ ] DR_CAN 控制之美
  - [ ] 离散数学
  - [ ] 通讯原理
  - [ ] David.C.Lay 线性代数及其应用
  - [ ] 《论语今读》——李泽厚（哲学视角，现代性解读）
  - [ ] 《孔子的智慧》——林语堂（通俗易懂，富有温度）
  - [ ] 《论语讲义》——钱穆（严谨、尊重原意）
