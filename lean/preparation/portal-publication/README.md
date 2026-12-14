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
