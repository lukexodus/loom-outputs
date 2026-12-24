## Reverse-Mode Accumulation by Hand

### Advance Organizer

**Goal.** Given a calculation that produces one number $L$, find how sensitive $L$ is to **every** value that went into it, in a single sweep from the output back to the inputs.

**Words you need**

- **Forward pass:** compute the values from inputs to output.
- **Backward pass:** compute sensitivities from output back to inputs.
- **Gradient of $v$**, written $g_v$: shorthand for $\partial L / \partial v$, the rate at which $L$ changes when $v$ is nudged.
- **Reverse-mode accumulation:** the name of this procedure. "Reverse" means you start at the output. "Accumulation" means you add up contributions as they arrive.

**Refreshers**

- **Computation graphs (ch02.it01):** a calculation can be drawn as small steps, and each step has a **local derivative**, the slope of its output with respect to one input while the other inputs stay fixed.
- **Partial derivatives (ch00.it10):** $\partial L/\partial x$ is the slope you get by moving $x$ alone.

**Use this procedure when** there is one final number (such as a loss), it is built from steps you can differentiate, and you want its slope with respect to many values.

> [!question] Entry Prediction  
> Let $L = x \times x$ with $x = 3$. Picture $x$ wired into **both** inputs of one multiply step. Holding the other input fixed, each input has a local derivative of 3.
>
> Is $g_x$ equal to 3, 6, or 9? Commit to an answer before opening.

> [!check]- Answer & Why  
> **6.** There are two routes from $x$ to $L$, one through each input of the multiply. A nudge to $x$ travels along both at once, so their effects add: $3 + 3 = 6$.
>
> This matches the power rule you already know: the derivative of $x^2$ is $2x = 6$.
>
> - **3** counts only one of the two wires.
> - **9** is the value of $L$, not its slope.

### Conceptual Why + Worked Example

#### First, feel the problem with numbers

Take $L = (x \times y) \times (x + z)$ with $x=3$, $y=4$, $z=2$. Name the two inner results $a = x \times y$ and $b = x + z$.

```mermaid
flowchart LR
    x["x = 3"] --> a["a = x times y = 12"]
    y["y = 4"] --> a
    x --> b["b = x plus z = 5"]
    z["z = 2"] --> b
    a --> L["L = a times b = 60"]
    b --> L
```

Nudge $x$ from 3 to 3.001 and watch **both** branches move:

| Value | Before | After | Change |
| --- | --- | --- | --- |
| $a$ | 12 | 12.004 | 0.004 |
| $b$ | 5 | 5.001 | 0.001 |
| $L$ | 60 | 60.032004 | 0.032004 |

$L$ moved about 32 times as far as $x$ did. This is the derivative as local sensitivity (ch00.it08). Now get that 32 without nudging anything.

#### The backward pass, one step at a time

At each step, two numbers meet:

- The **upstream gradient** is the gradient already known for the step's *output*. It says how much $L$ cares about that output. "Upstream" means it arrives from the direction of $L$, where the backward pass begins.
- The **local derivative** says how much that output cares about one particular input.

Multiply them to get what that input receives. This is the **local-times-upstream rule**:

$$
\text{contribution to input} = \text{local derivative} \times \text{upstream gradient}
$$

It is the chain rule (ch00.it09): rates along a chain multiply.

**Step 0: start every gradient at 0.** Nothing has been contributed yet.

**Step 1: set $g_L = 1$.** *Why:* nudging $L$ changes $L$ by exactly the same amount. This starting value is often called the **seed**.

**Step 2: go back through $L = a \times b$.** *Why this step first:* it is the only one whose upstream gradient is known. For a product, each input's local derivative is the *other* input.

- $g_a \mathrel{+}= b \times g_L = 5 \times 1 = 5$
- $g_b \mathrel{+}= a \times g_L = 12 \times 1 = 12$

($\mathrel{+}=$ means "add to what is already there".)

**Step 3: go back through $b = x + z$.** The upstream gradient is $g_b = 12$. *Why the local derivatives are 1:* raising either input of a sum by some amount raises the sum by that amount.

- $g_x \mathrel{+}= 1 \times 12$, so $g_x = 12$ **so far**
- $g_z \mathrel{+}= 1 \times 12$, so $g_z = 12$

**Step 4: go back through $a = x \times y$.** The upstream gradient is $g_a = 5$.

- $g_x \mathrel{+}= y \times 5 = 20$, so $g_x = 12 + 20 = \mathbf{32}$
- $g_y \mathrel{+}= x \times 5 = 15$, so $g_y = 15$

#### What just happened to $x$

```mermaid
flowchart RL
    L["L: gradient 1"] -->|"5 times 1"| a["a: gradient 5"]
    L -->|"12 times 1"| b["b: gradient 12"]
    a -->|"4 times 5 = 20"| x["x: gradient 20 + 12 = 32"]
    b -->|"1 times 12 = 12"| x
    a -->|"3 times 5"| y["y: gradient 15"]
    b -->|"1 times 12"| z["z: gradient 12"]
```

This is **summing over multiple paths**: multiply along each path, then add across paths. In general, with one term for every arrow leaving $v$ toward a result $c$:

$$
g_v = \sum_{\text{uses } c \text{ of } v} \frac{\partial c}{\partial v}\, g_c
$$

**Ordering rule:** do not pass a value's gradient further back until **every** use of that value has delivered its contribution. Otherwise you pass back an unfinished total.

> **Misconception: "A value used twice keeps the gradient from its last use."**  
> It does not. If Step 4 *overwrote* $g_x$ instead of adding, you would get 20. In the other order you would get 12. Neither matches the nudge experiment. Both routes are real, so both count.

#### Check by finite differences

Nudge one input at a time by $h = 0.001$, keeping the others fixed.

```python
def forward(x, y, z):
    a = x * y
    b = x + z
    L = a * b
    return a, b, L

x, y, z = 3.0, 4.0, 2.0
a, b, L = forward(x, y, z)          # forward pass

g_a = g_b = g_x = g_y = g_z = 0.0   # nothing contributed yet
g_L = 1.0                           # seed
g_a += b * g_L                      # through L = a * b
g_b += a * g_L
g_x += 1.0 * g_b                    # through b = x + z
g_z += 1.0 * g_b
g_x += y * g_a                      # through a = x * y
g_y += x * g_a
assert (g_x, g_y, g_z) == (32.0, 15.0, 12.0)

h = 0.001
fd_x = (forward(x + h, y, z)[2] - L) / h
fd_y = (forward(x, y + h, z)[2] - L) / h
fd_z = (forward(x, y, z + h)[2] - L) / h
for exact, estimate in [(g_x, fd_x), (g_y, fd_y), (g_z, fd_z)]:
    assert abs(exact - estimate) < 0.01
    print(exact, round(estimate, 6))
```

Output:

```plaintext
32.0 32.004
15.0 15.0
12.0 12.0
```

#### Why 32 and 32.004 differ

> **Misconception: "Backpropagation is an approximation, like finite differences."**  
> Backpropagation (the backward pass you just did) applies exact derivative rules. It has no step size $h$. The finite-difference estimate is the approximate one.

Watch the estimate for $x$ depend on $h$:

| $h$ | Estimate of $g_x$ |
| --- | --- |
| 0.1 | about 32.4 |
| 0.01 | about 32.04 |
| 0.001 | about 32.004 |
| $10^{-16}$ | 0.0 |

As $h$ shrinks, the estimate approaches 32. If $h$ gets too small for floating-point numbers, $3 + h$ rounds back to 3 and the estimate collapses to 0.

Backpropagation in code still has ordinary floating-point rounding. What it does not have is the error caused by choosing a nonzero $h$.

### Faded Example

Now $L = (u \times v + u) \times (u \times v)$ with $u = 2$, $v = 3$. Here an **inner** value is used twice.

```mermaid
flowchart LR
    u["u = 2"] --> a["a = u times v = 6"]
    v["v = 3"] --> a
    a --> b["b = a plus u = 8"]
    u --> b
    b --> L["L = b times a = 48"]
    a --> L
```

> [!question] Fill the blanks  
> The first step is done for you. All gradients start at 0, and $g_L = 1$.
>
> 1. Through $L = b \times a$: $g_b \mathrel{+}= a \times g_L = 6$, and $g_a \mathrel{+}= b \times g_L = 8$.
> 2. Through $b = a + u$: $g_a \mathrel{+}=$ ____ , and $g_u \mathrel{+}=$ ____ .
> 3. Through $a = u \times v$: the upstream gradient is $g_a =$ ____ . Then $g_u \mathrel{+}=$ ____ and $g_v \mathrel{+}=$ ____ .
> 4. Totals: $g_u =$ ____ and $g_v =$ ____ .
>
> Also explain why step 2 must come before step 3.

> [!check]- Answer & Why  
> 2. $g_a \mathrel{+}= 1 \times 6$, and $g_u \mathrel{+}= 1 \times 6$. A sum passes its upstream gradient to each input.  
> 3. $g_a = 8 + 6 = 14$. Then $g_u \mathrel{+}= v \times 14 = 42$ and $g_v \mathrel{+}= u \times 14 = 28$.  
> 4. $g_u = 6 + 42 = 48$ and $g_v = 28$.
>
> **Why the order matters:** $a$ feeds both $L$ and $b$. Its gradient is complete only after step 2. Going back through $a$ early, with 8, gives $g_u = 30$ and $g_v = 16$, both wrong.
>
> **Independent check:** expand to $L = u^2v^2 + u^2v$. Then $\partial L/\partial u = 2uv^2 + 2uv = 36 + 12 = 48$, and $\partial L/\partial v = 2u^2v + u^2 = 24 + 4 = 28$. Finite differences with $h = 0.001$ give about 48.012 and 28.004.

### Boundary Conditions & Failure Modes

#### One output is the good case

One backward pass answers: "How does **this one output** depend on **everything** before it?" Its arithmetic cost is a small multiple of the forward pass, however many inputs there are.

Finite differences as used above need one extra forward pass **per input**. With a million inputs, that is a million extra passes.

The advantage flips when there is one input and many outputs. Take input $t$ with outputs $y_1 = 2t$, $y_2 = t \times t$, and $y_3 = t + 5$:

| Method | What one sweep gives | Sweeps needed here |
| --- | --- | --- |
| Backward from one output | that output's slope for all inputs | 3 |
| Carry rates forward from one input (called **forward mode**) | all outputs' slopes for that input | 1 |

Setting all three output gradients to 1 in one backward pass does not give three separate slopes. It gives their **sum**, which is the slope of $y_1 + y_2 + y_3$.

#### Where the procedure breaks or misleads

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| A forward value is overwritten before the backward pass | Local derivatives are computed from the wrong number | Keep forward values until the backward pass is done |
| A sharp corner, such as the absolute value of $t$ at $t=0$ | The slope is $-1$ on one side and $+1$ on the other, so there is no single derivative | Recognize that any value used there is a chosen convention |
| Very long calculations | Stored forward values take a lot of memory | Include them in your memory footprint estimate |
| A large step along the gradient | The gradient describes only the nearby slope | Use a suitable learning rate |

### Exit Check (Unassisted Problem & Transfer)

Work on paper before opening either answer.

> [!question] Problem 1: unassisted backward pass  
> Let $x = 2$, $y = 1$, and:
>
> $$
> s = x + y,\quad p = s \times s,\quad q = s \times x,\quad L = p - q
> $$
>
> Draw the graph, run the forward and backward passes, and find $g_x$ and $g_y$. Then check both with $h = 0.001$.

> [!check]- Answer & Why  
> **Forward:** $s=3$, $p=9$, $q=6$, $L=3$.
>
> **Backward:**
>
> - $g_L = 1$.
> - Through $L = p - q$: $g_p = 1$ and $g_q = -1$. Raising $q$ lowers $L$.
> - Through $p = s \times s$: $g_s$ receives $3 \times 1$ **twice**, once for each input wire.
> - Through $q = s \times x$: $g_s$ receives $x \times (-1) = -2$, and $g_x$ receives $s \times (-1) = -3$.
> - Now $g_s$ is complete: $3 + 3 - 2 = 4$.
> - Through $s = x + y$: $g_x$ receives 4 and $g_y$ receives 4.
>
> **Totals:** $g_x = -3 + 4 = \mathbf{1}$ and $g_y = \mathbf{4}$.
>
> **Check:** nudging gives about $1.000$ for $x$ and $4.001$ for $y$. Algebra agrees, since $L = (x+y)\,y$.

> [!question] Problem 2: transfer to a shared model parameter  
> A model predicts `w * input` using **one** parameter $w = 2$ on two examples. The (input, target) pairs are $(1, 3)$ and $(3, 5)$. The loss is:
>
> $$
> L = (w \times 1 - 3)^2 + (w \times 3 - 5)^2
> $$
>
> (a) Find $g_w$ by a backward pass.  
> (b) Take one gradient-descent step with learning rate 0.01. Does the loss fall?  
> (c) What would happen if only one example's contribution to $g_w$ were kept?  
> (d) If instead you had 1 parameter and 1000 separate outputs, would one backward pass give all 1000 slopes?

> [!check]- Answer & Why  
> **(a)** The errors (prediction minus target) are $e_1 = -1$ and $e_2 = 1$, and $L = 2$. Each squared term sends $2e$ back to its error, giving $-2$ and $2$. Subtracting a fixed target has local derivative 1. Multiplying by the input then gives contributions to $w$ of $1 \times (-2) = -2$ and $3 \times 2 = 6$. So $g_w = \mathbf{4}$.
>
> **(b)** $w_{\text{new}} = 2 - 0.01 \times 4 = 1.96$. The loss falls from 2 to 1.856.
>
> **(c)** Keeping only $-2$ gives $w = 2.02$, and the loss **rises** to 2.084. Keeping only $6$ gives a step based on the second example alone, ignoring the first. A shared parameter must collect every use.
>
> **(d)** No. One backward pass gives the slope of one output, or of one combined total. Separate slopes need 1000 backward passes, or a single forward-mode sweep.

### Retention Anchors

**Procedure**

1. Forward pass: compute and keep every value.
2. Set all gradients to 0, then set the output's gradient to 1.
3. Work from the output toward the inputs. For each arrow, **add** local × upstream.
4. Pass a value's gradient back only after all its uses have reported.
5. Spot-check with finite differences.

**Decision triggers**

| When you see | Do this |
| --- | --- |
| A value with two or more outgoing arrows | Add one contribution per arrow |
| The same value in both inputs of one step | Count it twice |
| One loss and many parameters | Use reverse mode |
| One input and many separate outputs | Consider forward mode |

**Invariant:** once all contributions have arrived, $g_v = \partial L/\partial v$.

**Error traps**

- Writing `=` where you need `+=`.
- Using the output's value in place of its upstream gradient.
- Passing back a half-finished total.
- Treating a small gap from a finite-difference estimate as proof that backpropagation is wrong.

**Next (ch02.it03):** you will turn this hand-written ledger into a small Python engine that does the bookkeeping for you.
