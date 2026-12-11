## Sets and Events

### Advance Organizer

**Where this fits.** This chapter is the on-ramp to counting and probability. Before you can count outcomes or compare how likely they are, you need a precise way to say *what could happen* and *which of those possibilities we mean*. This unit builds that language. The next unit, ch16.it02, uses it to count ordered choices.

**The problem it solves.** In everyday speech, "the roll is even or big" is ambiguous. Does "or" allow both? Does "not big" mean small, or just "anything else"? Settling these questions with sets lets you answer by checking outcomes one at a time instead of arguing about wording.

**Quick refresher (ch02.it02).** "If P then Q" says that whenever P is true, Q is true. "P if and only if Q" says each one implies the other. You will use this idea again when we compare sets.

**Terms we will build, in plain words:**

| Term | Plain meaning |
| --- | --- |
| **Experiment** | Anything you do or observe where the result is not known in advance (rolling a die, flipping a coin) |
| **Outcome** | One single possible result of the experiment |
| **Set** | A collection of distinct objects, written between curly braces |
| **Event** | A statement about the result, described by the set of outcomes that make it true |

> [!question] Entry Prediction  
> Roll one six-sided die. Let **A** = "the roll is even" and **B** = "the roll is greater than 3." Before reading further, predict which of the numbers 1 through 6 make the statement "**A or B**" true. In particular, does 4 count? It is both even *and* greater than 3.
>
> > [!check]- Answer & Why  
> > The numbers are 2, 4, 5, 6. The number 4 counts. In mathematics, "or" is true when *at least one* part is true. The numbers 2 (even only), 5 (greater than 3 only), and 4 and 6 (both) all pass. Only 1 and 3 fail, because neither part is true for them. If you left out 4 and 6, the next sections show why that reading is not the mathematical one.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete — one die, checked outcome by outcome

The experiment is "roll one die." Its six possible outcomes are 1, 2, 3, 4, 5, 6. We collect them into one set called the **sample space**, the set of *all* possible outcomes. We write it $S = \{1,2,3,4,5,6\}$.

The statement "the roll is even" is true for some outcomes and false for others. We test each outcome and record the results:

| Outcome | A: even? | B: greater than 3? | A or B | A and B | not A |
| --- | --- | --- | --- | --- | --- |
| 1 | no | no | no | no | **yes** |
| 2 | **yes** | no | **yes** | no | no |
| 3 | no | no | no | no | **yes** |
| 4 | **yes** | **yes** | **yes** | **yes** | no |
| 5 | no | **yes** | **yes** | no | **yes** |
| 6 | **yes** | **yes** | **yes** | **yes** | no |

This is the same truth-value reasoning you used for statements earlier. The only new idea is that each row is one *outcome*, and each column picks out a collection of outcomes.

#### Step 2: Representational — a picture of the same table

The diagram below sorts the six outcomes into regions. Every outcome sits in exactly one region, and every region corresponds to one pattern of yes/no in the columns A and B above.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 260" role="img" aria-labelledby="venn-title" width="100%" style="max-width:480px">  
 <title id="venn-title">Venn diagram of A = even and B = greater than 3 for one die roll (svg_diagram)</title>  
 <rect x="10" y="10" width="460" height="240" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="20" y="242" font-size="14" fill="currentColor">S = {1,2,3,4,5,6}</text>  
 <circle cx="190" cy="135" r="80" fill="none" stroke="currentColor" stroke-width="2" />  
 <circle cx="290" cy="135" r="80" fill="none" stroke="currentColor" stroke-width="2" />  
 <text x="120" y="40" font-size="14" fill="currentColor">A: even</text>  
 <text x="300" y="40" font-size="14" fill="currentColor">B: greater than 3</text>  
 <text x="150" y="140" font-size="20" fill="currentColor">2</text>  
 <text x="232" y="125" font-size="20" fill="currentColor">4</text>  
 <text x="232" y="155" font-size="20" fill="currentColor">6</text>  
 <text x="325" y="140" font-size="20" fill="currentColor">5</text>  
 <text x="50" y="90" font-size="20" fill="currentColor">1</text>  
 <text x="50" y="130" font-size="20" fill="currentColor">3</text>  
</svg>

Reading it: inside circle A is "even." Inside circle B is "greater than 3." The overlap is "both." The numbers 1 and 3 sit in the rectangle but outside both circles, so neither statement is true for them.

#### Step 3: Abstract — the invariant rules

Now we name what the picture and table showed.

- **Membership.** $x \in A$ reads "x is an **element** of A," meaning x is one of the objects in the set. $x \notin A$ means it is not. For example, $4 \in \{2,4,6\}$ and $5 \notin \{2,4,6\}$.
- **Subset.** $A \subseteq S$ reads "A is a **subset** of S," meaning every element of A is also an element of S.
- **Event.** An **event** is a subset of the sample space: the set of outcomes for which a statement is true. Here, A = {2, 4, 6} and B = {4, 5, 6}.
- **Union.** $A \cup B$ is the set of outcomes in A, or in B, or in both. It matches "A or B."
- **Intersection.** $A \cap B$ is the set of outcomes in both A and B. It matches "A and B."
- **Complement.** $A^c$ is the set of outcomes in $S$ that are *not* in A. It matches "not A."
- **Empty set.** $\varnothing$ is the set with no elements, the event that can never happen.

| Words | Symbol | Die example |
| --- | --- | --- |
| A or B | $A \cup B$ | $\{2,4,5,6\}$ |
| A and B | $A \cap B$ | $\{4,6\}$ |
| not A | $A^c$ | $\{1,3,5\}$ |

### Worked Example: Two Coin Flips

Flip a coin twice. We record each outcome as an ordered pair (first flip, second flip), using H for heads and T for tails.

**Step 1. Build the sample space.** List every possible ordered pair.  
$S = \{(H,H),\ (H,T),\ (T,H),\ (T,T)\}$.  
*Why ordered pairs:* (H,T) and (T,H) are different results, since which flip gave the head matters. Writing the order keeps them separate.

**Step 2. Turn each statement into a set.** Check every outcome against the statement.

- E = "at least one head" $= \{(H,H),(H,T),(T,H)\}$. Only (T,T) fails.
- F = "at least one tail" $= \{(H,T),(T,H),(T,T)\}$. Only (H,H) fails.

**Step 3. Intersection.** Keep outcomes in *both* lists: $E \cap F = \{(H,T),(T,H)\}$.  
*Why:* "and" demands both statements be true, so only outcomes appearing in both lists survive.

**Step 4. Union.** Gather outcomes in *either* list, listing each once: $E \cup F = \{(H,H),(H,T),(T,H),(T,T)\} = S$.  
*Why:* (H,T) and (T,H) appear in both lists, but they are still just one outcome each. Every outcome has at least one head or at least one tail, so nothing is left out.

**Step 5. Complement.** $E^c$ = everything in $S$ not in E $= \{(T,T)\}$.  
*Why:* "not at least one head" means "no heads," and the only outcome with no heads is (T,T).

#### Faded Example 1 (one step removed)

Roll one die. Let C = "the roll is at most 3" and D = "the roll is at least 3."

> [!question]  
> Write C and D as sets. Then find $C \cap D$ and $C \cup D$.
>
> > [!check]- Answer & Why  
> > $C = \{1,2,3\}$ and $D = \{3,4,5,6\}$. The outcome 3 is in both lists (3 is at most 3, and 3 is at least 3), so $C \cap D = \{3\}$. Gathering everything from either list, each outcome once, gives $C \cup D = \{1,2,3,4,5,6\} = S$. The shared outcome 3 is written only once, because a set lists each object a single time.

#### Faded Example 2 (more steps removed)

Roll one die. Let A = "even" and B = "greater than 3," as before.

> [!question]  
> Find $A^c \cap B$. Before computing, say in words what event it describes.
>
> > [!check]- Answer & Why  
> > In words: "not even, and greater than 3." First, $A^c = \{1,3,5\}$. Then keep only those that are also in $B = \{4,5,6\}$. That leaves $A^c \cap B = \{5\}$. Doing the complement first matters here: the "not" attaches to A alone, and then "and B" filters what is left. Checking 5 directly agrees: it is odd and greater than 3.

### First-Principles Mechanism & Misconceptions

**Why this model works.** Every statement about an experiment is either true or false for each single outcome. A set records exactly *which* outcomes make it true. So combining statements with "and," "or," and "not" is the same as combining their sets with $\cap$, $\cup$, and complement. The sets do the bookkeeping that truth tables did for statements, and they also match the interval work you did earlier (see the spiral link below).

**Boundary conditions to respect:**

- **The sample space must be fixed first.** A complement means "everything in $S$ not in A," so it has no meaning until $S$ is stated. The complement of "even" is "odd" on a die, but on the whole numbers 1 to 10 it is a different set.
- **Events can be empty.** "The die shows 7" is a legitimate event, equal to $\varnothing$. Two events with no shared outcome, like "even" and "equals 5," have $A \cap B = \varnothing$.
- **Sets ignore repeats and order.** $\{2,4,6\} = \{6,2,4,4\}$.

#### Misconception: "A or B excludes outcomes in both"

> [!question]  
> **Predict.** Flip a coin twice. Let E = "at least one head" and F = "at least one tail." If "E or F" meant "exactly one of them," which outcomes would it contain? And which outcomes does it contain under the "at least one is true" meaning?
>
> > [!check]- Answer & Why  
> > Under the "exactly one" reading, only outcomes in one list but not the other qualify: (H,H) and (T,T). The outcomes (H,T) and (T,H) are in both lists, so they would be thrown out. Under the "at least one" reading, all four outcomes qualify. That second answer is the mathematical meaning of "or." It also makes sense here: flipping two coins always gives at least one head or at least one tail.

**Refute.** The exclusive reading would require every "or" to come with a hidden extra condition, "but not both." Mathematics avoids hidden conditions. The word "or" is true whenever at least one part is true, exactly as in the truth-value rules you already know. The soup-or-salad meaning ("you must pick one") is a different statement, not a different meaning of the same word.

**Repair.** If you really want "exactly one," say so by building it from the tools above: take $A \cup B$ and remove $A \cap B$. For the die with A = {2,4,6} and B = {4,5,6}, that gives $\{2,5\}$. Memory hook: *"or" keeps the overlap; "exactly one" throws it away.*

### Contrasting Cases

Here are the same three operations on three different sample spaces, plus a non-example that looks similar but is not an event combination.

|  | **Case 1: Die** | **Case 2: Two coins** | **Case 3: Whole numbers 1 to 10** | **Non-example** |
| --- | --- | --- | --- | --- |
| Sample space $S$ | $\{1,2,3,4,5,6\}$ | $\{(H,H),(H,T),(T,H),(T,T)\}$ | $\{1,\dots,10\}$ | — |
| A | even $=\{2,4,6\}$ | at least one head $=\{(H,H),(H,T),(T,H)\}$ | multiples of 3 $=\{3,6,9\}$ | — |
| B | greater than 3 $=\{4,5,6\}$ | at least one tail $=\{(H,T),(T,H),(T,T)\}$ | even $=\{2,4,6,8,10\}$ | — |
| $A \cap B$ | $\{4,6\}$ | $\{(H,T),(T,H)\}$ | $\{6\}$ | — |
| $A \cup B$ | $\{2,4,5,6\}$ | $S$ | $\{2,3,4,6,8,9,10\}$ | — |
| $A^c$ | $\{1,3,5\}$ | $\{(T,T)\}$ | $\{1,2,4,5,7,8,10\}$ | — |
| **Non-example** |  |  |  | "Roll a die: the sum is even." This is not about one roll. A single roll has no "sum." The statement needs a different experiment (for example, two rolls) and a different sample space. |

**What varies and what stays fixed.** The sample spaces and statements differ completely, but the procedure never changes: (1) list $S$; (2) turn each statement into the set of outcomes making it true; (3) combine the sets with the matching symbol. The non-example fails at step 1, because the statement is not a fact about one outcome of the stated experiment. That is why fixing the sample space comes first.

**Pattern to notice.** Case 2 gives $A \cup B = S$ even though $A \ne S$ and $B \ne S$. Two events can together cover every outcome. Case 3 gives a single shared outcome, 6, since it is the only number from 1 to 10 that is both a multiple of 3 and even.

### Exit Check (Unassisted Production)

> [!question]  
> **1. Mechanism recall.** In your own words: (a) Why does an outcome that lies in both A and B still belong to $A \cup B$? (b) Why must you state the sample space before taking a complement?
>
> > [!check]- Answer & Why  
> > (a) "Or" is true when at least one part is true. An outcome in both sets makes both parts true, so it certainly makes at least one true. It belongs to the union, and it is listed once because sets do not repeat elements. (b) The complement $A^c$ means "in $S$ but not in A." Without $S$, "everything else" has no boundary. The complement of "even" is different on $\{1,\dots,6\}$ than on $\{1,\dots,10\}$.

> [!question]  
> **2. Discrimination.** Use $S = \{1,\dots,10\}$, $A = \{3,6,9\}$ (multiples of 3), and $B = \{2,4,6,8,10\}$ (even). List the sets for "A or B," "A and B," and "not A, and B."
>
> > [!check]- Answer & Why  
> > "A or B" is $A \cup B = \{2,3,4,6,8,9,10\}$: everything in either list, with 6 written once. "A and B" is $A \cap B = \{6\}$: the only number in both lists. "Not A, and B" is $A^c \cap B$. First $A^c = \{1,2,4,5,7,8,10\}$, then keep those also in B, giving $\{2,4,8,10\}$. This differs from $A \cap B$ because the "not" flips A *before* the "and" filters, so 6 (which is in A) is excluded.

> [!question]  
> **3. Novel transfer.** Flip a coin three times and record each outcome as an ordered triple such as (H,T,H). Let E = "the first flip is heads" and F = "exactly two heads." (a) List $S$. (b) Find $E \cap F$ and $E \cup F$. (c) Describe in words the event $(E \cup F)^c$, then list it.
>
> > [!check]- Answer & Why  
> > (a) $S = \{HHH, HHT, HTH, HTT, THH, THT, TTH, TTT\}$. Eight triples, because each position has two possibilities and order matters. (b) $E = \{HHH, HHT, HTH, HTT\}$ and $F = \{HHT, HTH, THH\}$. Shared: $E \cap F = \{HHT, HTH\}$. Together: $E \cup F = \{HHH, HHT, HTH, HTT, THH\}$. (c) In words, "the first flip is not heads, *and* it is not the case that there are exactly two heads," that is, neither E nor F happens. Checking each leftover outcome gives $\{THT, TTH, TTT\}$: each starts with T and has one or zero heads.

> [!question]  
> **4. Spiral link (ch04.it02: Linear Inequalities and Intervals).** Take the whole number line as the sample space. Let A be the solution set of $x > 1$ and B the solution set of $x \le 4$. Write $A \cap B$ and $A \cup B$ in interval notation, and say which of "and"/"or" produced each.
>
> > [!check]- Answer & Why  
> > $A = (1, \infty)$ and $B = (-\infty, 4]$. "And" gives the intersection: numbers satisfying both, $(1, 4]$. "Or" gives the union: numbers satisfying at least one. Every real number is either greater than 1 or at most 4 (or both), so $A \cup B$ is the entire number line. This is the same and/or logic you used for compound inequalities, now seen as set operations. Notice that the overlap (1, 4] is *included* in the union, exactly as outcomes in both events are.

> [!question]  
> **5. Spiral link (ch02.it02: Implication and Equivalence).** Suppose every outcome in A is also in B, so $A \subseteq B$. (a) Write this as an if-then statement about an outcome $x$. (b) What are $A \cap B$ and $A \cup B$? (c) If the converse also holds, what can you conclude about A and B?
>
> > [!check]- Answer & Why  
> > (a) "If $x \in A$, then $x \in B$." Being a subset *is* an implication holding for every element. (b) Everything in A is already in B, so the overlap is all of A: $A \cap B = A$. Adding A's elements to B changes nothing: $A \cup B = B$. (c) The converse says "if $x \in B$ then $x \in A$." With both directions true, $x \in A$ if and only if $x \in B$, so A and B contain exactly the same outcomes: $A = B$.

### Retention Anchors

- **Primitives.**
  - Sample space $S$ = the set of all outcomes of the experiment.
  - Event = a subset of $S$, the outcomes where a statement is true.
  - $x \in A$ means x is an element of A.
- **Causal edges.**
  - Statement about an outcome → set of outcomes that make it true.
  - "or" → $\cup$ (at least one true); "and" → $\cap$ (both true); "not" → complement relative to $S$.
  - $A \subseteq B$ ↔ "if $x \in A$ then $x \in B$"; both directions ↔ $A = B$.
- **Procedure.** Fix $S$ first, then check outcomes one at a time, then combine sets.
- **Refuted misconception.** "A or B" does **not** exclude outcomes in both. Overlap outcomes make both parts true, so they belong to the union. To exclude the overlap, ask for "exactly one" and build it as $(A \cup B)$ minus $(A \cap B)$.
- **Spiral anchors.** Compound inequalities: "and" intersects intervals, "or" unites them. Implication: subset = if-then.
