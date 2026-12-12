## Clock arithmetic and one-way operations

### Advance Organizer

**Where this sits.** You are in the foundations chapter, where we build the tools for reading bytes and following them across the machine boundary. This unit adds one last tool, and it is a mathematical one: arithmetic that wraps around.

**What you already have.**

- A byte holds 8 bits, so it has $2^8 = 256$ possible values.
- XOR with a key can be undone by XORing with the same key again.
- Whole-number arithmetic with small exponents is something you can do by hand.

**The problem this unit solves.** Later in the course, two programs that have never met will need to agree on a shared secret while anyone can read what they send. XOR with a key cannot do this alone, because it only works when both sides already hold the key. We need an operation that is quick to run forward but practically impossible to run backward. This unit builds that operation using only remainders.

> [!question] Entry Prediction  
> A computer has a public recipe: *take a number $g$, multiply it by itself $x$ times, and keep only the remainder after dividing by a huge number $p$*. Suppose $x$ and $p$ each have about 600 binary digits.
>
> **Prediction:** Which is easier for the computer?  
> (A) Given $g$, $x$, and $p$, produce the result.  
> (B) Given $g$, $p$, and the result, recover $x$.
>
> Commit to A or B and give one sentence of reasoning before opening the answer.
>
> > [!check]- Answer & Why  
> > **A is far easier.** Going forward takes a few hundred small steps, as you will see below. Going backward, no known shortcut recovers $x$, so a program is reduced to trying exponents. For a 600-bit $x$ the number of candidates is astronomically large. If you reasoned "the recipe is public, so reversing it must be easy", this unit corrects that idea.

### Concrete-to-Abstract Model

**Concrete case: the clock.** On a 12-hour clock, 10 o'clock plus 5 hours is 3 o'clock, not 15. The clock *wraps*. After 12 it starts again.

**Representational step.** We write this as a remainder:

$$
a \bmod n = \text{the remainder when } a \text{ is divided by } n
$$

The result is always one of $0, 1, \dots, n-1$. So $15 \bmod 12 = 3$, and $24 \bmod 12 = 0$ (a clock's "12" plays the role of 0).

**You have already met wraparound.** A single byte holds values $0$ to $255$, so adding $200 + 100$ in one byte gives $300 \bmod 256 = 44$. A byte is clock arithmetic with $n = 256$.

| Expression | Work | Result |
| --- | --- | --- |
| $17 \bmod 5$ | $17 = 3 \cdot 5 + 2$ | 2 |
| $40 \bmod 8$ | $40 = 5 \cdot 8 + 0$ | 0 |
| $200 + 100 \bmod 256$ | $300 = 1 \cdot 256 + 44$ | 44 |

**Abstract invariant.** Wrapping can be done at any moment without changing the final remainder:

$$
(a \cdot b) \bmod n = \big((a \bmod n)\cdot(b \bmod n)\big) \bmod n
$$

Check with small numbers: $12 \cdot 9 = 108$ and $108 \bmod 7 = 3$. Wrapping first gives $(12 \bmod 7)=5$ and $(9 \bmod 7)=2$, so $5 \cdot 2 = 10$ and $10 \bmod 7 = 3$. ✓

**Modular exponentiation** means computing $g^x \bmod p$: multiply $g$ by itself $x$ times, wrapping at modulus $p$. The invariant above lets you wrap after *every* multiplication, so numbers never grow past $p$.

The diagram shows the shape of the asymmetry, using the chain from the next section:

```mermaid
flowchart LR
  A["5^1 = 5"] -->|"x5, wrap mod 23"| B["5^2 = 2"]
  B -->|"x5, wrap"| C["5^3 = 10"]
  C -->|"x5, wrap"| D["5^4 = 4"]
  D -->|"x5, wrap"| E["5^5 = 20"]
  E -->|"x5, wrap"| F["5^6 = 8"]
  F -.->|"given only 8: which exponent? must search"| A
```

Solid arrows are cheap, mechanical steps. The dashed arrow is the reverse question, and nothing in the chain tells you where to start.

### Worked -> Faded Practice + Misconception Repair

**Worked example: compute $5^6 \bmod 23$.** Multiply by 5 once per step, wrapping at 23 each time.

1. $5^1 = 5$. This is already below 23, so no wrap is needed.
2. $5^2 = 25$. Since $25 = 1\cdot 23 + 2$, it wraps to **2**.
3. Multiply the *wrapped* value: $2 \cdot 5 = 10$. This is below 23, so $5^3 \to$ **10**.
4. $10 \cdot 5 = 50$. Since $50 = 2 \cdot 23 + 4$, $5^4 \to$ **4**.
5. $4 \cdot 5 = 20$. This is below 23, so $5^5 \to$ **20**.
6. $20 \cdot 5 = 100$. Since $100 = 4\cdot 23 + 8$, $5^6 \to$ **8**.

**Check.** $5^6 = 15625$ and $15625 = 679 \cdot 23 + 8$. ✓ The answer is **8**.

**Why this scales: squaring.** To get $5^8$, you do not need 8 multiplications. Take $5^2 = 2$, then $2^2 = 4$ (that is $5^4$), then $4^2 = 16$ (that is $5^8$). Three squarings replaced eight multiplications. Each squaring *doubles* the exponent, so an exponent with $k$ binary digits needs only about $k$ squarings, plus at most about $k$ extra multiplications to combine them. A 600-bit exponent therefore costs roughly a thousand small steps. [Confirmed]

> [!question] Faded step: compute $3^5 \bmod 7$  
> Steps 1 and 2 are done for you: $3^1 = 3$, and $3^2 = 9$, which wraps to $9 - 7 = 2$.  
> Finish steps 3, 4, and 5, **wrapping after every multiplication**, and state the result.
>
> > [!check]- Answer & Why
> >
> > - Step 3: $2 \cdot 3 = 6$, which is below 7, so $3^3 \to 6$.
> > - Step 4: $6 \cdot 3 = 18$ and $18 = 2\cdot 7 + 4$, so $3^4 \to 4$.
> > - Step 5: $4 \cdot 3 = 12$ and $12 = 1\cdot 7 + 5$, so $3^5 \to \mathbf{5}$.
> >
> > Check: $3^5 = 243$ and $243 = 34 \cdot 7 + 5$. ✓ Each step multiplies the *wrapped* value, which is why every number stays under 7.

**Misconception repair 1: "Modular arithmetic is normal arithmetic plus one remainder at the end."**  
Both routes give the same answer, so this is not a wrong *result*. It is a wrong *model*. The invariant above says wrapping at every step is always allowed, and at scale it is the only workable way. With $g^x$ and a 600-bit $x$, the un-wrapped number would have a length comparable to $x$ times the size of $g$, far more digits than any machine can store. Wrapping keeps every intermediate value below $p$.

**Misconception repair 2: "One-way means the method is secret."**  
Everything here is public: $g$, $p$, and the recipe. One-way means that even knowing all of it, you cannot practically run it backward. Here is the reverse question at toy size: given $5^x \bmod 23 = 8$, find $x$. You can list the chain above and read off $x = 6$. That works only because there are just 22 exponents to try.

**Why the reverse gets hard.** The only general method we can state at this level is trying exponents one by one. The number of candidates grows with $p$, and for a 600-bit $p$ it is around $2^{600}$. Reuse your delay arithmetic, time $=$ size $/$ rate. Even a *tiny* search of $2^{64} \approx 1.8 \times 10^{19}$ guesses at $10^{9}$ guesses per second takes

$$
\frac{1.8\times10^{19}}{10^{9}\ \text{per s}} \approx 1.8\times10^{10}\ \text{s} \approx 585\ \text{years.}
$$

Each extra bit of search space doubles the time.

**Honest limits.** [Confirmed] Nobody has *proven* that reversing modular exponentiation (the "discrete logarithm" problem) is hard. [Inference] Its hardness at large sizes is a well-tested belief, because decades of effort have found no practical method.

### Reversible mixing vs one-way

| Property | XOR with a key | Modular exponentiation |
| --- | --- | --- |
| Forward cost | One XOR per bit | About $k$ squarings for a $k$-bit exponent |
| Undo with the key | $a \oplus k \oplus k = a$ | Not applicable: there is no "undo key" |
| Undo from the output alone | Easy if you know $k$ | Believed infeasible at large $p$ |
| Information destroyed? | None | Wrapping discards the "how many laps" information |

> [!question] Exit Check (Production & Transfer)  
> **Part 1, causal explanation.** In two or three sentences, explain why computing $g^x \bmod p$ stays cheap as $x$ grows, while recovering $x$ from the result does not.
>
> **Part 2, novel application.** Compute $2^{10} \bmod 11$ using squaring. Hint: $10 = 8 + 2$, so combine $2^8$ and $2^2$. Wrap after every step.
>
> **Part 3, transfer.** A teammate says: "Our scheme is one-way, so we can keep the formula secret and publish the outputs." Name what is wrong with the claim.
>
> > [!check]- Answer & Why  
> > **Part 1.** Each squaring doubles the exponent and wrapping keeps every number below $p$, so the work grows with the number of *binary digits* of $x$, which is only hundreds of steps. The reverse has no known shortcut, so it falls back to searching a space whose size doubles with every extra bit, and that is out of reach at large sizes.
> >
> > **Part 2.** $2^2 = 4$. Then $2^4 = 4^2 = 16$ and $16 \bmod 11 = 5$. Then $2^8 = 5^2 = 25$ and $25 \bmod 11 = 3$. Finally $2^{10} = 2^8 \cdot 2^2 = 3 \cdot 4 = 12$ and $12 \bmod 11 = \mathbf{1}$. Check: $2^{10} = 1024 = 93\cdot 11 + 1$. ✓
> >
> > **Part 3.** One-way describes *difficulty of inversion*, not secrecy. The formula is meant to be public. The believed safety comes from the size of the search, and a secret formula adds nothing to it. Safety that rests on hiding the method breaks as soon as the method leaks.

### Retention Anchors

- **Core primitives.**
  - $a \bmod n$ is the remainder, always in $0..n-1$.
  - Wrapping is consistent: $(a\cdot b) \bmod n = ((a \bmod n)(b \bmod n)) \bmod n$.
  - $g^x \bmod p$ is computed by repeated squaring, in about as many steps as $x$ has bits.
- **Causal edges.**
  - Wrapping at every step keeps numbers small, so the forward cost stays low.
  - The reverse question has no known shortcut, so it becomes a huge search.
  - XOR is undone by repeating it with the key. Modular exponentiation has no such key.
- **Boundary conditions.**
  - Small $p$ is trivially reversible, because you can list every power, as with 23 above.
  - Hardness at large sizes is believed and not proven.
  - "One-way" means *infeasible to invert even with the algorithm public*. It does not mean *secret*.
- **Spiral link.** Reverse-search cost follows the same time $=$ size $/$ rate equation as delay arithmetic, with guesses in place of bits.
