## Six Days in the Suez

### Advance Organizer

You have already traced a supply chain as linked transformations and handoffs, and followed the boxes and movers that connect them. This unit asks what happens when one of those links suddenly stops.

The problem it solves is one of **timing**. When a waterway is blocked, who is hurt, where, and on what date? A planner who can answer that can warn a factory weeks before its parts fail to arrive.

Three ideas do the work: **lead time**, **chokepoint**, and **delayed, propagating disruption**.

> [!question] Entry Prediction  
> A giant ship blocks the Suez Canal for six days. A bicycle factory in the Netherlands has parts on a *different* ship, due to reach the canal two days after the blockage starts.
>
> Commit to an answer before reading on. Will the parts reach the factory (a) on time, (b) up to 6 days late, or (c) more than 6 days late? And when will the Dutch port be most crowded: during the blockage or after it?

> [!check]- Answer & Why  
> In the worked case below the answer is **(c)**, and the port is most crowded **after** the canal reopens. The parts wait at the canal, then wait again at a port where many delayed ships arrive close together. (c) is not guaranteed in every case. It depends on how long each of those two queues is.

### Intuition to Formalism (Concreteness Fading)

#### The concrete event

On 23 March 2021 the *Ever Given*, a container ship about 400 m long, ran aground (stuck its hull on the bottom and banks) in the Suez Canal. It came to rest diagonally across a channel much narrower than the ship is long. The canal is the short sea link between Asia and Europe, and is commonly estimated to carry about 12% of world trade.

In the scene below, follow the **grounded ship** to both **canal banks**, then look at the **queue from the north** and the **queue from the south**. Neither side can pass.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![A very long container ship lies diagonally across a much narrower canal, touching the banks, while lines of cargo ships wait on both sides of it.](Attachments/ch01_it01_v1.jpg)
*Schematic: one hull fills a passage that both directions must share. Real waiting ships mostly anchored at the canal's ends and lakes.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

The ship was refloated (freed and floating again) on 29 March. By then hundreds of vessels were waiting. The canal authority reported the queue cleared on 3 April, after more than 400 ships had passed.

That gives three different dates: **cause starts** (23 March), **cause removed** (29 March), and **queue at the cause cleared** (3 April). The effects farther away run later still.

#### Two new words

- **Lead time** is the time from placing an order until the goods are in your hands, ready to use.
- A **chokepoint** is a narrow spot that a large share of a flow must pass through, with no quick substitute. It can be a waterway, a bridge, a port, or a factory.

#### Worked Example 1: one order, step by step

The factory, the parts and the day counts here are invented for illustration. Only the canal dates are real. Day 0 is 23 March.

The factory's normal lead time for brake parts from China is 60 days:

| Stage | Normal days |
| --- | --- |
| Supplier makes the order | 20 |
| Waiting for the sailing and loading | 5 |
| Sea voyage to Rotterdam | 30 |
| Port, customs clearance, truck to factory | 5 |
| **Lead time** | **60** |

The box is due at the canal on Day 2. From there it is normally 9 days to Rotterdam.

| Step | Normal plan | With blockage | Why |
| --- | --- | --- | --- |
| Reach canal | Day 2 | Day 2 | The voyage up to here was unaffected |
| Get through canal | Day 2 | Day 9 | Canal reopens Day 6, then the ship waits its turn |
| Reach Rotterdam | Day 11 | Day 18 | The 9 days of sailing still have to happen |
| Start unloading | Day 11 | Day 21 | Many delayed ships arrived together: 3 days of waiting |
| Parts at factory | Day 16 (8 April) | Day 26 (18 April) | 5 days for port, customs and truck |

(The small canal and unloading times are folded into the other figures.)

The extra waiting is $7 + 3 = 10$ days, so this order's lead time becomes $60 + 10 = 70$ days. The canal was closed for 6 days, yet the parts are 10 days late, and they arrive **20 days after the canal reopened**.

#### Representation: how the disruption travels

```mermaid
flowchart LR
    A["Canal blocked<br/>Days 0 to 6"] --> B["Ships queue<br/>at the canal"]
    A --> C["Rotterdam sees a gap<br/>Days 9 to 15"]
    B --> D["Queue released<br/>from Day 6"]
    D --> E["Bunched arrivals<br/>from Day 15"]
    E --> F["Second queue<br/>at the port"]
    F --> G["Boxes reach<br/>factories late"]
```

Look at the gap. Ships that had already passed the canal before Day 0 keep arriving in Rotterdam until Day 9, so at first the port notices nothing. The first released ships leave the canal on Day 6 and arrive on Day 15.

#### Worked Example 2: why bunched arrivals make a second queue

A **berth** is a parking place for a ship at the quayside. Take an invented port terminal (the part of a port where one operator unloads ships) that serves only this route. Normally 2 ships arrive per day, and it can unload at most 3 per day. That unused 1 ship per day is its **spare capacity**.

The 6-day gap holds back $6 \times 2 = 12$ ships. Suppose they arrive over 4 days, on top of the 8 normally due, making 5 per day.

| Period | Arriving per day | Unloaded per day | Ships left waiting |
| --- | --- | --- | --- |
| Days 9 to 15 (gap) | 0 | 0 | 0, cranes idle |
| Days 15 to 19 (wave) | 5 | 3 | grows 2, 4, 6, 8 |
| Days 19 to 27 (catch-up) | 2 | 3 | shrinks 7, 6, … 0 |

The idle crane time during the gap cannot be saved up and used later. The 12 held-back ships can only be absorbed through spare capacity:

$$
\text{catch-up time} = \frac{\text{delayed ships}}{\text{capacity per day} - \text{normal arrivals per day}} = \frac{12}{3 - 2} = 12 \text{ days}
$$

The clock starts when the wave arrives (Day 15) and stops on Day 27. A 6-day blockage leaves this port busy above normal for 12 days, ending three weeks after the canal reopened. This formula assumes ships arrive at least as fast as the port can unload them until the queue is gone or the wave ends, so that no spare time is wasted while catching up.

#### Faded Example: your turn at the canal

> [!question] Complete steps 2 and 3  
> An invented canal normally handles 50 ships a day. It is blocked from Day 0 to Day 4. After reopening it can handle 70 a day, while new ships keep arriving at 50 a day.
>
> 1. Ships waiting at reopening: $4 \times 50 = 200$.
> 2. Spare capacity per day: ?
> 3. Day on which the queue is gone: ?

> [!check]- Answer & Why  
> 2. Spare capacity is $70 - 50 = 20$ ships per day. Only this part of the 70 shrinks the old queue, because the other 50 are used up by new arrivals.  
> 3. Catch-up time is $200 / 20 = 10$ days after reopening, so the queue is gone on **Day 14**.
>
> A common slip is $200 / 70 \approx 3$ days, which pretends that new ships stop arriving.

#### The abstract rule

For a place downstream of a full blockage, with an onward travel time of $T$:

$$
\text{gap begins} = \text{block day} + T \qquad \text{late arrivals begin} = \text{reopening day} + T
$$

For Rotterdam that is $0 + 9 = 9$ and $6 + 9 = 15$.

A **delayed, propagating disruption** is one whose effects show up later than the cause, and in places away from it, as the gap and the backlog are passed along the chain. **A disruption is over at a given place only when the backlog there is cleared, not when the original cause is removed.**

### First-Principles Mechanism & Misconceptions

#### Why it behaves this way

1. **Goods take time to move.** Cargo already past the chokepoint keeps arriving, so distant places feel nothing at first.
2. **Held cargo still exists.** It waits, then moves on, and still has the rest of its journey to do.
3. **Capacity is limited.** A released queue presses on the next narrow point: berths, cranes, customs processing, trucks.
4. **Unused capacity is lost.** An idle crane on Tuesday cannot unload two boxes at once on Friday.

#### Where the rule has limits

- With **no spare capacity** (capacity equals normal arrivals), the queue does not shrink until capacity is added or arrivals fall.
- With **large spare capacity**, or arrivals that stay spread out, the second queue is small or never forms.
- A late box does **not** always stop production. If the factory already holds enough of the part to last until the box lands, its line keeps running.

#### Misconception 1: "It ends when the ship is refloated"

> [!question] Predict  
> On 29 March the *Ever Given* floats free. A Rotterdam warehouse manager says, "Good, crisis over. No need for extra staff in April." What happens at her dock?

> [!check]- Answer & Why  
> **Refute:** her busiest days are likely still ahead. On 29 March the delayed ships are only starting to move, and they have days of sailing left.
>
> **Repair:** replace "Is the canal open?" with "Has the backlog reached me, and has it cleared?" She should expect a quiet spell and then a surge, and plan staff for the surge.

#### Misconception 2: "Only cargo aboard the stuck ship is affected"

> [!question] Predict  
> Your boxes are not on the *Ever Given*. Name two different ways the blockage could still delay them.

> [!check]- Answer & Why  
> **Refute:** the *Ever Given* was one ship, and hundreds of others were held up behind the blockage.
>
> **Repair:** any of these counts.
>
> - Your ship is waiting in one of the canal queues.
> - Your ship never used the canal but reaches a port crowded by the bunched arrivals.
> - You are an exporter in Asia waiting for empty containers that are stuck or late on their way back.
> - You are a factory waiting on a supplier whose own inputs are late.
>
> The stuck ship's cargo was an extreme case: the ship was held in Egypt until July over a compensation dispute and reached Rotterdam in late July.

### Contrasting Cases

|  | Suez, 2021 | Panama Canal, 2023 | Renesas chip plant, 2021 | Non-example |
| --- | --- | --- | --- | --- |
| What happened | Ship blocks the channel | Drought lowers the water that feeds the locks | Fire at a Japanese plant making car chips | One ship's engine fails in open ocean |
| Type of stop | Total and sudden | Partial and slow to build | One facility, sudden | One vessel only |
| Shared narrow point? | Yes | Yes | Yes, for the chips made there | No |
| Cause removed vs. flow restored | 6 days, then queues | Daily crossings limited for months | Line restarted in about a month; full output took about three | Others sail past; only that cargo is late |

**Panama** shows that a chokepoint need not be shut. Cutting daily crossings from the mid-30s to the low 20s leaves less capacity than demand, so waiting builds.

**Renesas** shows that a chokepoint need not be water. Carmakers relied on *microcontrollers* (small computer chips that control car functions) from that plant, and matching supply could not be set up quickly elsewhere. Putting out the fire did not restore the flow of chips.

**The open-ocean breakdown** is delay without a chokepoint. Here "only the cargo aboard is affected" is roughly right, because the ship is not occupying anything that others must share.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain why a port can stay congested for longer than the canal was closed.

> [!check]- Answer & Why  
> Delayed ships arrive bunched together with the normally scheduled ones, faster than the port can unload. Only spare capacity (capacity minus normal arrivals) works off the backlog, and idle time during the earlier gap cannot be recovered. If spare capacity is small, catching up takes much longer than the closure.

> [!question] 2. Discrimination  
> Which is a chokepoint disruption?  
> (a) One of twenty similar truck depots in a region floods, and the others can absorb its work the same day.  
> (b) The only road bridge to a busy port closes.  
> (c) One parcel van breaks down on a wide highway.

> [!check]- Answer & Why  
> **(b).** A large flow depends on that one passage, and there is no quick substitute. In (a) a substitute is ready at once. In (c) one vehicle's load is late and other traffic keeps moving. The test is not how dramatic the event looks but whether others depend on the thing that stopped.

> [!question] 3. Novel transfer  
> A rail tunnel closes from Day 0 to Day 5. Normally 12 freight trains a day use it, and after reopening it can pass 16 a day while new trains keep arriving at 12 a day. A depot lies 3 days beyond the tunnel.
>
> When does the depot first miss trains? When do late trains start arriving? When does the last of the surge reach it?

> [!check]- Answer & Why
>
> - **Gap begins:** $0 + 3 =$ **Day 3**. Trains already through the tunnel keep arriving until then.
> - **Late arrivals begin:** $5 + 3 =$ **Day 8**.
> - **Tunnel backlog:** $5 \times 12 = 60$ trains, with spare capacity $16 - 12 = 4$ a day, takes $60 / 4 = 15$ days, so it clears on Day 20.
> - **Last of the surge at depot:** $20 + 3 =$ **Day 23**.
>
> A 5-day closure affects the depot from Day 3 to Day 23. This assumes the depot itself adds no further queue. If it cannot unload 16 trains a day, the effect may last longer.

> [!question] 4. Spiral link: Boxes and Movers  
> Your freight forwarder says, "Your 2 FEU are not on the blocked ship, so you're fine." What is 2 FEU in TEU, which document tells you the vessel your boxes are on, and what would you ask next?

> [!check]- Answer & Why
>
> - 2 FEU (forty-foot equivalent units) $= 4$ TEU (twenty-foot equivalent units).
> - The **bill of lading** names the vessel and the loading and discharge ports.
> - Ask where that vessel is now relative to the canal, and what its revised arrival date and the port's congestion look like. The forwarder arranges your shipment, while the carrier operates the ship, so the forwarder may need to get the position and new arrival estimate from the carrier.
>
> "Not on the blocked ship" rules out only one of the ways to be delayed.

### Retention Anchors

**Primitives**

- **Lead time:** order placed to goods ready to use.
- **Chokepoint:** a shared narrow point with no quick substitute.
- **Delayed, propagating disruption:** effects arrive later and elsewhere.
- **Spare capacity:** capacity minus normal arrivals. It is what clears a backlog.

**Causal edges**

- Blockage → queue at the chokepoint and, after the onward travel time, a gap downstream.
- Reopening → bunched arrivals → second queue if arrivals exceed capacity.
- Extra waits along the path → longer lead time → a stopped line if parts on hand run out first.

**Refuted**

- "Refloated means finished." The backlog still has to travel and clear.
- "Only the stuck cargo suffers." Queued ships, crowded ports and waiting factories suffer too.
