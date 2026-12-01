GOAL: (none)
Source: complex-numbers/top/STACK-for-Complex-Numbers/Evaluating-Complex-Integral-Using-Argument-Principle.xml (not stated)

DESCRIPTION: 4 parts: (1) one algebraic box; (2) one numerical box; (3) one numerical box; (4) one algebraic box. Its values are drawn at random, so each student gets their own. A worked solution is shown after the attempt.

STRUCTURE: Numbered parts:
(1) 
(2) 
(3) 
(4) 

RANDOMIZATION: - r: integer 2..7 step 1
- z1: integer -4..4, not r
- z2: integer 7..12, not r
- z3: -rand_with_prohib(1,3,[r])*%i
- a1: integer 1..4 step 1
- b1: integer 1..4 step 1
- a2: integer 1..4 step 1
- b2: integer 1..3 step 1
- z6: -rand_with_prohib(4,8,[r])*%i
- expo1: integer 4..6 step 1
- expo2: integer 2..4 step 1
- expo3: integer 6..9 step 1
- expo4: integer 4..9 step 1

ANSWER TESTS: Part 1: algebraic answer box; counts as right: any equivalent form; right answer 2*%pi*%i*(n0-np)
Part 2: numerical answer box; counts as right: any equivalent form; right answer count_z1 + count_z2 + count_z3
Part 3: numerical answer box; counts as right: any equivalent form; right answer count_z4 + count_z5 + count_z3p +count_z6
Part 4: algebraic answer box; counts as right: any equivalent form; right answer 2*%pi*%i*(n0-np)

FEEDBACK: Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
