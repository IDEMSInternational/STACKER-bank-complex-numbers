GOAL: The student classifies functions as analytic, entire or bounded, and finds which step of the proof of Liouville's theorem fails when one hypothesis is dropped.
DESCRIPTION: The question states Liouville's theorem (a bounded entire function is constant) and gives a six-step proof using Cauchy's integral formula for derivatives and the estimate |f^(k)(z0)| <= k! M / r^k. Then:
(a) for f analytic but not entire, the student ticks which of five statements must be true (checkbox);
(b) a table of eight functions, each with true/false boxes for analytic, entire and bounded (24 boolean boxes): sin z on C, 1/(z-k) on C\{k}, 1/(z-k) outside the disc |z-k| < 1, |z|, z^3 - 4z^2 + 3z - 1, e^(1/z) on C\{0}, the constant 1, and e^(iz) for real z;
(c), (d) and (e) ask for the number of the step that fails if f is bounded but not analytic, if f is analytic and bounded but not entire, and if f is entire but not bounded (algebraic boxes).
STRUCTURE: There are thirteen independent trees, all shown at once: one for each table row (its three boxes marked together, all or nothing), one for the checkbox, and one for each step number.
RANDOMIZATION: Only the order of the five checkbox statements is shuffled; everything else is fixed.
ANSWER TESTS: (a) Exactly "it is continuous" and "its domain is not the entire complex plane".
(b) Each row is right only if all three boxes match (analytic, entire, bounded):
- sin z: T, T, F
- 1/(z-k) on C\{k}: T, F, F
- 1/(z-k) outside the disc: T, F, T
- |z|: F, F, F
- the cubic: T, T, F
- e^(1/z): T, F, F
- 1: T, T, T
- e^(iz) on R: T, F, T
(c) Step 1. (d) Step 6. (e) Step 3. Equivalent forms are accepted.
FEEDBACK: Each table row and each step number shows the same explanation whether the answer is right or wrong. Examples: sin z is entire but unbounded; |z| is not analytic; 1/(z-k) is bounded once a disc around k is removed; step 6 needs r to grow without limit; the bound is used in step 3; step 1 needs analyticity. The checkbox explains every statement, but only when the answer is wrong. There is no worked solution.
KEYWORDS: analytic and entire functions; bounded functions; singularities; Liouville's theorem; Cauchy's integral formula for derivatives; estimating contour integrals, Liouville theorem, entire function, analytic, bounded, constant function, proof, Cauchy integral formula, singularity, property table

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
