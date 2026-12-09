# week12

第 12 周作业两章合并: 第 2 章位势方程 10 题 (2.1, 2.5, 2.6, 2.9, 2.10, 2.12, 2.14, 2.19, 2.20, 2.22), 第 3 章热传导方程 7 题 (3.1, 3.2, 3.5, 3.6, 3.8, 3.9, 3.11).

第 2 章这批集中在 Green 函数与 Poisson 公式: 2.1 是 $\Delta u=f$ 有解而 $u\notin C^2$ 的反例, 2.5, 2.6, 2.19 靠极值原理, 2.9, 2.10, 2.12, 2.14, 2.20 落在镜像法与 Poisson 核上, 2.22 是外问题的存在性.

第 3 章这批一边是极值原理 (3.1, 3.2, 3.8), 一边是 Fourier 变换与 Poisson 公式 (3.5, 3.6, 3.9, 3.11).

题干照 "偏微分方程导论" (李海刚, 科学出版社 2025) 抄: 习题 2 在 p68–70, 习题 3 在 p95–96. 题号与记号保持原样: $Q_T$ 是柱形区域, $\partial_pQ_T$ 是抛物边界, $\omega_n$ 是 $\mathbb{R}^n$ 中单位球面的面积.

## 第 2 章 位势方程

### 习题 2.1

在 $B_{1/2}=\left\{(x,y)\in\mathbb{R}^2:x^2+y^2<\frac14\right\}$ 上定义函数

$$
u(x,y)=\begin{cases}
(x^2-y^2)\left(-\ln(x^2+y^2)\right)^{\frac12}, & (x,y)\in B_{1/2}\setminus\{0\},\\
0, & (x,y)=(0,0)
\end{cases}
$$

和

$$
f(x,y)=\begin{cases}
-\dfrac{x^2-y^2}{x^2+y^2}\left(4\left(-\ln(x^2+y^2)\right)^{-\frac12}+\left(-\ln(x^2+y^2)\right)^{-\frac32}\right), & (x,y)\in B_{1/2}\setminus\{0\},\\
0, & (x,y)=(0,0).
\end{cases}
$$

试证明: $u\in C^1(B_{1/2})\cap C^2(B_{1/2}\setminus\{0\})$, $f\in C^0(B_{1/2})$, 并且在 $B_{1/2}\setminus\{0\}$ 中 $\Delta u=f(x,y)$; 但是 $u\notin C^2(B_{1/2})$.

### 习题 2.5

设 $\Omega$ 是 $\mathbb{R}^n$ 中的有界区域, $\varphi\in C^0(\partial\Omega)$, $u\in C^2(\Omega)\cap C^0(\overline{\Omega})$ 是问题

$$
\begin{cases}
\Delta u(x)=u^3(x)-u(x), & x\in\Omega,\\
u(x)=\varphi(x), & x\in\partial\Omega
\end{cases}
$$

的解. 证明: 若 $\max_{\partial\Omega}\lvert\varphi\rvert\le1$, 则 $\max_{\overline{\Omega}}\lvert u\rvert\le1$.

### 习题 2.6

设 $\Omega$ 是 $\mathbb{R}^n$ 中的有界区域, $f\in C^0(\overline{\Omega})$, $\varphi\in C^0(\partial\Omega)$. 证明: 下面 Laplace 方程 Dirichlet 外问题

$$
\begin{cases}
\Delta u(x)=f(x), & x\in\mathbb{R}^n\setminus\overline{\Omega},\\
u(x)=\varphi(x), & x\in\partial\Omega,\\
\lim_{x\to\infty}u(x)=0
\end{cases}
$$

的解在 $C^2(\mathbb{R}^n\setminus\overline{\Omega})\cap C^0(\mathbb{R}^n\setminus\Omega)$ 中的唯一性和稳定性 (即解连续依赖于边界数据).

### 习题 2.9

试证: 若 $\varphi\in C^0(\mathbb{R}^{n-1})\cap L^\infty(\mathbb{R}^{n-1})$, 则由 (2.5.9) 给出的 $u\in C^\infty(\mathbb{R}^n_+)\cap L^\infty(\mathbb{R}^n_+)$ 且满足

$$
\begin{cases}
\Delta u=0, & x\in\mathbb{R}^n_+,\\
\lim_{x\to x_0}u(x)=\varphi(x_0), & x_0\in\partial\mathbb{R}^n_+.
\end{cases}
$$

其中 (2.5.9) 是上半空间的 Poisson 公式

$$
u(x)=\frac{2x_n}{\omega_n}\int_{\mathbb{R}^{n-1}}\frac{\varphi(y')}{\left(\lvert x'-y'\rvert^2+x_n^2\right)^{\frac n2}}\,dy'.
$$

### 习题 2.10

设 $B_r\equiv\{x\in\mathbb{R}^n:\lvert x\rvert<r\}$, $f\in C^0(\overline{B_r})$, $\varphi\in C^0(\partial B_r)$, $u\in C^2(B_r)\cap C^0(\overline{B_r})$ 是 Dirichlet 问题

$$
\begin{cases}
\Delta u=f(x), & x\in B_r,\\
u=\varphi(x), & x\in\partial B_r
\end{cases}
$$

的解. 证明: 当 $n\ge3$ 时,

$$
u(0)=\frac1{\omega_nr^{n-1}}\int_{\partial B_r}\varphi(x)\,dS+\frac1{(n-2)\omega_n}\int_{B_r}\left(\frac1{r^{n-2}}-\frac1{\lvert x\rvert^{n-2}}\right)f(x)\,dx;
$$

当 $n=2$ 时,

$$
u(0)=\frac1{2\pi r}\int_{\partial B_r}\varphi(x)\,dS+\frac1{2\pi}\int_{B_r}\left(\ln\lvert x\rvert-\ln r\right)f(x)\,dx.
$$

### 习题 2.12

求 Laplace 方程在单位圆外部区域 $\Omega=\mathbb{R}^2\setminus B_1(0)$ 上的 Green 函数.

### 习题 2.14

设 $\mathbb{R}^2_+=\{(x_1,x_2):x_1\in\mathbb{R}^1,\ x_2>0\}$, 求 Dirichlet 问题

$$
\begin{cases}
\Delta u=0, & x\in\mathbb{R}^2_+,\\
u|_{x_2=0}=\dfrac1{1+x_1^2}, & x_1\in\mathbb{R}^1
\end{cases}
$$

的解.

### 习题 2.19

设 $\Omega\subset\mathbb{R}^n$ ($n\ge3$) 是有界区域, $x_0\in\partial\Omega$. 证明: 问题

$$
\begin{cases}
\Delta u=0, & x\in\Omega,\\
u=0, & x\in\partial\Omega\setminus\{x_0\}
\end{cases}
$$

在 $C^2(\Omega)\cap C^0(\overline{\Omega}\setminus\{x_0\})$ 中的有界解恒为零.

### 习题 2.20

求下列区域 $\Omega$ 上 Laplace 方程 Dirichlet 问题的 Green 函数:

(1) $\frac14$ 平面 $\Omega=\{x=(x_1,x_2)\in\mathbb{R}^2:x_1>0,\ x_2>0\}$;

(2) 上半单位圆 $\Omega=\{x=(x_1,x_2)\in\mathbb{R}^2:x_1^2+x_2^2<1,\ x_2>0\}$.

### 习题 2.22

设 $\Omega$ 是 $\mathbb{R}^2$ 的一个有界区域, 且满足内圆条件, $\varphi\in C^0(\partial\Omega)$. 试证 Dirichlet 外问题

$$
\begin{cases}
\Delta u=0, & x\in\mathbb{R}^2\setminus\overline{\Omega},\\
u=\varphi(x), & x\in\partial\Omega,\\
u\text{~在~}\mathbb{R}^2\setminus\Omega\text{~上有界}
\end{cases}
$$

在 $C^2(\mathbb{R}^2\setminus\overline{\Omega})\cap C^0(\mathbb{R}^2\setminus\Omega)$ 中存在唯一解.

## 第 3 章 热传导方程

### 习题 3.1

设 $\varphi\in C^0(\partial_pQ_T)$, $c>0$ 是一个常数. 若 $u\in C^{2,1}(Q_T)\cap C^0(\overline{Q_T})$ 是问题

$$
\begin{cases}
u_t-\Delta u-cu=0, & (x,t)\in Q_T,\\
u=\varphi(x,t), & (x,t)\in\partial_pQ_T
\end{cases}
$$

的解, 证明: 在 $\overline{Q_T}$ 上

$$
\lvert u(x,t)\rvert\le e^{cT}\max_{\partial_pQ_T}\lvert\varphi\rvert.
$$

### 习题 3.2

设 $l$, $T$, $b$, $u_0$ 是正常数. 若 $u\in C^{2,1}((0,l)\times(0,T))$, $u_x\in C^0([0,l]\times[0,T])$, $u$ 是问题

$$
\begin{cases}
u_t-u_{xx}=0, & 0<x<l,\quad 0<t\le T,\\
u(x,0)=0, & 0\le x\le l,\\
u_x(0,t)+b(u_0-u(0,t))=0,\quad u(l,t)=0, & 0\le t\le T
\end{cases}
$$

的解, 证明: 在 $[0,l]\times[0,T]$ 上 $0\le u(x,t)\le u_0$.

### 习题 3.5

应用 Fourier 变换求出 Cauchy 问题

$$
\begin{cases}
u_t-a^2u_{xx}-bu_x-cu=f(x,t), & -\infty<x<+\infty,\quad t>0,\\
u(x,0)=\varphi(x), & -\infty<x<+\infty
\end{cases}
$$

的形式解, 其中 $a$, $b$, $c$ 是常数.

### 习题 3.6

求解 Cauchy 问题

$$
\begin{cases}
u_t-u_{xx}=0, & -\infty<x<+\infty,\quad t>0,\\
u(x,0)=\sin x, & -\infty<x<+\infty.
\end{cases}
$$

### 习题 3.8

设 $Lu=u_t-\Delta u+\lvert\nabla u\rvert$. 证明: 对于算子 $L$ 比较原理成立: 若 $u$, $v\in C^{2,1}(Q_T)\cap C^0(\overline{Q_T})$ 满足

$$
\begin{cases}
Lu\le Lv, & (x,t)\in Q_T,\\
u\le v, & (x,t)\in\partial_pQ_T,
\end{cases}
$$

则在 $\overline{Q_T}$ 上 $u\le v$.

### 习题 3.9

设 $h>0$, $u(x,t;h)$ 是 Cauchy 问题

$$
\begin{cases}
u_t-a^2u_{xx}=0, & -\infty<x<+\infty,\quad t>0,\\
u(x,0)=\begin{cases}\frac1h, & \lvert x\rvert\le h,\\ 0, & \lvert x\rvert>h\end{cases}
\end{cases}
$$

由 Poisson 公式给出的形式解. 证明:

$$
\lim_{h\to0^+}u(x,t;h)=\frac1{a\sqrt{\pi t}}e^{-\frac{x^2}{4a^2t}},\quad -\infty<x<+\infty,\quad t>0.
$$

### 习题 3.11

求函数 $f(x)=\cos ax^2$ 的 Fourier 变换, 其中 $a$ 是非零常数. 并比较 Fourier 变换前后的图像.