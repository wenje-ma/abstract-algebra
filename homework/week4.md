# week4

## 1.9-5

记 $V_k(\mathbb{R}^n)$ 为 $\mathbb{R}^n$ 中所有 $k$ 元标准正交向量组的全体, 称为 Stiefel 流形. 对任意 $\rho\in{}O(n)$, $(\alpha_1,\cdots,\alpha_k)\in{}V_k(\mathbb{R}^n)$, 定义

$$
\rho(\alpha_1,\cdots,\alpha_k)=(\rho(\alpha_1),\cdots,\rho(\alpha_k)).
$$

试验证这是 $O(n)$ 在 $V_k(\mathbb{R}^n)$ 上的可递作用, 并求迷向子群.

## 1.9-6

将 1.9-4, 1.9-5 两题中的作用推广到复空间情形.

## 1.9-8

设

$$
H=\{z=x+iy\in\mathbb{C}\mid{}y>0\},
$$

称为 Poincaré 上半平面. 对任意

$$
g=\begin{bmatrix}a&b\\c&d\end{bmatrix}\in\mathrm{SL}(2,\mathbb{R}),
$$

$z\in{}H$, 定义

$$
g\circ{}z=\frac{az+b}{cz+d}.
$$

试验证这定义了 $\mathrm{SL}(2,\mathbb{R})$ 在 $H$ 上的一个作用 (称为默比乌斯变换或分式线性变换), 判断其可递性和有效性, 并求 $i$ 的迷向子群.

## 1.9-19

(Fermat 两平方和定理) 设 $p=4k+1$ 为素数,

$$
X=\{(x,y,z)\in\mathbb{N}^{3}\mid{}x^{2}+4yz=p\}.
$$

设

$$
p_1:(x,y,z)\mapsto(x,z,y),
$$

$$
p_2:(x,y,z)\mapsto
\begin{cases}
(x+2z,z,y-x-z),&x<{}y-z,\\
(2y-x,y,x-y+z),&y-z\le{}x<2y,\\
(x-2y,x-y+z,y),&x\ge2y.
\end{cases}
$$

证明: 上述两个映射分别定义了 $\mathbb{Z}_2$ 在 $X$ 上的两个作用, 试求两个作用的不动点的个数, 从而证明当 $p=4k+1$ 时, $x^{2}+y^{2}=p$ 有正整数解.

## 1.9-20

(Burnside 引理) 设群 $G$ 作用在集合 $X$ 上, 令 $t$ 表示 $X$ 在 $G$ 作用下的轨道的个数. 对任意 $g\in{}G$, $F(g)$ 表示 $X$ 在 $g$ 作用下不动点的个数, 即

$$
F(g)=\lvert\{x\in{}X\mid{}gx=x\}\rvert.
$$

试证

$$
\sum_{g\in{}G}F(g)=t\lvert{}G\rvert.
$$

## 1.10-10

设 $\lvert{}G\rvert=pq$, 其中 $p,q$ 为不同的素数, 证明: $G$ 为可解群.
