## When the Number Becomes the Job

### Advance Organizer

In *The Deal Both Firms Wanted and Nobody Signed*, you saw that a firm (the **principal**) and the person acting for it (the **agent**) can want different things.

This unit looks at one common source of that gap, the **scorecard**. Firms cannot watch everything, so they count something and attach praise, rank or money to the count. People then adjust to what is counted.

The skill to build is this: **given a scorecard, forecast how behavior will bend before the damage shows.** This helps you read an executive memo, a reorganization that stalls, a counterpart who accepts a strange deal, or a company making a public mess.

> [!question] Entry Prediction  
> A customer support team closes 40 tickets a day. (A *ticket* is the record of one customer's problem.) The manager starts ranking staff by tickets closed and ties a bonus to the ranking. A month later the team closes 60 a day.
>
> What happened to the number of customer problems **solved**?
>
> - (a) It rose by about half.
> - (b) This number alone cannot tell us.
> - (c) It certainly fell.
>
> Choose one, and write down your reason.

> [!check]- Answer & Why  
> **(b).** "Closed" records that someone marked a ticket finished. It does not record that the problem went away. Solved problems could have risen, stayed flat or fallen.
>
> (a) treats the count as if it were the goal. (c) goes too far the other way: you have a good reason to *suspect* shortcuts, but a suspicion is not yet an observation.

### Intuition to Formalism

#### Concrete: Dana's day

Dana has 6 hours (360 minutes) for tickets. There are two ways to close one:

- A **real fix** takes 30 minutes. The customer's problem goes away.
- A **quick close** takes 5 minutes. Dana pastes a help link and marks the ticket closed. To keep the arithmetic simple, assume this solves nothing.

| Dana's day | Fixes every ticket | Mixes in quick closes |
| --- | --- | --- |
| Real fixes | 12 | 8 |
| Quick closes | 0 | 24 |
| Minutes used | $12 \times 30 = 360$ | $8 \times 30 + 24 \times 5 = 360$ |
| **Tickets closed (on the scorecard)** | **12** | **32** |
| **Customers helped (the goal)** | **12** | **8** |

Dana works the same hours. Her score nearly triples while the number of people she helps drops by a third.

#### Representational: where the two come apart

```mermaid
flowchart TD
    M["Counted: tickets closed per day"] -. "stands in for" .-> G["Goal: customer problems solved"]
    M --> R["Rank and bonus"]
    R --> A["Agent with limited hours"]
    A --> F["Real fix, 30 minutes"]
    A --> Q["Quick close, 5 minutes"]
    F -->|"raises"| M
    F -->|"achieves"| G
    Q -->|"raises"| M
    Q --> U["Problem still there"]
    U -->|"customer writes again: new ticket"| A
```

Follow the two paths. The real fix feeds both the count and the goal. The quick close feeds only the count. It also sends the customer back, which creates **another ticket that can be closed again**.

#### Abstract: the rule

A **proxy metric** is a count or score that stands in for a goal that is harder to measure. "Tickets closed" is a proxy for "problems solved."

**Metric gaming** is changing behavior so that the proxy rises in ways that add little to the goal, or harm it.

> **The rule:** When something important to a person rides on a proxy, expect effort to drift toward the cheapest ways of raising it. Wherever a cheap way raises the number *without* serving the goal, expect the number and the goal to separate.

This pattern is often called *Goodhart's law*.

### First-Principles Mechanism & Misconceptions

#### Why it happens

1. **The goal is hard to see.** Checking whether a problem was truly solved takes follow-up. Counting closed tickets is instant.
2. **The proxy leaves a gap.** Some actions raise the count without reaching the goal.
3. **The reward pays for the count.** A real fix earns Dana 2 closes an hour. A quick close earns 12 an hour, six times as much.
4. **Time is limited.** Each hour spent on a hard case is an hour of lost score.

To find the gap, look for four kinds of shortcut:

- **Pick the easy ones:** hard cases wait or get passed along.
- **Split:** one problem is counted as several.
- **Push outside the count:** work nobody measures, such as coaching a new colleague, gets dropped.
- **Record what did not happen:** this is outright falsification.

#### When does the pressure weaken?

Gaming is usually weaker when little rides on the number, when the only practical way to raise it is to serve the goal, or when the goal is also checked separately and that check matters to the person. Professional pride can also hold people back. None of these guarantees safety, and a second check can be gamed too.

A rising number is also not proof of gaming. A rival explanation, such as a new tool that really does speed up fixes, has to be checked.

#### Misconception 1: "The metric improved, so the goal improved"

**Predict:** A memo says, "Ticket closures are up 50%. Service has never been better."

**Refute:** Take a team that closed 40 a day with 90% truly fixed, and now closes 60 with 55% truly fixed.

|  | Before | After | Change |
| --- | --- | --- | --- |
| Tickets closed | 40 | 60 | up 20 |
| Problems fixed | $40 \times 0.90 = 36$ | $60 \times 0.55 = 33$ | down 3 |
| Closed but not fixed | 4 | 27 | up 23 |

**Repair:** Read "the number rose" as an observation about **the number**. "The goal improved" is an inference that needs its own evidence.

#### Misconception 2: "Only bad employees game metrics"

**Predict:** "Hire honest people and the problem goes away."

**Refute:** Dana need not decide to cheat. She closes one ticket where the customer has gone quiet. Then she sends a help link for a question that looks simple. Each choice seems defensible. Meanwhile a colleague who does this tops the ranking, and Dana's careful work puts her near the bottom.

**Repair:** Ask "What would an ordinary, busy person do here?" before asking who is to blame. People remain responsible for lying or fraud. The scorecard helps explain why shortcuts **spread**.

A well-argued email saying "customers matter" may not change much. Dana may already agree. The bonus still pays for closes.

### Worked Example, Then Your Turn

#### The forecasting routine

1. **Separate** the goal from the counted thing.
2. **Locate** who gains or loses from the count.
3. **List** ways to raise the count, and mark which ones skip the goal.
4. **Forecast** what happens to the number and to the goal, and name where the damage would show.

#### Worked: a phone help line

*Scorecard: supervisors are ranked on average call length, and shorter is better.*

| Step | Reasoning | Why this step matters |
| --- | --- | --- |
| 1. Separate | Goal: callers' problems get resolved. Counted: minutes per call. | Short calls and solved problems are different things. |
| 2. Locate | Supervisors' rank depends on it, so they will press their staff. | Pressure can travel down a reporting line. |
| 3. List | Explain clearly (serves the goal). Transfer hard calls elsewhere, rush the caller, or "accidentally" disconnect (skip the goal). | The last three are often easier than getting better at explaining. |
| 4. Forecast | Call length falls. Transfers and repeat calls rise. Some callers give up. | This tells you which records to check: transfers and repeat calls. |

> [!question] Your Turn  
> *Scorecard: a hiring team earns a bonus based on job interviews scheduled per week.*
>
> Steps 1 and 2 are done for you. **Goal:** hire people who do the job well. **Counted:** interviews scheduled. **Who gains:** each recruiter.
>
> Complete step 3 (two shortcuts) and step 4 (the forecast, including one record you would check).

> [!check]- Answer & Why  
> **Step 3:** Invite applicants who clearly do not fit; book extra interview rounds for the same person; count interviews that are likely to be cancelled.
>
> **Step 4:** Interviews scheduled rise. The share of interviews leading to a good hire falls, and managers lose hours interviewing. Check hires per 100 interviews, or cancellations.
>
> **Why:** Each shortcut adds to the count without adding a suitable hire. The cost also lands on the hiring managers, who are stakeholders outside the bonus.

### Contrasting Cases

#### Case A: Wells Fargo, a real failure

The US bank pushed branch staff hard to sell customers more products, such as additional accounts and cards. Many accounts were opened without customers' permission. In 2016, regulators and the city of Los Angeles announced $185 million in penalties. Estimates of possibly unauthorized accounts were about 2 million, later raised to about 3.5 million.

The bank reported firing about 5,300 employees over several years, and its early public response leaned on individual wrongdoing. A 2017 report by the bank's own independent directors traced the problem to the sales culture and the way performance was managed.

**Lesson:** the account count rose without matching customer benefit. Misconduct by thousands of people points you to look at what they were all being pushed to do.

#### Case B: a reorganization (invented example)

A firm splits into regional units, each scored only on its own revenue. The new org chart and launch memo say "collaborate." Managers soon stop sending customers to other regions, even when another region could serve them better.

**Lesson:** the chart shows who reports to whom. It does not show what people are pushed to do. Referrals might raise total revenue, but someone would still have to settle **who gets the credit**. Creating more value does not remove the fight over splitting it.

#### Case C: a negotiation (invented example)

A buyer is scored on **percent discount off list price**. The goal is to pay less.

| Offer | List price | Discount | Firm actually pays |
| --- | --- | --- | --- |
| Original | $100 | 20\% | $80.00 |
| "Better deal" | $130 | 35\% | $84.50 |

**Lesson:** the seller raises the starting number, an anchor, and then gives a bigger discount. The buyer's score improves while the firm pays $4.50 more per unit. If you know the other agent's scorecard, you can predict which offers they may welcome.

#### Non-example: a rise that is not gaming (invented example)

A parcel company's on-time rate rises after it installs a faster sorting machine. Delivery times recorded by customers improve too, complaints about late parcels fall, and the definition of "on time" is unchanged.

| Case | Number up? | Goal up? | Reading |
| --- | --- | --- | --- |
| Wells Fargo accounts | Yes | Not to match; customers were harmed | Gaming, including fraud |
| Buyer's discount | Yes | No, price rose | The score is being exploited |
| Parcel on-time rate | Yes | Yes, on separate evidence | No sign of gaming |

(Case B is different again: each region may be raising its own number while the **whole firm** does worse.)

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism  
> In two or three sentences, explain why a decent employee ranked on closes per day might close unsolved tickets.

> [!check]- Answer & Why  
> Closing is counted, but solving is not checked. A quick close takes far less time than a real fix, so it earns more score per hour, and rank or money rides on the score. Small defensible shortcuts then become normal, especially when colleagues who take them rank higher.
>
> **Why this counts:** a full answer names the gap between proxy and goal, the cheaper route, and what rides on it. "Some people are lazy" names none of these.

> [!question] 2. Discrimination  
> Two warehouses report more parcels shipped per day.
>
> - **North** moved popular items next to the packing tables. Customer orders completed per day also rose.
> - **South** began sending one order in three separate boxes. Customer orders completed per day did not change.
>
> Which shows metric gaming, and what tells you?

> [!check]- Answer & Why  
> **South.** It split the unit being counted, so parcels rose while completed orders did not. It also probably pays more for shipping.
>
> North's count rose along with a measure closer to the goal. The test is not whether behavior changed, since both warehouses changed. The test is whether the change served the goal.

> [!question] 3. Transfer: a public crisis  
> A heater maker learns that some units overheat. Its communications team is scored on **the share of public complaints answered within one hour**. Engineering controls the facts about the defect. Forecast the team's behavior and the effect on customers.

> [!check]- Answer & Why  
> Expect fast, copied replies such as "We take this seriously, please message us." The team may avoid waiting for engineering's answer, since waiting breaks the one-hour mark. The score can look excellent while customers still do not know whether to unplug the heater. Public anger is likely to grow.
>
> Check how many customers received clear safety instructions, and how many complained again.
>
> **Why:** a reply raises the count whether or not it helps. Useful content depends on another group's work, which the score does not reward the team for waiting on.

> [!question] 4. Transfer: the bargaining table  
> A software seller's representative is ranked on **contracts signed by December 31**. Her firm wants profitable, lasting customers. You are the buyer on December 20, and your current software works until June. What behavior do you forecast, and who has leverage?

> [!check]- Answer & Why  
> Expect her to push for a signature now and to offer discounts or easy terms, possibly ones that hurt her firm's profit. Promises about later service may get loose.
>
> You probably have leverage: she faces a deadline and you have a workable alternative until June. This is uneven time pressure.
>
> **Limits:** her discounts may need another person's sign-off, and you have inferred her pressure from the scorecard. Also get any promise in writing.

> [!question] 5. Spiral link: Said, Done, or Guessed?  
> A memo states: "Our daily close target is working. Closes rose from 40 to 60, so customers are better served."
>
> Sort the claims into said, done (observed) and guessed. Give one rival explanation and one record to check.

> [!check]- Answer & Why  
> **Said:** the memo asserts that the target is working.  
> **Done:** 60 tickets were marked closed, up from 40, assuming the records are accurate.  
> **Guessed:** customers are better served, and the target produced that benefit.
>
> **Rival explanation:** staff are closing unsolved tickets, and returning customers create extra ones.  
> **Record to check:** how many customers write again about the same problem within, say, two weeks.
>
> **Why:** the observed count fits both the memo's story and the rival one, so the count alone cannot choose between them.

### Retention Anchors

**Primitives**

- **Proxy metric:** a countable stand-in for a harder-to-measure goal.
- **Metric gaming:** raising the stand-in in ways that add little to the goal or harm it.

**Causal chain**

- Goal hard to see → proxy counted → something rides on it → cheapest routes attract effort → number and goal can separate.

**Forecasting routine**

- Separate, Locate, List, Forecast.

**Refuted**

- "The number rose, so things improved." Check the goal separately.
- "Only bad people game." Ordinary people respond to what is rewarded, though they remain responsible for fraud.
- "The org chart tells me what people will do." Check the scorecard too.
