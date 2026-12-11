## Adding and Subtracting Signed Numbers

### Advance Organizer

**Goal.** By the end of this unit you can:

- Predict whether a sum or difference of signed whole numbers will be positive, negative, or zero *before* you compute it.
- Rewrite any subtraction as an addition and explain why the rewrite is legitimate.

**Refresher (from ch00.it01).** Every signed number is a position on the number line, with larger numbers to the right. Its *opposite* sits the same distance from zero on the other side, and its *absolute value* is that distance.

**New words, pre-trained.**

- A **sum** is the result of adding, and a **difference** is the result of subtracting.
- The **size** of a number is its absolute value. The size of $-4$ is $4$, and the size of $4$ is also $4$.

**When this applies.** Any expression of the form $a + b$ or $a - b$, where $a$ and $b$ are signed whole numbers. This unit uses only signed whole numbers.

---

> [!question] Entry Prediction  
> Before reading on, commit to a guess for each:
>
> 1. Is $-3 + (-4)$ positive or negative, and what is its value?
> 2. Are $5 - 8$ and $8 - 5$ the same number? If not, how do they differ?
>
> > [!check]- Answer & Why
> >
> > 1. It is **negative**, and the value is $-7$. A tempting guess is $7$, from the slogan "two negatives make a positive." Here both numbers say *go left*. Starting left of zero and moving further left can never bring you to the positive side.
> > 2. They are **different**. $5 - 8 = -3$ and $8 - 5 = 3$. They are opposites of each other. Subtraction is not interchangeable in the two directions.
> >
> > Both guesses are corrected by treating numbers as *movements* on the number line, which is the next section.

---

### Conceptual Why + Worked Example

#### Concrete first: an elevator

A building has basement floors numbered $-1, -2, -3, \dots$ below the ground floor $0$. You are on floor $-3$, three floors underground. You ride *down* 4 floors. You pass $-4, -5, -6$ and stop at $-7$.

#### Representational: the number line

The same story on a number line. The first number is where you **start**, and the second number is a **move**. A positive move goes right and a negative move goes left. The move's size is its absolute value.

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 120" role="img" aria-label="(svg_diagram) Number line from -8 to 4: start at -3, move 4 units left, land at -7">  
<title>(svg_diagram) Number line: start at −3, a move of 4 units left lands at −7</title>  
<line x1="30" y1="80" x2="535" y2="80" stroke="currentColor" stroke-width="2" />  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="40" y1="74" x2="40" y2="86" /><line x1="80" y1="74" x2="80" y2="86" /><line x1="120" y1="74" x2="120" y2="86" /><line x1="160" y1="74" x2="160" y2="86" /><line x1="200" y1="74" x2="200" y2="86" /><line x1="240" y1="74" x2="240" y2="86" /><line x1="280" y1="74" x2="280" y2="86" /><line x1="320" y1="74" x2="320" y2="86" /><line x1="360" y1="74" x2="360" y2="86" /><line x1="400" y1="74" x2="400" y2="86" /><line x1="440" y1="74" x2="440" y2="86" /><line x1="480" y1="74" x2="480" y2="86" /><line x1="520" y1="74" x2="520" y2="86" />  
</g>  
<g fill="currentColor" font-size="13" text-anchor="middle" font-family="sans-serif">  
<text x="40" y="104">−8</text><text x="80" y="104">−7</text><text x="120" y="104">−6</text><text x="160" y="104">−5</text><text x="200" y="104">−4</text><text x="240" y="104">−3</text><text x="280" y="104">−2</text><text x="320" y="104">−1</text><text x="360" y="104">0</text><text x="400" y="104">1</text><text x="440" y="104">2</text><text x="480" y="104">3</text><text x="520" y="104">4</text>  
<text x="240" y="20">start: −3</text><text x="80" y="20">end: −7</text><text x="160" y="46">move: −4 (4 units left)</text>  
</g>  
<line x1="240" y1="26" x2="240" y2="75" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" />  
<line x1="80" y1="26" x2="80" y2="75" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" />  
<line x1="240" y1="58" x2="86" y2="58" stroke="currentColor" stroke-width="2.5" marker-end="url(#arr)" />  
<circle cx="240" cy="80" r="5" fill="currentColor" /><circle cx="80" cy="80" r="5" fill="currentColor" />  
</svg>

#### Abstract: the rule that the picture justifies

To compute $a + b$, stand at $a$ and move by $b$.

| Situation | What happens on the line | Result |
| --- | --- | --- |
| Same direction (both $+$ or both $-$) | The moves stack | **Add the sizes**, keep the shared sign |
| Opposite directions | The moves partly cancel | **Subtract the smaller size from the larger**; the sign is that of the number with the **larger size** |
| Equal sizes, opposite signs | The moves cancel completely | $0$ |

**Worked Example 1: $-3 + (-4)$**

| Step | Action | Why |
| --- | --- | --- |
| 1 | Start at $-3$ | The first number is the starting position |
| 2 | The move is $-4$: 4 units left | A negative number points left |
| 3 | **Predict:** both point left, so the result is negative | You were already left of zero and moved further left |
| 4 | Sizes $3 + 4 = 7$, so the result is $-7$ | Same direction, so the sizes add |

**Worked Example 2: $-3 + 5$**

| Step | Action | Why |
| --- | --- | --- |
| 1 | Start at $-3$ | Three units left of zero |
| 2 | The move is $+5$: 5 units right | Positive points right |
| 3 | **Predict:** opposite directions, and the move (size 5) is bigger than the distance to zero (size 3), so you cross zero. The result is positive | The larger size wins the sign |
| 4 | $5 - 3 = 2$, so the result is $+2$ | Opposite directions, so subtract the sizes |

---

#### Subtraction as adding the opposite

Subtracting $b$ means **undoing** the act of adding $b$.

- Adding $b$ moves you $b$ along the line, so subtracting $b$ moves you the exact opposite way.
- Moving the opposite way by $b$ is the same as moving by the **opposite of $b$**.

$$
a - b = a + (-b)
$$

This holds for every $b$, including negative ones. If $b = -5$, adding $b$ moved you 5 left. Undoing that moves you 5 *right*, which is adding $+5$, the opposite of $-5$. Here the "two minus signs" really are cancelled, but notice what cancelled them: the **rewrite**, not the sum rules above.

**Worked Example 3: $4 - 9$**

| Step | Action | Why |
| --- | --- | --- |
| 1 | Rewrite as $4 + (-9)$ | Subtracting 9 is adding the opposite of 9 |
| 2 | **Predict:** start right, move left, and the left move is bigger (9 vs 4), so the result is negative | The larger size wins the sign |
| 3 | $9 - 4 = 5$, so the result is $-5$ | Opposite directions, so subtract the sizes |

**Worked Example 4: $2 - (-5)$**

| Step | Action | Why |
| --- | --- | --- |
| 1 | Rewrite as $2 + 5$ | The opposite of $-5$ is $5$ |
| 2 | **Predict:** both point right, so the result is positive | Same direction |
| 3 | $2 + 5 = 7$ | Sizes add |

**Why $a - b$ and $b - a$ differ.** $a - b$ is the move that takes you from $b$ to $a$. Going from $8$ to $5$ is a move of $-3$, and going from $5$ to $8$ is a move of $+3$. These are the same trip in opposite directions.

---

```mermaid
flowchart TD
A["Expression: a + b or a - b"] --> B{"Is there a subtraction?"}
B -- yes --> C["Rewrite a - b as a + (opposite of b)"]
B -- no --> D["Start at a, move by the second number"]
C --> D
D --> E{"Do start-direction and move-direction agree in sign?"}
E -- yes --> F["Add the sizes, keep the shared sign"]
E -- no --> G["Subtract smaller size from larger; take the sign of the larger-size number"]
F --> H["Compare with your sign prediction"]
G --> H
```

---

### Faded Example

> [!question] Faded Example 1: $4 - 10$  
> Fill in each blank.
>
> 1. Rewrite: $4 - 10 = 4 + (\;\_\_\;)$
> 2. The two numbers point in the **(same / opposite)** directions.
> 3. The larger size is $\_\_$, and it points **(left / right)**, so the sign of the result is $\_\_$.
> 4. Subtract the sizes: $\_\_ - \_\_ = \_\_$. Final answer: $\_\_$.
>
> > [!check]- Answer & Why
> >
> > 1. $4 + (-10)$. Subtracting 10 is adding the opposite of 10.
> > 2. **Opposite**. $+4$ points right and $-10$ points left.
> > 3. The larger size is $10$, it points **left**, so the result is **negative**.
> > 4. $10 - 4 = 6$, so the answer is $-6$.
> >
> > Check by walking: from $4$, going left 4 reaches $0$, and 6 more units left reaches $-6$.

> [!question] Faded Example 2: $-5 - (-9)$  
> Do the rewrite, the sign prediction, and the computation yourself. Write the prediction *before* the number.
>
> > [!check]- Answer & Why
> >
> > 1. **Rewrite:** $-5 - (-9) = -5 + 9$, because the opposite of $-9$ is $9$.
> > 2. **Predict:** $-5$ points left and $+9$ points right, so the directions are opposite. The larger size is $9$ and it points right, so the result is **positive**.
> > 3. **Compute:** $9 - 5 = 4$, so the answer is $4$.
> >
> > Check as a trip: $a - b$ is the move from $b$ to $a$. The move from $-9$ to $-5$ is 4 units right, which is $+4$.

---

### Boundary Conditions & Failure Modes

**Failure 1: using "two negatives make a positive" on a sum.**

- In $-3 + (-4)$, both signs are *direction labels*, so both moves point left and the result is $-7$, not $7$.
- A minus sign *between* numbers means "undo," and a minus sign *on* a number means "left." They do different jobs.
- The only place two minus signs meet in this unit is $a - (-b)$, where the *rewrite* turns it into $a + b$.

**Failure 2: treating $a - b$ and $b - a$ as the same.** They are opposites of each other. They agree only when $a = b$, where both are $0$.

**Failure 3: comparing the wrong "largeness."** To decide which number wins the sign, compare **sizes** (absolute values), not positions. In $-9 + 2$, the number $-9$ is *smaller* than $2$ on the line, but its size $9$ is *larger*, so the result is negative: $-7$.

**Failure 4: flipping the wrong sign in the rewrite.** The rewrite changes the operation and the sign of the **second** number only.

- Correct: $-3 - 4 = -3 + (-4) = -7$.
- Wrong: $-3 - 4 \to 3 + 4$.

**Where the move picture needs care.**

- If the sizes are equal and the signs are opposite, the result is $0$, which has no sign.
- This unit covers only signed whole numbers, but the same start-and-move picture is the foundation for later number types.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> For each, first write the **sign** you expect, then compute the value:
>
> 1. $-12 + 7$
> 2. $-12 - (-7)$
> 3. $6 - 11$
> 4. $-6 - 11$
>
> > [!check]- Answer & Why
> >
> > 1. **Negative**, $-5$. Opposite directions, the larger size is 12 and points left, and $12 - 7 = 5$.
> > 2. Rewrite as $-12 + 7$, which is the same as part 1. **Negative**, $-5$. Subtracting $-7$ undoes a left move, so you move right 7.
> > 3. Rewrite as $6 + (-11)$. **Negative**, $-5$. The larger size is 11 and points left, and $11 - 6 = 5$.
> > 4. Rewrite as $-6 + (-11)$. **Negative**, $-17$. Both point left, so the sizes add: $6 + 11 = 17$.
> >
> > Parts 3 and 4 show why the rewrite flips only the second number: a different first sign gives a different answer.

> [!question] Transfer: Submarine Depth  
> A submarine's height relative to sea level is $-30$ metres. It rises until its height is $-12$ metres.
>
> 1. What was the *change* in height (final minus starting), and is it positive or negative?
> 2. Now compute the change for the trip in reverse, from $-12$ back to $-30$. How does it compare to part 1?
>
> > [!check]- Answer & Why
> >
> > 1. Change = final $-$ start $= -12 - (-30)$. Rewrite as $-12 + 30$. Opposite directions, the larger size is 30 and points right, so **positive**: $30 - 12 = 18$. The submarine rose 18 metres, so the change is $+18$.
> > 2. $-30 - (-12) = -30 + 12 = -18$. The reverse trip has the **opposite** change. This is the "$a - b$ versus $b - a$" idea in a real setting: the same gap, travelled in opposite directions.

---

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A subtraction $a - b$ | Rewrite as $a + (-b)$. Change only the operation and the sign of the second number |
| A sum with matching signs | Add the sizes and keep the sign |
| A sum with different signs | Subtract the smaller size from the larger, and take the sign of the larger-size number |
| Any problem | Predict the sign first, then compute, then compare |

**Invariants (always true)**

- $a - b = a + (-b)$ for every signed whole number $b$.
- $a - b$ and $b - a$ are opposites of each other.
- $a + (-a) = 0$, because the move cancels the start's distance from zero.

**Error traps**

- "Two negatives make a positive" is *not* a rule for sums: $-3 + (-4) = -7$.
- Don't compare positions when you need sizes. Compare absolute values to find which number wins the sign.
- Don't flip the first number's sign when rewriting a subtraction.

**Spiral link.** The *opposite* and *absolute value* ideas from ch00.it01 now do real work: the opposite powers the rewrite, and absolute value measures each move's size. The next unit (ch00.it03, Multiplying and Dividing Signed Numbers) builds on a secure grasp of these moves.
