---
deck: Learning::foundations_of_mathematics
tags: [weave, ch13]
status: draft
---

Q: [Ch13 / Exponential Growth and Decay] A table gives y = 3, 6, 12, 24 at x = 0, 1, 2, 3. Is the pattern linear or exponential, and what is the test?
A: Exponential. Each output is 2 times the previous one (constant ratio), while the differences 3, 6, 12 are not constant.
Extra: Constant difference means linear (add the same amount); constant ratio means exponential (multiply by the same factor).

---

Q: [Ch13 / Exponential Growth and Decay] Why does "grows 8% per year" give a constant ratio rather than a constant difference?
A: The 8% is taken from the current amount, so the amount gained changes every year while the ratio between years stays 1.08.
Extra: A percent of a changing quantity is a changing amount, which is why percent change always produces a constant ratio.

---

Q: [Ch13 / Exponential Growth and Decay] A quantity decays 5% per step. Why is the factor 0.95 and not 0.05?
A: 0.05 is the fraction lost. The factor is the fraction kept, 1 − 0.05 = 0.95.
Extra: Growth by r gives b = 1 + r; decay by r gives b = 1 − r.

---

Q: [Ch13 / Exponential Growth and Decay] For y = a·bˣ, you know y(1) = 6 and y(2) = 18. Find a and b.
A: b = 18/6 = 3, and a = y(0) = 6/3 = 2.
Extra: b is any output divided by the previous one; to get a, undo steps by dividing by b until you reach x = 0.

---

Q: [Ch13 / Exponential Growth and Decay] A drug has a half-life of 8 hours and you start with 100 mg. Write the amount after t hours.
A: A(t) = 100·(½)^(t/8)
Extra: The exponent is t divided by the period, so each full half-life contributes exactly one factor of ½.

---

Q: [Ch13 / Exponential Growth and Decay] Why is "exponential means fast growth" wrong?
A: Exponential is defined by a constant ratio, not by speed. A factor between 0 and 1 gives decay, and a factor just above 1 starts out slowly.
Extra: The defining feature is multiplying by the same factor each step, in either direction.

---

Q: [Ch13 / Logarithms as Inverse Exponentials] Evaluate log₉ 27.
A: 3/2
Extra: Log is an exponent: set 9^c = 27, rewrite both as powers of 3 (3^(2c) = 3³), so 2c = 3.

---

Q: [Ch13 / Logarithms as Inverse Exponentials] Why must the input of log_b be positive?
A: A positive base raised to any real exponent is positive, so no exponent can produce zero or a negative number.
Extra: The log is the exponent, so its input must be something an exponential can output.

---

Q: [Ch13 / Logarithms as Inverse Exponentials] Contrast log₂(1/8) with log₂(−8). Which is defined?
A: log₂(1/8) = −3 is defined; log₂(−8) is not.
Extra: Negative outputs are fine (inputs between 0 and 1), but negative inputs have no value.

---

Q: [Ch13 / Logarithms as Inverse Exponentials] Why does y = log_b x have the vertical asymptote x = 0?
A: It is the reflection of y = bˣ in the line y = x, which swaps the horizontal asymptote y = 0 into x = 0.
Extra: The exponential gets close to 0 but never reaches it, so the log gets very negative as x → 0⁺ but never reaches an input of 0.

---

Q: [Ch13 / Logarithms as Inverse Exponentials] Estimate log₂ 20 without a calculator by bracketing.
A: Between 4 and 5, and below 4.5, since 2⁴ = 16 < 20 < 32 = 2⁵ and 2^4.5 ≈ 22.6 > 20.
Extra: Bracket between two known powers of b, then test the half-step to narrow the interval.

---

Q: [Ch13 / Logarithms as Inverse Exponentials] Why can't you cancel "log" in log₂ 8 / log₂ 4 to get 8/4?
A: Log is a function name, not a multiplier. The ratio is 3/2, not 2.
Extra: log₂ 8 = 3 and log₂ 4 = 2, so the "common factor" idea gives a wrong answer.

---

Q: [Ch13 / Deriving the Log Laws] Starting from M = bᵐ and N = bⁿ, derive log_b(MN) = log_b M + log_b N.
A: MN = bᵐ·bⁿ = b^(m+n), so log_b(MN) = m + n = log_b M + log_b N.
Extra: Every log law is an exponent law read through "log = exponent".

---

Q: [Ch13 / Deriving the Log Laws] Why does log_b(M^p) = p·log_b M?
A: With M = bᵐ, M^p = (bᵐ)^p = b^(mp), so the exponent is mp = p·log_b M.
Extra: This is the power-of-a-power law, and it is the step that lets logs bring unknown exponents down.

---

Q: [Ch13 / Deriving the Log Laws] For base 10 and x = 1000, compute log(x²) and (log x)². What does the difference show?
A: log(x²) = log(10⁶) = 6, and (log x)² = 3² = 9. Only log(x²) equals 2·log x.
Extra: The exponent's position matters: it is inside the log for the power law, outside for a squared log.

---

Q: [Ch13 / Deriving the Log Laws] Disprove log₁₀(a + b) = log₁₀ a + log₁₀ b with a counterexample.
A: Take a = b = 1: log₁₀ 2 ≈ 0.301, but log₁₀ 1 + log₁₀ 1 = 0.
Extra: Log laws split only products, quotients, and powers, and log a + log b equals log(ab), not log(a + b).

---

Q: [Ch13 / Deriving the Log Laws] Condense 3·log₂ x + log₂ y − log₂ z into one log.
A: log₂(x³y / z)
Extra: Move coefficients into exponents first, then sums become products and differences become quotients (valid for x, y, z > 0).

---

Q: [Ch13 / Deriving the Log Laws] Why does log_b x = (log_c x)/(log_c b)?
A: Let y = log_b x, so bʸ = x. Taking log_c of both sides gives y·log_c b = log_c x, so y = log_c x / log_c b.
Extra: Requires b ≠ 1 so that log_c b ≠ 0 and the division is legal.

---

Q: [Ch13 / Solving Exponential and Log Equations] Solve 4^(x+1) = 8^(x−1) and name the method.
A: Match bases: 2^(2x+2) = 2^(3x−3), so 2x + 2 = 3x − 3 and x = 5.
Extra: When both sides are powers of one base, equal powers have equal exponents.

---

Q: [Ch13 / Solving Exponential and Log Equations] Solve 5·3ˣ = 40 exactly, then approximately.
A: Isolate: 3ˣ = 8, so x = log₃ 8 = ln 8 / ln 3 ≈ 1.89.
Extra: When bases cannot match, isolate the power first, then take logs of both sides.

---

Q: [Ch13 / Solving Exponential and Log Equations] In 2ˣ + 1 = 9, why is it wrong to take logs first and write x·log 2 = log 9?
A: log(2ˣ + 1) does not split into x·log 2. Isolate the power first: 2ˣ = 8, so x = 3.
Extra: The power law applies only to a power standing alone inside the log.

---

Q: [Ch13 / Solving Exponential and Log Equations] Solve 2ˣ = 3^(x−1) for x.
A: x = ln 3 / (ln 3 − ln 2) ≈ 2.71
Extra: Take logs, distribute (x·ln 2 = (x−1)·ln 3), collect the x terms, and factor out x.

---

Q: [Ch13 / Solving Exponential and Log Equations] Solve log₂ x + log₂(x − 2) = 3. Why is one root rejected?
A: x(x − 2) = 8 gives x = 4 or x = −2. Reject x = −2, because the original equation would need log₂(−2). So x = 4.
Extra: Merging logs can add invalid roots, so check the domain (x > 2) against the original equation.

---

Q: [Ch13 / Solving Exponential and Log Equations] Solve 4ˣ − 3·2ˣ − 4 = 0.
A: Let u = 2ˣ: u² − 3u − 4 = 0 gives u = 4 or u = −1. Reject u = −1, so 2ˣ = 4 and x = 2.
Extra: Since bˣ > 0 for any b > 0, any root with u ≤ 0 must be thrown out.

---

Q: [Ch13 / The Number e and the Natural Log] Why does (1 + 1/n)ⁿ level off near e instead of growing without bound as n increases?
A: Each of the n slices earns only 1/n of the rate, which cancels most of the gain from compounding more often.
Extra: More frequent compounding always increases the total, but the gains shrink toward the ceiling e^(rt).

---

Q: [Ch13 / The Number e and the Natural Log] A 100% annual rate runs for one year. Contrast annual compounding with continuous compounding.
A: Annual multiplies the amount by 2, and continuous multiplies it by e ≈ 2.718.
Extra: Continuous compounding is the upper limit that any finite compounding frequency approaches but never reaches.

---

Q: [Ch13 / The Number e and the Natural Log] $1000 grows at 6% compounded continuously for 5 years. What is the value?
A: A = 1000·e^(0.06·5) = 1000·e^0.3 ≈ $1,349.86
Extra: Use A = Pe^(rt), with r as the decimal rate and t in the same time unit.

---

Q: [Ch13 / The Number e and the Natural Log] Rewrite 5ᵗ with base e, and say why it works.
A: 5ᵗ = e^((ln 5)·t)
Extra: 5 = e^(ln 5), and a power of a power multiplies exponents.

---

Q: [Ch13 / The Number e and the Natural Log] A quantity grows as e^(0.035t). Find its doubling time and say why the formula has ln 2 in it.
A: t = ln 2 / 0.035 ≈ 19.8. Set e^(rt) = 2, and ln undoes e^(·), so rt = ln 2.
Extra: The doubling time ln 2 / r ≈ 0.693 / r does not depend on the starting amount.

---

Q: [Ch13 / The Number e and the Natural Log] Using logs, find the exact doubling time of 1.07ᵗ = 2.
A: t = ln 2 / ln 1.07 ≈ 10.2
Extra: This is the gap left open by the exponential-growth unit: the unknown is in the exponent, and the log is the inverse that brings it down.
