## The p-Value as a Tail Proportion

### Advance Organizer

**Where you are.** In the last unit you built a **null world**: a simulation in which the "nothing special is going on" explanation is true by construction. This unit turns that simulation into one number and a decision rule.

**What you bring.**

- **Null world (ch03.it01):** you choose a **null model** (the chance rule for "nothing special"), a **test statistic** (one number summarising the data), and simulate that number many times to get its **null distribution**.
- **Conditioning (ch00.it06):** $P(A \mid B)$ is the share of $B$ cases that are also $A$, and swapping $A$ and $B$ usually changes the answer.

**The problem solved.** "My result looks unusual" is an opinion. "The null world produces a result at least this unusual in 2 of every 100 runs" is something another person can check.

**Running case.** A taster claims to tell tap water from bottled water. Each of 20 cups is filled by a fresh coin toss, hidden from the taster. She gets no feedback and names 15 correctly.

> [!question] Entry Prediction  
> You simulate 10,000 sessions of pure guessing, and 223 of them reach 15 or more correct.
>
> 1. Which sentence does $223/10000$ support?
>    - (a) There is about a 2.2% chance she is guessing.
>    - (b) A pure guesser gets 15 or more in about 2.2% of sessions.
>    - (c) A pure guesser gets exactly 15 in about 2.2% of sessions.
> 2. If you decide *after* seeing her score whether "unusually high" or "unusually low" counts, does your risk of a false alarm change?
>
> Commit to both answers before reading on.

> [!check]- Answer & Why
>
> 1. **(b).** Every simulated session was produced by a guesser, so the 2.2% describes what guessers do. It cannot say how likely it is that she *is* one. Option (c) is wrong because the count includes 15, 16, 17 and higher.
> 2. **Yes, it can roughly double.** You give chance two ways to impress you while reporting only one of them.

### Concrete-to-Abstract Model

#### 1. Write the plan before the data

| Choice | Taster plan | Why it is fixed first |
| --- | --- | --- |
| Null model | Each cup: correct with chance 0.5, independently | It describes guessing under this cup-filling rule |
| Test statistic | Number correct out of 20 | Larger means better discrimination |
| Direction | High scores count | Her claim is that she does *better* than guessing |
| Cutoff | 0.05 | So the result cannot move the goalposts |
| Stopping rule | Exactly 20 cups | The simulation must copy it |

#### 2. Run the null world

```python
import random

def one_session(n, chance):
    hits = 0
    for i in range(n):
        if random.random() < chance:
            hits = hits + 1
    return hits

random.seed(27)
sims = 10000
at_least_15 = 0
at_most_5 = 0
for s in range(sims):
    hits = one_session(20, 0.5)
    if hits >= 15:
        at_least_15 = at_least_15 + 1
    if hits <= 5:
        at_most_5 = at_most_5 + 1

print(at_least_15, at_least_15 / sims)
print(at_least_15 + at_most_5, (at_least_15 + at_most_5) / sims)
```

Printed output:

```plaintext
223 0.0223
419 0.0419
```

#### 3. See the tail

A **tail** is the far end of a distribution. Each bar below is the number of simulated sessions with that score.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" aria-label="(svg_diagram) Null distribution of correct answers with both tails shaded">  
<rect x="0" y="0" width="640" height="290" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" font-size="14" fill="#222">(svg_diagram) 10,000 sessions of pure guessing</text>  
<g fill="`#b8bec6`">  
<rect x="204" y="197.2" width="24" height="42.8" /><rect x="232" y="159.5" width="24" height="80.5" /><rect x="260" y="114.6" width="24" height="125.4" /><rect x="288" y="70.5" width="24" height="169.5" /><rect x="316" y="50" width="24" height="190" /><rect x="344" y="67.9" width="24" height="172.1" /><rect x="372" y="111.8" width="24" height="128.2" /><rect x="400" y="162.3" width="24" height="77.7" /><rect x="428" y="196.5" width="24" height="43.5" />  
</g>  
<g fill="`#7b5ea7`">  
<rect x="92" y="239" width="24" height="1" /><rect x="120" y="238.4" width="24" height="1.6" /><rect x="148" y="235.6" width="24" height="4.4" /><rect x="176" y="225.2" width="24" height="14.8" />  
</g>  
<g fill="`#d9621e`">  
<rect x="456" y="223.6" width="24" height="16.4" /><rect x="484" y="233.8" width="24" height="6.2" /><rect x="512" y="238.9" width="24" height="1.1" /><rect x="540" y="239" width="24" height="1" />  
</g>  
<line x1="30" y1="240" x2="625" y2="240" stroke="#222" stroke-width="1" />  
<line x1="468" y1="120" x2="468" y2="220" stroke="`#d9621e`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="468" y="112" text-anchor="middle" font-size="12" fill="#222">observed: 15</text>  
<text x="550" y="172" text-anchor="middle" font-size="12" fill="`#a8440b`">15 or more</text>  
<text x="550" y="189" text-anchor="middle" font-size="12" fill="`#a8440b`">223 runs</text>  
<text x="100" y="172" text-anchor="middle" font-size="12" fill="`#5b3f86`">5 or fewer</text>  
<text x="100" y="189" text-anchor="middle" font-size="12" fill="`#5b3f86`">196 runs</text>  
<g font-size="12" fill="#222" text-anchor="middle">  
<text x="48" y="257">0</text><text x="188" y="257">5</text><text x="328" y="257">10</text><text x="468" y="257">15</text><text x="608" y="257">20</text>  
</g>  
<text x="320" y="278" text-anchor="middle" font-size="12" fill="#222">number correct out of 20</text>  
</svg>

#### 4. Name the three ideas

**p-value.** The probability, *computed as if the null model were true*, of a test statistic at least as extreme as the one observed. Simulation estimates it:

$$
\hat p=\frac{\text{number of null simulations at least as extreme as the observation}}{\text{number of null simulations}}
$$

Here $\hat p = 223/10000 = 0.0223$. It is a Monte Carlo estimate, with Monte Carlo error of about $\sqrt{0.022\times 0.978/10000}\approx 0.0015$. Adding the binomial model's probabilities for 15 through 20 gives 0.0207, so formula and counting are answering the same question.

"At least as extreme" **includes ties**. Counting only scores *above* 15 gives 70 runs, or 0.007, which is wrong because it drops the 153 runs that matched her.

**One-sided versus two-sided.** This choice says what "extreme" means.

| Version | Question asked beforehand | What you count here | $\hat p$ |
| --- | --- | --- | --- |
| One-sided (high) | Is she *better* than guessing? | 15 or more | 0.0223 |
| Two-sided | Is she *different* from guessing, either way? | At least as far from 10 as 15 is: 15 or more, or 5 or fewer | 0.0419 |

Ten is the null model's expected score. A one-sided test can also point low, counting results at or below the observation.

**Significance level α** ("alpha"). The cutoff chosen before the data. If $p \le \alpha$, you **reject the null**: you declare the data too unusual under that model to keep treating it as your explanation. If $p > \alpha$, the rule does not fire.

Alpha is a promise about repeated use. When the null model is true and you follow the plan, the rule raises a false alarm in **at most** a share α of experiments. With whole-number scores, the actual share can be lower: for one-sided, 20 cups and α = 0.05, the cutoff is 15 correct, and guessers reach it only about 2% of the time.

```mermaid
flowchart TD
    A["Before data: null model, statistic, direction, alpha, stopping rule"]
    A --> B["Collect real data by that rule"]
    A --> C["Simulate the null world by the same rule"]
    B --> D["Observed statistic"]
    C --> E["Null distribution"]
    D --> F["Count simulations at least as extreme"]
    E --> F
    F --> G["p = count / simulations"]
    G --> H{"p at or below alpha?"}
    H -->|yes| I["Reject the null"]
    H -->|no| J["Rule does not fire"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a spinner that may have drifted

A game spinner is designed to land red 30% of the time. You want to know whether it has drifted **in either direction**. The plan is 50 spins and α = 0.05. You then see **22 reds**.

| Step | Action | Why |
| --- | --- | --- |
| 1. Null model | Each spin is red with chance 0.3, independently | This is "working as designed" |
| 2. Statistic | Number of reds | Drift shows up as too many or too few |
| 3. Direction | Two-sided | Either kind of drift matters, as stated beforehand |
| 4. Extreme | Expected $50\times0.3=15$; observed distance $22-15=7$; count 22 or more, or 8 or fewer | Both sides use the same distance |
| 5. Simulate | `one_session(50, 0.3)`, seed 11, 10,000 runs: 252 runs at 22 or more, 200 at 8 or fewer | The null world copies the 50-spin design |
| 6. p-value | $(252+200)/10000=0.0452$ | Share of the null world at least this far out |
| 7. Decide | $0.0452\le0.05$, so reject | Apply the cutoff written earlier |

**Conclusion in words:** "A spinner working as designed gives a red count this far from 15 in about 4.5% of 50-spin trials. At our 0.05 level, we reject the 30% model."

Notice that the two tails are unequal (252 and 200). Another two-sided convention doubles the observed side, giving 0.0504, which lands on the other side of α. This unit uses **distance from the expected value**. Whichever convention you use, declare it beforehand.

#### Faded example: your turn

A coin is flipped 20 times and shows **5 heads**. The plan, written beforehand: null chance 0.5, statistic = number of heads, **two-sided**, α = 0.05.

The same 20-trial, chance-0.5 simulation gave these tail tallies out of 10,000:

| Heads | 0 | 1 | 2 | 3 | 4 | 5 | 15 | 16 | 17 | 18 | 19 | 20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Runs | 0 | 0 | 2 | 15 | 41 | 138 | 153 | 58 | 10 | 2 | 0 | 0 |

> [!question] Complete the last steps
>
> 1. Which outcomes are at least as extreme as 5?
> 2. What is $\hat p$, and what is the decision?
> 3. Suppose the written plan had instead been one-sided, "too many heads". What would $\hat p$ be?

> [!check]- Answer & Why
>
> 1. Five is 5 below the expected 10, so count **5 or fewer, or 15 or more**.
> 2. Low side: $0+0+2+15+41+138=196$. High side: $153+58+10+2=223$. So $\hat p=419/10000=0.0419\le0.05$: reject the fair-coin model.
> 3. Count **5 or more heads**. Only 0 to 4 are excluded, which is 58 runs, so $\hat p=9942/10000=0.9942$. The rule does not fire. A plan that looks only for too many heads treats a shortage of heads as no evidence in its direction.

#### Misconception 1: "The p-value is the probability that the null is true"

The p-value is about $P(\text{data this extreme}\mid\text{null})$. The misreading swaps it into $P(\text{null}\mid\text{data})$.

Count it out. Suppose 1,000 separate experiments, where 900 have a true null and 100 have a real effect. The rule fires for 5% of true nulls and, we assume, for 60 of the 100 real effects.

|  | Rule fires | Rule does not fire | Total |
| --- | --- | --- | --- |
| Null true | 45 | 855 | 900 |
| Effect real | 60 | 40 | 100 |
| Total | 105 | 895 | 1,000 |

- $P(\text{fires}\mid\text{null}) = 45/900 = 5\%$
- $P(\text{null}\mid\text{fires}) = 45/105 \approx 43\%$

Now change the mix to 500 and 500, keeping both firing rates. The rule fires on 25 true nulls and 300 real effects, so $P(\text{null}\mid\text{fires})=25/325\approx8\%$. The cutoff stayed the same while this probability moved from 43% to 8%. It depends on how often nulls are true among the things you test, which the null simulation never looks at.

#### Misconception 2: "I can choose the side after seeing the data"

Flip a fair coin 100 times. The honest one-sided cutoff at α = 0.05 is 59 heads or more. A "peeker" instead picks whichever side the result landed on, so fires at 59 or more **or** 41 or fewer.

In 100,000 simulated fair-coin experiments (seed 3):

| Rule | False alarms | Rate |
| --- | --- | --- |
| Side fixed: high | 4,296 | 4.3% |
| Side picked afterwards | 4,296 + 4,483 = 8,779 | 8.8% |

The peeker reports "one-sided, α = 0.05" but runs a rule that fires about twice as often. A one-sided plan needs a reason that exists before the data.

#### Boundaries: when the number stops being trustworthy

The arithmetic always produces a number. It means what it says only if the simulation matches what really happened.

| What actually happened | Why the simple simulation is wrong | Consequence |
| --- | --- | --- |
| Kept adding cups and stopped once $p\le0.05$ | It assumed one fixed sample size | Checking after every cup from 10 to 100, guessers triggered the rule in **17.9%** of 20,000 runs (seed 8), against 4.4% with 100 fixed |
| One coin toss filled each *pair* of cups, and she knew it | Only 10 independent guesses exist, not 20 | For 16 correct, the independent-cups simulation gives 0.007; a pairs-aware one gives about 0.055 |
| Tried 20 separate true-null questions, reported the one that "worked" | α = 0.05 covers one planned test | With independent tests each firing 5% of the time, $P(\text{at least one})=1-0.95^{20}\approx64\%$ |
| Changed seeds until $\hat p$ dipped below α | You selected the Monte Carlo error you liked | Fix the run count; if $\hat p$ is close to α, use many more runs |

If zero runs out of 10,000 reach your observation, report "0 of 10,000 simulations". The true probability may be small without being zero.

**Do not confuse this with the bootstrap.** Both repeat a random process many times, but they answer different questions.

|  | Bootstrap distribution | Null distribution |
| --- | --- | --- |
| Generated from | Resamples of your data | The null model |
| Typically centred near | Your estimate | What the null predicts |
| Question | How much would my estimate vary? | How often would the null give something this extreme? |

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Explain the cause  
> A teammate says, "Our p-value is 0.045, so there is a 4.5% chance the new design does nothing." Explain what was actually computed and why it cannot support that sentence.

> [!check]- Answer & Why  
> The computation **assumed** the design does nothing, generated many results under that assumption, and found that 4.5% were at least as extreme as the real one. It is a share of simulated *results*, within a world where the null is true in every run. A probability that the null is true given the result would need further information, such as how often ideas like this have no effect and how often real effects produce such results.

> [!question] 2. New situation  
> A sign-up page has historically converted 10% of visitors. A redesigned page gets **8 sign-ups from 40 visitors**. The written plan: two-sided, α = 0.05, exactly 40 visitors. Assume visitors act independently.
>
> A simulation of the 10% null gave these tallies out of 10,000 (no run exceeded 12):
>
| Sign-ups | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Runs | 157 | 681 | 1402 | 1998 | 2038 | 1634 | 1030 | 610 | 277 | 121 | 36 | 13 | 3 |
>
> A colleague says, "We only care about improvements. Make it one-sided and ship." Find both p-values, apply the plan, and reply.

> [!check]- Answer & Why  
> Expected sign-ups are $40\times0.1=4$, and 8 is 4 away, so two-sided counts 0, or 8 and above.
>
> - High tail: $277+121+36+13+3=450$, so one-sided $\hat p=0.045$.
> - Add the 157 runs at zero: two-sided $\hat p=607/10000=0.061$.
>
> Under the written plan, $0.061>0.05$ and the rule does not fire. Switching now would choose the direction because it gives the wanted answer, so the advertised 0.05 false-alarm rate would no longer describe your procedure. A one-sided plan could have been defensible **if written beforehand**. You may report 0.045 only if you clearly label it as chosen after seeing the data, and it should not drive the decision as if planned. A future test on new visitors can declare one-sided from the start.

> [!question] 3. Produce a plan from scratch  
> You suspect a die shows six too often. Before rolling it, write everything needed to get a trustworthy p-value from 60 rolls. Then say what would happen if you saw only 4 sixes.

> [!check]- Answer & Why
>
> - **Null model:** each roll is a six with chance $1/6$, independently.
> - **Statistic:** number of sixes.
> - **Direction:** one-sided high, because the suspicion is "too often" and was stated before rolling.
> - **α:** a value fixed now, for example 0.05.
> - **Stopping rule:** exactly 60 rolls.
> - **Computation:** simulate many 60-roll sessions; $\hat p$ is the share with at least as many sixes as observed.
>
> With 4 sixes, below the expected 10, you count sessions with 4 *or more*. That is nearly all of them, so $\hat p$ is close to 1 and the rule does not fire. You do not flip to the low side.

### Retention Anchors

**Core primitives**

- **p-value:** the chance, under the null model, of a statistic at least as extreme as observed. Estimate it by counting, ties included.
- **One-sided / two-sided:** defines which outcomes count as extreme.
- **α:** the pre-chosen cutoff and the intended ceiling on false alarms when the null is true.

**Causal edges**

- The research question fixes the direction, and the direction fixes which tail is counted.
- A side chosen from the data opens extra routes to a false alarm, so the real rate exceeds the stated one.
- A simulation that does not copy the data collection produces a tail share for some other experiment.

**Boundary conditions**

- $p$ is **not** $P(\text{null is true})$.
- It is only as good as the null model, the independence assumption and the stopping rule.
- One α covers one planned test, not the best of many.
- A simulated $\hat p$ carries Monte Carlo error.

**Recall line:** *Plan first, build the null world the way the data were collected, count the tail, then compare with α.*
