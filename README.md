# Fibonacci numbers as sparse signed sums from Pascal’s triangle

**Evyavan Choudhary** · Electrical engineering student, Georgia Institute of Technology

**Work in progress.** This note reduces the search for row 189 to 39 free digits and gives an exact check of that reduction. It does not decide row 189 or the general conjecture.

[OEIS A399743](https://oeis.org/A399743) · [Formal statement](https://github.com/lefttosolve2/open-math-agents/blob/506410e2f8936d61d89a4e7861223de6ecbe46af/statements/oeis-a399743.lean)

## Question

How few entries from row $n$ of Pascal’s triangle suffice to represent the Fibonacci number $F_n$? Each position may be used once, with either sign. For instance, $F_8=21=28-8+1$ uses positions 2, 1 and 0 of row 8.

Let $a(n)$ be the minimum number of nonzero coefficients in a representation

$$
F_n=\sum_{k=0}^{n}s_k\binom nk,\qquad s_k\in\{-1,0,1\}.
$$

The conjecture asks whether $a(n)\leq\lceil n/3\rceil+2$ for every $n\geq0$. The sparsity constraint is essential: finding a representation with too many terms leaves the question open.

## Partial result: 39 free digits for row 189

For this row the budget is **65 terms**. Pair the two positions $k$ and $189-k$, whose binomial coefficients are equal. Set $w_k=\binom{189}{k}$ and $c_k=s_k+s_{189-k}$ for $0\leq k\leq94$. The exact optimization problem becomes

$$
a(189)=\min\left\{\sum_{k=0}^{94}|c_k|:\quad
\sum_{k=0}^{94}c_k w_k=F_{189},\quad c_k\in\{-2,-1,0,1,2\}\right\}.
$$

Indeed, each pair can realize its chosen digit using exactly $|c_k|$ of its two positions. The pairs are disjoint, so those minimum costs add.

**Proposition.** There is a set of 39 positions such that, once their digits are assigned, the minimum cost of completing the other 56 positions is determined by 43 successive block lookups, or the assignment is infeasible.

**Proof.** Use the ordered blocks in the check below. For each block $B$, let $S_B$ be the sum of the weights in all earlier blocks. List its possible totals $v=\sum_{k\in B}c_k w_k$. For each distinct total retain the least cost of realizing it. Distinct totals, rather than distinct digit strings, matter because $w_{38}=4w_{37}$.

The check establishes that **consecutive distinct totals differ by more than $4S_B$** in every block. Subtract the contribution of the 39 free positions from $F_{189}$, then read the blocks in reverse order. If the current remainder is $R$, every feasible block total must satisfy

$$
|R-v|\leq2S_B,
$$

since all earlier digits have magnitude at most two. The gap bound permits at most one such total. If there is none, reject the assignment. Otherwise subtract that total and charge its least cost. At the last lookup $S_B=0$, so the remainder must vanish. No choice inside a block affects a different block, proving the minimum-cost claim.

### An additional restriction

Reducing modulo 47 leaves only five nonzero weights among the 95 paired positions. Since $F_{189}\equiv2\pmod{47}$, every solution satisfies

$$
c_0+c_1+4(c_{47}+c_{48})+6c_{94}=2.
$$

This is an ordinary equality: the left side has magnitude at most 32, so no other integer congruent to 2 modulo 47 is possible in that range.

## Reproduce the finite checks

The following Python 3.8+ snippet uses exact integers and only the standard library. It verifies the disjoint blocks, the separation inequalities and the residues. The largest block has six digits, so its table requires just $5^6=15{,}625$ local assignments.

```python
from itertools import product
from math import comb

w = [comb(189, k) for k in range(95)]
blocks = [(k,) for k in range(32)] + [
    (33, 35, 36, 37, 38, 39), (41, 42), (44,), (46,), (48,), (50,),
    (54, 55, 57, 58, 60), (64, 69, 70, 71), (76,), (81,), (89,)
]
used = [k for block in blocks for k in block]
assert len(used) == len(set(used)) == 56
s = 0
for block in blocks:
    values = sorted({
        sum(d * w[k] for d, k in zip(digits, block))
        for digits in product(range(-2, 3), repeat=len(block))
    })
    assert all(b - a > 4 * s for a, b in zip(values, values[1:]))
    s += sum(w[k] for k in block)

f, g = 0, 1
for _ in range(189):
    f, g = g, f + g
assert f % 47 == 2
assert {k: v % 47 for k, v in enumerate(w) if v % 47} == {
    0: 1, 1: 1, 47: 4, 48: 4, 94: 6
}
print(len(blocks), "separated blocks;", len(w) - len(used), "free digits")
```

Expected output: `43 separated blocks; 39 free digits`.

## What remains

The check does **not** enumerate the $5^{39}$ free assignments. A completion of cost at most 65 would settle this row alone. A proof that every completion costs at least 66 would disprove the conjecture. Neither conclusion follows from the reduction. The argument above is a mathematical proof with finite Python checks, not a Lean verification.

Evyavan Choudhary directed this investigation with AI assistance in the mathematical analysis and computational checks.
