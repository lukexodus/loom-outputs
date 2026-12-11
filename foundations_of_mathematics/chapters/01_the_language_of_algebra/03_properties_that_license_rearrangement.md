## Properties That License Rearrangement

### Advance Organizer

**Where you are:** Chapter 1, The Language of Algebra. In an expression tree, the operation at the top joins either **terms** (added parts) or **factors** (multiplied parts).

**Problem solved:** You often want to move parts of an expression around to make it easier. Some moves keep the value and others silently change it. This unit tells you which is which.

**Words used here:**

- A **property** is a rule about an operation that holds no matter which numbers you put in.
- To **reorder** is to change which part comes first.
- To **regroup** is to move parentheses, which changes which pair you combine first.
- A property **licenses** a move when it gives you permission to make it without changing the value.

Algebra, and later calculus, depends on making these moves correctly.

> [!question] Entry Prediction  
> Without calculating first, decide which changes keep the value the same. Say why you think so.
>
> - **A.** $6 + 9$ becomes $9 + 6$
> - **B.** $9 - 6$ becomes $6 - 9$
> - **C.** $(16 \div 4) \div 2$ becomes $16 \div (4 \div 2)$
> - **D.** $(2 \cdot 5) \cdot 7$ becomes $2 \cdot (5 \cdot 7)$

> [!check]- Answer & Why  
> **A and D keep the value. B and C change it.**
>
> - A: both give $15$. Joining two amounts gives the same total either way.
> - B: $3$ becomes $-3$. In subtraction, each position has a different job: starting amount versus amount removed.
> - C: $2$ becomes $8$. Regrouping changed what you divide by, from $2$ at the last step to the result of $4 \div 2$.
> - D: both give $70$. You are multiplying the same three factors, only pairing them differently.

### Concrete-to-Abstract Model

#### Concrete: two different kinds of change

**Changing the order.** On the number line, start at $0$.

- $5 + (-3)$: move right $5$, then left $3$. You land on $2$.
- $(-3) + 5$: move left $3$, then right $5$. You land on $2$.

**Changing the grouping.** There are $2$ shelves, each shelf holds $3$ boxes, and each box holds $4$ snacks.

- Count boxes first: $(2 \cdot 3) \cdot 4 = 6 \cdot 4 = 24$
- Count snacks per shelf first: $2 \cdot (3 \cdot 4) = 2 \cdot 12 = 24$

The same snacks get counted, so the total cannot change.

#### Representational: what happens to the tree

```mermaid
flowchart TB
  subgraph COMM["Commutative: the two branches trade places"]
    direction LR
    subgraph C1["2 + 5"]
      P1(("+")) --> L1["2"]
      P1 --> R1["5"]
    end
    subgraph C2["5 + 2"]
      P2(("+")) --> L2["5"]
      P2 --> R2["2"]
    end
    C1 -- "reorder" --> C2
  end
  subgraph ASSOC["Associative: the tree changes shape, number order stays"]
    direction LR
    subgraph A1["(2 + 5) + 8"]
      T1(("+")) --> I1(("+"))
      T1 --> c1["8"]
      I1 --> a1["2"]
      I1 --> b1["5"]
    end
    subgraph A2["2 + (5 + 8)"]
      T2(("+")) --> a2["2"]
      T2 --> I2(("+"))
      I2 --> b2["5"]
      I2 --> c2["8"]
    end
    A1 -- "regroup" --> A2
  end
```

#### Abstract: the four properties

The letters stand for unspecified numbers.

| Property | What it permits | Addition | Multiplication |
| --- | --- | --- | --- |
| **Commutative** | Change the order | $a + b = b + a$ | $a \cdot b = b \cdot a$ |
| **Associative** | Change the grouping | $(a+b)+c = a+(b+c)$ | $(a \cdot b)\cdot c = a \cdot (b \cdot c)$ |
| **Identity** | A number that changes nothing | $a + 0 = a$ | $a \cdot 1 = a$ |
| **Inverse** | A partner that gets you back to the identity | $a + (-a) = 0$ | $a \cdot \frac{1}{a} = 1$, if $a \neq 0$ |

- The **additive inverse** of a number is its **opposite**. The inverse of $7$ is $-7$.
- The **multiplicative inverse** is its **reciprocal**. The inverse of $\frac{2}{3}$ is $\frac{3}{2}$.
- $0$ has no reciprocal, because $0$ times any number is $0$, never $1$.
- You have used the identity $1$ before: making an equivalent fraction means multiplying by a form of $1$, such as $\frac{4}{4}$.

The pictures above show why order and grouping do not matter for counting amounts. These properties also hold for negative numbers and fractions, and we treat them as basic rules of arithmetic.

**The invariant** (the thing that stays fixed): a licensed move may change how an expression *looks*, but never its *value*.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a sum

Evaluate $38 + 57 - 38 + 43$.

The $38$ and the subtracted $38$ could cancel, but they are not next to each other.

1. **Rewrite subtraction as adding the opposite.** This turns every part into a term of a sum, where the addition properties apply.

   $$
   38 + 57 + (-38) + 43
   $$
2. **Associative.** Left-to-right order means $((38 + 57) + (-38)) + 43$. Regroup so that $57$ and $-38$ are paired.

   $$
   (38 + (57 + (-38))) + 43
   $$
3. **Commutative.** Swap the two numbers inside that pair.

   $$
   (38 + ((-38) + 57)) + 43
   $$
4. **Associative.** Regroup so the opposites are paired.

   $$
   ((38 + (-38)) + 57) + 43
   $$
5. **Inverse.** Opposites add to $0$.

   $$
   (0 + 57) + 43
   $$
6. **Identity.** Adding $0$ changes nothing.

   $$
   57 + 43 = 100
   $$

**Check by going left to right:** $38 + 57 = 95$, then $95 - 38 = 57$, then $57 + 43 = 100$.

**What this buys you:** since addition is both commutative and associative, you may take the terms of a sum in any order and any grouping. The same is true for the factors of a product. You can now do steps 2 to 4 in one move, as long as you know which two properties allow it.

#### Faded example: a product

Evaluate $\frac{5}{8} \cdot 13 \div \frac{5}{8}$.

1. **Rewrite division as multiplication by the reciprocal:** $\frac{5}{8} \cdot 13 \cdot \frac{8}{5}$
2. **Commutative:** $13 \cdot \frac{5}{8} \cdot \frac{8}{5}$

> [!question] Your steps  
> 3. Which property lets you multiply $\frac{5}{8} \cdot \frac{8}{5}$ before involving the $13$?  
> 4. What is that product, and which property tells you?  
> 5. What is the final value, and which property gives it?

> [!check]- Answer & Why  
> 3. **Associative.** Left to right would pair $13$ with $\frac{5}{8}$ first. Regrouping gives $13 \cdot \left(\frac{5}{8} \cdot \frac{8}{5}\right)$.  
> 4. **$1$, by the inverse property.** A number times its reciprocal is $1$: $\frac{40}{40} = 1$.  
> 5. **$13$, by the identity property.** Multiplying by $1$ changes nothing.

#### Repair 1: "I can reorder or regroup subtraction and division too"

You can't. One pair of unequal results is enough to withdraw the permission.

| Operation | Move tried | Before | After |
| --- | --- | --- | --- |
| Subtraction | reorder | $8 - 3 = 5$ | $3 - 8 = -5$ |
| Subtraction | regroup | $(10 - 4) - 3 = 3$ | $10 - (4 - 3) = 9$ |
| Division | reorder | $12 \div 3 = 4$ | $3 \div 12 = \frac{1}{4}$ |
| Division | regroup | $(24 \div 4) \div 2 = 3$ | $24 \div (4 \div 2) = 12$ |

A single *match* is not enough to grant permission. Swapping works for $5 - 5$ only because both numbers happen to be equal.

**The fix is to convert first, then rearrange.**

- $8 - 3$ becomes $8 + (-3)$, which can be reordered to $(-3) + 8$. Both equal $5$. The negative sign travels with the $3$.
- $12 \div 3$ becomes $12 \cdot \frac{1}{3}$, which can be reordered to $\frac{1}{3} \cdot 12$. Both equal $4$. The reciprocal travels as one factor.

Subtraction and division also lack a full identity. $7 - 0 = 7$, but $0 - 7 = -7$. Likewise $7 \div 1 = 7$, but $1 \div 7 = \frac{1}{7}$.

#### Repair 2: "Commutative and associative mean the same thing"

| Question to ask | Commutative | Associative |
| --- | --- | --- |
| Did the numbers change places? | Yes | No |
| Did the parentheses move? | Not needed | Yes |
| How many numbers are needed to see it? | Two | Three |

Also, associative regrouping stays within **one** operation. It does not apply across a mix of addition and multiplication: $(2 + 3) \cdot 4 = 20$, but $2 + (3 \cdot 4) = 14$.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the error  
> A classmate says: "$15 - 6 - 4$ equals $15 - (6 - 4)$, because grouping doesn't matter." Explain what went wrong and give a licensed way to group.

> [!check]- Answer & Why  
> The original is $(15 - 6) - 4 = 5$. The classmate's version is $15 - 2 = 13$.
>
> The associative property belongs to addition and multiplication, not subtraction. Moving the parentheses turned "remove $4$" into "remove $4$ less."
>
> Licensed route: write $15 + (-6) + (-4)$. By the associative property, this equals $15 + ((-6) + (-4)) = 15 + (-10) = 5$.

> [!question] 2. Use the properties  
> Compute $4 \cdot 17 \cdot 25$ mentally and name each property you use.

> [!check]- Answer & Why
>
> - **Commutative:** swap $17$ and $25$ to get $4 \cdot 25 \cdot 17$. (The associative property is what lets you treat $17 \cdot 25$ as a pair before swapping.)
> - **Associative:** group $(4 \cdot 25) \cdot 17$.
> - Result: $100 \cdot 17 = 1700$.
>
> This works because all three numbers are factors of one product.

> [!question] 3. A new operation  
> Define $a \star b = (a + b) \div 2$, the number halfway between $a$ and $b$. Is $\star$ commutative? Is it associative? Test with $2$, $6$ and $10$, and explain.

> [!check]- Answer & Why  
> **Commutative: yes.** $a \star b$ is $(a+b) \div 2$ and $b \star a$ is $(b+a) \div 2$. The sums inside are equal because addition is commutative.
>
> **Associative: no.**
>
> - $(2 \star 6) \star 10 = 4 \star 10 = 7$
> - $2 \star (6 \star 10) = 2 \star 8 = 5$
>
> Whichever number joins last gets half of the final weight, while the first two share the other half. So grouping matters. An operation can be commutative without being associative, which shows they are separate properties.

### Retention Anchors

**Core ideas**

- **Commutative:** order changes, value stays.
- **Associative:** grouping changes, value stays.
- **Identity:** $0$ for addition, $1$ for multiplication.
- **Inverse:** opposite for addition, reciprocal for multiplication.

**Cause and effect**

- Inverses combine to give an identity, and the identity then drops out. This is why cancelling works.
- Commutative and associative together let you reorder and regroup a whole sum or a whole product.
- Rewriting $-$ as adding the opposite, and $\div$ as multiplying by the reciprocal, makes these properties available.

**Limits**

- Subtraction and division are neither commutative nor associative.
- $0$ has no reciprocal.
- Regrouping does not cross between addition and multiplication.
- One mismatch rules a move out. One match does not rule it in.
