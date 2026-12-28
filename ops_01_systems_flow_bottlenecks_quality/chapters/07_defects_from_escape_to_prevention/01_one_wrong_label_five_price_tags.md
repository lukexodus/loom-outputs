## One Wrong Label, Five Price Tags

### Advance Organizer

So far you have studied how work **flows**: where it queues, which step limits it, and how delays upset your corrections. This chapter adds a new problem: some of the flowing items are **wrong**.

A **defect** is anything about an item that fails to meet what it was supposed to be, such as a wrong part, a wrong number or a wrong label. This unit answers one question: **why can the same mistake be trivial in one place and very expensive in another?**

Three ideas you already have will carry you:

- **Protecting the bottleneck:** a quality check placed before the constraint stops the constraint from spending time on items that are already bad.
- **The slow shower:** when the result of an action reaches you late, you keep acting on old information.
- **Small batches and pull:** limiting how much waits between steps means less work is in transit at any moment.

### The Scene

A kitchen packs meal boxes at **120 boxes per hour**, which is 2 per minute. Today's run is 600 boxes of chicken in peanut sauce.

Someone loads the label roll for a different dish. Every box now gets a label that **does not mention peanut**. Peanut is an **allergen**, a food that can cause a dangerous reaction in some people.

Each box then travels: **packing bench → end-of-line check → dispatch dock** (where boxes are loaded onto vans) **→ doorstep → dinner table**.

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Five connected scenes from packing bench to dinner table. A single mislabelled meal box at the bench grows into stacks, crates and many deliveries, with more people involved at each stop.](Attachments/ch07_it01_v1.jpg)
*One labelling mistake, five places to catch it: the further it gets, the more there is to undo.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

The picture shows the direction of growth, not exact counts. The numbers come next.

> [!question] Entry Prediction  
> Suppose the bench learns of the wrong roll after **4 minutes** in one version of the day and after **4 hours** in another. The delay is 60 times longer. Is the bill about **the same**, about **60 times** bigger, or **much more than 60 times** bigger? Commit to one, and say why.

> [!check]- Answer & Why  
> **Much more than 60 times.** Two things grow together. The kitchen makes 60 times as many bad boxes, and many of those boxes have moved to places where each one costs more to deal with. With the prices below, the gap is several hundred times. If you chose "60 times", you counted the boxes correctly but priced them all as if they had never left the kitchen.

---

### Intuition to Formalism

#### Step 1: Five price tags

A **catch point** is any place where the defect could be noticed. When a defect leaves a step without being noticed, that is a **defect escape**. A box can escape the bench, then escape the end-of-line check, then escape the dock.

These prices are **made up for practice**. Each is the cost of dealing with **one** bad box, depending on where that box is when the problem becomes known.

| Where the box is | What fixing it involves | Price per box |
| --- | --- | --- |
| Bench | Peel and relabel | $0.50 |
| End-of-line check | Open the sleeve, relabel, reseal | $2 |
| Dispatch dock | Find the crate, unpack, relabel, repack | $8 |
| Doorstep | Drive out, collect, replace, refund | $30 |
| Dinner table (eaten) | Medical care and follow-up | $1,000 or far more |

The last row is only a placeholder. An allergic reaction can be life-threatening, and money does not undo that harm.

This rise is **cost escalation with distance from source**: a defect tends to cost more the further it travels from where it was made. "Distance" here means steps and handoffs passed, not metres.

#### Step 2: The clock that keeps the bench making bad boxes

**Detection delay** is the time from making the first bad item until **the source finds out**. The source is the step creating the defect, here the bench.

```mermaid
flowchart LR
    A["Bench<br/>wrong roll loaded"] --> B["End-of-line check"]
    B --> C["Dispatch dock"]
    C --> D["Doorstep"]
    D --> E["Dinner table"]
    B -. "news after 5 min" .-> A
    C -. "news after 1 h" .-> A
    D -. "news after 4 h" .-> A
    E -. "news after 9 h" .-> A
```

Solid arrows carry boxes forward. Dotted arrows carry **news** backward. Until news arrives, the bench has no reason to change anything.

#### Step 3: Worked examples

Assume every bad box is found once the problem is known, and the news reaches the bench at once.

**Caught at the bench (seconds).** The labeller sees the first label is wrong.

- Bad boxes made: 1. There was no time to make more.
- Cost: $1 \times$ $0.50 = **$0.50**.

**Caught at the end-of-line check (5 minutes).**

- Bad boxes made: 2 per minute × 5 minutes = 10. The bench kept labelling while the first box travelled to the check.
- All 10 are still nearby, so the cost is $10 \times$ $2 = **$20**.

**Caught at the dispatch dock (1 hour).**

- Bad boxes made: 120 per hour × 1 hour = 120.
- Where are they? The newest 10 (the last 5 minutes) are still at the end of the line. The other 110 are in crates at the dock.
- Cost: $(10 \times 2) + (110 \times 8) = 900$, so **$900**. We price each box where it **is**, because that decides the work needed to fix it.

> [!question] Faded Example: caught at the doorstep (4 hours)  
> A customer reads the ingredients, spots peanut sauce and phones. At that moment **120** boxes have been delivered, **10** are at the end of the line, and the rest are at the dock.
>
> 1. How many bad boxes exist?
> 2. How many are at the dock?
> 3. What is the total cost?

> [!check]- Answer & Why
>
> 1. $120 \times 4 = 480$ boxes. The bench ran for 4 hours without knowing.
> 2. $480 - 120 - 10 = 350$ boxes.
> 3. $(10 \times 2) + (350 \times 8) + (120 \times 30) = 20 + 2800 + 3600 = 6420$, so **$6,420**.
>
> The 120 delivered boxes are only a quarter of the total but more than half of the bill, because they travelled furthest.

> [!question] One step further: the dinner table (9 hours)  
> The run of 600 boxes ended after 5 hours. At hour 9, all are delivered and one has been eaten by someone with a peanut allergy. The rest can still be collected safely. How many bad boxes are there, and what is the least this costs?

> [!check]- Answer & Why  
> There are **600** bad boxes, not $120 \times 9 = 1080$. The count stops growing when the run ends.
>
> Cost: $(599 \times 30) + 1000 = 18{,}970$, so **at least $18,970**, plus harm to a person that this figure does not capture.

#### Step 4: The invariant rule

If the cause **stays active** and items are made at a steady rate:

$$
\text{bad items} = f \times \min(r \times D,\; N)
$$

- $r$ is the production rate (items per hour).
- $D$ is the detection delay (hours).
- $N$ is the number of items in the affected run. "min" means take the smaller value, so the count cannot exceed the run.
- $f$ is the fraction that come out bad. For the wrong roll, $f = 1$ (every box).

Then, for the total:

$$
\text{total cost} = \text{sum over all places of (bad items there} \times \text{price per item there)}
$$

In words: **delay controls how many; distance controls how much each.**

---

### First-Principles Mechanism & Misconceptions

#### Why each item gets more expensive

- **More has been built on top.** A sealed, sleeved, crated box must be taken apart before the label can be changed.
- **Items scatter.** Ten boxes on one table are easy to find. Hundreds across many addresses are not.
- **More people are involved.** Drivers, customer service and customers now spend time on it.
- **Harm becomes possible.** Once the item is used, some damage cannot be reversed by rework.

#### Why more items go bad

The bench is not "getting worse". It is doing the **same thing repeatedly** with no signal to stop. (Why the wrong roll got loaded is a separate question. This unit is about how far the result gets.)

#### Boundary conditions

- **A one-off slip does not multiply.** If one box gets a neighbour's label and the next is correct, a longer delay raises the price of that box but does not create more.
- **Noticing is not the same as informing.** If the dock checker writes the fault on a sheet that is read tomorrow, the detection delay runs until tomorrow or until the run ends.
- **The multipliers differ by business.** You may hear fixed rules such as "ten times dearer at every stage". Treat these as slogans and price your own catch points.
- **Checking has a cost too.** For a cheap, harmless, easily fixed fault, an extra check can cost more than the escapes it prevents.

> [!question] Misconception 1: Predict  
> "A wrong label is a wrong label. It costs about the same to fix wherever we find it." What would you say?

> [!check]- Answer & Why  
> **Refute:** fixing one box costs $0.50 at the bench and $30 at a doorstep in our example, which is 60 times more. The full event goes from $0.50 to thousands of dollars.
>
> **Repair:** the label error is the same, but the **work needed to undo its consequences** is not. Always ask two questions: where are the bad items now, and how many were made before the source heard?

> [!question] Misconception 2: Predict  
> "Put a strict final inspection at the dock and quality is guaranteed." Test this on a different fault: in the long run, 2% of boxes get a wrong label at random, and the dock check catches 90% of bad boxes. What happens in a 600-box run?

> [!check]- Answer & Why  
> **Refute:** on average $600 \times 0.02 = 12$ boxes are bad. The check catches 90%, so about $12 \times 0.10 = 1.2$ still escape per run. For an allergen, that is not a guarantee.
>
> It also fails in a second way. Even a perfect dock check finds a fault **after** the boxes are made. With the wrong roll, about 120 boxes could already need rework.
>
> **Repair:** a final check can **reduce escapes**, but it does not stop defects being made. Add a quick check close to the source that tells the source at once, for example by comparing the first label on a new roll with the recipe sheet.

---

### Contrasting Cases

| Case | Does the cause persist? | Effect of late discovery | Best first move |
| --- | --- | --- | --- |
| **Wrong label roll** (kitchen) | Yes, every box | More bad boxes, and each costs more | Check the first box after every roll change |
| **One swapped label** (kitchen) | No, a single slip | Same count, higher price for that box | Check boxes before they scatter |
| **Wrong tax rate in an invoice template** (office) | Yes, every invoice | At 40 a day, 20 days means 800 invoices to reissue | Check one invoice before the first send |
| **Non-example:** typo on a café's chalkboard | The typo stays until wiped | One wipe fixes it on day 1 or day 10; nothing was built on it or shipped | Just wipe it |

The non-example matters. Cost escalation is **not** automatic. It happens when work, copies, commitments or harm pile up on top of the defect. If the chalkboard showed a wrong price and customers had already paid it, escalation would appear.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Name the two separate ways late discovery raises the total cost, and what drives each.

> [!check]- Answer & Why
>
> - **More bad items**, driven by detection delay: a persisting cause keeps producing until the source hears.
> - **A higher price per item**, driven by distance from the source: more to undo, find, replace or repair.
>
> Keeping them separate matters because a one-off slip gets only the second.

> [!question] 2. Discrimination  
> (a) One sleeve snagged on a table edge and tore. The other boxes in the run were checked and are fine.  
> (b) The date stamp was set wrong at the start of the afternoon run.  
> In which case does hearing sooner reduce the **number** of bad boxes?

> [!check]- Answer & Why  
> **(b).** The wrong setting keeps marking boxes until someone changes it, so each hour saved is many boxes saved. In (a) only one box was affected. Catching it early still makes it cheaper to fix, but cannot reduce a count of one.

> [!question] 3. Novel transfer  
> A drill makes holes in shelf panels at **90 panels per hour**. A rack holding **180 panels** sits between the drill and assembly, and panels are used in the order drilled. After a drill-bit change, every hole is in the wrong place. Assembly is the first to notice and tells the driller at once. Fixing a panel costs $4.
>
> 1. Estimate the detection delay, the bad panels and the cost.
> 2. Estimate them again if the rack is limited to 15 panels.
> 3. What change would do even better?

> [!check]- Answer & Why
>
> 1. Little's Law gives the wait in the rack: $180 \div 90 = 2$ hours. That is about $90 \times 2 = 180$ bad panels, costing about **$720**.
> 2. $15 \div 90$ hours is 10 minutes, giving about 15 bad panels and about **$60**. A smaller pile means the news arrives sooner.
> 3. **Measure the first panel right after every bit change**, at the drill. About one panel is affected, costing $4. This acts where the fault begins instead of waiting for it to travel.
>
> These estimates ignore the short time spent drilling and assembling one panel.

> [!question] 4. Spiral link: the slow shower  
> A doorstep complaint arrives 4 hours after the box was labelled. How is this like the slow shower, and what mistake should the bench avoid?

> [!check]- Answer & Why  
> Both involve **feedback delay**: what you learn now describes what you did earlier. In the shower you may turn the knob again before the last turn has taken effect. Here the roll may already have been changed during those 4 hours.
>
> The bench should **check what is on the printer now** before changing it, or it could replace a correct roll with a wrong one. It must still trace and collect the earlier bad boxes.

> [!question] 5. Spiral link: buffers that protect or bury  
> A manager wants to hold 4 hours of finished boxes (480) before dispatch, so vans can keep loading if packing stops. Boxes are inspected only as they **leave** this stock, oldest first. What does the buffer protect, what does it bury, and how could you keep some protection?

> [!check]- Answer & Why
>
> - **Protects:** van loading, against a packing stoppage.
> - **Buries:** labelling faults. The first bad box waits about 4 hours to be inspected, so up to about 480 bad boxes could build up.
> - **Keep protection:** inspect boxes as they **enter** the stock and report to the bench at once. You could also shrink the stock to what stoppages actually require.
>
> So a buffer can lower one risk while raising another. Its size matters, and so does where the check sits relative to it.

---

### Retention Anchors

**Primitives**

- **Defect escape:** a defect passes a step or check unnoticed.
- **Cost escalation with distance from source:** each affected item tends to cost more the further it has travelled.
- **Detection delay:** time from the first bad item until the source finds out.

**Causal edges**

```mermaid
flowchart LR
    P["Large pile before the check"] -->|lengthens| D["Detection delay"]
    S["Slow reporting back"] -->|lengthens| D
    D -->|"raises, if cause persists"| N["Number of bad items"]
    E["Escapes further downstream"] -->|raises| C["Price per bad item"]
    N -->|raises| T["Total cost and harm"]
    C -->|raises| T
```

**Refuted misconceptions**

- "A defect costs about the same wherever it is found." Where it is determines the work and harm involved.
- "A final inspection guarantees quality." It can miss defects, and it finds them after they are made.

**The habit to keep:** trace one bad item from creation to customer. At each catch point ask **how many exist by then** and **what each one costs there**.
