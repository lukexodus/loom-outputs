## Chance as Long-Run Counting

### Advance Organizer

In **Out of How Many? Shares and Rates**, you divided a count by the group it came out of (the denominator) and could restate that share per 1,000.

That described things already counted. This unit uses the same share to say **what to expect when something is repeated**. You need this to ask of any surprising result, "How often would luck alone produce this?"

The route is: one chance → the chance it does *not* happen → several things all happening → at least one happening.

> [!question] Entry Prediction  
> A fair coin (heads and tails equally likely) has just landed heads 5 times in a row.
>
> 1. Is the next flip more likely to be heads, tails, or neither?
> 2. You now flip 3 coins. Is the chance of *at least one* head (one or more) 50%, 100%, 150% or something else?
>
> Write down both answers and a reason before reading on.

> [!check]- Answer & Why
>
> 1. **Neither.** The coin keeps no record of earlier flips.
> 2. **Something else: 87.5%.** Of the 8 equally likely results of three flips, only one (tails, tails, tails) has no head, so 7 of the 8 have at least one.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: keep flipping and keep score

Here is a made-up but realistic record of one fair coin. H means heads and T means tails.

| Flips so far | Heads | Share of heads | Heads above or below exactly half |
| --- | --- | --- | --- |
| 10 | 7 | 0.70 | 2 above |
| 100 | 56 | 0.56 | 6 above |
| 1,000 | 508 | 0.508 | 8 above |
| 10,000 | 4,985 | 0.4985 | 15 below |

The share jumps around early, then settles near 0.5. The **chance** of something (also called its probability) is the share of repeats in which it happens, over a very long run of repeats done the same way. "Long-run frequency" means exactly this: how often, in the long run.

Look at the last column too. The share gets closer to one half even though the number of heads does **not** get closer to exactly half. A gap of 15 is tiny out of 10,000, while a gap of 2 is large out of 10.

#### The other side: it does not happen

Suppose something happens in 300 of every 1,000 repeats. It fails to happen in the other 700. The two groups cover every repeat with no overlap, so their shares add to 1:

$$
0.3 + 0.7 = 1
$$

So the chance that it does not happen is $1 - 0.3 = 0.7$.

#### Representational: several flips in a row

Picture 800 people who each flip a fair coin three times. In the long-run pattern, each flip splits every group in half.

```mermaid
flowchart TD
    S["800 people flip 3 times"] --> H["400: H"]
    S --> T["400: T"]
    H --> HH["200: HH"]
    H --> HT["200: HT"]
    T --> TH["200: TH"]
    T --> TT["200: TT"]
    HH --> HHH["100: HHH"]
    HH --> HHT["100: HHT"]
    HT --> HTH["100: HTH"]
    HT --> HTT["100: HTT"]
    TH --> THH["100: THH"]
    TH --> THT["100: THT"]
    TT --> TTH["100: TTH"]
    TT --> TTT["100: TTT"]
```

Follow the all-heads path: 800 → half is 400 → half of *those* is 200 → half of *those* is 100.

$$
\frac{100}{800} = \frac{1}{2} \times \frac{1}{2} \times \frac{1}{2} = \frac{1}{8}
$$

Now find **at least one head**. You could add up seven end boxes. It is quicker to find the one box with none (TTT, 100 people) and remove it: $800 - 100 = 700$, and $700/800 = 7/8$.

#### Abstract: the rules

Two events are **independent** when knowing how one turned out does not change the chance of the other. Let A and B stand for any two events.

$$
\text{chance of not A} = 1 - \text{chance of A}
$$

$$
\text{chance of A and B} = \text{chance of A} \times \text{chance of B} \quad \text{(only if independent)}
$$

$$
\text{chance of at least one} = 1 - \text{chance of none}
$$

### First-Principles Mechanism & Misconceptions

#### Why multiply?

You are taking a **share of a share**. A keeps only some of the repeats. B then keeps only some of the ones A left. If A makes no difference to B, then B keeps its usual share of that smaller group. So half of a half is a quarter.

#### Worked example: at least one six

You roll a fair six-sided die 3 times. What is the chance of at least one six?

1. **Turn the question around.** "At least one" covers one, two or three sixes. "None" is a single case, so it is easier to count.
2. **One roll with no six:** $1 - \frac{1}{6} = \frac{5}{6}$.
3. **Three rolls with no six:** the rolls are independent, so multiply: $\frac{5}{6} \times \frac{5}{6} \times \frac{5}{6} = \frac{125}{216}$.
4. **Return to the question:** $1 - \frac{125}{216} = \frac{91}{216}$, about 0.42.

Why not add $\frac{1}{6}$ three times to get 0.50? Adding counts a run with two sixes twice, once for each six. With 7 rolls, adding would give $\frac{7}{6}$, a "chance" above 1, which is impossible.

#### Your turn: faded example

> [!question] Fill in the missing steps  
> A fair spinner has 10 equal slices and 1 is red. You spin it twice. Find the chance of at least one red.
>
> 1. One spin with no red: ___
> 2. Two spins with no red: ___
> 3. At least one red: ___

> [!check]- Answer & Why
>
> 1. $1 - \frac{1}{10} = \frac{9}{10}$, because every spin is either red or not red.
> 2. $\frac{9}{10} \times \frac{9}{10} = \frac{81}{100}$, because one spin does not change the next.
> 3. $1 - \frac{81}{100} = \frac{19}{100}$. Adding $\frac{1}{10} + \frac{1}{10} = \frac{20}{100}$ would count the red-red result twice. That result happens 1 time in 100.

#### Misconception: "After several heads, tails is due"

> [!question] Predict  
> Out of 6,400 people who each flip 6 times, about how many start with five heads? Of those, how many get heads on flip six?

> [!check]- Answer & Why  
> **Refute:** Five heads has chance $\frac{1}{32}$, so about $6{,}400 / 32 = 200$ people get that start. Their sixth flip splits about **100 heads and 100 tails**. A streak does not tilt the next flip.
>
> **Repair:** The share settles because later flips *swamp* an early streak, not because they cancel it. Start with 10 heads in a row, then suppose the next 990 flips split evenly (495 heads). The total is $505 / 1{,}000 = 0.505$. No extra tails were needed.

**Where this stops applying:** it assumes you know the coin is fair. If you do not know that, a very long streak is a reason to suspect a bent coin, which would make *heads* more likely. More flips steady the share around the coin's true chance. They do not straighten a bent coin.

#### A broken claim: "Losing all our files is a 1 in 1,000 risk"

An office keeps three copies of its files, each on its own drive. Each drive has a 1 in 10 chance of failing this year. A report multiplies: $\frac{1}{10} \times \frac{1}{10} \times \frac{1}{10} = \frac{1}{1{,}000}$.

But all three drives sit in one room that floods with a chance of 1 in 20, and a flood destroys all of them. Across 1,000 such offices, about 50 would flood and lose everything. That is at least **50 in 1,000**, not 1 in 1,000.

The arithmetic was fine. The independence assumption was false: once you know one drive drowned, the others are no longer at their usual risk. **Before multiplying, ask what could take out several at once.**

#### One more boundary

"Long run" needs something that can be repeated, at least in principle, under similar conditions. Also, listing outcomes does not make them equally likely. "It snows in Manila tomorrow" and "it does not" are two outcomes, but the chance is nowhere near one half each.

### Contrasting Cases

A bag holds 2 red and 2 blue marbles. You draw twice and want red both times.

|  | Put the first marble back | Keep the first marble out |
| --- | --- | --- |
| Chance of red, first draw | $\frac{2}{4}$ | $\frac{2}{4}$ |
| Chance of red on the second, after a first red | $\frac{2}{4}$ | $\frac{1}{3}$ |
| Independent? | Yes | **No** |
| Chance of two reds | $\frac{1}{4}$ | $\frac{1}{6}$ |

The second column is the **non-example** for simple multiplying of the usual chances. The bag "remembers" because its contents changed. You can still take a share of a share, but the second share must be the updated one: $\frac{2}{4} \times \frac{1}{3} = \frac{1}{6}$. A coin has no contents to use up.

| Question | Method |
| --- | --- |
| Will it *not* happen? | 1 minus its chance |
| Will *all* of several independent things happen? | Multiply their chances |
| Will *at least one* happen? | 1 minus the chance of none |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, why do the chances of two independent events multiply?

> [!check]- Answer & Why  
> The first event keeps only a share of all repeats. The second keeps a share of what is left. Independence means that second share is the same as usual, so you have a share of a share, which is multiplication.

> [!question] 2. Discrimination  
> For which can you multiply the two usual chances?
>
> - (a) Two separate fair dice both show 6.
> - (b) Two houses on the same street both flood this week.
> - (c) Two cards drawn from one deck, without putting the first back, are both aces.

> [!check]- Answer & Why  
> **Only (a).** Neither die affects the other. In (b), one storm can flood both, so hearing that one flooded raises the chance for the other. In (c), removing an ace leaves fewer aces for the second draw.

> [!question] 3. Streak  
> A fair coin lands tails 8 times running. A friend bets big on heads because "it has to even out." What is wrong?

> [!check]- Answer & Why  
> The chance of heads is still 0.5. Evening out refers to the **share** over many flips, which happens as new flips swamp the streak. The coin does not owe any extra heads.

> [!question] 4. Novel transfer  
> A shop changes nothing important, then checks 3 separate web pages for a "sales win." Each check has a 1 in 10 chance of showing a win by luck alone, and the checks are independent. The team announces, "We found a win!" How often would luck alone give at least one?

> [!check]- Answer & Why  
> No win on one page: $0.9$. No win on all three: $0.9 \times 0.9 \times 0.9 = 0.729$. At least one: $1 - 0.729 = 0.271$, about **27 times in 100**. Looking in more places gives luck more tries, so ask how many checks were run before being impressed by the one that "won."

> [!question] 5. Spiral link: shares and rates  
> In 2,000 repeats under the same conditions, a machine jammed 30 times. Estimate the chance of a jam as a decimal and as a rate per 1,000. What is the estimated chance of no jam?

> [!check]- Answer & Why  
> $30 / 2{,}000 = 0.015$, or **15 per 1,000**. No jam: $1 - 0.015 = 0.985$. The denominator is all 2,000 repeats. These are estimates, since a different set of 2,000 would likely give a somewhat different count.

### Retention Anchors

**Primitives**

- Chance = long-run share of repeats.
- Not happening = 1 minus happening.
- Independent = learning one result does not change the other's chance.
- All of several independent events = multiply.
- At least one = 1 minus none.

**Links**

- More repeats → the share usually settles closer to the chance.
- Early streak + many more flips → the streak is swamped, not repaid.
- More tries → more room for luck to produce at least one "hit."
- Something that can hit several at once → independence fails.

**Refuted**

- "Tails is due." A fair coin has no memory.
- "Three tries at one half each make 150%." Adding counts overlaps more than once.
- "Separate objects must be independent." Three separate drives can share one flood.
