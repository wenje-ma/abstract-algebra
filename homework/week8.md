# week8

## 2.7-7

证明 $\mathbb{Z}[\frac{1+\sqrt{-3}}{2}]$ 是 Euclid 环.

## 2.7-11

证明 $\mathbb{Z}[\sqrt{-6}]$ 不是 Euclid 环.

## 2.7-14

本题证明整环 $R=\mathbb{Z}[\frac{1+\sqrt{-19}}{2}]$ 是主理想整环但不是 Euclid 环, 记 $\omega=\frac{1+\sqrt{-19}}{2}$.

(1) 证明 $R$ 中的单位只有 $1$ 和 $-1$;

(2) 证明 $2$ 和 $3$ 是 $R$ 中的不可约元素;

(3) 证明 $R$ 不是 Euclid 环 (提示: 采用反证法. 如果 $(R,\delta)$ 是 Euclid 环, 取定 $m\in{}R$ 满足 $m\ne0,\pm1$, $\delta(m)=\min\{\delta(a)\mid{}a\ne0,a\ne\pm1\}$. 先用 $m$ 除 $2$, 由此可证明 $m=\pm2$ 或 $\pm3$, 再用 $m$ 除 $\omega$, 就可导出矛盾);

(4) 设 $I$ 为 $R$ 的非零理想, 取 $b\in{}I$ 满足 $\lvert{}b\rvert\le\lvert{}c\rvert$ 对一切 $c\in{}I$, 其中 $\lvert\cdot\rvert$ 表示复数的模长. 试证明: 对任意 $a\in{}I$, 存在 $q\in{}R$ 使得 $a-qb\in{}I$ 且 $\lvert{}a-qb\rvert<\lvert{}b\rvert$;

(5) 证明: 当 $a/b=x+y\omega$ 的有理坐标 $y$ 远离 $\frac12$ 时, 存在整数 $m,n$ 使 $N(a/b-(m+n\omega))<1$;

(6) 证明: 当 $y$ 接近 $\frac12$ 时, 利用 $2a\in{}I$ 及整数平移仍可得 $\lvert{}a-qb\rvert<\lvert{}b\rvert$;

(7) 证明 $R$ 是主理想整环.

## 2.9-3

设 $R$ 是整环, $f(x)\in{}R[x]$, 则 $a\in{}R$ 为 $f(x)$ 的根当且仅当 $(x-a)$ 整除 $f(x)$.

## 2.9-4

设 $R$ 是整环, $f(x)\in{}R[x]$, $a_1,a_2,\cdots,a_s$ 为 $f(x)$ 的不同的根, 则 $(x-a_1)(x-a_2)\cdots(x-a_s)$ 整除 $f(x)$. 由此证明整环上次数为 $m$ 的非零多项式的不同根的个数最多为 $m$.

## 2.9-11

试证明实数域 $\mathbb{R}$ 上的形式幂级数环 $\mathbb{R}[\![t]\!]$ 是一个唯一分解整环.

## 3.1-11

设 $M$ 为模, $M_1,M_2$ 都是 $M$ 的子模. 试证明:

(1) 若 $M_1\subset{}M_2$, 则 $M/M_2\cong(M/M_1)/(M_2/M_1)$;

(2) 如果 $M=M_1\oplus{}M_2$, 则有 $M_1\cong(M_1+M_2)/M_2$, $M_2\cong(M_1+M_2)/M_1$.
