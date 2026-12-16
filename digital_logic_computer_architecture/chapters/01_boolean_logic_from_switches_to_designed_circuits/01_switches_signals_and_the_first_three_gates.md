## Switches, Signals, and the First Three Gates

### Advance Organizer

Every part of a computer you will study later, the arithmetic unit, the caches, the pipeline, is built from tiny circuits that make yes/no decisions from electrical signals. Before we can design any of them, we need answers to two questions:

1. **How does a messy electrical quantity become a clean "0" or "1"?**
2. **How do we write down a decision rule so exactly that nobody can misread it?**

This unit answers both with one concrete object, a bulb wired to two switches. By the end you will know three basic decision rules (AND, OR, NOT) and a table format, the **truth table**, that lists every case of a rule.

**Refresher from ch00.it01:** $n$ bits can hold $2^n$ different patterns, and counting through them in binary place-value order visits each pattern exactly once. That fact returns when we count table rows.

---

> [!question] Entry Prediction  
> A battery, a lamp, and two switches (A and B) are wired in one single loop, so current has only one route: battery → A → B → lamp → battery. ("Current" is the flow of electricity; the lamp lights only while current flows through it.)
>
> Now rewire so A and B sit on two *separate side-by-side routes* between the same two points, so current can take either one. For each wiring, which of the four switch combinations (A open/closed × B open/closed) light the lamp? Commit to a guess before reading on. ("Closed" means the switch lets current pass; "open" means it blocks it.)
>
> > [!check]- Answer & Why  
> > **One loop (called *series*):** only "A closed and B closed" lights the lamp. Current has a single route, and any open switch breaks it.  
> > **Side-by-side routes (called *parallel*):** the lamp lights in three combinations: A only, B only, or both closed. Either route alone completes the circuit.  
> > Hold on to the "both closed" case in the parallel wiring. It is where a common misunderstanding lives, and we will return to it.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1 — Concrete: the bulb circuit

Give each switch a number: **1 = closed** (current can pass), **0 = open**. Give the lamp a number too: **1 = lit**, **0 = dark**. The switches are the **inputs** (what we control), and the lamp is the **output** (what results).

(svg_diagram) Two wirings of the same two switches and lamp:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 200" role="img" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Series wiring (left) needs both switches closed; parallel wiring (right) needs at least one closed</title>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<rect x="20" y="90" width="50" height="40" />  
<path d="M45 90 V50 H80" /><rect x="80" y="38" width="50" height="24" />  
<path d="M130 50 H150" /><rect x="150" y="38" width="50" height="24" />  
<path d="M200 50 H260 V88" /><circle cx="260" cy="110" r="22" />  
<path d="M260 132 V170 H45 V130" />  
<rect x="350" y="90" width="50" height="40" />  
<path d="M375 90 V70 H410 M410 40 V100" />  
<path d="M410 40 H430" /><rect x="430" y="28" width="50" height="24" /><path d="M480 40 H520" />  
<path d="M410 100 H430" /><rect x="430" y="88" width="50" height="24" /><path d="M480 100 H520" />  
<path d="M520 40 V100 M520 70 H560" /><circle cx="582" cy="70" r="22" />  
<path d="M604 70 H620 V170 H375 V130" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="45" y="115">battery</text>  
<text x="105" y="55">A</text><text x="175" y="55">B</text><text x="260" y="114">lamp</text>  
<text x="150" y="192">SERIES: one route</text>  
<text x="375" y="115">battery</text>  
<text x="455" y="45">A</text><text x="455" y="105">B</text><text x="582" y="74">lamp</text>  
<text x="500" y="192">PARALLEL: two routes</text>  
</g>  
</svg>

#### Stage 2 — Representational: write down every case

A **truth table** lists every combination of input values (one combination per **row**) and the output for each. With two inputs there are $2^2 = 4$ rows, so we list them in binary counting order: 00, 01, 10, 11.

| A | B | Series lamp | Parallel lamp |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 |

Read it by rows and columns: pick the row matching your switches, then read across to the lamp column.

#### Stage 3 — Abstract: name the rules

- **AND:** output is 1 only when *every* input is 1. (Series wiring.)
- **OR:** output is 1 when *at least one* input is 1. (Parallel wiring.)
- **NOT:** one input; output is the opposite. A NOT circuit can be built from a *normally-closed push button*: it passes current until you press it. Pressed (input 1) gives lamp 0; not pressed (input 0) gives lamp 1.

| A | NOT A |
| --- | --- |
| 0 | 1 |
| 1 | 0 |

A **gate** is a small circuit that implements one such rule: voltages in, a voltage out. For now we describe rules in plain words, not symbols.

---

### First-Principles Mechanism & Misconceptions

#### What a "0" and a "1" physically are

Real circuits do not carry the digits 0 and 1. They carry **voltage**, the electrical "push" at a point on a wire, measured in volts (V). We *agree* that certain voltage ranges mean 0 and others mean 1. The numbers below are typical of one common 3.3 V circuit family; other families use other thresholds. [Inference: treat the exact numbers as illustrative, not universal.]

(svg_diagram) Voltage ranges for a 3.3 V example family:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Voltage axis: below 0.8 V reads as 0, above 2.0 V reads as 1, the middle is undefined</title>  
<rect x="150" y="20" width="200" height="95" fill="`#cfe8cf`" stroke="#333" />  
<rect x="150" y="115" width="200" height="87" fill="`#f3c9c9`" stroke="#333" />  
<rect x="150" y="202" width="200" height="58" fill="`#cfd9f0`" stroke="#333" />  
<g fill="#111" text-anchor="middle">  
<text x="250" y="72">valid 1</text>  
<text x="250" y="152">UNDEFINED</text>  
<text x="250" y="165">(do not trust)</text>  
<text x="250" y="235">valid 0</text>  
</g>  
<g fill="currentColor" text-anchor="end">  
<text x="142" y="25">3.3 V</text><text x="142" y="119">2.0 V</text>  
<text x="142" y="206">0.8 V</text><text x="142" y="264">0 V</text>  
</g>  
<text x="370" y="72" fill="currentColor">at or above 2.0 V reads as 1</text>  
<text x="370" y="160" fill="currentColor">0.8 V to 2.0 V: could read either way</text>  
<text x="370" y="235" fill="currentColor">at or below 0.8 V reads as 0</text>  
</svg>

The undefined middle exists on purpose: it gives a safety gap so small electrical noise cannot flip a 0 into a 1.

> **Boundary condition.** A signal is a valid 0 or 1 only once its voltage has **settled** outside the undefined middle. When an input changes from 0 to 1, its voltage passes *through* the middle on the way. Read it mid-trip and the answer is unreliable, so a gate's output counts only after its inputs have settled.

#### Misconception 1: "OR means one or the other, but not both"

> [!question] Predict  
> Parallel wiring, both switches closed (A = 1, B = 1). Does the lamp light?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute:** It lights (row 11 of the parallel column above). Both routes carry current, and the lamp does not care how many routes are open.  
> > **Repair:** Logic OR means **at least one** input is 1, so "both" is included. Everyday English is ambiguous ("soup *or* salad" usually means pick one), but the logic gate is not. A rule that is 1 for "exactly one input" has a *different* truth table (0, 1, 1, 0). It is not OR, and we will meet it later.

#### Misconception 2: "A 0 means no wire or no signal"

> [!question] Predict  
> An input wire is connected to nothing at all, just dangling. Is it a 0?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute:** No. A disconnected wire has no controlled voltage; stray electricity can push it anywhere, including into the undefined middle.  
> > **Repair:** A logic 0 is an *actively provided* low voltage (at or below 0.8 V in our example), held there by something connected to the wire. 0 is a signal, just a low one. "Nothing connected" is not a value.

---

### Worked Example: a two-gate rule

**Rule:** "The lamp is on when switch A is closed **AND** button B is **NOT** pressed."

Two gates are involved, so we add a **helper column** and fill it before the output.

1. List the four rows in binary order: AB = 00, 01, 10, 11.
2. Compute the helper, NOT B. This is the opposite of B in every row.
3. The output is AND of A and (NOT B): 1 only if both are 1.

| A | B | NOT B | Lamp |
| --- | --- | --- | --- |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | **1** |
| 1 | 1 | 0 | 0 |

*Why only one lit row:* AND demands both of its inputs be 1. Row 00 fails because A is 0; rows 01 and 11 fail because NOT B is 0; only row 10 satisfies both.

### Faded Examples

> [!question] Faded 1 (three switches in series)  
> Three switches A, B, C are in series with a lamp. (a) How many rows does the truth table have? (b) In which rows is the lamp on?
>
> > [!check]- Answer & Why  
> > (a) $2^3 = 8$ rows. (b) Only the row A=1, B=1, C=1. Series means AND, and AND is 1 only when *every* input is 1, however many inputs there are.

> [!question] Faded 2 (finish the table)  
> Rule: "Lamp on when A is closed **OR** button B is **NOT** pressed." Fill the lamp column for rows AB = 00, 01, 10, 11. Start with the helper column NOT B.
>
> > [!check]- Answer & Why  
> > NOT B column: 1, 0, 1, 0. Lamp: **1, 0, 1, 1**. Row 00 lights because NOT B = 1 (OR needs just one). Row 01 is dark because *both* OR inputs are 0 (A = 0, NOT B = 0). Rows 10 and 11 light because A = 1.

---

### Contrasting Cases

| Case | Wiring or rule | Truth table (rows 00, 01, 10, 11) | Verdict |
| --- | --- | --- | --- |
| Example 1 | Series switches | 0, 0, 0, 1 | **AND**: all inputs must be 1 |
| Example 2 | Parallel switches | 0, 1, 1, 1 | **OR**: at least one input is 1 |
| Example 3 | Normally-closed button | input 0 → 1, input 1 → 0 | **NOT**: output is the opposite |
| **Non-example** | "Lamp on when exactly one switch is closed" | 0, 1, 1, **0** | Not OR: it differs in row 11. It is also not AND. None of our three gates alone makes it. |

**What to notice:** the *only* thing separating AND, OR, and the non-example is a pattern in the output column. That is why the truth table is the reliable tool: it reveals whether a rule matches a gate row by row, without trusting English wording.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, explain why series wiring behaves as AND and parallel wiring as OR, mentioning current routes.
>
> > [!check]- Answer & Why  
> > In series there is exactly one route, so every switch on it must be closed (all inputs 1). In parallel each switch guards its own route, so one closed switch gives current a complete path (at least one input 1). The causal factor is the number of complete routes available, not the number of switches.

> [!question] 2. Discrimination  
> A signal on a wire measures 1.4 V in our 3.3 V example family (0 to 0.8 V reads as 0, 2.0 V and up reads as 1). (a) Is it a 0, a 1, or neither? (b) A classmate says "a 0 is when the wire carries no signal." Give one reason this is wrong.
>
> > [!check]- Answer & Why  
> > (a) Neither. 1.4 V lies in the undefined middle (0.8 V to 2.0 V), where circuits cannot be trusted to read it either way. (b) A valid 0 is an actively held low voltage (≤ 0.8 V). A disconnected wire has no controlled voltage and can float into the undefined range.

> [!question] 3. Novel transfer  
> A heater runs when the thermostat says "cold" (C = 1) **AND** the window is **NOT** open (W = 1 means open). Write the full truth table (rows CW = 00, 01, 10, 11), including a helper column.
>
> > [!check]- Answer & Why  
> > NOT W: 1, 0, 1, 0. Heater: **0, 0, 1, 0**. Only "cold and window closed" (C=1, W=0) runs the heater. Same structure as the worked example: one NOT, then one AND.

> [!question] 4. Spiral link (binary place value)  
> (a) A rule has 4 inputs. How many truth-table rows are there? (b) If rows are numbered from 0 in binary counting order, what are the four input values in row 11?
>
> > [!check]- Answer & Why  
> > (a) $2^4 = 16$ rows: $n$ inputs are $n$ bits, giving $2^n$ patterns, and a truth table must cover each one. (b) 11 in binary is 1011, so the inputs are 1, 0, 1, 1 (8 + 0 + 2 + 1 = 11).

---

### Retention Anchors

- **Primitives:** a valid 0 or 1 is a voltage settled outside the undefined middle range. AND = all inputs 1. OR = at least one input 1. NOT = opposite. A truth table has one row per input pattern: $2^n$ rows for $n$ inputs.
- **Causal edges:** series → one route → every switch needed → AND. Parallel → many routes → any one suffices → OR. Normally-closed button → pressing breaks the route → NOT. Voltage must settle before an output is trusted.
- **Refuted misconceptions:** OR *includes* "both" (the parallel lamp lights with both closed). 0 is an actively held low voltage, not "no wire" or "no signal."
- **Spiral:** binary place value gave the row count ($2^n$) and the row order.
