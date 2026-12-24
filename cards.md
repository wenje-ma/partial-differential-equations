- 三类典型方程是什么? 其初始条件是什么?

热传导方程 $u_t-a^2u_{xx}=0$,
用来描述描述扩散现象.
该方程的自变量有空间和时间,
时间导数只有一阶,
因此初始条件需配一个初值 (初始温度分布),
对于空间的变量需配边界条件;
弦振动方程 $u_{tt}-a^2u_{xx}=0$,
用来描述以有限速度传播的波或振动.
该方程的自变量有空间和时间,
时间导数有二阶,
因此初始条件需配两个初值 (初始位移, 初始速度),
对于空间的变量需配边界条件;
Laplace 方程 $\Delta{}u=0$,
Poisson 方程 $-\Delta{}u=f$,
用来描述没有时间变量的稳态 (平衡) 场,
其中 Laplace 方程无源,
Poisson 方程有源 ($f$ 就是源密度).
该方程的自变量只有空间,
因此初始条件只需配边界条件.

- 三类边界条件是什么?

Dirichlet 条件:
给定边界上函数的值
$u\vert_{\partial\Omega}$;
Neumann 条件:
给定边界法向导数
$D_\nu{}u\vert_{\partial\Omega}$;
Robin 条件:
给定前两类的线性组合
$\alpha{}u\vert_{\partial\Omega}
+D_\nu{}u\vert_{\partial\Omega}$,
其中 $\alpha\ge0$.

- 回忆: 什么是散度定理?

光滑向量场 $F$ 满足
$\iiint_{\Omega}\nabla\cdot{}FdV
=\iint_{\partial\Omega}F\cdot\nu{}dS$,
其中 $\nu$ 是边界单位外法向量.

- 偏微分方程的两种解是什么? 分别是什么意思?

古典解. 古典解 $u$ 需满足
$-\Delta{}u(x)=f(x)$ 逐点成立.
广义解. 广义解 $u$ 无需满足逐点成立,
此时 $\Delta{}u$ 不存在,
但 $\nabla\phi\cdot\nabla{}u$ 仍有定义,
因此将 $-\Delta{}u(x)=f(x)$ 两侧积分得
$-\int_\Omega\Delta{}u(x)\phi{}dx
=\int_\Omega{}f(x)\phi{}dx$. 由于
$\nabla\cdot(\phi\nabla{}u)
=\nabla\phi\cdot\nabla{}u+\phi\Delta{}u$,
则两侧积分得
$-\int_\Omega\Delta{}u(x)\phi{}dx
=\int_{\Omega}\nabla\phi\cdot\nabla{}u{}dx
-\int_{\Omega}\nabla\cdot(\phi\nabla{}u)dx$.
对第二项使用散度定理得
$\int_{\Omega}\nabla\cdot(\phi\nabla{}u)dx
=\int_{\partial\Omega}\phi\nabla{}u\cdot\nu{}dS
=\int_{\partial\Omega}\phi{}D_{\nu}udS$,
取测试函数 $\phi$ 满足 $\phi\vert_{\partial\Omega}\equiv0$,
则 $\int_{\partial\Omega}\phi{}D_{\nu}udS=0$.
因此
$-\int_\Omega\Delta{}u(x)\phi{}dx
=\int_{\Omega}\nabla\phi\cdot\nabla{}u{}dx$,
即广义解 $u$ 需满足上述等式成立即可.

- 什么是调和函数?

$u$ 为调和函数当且仅当
$u\in{}C^2(\Omega)$ 且
$\Delta{}u=\nabla\cdot\nabla{}u=0$
于 $\Omega$.

- 回忆: 设 $z=x+iy$, 函数写成
$f(z)=u(x,y)+iv(x,y)$,
则 $f$ 在点 $z_{0}$ 全纯的定义是什么?
$f$ 在区域 $\Omega$ 全纯的定义是什么?
$f$ 在区域 $\Omega$ 全纯等价于需满足什么方程?

$f$ 在点 $z_{0}$ 全纯当且仅当极限
$f'(z_{0})=\lim_{z\to{}z_{0}}\frac{f(z)-f(z_{0})}{z-z_{0}}$
存在. 即 $f$ 在 $z_{0}$ 可导.
$f$ 在区域 $\Omega$ 全纯当且仅当
区域 $\Omega$ 里面每一点 $z\in\Omega$ 都可导.
$f$ 在区域 $\Omega$ 全纯等价于需满足
Cauchy-Riemann 方程,
即 $u_{x}=v_{y}$, $u_{y}=-v_{x}$.

- 证明: 如果 $f(z)=u(x,y)+iv(x,y)$ 在区域 $\Omega$ 里全纯,
那么它的实部 $u$, 虚部 $v$ 各自都满足 Laplace 方程
$\Delta{}u=0$, $\Delta{}v=0$.

$f(z)=u(x,y)+iv(x,y)$ 在区域 $\Omega$ 里全纯当且仅当其满足
Cauchy-Riemann 方程 $u_{x}=v_{y}$, $u_{y}=-v_{x}$.
各自继续求二阶偏导得
$u_{xx}=v_{xy}$,
$u_{yy}=-v_{xy}$,
则 $\Delta{}u=0$;
$v_{xx}=-u_{xy}$,
$v_{yy}=u_{xy}$,
$\Delta{}v=0$.

- 设 $\Omega\subset\mathbb{R}^n$ 是开集,
$u\in{}L^1_{\mathrm{loc}}(\Omega)$ 局部可积.
则 $u$ 是分布调和函数的定义是什么? 怎么来的?

对于任意的 $\phi\in{}C_0^\infty(\Omega)$
均有 $\int_\Omega{}u(x)\Delta\phi{}dx=0$.
将 $\Delta{}u(x)=0$ 两侧积分得
$\int_\Omega\Delta{}u(x)\phi{}dx=0$,
其中 $\phi\in{}C_0^\infty(\Omega)$. 由于
$\nabla\cdot(\phi\nabla{}u)
=\nabla\phi\cdot\nabla{}u+\phi\Delta{}u$,
则两侧积分得
$\int_\Omega\Delta{}u(x)\phi{}dx
=\int_{\Omega}\nabla\cdot(\phi\nabla{}u)dx
-\int_{\Omega}\nabla\phi\cdot\nabla{}u{}dx$.
对第一项使用散度定理得
$\int_{\Omega}\nabla\cdot(\phi\nabla{}u)dx
=\int_{\partial\Omega}\phi\nabla{}u\cdot\nu{}dS
=\int_{\partial\Omega}\phi{}D_{\nu}udS$,
取测试函数 $\phi$ 满足 $\phi\vert_{\partial\Omega}\equiv0$,
则 $\int_{\partial\Omega}\phi{}D_{\nu}udS=0$.
因此
$\int_\Omega\Delta{}u(x)\phi{}dx
=-\int_{\Omega}\nabla\phi\cdot\nabla{}u{}dx=0$.
同理可证
$\int_{\Omega}\nabla\phi\cdot\nabla{}u{}dx
=-\int_\Omega{}u(x)\Delta\phi{}dx$,
因此
$\int_\Omega\Delta{}u(x)\phi{}dx
=\int_\Omega{}u(x)\Delta\phi{}dx$.
于是把这个配对作为分布导数的定义,
要求它对所有试验函数为零, 即分布调和.

- 对任意球面 $S\in\Omega$,
都有 $\int_{S}D_{\nu}udS=0$.
证明 $u$ 是调和函数.

依据散度定理,
$\int_{S}D_{\nu}udS
=\int_{S}\nabla{}u\cdot\nu{}dS
=\int_{\Omega}\nabla\cdot\nabla{}udx
=\int_{\Omega}\Delta{}udx=0$,
则 $\Delta{}u=0$,
$u$ 是调和函数.

- 回忆: 二维极坐标 $\{r,\theta\}$
到二维直角坐标 $\{x,y\}$
的映射 $u$ 是什么?

$x=r\cos\theta$,
$y=r\sin\theta$.
则
$u(r,\theta)=(x,y)
=(r\cos\theta,r\sin\theta)$.

- 在二维直角坐标 $\{x,y\}$
下的 Laplace 算子在二维极坐标
$\{r,\theta\}$ 下的表达式是什么?

设 $u=u(x,y)$, 已知
$x=r\cos\theta$,
$y=r\sin\theta$,
则
$u_{r}=u_{x}\cos\theta+u_{y}\sin\theta$,
$u_{\theta}=u_{x}(-r\sin\theta)
+u_{y}(r\cos\theta)$,
$u_{rr}=u_{xx}\cos^2\theta
+2u_{xy}\cos\theta\sin\theta
+u_{yy}\sin^2\theta$,
$u_{\theta\theta}=-r\cos\theta{}u_{x}
-r\sin\theta(-r\sin\theta{}u_{xx}
+r\cos\theta{}u_{xy})
-r\sin\theta{}u_{y}
+r\cos\theta(-r\sin\theta{}u_{yx}
+r\cos\theta{}u_{yy})$.
因此
$\Delta{}u=u_{xx}+u_{yy}=u_{rr}+\frac{1}{r}u_{r}
+\frac{1}{r^2}u_{\theta\theta}$.

- 回忆: 三维球坐标 $\{r,\theta,\phi\}$
到三维直角坐标 $\{x,y,z\}$
的映射 $u$ 是什么?

$x=r\sin\theta\cos\phi$,
$y=r\sin\theta\sin\phi$.
$z=r\cos\theta$.
则
$u(r,\theta,\phi)=(x,y,z)
=(r\sin\theta\cos\phi,
r\sin\theta\sin\phi,
r\cos\theta)$.

- 在三维直角坐标 $\{x,y,z\}$
下的 Laplace 算子在三维球坐标
$\{r,\theta,\phi\}$ 下的表达式是什么?

设 $u=u(x,y,z)$, 已知
$x=r\sin\theta\cos\phi$,
$y=r\sin\theta\sin\phi$,
$z=r\cos\theta$,
则
$u_{r}=u_{x}\sin\theta\cos\phi
+u_{y}\sin\theta\sin\phi
+u_{z}\cos\theta$,
$u_{\theta}=u_{x}r\cos\theta\cos\phi
+u_{y}r\cos\theta\sin\phi
-u_{z}r\sin\theta$,
$u_{\phi}=-u_{x}r\sin\theta\sin\phi
+u_{y}r\sin\theta\cos\phi$,
$u_{rr}=u_{xx}\sin^2\theta\cos^2\phi
+u_{yy}\sin^2\theta\sin^2\phi
+u_{zz}\cos^2\theta
+2u_{xy}\sin^2\theta\sin\phi\cos\phi
+2u_{xz}\sin\theta\cos\theta\cos\phi
+2u_{yz}\sin\theta\cos\theta\sin\phi$,
$u_{\theta\theta}
=-r\sin\theta\cos\phi{}u_{x}
-r\sin\theta\sin\phi{}u_{y}
-r\cos\theta{}u_{z}
+r\cos\theta\cos\phi(r\cos\theta\cos\phi{}u_{xx}
+r\cos\theta\sin\phi{}u_{xy}
-r\sin\theta{}u_{xz})
+r\cos\theta\sin\phi(r\cos\theta\cos\phi{}u_{yx}
+r\cos\theta\sin\phi{}u_{yy}
-r\sin\theta{}u_{yz})
-r\sin\theta(r\cos\theta\cos\phi{}u_{zx}
+r\cos\theta\sin\phi{}u_{zy}
-r\sin\theta{}u_{zz})$,
$u_{\phi\phi}
=-r\sin\theta\cos\phi{}u_{x}
-r\sin\theta\sin\phi{}u_{y}
-r\sin\theta\sin\phi(-r\sin\theta\sin\phi{}u_{xx}
+r\sin\theta\cos\phi{}u_{xy})
+r\sin\theta\cos\phi(-r\sin\theta\sin\phi{}u_{yx}
+r\sin\theta\cos\phi{}u_{yy})$.
因此
$\Delta{}u=u_{xx}+u_{yy}+u_{zz}
=u_{rr}+\frac{2}{r}u_{r}
+\frac{1}{r^2\sin\theta}\frac{\partial}{\partial\theta}
(\sin\theta{}u_{\theta})
+\frac{1}{r^2\sin^2\theta}u_{\phi\phi}$.

- 回忆: 三维柱坐标 $\{r,\theta,z\}$
到三维直角坐标 $\{x,y,z\}$
的映射 $u$ 是什么?

$x=r\sin\theta$,
$y=r\sin\theta$.
$z=z$.
则
$u(r,\theta,z)=(x,y,z)
=(r\sin\theta,r\sin\theta,z)$.

- 在三维直角坐标 $\{x,y,z\}$
下的 Laplace 算子在三维柱坐标
$\{r,\theta,z\}$ 下的表达式是什么?

设 $u=u(x,y,z)$, 已知
$x=r\cos\theta$,
$y=r\sin\theta$,
$z=z$,
则
$u_{r}=u_{x}\cos\theta+u_{y}\sin\theta$,
$u_{\theta}=u_{x}(-r\sin\theta)+u_{y}(r\cos\theta)$,
$u_{z}=u_{z}$,
$u_{rr}=u_{xx}\cos^2\theta+2u_{xy}\cos\theta\sin\theta
+u_{yy}\sin^2\theta$,
$u_{\theta\theta}=-r\cos\theta{}u_{x}
-r\sin\theta(-r\sin\theta{}u_{xx}+r\cos\theta{}u_{xy})
-r\sin\theta{}u_{y}+r\cos\theta(-r\sin\theta{}u_{yx}
+r\cos\theta{}u_{yy})$,
$u_{zz}=u_{zz}$.
因此
$\Delta{}u=u_{xx}+u_{yy}+u_{zz}
=u_{rr}+\frac{1}{r}u_{r}
+\frac{1}{r^2}u_{\theta\theta}+u_{zz}$.

## 位势方程（椭圆型）

### 3. 坐标下的 Laplace 算子

**对应题**：位 2、3、4；热 6、7、11、13；波 17。

- 二维极坐标 $(r,\theta)$：
  $$
  \Delta{}u=u_{rr}+\frac1r u_r+\frac1{r^2}u_{\theta\theta}.
  $$
- 三维球坐标 $(r,\theta,\phi)$：
  $$
  \Delta{}u=u_{rr}+\frac2r u_r+\frac1{r^2\sin\theta}\partial_\theta(\sin\theta\,u_\theta)+\frac1{r^2\sin^2\theta}u_{\phi\phi}.
  $$
- 三维柱坐标 $(r,\theta,z)$：
  $$
  \Delta{}u=u_{rr}+\frac1r u_r+\frac1{r^2}u_{\theta\theta}+u_{zz}.
  $$

### 4. 常见调和函数与二次调和多项式

**对应题**：位 1、5、6。

- 二维极坐标调和函数：$\ln r$、$\theta$；$r^n\cos n\theta$、$r^n\sin n\theta$（$n$ 为整数）。
- 二次调和多项式：次数不超过 2 且 $\Delta{}P=0$ 的多项式；$x_ix_j$（$i\ne j$）与 $x_i^2-\frac1n|x|^2$ 型。

### 5. 球面平均值性质

**对应题**：位 15、16、18；wk 2.10。

- 调和函数满足
  $$
  u(x)=\frac1{\omega_nR^{n-1}}\int_{\partial B_R(x)}u\,dS.
  $$
  即球心值等于球面平均值；$R$ 取任意使 $B_R(x)\Subset\Omega$ 的半径。
- 用法：已知边值求原点值（位 15）；用平均值性质算对球面的积分（位 16）。

### 6. 次调和（下调和）定义与判别

**对应题**：位 12、13；热 44（下解概念）。

- 定义：$u\in{}C^2(\Omega)$ 且 $-\Delta{}u\le0$（即 $\Delta{}u\ge0$）。
- 判别：
  - 光滑凸函数复合调和函数，仍是次调和（位 12(一)）；
  - 调和函数的 $|\nabla u|^2$ 是次调和（位 12(二)）。

### 7. 次调和均值不等式与 Poisson 型上界

**对应题**：位 12(三)(四)、13。

- 球面均值不等式：
  $$
  u(x)\le\frac1{\omega_nR^{n-1}}\int_{\partial B_R(x)}u\,dS.
  $$
- Poisson 型上界：对 $B_r(0)$ 上次调和 $u$，$x\in{}B_r(0)$，
  $$
  u(x)\le\frac{r^2-|x|^2}{\omega_nr}\int_{\partial B_r(0)}\frac{u(\xi)}{|x-\xi|^n}\,dS_\xi.
  $$
- 球体积分递增：
  $$
  \frac1{r^n}\int_{|x|\le r}u\,dx\le\frac1{R^n}\int_{|x|\le R}u\,dx\qquad(0<r\le R).
  $$

### 8. 奇延拓与 Kelvin 变换

**对应题**：位 7、8。

- 奇延拓：上半球平底上 $u=0$，奇延拓到下半球后全球调和；边界值正负抵消，平均值性质成立。
- Kelvin 变换：反演 $x^*=x/|x|^2$，$K[u](x^*)=|x|^{n-2}u(x)$；$u$ 调和当且仅当 $K[u]$ 在反演区域调和。

### 9. 球平均与 Laplace 算子可交换

**对应题**：位 9。

- 记
  $$
  u_r(x)=\frac1{\omega_nr^{n-1}}\int_{\partial B_r(x)}u(y)\,dS(y),
  $$
  则 $\Delta{}u_r=(\Delta{}u)_r$。

### 10. 调和函数的 $L^2$ 点估计

**对应题**：位 17。

- 设 $u$ 在 $B_R(0)$ 内调和，$M=\int_{B_R(0)}u^2\,dx$，则
  $$
  |u(0)|\le\left(\frac{nM}{\omega_nR^n}\right)^{1/2},
  $$
  $$
  |u(x)|\le\left(\frac{nM}{\omega_n(R-|x|)^n}\right)^{1/2},\qquad x\in{}B_R(0).
  $$
- 依据：$|u|^2$ 次调和，用均值不等式估积分。

### 11. 全空间可积性与 Liouville 推广

**对应题**：位 19、21。

- 不恒为零的调和函数，$\int_{\mathbb{R}^n}u^2\,dx$ 发散；若 $\int_{\mathbb{R}^n}|u|^p<\infty$（$p>0$）则 $u\equiv0$。
- Liouville 推广：全空间调和且 $|u(x)|\le C_1|x|^m+C_2$（$m$ 非负整数），则 $u$ 是次数不超过 $m$ 的调和多项式；有界调和函数为常数。

### 12. 梯度估计与 Harnack 振荡衰减、收敛性

**对应题**：位 20、22、23。

- 梯度估计：单位球内有界调和函数满足
  $$
  \sup_{B_1}(1-|x|)|\nabla u|<\infty.
  $$
- Harnack 振荡衰减：对非负调和函数，$\omega(R)=\sup_{B_R}u-\inf_{B_R}u$ 满足 $\omega(R/2)\le\eta\,\omega(R)$；若 $\sup_{B_{R_0}}|u|\le M_0$，则 $\omega(R)\le C(M_0+1)(R/R_0)^\alpha$。
- 收敛：调和列在边界一致收敛则在内部一致收敛，极限仍调和（内部估计+平均值性质）。

### 13. 弱极值原理与比较原理

**对应题**：位 24、25、27、28、30；wk 2.5、2.6；热 43、45、46；波 22、23、29 背景。

- 弱极值原理：调和函数的最大、最小值都在边界取得；$-\Delta{}u=f$ 同理由辅助函数证。
- 比较原理：$-\Delta{}u\ge-\Delta{}v$ 且 $u\le v$ 于边界，则 $u\le v$ 于区域。
- 典型估计（均在 $u|_{\partial\Omega}=0$ 或给定边界条件下）：
  - $-\Delta{}u=1$：$\frac1{2n}\min_{\partial\Omega}|x-x_0|^2\le u(x_0)\le\frac1{2n}\max_{\partial\Omega}|x-x_0|^2$（位 25）；
  - $-\Delta{}u+c(x)u=f$，$c\ge c_0>0$：$\max|u|\le\frac1{c_0}\sup|f|$（位 26）；
  - $\Delta{}u=u^3-u$，$\max_{\partial\Omega}|\phi|\le1$：$\max|u|\le1$（位 27）；
  - $-\Delta{}u=f(u)$，$f(t)=0$ 当 $t\le0$，$u=0$ 边界：$u\ge0$（位 28）；
  - Robin 边界 $D_\nu u+\alpha u=\phi$，$\alpha\ge\alpha_0>0$：$\max|u|\le\frac1{\alpha_0}\max_{\partial\Omega}|\phi|$（位 29）。

### 14. Robin 唯一性与常用积分恒等式

**对应题**：位 31、32。

- Robin 唯一性：齐次问题解 $u$，由第一 Green 公式
  $$
  \int_\Omega|\nabla u|^2+\int_{\partial\Omega}\sigma u^2=\int_\Omega u\Delta{}u,
  $$
  $\sigma>0$ 推出 $u\equiv0$。
- 矩形恒等式：$u=0$ 于 $y=0,1$ 时
  $$
  \frac{d^2}{dx^2}\int_0^1u^2\,dy=2\int_0^1(u_x^2+u_y^2)\,dy.
  $$

### 15. 基本解与 Newton 位势

**对应题**：位 33、34、35、36；wk 2.10。

- 基本解（约定 $\Delta\Gamma=-\delta_0$）：
  - $n\ge3$：$\Gamma(x)=\frac1{(n-2)\omega_n}|x|^{2-n}$；
  - $n=2$：$\Gamma(x)=-\frac1{2\pi}\ln|x|$。
- Newton 位势：$u_0(x)=-\int_\Omega\Gamma(x-y)f(y)\,dy$，满足 $-\Delta{}u_0=f$。
- 远场展开：$f\in{}C^2_c$，$M=\int f$，$|x|\to\infty$ 时
  $$
  u_0(x)=-\frac{M}{(n-2)\omega_n}|x|^{2-n}+O(|x|^{1-n}).
  $$
- 矩零衰减：$M=0$ 时 $u_0=O(|x|^{1-n})$；一阶矩 $m_i=\int y_if=0$ 同时成立时 $u_0=O(|x|^{-n})$。
- 全空间唯一性：$v$ 满足 $\Delta{}v=f$ 且 $v(x)\to0$（$|x|\to\infty$）则 $v=u_0$。

### 16. Green 函数定义、性质与 Poisson 核

**对应题**：位 37、38、39、40、41、42；wk 2.9、2.12、2.14、2.20。

- 定义：$G(x,y)=\Gamma(x-y)+\Phi(x,y)$，$\Phi$ 调和，边界上 $\Phi=-\Gamma$；$G$ 在 $\Omega\setminus\{x\}$ 调和，边界为零。
- 性质：唯一、对称 $G(x,y)=G(y,x)$、严格正。
- Poisson 核 $K=-D_\nu G$：$K\ge0$，$\int_{\partial\Omega}K\,dS=1$；$f=0$ 时
  $$
  u(x)=\int_{\partial\Omega}K(x,y)g(y)\,dS_y.
  $$

### 17. 典型区域的镜像法构造

**对应题**：位 37、38、39、40、43；wk 2.12、2.14、2.20。

- 半空间 $\mathbb{R}^n_+$：反射 $x^*=(x',-x_n)$，$G=\Gamma(x-y)-\Gamma(x^*-y)$，核 $K=\frac{2x_n}{\omega_n|x-y|^n}$。
- 球 $B_R$：反演 $x^*=R^2x/|x|^2$，核
  $$
  K_R=\frac{R^2-|x|^2}{\omega_nR|x-y|^n},
  $$
  球 Poisson 积分
  $$
  u=\frac{R^2-|x|^2}{\omega_nR}\int_{\partial B_R}\frac{g(y)}{|x-y|^n}\,dS.
  $$
  二维圆盘核 $K=\frac{R^2-r^2}{2\pi(R^2+r^2-2Rr\cos(\theta-\phi))}$。
- 象限/四分之一圆：三个镜像点组合（两反射一中心反演），符号由边界相消决定。
- 半球：$G_D=G_R(x,y)-G_R(x^-,y)$ 为 Dirichlet；$G_{\rm mix}=G_R+G_R(x^-,y)$ 平底为 Neumann。
- 多项式边值：$g=P$ 时先凑调和多项式，用 $\Delta{}P$ 配 $(R^2-|x|^2)$ 修正项。

### 18. Green 位势与比较估计

**对应题**：位 42。

- Green 位势 $w(x)=\int_\Omega G(x,y)\,dy$ 满足 $-\Delta{}w=1$、$w=0$。
- 比较估计：$|U(x)|\le w(x)\sup_\Omega|f|$。

### 19. 边界奇点与可去奇点

**对应题**：位 44、45；wk 2.19。

- 边界奇点：除 $x_0$ 外 $u=g$，$x_0$ 附近 $|u|\le M_0$ 时
  $$
  \sup_\Omega|u|\le\max\{M_0,\sup_{\partial\Omega\setminus\{x_0\}}|g|\};
  $$
  有界解在 $n\ge3$ 与 $n=2$ 均唯一。
- 可去奇点：穿孔球内调和且 $u=o(\Gamma)$ 则可调和延拓；有界孤立奇点必可去；低维奇点集（$n-2$ 维超平面、一维线段）上的有界解同样可去。

### 20. Neumann 相容性与外问题唯一性

**对应题**：位 46、47、48、49、50、51、52；wk 2.6、2.22。

- Neumann 相容性：$\int_{\partial\Omega}D_\nu u\,dS=\int_\Omega\Delta{}u\,dx$；相容性不满足则无解；有解时解相差一个常数。
- 外问题积分公式：外部调和且 $|u|\le C/|x|$、$|u_{x_i}|\le C/|x|^2$ 时，外区域表示公式成立。
- 外问题唯一性：$n=2$ 有界解唯一；$n\ge3$ 要求 $u(x)\to0$ 才唯一。二维用对数比较函数，三维及高维用无穷远衰减+极值原理。
- 反演变换外部边值：圆外有界调和 $u(\rho,\theta)$，令 $v(r,\theta)=u(R^2/r,\theta)$ 化为圆内调和问题。
- 维数差异：$n=2$ 有界即可排除非零齐次解；$n\ge3$ 不附无穷远衰减则不唯一（球外 $1-R/|x|$ 型有界但不趋于零）。

### 21. 圆、环、半圆分离变量解

**对应题**：位 53、54；热 6、7、11、13。

- 圆内：$u=A_0+\sum r^n(A_n\cos n\theta+B_n\sin n\theta)$。
- 环域：径向通解含 $\ln r$ 与 $r^{\pm n}$。
- 半圆：直边 $u=0$ 取 $\sin(n\theta)$；Neumann 直边取 $\cos(n\theta)$。
- Poisson 方程：先凑特解，再解齐次边值。

## 热传导方程（抛物型）

### 22. 齐次方程齐次边界的分离变量法

**对应题**：热 1、4；波 1–3 对照。

- 步骤：设 $u=X(x)T(t)$，代入 $u_t-a^2u_{xx}=0$ 得 $X''+\lambda X=0$、$T'+a^2\lambda T=0$；解特征值问题定 $\lambda_n,X_n$，再 $T_n=e^{-a^2\lambda_nt}$。
- 一维边界特征函数：
  - 两端 Dirichlet：$X_n=\sin(n\pi x/l)$，$\lambda_n=(n\pi/l)^2$；
  - 两端 Neumann：$X_0=1$，$X_n=\cos(n\pi x/l)$；
  - 混合 $X'(0)=0,X(l)=0$：$X_n=\cos((n+1/2)\pi x/l)$；
  - Robin：$X'(0)-\sigma X(0)=X'(l)+\sigma X(l)=0$，$\mu$ 由超越方程定，特征函数 $\cos\mu x$ 型；
  - 周期边界：取 $e^{ikx}$，每个非零 $\lambda$ 对应两个实特征函数。

### 23. Sturm–Liouville 问题性质

**对应题**：热 9、10。

- 自伴形式 $(kX')'+\lambda\rho X=0$，$k\ge k_0>0$，$\rho\ge\rho_0>0$。
- 性质：特征值非负（两侧不全 Neumann 时为正）；不同特征函数带权 $\rho$ 正交；特征值单调增至无穷；特征函数系完备。
- 化简：变系数 $u''+2u'+\lambda u=0$ 令 $u=e^{-x}v$；Euler 方程 $x^2u''+3xu'+\lambda u=0$ 令 $x=e^t$。

### 24. 几何区域上的展开

**对应题**：热 6、7、8、11、12、13、14。

- 圆内与半圆：对 $\theta$ 正弦或余弦展开。
- 矩形与半带形：四边齐次按 $x,y$ 双重展开。
- 圆环：径向含 $\ln r$、$r^{\pm n}$。
- 扇形：按角度本征函数展开。
- 扇环：叠加 $u=u_1+u_2$，径向换 $r=e^s$。

### 25. 非齐次方程：Duhamel 原理与特征展开

**对应题**：热 2、4、27；wk 3.5。

- Duhamel 原理：$w(x,t;\tau)$ 是齐次问题以 $f(x,\tau)$ 为初值的解，则
  $$
  u(x,t)=\int_0^t w(x,t-\tau;\tau)\,d\tau
  $$
  满足 $u_t-a^2u_{xx}=f$、$u(x,0)=0$。
- 特征展开：$f=\sum f_n(t)X_n$，$\phi=\sum\phi_nX_n$，
  $$
  T_n(t)=e^{-a^2\lambda_nt}\phi_n+\int_0^t e^{-a^2\lambda_n(t-\tau)}f_n(\tau)\,d\tau.
  $$
- 阻尼项 $u_t-a^2u_{xx}-b^2u=0$：令 $u=e^{-b^2t}v$ 化为标准问题，时间因子 $e^{-(a^2\lambda_n+b^2)t}$。

### 26. 非齐次边界齐次化

**对应题**：热 3、4(三)、8；波 6、7。

- 找辅助函数 $w(x,t)$ 承担非齐边界（线性函数或稳态 $v(x)$），令 $u=w+v$，使 $v$ 边界为零再分离变量。
- 稳态问题 $-a^2v''+b(v-u_0)=0$ 解出后令 $u=v+w$。

### 27. 长时行为与稳态极限

**对应题**：热 5、10、11(二)、51、52(二)。

- 齐次齐边界解随 $e^{-a^2\lambda_1t}\to0$。
- 稳态边界 $U_1,U_2$ 时 $u(x,t)\to(1-x/l)U_1+(x/l)U_2$；含 $h(u-U_0)$ 项趋于 $U_0$。
- 圆域 Neumann：相容性 $\int_0^{2\pi}f=0$ 才有解，解差一常数；级数
  $$
  u=C+\sum\frac{r^n}{nr_0^{n-1}}(a_n\cos n\theta+b_n\sin n\theta).
  $$
- 直边非齐次：叠加 $u=v+w$，$v$ 承担直边数据，$w$ 在直边为零、圆弧补偿差值。

### 28. 级数解的古典性与相容条件

**对应题**：热 15；波 8。

- $\phi\in{}C^1$ 且端点相容 $\phi(0)=\phi(l)=0$ 时，$t>0$ 的闭子区域上级数可逐项求导。
- 不相容（如 $\phi\equiv1$）时形式解不能连续到初值边界。

### 29. Fourier 变换定义与性质

**对应题**：热 17、18、19、20、21、22、23；wk 3.11。

- 定义：$\hat f(\xi)=\int_{\mathbb{R}}f(x)e^{-i\xi x}\,dx$，逆变换 $f(x)=\frac1{2\pi}\int\hat f(\xi)e^{i\xi x}\,d\xi$；$n$ 维用 $e^{-i\langle\xi,x\rangle}$，逆变换因子 $(2\pi)^{-n}$。
- 性质：线性；平移 $\mathcal F[f(x-a)]=e^{-i\xi a}\hat f$；调幅 $\mathcal F[f(x)e^{iax}]=\hat f(\xi-a)$；微分 $\mathcal F[f']=i\xi\hat f$、$\mathcal F[xf]=i\partial_\xi\hat f$；积分 $\mathcal F[\int_{-\infty}^xf]=\hat f/(i\xi)$；卷积 $\mathcal F[f*g]=\hat f\hat g$、$\mathcal F[fg]=(2\pi)^{-1}\hat f*\hat g$；Parseval $\int|f|^2=\frac1{2\pi}\int|\hat f|^2$。
- 常用变换对：矩形 $1_{[-a,a]}\mapsto2\sin(a\xi)/\xi$；$e^{-a|x|}\mapsto2a/(a^2+\xi^2)$；$e^{-Ax^2}\mapsto\sqrt{\pi/A}\,e^{-\xi^2/(4A)}$；$1/(a^2+x^2)\mapsto\pi/a\,e^{-a|\xi|}$；$\cos kx^2$、$\sin kx^2$ 按 Fresnel 积分给。

### 30. 热核、Poisson 公式与非齐次 Cauchy 问题

**对应题**：热 25、27、37、38、39、40、41；wk 3.6、3.9。

- 热核：$K(x,t)=\frac1{2a\sqrt{\pi t}}e^{-x^2/(4a^2t)}$。
- Poisson 公式：$u=\phi*K=\frac1{2a\sqrt{\pi t}}\int\phi(z)e^{-(x-z)^2/(4a^2t)}\,dz$。
- 非齐次：$\hat u=\hat\phi e^{-a^2\xi^2t}+\int_0^t\hat f(\xi,\tau)e^{-a^2\xi^2(t-\tau)}\,d\tau$。
- 含势与变系数：FT 后 $u$ 项变 $i\hat u_\xi$，化成常微分方程解 $\hat u$ 再逆变换；含 $tu$ 项用变换 $w=e^{-t^2}u$ 消去。
- 多项式与三角初值：$x^2$、$1$、$x+x^2$、$\sin x$、$\cos x$ 直接代入热核卷积；阶梯与分段初值用误差函数 $\Phi(z)=\frac2{\sqrt\pi}\int_0^ze^{-\xi^2}\,d\xi$ 表出。

### 31. 自相似解与相似变换

**对应题**：热 30、31。

- 自相似解：$u=t^{-1/2}f(x/(2a\sqrt t))$ 化为 $f$ 的常微分方程。
- 相似变换 $u(kx+\alpha,k^2t+\beta)$ 与对偶变换保持方程。

### 32. 半无界问题的延拓法

**对应题**：热 32、33、35；波 14、15。

- Dirichlet 边界 $u(0,t)=g$：先减 $g(t)$ 再奇延拓。
- Neumann：偶延拓。
- Robin：延拓使 $\phi'-\sigma\phi$ 为奇函数。
- 延拓后用 Poisson 公式；奇偶性保持，初值不光滑性沿特征线传播不衰减。
- 核逼近 $\delta$：初值 $\frac1h\,1_{|x|\le h}$ 的解在 $h\to0$ 时趋于热核。

### 33. 热方程弱极值原理与比较原理

**对应题**：热 42、43、45、46；wk 3.1、3.2、3.8。

- 弱极值原理：$u_t-a^2u_{xx}\le0$ 时 $\max_{\overline Q_T}u=\max_{\partial_pQ_T}u$，抛物边界为侧边加底边；严格不等式用反证，一般情形加 $u_\varepsilon=u+\varepsilon t$ 令 $\varepsilon\to0$。
- 比较原理：$u_t-a^2u_{xx}+cu\le0$，$c\ge0$ 且 $u|_{\partial_p}\le0$ 则 $u\le0$；辅助 $v=u+\varepsilon e^{\alpha x}$ 取 $\alpha$ 充分大。
- 最大模估计：Cauchy 解 $|u(x,t)|\le\frac1{2a\sqrt{\pi t}}\int|\phi|$；带 $-cu$ 项
  $$
  |u|\le e^{ct}\max\{\max|\phi|,\max|\mu_1|,\max|\mu_2|\}.
  $$
- 非负解估计：$u_t-u_{xx}=u$、$u|_\Gamma\le M$ 则 $u\le Me^t$。
- 下解：$v_t-a^2\Delta{}v\le0$ 满足 $\max v=\max_{\partial_p}v$；凸函数复合热方程解仍是下解；$a^2|Du|^2+u_t^2$ 是下解。
- 含梯度项比较：$Lu=u_t-u_{xx}+|u_x|$，$Lu\le Lv$ 且 $u\le v$ 于抛物边界则 $u\le v$。
- 增长条件零解：初值为零的古典解，若 $\lim_{l\to\infty}M_l/l^2=0$（$M_l=\sup_{|x|\le l,0\le t\le T}|u|$）则 $u\equiv0$。
- 唯一性稳定性：第一初边值问题解唯一，并在最大模意义下连续依赖初值与边界数据。

### 34. $L^2$ 能量估计与能量单调性

**对应题**：热 48、49、50；波 22、23、26、27 对照。

- 方程乘 $u$ 积分、分部积分：
  - 一般 Robin 情形：$\sup_t\int u_x^2+\int\int u_t^2\le M(\int\phi'^2+\int\int f^2)$；
  - Robin 边界：$\sup_t\int u^2+\int\int u_x^2\le M(\int\phi^2+\int\int f^2)$，$M$ 只依赖 $T,a$。
- 能量单调性：$E(t)=\frac12\int_\Omega u^2$，$E'(t)\le0$；$\|u(\cdot,t)\|_{L^2}\le\|\phi\|_{L^2}$；齐次问题解唯一。

### 35. 能量衰减与指数估计

**对应题**：热 51、52。

- 齐次齐边界时 $\int_0^lu^2\,dx\to0$（$t\to\infty$）。
- 指数衰减：$E(t)=\int u^2$，$E'(t)=-2a^2\int u_x^2\le0$；由 $\int u^2\le(l/\pi)^2\int u_x^2$ 得
  $$
  E(t)\le e^{-2a^2\lambda_1t}E(0),\qquad \lambda_1=(\pi/l)^2,
  $$
  最优，$\phi=\sin(\pi x/l)$ 取等。
- Neumann：均值 $\bar u$ 守恒，偏差按同式衰减，$u\to\bar\phi$（$L^2$）。

### 36. 梯度估计与单调性

**对应题**：热 53、54、55、56。

- Dirichlet 边界端点梯度 $|u_x(0,t)|$、$|u_x(l,t)|$ 与内部 $|u_x|$ 可由 $\|\phi\|_{C^1}$ 控制；Robin 边界情形同样给出 $\max|u_x|$ 估计。
- 单调性：解关于区间长度 $l$ 单调递减，$l_1<l_2$ 时 $u_{l_1}\ge u_{l_2}$；Robin 参数 $h$ 增大时 $u_h$ 单调递增，$0\le u\le u_0$。

## 波动方程（双曲型）

### 37. 分离变量解与时间因子

**对应题**：波 1、2、3、4。

- 设 $X''+\lambda X=0$，时间方程 $T''+a^2\lambda T=0$；
  $$
  T_n=A_n\cos(a\sqrt{\lambda_n}\,t)+B_n\sin(a\sqrt{\lambda_n}\,t),\qquad B_n=\psi_n/(a\sqrt{\lambda_n}).
  $$
- 两端 Dirichlet：$X_n=\sin(n\pi x/l)$，频率 $\omega_n=an\pi/l$；驻波
  $$
  u=\sum(A_n\cos\omega_nt+B_n\sin\omega_nt)\sin(n\pi x/l).
  $$
  基音 $\omega_1=\pi a/l$，泛音倍频。
- 两端 Neumann：零特征值对应常数模态 $T_0=A_0+B_0t$；其余 $\cos(n\pi x/l)$。
- 混合与 Robin：$X'(0)=0,X(l)=0$ 取 $\cos((n+1/2)\pi x/l)$；Robin 由超越方程定频率。

### 38. 阻尼、非齐次强迫与共振

**对应题**：波 4、5、16。

- 阻尼 $u_{tt}-u_{xx}+u_t=0$：时间模态阻尼振动，$t\to\infty$ 一致指数衰减到零。
- 非齐次与强迫：特征展开 $T_n''+\omega_n^2T_n=f_n(t)$；共振当强迫频率等于某阶 $\omega_n$，对应模态振幅随 $t$ 线性增长；非共振有稳态振幅。
- 边界齐次化：按 $\alpha,\beta$ 是否为零构造辅助函数承担非齐边界，Robin 用线性函数，Neumann 端用斜函数，令 $u=w+v$ 后 $v$ 齐次。
- 指数变换消阻尼：$u_{tt}-a^2u_{xx}+2ku_t+k^2u=0$ 经指数变换化为标准波动方程。

### 39. 通解与 d'Alembert 公式

**对应题**：波 9、10、11、13。

- 通解：$u=F(x+at)+G(x-at)$，左行波沿 $dx/dt=-a$，右行波沿 $dx/dt=a$。
- d'Alembert 公式：
  $$
  u=\frac12[\phi(x-at)+\phi(x+at)]+\frac1{2a}\int_{x-at}^{x+at}\psi(\zeta)\,d\zeta.
  $$
- 非齐次 Duhamel：把 $f(\xi,\tau)$ 当瞬时初速度，
  $$
  u=\frac1{2a}\int_0^t\int_{x-a(t-\tau)}^{x+a(t-\tau)}f(\xi,\tau)\,d\xi\,d\tau.
  $$
- Goursat：两特征线 $x=\pm at$ 上给数据，$\phi(0)=\psi(0)$ 接头；行波系数由两条线数据解出。

### 40. 依赖区域、影响区域与决定区域

**对应题**：波 11、12、21、26、28。

- 依赖区域：$[x_0-at_0,x_0+at_0]$。
- 影响区域：$|x-x_0|\le at$。
- 决定区域：$x_1+at\le x\le x_2-at$；特征三角形 $|x-x_0|\le a(t_0-t)$。

### 41. 半无界问题延拓与相容条件

**对应题**：波 14、15。

- Dirichlet 边界 $u(0,t)=g$：奇延拓初值；Neumann：偶延拓；延拓后用 d'Alembert 公式。
- 奇偶性保持，初值不光滑性沿特征线传播不衰减。
- 角点相容：经典解要求 $\phi(0)=\psi(0)=0$ 及更高阶端点相容；Robin 半无界要求
  $$
  \phi'_+(0)+b\phi(0+)=0,\qquad \psi'_+(0)+b\psi(0+)=0.
  $$

### 42. 三维 Kirchhoff 公式与球面平均

**对应题**：波 17、18、19。

- 三维 Kirchhoff 公式：
  $$
  u=\frac1{4\pi(at)^2}\int_{\partial B_{at}(x)}[\phi(y)+(y-x)\cdot\nabla\phi(y)+t\psi(y)]\,dS_y.
  $$
  只依赖球面数据，无后效。
- 正则性：$\phi\in{}C^3$、$\psi\in{}C^2$ 时 $u\in{}C^2$；紧支初值 $|u|\le Ct^{-1}$。
- 推迟势：非齐次
  $$
  u=\frac1{4\pi a^2}\int_{B_{at}(x)}\frac{f(y,t-|y-x|/a)}{|y-x|}\,dy.
  $$
- 球对称：$u=u(r,t)$，$v=ru$ 满足一维波动；球面平均 $M$ 满足 Euler–Poisson–Darboux 方程
  $$
  M_{tt}=a^2\left(M_{rr}+\frac{n-1}{r}M_r\right).
  $$

### 43. 二维 Poisson 降维公式

**对应题**：波 20、21。

- 二维降维：
  $$
  u=\frac1{2\pi a}\left(\partial_t\int_{B_{at}(x)}\frac{\phi}{\sqrt{(at)^2-|y-x|^2}}\,dy+\int_{B_{at}(x)}\frac{\psi}{\sqrt{(at)^2-|y-x|^2}}\,dy\right).
  $$
  积分域圆盘，留尾波。

### 44. 衰减阶与 Huygens 原理

**对应题**：波 21。

- 依赖区域：三维只依赖球面 $\partial B_{at}(x)$；二维依赖圆盘 $B_{at}(x)$，柱面波。
- 衰减：三维紧支 $t^{-1}$；二维紧支 $t^{-1/2}$ 一致趋于零。
- Huygens：三维前后阵面清晰，过境归零；二维一般只有前阵面并出现拖尾。

### 45. 总能量与能量守恒

**对应题**：波 24、27、29。

- 总能量：$E(t)=\frac12\int_\Omega(u_t^2+a^2|\nabla u|^2)\,dx$；齐次齐边界 $E'(t)=0$ 守恒。
- 大时间能量：$k(t)=\frac12\int u_t^2$、$p(t)=\frac12\int u_x^2$、$e=k+p$ 守恒；$t$ 充分大时 $k=p=e/2$。
- 非线性势能：$u_{tt}-\Delta{}u+u^3=0$ 能量含四次势能 $\frac14\int u^4$；零初值由能量守恒推出 $u\equiv0$。

### 46. 能量不等式、唯一性与稳定性

**对应题**：波 22、23、26、28。

- 能量不等式：$E(t)\le E(0)+C\int_0^t\int_\Omega f^2$；差解齐次、初值零给 $E(t)\equiv0$，故唯一；代入初值 $L^2$ 模得连续依赖、稳定性。
- 第三边值：能量多一边界势能 $\frac{a^2\sigma}{2}\int_{\partial\Omega}u^2\,dS$，$\sigma>0$ 时守恒并控制解。
- 阻尼 $u_{tt}-a^2\Delta{}u+\alpha u_t=0$：$E'(t)=-\alpha\int u_t^2\le0$，能量单调不增；变系数弦 $\rho u_{tt}-(ku_x)_x+u_t+qu=0$ 同样建能量递减。
- 耗散边界：$u_x(1,t)+u_t(1,t)=0$ 吃掉边界能量，能量单调下降；存在 $T>0$ 后 $u\equiv0$。
- 局部能量：一维 $[x_1,x_2]$ 上
  $$
  \int_{x_1}^{x_2}(u_t^2+a^2u_x^2)\,dx\le\int_{x_1-at}^{x_2+at}(\psi^2+a^2\phi'^2)\,dx,
  $$
  体现有限传播速度；$n$ 维在收缩球 $\Omega_t=\{|x|<R-a(T-t)\}$ 上建局部能量，移动边界项符号保证估计。
