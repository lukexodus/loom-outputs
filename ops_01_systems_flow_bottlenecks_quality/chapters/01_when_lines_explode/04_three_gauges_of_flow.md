## Three Gauges of Flow

### Advance Organizer

**Where you are:** Chapter 1, *When Lines Explode*. You can already tell when a line will grow. This unit gives you three measurements that show what the growth is doing.

**Refreshers:**

- *The Coffee Counter Collapse:* when work arrives faster than it can be served, a backlog piles up.
- *Typical, Spread and How Often:* an average or median gives a typical value, and the range shows how far values spread.

**The problem solved:** A manager says, "We're taking on more work, so we're getting faster." To test that claim, you need to measure three different things and not let one stand in for another.

> [!question] Entry Prediction  
> A phone repair kiosk has one technician who takes exactly 10 minutes per phone.
>
> - **Day A:** a customer drops off a phone every 10 minutes.
> - **Day B:** a customer drops off a phone every 5 minutes.
>
> Compared with Day A, will each of these go **up**, go **down** or **stay the same** on Day B?
>
> 1. Phones finished per hour
> 2. Phones sitting in the kiosk
> 3. Time each phone spends in the kiosk

> [!check]- Answer & Why
>
> 1. **Stays the same** at 6 per hour. The technician was already busy the whole time on Day A, and extra phones do not make a repair shorter.
> 2. **Goes up.** Phones enter at 12 per hour and leave at 6 per hour, so the difference piles up.
> 3. **Goes up.** Each new phone waits behind a longer line.

---

### Concrete-to-Abstract Model

#### The grounded case

A **ledger** is a log with one row per item, showing when it came in and when it left. Here is Day B. The kiosk opens empty at 9:00, and phones are repaired one at a time in arrival order.

| Phone | Dropped off | Repair starts | Picked up | Minutes inside |
| --- | --- | --- | --- | --- |
| P1 | 9:00 | 9:00 | 9:10 | 10 |
| P2 | 9:05 | 9:10 | 9:20 | 15 |
| P3 | 9:10 | 9:20 | 9:30 | 20 |
| P4 | 9:15 | 9:30 | 9:40 | 25 |
| P5 | 9:20 | 9:40 | 9:50 | 30 |
| P6 | 9:25 | 9:50 | 10:00 | 35 |

Phones P7 to P12 arrive from 9:30 to 9:55 and are still inside at 10:00. Assume each phone is picked up the moment its repair ends.

#### The same ledger as a picture

**Day B timeline: one bar per phone (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 355" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Day B phone timeline (svg_diagram)</title>  
<g fill="currentColor">  
<text x="45" y="41">P1</text><text x="45" y="63">P2</text><text x="45" y="85">P3</text><text x="45" y="107">P4</text><text x="45" y="129">P5</text><text x="45" y="151">P6</text><text x="45" y="173">P7</text><text x="45" y="195">P8</text><text x="45" y="217">P9</text><text x="45" y="239">P10</text><text x="45" y="261">P11</text><text x="45" y="283">P12</text>  
</g>  
<g fill="`#e0a458`">  
<rect x="130" y="52" width="50" height="14" /><rect x="180" y="74" width="100" height="14" /><rect x="230" y="96" width="150" height="14" /><rect x="280" y="118" width="200" height="14" /><rect x="330" y="140" width="250" height="14" /><rect x="380" y="162" width="300" height="14" /><rect x="430" y="184" width="250" height="14" /><rect x="480" y="206" width="200" height="14" /><rect x="530" y="228" width="150" height="14" /><rect x="580" y="250" width="100" height="14" /><rect x="630" y="272" width="50" height="14" />  
</g>  
<g fill="`#3b6ea8`">  
<rect x="80" y="30" width="100" height="14" /><rect x="180" y="52" width="100" height="14" /><rect x="280" y="74" width="100" height="14" /><rect x="380" y="96" width="100" height="14" /><rect x="480" y="118" width="100" height="14" /><rect x="580" y="140" width="100" height="14" />  
</g>  
<g fill="currentColor">  
<circle cx="180" cy="37" r="5" /><circle cx="280" cy="59" r="5" /><circle cx="380" cy="81" r="5" /><circle cx="480" cy="103" r="5" /><circle cx="580" cy="125" r="5" /><circle cx="680" cy="147" r="5" />  
</g>  
<line x1="650" y1="22" x2="650" y2="300" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<text x="655" y="17" text-anchor="end" fill="currentColor">Snapshot at 9:57 crosses 7 bars</text>  
<line x1="80" y1="300" x2="680" y2="300" stroke="currentColor" />  
<g fill="currentColor" text-anchor="middle">  
<text x="80" y="317">9:00</text><text x="180" y="317">9:10</text><text x="280" y="317">9:20</text><text x="380" y="317">9:30</text><text x="480" y="317">9:40</text><text x="580" y="317">9:50</text><text x="680" y="317">10:00</text>  
</g>  
<rect x="80" y="332" width="14" height="12" fill="`#e0a458`" /><text x="100" y="343" fill="currentColor">waiting</text>  
<rect x="180" y="332" width="14" height="12" fill="`#3b6ea8`" /><text x="200" y="343" fill="currentColor">being repaired</text>  
<circle cx="330" cy="338" r="5" fill="currentColor" /><text x="342" y="343" fill="currentColor">finished and picked up</text>  
</svg>

You can read this picture in three directions:

| Gauge | How to read it | On Day B |
| --- | --- | --- |
| **Throughput**: items finished per unit of time | Count the exit dots in a stretch of time | 6 dots in 1 hour = **6 phones per hour** |
| **Work-in-progress (WIP)**: items that have entered but not left | Cut straight down at one instant and count the bars | At 9:57, **7 phones** |
| **Flow time**: how long one item spends from entry to exit | Measure one bar from left end to right end | P6: **35 minutes** |

WIP includes items that are waiting *and* items being worked on. Flow time likewise includes both waiting and work.

#### The structure

```mermaid
flowchart LR
    A["Entry: phone dropped off"] --> W
    subgraph S["Inside the boundary: count these for WIP"]
        W["Waiting"] --> R["Being repaired"]
    end
    R --> C["Exit: count these per hour for throughput"]
    A -. "flow time: one phone, entry to exit" .-> C
```

The **boundary** is your chosen line between "outside" and "inside". All three gauges must use the same one. If WIP starts counting at drop-off, flow time must start at drop-off too.

#### The invariant

WIP is a **stock**, like the water in a tub. Its inflow is arrivals and its outflow is finishes, and throughput is that outflow measured as a rate. So at any instant $t$:

$$
\text{WIP at } t = \text{inside at start} + \text{entered by } t - \text{left by } t
$$

At 9:57 on Day B this gives $0 + 12 - 5 = 7$. An item leaving exactly at $t$ counts as already left.

The other two gauges are:

$$
\text{Throughput} = \frac{\text{items finished in the window}}{\text{length of the window}}
$$

$$
\text{Flow time of one item} = \text{exit time} - \text{entry time}
$$

A **window** is the stretch of time you count over. Always state it.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a help desk

A help desk logs support requests, called tickets. It starts at 9:00 with none open. Measure all three gauges for 9:00 to 13:00.

| Ticket | Opened | Closed | Minutes inside |
| --- | --- | --- | --- |
| T1 | 9:00 | 9:40 | 40 |
| T2 | 9:20 | 10:30 | 70 |
| T3 | 9:50 | 11:00 | 70 |
| T4 | 10:10 | 12:20 | 130 |
| T5 | 11:00 | 12:50 | 110 |
| T6 | 11:30 | still open | not yet known |
| T7 | 12:40 | still open | not yet known |

**Step 1: Set the boundary.** A ticket is inside from "opened" to "closed". *Why:* without this rule, two people could count different things.

**Step 2: Throughput.** Five tickets closed in 4 hours:

$$
\frac{5}{4} = 1.25 \text{ tickets per hour}
$$

*Why:* only finished items count. T6 and T7 were started but have produced no finish.

**Step 3: WIP at 11:15.** Five tickets had opened and three had closed, so $5 - 3 = 2$ (T4 and T5). *Why:* WIP belongs to an instant. At 13:00 it is $7 - 5 = 2$ (T6 and T7), a different pair of tickets.

**Step 4: Flow time.** For the five finished tickets:

- Average: $(40+70+70+130+110)/5 = 84$ minutes
- Median: 70 minutes
- Range: $130 - 40 = 90$ minutes

*Why:* different items spend different times inside, so report a typical value and the spread.

**Step 5: Check what is missing.** By 13:00, T6 has already been inside for 90 minutes and is not done. *Why this matters:* an average of finished items leaves out unfinished ones, which can make a growing line look healthier than it is.

#### Faded step: a tailor shop

The shop opens empty on day 0. Each number below marks the end of that day.

| Order | In | Out |
| --- | --- | --- |
| A | 0 | 3 |
| B | 1 | 5 |
| C | 2 | 8 |
| D | 4 | 9 |
| E | 5 | 10 |
| F | 7 | still inside |
| G | 9 | still inside |

**Done for you:** over days 0 to 10, five orders finished, so throughput is $5/10 = 0.5$ orders per day.

> [!question] Your turn
>
> 1. What is the WIP at the end of day 6?
> 2. What is the average flow time of the finished orders?
> 3. On average, one order finishes every $10/5 = 2$ days. Why is that not the flow time?

> [!check]- Answer & Why
>
> 1. **3 orders.** Five had entered by day 6 (A to E) and two had left (A and B), giving $5 - 2 = 3$. They are C, D and E.
> 2. **4.6 days.** The flow times are 3, 4, 6, 5 and 5, and $23/5 = 4.6$. F and G have no exit yet, so their flow times are unknown.
> 3. The 2 days is the average **spacing between finishes** across the window. Flow time is how long **one order** stays inside. Several orders are inside at once, so their stays overlap.

#### Misconception repair 1: "Starting more work makes us finish more"

| Phones accepted per hour | Technician busy | Finished per hour | What happens inside |
| --- | --- | --- | --- |
| 3 | 50% | 3 | No line, 10-minute flow time |
| 6 | 100% | 6 | No line, 10-minute flow time |
| 12 | 100% | 6 | WIP and flow time keep growing |

Going from 3 to 6 **does** raise throughput, because the technician had idle time to fill. Going from 6 to 12 does not, because there is no spare capacity left. The extra starts become extra WIP.

**Repair:** starting more work raises finishing only while someone who can do that work would otherwise be idle for lack of it.

The smooth middle row depends on perfectly regular arrivals and repair times. With real variability, running at 100% busy would not stay free of lines.

#### Misconception repair 2: "Throughput and flow time are both just speed"

Each can change while the other stays put.

| Kiosk setup | Throughput | Flow time |
| --- | --- | --- |
| 1 technician, arrivals every 10 min | 6 per hour | 10 min for every phone |
| 1 technician, arrivals every 5 min | 6 per hour | 10, 15, 20 min and rising |
| 2 technicians, arrivals every 5 min | 12 per hour | 10 min for every phone |

**Repair:** throughput answers "How many come out per hour?" Flow time answers "How long does mine take?" A shop owner may care most about the first, while a waiting customer feels the second.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using the word "speed", explain why Day B has the same throughput as Day A but more WIP and longer flow times.

> [!check]- Answer & Why  
> The technician can finish only one phone every 10 minutes, and was already fully busy on Day A. Throughput therefore stays at 6 per hour. On Day B phones enter at 12 per hour, so WIP grows by 6 each hour. A new phone must wait for those ahead of it, so later arrivals spend longer inside.
>
> A complete answer links all three: a **fixed finishing rate**, **inflow above outflow**, and **a longer line ahead of each newcomer**.

> [!question] 2. Transfer: the "faster" software team  
> A manager reports: "We now work on twice as many features at once, and everyone is busy. We're moving much faster."
>
| Measure | Before | After |
| --- | --- | --- |
| Features finished in 4 weeks | 8 | 8 |
| Features started but unfinished, at month end | 5 | 10 |
| Weeks inside, for five sampled finished features | 2, 3, 2, 3, 3 | 4, 5, 6, 5, 6 |
>
> (a) Name and evaluate each of the three gauges.  
> (b) Is the team faster?  
> (c) The manager wants to start five more features. What do you advise, and what fact would change your advice?

> [!check]- Answer & Why  
> **(a)**
>
> - **Throughput:** $8/4 = 2$ features per week, both before and after.
> - **WIP:** up from 5 to 10 features.
> - **Flow time:** the sample average rose from $13/5 = 2.6$ weeks to $26/5 = 5.2$ weeks. This is a sample, so it estimates the typical value.
>
> **(b)** No. The team finishes no more per week, and the sampled features each took longer. Being busy and having more items open are not evidence of more finishes.
>
> **(c)** Advise against it. With everyone already busy, more starts are likely to add WIP and waiting without adding finishes. The advice could change if some people who can do the new work were idle because they had nothing to do. Then starting work they can actually complete could raise throughput.

---

### Retention Anchors

**Core primitives**

| Gauge | Kind of quantity | Example unit | Question it answers |
| --- | --- | --- | --- |
| Throughput | Rate | phones per hour | How many get finished? |
| WIP | Stock | phones | How many are inside right now? |
| Flow time | Duration | minutes | How long does one item stay? |

**Causal edges**

- Arrivals above finishes → WIP grows.
- Longer line ahead of an item, served in arrival order at the same rate → longer flow time.
- More starts while workers have idle time → throughput can rise.
- More starts while workers are fully busy → WIP rises, but throughput does not.

**Boundary conditions**

- Use one boundary for all three gauges.
- State the window for throughput and the instant for WIP.
- Flow time is known only after an item leaves, so also check how long unfinished items have been inside.
- "One finish every so many minutes" describes spacing at the exit, not any item's time inside.
