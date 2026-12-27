## Unaided Case: Campaign and Pricing Frame

### Advance Organizer

**Goal.** Given a promotion or price page you have never seen, write from a blank page:

- a ranked list of what is probably driving behavior
- the limits of each leading explanation
- one test for each

**When to use it.** Use this when several features could be pushing the same choice at once.

**What you already know**

| Earlier work | One-sentence refresher |
| --- | --- |
| Frame audit and pricing teardown | Restate a message neutrally, flip its wording, and list what each price-page feature might do. |
| Attention and remembered experience | People can hold only a little at once, and memory keeps some moments more than others. |
| Small yeses, scarcity and popularity | Gifts, earlier agreement, "only 3 left" and "thousands sold" can each change choices. |
| Norms and rewards | What others *do* differs from what they *approve*, and a reward can help or hurt. |
| Diagnosis routine | A candidate explanation needs a rival explanation and a test. |

> [!question] Entry Prediction  
> A meal-kit page shows a flashing countdown: **"Only 3 intro boxes left!"** Lower down, on the plan screen, **weekly delivery is already selected**.
>
> The manager says, "The countdown is obviously what gets people to subscribe weekly."
>
> A team randomly assigns visitors to three versions of the page: the original, one without the countdown, and one where visitors must pick a plan themselves. Which change will cut weekly subscriptions more? What result would prove the manager wrong?

> [!check]- Answer & Why  
> These are **invented teaching data**.
>
| Version (1,000 visitors each) | Weekly subscriptions | Gap from original |
| --- | --- | --- |
| Original | 120 (12.0%) | none |
| Countdown removed | 114 (11.4%) | 0.6 percentage points |
| No plan preselected | 74 (7.4%) | 4.6 percentage points |
>
> Removing the preselection cut far more. With groups of this size, a gap of 1 or 2 points can easily happen by chance, so the countdown's 0.6 points is weak evidence of any effect. That does not prove the effect is zero.
>
> The manager picked the feature that was easiest to *notice*. "Which feature grabs my attention?" had quietly replaced "Which feature changes the behavior?" That is question substitution.

### Conceptual Why + Worked Example

#### Why rank at all?

A real page rarely has only one push. **Mechanism stacking** means two or more mechanisms act on the same decision at the same time. A *mechanism* is a proposed way a feature changes what someone does.

Stacked effects can add together, partly cancel, or depend on each other. So you cannot assume that three features give three times the effect.

A list of ten biases also does not tell a team what to fix first. **Leading-driver ranking** means ordering the candidates by how much of *one named behavior* each plausibly explains. A ranking is a hypothesis until tests support it.

#### The six-step routine

| Step | Do this | Why it works |
| --- | --- | --- |
| 1. Pin | Name one behavior and what you compare it with. | The leading driver can differ from one behavior to another. |
| 2. Walk | List features in the order a person meets them. Check framing and price, memory and attention, social, and incentive. Add one ordinary reason. | A fixed sweep stops the loudest feature from ending your search. |
| 3. Gate | Cross off anything that arrives after the behavior. | A later event cannot cause an earlier choice. |
| 4. Stack | Note which features act together. | Testing one alone may miss a combined effect. |
| 5. Rank | Ask about **reach**, **fit** and **support**. | These replace "how dramatic is it?" |
| 6. Limit and test | For each leading driver, say where it may fail and change one feature in a test. | This gives the explanation a chance to be wrong. |

The three ranking questions are:

- **Reach:** What share of the people deciding actually meet this feature?
- **Fit:** Does the mechanism predict *this* behavior, in this direction?
- **Support:** Is there a test or solid study with similar people in a similar setting?

#### Worked example: the meal-kit page

The page shows **"$5.99 a meal"** in large type beside a crossed-out **"$11.99."** It says **"12,000 households joined this month"** and runs the countdown. Weekly delivery is preselected. A delivery fee appears at the final step. After purchase, the page offers "Give $20, get $20" for referring a friend.

```mermaid
flowchart TD
    A["Large per-meal price<br/>(price salience)"] --> S["Visitor starts checkout"]
    B["Crossed-out higher price<br/>(anchor)"] --> S
    C["Households joined<br/>(social proof)"] --> S
    D["Countdown<br/>(scarcity cue)"] --> S
    S --> P["Weekly already selected<br/>(default)"]
    P --> F["Delivery fee added late<br/>(drip price, more to remember)"]
    F --> W["Completes weekly subscription"]
    W --> R["Referral reward offered<br/>(incentive, arrives too late)"]
```

**Step 1: Pin.** The behavior is "a visitor completes a weekly subscription." We compare it with not subscribing or choosing another plan.

**Steps 2 and 3: Walk and gate.** The referral reward appears *after* the purchase, so it cannot explain this first purchase. It could matter later, for sharing. An ordinary reason also stays on the list: some visitors simply want meals every week.

**Step 4: Stack.** The low per-meal figure may draw people in. The preselection then steers the plan. The late fee arrives when they are already juggling meals, dates and address, so they may not recalculate the total.

**Step 5: Rank.**

| Rank | Driver | Why it sits here |
| --- | --- | --- |
| 1 | Weekly preselected | Everyone who can finish meets it, it predicts *weekly* specifically, and the random test supports it. |
| 2 | Per-meal price with late fee | It reaches every buyer and could make the plan seem cheaper. It is untested on this page. |
| 3 | Crossed-out price | Visitors see it early, and it could raise the price they judge against. It predicts buying more clearly than weekly buying. |
| Lower | Household count and countdown | They may encourage buying, but neither points to weekly delivery. The countdown test showed little movement. |

**Step 6: Limit and test.** Each test randomly assigns visitors to the current or changed page.

| Driver | Limit | One test | Move it down if... |
| --- | --- | --- | --- |
| Default | May be weak among people who already know which plan they want. | Require an active plan choice. | Weekly completion barely changes in repeated, large enough tests. |
| Late fee | Returning buyers may already know the fee. | Show the full weekly total on the first screen. | Completion barely changes. |
| Crossed-out price | Shoppers who know competing prices may respond less. `[Inference]` | Remove only the crossed-out price. | Completion barely changes. |

Also track cancellations and boxes actually kept. A preselected plan can raise sign-ups without raising lasting use. And if "Only 3 left" or "Was $11.99" is false, it is a manufactured signal that should be removed whatever its effect.

#### Now name the broader models

The plan screen shows the difference between **intuitive processing** (a quick response to what is in front of you) and **reflective processing** (deliberate checking). Accepting the selected box takes little checking. An **override** happens when someone stops and replaces that first response. These are useful descriptions, not two separate parts you can point to in a brain.

The household count is a possible case of **informational influence**: using other people's choices as evidence that something is good. **Normative influence**, going along to be accepted, is less likely when no group is watching.

### Faded Example

A music app wants to know why free users buy the annual plan.

- Monthly costs $10.
- Annual costs $84, shown as "$7 a month," and is preselected.
- "Annual Lite" costs $90 and has fewer features.
- A red "Flash sale ends at midnight" banner appears to 20% of users.
- "Join 2 million listeners" appears to everyone.
- After purchase, users are offered a free month for inviting a friend.

To estimate the change across *all* users, use:

$$
\text{overall change} = \text{reach} \times \text{change among those reached}
$$

The changes below are invented results from earlier tests on similar pages, in percentage points toward buying annual.

| Feature | Reach | Change among reached | Overall change |
| --- | --- | --- | --- |
| Preselection | 100% | 5 | ? |
| Annual Lite | 100% | 1 | ? |
| Flash sale | 20% | 3 | ? |
| Listener count | 100% | 0.2 | ? |
| Invite reward | ? | not tested | ? |

> [!question] Your turn
>
> 1. Fill in the blanks and rank the drivers.
> 2. What kind of option is Annual Lite?
> 3. Name one possible stack.
> 4. Give one ordinary reason, one limit and one test for your top driver.

> [!check]- Answer & Why  
> **Overall changes:** preselection 5 points, Annual Lite 1 point, flash sale 0.6 points, listener count 0.2 points. The invite reward cannot reach anyone before the annual purchase, so it fails the timing gate.
>
> **Ranking:** preselection, Annual Lite, flash sale, listener count. The banner looks urgent, but it reaches only one user in five.
>
> **Annual Lite** is a dominated option, or decoy: it costs more than Annual and offers less. It may make Annual look better.
>
> **Possible stack:** preselection and the decoy both favor Annual. Do not add 5 and 1 and claim 6 points. Someone who accepts the selected box may never compare the other options.
>
> **Ordinary reason:** a year of monthly payments is $120, so Annual saves $36 for someone who stays all year.
>
> **Limit:** the default result may not carry over to users with a firm plan preference.
>
> **Test:** randomly show either preselected Annual or no preselection, and compare annual purchases per user shown the page. Also check refunds. If the difference stays near zero in large enough tests, move the default down.

### Boundary Conditions & Failure Modes

#### Knowing the name does not protect you

In anchoring experiments, warning people beforehand has often failed to remove the anchor's pull. Recognizing bias in others can also leave your own **bias blind spot** untouched.

Use a **procedural safeguard**, a step you carry out every time. Before settling your ranking, write the strongest case that your number one driver is wrong (consider-the-opposite). This can help, but it does not guarantee a correct answer.

#### Study results have boundaries

| Tempting shortcut | Why it can fail |
| --- | --- |
| "Decoys always work." | The attraction effect often weakens or disappears when qualities are shown in pictures or experienced directly instead of compared as numbers. |
| "Defaults always have a large effect." | Effects vary widely across settings, and some tests find none or a reversal. |
| "The published effect will be our effect." | One 2022 comparison by DellaVigna and Linos found average gains of 8.7 points in published academic trials of small choice-design changes, and 1.4 points in large government-linked programs. |
| "A popularity count is like group conformity." | In Asch's line-judging studies, people answered aloud before a unanimous group. About a third of answers on the rigged trials followed the wrong majority, and one ally reduced this sharply. A number on a web page creates a different situation. |
| "A reward always increases effort." | It can increase effort, but it can also make a friendly recommendation feel like selling. In some experiments, small payments led to worse performance than no payment. |

For rewards, run a pilot comparison of no reward and the proposed reward. Measure the quality and lasting result, not only the number of invitations.

#### When one-at-a-time tests are not enough

Two features may depend on each other. To check, create four versions: both present, only the first, only the second, and neither. Then you can see whether one feature's effect changes when the other is present.

If you have no page-specific data, say so and call your ranking **provisional**. An ordinary reason, such as a truly better price, may turn out to explain most of the behavior.

### Exit Check (Unassisted Problem & Transfer)

Take a blank page. Do not look back at the routine until you finish.

> [!question] Unassisted problem: the gym offer  
> Explain why people who join choose the **12-month contract**.
>
> - A large headline says "First month $1," for the annual contract only.
> - Before seeing prices, visitors write down fitness goals and receive a free training session.
> - The annual box is already ticked.
> - Months 2 to 12 cost $49 each. A one-time $39 fee appears at signing.
> - Month-to-month costs $60, with no fee.
> - A banner says "Only 5 founder spots left," covering either plan.
> - A sign says "1,300 members."
> - After signing, members get a T-shirt for bringing a friend.
>
> Write a ranked diagnosis with stacks, limits, an ordinary reason and one test per leading driver.

> [!check]- Answer & Why  
> Your order may differ if you justify it with timing, reach, fit and support. With no test data, every rank is provisional.
>
| Rank | Driver | Limit | One random-assignment test |
| --- | --- | --- | --- |
| 1 | $1 headline draws attention while the later costs stay less visible | Careful budgeters may calculate the total. | Show the $579 first-year total beside the headline. |
| 2 | Pre-ticked annual box (default) | Less likely to matter for people with a firm choice. | Require visitors to tick one plan. |
| 3 | Free session may prompt a return favor (reciprocity); written goals may prompt consistency | Weak if the session feels like a sales trick or goals do not suggest a long contract. | Offer the session before versus after plan choice. Keep the goals form the same. |
>
> **The third test** checks the session, not the goals form. Testing the form needs a separate comparison.
>
> **Stack:** the low headline, goal writing and ticked box can all favor the same contract.
>
> **Ordinary reason:** annual costs $1 + 11 \times 49 + 39 = 579$ dollars, while 12 monthly payments cost $720. It saves $141 for someone who stays all year. Someone staying 9 months or fewer would pay less month-to-month.
>
> **Lower or excluded:** the founder banner and member count do not clearly favor annual over monthly. The T-shirt comes too late. A $1 price is not free, so do not call this a zero-price effect.
>
> **Outcome check:** measure contract choice, then cancellation requests, attendance and complaints. A change in sign-ups alone does not show that members are better off.

> [!question] Transfer: the water letter  
> A water company wants households to use less. Its letter has:
>
> - a large photo of a cracked, empty reservoir
> - a chart comparing the household's use with its neighbors'
> - a $20 rebate for cutting next month's use by 10%
> - the line "Leaks could cost you $60 a year"
>
> Diagnose what might change water use. Would your ranking be the same for every household?

> [!check]- Answer & Why  
> Name the behavior: change in metered water use next month, compared with households sent no letter. Check heavy and light users separately.
>
> A defensible provisional ranking for **above-average users** is:
>
| Rank | Driver | Limit | Test: randomly send the letter... |
| --- | --- | --- | --- |
| 1 | Neighbor comparison (descriptive norm) | Weak if households do not see the neighbors as similar. | with or without the chart |
| 2 | Rebate (incentive) | Weak if saving 10% feels impossible; people may also shift use between months to qualify. | with or without the rebate, tracking several months |
| 3 | Leak message (loss framing) | Depends on whether people can find and fix leaks. | with the leak line worded as a loss or an equal saving |
>
> The loss-wording test tells you whether the *frame* matters, not whether mentioning leaks at all matters.
>
> **Light users are different.** Learning that neighbors use more could lead them to use more too (boomerang effect). Test adding a message that approves low use, which is an injunctive norm.
>
> **The photo** is the most dramatic feature, but drama does not earn first place. It may matter more during a real local drought. Compare letters with and without it.
>
> **Stack and ordinary reason:** chart plus rebate may work differently together than apart. Weather or a water-rate increase could also change use, which is why you need randomly assigned households measured over the same period.

### Retention Anchors

**Decision triggers**

| When you notice... | Do this |
| --- | --- |
| Several pushes on one page | Pin one behavior, then check for stacking. |
| A flashing banner or striking photo | Ask about timing, reach, fit and support before ranking it. |
| A reward | Ask what behavior it pays for, when it arrives and what it might weaken. |
| A study offered as proof | Compare its people and setting with yours. |

**Things that stay true**

- A named mechanism is a candidate, not a finding.
- Ranking belongs to one behavior and one setting.
- Stacked effects do not automatically add.
- Each test needs an outcome that could move your explanation down.

**Common traps**

- "It is dramatic, so it is the main driver."
- "I spotted the bias, so I am protected from it."
- "Sign-ups rose, so customers benefited."
- "No ordinary explanation is needed because I found a bias."

**Your blank-page cue:** **Pin, Walk, Gate, Stack, Rank, Limit and Test.**
