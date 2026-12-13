## Integer tools: floor, ceiling, remainder, binary

### Advance Organizer

**Where this sits.** This is the fifth unit of Chapter 0, the foundations chapter. Later chapters constantly split a pile of $n$ things into groups, halve a list, and count how many switches it takes to name every item. All three need exact words for "how many whole groups" and "what is left over". This unit supplies those words.

**What you already have.**

- *Integer and fraction arithmetic*: a division such as $37/5$ gives the fraction $7\tfrac{2}{5}$, or $7.4$ in decimal.
- *Sets, functions, sequences*: a function turns each input into exactly one output, and a sequence is a function on $0, 1, 2, \dots$.

**The problem this unit solves.** A fraction like $7.4$ is the wrong answer when you need a whole number: nobody packs $7.4$ boxes. You need rules that turn a fraction into a whole number in a fixed direction, a way to name the leftover, and a way to count how many two-way switches are needed to tell $n$ things apart.

**New ideas (three):**

1. Floor and ceiling
2. Divisibility and remainder (mod)
3. Binary representation and powers of two

> [!question] Entry Prediction  
> A farm packs eggs into cartons of 12. It has 30 eggs.  
> (a) How many *completely full* cartons can it make?  
> (b) How many cartons does it need to hold *every* egg?  
> (c) How many eggs are left over after the full cartons are filled?  
> Separately: a panel has 3 on/off switches. How many different settings can it show?  
> Commit to your numbers before reading on.

> [!check]- Answer & Why  
> (a) 2, because $2 \times 12 = 24 \le 30$ but $3 \times 12 = 36$ is too many. (b) 3, because the last 6 eggs still need a carton. (c) 6, because $30 - 24 = 6$. The panel shows 8 settings, because each switch doubles the count: $2 \to 4 \to 8$. (a), (b) and (c) are floor, ceiling and remainder in everyday clothes. The switch count is the seed of binary.

### Concrete-to-Abstract Model

#### Grounded case: cartons

The eggs answered three different questions about one division, $30 / 12 = 2.5$:

| Question | Answer | Name |
| --- | --- | --- |
| Whole groups completely filled | 2 | floor of $2.5$ |
| Groups needed to cover everything | 3 | ceiling of $2.5$ |
| Items left after the full groups | 6 | remainder, $30 \bmod 12$ |

#### Structure: the number line

**Floor** of a number $x$, written $\lfloor x \rfloor$, is the *largest integer that is not above $x$*. **Ceiling**, written $\lceil x \rceil$, is the *smallest integer that is not below $x$*. On a number line, floor steps left to the nearest whole-number tick, and ceiling steps right.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" role="img" style="max-width:100%;height:auto;font-family:sans-serif;font-size:14px">  
<title>(svg_diagram) Number line: floor steps left to an integer tick, ceiling steps right</title>  
<line x1="90" y1="110" x2="620" y2="110" stroke="currentColor" stroke-width="2" />  
<g stroke="currentColor" stroke-width="2">  
<line x1="110" y1="102" x2="110" y2="118" /><line x1="180" y1="102" x2="180" y2="118" /><line x1="250" y1="102" x2="250" y2="118" /><line x1="320" y1="102" x2="320" y2="118" /><line x1="390" y1="102" x2="390" y2="118" /><line x1="460" y1="102" x2="460" y2="118" /><line x1="530" y1="102" x2="530" y2="118" /><line x1="600" y1="102" x2="600" y2="118" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="110" y="138">-3</text><text x="180" y="138">-2</text><text x="250" y="138">-1</text><text x="320" y="138">0</text><text x="390" y="138">1</text><text x="460" y="138">2</text><text x="530" y="138">3</text><text x="600" y="138">4</text>  
</g>  
<circle cx="481" cy="110" r="6" fill="currentColor" />  
<text x="481" y="85" text-anchor="middle" fill="currentColor">x = 2.3</text>  
<text x="460" y="170" text-anchor="middle" fill="currentColor">floor = 2</text>  
<text x="530" y="170" text-anchor="middle" fill="currentColor">ceiling = 3</text>  
<circle cx="215" cy="110" r="6" fill="currentColor" />  
<text x="215" y="85" text-anchor="middle" fill="currentColor">x = -1.5</text>  
<text x="180" y="170" text-anchor="middle" fill="currentColor">floor = -2</text>  
<text x="250" y="170" text-anchor="middle" fill="currentColor">ceiling = -1</text>  
</svg>

Two boundary facts follow from the picture:

- If $x$ already sits on a tick (an integer), then $\lfloor x \rfloor = \lceil x \rceil = x$. They differ by exactly $1$ otherwise.
- For negative numbers, "left" still means smaller, so $\lfloor -1.5 \rfloor = -2$, not $-1$.

#### Invariant: quotient and remainder

Take whole numbers $n \ge 0$ and $d \ge 1$. Let $q = \lfloor n/d \rfloor$ (the full groups) and $r = n - d \cdot q$ (what is left over). Rearranging the single equation for $r$ gives the invariant that always holds:

$$
n = d \cdot q + r, \qquad 0 \le r < d
$$

We write $r$ as $n \bmod d$. Check with eggs: $30 = 12 \cdot 2 + 6$ and $0 \le 6 < 12$. The leftover is always smaller than the group size, because if it were $d$ or more, another full group would fit and $q$ would be larger.

**Divisibility.** We say $d$ *divides* $n$ exactly when $n \bmod d = 0$: nothing is left over. For example, $40 \bmod 5 = 0$, so $5$ divides $40$, but $37 \bmod 5 = 2$, so it does not. The even numbers are exactly those with $n \bmod 2 = 0$.

### Binary and Powers of Two

#### Grounded case: switches

One switch has 2 settings, written 0 and 1. Add a second switch and every old setting splits in two, depending on whether the new switch is 0 or 1.

```mermaid
flowchart TD
    S["no switches yet: 1 pattern (empty)"] -->|"first switch = 0"| A["0"]
    S -->|"first switch = 1"| B["1"]
    A -->|"second = 0"| A0["00"]
    A -->|"second = 1"| A1["01"]
    B -->|"second = 0"| B0["10"]
    B -->|"second = 1"| B1["11"]
```

Each extra switch (**bit**, a single 0-or-1 digit) doubles the number of patterns. The counts form a sequence indexed from zero. Call it $p$: $p(0) = 1$ (the empty pattern), and each next entry is twice the previous one.

| $k$ (bits) | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $p(k)$ (patterns) | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 |

We write $p(k)$ as $2^k$, the "$k$-th power of two". For now this is only a name for the $k$-th entry of this table; the notation's wider meaning comes in a later unit.

**Invariant.** $k$ bits give exactly $2^k$ distinct patterns, because each added bit doubles the count. Read as numbers, those patterns cover $0$ through $2^k - 1$. For example, 3 bits cover $0$ to $7$.

#### Reading and writing binary

In a binary numeral, the digit at position $0$ (the rightmost) is worth $1$, position $1$ is worth $2$, position $2$ is worth $4$, and so on up the powers of two. Add the place values where the digit is 1:

$$
101101_2 \;\to\; 32 + 0 + 8 + 4 + 0 + 1 = 45
$$

The little $2$ marks "this numeral is binary". Going the other way, floor and remainder do all the work. Since $45 = 2 \cdot 22 + 1$, the remainder $45 \bmod 2$ is the lowest bit. The quotient $\lfloor 45/2 \rfloor = 22$ is the same number with that bit removed, so you repeat on $22$.

### Worked → Faded Practice + Misconception Repair

#### Worked example: convert 45 to binary

*Rule:* at each step, record $n \bmod 2$ (the lowest bit), then replace $n$ by $\lfloor n/2 \rfloor$. Stop when $n$ reaches $0$. The bits come out lowest first, so the answer is read from the bottom up.

| Step | $n$ | $n \bmod 2$ (bit) | $\lfloor n/2 \rfloor$ (next $n$) | Why |
| --- | --- | --- | --- | --- |
| 1 | 45 | 1 | 22 | $45 = 2\cdot 22 + 1$, odd, so lowest bit is 1 |
| 2 | 22 | 0 | 11 | $22 = 2 \cdot 11 + 0$, even |
| 3 | 11 | 1 | 5 | $11 = 2 \cdot 5 + 1$ |
| 4 | 5 | 1 | 2 | $5 = 2 \cdot 2 + 1$ |
| 5 | 2 | 0 | 1 | $2 = 2 \cdot 1 + 0$ |
| 6 | 1 | 1 | 0 | $1 = 2 \cdot 0 + 1$, now $n = 0$, stop |

Reading the bit column bottom to top gives $101101_2$. Check: $32 + 8 + 4 + 1 = 45$.

> [!question] Faded Step  
> Convert $26$ to binary. Steps 1 and 2 are done for you:
>
| Step | $n$ | bit ($n \bmod 2$) | next $n$ |
| --- | --- | --- | --- |
| 1 | 26 | 0 | 13 |
| 2 | 13 | 1 | 6 |
| 3 | 6 | ? | ? |
| 4 | ? | ? | ? |
| 5 | ? | ? | ? |
>
> Finish the table, write the binary numeral, then check it by adding place values.

> [!check]- Answer & Why  
> Step 3: $n=6$, bit $0$, next $3$. Step 4: $n=3$, bit $1$, next $1$. Step 5: $n=1$, bit $1$, next $0$, so stop. The bits from the top of the table down are $0,1,0,1,1$, and reading from the bottom up gives $11010_2$. Check: $16 + 8 + 0 + 2 + 0 = 26$. The bottom-up reading is needed because each step peels off the *lowest* place first, so the last bit found is the highest place.

#### Misconception 1: "Floor just rounds to the nearest integer"

Rounding to the nearest integer sends $2.9$ to $3$. Floor sends $2.9$ to $2$, because floor only ever looks left, whatever is closer. The negative case is sharper: $\lfloor -0.2 \rfloor = -1$, while rounding $-0.2$ gives $0$. Floor is a *direction*; rounding is a *closeness*.

#### Misconception 2: "$\lceil n/2 \rceil = \lfloor n/2 \rfloor + 1$ for every $n$"

| $n$ | $n/2$ | $\lfloor n/2 \rfloor$ | $\lceil n/2 \rceil$ | $\lfloor n/2 \rfloor + 1$ | Equal? |
| --- | --- | --- | --- | --- | --- |
| 3 | 1.5 | 1 | 2 | 2 | yes |
| 4 | 2.0 | 2 | 2 | 3 | **no** |
| 5 | 2.5 | 2 | 3 | 3 | yes |
| 6 | 3.0 | 3 | 3 | 4 | **no** |

> [!question] Repair  
> The claim holds for odd $n$ and fails for even $n$. Using what you know about when floor and ceiling differ, write a correct replacement formula for $\lceil n/2 \rceil$ in terms of $\lfloor n/2 \rfloor$ and $n \bmod 2$. Test it on $n = 4$ and $n = 5$.

> [!check]- Answer & Why  
> $\lceil n/2 \rceil = \lfloor n/2 \rfloor + (n \bmod 2)$. Ceiling exceeds floor by $1$ only when $n/2$ is *not* an integer, which happens exactly when $n$ is odd, and $n \bmod 2$ is $1$ for odd $n$ and $0$ for even $n$. Test: $n=4$ gives $2 + 0 = 2$ ✓. $n=5$ gives $2 + 1 = 3$ ✓. The wrong claim always adds $1$ and ignores the "already on a tick" case.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Explain  
> A packer fills boxes holding 8 items each. With 96 items, a teammate says "boxes needed $= \lfloor 96/8 \rfloor + 1 = 13$". With 100 items, the same formula gives $\lfloor 100/8 \rfloor + 1 = 13$. Which count is wrong, and what formula using $\lceil \cdot \rceil$ is right for both? Explain *why* it is right in terms of the remainder.

> [!check]- Answer & Why  
> The 96 case is wrong: $96 = 8 \cdot 12 + 0$, so $12$ boxes suffice and $\lceil 96/8 \rceil = 12$. The extra $+1$ buys a box for a remainder that does not exist. The 100 case is right by luck: $100 = 8\cdot 12 + 4$, a leftover of 4 needs one more box, so $\lceil 100/8 \rceil = 13$. The correct rule is "boxes needed $= \lceil n/8 \rceil$", which is $\lfloor n/8 \rfloor$ when the remainder is $0$ and $\lfloor n/8 \rfloor + 1$ when the remainder is nonzero.

> [!question] Exit Check 2: Transfer  
> A sensor reports an integer from $0$ to $100$ inclusive. What is the fewest bits that can give every possible reading its own distinct pattern? Then give the binary numeral for the reading $100$, and say how many *extra* readings the chosen bit count could still name beyond $100$.

> [!check]- Answer & Why  
> There are $101$ possible readings. Six bits give only $2^6 = 64$ patterns, which is too few. Seven bits give $2^7 = 128 \ge 101$, so the answer is $7$ bits. For $100$, repeated halving gives bits $0,0,1,0,0,1,1$ (lowest first), so reading bottom-up: $1100100_2$. Check: $64 + 32 + 4 = 100$. Seven bits cover $0$ to $127$, so $128 - 101 = 27$ readings are spare. Needing "fewest" means we move up one bit at a time until the doubling table reaches at least $101$.

### Retention Anchors

**Core primitives**

- $\lfloor x \rfloor$: largest integer not above $x$. $\lceil x \rceil$: smallest integer not below $x$.
- $n \bmod d$: leftover after filling $\lfloor n/d \rfloor$ full groups of size $d$.
- Powers of two: $1, 2, 4, 8, \dots$, each double the last; $k$ bits give $2^k$ patterns.

**Causal edges**

- $n = d\cdot q + r$ with $0 \le r < d$ ties floor and mod together. Fix $q$ and $r$ is forced.
- $n \bmod 2$ is the lowest bit, and $\lfloor n/2 \rfloor$ is $n$ with that bit removed. This is why repeated halving writes binary.
- Each added bit doubles the patterns, so $k$ bits name $2^k$ values, the numbers $0$ to $2^k - 1$.
- "Boxes needed" is a ceiling because a nonzero remainder still needs its own container.

**Boundary conditions**

- On an integer, floor $=$ ceiling $= x$. Otherwise ceiling $=$ floor $+ 1$.
- Floor goes *down*, not to the nearest, so $\lfloor -1.5 \rfloor = -2$.
- $\lceil n/2 \rceil = \lfloor n/2 \rfloor + (n \bmod 2)$, not "$+1$".
- Binary numerals are read lowest-first when produced by halving, so reverse them.

**Looking ahead.** The next unit, ch00.it06, starts multi-step rewriting of expressions, a skill used when we manipulate formulas such as $n = d\cdot q + r$.
