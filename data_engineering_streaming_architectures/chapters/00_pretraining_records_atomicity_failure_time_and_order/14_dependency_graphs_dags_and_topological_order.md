## Dependency Graphs: DAGs and Topological Order

### Advance Organizer

A data pipeline is a set of **tasks**, meaning named pieces of work such as "copy the orders table" or "build the report". Some tasks need the results of others. This unit answers three questions:

1. In what orders may the tasks run?
2. Which tasks may run at the same time (**in parallel**)?
3. Is there any possible order at all?

So far you have looked at what can go wrong *inside* and *between* operations. Now you describe which operation must wait for which.

**Refresher:** an accumulator loop starts with an empty container and adds to it on each pass. The code later in this unit uses one to remember which tasks are done.

---

> [!question] Entry Prediction  
> A nightly pipeline has five tasks:
>
> - **A**: copy the orders table
> - **B**: copy the customers table
> - **C**: join orders to customers (needs A and B)
> - **D**: total the sales per day (needs A)
> - **E**: publish the report (needs C and D)
>
> Write down two answers before reading on. (1) If tasks run one at a time, how many different orders work? (2) A has finished but B has not. May C start?
>
> > [!check]- Answer & Why  
> > (1) **Five** orders work. The needs listed above restrict the order but do not fix it.
> >
> > (2) **No.** C reads both tables. Finishing one of them does not supply the other.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete picture

Draw each task as a box. Draw an arrow from X to Y when **Y must wait for X to finish successfully**.

```mermaid
flowchart LR
  A["A: copy orders"] --> C["C: join"]
  B["B: copy customers"] --> C
  A --> D["D: daily totals"]
  C --> E["E: publish report"]
  D --> E
```

The words for what you just drew:

| Term | Plain meaning | In the picture |
| --- | --- | --- |
| **Graph** | Items plus connections between them (not a chart of numbers). The items are also called *nodes*. | Boxes and arrows |
| **Dependency edge** | One arrow, X → Y: "Y waits for X" | A → C |
| **Parent / child** | In X → Y, X is the parent and Y is the child | C has parents A and B |
| **Cycle** | A path that follows the arrows and returns to where it started | None yet |
| **DAG** (directed acyclic graph) | A graph whose edges have a direction ("directed") and that has no cycle ("acyclic") | This picture |

#### Step 2: Worked example, listing every valid order

**The method:** a task is **ready** when *all* its parents are done. Pick one ready task, mark it done, and look again. Where more than one task is ready, follow each choice separately.

| Done so far | Ready now | Why |
| --- | --- | --- |
| nothing | A, B | They have no parents |
| A | B, D | D's only parent is done. C still waits for B |
| A, B | C, D | C now has both parents |
| A, D | B | E still waits for C |
| B | A | C still waits for A |
| B, A | C, D | Same set of done tasks as "A, B" |

Following every branch to the end gives:

| # | Order | First choice where it differs |
| --- | --- | --- |
| 1 | A B C D E | (reference) |
| 2 | A B D C E | D before C |
| 3 | A D B C E | D before B |
| 4 | B A C D E | B before A |
| 5 | B A D C E | B before A, then D before C |

Each of these is a **topological order**: a list of all the tasks in which every parent appears before its child.

#### Step 3: Worked example, marking what can run in parallel

Now suppose there are enough workers (processes or machines that run tasks) to start every ready task at once.

| Round | Start together | What unlocked them |
| --- | --- | --- |
| 1 | A, B | Nothing to wait for |
| 2 | C, D | A and B are done |
| 3 | E | C and D are done |

The rounds are one convenient schedule, not an extra rule. The actual rule is:

> Two tasks **may overlap** if neither one can be reached from the other by following arrows.

B and D sit in different rounds, but no path connects them. If A is quick and B is slow, D can run while B is still going.

#### Step 4: The abstract rule

$$
\text{for every edge } X \to Y:\quad X \text{ comes before } Y
$$

In a running pipeline this is stricter than position in a list: **X must have finished successfully before Y starts**.

---

### First-Principles Mechanism & Misconceptions

#### Why a cycle makes every order impossible

Suppose someone adds the edge C → A, perhaps because "we should only copy orders that show up in the join".

```mermaid
flowchart LR
  A["A: copy orders"] --> C["C: join"]
  C -->|new edge| A
  B["B: copy customers"] --> C
  A --> D["D: daily totals"]
  C --> E["E: publish report"]
  D --> E
```

A waits for C, and C waits for A. Whichever you list first, its parent is missing from the list before it. So **no** topological order exists.

**Worked trace of detection by hand:**

1. B is ready. Run it.
2. Now nothing is ready, yet A, C, D and E remain. **Stuck with tasks left over means there is a cycle.**
3. To find it, start at any stuck task and keep stepping back to an unfinished parent: E → C → A → C.
4. C appeared twice, so the cycle is C and A.

D and E are stuck too, but they are **not in the cycle**. They are only waiting downstream of it.

**Why "stuck" always means a cycle:** if stuck, every remaining task has an unfinished parent. So you can step backwards forever. There are only finitely many tasks, so you must eventually revisit one, and that loop is a cycle. It follows that a graph has a topological order **exactly when it has no cycle**.

The fix is to change the design so the loop disappears. For example, add a separate earlier task that collects the needed customer IDs, and have the order copy wait for that.

#### Runnable experiment

A Python **set** is a collection with no repeats. `parents[task] <= done` asks, "is every parent of this task already in `done`?"

```python
from itertools import permutations
from graphlib import TopologicalSorter, CycleError

# task -> the set of tasks it must wait for (its parents)
parents = {
    "A": set(),
    "B": set(),
    "C": {"A", "B"},
    "D": {"A"},
    "E": {"C", "D"},
}

def is_valid(order):
    done = set()
    for task in order:
        if not parents[task] <= done:   # some parent is not done yet
            return False
        done.add(task)
    return True

valid = ["".join(p) for p in permutations(parents) if is_valid(p)]
print(len(valid), valid)

parents["A"] = {"C"}                    # add the edge C -> A
try:
    list(TopologicalSorter(parents).static_order())
except CycleError as err:
    print("cycle:", err.args[1])
```

`permutations` produces all $5 \times 4 \times 3 \times 2 \times 1 = 120$ arrangements, and `is_valid` keeps those that obey every edge. `graphlib` is part of Python's standard library (3.9 and later). The output is:

```plaintext
5 ['ABCDE', 'ABDCE', 'ADBCE', 'BACDE', 'BADCE']
cycle: ['A', 'C', 'A']
```

#### Misconception 1: "A DAG has exactly one valid order"

> [!question] Predict  
> You remove the edge A → D, so D now needs nothing. Does the number of valid orders go up, go down, or stay at five?
>
> > [!check]- Answer & Why  
> > **It goes up.** Every old order still obeys the remaining edges, and new ones such as D A B C E become legal.
> >
> > **Refute:** the five-task DAG already had five orders, so "exactly one" is false.
> >
> > **Repair:** edges are *constraints*. Fewer constraints allow at least as many orders. You get exactly one order only when, at every step, exactly one task is ready.

#### Misconception 2: "A task may start when any one parent finishes"

> [!question] Predict  
> A takes 2 minutes and B takes 9. C starts at minute 2. The orders are (101, customer 1, $500), (102, customer 2, $300) and (103, customer 2, $200). Only customer 1 has been copied so far. C does an inner join, then sums the amounts. What total does it report?
>
> > [!check]- Answer & Why  
> > It reports **$500** instead of $1,000. Orders 102 and 103 find no matching customer, and an inner join drops them without raising an error.
> >
> > **Refute:** C "ran successfully" and still produced a wrong total.
> >
> > **Repair:** C waits for **all** its parents, so its earliest start is minute 9, when the slower one finishes.

#### Boundary conditions: where the model stops

| Situation | What the DAG tells you |
| --- | --- |
| All edges obeyed, every task "succeeds" | Order was respected. **Nothing about whether the output is correct** |
| A real need was never drawn (B → C is missing) | The graph permits C before B. It knows only the edges you wrote |
| Two unconnected tasks update the same running total | They may overlap, so a **lost update** is possible. Fix it with an edge, or make the update safe with a tool such as compare-and-swap |
| A parent fails | Its child must not start under the rule used here |

An **orchestrator** is a program that starts tasks according to a DAG; Apache Airflow is one example. Airflow's default rule is that all parents must succeed. It also lets you configure other rules, including "start after one parent succeeds". That changes what the incoming arrows mean, so it has to be a deliberate choice.

---

### Contrasting Cases

| Case | Edges | Valid orders | May overlap | Lesson |
| --- | --- | --- | --- | --- |
| **Chain** | A→B, B→C | 1 (ABC) | Nothing | Sometimes there *is* only one order |
| **Independent** | none, three tasks | 6 | Every pair | No constraints gives the most freedom |
| **Diamond** | A→B, A→C, B→D, C→D | 2 (ABCD, ACBD) | B with C | Split, then wait for both |
| **Non-example: loop** | A→B, B→C, C→A | 0 | Nothing can even start | A graph with a cycle is not a DAG |

#### Faded example

Tasks: K, L, M, N, P. Edges: L→M, K→N, M→N, M→P.

The first half is done for you:

- **Ready at the start:** K and L, because they have no parents.
- **K first:** then L, then M, which are forced. After that N and P are both ready. This gives **KLMNP** and **KLMPN**.

> [!question] Complete the rest
>
> 1. List every order that starts with L.
> 2. Which pairs of tasks may overlap?
>
> > [!check]- Answer & Why  
> > **1.** After L, both K and M are ready.
> >
> > - L K M, then N or P: **LKMNP**, **LKMPN**
> > - L M K, then N or P: **LMKNP**, **LMKPN**
> > - L M P, then K, then N: **LMPKN**
> >
> > That is five orders, for **seven** in total.
> >
> > **2.** **K–L, K–M, K–P and N–P.** Every other pair is connected by a path. Note L–N: there is no direct arrow, but L → M → N still forces L first.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain why a graph with a cycle has no topological order.
>
> > [!check]- Answer & Why  
> > Take whichever task in the cycle would be listed first. Its parent within the cycle must appear before it. That parent is also in the cycle, which contradicts "listed first". So the list cannot be built.

> [!question] 2. Discrimination  
> Using the original A–E pipeline, which of these are topological orders? **ADBCE**, **ADCBE**, **BADCE**, **ABCED**
>
> > [!check]- Answer & Why
> >
> > - **ADBCE: valid.** D needs only A.
> > - **ADCBE: invalid.** C appears before its parent B.
> > - **BADCE: valid.** Every parent precedes its child.
> > - **ABCED: invalid.** E appears before its parent D.
> >
> > The test is to check each edge, not to see whether the list resembles a familiar order.

> [!question] 3. Novel transfer  
> A warehouse job has these tasks:
>
| Task | Work | Waits for | Minutes |
| --- | --- | --- | --- |
| R | copy products | nothing | 10 |
| S | copy sales | nothing | 4 |
| T | clean products | R | 5 |
| U | clean sales | S | 20 |
| V | join the cleaned tables | T, U | 1 |
>
> (a) List all valid orders.  
> (b) With enough workers, when does V start and finish?  
> (c) How long does it take with one worker?  
> (d) Someone adds V → R. Which tasks can still run, and what is the cycle?
>
> > [!check]- Answer & Why  
> > **(a)** Six: RSTUV, RSUTV, RTSUV, SRTUV, SRUTV, SURTV. The two chains R→T and S→U can be interleaved in any way, and V is last.
> >
> > **(b)** T finishes at $10 + 5 = 15$. U finishes at $4 + 20 = 24$. V waits for both, so it starts at minute **24** and finishes at **25**.
> >
> > **(c)** $10 + 4 + 5 + 20 + 1 = 40$ minutes. One worker cannot overlap anything.
> >
> > **(d)** Only **S** and then **U** can run. The cycle is **R → T → V → R**.

> [!question] 4. Spiral link: joins and correctness  
> In the A–E pipeline, the customers table lists customer 2 twice. All tasks run in a valid order. Using the three orders from Misconception 2, what total does C report, and can any change to the edges fix it?
>
> > [!check]- Answer & Why  
> > Orders 102 and 103 each match two rows (**join fan-out**), so the total is $500 + 2 \times 300 + 2 \times 200 = 1500$ dollars instead of 1000.
> >
> > **No change to the edges fixes this.** The fault is in the data and the join. You need something like a unique key on customer ID, or a task that checks for duplicates and *fails* so that its children do not start. The DAG can order that check, but the check itself has to detect the error.

---

### Retention Anchors

**Primitives**

- **Dependency edge** X → Y: Y waits for X to succeed.
- **Cycle:** following the arrows brings you back to where you started.
- **DAG:** directed edges and no cycle.
- **Topological order:** every parent comes before its child.

**Causal links**

- All parents done → task is ready.
- No path between two tasks → they may overlap.
- Tasks left but none ready → there is a cycle.
- Fewer edges → more freedom, and more risk if a real need was left out.

**Refuted**

- ~~One DAG, one order.~~ There may be many.
- ~~Any parent is enough.~~ By default, every parent is required.
- ~~Valid order means correct output.~~ A DAG expresses ordering only.
