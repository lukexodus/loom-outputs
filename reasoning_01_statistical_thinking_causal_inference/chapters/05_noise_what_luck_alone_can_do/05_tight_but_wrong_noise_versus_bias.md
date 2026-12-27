## Tight but Wrong: Noise Versus Bias

### Advance Organizer

You have met two kinds of trouble. **Confounding** and **selection** can push a result away from the truth. **Luck** can make a small sample bounce around. This unit separates them, because they need different cures.

When you read a study, you will ask two questions, not one:

1. How much could luck have moved this number?
2. Is the method leaning one way, whatever luck does?

> [!question] Entry Prediction  
> A town has 200,000 adults. Suppose we secretly know that **40%** of them support building a new park.
>
> - **Method A:** Pick 100 adults by chance from the full list of residents. All of them answer.
> - **Method B:** Ask 2,500 people walking into the existing park. All of them answer.
>
> Which result will probably land closer to 40%: **A**, **B**, or about the same? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **Method A**, almost certainly, even though it asks 25 times fewer people.
>
> A's rough luck margin is $1/\sqrt{100} = 1/10$, or about 10 points. B's is $1/\sqrt{2500} = 1/50$, or about 2 points. But people walking into a park probably like parks more than the typical adult does. B's small margin is wrapped around the wrong number.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: run each poll several times

Imagine running each method four times with fresh people. These numbers are made up to show the pattern.

| Method | Run 1 | Run 2 | Run 3 | Run 4 | Average | Truth |
| --- | --- | --- | --- | --- | --- | --- |
| A: full list, 100 people | 46% | 33% | 42% | 39% | 40% | 40% |
| A: full list, 2,500 people | 41% | 39% | 40% | 40% | 40% | 40% |
| B: park entrance, 100 people | 76% | 63% | 72% | 69% | 70% | 40% |
| B: park entrance, 2,500 people | 71% | 69% | 70% | 70% | 70% | 40% |

Read **down** from 100 people to 2,500: the runs bunch together for both methods. Read **across** to the average: B stays 30 points too high at either size.

#### Why B leans

```mermaid
flowchart LR
    E["Enjoys using parks"] --> S["Supports a new park"]
    E --> V["Walks into the existing park"]
    V --> F[["Selection filter: gets asked by Method B"]]
```

Enjoying parks affects both the answer and the chance of being asked. Asking more people at the same entrance sends every one of them through the same filter.

#### Representational: the archery picture

Each **arrow** is the result of one whole run of a poll. The **bullseye** is the truth.

- **Left target:** small polls from the full list. The arrows are scattered, but centered on the bullseye.
- **Middle target:** large park-entrance polls. The arrows are tightly grouped, but off-center.
- **Right target:** many more park-entrance polls. The group gets denser and no closer.

<!-- tapestry-visual:start id=ch05.it05.v1 -->
![Three targets. The first has widely scattered arrows centered on the bullseye. The second has a tight group away from the bullseye. The third has a much denser group in the same off-center place.](Attachments/ch05_it05_v1.jpg)
*Tight grouping is precision. Landing near the bullseye is accuracy. Extra arrows from the same crooked aim do not fix the aim.*
<!-- tapestry-visual:end id=ch05.it05.v1 -->

If you combined all the arrows on the right target into one giant poll, you would pin down the middle of that cluster very sharply. The middle would still be in the wrong place.

**Where the picture breaks:** an archer can see the bullseye and correct the aim. A researcher usually cannot see the truth. A tight group looks reassuring whether or not it is centered, so you have to find the lean by checking **how the data were collected**.

#### Abstract: name the two parts

- **Random error** (noise, or *scatter*): the part of a miss that changes unpredictably from one run to the next.
- **Systematic error** (**bias**, or *tilt*): the part that keeps pushing the same way when you repeat the study the same way.
- **Precision:** how close repeated results are to **each other**.
- **Accuracy:** how close results are to the **truth**.

$$
\text{miss} = \text{estimate} - \text{truth} = \text{tilt} + \text{scatter}
$$

Here tilt is the long-run average of the method minus the truth. Scatter is one result minus that long-run average.

For Run 1 of the small park poll: the miss is $76 - 40 = 36$ points. The tilt is $70 - 40 = 30$ points, and the scatter is $76 - 70 = 6$ points.

**The invariant rule:** collecting more data in the same way shrinks scatter and leaves tilt where it is.

### First-Principles Mechanism & Misconceptions

#### Why size works on one and not the other

Chance pushes some answers up and others down. As you add people, these pushes partly cancel. The total wiggle in the **count** grows like $\sqrt{n}$, but you divide by $n$ to get a percentage. So the wiggle in the percentage shrinks, roughly like $1/\sqrt{n}$. Four times the sample gives about half the luck margin.

Tilt does not cancel, because it has a direction. If the filter lets in too many park lovers, it does so for the first hundred people and for the next million.

#### Misconception 1: "A large enough sample removes bias"

> [!question] Predict  
> In 1936 the *Literary Digest* poll got about 2.3 million replies. It gave Roosevelt about 43% of the vote. Roughly how large was its luck margin, and how large was its actual miss?

> [!check]- Answer & Why  
> **Refute:** $\sqrt{2{,}300{,}000}$ is about 1,500, so the rough luck margin was about $1/1500$, **under 0.1 of a point**. Roosevelt actually got about 61%, a miss of about **18 points**, more than 200 times that margin.
>
> **Repair:** The huge sample dealt with scatter. It did nothing about who was on the mailing list or who chose to reply.

#### Misconception 2: "A narrow margin of error means the number is right"

Reports often call the luck margin the **margin of error**. The name suggests it covers every error. The $1/\sqrt{n}$ margin does not.

> [!question] Predict  
> A report says: "70% support the new park, margin of error 2 points." It used Method B. What does the "2 points" tell you?

> [!check]- Answer & Why  
> **Refute:** It does not mean the truth is near 70%. The truth in our town is 40%.
>
> **Repair:** It says roughly how much **this method** would wobble by luck. It says nothing about where the method is centered. A narrow margin is evidence of precision, not accuracy.

#### Tilt depends on the question

Recall ice cream and drownings. More days of data can measure their **association** more precisely. As a description ("days with more ice cream sales have more drownings"), that can be accurate.

As an answer to "how many drownings does ice cream **cause**?", it is tilted by summer heat. Confounding is a source of systematic error in a causal claim, and more days of the same data will not remove it.

#### Boundary conditions

- **Asking everyone on a list** removes luck from picking who is asked. It can still be biased if the list misses people or the question leads them.
- **A small biased study** has both problems: scatter and tilt.
- **One lucky run** of a biased method can land near the truth, when scatter happens to offset tilt. The method is still biased.
- **A method with no tilt** can still give a badly wrong single result if the sample is small.
- **Reducing bias** takes a change in method, such as fixing who gets reached or comparing like with like. More of the same is not enough.

#### Worked example: the library survey

**Claim:** "85% of adults in our town read a book last month." A library handed 400 forms to people at its front desk, and all were returned.

| Step | Reasoning | Why this step |
| --- | --- | --- |
| 1. Name the target | All adults in town | Bias is judged against what you want to know |
| 2. Trace the path | Adult → visits library → gets form → reports own reading | Filters and measurement problems hide along the path |
| 3. Size the scatter | $1/\sqrt{400} = 1/20$, about 5 points | This is what luck could plausibly do |
| 4. Find the tilt | Library visitors likely read more than typical adults | A filter linked to the answer leans the result **upward** |
| 5. Check measurement | Some people may claim reading to look good | This also leans **upward** |
| 6. Ask "what if 4 times bigger?" | Margin falls to about 2.5 points; both tilts remain | This separates scatter from tilt |

**Verdict:** The town figure is probably below 85%. These data tell us the likely direction of the error, but not its size.

#### Faded example: the delivery report

A company reports that 70% of orders arrive on time, based on 2,500 orders where the customer tapped "Received." Customers who cancel because an order is very late never tap it.

> [!question] Complete the steps
>
> 1. The rough luck margin is ______.
> 2. The missing cases are ______.
> 3. The reported share is probably too ______.
> 4. With 10,000 orders logged the same way, the margin becomes ______ and the tilt ______.

> [!check]- Answer & Why
>
> 1. About **2 points**, since $1/\sqrt{2500} = 1/50$.
> 2. **Very late orders that were cancelled.** They drop out because of the very thing being measured.
> 3. Too **high**, because late orders are removed from the bottom of the fraction (the denominator) while on-time ones stay.
> 4. About **1 point**, and the tilt **stays**. New orders pass through the same filter.

### Contrasting Cases

| Case | If repeated the same way | Would 10 times more of the same help? | Verdict |
| --- | --- | --- | --- |
| A shop checks 100 receipts picked by chance from all of last month's | Results land above and below the truth | Yes, scatter shrinks | **Random error** |
| A blood pressure cuff reads 8 units high every time | Every reading leans high | No | **Systematic error** from the instrument |
| A walking app finds that users who turn on reminders walk more, across 3 million users, and credits the reminders | The same kind of motivated people choose reminders | No | **Systematic error** in the causal claim |
| A cuff's readings jump 8 units up or down unpredictably | Readings spread around the true value | Yes, averaging more readings helps | **Random error** from the instrument |
| **Non-example:** support was 40% in March and 55% in June because opinion really changed | The truth itself differs | Not the issue | **Not an error** by either poll |

A single miss cannot tell you which kind you have. Ask what the **method** would do over many runs.

The two properties can occur in any combination:

|  | Little tilt | Large tilt |
| --- | --- | --- |
| **Little scatter** | Precise and accurate | Precise but inaccurate: the dangerous one |
| **Large scatter** | Imprecise; right on average | Imprecise and off-center |

### Exit Check (Unassisted Production)

Answer from memory before opening each one.

> [!question] 1. Mechanism recall  
> Explain why more data shrinks random error but not systematic error.

> [!check]- Answer & Why  
> Random pushes go in both directions, so they partly cancel as observations pile up. A systematic push goes in one direction for observations collected the same way, so there is nothing to cancel it.

> [!question] 2. Discrimination  
> Label each mainly **scatter** or **tilt**:  
> (a) A thermometer always reads 2 degrees high.  
> (b) A poll asks 50 people picked by chance from the full list, and all answer.  
> (c) A diet report counts weight loss only among the 100,000 people who finished the program.

> [!check]- Answer & Why  
> (a) **Tilt:** the error repeats in one direction.  
> (b) **Scatter:** the method has no evident lean, but 50 is small, with a margin of about 14 points.  
> (c) **Tilt:** this is a completers-only analysis. People who saw poor results were probably more likely to quit, which makes the program look better. The large count does not repair that.

> [!question] 3. Novel transfer  
> A ride-hailing company reports: "Drivers who switched on our route tool hit their weekly target 12 percentage points more often. We studied 40,000 drivers; margin of error about 1 point." Drivers chose whether to switch it on. Does this show the tool **causes** the gain?

> [!check]- Answer & Why  
> **No, not on this evidence.** The narrow margin suggests luck is an unlikely explanation for most of the 12-point gap. It does not address who chose the tool. Full-time or experienced drivers may be both more likely to switch it on and more likely to hit targets, which would inflate the gap.
>
> A better check compares users and non-users **within** slices of similar hours and experience. Unmeasured differences could still remain. The tool might work; this comparison does not settle it.

> [!question] 4. Spiral link  
> What do "ice cream causes drownings" and the 1936 *Literary Digest* miss have in common? Would 10 times more of the same data rescue either?

> [!check]- Answer & Why  
> Both involve **systematic error**, from different sources. Ice cream and drownings share a common cause (hot weather), so the causal reading is confounded. The *Digest* had a sample that differed from the voters it wanted to describe. More of the same data would give a sharper version of each misleading answer.

### Retention Anchors

**Primitives**

- Random error = scatter. Systematic error (bias) = tilt.
- Precision = close to each other. Accuracy = close to the truth.
- miss = tilt + scatter

**Causal edges**

- More observations → less scatter (roughly $1/\sqrt{n}$ for a percentage)
- Same leaky filter, more observations → same tilt
- Unhandled common cause → tilted causal estimate
- Better collection or fairer comparison → can reduce tilt

**Refuted**

- ✗ "A bigger sample removes bias." It mainly tightens the scatter.
- ✗ "A narrow margin means a correct number." It can be a tight margin around the wrong answer.
- ✗ "A precisely measured association shows cause." Precision does not remove confounding.

**Reading habit:** *How much could luck move it? Which way could the method lean?*
