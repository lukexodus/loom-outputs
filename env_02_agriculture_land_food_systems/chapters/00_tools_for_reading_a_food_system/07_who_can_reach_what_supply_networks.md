## Who can reach what: supply networks

**Quick refresher:** a **stock** is the amount held right now (tonnes of rice in a store). A **flow** is the amount moving per unit of time (tonnes per day). For any store, change = in − out.

### Advance Organizer

You have been treating a field or a store as a bank account. A food system is many such accounts, connected by roads, bridges, sea lanes and ferries. Deposits reach an account only if something connects it to a supplier.

This unit answers one question: **when something breaks, who stops receiving food?** You will need it whenever a crisis report says "there is enough food in the country."

> [!question] Entry Prediction  
> A valley has enough stored food to feed everyone for 30 days. Most of it sits in the warehouse at Riverton. The village of Hillside keeps a small store and is joined to the rest of the valley by one bridge. The bridge collapses, and repairs take 10 days.
>
> Does anyone run out of food? Commit to an answer and a reason.

> [!check]- Answer & Why  
> Hillside can run out, even though the valley holds 30 days of food. The warehouse food is on the other side of the broken bridge. What matters for Hillside is its own store plus whatever can still get to it.

### Intuition to Formalism (Concreteness Fading)

#### The concrete valley

Farms and a port send rice to Riverton. Riverton supplies three other places. Each place eats from its own store, and trucks top that store up.

| Place | Stored now | Eats per day |
| --- | --- | --- |
| Riverton | 870 t | 18 t |
| Hillside | 12 t | 3 t |
| Lakeside | 12 t | 6 t |
| Cove | 6 t | 3 t |
| **Valley total** | **900 t** | **30 t** |

The total gives $900 \text{ t} \div 30 \text{ t/day} = 30 \text{ days}$.

#### The same valley as a sketch

The numbers on the roads show the most each road can carry per day.

```mermaid
flowchart LR
    F["Farms"] ---|"farm road"| R["Riverton<br/>store 870 t, eats 18 t/day"]
    P["Port"] ---|"port road"| R
    R ---|"bridge: 10 t/day"| H["Hillside<br/>store 12 t, eats 3 t/day"]
    R ---|"lake road: 10 t/day"| L["Lakeside<br/>store 12 t, eats 6 t/day"]
    R ---|"coast road: 7 t/day"| C["Cove<br/>store 6 t, eats 3 t/day"]
    C ---|"shore road: 10 t/day"| L
```

Food can travel either way along any road.

#### Naming the parts

- **Nodes and links.** A **node** is a place in the sketch where food starts, waits or gets eaten (farm, port, store, town). A **link** is a connection that lets food move between two nodes (road, bridge, ferry). The whole set is a **network**.
- **Chokepoint.** A node or link whose failure leaves at least one place with no way to get food from any supplier. The bridge is a chokepoint for Hillside.
- **Redundant route.** A second way through that still works when the first one fails. Lakeside has one: Riverton → Cove → Lakeside.

Here a **route** is a chain of links, and a **source** is any node with food to send out (the farms, the port, Riverton's warehouse).

#### The rule, stripped of the story

To predict who is cut off:

1. **Cross out** what failed. A failed node takes all its links with it.
2. **Trace** outward from every surviving source along surviving links.
3. **Mark** every place you cannot reach. Those places are cut off.
4. **Check capacity** for places you can reach. A route that is too small is a bottleneck.
5. **Count the days** for any place that is short: store ÷ daily shortfall.

#### Worked example: the bridge fails

| Step | What you do | Why |
| --- | --- | --- |
| 1 | Cross out the bridge | Nothing can move along it |
| 2 | Trace from farms, port and Riverton: you reach Lakeside and Cove | Food moves only along connected links |
| 3 | Hillside is not reached | The bridge was its only link |
| 4 | No capacity check for Hillside | It has no route to check |
| 5 | $12 \text{ t} \div 3 \text{ t/day} = 4 \text{ days}$ | With nothing coming in, the store only drains |

The tonnes cancel and leave days, so the units check out. Repairs take 10 days, so Hillside has **6 days with no rice**, a gap of $6 \times 3 = 18$ t. Riverton still holds hundreds of tonnes. This assumes Hillside does not ration and no other way across is found.

#### Your turn: the lake road fails

> [!question] Finish steps 3 to 5  
> The bridge is fine, but the Riverton–Lakeside road washes out.
>
> - Step 1: Cross out the lake road.
> - Step 2: Trace: Riverton → Cove → Lakeside still connects.
> - Step 3: Who is cut off?
> - Step 4: Can the surviving route carry enough?
> - Step 5: If not, and Cove is served in full first, how long does Lakeside last?

> [!check]- Answer & Why  
> **Step 3:** Nobody. Lakeside has a redundant route through Cove.
>
> **Step 4:** No. The coast road must now carry Cove's 3 t plus Lakeside's 6 t, which is 9 t/day. It carries only 7, so it is a bottleneck and the shortfall is 2 t/day.
>
> **Step 5:** $12 \text{ t} \div 2 \text{ t/day} = 6 \text{ days}$.
>
> A place can be **connected and still run short**. Tracing tells you whether a route exists. The capacity check tells you whether it is big enough.

### First-Principles Mechanism & Misconceptions

#### Why a total misleads

Food is physical. A sack of rice in Riverton feeds someone in Hillside only after it has been carried there. Adding all the stores into one total throws away **where** each tonne is, and that is the information you need after a failure.

Each town is its own bank account. A broken link sets its "in" flow to zero (or shrinks it), while "out" continues because people still eat.

#### Predict → Refute → Repair

> [!question] Predict  
> Riverton floods: its warehouse is lost and no truck can pass through. The farms and port are untouched and full of rice. The Cove–Lakeside road is open. Who is cut off?

> [!check]- Answer & Why  
> Hillside, Lakeside and Cove are all cut off. Crossing out Riverton removes every link attached to it. Having two sources did not help, because both reach the towns through the same node. Lakeside and Cove can still trade with each other, but neither has spare food. Lakeside lasts $12 \div 6 = 2$ days, Cove $6 \div 3 = 2$ days, and Hillside $12 \div 3 = 4$ days.

**The tempting belief:** "If enough exists somewhere in the network, it reaches everyone."

**Why it fails:** "Somewhere" is not a route. Riverton's flood leaves plenty of rice at the farms and port with no way to the towns.

**The repair:** Enough food reaches a place only if there is enough in a source, a working route from that source, **and** enough room on that route, soon enough to arrive before the local store empties.

#### Where the rule has limits

- **A connected network cannot create food.** If all the stores together are too small, open roads will not fix that.
- **People can improvise.** Boats or people carrying sacks across a river add a new link. Redraw the sketch, including how much it can carry.
- **Failures can arrive together.** One storm can close two roads, leaving a "backup" useless.
- **"Chokepoint" is often used loosely.** News reports may apply it to any busy narrow passage, such as the Suez Canal. Ships blocked there can go around Africa, at the cost of a long delay. Under this unit's strict definition, ask whether any route remains.

### Contrasting Cases

| Case | Sketch | Is anyone cut off by one failure? | Lesson |
| --- | --- | --- | --- |
| A. One bridge | Store — bridge — town | Yes, if the bridge fails | A single route means a chokepoint |
| B. Two separate roads, each big enough | Store = town, by north and south | No, and no shortage | Full redundancy |
| C. Two roads that share one bridge | Roads split only after the bridge | Yes, if the bridge fails | Count independent routes, not road names |
| D. A small backup | Highway plus a narrow track | No, but shortage if the highway fails | Partial redundancy |
| **Non-example:** empty stores everywhere | All roads open, little food in any node | No one is cut off | This is a shortage of stock, not a broken network |

**A real case of partial redundancy:** in 2022, war blocked Ukraine's Black Sea ports while large amounts of grain sat in storage. Rail, road and river routes moved some of it out, but could not match the seaports. A negotiated sea corridor reopened a much larger route that July.

### Exit Check (Unassisted Production)

Answer without scrolling up.

> [!question] 1. Mechanism recall  
> Why can a region hold 30 days of food while one of its towns runs out in 4?

> [!check]- Answer & Why  
> The regional total ignores location. The town receives food only through working links. If those fail, it lives on its own store, which lasts store ÷ daily use.

> [!question] 2. Discrimination  
> Town X has one highway that can carry 50 t/day. Town Y has two separate narrow roads that carry 6 t/day each. Each town eats 10 t/day. Which has a chokepoint? What happens when one road fails?

> [!check]- Answer & Why  
> Town X has the chokepoint: losing its highway leaves no route, however large the highway was. Town Y has no single link that cuts it off. Losing one road leaves 6 t/day against a need of 10, so the surviving road becomes a bottleneck and the store drains by 4 t/day. Size and redundancy are different things.

> [!question] 3. Novel transfer  
> Port — Town M. Farm — Town Q. Roads join M–N, M–Q and N–Q. A ferry joins Town N to Island I. The port and farm are the only sources, and all links are large enough. Which single failures leave a surviving town with no route to either source?

> [!check]- Answer & Why  
> Only two: **the ferry** or **Town N**, and each cuts off Island I. Losing any one road on the M–N–Q triangle leaves a way around. Losing the port or its road still leaves the farm, and the reverse is also true. Losing Town M or Town Q still leaves one source connected to the remaining towns.

> [!question] 4. Spiral link: stocks and flows  
> Island I has 20 t stored and eats 4 t/day. The ferry stops for 8 days. How many days is the island without food, and how large is the gap? When the ferry returns carrying 7 t/day, how fast does the store grow if people still eat 4 t/day?

> [!check]- Answer & Why  
> The store lasts $20 \div 4 = 5$ days, so the island has 3 days without food, a gap of $3 \times 4 = 12$ t. After the ferry returns, change = in − out $= 7 - 4 = 3$ t/day. Restoring the link does not instantly restore the stock, so the island stays exposed to a second stoppage while it refills.

### Retention Anchors

**Primitives**

- **Node:** where food starts, waits or is eaten.
- **Link:** what lets food move between nodes.
- **Chokepoint:** its failure leaves some place with no route.
- **Redundant route:** another way through that survives the failure.

**Causal edges**

- Link fails → inflow stops or shrinks → local store drains → shortage if the store empties before repair.
- Only route fails → place is cut off.
- Backup route too small → bottleneck → connected but short.

**Refuted:** "Enough somewhere means enough everywhere." Check **source, route, capacity and time**.
