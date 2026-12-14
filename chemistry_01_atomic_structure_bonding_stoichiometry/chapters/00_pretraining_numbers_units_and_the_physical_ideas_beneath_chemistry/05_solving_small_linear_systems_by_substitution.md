## Solving Small Linear Systems by Substitution

### Advance Organizer

**Goal:** Take a few "this number is related to that number" rules about unknown counts and find the smallest whole-number counts that obey all of them. You will do this by hand, with a check at the end.

**Where it applies:** Whenever you must find how many copies of several things fit together, and the only information is a handful of ratio-style rules. Later in the course this same skill will find how many copies of each ingredient a chemical recipe needs. No chemistry is needed yet; we use beads.

**Prerequisites (quick refresher):**

- *Ratio and proportion (ch00.it03):* "twice as many" means multiply by 2, and scaling every quantity by the same factor keeps the ratios the same.
- *Isolating one unknown (ch00.it03):* in a single equation, you can do the same operation to both sides until one letter stands alone.
- *Fractions:* multiplying a fraction by its denominator gives a whole number.

**Four new terms, defined now:**

- A **variable** is a letter standing for a number we don't know yet.
- An **equation** says two quantities are equal. Each rule we are given becomes one equation, which we call a **constraint**.
- To **substitute** is to replace a letter by something it is equal to.
- To **anchor** is to fix one variable at the value 1 so the others can be found relative to it.

> [!question] Entry Prediction  
> A bracelet pattern uses red beads ($a$), blue beads ($b$), and green beads ($c$). There are two rules:
>
> - Rule 1: there are twice as many red beads as green beads.
> - Rule 2: twice the number of red beads equals three times the number of blue beads.
>
> That is 2 rules but 3 unknowns. Before reading on, predict: is there (i) exactly one answer, (ii) no answer, or (iii) many answers? Then try $c = 1$ and see what you get.

> [!check]- Answer & Why  
> **(iii) Many answers.** With $c = 1$, Rule 1 gives $a = 2$. Rule 2 then gives $2 \times 2 = 3b$, so $b = \tfrac{4}{3}$, which is not a whole number of beads, so $c = 1$ cannot be a real bracelet. But try $c = 3$: then $a = 6$, $b = 4$, and both rules hold. Doubling that to $c = 6$, $a = 12$, $b = 8$ also works. Rules only fix how the counts compare, not how big the bracelet is. This is the first misconception to drop: **fewer equations than unknowns does not mean "no answer."** It means a whole family of answers, each a scaled copy of the others.

---

### Conceptual Why + Worked Example

**Why the steps work (three short ideas):**

1. **Rules are equations.** "Twice as many reds as greens" becomes $a = 2c$. The direction matters: the thing that is *twice as big* sits alone on the left. Test with numbers: if $c = 3$, then $a = 6$, and $6 = 2 \times 3$ checks out. Writing $2a = c$ instead would claim 3 greens go with 1.5 reds, which is backwards.
2. **Substitution is safe.** $a = 2c$ says $a$ and $2c$ are the same number, like two names for one person. So anywhere $a$ appears, we can write $2c$ instead and nothing changes. This lets us remove one unknown at a time.
3. **Anchoring loses nothing.** Every rule here compares counts, so if some counts $(a, b, c)$ work, scaling all of them by the same factor $k$ also works. For example, if $2a = 3b$, then $2(ka) = k(2a) = k(3b) = 3(kb)$. So we can set one variable to 1 to find the *shape* of the solution, then scale at the end.

**Worked example.** Rules: $a = 2c$ and $2a = 3b$. Find the smallest whole-number counts.

| Step | Work | Why |
| --- | --- | --- |
| 1. Name the unknowns | $a$ = reds, $b$ = blues, $c$ = greens | Each unknown count gets one letter |
| 2. Write one equation per rule | (R1) $a = 2c$ (R2) $2a = 3b$ | Each rule is a separate constraint |
| 3. Anchor one variable | Let $c = 1$ | Rules only fix ratios, so fixing the scale loses nothing |
| 4. Substitute into R1 | $a = 2(1) = 2$ | R1 mentions only $a$ and $c$, so $c = 1$ immediately gives $a$ |
| 5. Substitute into R2 | $2(2) = 3b \Rightarrow 4 = 3b$ | $a$ is now known, so R2 has one unknown left |
| 6. Isolate the last unknown | $b = \tfrac{4}{3}$ | Divide both sides by 3, as in ch00.it03 |
| 7. Clear the fraction | Multiply all three by 3: $c = 3,\ a = 6,\ b = 4$ | Scaling everything together preserves the ratios |
| 8. Verify by back-substitution | R1: $6 = 2(3)$ ✓. R2: $2(6) = 12 = 3(4)$ ✓ | Check against the original rules, not your own steps |

```mermaid
flowchart TD
  A["Anchor: c = 1"] --> B["Use R1 (a = 2c): a = 2"]
  B --> C["Use R2 (2a = 3b): 4 = 3b, so b = 4/3"]
  C --> D["Clear fractions: multiply all by 3"]
  D --> E["c = 3, a = 6, b = 4"]
  E --> F["Verify both original rules"]
```

**The second misconception, refuted.** The fraction $\tfrac{4}{3}$ at Step 6 is *not* a sign that the setup is wrong. It means the anchor value 1 was too small a scale for whole beads. Multiplying by the common denominator fixes that. The family looks like this:

| Scale | $a$ (red) | $b$ (blue) | $c$ (green) |
| --- | --- | --- | --- |
| anchor $c=1$ | 2 | $\tfrac{4}{3}$ | 1 |
| $\times 3$ | **6** | **4** | **3** |
| $\times 6$ | 12 | 8 | 6 |

All three rows obey both rules. We pick the **smallest whole-number** row, which is the one with no common factor left (here 6, 4, and 3 share no factor larger than 1).

---

### Faded Example

Rules: $p = 3r$ and $2p = 5q$. Steps 1 and 2 are done for you.

- **Step 1 (anchor):** let $r = 1$.
- **Step 2 (substitute into the first rule):** $p = 3(1) = 3$.

> [!question] Your turn: finish it  
> 3. Substitute $p = 3$ into $2p = 5q$ and solve for $q$.  
> 4. Your $q$ is a fraction. Which number do you multiply all three variables by to clear it, and what are the final whole-number values of $p$, $q$, $r$?  
> 5. Verify against both original rules.

> [!check]- Answer & Why  
> 3. $2(3) = 5q \Rightarrow 6 = 5q \Rightarrow q = \tfrac{6}{5}$.  
> 4. The denominator is 5, so multiply **all three** by 5, not just $q$. That gives $r = 5$, $p = 15$, $q = 6$. Scaling only $q$ would break the ratios, because the point of scaling is to keep them.  
> 5. $p = 3r$: $15 = 3(5)$ ✓. $2p = 5q$: $2(15) = 30 = 5(6)$ ✓.
>
> The fraction $\tfrac{6}{5}$ was a normal intermediate result, not an error.

---

### Boundary Conditions & Failure Modes

The procedure rests on one assumption: **every rule is a pure comparison, so scaling all unknowns together keeps it true.** When that holds, it works. When it does not, it breaks.

| Situation | What happens | What to do |
| --- | --- | --- |
| **Unknowns = equations + 1** (like our examples) | One anchor fixes the scale; a unique smallest whole-number answer exists | Use the procedure as shown |
| **More than one fewer equation** (e.g. 4 unknowns, 2 rules) | The family has *two* free scales, so one anchor leaves a variable undetermined | Anchor one more variable, or ask what extra rule is available |
| **A rule that isn't a pure comparison** (e.g. $a + c = 10$) | Scaling breaks it, so anchoring at 1 is invalid | Don't anchor; solve by ordinary substitution with the number given |
| **Contradictory rules** (e.g. $a = 2c$ and $a = 3c$) | Anchor $c = 1$ gives $a = 2$ and $a = 3$ at once, impossible | Only $a = c = 0$ works, so no real bracelet exists |
| **A redundant rule** (e.g. a third rule that is just the first two combined) | It adds no new information, and the family stays the same | Check it, but expect it to hold |

Notice that anchoring at 1 would fail if the true answer had $c = 0$, because no amount of scaling turns 0 into 1. That is why the contradictory case above shows up as a clash.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Do these by hand, with units (beads), before opening the key  
> **A (unassisted).** Rules: $x = 2y$ and $3y = 4z$. Find the smallest whole-number counts of $x$, $y$, $z$ and verify.
>
> **B (transfer, four unknowns).** Rules: $a = 2b$, $3b = c$, and $2c = 5d$. Find the smallest whole-number counts of $a$, $b$, $c$, $d$ and verify.
>
> **C (diagnose).** A student has the rules $a = 2c$ and $2a = 3b$ (the bracelet rules). They anchor $b = 1$, get $a = \tfrac{3}{2}$ and $c = \tfrac{3}{4}$, and say "fractions, so the setup must be wrong." Respond.

> [!check]- Answer & Why  
> **A.** Anchor $y = 1$. Then $x = 2$, and $3(1) = 4z$ gives $z = \tfrac{3}{4}$. Multiply all by 4: $y = 4$, $x = 8$, $z = 3$ beads. Check: $8 = 2(4)$ ✓ and $3(4) = 12 = 4(3)$ ✓.
>
> **B.** Anchor $b = 1$. Then $a = 2$ and $c = 3(1) = 3$. The third rule gives $2(3) = 6 = 5d$, so $d = \tfrac{6}{5}$. Multiply all by 5: $b = 5$, $a = 10$, $c = 15$, $d = 6$ beads. Check: $10 = 2(5)$ ✓, $3(5) = 15$ ✓, $2(15) = 30 = 5(6)$ ✓. The method simply chains: each rule hands you the next unknown. Four unknowns with three rules is again "one fewer equation," so one anchor is enough.
>
> **C.** The setup is fine. A fraction only means the anchor was too small for whole beads. Multiply all three by 4 to get $b = 4$, $a = 6$, $c = 3$, exactly the answer from the worked example. Anchoring a different variable changes the intermediate numbers but lands on the same smallest whole-number family.

---

### Retention Anchors

**Decision triggers:**

- *Rules that compare counts, with more unknowns than rules* → write one equation per rule, anchor a variable at 1, substitute one unknown at a time.
- *A fraction appears* → multiply **every** variable by the common denominator.
- *Finished* → verify against the **original** rules.

**Invariants (always true):**

- Scaling all unknowns together never breaks a pure-comparison rule.
- The smallest whole-number answer is the member of the family with no common factor left.

**Error traps:**

- Writing "A is twice C" as $2a = c$ (the direction is flipped). Test it with real numbers.
- Clearing a fraction by scaling only the variable that holds it.
- Reading a fraction as a sign the setup is wrong, or reading "fewer equations than unknowns" as "no answer."
- Verifying with your own derived steps instead of the original rules.
- Anchoring at 1 when a rule is not a pure comparison (like $a + c = 10$).
