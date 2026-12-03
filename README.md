# Hola. Hand me the data; I'll look for the structure.

<p align="center">
  <img src="assets/inversion-dark.svg" alt="Vispectra: data → grammar · Laminar: structure → orbit · Strata: orbit → theorem" width="100%">
</p>

I'm a chemistry student, deeply interested in mathematical chemistry and
materials informatics.

Most of what I do is inverse problems: recover the structure behind a set of
data, formalize it, and carry the formalism to systems where it was not
derived. Which properties are learnable, representable, computable — and what
formalism guarantees each.

Inverting is not fitting. The output of an inversion is a structure — a group
action, a grammar, an operator decomposition — and the test is whether it
survives a change of instance.

---

## What I work with

- **Symmetry and canonicalization.** Group actions on configurations, canonical
  representatives, Burnside enumeration, table of marks, orbit and stabilizer
  structure.
- **Formalization.** Lean 4 + Mathlib as the default for theory: guarantees
  machine-checked rather than asserted, and an axiom audit to back it.
- **Spectral decomposition of inverse problems.** SVD of ill-posed integral
  operators — conditioning, regularization, degenerate subspaces — and which
  functionals of a solution are stable under a change of model and which are
  not.
- **Grammatical inference.** Recovering the grammar of a data format from the
  data itself, and compiling from the inferred grammar instead of hard-coding
  a parser per format.
- **Formal combinatorics of words.** Lyndon words, canonical labeling, orbit
  structure over finite alphabets.

Applied so far to polytype enumeration, adsorption isotherms and spectroscopy
formats.

---

## Method

I work by specification. Pseudocode, ADRs, architecture notes and tests are
mine; the language layer goes to LLMs and I review it line by line. I move
across Rust, Python, JavaScript, Bash and Lean, so I'm at home in the logic rather
than in any one syntax.

---

## Projects

**Vispectra** — a compiler for spectroscopy files built by grammatical
inference: the format is inferred from the data, not hard-coded.

**Strata** — development of the theory of columnar G-sets. Formalized in Lean 4 +
Mathlib, with an axiom audit. It is the theory the other tools implement, and
it is being written as a paper.

**Laminar** — Rust infrastructure for laminar stacking: isomorph-free
generation and canonicalization, with Python bindings.

**canonJAM** — canonical filtering of JAM chains in Python; the JAM instance
of the columnar G-sets framework.

---

## Contact

- ORCID: 0009-0006-4268-3323
- Email: edgar.castillo.sci@gmail.com
