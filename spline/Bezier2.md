# Bézier

@since 2026-12-08⭐
@author Jiawei Mao
***

## 1. Bézier 曲线的背景和定义

### 1.1 背景

给定 $n+1$ 个点，$p_0(x_0,y_0),\cdots,p_n(x_n,y_n)$，生成一条曲线，使得该曲线与这些点所描述的形状相符：

- 如果要求曲线通过所有数据点，则属于**插值问题**；
- 如果只要求曲线逼近这些数据点，则属于**逼近问题**。

**逼近**在计算机图形学中主要用来设计美观的、符合某些美学标准的曲线。为了解决这个问题，有必要找到一种用曲线段构建曲线的方法，来满足设计标准。

当用曲线段拟合曲线 $f(x)$ 时，把曲线表示为许多小线段 $\Phi_i(x)$ 之和，其中 $\Phi_i(x)$ 称为**基函数**。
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

### 1.2 Bezier 曲线的定义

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

### 1.3 一次 Bezier 曲线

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

### 1.4 二次 Bezier 曲线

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

### 1.5 三次 Bezier 曲线

三次 Bezier 曲线由 4 个控制点生成，这时 $n=3$，有 4 个控制点 $p_0$、$p_1$、$p_2$ 和 $p_3$，Bezier 多项式是三次多项式：
$$
p(t)=\sum_{i=0}^{3} P_i B_{i,3}(t)=P_0B_{0,3}(t)+P_1B_{1,3}(t)+P_2B_{2,3}(t)+P_3B_{3,3}(t)
$$

$$
B_{0,3}(t)=\frac{n!}{i!(n-i)!}t^i(1-t)^{n-i}=\frac{3!}{0!(3-0)!}t^0(1-t)^{3-0}=(1-t)^3
$$

$$
B_{1,3}(t)=\frac{n!}{i!(n-i)!}t^i(1-t)^{n-i}=\frac{3!}{1!(3-1)!}t^1(1-t)^{3-1}=3t(1-t)^2
$$

$$
B_{2,3}(t) = \frac{n!}{i!(n-i)!} t^i (1-t)^{n-i} = \frac{3!}{2!(3-2)!} t^2 (1-t)^{3-2} = 3t^2(1-t)
$$

$$
B_{3,3}(t) = \frac{n!}{i!(n-i)!} t^i (1-t)^{n-i} = \frac{3!}{3!(3-3)!} t^3 (1-t)^{3-3} = t^3
$$

所以三次 Berizer 曲线的四个 Bezier 基函数为：
$$
\begin{align*}
B_{0,3}(t) &= (1-t)^3 \\
B_{1,3}(t) &= 3t(1-t)^2 \\
B_{2,3}(t) &= 3t^2(1-t) \\
B_{3,3}(t) &= t^3 \\
\end{align*}
$$
函数图像如下：

<img src="./images/image-20261209104434765.png" alt="image-20261209104434765" style="zoom:50%;" />

说明：

- 这四条曲线均是三次曲线,任何三次Bezier曲线都是这四条曲线的线形组合；
- 注意图中每个基函数在参数 $t$ 的整个(0,1) 的**开区间**范围内不为 0；
- Bezier 曲线不能对曲线形状进行局部控制，改变任一控制点位置，整个曲线会受到影响。

因此，三次 Bezier 曲线方程为：
$$
p(t) = \sum_{i=0}^{3} P_i B_{i,3}(t) = (1-t^3)P_0 + 3t(1-t)^2 P_1 + 3t^2(1-t)P_2 + t^3 P_3
$$
其中，$P_0,P_1,P_2,P_3$ 为控制点，$t$ 为变量。

把 Bezier 三次曲线多项式写成矩阵形式： 
$$
\begin{align*}
p(t) &= \begin{bmatrix} t^3 & t^2 & t & 1 \end{bmatrix}
\begin{bmatrix}
-1 &  3 & -3 & 1 \\
 3 & -6 &  3 & 0 \\
-3 &  3 &  0 & 0 \\
 1 &  0 &  0 & 0
\end{bmatrix}
\begin{bmatrix} P_0 \\ P_1 \\ P_2 \\ P_3 \end{bmatrix}, \qquad t \in [0,1] \\
&= T \cdot M_{be} \cdot G_{be}
\end{align*}
$$
其中，$M_{be}$ 是三次 Bezier 曲线系数矩阵，为常数；$G_{be}$ 是 4 个控制点位置矢量。

控制点越多，Bezier 曲线的次数越高。

动图展示：

![](images/bezier3.gif)

## 2. Bernstein 基函数的性质

1. **正性（非负性）**

$$
B_{i,n}(t) =
\begin{cases}
= 0 & t = 0, 1 \\
> 0 & t \in (0,1), \; i = 1, 2, \cdots, n-1;
\end{cases}
$$



2. **权性**

基函数有 n+1 项，n+1 个基函数的和加起来正好等于 1。
$$
\sum_{i=0}^{n} B_{i,n}(t) \equiv 1
$$

3. **端点性质**

$$
B_{i,n}(0) =
\begin{cases}
1 & (i = 0) \\
0 & otherwise
\end{cases}
$$

$$
B_{i,n}(1) =
\begin{cases}
1 & (i = n) \\
0 & otherwise
\end{cases}
$$

比如在三次 Bezier 曲线中：

- $B_{0,3}(0)=1$，而 $B_{1,3}(0),B_{2,3}(0),B_{3,3}(0)$ 为 0；
- $B_{3,3}(1)=1$，而 $B_{0,3}(1),B_{1,3}(1),B_{2,3}(1)$ 为 0。



4. **对称性** 

可以证明，假如保持 $n$ 次 Bezier 曲线控制多边形的顶点位置不变，而把次序颠倒过来，则此时曲线仍不变，只不过曲线的走向相反而已。如下图所示：

<img src="./images/image_879855987932925.png" alt="image_879855987932925" style="zoom:50%;" />

证明：
$$
\begin{align*}
B_{i,n}(t) &= B_{n-i,n}(1-t) \\
B_{n-i,n}(1-t) &= C_n^{n-i} \left[1-(1-t)\right]^{n-(n-i)} \cdot (1-t)^{n-i} \\
&= C_n^i t^i (1-t)^{n-i} = B_{i,n}(t)
\end{align*}
$$

5. **递推性**

$$
B_{i,n}(t) = (1-t)B_{i,n-1}(t) + tB_{i-1,n-1}(t) \qquad (i = 0, 1, \cdots, n)
$$

即 n 次的 Bernstein 基函数可由两个 n-1 次的 Bernstein 基函数线性组合而成。因为：
$$
C_n^i = (C_{n-1}^i + C_{n-1}^{i-1})
$$
因此：
$$
\begin{aligned}
B_{i,n}(t) &= C_n^i t^i (1-t)^{n-i} = (C_{n-1}^i + C_{n-1}^{i-1}) t^i (1-t)^{n-i} \\
&= (1-t) C_{n-1}^i t^i (1-t)^{(n-1)-i} + t C_{n-1}^{i-1} t^{i-1} (1-t)^{(n-1)-(i-1)} \\
&= (1-t) B_{i,n-1}(t) + t B_{i-1,n-1}(t)
\end{aligned}
$$

6. **导函数**

$$
B'_{i,n}(t) = n\left[B_{i-1,n-1}(t) - B_{i,n-1}(t)\right] \qquad i = 0, 1, \cdots, n;
$$

7. **最大值**

$B_{i,n}(t)$ 在 $t = \dfrac{i}{n}$ 处达到最大值。



8. **积分**

$$
\int_{0}^{1} B_{i,n}(t)\, dt = \frac{1}{n+1}
$$

9. **降阶公式**

$$
B_{i,n}(u) = (1-u)B_{i,n-1}(u) + uB_{i-1,n-1}(u)
$$

一个 n 次 Bernstein 基函数能表示成两个 n-1 次基函数的线性和。和递推公式一样的。

## 3. Bezier 曲线的性质

1. **端点性质**

![bezier-diagrams](./images/bezier-diagrams.png)

顶点 $p_0$ 和 $p_n$ 分别位于实际曲线段的起点和终点上。证明：
$$
\begin{align*}
p(t) &= \sum_{i=0}^{n} P_i B_{i,n}(t) = P_0 B_{0,n}(t) + P_1 B_{1,n}(t) + \ldots + P_n B_{n,n}(t) \\
p(0) &= \sum_{i=0}^{n} P_i B_{i,n}(0) = P_0 B_{0,n}(0) + P_1 B_{1,n}(0) + \ldots + P_n B_{n,n}(0) = P_0 \\
p(1) &= \sum_{i=0}^{n} P_i B_{i,n}(1) = P_0 B_{0,n}(1) + P_1 B_{1,n}(1) + \ldots + P_n B_{n,n}(1) = P_n
\end{align*}
$$

2. **一阶导数**

Bernstein 基函数的一阶导数为：

$$
B'_{i,n}(t) = n\left[B_{i-1,n-1}(t) - B_{i,n-1}(t)\right] \qquad i = 0, 1, \cdots, n;
$$

$$
p'(t) = n \sum_{i=1}^{n} (p_i - p_{i-1}) B_{i-1,n-1}(t)
$$

当 $t=0$：

$$
p'(0) = n(p_1 - p_0)
$$

当 $t=1$：

$$
p'(1) = n(p_n - p_{n-1})
$$

这说明 Bezier 曲线的起点和终点处的**切线方向**和特征多边形的第一条边及最后一条边的走向一致。

3. **几何不变性**

指某些几何特性不随坐标变换而变化的特性。Bezier 曲线的形状仅与控制多边形各顶点的相对位置有关，而与坐标系的选择无关。

4. **变差缩减性**

若 Bezier 曲线的特征多边形是一个平面图形，则平面内任意直线与 $p(t)$ 的交点个数不多于该直线与其特征多边形的交点个数，这一性质叫**变差缩减性质**。

此性质反映了 Bezier 曲线比其特征多边形的波动还小，也就是说Bezier曲线比特征多边形的折线更光滑。

## 4. Bezier 曲线的生成

生成一条 Bezier 曲线实际上就是要求出曲线上的点。下面介绍两种曲线生成的方法：

### 4.1 根据定义直接生成 Bezier 曲线

绘制 Bezier 曲线主要有以下步骤：

$$
p(t) = \sum_{i=0}^{n} P_i B_{i,n}(t) \qquad t \in [0,1]
$$

$$
B_{i,n}(t) = \frac{n!}{i!(n-i)!}\, t^i (1-t)^{n-i} = C_n^i\, t^i (1-t)^{n-i} \qquad (i = 0, 1, \ldots, n)
$$

① 首先给出 $C_n^i$ 的递归计算式：

$$
C_n^i = \frac{n!}{i!(n-i)!} = \frac{n-i+1}{i}\, C_n^{i-1} \qquad n \ge i
$$

② 将 $p(t) = \sum_{i=0}^{n} P_i B_{i,n}(t)$ 表示成分量坐标形式：

$$
\begin{aligned}
x(t) &= \sum_{i=0}^{n} x_i B_{i,n}(t) \\
y(t) &= \sum_{i=0}^{n} y_i B_{i,n}(t) \qquad t \in [0,1] \\
z(t) &= \sum_{i=0}^{n} z_i B_{i,n}(t)
\end{aligned}
$$

根据以上的公式可以直接写出绘制 Bezier 曲线的程序。该算法的主要问题是，二项系数计算量大：

$$
\begin{equation}
C_n^i = \frac{n!}{i!\,(n-i)!} = \frac{n-i+1}{i}\, C_n^{i-1}, \quad n \ge i
\end{equation}
$$

### 4.2 Bezier曲线的递推(de Casteljau)算法

根据 Bezier 曲线的定义确定的参数方程绘制Bezier曲线，因其计算量过大，不太适合在工程上使用。

de Casteljau 提出的递推算法则要简单得多。下面是二阶和三阶 Bezier 曲线生成示意图：

![](images/bezier2.gif)

![](images/bezier3.gif)

Bezier 曲线上的任一个点 $P(t)$，都是其它相邻线段的同等比例 $t$ 点处的连线，再取同等比例 $t$ 的点再连线，一直取到最后那条线段的同等比例 $t$ 处，该点就是Beizer曲线上的点 $P(t)$。

以二次Bezier曲线为例，求曲线上 $t=1/3$ 的点，如下图所示：

![alt text](images/bezier_p.png)

$$
\begin{cases}
P_0^1 = (1-t)\,P_0 + tP_1 \\
P_1^1 = (1-t)\,P_1 + tP_2 \\
P_0^2 = (1-t)\,P_0^1 + tP_1^1
\end{cases}
$$

$t$ 从 0 变到 1，第一、二式就分别表示控制二边形的第一、二条边，它们是两条一次 Bezier 曲线。将一、二式代入第三式得：

$$
P_0^2 = (1-t)^2\,P_0 + 2t(1-t)\,P_1 + t^2\,P_2
$$

这就是当 $t$ 从 0 变到 1 时，三顶点 $P_0$、$P_1$、$P_2$ 定义的一条二次 Bezier 曲线。

二次 Bezier 曲线 $P_0^2$ 可以定义为分别由前两个顶点 $(P_0, P_1)$ 和后两个顶点 $(P_1, P_2)$ 决定的一次 Bezier 曲线的线性组合。

同理：由 $(n+1)$ 个控制点 $P_i\ (i = 0, 1, \ldots, n)$ 定义的 $n$ 次 Bezier 曲线 $P_0^n$，可被定义为分别由前、后 $n$ 个控制点定义的两条 $(n-1)$ 次 Bezier 曲线 $P_0^{n-1}$ 与 $P_1^{n-1}$ 的线性组合：

$$
P_0^n = (1-t)\,P_0^{n-1} + t\,P_1^{n-1} \qquad t \in [0,1]
$$

由此得到 Bezier 曲线的递推计算公式：

$$
P_i^k =
\begin{cases}
P_i & k = 0 \\[4pt]
(1-t)\,P_i^{k-1} + t\,P_{i+1}^{k-1} & k = 1, 2, \ldots, n,\ i = 0, 1, \ldots, n-k
\end{cases}
$$

这便是著名的 **de Casteljau 算法**。用这一递推公式，在给定参数下，求 Bezier 曲线上一点 $P(t)$ 非常有效。

de Casteljau 算法稳定可靠，直观简便，可以编出十分简捷的程序，是计算 Bezier 曲线的基本算法和**标准算法**。

### 4.3 de Casteljau 算法几何作图

这一算法可用简单的几何作图来实现：

<img src="./images/bezier-control-polygon.png" alt="bezier-control-polygon" width="500" />

$t \in [0,1]$，假设 $t = \dfrac{1}{3}$。

1. 依次对原始控制多边形每一边执行相同的定比分割，所得分点就是由第一级递推生成的中间顶点 $P_i^1\ (i = 0, 1, \cdots, n-1)$，其中 $n=3$。

<img src="./images/bezier-first-interpolation.png" alt="bezier-first-interpolation" width="500" />

2. 对这些中间顶点构成的控制多边形再执行同样的定比分割，得第二级中间顶点：$P_i^2\ (i = 0, 1, \cdots, n-2)$。

<img src="./images/exec-3ee7b2b2-90ed-4d75-98be-9b27f2f5cc60.png" alt="exec-3ee7b2b2-90ed-4d75-98be-9b27f2f5cc60" width="500" />

3. 重复进行下去，直到 n 级递推得到一个中间顶点 $P(t)$，即为所求曲线上的点。

<img src="./images/exec-85f4b453-e68f-4cac-9410-b909d8d35c95.png" alt="exec-85f4b453-e68f-4cac-9410-b909d8d35c95" width="500" />

这里的 $P_0^3$ 就是 $t=1/3$ 处 Bezier 曲线上的点。 

#### Bezier 曲线计算示例

计算参数为 $t=1/4$ 的 $P$ 值。

<img src="./images/exec-d3349e5b-4d29-4f48-a13a-22b3fdfa40f8.png" alt="exec-d3349e5b-4d29-4f48-a13a-22b3fdfa40f8" width="500" />

根据公式：

$$
P_i^k =
\begin{cases}
P_i & k = 0 \\[4pt]
(1-t)\,P_i^{k-1} + t\,P_{i+1}^{k-1} & k = 1, 2, \ldots, n,\ i = 0, 1, \ldots, n-k
\end{cases}
$$

有：

$$
\begin{aligned}
P_0^1 &= (1-t)P_0 + tP_1 = \left(1-\frac{1}{4}\right)p_0 + \frac{1}{4}p_1
      = \frac{3}{4}[-16,\,0] + \frac{1}{4}[0,\,20] = [-12,\,5] \\[6pt]
P_1^1 &= (1-t)P_1 + tP_2 = \left(1-\frac{1}{4}\right)p_1 + \frac{1}{4}p_2
      = \frac{3}{4}[0,\,20] + \frac{1}{4}[16,\,20] = [4,\,20] \\[6pt]
P_2^1 &= (1-t)P_2 + tP_3 = \left(1-\frac{1}{4}\right)p_2 + \frac{1}{4}p_3
      = \frac{3}{4}[16,\,20] + \frac{1}{4}[16,\,0] = [16,\,15]
\end{aligned}
$$

继续下一步：

$$
\begin{aligned}
P_0^2 &= (1-t)P_0^1 + tP_1^1 = \left(1-\frac{1}{4}\right)P_0^1 + \frac{1}{4}P_1^1
      = \frac{3}{4}[-12,\,5] + \frac{1}{4}[4,\,20] = [-8,\,8.75] \\[6pt]
P_1^2 &= (1-t)P_1^1 + tP_2^1 = \left(1-\frac{1}{4}\right)P_1^1 + \frac{1}{4}P_2^1
      = \frac{3}{4}[4,\,20] + \frac{1}{4}[16,\,15] = [7,\,18.75]
\end{aligned}
$$

最后一步：

$$
\begin{aligned}
P_0^3 &= (1-t)P_0^2 + tP_1^2 = \left(1-\frac{1}{4}\right)P_0^2 + \frac{1}{4}P_1^2
      = \frac{3}{4}[-8,\,8.75] + \frac{1}{4}[7,\,18.75] \\[6pt]
      &= [-4.25,\,11.25] = P\!\left(\tfrac{1}{4}\right)
\end{aligned}
$$

## 5. Bezier 曲线的拼接

$$
\begin{aligned}
p(t) &= \sum_{i=0}^{n} P_i B_{i,n}(t) \qquad t \in [0,1] \\[6pt]
B_{i,n}(t) &= C_n^{\,i}\, t^i (1-t)^{n-i} \qquad (i = 0, 1, \ldots, n)
\end{aligned}
$$

几何设计中，一条 Bezier 曲线往往难以描述复杂的曲线形状。这是由于增加特征多边形的顶点数，会引起 Bezier 曲线次数的提高，而高次多项式又会带来计算上的困难。

因此在实际应用中采用分段设计，然后将各段曲线相互连接起来，并在接合处保持一定的**连续条件**。

给定两条 Bezier 曲线 $P(t)$ 和 $Q(t)$，相应控制点为 $P_i\ (i = 0, 1, \ldots, n)$ 和 $Q_i\ (i = 0, 1, \ldots, m)$。如下图：

<img src="./images/exec-133f1f7c-c963-4c7d-b0a4-207842b3f8ff.png" alt="exec-133f1f7c-c963-4c7d-b0a4-207842b3f8ff" width="500" />

（1）要使它们达到 $G^0$ 连续，则：$P_n = Q_0$。
（2）要使它们达到 $G^1$ 连续（一阶导），只要保证 $P_{n-1}$，$P_n = Q_0$，$Q_1$ 三点共线就行了。

因为 Bezier 曲线的起点的切线方向和特征多边形的第一条边走向一致；Bezier 曲线的终点的切线方向和特征多边形的最后一条边走向一致。因此这**三点共线，就能达到一阶几何连续**。

## 6. Bezier 曲线的升阶与降阶

假设有一个二次多项式：

$$
a_0 + a_1 t + a_2 t^2 = 0
$$

能否找一个三次多项式近似逼近这个二次多项式，或精确地转成一个三次多项式？显然可以，比如：

$$
a_0 + a_1 t + a_2 t^2 + (0 * t^3) = 0
$$

所谓**升阶**就是保证曲线的形状和方向保持不变，增加顶点个数。

伯恩斯坦基函数不是简单的 $t^2$、$t^3$，2 次 Bezier 基函数是 $B_{i,2}$，3 次是 $B_{i,3}$，如何从 $B_{i,2}$ 转化成 $B_{i,3}$ 的形式？

### 6.1 Bezier 曲线的升阶

所谓升阶是指保持 Bezier 曲线的形状与方向不变，增加定义它的控制顶点数，即提高该 Bezier 曲线的次数。

设给定原始控制顶点 $p_0, p_1, \ldots, p_n$，定义一条 n 次 Bezier 曲线：

$$
P(t) = \sum_{i=0}^{n} P_i B_{i,n}(t) \qquad t \in [0,1]
$$

增加一个顶点后，仍定义同一条曲线的新控制顶点为 $P_0^{*}, P_1^{*}, \ldots, P_{n+1}^{*}$，则有：

$$
\sum_{i=0}^{n} C_n^i P_i t^i (1-t)^{n-i}
= \sum_{i=0}^{n+1} C_{n+1}^i P_i^{*} t^i (1-t)^{n-i}
$$

$$
P_i^{*} C_{n+1}^i = P_i C_n^i + P_{n-1} C_n^{j-1}
$$

化简得到：

$$
P_i^{*} = \frac{i}{n+1} P_{i-1} + \left(1 - \frac{i}{n+1}\right) P_i
\qquad (i = 0, 1, \cdots, n+1)
$$

三次 Bezier 曲线的升阶实例如下图所示：

<img src="./images/exec-9870fdd5-a0f2-431b-9460-4b367d1e3f99.png" alt="exec-9870fdd5-a0f2-431b-9460-4b367d1e3f99" width="500" />

新的多边形更加靠近曲线。在 80 年代初，有人证明如果一直升阶升下去的话，控制多边形收敛于这条曲线。

### 6.2 Bezier 曲线的降阶

降阶是升阶的逆过程

$$
a_0 + a_1 t + a_2 t^2 + a_3 t^3 = b_0 + b_1 t + b_2 t^2
$$

如果 $a_3$ 不等于 0，想找一个二次多项式精确等于它是不可能的。如果一定要降下来，那只能近似逼近。

如果把 $a_3 t^3$ 扔掉，也不是不可以，但误差太大。必须想办法找到一个二次多项式，尽量逼近这个三次多项式。

假定 $P_i$ 是由 $P_i^{*}$ 升阶得到，则由升阶公式有：

$$P_i = \frac{n-i}{n} P_i^{*} + \frac{i}{n} P_{i-1}^{*}$$

从这个方程可以导出两个递推公式：

$$P_i^{*} = \frac{n P_i - i P_{i-1}^{*}}{n-i} \qquad (i = 0, 1, \cdots, n-1)$$

$$P_{i-1}^{*} = \frac{n P_i - (n-i) P_i^{*}}{i} \qquad (i = n, n-1, \cdots, 1)$$

可以综合利用上面两个式子进行降阶，但仍然不精确。

### 6.3 Bezier 曲线曲面升降阶的重要性

1. 它是 CAD 系统之间**数据传递与交换**的需要
2. 它是系统中分段（片）**线性逼近**的需要。通过逐次降阶，把曲面化为直线平面，便于求交和曲面绘制
3. 它是外形**信息压缩**的需要。降阶处理以后可以减少存储的信息量

## 7. Bezier 曲面

基于 Bezier 曲线的讨论，可以给出 Bezier 曲面的定义和性质，Bezier 曲线的一些算法也可以很容易扩展到 Bezier 曲面的情况。

### 7.1 Bezier 曲面的定义

设 $p_{i,j}$（$i = 0, 1, \ldots, n$；$j = 0, 1, \ldots, m$）为 $(n+1) \times (m+1)$ 个空间点，则 $m \times n$ Bezier 曲面定义为：

$$
P(u, v) = \sum_{i=0}^{m} \sum_{j=0}^{n} P_{ij} B_{i,m}(u) B_{j,n}(v) \qquad u, v \in [0, 1]
$$

对应的伯恩斯统基函数：

$$
B_{i,m}(u) = C_m^i u^i (1-u)^{m-i} \\
B_{i,n}(v) = C_n^j v^j (1-v)^{n-j}
$$

依次用线段连接点列中相邻两点所形成的空间网格，称之为**特征网格**。

Bezier 曲面的矩阵表示式是：

$$
P(u, v) = \begin{bmatrix} B_{0,n}(u) & B_{1,n}(u) & \cdots & B_{m,n}(u) \end{bmatrix} \begin{bmatrix} P_{00} & P_{01} & \cdots & P_{0m} \\ P_{10} & P_{11} & \cdots & P_{1m} \\ \cdots & \cdots & \cdots & \cdots \\ P_{n0} & P_{n1} & \cdots & P_{nm} \end{bmatrix} \begin{bmatrix} B_{0,m}(v) \\ B_{1,m}(v) \\ \cdots \\ B_{n,m}(v) \end{bmatrix}
$$

上式的曲面称为 $m \times n$ 次的，在一般应用中，$n$、$m$ 不大于 4

下面是一个 $3\times 3$ Bezier 曲面示例：

<img src="./images/exec-7916a320-736e-4418-81b7-956916de50a4.png" alt="exec-7916a320-736e-4418-81b7-956916de50a4" width="500" />

**角点位置**：四个角点分别是其控制网络的四个点

$$
P(0,0) = P_{0,0} \qquad P(0,1) = P_{0,n}
$$

$$
P(1,0) = P_{m,0} \qquad P(1,1) = P_{m,n}
$$

**边界线**：Bezier 曲面的四条边界线是 Bezier 曲线

$$
P(u,0) = \sum_{j=0}^{m} P_{j,0}\,BEZ_{j,m}(u) \qquad P(v,0) = \sum_{k=0}^{n} P_{k,0}\,BEZ_{k,n}(v)
$$

$$
P(u,1) = \sum_{j=0}^{m} P_{j,0}\,BEZ_{j,m}(u) \qquad P(v,1) = \sum_{k=0}^{n} P_{k,0}\,BEZ_{k,n}(v)
$$

$$
0 \le u \le 1 \qquad\qquad 0 \le v \le 1
$$

### 7.2 Bezier 曲面性质

Bezier 曲线的很多性质可推广到 Bezier 曲面

（1）Bezier 曲面特征网格的四个角点正好是 Bezier 曲面的四个角点，即：

$$P(0,0) = P_{00}$$

$$P(1,0) = P_{m0}$$

$$P(0,1) = P_{0n}$$

$$P(1,1) = P_{mn}$$

（2）Bezier 曲面特征网格最外一圈顶点定义 Bezier 曲面的四条边界；
（3）几何不变性
（4）对称性
（5）凸包性

### 7.3 Bezier 曲面片的拼接

设两张 $m \times n$ 次 Bezier 曲面片：

$$
P(u, v) = \sum_{i=0}^{m} \sum_{j=0}^{n} P_{ij} B_{i,m}(u) B_{j,n}(v)
$$

$$
Q(u, v) = \sum_{i=0}^{m} \sum_{j=0}^{n} Q_{ij} B_{i,m}(u) B_{j,n}(v) \qquad u, v \in [0, 1]
$$

分别由控制顶点 $P_{ij}$ 和 $Q_{ij}$ 定义。

如果要求两曲面片达到 $G^0$ 连续，则它们有公共的边界，即：

$$
P(1, v) = Q(0, v)
$$

于是有： $P_{ni} = Q_{0i}$， $(i = 0, 1, \cdots, m)$。

如果又要求沿该公共边界达到 $G^1$ 连续，则两曲面片在该边界上有公共的切平面，因此曲面的法向应当是跨界连续的，即：

$$
Q_u(0, v) \times Q_v(0, v) = \alpha(v)\, P_u(1, v) \times P_v(1, v)
$$

### 7.4 递推（de Casteljau）算法（曲面的求值）

Bezier 曲线的递推（de Casteljau）算法，可以推广到 Bezier 曲面的情形

$$
P_{ij} \quad (i = 0, 1, \cdots, m;\ j = 0, 1, \cdots, n)
$$

$$
P(u, v) = \sum_{i=0}^{m-k} \sum_{j=0}^{n-l} P_{i,j}^{k,l}\, B_{i,m}(u) B_{j,n}(v) = \cdots = P_{00}^{m,n} \qquad u, v \in [0, 1]
$$

一条曲线可以表示成两条低一次曲线的组合，一张曲面可以表示成低一次的四张曲面的线性组合。

其中：

$$
P_{i,j}^{k,l} = \begin{cases}
P_{ij} & (k = l = 0) \\[4pt]
(1-u)\,P_{ij}^{k-1,0} + u\,P_{i+1,j}^{k-1,0} & (k = 1, 2, \cdots, m;\ l = 0) \\[4pt]
(1-v)\,P_{0,j}^{m,l-1} + v\,P_{0,j+1}^{m,l-1} & (k = m,\ l = 1, 2, \cdots, n)
\end{cases}
$$

或

$$
P_{ij}^{k,l} = \begin{cases}
P_{ij} & (k = l = 0) \\[4pt]
(1-v)\,P_{ij}^{0,l-1} + v\,P_{i,j+1}^{0,l-1} & (k = 0;\ l = 1, 2, \cdots, n) \\[4pt]
(1-u)\,P_{i0}^{k-1,n} + u\,P_{i+1,0}^{k-1,n} & (k = 1, 2, \cdots, m;\ l = n)
\end{cases}
$$

当按 (1) 式方案执行时，先以 $u$ 参数值对控制网格 $u$ 向的 $n+1$ 个多边形执行曲线 de Casteljau 算法，$m$ 级递推后，得到沿 $v$ 向由 $n+1$ 个顶点 $P_{0j}^{m0}$ 构成的多边形。

再以 $v$ 参数值对它执行曲线的 de Casteljau 算法，$n$ 级递推以后，得到一个 $P_{00}^{mn}$，即所求曲面上的点。

一条曲线可以表示成 2 条低一次的曲线的线性组合，曲面可以表示成低一次的 4 张曲面的线性组合。下面这张曲面有 16 个顶点，现在要算曲面上一点 P(1/2, 1/2) 的值，如何计算？

<img src="./images/exec-2de8e93e-09c8-4c42-8295-2978df802ee3.png" alt="exec-2de8e93e-09c8-4c42-8295-2978df802ee3" width="500" />

首先拿 $u = 1/2$ 来计算，得到 4 个点。再拿这四个点做为新的 Bezier 曲线的控制顶点，按 $v = 1/2$ 来计算，算出的这个点就是所要求的值。

之所以有这样的算法，是因为：

$$
P(u, v) = \sum_{i=0}^{m} \sum_{j=0}^{n} P_{ij}\, B_{i,m}(u)\, B_{j,n}(v) = \sum_{i=0}^{m} \left( \sum_{j=0}^{n} P_{ij}\, B_{j,n}(v) \right) B_{i,m}(u)
$$

## 参考

- https://www.bilibili.com/video/BV1R4411W7FL
- https://www.bilibili.com/video/BV13441127CH