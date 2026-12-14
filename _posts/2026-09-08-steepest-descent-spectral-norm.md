---
layout: post
title: "Steepest Descent w.r.t. Spectral Norm"
author: "摩砂学"
author_url: "https://www.zhihu.com/people/he-jie-ming-7"
source_url: "https://zhuanlan.zhihu.com/p/2080613591674254869"
date: 2026-09-08 11:31:00 +0800
created: "2026-09-08 11:31"
---

[知乎原文]({{ page.source_url }})

设矩阵 $$W$$ 的 gradient 为 $$G$$，最速下降的方向满足

$$
T_\star \in \underset{\lVert T\rVert \le 1}{\arg\max}\,
\langle G,T\rangle,\qquad \Delta = -T_\star .
\tag{1}
$$

这里的内积是 Frobenius 内积（一般内积都是用这个？）。这个方向的选择可以随着 $$\lVert\cdot\rVert$$ 的变化而变化。如果说这个 norm 和内积一致，也即 Frobenius Norm 的话，似乎自然地，$$T_\star$$ 就是和 $$G$$ 同方向，下降方向 $$\Delta$$ 则和 $$G$$ 反向（假设 $$G\ne 0$$）。

如果说 Norm 选择为 Spectral Norm，就得到了 Muon 对动量矩阵做正交化时所近似的方向。这里记录一下推导。

Spectral Norm 记为 $$\lVert\cdot\rVert_2$$。设非零矩阵 $$A$$ 的非零奇异值为 $$(\sigma_1,\dots,\sigma_r)$$，这里的 $$r$$ 是 rank。一般奇异值都排好序了，descending order。所以

$$
\lVert A\rVert_2 = \sigma_1(A).
\tag{2}
$$

由 von Neumann 的 Trace 不等式，对于同形状的实矩阵 $$A,B$$，有

$$
\mathrm{Tr}(A^\top B)
\le \sum_{i=1}^r \sigma_i(A)\,\sigma_i(B).
\tag{3}
$$

这里缺少的奇异值用零补齐。取等条件是 $$A,B$$ 能按奇异值的降序选取相同的左右 Singular Vectors。

考虑 $$\langle G,T\rangle$$，现在令 $$r = \operatorname{rank}(G)$$。在 $$\lVert T\rVert_2 \le 1$$ 的约束下，

$$
\begin{aligned}
\langle G,T\rangle
&= \mathrm{Tr}(G^\top T) \\
&\le \sum_{i=1}^r \sigma_i(G)\,\sigma_i(T) \\
&\le \sum_{i=1}^r \sigma_i(G)\cdot 1 .
\end{aligned}
\tag{4}
$$

第一个不等号来自于 Trace 不等式，第二个不等号来自于 $$\lVert T\rVert_2 \le 1$$。要让第一个不等号取等，可以让 $$T$$ 和 $$G$$ 的左右奇异向量对齐。要让第二个不等号取等，只需要 $$T$$ 的前 $$r$$ 个奇异值均为 1。

所以，取 $$G = U\Sigma V^\top$$ 的紧致 SVD，只保留非零奇异值对应的列，就得到一组解：

$$
T_\star = UV^\top,\qquad \Delta = -UV^\top .
\tag{5}
$$

至少方向是这么定的。

Muon 用了 Newton–Schulz 迭代来高效近似这个正交化步骤，择日再看……

另外是为什么 Spectral Norm 更好？我们回忆到 Functional Analysis 里面对线性算子 $$A$$ 的 Norm 的定义：

$$
\lVert A\rVert = \sup_{x\ne 0} \frac{\lVert Ax\rVert}{\lVert x\rVert}.
$$

当输入和输出都取欧几里得范数时，得到的就是 Spectral Norm。所以说某种程度上是将矩阵看作是算子来看待，但是为什么这样就更优（也未必？）呢？不知道捏。只不过 Spectral Norm 在一般的矩阵空间上不满足平行四边形法则，所以没有能诱导它的 Spectral Inner Product 这个东西……emmm 自己学的线性代数感觉不够用了。

因为首先 Frobenius Norm 不够好的话，为什么还是得用 Frobenius Inner Product 呢？关于内积的选择有没有影响？

并且这个框架应该是能解释 Adam 的，先不管了……
