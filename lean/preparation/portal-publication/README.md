# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s conjectured lower bound for Turán numbers of even cycles

## Original statement

    For each integer $k \ge 3$, there exist a real constant $c_k > 0$ and a nonnegative integer $N_k$ such that every integer $n \ge N_k$ satisfies
    $$
    \operatorname{ex}(n; C_{2k}) \ge c_k n^{1+\frac{1}{k}}.
    $$

## Source or original work

    Paul Erdős, Some Unsolved Problems in Graph Theory and Combinatorial Analysis (1971), Section 15, printed page 103, lower bound in equation (4).

## Definitions and assumptions

    All graphs are finite, simple, and undirected. Let $C_{2k}$ be the cycle on $2k$ vertices. A copy of the cycle is an ordinary subgraph. Its vertices may have additional edges between them in the ambient graph. The Turán number $\operatorname{ex}(n; C_{2k})$ is the largest number of edges in a graph on exactly $n$ vertices that contains no such copy.
