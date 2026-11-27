# GRH Solution Claims — November 2026

**Date of note**: 2026-11-25
**Status**: Claimed proof (Lean-certified); mathematical review ongoing. Not reproduced or independently verified by this corpus.

## What was announced

On 20 November 2026, Levent Alpöge (Anthropic) announced a proof of the Riemann Hypothesis and of the Generalized Riemann Hypothesis for Dirichlet L-functions, developed with Claude. The proof was released only as a Lean 4 formalization: 175,187 files, about 17 million lines, compiling with only the three standard Lean axioms. The Lean and Mathlib communities certified the formal proof on 21 November 2026. A readable paper is still pending.

Independently, Alessandro Maria Masullo (Stanford) posted a 940-page human-written manuscript, "The Music of the Primes", proposing a proof of GRH via a trace-formula approach.

## How the Alpöge–Claude proof works (high level)

1. **Nonvanishing reduction.** A positivity argument reduces the nonvanishing of Dirichlet L-functions to the right of the critical line to upper bounds for weighted sums of the von Mangoldt function twisted by powers of a primitive Dirichlet character.
2. **Interval bounds.** The required bounds must hold on intervals `[Y, Y^{3/2}]` for arbitrarily large `Y`.
3. **Inert primes vs. lattices.** The sums over inert primes in auxiliary number fields are compared with local contributions from Hermitian lattices built using iterated theta lifts.
4. **Slope inequalities.** These bound the lattice contributions.
5. **Stepanov's method.** Bounds the number of rational points on a nonsingular projective curve over a finite field by constructing a nonzero auxiliary rational function vanishing to high order at those points and bounding its total pole order.
6. **Functional equation.** Relates the two sides of the critical strip, yielding GRH for Dirichlet L-functions.

## How the Masullo proof works (high level)

- Realizes the zeros as the spectrum of an operator and the primes as "closed orbits" on the other side of a trace formula.
- Uses Schauder bases as the main novelty.
- Derives GRH from a new trace formula, connecting to Deninger's program and the Hilbert–Pólya idea.

## Sources added to this corpus

- Levent Alpöge, "Announcement concerning the Riemann hypothesis" (https://alpo.ge/remark.pdf)
- Alessandro Maria Masullo, "The Music of the Primes" (https://math216.wordpress.com/wp-content/uploads/2026/11/the-music-of-the-primes.pdf)
- Michael Rubinstein, "The Alpöge–Claude proof of the Riemann hypothesis explained for the Riemann zeta function" (https://www.math.uwaterloo.ca/~mrubinst/zeta-paper.pdf)
- Robin Zhang, "A preliminary note on Alpöge's proposed proof of the Generalized Riemann Hypothesis" (https://www.ihes.fr/~rzhang/files/GRH%20note.pdf)
- Slobodan Slijepčević, "Outline of Alpöge's Proof of the Generalised Riemann Hypothesis" (https://hexagonmath.org/2611.00812v1)

## Caveats

The Lean proof is machine-checked but its mathematical ideas are still being digested by the community. Clay Millennium Prize recognition requires publication and general acceptance. This corpus does not reproduce or verify the proof; it records the claim and pointers.
EOF
echo done
## Simplification to ~76,000 lines (25–26 November 2026)

Luke Sernau and colleagues at Anthropic, with Claude, published `grh-lean`
(https://github.com/lsernau/grh-lean) on 25 November 2026, rewriting the
Alpöge proof into two editions:

- compact edition: about 76,000 lines of Lean across 792 files
  (about 113,000 lines including comments and blanks)
- readable edition: about 300,000 lines across 801 files
  (about 477,000 lines including comments and blanks)

This is roughly a 99.5% (about 224-to-1) reduction from the original
17.4 million lines. The compact edition builds in 1–2 hours on a 12-core,
24 GB machine with cached Mathlib, versus about 21 hours on a high-end
cloud machine for the original.

Method, as described by Sernau:

1. Unroll every definition into one long, flat proof so that steps hidden
   behind module boundaries become visible together.
2. Simplify across those boundaries, merging redundant steps.
3. Re-package (fold back) the result into a structured project.
4. Replace some sub-arguments entirely with new proofs, for example
   eliminating the portion depending on the Vandiver conjecture.

Both editions were checked by Lean's kernel and by independent checkers
(nanoda, con-leche, con-ron, Comparator v4.35.0). Michael Rubinstein
independently checked the compact edition. The theorem statements are
identical to those of the original development.

The reduction makes the proof far more auditable (about 76 working days at
1,000 lines per day instead of about 68 working years), but it does not
by itself provide a human mathematical understanding; a readable
mathematical account is still being produced.
