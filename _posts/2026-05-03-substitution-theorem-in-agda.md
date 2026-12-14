---
layout: post
agda_code_font: true
title: "Substitution Theorem in Agda with Explicit Substitution"
author: "摩砂学"
author_url: "https://www.zhihu.com/people/he-jie-ming-7"
source_url: "https://zhuanlan.zhihu.com/p/2033958366838531907"
date: 2026-05-03 13:51:00 +0800
edited: "2026-05-03 13:51"
---

[知乎原文]({{ page.source_url }}) · [PLFA 讲义](https://jsiek.github.io/PLFA-Spring-2026/lecture-notes-Substitution.lagda.html) · [讲义源码](https://jsiek.github.io/PLFA-Spring-2026/lecture-notes-Substitution.lagda.md)

文章作者指出如 PLFA 里定义的 De Bruijn Index 进行替换相关的证明将会很繁琐并且冗长。于是采用了 Abadi 的 σ-calculus，定义 Explicit Substitution。作者使用了 Agda 的 Rewrite `{-# REWRITE <theorem> #-}`，使得证明看起来很简洁，但可读性奇低。但总之这里是文章的机翻。人家写的不错但是依然比较难懂。最重要的定理属于是 `sub-sub`，此后就能够 reason 替换的复合等等。可以说是很有启发。

上面的讲义链接之中将 `.html` 替换为 `.md` 可以直接获取 `lagda.md` 的文件，需要在本地运行的可以采用。其次文章最后有两个习题，就是阐述一下几个关键步骤是如何得到的，我自己看了一两个小时，能解释 `(exts σ) ⨟ ren (ext ρ) ≡ exts (σ ⨟ ren ρ)`（第一题）了，但是第二题就算了，搞不定，有需求的可以通过习题来熟悉这里的符号。看了这个文章似乎才会知道 PLFA 里的那个 double-substitution 到底是什么程度的难度。

```text
{-# OPTIONS --rewriting #-}
module lecture-notes-Substitution where
```

## 导入 (Imports)

```text
open import Data.Nat using (ℕ; zero; suc)
open import Data.Product using (_×_; proj₁; proj₂; Σ; Σ-syntax)
                         renaming (_,_ to ⟨_,_⟩)
open import Data.Sum using (_⊎_; inj₁; inj₂)
open import Relation.Binary.PropositionalEquality
  using (_≡_; _≢_; refl; sym; cong; cong₂) renaming (subst to change)
open Relation.Binary.PropositionalEquality.≡-Reasoning

-- 为了进行重写 (rewriting)，需要以下两个导入
open import Agda.Builtin.Equality
open import Agda.Builtin.Equality.Rewrite

postulate
  extensionality : ∀ {A B : Set} {f g : A → B}
    → (∀ (x : A) → f x ≡ g x)
      -----------------------
    → f ≡ g
```

## 替换定理 (Substitution theorems)

用于证明汇合性 (confluence)。

```text
substitution : ∀{Γ}{A}{B}{C}
   (M : Γ , B , C ⊢ A) (N : Γ , B ⊢ C) (L : Γ ⊢ B)
  → M [ N ] [ L ] ≡ M 〔 L 〕 [ N [ L ] ]
substitution {Γ}{A}{B}{C} M N L = refl
```

对于 System F 的类型保持 (type preservation) 证明，以及逻辑关系 (logical relations) 证明是必需的。

```text
exts-sub-cons : ∀{Γ}{Δ}{A}{B} (σ : Γ →ˢ Δ) (N : Γ , A ⊢ B) (V : Δ ⊢ A)
  → (subst (exts σ) N) [ V ] ≡ subst (V • σ) N
exts-sub-cons {Γ} σ N V = refl
```

这些定理的证明具有技术性且可能很长。这里我们使用了 Abadi 等人的 σ-演算 (Explicit Substitutions, JFP 1991) 以及 Agda 的重写 (rewriting) 选项，使证明变得更加简洁。

可以将替换 σ 看作是项 (terms) 的流 (stream)。

σ-演算包含以下针对替换的操作。

```text
id           流:  ` 0, ` 1, ` 2, ` 3, ...
↑            流:  ` 1, ` 2, ` 3, ` 4, ...
(M • σ)      将一个项 M 连接 (Cons) 到流 σ 的前端
σ ⨟ τ        流:  subst τ (σ 0), subst τ (σ 1), subst τ (σ 2), ...
```

σ-演算包含以下等式。

```text
(sub-head)             (M • σ) Z ≡ M           (car (cons M σ)) = M
(sub-tail)           ↑ ⨟ (M • σ) ≡ σ           (cdr (cons M σ)) = σ
(sub-η)          (σ Z) • (↑ ⨟ σ) ≡ σ           (cons (car p) (cdr p)) = p
(Z-shift)              (` Z) • ↑ ≡ id
(sub-id)             subst id M  ≡ M
(sub-sub)   subst τ (subst σ M)  ≡ subst (σ ⨟ τ) M
(sub-id-left)             id ⨟ σ ≡ σ
(sub-id-right)            σ ⨟ id ≡ σ
(sub-assoc)          (σ ⨟ τ) ⨟ θ ≡ σ ⨟ (τ ⨟ θ)
(sub-dist)           (M • σ) ⨟ τ ≡ (subst τ M) • (σ ⨟ τ)
```

## 类型、上下文与变量 (Types, contexts, and variables)

```text
infixr 7 _⇒_
data Type : Set where
  _⇒_ : Type → Type → Type
  `ℕ : Type

infixl 5 _,_
data Context : Set where
  ∅   : Context
  _,_ : Context → Type → Context

infix  4 _∋_
data _∋_ : Context → Type → Set where

  Z : ∀ {Γ A}
      ---------
    → Γ , A ∋ A

  S_ : ∀ {Γ A B}
    → Γ ∋ A
      ---------
    → Γ , B ∋ A
```

## 重命名 (Renamings)

重命名将变量从一个上下文映射到另一个上下文。或者，可以将重命名看作是变量的流 (stream of variables)。

```text
infixr 7 _→ʳ_
_→ʳ_ : Context → Context → Set
Γ →ʳ Δ = (∀ {A} → Γ ∋ A → Δ ∋ A)
```

以下操作将一个变量添加到流的前端，类似于 `cons`。

```text
infixr 6 _•ʳ_
_•ʳ_ : ∀{Γ Δ A} → (Δ ∋ A) → (Γ →ʳ Δ) → ((Γ , A) →ʳ Δ)
(x •ʳ ρ) Z = x
(x •ʳ ρ) (S y) = ρ y
```

下一个操作将流中的每个变量进行移位 (shift)。

```text
⇑ʳ : ∀{Γ Δ A} → (Γ →ʳ Δ) → (Γ →ʳ (Δ , A))
⇑ʳ ρ x = S (ρ x)
```

`ext` 操作将重命名 `ρ` 移过一个绑定器（如 λ）。

```text
ext : ∀{Γ}{Δ}{A} → (Γ →ʳ Δ) → ((Γ , A) →ʳ (Δ , A))
ext ρ = Z •ʳ ⇑ʳ ρ
```

上述 `ext` 的定义与 PLFA 中的定义是等价的。

```text
old-ext : ∀ {Γ Δ}{A}
  → (Γ →ʳ Δ)
  → (Γ , A) →ʳ (Δ , A)
old-ext ρ Z      =  Z
old-ext ρ (S x)  =  S (ρ x)

ext-equiv : ∀ {Γ Δ}{A}{B}(ρ : Γ →ʳ Δ) (x : Γ , A ∋ B)
  → ext ρ x ≡ old-ext ρ x
ext-equiv ρ Z = refl
ext-equiv ρ (S x) = refl
```

恒等重命名 (The identity renaming)。

```text
idʳ : ∀{Γ} → Γ →ʳ Γ
idʳ x = x
```

以下引理用于证明：应用恒等替换的结果就是其自身 (恒等)。该引理说明，将 `ext` 应用于恒等重命名得到的依然是恒等重命名。定理声明将 `ext idʳ` 展开为了 `(Z •ʳ ⇑ʳ idʳ)`，以便 Agda 允许将此定理作为自动重写规则。

```text
Z-shiftʳ : ∀{Γ}{A}{B} → (Z •ʳ ⇑ʳ idʳ) ≡ idʳ{Γ , A}{B}
Z-shiftʳ {Γ}{A}{B} = extensionality G
  where G : (x : Γ , A ∋ B) → (Z •ʳ ⇑ʳ idʳ) x ≡ idʳ x
        G Z = refl
        G (S x) = refl
{-# REWRITE Z-shiftʳ #-}
```

## 项 (Terms) (与 DeBruijn 章节相同)

```text
infix  4 _⊢_
data _⊢_ : Context → Type → Set where

  `_ : ∀ {Γ A}
    → Γ ∋ A
      -----
    → Γ ⊢ A

  ƛ_  : ∀ {Γ A B}
    → Γ , A ⊢ B
      ---------
    → Γ ⊢ A ⇒ B

  _·_ : ∀ {Γ A B}
    → Γ ⊢ A ⇒ B
    → Γ ⊢ A
      ---------
    → Γ ⊢ B

  `zero : ∀ {Γ}
      ---------
    → Γ ⊢ `ℕ
```

## 将重命名应用于项 (Applying a renaming to a term) (与 DeBruijn 章节相同)

```text
rename : ∀ {Γ Δ A}
  → (∀ {A} → Γ ∋ A → Δ ∋ A)
  → Γ ⊢ A
    ------------------
  → Δ ⊢ A
rename ρ (` x)          =  ` (ρ x)
rename ρ (ƛ N)          =  ƛ (rename (ext ρ) N)
rename ρ (L · M)        =  (rename ρ L) · (rename ρ M)
rename ρ (`zero)        =  `zero
```

## 替换 (Substitutions)

替换将变量从一个上下文映射到另一个上下文中的项。或者，可以将替换看作是项的流 (stream of terms)。

```text
infixr 7 _→ˢ_
_→ˢ_ : Context → Context → Set
Γ →ˢ Δ = (∀ {A} → Γ ∋ A → Δ ⊢ A)
```

以下操作将一个项添加到流的前端，类似于 `cons`。

```text
infixr 6 _•_
_•_ : ∀{Γ Δ A} → (Δ ⊢ A) → (Γ →ˢ Δ) → ((Γ , A) →ˢ Δ)
(M • σ) Z = M
(M • σ) (S y) = σ y
```

恒等替换 (The identity substitution)。

```text
id : ∀{Γ} → Γ →ˢ Γ
id x = ` x
```

`↑` 替换表示流 1, 2, 3, …

```text
↑ : ∀{Γ A} → Γ →ˢ (Γ , A)
↑ x = ` (S x)
```

下一个操作将流中的每个项进行移位。该运算符不是 σ-演算的一部分，但使用它有助于引导 (boot-strapping) σ-演算等式的证明。

```text
⇑ : ∀{Γ Δ A} → (Γ →ˢ Δ) → (Γ →ˢ (Δ , A))
⇑ σ x = rename S_ (σ x)
```

`exts` 操作将替换 `σ` 移过一个绑定器（如 λ）。

```text
exts : ∀{Γ}{Δ}{A} → (Γ →ˢ Δ) → ((Γ , A) →ˢ (Δ , A))
exts σ = (` Z) • ⇑ σ
```

`subst` 函数将替换应用于一个项。

```text
subst : ∀ {Γ Δ A} (σ : Γ →ˢ Δ) → (Γ ⊢ A) → (Δ ⊢ A)
subst σ (` k)          =  σ k
subst σ (ƛ N)          =  ƛ (subst (exts σ) N)
subst σ (L · M)        =  (subst σ L) · (subst σ M)
subst σ (`zero)        =  `zero
```

下一个运算符是替换的顺序执行（即组合 / composition）。我们将其声明为抽象操作 (abstract)，这是为了绕过 Agda 对允许作为重写规则的限制而采用的变通方法。

```text
abstract
  infixr 5 _⨟_
  _⨟_ : ∀{Γ₁ Γ₂ Γ₃ : Context} → (Γ₁ →ˢ Γ₂) → (Γ₂ →ˢ Γ₃) → (Γ₁ →ˢ Γ₃)
  (σ₁ ⨟ σ₂) = λ x → subst σ₂ (σ₁ x)

  seqˢ-def : ∀{Γ₁ Γ₂ Γ₃ A} (σ₁ : Γ₁ →ˢ Γ₂) → (σ₂ : Γ₂ →ˢ Γ₃) (x : Γ₁ ∋ A)
    → (σ₁ ⨟ σ₂) x ≡ subst σ₂ (σ₁ x)
  seqˢ-def σ₁ σ₂ x = refl
{-# REWRITE seqˢ-def #-}
```

我们定义了在另一个项中，用单个项替换索引值为零的变量的操作。

```text
_[_] : ∀{Γ}{A}{B} → (Γ , B ⊢ A) → (Γ ⊢ B) → (Γ ⊢ A)
N [ M ] =  subst (M • id) N
```

我们还定义了在另一个项中，用单个项替换索引值为一的变量的操作。

```text
_〔_〕 : ∀{Γ}{A}{B}{C} → (Γ , B , C ⊢ A) → (Γ ⊢ B) → (Γ , C ⊢ A)
N 〔 M 〕 = subst (exts (M • id)) N
```

我们可以按照如下方式将重命名转换为替换。

```text
ren : ∀{Γ}{Δ} → (Γ →ʳ Δ) → (Γ →ˢ Δ)
ren ρ x = ` ρ x
```

## 证明 σ-演算等式 (Proving the σ-calculus equations)

我仔细选择了证明这些等式的顺序，以便我们可以对前面的等式使用 `REWRITE`（重写规则），从而在后续的证明中实现等式推理的自动化。

等式 (sub-head) 直接由 `•` 的定义得出。我们不需要将 (sub-head) 注册为 `REWRITE`，因为它已经是自动的了。如果您正在为自己的语言遵循这个模式，可以随意跳过像这种仅凭 `refl` 就能证明的定理。

```text
sub-head : ∀{Γ Δ}{A} (M : Δ ⊢ A) (σ : Γ →ˢ Δ)
  → (M • σ) Z ≡ M
sub-head M σ = refl
```

同样地，`sub-tail` 也可以通过运算符 `⨟`、`↑` 和 `•` 的定义直接得出。该证明的简短版本就是直接写 `refl`。出于教学目的，我还写出了所有的详细步骤。

```text
sub-tail : ∀{Γ Δ}{A B} (M : Δ ⊢ A) (σ : Γ →ˢ Δ)
  → (↑ ⨟ (M • σ)) ≡ σ{B}
sub-tail M σ =
  -- 简短版本: refl
  -- 详细版本:
  begin
    (↑ ⨟ (M • σ))                   ≡⟨⟩
    (λ x → subst (M • σ) (↑ x))     ≡⟨⟩
    (λ x → subst (M • σ) (` (S x))) ≡⟨⟩
    (λ x → (M • σ) (S x))           ≡⟨⟩
    (λ x → σ x)                     ≡⟨⟩
    σ
  ∎
```

为了证明 `sub-η`，我们对零和非零的情况进行分类讨论，同样使用了运算符 `⨟`、`↑` 和 `•` 的定义。

```text
sub-η : ∀{Γ}{Δ}{A}{B} (σ : (Γ , A) →ˢ Δ)
  → (σ Z) • (↑ ⨟ σ) ≡ σ{B}
sub-η{Γ}{Δ}{A}{B} σ = extensionality G
  where G : (x : Γ , A ∋ B) → (σ Z • (↑ ⨟ σ)) x ≡ σ x
        G Z = refl
        G (S x) = refl
```

我们从 `sub-dist` 开始。证明过程对零和非零的情况进行了分类讨论。

```text
sub-dist : ∀{Γ}{Δ}{Ψ}{A}{B} (M : Δ ⊢ A) (σ : Γ →ˢ Δ)  (τ : Δ →ˢ Ψ)
   → ((M • σ) ⨟ τ){B} ≡ (subst τ M) • (σ ⨟ τ)
sub-dist{Γ}{Δ}{Ψ}{A}{B} M σ τ = extensionality Goal
  where Goal : (x : Γ , A ∋ B) → ((M • σ) ⨟ τ){B} x ≡ ((subst τ M) • (σ ⨟ τ)) x
        Goal Z = refl
        Goal (S x′) = refl
{-# REWRITE sub-dist #-}
```

我们打算证明的下一个等式是 `sub-sub`。但是这个证明需要一大堆引理。第一个引理交换了 `exts` 和 `ren`。我们必须将 `exts` 和 `ext` 都展开，Agda 才会接受它作为重写规则。

```text
exts-ren : ∀{Γ}{Δ}{A}{B} (ρ : Γ →ʳ Δ)
  → ((` Z) • ⇑ (ren ρ)){B} ≡ ren (Z •ʳ ⇑ʳ ρ)  -- exts (ren ρ) ≡ ren (ext ρ)
exts-ren{Γ}{Δ}{A}{B} ρ = extensionality Goal
  where
  Goal : (x : Γ , A ∋ B) → ((` Z) • ⇑ (ren ρ)){B} x ≡ ren (Z •ʳ ⇑ʳ ρ) x
  Goal Z = refl
  Goal (S x) = refl
{-# REWRITE exts-ren #-}
```

(Z-shift) 等式使用 `exts-ren` 和 `Z-shiftʳ` 自动完成证明。

```text
Z-shift : ∀{Γ}{A}{B} → (` Z • ↑) ≡ id{Γ , A}{B}
Z-shift {Γ}{A}{B} =
  -- 简短版本: refl
  -- 易读版本:
  begin
    (` Z • ↑)             ≡⟨⟩
    (` Z • ⇑ (ren idʳ))   ≡⟨⟩ -- exts-ren
    ren ((Z •ʳ ⇑ʳ idʳ))   ≡⟨⟩ -- Z-shiftʳ
    ren idʳ               ≡⟨⟩
    id
  ∎
```

应用恒等替换的结果是恒等的。这个证明也使用了 `exts-ren` 和 `Z-shiftʳ`。

```text
sub-id : ∀ {Γ}{A} (M : Γ ⊢ A)
  → subst id M ≡ M
sub-id (` x) = refl
sub-id {Γ}{A ⇒ B} (ƛ N) =
  -- 简短版本: cong ƛ_ (sub-id N)
  -- 易读版本
  let IH : subst id N ≡ N
      IH = sub-id N in
  begin
    subst id (ƛ N)                   ≡⟨⟩ -- subst 定义
    ƛ subst (exts id) N              ≡⟨⟩ -- exts 定义
    ƛ subst ((` Z) • ⇑ id) N         ≡⟨⟩
    ƛ subst ((` Z) • ⇑ (ren idʳ)) N  ≡⟨⟩ -- exts-ren
    ƛ subst (ren (Z •ʳ ⇑ʳ idʳ)) N    ≡⟨⟩ -- Z-shiftʳ
    ƛ subst (ren idʳ) N              ≡⟨⟩
    ƛ subst id N                     ≡⟨ cong ƛ_ IH ⟩
    ƛ N
  ∎
sub-id (L · M) = cong₂ _·_ (sub-id L) (sub-id M)
sub-id `zero = refl
{-# REWRITE sub-id #-}

sub-id-left : ∀{Γ Δ}{A} → (σ : Γ →ˢ Δ)
  → id ⨟ σ ≡ σ{A}
sub-id-left σ = refl

sub-id-right : ∀{Γ Δ}{A} → (σ : Γ →ˢ Δ)
  → σ ⨟ id ≡ σ{A}
sub-id-right σ = refl
```

应用重命名与将重命名转换为替换后再应用该替换是一样的。这也使用 `exts-ren` 引理来证明。

```text
rename-subst-ren : ∀{Γ}{Δ}{A} (ρ : Γ →ʳ Δ)(M : Γ ⊢ A)
   → rename ρ M ≡ subst (ren ρ) M
rename-subst-ren ρ (` x) = refl
rename-subst-ren ρ (ƛ N) =
  -- 简短版本: cong ƛ_ (rename-subst-ren (ext ρ) N)
  -- 易读版本:
  begin
    rename ρ (ƛ N)                   ≡⟨⟩ -- rename 定义
    ƛ (rename (ext ρ) N)             ≡⟨ cong ƛ_ IH ⟩
    ƛ (subst (ren (ext ρ)) N)        ≡⟨⟩ -- exts-ren
    ƛ (subst (exts (ren ρ)) N)       ≡⟨⟩ -- subst 定义
    subst (ren ρ) (ƛ N)
  ∎
  where IH : rename (ext ρ) N ≡ subst (ren (ext ρ)) N
        IH = (rename-subst-ren (ext ρ) N)
rename-subst-ren ρ (L · M) = cong₂ _·_ (rename-subst-ren ρ L) (rename-subst-ren ρ M)
rename-subst-ren ρ `zero = refl
{-# REWRITE rename-subst-ren #-}
```

我们用来引导 (boot-strap) 证明的额外运算符 `⇑ σ` 等同于 `σ ⨟ ↑`。

```text
⇑-↑-seq : ∀ {Γ}{Δ}{A}{B} (σ : Γ →ˢ Δ)
  → (⇑{A = A} σ) ≡ (σ ⨟ ↑){B}
⇑-↑-seq{Γ}{Δ}{A}{B} σ =
  -- 简短版本: refl
  -- 易读版本:
  begin
    ⇑ σ                           ≡⟨⟩ -- ⇑ 定义
    (λ x → rename S_ (σ x))       ≡⟨⟩ -- rename-subst-ren
    (λ x → subst (ren S_) (σ x))  ≡⟨⟩ -- ⨟ 定义
    (σ ⨟ ↑)
  ∎
```

下一个引理说明 `exts` 对于重命名及其后续替换的顺序执行具有分配律。

```text
ext-ren-sub : ∀{Γ}{Δ}{Ψ}{A}{B} (ρ : Γ →ʳ Δ) (τ : Δ →ˢ Ψ)
  → exts (ren ρ) ⨟ exts τ ≡ exts (ren ρ ⨟ τ) {A}
ext-ren-sub{Γ}{Δ}{Ψ}{A}{B} ρ τ = extensionality G
  where G : ∀ (x : Γ , B ∋ A) → (exts (ren ρ) ⨟ exts τ) x ≡ exts (ren ρ ⨟ τ) x
        G Z = refl
        G (S x) = refl
{-# REWRITE ext-ren-sub #-}
```

先应用重命名，然后再应用替换，等同于应用它们的组合。证明依赖于 `ext-ren-sub` 和 `exts-ren`。

```text
ren-sub : ∀{Γ}{Δ}{Ψ}{A} (ρ : Γ →ʳ Δ) (τ : Δ →ˢ Ψ) (M : Γ ⊢ A)
  → subst τ (subst (ren ρ) M) ≡ subst (ren ρ ⨟ τ) M
ren-sub ρ τ (` x) = refl
ren-sub ρ τ (ƛ N) =
  -- 简短版本: cong ƛ_ (ren-sub (ext ρ) (exts τ) N)
  -- 易读版本:
  begin
    subst τ (subst (ren ρ) (ƛ N))             ≡⟨⟩ -- subst 定义
    ƛ subst (exts τ) (subst (exts (ren ρ)) N) ≡⟨⟩ -- exts-ren
    ƛ subst (exts τ) (subst (ren (ext ρ)) N)  ≡⟨ cong ƛ_ IH ⟩
    ƛ subst (ren (ext ρ) ⨟ exts τ) N          ≡⟨⟩ -- exts-ren
    ƛ subst (exts (ren ρ) ⨟ exts τ) N         ≡⟨⟩ -- ext-ren-sub
    ƛ subst (exts (ren ρ ⨟ τ)) N              ≡⟨⟩
    subst (ren ρ ⨟ τ) (ƛ N)
  ∎
  where IH : subst (exts τ) (subst (ren (ext ρ)) N) ≡ subst (ren (ext ρ) ⨟ (exts τ)) N
        IH = (ren-sub (ext ρ) (exts τ) N)
ren-sub ρ τ (L · M) = cong₂ _·_ (ren-sub ρ τ L) (ren-sub ρ τ M)
ren-sub ρ τ `zero = refl
{-# REWRITE ren-sub #-}
```

反过来的方向也是成立的，也就是说，先应用替换，然后再应用重命名，等同于应用它们的组合。该证明较难的部分依赖于 `rename-subst-ren`、`ren-sub` 和 `exts-ren`。

```text
sub-ren : ∀{Γ}{Δ}{Ψ}{A} (σ : Γ →ˢ Δ) (ρ : Δ →ʳ Ψ) (M : Γ ⊢ A)
  → subst (ren ρ) (subst σ M) ≡ subst (σ ⨟ ren ρ) M
sub-ren σ ρ (` x) = refl
sub-ren{A = A} σ ρ (ƛ N) =
  -- 简短版本: cong ƛ_ (sub-ren (exts σ) (ext ρ) N)
  -- 易读版本:
  let IH : subst (ren (ext ρ)) (subst (exts σ) N) ≡ subst ((exts σ) ⨟ ren (ext ρ)) N
      IH = (sub-ren (exts σ) (ext ρ) N) in
  begin
    subst (ren ρ) (subst σ (ƛ N))                   ≡⟨⟩ -- subst 定义
    ƛ subst (exts (ren ρ)) (subst (exts σ) N)       ≡⟨ cong ƛ_ IH ⟩
    ƛ subst ((exts σ) ⨟ ren (ext ρ)) N              ≡⟨⟩ -- exts-ren
    ƛ subst ((exts σ) ⨟ exts (ren ρ)) N             ≡⟨⟩ -- 困难的部分！(多步操作)
    ƛ subst (exts (σ ⨟ ren ρ)) N                    ≡⟨⟩ -- subst 定义
    subst (σ ⨟ ren ρ) (ƛ N)
  ∎
sub-ren σ ρ (L · M) = cong₂ _·_ (sub-ren σ ρ L) (sub-ren σ ρ M)
sub-ren σ ρ `zero = refl
{-# REWRITE sub-ren #-}
```

我们终于来到了 `sub-sub` 的证明，它声明一个接一个地应用替换等同于应用它们的组合。证明依赖于 `sub-ren` 及其他引理。

```text
sub-sub : ∀{Γ}{Δ}{Ψ}{A} (σ : Γ →ˢ Δ) (τ : Δ →ˢ Ψ) (M : Γ ⊢ A)
  → subst τ (subst σ M) ≡ subst (σ ⨟ τ) M
sub-sub σ τ (` x) = refl
sub-sub σ τ (ƛ N) =
  -- 简短版本: cong ƛ_ (sub-sub (exts σ) (exts τ) N)
  -- 易读版本:
  let IH : subst (exts τ) (subst (exts σ) N) ≡ subst (exts σ ⨟ exts τ) N
      IH = sub-sub (exts σ) (exts τ) N in
  begin
    subst τ (subst σ (ƛ N))                      ≡⟨⟩ -- subst 定义
    ƛ subst (exts τ) (subst (exts σ) N)          ≡⟨ cong ƛ_ IH ⟩
    ƛ subst (exts σ ⨟ exts τ) N                  ≡⟨⟩ -- 困难的部分！(多步操作)
    ƛ subst (exts (σ ⨟ τ)) N                     ≡⟨⟩ -- subst 定义
    subst (σ ⨟ τ) (ƛ N)
  ∎
sub-sub σ τ (L · M) = cong₂ _·_ (sub-sub σ τ L) (sub-sub σ τ M)
sub-sub σ τ `zero = refl
{-# REWRITE sub-sub #-}
```

由于 (sub-sub) 被注册为了重写规则，(sub-assoc) 等式现在可以被自动证明。

```text
sub-assoc : ∀{Γ}{Δ}{Ψ}{Θ}{A} (σ : Γ →ˢ Δ) (τ : Δ →ˢ Ψ) (θ : Ψ →ˢ Θ)
  → (σ ⨟ τ) ⨟ θ ≡ (σ ⨟ τ ⨟ θ){A}
sub-assoc σ τ θ = refl
```

我们迎来了重头戏，即 `substitution` 和 `exts-sub-cons` 定理的证明。这两者都是我们已经证明过的等式自然推导出的结果。

```text
substitution : ∀{Γ}{A}{B}{C}
   (M : Γ , B , C ⊢ A) (N : Γ , B ⊢ C) (L : Γ ⊢ B)
  → M [ N ] [ L ] ≡ M 〔 L 〕 [ N [ L ] ]
substitution {Γ}{A}{B}{C} M N L = refl
```

`exts-sub-cons` 定理表明，扩展 σ（使其不影响变量 0），将其应用于 N，然后用 V 替换 0，这等同于将替换 `V • σ` 应用于 N。

```text
exts-sub-cons : ∀{Γ}{Δ}{A}{B} (σ : Γ →ˢ Δ) (N : Γ , A ⊢ B) (V : Δ ⊢ A)
  → (subst (exts σ) N) [ V ] ≡ subst (V • σ) N
exts-sub-cons {Γ} σ N V = refl
```
