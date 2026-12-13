## Problems, instances, and levels of abstraction

### Advance Organizer

**Where this fits.** Chapter 1 is about reasoning carefully about algorithms. Before we can ask whether an algorithm is correct, or later how much work it does, we must be able to say exactly *what it is supposed to do*. This unit builds that foundation: a precise target, and a clear vocabulary for the different ways of describing a solution to it.

**Prerequisites, and why we need them first:**

- *Writing code I (ch00.it02):* a function takes inputs, uses conditionals and changing state, and returns a value. We need this because we will look at a small program and ask what part of it is "the idea" versus "the typing."
- *Sets, functions, and sequences (ch00.it03):* "$x$ is an element of $S$" is a yes/no test, and a sequence is a rule giving a value for positions $0, 1, 2, \dots$. We need this because the targets we write will use "is an element of" and "for every position."

**Three ideas introduced here:**

1. A **problem** is an input-output *specification*, made of a precondition and a postcondition.
2. An **instance** is one particular input to a problem.
3. There are three **levels of abstraction** for describing a solution: specification, algorithm, program.

**What problem this solves.** Without a precise target, "is this right?" has no answer. Two people can both be faithful to the sentence "find the largest number" and still disagree on a given list.

> [!question] Entry Prediction  
> Imagine handing the task **"Find the largest number in a list"** to a programmer who has never met you and cannot ask you questions. List every question about the task whose answer they would need, for their solution to be *certainly* what you wanted. Commit to a list before opening the answer.

> [!check]- Answer & Why  
> Questions you could have found:
>
> - **What if the list is empty?** "The largest of nothing" has no obvious answer.
> - **What exactly do I return?** The number itself, or its position in the list?
> - **What if the largest value appears twice?** For example, in a list of two 4s.
> - **What kind of numbers?** Whole numbers only, or decimals too?
> - **May I change the list?** For example, by rearranging it.
>
> Each one marks a place where the sentence is *silent*. Two programmers can fill the silence differently, both claim to have followed the sentence, and produce programs that disagree. The point of this unit is to remove the silences deliberately instead of by accident.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete

You are handed a sheet of paper with three numbers: **3, 9, 2**. You are asked which is largest. A natural way to do it by hand:

1. Put a sticky note on the first number and write "best so far: 3."
2. Look at the next number, 9. It is bigger than the note says, so cross out the note and write "best so far: 9."
3. Look at the next number, 2. It is not bigger, so leave the note alone.
4. You have looked at everything. Announce "9."

You wrote no program, and you used no programming language. You still followed a definite procedure. Notice also that someone could hand you a *different* sheet (just **5**, or **4, 4**) and the same question. The question stays the same, and only the particular sheet changes.

#### Stage 2: Representational

We record the by-hand procedure as a table. Each row is one look at one number, and the "best so far" column is the *state* that changes. This is the same idea as a loop updating an accumulator.

| Number looked at | Best so far before | Is it bigger? | Best so far after |
| --- | --- | --- | --- |
| (start: take the first number) | none | none | 3 |
| 3 | 3 | no | 3 |
| 9 | 3 | yes | 9 |
| 2 | 9 | no | 9 |

Final announcement: **9**. We can check this against what we wanted: 9 appears on the sheet, and 3, 9, and 2 are all at most 9.

The picture below shows how the pieces relate. Many instances and many algorithms all point at *one* specification, and many programs can express one algorithm.

```mermaid
flowchart BT
  SPEC["SPECIFICATION of MAX<br/>precondition: at least one element<br/>postcondition: r is in A and no element exceeds r"]
  I1["Instance: [3, 9, 2]"]
  I2["Instance: [5]"]
  I3["Instance: [4, 4]"]
  ALG1["Algorithm 1: scan, keep a best-so-far"]
  ALG2["Algorithm 2: sort, then take the last"]
  PROG1["Program: Python text of Algorithm 1"]
  PROG2["Program: Algorithm 1 in another language"]
  I1 -->|"is a legal input of"| SPEC
  I2 -->|"is a legal input of"| SPEC
  I3 -->|"is a legal input of"| SPEC
  ALG1 -->|"solves"| SPEC
  ALG2 -->|"solves"| SPEC
  PROG1 -->|"expresses"| ALG1
  PROG2 -->|"expresses"| ALG1
```

#### Stage 3: Abstract

Now we name what we have seen. These are definitions for this course.

| Term | Meaning | Test question |
| --- | --- | --- |
| **Specification (problem)** | A precise statement of which inputs are allowed (the **precondition**) and what a correct output must satisfy (the **postcondition**). It says *what*, never *how*. | Can I judge any proposed output right or wrong from this statement alone? |
| **Instance** | One particular input that satisfies the precondition. | Is it a single concrete input, such as `[3, 9, 2]`? |
| **Algorithm** | A finite, unambiguous, step-by-step procedure, independent of any programming language. It **solves** a problem if, for *every* instance, it stops and its output satisfies the postcondition. | Could I carry it out with pencil and paper, and describe it in any language? |
| **Program** | The exact text of an algorithm in one particular programming language, which a machine can run. | Would changing the language change the text? |

A **level of abstraction** is a choice of which details to ignore. The specification ignores all procedure. The algorithm ignores language details. The program ignores nothing the machine needs.

A specification is a promise in the form of an implication. Write $\mathrm{Pre}(A)$ for "input $A$ satisfies the precondition" and $\mathrm{Post}(A, r)$ for "output $r$ is acceptable for $A$." The promise is:

$$
\text{for every input } A:\quad \mathrm{Pre}(A) \Rightarrow \mathrm{Post}(A, r), \text{ where } r \text{ is the output on } A.
$$

#### Worked Example: from vague task to specification

Task: *"Find the largest number in a list."* Each step below states the decision and its reason.

1. **Name the input.** Call it $A$, a sequence of integers, with entries $A[0], A[1], \dots$ in order. *Why:* the specification must refer to the input by a name. We choose integers to stay concrete (a default, not something the task forced).
2. **Decide the output.** One number $r$, not a position. *Why:* the task says "the largest number," so it asks for the value.
3. **Write the precondition:** $A$ has at least one element. *Why:* the postcondition below demands that $r$ be an element of $A$, and an empty sequence has none, so no output could ever be correct. We *exclude* the empty list instead of inventing a special output for it. That is a design choice, made for simplicity.
4. **Write the postcondition**, in two clauses:
   - (a) $r$ is an element of $A$, that is, $r = A[i]$ for some valid position $i$.
   - (b) no element exceeds $r$, that is, $A[j] \le r$ for every valid position $j$.
5. **Test on instances.** For `[3, 9, 2]`, $r = 9$ passes both clauses. For `[5]`, $r = 5$. For `[4, 4]`, $r = 4$. Ties cause no ambiguity, because the *value* is the same either way.
6. **Audit for "how."** Does anything mention scanning, sorting, order of work, or variables? No. So this is a specification.

#### Faded Example 1 (you complete the last two parts)

Problem **Membership**: given a sequence $A$ of integers and an integer $x$, report whether $x$ appears in $A$. Input and output are done: the input is $A$ and $x$, and the output is a true/false value $b$.

> [!question] Faded step: write the precondition and the postcondition  
> (a) Should the empty list be a legal input here? (b) Write the postcondition, using "if and only if," which means the implication *and* its converse both hold.

> [!check]- Answer & Why  
> **(a)** Yes, the empty list is legal. No restriction on $A$ is needed, so the precondition is just "$A$ is a sequence of integers and $x$ is an integer." *Why:* unlike the maximum problem, an answer *exists* for an empty list: $x$ certainly does not appear in it, so $b$ = false. A precondition should exclude an input only when no correct output could exist for it.
>
> **(b)** $b$ is true if and only if there is a valid position $i$ with $A[i] = x$. *Why "if and only if":* "if there is such an $i$, then $b$ is true" alone would let an algorithm answer true every time. The converse, "if $b$ is true, then such an $i$ exists," blocks that.

#### Faded Example 2 (more of it is yours)

Problem **Where-is-the-max**: given a nonempty sequence $A$ of integers, return a *position* of a largest element.

> [!question] Faded step: write the postcondition, then predict what happens on `[4, 4]`  
> How many different outputs are acceptable for the instance `[4, 4]`? What does that tell you about whether a specification must name a single output?

> [!check]- Answer & Why  
> **Postcondition:** the output $i$ is a valid position of $A$, and $A[j] \le A[i]$ for every valid position $j$.
>
> For `[4, 4]`, both $i = 0$ and $i = 1$ satisfy it, so **two** outputs are acceptable.
>
> *Why this matters:* a specification does not have to name a single output. It describes a *set of acceptable outputs* for each instance. Sometimes that set has one member (maximum *value*) and sometimes several (maximum *position*). An algorithm must then *commit*: "return the first such position" and "return the last" are two different algorithms for the same specification. The specification leaves that choice open, and the algorithm makes it.

### First-Principles Mechanism & Misconceptions

#### Why the postcondition needs both clauses

Each clause rules out something different. Remove one and see what is allowed:

| Postcondition kept | Does it pin down the answer for `[3, 9, 2]`? | Bad output it permits |
| --- | --- | --- |
| only (a): $r$ is an element of $A$ | No | $r = 3$ or $r = 2$, which are elements but not largest |
| only (b): no element exceeds $r$ | No | $r = 1000$, which beats everything but is not on the sheet |
| (a) **and** (b) | Yes | none |

Together the clauses force a unique value. Suppose $r$ and $r'$ both satisfy (a) and (b). Because $r'$ is an element and $r$ is at least every element, $r' \le r$. By the same reasoning with the roles swapped, $r \le r'$. So $r = r'$. A single correct value exists for every legal instance, which is why "the maximum" is a well-defined thing to ask for.

#### Reading the specification as an implication

The promise "$\mathrm{Pre} \Rightarrow \mathrm{Post}$" has two consequences you should be able to state without looking.

- **Converse trap.** It does *not* say "if the input breaks the precondition, the output is wrong." It says nothing at all about illegal inputs. `find_max([])` may crash, return nonsense, or return anything, and the specification is not violated.
- **Contrapositive use.** "$\neg\mathrm{Post} \Rightarrow \neg\mathrm{Pre}$" is logically the same promise. If a *correct* algorithm produced a bad output, the input must have been illegal. That tells you where to start looking when debugging: check the input first.

#### Misconception 1: "An algorithm is the same thing as a program"

> [!question] Predict  
> Here is the scan idea as Python:
>
> 
>
```python
def find_max(A):
    best = A[0]
    for x in A:
        if x > best:
            best = x
    return best
```
>
> Someone rewrites it with a `while` loop and an index variable `i`, in a different language, with `current` instead of `best`. Is it the *same algorithm* or a *different* one? What exactly would you compare to decide?

> [!check]- Answer & Why  
> It is the **same algorithm** in a **different program**. You would compare the *procedure*: "start with the first element as best so far, look at each element, and replace best so far whenever you see a bigger one."
>
> **Refute.** The Python text contains details that are not part of the idea: the word `def`, the name `best`, the colon and indentation rules, the choice of `for` over `while`, and the zero-based `A[0]`. Change any of these and the *text* changes, but the *procedure* does not. Meanwhile, the sticky-note procedure from Stage 1 is an algorithm that was never written in any language at all.
>
> **Repair.** The algorithm is the language-independent procedure. A program is one written expression of it, in one language. Many programs can express one algorithm, which is why the diagram shows two arrows into Algorithm 1. Asking "is this the same program?" is a question about text. Asking "is this the same algorithm?" is a question about procedure.

#### Misconception 2: "A specification tells you how to compute the answer"

> [!question] Predict  
> Someone offers this as a specification of MAX: *"Sort the list in increasing order, then return the last element."* Is it a specification? Apply two tests: (1) does it mention steps or an order of work? (2) would a different correct method *contradict* it?

> [!check]- Answer & Why  
> **It is an algorithm, not a specification.**
>
> **Refute.** Test 1: it names steps ("sort," then "return the last"). Test 2: the scan algorithm is perfectly correct, yet it never sorts anything, so by this statement it would count as *wrong*. A real specification must be satisfied by **every** correct method. The statement above rules out correct methods, so it is describing one method, not the problem.
>
> **Repair.** A specification constrains the *relationship* between input and output ("$r$ is in $A$ and no element exceeds $r$") and is silent on procedure. That silence is deliberate. It leaves us free to choose among algorithms, and later to compare them, while the target stays fixed.

### Contrasting Cases

Each statement below is about finding the maximum. Classify it by asking the test questions from the definitions table.

| # | Statement | Level | Why |
| --- | --- | --- | --- |
| 1 | "$r$ is an element of $A$, and no element of $A$ exceeds $r$." | Specification | Judges any proposed output; mentions no steps. |
| 2 | "Keep a best-so-far; look at each element once; replace best-so-far when you see a bigger one." | Algorithm | A procedure with no language attached. |
| 3 | "Compare the first two elements, discard the smaller, repeat until one is left, report it." | Algorithm (a *different* one) | It also solves the specification, which shows many algorithms can share one specification. |
| 4 | `best = A[0]` then `for x in A: ...` | Program | Exact text in one language. |
| 5 | "Sort $A$, then return the last element." | Algorithm, **not** a specification | Names a method. |
| 6 | "Return a good element of $A$." | **Not yet a specification** | "Good" cannot be checked: you cannot judge a proposed output from this alone. |

Two comparisons to draw from this table. First, rows 2 and 3 differ at the *algorithm* level while sharing the specification in row 1. Second, rows 5 and 6 look like specifications but fail the tests, in opposite ways: one says too much (a method), the other says too little (no checkable condition).

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Write the specification of MAX (input, precondition, postcondition). Then explain, for each of the two postcondition clauses, what bad output would sneak through if that clause were deleted.

> [!check]- Answer & Why  
> **Input:** a sequence $A$ of integers. **Precondition:** $A$ has at least one element. **Postcondition:** (a) $r$ is an element of $A$, and (b) $A[j] \le r$ for every valid position $j$.
>
> Without (a), a number larger than everything but absent from the list (such as 1000 for `[3, 9, 2]`) is accepted. Without (b), a non-largest element (such as 3) is accepted. *Why both:* (a) ties the answer to the actual data, and (b) forces it to be the top. Only the pair identifies a unique value.

> [!question] 2. Discrimination  
> Label each as specification, algorithm, or program, and say which test decided it.  
> (i) "Output $B$ contains the same elements as $A$, each appearing the same number of times, and $B$ is in non-decreasing order."  
> (ii) "Repeatedly swap any two neighbours that are out of order, until no such pair remains."  
> (iii) `while i < len(A) and A[i] != x: i = i + 1`

> [!check]- Answer & Why  
> (i) **Specification** (for sorting). It judges any proposed $B$ and mentions no steps.  
> (ii) **Algorithm.** It is a procedure in plain language, with no particular programming language.  
> (iii) **Program.** It is exact text, tied to one language's syntax.
>
> *Why:* the deciding questions are "does it describe steps?" (no for i, yes for ii and iii) and "is it language-specific text?" (no for ii, yes for iii).

> [!question] 3. Novel transfer  
> A student proposes this postcondition for sorting a sequence $A$ into an output $B$: *"$B$ is in non-decreasing order."* Show it is not a correct specification by describing a "solution" that satisfies it but is clearly useless. Then repair the postcondition.

> [!check]- Answer & Why  
> **Counterexample:** a program that ignores $A$ and always returns the empty sequence satisfies the postcondition, since an empty sequence is vacuously in order. So does one that always returns `[1, 2, 3]`.
>
> **Why it fails:** the proposal says nothing connecting $B$ to $A$. It is the same flaw as dropping clause (a) in MAX: the output is not tied to the input.
>
> **Repair:** add "and $B$ contains exactly the same elements as $A$, each appearing the same number of times." One counterexample is enough to refute a "for all" claim of correctness, which is why a single bad solution suffices here.

> [!question] 4. Spiral link (sequences as functions, quantifier order)  
> View $A$ as a function from valid positions to integers. Compare two statements:  
> $S_1$: there exists $r$ such that for every position $j$, $A[j] \le r$.  
> $S_2$: for every position $j$, there exists $r$ such that $A[j] \le r$.  
> Which is a useful ingredient of a postcondition for MAX, and why is the other useless?

> [!check]- Answer & Why  
> $S_1$ is useful. It says a single number $r$ works for all positions, so $r$ is an upper bound of the whole sequence, which is clause (b).
>
> $S_2$ is useless. Here $r$ may *depend on* $j$, so choose $r = A[j]$ each time. The statement is then true for **every** sequence and tells us nothing about any particular $r$.
>
> *Why:* swapping "there exists" and "for all" changes who is allowed to depend on whom. When a "there exists" comes after a "for all," the thing it names can vary with the "for all" variable. This is the same order-matters point from your earlier work on quantifiers, now shaping what a specification actually demands.

### Retention Anchors

**Lean primitives**

- **Problem** = precondition + postcondition (a promise about which inputs are legal and what a correct output satisfies).
- **Instance** = one concrete legal input of a problem.
- **Algorithm** = language-independent procedure that solves the problem for *every* instance.
- **Program** = an algorithm written in one specific language.

**Causal edges**

- The postcondition needs *both* "ties to the input" and "extreme among the input," or wrong outputs slip through.
- The precondition excludes an input exactly when no correct output could exist for it.
- A specification is silent on method, so many algorithms can share it, and each algorithm can be written as many programs.
- "Pre $\Rightarrow$ Post" says nothing about illegal inputs (converse trap). If a correct algorithm gives bad output, suspect the input (contrapositive).

**Refuted misconceptions**

- *"An algorithm is a program."* No. Programs are language-specific text. The algorithm is the procedure that survives translation.
- *"A specification says how."* No. If a different correct method would contradict the statement, it is naming a method, not a problem.
