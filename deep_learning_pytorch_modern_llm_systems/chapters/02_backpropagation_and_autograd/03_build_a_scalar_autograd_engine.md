## Build a Scalar Autograd Engine

### Advance Organizer

**Goal.** From a blank file, write a small Python class that does your hand backpropagation for you, for addition, multiplication and powers.

Three words first:

- A **scalar** is one single number.
- **Autograd** means the program computes gradients automatically.
- An **engine** is the code that does that work.

**When this applies.** You have one output number built from input numbers using $+$, $\times$ and powers, and you want the derivative of the output with respect to every input.

**Refreshers.**

- *Reverse-mode accumulation by hand (ch02.it02):* start at the output with gradient 1, walk backward, multiply each local derivative by the upstream gradient, and add the results where paths meet.
- *Classes and objects (ch00.it02):* a class is a blueprint, and each object made from it keeps its own state in `self`.

**Python you will need**

| Syntax | Meaning |
| --- | --- |
| `x + y`, `x * y`, `x ** n` | On your own objects, Python calls `x.__add__(y)`, `x.__mul__(y)`, `x.__pow__(n)`. Like `__call__`, you define what happens. |
| `(self, other)`, `(self,)` | A tuple, which is a fixed list. A one-item tuple needs the comma. |
| `lambda: None` | A tiny function with no arguments that does nothing. |
| `set()` | A collection for asking "have I seen this object already?" |
| `reversed(items)` | Walks a list from the end to the start. |

> [!question] Entry Prediction  
> Let $a=2$, $b=-3$, and $L=(a\cdot b+a)^2$. Notice that $a$ is used **twice**.
>
> 1. What is $\partial L/\partial a$?
> 2. A program stores each backward contribution with `a.grad = contribution`. What goes wrong?

> [!check]- Answer & Why
>
> 1. $\partial L/\partial a = 16$. There are two paths from $a$ to $L$. The direct addition contributes $-8$, and the path through $a\cdot b$ contributes $24$. Their sum is $16$.
> 2. `=` keeps only whichever contribution was written **last**. You would get $24$ or $-8$, depending on the order. Each path is part of the total effect of $a$, so contributions must be added with `+=`.

---

### Conceptual Why + Worked Example

#### Step 0: Do it by hand

Name every intermediate result: $c=a\cdot b$, then $d=c+a$, then $L=d^2$.

```mermaid
flowchart LR
    a["a: data 2, grad 16"] -->|"times"| c["c = a*b: data -6, grad -8"]
    b["b: data -3, grad -16"] -->|"times"| c
    c -->|"plus"| d["d = c+a: data -4, grad -8"]
    a -->|"plus (second use of a)"| d
    d -->|"power 2"| L["L: data 16, grad 1"]
```

Arrows show the **forward** direction (computing values). Gradients travel against the arrows.

| Backward step | What gets added | `a.grad` | `b.grad` | `c.grad` | `d.grad` |
| --- | --- | --- | --- | --- | --- |
| Start: set `L.grad = 1` | nothing yet | 0 | 0 | 0 | 0 |
| Process `L` | $d$: $2(-4)\cdot 1=-8$ | 0 | 0 | 0 | −8 |
| Process `d` | $c$: $+(-8)$, $a$: $+(-8)$ | −8 | 0 | −8 | −8 |
| Process `c` | $a$: $(-3)(-8)=24$, $b$: $(2)(-8)=-16$ | **16** | **−16** | −8 | −8 |

**Independent check with algebra:** $L=a^2(b+1)^2$, so $\partial L/\partial a = 2a(b+1)^2 = 16$ and $\partial L/\partial b = 2a^2(b+1) = -16$. Both match.

The engine needs three ideas to reproduce this table.

#### Idea 1: A node stores its data and its grad

Each box in the diagram becomes one object, called a **node**.

```python
class Value:
    def __init__(self, data, inputs=()):
        self.data = data                 # the number, known going forward
        self.grad = 0.0                  # d(output)/d(this node), a running total
        self.inputs = inputs             # the nodes this one was computed from
        self._backward = lambda: None    # how to pass grad to those inputs
```

`grad` starts at zero because it is a sum, and a sum with no terms yet is zero. Input nodes such as `a` and `b` were not computed from anything, so their `_backward` does nothing.

#### Idea 2: A closure remembers its inputs

When the program computes `c = a * b`, it knows which operation happened and which nodes went in. It does **not** yet know `c.grad`, because the rest of the expression has not been built. So we save instructions to run later.

A **closure** is a function defined inside another function that keeps access to the outer function's variables, even after the outer function has returned.

```python
def make_adder(k):
    def add_k(x):
        return x + k      # k comes from the surrounding call
    return add_k          # return the function itself, without running it

add3 = make_adder(3)
add10 = make_adder(10)
assert add3(1) == 4       # this one remembers k = 3
assert add10(1) == 11     # this one remembers k = 10
```

Multiplication uses the same pattern:

```python
def __mul__(self, other):
    out = Value(self.data * other.data, (self, other))   # forward
    def _backward():                                     # remembers self, other, out
        self.grad += other.data * out.grad               # local times upstream
        other.grad += self.data * out.grad
    out._backward = _backward                            # store it, do not call it
    return out
```

All three operations differ only in the value and the local derivative:

| Operation | Forward value | Local derivative | Added to each input's grad |
| --- | --- | --- | --- |
| $u+v$ | $u+v$ | 1 and 1 | `out.grad` to both |
| $u\cdot v$ | $uv$ | $v$ and $u$ | `v.data * out.grad` to $u$, `u.data * out.grad` to $v$ |
| $u^n$ ($n$ a fixed number) | $u^n$ | $nu^{n-1}$ | `n * u.data**(n-1) * out.grad` |

**Why `=` fails, in its smallest form.** For `y = x * x`, `self` and `other` are the *same object*. With `=`, the second line overwrites the first and you get $x$. With `+=`, the two lines add to $2x$, which is correct.

#### Idea 3: Reverse topological traversal

Every node has a `_backward`. In what order should they run?

> [!question] Predict: does "visit every node once" suffice?  
> In the worked example, run `c._backward()` **before** `d._backward()`. Every node still runs exactly once. What are `a.grad` and `b.grad` at the end?

> [!check]- Answer & Why  
> `a.grad = -8` and `b.grad = 0`, both wrong.
>
> When `c` runs first, `c.grad` is still 0, so it sends zeros to `a` and `b`. Then `d` delivers $-8$ to `c`, but `c` has already run and never forwards it. A node may pass its gradient back only **after it has received all of it**.

In a **topological order**, every node appears after its inputs. Read that list **backward** and every node appears before its inputs. So all users of a node run before the node itself does. This is **reverse topological traversal**.

To build the list we use **recursion**, which means a function that calls itself. The rule is: first list all of a node's inputs, then list the node.

```python
def backward(self):
    order, visited = [], set()
    def visit(node):                    # also a closure: it uses order and visited
        if node not in visited:
            visited.add(node)
            for source in node.inputs:
                visit(source)           # inputs first
            order.append(node)          # then the node
    visit(self)
    self.grad = 1.0                     # starting value: dL/dL = 1
    for node in reversed(order):        # output first
        node._backward()
```

For our graph, `order` is `[a, b, c, d, L]`, so the backward run is `L, d, c, b, a`. The second time `visit` reaches `a`, the `visited` set skips it.

#### The complete file

Save this as `engine.py` and run it. No output means every test passed.

```python
class Value:
    """One node of the graph: a single number and its gradient."""

    def __init__(self, data, inputs=()):
        self.data = data
        self.grad = 0.0
        self.inputs = inputs
        self._backward = lambda: None

    def __add__(self, other):
        out = Value(self.data + other.data, (self, other))
        def _backward():
            self.grad += out.grad        # local derivative is 1
            other.grad += out.grad
        out._backward = _backward
        return out

    def __mul__(self, other):
        out = Value(self.data * other.data, (self, other))
        def _backward():
            self.grad += other.data * out.grad
            other.grad += self.data * out.grad
        out._backward = _backward
        return out

    def __pow__(self, n):                # n is a plain number, not a Value
        out = Value(self.data ** n, (self,))
        def _backward():
            self.grad += n * self.data ** (n - 1) * out.grad
        out._backward = _backward
        return out

    def backward(self):
        order, visited = [], set()
        def visit(node):
            if node not in visited:
                visited.add(node)
                for source in node.inputs:
                    visit(source)
                order.append(node)
        visit(self)
        self.grad = 1.0
        for node in reversed(order):
            node._backward()

# Self-test against the hand table
a, b = Value(2.0), Value(-3.0)
L = (a * b + a) ** 2
L.backward()
assert L.data == 16.0
assert a.grad == 16.0
assert b.grad == -16.0

# Same node used twice by one operation
x = Value(3.0)
y = x * x
y.backward()
assert x.grad == 6.0
```

---

### Faded Example

New expression: $x=3$, $y=2$, with $q=x\cdot y$, then $r=q+x$, then $L=r\cdot y$.

> [!question] Part A: Finish the trace  
> Forward values are $q=6$, $r=9$, $L=18$.
>
| Backward step | Contributions | `x.grad` | `y.grad` |
| --- | --- | --- | --- |
| Start: `L.grad = 1` | none | 0 | 0 |
| Process `L` | `r` gets 2, `y` gets 9 | 0 | 9 |
| Process `r` | ___ | ___ | ___ |
| Process `q` | ___ | ___ | ___ |

> [!check]- Answer & Why
>
| Backward step | Contributions | `x.grad` | `y.grad` |
| --- | --- | --- | --- |
| Process `r` | `q` gets 2, `x` gets 2 | 2 | 9 |
| Process `q` | `x` gets $y\cdot 2=4$, `y` gets $x\cdot 2=6$ | **6** | **15** |
>
> Addition copies the upstream gradient to both inputs. Multiplication sends each input the *other* input's value times the upstream gradient. Algebra agrees: $L=xy^2+xy$, so $\partial L/\partial x=y^2+y=6$ and $\partial L/\partial y=2xy+x=15$.

> [!question] Part B: Fill the five blanks
>
> 
>
```python
def __mul__(self, other):
    out = Value(self.data * other.data, (self, other))
    def _backward():
        self.grad  ______          # 1
        other.grad ______          # 2
    out._backward = ______         # 3
    return out

# end of backward(), after visit(self)
self.grad = ______                 # 4
for node in ______:                # 5
    node._backward()
```

> [!check]- Answer & Why
>
> 1. `+= other.data * out.grad`. The derivative of $uv$ with respect to $u$ is $v$.
> 2. `+= self.data * out.grad`. The same rule for the other input.
> 3. `_backward`, **without parentheses**. Writing `_backward()` runs it immediately, while `out.grad` is still 0, and stores its return value `None`. A later `backward()` then fails with `TypeError: 'NoneType' object is not callable`.
> 4. `1.0`. Here `=` is correct because this sets the starting value and is not one path's contribution.
> 5. `reversed(order)`. A node must run after every node that uses it.

---

### Boundary Conditions & Failure Modes

#### Very deep graphs break recursive traversal

Each unfinished `visit` call waits for the next one, and Python limits how many calls can wait at once. The default limit is 1000, and some notebook environments raise it to 3000.

```python
x = Value(1.0)
total = x
for _ in range(10_000):
    total = total + x     # forward is fine: this is just a loop
total.backward()          # RecursionError with the recursive version
```

The math is fine; the traversal method is the problem. The fix is to keep your own to-do list, called a **stack**: you `append` to the end and `pop` from the end. Replace `backward` inside the class with:

```python
def backward(self):
    order, visited = [], set()
    todo = [(self, False)]              # (node, have its inputs been handled?)
    while todo:                         # repeat until the list is empty
        node, inputs_done = todo.pop()
        if inputs_done:
            order.append(node)
        elif node not in visited:
            visited.add(node)
            todo.append((node, True))   # come back to this node later
            for source in node.inputs:
                todo.append((source, False))  # handle these first
    self.grad = 1.0
    for node in reversed(order):
        node._backward()
```

With this version the example runs, and `x.grad` is `10001.0`. Raising the recursion limit only postpones the failure and can crash Python.

#### Other limits of this engine

| Situation | What happens | What to do |
| --- | --- | --- |
| `x * 3` | `AttributeError`, since `3` has no `.data` | Write `x * Value(3.0)` |
| `3 * x` | `TypeError`, since we defined no reversed multiply | Write `Value(3.0) * x` |
| `x ** y` with `y` a `Value` | `TypeError` | Only fixed-number exponents are supported |
| `Value(0.0) ** 0.5`, then `backward()` | `ZeroDivisionError` | The slope is unbounded at 0 |
| Negative data with a fractional power | Python produces a complex number | Keep such inputs out |
| Calling `backward()` twice on one graph | Wrong totals | Build new `Value` objects, inputs included, then call once |
| Changing `.data` before `backward()` | The closure reads the new number, which no longer matches the forward result | Do not edit data in between |

---

### Exit Check (Unassisted Problem & Transfer)

Close this page before you start.

> [!question] Unassisted: build it from a blank file
>
> 1. Write `Value` with `+`, `*`, `**` and `backward()`.
> 2. Let $w=2$, $x=3$, $b=-1$, $y=1$. The model's prediction is $wx+b$, the target is $y$, and the loss is $(wx+b-y)^2+w^2$. Predict all four gradients **by hand**, then confirm them with `assert`. Express subtraction using only your three operations.
> 3. Take one gradient-descent step on $w$ and $b$ with learning rate $0.01$. Does the loss drop?

> [!check]- Answer & Why
>
> 
>
```python
w, x, b, y = Value(2.0), Value(3.0), Value(-1.0), Value(1.0)
error = w * x + b + y * Value(-1.0)
loss = error ** 2 + w ** 2
loss.backward()
assert loss.data == 20.0
assert w.grad == 28.0
assert x.grad == 16.0
assert b.grad == 8.0
assert y.grad == -8.0
```
>
> The error is 4, so the squared term passes back $2\cdot 4=8$. `w` receives $8\cdot 3=24$ through the prediction **plus** $2w=4$ through the penalty, giving 28. If you got 24 or 4, a contribution was overwritten or lost.
>
> The update gives $w=2-0.01(28)=1.72$ and $b=-1-0.01(8)=-1.08$. Rebuild the graph with new `Value` objects using these numbers. The loss is about $12.445$, down from $20$, because both parameters moved against their gradients.

> [!question] Transfer 1: add an operation you have not seen implemented  
> Add a method `exp(self)` that returns $e^{u}$ (use `math.exp`). Then predict `x.grad` for $L=\exp(x\cdot x + x\cdot(-2))$ at $x=2$.

> [!check]- Answer & Why
>
> 
>
```python
import math   # at the top of the file

# inside class Value
def exp(self):
    out = Value(math.exp(self.data), (self,))
    def _backward():
        self.grad += out.data * out.grad   # slope of exp(u) is exp(u)
    out._backward = _backward
    return out
```
>
> 
>
```python
x = Value(2.0)
L = (x * x + x * Value(-2.0)).exp()
L.backward()
assert L.data == 1.0
assert x.grad == 2.0
```
>
> The exponent is $4-4=0$, so $L=1$. By the chain rule, $1\cdot(2x-2)=2$. The traversal needed no change: a new operation only has to supply its value, its inputs and its local rule.

> [!question] Transfer 2: judge a different traversal order  
> A classmate processes nodes **closest to the output first**: the output, then its direct inputs from left to right, then their inputs, each node once. Test this on `x = Value(3.0)`, `k = Value(2.0)`, `m = x * x`, `p = m * k`, `L = m + p`. What `x.grad` and `k.grad` does it produce, and what are the correct values?

> [!check]- Answer & Why  
> The classmate's order is `L, m, p, x, k`. It gives `x.grad = 6` and `k.grad = 9`. The correct values are **18** and **9**, since $L=x^2(1+k)$.
>
> `m` runs when it has received only 1 from `L`. Afterward `p` adds 2 more to `m.grad`, but `m` never forwards it. Note that `k.grad` is still correct, so checking a single gradient could miss the bug. Distance from the output does not guarantee that all users of a node have run. Reverse topological order does.

**Pass mark:** you wrote the engine without looking, all your asserts pass, and you can explain both `+=` and the ordering rule in your own words. If not, redo the trace table in Step 0 and try again from a blank file.

---

### Retention Anchors

**Decision triggers**

- Adding a new operation? Write three things: the forward value, the inputs, and a closure holding the local rule.
- A gradient is too small or partly missing? Check for `=` where `+=` belongs, then check the traversal order.
- `RecursionError` on a long computation? Switch to the stack-based traversal.

**Invariants**

- `data` is filled in going forward; `grad` is filled in going backward.
- A node passes its gradient back only after **all** its users have contributed.
- The output starts with `grad = 1.0`; every other node starts at `0.0`.

**Error traps**

| Trap | Correction |
| --- | --- |
| "I can assign gradients with `=`." | Each use of a node is a separate path, so add with `+=`. |
| "Any order works if every node is visited." | Use reverse topological order. |
| `out._backward = _backward()` | Store the function; do not call it. |

**One-line recall:** record the graph going forward, store each local rule in a closure, then run the rules in reverse topological order, adding as you go.
