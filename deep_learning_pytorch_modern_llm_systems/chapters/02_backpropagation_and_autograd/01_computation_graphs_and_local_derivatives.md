## Computation Graphs and Local Derivatives

### Advance Organizer

**Where this fits.** This is Chapter 2, Backpropagation and Autograd. You already know the gradient-descent update: move each parameter a small step against its gradient. To do that, you need to know how the loss responds to each parameter.

**The problem.** A model computes its loss through many steps. Writing all of them as one formula and differentiating it by hand becomes unmanageable as the steps pile up. The first move is to break the calculation into small steps that can each be handled alone.

**Your learning arc for this unit:**

1. **Computation graph.** We need this first, because it names the small steps.
2. **Topological order.** This says which step can be run when.
3. **Local derivative.** This describes how one step responds to its own inputs. It needs numbers from steps 1 and 2.

#### Prerequisite refresher

| You need | One-sentence refresher | Tiny instance |
| --- | --- | --- |
| Derivative rules and chain rule (ch00.it09) | A derivative is a local slope, and the chain rule splits the derivative of a composed function into factors. | The derivative of $x^2$ is $2x$, so at $x=4$ the slope is $8$. |
| Partial derivatives (ch00.it10) | A partial derivative changes one input while holding the others fixed. | For $f = x \cdot y$, $\partial f/\partial x = y$. |

> [!question] Ready check  
> For $f = x \cdot y + z$ at $x=5$, $y=7$, $z=1$, what are $\partial f/\partial x$ and $\partial f/\partial z$?

> [!check]- Answer & Why  
> $\partial f/\partial x = 7$. With $y$ and $z$ held fixed, $x$ is multiplied by $7$, so each unit of change in $x$ changes $f$ by $7$.
>
> $\partial f/\partial z = 1$. The term $x \cdot y$ is fixed, and $z$ is added directly.

> [!question] Entry Prediction  
> Let $L = (a \cdot b + c)^2$ with $a=2$, $b=-3$, $c=10$. Look only at the multiplication $p = a \cdot b$. To find how fast $p$ changes when $a$ changes, what do you need?
>
> - (A) The whole formula for $L$
> - (B) Only the value of $b$
> - (C) The values of $b$ and $c$
> - (D) The final value of $L$
>
> Commit to one letter and a reason before reading on.

> [!check]- Answer & Why  
> **(B).** $p = a \cdot b$ involves only $a$ and $b$. Holding $b$ fixed, the slope of $p$ with respect to $a$ is $b = -3$. Neither $c$, the squaring, nor $L$ appears in the rule that makes $p$.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: A concrete calculation

Picture a tiny model. It multiplies a **weight** $a$ by an input $b$, then adds an offset $c$. The target is $0$, and the loss is the squared error:

$$
L = (a \cdot b + c)^2
$$

You would not compute this in one jump. You would do it in three small steps:

| Step | Operation | With numbers | Result |
| --- | --- | --- | --- |
| 1 | $p = a \cdot b$ | $2 \cdot (-3)$ | $p = -6$ |
| 2 | $s = p + c$ | $-6 + 10$ | $s = 4$ |
| 3 | $L = s^2$ | $4^2$ | $L = 16$ |

Running the steps from the inputs to the final result is called **forward evaluation**.

#### Stage 2: Draw it

Give every quantity its own box. Draw an arrow from each quantity to any step that uses it directly.

```mermaid
flowchart LR
  a["a = 2"] --> p["p = a · b = -6"]
  b["b = -3"] --> p
  p --> s["s = p + c = 4"]
  c["c = 10"] --> s
  s --> L["L = s² = 16"]
```

This drawing is a **computation graph**. It has two parts:

- A **node** is one box: either a given input or the result of one operation.
- An **edge** is one arrow, meaning "this value is used directly to make that value."

A node's **direct inputs** are the nodes with arrows pointing straight into it. The direct inputs of $s$ are $p$ and $c$. The value $a$ affects $s$, but only through $p$, so $a$ is not a direct input of $s$.

> [!question] Checkpoint 1  
> What are the direct inputs of $L$? Is $c$ one of them?

> [!check]- Answer & Why  
> The only direct input of $L$ is $s$. The value $c$ is not one, because the squaring step never reads $c$. It reads $s$, and $c$ has already been absorbed into that number.

#### Stage 3: Which step can run when?

Try to compute $s = p + c$ before computing $p$. You cannot, because $p$ has no value yet.

A **topological order** is a list of all the nodes in which every node appears **after all of its direct inputs**.

| Proposed order | Valid? | Why |
| --- | --- | --- |
| $a, b, c, p, s, L$ | Yes | Every node's inputs come earlier. |
| $a, b, p, c, s, L$ | Yes | $c$ only has to appear before $s$. |
| $a, p, b, c, s, L$ | No | $p$ appears before its input $b$. |

So a graph can have **more than one** valid order. The requirement is only that inputs come first.

> [!question] Checkpoint 2  
> Is $c, b, a, p, s, L$ a topological order? Is $a, b, c, s, p, L$?

> [!check]- Answer & Why  
> The first is valid. There are no arrows among $a$, $b$ and $c$, so they can be listed in any order.
>
> The second is invalid, because $s$ appears before its direct input $p$.

#### Stage 4: Label the edges (worked example)

A **local derivative** answers one narrow question: *if I nudge one direct input of this node, and hold its other direct inputs fixed, how fast does this node's output change?*

Each edge gets one label. To find it, cover the rest of the graph and look at a single operation.

| Edge | Node's own rule | Local derivative | Why | Number |
| --- | --- | --- | --- | --- |
| $a \to p$ | $p = a \cdot b$ | $\partial p/\partial a = b$ | $b$ is held fixed as the multiplier. | $-3$ |
| $b \to p$ | $p = a \cdot b$ | $\partial p/\partial b = a$ | $a$ is held fixed as the multiplier. | $2$ |
| $p \to s$ | $s = p + c$ | $\partial s/\partial p = 1$ | One more unit of $p$ gives one more unit of $s$. | $1$ |
| $c \to s$ | $s = p + c$ | $\partial s/\partial c = 1$ | Same reason, for $c$. | $1$ |
| $s \to L$ | $L = s^2$ | $dL/ds = 2s$ | Power rule, evaluated at $s=4$. | $8$ |

We write $d$ instead of $\partial$ for the last edge because that node has only one input.

```mermaid
flowchart LR
  a["a = 2"] -->|"∂p/∂a = -3"| p["p = -6"]
  b["b = -3"] -->|"∂p/∂b = 2"| p
  p -->|"∂s/∂p = 1"| s["s = 4"]
  c["c = 10"] -->|"∂s/∂c = 1"| s
  s -->|"dL/ds = 8"| L["L = 16"]
```

Notice that the label $8$ needed the number $s=4$. **Forward values come first, then numeric labels.**

> [!question] Checkpoint 3  
> Keep the same graph, but suppose $s$ were $-5$. What is the label on $s \to L$, and what does its sign mean?

> [!check]- Answer & Why  
> $dL/ds = 2 \cdot (-5) = -10$. The negative sign means that a small increase in $s$ makes $L$ smaller. That is because $s$ moves toward zero, so its square shrinks.

#### Stage 5: The invariant rule

Now remove the specific numbers. Suppose a node computes $v = f(u_1, \dots, u_k)$ from its direct inputs. The label on edge $u_i \to v$ is

$$
\frac{\partial v}{\partial u_i} \quad \text{evaluated at the current values of } u_1, \dots, u_k
$$

To find it, you need only **the node's operation** and **the values of its direct inputs**.

#### Run it: test each label one node at a time

This script uses a finite-difference estimate. It nudges one input of one node by a tiny amount `h` and measures that node's change.

```python
a, b, c = 2.0, -3.0, 10.0

# Forward evaluation, written in a topological order
p = a * b
s = p + c
L = s ** 2
print("forward:", p, s, L)

h = 1e-6
checks = [
    # name, label from the node's rule, finite-difference estimate
    ("dp/da", b,     ((a + h) * b - p) / h),
    ("dp/db", a,     (a * (b + h) - p) / h),
    ("ds/dp", 1.0,   (((p + h) + c) - s) / h),
    ("ds/dc", 1.0,   ((p + (c + h)) - s) / h),
    ("dL/ds", 2 * s, ((s + h) ** 2 - L) / h),
]

for name, rule, estimate in checks:
    assert abs(rule - estimate) < 1e-4   # allow a small numerical gap
    print(name, rule, round(estimate, 3))
```

Output:

```plaintext
forward: -6.0 4.0 16.0
dp/da -3.0 -3.0
dp/db 2.0 2.0
ds/dp 1.0 1.0
ds/dc 1.0 1.0
dL/ds 8.0 8.0
```

#### Faded example: your turn with support

Let $M = (x + y) \cdot z$ with $x=1$, $y=4$, $z=-2$.

> [!question] Fill in the blanks
>
> 1. Nodes: $q = x + y = $ ___ and $M = q \cdot z = $ ___
> 2. One topological order: $x, y,$ ___, ___, $M$
> 3. $\partial q/\partial x = $ ___ and $\partial q/\partial y = $ ___
> 4. $\partial M/\partial q = $ ___ and $\partial M/\partial z = $ ___

> [!check]- Answer & Why
>
> 1. $q = 5$ and $M = -10$.
> 2. $x, y, q, z, M$, or equally $x, y, z, q, M$. Both place each node after its inputs.
> 3. Both are $1$, because addition passes a unit change in either input straight to the sum.
> 4. $\partial M/\partial q = z = -2$ and $\partial M/\partial z = q = 5$. At a multiplication, the label for one input is the value of the **other** input.

---

### First-Principles Mechanism & Misconceptions

#### Why a node can work alone

A node's output is completely determined by its operation and its direct input values. Holding those inputs as the only things that can vary, nothing elsewhere in the graph enters the rule. So the slope of that rule cannot depend on what happens *after* the node.

Earlier steps matter in one way only: they determine the **numbers** that arrive as inputs.

#### Misconception 1: "Each node needs the whole formula to compute its derivative"

> [!question] Predict  
> Change the last step from $L = s^2$ to $L = s^3$. Which of the five edge labels change?

> [!check]- Answer & Why  
> **Refute:** Only the label on $s \to L$ changes, from $2s = 8$ to $3s^2 = 48$. The other four nodes have the same operations and the same input values, so their labels are untouched.
>
> **Repair:** An edge label belongs to the node at the arrow's tip. Ask "what operation is this, and what numbers went into it?" You never need to expand $(a \cdot b + c)^2$.

**A boundary on what a label says.** The label $\partial p/\partial a = -3$ describes how $p$ responds to $a$. It does **not** describe how $L$ responds to $a$.

> [!question] Check the difference  
> Raise $a$ from $2$ to $2.001$. Forward-evaluate $p$, $s$ and $L$. Does $L$ change at the rate $-3$?

> [!check]- Answer & Why  
> $p = -6.003$, $s = 3.997$ and $L \approx 15.976$. Here $p$ changed by $-0.003$, a rate of $-3$. But $L$ changed by about $-0.024$, a rate of about $-24$.
>
> The steps after $p$ also affect the result. Combining labels to answer questions about $L$ is the job of the next unit.

#### Misconception 2: "The graph contains every line of code, including branches that did not run"

A **dynamic graph** is built while the code runs. PyTorch builds its graphs this way. The plain Python below imitates the idea by writing down each operation as it happens. It is a teaching model, not PyTorch's internal data structure.

```python
def run(x):
    record = []
    if x > 0:
        y = x ** 2
        record.append("square")
    else:
        y = -x
        record.append("negate")
    z = y + 1
    record.append("add 1")
    return z, record

print(run(3))    # (10, ['square', 'add 1'])
print(run(-3))   # (4, ['negate', 'add 1'])
```

> [!question] Predict  
> For `run(3)`, does the recorded graph have a "negate" node with a label of $-1$?

> [!check]- Answer & Why  
> **Refute:** No. The `else` line never executed, so no negate operation produced any value. There is no node and no edge to label.
>
> **Repair:** A dynamic graph is a record of **this run**. A different input can take a different branch and record a different graph. For $x=3$, the label on $x \to y$ is $6$. For $x=-3$, it is $-1$.

#### Boundary conditions

| Situation | What holds |
| --- | --- |
| The operation has a derivative at the current input values | The local derivative applies as described. |
| The operation has a sharp corner there, such as `abs(x)` at $x=0$ | The ordinary derivative does not exist at that point. |
| Code uses a loop | Each executed iteration adds **new** nodes. The graph does not loop back on itself. |
| A diagram has arrows forming a cycle | No topological order exists, because no node in the cycle can go first. |

---

### Contrasting Cases

| Case | Calculation | Forward values | Edge labels | What to notice |
| --- | --- | --- | --- | --- |
| **Original** | $(a \cdot b + c)^2$ at $(2, -3, 10)$ | $p=-6$, $s=4$, $L=16$ | $-3, 2, 1, 1, 8$ | The reference case. |
| **Same graph, new numbers** | $(a \cdot b + c)^2$ at $(1, 5, -5)$ | $p=5$, $s=0$, $L=0$ | $5, 1, 1, 1, 0$ | The shape is the same, but the labels differ. |
| **Same letters, new graph** | $a \cdot b + c^2$ at $(2, -3, 10)$ | $p=-6$, $q=100$, $L=94$ | $-3, 2, 20, 1, 1$ | Here $q = c^2$ is squared **before** the addition. |

In each row, the labels are listed for inputs into the first operation through to inputs into the last. In the third row, the order is $a \to p$, $b \to p$, $c \to q$, $p \to L$, $q \to L$.

**Non-example.** Draw one box `t = t + 1` with an arrow pointing back into itself. This is not a computation graph of the run, because the box would have to come before itself.

The repair is to give each value its own node:

```mermaid
flowchart LR
  t0["t0 = 0"] -->|"1"| t1["t1 = t0 + 1 = 1"]
  t1 -->|"1"| t2["t2 = t1 + 1 = 2"]
```

The Python name `t` can be reused. In the graph, each new value is still a separate node.

---

### Exit Check (Unassisted Production)

Work these on paper without scrolling up.

> [!question] 1. Mechanism recall  
> In your own words: what does a node need in order to label its incoming edges? What makes a list of nodes a topological order?

> [!check]- Answer & Why  
> It needs its own operation and the current values of its direct inputs. Nothing else enters its rule.
>
> A topological order lists every node after all of its direct inputs, so each value exists before it is used.

> [!question] 2. Discrimination  
> For the graph of $L = (a \cdot b + c)^2$, which of these are local derivatives: $\partial s/\partial c$, $\partial L/\partial a$, $\partial p/\partial b$, $\partial L/\partial p$?

> [!check]- Answer & Why  
> $\partial s/\partial c$ and $\partial p/\partial b$ are local, because each connects a node to one of its direct inputs along a single edge.
>
> $\partial L/\partial a$ and $\partial L/\partial p$ are not local. Neither $a$ nor $p$ is a direct input of $L$.

> [!question] 3. Novel transfer  
> Draw the graph for $R = \ln(m \cdot n) + k^3$ with $m=2$, $n=4$, $k=-1$. Forward-evaluate it, give one topological order, and label all the edges.

> [!check]- Answer & Why  
> Nodes: $q = m \cdot n = 8$, $r = \ln q \approx 2.079$, $t = k^3 = -1$, $R = r + t \approx 1.079$.
>
> 
>
```mermaid
flowchart LR
  m["m = 2"] -->|"4"| q["q = 8"]
  n["n = 4"] -->|"2"| q
  q -->|"1/8"| r["r ≈ 2.079"]
  k["k = -1"] -->|"3"| t["t = -1"]
  r -->|"1"| R["R ≈ 1.079"]
  t -->|"1"| R
```
>
> One valid order is $m, n, k, q, t, r, R$.
>
> The labels come from each node's rule. At the multiplication, each label is the other input. The derivative of $\ln q$ is $1/q$. The derivative of $k^3$ is $3k^2 = 3$. Addition gives $1$ for both inputs.

> [!question] 4. Branch transfer  
> A program computes `out = m - 5` if `m > 5`, and otherwise `out = m * 2`. It then computes `final = out ** 2`. Give the recorded operations and edge labels for $m=7$ and for $m=3$.

> [!check]- Answer & Why  
> For $m=7$: the operations are subtract, then square. `out` is $2$ and `final` is $4$. The labels are $1$ and $4$.
>
> For $m=3$: the operations are multiply by 2, then square. `out` is $6$ and `final` is $36$. The labels are $2$ and $12$.
>
> Here the fixed numbers $5$ and $2$ are treated as part of the operation. Each run records only its own branch.

> [!question] 5. Spiral link to the chain rule  
> Using ch00.it09, differentiate $y = (3x+1)^2$ at $x=2$. Then split the calculation into the nodes $q = 3x$, $u = q + 1$, $y = u^2$. Which edge does each factor in your chain-rule answer belong to?

> [!check]- Answer & Why  
> The chain rule gives $dy/dx = 2(3x+1) \cdot 3 = 14 \cdot 3 = 42$.
>
> The factor $14$ is $dy/du$, on edge $u \to y$. The factor $3$ is $dq/dx$, on edge $x \to q$. The edge $q \to u$ has label $du/dq = 1$, which you usually do not write because multiplying by $1$ changes nothing.
>
> The graph gives each factor of the familiar chain rule a specific place.

---

### Retention Anchors

**Primitives**

- **Computation graph:** values are nodes, and direct use is an edge.
- **Topological order:** every node comes after its direct inputs, and more than one order may be valid.
- **Local derivative:** the slope of one node with respect to one direct input, with the other direct inputs held fixed.

**Causal edges**

- Direct inputs must have values **before** the node can be evaluated.
- The node's operation and input values **determine** its local derivatives.
- The branch that executes **determines** which nodes a dynamic graph records.

**Refuted misconceptions**

- "A node needs the whole formula." It needs only its own operation and direct input values.
- "Untaken branches are in the dynamic graph." They produce no values, so they add no nodes.

**Keep distinct:** a local derivative describes one step. It is not yet the derivative of $L$ with respect to a distant input.
