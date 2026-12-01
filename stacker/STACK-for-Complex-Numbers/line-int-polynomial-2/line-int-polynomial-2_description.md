GOAL: The student evaluates the integral of a linear function of z along a parametrised curve: substitute z(t), differentiate z(t), then integrate in t.
DESCRIPTION: The question gives f(z) = pz + q and a curve x(t) = a t^2 + q t, y(t) = p t + d for ll <= t <= ul. The student enters f(z(t)), then z'(t), then the value of the integral from ll to ul of f(z(t)) z'(t) dt, each in an algebraic box. The value is a complex number.
STRUCTURE: Three parts shown at once, each with its own tree. Part 3 is marked against the key and also against the integral of the student's own product `ans1*ans2` (follow-through).
RANDOMIZATION: `aa` is -1, 0 or 1. `ab` is a nonzero integer from -5 to 5. `ac` is a nonzero integer from -3 to 3. `ad` is 1 to 5. The lower limit `ll` is -2 to 2 and the upper limit `ul` is 1 to 3 above it.
ANSWER TESTS: Part 1: `f_zt`. Part 2: `dzt` = x'(t) + i y'(t). Part 3: `ta3`, the exact integral. Each in any equivalent form, with floats refused.
FEEDBACK: A wrong part 1 is reminded that z = x + iy with the given x(t) and y(t). A wrong part 2 is shown z(t) and z'(t), which gives the answer away. Part 3 has three outcomes. A value that equals the integral of the student's own wrong product gets 0.5 and a message saying so. A value that matches neither gets 0 and "check your steps". A value that matches the key but not the student's own product also gets 0. The worked solution writes out the integrand and its integral.
KEYWORDS: complex line integrals, parametrisation of curves, derivative of z(t), definite integrals, complex arithmetic, contour integral, line integral, parametrisation, complex function, derivative, definite integral, curve

<!-- written from the question by Claude Opus, 2026-11-28; edit it and the build keeps your text -->
