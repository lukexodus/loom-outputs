## Sets, functions, and sequences

### Advance Organizer

**Where you are.** This is foundation unit 3 of Algorithms. Later you will need to say exactly *which inputs* an algorithm accepts, *what output* each input gets, and *what value* appears at each step.

**What you bring.** From ch00.it01: "for every" makes a claim about all cases, "there exists" claims at least one, and "if P then Q" does not automatically give its converse, "if Q then P".

**Problem solved.** Phrases like "the numbers", "the rule" and "the previous one" are vague. **Sets**, **functions** and **sequences** make them exact.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. Ana writes the collection $\{2, 5, 2\}$. Ben writes $\{5, 2\}$. The curly braces mean "a set". Are these the same set?
> 2. A ticket costs 50 if your age is under 13, and 80 otherwise. No single arithmetic formula is given. Is this still a function?

> [!check]- Answer & Why
>
> 1. **Yes.** A set only records *what is in it*. Both contain 2 and 5 and nothing else.
> 2. **Yes.** Every allowed age gets exactly one price. That is what makes it a function, however the rule is written.

### Concrete-to-Abstract Model

#### A grounded case: the coin jar

A jar holds 2 coins on day 0. Each following day you add 3 coins.

| Day | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Coins at end of day | 2 | 5 | 8 | 11 |

This table contains all three ideas: a collection of days, a rule from day to coin count, and an ordered list of counts.

#### Idea 1: Set and membership

A **set** is a collection where the only question is: *is this thing in it or not?* A thing in the set is called an **element** or **member**.

For $D = \{0, 1, 2, 3\}$:

- $2 \in D$ reads "2 is a member of $D$".
- $7 \notin D$ reads "7 is not a member of $D$".

The set with no members is the **empty set**, written $\emptyset$.

Two sets $A$ and $B$ are **equal** when, for every $x$:

- if $x \in A$ then $x \in B$, **and**
- if $x \in B$ then $x \in A$ (the converse).

You need both directions. Every member of $\{2\}$ is in $\{2, 5\}$, but not the other way round, so they differ.

#### Idea 2: Function

A **function** has two parts:

1. A **domain**: the set of allowed inputs.
2. A **rule** that gives every input in the domain **exactly one** output.

We write $f(x)$ for "the output of function $f$ on input $x$". For the jar, call the function $a$. Its domain so far is $\{0,1,2,3\}$, its rule is "the number of coins at the end of that day", and $a(2) = 8$.

"Exactly one" can fail in two ways: some input gets **no** output, or some input gets **two or more different** outputs. Two different inputs sharing one output is allowed.

#### Idea 3: Sequence

Suppose the jar routine continues forever. The domain becomes $\{0, 1, 2, 3, \dots\}$, where "$\dots$" means "keep counting". A **sequence** is a function with this domain.

Sequences have their own notation: we write $a_n$ instead of $a(n)$.

- $n$ is the **index**: *which position* you are asking about. It is written small and low, as a **subscript**.
- $a_n$ is the **term**: *the value found* at that position.

So $a_2 = 8$ says "at index 2, the term is 8".

The jar's rule can be written by looking back one position:

$$
a_0 = 2, \qquad a_n = a_{n-1} + 3 \quad \text{for } n \ge 1
$$

It can also be written directly from the index:

$$
a_n = 3 \times n + 2
$$

Both give 2, 5, 8, 11 for the indices in the table. Checking four terms does not *prove* they agree for every $n$; proof needs a separate argument.

#### Structural diagram

```mermaid
flowchart LR
    subgraph D["Domain: index n"]
        i0["0"]
        i1["1"]
        i2["2"]
        i3["3"]
    end
    subgraph T["Outputs: term a_n"]
        t0["a_0 = 2 (starting value)"]
        t1["a_1 = a_0 + 3 = 5"]
        t2["a_2 = a_1 + 3 = 8"]
        t3["a_3 = a_2 + 3 = 11"]
    end
    i0 --> t0
    i1 --> t1
    i2 --> t2
    i3 --> t3
```

**Invariant** (the fact that stays true throughout): *each index in the domain has exactly one term.* The index says where to look; the term says what is there.

#### Reading $a_{n-1}$ without confusion

Take $n = 3$ in the jar.

| Written | Read it as | Order of work | Value |
| --- | --- | --- | --- |
| $a_n$ | term at index $n$ | find $a_3$ | 11 |
| $a_{n-1}$ | term **one position earlier** | first $3 - 1 = 2$, then find $a_2$ | 8 |
| $a_n - 1$ | the term, **then minus 1** | find $a_3$, then subtract 1 | 10 |

The "$-1$" **inside** the subscript moves your position. The "$-1$" **outside** changes the value.

This also explains the condition $n \ge 1$. At $n = 0$, the rule would ask for $a_{-1}$, and $-1$ is not in the domain. That is why $a_0$ is given separately.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Specification.** The domain is $\{0,1,2,\dots\}$. Start with $d_0 = 10$. For $n \ge 1$:

- if $d_{n-1} > 12$, then $d_n = d_{n-1} - 7$;
- otherwise, $d_n = d_{n-1} + 4$.

**Task.** List $d_0$ to $d_3$, then compare $d_{n-1}$ with $d_n - 1$ at $n = 3$.

| Step | Work | Why |
| --- | --- | --- |
| 1 | $d_0 = 10$ | It is given. There is no earlier term to use. |
| 2 | $10 > 12$ is false, so $d_1 = 10 + 4 = 14$ | For $n = 1$, the earlier term is $d_0$. Test it to choose the case. |
| 3 | $14 > 12$ is true, so $d_2 = 14 - 7 = 7$ | Test the *new* previous term. The case can change. |
| 4 | $7 > 12$ is false, so $d_3 = 7 + 4 = 11$ | Same procedure, one position later. |
| 5 | $d_{3-1} = d_2 = 7$ | Work out the index first, then look up the term. |
| 6 | $d_3 - 1 = 11 - 1 = 10$ | Look up the term first, then subtract. |

#### Faded example

> [!question] Your turn  
> The domain is $\{0,1,2,\dots\}$ and $e_0 = 20$. For $n \ge 1$: if $e_{n-1} > 15$, then $e_n = e_{n-1} - 6$; otherwise $e_n = e_{n-1} + 5$.
>
> The first step is done: $20 > 15$, so $e_1 = 14$.
>
> 1. Find $e_2$ and $e_3$, naming the case used each time.
> 2. At $n = 3$, find $e_{n-1}$ and $e_n - 1$.
> 3. Write the **set** of values appearing among $e_0$ to $e_3$.

> [!check]- Answer & Why
>
> 1. $14 > 15$ is false, so $e_2 = 14 + 5 = 19$. Next, $19 > 15$ is true, so $e_3 = 19 - 6 = 13$. Each test uses the term just before.
> 2. $e_{n-1} = e_2 = 19$ (move the position). $e_n - 1 = 13 - 1 = 12$ (change the value).
> 3. $\{13, 14, 19, 20\}$. Any listing order is correct because a set records membership only.

#### Repair 1: "A function must be a single formula"

**This is false.** The definition asks for a domain and exactly one output per input. It never asks for a formula. A rule may be a table, a sentence, or a program with cases.

Here the domain is the whole-number ages from 0 to 120:

```python
def price(age):
    if age < 13:
        return 50
    else:
        return 80
```

There are two cases but only **one** function, because each age follows exactly one branch.

Two cautions:

- A formula alone is an incomplete description. State the domain too. The code would accept $-5$, but $-5$ is not in our stated domain.
- A programming "function" is not always a mathematical one. If its result also depends on a variable that changes elsewhere, the same argument can give different results. Then the argument alone does not determine the output.

#### Repair 2: "A set remembers order and duplicates"

**This is false.** Test $\{2,5,2\}$ against $\{5,2\}$. Every member of the first (2, 5) is in the second, and every member of the second (5, 2) is in the first. Both directions hold, so the sets are equal.

To show two sets are **not** equal, negate the "for every" claim: find **there exists** one thing that is in one set but not the other. A different writing order never supplies such a thing.

| Question | Set | Sequence |
| --- | --- | --- |
| Does order matter? | No | Yes, each term has an index |
| Can a value be repeated meaningfully? | No | Yes, at different indices |
| What identifies it? | Its members | The term at every index |

A few listed terms do not identify a sequence. "2, 5, 8, …" could continue in many ways until you state the rule.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why are $\{1,1,4\}$ and $\{4,1\}$ the same set, while a sequence beginning $1,1,4$ differs from one beginning $4,1$?

> [!check]- Answer & Why  
> Set equality asks only which things are members, and both sets have exactly 1 and 4. Sequence equality compares terms **index by index**. At index 0 one sequence has 1 and the other has 4. One index with different terms is enough to make the sequences different.

> [!question] 2. Transfer: a signal light  
> The domain is $\{0,1,2,\dots\}$ and $s_0 = \text{red}$. For $n \ge 1$: if $s_{n-1}$ is red, $s_n$ is green; if $s_{n-1}$ is green, $s_n$ is yellow; otherwise $s_n$ is red. The only colors used are these three.
>
> 1. Find $s_4$.
> 2. What is the set of all values of this sequence? Does its size match the number of terms?
> 3. Someone proposes a new rule: "input a color, output the index where it appears." Is this a function? Justify your answer.

> [!check]- Answer & Why
>
> 1. The terms are red, green, yellow, red, green, so $s_4$ is green. Each term is decided by the one before it.
> 2. $\{\text{red}, \text{green}, \text{yellow}\}$. There are three members but endlessly many terms, because the set ignores repeats. This also shows that terms need not be numbers.
> 3. **No.** Red appears at index 0 and at index 3, so one input would get two different outputs. Changing the rule to "the **first** index where the color appears" does give a function on the set of three colors: red → 0, green → 1, yellow → 2.

### Retention Anchors

**Core primitives**

- **Set:** defined by membership ($\in$, $\notin$).
- **Function:** domain plus a rule giving exactly one output per input.
- **Sequence:** a function on $0, 1, 2, \dots$
- **$a_n$:** the term (value) at index (position) $n$.

**Causal edges**

- Membership is all a set records → order and repeated writing do not matter.
- Each index has its own term → order and repeated values matter in a sequence.
- A rule uses $a_{n-1}$ → work out the index, look up the earlier term, then continue.
- There is no index before 0 → a rule that looks back one step needs $a_0$ given separately.

**Boundary conditions**

- $a_{n-1}$ is not the same instruction as $a_n - 1$.
- Different inputs may share an output; one input may not have two different outputs.
- Listing a few terms does not state the rule.
- Matching a few terms does not prove two rules agree everywhere.
