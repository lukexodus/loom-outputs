## Who Got Counted, and How?

### Advance Organizer

This chapter asks whether a difference is **real** and **causal**. You have tools for chance (p-values and confidence intervals). From *The Coffee Drinkers Who Also Smoke*, you know that a confounder, a third factor linked to both things being compared, can create a gap between groups.

This unit adds a further problem: **the way people were gathered, kept or measured can create a gap**, even when the remedy or habit being studied did nothing. A distortion of this kind is called a **bias**. Here it means a tilt built into the method, not a person's prejudice.

All the numbers below are invented to make the mechanisms visible.

> [!question] Entry Prediction  
> A remedy shop sells a back tonic. Its wall holds 47 customer notes, and 45 say "My back felt better!"
>
> What share of **all buyers** felt better within a month?  
> **A.** About 96%  
> **B.** Lower, perhaps around 70%  
> **C.** The wall cannot tell you
>
> Commit to one, with a reason.

> [!check]- Answer & Why  
> **C.** The wall tells you about people who *wrote*. It does not tell you how many bought, or how the silent buyers did. B sounds cautious, but it is still a guess built on the filtered notes. The true share could be far lower than 70%.

### Intuition to Formalism (Concreteness Fading)

#### The wall and the door

Now look behind the counter. Suppose 200 people bought the tonic, and we build a **no-effect world**: the tonic does nothing, and 30 in every 100 sore backs feel better within a month, with it or without it.

So 60 buyers feel better and 140 do not. The happy ones are delighted, and 3 in 4 of them write a note. The unimpressed mostly just stop coming: only 2 of the 140 bother to write.

A new shopper sees the **thank-you wall**. The **silent, unimpressed buyers** are somewhere past the **shop door**.

<!-- tapestry-visual:start id=ch04.it04.v1 -->
![A shopper reads a wall full of cheerful thank-you notes inside a remedy shop, facing away from a larger, faded crowd of unimpressed customers standing outside the door.](Attachments/ch04_it04_v1.webp)
*The wall shows mostly those who felt better. Most buyers never enter the shopper's view.*
<!-- tapestry-visual:end id=ch04.it04.v1 -->

The picture simplifies one thing: the filter leaks both ways. A few unhappy buyers do write, and some happy ones stay silent.

#### The same scene as a table

| 200 buyers | Wrote a note | Did not write | Total |
| --- | --- | --- | --- |
| Felt better | 45 | 15 | **60** |
| Did not feel better | 2 | 138 | **140** |
| Total | **47** | 153 | **200** |

- Among note writers: $45 / 47 \approx 96\%$ felt better.
- Among all buyers: $60 / 200 = 30\%$ felt better.

The notes can all be honest. Switching the denominator from "writers" to "buyers" changes the story completely.

With a kettle, you can tell for yourself whether it works, and walk away if it doesn't. With a remedy, you often cannot tell whether it *caused* what happened next, so you lean on other people's reports. Unhappy buyers who walk away quietly leave the wall untouched. This is one reason healthcare does not behave like an ordinary consumer market.

#### The abstract rule: three doors

Every person in a study's final numbers has passed through three doors.

```mermaid
flowchart LR
    A["Everyone the claim is about"] --> D1{"Door 1: Who got in?"}
    D1 --> B["Enrolled or counted"]
    D1 -. filtered out .-> X1["Never counted"]
    B --> D2{"Door 2: Who stayed?"}
    D2 --> C["Still there at the end"]
    D2 -. left or died .-> X2["Missing from the result"]
    C --> D3{"Door 3: How were they measured?"}
    D3 --> E["The difference you read"]
```

**The rule:** if passing a door, or how someone is measured there, is tangled up with the group they are in or the **outcome** (the result being counted), the numbers can tilt. A difference can appear, vanish or even reverse.

### First-Principles Mechanism & Misconceptions

#### Door 1: Selection bias

**Selection bias** happens when the way people get into the count makes them unlike the people the claim is about, in a way that matters for the result. The wall is one example.

Here is an outbreak example. Suppose 1,000 people are infected and 10 die, which is 1 in 100. Tests (assume they are accurate) reach only the 100 sickest, and all 10 deaths are among them. The report says 10 in 100 counted cases died. The illness has not become deadlier. Mild cases never got through the door.

#### Door 1, special form: the healthy-user effect

The **healthy-user effect** happens when people who choose a health habit or service also tend to look after themselves in many other ways.

Headline: *"Vitamin takers have 40% fewer heart attacks!"* Over five years, the figures are 15 per 1,000 takers and 25 per 1,000 non-takers. Now split by other habits:

| Habits | Took the vitamin | Did not take it |
| --- | --- | --- |
| Active non-smokers | 60 of 6,000 = **10 per 1,000** | 20 of 2,000 = **10 per 1,000** |
| Everyone else | 60 of 2,000 = **30 per 1,000** | 180 of 6,000 = **30 per 1,000** |
| All combined | 120 of 8,000 = **15 per 1,000** | 200 of 8,000 = **25 per 1,000** |

Within each row the vitamin makes no difference. The gap exists because most takers were already in the low-risk row. So the 40% relative reduction is **not your personal benefit**, which in this example is zero.

This is a confounder, arising from *who chooses*. In real data, "takes care of their health" is hard to measure, so stratification may shrink the gap without removing all of the distortion.

The same trap applies to screening. People who attend are often healthier than people who don't, so lower death rates among attenders do not by themselves show that screening saved lives.

#### Door 2: Survivorship bias and loss to follow-up

**Survivorship bias** means studying only those who made it through, as if they were everyone who started. Ask people still taking a medicine after a year about side effects, and it may look gentle. Many who felt awful have already stopped.

**Loss to follow-up** means you know who started, but never learn how some of them ended up. Consider a stop-smoking app, compared with similar smokers who did not use it:

| After 6 months | App users | Non-users |
| --- | --- | --- |
| Started | 100 | 100 |
| Lost (result unknown) | 40 | 5 |
| Replied | 60 | 95 |
| Had quit | 18 | 19 |
| Quit share among repliers | **30%** | **20%** |

Test the extremes. If none of the lost had quit, the shares of all starters are 18% for the app and 19% for non-users. If all the lost had quit, they are 58% and 24%.

Mixing the extremes, the gap could be anywhere from 6 points *against* the app ($18 - 24$) to 39 points *for* it ($58 - 19$). The reported 10-point advantage depends on what happened to people nobody heard from.

#### Door 3: Recall and measurement bias

**Recall bias** happens when groups remember or report the past with different completeness.

Parents of 200 children with frequent headaches, and of 200 children without, are asked whether their child often ate tinned fruit last year. In truth, 40 in each group did.

- Headache parents, searching hard for a cause, remember 90% of the time: 36 report it (18%).
- Other parents remember 50% of the time: 20 report it (10%).

Tinned fruit now looks 1.8 times as common among children with headaches. Memory made the whole gap.

**Measurement bias** happens when the measuring itself is off, especially when it differs between groups. Suppose 30 per 1,000 people have a mild liver test change, whether or not they take a new medicine. Users are tested monthly, so all 30 are found. Non-users are tested only when ill, so just 10 are found. The medicine appears to triple the risk because someone **looked harder** in one group.

#### Misconception check: "A bigger sample fixes bias"

> [!question] Predict  
> The shop grows from 200 buyers to 200,000. The same kinds of people write at the same rates. Does the wall's 96% move towards the true 30%?

> [!check]- Answer & Why  
> **No.** It stays at about 96%. More buyers means more notes passing through the *same filter*.

**Refute it with counts:**

| Buyers | Notes | Happy notes | Happy share of notes | True share of buyers |
| --- | --- | --- | --- | --- |
| 200 | 47 | 45 | 96% | 30% |
| 2,000 | 470 | 450 | 96% | 30% |
| 200,000 | 47,000 | 45,000 | 96% | 30% |

Here is why. Multiply the number of buyers by any number $k$, and it cancels:

$$
\frac{45 \times k}{(45 \times k) + (2 \times k)} = \frac{45}{47}
$$

**Repair:** a bigger sample shrinks **random variation**, so the confidence interval gets narrower. It does nothing to the filter. You end up with a very precise estimate of the wrong quantity. To fix bias, fix the doors: count all buyers, track down the missing, and measure both groups the same way.

#### Boundary: not every gap in the data is a bias

If a computer fault deletes every tenth record, regardless of group or result, you lose some precision but gain no systematic tilt. Also, finding a bias does not prove the remedy is useless. It means these numbers cannot support the claimed effect as stated.

#### Worked example: walking through all three doors

**Claim:** *"Our weight programme adds 7 kg of weight loss."* Of 200 volunteers, 50 finished, and they lost 8 kg on average on the clinic scale. Non-members, phoned and asked, reported losing 1 kg.

| Step | What we notice | Why it matters |
| --- | --- | --- |
| 1. Who got in? | Members volunteered. | People ready to sign up may also be changing diet and exercise (healthy-user effect). |
| 2. Who stayed? | 150 of 200 are missing from the 8 kg figure. | People losing little weight have a reason to quit. |
| 3. How measured? | Clinic scale versus memory over the phone. | The groups' numbers are not comparable, and we don't know the size of the error. |
| 4. Stress test | *Assume* the 150 leavers lost 0 kg. | All joiners average $50 \times 8 / 200 = 2$ kg. |
| 5. Verdict | The gap falls from 7 kg to 1 kg under that assumption. | Even the 1 kg could come from door 1 or door 3. The 7 kg claim is unsupported. |

#### Your turn: faded example

> [!question] Finish the analysis  
> **Claim:** *"Our app adds an hour of sleep."* Of 500 people who downloaded it, 100 still use it at 3 months. They say they sleep 7.5 hours. People who never downloaded it say 6.5 hours.
>
> - **Door 1 (done for you):** People who download a sleep app may already be working on their sleep.
> - **Door 2 (your turn):** Who is missing, and which way might that tilt the result?
> - **Door 3 (your turn):** What is weak about the measurement?
> - **Stress test (your turn):** If the other 400 sleep 6.5 hours, what is the average for all downloaders?

> [!check]- Answer & Why
>
> - **Door 2:** 400 of 500 are left out. People who found the app unhelpful are likely to quit, so looking only at those who stayed probably flatters it (survivorship bias).
> - **Door 3:** Sleep is self-reported. Committed users may notice or remember their sleep differently, perhaps generously. Record both groups' sleep in the same objective way.
> - **Stress test:** $(100 \times 7.5 + 400 \times 6.5) / 500 = 6.7$ hours. The gap shrinks from 1 hour to 0.2 hours, or 12 minutes. This rests on an assumption about the 400, and door 1 could still explain the remainder.

### Contrasting Cases

|  | Outbreak count | Liver test | Vitamin takers | Random record fault (**non-example**) |
| --- | --- | --- | --- | --- |
| What happened | Only the sickest tested | One group tested more often | Health-minded people chose it | Every tenth record lost, regardless of anything |
| Door | Got in | Measured | Got in | Stayed in the data |
| Effect on result | Death share inflated | False excess risk | False benefit | No systematic push |
| Main remedy | Test a wider slice of the infected | Same testing schedule for both | Compare like with like on habits | Wider confidence interval; recover records if possible |

The non-example matters. Ask not only "Is anyone missing?" but "Is the reason they are missing **connected to the answer**?"

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why collecting ten times as many testimonials would not reveal whether the tonic works.

> [!check]- Answer & Why  
> The same filter decides who writes, so happy buyers remain over-represented by the same amount. More notes reduce random wobble around the filtered share but do not move it towards the share among all buyers. Judging an effect would also need a fair comparison with similar people who did not use the tonic.

> [!question] 2. Discrimination  
> Name the main problem in each case.
>
> - **a.** Patients still on a drug after a year are asked about nausea.
> - **b.** A study lists 300 people at the start, but 90 move away and their results are never learned.
> - **c.** People who accept a free dental check later have fewer heart problems.
> - **d.** Programme members are weighed in light clothes and everyone else in coats.

> [!check]- Answer & Why
>
> - **a. Survivorship bias:** only those who stayed on the drug are asked, and nausea may be why others stopped.
> - **b. Loss to follow-up:** the starters are known, but 90 outcomes are missing.
> - **c. Healthy-user effect:** choosing a check can travel with many other health habits.
> - **d. Measurement bias:** the weighing method differs by group and makes members look lighter.

> [!question] 3. Novel transfer: a health-financing proposal  
> A health plan has 1,000 members: 900 each cost $500 a year and 100 high-need members each cost $5,000. The plan raises the fee patients pay at each visit. Next year, 80 high-need members leave. Everyone else costs the same as before.
>
> The plan announces: *"Higher fees made care more efficient. Cost per member fell sharply!"* Calculate the fall and judge the claim.

> [!check]- Answer & Why  
> **Before:** $(900 \times 500 + 100 \times 5000)/1000 = \$950$ per member.
>
> **After:** $(900 \times 500 + 20 \times 5000)/920 \approx \$598$ per member.
>
> That is a fall of about 37%, yet **nobody's care became cheaper**. The average fell because costly members left, a survivorship problem. Their needs did not disappear; the cost or the unmet need moved elsewhere. The system flaw is that the plan can look better by losing the people who need it most. Before accepting the proposal, ask what happened to everyone who was enrolled at the start.

> [!question] 4. Spiral link: screening  
> In *Why Screening Catches the Slow Ones*, periodic screening was more likely to catch slow disease because it stays detectable for longer. Which door is this? Would a study ten times larger remove the problem?

> [!check]- Answer & Why  
> **Door 1.** This is **length-time bias**, a form of selection bias: disease speed affects which cases enter the screen-detected group. Their longer survival can therefore appear even if screening changes no one's date of death. A larger study keeps the same filter, so the tilt remains. If attenders are also healthier than non-attenders, the healthy-user effect can add a second distortion.

### Retention Anchors

**Three questions for any study claim**

1. **Who got in?** Think of selection bias and the healthy-user effect.
2. **Who stayed?** Think of survivorship bias and loss to follow-up.
3. **How were they measured?** Think of recall and measurement bias.

**Causal links**

- Happier people write more → the testimonial wall overstates success.
- Health-minded people choose a habit → the habit borrows credit for their lower risk.
- Leaving is connected to the result → those remaining mislead.
- One group remembers or is checked differently → a false difference can appear.

**Misconceptions, repaired**

- A bigger sample buys **precision**, not freedom from bias.
- A large relative reduction may mean **no benefit to you** if the comparison is tilted.
- Healthier screening attenders are **not proof** that screening saves lives.

**One line to keep:** before asking what the difference is, ask who is missing from it.
