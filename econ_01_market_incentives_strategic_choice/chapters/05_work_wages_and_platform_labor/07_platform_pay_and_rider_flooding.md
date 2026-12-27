## Platform Pay and Rider Flooding

### Advance Organizer

**Where you are:** Chapter 5, Work, Wages, and Platform Labor (unit 38 of 57).

**What you already have:**

- A **platform** (an app that connects two groups, here customers and riders) gains value for each side as the other side grows.
- Higher surge pay can change both *whether* someone works and *how many* hours they work.
- A town with one employer can hold wages below what workers add in value.
- Paying per task (**piece rate**) changes behavior differently from paying per hour.

**The problem this unit solves:** A platform or regulator raises pay per trip. After everyone has had time to react, who is actually better off?

As in *Four Markets That Surprise Us*, the first effect you see may not be where the market ends up.

> [!question] Entry Prediction  
> A delivery app raises pay per trip by $1. Anyone can sign up as a rider. Two months later, will riders' earnings per hour, after costs, be **(a)** up about as much as on day one, **(b)** close to where they started, or **(c)** lower than where they started? Write one sentence saying why.

> [!check]- Answer & Why  
> **(b)** is the baseline answer when joining is easy and riders have similar alternatives. The raise makes riding more attractive than other work, so more riders arrive. They share the orders, and each rider gets fewer trips. Arrivals stop when riding is no longer better than the alternative. Answer (a) describes day one only.

### Concrete-to-Abstract Model

#### A restaurant strip

A row of restaurants sends out **120 orders per hour**. There are **60 riders online** (logged in and ready), so each gets 2 trips per hour. Each trip takes 20 minutes.

| Item | Amount |
| --- | --- |
| Pay per trip | $4.50 |
| Fuel and wear per trip | $0.50 |
| Phone data and bike rental per hour online | $1.00 |
| Trips per rider per hour | 2 |
| **Net earnings per hour** (after costs) | $(4.50 - 0.50) \times 2 - 1 = \$7$ |

Each rider's next best option, such as a shop job, is also worth $7 an hour. That is the **opportunity cost** of riding.

#### Three new ideas

**1. Utilization and idle time.** *Utilization* is the share of online time spent on a paid trip. *Idle time* is the rest: online, waiting, and unpaid. Here each rider is busy 40 of 60 minutes, so utilization is about 67% and idle time is 20 minutes.

**2. Contractor status and shifted costs.** A *contractor* is treated as self-employed rather than as an employee. Under this arrangement the rider typically pays for fuel, data and repairs, and earns nothing while waiting. Legal rules differ by place.

| If one more rider waits at the curb... | Who bears the cost of the waiting? |
| --- | --- |
| Employee paid by the hour | Mostly the firm, so it has a reason to limit hiring |
| Contractor paid per trip | Mostly the rider, so the platform has much less reason to limit sign-ups |

**3. Free entry dilutes earnings.** *Free entry* means new riders can join easily. To *dilute* is to spread the same thing more thinly. Riders keep joining while riding pays more than their next best option, and each arrival leaves fewer orders for everyone else.

#### The strip before and after a $1 raise

Pay rises to $5.50 per trip. Suppose orders stay at 120. In the picture, each figure stands for 5 riders. Count the figures **delivering**, then those **waiting at the curb**.

<!-- tapestry-visual:start id=ch05.it07.v1 -->
![The same restaurant strip before and after a pay raise. Before, 8 rider figures deliver and 4 wait at the curb. After, 8 still deliver but 7 wait. Each figure represents 5 riders.](Attachments/ch05_it07_v1.jpg)
*Same orders, so the same 8 figures are delivering. The extra riders all show up in the waiting line, which grows from 4 figures to 7.*
<!-- tapestry-visual:end id=ch05.it07.v1 -->

The number of riders busy at any moment depends on orders and trip length: 120 orders × one third of an hour = **40 busy riders**. With orders and trip length unchanged, extra riders add to the waiting line.

#### The causal chain

#### The general rule

Let $p$ be pay per trip, $c$ cost per trip, $Q$ orders per hour, $N$ riders online, and $F$ cost per hour online. If orders are shared evenly:

$$
\text{Net per hour} = (p-c)\times\frac{Q}{N} - F
$$

Riders stop arriving when net per hour equals the next best option, $W$. Rearranging gives the resting number of riders:

$$
N = \frac{(p-c)\times Q}{W+F}
$$

**The invariant** (the thing that stays put): with free entry and similar riders, net hourly earnings drift back to $W$. The number of riders and their idle time do the adjusting.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the $1 raise

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Check the start | $4 \times 2 - 1 = 7 = W$ | No one has a reason to join or leave. |
| 2. First-order effect | $5 \times \frac{120}{60} - 1 = \$9$ | New riders take time to arrive, so hold $N$ at 60. |
| 3. Second-order pressure | $\$9 > \$7$ | Riding now beats the alternative, so riders flow in. |
| 4. New resting point | $N = \frac{5 \times 120}{7+1} = 75$ | Inflow stops when net is back to $7. |
| 5. Trace idle time | $\frac{120}{75} = 1.6$ trips, or 32 busy minutes | Utilization falls from 67% to about 53%. Idle time rises from 20 to 28 minutes. |

**Follow the money.** With 120 orders, the raise adds $120 per hour in total rider pay.

- **$105** is net earnings for the 15 newcomers (15 × $7). They gave up $7-an-hour work to get it, so they are no better off.
- **$15** covers the newcomers' hourly costs.
- The original 60 riders end with the same $7 each as before.

Customers likely get faster pickup, because more riders are waiting nearby. That is a real benefit, paid for partly with riders' waiting time.

Timing matters, as in *The Slow Burn*. Supply responds little in the first days and much more after sign-ups catch up. It also adds to what you saw in the surge-pay unit: individual riders' extra hours and newcomers' entry both put more riders on the road.

#### Faded example: you finish it

Pay rises from $4.50 to **$6.50**. The app also adds a customer fee, and orders fall from 120 to **100** per hour. Costs and $W = \$7$ are unchanged.

> [!question] Complete steps 2 and 3
>
> 1. **Day-one net, with 60 riders:** $(6.50-0.50)\times\frac{100}{60}-1 = \$9$
> 2. **Resting number of riders:** $N = \_\_\_$
> 3. **Trips per rider, utilization, and net per hour at rest:** $\_\_\_$

> [!check]- Answer & Why  
> **Step 2:** $N = \frac{6 \times 100}{8} = 75$. Riders arrive until net falls to $7.
>
> **Step 3:** Each gets $100/75 \approx 1.33$ trips, or about 27 busy minutes. Utilization is about **44%**, and net is **$7**.
>
> **Why:** The raise was twice as large as before, yet net still returns to $7. Orders are now divided more thinly for two reasons: more riders and fewer orders.

#### Misconception repair

**"A higher per-trip rate permanently raises riders' hourly earnings."**

It sounds right because it is true on day one: the same trips each pay more. The mistake is treating trips per hour as fixed. Entry changes it.

There is real evidence for this. A study of US Uber drivers, who drive cars rather than deliver food, found that fare increases at first raised hourly earnings, but lower utilization brought them back to about the earlier rate in roughly two months. Riders there got shorter waits as partial compensation for higher prices. Note that two of the three authors worked for Uber and held shares in it. [nber](https://www.nber.org/papers/w30883)[nber](https://www.nber.org/system/files/working_papers/w30883/w30883.pdf)

#### When the result changes

| Condition | What happens to riders' net hourly earnings |
| --- | --- |
| Free entry, similar riders | Return to about $W$ |
| Platform or city caps who can ride | Gain can last for insiders; outsiders are shut out (rationing the right to sell) |
| Few extra people are willing to ride | Part of the gain can last |
| Next best option $W$ improves | Riders leave until net rises to match |

The same logic handles other policy levers:

| Lever | Day one | After riders adjust, with free entry |
| --- | --- | --- |
| Platform takes a bigger fee from each trip | Net falls | Some riders leave; net recovers toward $W$; customers likely wait longer |
| Guaranteed hourly pay above $W$, paid for all online time | Net rises | Riders keep arriving even as trips thin out; the platform's top-up bill grows, so it has a strong reason to cap log-ons |

A related real case: New York City set a driver pay standard in 2019 that took utilization into account. In response, Uber and Lyft stopped signing up new drivers and later began restricting drivers' access. When you analyze a pay rule, always ask how the platform can limit **how many** people work under it. [escholarship](https://escholarship.org/content/qt3xb4152j/qt3xb4152j.pdf?t=rcss5d)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the chain  
> A friend says, "The app paid $1 more per trip, so riders must be richer." In three or four sentences, explain what could make this false. Name the condition your argument depends on.

> [!check]- Answer & Why  
> A strong answer links these steps: higher pay per trip raises net earnings at first, riding then beats other work, more riders or hours arrive, the same orders are split more ways, and idle time rises until the advantage is gone.
>
> **The condition:** entry is easy and there are plenty of riders with similar alternatives. Without it, some or all of the gain can last. "Pay per trip" and "earnings per hour" differ because trips per hour can change.

> [!question] 2. New case: motorcycle taxis  
> A city cuts the app's commission (its share of each fare) from 30% to 15%. Fares are $10, and the number of rides stays at 200 per hour. Each ride takes 15 minutes and costs the driver $1. Being online costs $3 per hour. There are 100 drivers, each earning $9 net per hour, equal to their next best option.
>
> **(a)** With free entry, what are the new resting number of drivers and utilization?  
> **(b)** What changes if the city instead limits permits to the existing 100 drivers?

> [!check]- Answer & Why  
> **(a)** The driver's take after ride cost rises from $6 to $7.50. Day-one net is $7.50 \times 2 - 3 = \$12$. At rest, $N = \frac{7.50 \times 200}{9+3} = 125$. Each driver gets 1.6 rides, or 24 busy minutes, so utilization falls from 50\% to **40\%**. Net returns to **$9**. Passengers likely wait less.
>
> **(b)** Entry is blocked, so the 100 drivers keep **$12** and utilization stays at 50\%. People outside who would ride for $9 cannot. If permits can be rented out, the rent could rise toward the extra $3 per hour, moving the gain from the person driving to the permit owner.
>
> **Why:** A commission cut works like a per-trip raise. Whether it lasts depends on whether drivers can enter.

### Retention Anchors

**Core primitives**

- **Utilization:** paid trip time ÷ online time.
- **Free entry dilutes earnings:** newcomers share the same pool of orders.
- **Contractor status:** costs and unpaid waiting tend to fall on the rider.
- **Net per hour:** $(p-c)\times Q/N - F$.

**Causal edges**

- Pay up → net up briefly → entry up → trips per rider down → net back toward $W$.
- More idle riders → likely shorter customer waits.
- Higher customer fee → fewer orders → even thinner trips for each rider.

**Boundary conditions**

- "Back to $W$" assumes easy entry and similar riders.
- Caps can preserve gains for insiders by excluding others.
- Short-run and long-run answers differ, so always say which one you mean.

**One question to carry forward:** *After this rule changes, who can still show up?*
