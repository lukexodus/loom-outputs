## Time-Stepping: Trace It, Then Write It

### Advance Organizer

**Goal.** By the end you can fill in an update table by hand, write the matching program from a blank file, and predict what a smaller time step does to the error.

**What you bring (refreshers):**

- **Rate as slope (ch00.it03):** an average rate is $\Delta\text{quantity} \div \Delta t$, the change in something divided by the time it took.
- **Accumulation as area (ch00.it04):** the total change is the signed area under the rate graph, which you can build from thin strips.

**When this procedure applies:** you know the **starting amount** and a **rule that gives the rate at any moment**, and you want the amount later.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **State variables** | The values you carry from one row to the next, so that the next row can be computed |
| **Update rule** | new = old + rate × Δt |
| **Loop** | An instruction to repeat the same lines many times |

Here Δt ("delta t") is the **time step**, the length of one small slice of time that you choose.

> [!question] Entry Prediction  
> A tank holds 5 L at $t = 0$. Water flows in at 8 L/s at first, and that inflow rate falls steadily by 2 L/s every second: $r = 8 - 2t$.
>
> You estimate the water at $t = 4$ s using two big steps of 2 s each. In each step you pretend the rate stays at its value from the **start** of the step. Will your estimate be too high, too low, or exact?

> [!check]- Answer & Why  
> **Too high.** The inflow is always falling, so the rate at the start of a step is the largest rate in that step. Holding it for the whole step pours in extra water.
>
> You will get 29 L. The true value is 21 L.

---

### Conceptual Why + Worked Example

#### Why the update rule works

Start with the average rate and rearrange it:

$$
\text{average rate} = \frac{\Delta V}{\Delta t} \quad\Longrightarrow\quad \Delta V = \text{average rate} \times \Delta t
$$

So the new amount is the old amount plus that change:

$$
V_{\text{new}} = V_{\text{old}} + r \times \Delta t
$$

The units agree: L = L + (L/s × s).

**Here is the catch.** The formula is exact if $r$ is the *average* rate over the step. While stepping, we do not know that average. We use the rate at the **start** of the step as a stand-in. That substitution is the approximation.

#### Trace one coarse table (Δt = 2 s)

The state is $t$ and $V$. The rate is worked out fresh from the state in each row, and Δt is a setting that stays fixed.

| Step | t at start | V at start | **Rate READ** (at start) | Rate at end (**not used**) | V at end |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 5 | **8** | 4 | 5 + 8×2 = 21 |
| 2 | 2 | 21 | **4** | 0 | 21 + 4×2 = 29 |

**Misconception: "A step already uses the end-of-step rate."** It does not. Step 1 read 8 L/s, the value at $t = 0$. The value 4 L/s at $t = 2$ played no part until step 2 began.

#### See the error

The true change is the area under the rate line. That is a triangle: $\tfrac12 \times 4 \times 8 = 16$ L, so the true final amount is $5 + 16 = 21$ L.

Each step instead adds a **rectangle**. The picture uses Δt = 1 s.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 340" width="100%" style="max-width:520px" role="img">  
<title>Start-of-step rectangles overshoot a falling rate line (svg_diagram)</title>  
<g fill="`#3b82f6`" fill-opacity="0.25" stroke="`#3b82f6`">  
<rect x="60" y="50" width="100" height="240" />  
<rect x="160" y="110" width="100" height="180" />  
<rect x="260" y="170" width="100" height="120" />  
<rect x="360" y="230" width="100" height="60" />  
</g>  
<g fill="`#ef4444`" fill-opacity="0.65">  
<polygon points="60,50 160,50 160,110" />  
<polygon points="160,110 260,110 260,170" />  
<polygon points="260,170 360,170 360,230" />  
<polygon points="360,230 460,230 460,290" />  
</g>  
<line x1="60" y1="50" x2="460" y2="290" stroke="currentColor" stroke-width="2.5" />  
<line x1="60" y1="290" x2="480" y2="290" stroke="currentColor" />  
<line x1="60" y1="290" x2="60" y2="40" stroke="currentColor" />  
<g fill="currentColor">  
<circle cx="60" cy="50" r="5" />  
<circle cx="160" cy="110" r="5" />  
<circle cx="260" cy="170" r="5" />  
<circle cx="360" cy="230" r="5" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="120" y="20">Rate graph, Δt = 1 s (svg_diagram)</text>  
<text x="8" y="34">r (L/s)</text>  
<text x="40" y="55">8</text>  
<text x="40" y="115">6</text>  
<text x="40" y="175">4</text>  
<text x="40" y="235">2</text>  
<text x="40" y="295">0</text>  
<text x="56" y="308">0</text>  
<text x="156" y="308">1</text>  
<text x="256" y="308">2</text>  
<text x="356" y="308">3</text>  
<text x="456" y="308">4</text>  
<text x="240" y="330">time t (s)</text>  
<text x="300" y="55">Dot: rate that was read</text>  
<text x="300" y="75">Line: true rate</text>  
<text x="300" y="95">Red: overshoot, 1 L each</text>  
</g>  
</svg>

Each red triangle is extra water that never entered the tank. Four of them make 4 L, so this run gives 25 L instead of 21 L.

#### Turn the table into a loop

Every row does the same three things, so a computer can repeat them.

```mermaid
flowchart TD
    A["Set the step size dt and the starting state t, V"] --> B{"Any steps left?"}
    B -- yes --> C["1. Read the rate from the CURRENT state"]
    C --> D["2. Update V: V + rate * dt"]
    D --> E["3. Update t: t + dt"]
    E --> B
    B -- no --> F["Report V"]
```

This unit uses the programming language **Python 3**.

```python
dt = 1.0                  # step size in seconds (a setting)
steps = round(4 / dt)     # how many steps fit into 4 s
t = 0.0                   # state: time in seconds
V = 5.0                   # state: water in litres

for i in range(steps):    # repeat the indented lines `steps` times
    rate = 8 - 2 * t      # 1. read the rate at the START of the step
    V = V + rate * dt     # 2. update the water
    t = t + dt            # 3. update the time

print(dt, V)              # shows: 1.0 25.0
```

| Code | Meaning and reason |
| --- | --- |
| `=` | Work out the right side, **then** store it under the name on the left. So `V = V + ...` means "new V from old V". It is not an algebra equation. |
| `dt` | The typed name for Δt. `*` means multiply and `/` means divide. |
| `#` | A note for humans, which Python ignores. |
| `round(...)` | Gives the nearest whole number, because a loop needs a whole count. |
| `for i in range(steps):` | The loop. `i` is a counter that we do not need here. |
| Indentation | The 4 spaces mark which lines are repeated. |
| `print(...)` | Shows values on screen. It sits outside the loop, so it runs once. |

To run it, save the text as `tank.py` and type `python3 tank.py` in a terminal (on Windows, often `python tank.py`).

#### Change Δt and watch the answer move

| Δt (s) | Steps | Printed V (L) | Error (L), true value 21 |
| --- | --- | --- | --- |
| 2 | 2 | 29 | 8 |
| 1 | 4 | 25 | 4 |
| 0.5 | 8 | 23 | 2 |

> [!question] Predict before running  
> What will `dt = 0.25` print? Will any choice of Δt in this pattern print exactly 21?

> [!check]- Answer & Why  
> It prints **22.0**. Halving Δt halved the error again, from 2 L to 1 L.
>
> No step size above zero gives exactly 21 here. Each red triangle has width Δt and height 2Δt, so its area is $\Delta t^2$. There are $4/\Delta t$ triangles. The total error is therefore $4\,\Delta t$ litres: smaller and smaller, but not zero.

**Misconception: "Computer output is exact."** The same program printed 29, 25 and 23 for the same tank. The computer carried out your approximation faithfully. It did not check it against the real tank.

---

### Faded Example

A second tank starts with **20 L**. Its rate is $r = -6 + 2t$ (L/s). A negative rate means water is leaving. Step from $t = 0$ to $t = 3$ s with Δt = 1 s.

> [!question] Fill the blanks
>
| Step | t at start | V at start | Rate read | V at end |
| --- | --- | --- | --- | --- |
| 1 | 0 | 20 | −6 | 14 |
| 2 | 1 | 14 | ___ | ___ |
| 3 | 2 | ___ | ___ | ___ |
>
> 
>
```python
dt = 1.0
t = 0.0
V = 20.0
for i in range(____):
    rate = ____
    V = ____
    t = t + dt
print(V)
```
>
> Then use the area under the rate graph to find the true value. Is your estimate high or low, and why?

> [!check]- Answer & Why
>
| Step | t at start | V at start | Rate read | V at end |
| --- | --- | --- | --- | --- |
| 2 | 1 | 14 | −4 | 10 |
| 3 | 2 | 10 | −2 | 8 |
>
> The blanks are `range(3)`, `-6 + 2 * t` and `V + rate * dt`. The program prints `8.0`.
>
> **True value:** the triangle under the time axis has signed area $\tfrac12 \times 3 \times (-6) = -9$ L, so $V = 20 - 9 = 11$ L.
>
> **The estimate is 3 L too low.** The rate rises from −6 toward 0, so draining slows down. Each step holds the start value, which is the fastest draining in that step, and so removes too much water.
>
> So start-of-step reading does not always overshoot. For a rate that keeps rising it undershoots, and for a rate that keeps falling it overshoots.

---

### Boundary Conditions & Failure Modes

Stepping is an approximation. Its error depends on **Δt** and on **how quickly the rate changes**.

| Situation | What happens | What to do |
| --- | --- | --- |
| Constant rate | No stepping error, because the start rate equals the average rate | Any Δt that lands on the end time works |
| Rate changes slowly | Small error | A moderate Δt may be enough |
| Rate changes quickly | Larger error for the same Δt | Use a smaller Δt |
| Rate jumps (a tap shuts partway through a step) | The step keeps using the old rate after the jump | End one step exactly at the jump |
| Δt far too large for a draining tank | Can predict **negative water** | Reject the result and shrink Δt |
| Δt does not divide the total time (0.3 s into 4 s) | `round` gives 13 steps, which ends at 3.9 s | Choose a Δt that divides the time exactly |

**How to judge a result when the true value is unknown:** run with Δt, then with Δt/2. If the answer moves by more than you can accept, halve again. A small movement is good evidence, though not proof, that you are close.

**Order trap.** If `t = t + dt` is placed *above* the `rate` line, the program reads the end-of-step rate. In the first worked tank with Δt = 1, it would read 6, 4, 2, 0 and print 17 instead of 25. This is a different method from the one you intended.

**Computer decimals.** Many decimals, such as 0.1, are stored only approximately. Starting at 0 and repeating `while t < 1:` with `t = t + 0.1` runs **11** times, not 10. Counting steps with `range` avoids this.

**Very small Δt** costs more steps and therefore more computing time. Extremely small values can also let tiny rounding errors pile up.

---

### Exit Check (Unassisted Problem & Transfer)

Close the code above. Start from an empty file and a blank sheet of paper.

> [!question] Unassisted problem  
> A tank holds 2 L at $t = 0$. The inflow rate is $r = 3t$ (L/s).
>
> 1. Hand-trace a table from 0 to 4 s with Δt = 1 s.
> 2. Write the program from a blank file.
> 3. Find the true value from the rate graph.
> 4. **Before** running it again, predict the output for Δt = 0.5 s.

> [!check]- Answer & Why
>
| t at start | V at start | Rate read | V at end |
| --- | --- | --- | --- |
| 0 | 2 | 0 | 2 |
| 1 | 2 | 3 | 5 |
| 2 | 5 | 6 | 11 |
| 3 | 11 | 9 | 20 |
>
> 
>
```python
dt = 1.0
steps = round(4 / dt)
t = 0.0
V = 2.0
for i in range(steps):
    rate = 3 * t
    V = V + rate * dt
    t = t + dt
print(V)
```
>
> The program prints `20.0`.
>
> **True value:** $2 + \tfrac12 \times 4 \times 12 = 26$ L. The estimate is 6 L low because the rate is rising.
>
> **Δt = 0.5:** the error should halve to 3 L, giving **23 L**. The rate line is straight, so there are twice as many error triangles, each with a quarter of the area.

> [!question] Transfer: two tanks  
> Tank A holds 80 L and tank B is empty. Water drains from A **into B** at a rate of $0.5 \times A$ (L/s), where $A$ is the litres currently in A.
>
> 1. What are the state variables?
> 2. Trace two steps with Δt = 1 s.
> 3. Write the loop.
> 4. What quantity should never change, and what does Δt = 3 s do?

> [!check]- Answer & Why  
> **State:** $A$ and $B$. The flow depends on the water in A, not on the time, so `t` is not needed here. The loop count tracks how far we have gone.
>
| Step | A, B at start | Flow read | A, B at end | A + B |
| --- | --- | --- | --- | --- |
| 1 | 80, 0 | 40 | 40, 40 | 80 |
| 2 | 40, 40 | 20 | 20, 60 | 80 |
>
> 
>
```python
dt = 1.0
A = 80.0
B = 0.0
for i in range(round(2 / dt)):
    flow = 0.5 * A          # read once, from the old state
    A = A - flow * dt
    B = B + flow * dt
    print(A, B, A + B)
```
>
> **Why compute `flow` first:** both tanks must use the same transfer. If you recalculated `0.5 * A` after changing A, then in step 1 A would lose 40 L but B would gain only 20 L. Water would vanish on paper.
>
> **What stays fixed:** $A + B = 80$ L, because water only moves between the tanks. A quantity that stays constant like this is called **conserved**.
>
> **Δt = 3 s:** one step gives $A = -40$ and $B = 120$. The total is still 80, yet negative water is impossible. A conserved total catches some mistakes, but it cannot show that Δt is small enough.
>
> **Accuracy:** at $t = 2$ s, Δt = 1 gives A = 20 and Δt = 0.5 gives about 25.3. Smaller steps approach about 29.4, so the coarse answers are noticeably off even though the totals are perfect.

---

### Retention Anchors

**Decision trigger:** "I know where it starts and I have a rule for its rate" means you can step it.

**Blank-file shape:**

1. **Set** Δt, the step count and the starting state.
2. **Loop.**
3. Inside the loop: **read** all rates from the old state, then **update** the state.
4. **Report.**

**Invariants to check:**

- Every term in an update has the same units: L = L + (L/s)(s).
- Step count × Δt equals the total time.
- Anything that should be conserved stays constant, apart from tiny computer rounding.

**Error traps:**

- The rate comes from the **start** of the step in this method (often called **Euler's method**).
- Printed digits show what was calculated, not how accurate it is.
- For smoothly changing rates and small steps, halving Δt **roughly halves** the error. It halved exactly in the straight-line rate examples above.

**Connection back:** each update adds one thin strip, rate × Δt. The loop is your area-summing from ch00.it04, performed one strip at a time.
