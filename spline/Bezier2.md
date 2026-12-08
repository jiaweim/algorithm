# Bézier

@since 2026-12-08⭐
@author Jiawei Mao

***

## Bézier 曲线的背景和定义

### 背景

给定 $n+1$ 个数据点，$p_0(x_0,y_0),\cdots,p_n(x_n,y_n)$，生成一条曲线，使得该曲线与这些点所描述的形状相符。

如果要求曲线通过所有数据点，则属于**插值问题**；如果只要求曲线逼近这些数据点，则属于**逼近问题**。

**逼近**在计算机图形学中主要用来设计美观的或符合某些美学标准的曲线。为了解决这个问题，有必要找到一种用曲线段构建曲线的方法，来满足设计标准。

当用曲线段拟合曲线 $f(x)$ 时，可以把曲线表示为许多小线段 $\Phi_i(x)$ 之和，其中 $\Phi_i(x)$ 称为**基函数**。
$$
f(x) = \sum_{i=0}^{n} a_i \phi_i(x)
$$
这些基（混合）函数是要用于计算和显示的。因此，经常选择多项式作为基（混合）函数
$$
 \phi(x) = a_n x^n + a_{n-1} x^{n-1} + \ldots + a_1 x + a_0 
$$
1962年，贝塞尔（P. E. Bezier）构造了一种以逼近为基础的参数曲线和曲面的设计方法，并用这种方法完成了一种称为 UNISURF 的曲线和曲面设计系统。

想法基点是在进行汽车外形设计时，先用折线段勾画出汽车的外形大致轮廓，然后用光滑的参数曲线去逼近这个折线多边形。这个折线多边形被称为**特征多边形**。逼近该特征多边形的曲线被称为 **Bezier 曲线**。

Bezier方法将函数逼近同几何表示结合起来，使得设计师在计算机上就象使用作图工具一样得心应手。贝塞尔曲线广泛地应用于很多图形图像软件中，例如 Flash、Illustrator、CoralDRAW 和 Photoshop 等等。

贝塞尔把参数 n 次曲线表示为： 
$$
p(t) = \sum_{i=0}^{n} a_i f_{i,n}(t) \qquad 0 \le t \le 1
$$
其中系数矢量 $a_i$（i = 0, 1, …, n）顺序首尾相接。

从 $a_0$ 的末端到 $a_n$ 的末端所形成的折线称为**控制多边形**或贝塞尔多边形：
$$
p(t) = \sum_{i=0}^{n} a_i f_{i,n}(t) \qquad 0 \le t \le 1
$$

$$
f_{i,n}(t) = \begin{cases} 1, & i = 0, \\ \dfrac{(-t)^i}{(i-1)!} \dfrac{d^{i-1}}{dt^{i-1}} \left( \dfrac{(1-t)^{n-1} - 1}{t} \right) \end{cases}
$$

第二个复杂的函数称为**贝塞尔基函数**。

1972年，剑桥大学的博士生 Forrest 在《Computer Aided Design》发表了他一生中最著名的论文。Forest 证明了 Bezier 曲线的基函数可以简化成伯恩斯坦基函数！

一个连续函数 $y=f(x)$，任给一个 ξ>0，总能找到一个多项式和这个函数足够逼近。伯恩斯坦有一套逼近的理论，逼近的形式是：
$$
B_{i,n}(t) = C_n^i t^i (1-t)^{n-i} = \frac{n!}{i!(n-i)!} t^i (1-t)^{n-i} \qquad (i = 0, 1, \ldots, n)
$$
$C_n^i$ 从 n 个不同元素中，任取 i（i ≤ n）个元素并成一组，叫做从 n 个不同元素中取出 i 个元素的一个组合。

Forest 证明了 Bezier 曲线的基函数可以简化成伯恩斯坦基函数。即可以用伯恩斯坦基函数替代上面的贝塞尔基函数。

### Bezier 曲线的定义

针对 Bezier 曲线，给定空间 n+1 个点的位置矢量 $P_i$（i = 0, 1, 2, …, n），则 Bezier 曲线段的参数方程表示如下：
$$
p(t) = \sum_{i=0}^{n} P_i B_{i,n}(t) \qquad t \in [0,1]
$$
其中 $p_i$（$x_i, y_i, z_i$），i = 0, 1, 2 … n 是控制多边形的 $n+1$ 个顶点，即构成该曲线的**特征多边形**；$B_{i,n}(t)$ 是 Bernstein 基函数，有如下形式：
$$
 B_{i,n}(t) = \frac{n!}{i!(n-i)!} t^i (1-t)^{n-i} = C_n^i t^i (1-t)^{n-i} \qquad (i = 0, 1, \ldots, n) 
$$
正好为二项式定理，又称牛顿二项式定理。该定理给出两个数之和的整数次幂的恒等式。

$\sum_{i=0}^{n} B_{i,n}(t)$ 恰好是二项式 $[t + (1-t)]^n$ 的展开式！ 

注意：当 i=0，t=0 时，$t^i=1$，$i!=1$。即：$0^0=1$，$0!=1$。

$P_i$ 代表空间的很多点，t 在 0 到 1 之间，把 $t$ 代进去可以算出一个数——即平面或空间一个点。随着 t 值的变化，点也在变化。当 $t$ 从 0 变到 1 时，就得到空间的一个图形，这个图形就是 **bezier 曲线**。如下图所示：

![](images/bezier3.gif)

其中，$P_0,P_1,P_2,P_3$ 定义特征多边形，红线就是贝塞尔曲线。$t$ 从 0 到 1 按 0.01 梯度变化，每个 $t$ 值对应贝塞尔曲线上的一个点。

### 一次 Bezier 曲线

$$
 p(t) = \sum_{i=0}^{n} P_i B_{i,n}(t) \qquad t \in [0,1] 
$$

当 $n=1$ 时，有两个控制点 $p_0$ 和 $p_1$，Bezier 多项式是一次多项式：
$$
p(t) = \sum_{i=0}^{1} P_i B_{i,1}(t) = P_0 B_{0,1}(t) + P_1 B_{1,1}(t)
$$

$$
 B_{i,n}(t) = \frac{n!}{i!(n-i)!} t^i (1-t)^{n-i} 
$$

$$
\begin{aligned}
B_{0,1}(t) &= \frac{n!}{i!(n-i)!} t^i (1-t)^{n-i} \\
&= \frac{1!}{0!(1-0)!} t^0 (1-t)^{1-0} \\
&= (1-t)
\end{aligned}
$$

$$
\begin{aligned}
B_{1,1}(t) &= \frac{n!}{i!(n-i)!} t^i (1-t)^{n-i} \\
&= \frac{1!}{1!(1-1)!} t^1 (1-1)^{1-1} \\
&= t
\end{aligned}
$$

所以：
$$
\begin{aligned} p(t) &= \sum_{i=0}^{1} P_i B_{i,1}(t) \\
&= P_0 B_{0,1}(t) + P_1 B_{1,1}(t) \\ 
&= (1-t)P_0 + tP_1 \end{aligned}
$$
这恰好是连接起点 $p_0$ 和终点 $p_1$ 的直线段！一次贝塞尔曲线就是一条线段。

![](images/bezier1.gif)

### 二次 Bezier 曲线

$$
 p(t) = \sum_{i=0}^{n} P_i B_{i,n}(t) \qquad t \in [0,1] 
$$

当 n=2 时，有 3 个控制点 $p_0$、$p_1$ 和 $p_2$，Bezier 多项式是二次多项式： 
$$
p(t) = \sum_{i=0}^{2} P_i B_{i,2}(t) = P_0 B_{0,2}(t) + P_1 B_{1,2}(t) + P_2 B_{2,2}(t)
$$

$$
\begin{aligned} B_{0,2}(t) &= \frac{n!}{i!(n-i)!} t^i (1-t)^{n-i} = \frac{2!}{0!(2-0)!} t^0 (1-t)^{2-0} \\ &= (1-t)^2 \end{aligned}
$$

$$
\begin{aligned} B_{1,2}(t) &= \frac{n!}{i!(n-i)!} t^i (1-t)^{n-i} = \frac{2!}{1!(2-1)!} t^1 (1-t)^{2-1} \\ &= 2t(1-t) \end{aligned}
$$

$$
\begin{aligned} B_{2,2}(t) &= \frac{n!}{i!(n-i)!} t^i (1-t)^{n-i} = \frac{2!}{2!(2-2)!} t^2 (1-t)^{2-2} \\ &= t^2 \end{aligned}
$$

因此：
$$
\begin{aligned} p(t) &= \sum_{i=0}^{2} P_i B_{i,2}(t) = P_0 B_{0,2}(t) + P_1 B_{1,2}(t) + P_2 B_{2,2}(t) \\ 
&= (1-t)^2 P_0 + 2t(1-t) P_1 + t^2 P_2 \\
&=(P_2-2P_1+P_0)t^2+2(P_1-P_0)t+P_0
\end{aligned}
$$
所以二次 Bezier 曲线为抛物线，其矩阵形式为：
$$
p(t) = \begin{bmatrix} t^2 & t & 1 \end{bmatrix} \cdot \begin{bmatrix} 1 & -2 & 1 \\ -2 & 2 & 0 \\ 1 & 0 & 0 \end{bmatrix} \cdot \begin{bmatrix} P_0 \\ P_1 \\ P_2 \end{bmatrix}
$$
![](images/bezier2.gif)

## 参考

- https://www.bilibili.com/video/BV1R4411W7FL
- https://www.bilibili.com/video/BV13441127CH