---
type: synthesis
status: active
created: 2026-05-08
updated: 2026-05-08
source_count: 6
tags:
  - synthesis
  - mat
  - tmua
  - reasoning
  - proof
  - lecture-notes
---
# Chapter 01 Mathematical Language and Proof Reasoning Lecture

## Axiom Layer

This lecture borrows the organizational style of Euclid's *Elements*: first state the working axioms for the chapter, then derive reusable theorems from them, and finally practise with concrete problems. Here, "axiom" means a teaching-level rule for reading, proving, and refuting MAT/TMUA statements. It is not a formal replacement for set theory or mathematical logic.

### Primitive Terms

This chapter does not try to define the following terms from scratch: object, variable, set, proposition, true, false, condition, and proof. They are treated as the primitive language for the chapter.

### Axiom 1: Domain Axiom

Any mathematical statement involving variables needs a domain before it has a definite meaning.

For example, the statement $x^2>4$ has different solution sets depending on whether $x\in\mathbb R$, $x\in\mathbb Z$, or $x\in\mathbb R_{\ge 0}$.

### Axiom 2: Proposition Axiom

Once the domain and variable values are fixed, a mathematical proposition is either true or false. A sentence with an unfixed variable range is only an expression or condition, not yet a complete proposition.

### Axiom 3: Quantifier Axiom

$\forall x\in U,\ P(x)$ means every object in the domain $U$ satisfies $P$.

$\exists x\in U,\ P(x)$ means at least one object in the domain $U$ satisfies $P$.

### Axiom 4: Quantifier Order Axiom

Quantifiers take effect from left to right. A later variable may depend on an earlier variable; an earlier variable cannot depend on a later one.

Therefore $\forall x\exists y,\ R(x,y)$ and $\exists y\forall x,\ R(x,y)$ are usually different propositions.

### Axiom 5: Condition-Set Axiom

In a domain $U$, every condition $P(x)$ corresponds to a set

$$
\{x\in U:P(x)\}.
$$

Judging the strength of conditions is therefore the same as judging inclusion between the corresponding sets.

### Axiom 6: Implication Axiom

$P\Rightarrow Q$ means that whenever $P$ is true, $Q$ must be true. Its only failure case is: $P$ true and $Q$ false.

### Axiom 7: Equivalence Axiom

$P\Leftrightarrow Q$ means both directions hold:

$$
P\Rightarrow Q
\quad\text{and}\quad
Q\Rightarrow P.
$$

### Axiom 8: Burden of Proof Axiom

Different propositions create different proof burdens:

- To prove a $\forall$ statement, give a general argument.
- To refute a $\forall$ statement, one counterexample is enough.
- To prove an $\exists$ statement, construct one example.
- To refute an $\exists$ statement, rule out all possibilities.
- To prove $P\Rightarrow Q$, start from $P$ and derive $Q$.
- To refute $P\Rightarrow Q$, find an example where $P$ is true and $Q$ is false.

### Axiom 9: Counterexample Axiom

A counterexample must satisfy all the hypotheses of the original statement and violate its conclusion. An object that violates the conclusion but fails the hypotheses is not a counterexample.

### Axiom 10: Valid Reasoning Axiom

Every step in a proof must preserve truth: under the current assumptions, the next step must also be true. Calculation, substitution, case analysis, contradiction, and induction are different truth-preserving routes.

### Shared Ideas

- The same mathematical meaning can move between words, symbols, set diagrams, number lines, and function graphs.
- A stronger condition usually corresponds to a smaller set; a weaker condition usually corresponds to a larger set.
- Boundary values, zero, negative numbers, equality cases, the empty set, and singleton sets are legitimate objects in the domain unless the question explicitly excludes them.
- "It often seems true" is not a proof; one legal failure case is a refutation.

## Theorem Layer

### Theorem 1.1: Counterexample Test for Universal Statements

**Statement.**

$$
\neg(\forall x\in U,\ P(x))
\quad\Leftrightarrow\quad
\exists x\in U,\ \neg P(x).
$$

**Proof.**
If it is not true that every $x$ satisfies $P$, then at least one $x$ fails to satisfy $P$. Conversely, if there exists an $x$ that does not satisfy $P$, then the statement "every $x$ satisfies $P$" is false.

**Exam Action.**
When you see `must`, `always`, `for all`, `any`, or `every`, first ask whether a legal counterexample exists.

### Theorem 1.2: Negation Test for Existence Statements

**Statement.**

$$
\neg(\exists x\in U,\ P(x))
\quad\Leftrightarrow\quad
\forall x\in U,\ \neg P(x).
$$

**Proof.**
"There is no $x$ satisfying $P$" means every object in the domain fails to satisfy $P$. If every object fails to satisfy $P$, then no satisfying object exists.

**Exam Action.**
To prove impossibility, do not merely say "I could not find one"; explain why every candidate fails.

### Theorem 1.3: Counterexample Test for Implications

**Statement.**

$$
\neg(\forall x\in U,\ P(x)\Rightarrow Q(x))
\quad\Leftrightarrow\quad
\exists x\in U,\ P(x)\land \neg Q(x).
$$

**Proof.**
By Axiom 6, $P\Rightarrow Q$ fails only when $P$ is true and $Q$ is false. By Theorem 1.1, if the claim that all $x$ satisfy this implication fails, then some $x$ makes the implication fail.

**Exam Action.**
To refute "every object satisfying $P$ must satisfy $Q$", the counterexample must satisfy $P$ and violate $Q$.

### Theorem 1.4: Quantifier Order Cannot Be Swapped Freely

**Statement.**
$\forall x\exists y,\ R(x,y)$ and $\exists y\forall x,\ R(x,y)$ are not equivalent in general.

**Proof.**
Work in the real numbers and let $R(x,y)$ mean $y>x$.

The proposition $\forall x\in\mathbb R,\exists y\in\mathbb R,\ y>x$ is true, because for any given $x$ we can choose $y=x+1$.

The proposition $\exists y\in\mathbb R,\forall x\in\mathbb R,\ y>x$ is false, because no real number is greater than every real number.

Therefore the two quantified statements are not equivalent.

**Exam Action.**
When two variables appear, ask: "Which variable is fixed first, and which variable is allowed to depend on it?"

### Theorem 1.5: Sufficient Conditions and Set Inclusion

**Statement.**
In the same domain $U$, define

$$
A=\{x\in U:P(x)\},\qquad B=\{x\in U:Q(x)\}.
$$

Then $P$ is sufficient for $Q$ if and only if $A\subseteq B$.

**Proof.**
$P$ is sufficient for $Q$ means every object satisfying $P$ also satisfies $Q$, or $\forall x,\ P(x)\Rightarrow Q(x)$. This is exactly the statement that every element of $A$ is also in $B$, so $A\subseteq B$.

**Exam Action.**
A sufficient condition is a "good enough" condition. Draw the arrow $P\Rightarrow Q$, or draw the set inclusion $A\subseteq B$.

### Theorem 1.6: Necessary Conditions and Set Inclusion

**Statement.**
Using the notation of Theorem 1.5, $P$ is necessary for $Q$ if and only if $B\subseteq A$.

**Proof.**
$P$ is necessary for $Q$ means that whenever $Q$ holds, $P$ cannot be missing; that is, $Q\Rightarrow P$. This says every object satisfying $Q$ also satisfies $P$, so $B\subseteq A$.

**Exam Action.**
A necessary condition is a "cannot be missing" condition. Draw the arrow $Q\Rightarrow P$.

### Theorem 1.7: The Converse Does Not Follow Automatically

**Statement.**
$P\Rightarrow Q$ does not imply $Q\Rightarrow P$.

**Proof.**
Let $P$ be "the integer $n$ is divisible by 4" and let $Q$ be "the integer $n$ is even." If $P$ holds, then $Q$ holds, so $P\Rightarrow Q$. But $n=2$ is even and not divisible by 4, so $Q\Rightarrow P$ fails.

**Exam Action.**
After proving one direction, do not automatically reverse the arrow.

### Theorem 1.8: The Contrapositive Is Equivalent

**Statement.**

$$
P\Rightarrow Q
\quad\Leftrightarrow\quad
\neg Q\Rightarrow \neg P.
$$

**Proof.**
If $P\Rightarrow Q$ holds and $\neg Q$ also holds, then $P$ cannot hold; otherwise $P$ would imply $Q$, contradicting $\neg Q$. Hence $\neg P$ holds.

Conversely, if $\neg Q\Rightarrow\neg P$ holds and $P$ holds, then $\neg Q$ cannot hold; otherwise it would imply $\neg P$, contradicting $P$. Hence $Q$ holds.

**Exam Action.**
When $P$ is hard to use directly but $\neg Q$ is informative, use the contrapositive.

### Theorem 1.9: Equivalence Requires Two Directions

**Statement.**
To prove $P\Leftrightarrow Q$, prove both $P\Rightarrow Q$ and $Q\Rightarrow P$.

**Proof.**
This is the expansion of Axiom 7. If one direction is missing, the result is only necessity or sufficiency, not equivalence.

**Exam Action.**
When you see `if and only if`, `exactly when`, or `necessary and sufficient`, split the statement into two arrows immediately.

### Theorem 1.10: Completeness of Case Analysis

**Statement.**
If $U$ is divided into exhaustive cases $U_1,U_2,\dots,U_k$, and $P$ holds in every case, then $P$ holds throughout $U$.

**Proof.**
Take any $x\in U$. Since the cases are exhaustive, $x$ belongs to some $U_i$. In that case, $P(x)$ holds. Therefore every $x\in U$ satisfies $P$.

**Exam Action.**
Before using cases, check whether the cases cover every object, whether they need to be disjoint, and whether boundary cases are included.

### Theorem 1.11: Mathematical Induction

**Statement.**
If a proposition $P(n)$ over the positive integers satisfies:

1. $P(1)$ is true.
2. For every $k\ge 1$, $P(k)\Rightarrow P(k+1)$.

Then $\forall n\in\mathbb Z_{>0}, P(n)$ is true.

**Proof Idea.**
The base case gives the first true proposition. The inductive step says truth passes from $k$ to $k+1$. Starting from $1$, the chain gives $2,3,4,\dots$.

**Exam Action.**
When a statement is indexed by positive integers and adjacent cases are linked recursively, consider induction.

## Problem Layer

### Problem 1: Translate Words into Quantifiers

In the domain of integers, write the following sentences in symbolic form.

1. The square of every even number is even.
2. There exists an integer whose square equals itself.
3. Not all prime numbers are odd.

**Solution.**

1. $\forall n\in\mathbb Z,\ n\text{ even}\Rightarrow n^2\text{ even}$.
2. $\exists n\in\mathbb Z,\ n^2=n$. For example, $n=0$ or $n=1$.
3. $\neg(\forall p,\ p\text{ prime}\Rightarrow p\text{ odd})$, equivalently $\exists p,\ p\text{ prime}\land p\text{ not odd}$. A counterexample is $p=2$.

### Problem 2: Judge Necessity and Sufficiency

In the domain of integers, let:

- $P$: $n$ is divisible by 6.
- $Q$: $n$ is divisible by 3.

Decide whether $P$ is necessary, sufficient, both, or neither for $Q$.

**Solution.**
If $n$ is divisible by 6, then $n$ is divisible by 3, so $P\Rightarrow Q$. Thus $P$ is sufficient for $Q$.

But $n=3$ is divisible by 3 and not divisible by 6, so $Q\Rightarrow P$ fails. Thus $P$ is not necessary for $Q$.

Conclusion: $P$ is sufficient but not necessary for $Q$.

### Problem 3: Domains Change Truth Values

Determine whether the proposition $x^2>4\Rightarrow x>2$ is true in the following domains.

1. $x\in\mathbb R$.
2. $x\in\mathbb R_{\ge 0}$.

**Solution.**
In $\mathbb R$, the proposition is false because $x=-3$ satisfies $x^2>4$ but not $x>2$.

In $\mathbb R_{\ge 0}$, the proposition is true because $x^2>4$ and $x\ge 0$ imply $x>2$.

This shows why the domain must be read before judging the proposition.

### Problem 4: Refute a Universal Statement with a Counterexample

Determine whether the proposition is true:

$$
\forall x>0,\quad x+\frac1x>2.
$$

**Solution.**
The proposition is false. Take $x=1$. Then

$$
x+\frac1x=2,
$$

which does not satisfy $>2$. The value $x=1$ satisfies the hypothesis $x>0$, so it is a legal counterexample.

### Problem 5: Quantifier Order

Over the real numbers, determine the truth value of the following propositions.

1. $\forall x,\exists y,\ y>x$.
2. $\exists y,\forall x,\ y>x$.

**Solution.**
The first is true: for any $x$, choose $y=x+1$.

The second is false: if a real number $y$ were greater than every real number, then choosing $x=y+1$ would give $y>y+1$, a contradiction.

### Problem 6: Prove Instead of Listing Examples

A student says: "$1^2,3^2,5^2$ are all odd, so the square of every odd number is odd." Identify the problem and give a proof.

**Solution.**
The problem is that listing examples cannot prove a universal statement.

Let $n$ be odd. Then $n=2k+1$ for some integer $k$. Hence

$$
n^2=(2k+1)^2=4k^2+4k+1=2(2k^2+2k)+1,
$$

so $n^2$ is odd.

### Problem 7: Use the Contrapositive

Prove: If an integer $n^2$ is even, then $n$ is even.

**Solution.**
Use the contrapositive. The original statement is equivalent to: if $n$ is not even, then $n^2$ is not even.

If $n$ is not even, then $n$ is odd, so $n=2k+1$ for some integer $k$. By the calculation in Problem 6, $n^2$ is odd, and therefore not even. Hence the original statement is true.

### Problem 8: Prove an Equivalence

Prove: An integer $n$ is odd if and only if $n^2$ is odd.

**Solution.**
Two directions are needed.

If $n$ is odd, then by Problem 6, $n^2$ is odd.

Conversely, suppose $n^2$ is odd. Then $n^2$ is not even. From Problem 7, if $n$ were even, then $n^2$ would be even. Therefore $n$ cannot be even, so $n$ is odd.

Thus $n$ is odd if and only if $n^2$ is odd.

### Problem 9: Case Analysis

Prove that for every integer $n$, $n^2+n$ is even.

**Solution.**
Split by the parity of $n$.

If $n$ is even, let $n=2k$. Then

$$
n^2+n=4k^2+2k=2(2k^2+k),
$$

which is even.

If $n$ is odd, let $n=2k+1$. Then

$$
n^2+n=(2k+1)^2+(2k+1)=4k^2+6k+2=2(2k^2+3k+1),
$$

which is even.

Odd and even cases cover all integers, so the proposition is proved.

### Problem 10: Induction

Prove that

$$
1+3+5+\cdots+(2n-1)=n^2
$$

for all positive integers $n$.

**Solution.**
Base case: when $n=1$, the left side is $1$ and the right side is $1^2=1$, so the statement holds.

Inductive step: assume

$$
1+3+\cdots+(2k-1)=k^2.
$$

Then

$$
1+3+\cdots+(2k-1)+(2k+1)=k^2+2k+1=(k+1)^2.
$$

Therefore the statement holds for $k+1$. By induction, it holds for all positive integers.

## Chapter Map

This chapter corresponds to three core concept pages:

- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|Sets and Quantifiers]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|Necessary and Sufficient Conditions]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|Proof Methods]]

Suggested learning order:

1. First learn [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|Sets and Quantifiers]], and turn the question text into propositions that can be judged.
2. Then learn [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|Necessary and Sufficient Conditions]], and read condition relationships as arrows.
3. Finally learn [[wiki/concepts/mat-tmua/reasoning/Proof Methods|Proof Methods]], and choose a proof route from the shape of the proposition.

## Evidence Base

- [[wiki/maps/MAT TMUA Knowledge Outline|MAT TMUA Knowledge Outline]]
- [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA Knowledge Network]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|Sets and Quantifiers]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|Necessary and Sufficient Conditions]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|Proof Methods]]
- [[wiki/questions/How To Understand Quantifiers|How To Understand Quantifiers]]

## Tensions

No contradictions are recorded. This lecture uses "axiom" as a teaching-level working rule, not as an axiom in formal set theory or a formal logic system.

## Implications

Later chapters can reuse the same structure: state the chapter's working axioms, derive reusable theorems, and then train those theorems through MAT/TMUA-style problems.

## Open Questions

- Should every later chapter keep a "shared ideas" section?
- How many foundation problems, MAT-style problems, and TMUA Paper 2-style problems should each chapter include?
- Should the course maintain a separate master map of axiom and theorem numbers?

## Chinese-English Terminology

| English | 简体中文 |
|---|---|
| mathematical language | 数学语言 |
| proof reasoning | 证明推理 |
| axiom | 公理 |
| working axiom | 工作公理 |
| primitive notion | 原始概念 |
| universe of discourse | 论域 |
| variable | 变量 |
| set | 集合 |
| proposition | 命题 |
| truth value | 真值 |
| condition | 条件 |
| quantifier | 量词 |
| universal quantifier | 全称量词 |
| existential quantifier | 存在量词 |
| implication | 蕴含 |
| equivalence | 等价 |
| necessary condition | 必要条件 |
| sufficient condition | 充分条件 |
| necessary and sufficient condition | 充要条件 |
| converse | 逆命题 |
| contrapositive | 逆否命题 |
| contradiction | 矛盾 |
| proof by contradiction | 反证法 |
| counterexample | 反例 |
| direct proof | 直接证明 |
| proof by cases | 分类讨论 |
| exhaustive proof | 穷举法 |
| mathematical induction | 数学归纳法 |
| base case | 基础步 |
| inductive step | 归纳步 |
| assumption | 假设 |
| conclusion | 结论 |
| theorem | 定理 |
| problem | 问题 |
| solution | 解答 |
| boundary case | 边界情形 |
| empty set | 空集 |
| singleton set | 单元素集合 |
| subset | 子集 |
