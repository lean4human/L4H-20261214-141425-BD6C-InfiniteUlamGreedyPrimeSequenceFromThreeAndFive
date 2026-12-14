# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Infinitude of the Ulam greedy prime sequence starting with 3 and 5

## Original statement

    Use the two seed primes $q_1=3$ and $q_2=5$, so $m=2$. For every $n\ge m$, append the least prime of the form $q_n+q_i-1$ with $1\le i<n$ as $q_{n+1}$. If there is no such prime, the process stops.
    
    Is the resulting sequence infinite?

## Source or original work

    Ulam’s question as recorded by Paul Erdős and Ronald L. Graham, Old and New Problems and Results in Combinatorial Number Theory, Monographies de L’Enseignement Mathématique, no. 28 (1980), § 9, Miscellaneous Problems, printed p. 94 (PDF p. 90), second problem attributed to Ulam, paragraph beginning “Starting with a set of primes”, final question about starting with three and five. Erdős Problems index no. 472.

## Definitions and assumptions

    The first two terms are fixed in the order $3,5$. The scan prints $q_{k+1}$ and $n>m$. We use $q_{n+1}$ and start at $n=m$, as in the book’s example where $3,5$ immediately gives $7$. The index $i$ excludes the current last term.

## Source attribution

Authors: Stanisław Ulam

Location: § 9, Miscellaneous Problems, printed p. 94 (PDF p. 90), second problem attributed to Ulam, paragraph beginning “Starting with a set of primes”, final question about starting with three and five. 第 9 节「杂项问题」，印本第 94 页（PDF 第 90 页），归于乌拉姆的第二题，以 “Starting with a set of primes” 开头的一段，段末关于以 3 和 5 为种子的问句。

Stanisław Ulam posed both questions, as credited by Paul Erdős and Ronald L. Graham in their 1980 monograph. 出处为 Paul Erdős 与 Ronald L. Graham 1980 年专著，书中将两问归于 Stanisław Ulam。

Previous manuscript commit: `2372c1972491b07a801843cd869bc779fd51004a`

## 中文题名

以 3 和 5 为种子的乌拉姆贪心素数序列的无穷性

## 中文题面

固定两个起始素数 $q_1=3$、$q_2=5$，即 $m=2$。对每个 $n\ge m$，取形如 $q_n+q_i-1$ 且满足 $1\le i<n$ 的最小素数作为 $q_{n+1}$。若不存在这样的素数，过程便停止。

所得序列是否无穷？

## 中文假设

前两项按 $3,5$ 的顺序固定。原书印成 $q_{k+1}$ 和 $n>m$。这里写成 $q_{n+1}$，从 $n=m$ 开始，与书中 $3,5$ 立即得到 $7$ 的例子一致。下标 $i$ 严格小于末项下标。

## 中文来源说明

乌拉姆提出，见 Paul Erdős、Ronald L. Graham，《组合数论中的新旧问题与结果》，《数学教育》专著第 28 卷（1980），第 9 节「杂项问题」，印本第 94 页（PDF 第 90 页），归于乌拉姆的第二题，以 “Starting with a set of primes” 开头的一段，段末关于以 3 和 5 为种子的问句。Erdős 问题索引第 472 题。

## Mathematical value

Fixing the two seed primes makes a proof or disproof answer Ulam’s explicit test case. The least-prime and index conditions specify exactly which sequence is under study.

## 中文价值说明

固定两个起始素数，证明或否证即可直接回答乌拉姆明确提出的这个子问。最小素数条件和下标范围给出唯一的递推规则。
