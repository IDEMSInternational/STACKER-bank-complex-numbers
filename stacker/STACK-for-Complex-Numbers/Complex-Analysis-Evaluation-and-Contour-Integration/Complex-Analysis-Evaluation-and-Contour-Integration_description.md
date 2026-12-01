GOAL: The student finds the residues of a function with two simple poles on the imaginary axis and uses the residue theorem on a circle holding both poles and on a small circle around one.
DESCRIPTION: Given f(z) = (numerator)/((z - z0)(z + z0)) with z0 a multiple of i, the student enters (a) the residue at z0 and at -z0, (b) the integral of f round |z| = |z0| + 2 and round a small circle |z - z0| = r. Four algebraic boxes.
STRUCTURE: Two parts shown together; the two integrals are also checked against 2πi times the student's own residues.
RANDOMIZATION: z0 = i times an integer from -6 to 6. The numerator is drawn from seven forms (quadratics, linear, exponentials such as e^(ab z+ac), z e^z, z e^(z^2)) with ab from -5 to 5 (not 0), ac from -3 to 3 (not 0), aa from -1 to 1. The small radius is a fraction from 1/6 to 5/6.
ANSWER TESTS: Residues by algebraic equivalence. Large circle: 2πi times the sum of the residues. Small circle: 2πi times the residue at z0. Any equivalent form.
FEEDBACK: A wrong residue gets "Check that you have clearly identified the order of the pole". An integral equal to 2πi times the student's own (wrong) residues gets 0.8 with a message that the theorem was applied correctly but the residues were wrong. The worked solution computes each residue as a limit and applies the residue theorem; penalty 0.1.
KEYWORDS: simple poles; residues; Cauchy residue theorem; contour integrals over circles, residue, simple pole, residue theorem, contour integral, circle, complex analysis

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
