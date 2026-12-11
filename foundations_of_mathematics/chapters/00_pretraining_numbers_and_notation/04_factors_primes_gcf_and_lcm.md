## Factors, Primes, GCF, and LCM

### Advance Organizer

**Where this sits.** This is Unit 4 of Chapter 0, *Numbers and Notation*. The earlier units built the number line, signs, and division as the reverse of multiplication. This unit looks inside a single whole number and asks what it is *built from*.

**Prerequisite refresher.** Whole-number arithmetic means you can multiply and divide whole numbers reliably. For example, $6 \times 7 = 42$, so $42 \div 7 = 6$ with nothing left over.

**What problem this solves.** Many questions come down to one of two things:

| Question type | Example | Tool you'll build |
| --- | --- | --- |
| "Split evenly into the **largest** equal groups" | 48 red and 36 blue beads into identical kits | Greatest common factor (GCF) |
| "When do two repeating cycles **next line up**?" | Lights blinking every 4 s and every 6 s | Least common multiple (LCM) |

The method has two steps. First, break each number into its smallest unbreakable pieces, called **primes**. Then assemble the GCF and the LCM from those pieces, with no guessing and no long lists.

**Scope default.** Throughout this unit, "number" means a positive whole number (1, 2, 3, …) unless stated otherwise.

---

> [!question] Entry Prediction  
> Two warning lights both blink right now. Light A blinks every 4 seconds and Light B blinks every 6 seconds. **Predict:** after how many seconds will they next blink at the same moment? Many people's first instinct is $4 \times 6 = 24$. Commit to a number, and decide whether you think 24 is right, too big, or too small.

> [!check]- Answer & Why  
> **12 seconds.** Light A blinks at 4, 8, **12**, 16, 20, **24**, … and Light B blinks at 6, **12**, 18, **24**, … They first match at 12. They also match at 24, but that is the *second* match, not the first.
>
> **Why 24 overshoots:** 4 and 6 share a building block. Both are "2 times something." Multiplying them counts that shared 2 twice when once is enough. The rest of this unit makes this precise, and by the end you'll be able to predict when "just multiply" works and when it overshoots.

---

### Concrete-to-Abstract Model

#### Stage 1: Concrete. Tiles in rectangles

Take 12 square tiles and arrange all of them into a solid rectangle. The possible rectangles are:

| Rows × Columns | Uses all 12? |
| --- | --- |
| $1 \times 12$ | yes |
| $2 \times 6$ | yes |
| $3 \times 4$ | yes |
| $5 \times ?$ | no, since $12 \div 5$ leaves 2 tiles over |

The side lengths that work are 1, 2, 3, 4, 6, and 12. Now try 7 tiles. The only rectangle is a single line, $1 \times 7$. Seven tiles cannot form any "real" rectangle.

#### Naming what you saw

- **Factor:** A number that divides another number *exactly*, with nothing left over. The factors of 12 are 1, 2, 3, 4, 6, and 12, which are exactly the rectangle side lengths.
- **Multiple:** What you get by multiplying a number by 1, 2, 3, …. The multiples of 4 are 4, 8, 12, 16, …. "3 is a factor of 12" and "12 is a multiple of 3" state the same fact from opposite sides.
- **Prime number:** A number with **exactly two different factors**, namely 1 and itself. Seven is prime because its only rectangle is the line. The first primes are 2, 3, 5, 7, 11, 13, 17, 19, 23, and 29.
- **Composite number:** A number greater than 1 with **more than two** factors. Twelve is composite.
- **The number 1** has only *one* factor, itself. So 1 is **neither prime nor composite**. The misconception section explains why this matters.

#### Stage 2: Representational. The factor tree

Any composite number can be split into two smaller factors, and each piece can be split again, until every branch ends in a prime. This branching picture is called a **factor tree**. The diagram below grows two different trees for 60.

```mermaid
graph TD
  subgraph Tree_1 ["Start: 60 = 6 × 10"]
    A1["60"] --> B1["6"]
    A1 --> C1["10"]
    B1 --> D1["2 (prime)"]
    B1 --> E1["3 (prime)"]
    C1 --> F1["2 (prime)"]
    C1 --> G1["5 (prime)"]
  end
  subgraph Tree_2 ["Start: 60 = 4 × 15"]
    A2["60"] --> B2["4"]
    A2 --> C2["15"]
    B2 --> D2["2 (prime)"]
    B2 --> E2["2 (prime)"]
    C2 --> F2["3 (prime)"]
    C2 --> G2["5 (prime)"]
  end
  D1 --> R["Same leaves either way: 2 × 2 × 3 × 5"]
  E1 --> R
  F1 --> R
  G1 --> R
  D2 --> R
  E2 --> R
  F2 --> R
  G2 --> R
```

#### Stage 3: Abstract. The invariant

Writing a number as a product of primes only is its **prime factorization**:

$$
60 = 2 \times 2 \times 3 \times 5
$$

**The invariant.** However you start the tree, the collection of prime leaves always comes out the same. Only their order can change. This is an established theorem called the *Fundamental Theorem of Arithmetic*: every whole number greater than 1 has exactly one prime factorization, apart from the order of the factors. Because of this, a prime factorization works like a fingerprint for the number.

**Checking whether a number is prime.** Divide it by the primes 2, 3, 5, 7, … in order. You can stop once the prime times itself is bigger than the number you are testing. If none divide exactly, the number is prime.

*Why stopping is safe:* suppose a number splits as small × large. The small factor times itself cannot exceed the number. So if a split exists, you will find the small partner before passing that point.

---

#### Building the GCF and LCM from primes

Take 60 and 84:

$$
60 = 2 \times 2 \times 3 \times 5 \qquad 84 = 2 \times 2 \times 3 \times 7
$$

The circles below sort the prime pieces. The overlap holds the primes the two numbers **share**. Each outer region holds the primes that only one number has.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 220" role="img" aria-label="(svg_diagram) Shared and unshared primes of 60 and 84">  
<title>(svg_diagram) Prime pieces of 60 and 84 sorted into shared and unshared regions</title>  
<circle cx="155" cy="110" r="95" fill="none" stroke="currentColor" stroke-width="2" />  
<circle cx="265" cy="110" r="95" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="120" y="20" font-size="15" fill="currentColor" text-anchor="middle">60</text>  
<text x="300" y="20" font-size="15" fill="currentColor" text-anchor="middle">84</text>  
<text x="105" y="115" font-size="18" fill="currentColor" text-anchor="middle">5</text>  
<text x="210" y="100" font-size="18" fill="currentColor" text-anchor="middle">2, 2, 3</text>  
<text x="210" y="125" font-size="12" fill="currentColor" text-anchor="middle">shared</text>  
<text x="315" y="115" font-size="18" fill="currentColor" text-anchor="middle">7</text>  
<text x="210" y="212" font-size="13" fill="currentColor" text-anchor="middle">GCF = overlap only · LCM = everything inside both circles, each piece once</text>  
</svg>

- **Greatest common factor (GCF):** The largest number that is a factor of *both* numbers. Build it from the **overlap**: $2 \times 2 \times 3 = 12$. It divides both because each number contains those pieces. Nothing larger works, because adding a 5 or a 7 would use a piece the other number lacks.
- **Least common multiple (LCM):** The smallest positive number that is a multiple of *both* numbers. Build it from **everything in the picture, with each piece used once**: $5 \times 2 \times 2 \times 3 \times 7 = 420$. It contains all of 60's pieces and all of 84's pieces, so both divide it. Removing any piece would break one of them, so nothing smaller works.

**Rule in words.** For the GCF, use each prime the *fewer* number of times it appears in either factorization. For the LCM, use each prime the *greater* number of times it appears in either one.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example: GCF and LCM of 18 and 24

| Step | Action | Why this step |
| --- | --- | --- |
| 1 | $18 = 2 \times 9 = 2 \times 3 \times 3$ | Split until every leaf is prime. Here 9 is not prime, since $3 \times 3$, so it was split again. |
| 2 | $24 = 2 \times 12 = 2 \times 2 \times 6 = 2 \times 2 \times 2 \times 3$ | Same process. Any starting split gives the same leaves, so you may start anywhere. |
| 3 | Line up matching primes: 18 has one 2 and two 3s; 24 has three 2s and one 3 | Sorting by prime shows the overlap clearly. |
| 4 | Shared pieces: one 2 and one 3, so **GCF = $2 \times 3 = 6$** | Take the *fewer* count of each prime. 18 has only one 2, so the GCF can use only one 2. |
| 5 | All pieces, each prime at its *greater* count: three 2s and two 3s, so **LCM = $2 \times 2 \times 2 \times 3 \times 3 = 72$** | Every piece of 18 and every piece of 24 is present, with nothing extra. |
| 6 | Verify: $72 \div 18 = 4$ and $72 \div 24 = 3$; $18 \div 6 = 3$ and $24 \div 6 = 4$ | Both divide 72 exactly and 6 divides both exactly, so the answers are confirmed. |

#### Faded Example: GCF and LCM of 30 and 45

> [!question] Faded Step  
> Step 1 is done for you: $30 = 2 \times 3 \times 5$.  
> **Your turn:** (a) Write the prime factorization of 45. (b) Find the GCF. (c) Find the LCM. (d) Verify both by division.

> [!check]- Answer & Why  
> (a) $45 = 5 \times 9 = 3 \times 3 \times 5$. Nine is composite, so it has to be split.  
> (b) Shared pieces are one 3 and one 5, so **GCF = 15**. The 2 is not shared, because 45 is odd. Only one 3 is shared, because 30 has just one.  
> (c) Each prime at its greater count is one 2, two 3s, and one 5, so **LCM = $2 \times 3 \times 3 \times 5 = 90$**.  
> (d) $90 \div 30 = 3$, $90 \div 45 = 2$, $30 \div 15 = 2$, and $45 \div 15 = 3$. Everything divides exactly.  
> **Why it works:** 15 is the whole overlap, and 90 is the whole picture with the overlap counted once.

#### Misconception Repair 1: "1 is a prime number"

**Why it feels true:** 1 can only be divided by 1 and itself, which sounds like the definition of a prime.

**Why it's false:**

1. **Definition.** A prime has *exactly two different* factors. For 1, "1" and "itself" are the same number, so 1 has only **one** factor.
2. **The fingerprint would break.** If 1 counted as prime, then $6 = 2 \times 3$, $6 = 1 \times 2 \times 3$, and $6 = 1 \times 1 \times 2 \times 3$ would all be different prime factorizations. The uniqueness that makes factorization useful would disappear. Mathematicians exclude 1 precisely to keep the invariant.
3. **The tile test.** One tile makes no rectangle that "uses up" a number. It is a single tile, not a building block that contributes anything when multiplied.

**Correct status:** 1 is neither prime nor composite. **The smallest prime is 2**, and it is the only even prime, since every other even number has 2 as a factor.

#### Misconception Repair 2: "The LCM of two numbers is always their product"

**Counterexample:** For 4 and 6, the product is 24, but the LCM is 12 (see the Entry Prediction). For 18 and 24, the product is 432, but the LCM is 72.

**The cause:** multiplying the two numbers uses *every* prime piece of both, which counts the **shared** pieces twice. The LCM counts them once. The size of the overcount is exactly the GCF:

$$
\text{GCF} \times \text{LCM} = \text{the product of the two numbers}
$$

Check with 18 and 24: $6 \times 72 = 432 = 18 \times 24$. ✓

**When the product *is* the LCM:** only when the two numbers share **no** prime, which means their GCF is 1. Example: 8 and 15, where $8 = 2 \times 2 \times 2$ and $15 = 3 \times 5$, so the LCM is 120, the same as their product.

---

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal Explanation  
> The LCM of 8 and 15 equals $8 \times 15 = 120$, but the LCM of 8 and 12 is **not** $8 \times 12 = 96$. Explain *why*, using prime factorizations, in two or three sentences.

> [!check]- Answer & Why  
> $8 = 2 \times 2 \times 2$ and $15 = 3 \times 5$ share no primes, so their GCF is 1, nothing is double-counted, and the product is already the LCM. $8 = 2 \times 2 \times 2$ and $12 = 2 \times 2 \times 3$ share two 2s, so their GCF is 4. Multiplying 8 by 12 counts those shared 2s twice, which inflates the result by a factor of 4: $96 \div 4 = 24$, and **24 is the true LCM** (three 2s and one 3).  
> **Why this matters:** the product equals the LCM only when the overlap is empty.

> [!question] Exit 2: Is it prime?  
> Decide whether **91** is prime. Show which primes you tested and why you could stop.

> [!check]- Answer & Why  
> 91 is not divisible by 2, since it is odd, and not by 3, since $9 + 1 = 10$ is not a multiple of 3 (a quick test: a number is divisible by 3 exactly when its digit sum is). It is not divisible by 5, since it doesn't end in 0 or 5. Testing 7: $91 \div 7 = 13$ exactly. So **91 = 7 × 13, which is composite.**  
> **Why this catches people:** 91 "looks" prime because it passes the quick checks for 2, 3, and 5. The stopping rule (test up to the prime whose self-product passes 91, which is $11 \times 11 = 121$) makes you test 7, and 7 is where it splits.

> [!question] Exit 3: Transfer, both tools in one situation  
> (a) Hot dogs come in packs of 10 and buns in packs of 8. What is the smallest number of each you can buy so the counts match exactly, and how many packs of each is that?  
> (b) A teacher has 48 red beads and 36 blue beads. She wants identical kits using **every** bead. What is the greatest number of kits, and what goes in each?  
> For each part, state whether it calls for the GCF or the LCM, and why.

> [!check]- Answer & Why  
> (a) **LCM.** You need a count that is a multiple of both 10 and 8, the cycles "lining up." $10 = 2 \times 5$ and $8 = 2 \times 2 \times 2$. Taking each prime at its greater count gives $2 \times 2 \times 2 \times 5 = 40$. Buy **40 of each: 4 packs of hot dogs and 5 packs of buns.** The product, 80, would work but wastes money, since it double-counts the shared 2.  
> (b) **GCF.** The number of kits must divide both 48 and 36 exactly, and we want the largest such number. $48 = 2 \times 2 \times 2 \times 2 \times 3$ and $36 = 2 \times 2 \times 3 \times 3$. Shared pieces are two 2s and one 3, giving 12. **12 kits, each with $48 \div 12 = 4$ red and $36 \div 12 = 3$ blue beads.**  
> **Decision cue:** "largest equal split of what you already have" points to the GCF, which is never more than the smaller number. "Smallest point where repeating counts meet" points to the LCM, which is never less than the larger number.

---

### Retention Anchors

**Core primitives**

| Term | One-line meaning |
| --- | --- |
| Factor | Divides a number exactly, with no remainder |
| Multiple | The number times 1, 2, 3, … |
| Prime | Exactly two different factors: 1 and itself |
| Prime factorization | The number written as a product of primes only, unique apart from order |
| GCF | Shared prime pieces only, each at its *fewer* count |
| LCM | All prime pieces, each at its *greater* count, with shared pieces counted once |

**Causal edges**

- Unique factorization means any factor tree gives the same primes, so you can start the split anywhere.
- Shared primes are where the GCF lives and the reason the LCM is smaller than the product.
- GCF × LCM = product of the two numbers. The GCF measures exactly how much the product overshoots the LCM.
- No shared primes means GCF = 1 and LCM = product, which is the only case where "just multiply" works.

**Boundary conditions**

- 1 is neither prime nor composite. 2 is the smallest prime and the only even one.
- The GCF is never larger than the smaller number, and the LCM is never smaller than the larger number.
- If one number divides the other, as with 6 and 18, the GCF is the smaller number (6) and the LCM is the larger number (18).
- 0 is a multiple of every number, which is why the LCM is defined as the least **positive** common multiple.
- Prime test: stop dividing once the prime times itself exceeds the number.

**Looking ahead:** the next unit (ch00.it05) treats fractions as numbers in their own right. Being able to break a whole number into primes and spot what two numbers share is the skill that work will draw on.
