GOAL: The student finds the gradient of a monomial scalar field and then its Laplacian as the divergence of that gradient.
DESCRIPTION: The text recalls that the Laplacian is div(grad f) = f_xx + f_yy + f_zz, gives f = c x^b y^a z^c with numbers filled in, and asks for the three components of the gradient (three algebraic boxes), then, labelled b), the divergence of the gradient (one algebraic box).
STRUCTURE: Two parts shown together; the Laplacian part is marked against the student's own gradient as well as against the right answer.
RANDOMIZATION: a from {-1, 0, 1, 2, 3} (0 removes y), b from 1 to 5, c from 1 to 10; c is both the coefficient and the power of z.
ANSWER TESTS: Gradient: all three components right together, any equivalent form. Laplacian: any form equivalent to the sum of the second partials.
FEEDBACK: The Laplacian gets full marks if it matches the divergence of the student's own gradient, or the right value with a wrong gradient. When it is wrong, the feedback prints the student's answer and the divergence of their own gradient without words. The worked solution shows the gradient and the unfactored divergence; penalty 0.1.
KEYWORDS: partial derivatives; second partial derivatives; gradient; divergence; Laplacian, Laplacian, gradient, divergence, scalar field, second derivative, partial derivative, monomial

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
