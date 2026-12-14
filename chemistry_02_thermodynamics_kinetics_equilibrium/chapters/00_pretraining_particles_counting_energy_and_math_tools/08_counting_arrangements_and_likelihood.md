## Counting Arrangements and Likelihood

### Advance Organizer

**Where you are.** This is unit 8 of 57, still in Chapter 0, where you collect the tools the rest of the course leans on. Later chapters ask questions like "will this reaction go on its own?" and "which way does an equilibrium shift?" Many of those questions come down to one idea: *of all the ways particles could be arranged, which overall result can happen in the most ways?* This unit gives you the counting skill for that.

**What you already have.** You are comfortable with fractions, decimals, and percentages. For example, $3/8$ means $3 \div 8 = 0.375$, which is $37.5\%$. You also know powers of ten and what atoms, molecules, and phase labels mean.

**The problem this unit solves.** You will learn to:

1. List every possible outcome of a few simple choices.
2. Count the outcomes quickly without listing them all.
3. Turn a count into a likelihood.

**Words to pin down now.**

- **Outcome:** one complete way things can turn out, such as the sequence HTHT from four coin flips.
- **Overall result:** a *group* of outcomes that share a feature, such as "exactly two heads."
- **Equally likely:** no outcome is favored over any other.

> [!question] Entry Prediction  
> You flip a fair coin four times. Commit to answers before reading on.  
> (a) Which is more likely: the exact sequence **HHHH** or the exact sequence **HTHT**?  
> (b) Which is more likely: the overall result "**all four heads**" or "**exactly two heads and two tails**"? By roughly how much?

> [!check]- Answer & Why  
> (a) They are **equally likely**. Each exact sequence is one outcome among 16 equally likely outcomes, so each has probability $1/16$. HTHT only *feels* more likely because it looks "random."  
> (b) "Exactly two heads" is far more likely. Six different sequences give that result, and only one sequence gives all heads. That is $6/16 = 37.5\%$ versus $1/16 = 6.25\%$, about six times as likely. The rest of the unit builds the counting that shows this.

### Concrete-to-Abstract Model

**Step 1: one choice at a time.** One coin has 2 outcomes, H and T. Add a second coin. Whichever way coin 1 lands, coin 2 still has both options, because the coins do not affect each other. Choices that do not affect each other are called **independent**. The tree below shows every path.

```mermaid
graph TD
  S["Start"] --> A1["Coin 1: H"]
  S --> A2["Coin 1: T"]
  A1 --> B1["Coin 2: H gives HH"]
  A1 --> B2["Coin 2: T gives HT"]
  A2 --> B3["Coin 2: H gives TH"]
  A2 --> B4["Coin 2: T gives TT"]
```

The tree has 2 branches at the first choice, and each of those splits into 2 more. That gives $2 \times 2 = 4$ outcomes.

**The multiplication rule.** For independent choices, the total number of outcomes is the number of options for the first choice times the number for the second, and so on. Four coins give $2 \times 2 \times 2 \times 2 = 2^4 = 16$ outcomes. You do not have to list them to know there are 16.

**Step 2: list and group them.** Here are all 16 outcomes for four coins, grouped by the overall result "number of heads."

| Overall result | Sequences that produce it | Count | Probability |
| --- | --- | --- | --- |
| 0 heads | TTTT | 1 | $1/16 = 6.25\%$ |
| 1 head | HTTT, THTT, TTHT, TTTH | 4 | $4/16 = 25\%$ |
| 2 heads | HHTT, HTHT, HTTH, THHT, THTH, TTHH | 6 | $6/16 = 37.5\%$ |
| 3 heads | HHHT, HHTH, HTHH, THHH | 4 | $4/16 = 25\%$ |
| 4 heads | HHHH | 1 | $1/16 = 6.25\%$ |

The counts add up to $1 + 4 + 6 + 4 + 1 = 16$, which is a useful check that you missed nothing.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 210" role="img" width="360" height="210">  
 <title>(svg_diagram) Number of four-coin sequences for each heads count: 1, 4, 6, 4, 1</title>  
 <line x1="20" y1="170" x2="340" y2="170" stroke="currentColor" stroke-width="1.5" />  
 <rect x="30" y="150" width="48" height="20" fill="currentColor" opacity="0.55" />  
 <rect x="90" y="90" width="48" height="80" fill="currentColor" opacity="0.55" />  
 <rect x="150" y="50" width="48" height="120" fill="currentColor" opacity="0.85" />  
 <rect x="210" y="90" width="48" height="80" fill="currentColor" opacity="0.55" />  
 <rect x="270" y="150" width="48" height="20" fill="currentColor" opacity="0.55" />  
 <text x="54" y="144" text-anchor="middle" font-size="14" fill="currentColor">1</text>  
 <text x="114" y="84" text-anchor="middle" font-size="14" fill="currentColor">4</text>  
 <text x="174" y="44" text-anchor="middle" font-size="14" fill="currentColor">6</text>  
 <text x="234" y="84" text-anchor="middle" font-size="14" fill="currentColor">4</text>  
 <text x="294" y="144" text-anchor="middle" font-size="14" fill="currentColor">1</text>  
 <text x="54" y="190" text-anchor="middle" font-size="13" fill="currentColor">0 H</text>  
 <text x="114" y="190" text-anchor="middle" font-size="13" fill="currentColor">1 H</text>  
 <text x="174" y="190" text-anchor="middle" font-size="13" fill="currentColor">2 H</text>  
 <text x="234" y="190" text-anchor="middle" font-size="13" fill="currentColor">3 H</text>  
 <text x="294" y="190" text-anchor="middle" font-size="13" fill="currentColor">4 H</text>  
 <text x="180" y="18" text-anchor="middle" font-size="13" fill="currentColor">Sequences per overall result</text>  
</svg>

**Step 3: the same math for particles.** Take four **labeled** particles, meaning you can tell them apart, say A, B, C, D. Put them in a box with two identical halves. Each particle is in the left half (call that H) or the right half (call that T). This is the same problem as four coins. There are $2^4 = 16$ arrangements, and the even split "2 left, 2 right" can happen in 6 of them. All four on the left can happen in only 1.

**The invariant (the idea that stays fixed):**

$$
\text{probability of an overall result} = \frac{\text{number of outcomes that give that result}}{\text{total number of outcomes}}
$$

**Boundary condition:** this works *only when every basic outcome is equally likely.*

**Scaling up.** With 10 labeled particles there are $2^{10} = 1024$ arrangements. All 10 on the left is $1/1024 \approx 0.1\%$. A 5–5 split can happen in 252 ways, so $252/1024 \approx 24.6\%$. Splits of 4–6, 5–5, or 6–4 together cover $672/1024 \approx 65.6\%$. With 100 particles, $2^{100} = (2^{10})^{10} \approx (10^3)^{10} = 10^{30}$ arrangements, and exactly one of them has everything on the left. A real sample holds on the order of $10^{23}$ particles, so almost all arrangements look close to evenly spread. That is why you never see all the air in a room drift into one corner.

### Worked → Faded Practice + Misconception Repair

**Worked Example.** Three labeled particles X, Y, Z are each in the left (L) or right (R) half of a box. What is the probability that exactly two are on the left?

1. **Count the total with the multiplication rule.** Each particle has 2 options and the choices are independent, so the total is $2 \times 2 \times 2 = 8$.  
   *Why:* the total is the denominator, so it must include every arrangement, not only the ones you care about.
2. **List the arrangements for exactly two on the left.** These are XY on the left with Z right (LLR), XZ left with Y right (LRL), and YZ left with X right (RLL). That is 3 arrangements.  
   *Why:* "exactly two left" means exactly one particle is on the right, and any of the three can be that one.
3. **Check that the basic outcomes are equally likely.** The halves are identical and nothing favors a side, so each of the 8 arrangements is equally likely.  
   *Why:* the fraction rule is only valid under this condition. Skipping this check is how wrong answers sneak in.
4. **Divide.** $3/8 = 0.375 = 37.5\%$.

**Faded Example A.** Four labeled particles A–D are in the same two-halved box. Find the probability that exactly **one** particle is in the right half.

Total arrangements: $2^4 = 16$. Equally likely? Yes, same box. Now complete the missing steps.

> [!question] Faded Step  
> (i) How many arrangements have exactly one particle on the right? (ii) What is the probability, as a fraction and a percentage?

> [!check]- Answer & Why  
> (i) **4.** The single particle on the right can be A, B, C, or D, and every other particle is then forced onto the left.  
> (ii) $4/16 = 1/4 = 25\%$. This matches the "1 head" row of the coin table, which is the same problem in different words.

**Faded Example B.** You roll a fair six-sided die and flip a fair coin. The two are independent. What is the probability of an **even number and heads**?

> [!question] Faded Step  
> Use the multiplication rule for the total, then count the outcomes that qualify.

> [!check]- Answer & Why  
> Total: $6 \times 2 = 12$ outcomes. The rule works even when the choices have different numbers of options. Qualifying outcomes: 2H, 4H, 6H, which is 3. Probability: $3/12 = 1/4 = 25\%$. All 12 outcomes are equally likely because the die and coin are fair.

**Misconception 1: "HHHH is less likely than HTHT."**

The table says otherwise. HHHH is one outcome and HTHT is one outcome, and each is $1/16$. The feeling that HTHT is more likely comes from comparing the wrong things. HTHT *looks like* the large group "a mix of heads and tails" (14 of the 16 sequences). HHHH *looks like* a tiny group (1 sequence). Likelihood is about the *number of arrangements* behind a result, not how patterned a single arrangement looks.

**Misconception 2: "After a run of heads, tails is due."**

Count it. Take all $2^5 = 32$ sequences of five flips. Only two begin with HHHH: HHHHH and HHHHT. They are equally likely, so the fifth flip is 50% tails, no more and no less. The coin has no memory, and "independent" means exactly that earlier results do not change the options later. A run of four heads is rare as a *group* ($1/16$). But once it has happened, it changes nothing about the next flip. You will meet the chemical version of this error later: believing a system "owes" a push in some direction because of what it did before.

**Boundary: likelihood is about where, not how fast.** Counting tells you which overall result is most likely *if the particles can freely shuffle among all arrangements.* It does not tell you how long the shuffling takes, or whether something blocks it. Chemistry separates these two questions. The first is a *thermodynamic* question (where does the system end up?). The second is a *kinetic* question (how fast does it get there?). A later chapter contrasts the two directly. For now, remember that counting answers only the first.

### Exit Check (Production & Transfer)

> [!question] Exit Check 1: Causal explanation  
> In your own words, explain why "exactly two heads in four flips" is much more likely than "four heads," even though every exact sequence has the same probability. Use the words *outcome*, *overall result*, and *count* in your answer.

> [!check]- Answer & Why  
> Each exact sequence is one outcome, and all 16 outcomes are equally likely at $1/16$. But "exactly two heads" is an *overall result* that groups 6 outcomes, while "four heads" groups only 1. Probability is the *count* of outcomes in the group divided by the total, so $6/16$ beats $1/16$. The result is not favored by any single sequence. It simply has more sequences behind it.

> [!question] Exit Check 2: Novel application  
> Five labeled particles are in a box with two identical halves. (a) How many arrangements are there in total? (b) What is the probability that all five are on the left? (c) What is the probability of exactly four on the left? (d) The even-looking splits are 3 left–2 right and 2 left–3 right, which can happen in 10 ways each. What is the combined probability of those two, and is it the most likely overall outcome group?

> [!check]- Answer & Why  
> (a) $2^5 = 32$.  
> (b) $1/32 \approx 3.1\%$, because only one arrangement has everyone on the left.  
> (c) Exactly one particle is on the right, and it can be any of 5 particles, so $5/32 \approx 15.6\%$.  
> (d) $(10 + 10)/32 = 20/32 = 62.5\%$. Yes, the near-even splits together are the most likely group. Check: $1 + 5 + 10 + 10 + 5 + 1 = 32$, so no arrangement was missed.

> [!question] Exit Check 3: Boundary condition  
> A bag holds 1 red marble and 9 blue marbles. A student says, "There are two outcomes, red or blue, so the probability of red is $1/2$." Find the error and give the correct probability.

> [!check]- Answer & Why  
> The two *colors* are not equally likely basic outcomes, so the fraction rule cannot be applied to them. The equally likely basic outcomes are the **10 individual marbles**, assuming a fair, blind draw. One marble gives red, so the probability is $1/10 = 10\%$. The fix is to count equally likely outcomes, not just the labels people happen to use.

### Retention Anchors

- **Core primitives:** an *outcome* is one complete way things can turn out. An *overall result* is a group of outcomes. The *multiplication rule* gives the total for independent choices: $2 \times 2 \times \dots$, so $n$ coins give $2^n$.
- **Core formula:** probability of a result = (outcomes giving it) ÷ (total outcomes).
- **Causal edges:** more arrangements behind a result means a more likely result. With many particles, the roughly even split has overwhelmingly more arrangements than any lopsided one.
- **Misconceptions refuted:** a single patterned sequence is not less likely than an unpatterned one. A past run does not make the opposite "due," because independent choices carry no memory.
- **Boundary conditions:** counting fractions gives probability *only* when the basic outcomes are equally likely. Counting says where a freely shuffling system tends to end up, not how fast it gets there.
- **Next:** unit 9 (ch00.it09) turns from counting to charge, current, and voltage.
