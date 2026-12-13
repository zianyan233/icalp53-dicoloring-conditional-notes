# Conditional approaches to the vertex-exponent question for 2-dicolorable digraphs

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25150068.svg)](https://doi.org/10.5281/zenodo.25150068)

**Yuanhongde Wang** · [ORCID](https://orcid.org/0009-0002-0915-1481) · **Research note: original problem unresolved**

[Summary PDF](paper/main.pdf) · [Ramp LP and obstruction](notes/SpreadTest-proof.md) · [Block recovery](notes/Patch-proof.md) · [Proof and verification archive](verification/conditional-v12.zip)

## Problem Source

P. Chalermsook, H. Gahlawat, F. Klingelhoefer, A. Newman, and C. Tang, [Hardness and Approximation for Coloring Digraphs, ICALP 2026, article 53, §4](https://drops.dagstuhl.de/storage/00lipics/lipics-vol374-icalp2026/LIPIcs.ICALP.2026.53/LIPIcs.ICALP.2026.53.pdf#page=19), DOI [10.4230/LIPIcs.ICALP.2026.53](https://doi.org/10.4230/LIPIcs.ICALP.2026.53). The target is the unnumbered question about a polynomial-time `O(n^(1/2−ε))`-coloring of any promised 2-dicolorable digraph. It is not either numbered question. Article 53 is the paper number, not a conjecture number.

## What is available

- Conditional rounding and extraction arguments under circulation, moment, short-cycle, rank or block hypotheses, each stated in its own note.
- A ramp-LP alternative that yields a coloring improvement or a quadratic obstruction. The latter is an obstruction to this method; it is not a counterexample to the original problem.
- A method for recovering threshold sets from low-dimensional pieces of a comparison matrix. The argument still does not handle arbitrary unstructured high-rank obstructions.
- Frozen Lean 4.33.1 + Mathlib core lemmas and exact Python checks, with their archived logs. They do not certify a complete implemented algorithm or an unconditional exponent improvement. The archive README gives replay commands.

## Where this stops

There is no proof that a general promised graph has the required structure and no way here to discharge the arbitrary high-rank branch. The original question remains unresolved. This archive records checked partial results and failed approaches, not a completed solution or a publication in the source venue.

AI assistance was used in exploration, drafting, formalization, and checking. [License](LICENSE) · [Citation](CITATION.cff).
