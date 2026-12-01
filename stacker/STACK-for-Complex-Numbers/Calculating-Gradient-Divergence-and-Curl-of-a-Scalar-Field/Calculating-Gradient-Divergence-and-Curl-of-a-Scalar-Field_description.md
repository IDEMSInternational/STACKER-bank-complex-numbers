GOAL: The student computes the gradient of a scalar field, then the divergence and the curl of that gradient.
DESCRIPTION: Given f = c x^b e^(a y z) with numbers filled in, the student enters (a) the three components of grad f in three boxes, (b) div(grad f) in one box, (c) the three components of curl(grad f) in three boxes. All boxes take algebraic expressions.
STRUCTURE: Three parts shown together. Parts b and c are marked against the student's own gradient from part a as well as against the right answer.
RANDOMIZATION: a is drawn from {-1, 0, 1, 2, 3}, b from 1 to 5, c from 1 to 10. When a = 0 the field depends on x alone.
ANSWER TESTS: Part a: the list of the three partial derivatives, all three right together, by algebraic equivalence. Part b: the sum of second partials (any equivalent form). Part c: the zero vector, all three components together.
FEEDBACK: Part b gives full marks if the divergence matches the divergence of the student's own gradient, and also if it matches the right divergence even though the gradient was wrong ("Hmm, how did this happen?"). Part c works the same way with the curl. When part b is wrong, the feedback prints the student's answer and the divergence of their own gradient with no words. The worked solution gives the gradient, the divergence unfactored, and states the curl is zero; penalty 0.1.
KEYWORDS: partial derivatives; gradient; divergence; curl; curl of a gradient is zero, gradient, divergence, curl, Laplacian, scalar field, partial derivative, vector calculus, exponential

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
