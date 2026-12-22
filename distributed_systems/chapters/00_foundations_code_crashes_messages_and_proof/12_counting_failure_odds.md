## Counting Failure Odds

### Advance Organizer

**Goal.** Estimate how often a three-node group has no majority, and spot when that estimate is wrong.

**From "Majorities Must Overlap":** a majority of 3 nodes is any 2, and any two majorities share at least one node, so the group can carry on with 1 node down but not with 2.

**When to use this.** Use it when you know roughly how often each part is down and want to know how often too many are down at once.

**Words used here**

- A node is **up** if it is running and can do its job, and **down** otherwise.
- **No majority** means fewer than 2 of the 3 nodes are up.
- A **rack** is a metal frame holding several servers, which often share a power supply.
- A **power feed** is the electrical line supplying a rack or a room.

> [!question] Entry Prediction  
> Nodes A, B and C are each down 1% of the time, and their failures have nothing to do with each other. About how often is there no majority?
>
> (a) 3% (b) 1% (c) 0.03% (d) 0.0001%
>
> Commit to a letter and a reason before opening.

> [!check]- Answer & Why  
> **(c).** No majority needs **two** nodes down at the same moment, which is much rarer than one.
>
> - (a) adds 1% + 1% + 1%. That is roughly how often *at least one* node is down, and the group survives that.
> - (b) treats the group as no better than a single node.
> - (d) is how often *all three* are down, but losing two is already enough.

### Conceptual Why + Worked Example

#### Step 1: A probability is a long-run fraction

Watch node A for 10,000 hours. Suppose it is down for 100 of them in total.

$$
\frac{100 \text{ hours down}}{10{,}000 \text{ hours watched}} = 0.01 = 1\%
$$

We say the **probability** that A is down is 0.01. It means that over a very long time, A is down in this fraction of all moments. Over a year (8,760 hours), 1% is about 87.6 hours.

The number does **not** say when the outages happen or how long each one lasts.

Since A is always either up or down, it is up the rest of the time: $1 - 0.01 = 0.99$.

#### Step 2: Why independent failures multiply

Picture 1,000,000 moments picked from a very long run.

| Filter | Moments left |
| --- | --- |
| All moments | 1,000,000 |
| Keep those where A is down (1%) | 10,000 |
| Of those, keep where B is down (1%) | 100 |
| Of those, keep where C is down (1%) | 1 |

The second filter used B's ordinary 1% *inside the moments when A was already down*. That is allowed only if A being down tells you nothing about B. This property is called **independence**.

When it holds, "A down and B down" is a fraction of a fraction:

$$
0.01 \times 0.01 = 0.0001
$$

#### Step 3: Worked example with nothing shared

**The procedure**

1. List every up/down combination. Three nodes give $2 \times 2 \times 2 = 8$ rows.
2. Multiply across each row, *because the nodes are independent*.
3. Mark the rows with two or more nodes down, *because those have no majority*.
4. Add the marked rows. *Adding is valid because two different rows can never describe the same moment.*
5. Check that all 8 rows total 1. *If not, a case is missing or counted twice.*

U means up and D means down.

| A | B | C | Multiply | Per 1,000,000 moments | Majority? |
| --- | --- | --- | --- | --- | --- |
| U | U | U | .99 × .99 × .99 | 970,299 | yes |
| U | U | D | .99 × .99 × .01 | 9,801 | yes |
| U | D | U | .99 × .01 × .99 | 9,801 | yes |
| D | U | U | .01 × .99 × .99 | 9,801 | yes |
| U | D | D | .99 × .01 × .01 | 99 | **no** |
| D | U | D | .01 × .99 × .01 | 99 | **no** |
| D | D | U | .01 × .01 × .99 | 99 | **no** |
| D | D | D | .01 × .01 × .01 | 1 | **no** |

The total is 1,000,000, so the check passes. No majority covers $99 + 99 + 99 + 1 = 298$ moments per million, or **0.0298%**.

**The general form.** If each of 3 independent nodes is down with probability $p$:

$$
P(\text{no majority}) = \underbrace{3p^2(1-p)}_{\text{exactly two down}} + \underbrace{p^3}_{\text{all three down}}
$$

Here $P(\ldots)$ means "the probability of".

**Misconception refuted: "three nodes at 1% each means 3% downtime."** At least one node is down in $1{,}000{,}000 - 970{,}299 = 29{,}701$ moments, about 3%. In 29,403 of those, the other two are still up and form a majority. Over a year, 3% would be about 11 days, while 0.0298% is about 157 minutes.

#### Step 4: Now put all three in one rack

Keep each node's own faults at 1%. Add one new fact: the rack loses power 0.1% of the time, and when it does, **all three nodes go down together**.

In the diagram, an arrow means "if the top box goes down, the box below goes down too".

```mermaid
flowchart TD
  subgraph L1["Layout 1: one rack"]
    R["Rack power, down 0.1%"] --> A1["Node A, own faults 1%"]
    R --> B1["Node B, own faults 1%"]
    R --> C1["Node C, own faults 1%"]
  end
  subgraph L2["Layout 2: three racks, separate power"]
    R1["Rack 1, down 0.1%"] --> A2["Node A, own faults 1%"]
    R2["Rack 2, down 0.1%"] --> B2["Node B, own faults 1%"]
    R3["Rack 3, down 0.1%"] --> C2["Node C, own faults 1%"]
  end
```

For Layout 1, divide time into two cases that cannot overlap.

| Case | How often | No majority within this case |
| --- | --- | --- |
| Rack power off | 0.001 | always (1) |
| Rack power on | 0.999 | 0.000298 (from Step 3) |

$$
0.001 \times 1 + 0.999 \times 0.000298 \approx 0.001298 = 0.1298\%
$$

For Layout 2, nothing is shared. A node is up only if its rack **and** its own hardware are up: $0.999 \times 0.99 = 0.98901$. So each node is down $p = 0.01099$ of the time, and the Step 3 formula gives about 0.0360%.

| Layout | Each node down | No majority | Per year |
| --- | --- | --- | --- |
| One rack | 1.099% | 0.1298% | about 11.4 hours |
| Three racks | 1.099% | 0.0360% | about 3.2 hours |

**Misconception refuted: "nodes fail independently wherever you put them."** Each node looks equally reliable in both layouts, yet the one-rack group is stuck about 3.6 times as often.

**How you can tell independence broke.** In Layout 1, look only at the moments when A is down. B is also down in about **10%** of them, not the usual 1.099%. A being down is now a strong hint that the rack is off.

A set of parts that one event can take down together is a **correlated failure domain**. "Correlated" means their down times coincide more often than multiplication predicts. Here the rack is the domain.

#### Run it yourself

Save this as `odds.py` and run `python odds.py`. Each trial picks one random moment and counts the nodes that are up.

```python
import random

RACK_DOWN = 0.001   # fraction of time a rack has no power
OWN_DOWN = 0.01     # fraction of time a node is down by itself

def nodes_up(rng, rack_of):
    rack_ok = {}
    for rack in rack_of.values():
        if rack not in rack_ok:          # one draw per rack, shared by its nodes
            rack_ok[rack] = rng.random() >= RACK_DOWN
    up = 0
    for node, rack in rack_of.items():
        own_ok = rng.random() >= OWN_DOWN
        if own_ok and rack_ok[rack]:
            up += 1
    return up

def no_majority(rack_of, trials=2_000_000, seed=1):
    rng = random.Random(seed)
    bad = 0
    for _ in range(trials):
        if nodes_up(rng, rack_of) < 2:
            bad += 1
    return bad / trials

layouts = {
    "one rack":    {"A": 1, "B": 1, "C": 1},
    "two + one":   {"A": 1, "B": 1, "C": 2},
    "three racks": {"A": 1, "B": 2, "C": 3},
}
for name, rack_of in layouts.items():
    print(name, f"{no_majority(rack_of):.4%}")
```

The results should land near the calculated values, with some random wobble. Before running it, do the next section to predict the "two + one" line.

### Faded Example

> [!question] Fill the blanks  
> A and B share **power feed X**. C is on **power feed Y**. Each feed is down 0.1% of the time, and each node's own faults are 1%. The feeds and the nodes' own faults are independent of one another.
>
> **1.** C is down (own fault or feed Y) with probability $1 - 0.99 \times 0.999 = $ ____
>
> **2.** When feed X is off (0.001 of the time), how often is there no majority? ____
>
> **3.** When feed X is on, finish the rows with no majority:
>
| A | B | C | Probability |
| --- | --- | --- | --- |
| D | D | U | .01 × .01 × .98901 = .000098901 |
| D | U | D | ____ |
| U | D | D | ____ |
| D | D | D | ____ |
>
> **4.** Combine: $0.001 \times$ ____ $+\ 0.999 \times$ ____ $=$ ____
>
> **5.** Did moving C to its own feed help, compared with all three sharing one?

> [!check]- Answer & Why  
> **1.** 0.01099.
>
> **2.** Always (1). A and B are both gone, so at most C is up.
>
> **3.**
>
> - D U D: .01 × .99 × .01099 = .000108801
> - U D D: .99 × .01 × .01099 = .000108801
> - D D D: .01 × .01 × .01099 = .000001099
>
> The four rows total 0.000317602.
>
> **4.** $0.001 \times 1 + 0.999 \times 0.000317602 \approx 0.001317$, or **0.132%**.
>
> **5.** **No.** It is slightly worse than one shared feed (0.1298%). Feed X still takes down a majority by itself. Feed Y adds a separate way to lose C. With one shared feed, C's power outages only happened when the group was already stuck.
>
> The lesson is that spreading out helps only if **no single domain holds a majority**.

### Boundary Conditions & Failure Modes

**Multiplication needs independence.** Shared causes need not be physical racks. Examples include:

- one network switch (the device connecting the machines' cables)
- one cooling system
- the same software bug on every node
- one bad settings change sent to all nodes
- one person running one command on all of them

**A shared cause sets a floor.** With a shared event of probability $r$ that takes down everything:

$$
P(\text{no majority}) = r + (1-r)\,(\text{result without sharing})
$$

The answer can never be lower than $r$. In Layout 1, halving each node's own faults improves the result by only about 17%. Halving the rack's outages improves it by about 39%.

**Up is not the same as able to talk.** If the one switch fails, all three nodes may be running while none can exchange messages. No majority can act, so count the switch as a shared failure.

**A long-run fraction is not a forecast.** "157 minutes per year" is an average. One year might have none, and another a single six-hour outage.

**Inputs are estimates.** Rare shared events are hard to measure, and a domain you did not list is missing from the answer entirely.

**Overlap is a different question.** Placement changes how *often* a majority exists. It does not change the fact that any two majorities of 3 share a node.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Three nodes sit in three racks, but all three racks draw from **one building power feed**, which is down 0.05% of the time. Apart from that feed, each node (including its rack) is down 2% of the time, independently.
>
> (a) How often is there no majority, in percent and in hours per year?
>
> (b) A reviewer says, "They're in separate racks, so you're fine." Answer them, and say what change would remove the shared cause.

> [!check]- Answer & Why  
> **(a)** Without the shared feed:
>
> $$
> 3(0.02)^2(0.98) + (0.02)^3 = 0.001184
> $$
>
> Adding the feed:
>
> $$
> 0.0005 + 0.9995 \times 0.001184 \approx 0.001683
> $$
>
> That is **0.168%**, about **14.7 hours per year**.
>
> **(b)** Separate racks do not separate the power. The building feed alone takes all three down and accounts for about 4.4 of those hours. To remove the shared cause, give each rack its own independent feed. If each new feed is also down 0.05%, each node is down about 2.05%, and no majority falls to about **0.124%**. Moving only one rack to a second feed would not be enough, because the first feed would still hold a majority.

> [!question] Transfer: a shared cause with no shared hardware  
> Three nodes are in different cities. Each restarts for an update every night, taking 10 minutes. All restarts begin at 02:00.
>
> (a) Suppose restarts are the only downtime. Someone takes each node's down fraction and multiplies as if independent. What do they predict?
>
> (b) What is the true figure?
>
> (c) Now restarts run one after another (02:00, 02:10, 02:20), and each node also has independent faults 1% of the time. Estimate how often there is no majority.

> [!check]- Answer & Why  
> **(a)** Each node is down $10/1440 = 1/144$ of the time. The formula $3p^2(1-p) + p^3$ gives about **0.0144%**.
>
> **(b)** All three are down together for 10 of every 1,440 minutes, so **0.694%**, about 48 times the prediction. The **schedule** is the failure domain, even though the cities share no power.
>
> **(c)** Split the day into two cases.
>
> - **During restarts** (30 of 1,440 minutes, or 1/48), one node is already down. There is no majority if either of the other two has a fault: $1 - 0.99^2 = 0.0199$.
> - **The rest of the day** (47/48), the figure is 0.000298.
>
> $$
> \tfrac{1}{48}(0.0199) + \tfrac{47}{48}(0.000298) \approx 0.000706
> $$
>
> That is about **0.071%**. Staggering helps greatly, but each restart still uses up the group's one spare node.

### Retention Anchors

**Decision triggers**

- When you see failure probabilities being multiplied, ask: "What single event could take down two of these?"
- When you see "the nodes are in separate X", ask what they still share: power, network, software, settings, schedule or operator.

**Invariants**

- The probabilities of all the up/down rows add to 1.
- If one event takes down a majority, no-majority is at least as likely as that event.

**Error traps**

| Trap | Correction |
| --- | --- |
| Adding 1% + 1% + 1% | That is roughly "at least one down". Count two or more. |
| Multiplying because the machines are separate boxes | Separate boxes can share a cause. |
| Moving one node out and calling it done | Check that no domain still holds a majority. |
| Reading a fraction as a schedule | It gives a long-run average only. |
