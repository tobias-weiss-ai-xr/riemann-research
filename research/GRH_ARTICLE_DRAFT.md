# GRH Was Solved: What the Alpöge–Claude Proof Actually Does

**Draft for tobias-weiss.org — 26 November 2026**

On 20 November 2026, Levent Alpöge (Anthropic) announced a proof of the
Riemann Hypothesis and of the Generalized Riemann Hypothesis for Dirichlet
L-functions, developed with Claude. The proof was released as a Lean 4
formalization and certified by the Lean and Mathlib communities. A week
later, Luke Sernau and colleagues published a rewritten version roughly
224 times shorter. This is a genuine milestone, but not the end of the
story: the mathematics is still being read.

## What GRH says

For every Dirichlet character χ, the Dirichlet L-function L(s,χ) has no
zeros with real part greater than 1/2. The Riemann zeta function is the
trivial character case. GRH is the engine behind most conditional results
in analytic number theory; proving it unlocks a vast family of theorems.

## How the proof works (high level)

1. **Reduction to a bound.** A positivity argument turns “no zeros to the
   right of 1/2” into an upper bound for weighted sums of the von
   Mangoldt function twisted by Dirichlet characters.
2. **Interval bounds.** Those bounds must hold on intervals [Y, Y^{3/2}]
   for arbitrarily large Y.
3. **Inert primes vs. theta lifts.** Sums over inert primes in auxiliary
   fields are compared with local contributions of Hermitian lattices
   built from iterated theta lifts.
4. **Slope inequalities.** These control the lattice side.
5. **Stepanov’s method.** Bounds rational points on curves over finite
   fields, hence the needed counts.
6. **Functional equation.** Closes the argument across the critical strip.

## The 99.5% simplification

The original 17.4-million-line proof was unreadable. Sernau’s method
unrolls all definitions into one flat proof, simplifies across module
boundaries, then re-packages. Some sub-arguments are replaced entirely
(notably removing a Vandiver-conjecture dependency). Result: ~76,000 lines
compact, ~300,000 readable, verified by multiple independent checkers.

## What is and is not settled

- Machine correctness: certified (Lean kernel, nanoda, con-leche, Comparator).
- Mathematical understanding: ongoing; no full human-readable paper yet.
- Clay Millennium Prize: requires publication and general acceptance.

## Sources

- Alpöge, “Announcement concerning the Riemann hypothesis”, alpo.ge/remark.pdf
- Masullo, “The Music of the Primes”, math216.wordpress.com/...
- Rubinstein, explanatory guide, math.uwaterloo.ca/~mrubinst/zeta-paper.pdf
- Zhang, preliminary note, ihes.fr/~rzhang/files/GRH%20note.pdf
- Slijepčević, outline, hexagonmath.org/2611.00812v1
- Sernau et al., grh-lean, github.com/lsernau/grh-lean
- Rubinstein compact check, mrubinst.github.io/grh-lean-compact-check/
EOF
echo done