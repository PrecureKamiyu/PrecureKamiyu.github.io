---
layout: post
title: K Machine
---

<https://www.cs.cmu.edu/~rwh/courses/atpl/pdfs/cont.pdf>

# Statics and Dynamics

BNF:

$$A ::= \mathrm{ans} \mid \mathrm{unit} \mid A_1 \times A_2 \mid A_1 \to A_2 \mid \mathrm{cont}(A) \mid \mathrm{comp}(A)$$

$$M ::= x \mid \mathrm{yes} \mid \mathrm{no} \mid \langle M_1, M_2 \rangle \mid M \cdot 1 \mid M \cdot 2 \mid \lambda (x.M_2) \mid \mathrm{ap}(M_1, M_2) \mid \mathrm{cont}(K) \mid \mathrm{comp}(E)$$

$$E ::= \mathrm{ret}(M) \mid \mathrm{bnd}(M; x.E) \mid \mathrm{letcc}(x.E) \mid \mathrm{throw}(M_1, M_2)$$

$$K ::= \bullet \mid K \circ x.E$$

 $$A$$ 是类型。$$M$$ 是 Term。$$E$$ 是
Computation。$$K$$ 是 stack。 然后有不同的 Judgement。

1.  $$\Gamma \vdash M : A$$ 意思就不说了
2.  $$\Gamma \vdash E ∻ A$$ 意思是 $$E$$ 是将会返回 $$A$$ 的一个 computation
3.  $$K \div A$$ 意思是 $$K$$ 是 well-formed 的 stack，接受类型为 $$A$$ 的参数

然后是 Statics

$$\frac{\Gamma \vdash E ∻ A}{\Gamma \vdash \mathtt{comp}(E) : \mathtt{comp}(A)}\quad \frac{\Gamma\vdash M :A}{\Gamma \vdash \mathtt{ret}(M) ∻ A }$$

$$\frac{\Gamma \vdash M : \mathtt{comp}(A) \quad \Gamma ,x : A \vdash E ∻ B}{\Gamma \vdash \mathtt{bnd}(M;x.E) ∻ B}$$

$$\frac{\Gamma \vdash M_1 : \mathtt{cont}(A_2)\quad \Gamma \vdash M_2 : A_2}{\Gamma \vdash \mathtt{throw}(M_1 ; M_2) ∻ B}\quad \frac{\Gamma , x: \mathtt{cont}(A) \vdash E ∻ A}{\Gamma \vdash \mathtt{letcc}(x.E) ∻ A}$$

$$\frac{}{\bullet \div \mathtt{ans}} \quad \frac{x : A \vdash E ∻ B\quad K \div B}{K \circ x.E \div B}(\mathrm{FRAME}) \quad \frac{K \div A}{\Gamma \vdash \mathtt{cont}(K) : \mathtt{cont}(A)}$$

并且加上前面的那些玩意，包括了 binary sum，nullary sum 以及 product
这些东西。 这里可以看 binary sum 的 statics。

$$\frac{\Gamma \vdash M : A}{ \Gamma \vdash 1 \cdot M : A + B} \quad \frac{\Gamma \vdash M : B}{ \Gamma \vdash 2 \cdot M : A + B}\quad
\frac{\Gamma\vdash M : A + B, \Gamma , x_1 : A \vdash M_1 : C , \Gamma, x_2 : B \vdash M_2 : C}{\mathsf{case}\ M \ \{ x_1 . M_1 \mid x_2. M_2 \}}$$

$$\bullet \vdash A : \mathsf{void} \quad (\mathrm{never}) \quad \frac{\Gamma \vdash M : \mathsf{void}}{\Gamma \vdash \mathtt{absurd}(M): \mathsf{void}}$$

Dynamics 就先不说了。

然后是 K Machine 的 Dynamics。需要注意的是 $$\mathtt{cont}(K)$$ 和
$$\mathtt{comp}(E)$$ 实际上是值。这里可以说 stack 和 computation
都是一等公民。

$$\frac{}{\mathrm{cont}(K) \ \mathsf{val}} \quad \frac{}{\mathrm{comp}(E) \ \mathsf{val}}$$

实际上在 PFPL 28 章是讲了这个 continuation 的。只不过还是 Plotkin 的
PCF。有一些不需要的语法噪音。

文中列出了部分的 dynamics

$$\frac{M \Downarrow V}{K \rhd \mathtt{ret}(M)\longmapsto K \lhd V}(\mathrm{RET})\quad \frac{M \Downarrow \mathtt{comp}(E)}{K \rhd \mathtt{bnd}(M; x.E') \longmapsto K \circ x.E' \rhd E}(\mathrm{BND})$$

$$\frac{M_{1}\Downarrow \mathtt{cont}(K_{1})}{K \rhd \mathtt{throw}(M_{1}; M_2) \longmapsto K_{1}\rhd \mathtt{ret}(M_2)}\quad \frac{}{K\rhd \mathtt{letcc}(x.E)\longmapsto K \rhd [\mathtt{cont}(K)/x]E}$$

$$\frac{}{\bullet \rhd E \ \mathsf{initial}}\quad \frac{V \ \mathsf{val}}{\bullet \lhd V \ \mathsf{final}} \quad \frac{V \ \mathsf{val}}{K \circ x .E \lhd V \longmapsto K \rhd [V /x] E}$$

如何解读呢？我们看 $$K$$ 的变化：

-   BND: 先看 $$\mathtt{bnd}(M; x.E')$$，其中 $$x.E'$$ 是有一个 $$x$$ 出现的
    computation。bind 就是说，程序先回对 $$M$$ 进行 evaluation，然后
    evaluation 的结果应该会传到 $$E'$$ 里面，但目前是聚焦于 $$M$$，所以 $$E'$$
    得入栈。
-   THROW: throw 将会中断控制，将 $$M_1$$ 替换为当前的 stack。
-   POP: 当"当前的" computation 执行完了，得到 $$V$$
    之后，将会出栈，栈里面的一个元素是有一个 $$x$$ 自由出现的
    $$E$$，出栈之后就是要将这个变量替换为
    $$V$$，然后继续执行。如果栈为空的话，就是 FINAL。

仅仅 $$\mathtt{bnd}$$ 会让 $$K$$
变大，其实某种意义上你能够将其理解为"函数"调用，一个"函数"是 $$x.E'$$，$$M$$
是传入给这个"函数"的参数。先要 evaluate 参数 $$M$$
然后才能将这个参数传递给 $$x.E'$$，在 $$M$$ 的执行里面，也可能有
$$\mathtt{bnd}$$，所以用栈是非常合理的。

仅仅从这个层面来看的话，岂不是和 $$\lambda$$ 演算没什么区别？这里的
$$\mathtt{throw}$$ 和 $$\mathtt{letcc}$$ （也就是
callcc）似乎才是重要的，因为它们能够直接对控制流（也就是 $$K \rhd E$$
之中的 $$K$$）进行操作。

# Termination

$$\begin{aligned}
\mathsf{HT}_{\mathtt{ans}}(M) &\text{ iff } M \Downarrow \mathtt{yes}, \text{ or } M \Downarrow \mathtt{no} \\
\mathsf{HT}_{\mathtt{unit}}(M) &\text{ iff } M \Downarrow \langle \rangle \\
\mathsf{HT}_{A_1 \times A_2}(M) &\text{ iff } M \Downarrow \langle M_1, M_2 \rangle \text{ with } \mathsf{HT}_{A_1}(M_1) \text{ and } \mathsf{HT}_{A_2}(M_2) \\
\mathsf{HT}_{A_1 \to A_2}(M) &\text{ iff } M \Downarrow \lambda(x.M_2) \text{ and if } \mathsf{HT}_{A_1}(M_1) \text{ then } \mathsf{HT}_{A_2}([M_1/x]M_2) \\
\mathsf{HT}_{\mathtt{cont}(A)}(M) &\text{ iff } M \Downarrow \mathtt{cont}(K) \text{ and } \overline{\mathsf{HT}}_A(K) \\
\mathsf{HT}_{\mathtt{comp}(A)}(M) &\text{ iff } M \Downarrow \mathtt{comp}(E) \text{ and } \widetilde{\mathsf{HT}}_A(E) \\
\widetilde{\mathsf{HT}}_A(E) &\text{ iff } \overline{\mathsf{HT}}_A(K) \text{ implies } K \triangleright E \Downarrow \\
\overline{\mathsf{HT}}_A(K) &\text{ iff } \mathsf{HT}_A(M) \text{ implies } K \triangleleft M \Downarrow\end{aligned}$$

我们多了两种 HT 分别是对于 computation 和 stack 的。 Main Theorem
的描述现在更麻烦了。对于 Term 的 $$\mathsf{HT}$$ 是 $$\Gamma \gg M \in A$$
和之前一样。但是对于后面这两个在这里，使用 $$\widetilde \in$$ 和
$$\overline \in$$ 这两种符号。记
$$\Gamma \gg E \mathbin{\widetilde \in} A$$ 为
$$\mathsf{HT}_{\Gamma}(\gamma)$$ implies
$$\widetilde {\mathsf{HT}}_{A}(E)$$；记 $$K \mathbin{\overline \in} A$$ 为
$$\overline{\mathsf{HT}}_{A}(K)$$ ，仅仅是重写。

只不过上面的 $$\widetilde{\mathsf{HT}}_{A}(E)$$ 应该写为
$$\widetilde{\mathsf{HT}}_{A}(\hat \gamma (E))$$ 才对。

Lemma 1 $$\mathsf{HT}_{A}(M)$$ 并且 $$M' \longmapsto M$$ 那么
$$\mathsf{HT}_{A}(M')$$。

Lemma 2 $$\mathsf{HT}_{A}(M)$$ 则 $$M\Downarrow $$. 不知道为什么 Bob
没有写出 $$M \Downarrow $$ 的定义。指的是 $$M$$ 可以 Evaluation 到某个值吧。

Theorem 3 对于 Well Typed 的 stack 和 expression 和 computation 有

1.  $$\Gamma \vdash M  :A$$ 则 $$\Gamma \gg M \in A$$.
2.  $$\Gamma \vdash E ∻ A$$ 则 $$\Gamma \gg E \mathbin{\widetilde{\in}} A$$.
3.  $$K \div A$$ 则 $$K \mathbin{\overline{\in}} A$$.

使用的是 structural induction 在 $$M$$ 上面。

设是 App rule。也即形如 $$\Gamma \vdash \mathsf{ap}(M ; M_2) : A_1$$
premise 为 $$\Gamma \vdash M_2 : A_2$$ 以及
$$\Gamma \vdash M : A_2 \to A_1$$。 实际上我们只需要 induction 就完了。
简单来说我们需要证明的是 $$\mathsf{HT}(\mathsf{ap}(\hat M  ; \hat M_2))$$
的话。在 premise 上的 induction 得到的 $$\mathsf{HT}(\hat M_{2})$$ 以及
$$\mathsf{HT}_{A_2 \to A_1}(\hat M)$$ 就足够了。

设是 Ret。 $$\Gamma \vdash \mathtt{ret}(M) ∻ A $$ premise 是
$$\Gamma \vdash M : A$$。有 $$\mathsf{HT}_{A}(\hat M)$$ ，那么
$$\hat M \Downarrow V$$。 如果要证明
$$\widetilde{\mathsf{HT}}_A(\mathtt{ret}(\hat M))$$ 的话。给定 $$K$$ 以及
$$\overline{\mathsf{HT}}(K)$$，根据定义，将 $$\mathsf{HT}(V)$$ apply
到上面，得到 $$K \lhd V\Downarrow$$，但是我们有
$$K \rhd \hat M \longmapsto K \lhd V$$，所以就能够得到
$$K\rhd \hat M\Downarrow$$。

$$\star$$ 设是 Bnd。 $$\Gamma \vdash \mathtt{bnd}(M ; x.E') ∻ B$$ premise 是
$$\Gamma \vdash M : \mathtt{comp}(A)$$ 以及 $$\Gamma, x : A\vdash E' ∻ B$$。
需要证明的是给定 $$\overline{\mathsf{HT}}(K)$$ 的话，就有
$$K \rhd \mathtt{bnd}(\hat M ; x.\hat E') \Downarrow$$

根据 premise

1.  $$\mathsf{HT}(\hat M)$$ 可以知道 $$\hat M \Downarrow \mathtt{comp}(E)$$
    以及 $$\widetilde{\mathsf{HT}}_{A}(E)$$
2.  $$\hat E'$$ 的 $$\widetilde{\mathsf{HT}}$$

根据 1 考虑
$$K \rhd \mathtt{bnd}(\hat M ; x .\hat E ')\longmapsto K \circ x . \hat E ' \rhd E$$。其中
$$E$$ 是 $$\hat M$$ 变为的。 如果 $$K\circ x. \hat E'$$ 有 $$\mathsf{HT}$$
的话，则能够根据 $$E$$ 的 $$\mathsf{HT}$$ 得到 RHS 的 terminating。

接下来证明 $$\overline{ \mathsf{HT}}(K \circ x. \hat E')$$ 也即，给定
$$\mathsf{HT}(N)$$ 证明 $$K \circ x. \hat E' \lhd N$$。

如果有一个 $$N$$ 他有 $$\mathsf{HT}_{A}(N)$$，知道
$$\gamma [x \longmapsto N]$$ 是性质好的 substi 根据 2 知道
$$[N / x]\hat E'$$ 就有 $$\mathsf{HT}$$ 的。

因为我们知道
$$K \circ x. \hat E ' \lhd N\longmapsto K \rhd [N / x] \hat E'$$。后者的
HT 可以得到 $$K \rhd [N /x]\hat E' \Downarrow$$ （这是要用 $$K$$ 的 HT）
于是得证。

------------------------------------------------------------------------

设是 $$\mathtt{letcc}$$。 $$\Gamma \vdash \mathtt{letcc}(x.E) ∻ A$$。Premise
是 $$\Gamma , x : \mathtt{cont}(A) \vdash E ∻ A$$。

要证明的是 $$\mathtt{letcc}(x.\hat E)$$ 的 tilde HT。 也即给定了 $$K$$ 的
overline HT 证明 $$K\rhd \mathtt{letcc}(x.\hat E)\Downarrow$$。

$$K\rhd \mathtt{letcc}(x.\hat E)\longmapsto K \rhd [\mathtt{cont}(K) /x] \hat E$$

在 premise 上得到 $$[\mathtt{cont}(K)/x]\hat E$$ 的 tilder HT。
直接就能够根据 $$K$$ 的 overline HT 得到
$$K \rhd [\mathtt{cont}(K)/x]\hat E\Downarrow$$。

---

设是 $$\mathtt{throw}$$。
$$\Gamma \vdash \mathtt{throw}(M_1 ; M_2) ∻ B$$。Premise 是
$$\Gamma \vdash M_1 : \mathtt{cont}(A)$$ 以及 $$\Gamma\vdash M_2 : A$$。

要证明的是 $$\mathtt{throw}(\hat M_1 ; \hat M_2)$$ 的 tilde HT。

给定了 $$K$$ 的 overline HT 证明
$$K \rhd \mathtt{throw}(\hat M_1 ; \hat M_2)$$ 的 termination。

在 premise 上 induction

1.  $$\hat M_1 \Downarrow \mathtt{cont}(K)$$ 以及 $$K$$ 的 overline HT
2.  $$\hat M_2$$ 的 HT

因为
$$K \rhd \mathtt{throw}(\hat M_1 ; \hat M_2)\longmapsto K' \rhd \mathtt{ret}(\hat M_2)$$
因为 $$\hat M_2$$ 的 HT，根据 Lemma 1 有
$$\hat M_2 \Downarrow V$$。所以说根据 $$\mathtt{ret}$$ 的 dynamics，有
$$K' \lhd V$$。又因为 $$K'$$ 的 overline HT。根据定义就有
$$K' \lhd V \Downarrow$$。

---

Harper 就给出了这些。

Corollary 4 $$E ∻ \mathtt{ans}$$ 那么 $$\bullet \rhd E \Downarrow$$。

空栈有 overline HT。根据 $$E$$ 的 tilde HT，将空栈 overline HT Apply
上去。 于是就有 $$\bullet \rhd E \Downarrow $$。

像是在用自然语言写 Agda 一样！今天就到这里！
