## Cold Cases: Judge Studies You Have Never Seen

### Advance Organizer

**Goal.** You will read a study you have never seen, with no hints about its flaws, and reach a verdict you can defend by hand.

**What you bring.** In the last unit, you built an ordered checklist that ends in **holds**, **fails**, or **cannot tell**.

**When to use this.** Use it whenever a headline, A/B test report (a comparison of two versions of something), or regression result (a fitted-line summary) says that one thing *changes* another.

What is new is that real studies often have several problems at once, and nobody tells you which ones matter.

> [!question] Entry Prediction  
> A clinic randomly picks 4,000 patients to be sent a reminder text and 4,000 to be sent none. Missed appointments are 12% in the text group and 16% in the other. Then you learn that 3 in 10 people in the text group never saw the message. Everyone is still counted in the group they were assigned to.
>
> A reader says, "The study is flawed, so the texts don't work." Is the effect of actually *seeing* a text probably smaller than 4 points, about 4 points, or larger?

> [!check]- Answer & Why  
> **Probably larger.** The 4-point gap is spread across everyone who was *sent* a text, including people who never saw it. If unseen texts do nothing, the whole gain came from the 7 in 10 who saw one, so the effect on them is about $4 / 0.7 \approx 5.7$ points.
>
> The flaw is real, but it **waters down** the gap. It does not create it. Finding a flaw is the start of the question. You still have to ask which way it pushes, and how hard.

---

### Conceptual Why + Worked Example

#### Why the steps come in this order

A study offers a gap between groups. A **rival explanation** is any other story that could produce that gap, such as luck, missing people, or a third factor that affects both things. Your job is to find out whether a rival can do it.

```mermaid
flowchart TD
    A["1. State the claim"] --> B["2. Build its best case"]
    B --> C["3. List rivals"]
    C --> D{"4. Can a rival produce a gap this size, in this direction?"}
    D -- "No: ruled out or too weak" --> H["Holds, within limits"]
    D -- "Yes: a check shows it does" --> F["Fails"]
    D -- "Possibly: not yet checked" --> T["Cannot tell"]
    H --> E["5. State confidence and what would change it"]
    F --> E
    T --> E
```

**Best case first.** Before attacking a claim, write the strongest honest version of it: what exactly is claimed, what the study did well, and why the effect could be real. This keeps you from knocking down a claim nobody made. It also shows you what *must be true* for the claim to work, which is the thing to test.

**Stacked flaws.** When a study has several problems, give each one two labels:

- **Direction:** does it inflate the gap, shrink it, or is that unknown?
- **Size:** could it plausibly account for the whole gap?

Don't just count flaws. Three tiny ones may matter less than one large one. Flaws that push in opposite directions cannot be cancelled against each other unless you know their sizes.

**Calibrated confidence** means your stated sureness matches how often you turn out to be right. A working scale (a convention, not a calculation):

| You say | You expect to be right about |
| --- | --- |
| High | 9 times in 10 |
| Moderate | 7 times in 10 |
| Low | 6 times in 10 or less |

**A quick luck screen.** For a percentage from $n$ people, the rough luck margin is $1/\sqrt{n}$. Take the smaller group. A gap more than twice that margin is hard to blame on luck. A gap smaller than one margin easily could be luck. In between, you can't settle it by eye. This screen is cautious for percentages far from 50%.

#### Worked example (an invented study)

> **"StudyBuddy app lifts exam pass rates by 10 points (p < 0.001)."**  
> App users: 360 of 500 passed (72%). Non-users: 620 of 1,000 passed (62%). Students chose whether to use it. Another 300 who signed up but quit before week 4 were left out.

**Step 1: State the claim.** "Using StudyBuddy *causes* more students to pass than would have passed without it."  
*Why:* "lifts" is a causal word. A gap between users and non-users is only an association.

**Step 2: Build the best case.** Extra practice could well improve scores. The gap is large. A p-value below 0.001 means a gap this big would be very rare if users and non-users were just randomly shuffled labels. What must be true: without the app, the two groups would have passed at about the same rate.  
*Why:* that last sentence is the stand-in test, and it is now your target.

**Step 3: List rivals.** Students with good earlier grades may be more likely both to use the app and to pass. Quitters were also removed.

```mermaid
flowchart LR
    G["Earlier grades"] --> U["Signs up for app"]
    G --> P["Passes exam"]
    U -. "claimed effect?" .-> P
    G --> S["Stays 4+ weeks"]
    U --> S
    S --> R["Counted as a user in report"]
```

*Why draw it:* earlier grades form a fork (one cause, two effects), and they also help decide who gets counted.

**Step 4a: Check the common cause** by comparing within slices.

| Earlier grades | Users who passed | Non-users who passed |
| --- | --- | --- |
| Strong | 312 of 400 = **78%** | 320 of 400 = **80%** |
| Weak | 48 of 100 = **48%** | 300 of 600 = **50%** |
| All together | 360 of 500 = **72%** | 620 of 1,000 = **62%** |

Users are 2 points *behind* in each slice, yet 10 points ahead overall. This is Simpson's paradox, the same flip as in the kidney stone table. Here, 80% of users had strong grades, compared with 40% of non-users.

To compare fairly, give both groups the same mix (800 strong and 700 weak, out of 1,500):

$$
\text{Users: } \frac{800(78\%) + 700(48\%)}{1500} = 64\% \qquad \text{Non-users: } \frac{800(80\%) + 700(50\%)}{1500} = 66\%
$$

*Why:* the 10-point lead disappears once the case mix matches.

**Step 4b: Check the second flaw.** If quitters were mostly struggling students, dropping them made users look **better**. So repairing this would probably not rescue the claim. That direction is an assumption, since some may have quit because they didn't need help.

**Step 4c: Check luck.** Within slices, the luck margins are about 5 points (400 users) and 10 points (100 users). A 2-point deficit is no evidence of harm. The p < 0.001 applied to the *pooled* gap. It told us that gap was unlikely to be luck, and nothing about *what else* produced it.

**Step 5: Verdict. Fails.** The evidence offered for the headline does not support it.

- **Confidence:** high that the 10-point gap is not a measure of the app's effect. Low about what the app really does.
- **Still possible:** the app helps a little. Within a slice, students who were worried about failing may have sought it out, which would hide a benefit.
- **What would change it:** randomly offer the app to some students and not others, then compare everyone as assigned, quitters included.

---

### Faded Example

An invented A/B report:

> **"New Buy button lifts clicks 9% (p = 0.03). Roll it out to boost sales."**
>
> - Visitors were to be split 50/50 at random for 14 days, with *completed purchases* as the main measure.
> - The team stopped on day 5, the first time p fell below 0.05.
> - Counted visitors: 9,200 new, 10,000 old. The new page failed on some older phones, and those visits were not logged.
> - Clicks: 1,104 new (12.0%), 1,100 old (11.0%).
> - Purchases: 460 new (5.0%), 500 old (5.0%).

**Step 1, claim (done):** "The new button causes more completed purchases than the old one."

**Step 2, best case (done):** assignment was random, a clearer button could plausibly help, and a click comes before a purchase.

> [!question] Step 3: Are the two groups still comparable?  
> Use the visitor counts. Is the split just luck? If not, which way would the problem push?

> [!check]- Answer & Why  
> There are 19,200 visitors, so an even split is 9,600 each. The new group's share is $9{,}200 / 19{,}200 \approx 47.9\%$, which is 2.1 points from 50%. The luck margin is $1/\sqrt{19{,}200} \approx 0.7$ points. The miss is about three margins, so this is a **sample ratio mismatch** and not believable as luck.
>
> Visitors with older phones vanished from one group only. If they tend to buy less, the new group now looks **better** than it should. Random assignment protected the groups at the start, but filtering afterward broke that protection.

> [!question] Step 4: What else is stacked here?  
> Name two more problems and say what each does to the claim.

> [!check]- Answer & Why  
> **Peeking.** Stopping at the first p below 0.05 gives luck many chances to cross the line, so p = 0.03 overstates the evidence.
>
> **Surrogate outcome.** Clicks stand in for purchases. The report switched away from its planned measure, and purchases show no gap (5.0% and 5.0%).

> [!question] Step 5: Give a verdict, a confidence, and the evidence that would change it.

> [!check]- Answer & Why  
> **Cannot tell** whether the button raises purchases. The report certainly does not establish that it does.
>
> **Confidence:** high in "cannot tell," because the groups are broken. The purchase tie cannot be trusted either, although the likely bias favored the new button and it *still* showed no lead.
>
> **What would change it:** fix the phone failure, rerun for the full 14 days with a 50/50 split, and judge on completed purchases, decided in advance.

---

### Boundary Conditions & Failure Modes

A strong design removes *some* rivals. It never removes all of them.

| Evidence type | What it can handle | Where it can still break |
| --- | --- | --- |
| Randomized experiment | Common causes and reverse causation at assignment | Filtering afterward, spillover, peeking, surrogates, different people or dose elsewhere |
| Natural experiment | Common causes, *if* assignment is as good as random | People gaming a cutoff, a second change at the same time, unequal trends, a nudge with a second route to the outcome |
| Regression | Confounders that were measured well and adjusted for | Unmeasured or crude confounders, bad controls, reverse causation, outliers, forced straight lines, extrapolation |

**A huge sample is not a cure.** With 1,000,000 people, the luck margin is only $1/\sqrt{1{,}000{,}000} = 0.1$ points. If the sample is tilted toward healthy volunteers, a million of them give you a very precise wrong answer. More data shrinks noise, not bias.

**A small p-value is not proof.** It asks how surprising the data would be if nothing were going on. It does not give the chance the claim is true, and it cannot detect confounding or missing people.

**Association is not causation**, but it isn't evidence of *no* causation either.

> [!question] Check: the regression that "adjusts for everything"  
> "After adjusting for age, income, and blood pressure, exercise is linked to almost no drop in heart disease. Exercise barely matters." What is wrong?

> [!check]- Answer & Why  
> Blood pressure may be a **mediator**, a middle step: exercise lowers blood pressure, which lowers heart disease. Holding it fixed blocks part of the very effect being asked about, so the result may **understate** it. The verdict on "exercise barely matters" is cannot tell. Ask for the estimate without that adjustment, and remember that it is still observational.

**Where the procedure itself can go wrong:**

- **Missing information.** If you can't tell how people got into each group, say "cannot tell" and name the missing fact. Don't invent it.
- **Automatic doubt.** If you answer "cannot tell" to everything, you aren't judging. Some rivals are too weak to matter.
- **Verdict versus decision.** "Cannot tell" doesn't mean "do nothing." A cheap, safe, reversible action may still be worth trying.

---

### Exit Check (Unassisted Problem & Transfer)

Work all five steps before opening either answer.

> [!question] Unassisted problem  
> A store chain reports:
>
> "Our scanner catches 90% of thieves, so a flagged shopper is very likely a thief. We installed it in the 10 stores with the most theft last month. Their average theft cases fell from 40 to 20."
>
> Company data: 1 in 100 shoppers steals, and the scanner also flags 5% of honest shoppers.
>
> Judge **both** claims.

> [!check]- Answer & Why  
> **Claim A, "a flagged shopper is very likely a thief": fails.**  
> Out of 10,000 shoppers, 100 are thieves and 90 of them are flagged. Of the 9,900 honest shoppers, 5% are flagged, which is 495. So $90 / (90 + 495) = 90/585 \approx 15\%$ of flags are real. The claim confuses "flagged, given thief" with "thief, given flagged" and ignores the low base rate. Confidence: high, assuming the company's figures are right.
>
> **Claim B, "the scanner reduced theft": cannot tell.**  
> *Best case:* a visible scanner could easily deter theft, and a halving is large.  
> *Rivals:* the stores were chosen for an extreme month, so they would likely improve anyway (**regression to the mean**). Other changes, such as added guards or a new way of recording theft, could also have arrived at the same time.  
> *Confidence:* high that this comparison can't settle it.  
> *What would change it:* take the 20 worst stores, choose 10 at random for scanners, and compare the change in both sets.
>
> Note that the scanner being wrong about most flagged people does **not** show that it fails to deter theft. These are separate claims.

> [!question] Transfer: a new setting  
> A district had 800 applicants for 400 summer reading seats and drew winners by lottery. Earlier reading scores were alike in winners and losers. In each group, 384 took the fall test: 261 winners passed (68%) and 215 losers passed (56%). About 1 in 10 winners never attended but were counted as winners. No losers attended.
>
> Headline: "Summer school would raise reading for every child in the country."

> [!check]- Answer & Why  
> **Best case:** the lottery handles family motivation and earlier ability, since all applied and chance picked the winners. The balance check agrees.
>
> **Stacked flaws, each tested:**
>
> - *Luck:* $1/\sqrt{384} \approx 5$ points, and the 12-point gap is more than twice that.
> - *Non-attendance:* this shrinks the gap. If winning matters only through attending, the effect on attenders is about $12 / 0.9 \approx 13$ points.
> - *Missing tests:* 16 per group. Take the worst case for the claim: all missing winners fail and all missing losers pass. Winners are then $261/400 \approx 65\%$ and losers $231/400 \approx 58\%$. A gap of about 7 points remains, so missing tests alone don't erase the direction.
>
> **Verdict, in two parts:**
>
> - "Winning a seat raised pass rates among these applicants": **holds**, with high confidence.
> - "It would raise reading for every child in the country": **cannot tell**. Families who didn't apply, other districts, and programs run at national scale were never tested.
>
> **What would change the second verdict:** similar lottery results across varied districts, including children who would not normally apply.

---

### Retention Anchors

**Decision triggers**

| When you see | Ask |
| --- | --- |
| "Boosts," "cuts," "lifts" | Compared with what would have happened otherwise? |
| People chose their own group | What else differs, such as earlier grades or health? |
| Some people are missing | Who left, from which group, and which way does that push? |
| "Worst," "best," "top 10" | Would they have drifted back anyway? |
| "90% accurate" or a flag | How common is the thing being detected? |
| "Doubles your risk" | From what starting risk? |
| "Adjusted for" | Was anything a middle step, or a shared effect? |
| "Significant" | Were the test, measure, and stopping time fixed beforehand? |

**Invariants**

1. Make the best case before you attack.
2. Every flaw gets a **direction** and a **size**.
3. A verdict has a confidence, limits, and something that would change it.
4. Judge each claim separately.

**Common error traps**

- "I found a flaw, so the claim is false."
- "p < 0.05, so it's settled."
- "The sample is enormous, so bias has washed out."
- "It was randomized, so nothing else can go wrong."

**The one-line habit:** state the claim, name its strongest rival, test whether that rival is big enough, then say how sure you are.
