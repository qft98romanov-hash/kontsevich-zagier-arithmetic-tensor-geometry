# Arithmetic Tensor Geometry and the Kontsevich–Zagier Conjecture

**Author: Ivan Dorofeev**

In this repository, I explore how **Arithmetic Tensor Geometry**, the mathematical framework recently introduced by OpenAI, may shed light on the classical and fascinating **Kontsevich–Zagier conjecture on periods**.

The conjecture concerns numbers represented by absolutely convergent integrals of algebraic functions over semialgebraic domains, with all data defined over the algebraic numbers. It predicts that any equality between two such integral representations can be established by a finite sequence of three types of operations: **linearity and additivity, algebraic changes of variables, and Stokes' theorem**.

My aim is to understand how arithmetic and tensor methods can help turn relations between period values into explicit transformations of integrals. I share these preliminary results, constructions, and research notes with the mathematical community, and hope that this work will lead to further interesting developments in the near future.

## First research note

**[Finite Integral Certificates for the Kontsevich–Zagier Conjecture: First Examples and a Tensor Criterion](notes/first_results.pdf)**

The note contains:

- **An unconditional beta-integral example:** an explicit certificate for a product identity and a proof that it generates every polynomial relation among three fixed integral presentations, using a classical theorem of Chudnovsky.
- **An elliptic certificate:** a direct algebraic construction of the Legendre relation using Stokes' theorem on two fixed pieces.
- **A conditional elliptic completeness theorem:** all polynomial relations among five specified elliptic periods, assuming the relevant algebraic-independence result in OpenAI's recent period manuscript.
- **A finite tensor criterion:** a sufficient condition, expressed through tensor powers and commutants, for constructing certificates of relations of bounded degree.
- **A precise obstruction:** why a basis of a lattice of relations need not generate the corresponding polynomial ideal.

The completeness statements concern the specified integral presentations and expressions explicitly reduced to them. The note records the classical inputs and the external arithmetic assumptions separately.

## Files

| File | Contents |
|---|---|
| [notes/first_results.pdf](notes/first_results.pdf) | The first research note, with definitions, statements, proofs, and references. |
| [src/first_results.tex](src/first_results.tex) | Complete LaTeX source of the note. |

## Research status

This is an ongoing investigation of the conjecture. The first note develops concrete examples and a criterion for extending the method; it does not claim a proof of the general Kontsevich–Zagier conjecture.

For comments, corrections, or collaboration, please contact me at [qft98romanov@gmail.com](mailto:qft98romanov@gmail.com).

## Starting references

- M. Kontsevich and D. Zagier, [*Periods*](https://people.mpim-bonn.mpg.de/zagier/files/periods/fulltext.pdf).
- OpenAI, [*Arithmetic tensor geometry*](https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/README.md), December 11, 2026 edition.
- OpenAI, [*Monodromy and algebraic relations among periods*](https://github.com/openai/math/blob/main/preprints/Monodromy-and-algebraic-relations-among-periods-December-11-2026/README.md), December 11, 2026 edition.

Further references are included in the research note.
