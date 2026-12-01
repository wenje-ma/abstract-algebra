# week1

## 1.1-8

试举出一个无限交换半群的例子, 它有单位元且满足消去律, 但不是群.

## 1.1-9

设 $P\left(X\right)$ 为非空集合 $X$ 的幂集. 对任意 $A,B\in{}P\left(X\right)$, 定义 $A$ 与 $B$ 的对称差为

$$
A\triangle{}B=\left(A\setminus{}B\right)\cup\left(B\setminus{}A\right).
$$

这里 $A\setminus{}B=\left\{x\in{}A\mid{}x\notin{}B\right\}$. 试证 $\left(P\left(X\right),\triangle\right)$ 为一个群. 当 $X$ 只含有两个元素时, 试给出该群的群表, 此时称该群为 Klein 群.

## 1.1-16

设 $A\in\mathbb{R}^{n\times{}n}$, $\beta\in\mathbb{R}^n$, 定义 $\mathbb{R}^n$ 上的变换 $T_{\left(A,\beta\right)}$ 为

$$
T_{\left(A,\beta\right)}\left(\alpha\right)=A\alpha+\beta,\quad\forall\alpha\in\mathbb{R}^n.
$$

(1) 证明: 当 $\left|A\right|\ne0$ 时, $T_{\left(A,\beta\right)}$ 是双射;

(2) 证明: $\mathrm{Aff}\left(n,\mathbb{R}\right)=\left\{T_{\left(A,\beta\right)}\mid\left|A\right|\ne0\right\}$ 关于映射的复合构成群, 称为 $\mathbb{R}^n$ 的仿射变换群.

## 1.1-20

设 $S$ 是所有数论函数 (即 $\mathbb{N}^*\to\mathbb{C}$ 的映射) 的全体. 对 $f,g\in{}S$, 定义 Dirichlet 卷积为

$$
f*g\left(n\right)=\sum_{d\mid{}n}f\left(d\right)g\left(\frac{n}{d}\right)=\sum_{ab=n}f\left(a\right)g\left(b\right).
$$

(1) 证明: $\left(S,*\right)$ 为一个交换幺半群;

(2) 证明: $f$ 可逆当且仅当 $f\left(1\right)\ne0$;

(3) 称 $f$ 为积性函数, 如果 $\left(m,n\right)=1$ 时有 $f\left(mn\right)=f\left(m\right)f\left(n\right)$, 证明: 所有非零积性函数的全体在运算 $*$ 下构成一个 Abel 群;

(4) 称 $f$ 为完全积性函数, 如果对任意 $m,n\in\mathbb{N}^*$ 有 $f\left(mn\right)=f\left(m\right)f\left(n\right)$, 所有非零完全积性函数的全体在运算 $*$ 下是否构成一个 Abel 群?

## 1.2-13

设 $SL\left(n,\mathbb{Z}\right)$ 为元素均为整数且行列式为 $1$ 的 $n$ 阶方阵的全体.

(1) 证明: $SL\left(n,\mathbb{Z}\right)$ 是 $GL\left(n,\mathbb{R}\right)$ 的子群;

(2) 设 $S=\begin{bmatrix}0&-1\\1&0\end{bmatrix}$, $T=\begin{bmatrix}1&1\\0&1\end{bmatrix}$, $R=\begin{bmatrix}0&-1\\1&1\end{bmatrix}$, $U=\begin{bmatrix}1&0\\1&1\end{bmatrix}$, 证明: 其中任两个元素都是 $SL\left(2,\mathbb{Z}\right)$ 的生成元.

## 1.2-20

设 $H_{1},H_{2}$ 为有限群 $G$ 的两个子群, 证明

$$
\left[G:H_{1}\cap{}H_{2}\right]\le\left[G:H_{1}\right]\left[G:H_{2}\right].
$$

又若 $\left[G:H_{1}\right]$ 与 $\left[G:H_{2}\right]$ 互素, 则

$$
\left[G:H_{1}\cap{}H_{2}\right]=\left[G:H_{1}\right]\left[G:H_{2}\right]
$$

且 $G=H_{1}H_{2}$.

## 1.3-7

证明: 群 $G$ 中元素的共轭关系是一个等价关系, 从而共轭类构成了 $G$ 的一个划分.
