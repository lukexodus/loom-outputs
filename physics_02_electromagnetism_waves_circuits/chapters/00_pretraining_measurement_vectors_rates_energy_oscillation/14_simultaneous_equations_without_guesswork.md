## Simultaneous Equations Without Guesswork

### Advance Organizer

**Goal.** Given two or three equations that share the same unknown numbers, find every unknown by hand and prove the answers are right.

**Prerequisite refresher.** You can already rearrange one equation to isolate one unknown, for example turning $2a + 15 = 29$ into $a = 7$ by doing the same thing to both sides. This unit adds the case where one equation is not enough.

**Terms used here.**

- An **unknown** is a number we don't know yet and give a letter to.
- A **linear equation** is one where each unknown is only multiplied by a plain number and added up. There are no squares and no unknowns multiplied together. $2a + 3c = 29$ is linear. $ac = 29$ is not.
- A **system** is a group of equations that must all be true at once. Its **solution** is the set of values that makes every equation true together.

**When to use this.** Use it whenever a problem gives you several separate pieces of evidence about several unknowns. You will meet it again in later physics units whenever several unknown quantities are tied together by several relations.

**Concepts introduced:** substitution, elimination, independent equations, back-substitution check.

---

### Entry Prediction

> [!question] Entry Prediction  
> A cinema sells adult tickets and child tickets at fixed prices. Two receipts survive:
>
> - Receipt 1: 2 adult + 3 child = $29
> - Receipt 2: 3 adult + 2 child = $31
>
> A friend guesses *adult = $10, child = $3*. It works for Receipt 1, since $2(10) + 3(3) = 29$. Is the guess right?

> [!check]- Answer & Why  
> No. Test it on Receipt 2: $3(10) + 2(3) = 36$, not 31. The guess satisfies one equation but not the other.
>
> One equation by itself allows many pairs. Adult $7 and child $5 fit Receipt 1 ($14 + 15 = 29$). So do adult $4 and child $7 ($8 + 21 = 29$). A single receipt can't single out the prices. Only a pair of prices that fits **both** receipts is a solution, so the work is to find it by reasoning instead of guessing.

---

### Conceptual Why + Worked Example

**Why combining equations is legal.** An equation is a true balance. If you do the same thing to both sides, such as doubling them, the balance stays true. If you have two true balances and add them, left side to left side and right side to right side, the result is also a true balance. Both methods below use only these two moves.

#### Method 1: Elimination

**Elimination** means scaling and adding or subtracting equations so that one unknown cancels and only one remains.

Let $a$ = adult price and $c$ = child price. The receipts become:

$$
2a + 3c = 29 \quad (1)
$$

$$
3a + 2c = 31 \quad (2)
$$

**Step 1: Choose which unknown to remove.** Remove $a$. Its multipliers are 2 and 3, and both divide evenly into 6, so we can make the $a$-terms match.

**Step 2: Scale each equation so the $a$-terms match.** Multiply (1) by 3 and (2) by 2. Every term is multiplied, including the right side, because the balance must stay true.

$$
6a + 9c = 87 \quad (1')
$$

$$
6a + 4c = 62 \quad (2')
$$

**Step 3: Subtract.** The $6a$ terms cancel. This works because $(1')$ and $(2')$ are both true, so their difference is true too.

$$
(9c - 4c) = 87 - 62 \;\Rightarrow\; 5c = 25 \;\Rightarrow\; c = 5
$$

We now have a single equation with a single unknown, which is the case you already know how to solve.

**Step 4: Back-substitute.** Put $c = 5$ into an original equation to recover $a$:

$$
2a + 3(5) = 29 \;\Rightarrow\; 2a = 14 \;\Rightarrow\; a = 7
$$

**Step 5: Back-substitution check.** Test the answers in **every original equation**, not only the one you used to find $a$:

- (1): $2(7) + 3(5) = 14 + 15 = 29$ ✓
- (2): $3(7) + 2(5) = 21 + 10 = 31$ ✓

Checking only equation (1) would miss an error made in Step 3, because $a$ was built from it. Equation (2) is an independent test.

The solution is adult $7 and child $5.

#### Method 2: Substitution

**Substitution** means replacing an unknown with an expression that is equal to it. It is the shortcut when one equation already isolates an unknown.

$$
2x + y = 11 \quad (3)
$$

$$
y = x - 1 \quad (4)
$$

Equation (4) says $y$ and $x - 1$ are the same number, so write $x - 1$ wherever $y$ appears in (3):

$$
2x + (x - 1) = 11 \;\Rightarrow\; 3x = 12 \;\Rightarrow\; x = 4
$$

Back-substitute into (4): $y = 4 - 1 = 3$. Check both originals: (3) gives $8 + 3 = 11$ ✓, and (4) gives $3 = 4 - 1$ ✓.

---

### Choosing a Method

```mermaid
flowchart TD
    A["Count unknowns N and equations M"] --> B{"Is one equation already<br/>solved for one unknown?"}
    B -- "Yes" --> C["Substitution:<br/>replace that unknown elsewhere"]
    B -- "No" --> D["Elimination:<br/>scale equations so one unknown cancels"]
    C --> E{"What remains?"}
    D --> E
    E -- "One equation, one unknown" --> F["Solve it, then back-substitute<br/>to find the others"]
    E -- "0 = 0" --> G["Dependent equations:<br/>infinitely many solutions"]
    E -- "0 = nonzero number" --> H["Inconsistent equations:<br/>no solution"]
    F --> I["Check in EVERY original equation"]
```

Both methods lead to one of three outcomes, and the picture below shows each one. Each equation with two unknowns is a straight line in a graph, and a solution is a point lying on every line.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 230" role="img" aria-labelledby="t1">  
 <title id="t1">(svg_diagram) Three outcomes for two linear equations: lines cross at one point, lines are parallel, lines are identical</title>  
 <rect x="10" y="30" width="210" height="150" fill="none" stroke="#888" />  
 <line x1="20" y1="160" x2="210" y2="50" stroke="`#c0392b`" stroke-width="2.5" />  
 <line x1="20" y1="60" x2="210" y2="160" stroke="`#2471a3`" stroke-width="2.5" />  
 <circle cx="115" cy="107" r="5" fill="#111" />  
 <text x="115" y="20" text-anchor="middle" font-size="14" fill="currentColor">One crossing</text>  
 <text x="115" y="205" text-anchor="middle" font-size="12" fill="currentColor">independent, consistent</text>  
 <text x="115" y="222" text-anchor="middle" font-size="12" fill="currentColor">one solution</text>  
 <rect x="255" y="30" width="210" height="150" fill="none" stroke="#888" />  
 <line x1="265" y1="170" x2="455" y2="90" stroke="`#c0392b`" stroke-width="2.5" />  
 <line x1="265" y1="130" x2="455" y2="50" stroke="`#2471a3`" stroke-width="2.5" />  
 <text x="360" y="20" text-anchor="middle" font-size="14" fill="currentColor">Parallel, never meet</text>  
 <text x="360" y="205" text-anchor="middle" font-size="12" fill="currentColor">inconsistent</text>  
 <text x="360" y="222" text-anchor="middle" font-size="12" fill="currentColor">no solution (0 = nonzero)</text>  
 <rect x="500" y="30" width="210" height="150" fill="none" stroke="#888" />  
 <line x1="510" y1="160" x2="700" y2="50" stroke="`#c0392b`" stroke-width="5" />  
 <line x1="510" y1="160" x2="700" y2="50" stroke="`#2471a3`" stroke-width="2" stroke-dasharray="6 4" />  
 <text x="605" y="20" text-anchor="middle" font-size="14" fill="currentColor">Same line twice</text>  
 <text x="605" y="205" text-anchor="middle" font-size="12" fill="currentColor">dependent</text>  
 <text x="605" y="222" text-anchor="middle" font-size="12" fill="currentColor">infinitely many solutions (0 = 0)</text>  
</svg>

---

### Faded Example

Pens cost $p$ each and notebooks cost $n$ each:

$$
3p + 2n = 13 \quad (5)
$$

$$
2p + 5n = 16 \quad (6)
$$

The first steps are done for you. Finish the rest.

**Step 1 (given).** Remove $n$. Its multipliers are 2 and 5, so both can become 10.

**Step 2 (given).** Multiply (5) by 5 and (6) by 2:

$$
15p + 10n = 65 \quad (5')
$$

$$
4p + 10n = 32 \quad (6')
$$

> [!question] Fill in the missing steps  
> **Step 3.** Subtract $(6')$ from $(5')$ and solve for $p$.  
> **Step 4.** Back-substitute to find $n$.  
> **Step 5.** Check in both (5) and (6).

> [!check]- Answer & Why  
> **Step 3:** $(15p - 4p) + (10n - 10n) = 65 - 32$, so $11p = 33$ and $p = 3$. The $n$-terms cancel because both are $10n$, which is the reason for the multipliers in Step 2.
>
> **Step 4:** Put $p = 3$ into (5): $9 + 2n = 13$, so $2n = 4$ and $n = 2$.
>
> **Step 5:** (5): $3(3) + 2(2) = 9 + 4 = 13$ ✓. (6): $2(3) + 5(2) = 6 + 10 = 16$ ✓.
>
> A pen costs 3 and a notebook costs 2. Checking in both originals matters because a slip in Step 3 would still produce a value of $n$ that fits (5), but it would fail (6).

---

### Boundary Conditions & Failure Modes

A unique solution needs as many **independent** equations as unknowns, and those equations must not contradict each other. **Independent** means each equation brings information the others don't already contain. A second equation that is just a rewrite of the first adds nothing.

#### Misconception 1: "Any $N$ equations fix $N$ unknowns"

Two unknowns and two equations is not enough if one equation is a disguised copy of the other.

$$
x + y = 10 \quad (7)
$$

$$
2x + 2y = 20 \quad (8)
$$

Equation (8) is (7) doubled. Eliminate $x$ by multiplying (7) by 2 and subtracting (8):

$$
(2x + 2y) - (2x + 2y) = 20 - 20 \;\Rightarrow\; 0 = 0
$$

Everything cancelled, including the right side. $0 = 0$ is true but tells you nothing, so $x = 3, y = 7$ works, and so do $x = 5, y = 5$ and countless other pairs. That is the dependent case, and the system does not have a unique answer.

If the second equation instead said $2x + 2y = 25$, the same steps give $0 = 5$. That is false, so no pair satisfies both equations. This is the inconsistent case, the parallel lines in the diagram.

> [!question] Quick check  
> Elimination on a system leaves you with $0 = 4$. How many solutions does the system have, and why?

> [!check]- Answer & Why  
> None. Every step was a legal move on true equations, so reaching a false statement means the equations were never all true together. No choice of unknowns can fix a contradiction. Compare $0 = 0$, which is always true and so places no restriction on the unknowns.

#### Misconception 2: "A negative answer means I made a mistake"

A negative number is a valid answer whenever the quantity can point in either direction. Two velocities along a line, with positive meaning rightward, give:

$$
u + w = 3 \quad (9)
$$

$$
u - w = 7 \quad (10)
$$

Adding (9) and (10) cancels $w$ directly: $2u = 10$, so $u = 5$. Then (9) gives $w = 3 - 5 = -2$.

Check: (9) $5 + (-2) = 3$ ✓ and (10) $5 - (-2) = 7$ ✓. Both equations are satisfied, so $w = -2$ is correct. It means $w$ moves leftward at 2 units. The check, not the sign, tells you whether you made a mistake. A negative answer is wrong only if the quantity cannot physically be negative, such as a ticket price.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Solve for $x$, $y$ and $z$:
>
> $$
> x + y + z = 6 \quad (A)
> $$
>
>
>
> $$
> 2x + y - z = 1 \quad (B)
> $$
>
>
>
> $$
> x - y + 2z = 5 \quad (C)
> $$
>
> Hint on strategy only: three unknowns need two rounds of elimination. First use two different pairs of equations to remove the **same** unknown, leaving two equations in two unknowns.

> [!check]- Answer & Why  
> **Answer: $x = 1,\ y = 2,\ z = 3$.**
>
> Remove $z$ twice.
>
> - Add (A) and (B): $3x + 2y = 7$ (D).
> - Add (C) and $2\times$(B): $(x + 4x) + (-y + 2y) + (2z - 2z) = 5 + 2$, so $5x + y = 7$ (E).
>
> Now (D) and (E) are a two-unknown system. From (E), $y = 7 - 5x$. Substituting into (D): $3x + 14 - 10x = 7$, so $-7x = -7$ and $x = 1$. Then $y = 7 - 5 = 2$, and from (A), $z = 6 - 1 - 2 = 3$.
>
> **Check all three originals:** (A) $1 + 2 + 3 = 6$ ✓. (B) $2 + 2 - 3 = 1$ ✓. (C) $1 - 2 + 6 = 5$ ✓.
>
> The key move is removing the same unknown from different pairs so the two new equations share the same two unknowns. This also shows that you can mix elimination and substitution in one problem.

> [!question] Transfer case  
> A scientist records two measurements of two unknowns $x$ and $y$:
>
> $$
> 2x + 4y = 10 \qquad\text{and}\qquad 3x + 6y = 15
> $$
>
> She says, "Two equations, two unknowns, so I can find both." Is she right? What would you ask her to measure next?

> [!check]- Answer & Why  
> She is not right. Divide the first equation by 2 to get $x + 2y = 5$. Divide the second by 3 to get the same $x + 2y = 5$. The two measurements are the same information written twice, so the equations are dependent. Elimination would end in $0 = 0$.
>
> Many pairs fit, such as $(1, 2)$, $(3, 1)$ and $(5, 0)$. She needs a **third, independent** measurement, one that is not a multiple of $x + 2y = 5$, for example $x - y = 2$. Then $3y = 3$, so $y = 1$ and $x = 3$.
>
> The lesson is that counting equations is not enough. Count the independent ones.

---

### Retention Anchors

**Decision triggers**

- Several unknowns plus several pieces of evidence means write one equation per piece of evidence.
- An equation already says "unknown = expression" means use substitution.
- No unknown is isolated means scale the equations until one unknown's coefficients match, then add or subtract (elimination).
- Three unknowns means eliminate the same unknown from two different pairs to get a two-unknown system.

**Invariants**

- Do the same thing to **both sides**, including the right-hand number.
- A solution must satisfy **every** original equation.
- A unique solution needs as many **independent, consistent** equations as unknowns.

**Common error traps**

- Multiplying only the left side when scaling an equation.
- Checking only the equation you used to find the last unknown.
- Counting a rewritten copy of an equation as a new one. Look for $0 = 0$.
- Declaring a negative answer wrong without asking whether the quantity can be negative.
- Ignoring $0 = \text{nonzero}$. It means the data contradict each other, so recheck the setup.
