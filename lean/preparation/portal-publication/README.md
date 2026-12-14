# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős–Graham conjecture on the exponent of products of consecutive powerful parts

## Original statement

    For each fixed positive integer $k$ and every real $\varepsilon>0$, is $G_2(n,k)<n^{2+\varepsilon}$ for every sufficiently large positive integer $n$?

## Source or original work

    Paul Erdős and Ronald L. Graham, Old and New Problems and Results in Combinatorial Number Theory, Monographies de L’Enseignement Mathématique 28, 1980. Section 8, Diophantine Problems, printed pages 68–69. The definition of the block product and the sentence beginning “It seems very likely that” on page 69.

## Definitions and assumptions

    For a positive integer $m=\prod_p p^{v_p(m)}$ and an integer $r\ge 2$, its $r$-full part is $B_r(m)=\prod_{p:\,v_p(m)\ge r}p^{v_p(m)}$. Each factor includes the full exponent of the prime in $m$. Write $G_r(n,k)=\prod_{i=1}^{k}B_r(n+i)$ for positive integers $n,k$. An empty product is $1$.
