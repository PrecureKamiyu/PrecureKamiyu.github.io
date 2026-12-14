---
layout: post
title: "Kripke Style Logical Relation for Normalization"
date: 2025-10-21
---

这里介绍的是 kripke-stype 的 normalization
。唯一的问题在于，你看完了这个文章之后，去看 kripke
的原论文，大概率是看不懂的。PL
理论总是会有这样重复造轮子的事情出现。准确的说是重新发现已经发现的事物。

我们先是介绍一下文章的技术细节，然后再来讨论哪里是 kripke-style 的。

首先我们在前面的 Lambda Calculus 加上
$$\beta$$
Reduction 。使得一些 term 变得不是 final 了

$$\frac{M_{2} \to _{\beta} M_{2} '}{ \mathsf{ap}(M_{1} ; M_{2}) \to _{\beta}\mathsf{ap}(M_{1} ; M _{2} ' )}$$

剩下的就不写了，反正就是比 Weak Head Reduction 还要多一些 Reduction
。比如说原本的 pair 可以叫做 lazy pair ，现在的 pair
就是我们一般认识之中的 pair 了。

我们称呼 $$M$$ 是 beta
不可约的，当不存在
$$M'$$ 使得
$$M \to _{\beta} M'$$
。若是对于 $$M$$ 来说存在一个
reduction 路线
$$M \to ^* M '$$
并且 $$M'$$ 是 beta
不可约的。我们称呼 $$M$$
是（弱） normalizable 的，记为
$$\mathsf{norm}_{\beta}(M)$$
。

我们需要证明的是：

定理 1 If
$$\Gamma \vdash M : A$$
then
$$\mathsf{norm} _{\beta}(M)$$

前文没有区分 Closed Term ，这是因为对于任意的 Term ，无论是 Closed 还是
Open 的，都是 normalizable 的。我们引入 Hereditary Normalizable 记为
$$\mathsf{HN}_{A}^{\Delta}(M)$$
指的是
$$\Delta \vdash M : A$$
是 Hereditary Normalizable 的。

我们需要引入 Context 的 ordering ，称
$$\Delta' \le \Delta$$
if
$$\Delta \vdash x : A$$
implies
$$\Delta' \vdash x : A$$
这里的意思应该是说，$$\Delta'$$
是弱于
$$\Delta$$
的。比如说
$$\Gamma  , x : A$$
就是弱于
$$\Gamma$$
的。HN 的定义如下：

1.  $$\mathsf{HN}_{1}^{\Delta}(M) := \mathsf{norm}_{\beta}(M)$$
2.  $$\mathsf{HN}_{\mathsf{ans}}^{\Delta}(M) := \mathsf{norm}_{\beta}(M)$$
3.  $$\mathsf{HN}_{A_1 \times A_2}^{\Delta}(M) := \mathsf{HN}_{A_{1}} ^{\Delta}(M \cdot 1) \land \mathsf{HN}_{A_{2}}^{\Delta} (M\cdot 2)$$
4.  $$\mathsf{HN}_{A_1 \to A_2} ^{\Delta}(M) := \forall \Delta' \le \Delta, \mathsf{HN}_{A_{1}}^{\Delta'} (M_{1}) \implies \mathsf{HN}_{A_{2}}^{\Delta'}(\mathsf{ap}(M; M_{1}))$$
5.  (notice)
    $$\mathsf{HN}^{\Delta}_{\Gamma}:= \forall x : A \in \Gamma , \mathsf{HN}_{A}^{\Delta}(\gamma x)$$

> 需要注意的是，$$\mathsf{HN}_{A}^{\Delta}(M)$$
> 可以得到
> $$\mathsf{norm}_{\beta}(M)$$
> ，但不是立即就能得到。

我们最终应当证明的是

定理 4
$$\Gamma \vdash M :A$$
then for all
$$\Delta$$ if
$$\mathsf{HN}_{\Gamma}^{\Delta}(\gamma)$$
then
$$\mathsf{HN}_{A}^{\Delta}(\hat \gamma M)$$

为了证明这个定理我们需要两个 lemma

lemma 2 (anti monotonicity)
$$\mathsf{HN}_{A}^{\Delta}(M)$$
and
$$\Delta' \le \Delta$$
then
$$\mathsf{HN}_{A}^{\Delta'}(M)$$.
lemma 3 (head expansion)
$$M ' \mapsto _{\beta} M$$
and
$$\mathsf{HN}_{A}^{\Delta}(M)$$,
then
$$\mathsf{HN}_{A}^{\Delta}(M')$$.

lemma 2 证明：（固定
$$\Delta$$和
$$\Delta'$$）
当 $$A$$ 为 answer 或者是
unit 类型的时候是显然的。确实是显然的。 当
$$A$$ 为
$$A_1 \times A_2$$
，根据 induction hypothesis 当
$$A$$ 为
$$A_1 \to A_2$$
，我们需要证明对于任意的
$$\Delta'' \le \Delta'$$
，有 $$M_1$$ 的 HN
，需要的到
$$\mathsf{ap}(M; M_1)$$
的 HN ，因为
$$\Delta'' \le \Delta' \le \Delta$$
于是可以根据
$$\mathsf{HN}_{A}^{\Delta}(M)$$
立刻得到
$$\mathsf{ap}(M; M_1)$$
的 HN。

lemma 3 证明： I mean this is quite obvious.

证明定理 4：当 $$M$$ 为

-   $$\mathbf{Var}$$
    时，$$\hat M := \hat \gamma M = \gamma x$$
    ，因为
    $$\mathsf{HN}(\gamma)$$
    ，立刻有
    $$\mathsf{HN}(\hat M)$$
-   $$\mathbf{App}$$
    时，$$\hat M  = \mathsf{ap}(\hat M ; \hat M_1)$$
    ，需要证明
    $$\mathsf{HN}_{A_2}^{\Delta}(\mathsf{ap}(\hat M ;\hat M_1))$$
    ；对
    $$\hat M$$
    和
    $$\hat M_1$$
    递归（induction）得到
    $$\mathsf{HN}_{A_1 \to A_2}(\hat M)$$
    和
    $$\mathsf{HN}_{A_1}(\hat M_1)$$
    ，根据 function type 的 HN 定义可以得到
    $$\mathsf{HN}_{A_2}^{\Delta}(\mathsf{ap}(\hat M ;\hat M_1))$$
    。 当然需要注意到这里的
    $$\hat  M$$
    实际上是一个 weakened 的
    $$\gamma$$
    作用于 $$M$$ 的。原本的
    $$\Gamma \vdash \gamma : \Delta$$
    将
    $$\Gamma$$
    变量射到
    $$\Delta$$
    的 Term ，而 weakened 之后是
    $$\Gamma , x :A \vdash \gamma : \Delta , x : A$$。
-   $$\mathbf{Lam}$$
    时，$$\hat M = \lambda (x . \hat M)$$
    ，证明
    $$\mathsf{HN}^{\Delta}_{A_1 \to A_2} (\lambda (x . \hat M))$$；给定了
    $$\Delta' \le \Delta$$
    以及
    $$\mathsf{HN}^{\Delta'}_{A_1}(M_{1})$$
    需要证明
    $$\mathsf{HN}^{\Delta'}(\mathsf{ap}(\lambda (x. \hat M) ; M_1))$$。可以在
    $$\gamma$$
    上做某种 weakening 由 Lemma 2 Anti Monotonicity 得到
    $$\mathsf{HN}^{\Delta'}_{\Gamma}(\gamma)$$。
    $$M$$ 由
    $$\gamma$$
    的 weakened 的结果射到
    $$\hat M$$
    ，随后
    $$[M_{1} / x]$$
    也是一种 substi ，射到
    $$[M_1 / x] \hat M$$，他也是有
    HN 的，这两个 substi 的复合
    $$\gamma [x \mapsto M_1]$$
    也是有 HN 的，于是递归可以得到
    $$[M_1 / x] \hat M$$
    的 HN 。 再使用 Head Expansion 就能有
    $$\mathsf{ap}(\lambda (x. \hat M); M_1)$$
    的 HN 了。
-   $$\mathbf{Pair}$$
    我觉得直接递归不就完了，这有什么？

注意我们还不能得到定理 1 ，对于
$$\Gamma \vdash M : A$$
有
$$\mathsf{HN}_{A}^{\Gamma}(M)$$
我们能够得到，存在一个
$$M'$$ 使得
$$M'$$
是不可约的，并且有
$$M \to _{\beta} M'$$
吗？其还是不太能的。当 $$A$$
是
$$\mathsf{ans}$$
或是
$$\mathsf{unit}$$
的时候，根据定义 norm 是有的，但是对于复合类型其实是没有的。

今天就到这里了，累了，接下来会介绍 neutral terms

Normalizably neutral terms are needed to prove that for theorem 1.

It is written as
$$\mathsf{N N}$$
for neutral terms $$U$$.
Neutral terms can be defined using CFG

$$U : : = x \mid U \cdot 1 \mid U \cdot 2 \mid \mathsf{ap}(U  ; M).$$

how can we understand what neutral means? Anyway, normalizably neutral
is noted as
$$\mathsf{N N}$$
and is defined as

1.  VAR:
    $$\mathsf{ N N}^{\Delta, x : A}_{A}(x)$$
    is true
2.  FST: if
    $$\mathsf{ N N} _{A_1 \times A_2}^{\Delta}(U)$$
    then
    $$\mathsf{ N N}_{A_{1}}^{\Delta}(U \cdot 1)$$
3.  SND: similar to the one above
4.  APP: if
    $$\mathsf{ N N}_{A_1 \to A_2}^{\Delta}(U)$$
    and
    $$\mathsf{norm}_{\beta}(M)$$
    then
    $$\mathsf{ N N}_{A_2}^{\Delta}(\mathsf{ap}(U;M))$$

lemma 4.5 if
$$\mathsf{ N N}^{\Delta}_{A}(U)$$
and
$$\Delta' \le \Delta$$
then
$$\mathsf{ N N}^{\Delta'}_{A}(U)$$.

lemma 5 (pas de deux)

1.  if
    $$\mathsf{N N }_{A}^{\Delta}(U)$$
    then
    $$\mathsf{H N }_{A}^{\Delta}(U)$$.
2.  if
    $$\mathsf{H N}^{\Delta}_{A}(M)$$
    then
    $$\mathsf{norm}_{\beta}(M)$$

Proof of lemma 4.5

To prove for
$$\mathsf{N N }^{\Delta'}_{A}(U)$$,
cases on $$U$$

-   $$U$$ is of form
    $$x$$, NN for
    $$U$$ in context
    $$\Delta'$$
    is immediate
-   $$U$$ is of form
    $$U_1 \cdot 1$$,
    induction on $$U_1$$
-   $$U$$ is of form
    $$U_2 \cdot 2$$,
    same as above
-   $$U$$ is of form
    $$\mathsf{ap}(U_1 ; M)$$.
    We have
    $$\mathsf{HN}$$
    for $$M$$ in context
    $$\Delta$$
    and
    $$\mathsf{N N}$$
    for $$U_1$$ in
    context
    $$\Delta$$.
    For the former, we use lemma from yesterday, we have
    $$\mathsf{HN}$$
    for $$M$$ in context
    $$\Delta'$$.
    And induction on
    $$U_1$$ to get the
    $$\mathsf{N N}$$.

Proof of lemma 5

inductions on types, prove 1 and 2 simultaneously:

-   $$A$$ is atom type (which
    is
    $$\mathsf{ans}$$
    or $$1$$).
    1.  if $$U$$ is of atom
        type
        $$\mathsf{asn}$$
        or
        $$\mathsf{1}$$.
        consider $$U$$ of
        form
        $$\mathsf{ap}(U; M)$$.
        it is obvious that
        $$U$$ is
        normalizable. then by definition
        $$U$$ has
        $$\mathsf{HN}$$.
    2.  this is by definition
-   $$A$$ is product type, of
    form
    $$A_1 \times A_2$$.
    1.  by definition of
        $$\mathsf{N N}$$
        on
        $$U \cdot 1$$
        and
        $$U \cdot 2$$,
        we have that
        $$\mathsf{ N N}$$
        for
        $$U \cdot 1$$
        and
        $$U \cdot 2$$.
        By induction, we have
        $$\mathsf{HN}$$
        for both terms. And thus by definition of
        $$\mathsf{HN}$$
        for product type, we have
        $$\mathsf{HN}$$
        for $$U$$.

    2.  induction on
        $$M\cdot 1$$
        and
        $$M \cdot 2$$,
        and we have that
        $$\mathsf{norm}$$
        for both terms. How to get
        $$\mathsf{norm}(M)$$
        from
        $$\mathsf{norm}(M \cdot 1)$$
        and
        $$\mathsf{norm}(M \cdot 2)$$?
        Consider final form of
        $$M \cdot 1$$.
        In the process of reduction,
        $$\beta - \times-\mathrm{LFT}$$
        may take place, or may not take place.

        If no beta-LFT rule is used, then only LFT rule is used then we
        have
        $$\mathsf{norm}(M)$$.
        If there is beta-LFT rule used, things are tricky. I don\'t
        really know how to prove it!
-   $$A$$ is of form
    $$A_1 \to A_2$$.
    1.  In order to prove
        $$\mathsf{HN}(U)$$.
        Given
        $$\Delta'\le \Delta$$,
        and a term $$M$$,
        which has
        $$\mathsf{HN}^{\Delta'}_{A_1}(M)$$,
        we need to show that
        $$\mathsf{HN}^{\Delta'}_{A_2}(\mathsf{ap}(M ; U))$$.
        Notice that we of course have
        $$\mathsf{N N}^{\Delta'}(U)$$.
        Given that
        $$\mathsf{HN}^{\Delta'}_{A_1}(M)$$,
        using APP definition of
        $$\mathsf{N N }$$,
        we have
        $$\mathsf{N N}_{A_2}^{\Delta'}(\mathsf{ap}(U ; M))$$.
        Using induction to get
        $$\mathsf{HN}^{\Delta'}_{A_2}(\mathsf{ap}(U ; M))$$.
    2.  We have
        $$\mathsf{HN}(M)$$.
        choose
        $$\Delta'$$
        such that
        $$\Delta' \le \Delta$$,
        and then we have that
        $$\mathsf{N N}_{A_1}^{\Delta'}(x)$$
        since $$x$$ is a
        variable, and then we have
        $$\mathsf{HN}_{A_1}^{\Delta'}(x)$$
        by induction on
        $$A_{1}$$.
        From
        $$\mathsf{HN}(M)$$,
        we have
        $$\mathsf{HN}_{A_2}^{\Delta'}(\mathsf{ap}(M ; x))$$.
        By induction on
        $$A_2$$, we have
        $$\mathsf{norm}_{\beta}(\mathsf{ap}(M; x))$$,
        from which we may get
        $$\mathsf{norm}_{\beta}(M)$$.

You can see, in the above proof, we still need

1.  if
    $$\mathsf{norm}(M \cdot 1)$$
    and
    $$\mathsf{norm}(M \cdot 2)$$
    then
    $$\mathsf{norm}(M)$$
2.  if
    $$\mathsf{norm}(\mathsf{ap}(M; x))$$,
    then
    $$\mathsf{norm}(M)$$

For the first one, I would happily say I have no idea. But 2. is very
obvious.
