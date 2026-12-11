## Equality and Solution Sets

### Advance Organizer

**Quick refresher:** in the last unit, "$A$ if and only if $B$" meant the implication runs in both directions, so $A$ and $B$ are true in exactly the same situations.

**Where this fits.** Chapter 2 asks one question again and again: *what makes a step in a piece of mathematics true?* Later, when you rearrange $x + 3 = 7$ into $x = 4$, you will be claiming the new line says "the same thing" as the old one. That claim needs a precise meaning, and this unit supplies it.

**The problem it solves.** Without a precise meaning, "same thing" is a feeling. With one, you can test it. The unit builds three ideas:

1. **Equality** is a relation you can read in both directions and chain across several lines.
2. A **solution set** collects every value that makes an equation true.
3. **Equivalent equations** are two equations with exactly the same solution set.

**Default convention.** Unless a problem says otherwise, "number" means any number met so far: whole numbers, their opposites, fractions, and decimals.

> [!question] Entry Prediction  
> Commit to a guess before reading on. A mystery number $x$ is hiding in each equation below.  
> (a) How many numbers make $x + 3 = 7$ a true statement?  
> (b) How many numbers make $x + 1 = x$ a true statement?

> [!check]- Answer & Why  
> (a) Exactly one, the number $4$. (b) None.
>
> If you guessed "one answer each," you were treating an equation as a machine that always produces an answer. An equation is a *statement* (true or false) about a mystery number. Some statements are true for one number, some for many, and some for none. The rest of the unit makes this precise.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the mystery-box game

A friend hides a number in a box and says: "If you add $3$ to my number, you get $7$." You make guesses and she says whether each guess fits.

| Guess | Put it in the box | Statement | True or false? |
| --- | --- | --- | --- |
| $2$ | $(2) + 3 = 7$ | $5 = 7$ | false |
| $4$ | $(4) + 3 = 7$ | $7 = 7$ | true |
| $5$ | $(5) + 3 = 7$ | $8 = 7$ | false |
| $-3$ | $(-3) + 3 = 7$ | $0 = 7$ | false |

Each guess is a **candidate**: a value we are considering. We replace $x$ with the candidate in parentheses, as in the earlier unit on substitution, which turns the equation into an ordinary statement with a truth value. A candidate that makes the statement true is a **solution**.

```mermaid
flowchart LR
  E["Equation: x + 3 = 7"] --> C{"Pick a candidate value"}
  C --> S["Substitute with parentheses: (4) + 3 = 7"]
  S --> T{"Is the resulting statement true?"}
  T -- "true" --> IN["Candidate is a solution"]
  T -- "false" --> OUT["Candidate is not a solution"]
  IN --> SET["Solution set = every candidate that lands in true"]
```

#### Representational: the number line shows why only one

Four guesses do not prove that nothing else works. The number line does. Addition is signed movement, so $x + 3 = 7$ says: *start at $x$, move 3 steps right, and you land on 7.*

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 135" role="img" aria-label="(svg_diagram) Number line from 0 to 8. An arc labeled plus 3 runs from 4 to 7, showing that starting at 4 and moving 3 steps right lands on 7.">  
<title>(svg_diagram) x + 3 = 7 on the number line</title>  
<line x1="20" y1="90" x2="500" y2="90" stroke="currentColor" stroke-width="2" />  
<g stroke="currentColor" stroke-width="2">  
<line x1="40" y1="84" x2="40" y2="96" /><line x1="95" y1="84" x2="95" y2="96" /><line x1="150" y1="84" x2="150" y2="96" /><line x1="205" y1="84" x2="205" y2="96" /><line x1="260" y1="84" x2="260" y2="96" /><line x1="315" y1="84" x2="315" y2="96" /><line x1="370" y1="84" x2="370" y2="96" /><line x1="425" y1="84" x2="425" y2="96" /><line x1="480" y1="84" x2="480" y2="96" />  
</g>  
<g fill="currentColor" font-size="14" text-anchor="middle" font-family="sans-serif">  
<text x="40" y="113">0</text><text x="95" y="113">1</text><text x="150" y="113">2</text><text x="205" y="113">3</text><text x="260" y="113">4</text><text x="315" y="113">5</text><text x="370" y="113">6</text><text x="425" y="113">7</text><text x="480" y="113">8</text>  
<text x="342" y="40">+3</text>  
<text x="260" y="130">start: x</text>  
<text x="425" y="130">lands on 7</text>  
</g>  
<path d="M260 82 Q342 20 421 80" fill="none" stroke="currentColor" stroke-width="2" marker-end="url(#arr)" />  
<circle cx="260" cy="90" r="5" fill="currentColor" />  
</svg>

Only one spot on the line is exactly 3 steps to the left of $7$, and that spot is $4$. So the guessing game has a complete answer: $4$ is the only solution.

### Intuition to Formalism, continued: the abstract rules

#### Abstract: solution set and equivalent equations

> **Solution set.** The solution set of an equation is the collection of *all* numbers that make it a true statement. A **set** is a collection of things, written inside braces. The solution set of $x + 3 = 7$ is $\{4\}$, the set whose only member is $4$. A set with no members is the **empty set**, written $\{\ \}$ or $\varnothing$.

> **Equivalent equations.** Two equations are equivalent when they have *exactly the same* solution set. In the language of the last unit: for every number $n$, "$n$ satisfies the first equation" if and only if "$n$ satisfies the second."

#### The "=" sign: reversible and chainable

The solution set only makes sense if "$=$" behaves well. Here is what it promises. $a = b$ states that $a$ and $b$ are two names for the *same value*. Three consequences follow, and you will rely on all of them:

| Property | Statement | Concrete check |
| --- | --- | --- |
| Sameness | $a = a$ | $5 = 5$ |
| **Reversible** | If $a = b$, then $b = a$ | $3 + 4 = 7$ and $7 = 3 + 4$ say the same thing |
| **Chainable** | If $a = b$ and $b = c$, then $a = c$ | $2(3+4) = 2 \cdot 7 = 14$ means $2(3+4) = 14$ |

A chain such as $2(3+4) = 2\cdot 7 = 14$ is one long claim: *every* value in the chain is the same value. Reading the first and last entries together gives a true statement, $2(3+4) = 14$. That is why a line of work can be trusted only if every "$=$" in it is true.

#### Worked Example 1: the solution set of $x + 3 = 7$

| Step | Statement | Reason |
| --- | --- | --- |
| 1 | $x + 3 = 7$ asks: start at $x$, move 3 right, land on 7 | addition as signed movement |
| 2 | $x$ must be the spot 3 steps left of 7, which is $7 + (-3)$ | moving left 3 is adding the opposite of 3 |
| 3 | $7 + (-3) = 4$ | signed addition |
| 4 | No other spot is 3 steps left of 7 | a number line has one point at a given distance in a given direction |
| 5 | $(4) + 3 = 7$ is true | substitution with parentheses |
| 6 | The solution set is $\{4\}$ | steps 3–5: $4$ works and nothing else can |

#### Worked Example 2: are $2x = 8$ and $x + 1 = 5$ equivalent?

| Step | Statement | Reason |
| --- | --- | --- |
| 1 | $2x = 8$ means two copies of $x$ make 8 | meaning of $2x$ |
| 2 | The only such number is $8 \div 2 = 4$ | division is the inverse of multiplication, and $8 \div 2$ has one value |
| 3 | $2(4) = 8$ is true, so the solution set is $\{4\}$ | substitution with parentheses |
| 4 | $x + 1 = 5$: $x$ is 1 step left of 5, so $x = 4$ | addition as signed movement |
| 5 | Solution set is $\{4\}$ | $(4) + 1 = 5$ is true, and no other spot works |
| 6 | Both equations have the solution set $\{4\}$, so they are equivalent | definition of equivalent equations |

The equations *look* different but say the same thing about the mystery number, which is exactly what "equivalent" means.

#### Faded Example 1

Find the solution set of $x - 2 = 5$. Steps 1 and 2 are done for you; finish the rest.

1. Subtraction is adding the opposite, so $x - 2$ is $x + (-2)$. The equation says: start at $x$, move 2 left, land on 5.
2. So $x$ is the spot 2 steps *right* of 5.

> [!question] Complete steps 3 and 4  
> What is $x$, and how do you confirm it with a candidate test? Write the solution set.

> [!check]- Answer & Why  
> 3. $x = 5 + 2 = 7$.  
> 4. Test with parentheses: $(7) - 2 = 5$ is true. Only one spot on the line is 2 steps right of 5, so the solution set is $\{7\}$.
>
> Moving left to reach 5 means we must have started to the right of 5. The direction reverses when you go backward along the movement.

#### Faded Example 2

> [!question] Are $x + 4 = 9$ and $3x = 15$ equivalent?  
> Only the setup is given: *equivalent* means *same solution set*. Find both solution sets yourself, give a reason for each line, then decide.

> [!check]- Answer & Why  
> $x + 4 = 9$: $x$ is 4 steps left of 9, so $x = 5$. Test: $(5) + 4 = 9$ is true. Solution set $\{5\}$.
>
> $3x = 15$: three copies of $x$ make 15, and $15 \div 3 = 5$. Test: $3(5) = 15$ is true. Solution set $\{5\}$.
>
> The solution sets are identical, so the equations are equivalent. The decision rests only on comparing the two sets, not on how the equations look.

### First-Principles Mechanism & Misconceptions

#### Why a solution set is the right tool

Two statements "say the same thing" exactly when they are true in the same situations. Here the situations are the possible values of $x$. The solution set records those situations, so comparing solution sets is the same as asking whether "$n$ satisfies equation 1 $\iff$ $n$ satisfies equation 2" holds for every number $n$.

#### Boundary conditions

- **The allowed numbers matter.** $x + 6 = 2$ has solution set $\{-4\}$ if negative numbers are allowed. If only whole numbers are allowed, no candidate works and the set is empty. Always know which numbers you are searching.
- **A solution set can be tiny, huge, or empty.** $x + 3 = 7$ has one member. $x + x = 2x$ is true for *every* number (like terms combine), so its solution set is all numbers. $x + 1 = x$ has no member.
- **Equivalent is stronger than "implies."** If $x = 2$ then $x \cdot x = 4$, but the reverse fails, since $x = -2$ also gives $x \cdot x = 4$. One direction of implication does not make two equations equivalent. You need both directions.

#### Misconception 1: "= means the answer comes next"

> [!question] Predict  
> A student computes $3 + 4 = 7 + 2 = 9$. Each small step is correct arithmetic. Is the *whole line* a true statement?

> [!check]- Answer & Why  
> No. The line is false as written.

**Refute.** Because "$=$" is chainable, a line with several "$=$" signs claims every value in it is the same. This line claims $3 + 4 = 9$, but $3 + 4 = 7$. Reading "$=$" as "now write the result" lets the false claim slip in.

**Repair.** Make every "$=$" a true claim about the two things beside it. Write either $3 + 4 + 2 = 7 + 2 = 9$, or two separate lines: $3 + 4 = 7$, then $7 + 2 = 9$.

#### Misconception 2: "= is assignment, so $x = x + 1$ makes sense"

> [!question] Predict  
> In many programming languages, `x = x + 1` is a normal instruction. As a math equation, how many numbers satisfy $x = x + 1$?

> [!check]- Answer & Why  
> None. The solution set is empty, $\varnothing$.

**Refute.** Test any candidate: $(5) = (5) + 1$ says $5 = 6$, which is false. In general, $x + 1$ is the spot one step right of $x$, a different point on the number line, so the two sides can never be the same value.

**Repair.** Two different jobs share the symbol. In code, `x = x + 1` is a *command*: take the stored value, add one, store it back. In mathematics, "$=$" is a *statement* with a truth value that asks whether two things are the same. Keep this distinction in mind whenever you see "$=$" in mathematics.

### Contrasting Cases

| Case | Equation(s) | Solution set(s) | Equivalent? |
| --- | --- | --- | --- |
| A (flipped) | $x + 3 = 7$ and $7 = x + 3$ | $\{4\}$ and $\{4\}$ | Yes. "$=$" is reversible. |
| B (looks different) | $2x = 8$ and $x + 1 = 5$ | $\{4\}$ and $\{4\}$ | Yes. Same set. |
| C (near miss) | $x + 3 = 7$ and $x + 3 = 8$ | $\{4\}$ and $\{5\}$ | **No.** Different sets. |
| D (non-example) | $x = 2$ and $x \cdot x = 4$ | $\{2\}$ and $\{2, -2\}$ | **No.** The first implies the second, but not the reverse, since $(-2)(-2) = 4$. |
| E (no solution) | $x + 1 = x$ | $\varnothing$ | Not equivalent to any equation that has a solution. |

**What varies and what stays.** The *appearance* of the equation changes freely between A and B, yet the verdict depends only on the solution sets. Cases C and D show that small changes in appearance or a one-way implication can change the set. Case E shows that "no solution" is a legitimate answer, not a failure.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words: what is a solution set, and what must be true of two equations for them to be equivalent? Name the logical connective from the previous unit that captures "equivalent."

> [!check]- Answer & Why  
> A solution set is the collection of all numbers that make an equation a true statement. Two equations are equivalent when their solution sets are exactly the same. In logic, this is "if and only if": a number satisfies the first equation if and only if it satisfies the second. Matching sets means the implication holds in both directions.

> [!question] 2. Discrimination  
> Which of these pairs are equivalent?  
> (a) $x + 2 = 9$ and $x = 7$  
> (b) $x + 3 = 3 + x$ and $x = x$  
> (c) $3x = 0$ and $x + 5 = 5$  
> (d) $x + 1 = x + 2$ and $x = 0$

> [!check]- Answer & Why  
> (a), (b), and (c) are equivalent. (d) is not.  
> (a) Both are $\{7\}$.  
> (b) The commutative property makes the left equation true for every number, and $x = x$ is also true for every number, so both sets are all numbers.  
> (c) $3x = 0$ gives $0 \div 3 = 0$, so $\{0\}$; $x + 5 = 5$ also gives $\{0\}$.  
> (d) $x + 1$ and $x + 2$ are always different spots on the number line, so the first set is empty, while $x = 0$ has solution set $\{0\}$.

> [!question] 3. Novel transfer  
> Find the solution set of $x + 6 = 2$ when (i) all numbers are allowed, and (ii) only whole numbers are allowed. Give a reason for each conclusion.

> [!check]- Answer & Why  
> (i) $x$ is 6 steps left of $2$, so $x = 2 + (-6) = -4$. The test $(-4) + 6 = 2$ is true, so the solution set is $\{-4\}$.  
> (ii) $-4$ is not a whole number and nothing else works, so the solution set is empty.  
> The solution set depends on which numbers you are allowed to try, so state the allowed numbers first.

> [!question] 4. Spiral link: substitution and implication  
> Substitute $x = -2$ into $x \cdot x = 4$, using parentheses, and state the truth value. Then answer: is "If $x \cdot x = 4$, then $x = 2$" true? If it is false, give a counterexample. What does this say about whether $x = 2$ and $x \cdot x = 4$ are equivalent?

> [!check]- Answer & Why  
> $(-2)\cdot(-2) = 4$ is true (negative times negative is positive). So $x = -2$ satisfies the equation, but $-2 \neq 2$. That single value is a counterexample, so the converse is false.  
> "If $x = 2$ then $x \cdot x = 4$" is true, but one direction alone is not enough. The equations are not equivalent, because their solution sets differ: $\{2\}$ versus $\{2, -2\}$.

### Retention Anchors

**Lean primitives**

- $a = b$ means $a$ and $b$ are the same value; it is a statement, true or false, not a command.
- A **solution** of an equation is a number that makes it a true statement after substitution with parentheses.
- The **solution set** is the collection of *all* solutions (it may be one member, many, all numbers, or empty).
- **Equivalent equations** have exactly the same solution set.

**Causal edges**

- "$=$" is reversible and chainable → a chain of equal signs is one claim that every entry has the same value.
- Same truth in the same situations ("$\iff$") → same solution set → equivalent.
- Solution sets depend on the allowed numbers → state them first.
- One-way implication gives a subset relation, not equality of solution sets → counterexample shows non-equivalence.

**Refuted misconceptions**

- "$=$ means the answer comes next" → a chain like $3 + 4 = 7 + 2 = 9$ claims $3 + 4 = 9$, which is false.
- "$=$ is assignment, so $x = x + 1$ makes sense" → as a statement it is false for every number: the solution set is $\varnothing$.

**Next:** unit ch02.it04 begins writing short proofs, where every line needs a stated reason, and the solid footing on "$=$" built here is what makes those reasons checkable.
