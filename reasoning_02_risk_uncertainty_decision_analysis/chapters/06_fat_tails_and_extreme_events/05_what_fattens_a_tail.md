## What Fattens a Tail

### Advance Organizer

You have seen two shapes of randomness. The **bell** (normal pattern) makes huge outcomes vanishingly rare. A **fat tail** leaves them rare but still likely enough to matter.

- **From Fat Tails and Power Laws:** in a fat-tailed quantity, the largest case can dominate the total, and running averages settle slowly or not at all.
- **From Sharing Risk and Hidden Common Causes:** spreading risk across many bets helps when they are independent, and helps much less when one cause hits them all.

This unit asks what *produces* the extra extremes. A bell is a good model when an outcome comes from pushes that are:

| Condition | Plain meaning |
| --- | --- |
| **Many** | Lots of separate pushes |
| **Small** | No single push matters much |
| **Independent** | One push tells you nothing about another |
| **Added** | The pushes are summed |

When you read a risk memo, your job is to find where this recipe breaks.

> [!question] Entry Prediction  
> A hospital has three backup generators. Each one fails to start on about 2 of every 100 outage nights.
>
> On what share of outage nights do **all three** fail?
>
> - (a) About 1 night in 125,000
> - (b) About 1 night in 100
> - (c) These numbers are not enough to tell
>
> Write down your choice **and** how confident you are (50% to 100%) before opening the answer.

> [!check]- Answer & Why  
> **(c).** Answer (a) comes from $0.02 \times 0.02 \times 0.02$. That multiplication is valid only if the failures are independent, and nothing above says they are. Answer (b) is possible, as the next section shows.
>
> If you chose (a) with high confidence, notice that the arithmetic felt solid while the assumption under it went unchecked. Feeling sure and being right are separate things.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A shared cause

Now add one fact. All three generators sit in the same basement.

<!-- tapestry-visual:start id=ch06.it05.v1 -->
![Cutaway of a basement holding three generators, with one level of floodwater reaching all of them.](Attachments/ch06_it05_v1.jpg)
*Three machines, one basement: a single flood reaches every backup.*
<!-- tapestry-visual:end id=ch06.it05.v1 -->

Suppose the basement floods on 1 outage night in 100, and a flood stops all three. On dry nights, each generator fails on its own 1 time in 100.

```mermaid
flowchart TD
    A(("Outage night")) -->|"Flood 0.01"| B["All three fail: 1.00"]
    A -->|"Dry 0.99"| C(("Each fails on its own"))
    C -->|"0.000001"| D["All three fail"]
    C -->|"0.999999"| E["At least one runs"]
```

**Worked example**

1. **One generator's failure rate:** $0.01 + 0.99 \times 0.01 = 0.0199$, about 2%. *Why:* there are two separate paths to failure, flood or own fault, so we add across paths.
2. **All three, with the shared basement:** $0.01 \times 1 + 0.99 \times 0.01^3 \approx 0.0100$. *Why:* we multiply along each path, then add.
3. **All three, wrongly assuming independence:** $0.0199^3 \approx 0.0000079$. *Why it is wrong:* it treats three floods as three separate pieces of bad luck, when there is only one flood.

The true chance is about **1,270 times** the naive one.

#### Step 2: Look at the whole shape

Here are 1,000,000 outage nights under each model. Both give every generator the same 1.99% failure rate.

| Generators failed | Independent model | Shared basement |
| --- | --- | --- |
| 0 | 941,480 | 960,596 |
| 1 | 57,348 | 29,109 |
| 2 | 1,164 | 294 |
| **3** | **8** | **10,001** |

The shared basement produces *more* perfect nights and *fewer* partial failures. Everyday records look better, while total failure is far more common. The average number of failed generators is identical in both columns (0.0597 per night), so the average cannot reveal the difference.

This is **correlated failure**: parts failing together more often than their separate failure rates would suggest if they were independent. The thing they share (a room, a supplier, a power feed, an assumption) is a **shared dependency**.

> [!question] Faded Example  
> A factory has two suppliers. In 5% of months a port closure stops both. In other months, each fails on its own with probability 3%.
>
> 1. One supplier's monthly failure rate = $0.05 + 0.95 \times __$
> 2. Both fail, correct method = $0.05 + 0.95 \times __$
> 3. Both fail, naive independence = $(\_\_)^2$
> 4. Which number should the factory plan around, and why?

> [!check]- Answer & Why
>
> 1. $0.05 + 0.95 \times 0.03 = 0.0785$
> 2. $0.05 + 0.95 \times 0.03^2 \approx 0.0509$
> 3. $0.0785^2 \approx 0.0062$
> 4. About **5.1%**, roughly 8 times the naive 0.6%. The port closure is one event that reaches both suppliers. Having two suppliers protects well against each one's private troubles and not at all against the closure.

#### Step 3: Cascades and feedback

A **cascade** is a chain in which one failure raises the chance of the next. No outside flood is needed.

Five power lines share 80 units of load, 16 each. A line shuts off if it must carry more than its limit. Assume load always splits evenly among the survivors.

```mermaid
flowchart LR
    A["A line shuts off"] --> B["Survivors take its load"]
    B --> C{"Load above limit?"}
    C -->|"Yes"| A
    C -->|"No"| D["Cascade stops"]
```

**Worked example**

| Limit per line | Lines lost at first | Load on each survivor | Result |
| --- | --- | --- | --- |
| 19 | 1 | $80/4 = 20$ | Over the limit, so all collapse |
| 21 | 1 | $80/4 = 20$ | Holds |
| 21 | 2 | $80/3 \approx 26.7$ | Over the limit, so all collapse |

*Why this matters:* a small change in spare room (19 versus 21) separates a one-line nuisance from a total blackout. The size of the outcome is not proportional to the size of the trigger.

A cascade is one form of **feedback**, where the result of a process loops back and changes what happens next. **Self-reinforcing** feedback pushes further in the same direction: withdrawals from a bank frighten others into withdrawing. **Dampening** feedback pushes back: a long queue discourages new arrivals.

> [!question] Faded Example  
> Six pumps share 120 units of flow equally. Each shuts off above 25 units.
>
> 1. One pump fails. What does each survivor carry, and what happens?
> 2. A second pump fails. What does each survivor carry, and what happens?

> [!check]- Answer & Why
>
> 1. $120/5 = 24$. This is under 25, so the damage stays at one pump.
> 2. $120/4 = 30$. This is over 25, so the remaining pumps shut off too.
>
> The system can absorb one loss, and a second loss is effectively a loss of all six. Counting "six pumps" overstates the protection.

#### Step 4: Multiplicative growth

**Additive growth** changes a quantity by a fixed *amount* each step. **Multiplicative growth** changes it by a *factor*, so each step's size depends on the current size.

Start at 100 and flip a fair coin 10 times.

- **Additive:** heads adds 50, tails subtracts 40.
- **Multiplicative:** heads multiplies by 1.5, tails by 0.6.

The first flip looks the same in both: 150 or 90. After 10 flips:

| After 10 flips | Additive | Multiplicative |
| --- | --- | --- |
| Average across players | 150 | about 163 |
| Median player | 150 | about 59 |
| Luckiest path (1 in 1,024) | 600 | about 5,767 |
| Luckiest ÷ average | 4 | about 35 |

*Why:* a 50% gain on 100 adds 50, but a 50% gain on 1,000 adds 500. Later pushes stop being small. A few lucky runs grow enormous and pull the average up.

About **83%** of multiplicative players finish below the average. The average across many parallel players is not what one player should expect to get. That is the non-ergodic trap again, now visible as a stretched tail.

#### Step 5: The invariant rule

| What you spot | Bell condition broken | Question to ask |
| --- | --- | --- |
| Shared dependency | Independent | What one thing could hit many parts at once? |
| Cascade or self-reinforcing feedback | Independent, and often Small | Does one failure or action make the next more likely? |
| Multiplicative growth | Added, and eventually Small | Does each step scale with the current size? |

**Rule:** before trusting a bell, or multiplying separate failure chances together, check for all three.

### First-Principles Mechanism & Misconceptions

#### Why independence keeps tails thin

With many independent pushes, a huge total needs most of them to point the same way by coincidence. That is like hundreds of coins nearly all landing heads.

A link between the pushes removes the need for coincidence. One flood, one trip or one early lucky break can line up many of them.

For a shared cause $C$, the calculation is:

$$
P(\text{all fail}) = P(C)\,P(\text{all fail}\mid C) + P(\text{not } C)\,P(\text{all fail}\mid \text{not } C)
$$

If $C$ is very likely to take everything down, the first term sets a floor. Adding more generators to the same basement shrinks the second term and leaves the first untouched.

#### Misconception: "Rare alone means rare together"

> [!question] Predict  
> Pump A fails on 1 day in 100. So does pump B. What are the lowest and highest possible chances that both fail on the same day?

> [!check]- Answer & Why  
> **Refute:** the answer can be anywhere from **0** to **1 in 100**. It is 0 if they never fail on the same day, and 1 in 100 if they always fail together. The value 1 in 10,000 is only the special case of independence.
>
> **Repair:** separate failure rates give you a range. To find the joint chance, you need to know what the parts share and how one failure affects the other.

#### Why a clean record can mislead

In the basement model, the chance of seeing **no flood** in 100 outage nights is $0.99^{100} \approx 37\%$. A hospital could easily have a spotless record and still face the 1% total failure on every outage. Zero observed failures does not mean zero risk.

The exposure also builds up. If nights are independent of each other, the chance of at least one total failure in 20 outage nights is $1 - 0.99^{20} \approx 18\%$. The naive model says about 0.016%.

#### Boundary conditions

- **A link does not guarantee a power law.** The three mechanisms can make extremes much more common than a bell predicts. Whether the tail follows the power-law doubling rule needs separate evidence. For example, independent random multiplying by itself gives a long upper tail that is not necessarily a power law.
- **Not all feedback fattens.** Dampening feedback tends to pull outcomes back toward the middle.
- **Spare room can stop a cascade,** but only up to a point, as the 21-unit lines showed.
- **Weak links matter less than strong ones.** Few real parts are perfectly independent. Ask whether the link is strong and widespread enough to change the answer.

### Contrasting Cases

| Case | What links the pieces | Verdict |
| --- | --- | --- |
| **Fukushima, 2011:** a tsunami flooded most of the emergency diesel generators | One wave reached many backups | Shared dependency |
| **North American blackout, 2003:** line failures in Ohio spread until about 50 million people lost power | Lost lines pushed load onto others | Cascade |
| **A video app where viewers share clips, bringing more viewers who share** | Current audience sets the size of the next step | Multiplicative growth through self-reinforcement |
| **Non-example:** a shop's daily takings from thousands of unrelated, small purchases | Little links one purchase to another | A bell is a reasonable first model |

The non-example can change. A payday, a storm or a viral post would give thousands of customers a shared cause. The verdict belongs to the *structure in that situation*, not to the label "shop sales."

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Name the three tail fatteners. For each, say which part of "many, small, independent, added" it breaks, and why.

> [!check]- Answer & Why
>
> - **Correlated failure from a shared dependency** breaks *independent*: one cause moves many parts together.
> - **Cascade or self-reinforcing feedback** breaks *independent*: one event changes the odds of the next. A small trigger can also end up having a large effect.
> - **Multiplicative growth** breaks *added*: factors compound, so later changes can be large in absolute size.

> [!question] 2. Discrimination  
> Which of these has a structure that fattens a tail?
>
> - (a) The total weight of 20 unrelated passengers in a lift
> - (b) 40 bank branches that all receive the same software update overnight
> - (c) Drivers who hear about a traffic jam and take other roads
> - (d) A fund that reinvests everything, gaining or losing a percentage each year

> [!check]- Answer & Why
>
> - (a) **No.** The weights are many, fairly small, largely independent and added.
> - (b) **Yes.** One faulty update can break all 40 branches together.
> - (c) **No.** This is dampening feedback, which eases the jam.
> - (d) **Yes.** The results multiply, so the average can sit well above what a typical path achieves.

> [!question] 3. Novel transfer  
> A memo says: "We run 4 servers. Each is down on 1% of days, so all four are down on 1 day in 100 million. We are very confident."
>
> You learn that:
>
> - All four use one power feed, which fails on 0.5% of days and stops them all.
> - Each server can handle 100 units and normally carries 70. Load splits evenly, and an overloaded server shuts off.
> - The 1% covers each server's own faults only.
>
> What is wrong, how large is the error, and what would you change?

> [!check]- Answer & Why  
> **Shared dependency:** the power feed alone puts total failure at no less than 0.5%, or 1 day in 200. That is 500,000 times the memo's figure.
>
> **Cascade:** total load is $4 \times 70 = 280$. With 3 servers each carries about 93, which holds. With 2 each carries 140, so both shut off. **Any two own faults take down all four.**
>
> The chance of at least two own faults is $1 - 0.99^4 - 4(0.01)(0.99^3) \approx 0.00059$.
>
> **Combined:** $0.005 + 0.995 \times 0.00059 \approx 0.0056$ per day. If days are independent, the chance of at least one total outage in a year is $1 - (1 - 0.0056)^{365} \approx 87\%$.
>
> **Changes:** add a separate power feed, and add enough spare capacity to survive losing two servers (each would need to handle at least 140 units). More servers on the same feed would leave the 0.5% floor in place.
>
> The memo's confidence came from correct multiplication applied to the wrong structure. This is model error.

> [!question] 4. Spiral link  
> An insurer covers 5,000 houses in one coastal town against typhoon damage and says pooling makes total claims predictable. Separately, a manager trusts a forecast because five analysts agree, though all five used the same spreadsheet. What mistake do they share?

> [!check]- Answer & Why  
> Both **count items when they should count independent sources of luck or evidence.**
>
> One typhoon can damage thousands of houses together, so pooling them does little against that cause. Five analysts copying one spreadsheet are echoes: an error in it appears five times, and averaging does not remove it.
>
> Pooling still smooths unrelated losses such as individual kitchen fires. Extra analysts still help when they bring separate data or methods.

### Retention Anchors

**Primitives**

- **Bell recipe:** many, small, independent, added.
- **Correlated failure:** parts fail together more often than independence predicts.
- **Cascade:** one failure raises the chance of the next.
- **Feedback:** results loop back, either reinforcing or dampening.
- **Multiplicative growth:** each step scales with the current size.

**Causal edges**

- Shared dependency → failures arrive together → more total failures.
- Load shifts to survivors → limit exceeded → further failures.
- Repeated multiplication → a few enormous paths → average rises above typical.

**Refuted misconceptions**

- "Rare alone means rare together." Separate rates do not fix the joint chance.
- "A bell fits the extremes." Check the recipe first.
- "The average is what I will get." Under multiplicative growth, most players can finish below it.
- "I am confident and the arithmetic is right, so the answer is right." The assumptions need their own check.
