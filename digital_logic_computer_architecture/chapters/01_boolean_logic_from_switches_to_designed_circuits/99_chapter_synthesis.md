## Chapter 1 Synthesis: Boolean Logic: From Switches to Designed Circuits

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    V["Voltage settles outside the undefined range: valid 0 or 1"] --> S["Switch networks: series = AND, parallel = OR, normally-closed button = NOT"]
    P["Binary place value"] --> T["Truth table: 2^n rows, ordered by binary count"]
    S --> T
    T -->|"analysis: drawing to table"| TR["Trace table: one column per wire, final column = behavior"]
    TR --> G["Gate vocabulary: XOR = differ, NAND = AND then invert, NOR = both 0"]
    T -->|"synthesis: table to drawing"| SOP["Sum of products: one minterm per 1-row, 0 in row = bar"]
    SOP --> BIG["Correct but bulky circuit"]
    BIG --> L["Boolean laws and De Morgan: same output column, fewer terms"]
    L --> K["Karnaugh map: neighbors differ in one bit, group powers of two"]
    X["Guaranteed-never inputs marked X"] --> K
    K --> SMALL["Smaller circuit, same truth table"]
    L --> NANDONLY["NAND-only version via De Morgan"]
    SMALL -->|"verify by tracing ALL rows"| TR
    G -->|"different drawings can share one table"| T
```

Read the map as a loop. You *analyze* a drawing into a table, then *synthesize* a drawing from a table, then *shrink* it. You always check the shrunken drawing by tracing it back into a table.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure mode to avoid |
| --- | --- | --- | --- |
| **AND vs OR** (series vs parallel) | Every switch or input must be 1: one route, all switches needed | Any one input is enough: many routes | Thinking OR excludes "both." The parallel lamp lights with both closed |
| **NAND vs NOR vs XOR** | NAND: "0 only when both are 1." NOR: "1 only when both are 0." | XOR: "1 when inputs differ" | Reading NAND as "invert, then AND" |
| **Trace table vs SOP** | You have a drawing and need its behavior | You have a table and need a correct circuit | Treating gates as sequential statements. Adding terms for 0-rows |
| **SOP circuit vs simplified circuit** | You need *correct*, with no cleverness required | You need *small*: apply laws or a K-map | Assuming SOP is the smallest. Assuming fewer letters means a better chip |
| **Algebra laws vs K-map** | Many inputs, or you want to name each step | 3 or 4 inputs and a bulky SOP | Unnamed steps. Counting-order labels (`00,01,10,11`) on the map |
| **X vs 0 or 1** | Specification *guarantees* the input never occurs | The input can occur and the output matters | Using X for "I don't care" when the input can still happen |
| **De Morgan vs the false shortcut** | Split the bar and swap the operator: $\overline{AB} = \overline{A}+\overline{B}$ | Never: $\overline{AB} \neq \overline{A}\,\overline{B}$ | Forgetting to swap the operator. Test with $A=1, B=0$ |

### Interleaved Practice Set

> [!question] **Problem 1: Trace, count, then simplify**  
> A circuit computes $Y = \text{NAND}(\,\text{XOR}(A,B),\ C\,)$.  
> (a) Without listing all rows first, on which input rows is $Y = 0$?  
> (b) How many minterms would a sum of products for $Y$ need?  
> (c) Use De Morgan to write a smaller expression for $Y$.

> [!check]- Answer & Why  
> (a) NAND gives 0 only when *both* inputs are 1. That requires XOR $=1$ (so $A \neq B$) and $C = 1$. The rows are $ABC = 011$ and $101$. These are rows 3 and 5, using binary place value: $011 = 2+1$ and $101 = 4+1$.  
> (b) 3 inputs give $2^3 = 8$ rows. Two are 0-rows, so six are 1-rows. The SOP needs **six** minterms, one per 1-row, each containing all three variables.  
> (c) $Y = \overline{(A \oplus B)\,C} = \overline{A \oplus B} + \overline{C}$. The bar splits and the operator swaps. $\overline{A \oplus B}$ is 1 when $A = B$, so $Y = \overline{A}\,\overline{B} + AB + \overline{C}$. This has 3 terms instead of 6. Check: $Y=1$ when $C=0$ (4 rows) or when $A=B$ with $C=1$ (rows 001 and 111). That is 6 rows total, matching (b).

> [!question] **Problem 2: Table to circuit to smaller circuit**  
> A voting circuit $F$ outputs 1 when **at least two of its three inputs** $A, B, C$ are 1.  
> (a) List the 1-rows by row number and by input pattern.  
> (b) Write the minterm for row 5.  
> (c) Draw a K-map, group the 1s, and write the simplified expression.  
> (d) A classmate's circuit adds a term for row 4 "to be safe." What goes wrong?

> [!check]- Answer & Why  
> (a) At least two 1s: rows 3 (`011`), 5 (`101`), 6 (`110`), 7 (`111`). Four 1-rows means four minterms.  
> (b) Row 5 is $A=1, B=0, C=1$. A 0 gets a bar, so the minterm is $A\,\overline{B}\,C$. It includes all three variables exactly once.  
> (c) Label columns `00, 01, 11, 10`, not counting order. Three overlapping groups of size 2 cover all four 1s: $AB$ (rows 6 and 7), $AC$ (rows 5 and 7), $BC$ (rows 3 and 7). So $F = AB + AC + BC$. Overlap is allowed, and row 7 is used three times. Each group of 2 removes one literal from a 3-literal minterm.  
> (d) Row 4 (`100`) is a 0-row, since only one input is 1. Adding a term that fires there makes the output 1 on a row where the table says 0. Terms come only from 1-rows.

> [!question] **Problem 3: Don't-cares in a display decoder**  
> A 4-bit input $ABCD$ holds a decimal digit 0–9 in binary (so $A$ is the 8s place). The hardware **guarantees** that codes 10–15 never occur. The output $G$ must be 1 for digits 5–9 and 0 for digits 0–4.  
> (a) Which K-map cells are 1, 0, and X?  
> (b) Find a simplified expression for $G$.  
> (c) Now suppose codes 10–15 *can* occur and must give $G = 0$. What changes?

> [!check]- Answer & Why  
> (a) 1s at rows 5, 6, 7, 8, 9. 0s at rows 0–4. X at rows 10–15, because the specification guarantees they never occur.  
> (b) Each group may use X cells but must never include a 0. Group {8, 9, 10, 11, 12, 13, 14, 15} gives $A$. Group {5, 7, 13, 15} gives $BD$. Group {6, 7, 14, 15} gives $BC$. So $G = A + BD + BC$. Check row 4 (`0100`): $A=0$, $BD=0$, $BC=0$, so $G=0$, which is correct. Each group covers a 1 that no other group covers (8–9, 5, and 6 respectively), so none is wasted.  
> (c) Because those inputs can occur and the output matters, the cells must be 0, not X. The big group $A$ is no longer legal because it would cover 0s. A valid result is $G = \overline{A}BD + \overline{A}BC + A\overline{B}\,\overline{C}$, which is larger. X is a promise about inputs, not a convenience.

> [!question] **Problem 4: From switches to NAND-only**  
> A lamp circuit has two routes in parallel. Route 1 has switches $A$ and $B$ in series. Route 2 has one **normally-closed** button $C$ ($C = 1$ means pressed).  
> (a) Write the lamp's expression.  
> (b) Is the lamp on when nothing is pressed or closed?  
> (c) Build the circuit from NAND gates only.

> [!check]- Answer & Why  
> (a) Series means AND, so route 1 is $AB$. A normally-closed button conducts when *not* pressed, so route 2 is $\overline{C}$. Parallel means OR, so $L = AB + \overline{C}$.  
> (b) With $A=B=C=0$, route 2 conducts, so $L = 1$ and the lamp is on. Nothing needs to be pressed, because the button is closed at rest.  
> (c) Turn each product term into a NAND, then combine with a final NAND. $AB$ becomes $\text{NAND}(A,B) = \overline{AB}$. The lone term $\overline{C}$ becomes its own inversion, which is just $C$. So $L = \text{NAND}(\text{NAND}(A,B),\ C)$. By De Morgan, $\overline{\overline{AB}\cdot C} = AB + \overline{C}$. Spot-check $A=B=1$: inner NAND gives 0, outer NAND gives 1, matching $AB = 1$. The outer NAND is not just a wider version of the inner one. It plays the role of OR.

### Novel Transfer Challenge

> [!question] **The 2-bit "Same?" detector**  
> You are asked to design a circuit with two 2-bit numbers, $A = A_1A_0$ and $B = B_1B_0$, and one output $E$ that is 1 exactly when $A$ and $B$ are the same number. You have XOR and NOR gates available.  
> (a) Design $E$ using one NOR and two XOR gates, and explain why it works.  
> (b) Trace it for $A = 10$, $B = 11$.  
> (c) How many rows does the full truth table have? How many are 1-rows? How many minterms would a plain SOP use, and how many variables does each contain?  
> (d) A teammate verifies the design by checking only the 1-rows. Why is that not enough?  
> (e) The company later needs a 3-bit version. By what factor does the table grow?

> [!check]- Answer & Why  
> (a) $E = \text{NOR}(A_1 \oplus B_1,\ A_0 \oplus B_0)$. XOR is 1 when its inputs *differ*, so each XOR flags a mismatched bit position. NOR is 1 only when both inputs are 0, meaning *no* position mismatched, so the numbers are identical.  
> (b) $A_1=1, B_1=1$: XOR gives 0. $A_0=0, B_0=1$: XOR gives 1. $\text{NOR}(0,1) = 0$, so $E=0$. The numbers are different, as expected. Fill the XOR columns first, then NOR. That order is only paperwork, since all gates are active at once.  
> (c) 4 inputs give $2^4 = 16$ rows. $E = 1$ when $A = B$, which has 4 cases (00, 01, 10, 11), so there are 4 one-rows and 4 minterms. Each minterm contains **all four** variables, for example $\overline{A_1}\,\overline{A_0}\,\overline{B_1}\,\overline{B_0}$. Dropping one would make it fire on two rows.  
> (d) Checking only the 1-rows would not catch a circuit that also outputs 1 on a row it shouldn't. Verification means tracing **all 16 rows**, including the 12 zero-rows. That is also why the XOR/NOR design is useful: it is easy to reason about without writing 16 rows.  
> (e) Each added input doubles the table. Going from 4 to 6 inputs multiplies the rows by $2^2 = 4$, from 16 to 64. That growth is why the structured XOR/NOR design scales better than a table-driven SOP.
