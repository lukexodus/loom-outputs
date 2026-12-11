## Systems: Substitution and Elimination

### Advance Organizer

**Goal.** Find the values of two unknowns that make two equations true, justify each step, and verify the result.

**Vocabulary for this unit**

- A **system** is a set of equations that must all be true together.
- A **simultaneous solution** is one ordered pair $(x, y)$ that makes *every* equation in the system true ("simultaneous" means "at the same time").
- To **isolate** a variable means to rearrange an equation so that the variable stands alone on one side.

**Refreshers**

- **The coordinate plane (ch05.it01):** the graph of an equation is the set of all ordered pairs that make it true.
- **Linear equations (ch03.it02):** you solve for one unknown by undoing operations while keeping the same solution set.

**When this applies.** Use it when you have two unknowns and two linear equations (equations whose graphs are straight lines) that must both hold.

> [!question] Entry Prediction  
> A solver is given $x + y = 10$ and $x - y = 4$. They add the equations, get $2x = 14$, write "$x = 7$", and stop.
>
> 1. Is the problem finished?
> 2. Does the pair $(7, 100)$ make $2x = 14$ true? Does it solve the system?

> [!check]- Answer & Why
>
> 1. No. A solution of this system is a **pair**. With $x = 7$, the equation $x + y = 10$ gives $y = 3$, so the pair is $(7, 3)$.
> 2. $(7, 100)$ makes $2x = 14$ true, because $2(7) = 14$ and $y$ does not appear. It does not solve the system, because $7 + 100 \neq 10$.
>
> The combined equation is a *consequence* of the system. On its own, it has forgotten the condition on $y$.

### Conceptual Why + Worked Example

#### Concrete: two purchases

A pen and a notebook cost 7 coins together. Three pens and a notebook cost 13 coins. Each pen has the same price, and so does each notebook.

The second purchase has 2 extra pens and costs 6 extra coins. So one pen costs 3 coins, and the notebook costs $7 - 3 = 4$ coins.

Let $x$ be the price of one pen in coins and $y$ the price of one notebook in coins:

$$
\begin{cases} x + y = 7 \\ 3x + y = 13 \end{cases}
$$

#### Representational: one pair on both lists

| $x$ | $y$ from $x+y=7$ | $y$ from $3x+y=13$ |
| --- | --- | --- |
| 1 | 6 | 10 |
| 2 | 5 | 7 |
| **3** | **4** | **4** |
| 4 | 3 | 1 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 300" role="img" aria-label="Two graphs sharing the point (3, 4) (svg_diagram)" width="360">  
<title>The simultaneous solution lies on both graphs (svg_diagram)</title>  
<line x1="50" y1="260" x2="340" y2="260" stroke="currentColor" />  
<line x1="50" y1="260" x2="50" y2="15" stroke="currentColor" />  
<line x1="50" y1="141" x2="325" y2="226" stroke="`#2563eb`" stroke-width="3" />  
<line x1="50" y1="39" x2="288" y2="260" stroke="`#d97706`" stroke-width="3" />  
<line x1="50" y1="192" x2="215" y2="192" stroke="currentColor" stroke-dasharray="4 4" />  
<line x1="215" y1="192" x2="215" y2="260" stroke="currentColor" stroke-dasharray="4 4" />  
<circle cx="215" cy="192" r="6" fill="`#dc2626`" />  
<g fill="currentColor" font-size="13">  
<text x="225" y="184">(3, 4) is on both</text>  
<text x="212" y="278">3</text>  
<text x="34" y="196">4</text>  
<text x="34" y="145">7</text>  
<text x="28" y="43">13</text>  
<text x="343" y="264">x</text>  
<text x="46" y="12">y</text>  
</g>  
<text x="270" y="215" fill="`#2563eb`" font-size="13">x + y = 7</text>  
<text x="92" y="65" fill="`#d97706`" font-size="13">3x + y = 13</text>  
</svg>

Each graph shows the pairs that satisfy one equation. The simultaneous solution is the point that belongs to both.

#### Method 1: Substitution

**Substitution** uses one equation to replace a variable in the *other* equation.

**Why it works.** If $y = 2x - 1$, then $y$ and $2x - 1$ name the same number, so one may replace the other. You met this move in Variables and Substitution (ch01.it01): put the replacement in parentheses.

**Worked example**

$$
\begin{cases} y = 2x - 1 & (1) \\ 5x - 2y = 4 & (2) \end{cases}
$$

| Step | Reason |
| --- | --- |
| $5x - 2(2x - 1) = 4$ | In (2), replace $y$ using (1); parentheses keep the whole expression multiplied by $-2$ |
| $5x - 4x + 2 = 4$ | Distribution, including the sign |
| $x + 2 = 4$ | Combine like terms |
| $x = 2$ | Subtract 2 from both sides |
| $y = 2(2) - 1 = 3$ | Put $x = 2$ into (1) to get the second unknown |
| (1): $3 = 2(2) - 1$ is true | Check the first original equation |
| (2): $5(2) - 2(3) = 4$ is true | Check the second original equation |

**Solution:** $(x, y) = (2, 3)$.

#### Method 2: Elimination

**Elimination** combines the equations so that one variable's terms add to zero, which removes (eliminates) that variable.

For the pens, subtract the first equation from the second:

$$
(3x + y) - (x + y) = 13 - 7 \quad\Longrightarrow\quad 2x = 6
$$

This is the "2 extra pens cost 6 extra coins" argument written in symbols.

**Why it is legal.** Write the two equations as $A = B$ and $C = D$, and let $k$ be any number. Because $C = D$, the amounts $kC$ and $kD$ are equal, so adding them to the two sides of $A = B$ is doing the same thing to both sides:

$$
A + kC = B + kD
$$

**Why nothing is lost.** Keep $C = D$ next to the new equation. You can then subtract $kC = kD$ and recover $A = B$. The move is reversible, as in Moves That Preserve Solutions (ch03.it01):

$$
\{A = B,\; C = D\} \quad\text{has the same solutions as}\quad \{A + kC = B + kD,\; C = D\}
$$

The right side still has **two** equations. The combined equation cannot replace the whole system by itself.

**Worked example with multipliers**

$$
\begin{cases} 2x + 3y = 12 & (1) \\ 5x - 2y = 11 & (2) \end{cases}
$$

| Step | Reason |
| --- | --- |
| $4x + 6y = 24$ | Multiply all of (1) by 2 |
| $15x - 6y = 33$ | Multiply all of (2) by 3, making the $y$ coefficients opposites |
| $19x = 57$ | Add the equations; $6y + (-6y) = 0$ |
| $x = 3$ | Divide by 19, which is not zero |
| $2(3) + 3y = 12$ | Return to an original equation, (1) |
| $y = 2$ | Subtract 6, then divide by 3 |
| (1): $2(3) + 3(2) = 12$ is true | Check |
| (2): $5(3) - 2(2) = 11$ is true | Check |

**Solution:** $(3, 2)$.

#### The shared shape of both methods

```mermaid
flowchart TD
  S["Two equations, two unknowns"] --> Q{"Is a variable alone or easy to isolate?"}
  Q -->|Yes| SUB["Substitute into the OTHER equation"]
  Q -->|No| ELIM["Scale so one variable cancels, then add or subtract"]
  SUB --> ONE["Solve the one-variable equation"]
  ELIM --> ONE
  ONE --> BACK["Use it with a retained equation to find the second variable"]
  BACK --> CHECK["Check the pair in BOTH original equations"]
```

Either method works on these systems. The choice affects how much arithmetic you do, not the solution.

### Faded Example

$$
\begin{cases} 3x + 4y = 10 & (1) \\ 5x - 2y = 8 & (2) \end{cases}
$$

> [!question] Fill in the blanks
>
> 1. To cancel $y$, multiply equation (2) by ____ , giving ____ .
> 2. Add this to equation (1): ____ .
> 3. So $x =$ ____ .
> 4. Substitute into equation (1): ____ , so $y =$ ____ .
> 5. Check in (1): ____ . Check in (2): ____ .
> 6. Why must you multiply the right side, 8, as well?

> [!check]- Answer & Why
>
> 1. Multiply by $2$, giving $10x - 4y = 16$. The $y$ terms are now opposites, $4y$ and $-4y$.
> 2. $13x = 26$.
> 3. $x = 2$.
> 4. $3(2) + 4y = 10$, so $4y = 4$ and $y = 1$.
> 5. (1): $6 + 4 = 10$ is true. (2): $10 - 2 = 8$ is true.
> 6. Multiplying both sides by the same nonzero number keeps the solutions. Changing only the left side creates a different condition.

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | Repair |
| --- | --- | --- |
| Substituting back into the equation you just rearranged | Putting $y = 7 - x$ into $x + y = 7$ gives $7 = 7$, which is true but uses no information from the second equation | Substitute into the **other** equation |
| Multiplying an equation by 0 | It becomes $0 = 0$, and the original condition cannot be recovered | Use a nonzero multiplier on any equation you are replacing |
| Subtracting only the first term | $(5x + y) - (2x - 3y)$ is $3x + 4y$, not $3x - 2y$ | Put parentheses around the whole expression being subtracted |
| Dividing by a letter that might be zero | From $ky = 6 - x$, writing $y = \frac{6 - x}{k}$ assumes $k \neq 0$ | State the condition, and treat $k = 0$ separately |
| Stopping after one variable | You have only half of an ordered pair | Find the second value, then check both equations |
| Checking only one equation | Many pairs satisfy one equation but fail the other | Check **both originals** |

**Where this unit's routine stops.** Sometimes both variables disappear when you correctly combine the two equations. Do not invent values for $x$ or $y$. Reading that outcome is the job of the next unit, Counting a System's Solutions.

### Exit Check (Unassisted Problem & Transfer)

Work without looking back. Write a reason beside every line.

> [!question] Unassisted problem  
> Solve and verify:
>
> $$
> \begin{cases} 4x + 3y = 5 \\ 3x - y = 7 \end{cases}
> $$

> [!check]- Answer & Why  
> Isolate $y$ in the second equation, since its coefficient is $-1$: $y = 3x - 7$.
>
> Substitute into the first: $4x + 3(3x - 7) = 5$.
>
> Distribute and combine: $13x - 21 = 5$.
>
> Add 21 and divide by 13: $x = 2$.
>
> Back-substitute: $y = 3(2) - 7 = -1$.
>
> Check: $4(2) + 3(-1) = 5$ is true, and $3(2) - (-1) = 7$ is true.
>
> **Solution:** $(2, -1)$. Elimination also works: multiply the second equation by 3 and add it to the first.

> [!question] Transfer: new unknowns  
> The line $y = mx + b$ passes through $(2, 1)$ and $(5, 10)$. Use a system to find $m$ and $b$. Then explain why one point would not have been enough to determine them with this method.

> [!check]- Answer & Why  
> Each point on the line must make $y = mx + b$ true, so:
>
> $$
> \begin{cases} 2m + b = 1 \\ 5m + b = 10 \end{cases}
> $$
>
> Subtract the first from the second to eliminate $b$: $3m = 9$, so $m = 3$.
>
> From $2(3) + b = 1$, we get $b = -5$.
>
> Check: $3(2) - 5 = 1$ is true, and $3(5) - 5 = 10$ is true. The line is $y = 3x - 5$.
>
> One point gives only $2m + b = 1$. Many pairs satisfy it, such as $(m, b) = (0, 1)$ and $(1, -1)$. The second point supplies the second condition. The slope calculation $\frac{10 - 1}{5 - 2} = 3$ agrees with $m$.

### Retention Anchors

**Decision triggers**

- A variable is already alone, or has coefficient $1$ or $-1$: consider **substitution**.
- Matching or opposite coefficients, or easy multiples: consider **elimination**.

**Invariants (what must stay true)**

- A solution is an ordered pair that satisfies **all** the equations.
- When you create a new equation, keep an original beside it. You need two conditions to carry the same information.

**Error traps**

- "I found $x$, so I am done." You still need $y$.
- "The combined equation is the system." It is only one part of an equivalent system.
- "It checks in one equation." It must check in both.

**Recall line:** *Reduce to one unknown, recover the other, check both.*
