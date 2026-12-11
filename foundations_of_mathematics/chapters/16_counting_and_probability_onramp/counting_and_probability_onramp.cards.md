---
deck: Learning::foundations_of_mathematics
tags: [weave, ch16]
status: draft
---

Q: [Ch16 / Sets and Events] Why does the event "A or B" include outcomes that lie in both A and B?
A: An overlap outcome makes both parts true, so "at least one is true" holds, and the outcome belongs to $A \cup B$.
Extra: To exclude the overlap, ask for "exactly one", which is $(A \cup B)$ minus $(A \cap B)$.

---

Q: [Ch16 / Sets and Events] Roll one die. $A$ = "even", $B$ = "greater than 3". Which outcomes make "exactly one of A, B" true?
A: $\{2, 5\}$
Extra: $A \cup B = \{2,4,5,6\}$ minus $A \cap B = \{4,6\}$. Outcomes 4 and 6 make both parts true, so they drop out.

---

Q: [Ch16 / Sets and Events] Why must the sample space $S$ be fixed before you form the event "not A"?
A: The complement contains the outcomes of $S$ that lie outside $A$, so changing $S$ changes the complement.
Extra: Procedure: fix $S$, check outcomes one at a time, then combine sets.

---

Q: [Ch16 / Sets and Events] In if-then language, what must be shown to conclude $A = B$?
A: Both "if $x \in A$ then $x \in B$" and "if $x \in B$ then $x \in A$".
Extra: Each direction is one subset relation. Proving only one direction gives $A \subseteq B$, not equality.

---

Q: [Ch16 / Counting Ordered Choices] Why are successive stage counts multiplied rather than added?
A: Every choice at one stage branches into all the options at the next, so the number of tree leaves is the product.
Extra: This holds only when each stage's count is the same no matter what was chosen earlier.

---

Q: [Ch16 / Counting Ordered Choices] How many 4-digit codes use distinct digits 0–9 and have a nonzero first digit?
A: $9 \cdot 9 \cdot 8 \cdot 7 = 4536$
Extra: Filling the restricted first slot first keeps every later stage count fixed. The digit 0 becomes available again in slot 2.

---

Q: [Ch16 / Counting Ordered Choices] Evaluate $\frac{10!}{7!}$, and say why it is not $3!$.
A: $10 \cdot 9 \cdot 8 = 720$, found by cancelling the shared tail $7!$.
Extra: Factorials do not divide the way their arguments do. $3! = 6$ is a different number.

---

Q: [Ch16 / Counting Ordered Choices] Why does $0! = 1$ follow from the rule $n! = n \cdot (n-1)!$?
A: Put $n = 1$: $1! = 1 \cdot 0!$. Since $1! = 1$, this forces $0! = 1$.
Extra: This keeps $P(n,n) = \frac{n!}{0!} = n!$ consistent.

---

Q: [Ch16 / Counting Ordered Choices] Three-letter strings use the 26 letters. What condition decides between $26^3$ and $26 \cdot 25 \cdot 24$?
A: Whether letters may repeat: allowed gives $26^3$, and forbidden gives $26 \cdot 25 \cdot 24$.
Extra: With repeats allowed, each stage keeps all $n$ options. Without repeats, each stage loses one.

---

Q: [Ch16 / Ordered vs Unordered] From 10 people, compare choosing a president and a vice-president with choosing a 2-person committee.
A: Officers: $10 \cdot 9 = 90$. Committee: $\binom{10}{2} = 45$.
Extra: Distinct roles create order. Each committee appears as $2! = 2$ officer pairs.

---

Q: [Ch16 / Combinations] Why is the ordered count $P(n,k)$ divided by $k!$ to count combinations?
A: Each unordered group of $k$ items appears as exactly $k!$ different ordered lists.
Extra: Without the division, the count would overcount every group by a factor of $k!$.

---

Q: [Ch16 / Combinations] Why is $\binom{n}{k} = \binom{n}{n-k}$ true without any algebra?
A: Choosing $k$ items to take also chooses the $n-k$ items to leave, one-to-one.
Extra: For example, $\binom{10}{8} = \binom{10}{2} = 45$.

---

Q: [Ch16 / Binomial Theorem] Why is the coefficient of $a^{n-k}b^k$ in $(a+b)^n$ equal to $\binom{n}{k}$?
A: Each raw product comes from choosing which $k$ of the $n$ brackets supply $b$, and there are $\binom{n}{k}$ such choices.
Extra: The coefficient is a subset count of brackets.

---

Q: [Ch16 / Binomial Theorem] Find the coefficient of $x^3$ in $(2x - 3)^4$.
A: $-96$
Extra: The term is $\binom{4}{1}(2x)^3(-3)^1 = 4 \cdot 8 \cdot (-3)\,x^3$. The coefficient carries the numbers inside $a$ and $b$, including their signs.

---

Q: [Ch16 / Binomial Theorem] In counting terms, what does $x^2 + y^2$ leave out of $(x+y)^2$?
A: The cross term $2xy$, the $\binom{2}{1} = 2$ products in which exactly one bracket supplies $y$.
Extra: Check with $(1+1)^2 = 4$ against $1^2 + 1^2 = 2$.

---

Q: [Ch16 / Probability from Counting] When does $P(A) = \frac{n(A)}{n(S)}$ give the correct probability?
A: Only when every outcome in $S$ is equally likely, by symmetry or a stated assumption.
Extra: Listed outcomes are not automatically equally likely. Find the symmetry first.

---

Q: [Ch16 / Probability from Counting] Roll two dice. Why is $P(\text{sum} = 7)$ not $\frac{1}{11}$?
A: The 11 possible sums are not equally likely. Using the 36 equally likely ordered pairs gives $\frac{6}{36} = \frac{1}{6}$.
Extra: Pick the sample space whose outcomes have a symmetry argument, then count inside it.

---

Q: [Ch16 / Probability from Counting] Find $P(\text{at least one six})$ in 4 rolls of a fair die.
A: $1 - \left(\frac{5}{6}\right)^4 = \frac{671}{1296} \approx 0.518$
Extra: "At least one" has many cases, while its complement "none" is a single product.

---

Q: [Ch16 / Probability from Counting] Why does the addition rule subtract $P(A \cap B)$?
A: Overlap outcomes are counted once in $P(A)$ and again in $P(B)$, so one copy must be removed.
Extra: For disjoint events $P(A \cap B) = 0$, and the rule reduces to $P(A) + P(B)$.

---

Q: [Ch16 / Probability from Counting] A fair coin shows HHH. What is $P(\text{tails on flip 4})$, and why?
A: $\frac{1}{2}$, because HHHH and HHHT carry equal weight.
Extra: The coin has no memory, so tails is never "due".

---

Q: [Ch16 / Conditional Probability] Why does $P(A \mid B)$ divide $P(A \cap B)$ by $P(B)$?
A: Learning $B$ discards the outcomes outside $B$, and dividing by $P(B)$ rescales the remaining weights to total 1.
Extra: The definition requires $P(B) > 0$.

---

Q: [Ch16 / Conditional Probability] Roll one die. $A$ = "six", $B$ = "even". Compare $P(A \mid B)$ with $P(B \mid A)$.
A: $P(A \mid B) = \frac{1}{3}$, while $P(B \mid A) = 1$.
Extra: The overlap is the same, but the denominators differ. Ask "among which group?"

---

Q: [Ch16 / Conditional Probability] A disease has 1% prevalence, the test catches 99% of cases, and it gives 5% false positives. Find $P(\text{disease} \mid +)$.
A: $\frac{0.0099}{0.0099 + 0.0495} = \frac{1}{6} \approx 17\%$
Extra: With a rare condition, false alarms from the large healthy group outnumber true positives.

---

Q: [Ch16 / Conditional Probability] When is $P(A \cap B) = P(A)\,P(B)$ valid?
A: Only when $A$ and $B$ are independent. In general, $P(A \cap B) = P(B)\,P(A \mid B)$.
Extra: The general multiplication rule reduces to the simple product exactly when $P(A \mid B) = P(A)$.

---

Q: [Ch16 / Conditional Probability] Why are mutually exclusive events with positive probabilities always dependent?
A: $P(A \cap B) = 0$, but $P(A)\,P(B) > 0$, so the independence condition fails.
Extra: Learning $B$ forces $P(A \mid B) = 0 \neq P(A)$.

---

Q: [Ch16 / Conditional Probability] An urn holds 3 red and 2 blue balls. Draw 2 without replacement. Find $P(\text{same color})$ with a tree.
A: $\frac{3}{5}\cdot\frac{2}{4} + \frac{2}{5}\cdot\frac{1}{4} = \frac{2}{5}$
Extra: Multiply along a path and add across separate paths. Counting gives the same result: $\frac{\binom{3}{2} + \binom{2}{2}}{\binom{5}{2}} = \frac{4}{10}$.

---

Q: [Ch16 / Random Variables] For two dice with $X$ = sum, what are the inputs and outputs of the function $X$?
A: Inputs are outcomes (ordered pairs). Outputs are numbers (their sums).
Extra: Many outcomes share an output, so $P(X = 7)$ adds the weights of all pairs that map to 7.

---

Q: [Ch16 / Expected Value] Why are values weighted by probabilities in $E(X) = \sum x_i p_i$?
A: Over $N$ trials, $x_i$ occurs about $p_i N$ times, so the long-run average is about $\sum x_i p_i$.
Extra: This is why $E(X)$ is the number the long-run average approaches.

---

Q: [Ch16 / Expected Value] A ticket pays $100 with probability 0.01 and $0 otherwise. Compare $E(X)$ with the most likely payout.
A: $E(X) = \$1$, while the most likely payout is $0.
Extra: A rare but large value pulls $E(X)$ toward it, away from the most likely outcome.

---

Q: [Ch16 / Expected Value] What does $E(X) = 3.5$ for a fair die mean, given that 3.5 can never be rolled?
A: It is the average the results approach over many rolls, not a prediction for one roll.
Extra: $E(X)$ need not be a possible outcome.

---

Q: [Ch16 / Expected Value] Find the expected number of heads in 3 fair coin flips, using combinations.
A: $\frac{0\cdot1 + 1\cdot3 + 2\cdot3 + 3\cdot1}{8} = 1.5$
Extra: $P(X = k) = \frac{\binom{3}{k}}{8}$, because $\binom{3}{k}$ counts which flips land heads.

---

Q: [Ch16 / Expected Value] A table assigns probabilities 0.2, 0.3, and 0.4 to $X = 1, 2, 3$. Why can't $E(X)$ be computed from it?
A: The probabilities sum to 0.9, not 1, so the table is not a valid distribution.
Extra: Always check non-negativity and a total of 1 before weighting.
