## Among the Alarms, How Many Are Real?

### Advance Organizer

**Where you are:** Chapter 4 of 9, *Bayesian Updating from Counts*. This unit shows how to revise a chance after a warning arrives, using only counting.

**What you bring:**

- **Multiplying along paths, adding across them:** multiply the shares along one route through a tree, then add the routes that end in the result you care about.
- **Reference classes and base rates:** the base rate is how common something is in a suitable comparison group, before you look at the details of one case.
- **Out of how many?** Every percentage is a share of *some particular group*. This unit turns on which group that is.

**The problem this solves:** A test comes back positive, a fraud screen flags a payment, or a risk memo reports a warning sign. An **alarm** here means any such signal. You need to know how often an alarm like this one turns out to be real.

> [!question] Entry Prediction  
> A bank screens transfers for fraud (numbers made up for illustration):
>
> - 2% of transfers are fraudulent.
> - The screen flags 90% of fraudulent transfers.
> - It also wrongly flags 5% of honest transfers.
>
> A transfer has just been flagged. Is the chance that it is fraud closest to **95%, 90%, 27% or 2%**? Commit to one, and say what drove your choice.

> [!check]- Answer & Why  
> **About 27%.** The 90% describes what happens to *fraudulent* transfers. You were asked about *flagged* transfers, which is a different group. Honest transfers are so numerous that even a small share of them produces more flags than the fraud does.
>
> If you chose 90% or 95%, you answered with a number about how the screen behaves. If you chose 2%, you ignored that the flag is informative: it raised the chance from 2% to about 27%.

### Concrete-to-Abstract Model

#### Concrete: a sieve

Picture a large heap of tawny pebbles hiding a few gold flakes. You shake it through a sieve that holds on to nearly every flake and lets most pebbles fall through. What stays in the sieve is still mostly pebbles, because there were so many pebbles to begin with.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![A sieve filters a large heap of pebbles containing a few gold flakes. It retains nearly all the flakes plus a larger number of pebbles, while one flake slips through with the fallen pebbles.](Attachments/ch04_it01_v1.jpg)
*The sieve keeps the gold, yet most of what it holds is pebbles.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

**How the picture maps:** the heap is all cases, gold flakes are real problems, pebbles are everything else, whatever stays in the sieve is the set of alarms, and the flake that slips through is a missed problem.

**Where it breaks:** in a real sieve you can look inside and pick out the gold. Real and false alarms arrive looking the same, so telling them apart takes a further check.

#### Representational: push 1,000 transfers through the tree

```mermaid
flowchart TD
    A["1,000 transfers"] -->|"2% fraud"| F["20 fraud"]
    A -->|"98% honest"| H["980 honest"]
    F -->|"90% flagged"| TP["18 real alarms"]
    F -->|"10% not flagged"| FN["2 missed"]
    H -->|"5% flagged"| FP["49 false alarms"]
    H -->|"95% not flagged"| TN["931 correctly passed"]
    TP --> ALL["67 alarms in total"]
    FP --> ALL
```

The same four end counts fit in a table:

|  | Flagged | Not flagged | Row total |
| --- | --- | --- | --- |
| **Fraud** | 18 | 2 | 20 |
| **Honest** | 49 | 931 | 980 |
| **Column total** | 67 | 933 | 1,000 |

- **Across the Fraud row:** of 20 frauds, 18 are flagged, which is $18/20 = 90\%$.
- **Down the Flagged column:** of 67 flags, 18 are fraud, which is $18/67 \approx 27\%$.

Both fractions have 18 on top. They differ only in the group on the bottom.

#### Abstract: naming the parts

A **conditional probability** is the chance of something *within the group where something else is true*. It is written $P(A \mid B)$ and read "the chance of A, given B". In counts:

$$
P(A \mid B) = \frac{\text{cases with both A and B}}{\text{all cases with B}}
$$

The part after the bar tells you which group goes on the bottom.

| Name | Written as | Plain meaning | Here |
| --- | --- | --- | --- |
| **Detection rate** | $P(\text{alarm} \mid \text{problem})$ | Share of real problems that get flagged | $18/20 = 90\%$ |
| **False-alarm rate** | $P(\text{alarm} \mid \text{no problem})$ | Share of non-problems that get flagged | $49/980 = 5\%$ |
| **The reversed question** | $P(\text{problem} \mid \text{alarm})$ | Share of alarms that are real | $18/67 \approx 27\%$ |

**Reversing the condition** means swapping the two sides of the bar. It changes the group you are counting within, so it generally changes the answer.

The invariant, which holds for any alarm:

$$
\text{share of alarms that are real} = \frac{\text{real alarms}}{\text{real alarms} + \text{false alarms}}
$$

#### Why the base rate matters so much

Keep the same screen (90% detection, 5% false alarms) and change only how common fraud is:

| Base rate | Real alarms per 1,000 | False alarms per 1,000 | Share of alarms that are real |
| --- | --- | --- | --- |
| 2% | 18 | 49 | 27% |
| 10% | 90 | 45 | 67% |
| 20% | 180 | 40 | 82% |
| 50% | 450 | 25 | 95% |

The screen never changed. The **mix of cases fed into it** did. A rare problem leaves few cases that can produce real alarms and many that can produce false ones.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the supplier memo

A memo says: *"Our warning model flagged 80% of the suppliers that later failed. This supplier is flagged, so it is very probably going under. Switch now."*

You find that 5% of comparable suppliers fail within a year, and that the model also flags 10% of suppliers that survive.

| Step | Working | Why this step |
| --- | --- | --- |
| 1. State the question | $P(\text{fail} \mid \text{flag})$ | The memo gives $P(\text{flag} \mid \text{fail})$, which is the reverse. |
| 2. Split 1,000 by base rate | 50 fail, 950 survive | This fixes the size of each group before the model speaks. |
| 3. Apply each rate to its own group | $80\% \times 50 = 40$ real flags; $10\% \times 950 = 95$ false flags | Each rate is a share of one group only. |
| 4. Collect every flag | $40 + 95 = 135$ | You know a flag occurred, so flagged suppliers are now your whole group. |
| 5. Divide | $40/135 \approx 30\%$ | Real flags out of all flags. |

The memo's "very probably" is wrong: about 7 in 10 flagged suppliers survive.

**Now the decision.** Suppose switching costs $30,000, and a failure while you still depend on the supplier costs $200,000, which switching avoids entirely. The break-even probability is $30{,}000 / 200{,}000 = 15\%$.

- **Flagged supplier:** staying has an expected loss of $(40/135) \times 200{,}000 \approx 59{,}000$ dollars, more than the cost of switching. **Switch.**
- **Unflagged supplier:** 10 failures among 865 unflagged suppliers is about 1.2%, an expected loss of about $2,300. **Stay.**

The memo's action survives, but its stated reason does not. A 30% chance can justify acting without being anywhere near certain.

#### Faded example: the weld scanner

A scanner checks welds. 4% of welds are cracked. The scanner flags 95% of cracked welds and 10% of sound welds.

> [!question] Finish the tree  
> Steps 1 and 2 are done: you want $P(\text{cracked} \mid \text{flag})$, and 1,000 welds split into **40 cracked** and **960 sound**.
>
> 3. How many real flags and how many false flags?
> 4. How many flags in total?
> 5. What share of flagged welds are cracked?
> 6. A manager says, "The scanner is 95% right, so scrap whatever it flags." What is wrong with that reason?

> [!check]- Answer & Why  
> 3. Real flags: $95\% \times 40 = 38$. False flags: $10\% \times 960 = 96$. Each rate applies only to its own group.  
> 4. $38 + 96 = 134$. Every flag counts, whatever caused it.  
> 5. $38/134 \approx 28\%$.  
> 6. The 95% is a share of *cracked* welds. Among *flagged* welds, about 72 in 100 are sound. Scrapping might still be the better choice if a missed crack were disastrous and welds were cheap, but that needs a comparison of expected values, using 28% and not 95%.

#### Misconception repair: "the two directions are the same"

The tempting claim is $P(\text{alarm} \mid \text{problem}) = P(\text{problem} \mid \text{alarm})$.

An everyday case shows the flaw. Nearly every dog has four legs, but most four-legged animals are not dogs. $P(\text{four legs} \mid \text{dog})$ is high while $P(\text{dog} \mid \text{four legs})$ is low.

Three related traps come from the same slip:

- **"A 5% false-alarm rate means 5% of alarms are false."** It means 5% of *honest transfers* are flagged. Among the alarms, $49/67 \approx 73\%$ are false.
- **"The screen is accurate, so trust the flag."** It makes the right call on $(18 + 931)/1{,}000 \approx 95\%$ of transfers, yet a flag is right only 27% of the time. A "screen" that never flags anything would be right 98% of the time and catch nothing.
- **"I feel 90% sure, so I am probably right about 90% of the time."** If you say "90% sure it is fraud" at every flag and the figures above hold, your hit rate will be about 27%. That is a calibration gap of 63 percentage points.

The two directions are equal only when the **number of false alarms equals the number of misses**, because then both fractions have the same bottom. In the bank table those counts are 49 and 2.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "This detector catches 99% of problems and has only a 1% false-alarm rate, so a flag is 99% reliable." In your own words, explain how this can be badly wrong. Support it with counts where the problem affects 1 case in 1,000.

> [!check]- Answer & Why  
> The 99% is measured within problem cases. Reliability of a flag is measured within flagged cases, which also include false alarms from the much larger problem-free group.
>
> Take 100,000 cases: 100 have the problem and 99 are flagged. Of the 99,900 without it, 999 are flagged. A flag is real in $99/(99 + 999) \approx 9\%$ of cases.
>
> A complete explanation names both the **change of group** and the **rarity** that makes the false alarms outnumber the real ones.

> [!question] 2. Apply it somewhere new  
> An investment memo says: "70% of big-winner startups had a repeat founder, so a startup with a repeat founder is a strong bet." Suppose 2% of comparable startups become big winners, and 30% of the others also have repeat founders.
>
> (a) What share of repeat-founder startups become big winners?  
> (b) You would stake $100,000. A winner returns $3,000,000 in total and anything else returns nothing. Does the expected value favor the bet?

> [!check]- Answer & Why  
> **(a)** The "alarm" is *repeat founder*, and the 70% is $P(\text{repeat founder} \mid \text{winner})$. You need the reverse. Of 1,000 startups, 20 are winners and 14 of those have repeat founders. Of the other 980, 294 have repeat founders. So $14/(14 + 294) = 14/308 \approx 4.5\%$.
>
> **(b)** Expected value is $(14/308) \times 3{,}000{,}000 - 100{,}000 \approx 36{,}000$ dollars, so it is positive. The break-even probability is $100{,}000/3{,}000{,}000 \approx 3.3\%$.
>
> The repeat founder is informative, since it lifts the chance from 2% to about 4.5%. But about 21 in 22 such bets still lose the whole stake, so a positive expected value does not make it safe to stake money whose loss would ruin you.

### Retention Anchors

**Core primitives**

- **Conditional probability $P(A \mid B)$:** the share of B cases that also have A.
- **Detection rate:** flagged share of real problems.
- **False-alarm rate:** flagged share of non-problems.
- **Reversing the condition:** swapping which group goes on the bottom.

**Procedure:** take 1,000 cases (or more, if the problem is very rare), split by base rate, apply each rate to its own group, collect all alarms, then divide the real alarms by that total.

**Causal edges**

- Rarer problem → fewer real alarms and more possible false alarms → smaller share of alarms that are real.
- Lower false-alarm rate → fewer false alarms → larger share of alarms that are real.
- Revised chance → compare with the break-even probability → decision.

**Boundary conditions**

- The base rate must fit the cases actually being screened. Transfers already picked out as suspicious form a different reference class from all transfers.
- Detection and false-alarm rates are estimates too. Small samples can make them noisy.
- An alarm can raise a chance a lot and still leave it below 50%.
- A low chance can still justify action when the loss from missing the problem is large.
