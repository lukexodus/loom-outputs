## Balancing by Algebra: Solving the Conservation System

### Advance Organizer

**Goal.** Balance any equation whose species (the formulas written in it) you are given, even when trial and error stalls, by turning atom conservation into a few small equations and solving them.

**Refreshers.**

- *Atom ledger (ch03.it01):* count each element's atoms on the left and right of the arrow; a balanced equation has equal counts for every element.
- *Substitution (ch00.it05):* solve one equation for one unknown, then plug that result into the next equation, shrinking the problem one unknown at a time.

**When to use it.** Use algebra when inspection stalls, when fractions keep appearing, or when several elements are tangled together. It always works on a balanceable list of species, though it is slower than inspection on easy cases.

**New vocabulary, introduced as we go.**

- *Unknown coefficient:* a letter standing for "how many copies of this formula" before you know the number.
- *Anchor:* one coefficient you fix at 1 on purpose.

> [!question] Entry Prediction  
> You try to balance $\text{C}_4\text{H}_{10} + \text{O}_2 \rightarrow \text{CO}_2 + \text{H}_2\text{O}$ by inspection. Put 1 in front of $\text{C}_4\text{H}_{10}$. Balance C first, then H. Now count the O atoms needed on the right. What goes wrong when you try to choose a whole-number coefficient for $\text{O}_2$?

> [!check]- Answer & Why  
> With 1 $\text{C}_4\text{H}_{10}$, balancing C gives 4 $\text{CO}_2$ and balancing H gives 5 $\text{H}_2\text{O}$. The right side then holds $4 \times 2 + 5 = 13$ O atoms. Each $\text{O}_2$ supplies only 2 O atoms, so you need $13 \div 2 = 6.5$ copies of $\text{O}_2$, which is not a whole number.
>
> Inspection does not break here. It just hands you a fraction, and you must then rescale everything. Algebra makes that rescaling systematic instead of a guess.

---

### Conceptual Why + Worked Example

#### Why the steps work

Atoms are rearranged, never created or destroyed. So for every element, the atoms on the left must equal the atoms on the right. That gives one equation per element. If you assign one unknown coefficient to each species, the equations are the atom ledger written in algebra.

Anchoring has a concrete cause. If $2\,\text{H}_2 + \text{O}_2 \rightarrow 2\,\text{H}_2\text{O}$ is balanced, so is $4\,\text{H}_2 + 2\,\text{O}_2 \rightarrow 4\,\text{H}_2\text{O}$. This is like doubling a recipe. Conservation equations fix only the *ratios* between coefficients, never their overall size, so there are infinitely many solutions that are all multiples of each other. Setting one coefficient to 1 picks one member of that family. "No unique answer" does not mean "unsolvable". It means one choice is still free, and you make it.

```mermaid
flowchart TD
  A["1. Give each species a letter: a, b, c, d"] --> B["2. Write one equation per element: atoms left = atoms right"]
  B --> C["3. Anchor: set one letter to 1"]
  C --> D["4. Solve by substitution, one unknown at a time"]
  D --> E{"All values whole numbers?"}
  E -- "yes" --> G["6. Verify with the atom ledger"]
  E -- "no, fractions" --> F["5. Multiply every value by the smallest number that clears the fractions"]
  F --> G
```

#### Worked Example 1: a fractional intermediate

Balance $\text{C}_4\text{H}_{10} + \text{O}_2 \rightarrow \text{CO}_2 + \text{H}_2\text{O}$.

**Step 1: assign letters.** Write $a\,\text{C}_4\text{H}_{10} + b\,\text{O}_2 \rightarrow c\,\text{CO}_2 + d\,\text{H}_2\text{O}$. Each letter is an unknown whole number of copies. Remember that a coefficient multiplies the whole formula.

**Step 2: one equation per element.** Each copy of $\text{C}_4\text{H}_{10}$ carries 4 C, so $a$ copies carry $4a$. Do this for each element:

| Element | Left atoms | Right atoms | Equation |
| --- | --- | --- | --- |
| C | $4a$ | $c$ | $4a = c$ |
| H | $10a$ | $2d$ | $10a = 2d$ |
| O | $2b$ | $2c + d$ | $2b = 2c + d$ |

**Step 3: anchor.** Set $a = 1$. We choose the most complex species because the others then follow directly.

**Step 4: substitute.**

- C: $c = 4(1) = 4$.
- H: $10(1) = 2d$, so $d = 5$.
- O: $2b = 2(4) + 5 = 13$, so $b = 13/2 = 6.5$.

Rationale for the order: C and H each involve only one unknown once $a$ is known, so they come first. O involves $b$, $c$, and $d$, so it must wait until $c$ and $d$ are known.

**Step 5: clear fractions.** The solution is $(a, b, c, d) = (1,\ 6.5,\ 4,\ 5)$. Multiply every value by 2, the smallest number that makes 6.5 whole: $(2, 13, 8, 10)$. Multiply *all* of them, because scaling keeps the ratios intact.

**Step 6: verify with the atom ledger** for $2\,\text{C}_4\text{H}_{10} + 13\,\text{O}_2 \rightarrow 8\,\text{CO}_2 + 10\,\text{H}_2\text{O}$:

| Element | Left | Right |
| --- | --- | --- |
| C | $2 \times 4 = 8$ | $8 \times 1 = 8$ ✓ |
| H | $2 \times 10 = 20$ | $10 \times 2 = 20$ ✓ |
| O | $13 \times 2 = 26$ | $8 \times 2 + 10 = 26$ ✓ |

#### Worked Example 2: parentheses and a spare equation

Balance $\text{Al}_2(\text{SO}_4)_3 + \text{Ca}(\text{OH})_2 \rightarrow \text{Al}(\text{OH})_3 + \text{CaSO}_4$.

**Step 1.** $a\,\text{Al}_2(\text{SO}_4)_3 + b\,\text{Ca}(\text{OH})_2 \rightarrow c\,\text{Al}(\text{OH})_3 + d\,\text{CaSO}_4$.

**Step 2.** A subscript outside parentheses multiplies everything inside. So $\text{Al}_2(\text{SO}_4)_3$ has 2 Al, 3 S, and $4 \times 3 = 12$ O. $\text{Ca}(\text{OH})_2$ has 1 Ca, 2 O, and 2 H. $\text{Al}(\text{OH})_3$ has 1 Al, 3 O, and 3 H.

| Element | Equation |
| --- | --- |
| Al | $2a = c$ |
| S | $3a = d$ |
| Ca | $b = d$ |
| H | $2b = 3c$ |
| O | $12a + 2b = 3c + 4d$ |

**Step 3.** Anchor $a = 1$.

**Step 4.** Substitute:

- Al: $c = 2$.
- S: $d = 3$.
- Ca: $b = d = 3$.

**Step 5.** All values are whole numbers, so there is nothing to clear: $(1, 3, 2, 3)$.

**Step 6.** We used only Al, S, and Ca to find all four unknowns. H and O were not used, so they work as independent checks. H: $2(3) = 6$ and $3(2) = 6$ ✓. O: left $12 + 6 = 18$, right $6 + 12 = 18$ ✓.

Final: $\text{Al}_2(\text{SO}_4)_3 + 3\,\text{Ca}(\text{OH})_2 \rightarrow 2\,\text{Al}(\text{OH})_3 + 3\,\text{CaSO}_4$.

You will often have more equations than unknowns. The extras are not a problem. They are free verification, and if one disagrees you have made an arithmetic slip.

---

### Faded Example

Balance $\text{C}_2\text{H}_6 + \text{O}_2 \rightarrow \text{CO}_2 + \text{H}_2\text{O}$. The first steps are done for you.

**Step 1.** $a\,\text{C}_2\text{H}_6 + b\,\text{O}_2 \rightarrow c\,\text{CO}_2 + d\,\text{H}_2\text{O}$.

**Step 2.** C: $2a = c$. H: $6a = 2d$. O: $2b = 2c + d$.

**Step 3.** Anchor $a = 1$.

> [!question]  
> Complete steps 4 to 6: (i) solve for $c$, $d$, and $b$ in that order; (ii) clear any fractions; (iii) verify with a full atom ledger. Give the final balanced equation.

> [!check]- Answer & Why  
> (i) $c = 2(1) = 2$. $6(1) = 2d$ gives $d = 3$. $2b = 2(2) + 3 = 7$, so $b = 3.5$.  
> (ii) Multiply all four values by 2: $(a, b, c, d) = (2, 7, 4, 6)$.  
> (iii) $2\,\text{C}_2\text{H}_6 + 7\,\text{O}_2 \rightarrow 4\,\text{CO}_2 + 6\,\text{H}_2\text{O}$. C: $2 \times 2 = 4$ and $4 \times 1 = 4$ ✓. H: $2 \times 6 = 12$ and $6 \times 2 = 12$ ✓. O: $7 \times 2 = 14$ and $4 \times 2 + 6 = 14$ ✓.
>
> The order matters. O involves three unknowns, so it must be solved last. The fraction appears for the same reason as in Example 1: each $\text{O}_2$ supplies only an even number of O atoms, but the products need an odd total of O.

---

### Boundary Conditions & Failure Modes

> [!question]  
> A student writes $\text{CH}_4 + \text{O}_2 \rightarrow \text{CO}_2$, leaving out the water, and sets up equations. C: $a = c$. H: $4a = 0$. O: $2b = 2c$. What does the algebra give, and what does that tell you?

> [!check]- Answer & Why  
> The H equation forces $a = 0$, then $c = 0$, then $b = 0$. The only solution is "zero copies of everything", which is a meaningless balance. The algebra is telling you the species list is missing something: H atoms have nowhere to go.
>
> This refutes the first misconception. The algebra does not *predict* products. It only tests whether the species *you supplied* can balance. Whether $\text{CH}_4$ and $\text{O}_2$ actually react, and what they form, comes from chemical knowledge and experiment, not from this method.

**Misconception 1: "Algebra can tell me the products."** No. It balances a given species list. If the list is wrong but still balanceable, the algebra will balance a reaction that never happens. For example, $\text{H}_2 + \text{O}_2 \rightarrow \text{H}_2\text{O}_2$ balances as $1:1:1$, and so does the real water-forming reaction $2\,\text{H}_2 + \text{O}_2 \rightarrow 2\,\text{H}_2\text{O}$.

**Misconception 2: "If there is no unique answer, it is unsolvable."** The equations fix only ratios. Anchoring one coefficient at 1 removes the free scale factor, and the rest follows.

| Situation | Sign | What to do |
| --- | --- | --- |
| Only the all-zero solution | Species list cannot balance | Recheck formulas for typos; check whether a product or reactant is missing |
| One free scale factor | Normal | Anchor one coefficient at 1 |
| Still a free choice after anchoring | Species list can balance in more than one independent way | Reread the problem; these are separate reactions combined [Inference: typical for lists with several similar products] |
| Negative coefficient | A species is on the wrong side | Move it across the arrow |
| Charged species (ions) | Charge must also balance | Add one more equation: total charge left = total charge right |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Problem A (unassisted).** Balance $\text{Fe}_2\text{O}_3 + \text{C} \rightarrow \text{Fe} + \text{CO}_2$ by algebra. Show the unknowns, one equation per element, the anchor, the substitution, any fraction clearing, and a full atom ledger.

> [!check]- Answer & Why  
> Unknowns: $a\,\text{Fe}_2\text{O}_3 + b\,\text{C} \rightarrow c\,\text{Fe} + d\,\text{CO}_2$.  
> Equations: Fe: $2a = c$. O: $3a = 2d$. C: $b = d$.  
> Anchor $a = 1$: $c = 2$. $3 = 2d$ gives $d = 1.5$. $b = d = 1.5$.  
> Clear fractions (multiply by 2): $(a, b, c, d) = (2, 3, 4, 3)$.  
> Result: $2\,\text{Fe}_2\text{O}_3 + 3\,\text{C} \rightarrow 4\,\text{Fe} + 3\,\text{CO}_2$.  
> Ledger: Fe: $2 \times 2 = 4$ and $4$ ✓. O: $2 \times 3 = 6$ and $3 \times 2 = 6$ ✓. C: $3$ and $3$ ✓.
>
> The fraction arises because O appears in one reactant and one product with different atom counts per formula (3 versus 2), so the anchor cannot divide evenly.

> [!question]  
> **Problem B (transfer, with a spare equation).** Balance $\text{Ca}_3(\text{PO}_4)_2 + \text{H}_2\text{SO}_4 \rightarrow \text{CaSO}_4 + \text{H}_3\text{PO}_4$. Which element equations did you actually need, and which served as checks?

> [!check]- Answer & Why  
> Unknowns: $a\,\text{Ca}_3(\text{PO}_4)_2 + b\,\text{H}_2\text{SO}_4 \rightarrow c\,\text{CaSO}_4 + d\,\text{H}_3\text{PO}_4$.  
> Equations: Ca: $3a = c$. P: $2a = d$. S: $b = c$. H: $2b = 3d$. O: $8a + 4b = 4c + 4d$.  
> Anchor $a = 1$: $c = 3$, $d = 2$, $b = c = 3$. All whole numbers.  
> Result: $\text{Ca}_3(\text{PO}_4)_2 + 3\,\text{H}_2\text{SO}_4 \rightarrow 3\,\text{CaSO}_4 + 2\,\text{H}_3\text{PO}_4$.  
> Needed: Ca, P, S. Checks: H: $2(3) = 6$ and $3(2) = 6$ ✓. O: $8 + 12 = 20$ and $12 + 8 = 20$ ✓.
>
> Five equations with four unknowns, and one free scale factor, is the normal pattern: the extras confirm the answer rather than constrain it.

---

### Retention Anchors

**Decision triggers**

- Inspection stalls or fractions appear: switch to algebra.
- Start the substitution from an element that appears in only one species per side.
- Leave the element appearing in the most species for last.

**Invariants**

- One unknown per species, one equation per element.
- Conservation fixes ratios only, so anchor one coefficient at 1.
- Multiply *all* coefficients together when clearing fractions.
- The final atom ledger is the arbiter, not the algebra.

**Error traps**

- Forgetting that a subscript outside parentheses multiplies everything inside.
- Clearing a fraction in one coefficient but not the others.
- Believing a successful balance proves the reaction occurs.
- Ignoring a "spare" equation instead of using it as a check.

**Bridge to what's next.** The next unit uses balanced equations to connect amounts of different substances (ch03.it03).
