## Reading Formulas and Counting Atoms

### Advance Organizer

**Where you are.** This is Chapter 1, Unit 13 of 50. Dalton's model (the previous unit) said two things you will lean on here: atoms are rearranged in a chemical change, never created or destroyed, and a compound is a fixed, small, whole-number ratio of atoms.

**The problem this unit solves.** Chemists write that ratio in a compact shorthand: `Al₂(SO₄)₃`, `3Fe(NO₃)₂(aq)`. Every later skill in this course starts by reading that shorthand correctly. To check that a reaction conserves atoms, you must count the atoms on each side. To predict amounts, you must first know what is in the formula. A miscount here silently breaks everything after it.

**What you will be able to do.** Given a formula with a coefficient, parentheses, and a state label, you will produce a complete atom tally (a table of how many atoms of each element are present) with no help.

This unit introduces four things:

- element symbols, subscripts, parentheses, and state labels
- the rule that a coefficient multiplies the whole formula
- the atom-tally table

By default, an unwritten subscript or coefficient means 1.

> [!question] Entry Prediction  
> The formula for slaked lime, a white powder used in mortar, is `Ca(OH)₂`. Before reading further, commit to two numbers:
>
> 1. How many oxygen (O) atoms are in one copy of `Ca(OH)₂`?
> 2. How many hydrogen (H) atoms are in `3Ca(OH)₂`?
>
> Write down a guess and the reason for it.

> [!check]- Answer & Why  
> One copy has 1 Ca, **2 O**, and 2 H. `3Ca(OH)₂` has 3 Ca, 6 O, and **6 H**.
>
> The small 2 written after the closing parenthesis multiplies *everything inside the parentheses*, so both O and H are doubled. A common wrong guess is "1 O", which assumes the 2 attaches only to H. The leading 3 then multiplies the whole formula again: $3 \times 2 = 6$ for H.
>
> If you guessed differently, that is useful: the rules below replace the guess with a procedure.

### Concrete-to-Abstract Model

#### A grounded case: water in three states

You already know water. You have boiled it, frozen it, and watched steam rise. Its formula is `H₂O`. Read it symbol by symbol:

- **Element symbol.** `H` and `O` are one- or two-letter abbreviations. The first letter is always capital and the second, if present, is lowercase. This matters: `CO` is carbon plus oxygen, but `Co` is a single element, cobalt. Some symbols come from older Latin names, such as `Fe` for iron (*ferrum*). You look symbols up in a table; you do not memorize them all today.
- **Subscript.** The small number written *low and after* a symbol says how many atoms of that element are in one copy of the formula. `H₂O` means 2 H and 1 O. No subscript means 1.

The three states of water are written `H₂O(s)` for ice, `H₂O(l)` for liquid water, and `H₂O(g)` for steam.

- **State label.** `(s)` means solid, `(l)` liquid, `(g)` gas, and `(aq)` aqueous, meaning dissolved in water (like salt stirred into a glass of water).

A state label says *what condition the substance is in*, not *what it is made of*. Ice, water, and steam have identical atom tallies, and the letters in a state label are never counted as atoms.

#### Coefficient: how many copies

A **coefficient** is a number written *full-size, in front of* a formula. It says how many copies of that whole formula you have. Think of a sandwich recipe: one sandwich is 2 slices of bread plus 1 slice of cheese. Two sandwiches is $2 \times (2 \text{ bread} + 1 \text{ cheese}) = 4$ bread and 2 cheese. The 2 multiplies *everything in the sandwich*.

Chemistry works the same way. `2H₂O` is two copies of `H₂O`: 4 H and 2 O.

| Written | Position | Meaning |
| --- | --- | --- |
| coefficient (`2` in `2H₂O`) | full-size, in front | number of copies of the whole formula |
| subscript (`₂` in `H₂O`) | small, low, after a symbol or `)` | atoms (or groups) per copy |

#### Parentheses: a bundle that travels together

Parentheses mark a bundle of atoms that appears as a unit. A subscript after the closing parenthesis multiplies every atom inside. Here is `2Mg(OH)₂(s)` (magnesium hydroxide, the active ingredient in milk of magnesia) as a structure:

```mermaid
flowchart TD
  C["Coefficient 2<br/>(2 copies of the whole formula)"] --> F["Mg(OH)₂<br/>one copy"]
  F --> Mg["Mg<br/>subscript 1 (unwritten)"]
  F --> G["(OH) bundle<br/>subscript 2 after ')'"]
  G --> O["O: 1 per bundle"]
  G --> H["H: 1 per bundle"]
  Mg --> TM["2 × 1 = 2 Mg"]
  O --> TO["2 × 2 × 1 = 4 O"]
  H --> TH["2 × 2 × 1 = 4 H"]
```

#### The invariant

For any element, multiply the numbers on the path from the coefficient down to that symbol:

$$
N_{\text{element}} = (\text{coefficient}) \times (\text{bundle subscript}) \times (\text{own subscript})
$$

If the same symbol appears in more than one place in a formula (as C does in `CH₃COOH`, acetic acid, the sour part of vinegar), compute each place and add them.

#### From one formula to one side of an equation

A side of a chemical equation is several formulas joined by `+`. Tally each term, then add by element. Take `CH₄(g) + 2O₂(g)`, the left side of methane burning:

| Element | `CH₄(g)` | `2O₂(g)` | Side total |
| --- | --- | --- | --- |
| C | 1 | 0 | **1** |
| H | 4 | 0 | **4** |
| O | 0 | $2 \times 2 = 4$ | **4** |

The tally is the tool for the question Dalton's model raises: do atoms on one side match atoms on the other? Comparing sides is a later skill. Here you build the count it depends on.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: `Al₂(SO₄)₃`

**Step 1: Mark the features.** There is no leading number, so the coefficient is 1. There is no state label. The symbols are `Al`, `S`, and `O`. The bundle `(SO₄)` has a 3 after the closing parenthesis. Inside the bundle, `S` has no subscript (1) and `O` has 4.

**Step 2: Build the table.** The bundle appears 3 times, and each bundle holds 1 S and 4 O. That is why those counts are multiplied.

| Symbol | Multiplier chain | Count |
| --- | --- | --- |
| Al | 1 copy × 2 (own subscript) | 2 |
| S | 1 × 3 (bundle) × 1 (own, unwritten) | 3 |
| O | 1 × 3 (bundle) × 4 (own) | 12 |

**Step 3: Verify by a second route.** One `(SO₄)` bundle has $1 + 4 = 5$ atoms. Three bundles give 15. Add the 2 Al atoms to get 17. The table gives $2 + 3 + 12 = 17$. ✓

**Why verify twice?** The two routes use different arithmetic, so a slip in one will not match the other. The counts are exact because you are counting, not measuring, so there is nothing to round.

#### Faded example A (one row given)

Tally `2(NH₄)₂SO₄(aq)`, ammonium sulfate dissolved in water, a common fertilizer. The `(aq)` at the end is a state label, not a bundle, because it holds only lowercase letters and no number follows it.

| Symbol | Multiplier chain | Count |
| --- | --- | --- |
| N | 2 × 2 × 1 | 4 |
| H | ? | ? |
| S | ? | ? |
| O | ? | ? |

> [!question] Faded Step  
> Complete the H, S, and O rows, then confirm your total with a second route (count the atoms in one copy, then multiply by the coefficient).

> [!check]- Answer & Why
>
> - **H:** $2 \times 2 \times 4 = 16$. The coefficient gives 2 copies, the bundle `(NH₄)` appears 2 times, and each bundle holds 4 H.
> - **S:** $2 \times 1 = 2$. There are no parentheses around S and it has no subscript, so only the coefficient multiplies it.
> - **O:** $2 \times 4 = 8$. The 4 is O's own subscript, and the coefficient doubles it.
>
> **Total:** $4 + 16 + 2 + 8 = 30$. Second route: one copy has $2 \times (1 + 4) = 10$ atoms in the `(NH₄)₂` part plus 5 in `SO₄`, which is 15 per copy, and $2 \times 15 = 30$ ✓.
>
> The `(aq)` contributes nothing because it says "dissolved in water", not "contains an atom".

#### Faded example B (unassisted table)

> [!question] Faded Step  
> Tally `3Fe(NO₃)₂(aq)`. Draw your own table with columns Symbol, Multiplier chain, and Count. Then verify the total by a second route.

> [!check]- Answer & Why
>
| Symbol | Multiplier chain | Count |
| --- | --- | --- |
| Fe | 3 × 1 | 3 |
| N | 3 × 2 × 1 | 6 |
| O | 3 × 2 × 3 | 18 |
>
> Total: $3 + 6 + 18 = 27$. Second route: one copy is $1 + 2 \times (1 + 3) = 9$ atoms, and $3 \times 9 = 27$ ✓.
>
> The common slip is forgetting the coefficient on the bundle's atoms, giving 2 N and 6 O instead of 6 N and 18 O. The chain-of-multipliers column prevents this, because each atom is multiplied by every number above it.

#### Misconception repair 1: "Changing a subscript fixes an imbalance"

Suppose you need more oxygen and write `H₂O₂` in place of `H₂O`. This feels like adding one more atom, but it is a different substance. `H₂O₂` is hydrogen peroxide, a bleach and disinfectant, not drinking water.

**Why this fails.** Dalton's definite proportions say a compound has a fixed atom ratio, and that ratio *defines* the substance. Changing a subscript changes the ratio, so it changes which substance you have written. Water and hydrogen peroxide are a textbook case of multiple proportions: for 2 H, one has 1 O and the other has 2 O, a small whole-number ratio of 1 : 2.

The legitimate tool for changing quantities is the **coefficient**. It changes how many copies you have without changing what each copy is.

#### Misconception repair 2: "A coefficient multiplies only the first symbol"

A tempting misreading of `2H₂O` is "2H₂, then one O", which gives 4 H and 1 O.

> [!question] Check the misreading  
> Under the "first symbol only" reading, `2H₂O` has 4 H and 1 O. Under the correct reading it has 4 H and 2 O. Using what you know about Dalton's model, why must the second reading be right?

> [!check]- Answer & Why  
> `2H₂O` means two separate copies of water. Each copy is `H₂O`, containing 2 H and 1 O, so the second copy needs an O too. The wrong reading would have an oxygen atom missing from the second copy. Atoms are not destroyed, so there is nowhere for it to have gone.
>
> The sandwich analogy says the same: ordering 2 sandwiches does not give you 2 slices of bread and only 1 piece of cheese. A coefficient multiplies *every* atom in the formula, including those inside parentheses.

### Exit Check (Production & Transfer)

> [!question] Production  
> Tally `2Ca₃(PO₄)₂(s)` (calcium phosphate, a solid in bone and teeth). Build the table and verify the total by a second route.

> [!check]- Answer & Why
>
| Symbol | Multiplier chain | Count |
| --- | --- | --- |
| Ca | 2 × 3 | 6 |
| P | 2 × 2 × 1 | 4 |
| O | 2 × 2 × 4 | 16 |
>
> Total: $6 + 4 + 16 = 26$. Second route: one copy has $3 + 2 \times (1 + 4) = 13$ atoms, and $2 \times 13 = 26$ ✓.
>
> `Ca₃` has its own subscript (not a bundle), so only 3 multiplies Ca. The `(PO₄)₂` bundle's 2 multiplies both P and O inside it. The `(s)` is a state label and is not counted.

> [!question] Causal explanation  
> A student has 1 O atom on the left of an equation and needs 2. They change `H₂O` to `H₂O₂` "just to fix the count". Explain in two or three sentences why this does not fix anything, and what they should adjust instead.

> [!check]- Answer & Why  
> The subscript is part of the substance's identity: it records the fixed atom ratio of that compound. Changing `H₂O` to `H₂O₂` writes hydrogen peroxide instead of water, so the student has swapped one substance for another instead of counting the original one correctly. The coefficient is the legitimate lever: `2H₂O` means two copies of water, giving 2 O without changing what each copy is.

> [!question] Transfer: tally one side and compare  
> Tally the right side of the methane-burning equation, `CO₂(g) + 2H₂O(l)`, using a table with a column per term and a total column. Then compare your totals to the left-side totals computed earlier (C 1, H 4, O 4). What do you find, and what does it say about atoms in this change?

> [!check]- Answer & Why
>
| Element | `CO₂(g)` | `2H₂O(l)` | Side total |
| --- | --- | --- | --- |
| C | 1 | 0 | **1** |
| H | 0 | $2 \times 2 = 4$ | **4** |
| O | 2 | $2 \times 1 = 2$ | **4** |
>
> The tallies match the left side (C 1, H 4, O 4). Atoms were rearranged from `CH₄` and `O₂` into `CO₂` and `H₂O`, with none created or destroyed, which is Dalton's account of conservation of mass in terms you can now count.

> [!question] Boundary condition  
> Both ethanol (the alcohol in drinks) and dimethyl ether (a gas used as a propellant) have the formula `C₂H₆O`. What does the atom tally tell you about them, and what can't it tell you?

> [!check]- Answer & Why  
> The tally says both contain 2 C, 6 H, and 1 O per copy, which is identical. It cannot say how those atoms are connected or arranged, and ethanol and dimethyl ether differ in exactly that, so they behave very differently (one is a liquid, one a gas, at room temperature). A formula gives **atom ratios only**, not connectivity or shape. Later units add the structure needed to tell such substances apart.

### Retention Anchors

**Core primitives**

- A formula is a multiset of atoms: a list of how many of each element, not a picture.
- Symbols: first letter capital, second lowercase (`Co` ≠ `CO`).
- Subscript: atoms or bundles per copy. Coefficient: copies of the whole formula. Unwritten means 1.
- Parentheses plus a subscript form a bundle whose atoms are all multiplied.
- State labels `(s)`, `(l)`, `(g)`, `(aq)` describe condition and are never counted.
- Tally by chain of multipliers: $N = \text{coefficient} \times \text{bundle subscript} \times \text{own subscript}$. Add the places if a symbol appears more than once.

**Causal edges**

- Subscript fixes atom ratio, so it fixes identity (definite proportions), so changing it changes the substance (`H₂O` → `H₂O₂`).
- Coefficient changes the number of copies, so it multiplies every atom and leaves identity unchanged.
- Counting is exact, so a tally is a reliable base for checking conservation of atoms.
- Verify every tally by a second route (atoms per copy × coefficient).

**Boundary conditions**

- The tally gives atom counts only, not bonds, shape, or arrangement (`C₂H₆O` is ethanol or dimethyl ether).
- It says nothing yet about mass or amounts. Those require ideas introduced later.
- Why bundles and ratios like 2 : 3 occur at all (for example in `Al₂(SO₄)₃`) will be explained later with the attraction of opposite charges (Coulomb's law). Here you only read them.
