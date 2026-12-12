## Readiness Gate: Unaided Mixed Practice

Every earlier unit told you which tool to use. This one does not. Here you meet unlabeled problems on a blank page, choose a tool, solve, and verify. It is the last unit of Chapter 0, so it checks that your foundations are ready before Chapter 1 begins.

### Advance Organizer

**Where you are.** You now own a toolbox: equation-solving, geometry, trigonometry, functions and notation. Chapter 1 will ask you to combine these tools in new settings. Combining them only works if you can choose them yourself.

**One-sentence refreshers of the tools you will need:**

| Unit | The tool in one sentence |
| --- | --- |
| ch00.it05 | Two equations with two unknowns have one pair of values that makes both true, found by substitution or elimination. |
| ch00.it07 | Cosine and sine give the horizontal and vertical position of the point at a given angle on the unit circle (radius 1). |
| ch00.it08 | A quadratic equation can be solved by factoring or by the quadratic formula, and the discriminant $b^2 - 4ac$ tells you how many solutions to expect. |
| ch00.it09 | A function is an input-output rule, and composition feeds one rule's output into another, with the order mattering. |
| ch00.it10 | Subscripts name items in a list, and $\Sigma$ means "add up the listed terms." |
| ch00.it11 | You can prove a general claim with symbols, refute one with a counterexample, and the converse of "if P then Q" is "if Q then P." |

**The problem this unit solves.** Understanding a solution when you read it is a different skill from producing one. This unit introduces two skills that close that gap:

- **Method selection:** reading the cues in a problem (what is unknown, how many conditions, what shape the expressions have) and matching them to a tool you already own.
- **Self-checking:** testing your answer against the *original* conditions of the problem, not against your own earlier steps, before you call it finished.

### Entry Prediction

> [!question] Entry Prediction  
> Suppose you read a fully worked solution to $x^2 - 5x + 6 = 0$, and every line made sense. Tomorrow a page shows $x^2 - 4x + 1 = 0$ with no title telling you what kind of problem it is.
>
> Commit to answers before opening the check:
>
> 1. What decision must you make tomorrow that the worked solution never asked of you?
> 2. Will you succeed? Say yes or no, and give one reason.

> [!check]- Answer & Why
>
> 1. **Choosing the method.** In a worked solution, someone else already made the first and most important decision. When you read, you only verify that each line follows from the one before. When you produce, you must look at the bare problem and decide what to do first.
> 2. Whatever you committed to, notice the trap. If you memorized "find two numbers that multiply to 6 and add to $-5$" as a *procedure*, it breaks tomorrow, because $x^2 - 4x + 1$ has no such integer pair. Only someone who chose factoring *because of a cue* knows to switch tools when the cue is missing. [Inference] Most learners overestimate their success here, because reading a correct solution feels the same as knowing it.

### Concrete-to-Abstract Model

**Grounded case.** Two numbers $x$ and $y$ add up to 5, and $x$ is 1 more than $y$. Written as equations:

$$
x + y = 5, \qquad x - y = 1.
$$

Each equation is a line (every point on it is a pair that satisfies that equation). A pair satisfying both conditions must lie on both lines, so it is where they cross.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 290 230" width="380" role="img" aria-label="(svg_diagram) Two lines crossing at the point (3, 2)">  
<title>(svg_diagram) The lines x + y = 5 (solid) and x − y = 1 (dashed) cross at (3, 2)</title>  
<line x1="40" y1="200" x2="255" y2="200" stroke="currentColor" stroke-width="1.5" />  
<line x1="40" y1="200" x2="40" y2="15" stroke="currentColor" stroke-width="1.5" />  
<text x="262" y="204" font-size="12" fill="currentColor">x</text>  
<text x="44" y="14" font-size="12" fill="currentColor">y</text>  
<g font-size="10" fill="currentColor" text-anchor="middle">  
<text x="70" y="214">1</text><text x="100" y="214">2</text><text x="130" y="214">3</text><text x="160" y="214">4</text><text x="190" y="214">5</text><text x="220" y="214">6</text>  
</g>  
<g font-size="10" fill="currentColor" text-anchor="end">  
<text x="35" y="173">1</text><text x="35" y="143">2</text><text x="35" y="113">3</text><text x="35" y="83">4</text><text x="35" y="53">5</text>  
</g>  
<line x1="40" y1="50" x2="190" y2="200" stroke="currentColor" stroke-width="2" />  
<line x1="70" y1="200" x2="220" y2="50" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<circle cx="130" cy="140" r="4" fill="currentColor" />  
<text x="142" y="168" font-size="12" fill="currentColor">(3, 2)</text>  
<text x="52" y="40" font-size="11" fill="currentColor">x + y = 5</text>  
<text x="226" y="46" font-size="11" fill="currentColor">x − y = 1</text>  
</svg>

**Solving it.** Adding the two equations cancels $y$: $2x = 6$, so $x = 3$, and then $y = 2$.

**Checking it.** Substitute into the **original** equations, not into your derived line $2x = 6$:

- $3 + 2 = 5$ ✓
- $3 - 2 = 1$ ✓

**Choosing the method.** The diagram below is the decision structure for this chapter's tools. Each branch starts from something you can *see* in the problem.

```mermaid
flowchart TD
  A[Read the problem - what is unknown and what is given] --> B{What shape is it}
  B -->|Two equations and two unknowns| C{Is one unknown already alone or has coefficient 1}
  C -->|Yes| D[Substitution]
  C -->|No| E[Elimination - add or subtract to cancel one unknown]
  B -->|One unknown with a squared term| F[Compute the discriminant first]
  F -->|Negative| G[No solution among the numbers you know]
  F -->|Zero or positive| H{Do integer factors fit}
  H -->|Yes| I[Factor then zero-product property]
  H -->|No or unsure| J[Quadratic formula]
  B -->|Two points and how far apart| K[Pythagorean theorem]
  B -->|Angle given and position wanted| L[Cosine and sine key values]
  B -->|One rule feeding another| M[Composition - inside rule first]
  B -->|A claim of the form if P then Q| N{Do you think it is true}
  N -->|Probably false| O[Search for a counterexample]
  N -->|Probably true| P[General argument with symbols]
  D --> Q[Check in the ORIGINAL conditions]
  E --> Q
  G --> Q
  I --> Q
  J --> Q
  K --> Q
  L --> Q
  M --> Q
  O --> Q
  P --> Q
```

**The invariant.** A solution is a thing that satisfies *every original condition*. The self-check tests exactly that, and nothing in your own working can substitute for it.

### Worked -> Faded Practice + Misconception Repair

**Worked example (every decision shown).** Problem as it appears on the page: *Find all $x$ with $x^2 - 5x + 6 = 0$.*

1. **Read the cues.** There is one unknown, it appears squared, and one side is 0. *Why this matters:* that combination is the signature of a quadratic, so the quadratic toolkit applies.
2. **Predict before solving.** The discriminant is $(-5)^2 - 4(1)(6) = 25 - 24 = 1$. *Why:* a positive discriminant promises exactly two different solutions. Now you have something to check against later.
3. **Choose between factoring and the formula.** Look for two integers that multiply to $6$ and add to $-5$. The pair $-2$ and $-3$ works. *Why:* when such a pair exists, factoring is the shortest route.
4. **Solve.** $(x-2)(x-3) = 0$. By the zero-product property, $x = 2$ or $x = 3$.
5. **Self-check, three ways.**
   - *Original equation:* $2^2 - 10 + 6 = 0$ ✓ and $3^2 - 15 + 6 = 0$ ✓.
   - *Count:* two solutions, as the discriminant predicted ✓.
   - *Second route:* the formula gives $x = \frac{5 \pm 1}{2} = 3$ or $2$ ✓.

**Faded step (you finish it).**

> [!question] Faded Practice  
> Find all $x$ with $x^2 - 4x + 1 = 0$. The first step is done for you:
>
> 1. *Cues:* one unknown, squared, equal to 0, so this is a quadratic. ✔
> 2. Compute the discriminant. How many solutions should you expect?
> 3. Does an integer pair multiply to $1$ and add to $-4$? Based on that, which method do you use?
> 4. Solve.
> 5. Check one solution by substituting it into the original equation.

> [!check]- Answer & Why  
> 2. $(-4)^2 - 4(1)(1) = 16 - 4 = 12 > 0$, so expect **two** different solutions.  
> 3. The only integer pairs multiplying to $1$ are $1 \cdot 1$ and $(-1)(-1)$, which add to $2$ and $-2$, never $-4$. Factoring with integers fails, so use the **quadratic formula**.  
> 4. $x = \frac{4 \pm \sqrt{12}}{2} = \frac{4 \pm 2\sqrt{3}}{2} = 2 \pm \sqrt{3}$.  
> 5. For $x = 2 + \sqrt{3}$: $x^2 = 7 + 4\sqrt{3}$, and $-4x = -8 - 4\sqrt{3}$. So $x^2 - 4x + 1 = (7 + 4\sqrt{3}) + (-8 - 4\sqrt{3}) + 1 = 0$ ✓.
>
> *Why this is the point of the exercise:* the move that worked in the example (factoring) was wrong here, and only the cue check in step 3 told you so.

**Misconception repair.**

> [!warning] Misconception: "If I can follow a worked solution, I can produce it myself."  
> **Refutation.** A worked solution presents the steps *after* the method has been chosen and the dead ends removed. Reading it exercises only one skill, checking that each line follows from the last. Producing it also requires choosing the first move from cues alone, and abandoning a move that fails, as factoring did above.
>
> [Inference] The reason this misconception persists is that following a correct argument feels fluent, and fluency is easy to mistake for ability. This is a reasoned explanation, not a measurement of your own performance. The reliable test is the one this unit applies: close the page and try.

### Exit Check (Production & Transfer)

> [!question] Exit Check, Part 1: Causal Explanation  
> In the grounded case, you verified $x = 3, y = 2$ by substituting into $x + y = 5$ and $x - y = 1$ rather than into $2x = 6$. Explain why checking against the original equations catches mistakes that checking against your latest line would miss.

> [!check]- Answer & Why  
> Your latest line was *produced by your own steps*. If an earlier step contained an error, such as a sign slip when adding, every later line inherits it, and the final line will still look consistent with the earlier ones. The original equations are the only fixed record of what the problem demands. A candidate that satisfies them is correct regardless of how you found it. A candidate that fails them is wrong no matter how clean the working looked.

> [!question] Exit Check, Part 2: Unaided Mixed Practice  
> Four unlabeled problems. Close the page above, pick a method for each, solve, and run at least one self-check. Write one sentence per problem naming the cue that made you choose your method.
>
> 1. Find all $x$ with $x^2 + 2x + 5 = 0$.
> 2. Find $x$ and $y$ if $2x + 3y = 12$ and $y = x - 1$.
> 3. How far apart are the points $P(-1, 3)$ and $Q(5, -5)$?
> 4. True or false: "If a whole number is even, then it is a multiple of 4." If false, say so with evidence, then state the converse and decide whether the converse is true.

> [!check]- Answer & Why
>
> 1. **Cue:** squared unknown equal to 0. The discriminant is $2^2 - 4(1)(5) = 4 - 20 = -16 < 0$, so **no solution among the numbers you know**. Trying to factor first would waste time. The negative discriminant is the self-check, because it tells you not to expect an answer.
> 2. **Cue:** $y$ is already alone in one equation, so use substitution. Then $2x + 3(x - 1) = 12$ gives $5x - 3 = 12$, so $x = 3$ and $y = 2$. *Check in both originals:* $6 + 6 = 12$ ✓ and $2 = 3 - 1$ ✓.
> 3. **Cue:** two points and a distance wanted, so the Pythagorean theorem applies. The horizontal gap is $|5 - (-1)| = 6$ and the vertical gap is $|-5 - 3| = 8$. Then $\sqrt{6^2 + 8^2} = \sqrt{100} = 10$. *Sanity check:* the distance is positive, and it exceeds each gap, as a hypotenuse must.
> 4. **Cue:** a claim of the form "if P then Q." The statement is **false**, and the counterexample is $2$: it is even but not a multiple of 4. The converse, "if a whole number is a multiple of 4, then it is even," is **true**. A general argument with symbols: a multiple of 4 is $4k = 2(2k)$, which is even. *Lesson:* a statement and its converse can have different truth values.

### Retention Anchors

**Core primitives**

- **Method selection:** read the cues (number of unknowns, number of conditions, the shape of the expressions) and match them to a tool you own.
- **Self-checking:** test the answer against the *original* conditions, then against any prediction you made, ideally by a second route.

**Causal edges**

- Reading a solution does not make the choice of method, so it cannot train the choice. Only attempting unlabeled problems does.
- The discriminant, computed *before* solving, turns the check from "does this look right?" into "does this match what I predicted?"
- Checking against the original problem catches errors that checking against your own working cannot, because the working inherits its own mistakes.

**Boundary conditions**

- A tool that worked on a previous problem can fail on the next one (factoring on $x^2 - 4x + 1$), so cues must be re-read each time.
- A negative discriminant means "no solution among the numbers you know," not "you made an error."
- A counterexample refutes an "if-then" claim, but examples alone never prove one. Proof needs a general argument with symbols.
- Next: Chapter 1, Unit 1 (ch01.it01) begins from pictures of movement, using the same habit of deciding what you are looking at before you reach for a tool.
