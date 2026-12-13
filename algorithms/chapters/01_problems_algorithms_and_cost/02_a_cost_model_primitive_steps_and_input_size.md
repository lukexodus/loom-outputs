## A cost model: primitive steps and input size

### Advance Organizer

**Where this fits.** Chapter 1 asks how to talk about an algorithm's cost in a way that is true for the algorithm and not just for one computer on one afternoon. This unit builds the measuring stick. The units after it use that stick to count steps in loops and to compare algorithms.

**The problem it solves.** Suppose you say "my algorithm takes 3 seconds." The claim depends on the computer, the programming language, and what else was running. It also depends on which input you tried. To compare algorithms fairly, we need a cost that belongs to the algorithm itself.

**Refreshers.** An *instance* is one concrete input to a problem, such as the array `[4, 9, 2]`. An *algorithm* is a precise method that solves every instance. From logarithms, $\log_2 n$ counts how many times you can halve $n$ before reaching 1.

**Three new ideas.**

- A **primitive operation** is one step we agree to count as cost 1.
- **Input size** $n$ is a measure of how much input there is to write down.
- The **cost function** $T(n)$ is the number of primitive steps an algorithm takes on inputs of size $n$.

---

> [!question] Entry Prediction  
> Commit to answers before reading on.
>
> 1. Writing the number $1{,}000{,}000$ in binary takes roughly how many digits: about 20, about 1,000, or about 500,000?
> 2. If you double a number, roughly how many extra binary digits does it need?
>
> > [!check]- Answer & Why
> >
> > 1. **About 20.** $2^{19} = 524{,}288 \le 1{,}000{,}000 < 1{,}048{,}576 = 2^{20}$, so it needs $\lfloor \log_2 10^6 \rfloor + 1 = 20$ binary digits (bits).
> > 2. **One.** Doubling shifts every digit left and adds a 0 at the end. This is the key fact behind measuring the size of a number.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: count the steps of one real program

Here is a program that adds up an array `A` holding `n` numbers.

```
def total(A, n):
    s = 0                  # line 1
    i = 0                  # line 2
    while i < n:           # line 3  (the test)
        s = s + A[i]       # line 4
        i = i + 1          # line 5
    return s               # line 6
```

**Our counting convention** (a choice we state out loud): each of these counts as **1 step**.

- Each executed assignment line, such as `s = s + A[i]`. It bundles a read, an add, and a store.
- Each evaluation of the loop test.
- The `return`.

Different conventions give different totals. What matters is that you pick one and apply it uniformly.

Here is a trace for $n = 3$, with a running step count:

| Step # | What executes | Why it counts as 1 |
| --- | --- | --- |
| 1 | `s = 0` | one assignment |
| 2 | `i = 0` | one assignment |
| 3 | test `0 < 3` (true) | one comparison |
| 4–5 | `s = s + A[0]`, `i = i + 1` | two assignments |
| 6 | test `1 < 3` (true) | one comparison |
| 7–8 | body again | two assignments |
| 9 | test `2 < 3` (true) | one comparison |
| 10–11 | body again | two assignments |
| 12 | test `3 < 3` (**false**) | the failing test still runs |
| 13 | `return s` | one return |

Total: **13 steps**. The failing test at step 12 is easy to forget. The loop exits only because that test ran.

#### Representational: a table of traces

Doing the same trace for other sizes gives this table:

| $n$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| steps | 4 | 7 | 10 | 13 | 16 |

Each extra array entry adds one more test and one more body, which is exactly 3 steps. The fixed overhead is 2 initial assignments, 1 final failing test, and 1 return, which is 4 steps. The pattern is:

$$
T(n) = 3n + 4.
$$

Check: $n = 3$ gives $3\cdot 3 + 4 = 13$ ✓, and $n = 0$ gives $4$ ✓ (set-up, a failing test, return).

> [!question] Faded Example: fill an array with zeros
>
> 
>
```
def zero_fill(A, n):
    i = 0                  # 1
    while i < n:           # 2
        A[i] = 0           # 3
        i = i + 1          # 4
    return                 # 5
```
>
> Using the same convention, trace $n = 0, 1, 2$ and find $T(n)$. Then give $T(100)$.
>
> > [!check]- Answer & Why  
> > $n=0$: `i = 0`, one failing test, `return` gives 3 steps. $n=1$: add one test plus two body lines, giving 6. $n=2$: 9. Each extra entry adds 3 steps, and the overhead is 3 (one assignment, one failing test, one return). So $T(n) = 3n + 3$ and $T(100) = 303$. The structure matches `total`: a per-entry cost plus a fixed overhead.

#### Abstract: the definitions

- **Primitive operation.** One action from a short, fixed menu: assign a variable, compare two numbers, add, subtract, or multiply two numbers of ordinary size, read or write `A[i]`, or return. The defining feature is that its cost does not grow as the input grows. We charge it 1.
- **Input size $n$.** A number measuring how much there is to write down for the input. For an array, it is the number of entries.
- **Cost function $T(n)$.** The number of primitive operations the algorithm performs on inputs of size $n$. It is a function from sizes (0, 1, 2, …) to step counts, like the sequence you already know as a function on 0, 1, 2, …

Every program in this unit takes the same number of steps on every input of a given size, so one number $T(n)$ is well defined. We stay with such programs here.

---

### First-Principles Mechanism & Misconceptions

**Why count steps instead of seconds?** Time in seconds factors into two parts:

$$
\text{seconds} \;=\; (\text{number of steps}) \times (\text{seconds per step}).
$$

The first factor is a property of the algorithm. The second is a property of the machine, language, and system load. $T(n)$ isolates the first factor, so it is the part we can reason about on paper and compare between algorithms.

```mermaid
flowchart LR
  A["Algorithm + input of size n"] --> B["Count primitive steps"]
  B --> C["T(n): property of the algorithm"]
  C --> D["Multiply by seconds per step"]
  M["Machine, language, load"] --> D
  D --> E["Wall-clock seconds: property of algorithm AND machine"]
```

#### Misconception 1: "Running time is seconds on my machine"

> [!question] Predict  
> `total` takes 0.002 s on your laptop and 0.007 s on an old phone, with the same array. Is the algorithm's cost 0.002 or 0.007?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Refute:** Neither, because both measurements ran the *same steps* at different speeds per step. If seconds were the cost, one algorithm would have two costs.  
> > **Repair:** Both runs execute $3n+4$ steps. Only the seconds-per-step factor changed. Report $T(n)$ for the algorithm, and treat seconds as a separate machine-dependent conversion.

#### Misconception 2: "The size of a number is its value"

For an array, size means the number of entries. For a number input, such as "is 91 prime?", what is $n$? Consider this program, where the input is the number $N$:

```
def countdown(N):
    c = N                  # 1
    while c > 0:           # 2
        c = c - 1          # 3
    return c               # 4
```

Tracing small values gives 3 steps for $N=0$, 5 for $N=1$, and 7 for $N=2$. Each extra unit of $N$ adds one test and one decrement, so $T = 2N + 3$ in terms of the **value** $N$.

A number is *written down* in binary. $N \ge 1$ takes $b = \lfloor \log_2 N \rfloor + 1$ bits, which is the number of halvings from $N$ to 1, plus one. The honest measure of input size is $b$. Since $N \ge 2^{b-1}$:

$$
T \;\ge\; 2\cdot 2^{b-1} + 3 \;=\; 2^b + 3.
$$

| bits $b$ | smallest $N$ with $b$ bits | steps at least |
| --- | --- | --- |
| 10 | 512 | 1,027 |
| 20 | 524,288 | 1,048,579 |
| 30 | 536,870,912 | 1,073,741,827 |
| 64 | $2^{63}$ | about $1.8 \times 10^{19}$ |

> [!question] Predict  
> A 64-bit number is a tiny input, 8 bytes. At $10^9$ steps per second, roughly how long would `countdown` take on a 64-bit $N$ near $2^{63}$: seconds, hours, or centuries?
>
> > [!check]- Answer & Why (Refute → Repair)  
> > **Centuries.** $1.8\times10^{19} / 10^{9} \approx 1.8\times10^{10}$ seconds, which is about 585 years.  
> > **Refute:** If size were the value, this input would be "huge", yet it fits in 8 bytes. Value and size are very different quantities. One extra bit doubles the value.  
> > **Repair:** Measure numbers by bits, $b = \lfloor \log_2 N \rfloor + 1$. In bits, `countdown` is expensive: each added bit doubles the steps.

#### Boundary condition: when "one step" stops being true

"Add two numbers" is one step only while the numbers fit in ordinary machine-sized chunks. For numbers with thousands of digits, adding takes work proportional to the number of digits, so it is no longer primitive. The model is a deliberate simplification. Our job is to state what counts as one step so the count is honest.

---

### Contrasting Cases

| Case | Natural input size | Why this measure | Tempting wrong choice |
| --- | --- | --- | --- |
| `total` on an array | $n$ = number of entries | work scales with how many entries there are to read | the *values* in the array |
| `countdown` on a number $N$ | $b$ = number of bits of $N$ | $b$ is what must be written down | $N$ itself |
| Checking a text for a letter | $n$ = number of characters | each character must be inspected | number of words |
| **Non-example:** stopwatch reading | not a size or a cost | depends on the machine, not the algorithm | treating seconds as $T(n)$ |

**What varies:** the size measure changes with the kind of input, whether entries, bits, or characters. **What stays fixed:** the size measure counts how much must be written down, and $T$ counts primitive steps as a function of it.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words: what makes an operation "primitive", and why is $T(n)$ a better description of an algorithm than seconds on your laptop?
>
> > [!check]- Answer & Why  
> > A primitive operation is one from a fixed menu whose cost doesn't grow with the input, and we charge it 1. $T(n)$ counts these steps, which depends only on the algorithm. Seconds equal steps × seconds-per-step, and the second factor belongs to the machine, so seconds mix two things and can't be compared across machines.

> [!question] 2. Discrimination  
> For each, say what the input size should be and whether it is the value: (a) an array of 500 temperatures, (b) the integer $N = 10^{12}$, (c) a sentence of 80 characters.
>
> > [!check]- Answer & Why  
> > (a) $n = 500$ entries. (b) $b = \lfloor \log_2 10^{12}\rfloor + 1 = 40$ bits, not $10^{12}$, because $2^{39} \le 10^{12} < 2^{40}$. (c) $n = 80$ characters. Only the integer case tempts you to use the value, and the value is not what is written down.

> [!question] 3. Novel transfer: count steps
>
> 
>
```
def label(A, n):
    z = 0              # 1
    i = 0              # 2
    while i < n:       # 3
        A[i] = z       # 4
        z = z + 1      # 5
        i = i + 1      # 6
    return z           # 7
```
>
> Using our convention (each executed assignment line, each loop test, and the return count 1), find $T(n)$. Then, if a machine does $10^8$ steps per second, how long does $n = 10^6$ take?
>
> > [!check]- Answer & Why  
> > Per entry: one test and three body lines, which is 4 steps. Overhead: 2 initial assignments, 1 failing test, and 1 return, which is 4. So $T(n) = 4n + 4$. Check: $n=0$ gives 4 steps ✓. For $n=10^6$, $T = 4{,}000{,}004$ steps, and $4{,}000{,}004 / 10^8 \approx 0.04$ s. The step count is machine-independent, and dividing by a speed gives the machine-dependent time.

> [!question] 4. Novel transfer: size of a number input  
> A program takes a number $M$ and runs a loop whose body executes exactly $M$ times, each time costing 3 steps. For $M$ with $b$ bits, give a lower bound on steps in terms of $b$ and say what happens when one bit is added.
>
> > [!check]- Answer & Why  
> > $M \ge 2^{b-1}$, so steps are at least $3\cdot 2^{b-1}$. Adding one bit at least doubles the smallest possible $M$, so it doubles that lower bound. Cost grows with the *value*, which is exponential in the size $b$.

> [!question] 5. Spiral link: logarithms  
> Halve 1000 repeatedly (rounding down) until you reach 1. How many halvings is that, and how does it relate to the number of bits of 1000?
>
> > [!check]- Answer & Why  
> > $1000 \to 500 \to 250 \to 125 \to 62 \to 31 \to 15 \to 7 \to 3 \to 1$ is **9 halvings**, matching $\lfloor \log_2 1000 \rfloor = 9$ (since $2^9=512 \le 1000 < 1024$). The number of bits is that count plus one, so **10 bits**. Each halving removes the last binary digit.

---

### Retention Anchors

- **Primitive operation:** one step from a short fixed menu, charged 1, valid only while it doesn't grow with the data.
- **Input size $n$:** how much there is to write down. Use entries for arrays, characters for text, and **bits** for numbers: $b = \lfloor \log_2 N \rfloor + 1$.
- **$T(n)$:** the number of primitive steps as a function of size. It belongs to the algorithm.
- **Causal edges:** seconds = steps × seconds-per-step, so $T(n)$ isolates the algorithm's part. Each extra bit doubles a number's value, so cost in terms of value can be exponential in size.
- **Refuted:** "running time is seconds on my machine" and "the size of a number is its value".
- **Worked results:** `total` has $T(n) = 3n+4$ and `zero_fill` has $T(n) = 3n+3$. Both counts are conventions-dependent, so state the convention.
