## Two-dimensional DP: LCS and edit distance

### Advance Organizer

**Goal.** By the end you can do four things:

- Derive two recurrences by asking what the *last characters* could be doing.
- Fill both tables by hand.
- Write both algorithms from a blank page.
- Recover an actual answer, not just a number, in $\Theta(mn)$ time.

**Refresher from ch09.it04.** In weighted intervals and coin change, the state was *one* number (the first $k$ intervals, or amount $a$). The recurrence came from enumerating the choices for the last item (take it or skip it). The cost was the number of states times the work per state. The recipe is unchanged here. There are now two sequences, so the state needs two numbers.

**When this procedure applies.**

- The input is two sequences (strings or arrays) and the question compares or aligns them.
- The decision sits at the ends of the sequences.
- Once the end is decided, what remains is the same question on shorter pieces.

**The two problems.** A **subsequence** of a string is what remains after deleting zero or more characters without reordering the rest. The kept characters need *not* be adjacent: "ACE" is a subsequence of "ABCDE" (delete B and D).

| Problem | Input | Output | Example |
| --- | --- | --- | --- |
| Longest common subsequence (LCS) | strings $X$ (length $m$), $Y$ (length $n$) | length of the longest string that is a subsequence of both | $X$ = ABCB, $Y$ = BCAB gives 3 (BCB) |
| Edit distance | strings $X$, $Y$ | fewest single-character edits (insert, delete, substitute one character) turning $X$ into $Y$ | CAT to ACT gives 2 |

**Notation.** Write $X = x_1x_2\dots x_m$. Let $X_i$ be the first $i$ characters (the *prefix of length $i$*), with $X_0$ the empty string. In 0-indexed code, $x_i$ is `X[i-1]`.

> [!question] Entry Prediction  
> Let $X$ and $Y$ both have length 3 and share no characters. Consider this natural recursion on the lengths $(i, j)$ of the two prefixes. At a mismatch, make two calls: one dropping the last character of $X$, one dropping the last character of $Y$. Stop (one call, no more branching) when $i = 0$ or $j = 0$.
>
> (a) Starting at $(3,3)$, give two *different* sequences of drops that both arrive at $(2,2)$.  
> (b) How many *different* pairs $(i,j)$ can ever appear?  
> (c) Guess: is the total number of calls closer to 16 or to 40?

> [!check]- Answer & Why  
> (a) Drop from $X$ then from $Y$, or drop from $Y$ then from $X$. Both arrive at $(2,2)$, so the recursion solves $(2,2)$ twice. Deeper cells are reached by more and more routes.
>
> (b) $i$ and $j$ each range over $0,1,2,3$, so there are $4 \times 4 = 16$ pairs.
>
> (c) Counting calls with $N(i,j) = 1 + N(i-1,j) + N(i,j-1)$ and $N = 1$ on the edges gives $N(3,3) = 39$ calls for only 16 distinct pairs. For longer strings the call count grows exponentially while the pair count grows like $mn$. This is the same overlapping-subproblems situation as naive Fibonacci, so caching by the pair $(i,j)$ is the fix.

### Conceptual Why + Worked Example

#### Step 1: See the answer as an alignment (concrete)

For $X$ = ABCB and $Y$ = BCAB, write the strings in columns. Put a character from each string in the same column to pair them, and use `-` for a gap.

```
X:  A  B  C  -  B
|  |     |
Y:  -  B  C  A  B
```

The three paired columns spell BCB, a common subsequence of length 3. Notice that the pairs skip characters, so a subsequence is **not** a contiguous block. This picture is called an **alignment**. Each column holds a pair, or a character facing a gap. Pairs never cross, because order is preserved.

#### Step 2: Choose the state (representational)

Recall from ch09.it02 that the state is the information the remaining decisions depend on. After deciding the ends, what is left is "the same problem on shorter prefixes of both strings." So:

$$
L(i,j) = \text{length of an LCS of } X_i \text{ and } Y_j, \qquad 0 \le i \le m,\ 0 \le j \le n.
$$

This is the new idea of **state as a pair of prefix lengths**. There are $(m+1)(n+1)$ states, and the answer lives at $L(m,n)$.

#### Step 3: Recurrence by cases on the last characters (abstract)

Look at the last characters $x_i$ and $y_j$. Only two situations are possible.

$$
L(i,j)=\begin{cases}0 & i=0 \text{ or } j=0\\ L(i-1,j-1)+1 & x_i=y_j\\ \max\big(L(i-1,j),\,L(i,j-1)\big) & x_i\ne y_j\end{cases}
$$

**Why the base case holds.** The empty string's only subsequence is the empty string.

**Why the match case holds.** Let $c = x_i = y_j$.

- ($\ge$) Take a longest common subsequence of $X_{i-1}$ and $Y_{j-1}$ and append $c$. It is still common to both and one longer.
- ($\le$) Let $Z$ be a longest common subsequence of $X_i$ and $Y_j$. It is nonempty, since $c$ alone is common. Suppose its last character $z$ differs from $c$. Then $z$ is paired with positions *before* $i$ and *before* $j$ (those positions hold $c$). Appending $c$ would then give a longer common subsequence, a contradiction. So $z = c$. Re-pair $z$ with $x_i$ and $y_j$. Every earlier character of $Z$ sits further left, so this is still valid. Removing $z$ leaves a common subsequence of $X_{i-1}$ and $Y_{j-1}$ of length $|Z|-1 \le L(i-1,j-1)$.

**Why the mismatch case holds.** Suppose $x_i \ne y_j$ and $Z$ is any common subsequence. If $Z$ used $x_i$, it would pair it with some $y_q = x_i$. Since $y_j \ne x_i$, we have $q < j$, so $y_j$ goes unused. So either $x_i$ is unused (and $Z$ is common to $X_{i-1}, Y_j$) or $y_j$ is unused (and $Z$ is common to $X_i, Y_{j-1}$). That gives $\le \max$. The reverse $\ge$ holds because a common subsequence of shorter prefixes is also one of the longer prefixes.

#### Step 4: Fill the table, row by row

Each cell needs only the cell above, the cell to the left, and the cell diagonally up-left, so row by row is a valid order. For $X$ = ABCB (rows) and $Y$ = BCAB (columns):

|  | ε | B | C | A | B |
| --- | --- | --- | --- | --- | --- |
| **ε** | 0 | 0 | 0 | 0 | 0 |
| **A** | 0 | 0 | 0 | 1 | 1 |
| **B** | 0 | 1 | 1 | 1 | 2 |
| **C** | 0 | 1 | 2 | 2 | 2 |
| **B** | 0 | 1 | 2 | 2 | 3 |

Sample cells:

- Cell (A, A): the characters match, so diagonal $0 + 1 = 1$.
- Cell (B, B) in row 2: they match, so diagonal $L(1,3) + 1 = 2$.
- Cell (C, A): they differ, so $\max(L(2,3), L(3,2)) = \max(1, 2) = 2$.

The length is $L(4,4) = 3$. The table has $(m+1)(n+1)$ cells and $O(1)$ work each, so the cost is $\Theta(mn)$.

#### Step 5: Trace back to recover the string

The number 3 is only a length. To get the subsequence, **trace stored choices**. A cell's value came from one specific case, so walk backward from $(m,n)$ and follow it:

- If $x_i = y_j$, record that character and move diagonally to $(i-1, j-1)$.
- Otherwise move to whichever neighbor holds the larger value, since that is the one that supplied $L(i,j)$.

Here that gives $(4,4)$: match B, then $(3,3)$: mismatch, left neighbor 2 beats up neighbor 1, so move to $(3,2)$. Next comes match C, then $(2,1)$: match B, then $(1,0)$ stops. Read backward we collected B, C, B, so the answer is **BCB**.

```python
def lcs(X, Y):
    m, n = len(X), len(Y)
    L = [[0] * (n + 1) for _ in range(m + 1)]     # row 0 and column 0 stay 0
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if X[i - 1] == Y[j - 1]:              # x_i is X[i-1]
                L[i][j] = L[i - 1][j - 1] + 1
            else:
                L[i][j] = max(L[i - 1][j], L[i][j - 1])
    out, i, j = [], m, n                          # trace back
    while i > 0 and j > 0:
        if X[i - 1] == Y[j - 1]:
            out.append(X[i - 1]); i -= 1; j -= 1
        elif L[i - 1][j] >= L[i][j - 1]:
            i -= 1
        else:
            j -= 1
    return L[m][n], "".join(reversed(out))
```

The quantity $i + j$ is a nonnegative integer that drops by at least 1 per loop iteration. That is a variant, so the trace terminates after at most $m+n$ steps. The total cost stays $\Theta(mn)$.

#### Step 6: Edit distance reuses the skeleton

Let $D(i,j)$ be the fewest edits turning $X_i$ into $Y_j$. Any sequence of edits can be viewed as an alignment, with one column per character of $X$ or $Y$ (a character facing a gap is a deletion or insertion). Look at the **last column**. There are exactly three kinds:

| Last column | Meaning | Cost added | Remaining problem |
| --- | --- | --- | --- |
| $x_i$ paired with $y_j$ | keep if equal, substitute if not | $0$ if $x_i = y_j$, else $1$ | $(i-1, j-1)$ |
| $x_i$ facing a gap | delete $x_i$ | $1$ | $(i-1, j)$ |
| gap facing $y_j$ | insert $y_j$ | $1$ | $(i, j-1)$ |

The remaining columns must form an optimal alignment of the shorter prefixes. Otherwise swap in a better one and the total drops, which is the cut-and-paste argument from ch09.it02. Hence:

$$
D(i,j)=\min\big(D(i-1,j-1)+[x_i\ne y_j],\ D(i-1,j)+1,\ D(i,j-1)+1\big),
$$

where $[x_i \ne y_j]$ is 1 if the characters differ and 0 otherwise. The base cases are $D(i,0) = i$ (delete everything) and $D(0,j) = j$ (insert everything).

```mermaid
flowchart LR
    A["cell (i-1, j-1)"] -->|"x_i paired with y_j"| D["cell (i, j)"]
    B["cell (i-1, j)"] -->|"x_i deleted"| D
    C["cell (i, j-1)"] -->|"y_j inserted"| D
```

The diagram shows where cell $(i,j)$ gets its value in edit distance. For LCS the same diagonal-up-left shape appears, but the diagonal is used only on a match. On a mismatch only the "up" and "left" neighbors are used.

|  | LCS | Edit distance |
| --- | --- | --- |
| State | $L(i,j)$ | $D(i,j)$ |
| Base row and column | $0$ | $j$ and $i$ |
| Combine | $+1$ on match, else $\max$ | $\min$ of three costed options |
| Answer | $L(m,n)$ | $D(m,n)$ |
| Cost | $\Theta(mn)$ | $\Theta(mn)$ |

```python
def edit_distance(X, Y):
    m, n = len(X), len(Y)
    D = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1): D[i][0] = i
    for j in range(n + 1): D[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            pair = D[i - 1][j - 1] + (0 if X[i - 1] == Y[j - 1] else 1)
            D[i][j] = min(pair, D[i - 1][j] + 1, D[i][j - 1] + 1)
    return D[m][n]
```

### Faded Example

Compute the edit distance from $X$ = CAT to $Y$ = ACT. Rows and base cases are set up, and the first row and the cell $(2,1)$ are filled in.

|  | ε | A | C | T |
| --- | --- | --- | --- | --- |
| **ε** | 0 | 1 | 2 | 3 |
| **C** | 1 | 1 | 1 | 2 |
| **A** | 2 | 1 | ? | ? |
| **T** | 3 | ? | ? | ? |

> [!question] Fill and trace
>
> 1. Fill the five `?` cells using the recurrence. Write each as a three-way $\min$.
> 2. Starting at $(3,3)$, trace back one optimal edit script. At each cell, find a neighbor whose value plus the step cost equals the cell's value.

> [!check]- Answer & Why  
> **Cells** (diag = $D(i-1,j-1)+[\ne]$, up = $D(i-1,j)+1$, left = $D(i,j-1)+1$):
>
> - $(2,2)$: A vs C differ. The options are $\min(1+1, 1+1, 1+1) = 2$.
> - $(2,3)$: A vs T differ. The options are $\min(D(1,2)+1, D(1,3)+1, D(2,2)+1) = \min(2, 3, 3) = 2$.
> - $(3,1)$: T vs A differ. The options are $\min(D(2,0)+1, D(2,1)+1, D(3,0)+1) = \min(3, 2, 4) = 2$.
> - $(3,2)$: T vs C differ. The options are $\min(D(2,1)+1, D(2,2)+1, D(3,1)+1) = \min(2, 3, 3) = 2$.
> - $(3,3)$: T equals T, so the diagonal costs 0. The options are $\min(D(2,2)+0, D(2,3)+1, D(3,2)+1) = \min(2, 3, 3) = 2$.
>
> **Trace.**
>
> - At $(3,3)$ only the diagonal fits ($2 + 0 = 2$), so keep T and go to $(2,2)$.
> - At $(2,2)$ the diagonal fits ($D(1,1) + 1 = 2$), so substitute A with C and go to $(1,1)$.
> - At $(1,1)$ the diagonal fits ($D(0,0) + 1 = 1$), so substitute C with A and reach $(0,0)$.
>
> The script is C to A, A to C, keep T, so CAT becomes ACT in **2** edits. At $(2,2)$ the up and left neighbors also fit, so other optimal scripts exist. Any neighbor that reproduces the cell's value is valid.

### Boundary Conditions & Failure Modes

- **Subsequence is not substring.** The recurrence counts *skipping* characters. If a problem demands a contiguous common block, the mismatch rule above is wrong. It lets a match "bridge" over a skipped character. That version needs a different state meaning.
- **A table value is not a solution.** $L(m,n)$ is only a length. Different optimal strings can share it, so you must trace back through the cells. In the entry-check strings below, both CBA and ABA are optimal.
- **Ties are fine.** When two neighbors both reproduce a cell's value, either choice yields a valid optimal answer, but the answers can differ.
- **Off-by-one traps.** The table is $(m+1) \times (n+1)$. Row 0 and column 0 are real states (the empty prefix). In 0-indexed code, $x_i$ is `X[i-1]`.
- **Base cases differ.** LCS base values are 0. Edit-distance base values are $j$ and $i$, since inserting or deleting everything is not free. Initializing them to 0 silently gives wrong answers.
- **Fill order.** Each cell needs its up, left, and diagonal neighbors already computed. Row by row, left to right works. Reading a neighbor before it is filled yields garbage.
- **Space versus traceback.** Keeping only two rows saves memory when you need only the number, but loses the cells that the simple traceback relies on. Cleverer methods exist and are beyond this unit.
- **When the state is too small.** If the quality of a solution depends on more than $(i,j)$, such as "no more than 2 deletions in a row", the pair $(i,j)$ is not enough information. Enlarge the state. A state is the information the remaining decisions depend on.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Let $X$ = ACBA and $Y$ = CABA.
>
> 1. Write the full $5 \times 5$ LCS table.
> 2. Give the LCS length and trace back one LCS.
> 3. Is the LCS string unique? What is the maximum number of traceback steps, and the total cost, in terms of $m$ and $n$?

> [!check]- Answer & Why
>
|  | ε | C | A | B | A |
| --- | --- | --- | --- | --- | --- |
| **ε** | 0 | 0 | 0 | 0 | 0 |
| **A** | 0 | 0 | 1 | 1 | 1 |
| **C** | 0 | 1 | 1 | 1 | 1 |
| **B** | 0 | 1 | 1 | 2 | 2 |
| **A** | 0 | 1 | 2 | 2 | 3 |
>
> The length is $L(4,4) = 3$.
>
> Trace from $(4,4)$: A matches A (record A), go to $(3,3)$. B matches B (record B), go to $(2,2)$. Now C vs A differ and the up neighbor 1 ties the left neighbor 1.
>
> - Going up reaches $(1,2)$, where A matches A, giving **ABA** (read backward).
> - Going left reaches $(2,1)$, where C matches C, giving **CBA**.
>
> So the LCS string is **not unique**, but the length is. The trace takes at most $m + n = 8$ steps because $i + j$ drops by at least 1 each step. Filling is $\Theta(mn)$, which dominates, so the total is $\Theta(mn)$.

> [!question] Novel case: shortest common supersequence  
> A *supersequence* of $X$ and $Y$ is a string that has both as subsequences. Let $S(i,j)$ be the length of the shortest common supersequence of $X_i$ and $Y_j$. Using the **last-character cases** method:
>
> 1. Give base cases and a recurrence.
> 2. Fill the table for $X$ = AB and $Y$ = BA and read off $S(2,2)$.
>
> Hint: think about what the last character of a shortest supersequence $W$ is doing.

> [!check]- Answer & Why  
> **Reasoning.** The last character of a shortest $W$ must serve as the last character of $X_i$ or of $Y_j$. If it served neither, you could delete it and still have a supersequence, so $W$ would not be shortest.
>
> - If $x_i = y_j$, one character can serve both, so $S(i,j) = S(i-1,j-1) + 1$.
> - If $x_i \ne y_j$, it serves only one of them. That one is dropped from the problem, and the character costs 1, so $S(i,j) = 1 + \min\big(S(i-1,j),\, S(i,j-1)\big)$.
>
> **Base cases.** $S(i,0) = i$ and $S(0,j) = j$, since against the empty string you must contain every character of the other.
>
> **Table** (rows A, B; columns B, A):
>
|  | ε | B | A |
| --- | --- | --- | --- |
| **ε** | 0 | 1 | 2 |
| **A** | 1 | 2 | 2 |
| **B** | 2 | 2 | 3 |
>
> $S(2,2) = 3$, for example ABA. As a consistency check, $S(i,j) = i + j - L(i,j)$ holds in all cells here: $2 + 2 - 1 = 3$. It also holds for the ACBA and CABA strings above: $4 + 4 - 3 = 5$, achieved by ACABA. Induction on $(i,j)$ proves the identity in general by substituting the two LCS cases.

### Retention Anchors

**Decision triggers**

- Two sequences are being compared or aligned, and shrinking either one leaves the same problem. Reach for a table indexed by two prefix lengths.
- To get the recurrence, ask "what are the last characters doing?" and list every possibility. Do not guess a rule.
- If the problem asks for the *solution* and not just its value, plan the traceback from the start.

**Invariants and facts**

- $T[i][j]$ always describes the prefixes $X_i$ and $Y_j$, never "a position in the full strings".
- The states number $(m+1)(n+1)$, with $O(1)$ work each, so filling costs $\Theta(mn)$. The trace takes at most $m + n$ steps because $i + j$ strictly decreases.
- LCS and edit distance share a skeleton: the same three neighbors, with different base values and a different combine rule.

**Error traps**

- Treating a subsequence as contiguous.
- Reading the answer off the table without tracing back.
- Zero-initializing the edit-distance borders.
- Shifting the 0-indexed `X[i-1]` the wrong way.
- Using the diagonal in LCS on a mismatch.

**Blank-page checklist.** (1) Define the state $(i,j)$ in words. (2) Write base cases for the empty prefixes. (3) Enumerate last-character cases and the cost of each. (4) Confirm the fill order respects dependencies. (5) State where the answer lives. (6) Add the traceback.

**Next.** ch09.it06 will ask the same state question for knapsack, a different kind of choice.
