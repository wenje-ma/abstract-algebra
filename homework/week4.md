# week4

## 1.9-5

记 $V_k\left(\mathbb{R}^n\right)$ 为 $\mathbb{R}^n$ 中所有 $k$ 元标准正交向量组的全体, 称为 Stiefel 流形. 对任意 $\rho\in{}O\left(n\right)$, $\left(\alpha_1,\cdots,\alpha_k\right)\in{}V_k\left(\mathbb{R}^n\right)$, 定义

$$
\rho\left(\alpha_1,\cdots,\alpha_k\right)=\left(\rho\left(\alpha_1\right),\cdots,\rho\left(\alpha_k\right)\right).
$$

试验证这是 $O\left(n\right)$ 在 $V_k\left(\mathbb{R}^n\right)$ 上的可递作用, 并求迷向子群.

## 1.9-6

将 1.9-4, 1.9-5 两题中的作用推广到复空间情形.

## 1.9-8

设

$$
H=\left\{z=x+iy\in\mathbb{C}\mid{}y>0\right\},
$$

称为 Poincaré 上半平面. 对任意

$$
g=\begin{bmatrix}a&b\\c&d\end{bmatrix}\in\mathrm{SL}\left(2,\mathbb{R}\right),
$$

$z\in{}H$, 定义

$$
g\circ{}z=\frac{az+b}{cz+d}.
$$

试验证这定义了 $\mathrm{SL}\left(2,\mathbb{R}\right)$ 在 $H$ 上的一个作用 (称为默比乌斯变换或分式线性变换), 判断其可递性和有效性, 并求 $i$ 的迷向子群.

## 1.9-19

(Fermat 两平方和定理) 设 $p=4k+1$ 为素数,

$$
X=\left\{\left(x,y,z\right)\in\mathbb{N}^{3}\mid{}x^{2}+4yz=p\right\}.
$$

设

$$
p_1:\left(x,y,z\right)\mapsto\left(x,z,y\right),
$$

$$
p_2:\left(x,y,z\right)\mapsto
\begin{cases}
\left(x+2z,z,y-x-z\right),&x<{}y-z,\\
\left(2y-x,y,x-y+z\right),&y-z\le{}x<2y,\\
\left(x-2y,x-y+z,y\right),&x\ge2y.
\end{cases}
$$

证明: 上述两个映射分别定义了 $\mathbb{Z}_2$ 在 $X$ 上的两个作用, 试求两个作用的不动点的个数, 从而证明当 $p=4k+1$ 时, $x^{2}+y^{2}=p$ 有正整数解.

## 1.9-20

(Burnside 引理) 设群 $G$ 作用在集合 $X$ 上, 令 $t$ 表示 $X$ 在 $G$ 作用下的轨道的个数. 对任意 $g\in{}G$, $F\left(g\right)$ 表示 $X$ 在 $g$ 作用下不动点的个数, 即

$$
F\left(g\right)=\left|\left\{x\in{}X\mid{}gx=x\right\}\right|.
$$

试证

$$
\sum_{g\in{}G}F\left(g\right)=t\left|G\right|.
$$

## 1.10-10

设 $\left|G\right|=pq$, 其中 $p,q$ 为不同的素数, 证明: $G$ 为可解群.
