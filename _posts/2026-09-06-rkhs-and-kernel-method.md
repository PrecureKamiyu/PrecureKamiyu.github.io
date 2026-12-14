---
layout: post
title: "RKHS 和 Kernel Method 的 First Encounter"
author: "摩砂学"
author_url: "https://www.zhihu.com/people/he-jie-ming-7"
source_url: "https://zhuanlan.zhihu.com/p/2079336023125931138"
date: 2026-09-06 15:43:00 +0800
created: "2026-09-06 15:43"
---

[知乎原文]({{ page.source_url }})

第一次看到 Reproducing Kernel 是在 Barry Simon 的习题里面，因为刚好那个习题之后就看不下去了，还有点印象。其次是 Kernel 的定义。

---

Let $$K$$ be a function on $$E \times E$$ which is positive definite in the sense of

$$
\sum_{i,j=1}^{n} \overline{\xi_i}\,\xi_j K(x_i,x_j) \ge 0
$$

for $$x_1,\dots,x_n \in E$$ and $$\xi \in \mathbb C^n$$.

Let $$c_0(E)$$ be the space of functions on $$E$$ of the form

$$
f(\xi) = \sum_{i=1}^{m} \xi_i K(\cdot,x_i)
$$

for finitely many points $$x_1,\dots,x_m$$. For $$f(\eta), f(\xi) \in c_0(E)$$, write both functions using a common list of points and define

$$
\langle f(\eta),f(\xi)\rangle
= \sum_{i,j=1}^{n} \overline{\eta_i}\,\xi_j K(x_i,x_j).
$$

---

第一感觉就是 $$c_0(E)$$ 的定义实在是难看。实际上这个完全可以用 $$E$$ 上的“自由线性空间”来表示，再通过取商和完备化的操作得到确确实实的一个 Hilbert 空间。

可以先把每个 $$x\in E$$ 看成一个形式上的基向量 $$\delta_x$$，这些基向量的有限线性组合就构成了自由线性空间 $$\mathcal F(E)$$。给定了 $$K$$，规定

$$
\langle \delta_x,\delta_y\rangle_K = K(x,y),
$$

再按第一项共轭线性、第二项线性扩展。这里有个问题，可能有非零向量和自己的内积为零。把这些向量连同零向量放在一起，记为

$$
\mathcal N = \{v\in\mathcal F(E): \langle v,v\rangle_K=0\}.
$$

于是先取商空间，再做完备化，就得到了

$$
\mathcal H_K = \overline{\mathcal F(E)/\mathcal N}.
$$

如果我们只看有限维空间的话可以直接不管完备化这一步。可见 $$\mathcal H_K$$ 确实是由 $$K$$ 决定的。

那这个空间里面的向量怎么就成了函数呢？把 $$[\delta_x]$$ 对应到函数 $$K(\cdot,x)$$。对于上面那种有限线性组合，直接代入就有

$$
\langle K(\cdot,x),f\rangle_{\mathcal H_K}
= \sum_i \xi_i K(x,x_i) = f(x).
$$

这个等式也延伸到完备化之后的空间。所谓的 Reproducing 就是说，取一次内积就能把函数在 $$x$$ 处的值取出来。

所谓的 Feature Map 就是 $$\phi\colon E\to\mathcal H_K$$，这里取 $$\phi(x)=K(\cdot,x)$$。当然了，我们可以首先将 $$\phi$$ 理解为满足 $$\langle\phi(x_i),\phi(x_j)\rangle=K(x_i,x_j)$$ 的函数。可是我们理解的内积总是 $$x^\top y$$，未必能 get 到发生了什么。

设 $$x,y\in\mathbb R^d$$，当我们取 $$K(x,y)=(x^\top y)^2$$ 的时候，可以用实对称矩阵空间 $$\mathrm{Sym}(\mathbb R^{d\times d})$$ with Frobenius Inner Product 来实现 $$\mathcal H_K$$。此时 $$\phi(x)=xx^\top$$。直接算一下，

$$
\langle xx^\top,yy^\top\rangle_F
= \mathrm{Tr}(xx^\top yy^\top)
= (x^\top y)^2.
$$

总之意义在于 $$\phi$$ 的含义是将 $$x$$ 射到另一个线性空间上，很多时候 $$\phi$$ 会射到更高维的空间。

可以认为所谓的 kernel trick 是当另一个线性空间实则很大的时候，而直接运算 kernel 来计算内积是非常方便的事情。比如上面的例子，根本不需要构造两个 $$d\times d$$ 的矩阵，把两个向量的内积算出来再平方就行了。

另一个 merit 是说，当优化目标为

$$
\min_{f\in\mathcal H_K}
\sum_{i=1}^n \mathcal L(y_i,f(x_i)) + \Omega \lVert f\rVert_{\mathcal H_K},
\qquad \Omega>0,
$$

的时候，因为 $$\lVert f\rVert_{\mathcal H_K}$$ 一项的存在，最优解如果存在，一定有下面的 form：

$$
f = \sum_{i=1}^n \alpha_i K(\cdot,x_i).
$$

这是因为，对任意的 $$f\in\mathcal H_K$$ 而言，针对训练集 $$\mathcal D=\{(x_i,y_i)\}_{i=1}^n$$，可以正交分解为两个部分 $$f=f_\perp+f_\parallel$$。前者垂直于训练样本对应的核函数张成的空间

$$
\mathcal S = \mathrm{span}\{K(\cdot,x_1),\dots,K(\cdot,x_n)\},
$$

后者则在这个空间里面。那么说对于任意的训练样本，都有

$$
f(x_i)=f_\perp(x_i)+f_\parallel(x_i)=f_\parallel(x_i).
$$

这是因为

$$
f_\perp(x_i)=\langle K(\cdot,x_i),f_\perp\rangle_{\mathcal H_K}=0.
$$

所以说优化目标就成为了

$$
\sum_{i=1}^n \mathcal L(y_i,f_\parallel(x_i))
+ \Omega\sqrt{\lVert f_\parallel\rVert_{\mathcal H_K}^2
             + \lVert f_\perp\rVert_{\mathcal H_K}^2}.
$$

去掉 $$f_\perp$$，训练样本上的函数值完全不变，只要 $$f_\perp\ne 0$$，正则项就会严格变小。自然为了使得目标最小，得有 $$\lVert f_\perp\rVert=0$$，则说解一定是落在 $$\mathcal S$$ 里面。这就是这里用到的表示定理（Representer Theorem）。

$$\Omega\lVert f\rVert_{\mathcal H_K}$$ 这一项一般是为了 “minimize the complexity of solution”，使用 Norm 来表示解的“复杂度”感觉在别的地方也有见到过。
