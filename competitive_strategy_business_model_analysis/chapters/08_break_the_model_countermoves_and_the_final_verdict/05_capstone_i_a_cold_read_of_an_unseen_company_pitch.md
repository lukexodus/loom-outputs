## Capstone I: A Cold Read of an Unseen Company Pitch

### Advance Organizer

**Goal.** By the end, you can read a company pitch you have never seen and write a short memo, unaided, that reaches a judgment.

A **cold read** means judging from what is on the page, with no extra research. Use this procedure when someone hands you a pitch and asks, "Would you believe this company can keep its profits?"

**What you bring from earlier units:**

| Earlier unit | One-line refresher |
| --- | --- |
| Copyable edge or real trade-off | A real edge is one rivals would hurt themselves to copy. |
| "We will win on scale" | Size protects only if a challenger cannot reach an efficient size too. |
| Head starts | Being first matters only if it turns into a barrier. |
| Network-effect pitches | More users do not guarantee that users stay. |
| Profit pool after a shakeup | Ask who gets the profit now, not who got it before. |
| War-gaming the reply | A threat counts if someone is able, willing and fast enough to carry it out. |
| How moats die | A change in technology or rules can remove the ground a moat stands on. |

### Entry Prediction

> [!question] Predict before reading on  
> Two analysts read the same pitch for a tutoring app.
>
> - **Analyst A** writes a paragraph each on rivalry, new entrants, substitutes, buyers, suppliers, scale, brand and network effects. A ends: "There are both strengths and risks."
> - **Analyst B** writes: "No moat. Parents can pay tutors directly after the first lesson. I am 100% certain."
>
> Which memo is more useful? What is still wrong with it?

> [!check]- Answer & Why  
> **B is more useful** because it makes a claim that someone can act on and test. A lists observations but decides nothing. Running every framework gives you material for a judgment, which is different from reaching one.
>
> **B is still flawed.** "100% certain" hides how much evidence sits behind the claim, and it gives no way to find out that B is wrong. A strong verdict commits to an answer *and* says what would change it.

### Conceptual Why + Worked Example

#### Start with pairs that looked alike

**Platforms (businesses that connect two groups): Airbnb and Homejoy.** Both introduced strangers and took a cut. Homejoy, which matched households with cleaners, closed in July 2015, blaming weak profitability and lawsuits over how its workers were classified. Outside accounts add another problem: after the first booking, households and cleaners could swap contact details and leave the platform out. Airbnb went on to become profitable. A traveller often wants a different place next time, so the platform stays useful. [Inference] [Wikipedia](https://en.wikipedia.org/wiki/Homejoy)[oii.ox.ac.uk](https://www.oii.ox.ac.uk/?p=14787)

**Direct-to-consumer (selling your own brand straight to buyers): Casper and Warby Parker.** For mattress seller Casper, the stock market story ended in a buyout at $6.90 a share, well under its $12 starting price of February 2020, after losses in every quarter up to the deal's announcement. Eyewear seller Warby Parker did better, but keep the size of "better" in view. Its 2025 profit was $1.6 million on $871.9 million of revenue, a margin of about 0.2%. Surviving is not the same as having a moat. [Bloomberg](https://www.bloomberg.com/news/articles/2021-11-15/casper-soars-after-white-knight-rescues-company-from-fumbled-ipo)[retaildive](https://www.retaildive.com/news/warby-parker-first-annual-net-income-fourth-quarter-2025-earnings/813223)

**Incumbents (established firms): Fujifilm and Kodak.** Both faced the move to digital photography. Fujifilm carried its skills into other profitable markets. Kodak filed for bankruptcy protection in 2012.

The labels "platform", "direct seller" and "incumbent" did not tell you how each firm would fare. You had to find the fact underneath. That also disposes of three common pitch lines:

| Pitch line | Why it is not enough |
| --- | --- |
| "We run it better than anyone." | Good operations can often be copied. Running well is not a strategy by itself. |
| "We got there first." | A head start fades unless it builds a barrier. |
| "We have network effects." | Users may join several networks, or meet through yours and then leave. |

#### The three-question verdict memo

A **three-question verdict memo** is a short note that answers these in order:

1. **Is there a durable moat?** Yes or no, with the deciding reason.
2. **Who will capture the value?** Name the group.
3. **Which counter-move is most dangerous?** Name one.

It then adds **stated confidence and a reversal trigger**. Confidence says how sure you are (high, medium or low) *and why*. A reversal trigger is something observable, with a threshold and a time limit, that would change your verdict.

```mermaid
flowchart TD
    A["Read pitch: what is the claim?"] --> B["Find the fact that would flip the answer"]
    B --> C{"Q1: Benefit AND barrier?"}
    C -->|Yes| D["Q2: Who can still take the profit?"]
    C -->|No| E["Q2: Where does the value go instead?"]
    D --> F["Q3: Pick the worst move that is able, willing, fast"]
    E --> F
    F --> G["State confidence and why"]
    G --> H["Write the reversal trigger"]
```

**Why this order works.** Question 1 tests whether there is anything to protect. Question 2 matters even when the answer is yes, because a company can block rivals and still lose its profit to a supplier. Question 3 tests your first two answers against someone who is trying to beat them.

**The filtering rule:** use a tool only if its result could change one of your three answers.

#### Worked example: TutorLoop (an invented company)

> "TutorLoop matches parents with private maths tutors in one city. We were first. We have the most tutors, so network effects make us unbeatable."

**Facts supplied:**

- Parents pay $30 a lesson. The tutor keeps $22.50 and TutorLoop keeps $7.50.
- Payment handling and support cost TutorLoop $2.50 a lesson.
- Winning one new family costs $40.
- Families who joined last quarter booked 5 lessons on average through the app, then stopped.
- A parent would pay up to $40 a lesson. A tutor would teach for as little as $18.

**Step 0: Find the deciding question.** The claim is "most tutors, therefore unbeatable." The question that could flip it is: *once a parent has found a good tutor, why keep paying through the app?*

**Step 1: Moat.**

- Contribution per lesson (what each lesson adds after its own costs): $7.50 − $2.50 = $5.
- Customer lifetime value on these figures: 5 lessons × $5 = $25.
- Acquisition cost: $40. Each family loses $15, before any fixed costs.

Now apply the benefit-and-barrier test. The *benefit* is real: finding a tutor is easier. The pitch shows no *barrier*. More tutors help a parent choose, but once the choice is made, extra tutors add little. **Verdict: no durable moat.**

**Step 2: Value capture.** Split one lesson's value:

| Who | Calculation | Share |
| --- | --- | --- |
| Parent | $40 − $30 | $10.00 |
| Tutor | $22.50 − $18 | $4.50 |
| TutorLoop | $7.50 − $2.50 | $5.00 |
| **Total** | $40 − $18 − $2.50 | **$19.50** |

Suppose the pair then deals directly at $27. The parent gets $13, the tutor gets $9, and the total is $22. The total is *higher* without TutorLoop, because its $2.50 cost disappears. For repeat lessons its added value is therefore nothing, unless it offers something they would miss. The pitch shows nothing of that kind. **Parents and tutors capture the value.**

**Step 3: Counter-move.**

| Move | Able? | Willing? | Fast enough? |
| --- | --- | --- | --- |
| Parent and tutor go direct | Yes, they swap numbers | Yes: parent saves $3, tutor gains $4.50 | Yes, after lesson one |
| Rival app takes a smaller cut | Yes, easy to launch | Plausibly | Months |
| Tutoring chain adds matching | Yes | Doubtful, as it could undercut its own lessons | Slower |

**Most dangerous: going direct.** A counter-move does not have to come from a rival company. Here your own two customer groups can make it.

**Step 4: Confidence and trigger.** Confidence is **medium**. The loss per family follows from the figures, but "stopped booking" does not prove "went direct." Some families may have stopped tutoring altogether, and the data cover one quarter.

For the trigger, find the number of lessons needed to recover $40:

$$
5 \times n = 40 \quad\Rightarrow\quad n = 8
$$

**The finished memo:**

> **Verdict:** No durable moat. Families can keep the tutor and drop the app.  
> **Value:** Parents and tutors capture it on repeat lessons.  
> **Main threat:** Going direct.  
> **Confidence:** Medium. One quarter of data, and we do not know why families stopped.  
> **I would reverse this if** each of the next two quarterly groups of new families averages more than 8 app lessons at today's price and cut, *and* this holds after a cheaper rival app starts operating.

The trigger has two parts for a reason. More than 8 lessons shows that a family repays its cost. Staying despite a cheaper rival is evidence of a barrier.

### Faded Example

**BrightBrew (invented).** "We post freshly roasted coffee every month. We launched first in our country and our packing is the most efficient around."

**Facts:** The price is $24 a month and the variable cost is $15. Each month 12.5% of subscribers cancel. Winning a subscriber costs $45, up from $30 a year ago. Two similar services launched this year. Supermarkets sell comparable beans. Cancelling takes one click.

> [!question] Fill the blanks  
> **Step 0 (done):** The deciding question is what stops a subscriber from getting similar coffee elsewhere.  
> **Step 1 (started):** Contribution is $24 − $15 = $9 a month.
>
> 1. Average lifetime = ____ months. Lifetime value = ____. Compare it with acquisition cost.
> 2. Moat verdict, with the deciding reason: ____
> 3. Who captures the value? ____
> 4. Most dangerous counter-move (check able, willing, fast): ____
> 5. Confidence, why, and reversal trigger: ____

> [!check]- Answer & Why
>
> 1. **Lifetime** = 1 ÷ 0.125 = **8 months**. **Value** = 8 × $9 = **$72**, which beats the $45 cost by $27.
> 2. **No durable moat, although each subscriber is currently profitable.** The benefit is good coffee delivered. Nothing shown stops others offering it. Efficient packing is operational effectiveness, and being first has produced no lock-in.
> 3. **Coffee drinkers gain** from the added choice. **Sellers of advertising may also be taking more**, if the rise in acquisition cost comes from firms bidding for the same attention. [Inference] BrightBrew's added value looks small, since similar coffee remains if it vanishes.
> 4. **The new subscription services competing for the same buyers.** They are able (launching is easy), willing (they have no existing subscribers whose prices they must protect) and fast (they are already here). Supermarkets are a substitute, but the facts show no new move by them.
> 5. **Medium.** The case for no barrier is clear, but the speed of profit erosion rests on two acquisition-cost readings. **Reverse if**, over the next four quarters with both rivals still operating, BrightBrew holds its $24 price, monthly cancellations stay at or below 12.5\% and acquisition cost stays at or below $45. Then look for the barrier you missed.
>
> **Why profit does not settle it:** if cancellations reached 20%, lifetime would be 5 months and value 5 × $9 = $45, exactly the cost of winning the subscriber.

### Boundary Conditions & Failure Modes

| Where it breaks | What it looks like | Repair |
| --- | --- | --- |
| Framework dump | Many headings, no verdict | Keep only what could change an answer. |
| Thin pitch | The deciding number is missing | Say "no moat demonstrated", mark confidence low and name the number. |
| Vague trigger | "If the market changes" | Give an observable, a threshold and a date. |
| Moat mistaken for capture | "Rivals can't enter, so profit is safe" | Check suppliers, buyers and platforms you depend on. |
| Old threshold reused | Price or cost changes, trigger stays | Recalculate. |
| Shifting ground | A new technology or rule appears | Date the memo and watch an early warning sign. |

**A threshold can move a long way.** If TutorLoop cut its share to 10%, it would keep $3 a lesson and contribute only $0.50 after costs. Recovering $40 would then take 80 lessons, not 8.

**The lifetime-value shortcut is generous.** It ignores fixed costs and the fact that money arriving later is worth less. Failing the test is a serious warning. Passing it does not establish a moat.

### Exit Check (Unassisted Problem & Transfer)

Write each memo before opening the answer.

> [!question] Unassisted problem: HillGas (invented)  
> "We are the only cooking-gas delivery service in a remote town. We have been profitable for five years. Our moat is obvious."
>
> - Fixed costs are $12,000 a month.
> - The price is $10 a delivery, the most the town council allows.
> - Variable cost is $6 a delivery. Of this, $4 goes to the only refilling plant within practical trucking distance.
> - The town orders 4,000 deliveries a month.
> - The contract with the plant ends in 8 months.
> - Assume a newcomer would have the same costs.
>
> Write the full memo: three questions, confidence and reversal trigger.

> [!check]- Answer & Why  
> **The numbers that matter**
>
> - Profit now: 4,000 × $4 − $12,000 = **$4,000 a month**.
> - Break-even: $12,000 ÷ $4 = **3,000 deliveries**, or 75% of the town.
> - If two firms split demand equally: 2,000 × $4 − $12,000 = **a $4,000 loss each**.
>
> **Moat:** Yes, against new entrants. The market is too small for two firms of efficient size.
>
> **Value capture:** The refilling plant can take HillGas's profit. A $1 rise in its charge cuts contribution to $3, and 4,000 × $3 − $12,000 = 0. The price cap stops HillGas passing the rise on.
>
> **Most dangerous counter-move:** The plant raising its charge at renewal. It is able (sole source), willing (up to $4,000 more a month) and fast enough (8 months). Raising by more than $1 would push HillGas into losses and put the plant's own sales at risk. A newcomer's price attack is far less likely, since the newcomer would expect losses.
>
> **Confidence:** High on the barrier to entrants, given the stated costs. Medium on the plant's move, because we know its power but not its intentions.
>
> **Reverse the capture call if** HillGas signs a multi-year contract holding the charge at $4, or gains a second practical refill source before renewal. **Reverse the moat call if** demand approaches 6,000 deliveries a month, enough for two firms to break even.
>
> **Why this matters:** "Rivals cannot enter" and "the company keeps the profit" are separate claims.

> [!question] Transfer: clinic software (invented)  
> An established firm charges 400 dental clinics $200 a month each. Changing software costs a clinic about $3,000 in staff retraining and record transfer.
>
> A newcomer offers the same service for $150 and will do the transfer and training free. This is expected to leave the clinic with about $600 of its own cost. The free help costs the newcomer $2,400 per clinic, and each clinic then contributes $100 a month to the newcomer.
>
> Does the established firm still have a durable moat? Write the memo.

> [!check]- Answer & Why  
> **The deciding change**
>
> - Before: a clinic saves $50 a month, so recovering $3,000 takes **60 months**.
> - After: recovering $600 takes **12 months**.
> - The newcomer recovers its $2,400 in **24 months**, if the clinic stays that long.
>
> **Verdict:** The switching-cost moat is no longer durable, provided the newcomer can deliver the transfer as promised.
>
> **Value:** Clinics capture more of it, through a lower price or a better offer from either firm.
>
> **Most dangerous counter-move:** Free transfer combined with the lower price. The newcomer is able if it can fund the upfront cost, willing if clinics tend to stay beyond 24 months, and fast if transfers go smoothly. Matching $150 would cost the established firm 400 × $50 = **$20,000 of revenue a month**, so it may hesitate. This is the incumbent's dilemma.
>
> **Confidence:** Medium. The $600 figure is an expectation that has not yet been shown.
>
> **Reverse if** completed transfers show clinics still bearing close to $3,000, or if after 12 months of active selling fewer than 20 of the 400 clinics have moved. The limit of 20 (5%) is a judgment call, and a memo should say so.
>
> **Mark your own memo:** Did you commit? Name who gains? Name one move and test it? Give a reason for your confidence and a trigger someone could check?

### Retention Anchors

**Memo skeleton**

```
VERDICT:     moat / no moat, because [deciding fact]
VALUE:       [who] captures it, because [their position]
THREAT:      [one move], able + willing + fast
CONFIDENCE:  high / medium / low, because [weakest evidence]
REVERSE IF:  [observable] [threshold] [by when]
```

**Decision triggers**

- "We were first": ask what the head start has built.
- "Network effects": ask whether users can join a rival too, or go around you.
- "We are more efficient": ask what stops others from matching it.
- "We are the only one": ask who you depend on.

**Invariants**

- A moat needs both a benefit and a barrier.
- Current profit does not prove a barrier.
- Blocking entrants does not guarantee keeping the profit.

**Error traps**

- Listing frameworks and calling the list a conclusion.
- Sounding certain in place of giving evidence.
- Writing a trigger that nobody could observe.
