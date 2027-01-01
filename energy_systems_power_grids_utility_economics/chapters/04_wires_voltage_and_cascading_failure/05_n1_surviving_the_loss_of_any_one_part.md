## N−1: Surviving the Loss of Any One Part

### Advance Organizer

**Where this fits:** You know that power takes every parallel path at once, and that each line has a thermal limit. You also know reserves are sized to cover the largest single loss. This unit combines those ideas into one planning question: **if any one thing breaks right now, is the grid still all right?**

**A real case.** On 8 September 2011, one large high-voltage line in Arizona (500,000 volts) disconnected during work at a substation. About 11 minutes later, roughly 2.7 million customers in Arizona, Southern California and Mexico's Baja California had no power. The official US review found that the system was not being operated so that it could safely withstand that single loss.

In post-mortem terms, the line disconnection was the **trigger**. Running the system without enough protection against it was a **contributing condition**. This unit teaches you how to find that condition before the trigger happens.

> [!question] Entry Prediction  
> A town needs 500 MW. Three lines run to it from a distant power plant, with limits of 300, 300 and 200 MW. That is 800 MW of limit in total. If any one line is lost, the other two still have at least 500 MW of combined limit.
>
> **Is the town safe against losing any one line?** Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **Not necessarily, and in the network below the answer is no.** Adding up limits assumes you can choose which line carries the power. You can't. Power splits according to the paths themselves, so one line can go over its limit while another still has room.

---

### Intuition to Formalism

#### Concrete: three lines to a town

Each line has an **opposition**, meaning how strongly it resists the flow. (In alternating-current grids this is mostly a property called *reactance*.) A path with twice the opposition takes half as much power as its neighbor.

```mermaid
flowchart LR
    P["Distant power plant"] --> L1["Line 1<br/>opposition 1<br/>limit 300 MW<br/>carries 200 MW"] --> T["Town<br/>needs 500 MW"]
    P --> L2["Line 2<br/>opposition 1<br/>limit 300 MW<br/>carries 200 MW"] --> T
    P --> L3["Line 3<br/>opposition 2<br/>limit 200 MW<br/>carries 100 MW"] --> T
```

To find each line's share:

1. Give each line an **ease** score of 1 ÷ opposition. Here that is 1, 1 and 0.5.
2. Divide each line's ease by the total ease of the lines **still connected**.
3. Multiply by the town's demand.

With all three connected, total ease is 2.5. The shares are 40%, 40% and 20%, which gives 200, 200 and 100 MW. Every line is within its limit.

#### Worked Example: remove one, check the rest, put it back

A specific possible loss that you test for is called a **contingency**. "Line 1 disconnects" is one contingency. This network has three line contingencies.

| Contingency | Line 1 (limit 300) | Line 2 (limit 300) | Line 3 (limit 200) | Result |
| --- | --- | --- | --- | --- |
| None (all connected) | 200 | 200 | 100 | Within limits |
| Lose Line 1 | out | **333** | 167 | **Fail** |
| Lose Line 2 | **333** | out | 167 | **Fail** |
| Lose Line 3 | 250 | 250 | out | Pass |

**Why Line 2 reaches 333 MW:** after Line 1 is lost, total ease is 1 + 0.5 = 1.5. Line 2's share is 1 ÷ 1.5, or two thirds, and two thirds of 500 is 333.

**Why that matters:** a line above its thermal limit heats and sags. It can touch something below it, or protective equipment can disconnect it. So the plan cannot rely on it.

**Why Line 3 doesn't help enough:** it has 33 MW of room left, but its higher opposition means it won't take more than its share.

**Verdict:** two of the three contingencies fail, so the network fails. One failure would have been enough.

#### How much demand can this network safely serve?

- **With all lines connected:** Line 1 carries 40% of demand, so it reaches 300 MW at a demand of **750 MW**.
- **Allowing for any one loss:** after losing Line 1, Line 2 carries two thirds of demand, so it reaches 300 MW at a demand of **450 MW**.

The 300 MW difference is room you deliberately do not use. It is the **security margin**: headroom held back in normal operation so the system stays within limits after a contingency.

At 500 MW, the town is 50 MW past the secure level. One repair is to run a generator in the town producing at least 50 MW, so the lines only need to deliver 450 MW. This is a local generation requirement.

---

#### Faded Example

A town needs 600 MW. A local plant supplies 150 MW. Two identical-opposition lines bring in the rest from a distant system, which holds enough reserve to replace the local plant.

- Line X limit: 400 MW
- Line Y limit: 350 MW

**Step 1 (done for you):** imports are 600 − 150 = 450 MW. With equal opposition, each line carries 225 MW. All within limits.

> [!question] Step 2: Your turn  
> List the contingencies. Then find the flows after each one and mark pass or fail.

> [!check]- Answer & Why
>
| Contingency | X (limit 400) | Y (limit 350) | Result |
| --- | --- | --- | --- |
| Lose Line X | out | 450 | Fail |
| Lose Line Y | 450 | out | Fail |
| Lose local plant | 300 | 300 | Pass |
>
> The local plant belongs on the list because a generator is also something you can lose. When it goes, imports rise to 600 MW, shared by two lines.

> [!question] Step 3: Your turn  
> What is the smallest local plant output that makes all three contingencies pass?

> [!check]- Answer & Why  
> **250 MW.** Losing Line X leaves only Y, so imports must be 350 MW or less: 600 − 350 = 250. Then check the other losses again. Losing Y puts 350 MW on X (limit 400). Losing the local plant puts 300 MW on each line. All pass.
>
> Re-checking matters because a repair for one contingency can create a problem in another. The reserve needed to replace the local plant also grows, from 150 MW to 250 MW.

---

#### Abstract: the invariant rule

Let N be the number of **elements** on your list: lines, transformers, generators and other pieces that can be lost.

> **N−1 criterion:** after the loss of any single element, with the other N−1 in service, the system must still meet demand and stay within its limits.

"Limits" means more than line heating. Voltage must stay in its operating band, and frequency must stay high enough to avoid load shedding. In this unit, cutting off customers to get back within limits counts as failing.

For the line flows alone, the test reads:

$$
\text{for every lost element, and every surviving line:}\quad \text{flow after the loss} \le \text{limit}
$$

```mermaid
flowchart TD
    A["Start with the current system and demand"] --> B["Remove one element"]
    B --> C["Recalculate the flows"]
    C --> D{"Everything within limits<br/>and demand served?"}
    D -->|No| E["Record a violation"]
    D -->|Yes| F["Record a pass"]
    E --> G["Restore that element"]
    F --> G
    G --> H{"Any element not yet tested?"}
    H -->|Yes| B
    H -->|No| I["Secure only if no violations"]
```

The same procedure as a loop, for the three-line network:

```python
names = ["Line 1", "Line 2", "Line 3"]
ease = [1.0, 1.0, 0.5]
limit = [300, 300, 200]
demand = 500

for lost in range(3):
    total = 0
    for i in range(3):
        if i != lost:
            total = total + ease[i]
    for i in range(3):
        if i != lost:
            flow = demand * ease[i] / total
            if flow > limit[i]:
                print("Lose", names[lost], "->", names[i], "at", round(flow), "MW")
```

Printed result:

```plaintext
Lose Line 1 -> Line 2 at 333 MW
Lose Line 2 -> Line 1 at 333 MW
```

---

### First-Principles Mechanism & Misconceptions

#### Why test in advance?

A disconnected line's power moves to the remaining paths almost at once. Nobody gets to approve the new split first. The room to absorb it therefore has to exist **before** the loss.

After a real loss, the grid may be within limits but no longer able to survive a second one. Operators then need to get back to a secure state by using reserves, changing generator output and so on. The time allowed depends on the operator's rules.

**Boundary conditions**

- The result holds only for the demand and equipment tested. If demand rises or a line is out for maintenance, run it again.
- Real operators often allow a higher, short-term **emergency limit** after a loss. This unit uses one limit per line.
- Our arithmetic checks only line heating. A real study also checks voltage and frequency.
- N−1 is mainly applied to the high-voltage network and large supplies. Many neighborhood distribution lines have no backup by design.

#### Misconception 1: "If the grid meets N−1, a blackout cannot happen."

> [!question] Predict  
> A network passes every single-element test. Two of its lines hang on the same row of towers, and a storm knocks a tower down. Does the passing result protect it?

> [!check]- Answer & Why  
> **Refute:** no. Two lines are lost together, and the test only removed one at a time.
>
> **Repair:** N−1 is a promise about **the listed single losses, under the tested conditions**. It doesn't cover:
>
> - two independent losses before the system is secure again
> - one event that removes several elements (a shared tower or substation)
> - protective equipment that acts wrongly
> - a study run with wrong demand, limits or equipment status
>
> Planners can, and often do, add likely shared-cause losses to the contingency list. Recall networks of independent parts: a backup protects you only if it doesn't fail along with the thing it backs up.

#### Misconception 2: "Unused capacity on a line is wasted money."

> [!question] Predict  
> In normal operation, Line 2 carries 200 MW of its 300 MW limit. A critic says one third of it is wasted, and demand should grow until the lines are full. What happens at 750 MW?

> [!check]- Answer & Why  
> **Refute:** with all lines connected, 750 MW is within limits (300, 300, 150). But lose Line 1 and Line 2 would carry 500 MW against a limit of 300.
>
> **Repair:** the "idle" 100 MW is buying the ability to survive a loss. Like a spare tire, its value doesn't depend on using it every day. Unlike a spare tire, the line is also working all the time, and sharing current among more lines reduces line losses.
>
> This does **not** show that every unused megawatt is justified. A claimed need for more capacity should point to a specific contingency, demand level or other requirement.

---

### Contrasting Cases

| Case | Setup | Test | Verdict | What to notice |
| --- | --- | --- | --- | --- |
| **A. Two strong lines** | Two 600 MW lines, demand 500 MW | Lose either: 500 on a 600 line | Passes | Each line can do the whole job alone |
| **B. One giant line** | One 2,000 MW line, demand 500 MW | Lose it: nothing reaches the town | Fails | 75% unused, yet no backup |
| **C. Generator loss** | Units of 400, 300 and 300 MW, demand 650 MW, no other supply | Lose the 400: only 600 MW left | Fails | Supply needs the same test as wires |
| **Non-example: adding totals** | "We have 1,000 MW of generators and 650 MW of demand, so we're secure" | Nothing was removed | Not an N−1 test | Case C has exactly these totals and fails |

The common thread is that **spare capacity helps only if it is still usable after the loss**, in the right place and in time.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why "the surviving lines have enough total capacity" does not prove a network is secure.

> [!check]- Answer & Why  
> Power divides among connected paths according to their opposition, not their spare room. One line can exceed its limit while another has capacity left. You have to calculate the new flow on each surviving line.

> [!question] 2. Discrimination  
> Which substation meets N−1? Transformers within each substation share power equally.
>
> - **A:** three 100 MW transformers serving 220 MW
> - **B:** two 150 MW transformers serving 140 MW

> [!check]- Answer & Why  
> **B passes, A fails.** Lose one in A and the other two carry 110 MW each, above 100. Lose one in B and the other carries 140 MW, below 150. A has more equipment and more spare capacity before any loss (80 MW against 160 MW in B is the comparison to check: A has 300 − 220 = 80, B has 300 − 140 = 160). Equipment count alone tells you nothing; loading after the loss decides.

> [!question] 3. Novel transfer: a rate case  
> In the three-line town, expected demand is 480 MW. The regulated utility files a rate case asking to build **Line 4**, identical to Line 3 (opposition 2, limit 200 MW), and to recover its cost from customers.
>
> (a) Does the network need something? (b) Does Line 4 fix it? (c) The utility earns a return on approved equipment it builds. What should the commission ask?

> [!check]- Answer & Why  
> **(a) Yes.** The secure level is 450 MW. At 480 MW, losing Line 1 puts 320 MW on Line 2.
>
> **(b) Yes.** Ease scores are 1, 1, 0.5 and 0.5. Lose Line 1: total ease is 2, so Line 2 carries 240 MW and Lines 3 and 4 carry 120 MW each. Losing Line 2 mirrors this. Losing Line 3 or 4 leaves flows of 192, 192 and 96 MW. All pass.
>
> **(c) Ask for the contingency table and the alternatives.** At least 30 MW of local generation would also bring imports down to 450 MW. The commission should compare the full costs and reliability of both. Because the utility's earnings are tied to what it builds, a real reliability need does not show that its proposed fix is the best value.

> [!question] 4. Spiral link: reserves  
> A grid's largest generator is 600 MW. It holds 400 MW of spinning reserve and 300 MW of non-spinning reserve. Since 700 is more than 600, is it secure against losing that generator?

> [!check]- Answer & Why  
> **You can't tell from the totals.** The reserve must be enough, **fast enough** and **deliverable**. Frequency response has to stop the fall before load shedding, slower reserves have to arrive in time, and the lines carrying the replacement power must stay within limits. Reserves must then be restored before the grid is prepared for another large loss.

---

### Retention Anchors

**Lean primitives**

- **Contingency:** a specific possible loss that you test for.
- **N−1 criterion:** lose any one element, and demand is still served within limits.
- **Security margin:** headroom held back so the system can pass that test.

**Causal edges**

- One element lost → power takes the remaining paths → some flows rise → check every limit.
- Higher demand → less room after a loss → eventually a contingency fails.
- A failed test → add capacity, change where power is generated or reduce the loading → test again.

**Refuted misconceptions**

- "N−1 means no blackouts." It covers the listed single losses under the tested conditions.
- "Unused line capacity is waste." It may be what lets the system survive a loss; run the test to find out.
- "Enough total capacity is enough." Where the power actually flows decides.

**The habit to keep:** remove one, recalculate, check everything, restore, repeat.
