# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Must a nine appear within the first twelve powers if it appears at all?

## Original statement

    For each positive integer $n$, let $a(n)$ be the least positive integer $k$ for which the decimal expansion of $n^k$ contains the digit $9$ in any position. Set $a(n)=-1$ if no such exponent exists.
    
    Is $a(n)\le12$ for every positive integer $n$? In other words, whenever a power of $n$ contains a nine, must one of $n,n^2,\ldots,n^{12}$ already contain one?

## Source or original work

    Robert Israel proposed this bound in OEIS A391120. In Open Math Agents, azmiozgen gave a statement, kelanok classified the bases with no occurrence, and kelanok and YizhiJiao gave conditional reductions.

## Definitions and assumptions

    Use positive integers $n,k$ and ordinary base ten notation. A power of ten includes $10^0=1$. The value $-1$ records absence at every exponent.
