---
layout: post
title: "Parametricity"
date: 2025-10-31
---

<https://www.cs.cmu.edu/~rwh/courses/atpl/pdfs/reynolds.pdf>

# 回顾 System F 或者说 Polymorphic Lambda Calculus

Statics

$$\mathrm{VAR} \ \frac{}{ \Gamma , x :A \vdash _{\Delta} x : A} \quad \mathrm{YES} \ \frac{}{\Gamma\vdash _{\Delta} \mathsf{yes} : \mathsf{ans}}\quad \mathrm{NO}\ \frac{}{\Gamma \vdash_{\Delta} \mathsf{no}: \mathsf{ans}}$$

$$\mathrm{Lam}\ \frac{\Gamma , x :A_1 \vdash _{\Delta} M_2 : A_2}{\Gamma \vdash _{\Delta} \lambda(x.M_2) : A_1 \to A_2}\quad \mathrm{App}\ \frac{\Gamma \vdash _{\Delta} M_1 : A_2 \to A \quad \Gamma \vdash _{\Delta} M_2 : A_2}{\Gamma \vdash \mathsf{ap}(M_1 ; M_2) : A}$$

$$\mathrm{LAM} \ \frac{\Gamma \vdash _{\Delta, X \ \mathsf{type}} M : A}{\Gamma \vdash _{\Delta} \Lambda(X.M) : \forall (X.A)} \quad \mathrm{APP} \ \frac{\Gamma\vdash_{\Delta} M : \forall (X. B) \quad \Delta \vdash A \ \mathsf{type}}{\Gamma\vdash _{\Delta} \mathsf{Ap}(M ; A) : [A/X]B}$$

Dynamics

$$\mathrm{YES} \ \frac{}{\mathsf{yes} \ \mathsf{final}}\quad \mathrm{NO}\ \frac{}{\mathsf{no}}\ \mathsf{final}$$

$$\mathrm{App} \ \frac{M_1 \longmapsto M_1 ' }{\mathsf{ap}(M_1 ; M_2) \longmapsto \mathsf{ap}(M_1' ; M_2)}\quad \mathrm{App}\text{-}\mathrm{Lam}\ \frac{}{\mathsf{ap}(\lambda(x.M); M_2) \longmapsto [M_2 / x] M}$$

$$\mathrm{APP} \ \frac{M\longmapsto M'}{\mathsf{Ap}(M;A)\longmapsto \mathsf{Ap}(M'; A)}\quad \text{APP-LAM} \frac{}{\mathsf{Ap}(\Lambda(X.M); A) \longmapsto [A/X]M}$$

总之不知道为什么 Harper 在这里进行一下符号的化简。注意到我们的 term
里面的 variable 不是 typed 的。在 *The Blind Spot* 或者是 *Proofs and
Types* 里面的 variable 都是 Typed 的。这就导致了对于 term
来说，其实不需要 Type Variable 的替换。所以 Harper 将
$$\Lambda(X.M)$$
重写为
$$\Lambda(M)$$
以及
$$\mathsf{Ap}(M; A)$$
重写为
$$\mathsf{Ap}(M)$$。其实是无伤大雅的事情。

# Zig Zag Completeness （ZZC） 和 Parametricity Candidate

在 System F 之中存在一个称为 reducible candidate
的概念。这个东西到底是什么？ 我也不太清楚。但重要的是，他的性质： closed
under head expansion 是重要的。

某种意义上 Zig Zag Completeness 是 closed under head expansion
的衍生。只不过 我没有仔细调查过。这种衍生是从 unitary 到 binary relation
的衍生。比如说 reducible candidate 的性质可以这样认为，对于
$$M : A$$
而言，如果存在
$$N : A$$ 使得
$$N \longmapsto M$$
则说
$$\mathsf{HE}(M) = N$$
对于类型 $$A$$ 的 term 的集合
$$C$$，称其为 reducible
candidate，如果
$$\forall M \in C ,\mathsf{HE}(M) \in C$$；或者是
$$\mathsf{HE}(C) \subseteq C$$
如果你知道我在说什么的话。

一个二元关系 $$R$$ 是
$$A \times B$$
的子集，那么我们说一个 parametricity candidate 首先要满足 closed under
head expansion，如果说有
$$\mathsf{HE}(M) = N$$
则
$$(M , M') \in R$$
implies
$$(N, M')\in R$$，其实和上面的是很类似的。

至于说为什么需要 ZZC，说实话我也不是很清楚。ZZC 指的是，有这样一个蛇形的
Z，从左上角到右下角，则蕴含了左上角到右下角的关系。总之就是如此！可能是因为
$$R$$ 可以是两个不同类型的
term 之间的关系。如果如此的，传递性是不可能有的，因为
$$x \sim y$$
且
$$y \sim z$$
能推出
$$x \sim z$$
而
$$x, z \in A$$
于是 $$\sim$$ 不应为
$$A$$ 和
$$B$$ 之间的关系。所以 ZZC
应该是这种情况下的传递性的一个弱化的版本（可能）。

# Exact Equality

Context
$$\Delta$$ 上的
$$\delta$$ 和
$$\delta'$$
都是类型的 substi，将变量
$$X$$ 射到 closed 类型
$$\delta(X)$$。
$$\eta$$ 是一个
candidate assignment，他将
$$\Delta$$
之中的变量 $$X$$ 射到
$$\delta(X)$$
和
$$\delta'(X)$$
之间的一个 candidate （也就是一个二元关系）。

$$\begin{aligned}M \sim M' \in \text{ans} \, [\eta : \delta \leftrightarrow \delta'] & \text{ iff } M, M' \stackrel{*}{\longmapsto} \text{yes or } M, M' \stackrel{*}{\longmapsto} \text{no} \\
M \sim M' \in X \, [\eta : \delta \leftrightarrow \delta'] & \text{ iff } M \, \eta(X) \, M' \\
M \sim M' \in A_1 \to A_2 \, [\eta : \delta \leftrightarrow \delta'] & \text{ iff }
\begin{cases}
M \stackrel{*}{\longmapsto} \lambda(x.M_2), \, M' \stackrel{*}{\longmapsto} \lambda(x.M'_2), \\
M_1 \sim M'_1 \in A_1 \, [\eta : \delta \leftrightarrow \delta'] \text{ implies } \\
[M_1/x]M_2 \sim [M'_1/x]M'_2 \in A_2 \, [\eta : \delta \leftrightarrow \delta']
\end{cases} \\
M \sim M' \in \forall(X.A_2) \, [\eta : \delta \leftrightarrow \delta'] & \text{ iff }
\begin{cases}
M \stackrel{*}{\longmapsto} \Lambda(M_2), \, M' \stackrel{*}{\longmapsto} \Lambda(M'_2), \text{and if } R : B \leftrightarrow B' \text{ then} \\
[B/t]M_2 \sim [B'/t]M'_2 \in A_2 \, [\eta[X \mapsto R] : \delta[X \mapsto B] \leftrightarrow \delta'[X \mapsto B']]
\end{cases}\end{aligned}$$

这里的 $$\sim$$ 就是
Closed Under Head Expansion 的，并且是满足 ZZC 的。所以
$$\sim$$ 是一个
parametricity candidate。

Lemma 2 (Head Expansion). If
$$M \sim M' \in A\,  [\eta : \delta \leftrightarrow \delta']$$
then if
$$N \longmapsto M$$
then
$$N \sim M' \in A \, [ \eta : \delta \leftrightarrow \delta']$$
and if
$$N' \longmapsto M'$$
then
$$M \sim N' \in A \, [\eta : \delta \leftrightarrow \delta']$$.

Lemma 3 (ZZC) For each type
$$A$$ in
$$\Delta$$, and
each candidate assignment
$$\eta$$ for
$$\delta, \delta' : \Delta$$,
the similarity relation
$$\_ \sim \_ \in A \,[\eta : \delta \leftrightarrow \delta']$$
is zig-zag complete.

记号：
$$\Gamma \gg _{\Delta} M \doteq M ' \in A$$
指的是给定了
$$\gamma \sim \gamma' \in \Gamma \, [ \eta : \delta \leftrightarrow \delta']$$
的情况下，有
$$\hat\gamma(M) \sim \hat\gamma'(M') \in A \, [\eta : \delta \leftrightarrow \delta']$$。这里
$$\gamma$$ 将
$$\Gamma$$
之中变量射到 closed term 上，并且
$$\eta$$
如前文所述是 candidate
assignment。$$\gamma$$
和
$$\gamma'$$
的这层关系表示的是对于任意的
$$\Gamma \vdash x : B$$
有
$$\gamma(x) \sim \gamma'(x) \in B \, [\eta : \delta \leftrightarrow \delta']$$。

Lemma 4 (Compositionality). Suppose that
$$\Delta \vdash B$$
type and
$$\Delta, X \vdash A$$
type. Let
$$\delta, \delta' : \Delta$$
and assume
$$\eta : \delta \leftrightarrow \delta'$$.
Then,

$$M \sim M' \in [B/X]A \, [\eta : \delta \leftrightarrow \delta'] \text{ iff } M \sim M' \in A \, [\eta_1 : \delta_1 \leftrightarrow \delta' _ 1],$$

where
$$\delta_1 = \delta[X \mapsto \hat{\delta}B]$$,
and
$$\delta' _ 1 = \delta'\, [X \mapsto \hat{\delta'}B]$$,
and
$$\eta_1 = \eta\, [X \mapsto \_ \sim \_ \in B \, [\eta : \delta \leftrightarrow \delta']]$$.

这是使用 induction hypothesis 的关键之一，这表示了
$$[B/X]$$
复合到 substi 上的结果。

# Parametricity

Theorem 5 若是
$$\Gamma \vdash_{\Delta} M : A$$
则
$$\Gamma \gg _{\Delta} M \in A$$。

Proof. 对 $$M$$ 进行
induction

按照 Harper 的说法应该只有两个 cases 是要注意的。

1.  当 $$M$$ 是由 rule LAM
    得到的。
2.  当 $$M$$ 是由 rule Lam
    得到的。

回忆到
$$\Gamma \gg _{\Delta} M \in A$$
需要证明对于任意的
$$\gamma \sim \gamma ' \in \Gamma \, [\eta : \delta \leftrightarrow \delta']$$，都有
$$\hat M  \sim \hat M' \in A \, [\eta : \delta \leftrightarrow \delta']$$，其中
$$\hat M = \hat \gamma (M)$$
并且
$$\hat M' = \hat \gamma ' (M)$$。

1.  当 $$M$$ 形为
    $$\Gamma \vdash _{\Delta} \Lambda (M) : \forall (X.A)$$，premise
    为
    $$\Gamma\vdash_{\Delta, X \ \mathsf{type}} M : A$$。

    需要证明的是
    $$\Lambda (\hat M) \sim \Lambda (\hat M ')\in A \, [\eta : \delta \leftrightarrow \delta']$$。根据定义，需要证明的是
    $$R : B \sim B'$$
    implies
    $$[B / t] \hat M \sim [B' / t] \hat M' \in A \, [\eta [ X \longmapsto R] : \delta[X \longmapsto B] \leftrightarrow \delta'[X \longmapsto B']]$$

    $$\eta [X \longmapsto R] : \delta [X \longmapsto B] \leftrightarrow \delta' [X \longmapsto B']$$
    也是一个 candidate assignment 所以说上面这个直接由 induction 得到。

2.  当 $$M$$ 形为
    $$\Gamma \vdash_{\Delta}\mathsf{Ap}(M) : [B / X]A$$，premises
    为
    $$\Gamma\vdash_{\Delta} M : \forall (X.A)$$
    且
    $$\Delta \vdash B$$。

    证明
    $$\mathsf{Ap}(\hat M) \sim \mathsf{Ap}(\hat M') \in [B/X]A\, [\eta : \delta \leftrightarrow \delta']$$。

    使用 Lemma 4 上面的相当于证明

    $$\mathsf{Ap}(\hat M) \sim \mathsf{Ap}(\hat M') \in A \, [\eta [X \longmapsto \_ \sim \_] : \delta [X \longmapsto \hat\delta B] \leftrightarrow \delta' [X \longmapsto \hat\delta' B]]$$

    从 premise 上得到 Induction Hypothesis，可以知道
    $$\hat M \longmapsto ^* \Lambda(N)$$
    以及
    $$\hat M' \longmapsto ^* \Lambda(N')$$。以及
    $$R : C \sim C'$$
    implies
    $$[C / t] N \sim [C' / t] N' \in A\, [\eta [X \longmapsto R] : \delta [X \longmapsto C] \leftrightarrow \delta'[X \longmapsto C']]$$。

    根据
    $$\hat M \longmapsto ^* \Lambda (N)$$
    可以知道
    $$\mathsf{Ap}(\hat M) \longmapsto^* [\hat \delta B / t] N$$
    以及
    $$\mathsf{Ap}(\hat M') \longmapsto^* [\hat \delta' B / t] N'$$。因为
    $$\_ \sim \_$$
    是 parametricity candidate，所以根据上面的
    $$R : C \sim C'$$
    implies... 能够得到

    $$[\hat\delta B / t] N \sim [\hat\delta' B / t] N' \in A \, [\eta [X \longmapsto R] : \delta [X \longmapsto \hat \delta B] \leftrightarrow \delta' [X \longmapsto \hat \delta' B ]]$$

    使用 head expansion 就能够得到想要的结果了。

其实到这里就差不多结束了。上面的当然可以衍生到 Nat 和 Co-Nat
的类型上面。但说实话 System F 的表达能力都已经足够直接定义 Nat 和 Co-Nat
了，何必要再自己多加 rules 呢。 但是 Robert Harper 没有点出的是
Parametricity 是如何称为免费定理的，也就是类型为
$$\forall X ( X \to X)$$
的 Term 只能是
$$\Lambda (\lambda (x.x))$$
以及
$$\forall X (X \to X \to X)$$
的 Term 只能是
$$\Lambda (\lambda (x. \lambda(y.x)))$$
或者是
$$\Lambda (\lambda (x . \lambda(y.y)))$$
呢。 并且对于这个 ZZC
的必要性也没有很好的解释。我觉得接下来可以看的文献应该有：

1.  Neelakantan R. Krishnaswami and Derek Dreyer. Internalizing
    Relational Parametricity in the Extensional Calculus of
    Constructions
    -   用于解释 ZZC
2.  <https://www.cs.cmu.edu/~fp/courses/15814-f21/schedule.html>
    -   Frank Pfennning 的 lecture
        notes。只不过记号都不一样......有可能得需要从头看。但是 fp
        确实是很好地介绍了 parametricity，我以前看过，但是我全部忘记了。
