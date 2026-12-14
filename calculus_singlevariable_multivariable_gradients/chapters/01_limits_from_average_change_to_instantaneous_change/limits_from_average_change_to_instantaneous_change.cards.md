---
deck: Learning::calculus_singlevariable_multivariable_gradients
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Speedometer problem] Why does the average rate over $[t,t+h]$ move toward the speed at time $t$ as $h$ shrinks?
A: A shorter window depends less on later, faster moments, so the average is increasingly set by the motion at the start.
Extra: Causal chain: shorter window → less influence from later motion → average approaches the starting speed.

---

Q: [Ch1 / Speedometer problem] Why can't you get instantaneous speed by setting $h=0$ in $\frac{s(t+h)-s(t)}{h}$?
A: At $h=0$ it becomes $0\text{ m}\div 0\text{ s}=0/0$, where any number would "work", so it settles nothing.
Extra: Instantaneous speed is what the averages over $h>0$ settle toward. Only the zero-length average is $0/0$.

---

Q: [Ch1 / Speedometer problem] For $s(t)=t^2$, what does $\frac{s(t+h)-s(t)}{h}$ simplify to, and what does it settle toward?
A: It simplifies to $2t+h$ and settles toward $2t$.
Extra: Cancelling the common factor $h$ is the step that removes the $0/0$.

---

Q: [Ch1 / Speedometer problem] After simplifying to $2t+h$, why is "settles toward $2t$" proved rather than just suggested by a table?
A: The gap above $2t$ is exactly $h$, which can be made as small as you like.
Extra: A table samples a few values. An exact gap formula covers every small $h$.

---

Q: [Ch1 / Speedometer → gradient preview] How do you extend the shrinking-window recipe to $f(x,y)$?
A: Nudge one input, hold the others fixed, and see what the average rate settles toward. This gives one settled rate per input.
Extra: This is the preview of the gradient: a collection of single-input rates.

---

Q: [Ch1 / Speedometer problem] Misconception check: "The limit is the value you get by plugging in $h=0$." Why is this wrong?
A: The limit describes behavior near $h=0$, not at it. The unsimplified average is $0/0$ at $h=0$, yet the limit still exists.
Extra: A limit and a plugged-in value can differ, or the plugged-in value can fail to exist.

---

Q: [Ch1 / Algebraic limits] You plug in $x=a$ and get a number over a nonzero denominator. What does that tell you?
A: You are done, because that number is the limit.
Extra: This is why "plug in first" is always step one.

---

Q: [Ch1 / Algebraic limits] You plug in and get $\frac00$. How do you choose the simplification tool?
A: Choose by shape. Polynomial → factor. Square root → conjugate. Fraction inside a fraction → common denominator.
Extra: $\frac00$ means "simplify, don't conclude."

---

Q: [Ch1 / Algebraic limits] You plug in and get nonzero over $0$. What do you conclude?
A: There is no limit as a number, so stop simplifying.
Extra: Contrast with $\frac00$, which is undecided, not a verdict.

---

Q: [Ch1 / Algebraic limits] Both $\frac{5(x-1)}{x-1}$ and $\frac{(x-1)^2}{x-1}$ give $\frac00$ at $x=1$. What are their limits, and what does this show?
A: The limits are $5$ and $0$ respectively, so $\frac00$ carries no information about the limit.
Extra: This refutes the trap "$\frac00$ means the limit does not exist."

---

Q: [Ch1 / Algebraic limits] Why is cancelling a common factor legal when computing a limit, even though it changes the function?
A: Cancellation changes the function only at $x=a$, and a limit ignores what happens at $x=a$.
Extra: Boundary: only cancel *factors* that multiply the entire top and the entire bottom.

---

Q: [Ch1 / Algebraic limits] Why can't you cancel $x^2$ against $x$ in $\frac{x^2-4}{x-2}$?
A: They are terms inside sums, not factors of the whole numerator and denominator.
Extra: Test $x=3$: the true value is $5$, while the bad cancellation gives $0.5$.

---

Q: [Ch1 / Algebraic limits] What does $\frac{3-x}{x-3}$ simplify to, and which sign trap does it illustrate?
A: It simplifies to $-1$, because $3-x=-(x-3)$. The trap is missing the sign flip.
Extra: Rewrite one factor as the negative of the other before cancelling.

---

Q: [Ch1 / Algebraic limits] Why does multiplying top and bottom by a conjugate not change the expression?
A: You multiply by the same nonzero quantity on top and bottom, which equals multiplying by $1$.
Extra: This legal basis is what makes the conjugate trick a valid step.

---

Q: [Ch1 / Algebraic limits] What role should a table of values play when evaluating a limit?
A: Use it to check algebra, not to replace it.
Extra: A table suggests a limit but never proves it.

---

Q: [Ch1 / Epsilon-delta] In the closeness game, who supplies $\varepsilon$, who supplies $\delta$, and what does each measure?
A: The challenger supplies $\varepsilon$, the allowed output error. You reply with $\delta$, the input closeness that guarantees it.
Extra: $\delta$ is a *reply* to $\varepsilon$, not a fixed constant.

---

Q: [Ch1 / Epsilon-delta] What happens to $\delta$ when the challenger makes $\varepsilon$ stricter?
A: You usually need a smaller $\delta$.
Extra: Constant functions are the special case where any $\delta$ works.

---

Q: [Ch1 / Epsilon-delta] For $f(x)=3x-1$ with limit $5$ at $x=2$ and $\varepsilon=0.03$, what $\delta$ works?
A: $\delta=0.01$, which is $\varepsilon/|m|$ with $m=3$.
Extra: $|f(x)-5|=3|x-2|$, so the input error is scaled by $|m|$.

---

Q: [Ch1 / Epsilon-delta] Why does the definition require $0<|x-a|<\delta$ rather than $|x-a|<\delta$?
A: The inequality $0<|x-a|$ excludes $x=a$ itself, because a limit ignores the value at $a$.
Extra: This is exactly why continuity needs a separate condition linking limit and value.

---

Q: [Ch1 / Epsilon-delta] Misconception check: "The $\varepsilon$-$\delta$ definition tells you what the limit is." What does it actually do?
A: It tests a proposed limit and does not find one.
Extra: You find candidates by algebra or tables, then verify them with the game.

---

Q: [Ch1 / Epsilon-delta] Why is passing a few tolerances not enough to establish a limit?
A: The limit must survive every $\varepsilon>0$, including ones smaller than any you tried.
Extra: One-line recall: any tolerance, some window, every nearby input except the point itself.

---

Q: [Ch1 / Epsilon-delta] How does the game show that a limit does not exist?
A: Outputs stay far apart in every input window, so some $\varepsilon$ can never be met.
Extra: For $|x|/x$ at $0$, outputs are $-1$ and $+1$ in every window, so the challenger wins.

---

Q: [Ch1 / Epsilon-delta] When the function has a non-constant multiplier (like an $x$ factor), what must you do before choosing $\delta$?
A: Bound the multiplier near $a$ first, then choose $\delta$.
Extra: A line has a fixed scaling $|m|$. A varying multiplier has no fixed scaling until you cap it.

---

Q: [Ch1 / Limit laws] In a limit-law proof, why is $\delta$ taken as the minimum of the pieces' closenesses?
A: Each piece needs its own closeness, and one $\delta$ must satisfy all of them, so the smallest rules.
Extra: For $n\to\infty$ the analogue is $N=\max$ of the cutoffs.

---

Q: [Ch1 / Limit laws] Why is each piece given half the error budget when proving the sum law?
A: Errors add under sums (the triangle inequality), so two pieces each within $\varepsilon/2$ total at most $\varepsilon$.
Extra: Products and quotients need more careful budgeting, but the logic of splitting the budget is the same.

---

Q: [Ch1 / Limit laws] The sum, product, and quotient laws need both limits to exist. If one fails to exist, what can you say about the combined limit?
A: The laws say nothing, and the combined limit may still exist.
Extra: Illustrative example (mine, not from the unit): $\frac1x+\left(-\frac1x\right)=0$, though neither piece has a limit at $0$.

---

Q: [Ch1 / Limit laws] The quotient law fails when the denominator's limit is $0$. What should you do instead?
A: Simplify first. The result can be a number or no limit at all.
Extra: This links back to the factor-and-cancel tools for the $\frac00$ case.

---

Q: [Ch1 / One-sided limits] When does a two-sided limit exist in terms of one-sided limits?
A: Exactly when both one-sided limits exist and are equal.
Extra: For $|x|/x$ the left side gives $-1$ and the right gives $+1$, so the two-sided game cannot be won.

---

Q: [Ch1 / Limits at infinity] What is the standard method for computing a limit as $n\to\infty$ of a ratio of polynomials in $n$, and which basic limits does it rely on?
A: Divide through by the highest power of $n$, using $1/n\to 0$.
Extra: The geometric facts also apply: $r^n\to 0$ when $|r|<1$, and this fails when $|r|\ge 1$.

---

Q: [Ch1 / Limits at infinity → area] What does $\tfrac16\left(1+\tfrac1n\right)\left(2+\tfrac1n\right)$ settle toward, and what does the answer mean?
A: It settles toward $\tfrac13$, the exact area under $y=x^2$ on $[0,1]$.
Extra: Each factor settles by the limit laws, so the settled product is the area.

---

Q: [Ch1 / Limits at infinity] Why is "$\infty/\infty$" not a valid value?
A: $\infty$ is not a number. $n\to\infty$ describes a process, so "$\infty/\infty$" has no fixed value.
Extra: Handle such forms by dividing through by the highest power of $n$ and applying the laws.

---

Q: [Ch1 / Continuity] What are the three conditions for $f$ to be continuous at $a$?
A: $f(a)$ exists, $\lim_{x\to a}f(x)$ exists, and the two are equal.
Extra: In words: the value approached is the value taken.

---

Q: [Ch1 / Continuity] Why is the "limit equals value" condition separate from "limit exists"?
A: The limit ignores $x=a$ itself, so a limit can exist while the value at $a$ is missing or wrong.
Extra: Counterexample to "limit exists ⇒ continuous": $f(3)=5$ with limit $6$.

---

Q: [Ch1 / Continuity] Name the three kinds of break and what defines each.
A: Removable: finite limit, wrong or missing value. Jump: finite one-sided limits that disagree. Infinite: outputs unbounded.
Extra: Each continuity condition blocks one failure: missing point, disagreeing or unbounded sides, lone misplaced dot.

---

Q: [Ch1 / Continuity] Why is only a removable break repairable?
A: Only a removable break has a finite limit to use as the new value.
Extra: Jump and infinite breaks have no single finite limit to assign.

---

Q: [Ch1 / Continuity] Misconception check: "$1/x$ is a discontinuous function." Why is this wrong?
A: It is continuous at every point of its domain, and its infinite break is at $x=0$, which is not an input.
Extra: Continuity is a pointwise property of inputs the function actually accepts.

---

Q: [Ch1 / Continuity] Why is a composition of continuous functions continuous?
A: Tolerance passes backward: the outer function's $\delta$ becomes the tolerance for the inner function.
Extra: This is the same game played twice in sequence.

---

Q: [Ch1 / Continuity → derivative] Why does the next unit's secant-slope limit depend on continuity?
A: Secant slopes are average rates over shrinking intervals, and their settling relies on outputs behaving smoothly, which continuity guarantees.
Extra: Continuity is local: it says nothing about behavior far from $a$.
