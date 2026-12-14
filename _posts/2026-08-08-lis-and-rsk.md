---
layout: post
title: "LIS（最长递增子序列）问题和 RSK 对应"
author: "摩砂学"
author_url: "https://www.zhihu.com/people/he-jie-ming-7"
source_url: "https://zhuanlan.zhihu.com/p/2069194249443320682"
date: 2026-08-08 00:07:00 +0800
created: "2026-08-08 00:07"
---

[知乎原文]({{ page.source_url }})

LIS 问题是 Longest Increasing Subsequence 问题。RSK 对应（correspondence）在排列的情形下，说的是 Permutations 到一对同形状的标准杨表（Standard Young Tableaux）之间的对应（双射）。

事实上，tableau 之中最长的行的长度，就是 LIS 的长度。据此，仅仅是为了求出 LIS 长度，则可以在 $$O(n\log n)$$ 的时间之中，计算出 Tableau 的第一行（第一行就是最长的）。

虽然大家都知道这是 LeetCode 上面的题目，但是其背景是组合学。稍微搜索了一下，发现在两个地方有 lecture note，一个是组合学，另一个是随机矩阵（求解随机 permutation 之中的 LIS 长度的期望）。说实话非常有意思，如果你的时间足够的话。

RSK 对应对于 LIS 问题完全是 overkill 了，大炮打蚊子。

读者可以注意到一个问题，也就是 RSK 对应如果说的是 permutation，但是一个 sequence 明显完全不能对应到一个 permutation 才对。

如果将 $$(x_i)_{i\in I}$$ 当作是一个 permutation 如何呢？简单来说将 $$(x_i)_{i\in I}$$ 的取值的集合 $$B$$ 排序一下，重新编号则可以编号为 $$0$$ 到 $$\lvert B\rvert-1$$。假如说 $$x_i$$ 之中的取值两两不相同，则其确实是一个 permutation。

实际上 RSK 之中的 K 也就是 Knuth 将结论扩展到了任意一个 $$m\times n$$ 的矩阵，其中元素的取值为 $$\mathbb Z_{\ge 0}$$。

首先我们可以看 Permutation 版本的。简单来说就是 Permutation 和一对同形状的 Standard Young Tableaux 之间是一一对应的。

什么是 Permutation 的两行表示呢？就是形如

$$
\begin{pmatrix}
1 & \dots & n \\
\sigma_1 & \dots & \sigma_n
\end{pmatrix}
$$

的矩阵。什么意思？意思是 $$\sigma_1 \dots \sigma_n$$ 是 $$1,\dots,n$$ 的一个全排列（这是当然的）。本身 Permutation 是定义为集合 $$S$$ 上可逆的变换。当然似乎这里是有点脱裤子放屁了，但是后面扩展到矩阵上面的话就方便一些了。

## 如何定义杨表

### 1. 杨 Diagram

意思是一个划分按照非递增的顺序排列。

```text
□□□□□
□□□
□□□
□
```

这个是元素数量为 12 的 Diagram。

### 2. 杨表

将 Diagram 之中填入数字，满足两个条件。行和列上面都是严格递增。这里说的是标准杨表，要求 $$1,\dots,n$$ 各填一次。因为是 permutation，于是 permutation 填进去之后是可以满足标准杨表的要求的。

```text
1 3 5
2 4
```

这就是一个标准杨表。

## Schensted Row Insertion 算法

为了将一个元素 $$\sigma_i$$ 插入到杨表之中，先是在第一行之中找到最左的元素，使得其大于等于 $$\sigma_i$$（其实就是 Python 里面的 `bisect_left` 操作了），$$\sigma_i$$ 替换其位置，而这个被 Bumped Out 的元素以同样的方式插入下一行。

当然如果 $$\sigma_i$$ 要放到行的末尾，那就放到末尾就行了。

实际上这里要记录两个表，一个是 $$P$$ 表，就是存储的元素，另一个是 $$Q$$ 表，存储的是 $$P$$ 表之中每个格子的形成时机。

如果只记录 $$P$$ 表的话，下面是 Python 代码。

```python
import bisect
from typing import List

class YoungTableauLIS:
    def __init__(self):
        self.rows: List[List[int]] = []

    def insert(self, num: int) -> None:
        x = num
        for row in self.rows:
            idx = bisect.bisect_left(row, x)
            if idx == len(row):
                row.append(x)
                return
            x, row[idx] = row[idx], x  # Bump downward
        self.rows.append([x])

    def lis_length(self) -> int:
        return len(self.rows[0]) if self.rows else 0

    def lds_length(self) -> int:
        return len(self.rows) if self.rows else 0
```

## RSK 对应（基本版）

RSK 在这里给出了下面两种对象之间的双射。

1. $$\{1,\dots,n\}$$ 的一个排列。
2. 一对有序的标准杨表 $$(P,Q)$$，形状同为 $$\lambda \vdash n$$。

这里的 $$\lambda \vdash n$$ 的意思是 $$\lambda$$ 是 $$n$$ 的一个划分。同时因为杨 Diagram 的缘故，知道了 $$n$$ 的划分就知道了 $$P,Q$$ 的形状。

作为推论可以知道

$$
n! = \sum_{\lambda \vdash n} (f^\lambda)^2
$$

其中 $$f^\lambda$$ 是 Shape 为 $$\lambda$$ 的标准杨表的数量。实际上通过杨表能够知道下面这些量，其中 $$\lambda_i$$ 表示第 $$i$$ 行的长度，$$\lambda'_i$$ 表示第 $$i$$ 列的长度。

- LIS length 为 $$\lambda_1$$（第一行的长度）。
- LDS length 为 $$\lambda'_1$$（第一列的长度）。
- $$k$$ 个互不相交的递增子序列的并集最大长度为 $$\lambda_1+\lambda_2+\dots+\lambda_k$$。
- $$k$$ 个互不相交的递减子序列的并集最大长度为 $$\lambda'_1+\lambda'_2+\dots+\lambda'_k$$。

一个有意思的结论是杨表是如何表示 permutation 的逆的，也就是

$$
\sigma \longleftrightarrow (P,Q)
\quad\implies\quad
\sigma^{-1} \longleftrightarrow (Q,P).
$$

## RSK 对应

Knuth 的 Generalization 要夸张得多。

Permutation 作为变换可以写为一个 $$n\times n$$ 的矩阵。仅仅在 $$A_{i,\sigma(i)}$$ 的位置上置为 $$1$$，其余位置都是 $$0$$。因此可以将其写为一个序列 $$(\sigma_i)$$。而对于任意一个 $$m\times n$$ 的矩阵（每个元素属于 $$\mathbb Z_{\ge 0}$$），则可以将这个矩阵表示为一个两行的矩阵。设 $$N$$ 为矩阵内所有元素的和，每个位置 $$(i,j)$$ 对应的列出现 $$A_{ij}$$ 次。

$$
\begin{pmatrix}
i_1 & i_2 & \dots & i_N \\
j_1 & j_2 & \dots & j_N
\end{pmatrix}
$$

其中 $$(i_k)$$ 是非递减的。并且有 $$i_k = i_{k+1}$$ 则 $$j_k \le j_{k+1}$$……这都是啥。

此时标准杨表就太严格了，使用的是 Semi-Standard Young Tableau。同一行可以是非严格递增的，列仍然严格递增。此时要用 `bisect_right`，找到第一个严格大于当前值的元素。

其实需要记住的就是 Schensted Row Insertion 而已。更多的甚至不太需要了（看不懂）。任意一个 Sequence 其实就是上面的表示，只不过 $$(i_k)$$ 序列是 $$1,\dots,n$$ 而已。

有重复元素的时候，两种插入规则就有区别了。比如连续插入两个 2，`bisect_right` 会让它们并排，第一行长度为 2，对应最长非递减子序列。要求严格递增的 LIS，就像上面的代码一样用 `bisect_left`，第二个 2 会替换第一个 2，第一行长度仍然是 1。这时行数对应的是最长非递增子序列的长度。

Schensted Row Insertion 之中需要将 Bumped Out 的元素插入下一行，但因为我们只需要记住第一行，替换完就可以停了。每个元素只做一次二分查找，再替换或者追加一个元素，这就是开头说的 $$O(n\log n)$$。
