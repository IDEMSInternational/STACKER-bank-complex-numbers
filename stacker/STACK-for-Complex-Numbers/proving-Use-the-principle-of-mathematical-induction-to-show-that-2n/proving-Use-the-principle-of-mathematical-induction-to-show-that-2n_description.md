GOAL: The student completes an induction proof that 2^n < (n+2)! for all integers n >= 0.
DESCRIPTION: The question defines P(n): 2^n < (n+2)! and gives the proof with gaps.
- Base case: 2^0 = [ ] < [ ] = (0+2)!, then "P(0) is [true/false]".
- Induction step: (k+3)! = [ ]; then 2^(k+1) = [ ] < [ ] by the induction hypothesis; then "Therefore" [an inequality]; then "P(k+1) is [true/false]".
The algebraic boxes show syntax hints such as "(?)*(?)!", "?*(2)^?" and "? < ?".
STRUCTURE: Six trees, all shown at once. The two base-case boxes share a tree worth 0.5 each, and the second half is checked only if the first box is right. The pair 2·2^k < (k+3)(k+2)! works the same way.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The keys, all compared with AlgEquiv, are:
- base case: 1 and 2, then true;
- (k+3)! = (k+3)(k+2)!;
- 2^(k+1) = 2·2^k < (k+3)(k+2)!;
- the "Therefore" box: 2^(k+1) < (k+2)!;
- P(k+1): true.
FEEDBACK: There are only scores, no messages. The worked solution writes out the whole proof.
KEYWORDS: mathematical induction, factorials, powers of 2, inequalities, induction, proof, factorial, inequality, base case, inductive step, powers of two

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
