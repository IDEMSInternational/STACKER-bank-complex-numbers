GOAL: The student reads a proof of Cauchy's integral formula and decides whether it is correct or which step first goes wrong.
DESCRIPTION: The statement f(z0) = (1/2πi)∮ f(z)/(z-z0) dz is followed by a 14-step proof: shrink C to a small circle C0, split the integrand as f(z0)/(z-z0) + (f(z)-f(z0))/(z-z0), parametrise C0 as z0 + r e^(2it) for t in [0, π] to get 2πi, then bound the second integral by continuity and the ML inequality. The student types 0 if the proof is correct, or the number of the first flawed step, and writes a short note explaining the answer.
STRUCTURE: One marked answer and one unmarked notes box, shown together.
RANDOMIZATION: None: the values are fixed. The note "Substitutions: [2, 3]" suggests this is one of several versions made from a template with some steps swapped.
ANSWER TESTS: The proof is correct (the parametrisation with e^(2it) over [0, π] still goes round once), so the right answer is the string "0".
FEEDBACK: "Yes, this proof is correct." for 0; any other entry gets 0 marks and "No, this proof in fact is correct." No worked solution; penalty 0.1.
KEYWORDS: Cauchy's integral formula; deformation of contours; parametrising a circle; continuity; ML inequality, Cauchy integral formula, proof checking, flawed step, contour deformation, ML estimate, parametrisation, continuity

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
