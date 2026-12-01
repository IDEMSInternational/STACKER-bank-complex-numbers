GOAL: The student computes the gradient of a monomial scalar field, then the divergence and the curl of that gradient.
DESCRIPTION: Given f = c x^b y^a z^c with numbers filled in, the student enters (a) the three components of grad f, (b) div(grad f), (c) the three components of curl(grad f). Seven algebraic boxes.
STRUCTURE: Three parts shown together; parts b and c are marked against the student's own gradient as well as the right answer.
RANDOMIZATION: a from {-1, 0, 1, 2, 3} (0 removes y), b from 1 to 5, c from 1 to 10 (both the coefficient and the power of z).
ANSWER TESTS: Gradient: all three partials right together. Divergence: any form equivalent to the sum of second partials. Curl: the zero vector. Algebraic equivalence.
FEEDBACK: Part b gives full marks for the divergence of the student's own gradient, or for the right divergence with a wrong gradient ("Hmm, how did this happen?"); part c likewise for the curl. A wrong part b prints the student's answer and the divergence of their gradient with no words. The worked solution gives the gradient, the divergence and states the curl is zero; penalty 0.1.
KEYWORDS: partial derivatives; gradient; divergence; curl; curl of a gradient is zero, gradient, divergence, curl, Laplacian, scalar field, partial derivative, vector calculus

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
