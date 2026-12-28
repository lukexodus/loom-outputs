## What Piles Up: Stocks and Flows

### Advance Organizer

In *Rates: How Fast Work Arrives and Leaves*, you described speed as an amount per unit of time, so "one order every 5 minutes" is the same as "12 orders per hour."

This unit asks what happens to the **things left sitting** while work arrives and leaves: emails in an inbox, boxes in a stockroom, people in a line. By the end, you should be able to say whether a pile will rise, fall or hold.

The path is **rates → what piles up (this unit) → writing the rule and running it in a table (next unit)**.

> [!question] Entry Prediction  
> People join a pharmacy line more slowly as the morning goes on:
>
| Hour | People joining | People served |
| --- | --- | --- |
| 1st | 50 per hour | 20 per hour |
| 2nd | 40 per hour | 20 per hour |
| 3rd | 30 per hour | 20 per hour |
>
> During the **third** hour, is the line getting longer, getting shorter or staying the same? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **Longer.** In the third hour, 30 people join and only 20 are served, so 10 more people are left standing there. Fewer people are joining than before, but still more than are leaving.

---

### Intuition to Formalism (Concreteness Fading)

#### Start with a bathtub

A tap pours 10 liters per minute into a tub. At the same time, the open drain lets out 7 liters per minute. Every minute, 10 liters come in and 7 go out, so 3 more liters stay in the tub.

<!-- tapestry-visual:start id=ch00.it03.v1 -->
![A bathtub seen from the side. Water enters from a tap, collects in the tub and leaves through a drain.](Attachments/ch00_it03_v1.jpg)
*The tap adds, the drain removes, and the water inside is what piles up.*
<!-- tapestry-visual:end id=ch00.it03.v1 -->

The picture has three parts:

- A **stock** (also called an **accumulation**) is the amount of something present at one moment: the liters in the tub right now.
- An **inflow** is the rate at which things are added to the stock: the tap.
- An **outflow** is the rate at which things are removed from the stock: the drain.

To tell them apart, imagine freezing time. You can still count a **stock** ("there are 60 liters in there"). A **flow** only makes sense over a stretch of time ("10 liters *per minute*").

The bathtub comparison has a limit. A real tub tends to drain faster when the water is deeper, but an inbox does not necessarily get answered faster because it is fuller. Here, we hold the drain at a steady rate.

#### The same shape in other places

```mermaid
flowchart LR
    SRC(["Where items come from"]) -->|"inflow: items per hour"| STK["STOCK<br/>items sitting here now"]
    STK -->|"outflow: items per hour"| DST(["Where items go"])
```

| System | Stock (an amount) | Inflow (amount per time) | Outflow (amount per time) |
| --- | --- | --- | --- |
| Bathtub | Liters in the tub | Liters poured per minute | Liters drained per minute |
| Inbox | Unanswered emails | Emails received per hour | Emails answered per hour |
| Stockroom | Boxes on the shelves | Boxes delivered per day | Boxes taken out per day |

#### Net flow: the two rates combined

**Net flow** is inflow minus outflow. It tells you which side is winning, and by how much.

| Inflow (L/min) | Outflow (L/min) | Net flow (L/min) | Water in the tub |
| --- | --- | --- | --- |
| 10 | 7 | +3 | Rises |
| 5 | 7 | −2 | Falls |
| 7 | 7 | 0 | Holds, while water keeps moving |

#### The general rule

$$
\text{net flow} = \text{inflow} - \text{outflow}
$$

| If | Then net flow is | And the stock |
| --- | --- | --- |
| inflow > outflow | positive | rises |
| inflow < outflow | negative | falls |
| inflow = outflow | zero | holds |

While both flows stay steady, you can also find the size of the change:

$$
\text{change in stock} = \text{net flow} \times \text{time}
$$

For the first tub, 4 minutes gives $(+3) \times 4 = 12$ more liters.

Unless a problem here says otherwise, assume each flow is steady over the stated time and that the listed flows are the only ways in or out.

#### Worked example: the support inbox

An inbox holds 20 unanswered emails. New ones arrive at 30 per hour. You answer one every 3 minutes. What happens over the next 2 hours?

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Name the stock | Unanswered emails: 20 | You need to know what is piling up before choosing which rates matter. |
| 2. Match the units | Inflow: 30 per hour. Outflow: $60 \div 3 = 20$ per hour | "3 minutes per email" is a time per item. Flip it into items per time before comparing. |
| 3. Find net flow | $30 - 20 = +10$ per hour | Each hour, 10 more emails come in than go out. |
| 4. State the direction | The stock rises | Net flow is positive. |
| 5. Find the size | $10 \times 2 = 20$ more, giving 40 emails | The same surplus is added in each of the 2 hours. |

You were answering emails the whole time, and the inbox still doubled.

#### Your turn: the café stockroom

A café has 90 milk cartons in its stockroom. It receives 84 cartons per week and uses 15 per day, seven days a week.

> [!question] Faded Example  
> Step 1 is done for you: the stock is **cartons in the stockroom**, currently 90.
>
> 2. Put inflow and outflow in cartons per week.
> 3. Find the net flow.
> 4. State the direction.
> 5. Find how many cartons are there after 2 weeks.
> 6. What delivery rate would hold the stock steady?

> [!check]- Answer & Why  
> 2. Inflow is 84 per week. Outflow is $15 \times 7 = 105$ per week. Both rates must cover the same length of time.  
> 3. Net flow is $84 - 105 = -21$ cartons per week.  
> 4. The stock falls, because more leaves than enters.  
> 5. The change is $-21 \times 2 = -42$, leaving $90 - 42 = 48$ cartons.  
> 6. Holding steady means $\text{inflow} - 105 = 0$, so deliveries must be 105 per week.

---

### First-Principles Mechanism & Misconceptions

#### Why the rule works

Every item added to a stock came in through an inflow. Every item removed left through an outflow. So the change is simply **what came in minus what went out**. Looking at only one side cannot tell you the direction.

Check these conditions before trusting a prediction:

- **Count every way in and out.** A stockroom may gain returned goods and lose damaged ones, as well as receiving deliveries and making sales.
- **Use matching units.** Do not subtract boxes per day from single cartons per week without converting.
- **Recheck when a flow changes.** A rule applied to the morning's rates may not describe the afternoon.
- **Separate room from flow.** A bigger shelf lets more items fit. By itself, it changes neither inflow nor outflow.

#### Misconception 1: "Inflow is falling, so the stock is falling"

> [!question] Predict  
> A shelf holds faulty products waiting to be fixed. A repairer fixes 4 per day. New faulty products reach the shelf at 12, then 9, then 6, then 3 per day. On which day does the shelf first start to empty?

> [!check]- Answer & Why  
> **Day 4**, the first day inflow is below outflow.

**Refute:**

| Day | Inflow | Outflow | Net flow | Shelf |
| --- | --- | --- | --- | --- |
| 1 | 12 | 4 | +8 | Rises |
| 2 | 9 | 4 | +5 | Rises |
| 3 | 6 | 4 | +2 | Rises |
| 4 | 3 | 4 | −1 | Falls |

Inflow drops every day, yet the shelf grows for three of those days.

**Repair:** compare today's inflow with today's **outflow**, not with yesterday's inflow. A falling inflow can mean the pile is still growing, only more slowly.

Notice also that "someone was careless" would not tell you why the pile grew or when it would shrink. You still need to ask what is sending items onto the shelf and what is taking them off.

#### Misconception 2: "A stock holds steady only when nothing is flowing"

> [!question] Predict  
> A line has contained 8 people at the start and end of an hour. During that hour, 40 people joined. How many were served?

> [!check]- Answer & Why  
> **40.** The line did not change, so what went out must equal what came in.

**Refute:** 80 movements happened (40 joining and 40 leaving), while the start and end counts matched.

**Repair:** a steady stock means **net flow is zero**, not that the flows are zero. When joining and serving stay exactly matched, the line stays at whatever size it already has. To shrink it, outflow must exceed inflow for some time.

> [!question] Use the repair  
> People keep joining at 40 per hour. What serving rate would shrink the line from 8 people to 2 in half an hour?

> [!check]- Answer & Why  
> The line must change by $-6$ in $0.5$ hours, so net flow must be $-6 \div 0.5 = -12$ people per hour. Then $40 - \text{outflow} = -12$, giving an outflow of **52 per hour**. Matching the 40 who join would only keep 8 people waiting.

---

### Contrasting Cases

#### Big flows are not the same as big change

| Case | Inflow per hour | Outflow per hour | Net flow per hour | What to notice |
| --- | --- | --- | --- | --- |
| Small clinic waiting room | 6 people | 4 people | +2 | Rises by 2 each hour |
| Busy station platform | 602 people | 600 people | +2 | Also rises by 2 each hour |
| Call-back list | 20 calls | 25 calls | −5 | Busy, but the list falls |

**Non-example:** "One patient waited 40 minutes" is neither a stock nor a flow. It is a length of time, not a count of things present or an amount moving per unit of time.

#### Speeding up the wrong side

A cook places finished plates on a counter, and one server carries them to tables. The counter is the handoff between these two process steps.

```mermaid
flowchart LR
    COOK["Cook"] -->|"inflow to counter"| PASS["STOCK<br/>plates on counter"]
    PASS -->|"outflow from counter"| SERVER["Server takes plates to tables"]
```

| Setup | Cook adds per hour | Server removes per hour | Plates on counter | Plates reaching tables per hour |
| --- | --- | --- | --- | --- |
| Before | 30 | 20 | Rise by 10 per hour | 20 |
| Faster cook | 40 | 20 | Rise by 20 per hour | 20 |

The faster cook makes the pile grow twice as fast, and diners get no extra plates. Making one step quicker does not necessarily make the whole job quicker.

#### A steady outflow with a swinging stock

A shop sells 100 boxes every week.

| Week | Delivered | Sold | Stockroom change |
| --- | --- | --- | --- |
| 1 | 60 | 100 | Falls by 40 |
| 2 | 160 | 100 | Rises by 60 |

Sales did not change. The stockroom swung because **deliveries** changed. When a stock moves unexpectedly, inspect both sides before blaming customers.

---

### Exit Check (Unassisted Production)

Answer from memory, writing your reasoning before opening each answer.

> [!question] 1. Explain the mechanism  
> A manager says, "New complaints have fallen for three weeks, so our pile of open complaints must be shrinking." Explain the error and name the comparison you need.

> [!check]- Answer & Why  
> Open complaints are a stock. New complaints are its inflow, and closed complaints are its outflow. The pile shrinks only if **closings exceed new complaints**. A falling inflow that is still above outflow leaves the pile growing.

> [!question] 2. Stock, inflow, outflow or neither?  
> For a hospital ward, classify:
>
> - a. patients in beds tonight
> - b. patients admitted to the ward per day
> - c. patients discharged per day
> - d. hours one patient has been there

> [!check]- Answer & Why
>
> - a. **Stock:** a count at one moment.
> - b. **Inflow:** patients added per unit of time.
> - c. **Outflow:** patients removed per unit of time.
> - d. **Neither:** a length of time for one person.

> [!question] 3. Transfer to a new system  
> A library cart holds 12 books. Books are added from the front desk at 25 per hour and from a drop box at 15 per hour. A worker shelves one book every 2 minutes.
>
> How many books are on the cart after 3 hours? What time per book would hold the cart steady?

> [!check]- Answer & Why  
> Total inflow is $25 + 15 = 40$ books per hour. Outflow is $60 \div 2 = 30$ per hour. Net flow is $+10$ per hour, so the cart gains 30 books and holds **42**.
>
> To hold steady, outflow must be 40 per hour: $60 \div 40 = 1.5$ minutes, or **90 seconds per book**. Both inflows count because both add to the same stock.

> [!question] 4. Link back to rates  
> A form reaches a desk every 4 minutes. A clerk completes one every 5 minutes, and always has a form to work on. A coworker says, "$4 - 5 = -1$, so the pile is falling." Correct this.

> [!check]- Answer & Why  
> Those numbers are **times per item**, not flows. In items per time, inflow is $60 \div 4 = 15$ forms per hour and outflow is $60 \div 5 = 12$ per hour. Net flow is $+3$ per hour, so the pile **rises**. A shorter time between arrivals means a faster inflow.

---

### Retention Anchors

**Primitives**

- **Stock:** how much is there at one moment.
- **Inflow:** how fast it is being added.
- **Outflow:** how fast it is being removed.
- **Net flow:** inflow minus outflow.

**Cause and effect**

- Positive net flow → stock rises.
- Negative net flow → stock falls.
- Zero net flow → stock holds at its present size.

**Refuted ideas**

- ~~Falling inflow means a falling stock.~~ Compare inflow with outflow.
- ~~A steady stock means nothing is moving.~~ Equal flows can be large.
- ~~A faster step always speeds up the whole job.~~ It may only feed a pile.

**One-line habit:** name the pile, list every way in and out, match the units, then subtract.
