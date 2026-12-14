## Balancing by Inspection: The Atom Ledger

### Advance Organizer

**Goal:** Take an unbalanced reaction, add whole-number counts in front of the formulas, and prove that every atom is accounted for.

**Refreshers**

- **Closed-system mass ledger:** in a sealed container, total mass stays the same during a chemical change, because atoms are rearranged, never created or destroyed.
- **Reading formulas:** in $3\text{Ca(OH)}_2$, the 3 multiplies the whole formula, giving 3 Ca, 6 O and 6 H.

**Words you need**

Read $\text{N}_2 + \text{H}_2 \rightarrow \text{NH}_3$ as "nitrogen and hydrogen react to form ammonia."

| Term | Meaning |
| --- | --- |
| **Reactant** | A starting substance (left of the arrow) |
| **Product** | A substance formed (right of the arrow) |
| **Species** | Any one formula in the equation |
| **Subscript** | The small number *inside* a formula: the 3 in $\text{NH}_3$ |
| **Coefficient** | The number *in front of* a formula: the 2 in $2\text{NH}_3$. No number means 1 |
| **Free element** | An element that appears by itself, such as $\text{O}_2$ or $\text{Fe}$ |
| **Inspection** | Balancing by looking and counting, one element at a time |

**When this applies:** small reactions where you are already given the correct formulas of all reactants and products. This unit counts atoms only. Mass calculations from balanced equations come later.

> [!question] Entry Prediction  
> Hydrogen burns to make water: $\text{H}_2 + \text{O}_2 \rightarrow \text{H}_2\text{O}$. The left side has 2 O and the right side has 1 O.
>
> A classmate changes the product to get $\text{H}_2 + \text{O}_2 \rightarrow \text{H}_2\text{O}_2$, and every count now matches. Has the classmate solved the problem? Commit to an answer, and write what you would do instead.

> [!check]- Answer & Why  
> **No.** $\text{H}_2\text{O}_2$ is hydrogen peroxide, a different substance from water. Its atoms are in a different fixed ratio (recall the law of multiple proportions). The classmate balanced an equation for a *different reaction*.
>
> Keep the formulas and change only how many of each you have:
>
> $$
> 2\text{H}_2 + \text{O}_2 \rightarrow 2\text{H}_2\text{O}
> $$
>
> Left: 4 H, 2 O. Right: 4 H, 2 O.
>
> **Rule:** subscripts say *what the substance is*. Coefficients say *how many* of it take part.

### Conceptual Why + Worked Examples

#### A picture first

Ammonia forms from nitrogen and hydrogen. Follow the individual atoms.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 225" role="img" aria-label="One N2 and three H2 molecules regroup into two NH3 molecules">  
<title>Atom regrouping in ammonia formation (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="14" fill="#888">(svg_diagram) Same atoms, new groups: N₂ + 3H₂ → 2NH₃</text>  
<g fill="`#9ec5ff`" stroke="`#1f4e8c`" stroke-width="2"><circle cx="50" cy="110" r="18" /><circle cx="80" cy="110" r="18" /><circle cx="420" cy="110" r="18" /><circle cx="540" cy="110" r="18" /></g>  
<g fill="`#f2f2f2`" stroke="#555" stroke-width="2"><circle cx="160" cy="60" r="12" /><circle cx="180" cy="60" r="12" /><circle cx="160" cy="110" r="12" /><circle cx="180" cy="110" r="12" /><circle cx="160" cy="160" r="12" /><circle cx="180" cy="160" r="12" /><circle cx="393" cy="110" r="12" /><circle cx="447" cy="110" r="12" /><circle cx="420" cy="137" r="12" /><circle cx="513" cy="110" r="12" /><circle cx="567" cy="110" r="12" /><circle cx="540" cy="137" r="12" /></g>  
<g font-size="12" text-anchor="middle" fill="#111"><text x="50" y="114">N</text><text x="80" y="114">N</text><text x="420" y="114">N</text><text x="540" y="114">N</text><text x="160" y="64">H</text><text x="180" y="64">H</text><text x="160" y="114">H</text><text x="180" y="114">H</text><text x="160" y="164">H</text><text x="180" y="164">H</text><text x="393" y="114">H</text><text x="447" y="114">H</text><text x="420" y="141">H</text><text x="513" y="114">H</text><text x="567" y="114">H</text><text x="540" y="141">H</text></g>  
<text x="120" y="116" text-anchor="middle" font-size="20" fill="#888">+</text>  
<line x1="230" y1="110" x2="332" y2="110" stroke="#888" stroke-width="3" />  
<polygon points="330,102 348,110 330,118" fill="#888" />  
<g font-size="13" text-anchor="middle" fill="#888"><text x="115" y="212">Left: 2 N, 6 H, in 4 molecules</text><text x="480" y="212">Right: 2 N, 6 H, in 2 molecules</text></g>  
</svg>

#### Why this works

A chemical reaction changes which atoms are held together. It does not change any nucleus. The number of protons in a nucleus sets which element an atom is, so each element's count must be the same before and after. A **balanced equation** is a written statement of that fact.

> **Misconception to drop:** "Balanced means the same number of molecules on both sides." The picture shows 4 molecules becoming 2. **Atoms** are conserved; molecule counts can change.

#### Why the order matters

- A coefficient on a formula with several elements changes several counts at once. Set the **most complex** formula first (usually the one with the most elements or atoms).
- A coefficient on a free element changes only one element's count. Save it for **last**, so adjusting it cannot undo earlier work.

This order is a helpful strategy, not a law of nature. The final recount is what decides whether you are right.

```mermaid
flowchart TD
    A["Write the correct formulas and lock the subscripts"] --> B["Make a ledger: count each element on both sides"]
    B --> C["Give the most complex formula a coefficient of 1"]
    C --> D["Match the elements it controls"]
    D --> E["Match remaining elements, free elements last"]
    E --> F{"Any fraction coefficient?"}
    F -- Yes --> G["Multiply every coefficient to remove it"]
    F -- No --> H["Recount every element, and charge if there are ions"]
    G --> H
    H --> I{"Do all rows match?"}
    I -- No --> D
    I -- Yes --> J["Use the smallest whole numbers"]
```

#### Worked Example 1: burning propane

Propane, $\text{C}_3\text{H}_8$, is a fuel used in cooking gas.

$$
\text{C}_3\text{H}_8 + \text{O}_2 \rightarrow \text{CO}_2 + \text{H}_2\text{O}
$$

In the ledger, each cell reads **left / right**.

| Step | What you do, and why | C | H | O |
| --- | --- | --- | --- | --- |
| Start | Count with all coefficients 1 | 3 / 1 | 8 / 2 | 2 / 3 |
| 1 | Hold $\text{C}_3\text{H}_8$ at 1: it is the most complex formula | 3 / 1 | 8 / 2 | 2 / 3 |
| 2 | Write $3\text{CO}_2$: it is the only product holding C | **3 / 3** | 8 / 2 | 2 / 7 |
| 3 | Write $4\text{H}_2\text{O}$: it is the only product holding H, and $4 \times 2 = 8$ | 3 / 3 | **8 / 8** | 2 / 10 |
| 4 | Write $5\text{O}_2$ last: it changes only O, and $5 \times 2 = 10$ | 3 / 3 | 8 / 8 | **10 / 10** |

$$
\text{C}_3\text{H}_8 + 5\text{O}_2 \rightarrow 3\text{CO}_2 + 4\text{H}_2\text{O}
$$

**Verify:** C: $3 = 3$. H: $8 = 4 \times 2$. O: $5 \times 2 = (3 \times 2) + 4 = 10$. There are 6 molecules on the left and 7 on the right, which is fine.

#### Worked Example 2: iron forming an oxide

$$
\text{Fe} + \text{O}_2 \rightarrow \text{Fe}_2\text{O}_3
$$

| Step | What you do, and why | Fe | O |
| --- | --- | --- | --- |
| Start | Count | 1 / 2 | 2 / 3 |
| 1 | Hold $\text{Fe}_2\text{O}_3$ at 1: it is the most complex formula | 1 / 2 | 2 / 3 |
| 2 | Write $2\text{Fe}$ to supply 2 Fe | **2 / 2** | 2 / 3 |
| 3 | Write $\tfrac{3}{2}\text{O}_2$, because $\tfrac{3}{2} \times 2 = 3$ | 2 / 2 | **3 / 3** |
| 4 | Double **every** coefficient, since you cannot have half a molecule | **4 / 4** | **6 / 6** |

$$
4\text{Fe} + 3\text{O}_2 \rightarrow 2\text{Fe}_2\text{O}_3
$$

Doubling everything keeps both sides matched, because both sides are scaled equally.

#### Worked Example 3: when ions are involved

An **ion** is a charged atom or group of atoms. In $\text{CO}_3^{2-}$ (carbonate), the charge $2-$ belongs to the whole group. Reactions move electrons around but do not create or destroy them, so **net charge** (the signed sum of all charges) must also match.

$$
\text{Ag}^+(aq) + \text{CO}_3^{2-}(aq) \rightarrow \text{Ag}_2\text{CO}_3(s)
$$

The most complex formula is $\text{Ag}_2\text{CO}_3$. It needs 2 Ag, so write $2\text{Ag}^+$. One carbonate already supplies 1 C and 3 O.

| Check | Left | Right |
| --- | --- | --- |
| Ag | 2 | 2 |
| C | 1 | 1 |
| O | 3 | 3 |
| Net charge | $2(+1) + (-2) = 0$ | 0 |

$$
2\text{Ag}^+(aq) + \text{CO}_3^{2-}(aq) \rightarrow \text{Ag}_2\text{CO}_3(s)
$$

The two sides need **equal** net charge. That value does not have to be zero.

### Faded Example

> [!question] Complete the ledger  
> Calcium hydroxide reacts with phosphoric acid to form calcium phosphate and water:
>
> $$
> \text{Ca(OH)}_2 + \text{H}_3\text{PO}_4 \rightarrow \text{Ca}_3(\text{PO}_4)_2 + \text{H}_2\text{O}
> $$
>
> **Step 1 (done):** Hold $\text{Ca}_3(\text{PO}_4)_2$ at 1. It contains 3 Ca, 2 P and 8 O.
>
> **Step 2 (done):** Only $\text{Ca(OH)}_2$ supplies Ca, so write $3\text{Ca(OH)}_2$.
>
> **Step 3:** For P, write ____ $\text{H}_3\text{PO}_4$.
>
> **Step 4:** Total H on the left is ____ , so write ____ $\text{H}_2\text{O}$.
>
> **Step 5:** Check O. Left = ____ , right = ____ .

> [!check]- Answer & Why  
> **Step 3:** $2\text{H}_3\text{PO}_4$, because the product needs 2 P and each acid molecule has 1.
>
> **Step 4:** H on the left is $(3 \times 2) + (2 \times 3) = 12$. Each water holds 2 H, so write $6\text{H}_2\text{O}$. Include the H from **both** reactants.
>
> **Step 5:** Left: $(3 \times 2) + (2 \times 4) = 14$. Right: $8 + 6 = 14$.
>
> $$
> 3\text{Ca(OH)}_2 + 2\text{H}_3\text{PO}_4 \rightarrow \text{Ca}_3(\text{PO}_4)_2 + 6\text{H}_2\text{O}
> $$
>
> Oxygen was left until the end because it sits in all four formulas. Once the other elements fixed every coefficient, O became an independent test of your work.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Wrong formula given or written | You can balance it perfectly and still describe the wrong reaction | Check formulas before counting |
| Balanced equation on paper | It does not show that the reaction actually happens, or how fast | Get that information from experiment |
| Large or tangled reaction | Each fix keeps breaking another count | Use a systematic method (the next unit) |
| Electrons transferred between substances in solution (called **redox**) | Atoms can match while charge does not. Harder cases need separate electron bookkeeping | Outside this course; always check charge |
| Nuclear reactions | Nuclei change, so one element can become another | Do not use an element ledger like this one |

**A trap to see once:**

$$
\text{Cu}(s) + \text{Ag}^+(aq) \rightarrow \text{Cu}^{2+}(aq) + \text{Ag}(s)
$$

There is 1 Cu and 1 Ag on each side, yet the net charge is $+1$ on the left and $+2$ on the right. It is **not** balanced.

### Exit Check (Unassisted Problem & Transfer)

Write out a ledger on paper before opening any answer.

> [!question] 1. Unassisted: burning ethane  
> Balance $\text{C}_2\text{H}_6 + \text{O}_2 \rightarrow \text{CO}_2 + \text{H}_2\text{O}$ and verify every element.

> [!check]- Answer & Why  
> Hold $\text{C}_2\text{H}_6$ at 1. C gives $2\text{CO}_2$. H gives $3\text{H}_2\text{O}$. O on the right is $4 + 3 = 7$, so $\text{O}_2$ needs $\tfrac{7}{2}$. Double every coefficient:
>
> $$
> 2\text{C}_2\text{H}_6 + 7\text{O}_2 \rightarrow 4\text{CO}_2 + 6\text{H}_2\text{O}
> $$
>
> C: $4 = 4$. H: $12 = 12$. O: $14 = 8 + 6$.
>
> **Why double?** An odd number of O atoms cannot come from whole $\text{O}_2$ molecules. Changing $\text{O}_2$ to $\text{O}_7$ would invent a different substance.

> [!question] 2. Transfer: one reactant breaking apart  
> Gently heated ammonium carbonate breaks down into three gases. Balance it:
>
> $$
> (\text{NH}_4)_2\text{CO}_3(s) \rightarrow \text{NH}_3(g) + \text{CO}_2(g) + \text{H}_2\text{O}(g)
> $$

> [!check]- Answer & Why  
> Hold $(\text{NH}_4)_2\text{CO}_3$ at 1. It contains 2 N, 8 H, 1 C and 3 O. N gives $2\text{NH}_3$. C gives $1\text{CO}_2$. H left for water is $8 - 6 = 2$, so $1\text{H}_2\text{O}$.
>
> $$
> (\text{NH}_4)_2\text{CO}_3 \rightarrow 2\text{NH}_3 + \text{CO}_2 + \text{H}_2\text{O}
> $$
>
> O check: $3 = 2 + 1$.
>
> **Why it works:** the subscript 2 outside the parentheses doubles both N and the 4 H inside. One molecule became four, and every atom is still counted.

> [!question] 3. Transfer: audit a claim  
> A classmate says this is balanced because each element appears once on each side:
>
> $$
> \text{Al}(s) + \text{Cu}^{2+}(aq) \rightarrow \text{Al}^{3+}(aq) + \text{Cu}(s)
> $$
>
> Are they right? Justify with numbers.

> [!check]- Answer & Why  
> **No.** Atoms match (1 Al, 1 Cu), but net charge is $+2$ on the left and $+3$ on the right. As written, one electron has gone missing from the ledger.
>
> In this small case, counts can be found that satisfy both checks:
>
> $$
> 2\text{Al} + 3\text{Cu}^{2+} \rightarrow 2\text{Al}^{3+} + 3\text{Cu}
> $$
>
> Charge: $+6 = +6$. This is a redox reaction, so do not expect inspection to handle harder ones.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| An arrow with formulas | Lock the subscripts and draw a ledger |
| One formula clearly more complex | Start there with coefficient 1 |
| A free element | Set it last |
| A fraction such as $\tfrac{7}{2}$ | Multiply **all** coefficients by the bottom number |
| Charges | Add a net-charge row |

**Invariants (must be true at the end)**

1. Each element has the same atom count on both sides.
2. Net charge is the same on both sides.
3. Every formula is unchanged from the correct starting formula.
4. Coefficients are the smallest set of whole numbers. They are exact counts, so significant figures do not limit them.

**Common error traps**

- Editing a subscript to force a match.
- Expecting equal numbers of molecules on both sides.
- Applying a coefficient to only the first element of a formula.
- Forgetting the subscript outside parentheses.
- Stopping without recounting every row, including ones that already matched earlier.
