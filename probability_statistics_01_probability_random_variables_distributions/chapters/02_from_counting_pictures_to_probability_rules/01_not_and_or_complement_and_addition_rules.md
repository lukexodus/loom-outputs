## NOT and OR: Complement and Addition Rules

### Advance Organizer

**Where you are:** Chapter 2 of 9, unit 16 of 48. You can already find a probability by listing outcomes and counting. This unit turns two counting shortcuts into rules.

**The problem solved:** Questions often join events with words such as **not** and **or**. These rules answer them, and they show when simple addition gives a wrong answer.

**What you need first**, because both rules are built by counting:

- **Sets as filters:** "A or B" keeps outcomes in A, in B, or in both. "A and B" keeps only outcomes in both. "Not A" keeps every outcome in the sample space (the full list of outcomes) that is outside A.
- **Equally likely counting:** if all outcomes are equally likely, probability is the number of favorable outcomes divided by the total number.

**Notation:** an **event** A is a set of outcomes. $P(A)$ is read "the probability of A". $\text{count}(A)$ is the number of outcomes in A, and $n$ is the total number of outcomes. Every die here is fair, and every card or person is picked so that each is equally likely.

> [!question] Prerequisite Check  
> Roll a 6-sided die. A is "even" and B is "greater than 3". List "A or B", "A and B", and "not A".

> [!check]- Answer & Why
>
> - A or B = {2, 4, 5, 6}, because an outcome needs to pass at least one filter.
> - A and B = {4, 6}, because an outcome must pass both.
> - Not A = {1, 3, 5}, because these are all the outcomes outside A.
>
> An outcome is listed only once, even if it passes two filters.

> [!question] Entry Prediction  
> Roll a 12-sided die. You win if the number is **even or a multiple of 3**. There are 6 even numbers and 4 multiples of 3. What is your probability of winning? Write down a number and the steps that produced it.

> [!check]- Answer & Why  
> The winning outcomes are {2, 3, 4, 6, 8, 9, 10, 12}, so the probability is $8/12 = 2/3$.
>
> If you answered $10/12$, you added $6 + 4$. That counts 6 and 12 twice, because each is both even and a multiple of 3. A die has only one face 6, so it can be listed as a winner only once.

### Concrete-to-Abstract Model

#### Step 1: NOT

Picture 12 tokens numbered 1 to 12. Pull aside the multiples of 3: {3, 6, 9, 12}. That is 4 tokens, so $12 - 4 = 8$ tokens remain.

$$
P(\text{not a multiple of 3}) = \frac{12-4}{12} = \frac{12}{12} - \frac{4}{12} = \frac{8}{12}
$$

The same steps work for any event A, since every outcome is either in A or outside it, never both. This is the **complement rule**:

$$
P(\text{not } A) = 1 - P(A)
$$

The 1 is $n/n$: the whole sample space counted against itself.

#### Step 2: OR, with no shared outcomes

Let C be "less than 3" = {1, 2}. Let D be "greater than 9" = {10, 11, 12}.

No number is in both. Events that cannot both happen on the same trial are called **mutually exclusive**. Counting one group and then the other counts nothing twice:

$$
P(C \text{ or } D) = \frac{2+3}{12} = \frac{2}{12} + \frac{3}{12} = \frac{5}{12}
$$

So, **for mutually exclusive events only**:

$$
P(A \text{ or } B) = P(A) + P(B)
$$

> [!question] Checkpoint  
> On one roll of the 12-sided die, are "odd" and "multiple of 4" mutually exclusive? Find P(odd or multiple of 4).

> [!check]- Answer & Why  
> Yes. The multiples of 4 are {4, 8, 12}, and none is odd. So the probability is $6/12 + 3/12 = 9/12$. Checking for a shared outcome comes first, because that is what permits the plain addition.

#### Step 3: OR, with shared outcomes

Now return to A = "even" and B = "multiple of 3". The picture below is a **Venn diagram**: the box is the sample space, each circle is an event, and the region where the circles cross holds the outcomes in both.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 280" role="img" aria-label="Venn regions for even and multiple of 3 on a 12-sided die (svg_diagram)">  
<rect x="0" y="0" width="440" height="280" fill="`#ffffff`" />  
<text x="220" y="22" text-anchor="middle" font-size="14" fill="`#111111`">12-sided die as Venn regions (svg_diagram)</text>  
<rect x="10" y="34" width="420" height="238" fill="none" stroke="`#333333`" />  
<circle cx="170" cy="140" r="90" fill="`#4a90d9`" fill-opacity="0.25" stroke="`#1f5f99`" />  
<circle cx="280" cy="140" r="90" fill="`#f5a623`" fill-opacity="0.25" stroke="`#a86b00`" />  
<g text-anchor="middle" fill="`#111111`" font-size="15">  
<text x="142" y="87" font-size="12">A: even</text>  
<text x="302" y="87" font-size="12">B: multiple of 3</text>  
<text x="135" y="135">2, 4</text>  
<text x="135" y="158">8, 10</text>  
<text x="225" y="135">6</text>  
<text x="225" y="158">12</text>  
<text x="315" y="147">3, 9</text>  
<text x="135" y="190" font-size="12">4 outcomes</text>  
<text x="225" y="190" font-size="12">2</text>  
<text x="315" y="190" font-size="12">2 outcomes</text>  
<text x="220" y="257">Neither: 1, 5, 7, 11</text>  
</g>  
</svg>

Count circle A (6), then circle B (4). The middle region {6, 12} was counted in **both** passes. It belongs in the answer once, so remove **one** of the two copies:

$$
\text{count}(A \text{ or } B) = 6 + 4 - 2 = 8
$$

Divide every count by $n$ to get the **overlap correction**:

$$
P(A \text{ or } B) = P(A) + P(B) - P(A \text{ and } B)
$$

If the events are mutually exclusive, $P(A \text{ and } B) = 0$, and this becomes the rule from Step 2.

#### Which rule?

```mermaid
flowchart TD
    Q["Question about one trial"] --> W{"Which word?"}
    W -->|"not A"| C["1 - P(A)"]
    W -->|"A or B"| O{"Can one outcome be in both?"}
    O -->|"No"| E["P(A) + P(B)"]
    O -->|"Yes"| S["P(A) + P(B) - P(A and B)"]
```

#### Test it by simulation

In this script, `roll % 3` is the remainder after dividing by 3, so `roll % 3 == 0` means "multiple of 3".

```python
import random

random.seed(1)
trials = 12000
even = three = both = either = 0

for t in range(trials):
    roll = random.randint(1, 12)
    a = roll % 2 == 0
    b = roll % 3 == 0
    if a:
        even += 1
    if b:
        three += 1
    if a and b:
        both += 1
    if a or b:
        either += 1

print("either:   ", either / trials)
print("plain sum:", (even + three) / trials)
print("corrected:", (even + three - both) / trials)
```

> [!question] Predict Before Running  
> Which two printed values will match exactly, and why?

> [!check]- Answer & Why  
> `either` and `corrected` match exactly. Each roll with `a or b` adds 1 to `either`. It also adds a net 1 to `even + three - both`: either $1 + 0 - 0$, $0 + 1 - 0$, or $1 + 1 - 1$.
>
> Counting predicts that both will be near $0.667$, while the plain sum will be near $0.833$. The exact digits come from the random draws.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

Draw one card from cards numbered 1 to 20. Find P(multiple of 4 or multiple of 5), then P(neither).

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the events | A = {4, 8, 12, 16, 20}, B = {5, 10, 15, 20} | Listing makes shared outcomes visible |
| 2. Check overlap | A and B = {20} | This decides which OR rule applies |
| 3. Apply the rule | $\frac{5}{20} + \frac{4}{20} - \frac{1}{20} = \frac{8}{20}$ | Card 20 was counted twice, so remove one copy |
| 4. Use NOT | $1 - \frac{8}{20} = \frac{12}{20}$ | "Neither" means **not** (A or B) |

**Check by listing:** A or B = {4, 5, 8, 10, 12, 15, 16, 20}, which has 8 cards.

#### Faded example

> [!question] Complete steps 3 and 4  
> Cards are numbered 1 to 30. A is "multiple of 3" and B is "multiple of 5".
>
> 1. $\text{count}(A) = 10$ and $\text{count}(B) = 6$.
> 2. A and B = {15, 30}.
> 3. P(A or B) = ?
> 4. P(neither) = ?

> [!check]- Answer & Why  
> 3. $\frac{10}{30} + \frac{6}{30} - \frac{2}{30} = \frac{14}{30}$. Cards 15 and 30 each appear in both lists, so one extra copy of each is removed.  
> 4. $1 - \frac{14}{30} = \frac{16}{30}$. "Neither" is the complement of "A or B".

#### Repair 1: "P(A or B) is always P(A) + P(B)"

**This is false.** The 12-sided die is a counterexample: the plain sum gives $10/12$, but listing gives $8/12$. One counterexample is enough to defeat an "always" claim.

Notice that $10/12$ is below 1 and still wrong. A reasonable-looking total does not show that you were allowed to add. Check for overlap every time.

#### Repair 2: "A total above 1 just means very likely"

**This is false.** On the 12-sided die, let E be "9 or less" and F be "even":

$$
P(E) + P(F) = \frac{9}{12} + \frac{6}{12} = \frac{15}{12}
$$

That would mean 15 favorable faces on a die with 12 faces. A part cannot be larger than its whole, so a probability above 1 signals an error.

> [!question] Repair it  
> Find the correct value of P(E or F).

> [!check]- Answer & Why  
> E and F = {2, 4, 6, 8}, so $\frac{9}{12} + \frac{6}{12} - \frac{4}{12} = \frac{11}{12}$. Only face 11 fails both filters. The large excess came from counting four faces twice.

### Exit Check (Production & Transfer)

Answer these without looking back.

> [!question] 1. Rebuild and explain  
> Draw two overlapping events in a box. Use your picture to build the rules for "not A" and "A or B". Explain why the overlap is subtracted exactly once.

> [!check]- Answer & Why
>
> - **Not A** is everything in the box outside circle A. Its count is $n - \text{count}(A)$, so $P(\text{not } A) = 1 - P(A)$.
> - **A or B** is everything inside at least one circle. Adding the two circles counts the middle twice, so $P(A \text{ or } B) = P(A) + P(B) - P(A \text{ and } B)$.
>
> Subtracting nothing would leave two copies of the middle. Subtracting it twice would remove it completely, although those outcomes satisfy "A or B".

> [!question] 2. Find the missing overlap  
> A group has 200 students. 130 drink coffee, 90 drink tea, and 40 drink neither. One student is picked at random. What is the probability that the student drinks both?

> [!check]- Answer & Why  
> "Coffee or tea" is the complement of "neither", so it contains $200 - 40 = 160$ students.
>
> Then $160 = 130 + 90 - \text{both}$, so $\text{both} = 60$. The probability is $60/200 = 0.30$.
>
> The overlap rule is an equation, so you can solve it for whichever single quantity is missing.

> [!question] 3. Diagnose a claim  
> Among 10 equally likely simulated weekends, 6 have rain on Saturday and 7 have rain on Sunday. A friend says: "P(rain on Saturday or Sunday) is 1.3, so it is very likely." What is wrong, and what can you say about the true value?

> [!check]- Answer & Why  
> A probability cannot exceed 1. The friend counted weekends with rain on both days twice.
>
> The exact value cannot be found without the overlap. The overlap is at least $6 + 7 - 10 = 3$ weekends and at most 6. So "A or B" covers between 7 and 10 weekends, giving a probability from $0.7$ to $1$.

> [!question] 4. Transfer to hash collisions  
> Three files are each assigned to one of 10 storage slots, and all $10^3$ assignments are equally likely.
>
> (a) Find P(at least two files share a slot).
>
> (b) Each of the 3 possible pairs of files matches with probability $0.1$. Why is the answer to (a) not $0.3$?

> [!check]- Answer & Why  
> (a) Count the complement, "all slots different": $10 \times 9 \times 8 = 720$ assignments. So the probability of a shared slot is $1 - 0.720 = 0.280$.
>
> (b) The three pair-match events are not mutually exclusive. In 10 assignments, all three files share a slot. Each of those 10 is counted three times in $0.3$ but belongs once. Removing the two extra copies gives $0.3 - 2(0.01) = 0.28$.

### Retention Anchors

**Core primitives**

- **NOT:** $P(\text{not } A) = 1 - P(A)$
- **OR:** $P(A \text{ or } B) = P(A) + P(B) - P(A \text{ and } B)$
- **Mutually exclusive:** no shared outcome, so the last term is 0.

**Causal links**

- An outcome is in A or outside it → the two counts make up the whole → subtract from 1.
- An outcome is in both events → adding counts it twice → subtract one copy.
- "At least one" is awkward to count → count "none" → use the complement.

**Boundary conditions**

- This unit justifies the rules by counting **equally likely** outcomes. The next unit examines what lies underneath them more generally.
- "Or" here includes both. For **exactly one** of A or B, remove both copies of the overlap: $P(A) + P(B) - 2P(A \text{ and } B)$.
- A and "not A" are always mutually exclusive, but mutually exclusive events need not be complements. "Less than 3" and "greater than 9" leave faces 3 through 9 uncovered.
- The two-event formula does not directly cover three overlapping events. Draw the regions and count each one once.
