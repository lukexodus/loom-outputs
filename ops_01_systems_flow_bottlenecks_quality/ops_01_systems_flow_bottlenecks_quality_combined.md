# Ops 01 - Systems Flow, Bottlenecks & Quality

## Syllabus

### Warm-Up: Counting Things That Move
- Rates: How Fast Work Arrives and Leaves
- Work on a Path: Steps, Handoffs and Demand
- What Piles Up: Stocks and Flows
- Write the Rule, Run the Table
- Pictures of Change Over Time
- Typical, Spread and How Often

### When Lines Explode
- The Coffee Counter Collapse
- Why Nearly-Full Systems Stop Recovering
- Same Average, Longer Line
- Three Gauges of Flow
- Counting Item-Minutes Two Ways

### The Step That Sets the Pace
- Speeding Up the Wrong Station
- The Busy Trap
- Hunting the Constraint in Messy Evidence
- Theory of Constraints: Squeeze Before You Spend
- Protecting the Bottleneck

### Loops and Lags
- Loops That Amplify, Loops That Correct
- The Slow Shower: Delay Makes Correction Overshoot
- Collapse Loops: Call-Backs and Retries
- Reading Loop Fingerprints on a Graph

### Inventory Whiplash
- Play the Ordering Game
- How a Ripple Becomes a Wave
- Write an Ordering Rule That Doesn't Panic
- Buffers That Protect, Buffers That Bury
- Shorten the Loop

### Flow Without Waste
- Follow One Order
- Lean: Naming the Waste You Have Seen
- Small Batches and Pull
- Taming Variability at the Source

### Why Projects Run Late
- Tasks That Wait on Tasks
- Good Estimates, Late Finish
- Too Many Things Started
- Shared People and a Shared Buffer
- When the Rescue Makes It Later

### Defects: From Escape to Prevention
- One Wrong Label, Five Price Tags
- Yield Through Many Steps
- Normal Wobble or Real Change?
- Past 'Someone Made a Mistake'
- Fixes That Hold
- FMEA: Fail It on Paper First

### Diagnose the Unseen System
- From Complaint to Hypotheses
- Choosing the Highest-Leverage Fix
- Mixed Cases: Same Symptom, Different Structure
- Capstone: Unaided Diagnosis

---

# Warm-Up: Counting Things That Move

## Rates: How Fast Work Arrives and Leaves

## Rates: How Fast Work Arrives and Leaves

### Advance Organizer

**Goal.** By the end of this unit you can turn "minutes per order" into "orders per hour", and find a quantity, a rate or a time when you know the other two.

**What you need already:**

- **Whole-number and decimal arithmetic:** you can work out values such as $60 \div 2.5 = 24$.
- **Rearranging one equation:** if $a = b \times c$, you can divide both sides by $c$ to get $b = a \div c$.

**When to use this procedure:** whenever something is counted against a clock, such as drinks made, people joining a line, forms filled in or photos processed. Unless a problem says otherwise, assume a **steady pace** (every item takes the same time) and **one item at a time**.

> [!question] Entry Prediction  
> A drink stall has one worker who takes **4 minutes to make each order**. At lunchtime, **18 new orders come in every hour**.
>
> Can the worker finish orders as fast as they come in? Write down your answer and the two numbers you compared.

> [!check]- Answer & Why  
> **No.** The worker finishes 15 orders in an hour, and 18 come in during that hour.
>
> The tempting shortcut is to compare 4 with 18. Those numbers answer different questions. The 4 counts **minutes for one order**, while the 18 counts **orders in one hour**. You can compare them only after both describe the same thing: orders per hour.

### Conceptual Why + Worked Example

#### Start by watching the clock

Follow the worker from the moment the first order is started.

| Minutes passed | 0 | 4 | 8 | 12 | 20 | 40 | 60 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Orders finished | 0 | 1 | 2 | 3 | 5 | 10 | 15 |

Every 4 minutes adds one finished order. To find how many orders fit into an hour, ask how many 4-minute blocks fit into 60 minutes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 150" role="img" aria-label="One hour cut into 15 equal blocks of 4 minutes, each block holding one order">  
<title>One hour at 4 minutes per order (svg_diagram)</title>  
<text x="330" y="24" text-anchor="middle" font-size="15" fill="currentColor">One hour at 4 minutes per order (svg_diagram)</text>  
<rect x="30" y="50" width="600" height="40" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M70 50V90 M110 50V90 M150 50V90 M190 50V90 M230 50V90 M270 50V90 M310 50V90 M350 50V90 M390 50V90 M430 50V90 M470 50V90 M510 50V90 M550 50V90 M590 50V90" stroke="currentColor" stroke-width="1" fill="none" />  
<g font-size="13" text-anchor="middle" fill="currentColor">  
<text x="50" y="75">1</text><text x="90" y="75">2</text><text x="130" y="75">3</text><text x="170" y="75">4</text><text x="210" y="75">5</text><text x="250" y="75">6</text><text x="290" y="75">7</text><text x="330" y="75">8</text><text x="370" y="75">9</text><text x="410" y="75">10</text><text x="450" y="75">11</text><text x="490" y="75">12</text><text x="530" y="75">13</text><text x="570" y="75">14</text><text x="610" y="75">15</text>  
<text x="50" y="108">4 min</text>  
<text x="30" y="132">0 min</text>  
<text x="630" y="132">60 min</text>  
<text x="330" y="132">60 ÷ 4 = 15 orders</text>  
</g>  
</svg>

#### Name what you just did

A **rate** is how many of something happen in **one** unit of time. The word **per** means "for each one", so "15 orders per hour" means 15 orders for each hour.

The same pace can be described in two ways:

| Description | Question it answers | Stall value | A faster worker has |
| --- | --- | --- | --- |
| **Time per item** | How long does one order take? | 4 minutes per order | a **smaller** number |
| **Items per time** (a rate) | How many orders in one unit of time? | 0.25 orders per minute | a **bigger** number |

To get from one to the other, **divide 1 by the number** and swap the units. If 4 minutes make 1 order, then 1 minute makes $1 \div 4 = 0.25$ of an order.

#### Change the time unit

**Unit conversion** means writing the same amount or pace using a different unit. An hour holds 60 minutes, so an hour fits 60 times as much work as a minute:

$$
\frac{0.25 \text{ orders}}{1 \text{ min}} \times \frac{60 \text{ min}}{1 \text{ h}} = 15 \text{ orders per hour}
$$

The fraction $\frac{60 \text{ min}}{1 \text{ h}}$ equals 1, because its top and bottom are the same length of time. Multiplying by it changes the units but not the pace. "min" appears once on the bottom and once on the top, so it cancels.

#### From counting to one equation

At 15 orders per hour, repeated counting gives:

| Hours | Count the orders | Shorter way |
| --- | --- | --- |
| 1 | 15 | $15 \times 1$ |
| 2 | 15 + 15 = 30 | $15 \times 2$ |
| 3 | 15 + 15 + 15 = 45 | $15 \times 3$ |

Adding the same rate once for each hour is multiplication:

$$
\text{quantity} = \text{rate} \times \text{time}
$$

Rearranging gives the other two forms:

$$
\text{rate} = \frac{\text{quantity}}{\text{time}} \qquad \text{time} = \frac{\text{quantity}}{\text{rate}}
$$

```mermaid
flowchart TD
    A["Read the given pace"] --> B{"Which form is it?"}
    B -->|"Time per item"| C["Divide 1 by it to get items per time"]
    B -->|"Items per time"| D["It is already a rate"]
    C --> E["Convert to the time unit you need"]
    D --> E
    E --> F{"What is unknown?"}
    F -->|"Quantity"| G["rate × time"]
    F -->|"Time"| H["quantity ÷ rate"]
    F -->|"Rate"| I["quantity ÷ time"]
```

#### Complete worked example: the print desk

A print desk takes **2.5 minutes to make one booklet**. Requests for booklets come in at **0.3 per minute**.

**(a) How many booklets can the desk finish per hour?**

$$
\frac{1 \text{ booklet}}{2.5 \text{ min}} \times \frac{60 \text{ min}}{1 \text{ h}} = 24 \text{ booklets per hour}
$$

*Why:* 2.5 is a time per item, so it goes on the **bottom** of the rate. Multiplying by 60 then changes "per minute" into "per hour".

**(b) Is the desk faster than the requests?**

$$
0.3 \times 60 = 18 \text{ requests per hour}
$$

Since 24 is greater than 18, the desk can finish booklets faster than requests come in.

*Why:* both numbers now count booklets per hour. Comparing 2.5 with 0.3 would compare minutes per booklet with booklets per minute.

**(c) How many booklets can it make in 2.5 hours?**

$$
24 \times 2.5 = 60 \text{ booklets}
$$

*Why:* the rate is per hour and the time is in hours, so the units match.

**(d) How long do 84 booklets take?**

$$
84 \div 24 = 3.5 \text{ hours} = 3 \text{ hours } 30 \text{ minutes}
$$

*Why:* each hour covers 24 booklets, so we ask how many groups of 24 are in 84. The 0.5 means half an hour, which is 30 minutes, not 50.

**Check:** $84 \times 2.5 = 210$ minutes, and 210 minutes is 3.5 hours.

### Faded Example

Two teams pack relief bags, each team working on its own.

- **Team A** takes **1.2 minutes per bag**.
- **Team B** packs **0.9 bags per minute**.

> [!question] Fill in the blanks
>
> 1. Team A is given as a time per item. Its rate per hour is $60 \div 1.2 = $ ______ bags per hour.
> 2. Team B is already a rate. Per hour it is $0.9 \times$ ______ $=$ ______ bags per hour.
> 3. The faster team is ______ , because ______ .
> 4. For Team A to pack 175 bags: time $=$ ______ $\div$ ______ $=$ ______ hours.
> 5. In 2.5 hours, Team B packs ______ bags.

> [!check]- Answer & Why
>
> 1. **50 bags per hour.** This counts how many 1.2-minute blocks fit into 60 minutes.
> 2. $0.9 \times 60 = $ **54 bags per hour.** Each of the 60 minutes adds 0.9 of a bag.
> 3. **Team B**, because 54 is more than 50 in the same hour. The raw numbers 1.2 and 0.9 mislead, since one is minutes per bag and the other is bags per minute.
> 4. $175 \div 50 = $ **3.5 hours** (3 hours 30 minutes). Divide the quantity by the rate to find how many hours' worth of packing it is.
> 5. $54 \times 2.5 = $ **135 bags.** The rate and the time both use hours.

### Boundary Conditions & Failure Modes

The equation is simple. Most mistakes come from using it where its assumptions do not hold.

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| **Several items are made at once.** An oven bakes 12 buns together in 20 minutes. | $60 \div 20 = 3$ counts batches per hour, not buns. | Count what comes out in each time block: $12 \times 3 = 36$ buns per hour. |
| **Several workers.** Two people each take 4 minutes per order. | One order still takes 4 minutes, but the pair finishes more than 15 per hour. | Add their rates: $15 + 15 = 30$ orders per hour, if they do not get in each other's way. |
| **The pace changes.** 15 per hour for 1 hour, then 12 per hour for 2 hours. | No single rate covers all 3 hours as given. | Work out each stretch and add: $15 + 24 = 39$. |
| **There is nothing to work on.** Only 6 orders come in during an hour. | The worker does not finish 15. | Read 15 per hour as the pace **while there are orders to make**. |
| **Part of an item.** 10 minutes at 4 minutes per order. | The equation gives 2.5 orders. | Only 2 orders are finished, and the third is half made. |
| **"Per day" is unclear.** | A day could mean 8 working hours or 24 hours. | State the hours before converting. |

Time per item is also different from the time you spend waiting in a line. The stall's 4 minutes covers making your order, not the time you stand behind other people.

### Exit Check (Unassisted Problem & Transfer)

Try both without looking back.

> [!question] Unassisted Problem  
> A clerk takes **90 seconds to process one form**. An office receives **360 forms in an 8-hour day**, at a steady pace.
>
> 1. How many forms per hour can the clerk process?
> 2. How many forms per hour come in?
> 3. How long would the clerk need to process one day's forms?

> [!check]- Answer & Why
>
> 1. **40 forms per hour.** 90 seconds is 1.5 minutes, and $60 \div 1.5 = 40$. You can also use seconds: $3600 \div 90 = 40$.
> 2. **45 forms per hour.** $360 \div 8 = 45$. Here you know a quantity and a time, so divide to get the rate.
> 3. **9 hours.** $360 \div 40 = 9$. This is longer than the 8-hour day, which agrees with forms coming in faster (45 per hour) than the clerk processes them (40 per hour).

> [!question] Transfer: a software report  
> A teammate writes: "The old program took **0.25 seconds per photo**. The new one does **5 photos per second**. We went from 0.25 to 5, so it is **20 times faster**."
>
> Is the claim right? How long does each version take to process 9,000 photos?

> [!check]- Answer & Why  
> **The claim is wrong.** It divides items per second by seconds per item. The old rate is $1 \div 0.25 = 4$ photos per second. The new rate is 5 photos per second, so it is $5 \div 4 = 1.25$ times as fast.
>
> - Old: $9000 \div 4 = 2250$ seconds, which is **37.5 minutes**.
> - New: $9000 \div 5 = 1800$ seconds, which is **30 minutes**.
>
> A version that really was 20 times faster would process $4 \times 20 = 80$ photos per second.

### Retention Anchors

**Decision triggers**

| When you see | Do this |
| --- | --- |
| "minutes per ___" | It is a time per item. Divide 1 by it to get a rate. |
| Two paces to compare | Write both as items per the **same** time unit. |
| "How many?" | rate × time |
| "How long?" | quantity ÷ rate |
| "How fast?" | quantity ÷ time |

**What always holds**

- **quantity = rate × time**, when the pace is steady and the time units match.
- A faster pace means **less** time per item and **more** items per time.
- Converting units changes the numbers used to describe a pace, not the pace itself.

**Common error traps**

- Treating 4 minutes per order as 4 orders per minute.
- Comparing a per-minute number with a per-hour number.
- Reading 3.5 hours as 3 hours 50 minutes.
- Dividing 1 by a batch's baking time and forgetting how many items are in the batch.

**One-line memory check:** before comparing or calculating, say the units aloud: "___ **per** ___."

## Work on a Path: Steps, Handoffs and Demand

## Work on a Path: Steps, Handoffs and Demand

### Advance Organizer

You already know what it is like to wait in a line, and how to express a count over time, such as "20 orders per hour". This unit adds what you are counting and the path it travels:

**someone asks → one item moves through ordered steps → it changes hands along the way → it is finished**

Later, when something is late or keeps going wrong, this path tells you where to look.

> [!question] Entry Prediction  
> You order a latte at a coffee counter at 8:00 and receive it at 8:09. The cashier takes your order and payment, writes on a cup and sets it down. The barista (the drink maker) picks up the cup, makes the latte and calls your name. A shift manager supervises both.
>
> 1. To investigate the 9 minutes, which is more useful: **(A)** a chart of who reports to whom, or **(B)** a list of what happened to your order, in sequence?
> 2. How many times did your order pass from one staff member to another?

> [!check]- Answer & Why
>
> 1. **B.** Your 9 minutes passed while things happened, or failed to happen, to your order. A reporting chart shows no sequence and no waiting places. The list does not yet say where the time went, but it shows where to measure.
> 2. **Once**, from cashier to barista. The manager never received your order, so the manager is not on its path in this story.

### Chunked Structure & Dual Coding

#### Chunk 1: The work item

A **work item** is the one thing you follow from request to finish.

| Service | One work item | Finished when |
| --- | --- | --- |
| Coffee counter | One drink order | The customer has the drink |
| Clinic | One patient visit | The patient leaves with the visit completed |
| Office tech support | One ticket (a record of one request for help) | The problem is fixed and confirmed |

The item can change form. A spoken order becomes a marked cup and then a latte, but you are still following the same order. A useful test is whether you can ask of it, "Where is it now?" and "Is it done?"

#### Chunk 2: Steps and handoffs

A **process** is the ordered path of steps a work item takes from request to finish.

| Part | Meaning | How to spot it |
| --- | --- | --- |
| **Step** | A piece of work done on the item | Name it with an action: "make drink" |
| **Holder** | The person, team or machine currently responsible for the item | Ask "Who or what has it?" |
| **Handoff** | Responsibility passes from one holder to another between steps | The holder changes |

Handoffs deserve a mark because an item can sit unnoticed there, or information can be lost. A cup set down with an unclear mark is one example.

In this unit, the incoming request and final delivery are marked as **start** and **finish**, so they are not counted as handoffs.

#### Chunk 3: Demand

**Demand** is what people or systems ask the process to do. Mark where each request comes from. In the diagram, the coffee shop accepts requests at the counter and through a phone app. Thick arrows are handoffs.

```mermaid
flowchart LR
  D1(["Demand: counter customer asks"]) --> S1["Step 1: take order and payment<br/>Holder: cashier"]
  D2(["Demand: app customer asks"]) --> S1b["Step 1: record order and payment<br/>Holder: app"]
  S1 == "HANDOFF: marked cup" ==> S2["Step 2: make drink<br/>Holder: barista"]
  S1b == "HANDOFF: printed sticker" ==> S2
  S2 --> S3["Step 3: add lid and call name<br/>Holder: barista"]
  S3 --> F(["Finish: customer has drink"])
```

Each order takes **one** of the two entry routes, so it has 3 steps and 1 handoff.

Suppose 15 counter requests and 9 app requests come in from 8:00 to 8:30. Demand is 24 requests in 30 minutes, a pace of 48 per hour. It stays 24 even if the shop finishes fewer than 24 drinks in that half hour, because demand counts what was **asked**, not what got done.

#### Worked example: a phone repair stall

*Ana receives a customer's phone, writes a job slip and puts both in a tray. Ben takes them, replaces the screen, tests it and returns it to the tray. Ana collects payment and gives back the phone. Some customers return because a new screen flickers.*

| Move | Result | Why this move |
| --- | --- | --- |
| 1. Choose the work item | One repair job | The job travels the whole path. The screen is only a part, and Ben is a holder. |
| 2. Set start and finish | Customer asks → customer gets phone back | Without both ends, you might leave out waiting before or after the repair. |
| 3. List steps in order | Receive → replace → test → collect payment and return | Actions show what happens to the job. |
| 4. Mark holder changes | Ana → Ben, then Ben → Ana | These are **2 handoffs**. Ben replacing and then testing is not one. |
| 5. Mark request sources | New customers; returns for flickering screens | Some requests can be caused by the process's own earlier work. A return still asks for work. |

#### Your turn: a cake order

*A customer messages a bakery. Dina confirms the design and price, then pins an order card on a board. Marco takes the card, bakes the cake and puts both in the chiller. Lea takes them out, decorates the cake, boxes it and gives it to the customer.*

> [!question] Fill the blanks
>
> - Work item: ______
> - Demand comes from: ______
>
| Step | Holder | Handoff after it? |
| --- | --- | --- |
| Confirm order | Dina | ______ |
| Bake | ______ | ______ |
| Decorate | ______ | ______ |
| Box and give to customer | Lea | Finish |

> [!check]- Answer & Why
>
> - Work item: **one cake order**. It exists before there is a cake, so "cake order" is better than "cake".
> - Demand comes from: **the customer's message**.
>
| Step | Holder | Handoff after it? |
| --- | --- | --- |
| Confirm order | Dina | **Yes**, by the card on the board |
| Bake | **Marco** | **Yes**, by the chiller |
| Decorate | **Lea** | **No**, Lea keeps it |
| Box and give to customer | Lea | Finish |
>
> There are **4 steps and 2 handoffs**. A new step does not automatically create a handoff. The holder must change.

### Discriminative Contrast

#### The org chart is not the process

A tempting idea is that "our process" means our people or departments. Here is the repair stall's **org chart**, a diagram of who reports to whom:

```mermaid
flowchart TD
  O["Owner"] --- A["Ana: front desk"]
  O --- B["Ben: technician"]
```

It shows no job slip, tray, order of steps or returning customer. Now change one thing at a time:

| Change | Org chart | Process path |
| --- | --- | --- |
| Carla takes over Ana's exact duties | A name changes | Same steps and handoff points |
| Ben also collects payment and returns phones | Can stay the same | The Ben → Ana handoff disappears |

People **carry out** steps. The process is the **route the work takes** through them. Removing a handoff changes the route, though by itself it does not prove the service became faster.

#### Other confusable pairs

| Pair | First | Second |
| --- | --- | --- |
| Work item vs. step | What travels: repair job | What is done to it: replace screen |
| Step vs. handoff | Work on the item: bake | Change of holder: Marco → Lea |
| Demand vs. finished work | What was asked for | What was completed |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Label each one  
> In an office tech-support service, label each as work item, step, handoff or demand.
>
> - (a) "The help desk passes the ticket to the network team."
> - (b) "Employees sent in 40 help requests on Monday."
> - (c) "A technician resets the password."
> - (d) "Ticket 318, Jo's login problem."

> [!check]- Answer & Why
>
> - (a) **Handoff**, because responsibility moves to a new holder.
> - (b) **Demand**, because it counts what was asked for and shows who asked.
> - (c) **Step**, because work is done on the item.
> - (d) **Work item**, because you can follow it and ask whether it is done.

> [!question] 2. Count the handoffs  
> Six steps are held, in order, by: Kim, Kim, Raj, Sol, Sol, Raj. How many handoffs are there?

> [!check]- Answer & Why  
> **Three:** Kim → Raj, Raj → Sol, and Sol → Raj. Count changes of holder, not people or steps. Work returning to Raj is another handoff.

> [!question] 3. Repair the statement  
> A manager says, "Our refund process is the Finance department." What is missing? Sketch a plausible replacement.

> [!check]- Answer & Why  
> Finance is a possible **holder**, not the path. One plausible version: customer asks for a refund → sales checks the purchase → **handoff** → finance approves and sends the money → customer receives it. A real diagram must be checked against what actually happens to one refund request.

> [!question] 4. Produce your own  
> Pick an everyday service you have used. Name its work item, request source, 3 or 4 ordered steps and every handoff.

> [!check]- Answer & Why  
> One example is a laundry service. The work item is one laundry order, and the source is a customer. An attendant weighs and tags it → **handoff** → a washer operator washes and dries it → **handoff** → a folder folds and packs it, then returns it to the customer.
>
> Check your own answer:
>
> - Does the **same work item** travel from start to finish?
> - Does each step describe an action?
> - Is there a handoff exactly where the holder changes between steps?
> - Did you show who or what made the request?

### Retention Anchors

- **Follow the work, not the reporting lines.**
- **Work item:** "What am I following?"
- **Step:** "What is done to it?"
- **Handoff:** "Who has it now, and did that change?"
- **Demand:** "What was asked for, and from where?"
- **Asked ≠ finished.**
- **New step ≠ new handoff.**
- **Same people can work along a different path.**

## What Piles Up: Stocks and Flows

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

## Write the Rule, Run the Table

## Write the Rule, Run the Table

### Advance Organizer

**Goal.** You will turn a plain-words description, such as "people join a line and a clerk serves them", into a rule you can type into a spreadsheet. Then you will follow that rule one row at a time.

**What you already have:**

- **Stocks and flows:** a *stock* is what has piled up, *inflow* adds to it, and *outflow* removes from it.
- **Tables:** each row is one record and each column is one kind of fact.
- **Rates:** a rate says how much happens per unit of time, such as 12 people per hour.

**When to use this.** Use it when something carries over from one period to the next, such as people still waiting, sacks still on the shelf or repairs not yet done.

> [!question] Entry Prediction  
> A juice stall has **4 orders waiting**. In each 10-minute period it can make **at most 5 drinks**. New orders in three periods are **2, then 3, then 9**. New orders can be made in the same period they come in.
>
> A helper says: "4 waiting, plus 14 new, minus 15 drinks. So 3 are left."
>
> How many are really left? Write your number before opening the answer.

> [!check]- Answer & Why  
> **4 orders are left.**
>
| Period | Waiting at start | New | On hand to make | Made | Waiting at end |
| --- | --- | --- | --- | --- | --- |
| 1 | 4 | 2 | 6 | 5 | 1 |
| 2 | 1 | 3 | 4 | **4** | 0 |
| 3 | 0 | 9 | 9 | 5 | 4 |
>
> In period 2 the stall could have made 5 drinks, but only 4 orders existed. The helper subtracted 5 anyway, which counts a drink for an order that was never there. That one imaginary drink explains the gap between 3 and 4.

### Conceptual Why + Worked Example

#### Three ideas

- **State carried between time steps.** A *time step* is one fixed slice of time, shown as one row. The *state* is the number the system still remembers when the step ends. At the juice stall, it is the number of orders waiting.
- **Update rule.** This is the instruction that turns the old state, plus what happened during this step, into the new state.
- **Limit.** This is a boundary that reality puts on a number. You cannot serve people who are not there, so a waiting line never drops below zero.

The rule needs the *previous row* because what can happen now depends on what is here now. The starting number from three rows ago does not tell you whether the line emptied in between.

#### The situation

A pharmacy counter has 2 people waiting. One clerk serves at most 12 people per hour. Each row covers 15 minutes. People joining in six rows are 0, 5, 6, 4, 0 and 0. Someone who joins can be served in the same step.

**Step 1: Make the units match.** A row is 15 minutes, which is 0.25 hour.

$$
12 \text{ people per hour} \times 0.25 \text{ hour} = 3 \text{ people per step}
$$

*Why:* every number in a row must describe the same slice of time.

**Step 2: Name the state.** It is the number of people waiting at the end of a step.

*Why:* this is the only number the next row needs to inherit.

**Step 3: Say the rule in words.**

1. The number present is those waiting at the start plus those who join.
2. The number served is 3 or the number present, **whichever is smaller**.
3. The number waiting at the end is the number present minus the number served.

*Why:* line 2 is the limit. It stops the clerk from serving people who do not exist.

**Step 4: Write it as a formula.** In a spreadsheet, `MIN(a, b)` gives the smaller of two numbers.

$$
\text{Served} = \text{MIN}(3,\ \text{Start} + \text{Joined})
$$

$$
\text{End} = \text{Start} + \text{Joined} - \text{Served}
$$

**Step 5: Put it in cells.** Row 1 holds the headings. Column A is the step, B is Start, C is Joined, D is Served and E is End.

| Cell | What you type | Why |
| --- | --- | --- |
| B2 | `2` | The first starting number must be given |
| D2 | `=MIN(3, B2+C2)` | Serve no more than 3, and no more than are present |
| E2 | `=B2+C2-D2` | What was present, minus what left |
| B3 | `=E2` | **Carry the state forward** |

Copy D2 and E2 down through row 7, and copy B3 down from row 3 to row 7. The spreadsheet shifts the row numbers for you.

**Step 6: Trace row by row.**

| Step | Start | Joined | Present | Served | End |
| --- | --- | --- | --- | --- | --- |
| 1 | 2 | 0 | 2 | **2** | 0 |
| 2 | 0 | 5 | 5 | 3 | 2 |
| 3 | 2 | 6 | 8 | 3 | 5 |
| 4 | 5 | 4 | 9 | 3 | 6 |
| 5 | 6 | 0 | 6 | 3 | 3 |
| 6 | 3 | 0 | 3 | 3 | 0 |

```mermaid
flowchart TD
    A["Step 2 starts with 0 waiting"] --> B["Present: 0 + 5 joined = 5"]
    B --> C["Served: smaller of 3 and 5 = 3"]
    C --> D["Step 2 ends with 2 waiting"]
    D -->|"carried forward"| E["Step 3 starts with 2 waiting"]
    E --> F["Present: 2 + 6 joined = 8"]
    F --> G["Served: smaller of 3 and 8 = 3"]
    G --> H["Step 3 ends with 5 waiting"]
```

**Step 7: Check the totals.** There were 2 people at the start, 15 joined and 17 were served, so $2 + 15 - 17 = 0$. This matches the last row.

**A shorter way to write the end number.** `MAX(a, b)` gives the larger of two numbers. In this pharmacy,

$$
\text{End} = \text{MAX}(0,\ \text{Start} + \text{Joined} - 3)
$$

If more than 3 are present, the result is the number left over. Otherwise the subtraction gives zero or less, and `MAX` returns 0. This is the **never-below-zero guard**. Keep a separate Served column when you also need to know how many were actually served.

### Faded Example

A shop starts with **12 sacks of rice**. Each morning's delivery arrives before customers do. Customers who find no rice leave and do not come back for it.

| Day | Delivered | Asked for |
| --- | --- | --- |
| 1 | 0 | 5 |
| 2 | 0 | 9 |
| 3 | 10 | 4 |
| 4 | 0 | 8 |

The limit works the same way as before, but the number requested now changes each day.

> [!question] Fill the missing steps  
> Columns: A Day, B Start, C Delivered, D Asked, E Sold, F End, G Turned away.
>
> 1. B2 is `12`. What goes in **B3**?
> 2. **E2** (sold) is `=MIN(D2, ______)`
> 3. **F2** (end) is `=______`
> 4. **G2** (turned away) is `=______`
> 5. Finish the table:
>
| Day | Start | Delivered | Asked | Sold | End | Turned away |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 12 | 0 | 5 | 5 | 7 | 0 |
| 2 | 7 | 0 | 9 | ? | ? | ? |
| 3 | ? | 10 | 4 | ? | ? | ? |
| 4 | ? | 0 | 8 | ? | ? | ? |

> [!check]- Answer & Why
>
> 1. `=F2`, because today starts with what yesterday left.
> 2. `=MIN(D2, B2+C2)`, because you sell what is asked for or what you have, whichever is smaller.
> 3. `=B2+C2-E2`. Subtract what was **sold**, not what was asked for.
> 4. `=D2-E2`, which is demand (what people asked for) that was not met.
>
| Day | Start | Delivered | Asked | Sold | End | Turned away |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 12 | 0 | 5 | 5 | 7 | 0 |
| 2 | 7 | 0 | 9 | 7 | 0 | 2 |
| 3 | 0 | 10 | 4 | 4 | 6 | 0 |
| 4 | 6 | 0 | 8 | 6 | 0 | 2 |
>
> Check: $12 + 10 - (5 + 7 + 4 + 6) = 0$. The turned-away customers are not subtracted from stock because no rice left the shop for them.

### Boundary Conditions & Failure Modes

#### The order of events matters

Start with nobody waiting, let 5 join, and allow up to 3 to be served.

| Assumption | Rule | End |
| --- | --- | --- |
| People join, then are served | `MAX(0, 0+5-3)` | 2 |
| Service happens first, then people join | `MAX(0, 0-3) + 5` | 5 |

Decide which order matches the real process, and write it down.

#### Long steps can hide trouble

Treat the whole 90-minute pharmacy period as one row. There are $2 + 15 = 17$ people present and room to serve $6 \times 3 = 18$, so the row ends at 0. It never shows that 6 people were waiting after step 4. A single long row also assumes everyone was there in time to be served. Choose steps short enough to show the waiting you care about.

#### A limit is a claim about reality

| What you see | What to ask | What to do |
| --- | --- | --- |
| A line shows −3 people | Did the rule allow serving absent people? | Add `MIN` or `MAX` |
| Recorded sales push stock to −3 sacks | Is a delivery missing or a sale entered twice? | Fix the records; a guard would hide the clue |
| Customers will wait for out-of-stock rice | Where is the unmet request remembered? | Add a second state: orders still owed |
| A shelf holds at most 20 sacks | What happens to extra sacks? | Cap with `MIN(20, ...)` and record the extras |
| A bank account may be overdrawn | Is a negative number real here? | Do not block it at zero |

If a wrong number traces back to someone's typing, keep asking why the sheet let it pass. A better rule or a visible warning helps every later user, while "be more careful" leaves the same opening.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the repair shop  
> At opening, **3 phones** are waiting. A technician can repair at most **one phone every 20 minutes**. Each row is **one hour**. Drop-offs over five hours are **1, 0, 5, 4, 1**. A phone can be repaired in the hour it arrives.
>
> Write the rule, give the spreadsheet formulas, and trace all five rows. Then explain what goes wrong with "3 + all drop-offs − 5 hours of repairs".

> [!check]- Answer & Why  
> **Units:** one phone every 20 minutes is 3 phones per hour.
>
> **Formulas,** with columns Hour, Start, Dropped off, Repaired and End:
>
> - B2: `3`
> - D2: `=MIN(3, B2+C2)`
> - E2: `=B2+C2-D2`
> - B3: `=E2`
>
| Hour | Start | Dropped off | Repaired | End |
| --- | --- | --- | --- | --- |
| 1 | 3 | 1 | 3 | 1 |
| 2 | 1 | 0 | 1 | 0 |
| 3 | 0 | 5 | 3 | 2 |
| 4 | 2 | 4 | 3 | 3 |
| 5 | 3 | 1 | 3 | 1 |
>
> **The shortcut** gives $3 + 11 - 15 = -1$ phone, which is impossible. It assumes 3 repairs in hour 2, when only 1 phone was there. The correct total is $3 + 11 - 13 = 1$.

> [!question] Transfer: the bakery  
> A shaper prepares **6 trays of dough per hour**. The oven bakes at most **4 trays per hour**. No trays are waiting at the start, and a tray can be baked in the hour it is shaped.
>
> The manager says: "Get the shaper up to 9 per hour and we will finish more bread."
>
> 1. Write the rule for trays waiting between shaping and baking.
> 2. Compare 4 hours at 6 trays per hour with 4 hours at 9.
> 3. Would the change help? What would you change instead?

> [!check]- Answer & Why  
> **Rule:** `Baked = MIN(4, Start + Shaped)` and `End = Start + Shaped - Baked`. The next hour's Start is this hour's End.
>
| Hour | Waiting at end (shape 6) | Waiting at end (shape 9) | Baked in that hour, either plan |
| --- | --- | --- | --- |
| 1 | 2 | 5 | 4 |
| 2 | 4 | 10 | 4 |
| 3 | 6 | 15 | 4 |
| 4 | 8 | 20 | 4 |
>
> **The change does not help.** Both plans bake 16 trays. Faster shaping leaves 20 trays waiting instead of 8, because the oven still sets the limit on finished bread.
>
> **Change the oven limit instead.** With shaping at 6 and baking at up to 5, the bakery finishes 20 trays in 4 hours, with 4 waiting. If the oven cannot be improved, shaping 4 per hour still finishes 16 and leaves none waiting.
>
> **The general lesson:** making an earlier step busier does not by itself make more come out at the end. Trace the pile at each handoff.

### Retention Anchors

**Decision trigger.** If you are asked what is left, waiting or on hand after several periods, build an update rule.

**Build it in this order:**

1. Choose the time step and convert all numbers to match it.
2. Name the state.
3. Decide the order of events.
4. Write the limit.
5. Carry each End into the next Start.

**Always true in these tables, where items change the pile only by coming in or going out:**

- End = Start + In − Out
- Next Start = previous End
- Out is never more than Start + In
- Final number = first Start + total In − total **actual** Out

**Error traps:**

| Trap | Correction |
| --- | --- |
| Computing from the first value using the most that *could* be served | Trace each row and use what was *actually* served |
| Subtracting what was requested | Subtract what actually left |
| Mixing per-hour and per-15-minute numbers | Convert before writing the formula |
| Adding a zero guard without thinking | First ask whether negative values mean something or reveal bad records |

## Pictures of Change Over Time

## Pictures of Change Over Time

### Advance Organizer

**Goal.** By the end you can do two things:

- **Sketch** how a pile grows and shrinks, using what flows in and out.
- **Read** that sketch backwards, to find when more was coming in than going out.

**What you bring.** In *Write the Rule, Run the Table* (ch00.it04), you carried an amount from one time step to the next with an update rule:

This builds on *What Piles Up* (ch00.it03). A **stock** is something that accumulates, such as people in a line, and it changes only through what flows in and out.

**When to use this.** Use it whenever something is piling up or draining and you want to know *when* the change happened, as with a growing line, a stockroom filling with boxes, or a list of unfixed faults.

**Three new terms**

| Term | Plain meaning | Line-at-a-counter example |
| --- | --- | --- |
| **Time-series graph** | A graph with time running left to right and a quantity running bottom to top | People waiting, marked every 10 minutes |
| **Level versus rate of change** | *Level* is how much there is at one moment. *Rate of change* is how fast that amount is rising or falling | "14 people waiting" is a level. "6 more people every 10 minutes" is a rate of change |
| **Steepness** | How far the graph's line climbs or drops in one time step | A climb from 8 to 14 is a steepness of +6 per step |

> [!question] Entry Prediction  
> A pharmacy counter has 2 people waiting at 12:00. It can finish **up to 6 people** every 10 minutes. The lunch rush brings these new people:
>
| 10-minute step | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| People joining | 6 | 8 | 10 | 12 | 9 | 7 | 4 | 2 |
>
> Joining is busiest in step 4. **At the end of which step is the line longest?** Commit to an answer before reading on.

> [!check]- Answer & Why  
> **At the end of step 6**, with 18 people, not at the end of step 4.
>
> In steps 5 and 6, fewer people join than in step 4, but still more than the 6 who can be finished. The line therefore keeps growing, only more slowly. If you chose step 4, you found when the line was *growing fastest*, which is a different question from when it was *longest*.

---

### Conceptual Why + Worked Example

#### Why the steepness tells you about the flows

Rearrange the update rule so the two stock values sit together:

The left side is how far the graph climbs or drops in one step, which is its **steepness**. The right side is the **net flow**. They are the same number.

| The line on the stock graph | What it tells you about that step |
| --- | --- |
| Rises | Inflow was greater than outflow |
| Is flat | Inflow equaled outflow |
| Falls | Outflow was greater than inflow |
| Rises more sharply | Inflow exceeded outflow by more |

#### Worked example: the pharmacy line

**Move 1: Find the net flow for each step.** *Why:* the net flow is the only thing that changes the line's length.

**Move 2: Add each net flow to the previous level.** *Why:* the line remembers. Whoever was not served is still there in the next step.

| Step | Ends at | Joined | Served | Net flow | Waiting at end |
| --- | --- | --- | --- | --- | --- |
| Start | 12:00 |  |  |  | **2** |
| 1 | 12:10 | 6 | 6 | 0 | 2 |
| 2 | 12:20 | 8 | 6 | +2 | 4 |
| 3 | 12:30 | 10 | 6 | +4 | 8 |
| 4 | 12:40 | **12** | 6 | +6 | 14 |
| 5 | 12:50 | 9 | 6 | +3 | 17 |
| 6 | 1:00 | 7 | 6 | +1 | **18** |
| 7 | 1:10 | 4 | 6 | −2 | 16 |
| 8 | 1:20 | 2 | 6 | −4 | 12 |

**Move 3: Plot each level at the moment it was counted, then join the points.** *Why:* a level belongs to a moment (12:40), while a flow belongs to a whole step (12:30 to 12:40). In the picture below, flows are bars that fill a step, and levels are dots at the step edges.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 480" width="100%" role="img" aria-label="Flows and waiting line on a shared time axis (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Flows and waiting line on a shared time axis (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="480" fill="`#ffffff`" />  
<rect x="275" y="40" width="65" height="400" fill="`#fde68a`" opacity="0.45" />  
<g fill="`#111827`">  
<text x="80" y="18" font-weight="bold">Flows per step: blue bars = joined, dashed line = served</text>  
<text x="80" y="236" font-weight="bold">People waiting (level)</text>  
<text x="307" y="222" text-anchor="middle">joining peaks</text>  
<text x="478" y="250">line peaks</text>  
</g>  
<g stroke="`#374151`" stroke-width="1.5" fill="none">  
<path d="M80 40 V200 H600" />  
<path d="M80 255 V440 H600" />  
</g>  
<g fill="`#374151`" text-anchor="end">  
<text x="72" y="44">12</text><text x="72" y="124">6</text><text x="72" y="204">0</text>  
<text x="72" y="264">20</text><text x="72" y="354">10</text><text x="72" y="444">0</text>  
</g>  
<g fill="`#3b82f6`">  
<rect x="84" y="120" width="57" height="80" />  
<rect x="149" y="93.3" width="57" height="106.7" />  
<rect x="214" y="66.7" width="57" height="133.3" />  
<rect x="279" y="40" width="57" height="160" />  
<rect x="344" y="80" width="57" height="120" />  
<rect x="409" y="106.7" width="57" height="93.3" />  
<rect x="474" y="146.7" width="57" height="53.3" />  
<rect x="539" y="173.3" width="57" height="26.7" />  
</g>  
<g fill="`#111827`" text-anchor="middle">  
<text x="112" y="115">6</text><text x="177" y="89">8</text><text x="242" y="62">10</text><text x="307" y="35">12</text>  
<text x="372" y="75">9</text><text x="437" y="102">7</text><text x="502" y="142">4</text><text x="567" y="169">2</text>  
</g>  
<line x1="80" y1="120" x2="600" y2="120" stroke="`#c2410c`" stroke-width="2.5" stroke-dasharray="7 5" />  
<text x="604" y="124" fill="`#c2410c`">served 6</text>  
<line x1="470" y1="120" x2="470" y2="440" stroke="`#6b7280`" stroke-dasharray="3 4" />  
<polyline points="80,422 145,422 210,404 275,368 340,314 405,287 470,278 535,296 600,332" fill="none" stroke="`#047857`" stroke-width="3" />  
<g fill="`#047857`">  
<circle cx="80" cy="422" r="4" /><circle cx="145" cy="422" r="4" /><circle cx="210" cy="404" r="4" /><circle cx="275" cy="368" r="4" /><circle cx="340" cy="314" r="4" /><circle cx="405" cy="287" r="4" /><circle cx="470" cy="278" r="5" /><circle cx="535" cy="296" r="4" /><circle cx="600" cy="332" r="4" />  
</g>  
<g fill="`#111827`" text-anchor="middle">  
<text x="92" y="412">2</text><text x="145" y="412">2</text><text x="206" y="394">4</text><text x="269" y="358">8</text><text x="332" y="306">14</text><text x="398" y="278">17</text><text x="470" y="267">18</text><text x="537" y="286">16</text><text x="600" y="322">12</text>  
<text x="80" y="458">12:00</text><text x="145" y="458">12:10</text><text x="210" y="458">12:20</text><text x="275" y="458">12:30</text><text x="340" y="458">12:40</text><text x="405" y="458">12:50</text><text x="470" y="458">1:00</text><text x="535" y="458">1:10</text><text x="600" y="458">1:20</text>  
</g>  
</svg>

#### Reading the picture

**Move 4: Find the steepest climb.** It is in step 4 (8 to 14), the shaded column. That is where joining beat serving by the most.

**Move 5: Find the peak.** The line turns from rising to falling at 1:00. That is where the blue bars drop **below** the dashed line. *Why:* a stock rises for as long as inflow is above outflow, even if inflow is already shrinking.

> **Trap to discard:** "The line was longest when the most people were arriving." Joining peaked in step 4, but the line kept growing for two more steps.

Notice level and rate of change pulling apart. At 1:10 the line is **long** (16) but **falling**. At 12:20 it is **short** (4) but **rising**.

**Move 6: Work backwards from graph to inflow.** If you know the number served, then:

For step 5, the line went from 14 to 17 with 6 served, so  people joined. This matches the table.

```mermaid
flowchart TB
    subgraph SKETCH["Sketching: from flows to graph"]
        A["Inflow and outflow for one step"] --> B["Net flow = inflow minus outflow"]
        B --> C["New level = old level plus net flow"]
        C --> D["Plot the new point and join it"]
    end
    subgraph READ["Reading: from graph to flows"]
        E["Two neighboring points"] --> F["Change = later level minus earlier level"]
        F --> G{"Which way did the line go?"}
        G -->|Up| H["Inflow exceeded outflow"]
        G -->|Flat| I["Inflow equaled outflow"]
        G -->|Down| J["Outflow exceeded inflow"]
    end
```

---

### Faded Example

A shop counts cartons of drink in its stockroom each week. It placed some large orders, and the deliveries arrived in a wave. It starts with 20 cartons.

| Week | Delivered | Sold | Net flow | Cartons at end |
| --- | --- | --- | --- | --- |
| 1 | 10 | 10 | 0 | 20 |
| 2 | 10 | 15 | −5 | 15 |
| 3 | 30 | 15 | +15 | 30 |
| 4 | 40 | 15 | ___ | ___ |
| 5 | 20 | 15 | ___ | ___ |
| 6 | 5 | 15 | ___ | ___ |

> [!question] Your turn
>
> 1. Fill in the six blanks.
> 2. Sketch the graph on paper, starting at 20. In which week is the climb steepest?
> 3. When do deliveries peak, and when does the stock peak?
> 4. A second shop's graph drops from 40 to 32 cartons in one week, and it sold 15 that week. How many cartons were delivered?

> [!check]- Answer & Why  
> **1.**
>
| Week | Net flow | Cartons at end |
| --- | --- | --- |
| 4 | +25 | 55 |
| 5 | +5 | 60 |
| 6 | −10 | 50 |
>
> **2.** The graph runs 20, 20, 15, 30, 55, 60, 50: flat, down, then up, up, up, and finally down. **Week 4** is steepest (+25) because deliveries exceeded sales by the most.
>
> **3.** Deliveries peak in **week 4**. The stock peaks at the **end of week 5**, because week 5 still brought in more (20) than went out (15).
>
> **4.** The change is , so deliveries were . The line fell, so fewer cartons arrived than were sold.

---

### Boundary Conditions & Failure Modes

The procedure is dependable when you know what each point and flow includes. Check these five things.

**1. Flat does not mean nothing happened.** A flat line can mean 0 in and 0 out, or 500 in and 500 out. Steepness shows only the *difference* between the flows.

**2. The floor at zero hides spare room to serve.** Suppose 3 people are waiting at the pharmacy and 1 more joins. Only 4 can be served, even though the counter could finish 6. The line goes from 3 to 0. Using the *actual* 4 served gives the correct inflow: . Using 6 gives 3, which is wrong.

**3. Lines between points are a guess.** If you count only at 12:00 and 1:00, the line could have grown long and shrunk again in between without your graph showing it.

**4. A missing flow spoils the reading.** If some people give up and walk out, they are part of the outflow too. Leave them out and you will work out too few people joining.

**5. Looks can mislead.** Stretching the vertical axis makes the same change look steeper. Compare numbers, or use graphs drawn with identical axes. If two points are several steps apart, divide the change by the number of steps:

This shares the change evenly across those steps. It does not tell you what any single step did.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: open fault reports  
> A team starts with 5 unfixed fault reports. It can close up to 7 per day.
>
| Day | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| New reports | 4 | 9 | 11 | 8 | 6 | 3 | 1 |
>
> 1. Work out the number open at the end of each day, and sketch it.
> 2. On which days was inflow greater than outflow? Show how the graph tells you.
> 3. A manager says, "The pile was biggest on day 3, when the most reports came in." Correct this.
> 4. How many reports were closed on day 7?

> [!check]- Answer & Why  
> **1.**
>
| Day | Start | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Open at end | 5 | 2 | 4 | 8 | 9 | 8 | 4 | 0 |
>
> **2.** **Days 2, 3 and 4**, the only days where the line rises. A rise means more came in than went out.
>
> **3.** The pile was biggest at the **end of day 4** (9 open). Day 3 had the most new reports and the steepest climb (+4). Day 4 brought 8, still more than the 7 that could be closed, so the pile grew again.
>
> **4.** **5 reports.** There were 4 left over plus 1 new one, so only 5 existed to close. This is the floor at zero.

> [!question] Transfer: reading a stock spike  
> A warehouse starts with 50 boxes and ships exactly 40 every week. It did not record deliveries. Only the end-of-week stock is known:
>
| Week | Start | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Boxes | 50 | 50 | 70 | 110 | 130 | 130 | 100 |
>
> A buyer says, "Stock was highest in weeks 4 and 5, so that is when the supplier sent the most." Is the buyer right? Work out every week's delivery to support your answer.

> [!check]- Answer & Why  
> **The buyer is wrong.** Delivery = 40 shipped + change in stock.
>
| Week | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Change | 0 | +20 | +40 | +20 | 0 | −30 |
| Delivered | 40 | 60 | **80** | 60 | 40 | 10 |
>
> Deliveries were largest in **week 3**, where the graph is steepest, not where it is highest. In week 5 deliveries had already fallen back to 40, the same as shipments, so the stock stayed high without growing. To look into why the stock built up, start with weeks 2 to 4, when it was rising.

---

### Retention Anchors

**Decision triggers**

| You want to know | Look at |
| --- | --- |
| How much there is now | The **height** of the graph |
| Whether more is coming in than going out | Whether the line is **rising** |
| When inflow beat outflow by the most | The **steepest climb** |
| When the pile was biggest | The **highest point** |

**Invariants**

- Change in stock over a step = inflow − outflow.
- A stock keeps rising for as long as inflow exceeds outflow, even while inflow is falling.

**Error traps**

- "Highest inflow means highest stock." Check when inflow drops below outflow instead.
- "A high level means it is still getting worse." A high line may already be falling.
- "Flat means idle." The flows may both be large and equal.
- "Outflow is whatever could have been done." Use what actually left.

**Coming next.** The joining numbers here changed from step to step. The next unit asks what a typical step looks like, how much steps differ, and how often unusual ones turn up.

## Typical, Spread and How Often

## Typical, Spread and How Often

### Advance Organizer

**Where you are:** this is the last warm-up unit on counting things that move.

**What you bring:** basic arithmetic and **rates** (a quantity per unit of time, such as 12 orders per hour). From *Pictures of Change Over Time*, you can also read a graph with time along the bottom.

**The problem this solves:** work records are long lists of numbers that differ from day to day. To judge them you need three answers:

1. What is **typical**?
2. How **far apart** are the values?
3. **How often** does something bad happen?

> [!question] Entry Prediction  
> Two couriers each deliver one lunch order per day. Both **average** 30 minutes (total minutes divided by number of deliveries). Both promise "within 40 minutes."
>
> 1. Will they break the promise equally often, or can't you tell?
> 2. If 1 in 10 deliveries is late over a long period, how many of the next 10 will be late?
>
> Commit to both answers before opening.

> [!check]- Answer & Why
>
> 1. **You can't tell.** The average fixes the total for a given number of deliveries, but not how that total is split between them.
> 2. **Unknown in advance.** One is the most likely single count, but 0, 2 or more can easily happen. "1 in 10" describes what happens across very many tries.

---

### Concrete-to-Abstract Model

#### The concrete case: one week, two couriers

These are made-up records, in minutes.

| Courier | Mon | Tue | Wed | Thu | Fri | Sat | Sun | Total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 30 | 31 | 29 | 30 | 32 | 28 | 30 | 210 |
| B | 35 | 18 | 50 | 30 | 15 | 42 | 20 | 210 |

Both averages are $210 \div 7 = 30$ minutes.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img" aria-label="Line graph of two couriers over seven days (svg_diagram)">  
 <title>Same average, different spread (svg_diagram)</title>  
 <g font-family="sans-serif" font-size="13" fill="currentColor">  
 <text x="60" y="16">Minutes per delivery (svg_diagram)</text>  
 <line x1="60" y1="270" x2="620" y2="270" stroke="currentColor" />  
 <line x1="60" y1="30" x2="60" y2="270" stroke="currentColor" />  
 <text x="36" y="274">0</text><text x="30" y="234">10</text><text x="30" y="194">20</text><text x="30" y="154">30</text><text x="30" y="114">40</text><text x="30" y="74">50</text><text x="30" y="34">60</text>  
 <text x="68" y="290">Mon</text><text x="153" y="290">Tue</text><text x="238" y="290">Wed</text><text x="323" y="290">Thu</text><text x="410" y="290">Fri</text><text x="493" y="290">Sat</text><text x="578" y="290">Sun</text>  
 <line x1="60" y1="110" x2="620" y2="110" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="8 4" />  
 <text x="520" y="102">Promise: 40</text>  
 <line x1="60" y1="150" x2="620" y2="150" stroke="currentColor" stroke-dasharray="3 4" />  
 <text x="530" y="170">Average: 30</text>  
 <polyline points="80,150 165,146 250,154 335,150 420,142 505,158 590,150" fill="none" stroke="`#1f77b4`" stroke-width="3" />  
 <polyline points="80,130 165,198 250,70 335,150 420,210 505,102 590,190" fill="none" stroke="`#d55e00`" stroke-width="3" />  
 <g fill="`#1f77b4`"><circle cx="80" cy="150" r="5" /><circle cx="165" cy="146" r="5" /><circle cx="250" cy="154" r="5" /><circle cx="335" cy="150" r="5" /><circle cx="420" cy="142" r="5" /><circle cx="505" cy="158" r="5" /><circle cx="590" cy="150" r="5" /></g>  
 <g fill="`#d55e00`"><rect x="75" y="125" width="10" height="10" /><rect x="160" y="193" width="10" height="10" /><rect x="245" y="65" width="10" height="10" /><rect x="330" y="145" width="10" height="10" /><rect x="415" y="205" width="10" height="10" /><rect x="500" y="97" width="10" height="10" /><rect x="585" y="185" width="10" height="10" /></g>  
 <circle cx="180" cy="318" r="5" fill="`#1f77b4`" /><text x="192" y="323">Courier A</text>  
 <rect x="345" y="313" width="10" height="10" fill="`#d55e00`" /><text x="362" y="323">Courier B</text>  
 </g>  
</svg>

The average is one flat line. A stays close to it. B swings far above and below, and crosses the promise line twice.

#### Naming what you see

- **Average:** add all the values, then divide by how many there are. It is the equal share each day would get if the total were split evenly.
- **Median:** sort the values and take the middle one. With an even number of values, average the two middle ones.
- **Spread:** how far apart the values are. The simplest measure is the **range**, the largest value minus the smallest.

| Courier | Sorted values | Median | Range |
| --- | --- | --- | --- |
| A | 28, 29, 30, **30**, 30, 31, 32 | 30 | $32 - 28 = 4$ |
| B | 15, 18, 20, **30**, 35, 42, 50 | 30 | $50 - 15 = 35$ |

The averages match and the medians match. Only the range shows the difference here.

#### How often: fractions over the long run

B was late on 2 of 7 days. The **fraction** late is the number of late tries divided by all tries: $\frac{2}{7}$. A **percentage** is that fraction expressed out of 100, here about 29%.

One week is a short record. The **long-run fraction** is the value the fraction settles near after very many tries, *provided conditions stay the same*. Here is a made-up record for a courier whose long-run fraction is 10%:

| Deliveries counted | Late | Percentage late |
| --- | --- | --- |
| 10 | 0 | 0% |
| 100 | 13 | 13% |
| 1,000 | 92 | 9.2% |
| 10,000 | 1,008 | 10.08% |

Short records can sit far from 10%. Long ones tend to sit close to it.

#### The abstract pattern

```mermaid
flowchart TD
    R["A record of many values"] --> T["What is typical?"]
    R --> S["How far apart?"]
    R --> H["How often past a limit?"]
    T --> A["Average: total ÷ count"]
    T --> M["Median: middle of sorted list"]
    S --> G["Range: largest − smallest"]
    H --> F["Fraction: hits ÷ tries"]
    F --> E["Long-run fraction × tries = expected count"]
```

**The invariant (what always holds):** knowing the average tells you nothing definite about the range, or about how often a limit is crossed.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: summarise a record

Five laptop repairs took 4, 5, 5, 6 and 40 minutes each.

| Step | Work | Why |
| --- | --- | --- |
| 1. Total | $4+5+5+6+40 = 60$ | The average shares out the total. |
| 2. Average | $60 \div 5 = 12$ min | This is the time per repair if shared equally. |
| 3. Median | Middle of 4, 5, **5**, 6, 40 is 5 min | This shows the middle job, which one huge value barely moves. |
| 4. Range | $40 - 4 = 36$ min | This exposes the distance between best and worst. |
| 5. How often | Over 10 min: 1 of 5 = 20% | This counts the jobs that break a 10-minute limit. |

**Reading it:** a usual job takes about 5 minutes, but the average is 12 because of one long job. Use the average to estimate total time ($5 \times 12 = 60$). Using the median would give only 25 minutes and miss more than half the work.

> [!question] Faded Step 1  
> Six repairs took 9, 7, 45, 8, 11 and 10 minutes. The total is 90. Find the average, median, range, and percentage over 10 minutes.

> [!check]- Answer & Why
>
> - **Average:** $90 \div 6 = 15$ minutes.
> - **Median:** sorted, the list is 7, 8, **9, 10**, 11, 45. There are two middle values, so $(9+10) \div 2 = 9.5$ minutes.
> - **Range:** $45 - 7 = 38$ minutes.
> - **Over 10 minutes:** 2 of 6, about 33%.
>
> **Why they differ:** the 45 adds a lot to the total, raising the average. It counts as only one position in the sorted list, so the median stays near the other jobs. Sorting first matters: the middle of the unsorted list is meaningless.

#### Worked Example 2: build same average, different spread

**Goal:** make two sets of five values, each averaging 20.

1. **Find the required total.** Since average = total ÷ count, total = $20 \times 5 = 100$.
2. **Start with no spread:** 20, 20, 20, 20, 20.
3. **Move amounts between values.** Whatever you take from one, give to another. The total stays 100, so the average stays 20.

| Set | Values | Total | Average | Range |
| --- | --- | --- | --- | --- |
| Narrow | 19, 20, 20, 20, 21 | 100 | 20 | 2 |
| Wide | 5, 15, 20, 25, 35 | 100 | 20 | 30 |

> [!question] Faded Step 2  
> Build two sets of **four** values averaging 8. One needs a range of 2, the other a range of 12. For the wide set, start with 2, 6 and 10, then solve for the fourth value.

> [!check]- Answer & Why  
> The required total is $8 \times 4 = 32$.
>
> - **Wide:** $2 + 6 + 10 + x = 32$, so $x = 14$. The range is $14 - 2 = 12$.
> - **Narrow (one possibility):** 7, 8, 8, 9. The total is 32 and the range is 2.
>
> **Why it works:** fixing the average fixes only the total. You remain free to place the values close together or far apart.

#### Worked Example 3: read "3 in 100"

A printer spoils labels with a long-run fraction of 3 in 100, which is $0.03$ or 3%. How many spoiled labels should you plan for in 2,000?

$$
\text{expected count} = 0.03 \times 2000 = 60
$$

**Expected count** means the number you would get on average if you repeated the whole 2,000-label run many times. Plan for about 60, while knowing that a particular run might give 52 or 67.

> [!question] Faded Step 3  
> Over a long period, 4 in every 200 parcels arrive damaged. What percentage is this? What is the expected count in 1,500 parcels? In 25 parcels?

> [!check]- Answer & Why
>
> - **Percentage:** $4 \div 200 = 0.02 = 2\%$.
> - **In 1,500:** $0.02 \times 1500 = 30$ parcels.
> - **In 25:** $0.02 \times 25 = 0.5$ parcels.
>
> **Why half a parcel makes sense:** no single batch contains half a damaged parcel. It means that across many batches of 25, the damaged count averages one per two batches.

#### Misconception repair: "If the average looks fine, every day is fine"

**This is false.** Courier B averages 30 minutes, comfortably under 40, yet was late twice in seven days. The 15-minute Friday lowers the average, but it does nothing for the customer who waited 50 minutes on Wednesday.

**Repair:** when there is a limit, check the range and count how often values cross it.

#### Misconception repair: "1 in 10 means exactly one in every ten"

**This is false.** Here are 50 deliveries from a made-up record, in groups of ten:

| Group | 1 | 2 | 3 | 4 | 5 | All 50 |
| --- | --- | --- | --- | --- | --- | --- |
| Late | 0 | 2 | 1 | 0 | 2 | 5 |

The overall fraction is exactly 1 in 10, but only one group had exactly one late delivery.

Suppose every delivery has the same 1-in-10 chance and none affects another. Probability arithmetic (not needed for this course) then says that out of 100 groups of ten, you should expect roughly:

- **35** with no late delivery
- **39** with exactly one
- **26** with two or more

Under the same assumption, nine on-time deliveries do **not** make the tenth "due" to be late. Its chance is still 1 in 10.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Explain to a coworker why two records can have the same average while only one of them keeps breaking a time limit.

> [!check]- Answer & Why  
> The average depends only on the total and the count. Very short and very long times can balance to the same total as a set of middling times. A limit is applied to **each value separately**, so the long times break it even though short ones offset them in the average.
>
> A complete answer links all three: same total, different spread, limit checked one value at a time.

> [!question] Transfer: choose a supplier  
> A café uses the same amount of flour daily. It reorders when **5 days** of stock remain. Recent delivery times in days:
>
> - Supplier X: 4, 4, 3, 5, 4
> - Supplier Y: 2, 2, 3, 3, 10
>
> Compare average, median and range. Which supplier would you choose, and why?

> [!check]- Answer & Why
>
| Supplier | Average | Median | Range | Longer than 5 days |
| --- | --- | --- | --- | --- |
| X | 4 | 4 | 2 | 0 of 5 |
| Y | 4 | 3 | 8 | 1 of 5 |
>
> **Choose X, on this evidence.** Y looks faster by median, but its 10-day delivery would leave the café without flour for about 5 days. Stock stops at zero, and earlier quick deliveries do not replace the missing flour during the gap.
>
> **Limits of the answer:** five deliveries are a short record. X has already taken 5 days once, leaving no margin, so a 6-day delivery would also cause a shortage.

> [!question] Transfer: has the machine got worse?  
> A machine has jammed in 2 of every 100 cycles over a long period. Today it jammed 9 times in 300 cycles. An operator says, "It should be exactly 6, so something has changed." Evaluate this.

> [!check]- Answer & Why  
> The expected count is $0.02 \times 300 = 6$, but that is not a promise of exactly 6 each day. A single day with 9 is not surprising enough to show a change.
>
> Keep recording. If the fraction stays near 3% over many more cycles, that is much stronger evidence. Also check whether conditions changed, such as a new material, since the old long-run fraction assumes they stayed the same.

---

### Retention Anchors

**Core primitives**

| Idea | How to get it | What it tells you |
| --- | --- | --- |
| Average | total ÷ count | Equal share per item; rebuilds the total |
| Median | middle of the sorted list | The middle case |
| Range | largest − smallest | Distance between the extremes |
| Percentage | (hits ÷ tries) × 100 | How often, out of 100 |
| Expected count | long-run fraction × tries | What to plan around |

**Causal edges**

- Moving amounts from one value to another keeps the average but can change the range.
- A wider spread *can* push individual values past a limit while the average stays within it.
- More tries, under unchanged conditions, tend to bring the observed fraction closer to the long-run fraction.

**Boundary conditions**

- The range uses only two values, so it says nothing about how the rest are arranged.
- A short record can badly misstate how often something happens.
- If conditions change, the old long-run fraction may no longer apply.

**Carry forward:** whenever someone says "on average it's fine," ask "how far apart are the values, and how often do we cross the limit?" Next comes **The Coffee Counter Collapse**.

## Chapter 0 Synthesis: Warm-Up: Counting Things That Move

The chapter in one sentence: **follow the work, measure how fast it moves, track what piles up, and check how uneven it is.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    P["Path of work: item, steps, handoffs"] -->|"shows where items can wait"| S["Stock: the pile at one moment"]
    D["Demand: what was asked for"] -->|"arrives over time"| I["Inflow"]
    R["Rates: items per unit of time"] -->|"measure"| I
    R -->|"set what could leave"| O["Actual outflow"]
    I -->|"adds to"| S
    S -->|"with inflow, caps"| O
    O -->|"removes from"| S
    S -->|"tracked step by step"| U["Update rule: End = Start + In - Out"]
    U -->|"rows become points"| G["Graph: height is the pile, slope is net flow"]
    V["Typical, spread, how often"] -->|"describe uneven arrivals"| I
    V -->|"reveal pile-ups that averages hide"| S
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if mixed up |
| --- | --- | --- | --- |
| **Time per item** vs **rate** | You ask how long one item takes | You ask how many items per period | "4 minutes per order" becomes "4 orders per minute" |
| **Demand** vs **finished work** | You count what was asked for | You count what was completed | Unfinished work disappears from view |
| **Step** vs **handoff** | Something is done to the item | The item changes holder | Every action gets counted as a handoff |
| **Stock** vs **flow** | You count what is there now | You count what moves per period | A count gets subtracted from a rate |
| **Could leave** vs **did leave** | You state the limit | You update the pile | Unused time gets counted as finished work |
| **Graph height** vs **slope** | You ask how big the pile is | You ask whether it is growing | A high but falling pile looks like it is getting worse |
| **Average** vs **median** | You need to rebuild a total | You want the middle case | A few large values distort your idea of "typical" |
| **Average** vs **range** | You want the equal share | You want the gap between extremes | "Fine on average" hides busy periods |
| **Percentage** vs **expected count** | You describe how often, out of 100 | You plan for a number of tries | An expected count gets treated as a promise |

### Interleaved Practice Set

Decide which idea each question needs before you calculate.

> [!question] 1. The repair stall  
> One repairer takes 15 minutes per phone. At 9:00, 1 phone is waiting. New phones arrive as follows: 2 from 9 to 10, 7 from 10 to 11, and 5 from 11 to 12. A phone can be worked on in the same hour it arrives.
>
> How many phones are unfinished at noon? With no new arrivals, how long would it take to clear them?

> [!check]- Answer & Why  
> The pace is 60 ÷ 15 = **4 phones per hour**.
>
| Hour | Start | In | Out | End |
| --- | --- | --- | --- | --- |
| 9–10 | 1 | 2 | 3 | 0 |
| 10–11 | 0 | 7 | 4 | 3 |
| 11–12 | 3 | 5 | 4 | 4 |
>
> **4 phones** are unfinished, needing 4 × 15 = **60 minutes**.
>
> The shortcut 1 + 14 − 12 = 3 is wrong. In the first hour there were only 3 phones to repair, and the spare capacity could not be saved for later.

> [!question] 2. The laundry shop  
> An attendant tags each bag (2 minutes per bag) and passes it to an operator. The operator washes and then dries it (treat this as a steady 4 bags per hour). A folder then takes it and folds it (5 minutes per bag). Bags arrive at 5 per hour.
>
> a) From the attendant to the end of folding, how many steps and handoffs are there?  
> b) Where does a pile grow, and by how much over 8 hours?  
> c) The owner offers to train the folder to take 3 minutes per bag. Will more bags get finished?

> [!check]- Answer & Why  
> a) **4 steps** (tag, wash, dry, fold) and **2 handoffs** (attendant to operator, operator to folder). Washing to drying is a new step with the same holder.
>
> b) Tagging can do 30 per hour, so bags pass quickly to washing, which does only 4. The pile before washing grows by 5 − 4 = 1 bag per hour, or **8 bags** in 8 hours.
>
> c) **No.** Folding already handles 12 per hour but receives at most 4. Raising it to 20 per hour leaves the flow into folding unchanged.

> [!question] 3. The car wash  
> The wash takes 2 minutes per car, one car at a time. No cars are there at the start. Arrivals in five 10-minute blocks are 6, 9, 7, 5 and 2.
>
> When is the pile of unfinished cars biggest? Is it biggest when arrivals are highest? What does the graph do in the fourth block?

> [!check]- Answer & Why  
> The wash can finish 5 cars per 10 minutes.
>
| Block | In | Out | Unfinished at end |
| --- | --- | --- | --- |
| 1 | 6 | 5 | 1 |
| 2 | 9 | 5 | 5 |
| 3 | 7 | 5 | 7 |
| 4 | 5 | 5 | 7 |
| 5 | 2 | 5 | 4 |
>
> The pile peaks at **7 cars**, at the end of blocks 3 and 4. Arrivals peaked earlier, in block 2. The pile kept growing in block 3 because arrivals, although falling, still beat departures.
>
> In block 4 the line is **flat**. The wash is busy, with 5 cars in and 5 out.

> [!question] 4. Two pharmacy counters  
> Each counter can serve 10 customers per hour. Each starts with nobody waiting. Arrivals over six hours are:
>
> - Counter A: 8, 9, 8, 7, 9, 7
> - Counter B: 3, 4, 14, 15, 7, 5
>
> Compare the average, median and range. Which counter builds a line, and how large does it get?

> [!check]- Answer & Why
>
| Measure | A | B |
| --- | --- | --- |
| Average | 48 ÷ 6 = 8 | 48 ÷ 6 = 8 |
| Median | 8 | (5 + 7) ÷ 2 = 6 |
| Range | 2 | 12 |
>
> With six values, the median is halfway between the third and fourth in sorted order.
>
> A never exceeds 10, so no line carries over. B's line at the end of each hour is 0, 0, 4, **9**, 6, 1. Arrivals exceeded the limit in 2 of 6 hours (about 33%), but people were still waiting after 4 of the hours (about 67%). A pile can outlast the rush that caused it.

### Novel Transfer Challenge

> [!question] The bike-share station  
> A station has **10 docks** and starts with **5 bikes**. In each half hour, assume all returns happen first and then all pickups. A rider who finds every dock full rides elsewhere. A rider who finds no bike walks away.
>
| Half hour | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Riders wanting to return | 1 | 2 | 8 | 6 | 1 | 0 |
| Riders wanting a bike | 4 | 5 | 1 | 0 | 6 | 6 |
>
> The manager says: "We average 3 returns and under 4 pickups per half hour. With 5 bikes and 10 docks, we're fine."
>
> a) How many riders are turned away, and why?  
> b) In what percentage of half hours is someone turned away?  
> c) Would 4 extra docks help only the riders returning bikes?

> [!check]- Answer & Why  
> There are now **two limits**: the station cannot hold fewer than 0 bikes or more than 10. Use only actual returns and actual pickups.
>
| Half hour | Start | Actual in | Actual out | End | Turned away |
| --- | --- | --- | --- | --- | --- |
| 1 | 5 | 1 | 4 | 2 | none |
| 2 | 2 | 2 | 4 | 0 | 1 wanting a bike |
| 3 | 0 | 8 | 1 | 7 | none |
| 4 | 7 | 3 | 0 | 10 | 3 returning |
| 5 | 10 | 0 | 6 | 4 | 1 returning |
| 6 | 4 | 0 | 4 | 0 | 2 wanting a bike |
>
> a) **7 riders**: 3 found no bike and 4 found no dock. Check the table: 5 + 14 − 19 = 0.
>
> b) 4 of 6 half hours, about **67%**. This is one short record, so it may not show the long-run frequency.
>
> c) **No.** With 14 docks, the station keeps the bikes it would have refused. The half hours end at 2, 0, 7, 13, 8 and 2 bikes, and only **1 rider** (in half hour 2) is turned away. Refusing returns early had caused a bike shortage later.
>
> The manager's averages were correct but left out the timing, the spread and both limits.

**Before moving on,** try saying this from memory: *name the item and its path, match the units, apply the limits row by row, then ask how uneven the arrivals are.*


# When Lines Explode

## The Coffee Counter Collapse

## The Coffee Counter Collapse

### Advance Organizer

It is 8:07 at a coffee counter. The line reaches the door, the barista has not paused once, and a manager mutters, "She needs to speed up." By the end of this unit you will be able to test that claim with a small table, and to say what the line will do next.

**Goal.** Write and trace a minute-by-minute rule for line length, then predict whether a line **clears**, **holds** or **grows**.

**Three new terms**

| Term | Plain meaning | Symbol | Unit at our counter |
| --- | --- | --- | --- |
| **Arrival rate** | How many customers show up in each unit of time | $a$ | customers per minute |
| **Service capacity** | The *most* customers the counter can finish in each unit of time when people are waiting | $c$ | customers per minute |
| **Queue backlog** | Customers who have arrived and are not yet finished (the "line length" here) | $Q$ | customers |

**What you already know that we will use**

- **Rates:** "seconds per drink" can be flipped into "drinks per minute".
- **Steps and demand:** each customer's order is a work item, and demand is the work asking to be done.
- **Stocks and flows:** something that piles up (a stock) changes only through what flows in and what flows out, and here the line is the stock.
- **Update rules:** the ending value of one time step becomes the starting value of the next.
- **Graphs over time:** height shows how much there is, and steepness shows how fast it is changing.

**When this procedure applies:** work shows up over time, waits if it cannot be handled yet, and leaves once handled. Customers, support tickets and parcels awaiting packing all fit.

> [!question] Entry Prediction  
> At 8:00 nobody is waiting. One barista, working flat out, finishes one customer every 30 seconds. For 10 minutes, 3 customers arrive each minute. After 8:10, only 1 arrives each minute.
>
> Commit to an answer before reading on:
>
> 1. How many people are in line at 8:10?
> 2. When is the line gone?
> 3. Is the barista working slowly?

> [!check]- Answer & Why
>
> 1. **10 people.** She can finish 2 per minute while 3 arrive, so 1 extra person is left over each minute, for 10 minutes.
> 2. **8:20, not 8:10.** The end of the rush stops the line from growing, but the 10 people are still standing there. With 1 arriving and 2 served each minute, the line loses 1 person per minute.
> 3. **No.** She finishes 2 per minute, which is her full rate, during the whole time the line is building.

### Conceptual Why + Worked Example

#### Why the method works

A line is a stock. People flow in by arriving and flow out by being served. So its length now depends on two things: how long it was a moment ago, and what flowed in and out since.

```mermaid
flowchart LR
    A["Customers arrive<br/>arrival rate a"] -->|"adds to the line"| Q["Line<br/>queue backlog Q"]
    Q -->|"leaves the line"| S["Customers served<br/>at most c per minute"]
    Q -.->|"carried into the next minute"| Q
```

#### Step 1: Put both sides in the same units

The barista is described in *seconds per customer*, but arrivals are in *customers per minute*. You can only subtract rates that share a unit.

$$
c = \frac{60 \text{ seconds per minute}}{30 \text{ seconds per customer}} = 2 \text{ customers per minute}
$$

#### Step 2: Walk through the first minutes as people

*Why: seeing actual people move makes the rule obvious before it becomes symbols.*

- **Minute 1:** nobody is waiting, 3 arrive, 2 are served. **1 remains.**
- **Minute 2:** that 1 is still there, 3 more arrive (4 to serve), 2 are served. **2 remain.**
- **Minute 3:** 2 waiting plus 3 new makes 5, and 2 are served. **3 remain.**

#### Step 3: Organize it as a table

*Why: each row starts where the previous row ended, so nobody gets lost or counted twice.* Minute 1 means 8:00 to 8:01.

| Minute | Line at start | Arrive | Served | Line at end |
| --- | --- | --- | --- | --- |
| 1 | 0 | 3 | 2 | **1** |
| 2 | 1 | 3 | 2 | **2** |
| 3 | 2 | 3 | 2 | **3** |
| … | … | 3 | 2 | +1 each minute |
| 10 | 9 | 3 | 2 | **10** |
| 11 | 10 | **1** | 2 | **9** |
| 12 | 9 | 1 | 2 | **8** |
| … | … | 1 | 2 | −1 each minute |
| 20 | 1 | 1 | 2 | **0** |
| 21 | 0 | 1 | **1** | **0** |

Look at minute 21. The barista *could* serve 2, but only 1 person is there to be served. **Capacity is what can be done. "Served" is what actually gets done.**

#### Step 4: Write the rule

*Why: one line of math now replaces the whole story and works for any counter.*

$$
Q_{\text{end}} = \max(0,\; Q_{\text{start}} + a - c)
$$

Here $\max(0, \ldots)$ means "use the result, but if it is below zero, write 0". A line cannot contain negative people. The quantity $a - c$ is the **net flow**: the change in the line each minute, as long as the zero limit does not step in.

#### Step 5: Draw it

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 300" role="img" aria-label="Line length rises from 0 at 8:00 to 10 at 8:10, then falls to 0 at 8:20 and stays there.">  
<title>Line length over time (svg_diagram)</title>  
<text x="60" y="20" font-size="14" font-weight="bold" fill="currentColor">Line length over time (svg_diagram)</text>  
<rect x="60" y="50" width="200" height="200" fill="`#e8a33d`" fill-opacity="0.18" />  
<line x1="60" y1="250" x2="510" y2="250" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="40" x2="60" y2="250" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="50" x2="260" y2="50" stroke="currentColor" stroke-opacity="0.3" stroke-dasharray="4 4" />  
<line x1="60" y1="150" x2="500" y2="150" stroke="currentColor" stroke-opacity="0.2" stroke-dasharray="4 4" />  
<polyline points="60,250 260,50 460,250 500,250" fill="none" stroke="`#2f80ed`" stroke-width="3" />  
<circle cx="260" cy="50" r="5" fill="`#2f80ed`" />  
<circle cx="460" cy="250" r="5" fill="`#2f80ed`" />  
<g font-size="12" fill="currentColor">  
<text x="50" y="254" text-anchor="end">0</text>  
<text x="50" y="154" text-anchor="end">5</text>  
<text x="50" y="54" text-anchor="end">10</text>  
<text x="60" y="268" text-anchor="middle">8:00</text>  
<text x="160" y="268" text-anchor="middle">8:05</text>  
<text x="260" y="268" text-anchor="middle">8:10</text>  
<text x="360" y="268" text-anchor="middle">8:15</text>  
<text x="460" y="268" text-anchor="middle">8:20</text>  
<text x="70" y="75">Rush: 3 arrive,</text>  
<text x="70" y="91">2 served per minute</text>  
<text x="372" y="100">After: 1 arrives,</text>  
<text x="372" y="116">2 served per minute</text>  
<text x="270" y="46">Rush ends: 10 in line</text>  
<text x="466" y="236">Line empty</text>  
<text x="285" y="290" text-anchor="middle">Clock time</text>  
<text x="18" y="150" text-anchor="middle" transform="rotate(-90 18 150)">People in line</text>  
</g>  
</svg>

The peak of the graph is at the moment the rush ends. That is when the line stops growing, and also when it is longest.

#### Step 6: Read the verdict

| Compare | What the line does |
| --- | --- |
| $a > c$ | **Grows** by $a - c$ each minute. The rule sets no upper limit while this lasts. |
| $a = c$ | **Holds** at its current length, whether that is 0 or 50. |
| $a < c$ | **Clears**: shrinks by up to $c - a$ each minute until it reaches 0. |

**About the manager's claim.** A long line shows that arrivals have exceeded what was served *at some point*. It does not, by itself, show why. A slow barista can cause a line, and so can a full-speed barista facing a rush. To tell them apart, count how many she finishes per minute *while people are waiting*, and compare that with the rate expected of her.

### Faded Example

A faster barista takes **20 seconds** per customer. At the start, **2 people** are already waiting. For 6 minutes, 5 arrive each minute. After that, 1 arrives each minute.

> [!question] Fill the gaps  
> **(A)** Service capacity: $c =$ ______ customers per minute.
>
> **(B)** Complete the table.
>
| Minute | Line at start | Arrive | Served | Line at end |
| --- | --- | --- | --- | --- |
| 1 | 2 | 5 | 3 | 4 |
| 2 | 4 | 5 | 3 | ___ |
| 6 | ___ | 5 | 3 | ___ |
| 7 | ___ | 1 | ___ | ___ |
| 13 | ___ | 1 | ___ | ___ |
>
> **(C)** Label minutes 1 to 6 and minutes 7 to 13 as *grows*, *holds* or *clears*.

> [!check]- Answer & Why  
> **(A)** $c = 60 / 20 = 3$ customers per minute. Flipping "seconds per customer" gives a rate you can compare with arrivals.
>
> **(B)**
>
| Minute | Line at start | Arrive | Served | Line at end |
| --- | --- | --- | --- | --- |
| 2 | 4 | 5 | 3 | **6** |
| 6 | **12** | 5 | 3 | **14** |
| 7 | **14** | 1 | **3** | **12** |
| 13 | **2** | 1 | **3** | **0** |
>
> The line starts at 2, not 0, and gains $5 - 3 = 2$ per minute, so after 6 minutes it is $2 + 6 \times 2 = 14$. It then loses $3 - 1 = 2$ per minute, which takes 7 minutes.
>
> In minute 7, only 1 person arrives but **3** are served, because 14 people were already waiting. "Served" is limited by everyone available, not only by new arrivals.
>
> **(C)** Minutes 1 to 6 **grow** ($5 > 3$). Minutes 7 to 13 **clear** ($1 < 3$). The 6-minute rush leaves a line that lasts 7 more minutes.

### Boundary Conditions & Failure Modes

The rule is only as good as its assumptions. Check these before trusting a prediction.

#### 1. Rates that change

If arrivals or capacity change (a shift change, a break, a second barista), use that minute's values of $a$ and $c$. Do not stretch one rate across the whole morning.

#### 2. The shortcut hits zero

"Change per minute × number of minutes" works only while the rates stay the same and the line does not run out. A line of 6 shrinking by 2 per minute for 5 minutes is **not** $6 - 10 = -4$. It reaches 0 after 3 minutes and stays there.

#### 3. People give up

If some customers walk out, that is a second outflow:

$$
Q_{\text{end}} = \max(0,\; Q_{\text{start}} + a - c - \text{number who leave unserved})
$$

A line can then level off even though the counter never caught up. A steady line may be hiding lost customers.

#### 4. People arrive in clumps

Suppose $c = 2$ and arrivals *average* 1.5 per minute. Using the average predicts no line. But watch what happens if the actual counts are 6, 0, 0, 0:

| Minute | Line at start | Arrive | Line at end |
| --- | --- | --- | --- |
| 1 | 0 | 6 | 4 |
| 2 | 4 | 0 | 2 |
| 3 | 2 | 0 | 0 |
| 4 | 0 | 0 | 0 |

When you have actual minute-by-minute counts, feed those into the table.

#### 5. Fractions of a person

A rate of 1.5 per minute can produce "0.5 people in line". Either read that as an approximation or use a longer time step, such as 2 minutes with 3 served. Convert **both** rates to the new step.

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back.

> [!question] Problem: The three-phase morning  
> A barista takes **40 seconds** per customer. Nobody is waiting at the start. Customers arrive at:
>
> - 2 per minute for the first 12 minutes,
> - then 1.5 per minute for the next 10 minutes,
> - then 1 per minute from then on.
>
> 1. Choose a time step that keeps the counts as whole people, and write the rule.
> 2. Label each phase *grows*, *holds* or *clears*, and give the line length at the end of the first two phases.
> 3. At what minute is the line first empty?
> 4. At minute 20, a supervisor says, "The line isn't moving down, so the barista is slacking." Respond.

> [!check]- Answer & Why
>
> 1. $c = 60/40 = 1.5$ per minute. A **2-minute step** gives 3 served per step, with arrivals of 4, then 3, then 2. The rule is $Q_{\text{end}} = \max(0, Q_{\text{start}} + \text{arrivals} - 3)$.
> 2. **Phase 1 grows:** +1 per step for 6 steps, ending at **6**. **Phase 2 holds:** arrivals equal capacity, so it ends at **6**. **Phase 3 clears:** −1 per step.
> 3. Six people need 6 steps, or 12 minutes, after minute 22. The line is empty at **minute 34**.
> 4. She is serving 3 every 2 minutes, which is her full capacity. The line is flat because arrivals equal that capacity. Nothing removes the 6 people left over from phase 1 until arrivals fall below capacity or capacity rises.

> [!question] Transfer: The help desk after a software update  
> A support team can close **40 tickets per day** at full effort. Normally 35 arrive per day and no tickets are left over. A software update pushes arrivals to **70 per day for 5 days**, after which they return to 35.
>
> A manager says, "The surge ends Friday, so we'll be back to normal on Monday."
>
> 1. Is the manager right? Show the numbers.
> 2. Temporary help could raise capacity to 50 per day, starting right after the surge. What changes?
> 3. What happens without help if normal arrivals settle at 40 instead of 35?

> [!check]- Answer & Why
>
> 1. **No.** The backlog grows by $70 - 40 = 30$ per day, reaching $5 \times 30 = 150$ tickets. Afterward it shrinks by only $40 - 35 = 5$ per day, so it needs $150 / 5 = 30$ working days. The end of the surge stops the growth but removes none of the 150.
> 2. It shrinks by $50 - 35 = 15$ per day and clears in $150 / 15 = 10$ working days, assuming the helpers really deliver 10 extra closes per day. Training time or mistakes would lower that.
> 3. Arrivals equal capacity, so the backlog **holds at 150**. The team can work at full effort every day and never reduce it.
>
> The structure matches the coffee counter: tickets replace customers and days replace minutes.

### Retention Anchors

**Decision triggers**

| When you see… | Do this |
| --- | --- |
| A long or growing line | Get $a$ and $c$ in the same units before judging anyone |
| "Seconds (or hours) per item" | Flip it into items per unit of time |
| "The rush is over" | Ask how big the line is now and whether $c$ exceeds $a$ |
| A line that stays flat | Check whether arrivals equal capacity, or people are giving up |

**Invariants (true in every row)**

- Line at end = line at start + arrivals − served (and − walkouts, if any).
- Served is never more than capacity, and never more than the number of people there.
- The line is never below zero.

**Common error traps**

- **"Long line, so slow staff."** Line length is a pile built up over time. Staff speed has to be checked directly.
- **"Rush over, so line gone."** The line remains until later service removes it.
- **"Arrivals equal capacity, so we're fine."** An existing line will stay exactly as long as it is.
- **Using what was served as capacity.** When few people arrive, the number served is low even if the counter could do more.

## Why Nearly-Full Systems Stop Recovering

## Why Nearly-Full Systems Stop Recovering

### Advance Organizer

You are in **Chapter 1, When Lines Explode**. The Coffee Counter Collapse showed that a line is a pile that grows when people arrive faster than they can be served.

This unit asks a harder question. Suppose the counter *can* serve faster than people arrive, but something dumps extra people into the line. **How long until things are back to normal?**

This matters for any pile of unfinished work, such as support tickets, lab samples, repair jobs or project tasks.

Two earlier ideas help here:

- A single typical value does not describe every moment (Typical, Spread and How Often).
- One equation can be rearranged to find whichever quantity is unknown.

> [!question] Entry Prediction  
> Two coffee counters can each serve **2 customers per minute**. On an ordinary day, Counter A is **70% busy** and Counter B is **95% busy**. A tour bus drops **12 extra customers** at each.
>
> How much longer will B take than A to clear those extra people?
>
> (a) About the same (b) About 1.4 times as long (c) About 2 times as long (d) About 6 times as long
>
> Write down your choice and your reason before reading on.

> [!check]- Answer & Why  
> **(d), 6 times as long:** 120 minutes against 20 minutes.
>
> It is tempting to compare 95 with 70 and answer (b). But the line shrinks only by using the capacity **left over** after ordinary customers are served. That leftover is 30% at A and 5% at B, and 30 is six times 5.

### Intuition to Formalism (Concreteness Fading)

#### Start with a road

Picture two one-lane roads. On each, one driver taps the brakes for a moment.

On the **road with gaps**, the car behind has room to slow a little and recover. The disturbance dies out.

On the **packed road**, there is no room. Each driver must brake, often harder than the one ahead. A stop-and-go jam spreads backward and can last long after the original driver has gone. Past a certain level of crowding, a fuller road lets *fewer* cars pass per minute.

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![Top road: widely spaced cars, one braking, with the gap behind absorbing the slowdown. Bottom road: tightly packed cars, one braking, with brake lights spreading backward through the queue behind it.](Attachments/ch01_it02_v1.jpg)
*The same brake tap fades where there is room and lingers where there is none.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

**How the picture maps to work:** the brake tap is a brief surprise, such as the tour bus. The gaps are your unused ability to absorb it. The lasting jam is a backlog that will not go away.

**Where the analogy breaks:** on a road, crowding itself slows everyone down, so the road's ability to move cars drops. At our coffee counter, we assume the barista still serves 2 per minute however long the line gets. Also, a road gap is a *distance*, while the counter's room to absorb is a *rate*.

#### Now count it at the counter

To keep the counting clean, assume until told otherwise that:

- ordinary customers arrive at a perfectly even pace,
- nobody gives up and leaves, and
- the barista's capacity stays at 2 per minute.

Half-customers in a calculation are just averages from this smooth-flow model.

Three new terms:

- **Utilization** is the share of your capacity that ordinary demand uses over the long run. "70% busy" means 1.4 arrivals per minute against a capacity of 2.
- **Spare capacity** is the part of capacity that ordinary arrivals do not use. Here it is 2 − 1.4 = 0.6 customers per minute.
- **Recovery time** is how long it takes to clear the extra backlog after a disturbance.

The extra backlog right after the bus is 12 at both counters.

| Minutes after the bus | A: 70% busy (1.4 arrive per min) | B: 95% busy (1.9 arrive per min) |
| --- | --- | --- |
| 0 | 12 | 12 |
| 5 | 9 | 11.5 |
| 10 | 6 | 11 |
| 15 | 3 | 10.5 |
| 20 | **0** | 10 |
| 60 | 0 | 6 |
| 100 | 0 | 2 |
| 120 | 0 | **0** |

Both baristas are flat out while a line exists. "70% busy" and "95% busy" describe their *ordinary* long-run load, not these recovery minutes.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" font-family="sans-serif" font-size="14">  
<title>Extra backlog draining after the same bus at 70% and 95% busy (svg_diagram)</title>  
<line x1="70" y1="300" x2="620" y2="300" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="300" x2="70" y2="40" stroke="currentColor" stroke-width="1.5" />  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="320">0</text>  
<text x="160" y="320">20</text>  
<text x="250" y="320">40</text>  
<text x="340" y="320">60</text>  
<text x="430" y="320">80</text>  
<text x="520" y="320">100</text>  
<text x="610" y="320">120</text>  
<text x="55" y="305">0</text>  
<text x="55" y="225">4</text>  
<text x="55" y="145">8</text>  
<text x="55" y="65">12</text>  
<text x="340" y="348">Minutes after the bus</text>  
<text x="24" y="180" transform="rotate(-90 24 180)">Extra people backed up</text>  
<text x="345" y="28">Same bus, different drain speed (svg_diagram)</text>  
</g>  
<polyline points="70,60 160,300 610,300" fill="none" stroke="`#2b8cbe`" stroke-width="4" />  
<line x1="70" y1="60" x2="610" y2="300" stroke="`#e6550d`" stroke-width="4" stroke-dasharray="10 6" />  
<text x="175" y="280" fill="currentColor">70% busy (solid): clear at minute 20</text>  
<text x="330" y="150" fill="currentColor">95% busy (dashed): clear at minute 120</text>  
</svg>

The **height** of each line is the backlog (a level). Its **steepness** is how fast the backlog drains (a rate), and that rate equals the spare capacity.

#### The invariant rule

Read the table as an update rule. Each minute, the backlog falls by (capacity − arrivals), and it can never drop below zero. So after $t$ minutes, until it hits zero:

$$
\text{backlog left} = \text{starting backlog} - (\text{capacity} - \text{arrival rate}) \times t
$$

Set the backlog left to 0 and solve for $t$:

$$
\boxed{\text{Recovery time} = \frac{\text{backlog}}{\text{capacity} - \text{arrival rate}}}
$$

The other two definitions are:

$$
\text{Utilization} = \frac{\text{arrival rate}}{\text{capacity}} \qquad \text{Spare capacity} = \text{capacity} - \text{arrival rate}
$$

#### Worked example: Counter B

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find ordinary arrivals | $0.95 \times 2 = 1.9$ per min | These people keep coming during recovery. |
| 2. Find spare capacity | $2 - 1.9 = 0.1$ per min | Only this part can shrink the old line. |
| 3. Divide the backlog by it | $12 \div 0.1 = 120$ min | 12 people must leave at a net 0.1 per minute. |
| 4. Check the units | people ÷ (people/min) = min | A time question needs a time answer. |

#### Faded example: your turn

> [!question] The bike shop  
> A repair shop can fix **10 bikes per day**. Normally **8 per day** arrive. A storm adds **12 extra bikes** at once.
>
> 1. Utilization is $8 \div 10 = 80\%$.
> 2. Spare capacity is ______.
> 3. Recovery time is ______.
> 4. If ordinary arrivals were 9.5 per day, recovery time would be ______.

> [!check]- Answer & Why  
> 2. $10 - 8 = 2$ bikes per day. The 8 ordinary bikes use up the rest.  
> 3. $12 \div 2 = 6$ days.  
> 4. Spare capacity is $10 - 9.5 = 0.5$, so recovery takes $12 \div 0.5 = 24$ days.
>
> Arrivals rose by less than 20%, but recovery took **4 times** as long, because spare capacity fell to a quarter of what it was.

### First-Principles Mechanism & Misconceptions

#### Why newcomers matter

At Counter B, the barista serves 2 people in a minute. During that minute, 1.9 more join. The line is shorter by only 0.1. Nearly all the effort goes into **not falling further behind**.

This is the stock-and-flow idea from What Piles Up: the backlog is the water in a tub, arrivals are the tap, and service is the drain. The water level falls only as fast as the drain *exceeds* the tap.

```mermaid
flowchart LR
    A["Arrival rate rises"] --> U["Utilization rises"]
    U --> S["Spare capacity shrinks"]
    S --> D["Backlog drains more slowly"]
    B["Bigger disturbance"] --> Q["Bigger backlog"]
    D --> R["Longer recovery time"]
    Q --> R
    R --> N["More chance the next surprise arrives before recovery"]
```

#### Misconception 1: "100% busy is the ideal"

> [!question] Predict  
> Counter C's ordinary arrivals are exactly 2 per minute, matching capacity. No one is ever waiting and the barista never pauses. The bus drops 12 people. What happens to the line over the next day?

> [!check]- Answer & Why  
> **It stays 12 people longer than before, for as long as these rates hold.** Spare capacity is $2 - 2 = 0$, so nothing drains the extra backlog. A second bus would make it 24.
>
> **Why the belief is tempting:** a barista who never pauses looks like money well spent.
>
> **Repair:** the unused share of capacity is what clears up after surprises. At 100%, every disturbance leaves a permanent mark. Spare capacity does cost money, so the right amount depends on how costly slow recovery is. No single percentage is right for every system.

#### Misconception 2: "90% to 95% is only a little worse"

> [!question] Predict  
> With the same 12-person bus, recovery takes 60 minutes at 90% busy. What does it take at 95%: about 63, 75 or 120 minutes?

> [!check]- Answer & Why  
> **120 minutes.** Busyness rose by 5 points, but spare capacity was **cut in half**, from 0.2 to 0.1 per minute. Half the drain speed means twice the time.
>
> **Repair:** near full load, watch what is *left over*, not how busy you are.

Here is the same 12-person bus across a range of loads (capacity 2 per minute):

| Utilization | Spare capacity (per min) | Recovery time |
| --- | --- | --- |
| 50% | 1.0 | 12 min |
| 70% | 0.6 | 20 min |
| 80% | 0.4 | 30 min |
| 90% | 0.2 | 60 min |
| 95% | 0.1 | 120 min |
| 99% | 0.02 | 600 min |
| 100% | 0 | never |

#### Why recovery can stop altogether

Now let a bus of 12 arrive **every hour**.

- **Counter A** clears each bus in 20 minutes and is back to normal before the next one.
- **Counter B** removes only 6 extra people per hour. Just after each bus, its extra backlog is 12, then 18, then 24, then 30.

The buses add an average of 0.2 arrivals per minute. That fits inside A's spare 0.6 but not inside B's spare 0.1. Counting the buses, B's true demand is 2.1 per minute, which is more than it can serve. A system that looked "95% busy" between surprises was overloaded once they were included.

#### Turning the equation around

To find the highest ordinary arrival rate that still meets a recovery target, rearrange:

$$
\text{arrival rate} = \text{capacity} - \frac{\text{backlog}}{\text{target time}}
$$

To clear the 12-person bus within 30 minutes: $2 - 12 \div 30 = 1.6$ per minute, which is 80% utilization.

#### Where the rule stops working

- **Arrivals at or above capacity:** there is no recovery time. Do not report a negative answer or divide by zero.
- **People leave the line:** it may shrink faster than predicted, but some demand was lost rather than served.
- **Capacity changes:** if a long line slows the server, as crowding does on a road, recovery takes longer than calculated.
- **Uneven arrivals:** real customers do not arrive like a metronome. The next unit examines what that changes.

### Contrasting Cases

| Case | Numbers | Result | What to notice |
| --- | --- | --- | --- |
| Help desk, 90% busy | Capacity 40/day, arrivals 36, backlog 20 | $20 \div 4 = 5$ days | The baseline |
| Help desk, 95% busy | Capacity 40/day, arrivals 38, backlog 20 | $20 \div 2 = 10$ days | Half the spare, double the time |
| Small warehouse, 95% busy | Capacity 100/hour, arrivals 95, backlog 200 | $200 \div 5 = 40$ hours | Spare is 5 orders per hour |
| Large warehouse, 95% busy | Capacity 1,000/hour, arrivals 950, backlog 200 | $200 \div 50 = 4$ hours | Same percentage, 10 times the spare |
| **Non-example:** overloaded desk | Capacity 40/day, arrivals 44 | No recovery; grows 4/day | This is collapse, not slow recovery |

The warehouses show that **utilization alone does not give recovery time**. You also need the backlog and the spare capacity in real units.

**A rush that lasts is different from a bus.** Suppose 1 extra customer per minute arrives for 20 minutes, starting with no line:

| Ordinary load | Backlog built during the rush | Recovery after the rush |
| --- | --- | --- |
| 70% | $(2.4 - 2) \times 20 = 8$ | $8 \div 0.6 \approx 13$ min |
| 95% | $(2.9 - 2) \times 20 = 18$ | $18 \div 0.1 = 180$ min |

The busier counter is hit twice: it **builds a bigger backlog** and then **drains it more slowly**.

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Why do we divide the backlog by (capacity − arrival rate), and not by capacity?

> [!check]- Answer & Why  
> New work keeps arriving while the old backlog is being cleared. Part of capacity only offsets those newcomers, so only the remainder reduces the backlog. Dividing by capacity alone would be right only if arrivals stopped completely.

> [!question] 2. Discrimination  
> Each team has 10 extra tasks. Team X can do 5 per day and is 80% busy. Team Y can do 50 per day and is 90% busy. Which recovers first?

> [!check]- Answer & Why  
> **Team Y**, even though it is busier.
>
> - X: arrivals are 4 per day, spare capacity is 1, so recovery takes 10 days.
> - Y: arrivals are 45 per day, spare capacity is 5, so recovery takes 2 days.
>
> Convert percentages into spare units per day before comparing systems of different sizes.

> [!question] 3. Novel transfer  
> A testing lab can process 120 samples per day, and 108 normally arrive. A freezer fault leaves 96 extra samples waiting. A manager says, "We're only 90% busy, so we'll catch up quickly."
>
> How long will it take? What capacity would clear the backlog in 4 days?

> [!check]- Answer & Why  
> Spare capacity is $120 - 108 = 12$ per day, so recovery takes $96 \div 12 = 8$ days.
>
> For 4 days, spare capacity must be $96 \div 4 = 24$ per day, so capacity must be $108 + 24 = 132$.
>
> A **10% increase in capacity halves recovery time**, because it doubles spare capacity. Reducing ordinary arrivals to 96 per day for those 4 days would do the same.

> [!question] 4. Spiral link: stocks and flows  
> A backlog graph falls steadily from 30 jobs to 18 jobs over 3 hours. Meanwhile, 16 new jobs arrive each hour. Find the capacity, the ordinary utilization and the remaining recovery time. Assume 16 per hour is the ordinary arrival rate and the server stays busy while jobs wait.

> [!check]- Answer & Why
>
> - The stock falls by $12 \div 3 = 4$ jobs per hour. This is the net flow.
> - Outflow is inflow plus that drop: $16 + 4 = 20$ jobs per hour, which is the capacity.
> - Ordinary utilization is $16 \div 20 = 80\%$.
> - Remaining recovery time is $18 \div 4 = 4.5$ hours.
>
> The graph's height tells you how much is waiting. Its steepness tells you the spare capacity in action.

### Retention Anchors

**Primitives**

- **Utilization** = arrival rate ÷ capacity, over ordinary long-run conditions.
- **Spare capacity** = capacity − arrival rate.
- **Recovery time** = backlog ÷ spare capacity, valid when spare capacity is above zero and both rates stay steady.

**Causal edges**

- Higher arrivals with fixed capacity → less spare capacity → slower drain → longer recovery.
- Halve the spare capacity → double the recovery time for the same backlog.
- Repeated surprises that exceed spare capacity → backlog that keeps climbing.

**Refuted misconceptions**

- ~~100% busy is ideal.~~ At 100%, extra backlog never drains.
- ~~90% to 95% is a small step.~~ It halves spare capacity and doubles recovery time.

**One question to carry into any operation:** "After a surprise, how much capacity is actually left to clean it up?"

## Same Average, Longer Line

## Same Average, Longer Line

### Advance Organizer

At the coffee counter (*The Coffee Counter Collapse*), a line built up when orders came in faster than they could be made. In *Why Nearly-Full Systems Stop Recovering*, you saw that a system with little spare capacity takes a long time to clear a backlog.

This unit tackles a puzzle those ideas leave open: **why does a line appear when, on average, there is enough capacity?**

The answer lies in **spread**, meaning how far individual values differ from one another. An average hides it. Two days can share an average and feel completely different to the people in line.

> [!question] Entry Prediction  
> A coffee counter can make **3 drinks per minute**. Two rushes each bring **12 orders in 6 minutes**.
>
| Minute | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Rush A arrivals | 2 | 2 | 2 | 2 | 2 | 2 |
| Rush B arrivals | 0 | 0 | 5 | 6 | 1 | 0 |
>
> Before reading on, write down the longest leftover line you expect in each rush.

> [!check]- Answer & Why  
> Rush A never has a leftover order. Rush B reaches **5 waiting** at the end of minute 4. Both average 2 orders per minute, but Rush B packs 11 orders into two minutes, when only 6 can be made. The 6 drinks' worth of capacity unused in minutes 1 and 2 does not help.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Run Rush B minute by minute

Each minute, add the new orders to any already waiting, then make up to 3. In this simple model, an order can be made in the same minute it arrives, and we count only what is left at the end of the minute.

| Minute | Waiting at start | Arrivals | Made | Left over | Unused capacity |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 0 | 0 | 3 |
| 2 | 0 | 0 | 0 | 0 | 3 |
| 3 | 0 | 5 | 3 | 2 | 0 |
| 4 | 2 | 6 | 3 | 5 | 0 |
| 5 | 5 | 1 | 3 | 3 | 0 |
| 6 | 3 | 0 | 3 | 0 | 0 |

Why each stage happens:

- **Minutes 1–2:** Nobody is there, so nothing can be made. Six drinks' worth of capacity goes unused.
- **Minutes 3–4:** Arrivals exceed 3, so the extra orders carry into the next minute.
- **Minutes 5–6:** Arrivals drop, and the counter works off the line.

Rush A makes 2 drinks every minute, leaves nothing over, and has 1 unused each minute. So **both rushes make 12 drinks, waste 6 drinks' worth of capacity, and run at 12 ÷ 18 ≈ 67% utilization** (the share of capacity used). Only the timing differs.

#### Step 2: See the shape

```mermaid
xychart-beta
    title "Orders left over at end of each minute"
    x-axis "Minute" [1, 2, 3, 4, 5, 6]
    y-axis "Orders waiting" 0 --> 6
    line [0, 0, 0, 0, 0, 0]
    line [0, 0, 2, 5, 3, 0]
```

The flat line along zero is Rush A. The hill is Rush B.

This is **arrival variability**: the number of items arriving differs from one stretch of time to the next, or the gaps between arrivals are uneven. In Rush A the range of arrivals per minute is 0. In Rush B it is 6 (from 0 to 6).

#### Step 3: A second source of unevenness (worked example)

Now make arrivals perfectly even: one customer every 3 minutes, with one barista. Drinks take **2 minutes on average**.

If every drink takes exactly 2 minutes, each one is finished 1 minute before the next customer arrives, and nobody waits.

Now keep the same average but use drink times of 1, 1, 4, 4, 1, 1 minutes. For each customer:

- **Start** = the later of "customer arrives" and "barista finishes the previous drink"
- **Finish** = start + drink time
- **Wait** = start − arrival

| Customer | Arrives (min) | Starts | Takes | Finishes | Waits | Why |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 1 | 1 | 0 | Barista is free |
| 2 | 3 | 3 | 1 | 4 | 0 | Barista is free |
| 3 | 6 | 6 | 4 | 10 | 0 | Free now, but this drink is slow |
| 4 | 9 | 10 | 4 | 14 | 1 | The slow drink ran 1 minute past the arrival |
| 5 | 12 | 14 | 1 | 15 | 2 | Two slow drinks in a row stack their delays |
| 6 | 15 | 15 | 1 | 16 | 0 | Quick drinks let the barista catch up |

This is **service-time variability**: the time needed per item differs from item to item. Arrivals were perfectly regular, yet people waited.

#### Step 4: Your turn (faded example)

> [!question] Finish the table  
> Customers arrive every **4 minutes**. Drink times are 2, 6, 5, 1, 1 minutes (average 3). Fill in rows 3–5, then find the average wait.
>
| Customer | Arrives | Starts | Takes | Finishes | Waits |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 2 | 2 | 0 |
| 2 | 4 | 4 | 6 | 10 | 0 |
| 3 | 8 | ? | 5 | ? | ? |
| 4 | 12 | ? | 1 | ? | ? |
| 5 | 16 | ? | 1 | ? | ? |

> [!check]- Answer & Why
>
| Customer | Starts | Finishes | Waits |
| --- | --- | --- | --- |
| 3 | 10 | 15 | 2 |
| 4 | 15 | 16 | 3 |
| 5 | 16 | 17 | 0 |
>
> The average wait is (0 + 0 + 2 + 3 + 0) ÷ 5 = **1 minute**. Customer 4 needs only 1 minute of work but waits longest, because of the slow drinks ahead. A person's wait depends on what is **in front of them**.

#### Step 5: The rule underneath

For counts per time step, let $B_t$ be the backlog at the start of step $t$, $A_t$ the arrivals during it, and $C$ the service capacity per step:

$$
B_{t+1} = \max(0,\; B_t + A_t - C)
$$

The $\max(0, \dots)$ means "never below zero". A line can be empty, but it cannot be negative.

### First-Principles Mechanism & Misconceptions

#### Why busy and quiet spells do not cancel

The zero limit treats the two directions differently:

- **A busy minute** with more work than capacity passes the excess forward. It is remembered.
- **A quiet minute** with no line waiting lets the unused capacity vanish. It is forgotten.

This is the third idea: **idle capacity cannot be saved for later**. *Idle capacity* is capacity that goes unused because there is nothing to work on.

A chairlift is a useful picture.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![A chairlift with empty chairs moving uphill and a line of skiers waiting at the bottom for the next single chair.](Attachments/ch01_it03_v1.jpg)
*Seats that left empty cannot come back for the crowd that arrives later.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

Each **empty chair gone** up the hill is like an idle minute. The **late-arriving crowd** can use only the **chair loading now** and those after it. The picture breaks in one place: chairs come at fixed spacing, while real service times often vary.

#### Misconception 1: "Average demand is below capacity, so no line can form"

> [!question] Predict  
> Capacity is 3 per minute and average arrivals are 2 per minute. Can you promise a customer there will never be a line?

> [!check]- Answer & Why  
> **Refute:** No. Rush B had exactly these averages and reached 5 waiting.
>
> **Repair:** An average below capacity means the counter *can keep up over the whole period*. It says nothing about each moment inside that period. Check the spread too.

#### Misconception 2: "A quiet spell banks capacity for the next rush"

> [!question] Predict  
> Capacity is 3 per minute. Compare two 2-minute stretches: **0 then 6** arrivals, and **6 then 0** arrivals. How many are left waiting at the end of each?

> [!check]- Answer & Why  
> **Quiet first:** 3 are left. The idle minute is lost, then 6 arrive and only 3 can be made.
>
> **Rush first:** 0 are left. Three orders carry over, and the quiet minute is used to make them.
>
> **Repair:** A quiet minute helps only if work is **already waiting**. It can clear an old line but cannot prepay a future one.

#### Boundary conditions

- **Unevenness does not guarantee a line.** Arrivals of 1, 3, 1, 3 against a capacity of 3 never leave anything over.
- **Making items ahead can help.** A barista can brew a pot during a quiet spell. That uses capacity *now* to build a stock. It works only if the item keeps and someone later wants it.
- **Adding help during the rush is different from banking.** A second barista at the peak raises capacity at the moment it is needed.

### Contrasting Cases

| Case | Arrivals | Time per item | Line? | What it shows |
| --- | --- | --- | --- | --- |
| **Clinic** | One booked patient every 15 min, all on time | 5 to 30 min, average 12 | Yes, after long visits | Spread comes from **service times** |
| **Help desk** | Few tickets all morning, then 30 at once after a system restart | About 5 min each | Yes, after the restart | Spread comes from **arrivals** |
| **Gentle ripple** (non-example) | 1, 3, 1, 3 per min | Capacity steady at 3 per min | No | Spread that never exceeds capacity leaves nothing over |
| **Steady overload** (non-example) | Exactly 4 per min | Capacity steady at 3 per min | Yes, grows by 1 each min | Variability is **not** the cause; demand exceeds capacity |

To diagnose a new case, ask these questions in order:

```mermaid
flowchart TD
    S["A line keeps appearing"] --> Q1{"Average arrival rate above capacity?"}
    Q1 -->|Yes| O["Overload: add capacity or reduce demand"]
    Q1 -->|No| Q2{"Arrivals bunched in time?"}
    Q1 -->|No| Q3{"Time per item very uneven?"}
    Q2 -->|Yes| F1["Spread arrivals out, or add help at peaks"]
    Q3 -->|Yes| F2["Shorten or standardize the slow items"]
```

Check **both** of the last two questions, since a system can have both sources at once.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a quiet hour and a busy hour with the same total work do not simply cancel out.

> [!check]- Answer & Why  
> Excess work in a busy period carries forward as backlog. Unused capacity in a quiet period with nothing waiting disappears, because the backlog cannot go below zero. If the quiet hour comes first, its capacity is not there to offset the later rush.

> [!question] 2. Discrimination  
> Name the main source of spread in each.
>
> (a) A barber takes bookings every 40 minutes. A trim takes 15 minutes and a restyle takes 70.
>
> (b) A canteen serves every meal in about 30 seconds. Classes all end at 12:00.

> [!check]- Answer & Why  
> (a) **Service times.** Arrivals are evenly booked, but the work per customer differs widely.
>
> (b) **Arrivals.** Service is nearly uniform, but customers come in a clump.

> [!question] 3. Novel transfer  
> A print shop can finish **4 jobs per hour**. Jobs arriving over six hours are 1, 8, 1, 7, 0, 1. The manager says, "We average 3, so delays can't be coming from our workload." Find the leftover jobs each hour, judge the claim, and suggest a fix.

> [!check]- Answer & Why  
> Leftover jobs by hour: **0, 4, 1, 4, 0, 0**.
>
> The claim is wrong. The average is 18 ÷ 6 = 3, but hours 2 and 4 bring about twice what the shop can finish. The idle capacity in hour 1 cannot cover them.
>
> A fix that matches the cause is to **spread arrivals out**, for example with agreed drop-off times, or to **add help during peak hours** if peaks can be predicted. Extra staff during hour 1 would do nothing.

> [!question] 4. Spiral link: the coffee counter and recovery time  
> After a rush, 9 orders are waiting. The counter makes 3 per minute, and new orders now arrive steadily at 2 per minute. How long until the line clears? What if they arrive at 2.5 per minute?

> [!check]- Answer & Why  
> Recovery time = backlog ÷ spare capacity.
>
> At 2 per minute: 9 ÷ (3 − 2) = **9 minutes**. At 2.5 per minute: 9 ÷ (3 − 2.5) = **18 minutes**.
>
> Spread can *create* a backlog, and spare capacity determines how fast it *drains*. A nearly full system therefore suffers longer from each clump.

### Retention Anchors

**Primitives**

- **Arrival variability:** work shows up unevenly over time.
- **Service-time variability:** items need unequal amounts of time.
- **Idle capacity cannot be saved for later:** unused time with nothing waiting is gone.

**Causal edges**

- Bunched arrivals → moments above capacity → backlog
- Unusually long service → later arrivals wait → delays can stack
- Quiet spell with a line → line drains
- Quiet spell without a line → capacity is lost
- Less spare capacity → slower recovery

**Refuted misconceptions**

- ~~"Average below capacity means no line."~~ Timing and spread matter.
- ~~"A quiet spell builds up credit."~~ There is no credit, only work waiting now.

**One question to carry forward:** *The average looks fine, so where is the unevenness: in when work arrives, or in how long it takes?*

## Three Gauges of Flow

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

## Counting Item-Minutes Two Ways

## Counting Item-Minutes Two Ways

### Advance Organizer

A pharmacy pickup counter has a short line at 5:00. By 5:30 the line is out the door, and someone asks, "How long will a new arrival be in here?" You could follow individual people with a stopwatch. This unit shows how to answer from **counts alone**, and how to tell when that answer is wrong.

**Goal.** Derive a relationship between three measurements by counting the same thing in two ways, use it to predict an unmeasured time, and judge when not to trust it.

**What you already have (Three Gauges of Flow, plus rearranging equations):**

| Gauge | Meaning | Example unit |
| --- | --- | --- |
| Work-in-progress (WIP) | items inside right now | people |
| Throughput | items finished per unit time | people per minute |
| Flow time | how long one item spends from entry to exit | minutes |

**One new word to pre-load.** An **item-minute** is one item being inside for one minute. Three people waiting for two minutes make 6 item-minutes. Adding these up is called an **item-time tally**.

**When the procedure applies.** You have a clear boundary (a door, a desk, an inbox), you can count what is inside and what leaves, and things are reasonably steady. You will test that last condition below.

> [!question] Entry Prediction  
> You walk into the pharmacy. There are 12 people inside, waiting or being served. In the last 10 minutes, 20 people left, and the line has looked about the same length throughout. You know nothing about when people arrived or how long each takes at the counter.
>
> Can you estimate how long a typical visit lasts? Commit to a number, or to "impossible", before opening.

> [!check]- Answer & Why  
> **About 6 minutes.** People leave at $20 \div 10 = 2$ per minute. With 12 inside and a steady line, clearing "12 people's worth" at 2 per minute takes $12 \div 2 = 6$ minutes.
>
> "Impossible" is a tempting answer because it feels as if you need each person's story. The tally below shows why you don't.

### Conceptual Why + Worked Example

#### Step 1: Record who was inside, minute by minute

Watch a quiet counter for 10 minutes. It is **empty when you start and empty when you stop**. Six customers come and go. Each ■ is one item-minute. The column headed 0 means the minute from 0 to 1.

| Customer | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | **Row total** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | ■ | ■ | ■ |  |  |  |  |  |  |  | **3** |
| B |  | ■ | ■ | ■ | ■ |  |  |  |  |  | **4** |
| C |  |  | ■ | ■ | ■ | ■ | ■ |  |  |  | **5** |
| D |  |  |  |  |  | ■ | ■ | ■ |  |  | **3** |
| E |  |  |  |  |  |  | ■ | ■ | ■ |  | **3** |
| F |  |  |  |  |  |  |  | ■ | ■ | ■ | **3** |
| **Column total** | 1 | 2 | 3 | 2 | 2 | 2 | 3 | 3 | 2 | 1 | **21** |

#### Step 2: Read the same marks in two directions

**Across a row** you get one customer's flow time. Adding the rows gives 21 item-minutes, so the average flow time is $21 \div 6 = 3.5$ minutes.

**Down a column** you get the WIP during one minute. Adding the columns gives 21 item-minutes, so the average WIP is $21 \div 10 = 2.1$ people.

The two totals *must* match, because they count the same squares. This is the whole reason the method works.

The column totals also make a picture of change over time, like the graphs you drew earlier. Each block below is one item-minute.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 490 220" width="100%" role="img" aria-label="People inside during each minute, stacked as 21 item-minute blocks, with an average height of 2.1 (svg_diagram)">  
<title>Item-minute blocks over time (svg_diagram)</title>  
<g fill="currentColor" fill-opacity="0.15" stroke="currentColor">  
<rect x="40" y="140" width="36" height="40" />  
<rect x="76" y="140" width="36" height="40" /><rect x="76" y="100" width="36" height="40" />  
<rect x="112" y="140" width="36" height="40" /><rect x="112" y="100" width="36" height="40" /><rect x="112" y="60" width="36" height="40" />  
<rect x="148" y="140" width="36" height="40" /><rect x="148" y="100" width="36" height="40" />  
<rect x="184" y="140" width="36" height="40" /><rect x="184" y="100" width="36" height="40" />  
<rect x="220" y="140" width="36" height="40" /><rect x="220" y="100" width="36" height="40" />  
<rect x="256" y="140" width="36" height="40" /><rect x="256" y="100" width="36" height="40" /><rect x="256" y="60" width="36" height="40" />  
<rect x="292" y="140" width="36" height="40" /><rect x="292" y="100" width="36" height="40" /><rect x="292" y="60" width="36" height="40" />  
<rect x="328" y="140" width="36" height="40" /><rect x="328" y="100" width="36" height="40" />  
<rect x="364" y="140" width="36" height="40" />  
</g>  
<line x1="40" y1="96" x2="400" y2="96" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="405" y="100">average 2.1</text>  
<text x="22" y="184">0</text><text x="22" y="144">1</text><text x="22" y="104">2</text><text x="22" y="64">3</text>  
<text x="37" y="196">0</text><text x="217" y="196">5</text><text x="393" y="196">10</text>  
<text x="190" y="214">minutes</text>  
<text x="10" y="42">people inside</text>  
</g>  
</svg>

#### Step 3: Turn the match into a law

Call the number of customers $N$ and the length of the watch $T$.

$$
\underbrace{T \times \text{average WIP}}_{\text{column count}} = \underbrace{N \times \text{average flow time}}_{\text{row count}}
$$

Divide both sides by $T$:

$$
\text{average WIP} = \frac{N}{T} \times \text{average flow time}
$$

$N \div T$ is customers finished per minute, which is throughput. So:

$$
\boxed{\text{WIP} = \text{throughput} \times \text{flow time}}
$$

This is **Little's Law**, with all three quantities taken as averages over the same window. Check it: $0.6 \times 3.5 = 2.1$. ✓

```mermaid
flowchart TD
    M["The same 21 marks"]
    M -->|"add across rows"| R["6 customers × 3.5 min each"]
    M -->|"add down columns"| C["10 min × 2.1 people inside"]
    R --> E["Equal totals"]
    C --> E
    E -->|"divide by the 10 minutes"| L["2.1 people = 0.6 per min × 3.5 min"]
```

#### Step 4: Does the arrival pattern matter?

> [!question] Predict  
> On another morning, customers A, B and C all arrive at minute 0 and leave at minutes 2, 4 and 6. D, E and F all arrive at minute 5 and leave at minutes 7, 8 and 10. Arrivals now come in clumps. Does WIP = throughput × flow time still hold?

> [!check]- Answer & Why  
> **Yes.** The row totals are 2, 4, 6, 2, 3, 5, which add to **22**. The average flow time is $22 \div 6$ minutes, throughput is $0.6$ per minute, and average WIP is $22 \div 10 = 2.2$. Then $0.6 \times 22/6 = 2.2$. ✓
>
> The derivation never asked *when* anyone arrived. Clumps and variable service times can change **what values** WIP and flow time take, but not **how the three are tied together**.

#### Step 5: Predict a wait from counts

Rearrange for the unknown:

$$
\text{flow time} = \frac{\text{WIP}}{\text{throughput}}
$$

For the pharmacy, $12 \text{ people} \div 2 \text{ people per minute} = 6$ minutes. The units confirm the arrangement, because "people" cancels and minutes remain. This is an **average**. Your own visit could be shorter or longer.

### Faded Example

A bakery pickup counter is watched for one hour.

- 14 customers were inside at the start and 15 at the end.
- Six head counts spread through the hour read 14, 17, 15, 16, 13 and 15.
- 90 customers left during the hour.

**Step 1 (done for you).** Estimate average WIP from the spot counts: $(14+17+15+16+13+15) \div 6 = 90 \div 6 = 15$ customers. Spot counts sample the columns, so this is an estimate.

> [!question] Complete steps 2 to 4  
> **Step 2:** Throughput = ______ per minute.  
> **Step 3:** Average flow time = ______ ÷ ______ = ______ minutes.  
> **Step 4:** Is the hour steady enough to trust this? Which two numbers do you compare?

> [!check]- Answer & Why  
> **Step 2:** $90 \div 60 = 1.5$ customers per minute. Converting the hour to minutes keeps the units consistent.
>
> **Step 3:** $15 \div 1.5 = 10$ minutes. You rearrange because flow time is the gauge you didn't measure.
>
> **Step 4:** Yes. Compare the **change in WIP** (15 − 14 = 1) with the **number that left** (90). Only about one unfinished or carried-over customer's worth of time can blur a tally of 90, although the head counts wobble in between.

### Boundary Conditions & Failure Modes

#### Failure 1: The queue is still ballooning

A tempting belief is that the law works over any short window. Test it. A counter starts empty, 3 people arrive per minute, and staff can serve only 2 per minute. WIP grows by 1 each minute.

| Window watched | Average WIP | Throughput | WIP ÷ throughput |
| --- | --- | --- | --- |
| 0 to 10 min | 5 | 2 per min | 2.5 min |
| 0 to 30 min | 15 | 2 per min | 7.5 min |
| 0 to 60 min | 30 | 2 per min | 15 min |

There is no settled "typical wait". The answer depends on when you stop looking.

Look inside the first window. The column count is $10 \times 5 = 50$ item-minutes. Only **35** of those belong to the 20 people who finished, an average of 1.75 minutes each. The other **15** belong to 10 people still inside, whose rows are **cut off**. Dividing all 50 by the 20 finishers gives 2.5, which matches neither their experience nor the wait facing someone joining at minute 10 (about 5 minutes).

The squares still add up. What breaks is reading a row cut off at the edge of the window as a completed visit.

#### Why nearly-full systems stay untrustworthy for a long time

Suppose a rush leaves 30 people waiting, then arrivals settle at 1.9 per minute against a service capacity of 2. Spare capacity is only 0.1 per minute, so recovery takes $30 \div 0.1 = 300$ minutes. For five hours the line is still changing, and a short window taken then does not describe normal operation.

#### A trust check

| Check | Safe sign | Warning sign |
| --- | --- | --- |
| WIP at start vs end | change is small compared with number finished | WIP trending up or down |
| Window length | many times longer than a typical visit | about as long as one visit, or shorter |
| Boundary | all three gauges use the same entrance and exit | WIP includes the line, flow time only the counter |
| Leavers | people who give up are counted in both throughput and flow time, or neither | counted in one only |

As a working rule in this unit, treat a WIP change under about 10% of the number finished as small. This is a rule of thumb, not part of the law. Also remember that a steady all-day average can hide a painful lunch rush.

#### What this says about "just in case" piles

Keeping more items on hand raises WIP. If throughput does not rise with it, flow time **must** rise. Going from 20 to 40 applications in a tray, still finishing 2 per hour, stretches the average stay from 10 to 20 hours. Extra stock can protect against running out, but it is paid for in time, so it does not automatically reduce risk.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A permit office is observed for 20 working days. It averages 84 applications inside, finishes 240 applications in total, and has 82 inside at the start and 85 at the end.
>
> 1. What is the average time an application spends in the office?
> 2. The manager wants a 4-day average at the same finishing rate. What average WIP does that require?
> 3. The next 20 days also finish 240, but WIP climbs evenly from 85 to 205. A colleague says, "Average WIP is 145, so applications now take about 12 days." Do you accept this?

> [!check]- Answer & Why
>
> 1. Throughput is $240 \div 20 = 12$ per day, so flow time is $84 \div 12 = 7$ days. The WIP change of 3 against 240 finished is about 1%, so the estimate is trustworthy.
> 2. $\text{WIP} = 12 \times 4 = 48$ applications. To get there, fewer must be let in than finished for a while, until the count falls. Changing the target on paper does nothing.
> 3. **No.** WIP changed by 120, half the number finished. The 145 and 12 give a ratio of about 12 days, but it mixes completed stays with cut-off ones. A new application behind 205 others, handled in arrival order at 12 per day, faces roughly 17 days, and the figure is still climbing.

> [!question] Transfer: The Milk "Safety" Pile  
> A shop steadily sells 200 cartons of milk a day and holds 600. Cartons are thrown out at 5 days old. To avoid ever running out, the owner decides to **permanently** hold 1,400 cartons, with sales unchanged. What must happen?

> [!check]- Answer & Why  
> **At first:** cartons stay $600 \div 200 = 3$ days on average, inside the 5-day limit.
>
> **The trap:** $1400 \div 200 = 7$ days. No carton can stay 7 days, so the assumption that every departure is a sale must be false. Cartons also leave through the bin.
>
> **Correct reasoning:** average stay is at most 5 days, so total outflow must be at least $1400 \div 5 = 280$ cartons a day. With 200 sold, **at least 80 a day are thrown out**, and the shop must restock at least 280 a day to hold the pile.
>
> The same three gauges apply to stock on a shelf. Throughput has to include **every** way out.

### Retention Anchors

**Decision triggers**

- "How long will this take?" plus a countable pile and a countable exit rate means: try $\text{WIP} \div \text{throughput}$.
- "Let's start more" or "let's stock more" means: ask whether throughput will rise. If not, time inside will.

**Invariants**

- Row totals and column totals count the same item-minutes.
- $\text{WIP} = \text{throughput} \times \text{flow time}$, using averages, one boundary, one window and matching units.
- No arrival pattern is needed.

**Error traps**

- Applying it while the queue is still growing or draining.
- Treating an average as a promise to one person.
- Mixing hours with minutes.
- Forgetting exits such as walk-outs, cancellations or spoilage.

**Rebuild it from memory:** draw three items as rows, shade their minutes, then add across and add down.

## Chapter 1 Synthesis: When Lines Explode

The chapter in one chain: **work arrives, capacity limits how fast it leaves, the difference piles up, and the pile costs time.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Arrival rate"] --> U["Utilization = arrival rate ÷ capacity"]
    C["Capacity"] --> U
    U -->|"higher means less"| S["Spare capacity = capacity − arrival rate"]

    A -->|"stays above capacity"| B["Backlog grows"]
    V["Uneven arrivals and service times"] -->|"temporary overload"| B

    B --> R["Recovery time = backlog ÷ spare capacity"]
    S --> R
    S -->|"zero spare"| N["Existing backlog does not drain"]

    B --> W["WIP: items inside now"]
    C -->|"upper limit on"| T["Throughput: items finished per unit of time"]
    W --> F["Average flow time = average WIP ÷ throughput"]
    T --> F
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you swap them |
| --- | --- | --- | --- |
| **A:** Capacity **B:** Throughput | Asking what the system *could* finish | Asking what it *did* finish | A quiet hour makes staff look incapable |
| **A:** Backlog ÷ spare capacity **B:** WIP ÷ throughput | A pile is draining while new work still arrives | The system is steady and you want average time inside | You mistake the time to clear a pile for one item's typical stay |
| **A:** Utilization **B:** Spare capacity | Describing how loaded the system is, as a share | Calculating how fast a backlog drains, as a rate | "Only 5 points busier" hides a large loss of slack |
| **A:** Average overload **B:** Variability | Arrivals exceed capacity over a sustained period | Lines form even though average capacity is enough | You look only at averages and miss the bunching |
| **A:** WIP **B:** Flow time | Counting items inside at an instant or on average | Measuring how long an item stays | A count gets reported as a duration |
| **A:** Balanced flat line **B:** Flat line with walkouts | Arrivals equal service and nobody leaves early | Arrivals exceed service and people give up | Lost customers stay invisible |

### Interleaved Practice Set

Assume smooth, steady rates unless a problem says otherwise. For each one, decide which idea applies before calculating.

> [!question] 1. The smoothie stall  
> With a line waiting, a stall can make 60 drinks per hour. Orders normally arrive at 48 per hour. A 30-minute rush brings orders at 90 per hour, starting with no line.
>
> a) A coworker says, "We usually serve 48 an hour, so that's our capacity." Are they right?  
> b) How long after the rush does the line take to clear?  
> c) What if normal demand were 54 per hour instead?

> [!check]- Answer & Why  
> a) No. 48 is what gets served when 48 arrive. Capacity is 60.
>
> b) The line grows by (90 − 60) × 0.5 = **15 drinks**. Spare capacity afterward is 60 − 48 = 12 per hour, so recovery takes 15 ÷ 12 = **1.25 hours (75 minutes)**.
>
> c) Spare capacity falls to 6 per hour, so recovery takes **2.5 hours**. Utilization rises from 80% to 90%, and halving the slack doubles the recovery time.

> [!question] 2. The laptop repair shop  
> A shop is steady, with 24 laptops inside on average and 8 finished per day. The technicians are fully busy. The owner takes in extra jobs until 40 are inside, then goes back to accepting 8 per day.
>
> a) What was the average flow time before, and what is it once things settle?  
> b) "We finish one laptop every working hour, so each repair takes an hour." What is wrong with this? (The shop works 8 hours a day.)

> [!check]- Answer & Why  
> a) Before: 24 ÷ 8 = **3 days**. After: 40 ÷ 8 = **5 days**. Fully busy technicians can't raise throughput, so the extra WIP becomes extra time inside.
>
> b) One finish per hour describes the spacing between laptops leaving. An average laptop still spends 3 or 5 days inside. These are averages, so also check the age of the oldest unfinished job.

> [!question] 3. Two identical help desks  
> Each desk receives 10 visitors per hour on average and takes 5 minutes per visitor on average. At Desk A, someone arrives exactly every 6 minutes and every visit takes exactly 5 minutes. Desk B is steady over the long run but uneven, and averages 3 visitors inside.
>
> What is the average time inside at each desk? Is the worker at Desk B slower?

> [!check]- Answer & Why  
> Desk A: nobody waits, so each visitor is inside for **5 minutes**.
>
> Desk B: 3 ÷ 10 per hour = 0.3 hours, or **18 minutes**. With 5 minutes of service on average, about 13 minutes is waiting.
>
> The worker is not slower, since average service time is the same. Bunched arrivals or long visits create lines, and idle time during quiet spells cannot be saved for those moments.

> [!question] 4. Two flat lines  
> At two counters, the waiting line holds about 12 people all afternoon. Both can serve 30 per hour.
>
> - Counter X: 30 arrive per hour and nobody gives up.
> - Counter Y: 40 arrive per hour and 10 per hour give up.
>
> a) What is the average time spent in each line?  
> b) If X's capacity rose to 36 per hour, how long would its line take to clear?

> [!check]- Answer & Why  
> a) X: 12 ÷ 30 per hour = **24 minutes**.
>
> Y: people leave the line at 40 per hour (30 to service and 10 giving up), so the average across everyone who joins is 12 ÷ 40 = **18 minutes**. This is *not* necessarily the wait of those who get served. Y's shorter figure does not mean better service, because a quarter of arrivals leave without any.
>
> b) Spare capacity would be 36 − 30 = 6 per hour, so 12 ÷ 6 = **2 hours**.

### Novel Transfer Challenge

> [!question] Washing seabirds after an oil spill  
> A rescue team can wash 5 birds per hour. Birds normally arrive at 4 per hour, and there is no line. Then for 6 hours they arrive at 9 per hour, before returning to 4 per hour.
>
> Every washed bird goes straight to a drying pen for exactly 3 hours. The pen holds 16 birds. Washing continues around the clock, and no bird leaves the queue unwashed.
>
> a) How many birds are waiting when the surge ends?  
> b) With no changes, how long does it take to clear them?  
> c) A volunteer offers extra equipment that raises washing capacity to 6 per hour. How long does recovery take now?

> [!check]- Answer & Why  
> a) (9 − 5) × 6 = **24 birds**.
>
> b) Spare capacity is 5 − 4 = 1 per hour, so recovery takes **24 hours**. The pen holds 5 × 3 = 15 birds during this period, which fits.
>
> c) The tempting answer is 24 ÷ 2 = 12 hours. But washing 6 per hour would put 6 × 3 = **18 birds** in a pen that holds 16.
>
> The pen can support at most 16 ÷ 3 = 5⅓ birds per hour. That is now the limit for the whole system. Spare capacity is 5⅓ − 4 = 1⅓ per hour, so recovery takes 24 ÷ 1⅓ = **18 hours**.
>
> **Why it matters:** speeding up one step helps only until another step limits the flow. To get down to 12 hours, the pen needs at least 18 places, or drying must take no more than 2⅔ hours without harming the birds.


# The Step That Sets the Pace

## Speeding Up the Wrong Station

## Speeding Up the Wrong Station

### Advance Organizer

In **The Coffee Counter Collapse**, one counter fell behind because customers arrived faster than it could serve them. Real work usually passes through several stations in a row. This unit answers one question: **when a line has several steps, which one sets how much gets finished?**

Three refreshers:

- **Work on a path** (ch00.it02): each work item meets demand by moving through process steps, passing from one to the next at a handoff.
- **The coffee counter** (ch01.it01): when arrivals exceed service capacity (the most a station can handle per unit time), a queue backlog grows.
- **Three gauges** (ch01.it04): throughput is items finished per unit time, work-in-progress (WIP) is items inside the system, and flow time is how long one item spends there.

> [!question] Entry Prediction  
> A sandwich shop has three stations in a row. The **assembler** can do 60 sandwiches per hour, the **toaster** 40, and the **wrapper** 90. Orders arrive at 60 per hour.
>
> 1. How many sandwiches does the shop finish per hour?
> 2. You can afford one upgrade: wrapper 90 → 180, assembler 60 → 80, or toaster 40 → 50. Which finishes the most sandwiches?
>
> Write down both answers and a one-line reason.

> [!check]- Answer & Why
>
> 1. **40 per hour.** Every finished sandwich must pass through the toaster, and it toasts only 40 per hour.
> 2. **Toaster 40 → 50**, giving 50 per hour. It is the smallest of the three upgrades, yet the only one that changes output.
>
> If you answered about 63, you averaged the three capacities. If you picked the wrapper because it gains the most capacity (+90), watch what that extra capacity has to work on.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the lunch rush

The shop opens with nothing waiting. In the first hour, 60 orders arrive. The assembler builds all 60 and hands them on. The toaster manages 40, so 20 assembled sandwiches sit waiting. The wrapper could wrap 90, but only 40 reach it.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![Top view of a sandwich line. The assembler handles 60 per hour, the toaster 40, and the wrapper 90. A tall pile waits before the toaster, and the wrapper stands idle with an empty table.](Attachments/ch02_it01_v1.jpg)
*Work piles up in front of the slow toaster; the wrapper after it runs short of work.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

Look for two clues in the picture. The **pile** is before the toaster, not after it. The wrapper is **starved**, meaning it has the capacity to work but nothing to work on.

#### Representational: count it hour by hour

| Hour | Orders arrive | Assembled | Toasted | Wrapped (finished) | Pile before toaster at end |
| --- | --- | --- | --- | --- | --- |
| 1 | 60 | 60 | 40 | 40 | 20 |
| 2 | 60 | 60 | 40 | 40 | 40 |
| 3 | 60 | 60 | 40 | 40 | 60 |

The pile is a stock. It follows the update rule you already know:

$$
\text{new pile} = \text{old pile} + \text{inflow} - \text{outflow} = \text{old pile} + 60 - 40
$$

#### Representational: draw the process flow map

A **process flow map** is a diagram of the path work takes. It shows each step in order, each handoff as an arrow, the places where work waits, and each step's capacity **in the same units**.

```mermaid
flowchart LR
    O["Orders arrive<br/>60 per hour"] --> A["Assemble<br/>capacity 60 per hour"]
    A -->|"60 per hour"| P[("Waiting pile<br/>grows 20 per hour")]
    P -->|"40 per hour"| T["Toast<br/>capacity 40 per hour<br/>BOTTLENECK"]
    T -->|"40 per hour"| W["Wrap<br/>capacity 90 per hour<br/>starved"]
    W -->|"40 per hour"| F["Finished<br/>40 per hour"]
```

#### Abstract: the rule

The **bottleneck** is the step with the smallest capacity on the path every item must take. **System capacity** is the most the whole line can finish per unit time, and it equals the bottleneck's capacity.

$$
\text{system capacity} = \min(C_1, C_2, \dots, C_n)
$$

Here $C_1, C_2, \dots, C_n$ are the step capacities, and $\min$ means "take the smallest." With steady arrivals and a line that starts empty:

$$
\text{throughput} = \min(\text{arrival rate},\ \text{system capacity})
$$

To find **where work piles up**, walk the line from left to right. At each step:

1. **Passed on** = the smaller of what arrives and what the step can do.
2. **Pile growth** = what arrives − what is passed on.
3. What this step passes on is what arrives at the next one.

### First-Principles Mechanism & Misconceptions

#### Why the smallest capacity wins

- **Every finished item went through every step.** The shop cannot wrap more toasted sandwiches than the toaster has toasted.
- **A step cannot exceed its capacity.** Extra arrivals at the toaster wait in the pile.
- **A step cannot work on what has not arrived.** The wrapper receives 40 per hour, however fast it is.
- **Idle capacity cannot be saved.** The wrapper's unused 50 per hour is gone. It does not build up for later.

#### Worked example: a bike repair shop

Bikes are inspected (6 minutes each, one person), repaired (20 minutes each, two mechanics working side by side), then test-ridden (5 minutes each, one person). Bikes arrive at 8 per hour.

**Step 1: put every step in the same units.** Minutes per bike cannot be compared fairly when steps have different numbers of workers, so convert to bikes per hour.

- Inspect: $60 / 6 = 10$ per hour
- Repair: each mechanic does $60 / 20 = 3$, and two side by side add to $6$ per hour
- Test ride: $60 / 5 = 12$ per hour

**Step 2: find the smallest.** $\min(10, 6, 12) = 6$. Repair is the bottleneck, because every bike needs it and it handles the fewest.

**Step 3: compare with arrivals.** $\min(8, 6) = 6$ bikes finished per hour.

**Step 4: walk the line.** Inspection receives 8 and passes on 8. Repair receives 8 and passes on 6, so its pile grows by 2 per hour, or 16 bikes after 8 hours. The test rider receives 6 but could do 12, so is busy only half the time.

**Step 5: test upgrades by recalculating.**

- A faster test ride leaves $\min(10, 6, \text{bigger number}) = 6$. Nothing changes.
- A third mechanic makes repair 9 per hour. System capacity becomes $\min(10, 9, 12) = 9$, but only 8 bikes arrive, so throughput becomes **8**. The gain is 2 per hour, not 3.

#### Faded example: a print shop

Jobs go **Design (15 per hour) → Print (30) → Cut (12) → Pack (20)**. Jobs arrive at 18 per hour, and the line starts empty.

> [!question] Faded Step 1  
> What are the system capacity, the bottleneck, and the throughput?

> [!check]- Answer & Why  
> System capacity is $\min(15, 30, 12, 20) = 12$ per hour, so **Cut** is the bottleneck. Throughput is $\min(18, 12) = 12$ per hour. Every job must be cut, so nothing can finish faster than cutting.

> [!question] Faded Step 2  
> Walk the line. Where do piles grow, how fast, and which step is starved?

> [!check]- Answer & Why
>
> - Design receives 18 and passes on 15: pile grows **3 per hour**.
> - Print receives 15 and passes on 15: no pile.
> - Cut receives 15 and passes on 12: pile grows **3 per hour**.
> - Pack receives 12 but could do 20: **starved**.
>
> There are two growing piles but only one bottleneck. Design receives more than it can handle, yet fixing only Design would not raise output.

> [!question] Faded Step 3  
> You can add 5 per hour to **either** Design or Cut. Predict the throughput and piles for each choice.

> [!check]- Answer & Why  
> **Design 15 → 20:** throughput stays **12**. Design now passes all 18 to Print, so the pile before Cut grows 6 per hour. The waiting work has only moved.
>
> **Cut 12 → 17:** system capacity becomes $\min(15, 30, 17, 20) = 15$, so throughput becomes **15**. The gain is 3, not 5, because Design is now the smallest. The Cut pile stops growing, while the Design pile still grows 3 per hour.
>
> After any change, recalculate the smallest capacity. Do not assume the whole upgrade reaches the output.

#### Misconceptions

> [!question] Predict A  
> The sandwich shop doubles the wrapper to 180 per hour. How many more sandwiches are finished in a 3-hour rush?

> [!check]- Answer & Why  
> **Refute:** zero. The toaster still sends the wrapper $3 \times 40 = 120$ sandwiches. The old wrapper could already handle that.
>
> **Repair:** "Improving any step improves the line" becomes "output rises only if the change raises what limits the line." A faster wrapper might have other benefits, but here it adds no sandwiches.

> [!question] Predict B  
> Capacities are 60, 40 and 90. Their average is about 63. Can the line finish 63 per hour if the faster stations help make up the difference?

> [!check]- Answer & Why  
> **Refute:** no. Finishing 63 sandwiches requires toasting 63, and the toaster does 40. Assembling and wrapping cannot substitute for toasting.
>
> **Repair:** steps in a row do not share or average their capacities. Take the smallest.

> [!question] Predict C  
> The assembler and the toaster are both busy the whole hour. Would upgrading the assembler help, since it is clearly working flat out?

> [!check]- Answer & Why  
> **Refute:** no. The assembler is busy because orders arrive at exactly its capacity. A faster one would receive the same 60 orders, and the toaster would still finish 40.
>
> **Repair:** busy is not the test. Compare capacities against the work each step must do.

#### Where the simple rule needs care

- **Side-by-side workers or machines** doing the same step add their capacities. Add them first, then take the minimum across steps.
- **Items that skip a step** change the calculation. If only half the sandwiches need toasting, a 40-per-hour toaster can support 80 total sandwiches per hour. Compare each step with the work actually sent to it.
- **Uneven arrivals or service times** can leave stations waiting at some moments and swamped at others. Treat system capacity as a ceiling; real output can fall below it.
- **More waiting space is not more capacity.** A bigger table before the toaster holds more sandwiches but toasts none of them.

### Contrasting Cases

| Case | Step capacities, in order | Arrivals | Throughput | What you would see |
| --- | --- | --- | --- | --- |
| A: sandwich line | 60 → **40** → 90 per hour | 60 | 40 | Pile before step 2; step 3 starved |
| B: same average as A | **60** → 65 → 65 per hour | 60 | 60 | No growing pile |
| C: loan office | 30 → 25 → **12** per day | 20 | 12 | Pile before the last step grows 8 per day |
| D: parcel room | **10** → 30 → 25 per hour | 15 | 10 | Pile at the entrance; both later steps starved |

- **A versus B:** both average about 63, but their outputs differ by 20 per hour. The average hides the smallest step.
- **C versus D:** the bottleneck can be at either end. Its position changes where you see waiting work, not the rule for finding it.

**Non-example: a pile that does not mark the bottleneck.** The sandwich wrapper takes a 30-minute break. The toaster keeps sending 40 per hour, so 20 sandwiches collect. On returning, the wrapper does 90 per hour while 40 per hour still arrive. The pile drains at 50 per hour and clears in $20 / 50 = 0.4$ hours, or 24 minutes. A temporary interruption made this pile. The toaster is still the bottleneck.

**Another boundary:** if orders fall to 30 per hour, throughput is 30 and no new pile grows. The toaster still has the smallest capacity, which is how this unit uses "bottleneck," but it is not currently holding output below orders. Upgrading it would add nothing at this order rate.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain why a faster step **after** the bottleneck does not raise throughput. Then explain why a faster step **before** it does not either.

> [!check]- Answer & Why  
> **After:** that step can only process what the bottleneck sends it, so extra capacity sits idle.
>
> **Before:** that step can send work sooner, but the bottleneck processes it no faster, so the extra work waits.
>
> In both cases, every finished item still has to pass through the same limited step.

> [!question] 2. Discrimination  
> A clothing line runs **Cut (50 per hour) → Sew (35) → Iron (70) → Pack (45)**, with 40 orders arriving per hour. On Monday there is a large leftover pile before Pack and a small one before Sew. Which is the bottleneck, and what happens to each pile?

> [!check]- Answer & Why  
> **Sew**, with the smallest capacity. Its pile grows $40 - 35 = 5$ per hour.
>
> Pack receives only 35 per hour and can do 45, so its leftover pile **drains** by 10 per hour while it lasts. A large pile at one moment is a clue. Capacities and the direction of change settle the question.

> [!question] 3. Novel transfer  
> A training team's videos are running late. Each video is **edited** (2 hours each, 3 editors), **captioned** (30 minutes, 1 person), then **reviewed** (1 hour, 1 reviewer). Everyone works 8 hours a day, and 10 requests arrive daily. The manager proposes hiring a fourth editor.
>
> Find the throughput and the pile after 5 days, starting empty. Judge the proposal and suggest a better one.

> [!check]- Answer & Why  
> Daily capacities:
>
> - Edit: $3 \times 8 / 2 = 12$
> - Caption: $8 / 0.5 = 16$
> - Review: $8 / 1 = 8$
>
> System capacity and throughput are **8 per day**. Captioning passes all 10 to review, so the review pile grows 2 per day, reaching **10 videos** after 5 days.
>
> A fourth editor raises editing to 16 and **changes nothing**, because editing already passes on all the requests.
>
> A second reviewer raises review to 16. System capacity becomes $\min(12, 16, 16) = 12$. The pile stops growing and can start draining, and once it is gone, throughput settles at **10 per day**, matching requests.

> [!question] 4. Spiral link: the coffee counter and Little's Law  
> After the 3-hour rush, 60 sandwiches wait before the toaster. Orders then fall to exactly 40 per hour.
>
> 1. Does the pile shrink?
> 2. Use Little's Law to estimate the average time a sandwich now spends waiting. Ignore the few inside the stations.
> 3. Would a faster wrapper shorten that wait?

> [!check]- Answer & Why
>
> 1. **No.** Inflow and outflow are both 40, so the pile stays at 60. As at the coffee counter, clearing a backlog requires spare capacity.
> 2. $\text{flow time} = \text{WIP} / \text{throughput} = 60 / 40 = 1.5$ hours.
> 3. **No.** The wait is in front of the toaster. A faster wrapper changes neither that pile nor the rate at which it is served.

### Retention Anchors

**Primitives**

- **Process flow map:** steps, handoffs, waiting places and capacities.
- **Bottleneck:** the smallest-capacity step every item must pass through.
- **System capacity:** the bottleneck's capacity.

**Causal edges**

- Arrivals to a step exceed its capacity → pile before it grows.
- Bottleneck passes on less than a later step can do → that step is starved.
- System capacity rises and there is enough demand or backlog → throughput can rise.

**Refuted misconceptions**

- "Any improvement helps the line." A faster non-bottleneck adds no output in the steady model.
- "Line capacity is the average." It is the minimum.
- "The busiest station or biggest pile must be the bottleneck." Check capacities.

**Next Steps:** Draw a flow map of one line you have waited in, label each step's capacity with a rough estimate, and predict where the pile should be. The next unit, **The Busy Trap** (ch02.it02), looks at what happens when you try to keep every station busy.

## The Busy Trap

## The Busy Trap

### Advance Organizer

This chapter is about the step that sets the pace of a whole process. You already have three ideas to build on:

- **Speeding Up the Wrong Station:** adding speed anywhere except the **bottleneck** (the step with the lowest capacity) does not raise what the whole system can produce.
- **Why Nearly-Full Systems Stop Recovering:** a backlog drains only as fast as the **spare capacity** (capacity not taken up by new work) allows.
- **Counting Item-Minutes Two Ways:** adding up time item by item or moment by moment gives the same total, which is why WIP = throughput × flow time.

This unit asks what happens when a step that is *not* the bottleneck works as hard as it can. It adds three ideas: **local utilization**, **overproduction**, and **pacing release to the bottleneck**.

### Entry Prediction

A workshop makes bags in three steps. Each step is a **station**: one place where one kind of work is done.

| Station | Time per bag | Capacity |
| --- | --- | --- |
| Cut | 3 min | 20 bags/hour |
| Sew | 5 min | 12 bags/hour |
| Pack | 2 min | 30 bags/hour |

Customers have ordered far more bags than the shop can make. The owner sees the cutter sitting idle at times and says: "Start a new bag the moment you're free. Stay busy all shift."

> [!question] Entry Prediction  
> Over an 8-hour shift, compare the busy cutter with a cutter who starts only 12 bags per hour.
>
> 1. How many more bags does the busy cutter help the shop finish?
> 2. How many bags are still unfinished on the floor at the end of each shift?

> [!check]- Answer & Why
>
> 1. **None.** Both shifts finish 95 bags, each at the same minute.
> 2. **About 65** with the busy cutter, against **1** with the paced cutter.
>
> Every bag must pass through Sew. Cutting faster changes how soon a bag *arrives* at Sew, not how soon Sew can *take* it.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: follow five bags

Assume every task takes exactly the time shown, bags move between stations instantly, and the floor starts empty. To **release** a bag means to start it at the first station. **Floor time** is the time from release until the bag is packed.

| Bag | Busy: released | Busy: sewing starts | Busy: packed | Busy: floor time | Paced: released | Paced: packed | Paced: floor time |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 3 | 10 | 10 | 0 | 10 | 10 |
| 2 | 3 | 8 | 15 | 12 | 5 | 15 | 10 |
| 3 | 6 | 13 | 20 | 14 | 10 | 20 | 10 |
| 4 | 9 | 18 | 25 | 16 | 15 | 25 | 10 |
| 5 | 12 | 23 | 30 | 18 | 20 | 30 | 10 |

*All times are in minutes.*

Compare the two "packed" columns: they are identical. The busy policy only releases each bag earlier, so it waits longer. Each new bag spends 2 more minutes on the floor than the one before.

#### Representational: watch the pile

```mermaid
flowchart LR
    O["Orders not yet started"] -->|release| C["Cut: 20 per hour"]
    C --> P[("Waiting pile")]
    P --> S["Sew: 12 per hour (bottleneck)"]
    S --> K["Pack: 30 per hour"]
    K --> F["Finished bags"]
```

| End of hour | Busy: cut | Busy: waiting to be sewn | Busy: finished | Paced: cut | Paced: waiting | Paced: finished |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 20 | 8 | 11 | 12 | 0 | 11 |
| 2 | 40 | 16 | 23 | 24 | 0 | 23 |
| 4 | 80 | 32 | 47 | 48 | 0 | 47 |
| 8 | 160 | 64 | 95 | 96 | 0 | 95 |

The pile grows by $20 - 12 = 8$ bags every hour. The same two floors, side by side:

<!-- tapestry-visual:start id=ch02.it02.v1 -->
![Two identical workshop layouts. One has a heap of cut pieces before sewing and the other has none, while both send out the same number of finished bags.](Attachments/ch02_it02_v1.jpg)
*Extra cutting changes the pile, not the number of bags leaving.*
<!-- tapestry-visual:end id=ch02.it02.v1 -->

#### Apply Little's Law

Suppose that at hour 8 the owner slows the cutter to 12 per hour but leaves the pile in place. The floor now holds about 66 bags (64 waiting, plus about 2 being worked on) and still finishes 12 per hour.

$$
\text{flow time} = \frac{\text{WIP}}{\text{throughput}} = \frac{66 \text{ bags}}{12 \text{ bags/hour}} = 5.5 \text{ hours}
$$

On the paced floor, the average number of bags in hand is about 2: Cut is busy 60% of the time, Sew 100%, and Pack 40%, so $0.6 + 1 + 0.4 = 2$.

$$
\text{flow time} = \frac{2}{12} \text{ hour} = 10 \text{ minutes}
$$

The output is the same. The floor time is **33 times longer** with the pile.

#### Abstract: the rule

**Local utilization** is one station's utilization viewed on its own: the share of its capacity that it uses. The busy cutter scores 100% and the paced cutter $12/20 = 60\%$. The score says nothing about how many finished bags leave.

**Overproduction** is making items sooner, or in greater number, than the next step or the customer can use them. The busy cutter overproduces by 8 bags per hour.

**Pacing release to the bottleneck** means starting new work only as fast as the bottleneck can finish it. Here that is one bag every $60/12 = 5$ minutes.

For a single line with steady times, where every item visits every station and orders are plentiful, let $r$ be the release rate and $C_b$ the bottleneck capacity. The first station must be able to work at rate $r$.

$$
\text{long-run output rate} = \min(r,\ C_b)
$$

$$
\text{growth of waiting work per hour} = \max(0,\ r - C_b)
$$

Here $\min$ means "the smaller of" and $\max$ means "the larger of."

### First-Principles Mechanism & Misconceptions

#### Why the extra work goes nowhere

The pile is a **stock**. Each time step:

$$
\text{new pile} = \text{old pile} + \text{inflow from Cut} - \text{outflow to Sew}
$$

The cutter controls the inflow. The sewer's capacity caps the outflow. Raising the inflow above that cap leaves the outflow unchanged, so the difference stays in the pile.

#### Misconception 1: "Keeping every station busy maximizes output"

> [!question] Predict  
> The cutter goes from 60% to 100% local utilization. By how much does the shop's hourly output rise?

> [!check]- Answer & Why  
> **Refute:** by zero. Output stays at 12 bags per hour.
>
> **Repair:** the line's capacity is the bottleneck's capacity. A high score at Cut measures activity at Cut, and here the added activity only builds the pile.

#### Misconception 2: "Any idle time is waste to remove"

Under pacing, the cutter is idle 40% of the time, or 3.2 hours per shift.

> [!question] Predict  
> Should the owner fill those 3.2 hours with more cutting?

> [!check]- Answer & Why  
> **Refute:** that creates the 64-bag pile and no extra finished bags.
>
> **Repair:** some idle time follows directly from unequal capacities. The cutter can spend it on useful tasks that do not push more bags into the line, such as maintenance or training.
>
> Sew is different. If it waits for work, finished output is lost, because idle capacity cannot be saved for later.

#### Misconception 3: "A bigger pile is always safer"

Some waiting work can keep the sewer going through a short cutter stoppage. A pile that grows all day has costs too.

> [!question] Predict  
> At minute 240, the cutting pattern slips and every strap cut from then on is too short. The fault is noticed only at packing, and cutting continues until then. How many bad bags get cut under each policy?

> [!check]- Answer & Why  
> **Paced: 2.** The first bad bag is packed 10 minutes later, at minute 250.
>
> **Busy: 56.** The first bad bag joins the pile and is not packed until minute 410. The cutter keeps producing bad pieces for those 170 minutes.
>
> **Repair:** a pile can cover one risk (an interrupted supply) while enlarging another (more defective work made before anyone sees it).

#### Where the rule stops

- **Customers do not get these bags sooner.** Both policies pack each bag at the same minute. With more orders than capacity, pacing moves waiting from the floor to the list of unstarted orders. It shortens *floor* time, not necessarily the time from order to delivery.
- **Unstarted work stays easy to change.** If an order is cancelled before release, no fabric has been cut for it.
- **Stopping growth is not draining.** Releasing exactly 12 per hour holds an existing pile steady. To shrink it, release must drop below 12 for a while.
- **Real times vary.** With uneven arrivals or task times, a strict 5-minute release can leave the sewer waiting at some moments and build a queue at others. The trace shows the logic under steady times; it does not say how much waiting work a variable line should carry.

### Contrasting Cases

#### Same shop, three release rates

| Release per hour | Output per hour | What happens | Verdict |
| --- | --- | --- | --- |
| 20 | 12 | Pile grows by 8 per hour | Too fast: overproduction |
| 12 | 12 | No growth | Paced to the bottleneck |
| 10 | 10 | Sewer idle one sixth of the time | Too slow: output lost |

#### A different setting, same structure

An office scans 50 forms per hour, and the next desk verifies 30 per hour. Scanning flat out for 6 hours leaves $(50 - 30) \times 6 = 120$ forms waiting. A form joining the back of that line waits about $120/30 = 4$ hours.

**Non-example:** the verifier working at 100% is *not* overproducing just because the local utilization is high. Overproduction depends on whether output exceeds what can be used next, not on how busy the worker looks.

#### Worked example: a testing lab

A lab draws up to 30 samples per hour, analyzes 18 per hour, and writes up 40 per hour. Times are steady and patients are plentiful. The draw desk runs flat out for 4 hours.

1. **Find the bottleneck.** The analyzer, at 18 per hour, has the lowest capacity. It caps the lab's output.
2. **Find the growth.** $30 - 18 = 12$ samples per hour join the pile, because inflow exceeds outflow.
3. **Find the pile.** $12 \times 4 = 48$ samples.
4. **Estimate the delay.** If that pile persists while the analyzer finishes 18 per hour, Little's Law gives $48/18 \approx 2.67$ hours of waiting, or about 2 hours 40 minutes.
5. **Set the pace.** Draw 18 per hour, or one every $60/18$ minutes (3 minutes 20 seconds). This matches inflow to what can leave.
6. **Read local utilization correctly.** The draw desk is at $18/30 = 60\%$. That is expected, not a fault to fix.

#### Faded example: your turn

A kitchen preps 40 meals per hour, bakes 25 per hour, and boxes 60 per hour. Prep runs flat out for a 3-hour rush, with plenty of orders and steady times.

> [!question] Fill in the blanks
>
> 1. The bottleneck is ____.
> 2. Unbaked meals after 3 hours: ____.
> 3. Approximate wait if that pile persists: ____.
> 4. Paced release: one meal every ____ minutes.
> 5. Prep's local utilization under pacing: ____.

> [!check]- Answer & Why
>
> 1. **The oven**, which has the lowest capacity.
> 2. $(40 - 25) \times 3 =$ **45 meals**. Inflow exceeds outflow by 15 per hour.
> 3. $45/25 =$ **1.8 hours** (1 hour 48 minutes). This is Little's Law applied to the waiting pile.
> 4. $60/25 =$ **2.4 minutes**, matching the oven.
> 5. $25/40 =$ **62.5%**. The unused share comes from the difference in capacities.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why does running an upstream station flat out add delay but no output? Use the words *inflow*, *outflow*, and *Little's Law*.

> [!check]- Answer & Why  
> The bottleneck caps outflow from the waiting pile. Extra inflow cannot leave, so the pile and WIP grow. By Little's Law, more WIP at the same throughput means longer flow time.

> [!question] 2. Discrimination  
> Station X (capacity 50/hour) feeds Y (35/hour), which feeds Z (80/hour). X makes 48 per hour, Y makes 35, and Z makes 35. Which station is overproducing?

> [!check]- Answer & Why  
> **X only.** It adds $48 - 35 = 13$ items per hour to the pile before Y. Y is fully used as the bottleneck. Z is at about 44% because it handles only what arrives.

> [!question] 3. Novel transfer  
> Developers can finish 9 changes per week, and a reviewer can check 6. A manager wants developers at 100%. Starting with an empty review queue, what happens over 4 weeks, and what would you do instead?

> [!check]- Answer & Why  
> The queue grows by 3 per week to **12 changes**. About 24 get reviewed, the same as under a paced policy with steady work. A change joining the back of the queue waits about $12/6 = 2$ weeks.
>
> Start new changes at about 6 per week, roughly 67% of development capacity for this work. Use the rest on tasks that add nothing to the review queue, or on help that truly raises review capacity.

> [!question] 4. Spiral link: recovery  
> The bag shop has 64 bags waiting. Sew can do 12 per hour. How long does the pile take to clear if Cut releases 12 per hour? What if it releases 8?

> [!check]- Answer & Why  
> At 12 per hour there is **no spare capacity**, so the pile never clears under steady conditions. At 8 per hour, spare capacity is 4 per hour, so it clears in $64/4 =$ **16 hours**. Preventing a pile is much easier than working one off.

> [!question] 5. Spiral link: item-minutes  
> Track only bags 1 to 3 from the five-bag table, from minute 0 to 20. Check Little's Law for both policies.

> [!check]- Answer & Why  
> **Busy:** item-minutes are $10 + 12 + 14 = 36$. Average WIP is $36/20 = 1.8$. Throughput is $3/20 = 0.15$ bags per minute, and average flow time is 12 minutes. $0.15 \times 12 = 1.8$.
>
> **Paced:** item-minutes are $30$. Average WIP is $1.5$, and $0.15 \times 10 = 1.5$.
>
> The same three bags finish in the same window. The busy policy simply holds them longer.

### Retention Anchors

**Primitives**

- **Local utilization:** how much of its own capacity one station uses.
- **Overproduction:** making more, or sooner, than can be used next.
- **Pacing:** releasing work at the rate the bottleneck can finish it.

**Cause and effect**

- Release above bottleneck capacity → pile grows → WIP rises.
- Higher WIP at the same throughput → longer flow time.
- Longer wait before a fault can be seen → more defective work made.
- Release below bottleneck capacity → bottleneck waits → output falls.

**Refuted**

- "Every station busy means maximum output." The bottleneck caps output.
- "All idle time is waste." Some is the expected result of unequal capacities.
- "A bigger pile is always safer." It also adds delay and defect exposure.

**Next:** finding the bottleneck when the evidence is messy and nobody hands you the capacities.

## Hunting the Constraint in Messy Evidence

## Hunting the Constraint in Messy Evidence

### Advance Organizer

**Goal:** find what is limiting a system's output, say what kind of limit it is, and name the evidence that would prove you wrong.

**Refresher (The Busy Trap):** keeping a non-bottleneck step busy only builds piles of unfinished work, because the bottleneck still sets how much gets finished.

**Use this procedure when** work is late or piling up, or someone proposes buying equipment or hiring and you need to know whether it will help.

A **constraint** here means whatever currently limits how much the whole system finishes. A bottleneck step is one kind of constraint, but not the only kind.

> [!question] Entry Prediction  
> A tray labelled "awaiting manager sign-off" holds 40 forms. About 20 forms arrive per day, each takes the manager 3 minutes to sign, and the working day is 480 minutes. A colleague says, "The manager is the bottleneck. Appoint a second signer."
>
> Do you agree? What else could produce that pile?

> [!check]- Answer & Why  
> Signing 20 forms needs $20 \times 3 = 60$ minutes, only one eighth of the day. The manager has plenty of time, so look for a **rule or habit** that controls *when* signing happens. For example, if the manager signs every second afternoon, the tray reaches 40 just before each session.
>
> A second signer who follows the same schedule changes little. A large pile shows where work **waits**, but not yet **why** it waits.

### Conceptual Why + Worked Example

#### The measuring stick

Start with a print shop. Orders pile up, the printing press is loud and always seems to be running, and the owner wants a second press. Before spending anything, compare what each step is **asked** to do with what it **can** do.

That comparison is the **load-to-capacity ratio**:

$$
\text{load-to-capacity ratio}=\frac{\text{minutes of work demanded per day}}{\text{minutes available per day}}
$$

- **Below 1:** the step can keep up on average.
- **Near 1:** queues form easily, because arrivals and service times vary.
- **Above 1:** the step cannot keep up, so unfinished work grows somewhere.

This differs from **utilization**, the fraction of time a step is actually busy. Utilization cannot exceed 100%. The load ratio can, because demand can ask for more time than exists.

#### The procedure

```mermaid
flowchart TD
    A["1. Map every step, handoff and rule"] --> B["2. Compute each step's load ratio from customer demand and work mix"]
    B --> C["3. Count queues and idle time more than once"]
    C --> D{"4. What fits the evidence?"}
    D -->|"Ratio near or above 1, pile waiting there"| E["Capacity bottleneck"]
    D -->|"Pile waits although people have time"| F["Policy constraint"]
    D -->|"All ratios well below 1, no lasting piles"| G["Demand constraint"]
    E --> H["5. State what would disprove your call"]
    F --> H
    G --> H
    H --> I["Recheck after any change in mix, demand, capacity or rules"]
    I --> B
```

#### Worked example: the print shop

The shop has three steps, each with one worker and 480 minutes a day. Customers order **30 logo shirts and 10 photo shirts** daily. This blend of order types is the **work mix**.

**Steps 1 and 2: map the flow and compute loads.** The flow is Design → Press → Pack.

| Step | Minutes per logo order | Minutes per photo order | Daily load | Ratio |
| --- | --- | --- | --- | --- |
| Design | 4 | 42 | $30(4)+10(42)=540$ | $540/480=1.13$ |
| Press | 12 | 6 | $30(12)+10(6)=420$ | $420/480=0.88$ |
| Pack | 6 | 6 | $30(6)+10(6)=240$ | $240/480=0.50$ |

*Why multiply by the mix?* Counting "40 orders" hides that one photo order costs Design more than ten times as much as one logo order.

**Step 3: check queues and idle time.**

| Observation | Monday | Next Monday |
| --- | --- | --- |
| Orders waiting for Design | 8 | 30 |
| Orders waiting for Press | 5 | 4 |

The press operator also has nearly two idle hours a day.

*Why it fits:* Design can finish only $40 \times 480/540 \approx 35.6$ orders a day at this mix. The pile therefore grows by about 4.4 a day, or 22 over five days. The press receives less than full demand, so it is busy only about 78% of the time.

**Step 4: name it.** Design is a **capacity bottleneck**. A second press would add capacity where time is already spare.

**Step 5: try to disprove it.** Drop this call if, under normal demand, the Design queue stops growing, the Press queue grows instead, or the designer turns out to be waiting much of the day for customer replies. The last finding would point to an approval step or rule.

#### The bottleneck moves

The owner buys a design tool that cuts photo design from 42 to 24 minutes. Recompute **every** step.

| Situation | Design | Press | Pack | What limits output |
| --- | --- | --- | --- | --- |
| Before the tool | **1.13** | 0.88 | 0.50 | Design |
| Tool, same orders | 0.75 | **0.88** | 0.50 | Demand |
| Tool, holiday mix of 40 logo and 10 photo | 0.83 | **1.13** | 0.63 | Press |

In the middle row, every step can keep up. This is a **demand constraint**: the shop finishes about as much as customers order. Press has the highest ratio, so it is next in line, but it does not yet limit daily output.

In the last row, more logo orders make Press the bottleneck. This is a **shifting bottleneck**: the limit moves when capacity, demand or work mix changes.

One trap: while the old Design backlog drains, extra orders rush downstream and Press may show a temporary pile. Judge the new pattern over time, not from the first busy afternoon.

#### A constraint need not be a person or machine

A **policy constraint** is a rule, schedule or approval practice that holds output below what the people and equipment could otherwise do. Examples include "approve only on Fridays" or "start a batch only when 50 orders have arrived."

Some rules only make items wait longer without reducing how many finish per week. Check both **throughput** (items finished per unit time) and **flow time** (time from start to finish). You will test a rule that damages both.

### Faded Example

A repair garage receives 12 jobs a day. The path is Check-in → Quote approval → Repair.

- One clerk has 480 minutes a day and spends 15 minutes per job.
- The manager needs 5 minutes per quote. A rule allows approvals **only from 4:30 to 5:00 pm**.
- Two mechanics have 960 minutes a day between them. Each repair takes 60 minutes.

| Step | Load | Time available | Ratio |
| --- | --- | --- | --- |
| Check-in | 180 min | 480 min | 0.38 |
| Quote approval | ____ | ____ | ____ |
| Repair | ____ | 960 min | ____ |

> [!question] Faded Step 1: Complete the table  
> Fill in the blanks. Which time should count as "available" for approval?

> [!check]- Answer & Why
>
> - Approval: load $12 \times 5=60$ minutes, available 30 minutes, ratio **2.0**.
> - Repair: load $12 \times 60=720$ minutes, ratio **0.75**.
>
> Count only the time the rule **permits**. Using the whole day gives $60/480=0.13$, which hides the problem. The manager is not slow. The approval window is too small.

> [!question] Faded Step 2: Predict the evidence  
> Starting with no backlog, how many quotes wait after 5 days? How busy are the mechanics? Name the constraint type and one finding that would disprove it.

> [!check]- Answer & Why  
> Only $30/5=6$ quotes are approved daily, so 6 are left over each day, giving **30 after 5 days**. Mechanics receive $6 \times 60=360$ minutes of work, so they are busy $360/960=38\%$ of the time.
>
> This is a **policy constraint**. It would be disproved if approved jobs piled up before Repair while mechanics stayed fully occupied, or if the window regularly ended with time spare and no quotes waiting.
>
> A bigger quote tray would not help. With the same throughput, holding more work in progress means longer average flow time (Little's Law: $\text{WIP}=\text{throughput}\times\text{flow time}$).

> [!question] Faded Step 3: Change the rule and recheck  
> The window becomes 90 minutes. What limits daily output now? What happens to the 30-job backlog?

> [!check]- Answer & Why  
> Approval falls to $60/90=0.67$. Repair is highest at 0.75 but still below 1, so **demand** now limits routine daily output.
>
> The backlog does not vanish at once. Mechanics have $960-720=240$ spare minutes, enough for 4 extra jobs a day. Clearing 30 jobs takes about $30/4=7.5$ days. During that recovery, mechanics will be fully busy and a queue may appear before Repair. That temporary queue comes from old work, not from higher customer demand.

### Boundary Conditions & Failure Modes

| What can mislead you | What to do |
| --- | --- |
| **One queue snapshot.** A short burst can create a pile anywhere. | Count at the same times across several days. |
| **Daily averages.** A day's ratio may be 0.6 while the lunch hour is 1.5. | Compute ratios for the busy period separately. |
| **A shared worker.** One person covers two steps. | Add both loads before dividing by that person's time. |
| **Returned work.** Defective items pass through a step again. | Include every repeat visit in its load. |
| **Downstream idle time.** An upstream limit starves later steps. | Compute their load from customer demand as well as observed arrivals. |
| **Limited waiting space.** A full shelf stops the earlier step, so the visible pile stays small. | Look for blocked workers and waiting further upstream. |
| **Hidden demand.** Customers give up when waits are long. | Record refused and abandoned requests before blaming weak demand. |

Also watch for a step that is 100% busy making items nobody has ordered. That is **overproduction**, and its busyness does not show that it limits output.

If two steps have similar ratios near 1, say the evidence is inconclusive. Queues may alternate between them, and improving one alone may gain little.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: The cake shop  
> A shop has one baker, one decorator and one packer, each with 480 minutes a day.
>
| Minutes per cake | Bake | Decorate | Box |
| --- | --- | --- | --- |
| Simple | 20 | 15 | 5 |
| Elaborate | 30 | 90 | 10 |
>
> 1. December demand is 8 simple and 5 elaborate cakes a day. Find the constraint.
> 2. January demand is 8 simple and 2 elaborate. The owner tells the baker to make extra sponge layers "so the oven stays busy." Diagnose and respond.
> 3. Name evidence that would disprove your January diagnosis.

> [!check]- Answer & Why
>
| Month | Bake | Decorate | Box |
| --- | --- | --- | --- |
| December | $310/480=0.65$ | $570/480=1.19$ | $90/480=0.19$ |
| January | $220/480=0.46$ | $300/480=0.63$ | $60/480=0.13$ |
>
> 1. **Decorating** is the capacity bottleneck, so unfinished elaborate and simple orders should accumulate there.
> 2. **Demand** is the constraint in January. Extra sponges add stock and possible waste without adding customer orders.
> 3. Evidence against it includes a queue that keeps growing under normal January orders, many customers turned away, or finished cakes held because of an approval or pickup rule.

> [!question] Transfer: The software team  
> A team receives 8 change requests a week. Weekly capacities are: coding 12, review 10, testing 9. A rule permits one release each Thursday containing **at most 5 changes**.
>
> Testers look busiest, so someone proposes hiring another tester.
>
> 1. Find and classify the constraint.
> 2. Starting empty, how large is the pre-release queue after 4 weeks?
> 3. What observation would disprove your diagnosis?
> 4. The limit rises to 10 changes. What limits output at a demand of 8? At a demand of 10?

> [!check]- Answer & Why
>
> 1. The ratios are coding $8/12=0.67$, review $8/10=0.80$, testing $8/9=0.89$ and release $8/5=1.60$. The release limit is a **policy constraint**. Another tester would not raise releases above 5.
> 2. The queue grows by $8-5=3$ each week, reaching **12**. With oldest changes released first, the next change tested has 12 ahead of it and ships in the third release after that.
> 3. The diagnosis would be wrong if tested changes did not pile up, or if releases regularly had empty places while demand stayed at 8 and work waited before testing.
> 4. At demand 8, **demand** limits output. Testing is next in line at 0.89, close enough to 1 that temporary queues are likely. At demand 10, testing reaches $10/9=1.11$ and **becomes the bottleneck**. Review and release both reach 1.00, so watch them too.

### Retention Anchors

**Decision triggers**

- A pile appears: ask what the work is waiting **for**, including permission or a scheduled time.
- Someone proposes more capacity: compute the load ratios first.
- Capacity, demand, mix or rules change: diagnose again.

**Invariants**

- Load comes from demand **and** work mix.
- A ratio above 1 cannot be sustained without unfinished or lost work.
- A constraint can be a step, a rule or demand.
- A diagnosis should state what evidence would overturn it.

**Common traps**

- "The busiest step is the constraint." It may be overproducing or clearing old work.
- "The largest pile proves a slow worker." A rule may be holding the work.
- "We already found the bottleneck." That finding describes the conditions when you measured.

**One-line recall:** *Map it, load it, watch it, name it, try to disprove it.*

## Theory of Constraints: Squeeze Before You Spend

## Theory of Constraints: Squeeze Before You Spend

### Advance Organizer

**Where you are:** Chapter 2, *The Step That Sets the Pace*, unit 15 of 44.

**What you bring:** From *Hunting the Constraint in Messy Evidence*, you can find the step that limits a line by checking where work piles up and which step has the most load for its capacity.

**What this unit solves:** You have found the bottleneck, and now you need to know what to do, in what order, before anyone spends money.

---

> [!question] Entry Prediction  
> A shop prints custom T-shirts on one heat press (a machine that fixes a design onto fabric using heat). Orders are 100 shirts a day, but only 90 get pressed. Shirts are piling up in front of the press.
>
> What should the owner do **first**?
>
> - **A.** Buy a second press for $3,000.
> - **B.** Ask the other steps to work faster.
> - **C.** Find out what the press is doing during each minute of the day.
>
> Choose one and give your reason before opening the answer.

> [!check]- Answer & Why  
> **C.** The press limits what the shop can ship, so first find out whether you are getting all the working time it could give. B does not help, because faster work at other steps cannot push more shirts through the press. A might be needed later, but right now you don't know whether the press you already own is being fully used.

---

### Concrete-to-Abstract Model

#### The shop

The shop runs one 8-hour day, which is 480 minutes. All figures below are daily averages.

| Step | Minutes per shirt | Capacity if it works all 480 min |
| --- | --- | --- |
| Prepare artwork | 2 | 240 shirts |
| **Press** | 4 | **120 shirts** |
| Fold and pack | 3 | 160 shirts |

On paper the press can do 120 a day, more than the 100 ordered. Yet it finishes only 90. The pile grows by $100 - 90 = 10$ shirts a day, so after five days 50 shirts are waiting.

A minute-by-minute log of the press shows why:

- **Lunch:** the press is switched off for 30 minutes because nobody covers it.
- **Changeovers** (re-setting the press for a different design, while nothing gets pressed): 6 per day at 10 minutes each, so 60 minutes.
- **Other duties:** the press operator answers the phone and helps pack for 30 minutes.

That is 120 lost minutes, leaving $480 - 120 = 360$ working minutes, and $360 \div 4 = 90$ shirts.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 170" role="img" style="width:100%;height:auto">  
<title>Press minutes before and after recovery (svg_diagram)</title>  
<desc>Today the press works 360 of 480 minutes. After recovery it works 450 minutes.</desc>  
<text x="0" y="40" font-size="14" fill="#888">Today</text>  
<rect x="100" y="18" width="450" height="34" fill="`#2f7d4f`" />  
<rect x="550" y="18" width="37.5" height="34" fill="`#a84b16`" />  
<rect x="587.5" y="18" width="75" height="34" fill="`#7b4391`" />  
<rect x="662.5" y="18" width="37.5" height="34" fill="`#4f5f6f`" />  
<text x="325" y="40" font-size="14" fill="#fff" text-anchor="middle">working 360 min = 90 shirts</text>  
<text x="568.75" y="40" font-size="13" fill="#fff" text-anchor="middle">L30</text>  
<text x="625" y="40" font-size="13" fill="#fff" text-anchor="middle">C60</text>  
<text x="681.25" y="40" font-size="13" fill="#fff" text-anchor="middle">O30</text>  
<text x="0" y="100" font-size="14" fill="#888">Recovered</text>  
<rect x="100" y="78" width="562.5" height="34" fill="`#2f7d4f`" />  
<rect x="662.5" y="78" width="37.5" height="34" fill="`#7b4391`" />  
<text x="381" y="100" font-size="14" fill="#fff" text-anchor="middle">working 450 min = 112.5 shirts</text>  
<text x="681.25" y="100" font-size="13" fill="#fff" text-anchor="middle">C30</text>  
<text x="100" y="145" font-size="13" fill="#888">L = lunch, C = changeovers, O = other duties (totals, not clock order)</text>  
</svg>

#### Recovering the minutes

The owner makes three changes:

1. The artwork person, who has plenty of spare time, runs the press over lunch (+30 minutes).
2. Orders with the same design are pressed together, cutting 6 changeovers to 3 (+30 minutes).
3. The artwork person takes the phone, and the packer does the packing (+30 minutes).

The press now works 450 minutes, or $450 \div 4 = 112.5$ shirts a day on average. With orders still at 100, there are 12.5 shirts of spare capacity a day, so the 50-shirt pile clears in $50 \div 12.5 = 4$ days. No machine was bought.

These changes are cheap, but they still have costs. The artwork person needs press training, and a shirt may wait longer while its design group forms.

Notice how the log names causes: "nobody covers lunch", not "the operator is careless". A cause written as a gap in the process points to something you can change.

#### The pattern: the focusing cycle

What the owner did is part of the **Theory of Constraints**, an approach developed by Eliyahu Goldratt. A **constraint** is whatever currently limits what the whole system delivers. Its **focusing cycle** is a repeatable order of moves:

```mermaid
flowchart TD
    A["1. Identify the constraint"] --> B["2. Exploit: get more from what you have"]
    B --> C["3. Subordinate: other steps serve the constraint"]
    C --> D{"Meets demand with some spare?"}
    D -- "No" --> E["4. Elevate: add capacity"]
    D -- "Yes" --> F["5. Repeat: look for the next limit"]
    E --> F
    F --> A
```

| Move | Question to ask | In the shop |
| --- | --- | --- |
| **Identify** | What limits output? | The press |
| **Exploit the constraint** | How do we get more useful work from what we already own? | Cover lunch, cut changeovers, remove side duties |
| **Subordinate** | How should everything else behave to support it? | Artwork releases orders at the press's pace, grouped by design |
| **Elevate the constraint** | What must we add to raise its capacity? | A second press, or longer press hours |
| **Repeat** | What limits output now? | Check again after any change |

"Exploit" here means "use fully". It does not mean pushing people harder or skipping their breaks: the operator still gets lunch while someone else runs the press.

**The rule underneath:** the constraint sets system capacity. In this shop, daily capacity equals the press's working minutes divided by 4. Raising either the working minutes or the number of presses raises it, and recovering minutes is usually the cheaper and quicker of the two.

**Repeat, illustrated:** suppose orders later reach 200 a day. A second press with the same fixes would allow $2 \times 112.5 = 225$. Packing can do only 160, so the bottleneck shifts to packing, and you start again there.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a blood-test clinic

The clinic is open 420 minutes a day, and 80 patients a day want tests.

| Step | Minutes per patient | Capacity on paper |
| --- | --- | --- |
| Check-in | 3 | 140 |
| Blood draw (one chair, one nurse) | 6 | 70 |
| Label and send | 2 | 210 |

**1. Identify.** The blood draw has the lowest capacity, and it is below demand. Its log shows 90 lost minutes: 42 on paperwork, 18 restocking and 30 on an uncovered break. It really delivers $(420 - 90) \div 6 = 55$ patients.  
*Why this first:* improving any other step would leave output at 55.

**2. Exploit.** The check-in clerk takes over the paperwork and restocks before opening, on paid time. A qualified colleague covers the nurse's break. Capacity becomes $420 \div 6 = 70$.  
*Why before buying:* 15 more patients a day come from a chair and nurse the clinic already pays for.

**3. Subordinate.** Book no more than about 65 patients a day for now, spread through the day, and offer others a later date.  
*Why:* arrivals and draw times vary, so booking all 70 would leave no spare capacity to recover from a slow patch. Checking in 140 people would only fill the waiting room.

**4. Elevate.** Demand of 80 still exceeds 70. Add a second chair and nurse for 2 hours a day, giving $(420 + 120) \div 6 = 90$.  
*Why now:* even with the lost minutes recovered, there is not enough capacity. The purchase is justified, and it is smaller than a full-day second chair.

**5. Repeat.** Check-in, even with its extra paperwork, can handle $(420 - 42) \div 3 = 126$. Labelling can handle 210. Both exceed demand, and so does the draw at 90. The limit is now **demand**, so buying more chair time would add nothing.

---

> [!question] Faded Practice: a bike repair shop  
> The day is 480 minutes, and 10 bikes a day arrive.
>
| Step | Minutes per bike |
| --- | --- |
| Intake | 10 |
| Repair (one mechanic, one stand) | 40 |
| Test and hand over | 15 |
>
> **Identify (done for you):** Repair is the constraint. The mechanic loses 50 minutes fetching parts, 30 on phone calls and 40 on lunch, so only 9 bikes get repaired. Six bikes are already waiting. The intake person is not qualified to repair.
>
> **Your turn:**
>
> 1. Exploit: which minutes can you recover, and what is the new capacity?
> 2. Subordinate: what should intake do?
> 3. Elevate: should the shop buy a second stand and hire a mechanic?

> [!check]- Answer & Why
>
> 1. Have the intake person gather parts the afternoon before and take the calls. This recovers 80 minutes: $(360 + 80) \div 40 = 11$ bikes a day. Lunch stays, since nobody else can do repairs.
> 2. Intake picks parts for the next jobs, handles calls, and passes bikes to the stand only as fast as it can take them. Intake still has ample capacity: $(480 - 80) \div 10 = 40$.
> 3. **Not yet.** Capacity of 11 against demand of 10 leaves 1 bike a day spare, so the 6-bike backlog clears in about 6 days. The spare is thin ($10 \div 11 \approx 91\%$ utilization), so expect queues when jobs run long. Keep watching, and elevate if demand grows or waits stay too long.

---

#### Misconception repair

> [!warning] "We have a bottleneck, so we need to buy or hire."  
> This skips a question: **how much of the existing capacity is being used?**
>
> In the T-shirt shop, a second press with the same leaks would give $2 \times 90 = 180$ shirts of capacity for 100 orders. It would cost $3,000 plus someone to run it, while the lunch gap and extra duties stayed in place. Recovering minutes gave 112.5, which was enough.
>
> Buying is sometimes right, as in the clinic. Exploiting first tells you **whether** to buy and **how much**.

> [!warning] "Keeping every step busy gets more out."  
> Recall *The Busy Trap*. If the artwork person prepared 240 shirts a day by working ahead on future orders, while the press finished 90, shipments would stay at 90 and the pile would grow by 150 a day. Subordinating means accepting idle time at other steps. A bigger pile does not add output, and it makes work wait longer.

---

### Exit Check (Production & Transfer)

> [!question] Transfer: a car wash  
> A car wash is open 600 minutes a day, and 48 cars a day arrive.
>
| Step | Minutes per car |
| --- | --- |
| Vacuum | 6 |
| Wash bay (one) | 12 |
| Dry and polish | 8 |
>
> The wash bay loses 60 minutes to an uncovered lunch, 40 to refilling soap, and 50 while the washer takes payments. The owner wants to buy a second bay.
>
> 1. **Explain:** why should recovering minutes come before buying the bay?
> 2. **Apply:** find current capacity, then give your exploit and subordinate moves.
> 3. **Extend:** demand later rises to 80 cars a day. What happens through elevate and repeat?

> [!check]- Answer & Why  
> **1. Explain.** The wash bay sets the capacity of the whole business. Some of its paid-for time produces nothing, so getting that time back raises output at little cost. It also shows how much extra capacity is truly needed. Buying first could mean paying for a bay to make up for gaps in scheduling.
>
> **2. Apply.** Current capacity is $(600 - 150) \div 12 = 37.5$ cars, so the queue grows by about 10.5 cars a day.
>
> - **Exploit:** the vacuum worker covers lunch and takes payments, and soap is refilled before opening. The bay can then reach $600 \div 12 = 50$.
> - **Subordinate:** vacuum cars only at the wash bay's pace. The vacuum worker can still handle $(600 - 110) \div 6 \approx 81$ cars.
> - **Elevate?** Not yet, since 50 exceeds 48. Spare capacity is very thin (96% utilization), so expect waits and slow backlog recovery. If customers will not tolerate them, that is a reason to consider adding capacity.
>
> **3. Extend.** Demand of 80 exceeds 50, so elevate: a second bay with its own washer allows up to 100. Then repeat. Dry and polish handles only $600 \div 8 = 75$, which is below demand. It is the new constraint, so exploit **its** lost minutes before buying anything for it.

---

### Retention Anchors

**Core primitives**

- **Focusing cycle:** identify, exploit, subordinate, elevate, repeat.
- **Exploit:** get more useful work from the constraint you already have.
- **Elevate:** add to the constraint's capacity, usually by spending money or staff time.
- **Subordinate:** other steps follow the constraint's pace and help it.

**Causal edges**

- Recovered constraint minutes → higher constraint capacity → higher system capacity.
- Release faster than the constraint can work → growing pile → longer waits, with no extra output.
- Constraint capacity raised enough → a different step, or demand, becomes the limit.

**Boundary conditions**

- If the constraint has few recoverable minutes, exploiting gains little and you move on to elevating sooner.
- If the limit is a rule (a policy constraint) or too few orders (a demand constraint), more equipment will not help.
- Capacity barely above average demand still produces queues, because arrivals and work times vary.
- Exploiting never justifies removing people's breaks or cutting safety steps.

## Protecting the Bottleneck

## Protecting the Bottleneck

### Advance Organizer

You can already find the **bottleneck**, the step whose capacity limits the whole system. You also know to get the most out of it before spending money to enlarge it.

Two earlier ideas matter here:

- **Squeeze Before You Spend:** first *exploit* the constraint (another word for the bottleneck), meaning waste none of the capacity it already has.
- **Same Average, Longer Line:** uneven timing causes waiting even when average rates look comfortable.

This unit gives you two cheap ways to exploit a bottleneck: keep it from running out of work, and keep it from working on bad items.

> [!question] Entry Prediction  
> A bakery has three steps: **Shaping** (15 trays/hour) → **Oven** (10 trays/hour) → **Boxing** (20 trays/hour). Customers would buy more than the oven can bake. The shift is 8 hours, no trays are waiting anywhere, and there is plenty of room to set down baked trays.
>
> Mid-morning, one of these happens:
>
> - **A:** the shaper stops for 30 minutes.
> - **B:** the boxer stops for 30 minutes.
>
> How many trays of the day's output does each stop cost? Commit to two numbers.

> [!check]- Answer & Why  
> **A costs 5 trays. B costs 0.**
>
> In A, the oven runs out of trays and sits empty for half an hour. It has no spare time later to make this up. In B, the oven keeps baking, trays pile up briefly, and the boxer's extra speed clears them.
>
> The stops are equally long. What differs is whose time was lost.

### Intuition to Formalism (Concreteness Fading)

#### Scene 1: The oven's lost half hour

The oven can bake $10 \times 8 = 80$ trays per shift. When the shaper stops and nothing is waiting, the oven is **starved**: able to work, but with nothing to work on.

Those 30 minutes are gone, because idle capacity cannot be saved for later. The day ends at 75 trays.

The boxer is different. A 30-minute stop leaves 5 trays waiting. Boxing can handle 20 per hour while only 10 arrive, so its spare 10 per hour clears the pile in 30 minutes.

> **Bottleneck time lost is system time lost.** An hour lost at the bottleneck is an hour of output lost by the whole system. A short stop at a step with spare capacity can usually be recovered.

#### Scene 2: Put a few trays in front of the oven

Now start the shift with 5 shaped trays waiting at the oven door. This small, deliberate stock is a **constraint buffer**.

```mermaid
flowchart LR
    S["Shaping<br/>15 trays/h"] --> B[("Constraint buffer<br/>target: 5 trays")]
    B --> O["Oven (bottleneck)<br/>10 trays/h"]
    O --> R[("Open rack space<br/>kept mostly empty")]
    R --> P["Boxing<br/>20 trays/h"]
```

Suppose the shaper now stops for 30 minutes:

| Time window | Shaping adds | Oven takes | Buffer at end | Oven working? |
| --- | --- | --- | --- | --- |
| Before the stop | — | — | 5 | Yes |
| 30 min, shaper away | 0 | 5 | 0 | Yes |
| Next 60 min, shaper at full speed | 15 | 10 | 5 | Yes |
| After that, shaper matches the oven | 10 per hour | 10 per hour | 5 | Yes |

The oven never notices the stop. The shaper's **spare capacity** (5 trays per hour) rebuilds the buffer in one hour, then shaping drops back to the oven's pace.

Idle capacity cannot be saved, but **work done ahead can**. The buffer is that work, parked where the bottleneck can reach it.

#### Scene 3: The bad tray

In the long run, 1 tray in 10 leaves shaping with the wrong filling and cannot be sold. It currently gets noticed at boxing.

| Where bad trays are caught | Oven slots used | Bad trays baked | Good trays per shift |
| --- | --- | --- | --- |
| At boxing, after the oven | 80 | 8 | 72 |
| Just before the oven | 80 | 0 | 80 |

To fill all 80 slots with good trays, shaping must make $x$ trays where $0.9x = 80$, so $x \approx 89$. That is about 11 per hour, well within its 15.

This is a **quality check before the constraint**: remove bad items before they use bottleneck time. Assume here that the check catches every bad tray and that the shaper does it, so the oven never waits for it.

#### The general rules

When demand is at least as large as bottleneck capacity $C_b$, and the bottleneck has no unused time later:

$$
\text{output lost} = C_b \times t_{\text{idle}}
$$

To cover a feeding step that stops for a time $t_{\text{stop}}$, the buffer needs:

$$
B = C_b \times t_{\text{stop}}
$$

To refill it, the feeding step (capacity $C_u$) must be faster than the bottleneck:

$$
t_{\text{refill}} = \frac{B}{C_u - C_b}
$$

The buffer is not free. By Little's Law, a full buffer adds this much waiting to each item:

$$
\text{added flow time} = \frac{B}{\text{throughput}}
$$

For the bakery: $B = 10 \times 0.5 = 5$ trays, refill takes $5 / 5 = 1$ hour, and each tray waits an extra $5 / 10$ hour, or 30 minutes.

#### Worked example: T-shirt printing

Artwork prep (30 shirts/h) → heat press (20/h) → folding (50/h). Orders are plentiful. Prep's longest ordinary stop is 15 minutes, and 5% of prepared shirts have a crooked stencil.

1. **Find the constraint.** The press, at 20/h, is the slowest and demand exceeds it. Protection is worth paying for only here.
2. **Size the buffer.** $20 \times 0.25 = 5$ shirts. This is what the press would use while prep is stopped.
3. **Check that it can refill.** $5 / (30 - 20) = 0.5$ h. A second stop inside that half hour might not be fully covered. Since 5% are rejected, good shirts really arrive at 28.5/h, so refill takes about 35 minutes.
4. **Price the delay.** $5 / 20$ h = 15 extra minutes per shirt. You are trading waiting time for protected output.
5. **Place the check.** Inspect stencils before shirts join the buffer. Over 8 hours the press has 160 slots, and 5% of them is 8 shirts saved. It also keeps bad shirts from posing as protection in the buffer.

> [!question] Faded Example: a records office  
> Folder prep (25 folders/h) → scanner (15/h) → filing (30/h). There is always a pile of records to digitize. Prep's longest ordinary stop is 20 minutes. Some folders are missing a required page, which is discovered at filing.
>
> Step 1 is done for you: the **scanner** is the constraint.
>
> Now find (2) the buffer size, (3) the refill time ignoring rejected folders, (4) the added wait, and (5) where the page check goes.

> [!check]- Answer & Why  
> 2. $15 \times \tfrac{1}{3} = 5$ folders, which is what the scanner consumes during one stop.  
> 3. $5 / (25 - 15) = 0.5$ h, because only prep's spare 10 per hour goes into rebuilding.  
> 4. $5 / 15$ h = 20 minutes per folder.  
> 5. Before the buffer and the scanner, done during prep. An incomplete folder that gets scanned uses scanner time that must be spent again after the page is found.

### First-Principles Mechanism & Misconceptions

**Why location matters.** A step with spare capacity can repay lost time out of that spare capacity. The bottleneck has none. So protection belongs where a loss cannot be repaid.

#### Misconception 1: "A buffer reduces risk equally wherever it sits"

> [!question] Predict  
> A manager puts 5 baked trays between the oven and boxing "for safety". Nothing waits before the oven. The shaper stops for 30 minutes. How many trays does the day lose?

> [!check]- Answer & Why  
> **Still 5.** The stored trays keep the boxer busy, but the boxer's time was never limiting output. The oven still has nothing to bake.

**Refute it** by comparing the same 5 trays in two places:

| 5 trays placed | Output saved in a 30-minute shaper stop | Added wait per tray |
| --- | --- | --- |
| Before the oven | 5 trays | 30 min |
| After the oven | 0 trays | 30 min |

**Repair:** a buffer protects the step it feeds from interruptions *upstream*. Put it in front of the constraint.

After the oven, what protects output is **empty space**. If boxing stops and the rack fills up, the oven is **blocked**: it has nowhere to put finished work, and its time is lost just as surely.

Bigger is not automatically safer either. Holding 20 trays before the oven adds 2 hours of waiting, and dough left that long can collapse.

Keeping the shaper busy at 15/h all day is the Busy Trap again. The extra trays pile up, while the oven still bakes only 10 per hour.

#### Misconception 2: "A bad item costs the same before and after the bottleneck"

> [!question] Predict  
> Materials cost ₱40 per tray and a good tray sells for ₱200. Compared with a perfect day, what does one bad tray cost if it is pulled out before the oven? What if it is baked?

> [!check]- Answer & Why  
> **Before: ₱40. After: ₱200.**
>
> Pulled early, you lose its ingredients, the shaper remakes it using spare time, and you still sell 80 trays. Baked, it takes one of 80 oven slots. You use ingredients for 80 trays but sell only 79, so you are down one full sale.

**Refute:** the tray is equally ruined in both cases, yet the loss is five times larger.

**Repair:** price a bad item by what cannot be replaced. After the bottleneck, every item carries bottleneck time, so handle it carefully too.

#### Where these rules stop

- **Demand is the limit.** If customers buy only 8 trays per hour, the oven has spare time and can usually recover a short stop or a rebake.
- **The oven itself breaks.** Trays waiting in front of it cannot help. Reduce the oven's own stops instead.
- **Stops come back to back.** The buffer may not have refilled. A buffer sized for ordinary stops will not cover every rare one.
- **The bottleneck moves.** After enlarging the oven, find the constraint again and move the buffer and check.
- **Bad trays keep appearing.** A check limits the damage but does not remove the cause. "The shaper was careless" is not a finished explanation. Ask what made the mistake easy, such as two similar fillings in unlabeled tubs.

### Contrasting Cases

|  | Example A: dental clinic | Example B: software team | Non-example: juice stall |
| --- | --- | --- | --- |
| What limits output | The dentist | The single code reviewer | Customers: 20 cups/h against a blender that can make 60 |
| Buffer | One patient ready and waiting | A few changes ready for review | 30 portions of cut fruit |
| Check | Forms and X-ray confirmed before the patient goes in | Automatic tests run before review | Fruit checked before blending |
| Does the buffer protect sales or output much? | Yes, the dentist is not left waiting | Yes, the reviewer is not left waiting | Little: a short blender wait can be recovered |
| Main effect of extra stock | Longer waits for patients | Older, staler changes | Delay and spoiled fruit |

The juice stall's check may still save fruit. It does not create sales, because blender time is not what limits them. A stall with sharp lunchtime rushes would need a fresh look, since the blender could become the limit for that period.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why an hour lost at the bottleneck differs from an hour lost elsewhere.

> [!check]- Answer & Why  
> The bottleneck has no spare capacity, so it cannot repay the hour, and the system's output drops by what it would have produced. Another step can often repay the hour from spare capacity, provided there is time to catch up and it does not starve or block the bottleneck meanwhile.

> [!question] 2. Discrimination  
> Cutting (12 chairs/h) → painting (8/h) → assembly (14/h). Demand is high. Which proposals can raise or protect output?
>
> - (a) Store 6 painted chairs before assembly.
> - (b) Store 4 cut chairs before painting.
> - (c) Inspect for cracked wood after painting.
> - (d) Inspect for cracked wood before painting.

> [!check]- Answer & Why  
> **(b) and (d).** Painting is the constraint. (b) keeps it fed when cutting stops. (d) keeps cracked chairs from using paint time. (a) protects assembly, which can catch up. (c) finds the crack after the scarce time has been spent.

> [!question] 3. Novel transfer  
> Sample preparation (40/h) → analyzer (30/h, one sample at a time) → reporting (60/h). Samples are plentiful and the day is 10 hours. Preparation's longest ordinary stop is 10 minutes. 6% of samples are mislabeled, must be rejected, and are currently caught at reporting.
>
> Design the protection and estimate the gain in usable results per day.

> [!check]- Answer & Why
>
> - **Constraint:** the analyzer.
> - **Buffer:** $30 \times \tfrac{1}{6} = 5$ checked samples before it, adding 10 minutes of waiting.
> - **Check:** verify labels before samples join the buffer, without using analyzer time.
> - **Gain:** 300 slots per day. Currently 6% are wasted, giving 282 usable results. With the early check, up to 300, a gain of **18**.
> - **Feasibility:** preparation needs $300 / 0.94 \approx 319$ samples per day, about 32/h, within its 40. Good samples arrive at up to 37.6/h, so refilling takes about 40 minutes.
>
> The estimate assumes a perfect check and samples that can safely wait 10 minutes.

> [!question] 4. Spiral link: item-minutes and the Busy Trap  
> In the bakery, a stack of 12 trays sits between the oven and boxing for a whole 8-hour shift, while 80 trays pass through. It was built so boxing "always has something to do". Find the tray-minutes of waiting, the average added wait per tray, and the added output.

> [!check]- Answer & Why
>
> - **Tray-minutes:** $12 \times 480 = 5760$.
> - **Added wait:** $5760 / 80 = 72$ minutes per tray.
> - **Cross-check with Little's Law:** $12 / 10$ per hour $= 1.2$ h, which is 72 minutes.
> - **Added output:** zero. Keeping boxing busy raises its local utilization, but the oven still sets the pace.

### Retention Anchors

**Primitives**

- **Bottleneck time lost is system time lost**, when demand is waiting and there is no later slack.
- **Constraint buffer:** a small stock just before the bottleneck, rebuilt using upstream spare capacity.
- **Early quality check:** reject bad items before they use bottleneck time.

**Cause → effect**

- Feeding step stops, no buffer → bottleneck starves → output is lost.
- Feeding step stops, enough buffer → bottleneck keeps working → output is protected.
- Downstream space fills → bottleneck is blocked → output is lost.
- Bad item reaches the bottleneck → scarce time is consumed → one good item is displaced.
- Stock sits where it protects nothing → flow time grows → output does not.

**Refuted**

- "A buffer helps equally anywhere." It helps according to what it protects.
- "A bad item costs the same anywhere." After the bottleneck it has used time you cannot replace.
- "Keeping everyone busy maximizes output." The bottleneck sets the output.

## Chapter 2 Synthesis: The Step That Sets the Pace

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    MAP["Map the flow: steps, handoffs, waits, capacities"] --> LOAD["Compare demand and work mix with capacity"]
    LOAD --> EVID["Watch the work: what is it waiting for?"]
    EVID --> CON{"Name the constraint, then try to disprove it"}

    CON -->|"a rule"| RULE["Change or test the rule"]
    CON -->|"too little demand"| DEM["More capacity adds no output"]
    CON -->|"a step"| OUT["Bottleneck capacity caps system output"]

    OUT --> REL{"How fast is work released?"}
    REL -->|"faster than bottleneck"| PILE["Pile and WIP grow"]
    PILE --> SLOW["Longer flow time, later fault detection"]
    REL -->|"slower than bottleneck"| STARVE["Bottleneck starves, output falls"]
    REL -->|"paced to bottleneck"| EXP["Exploit: recover useful bottleneck time"]

    EXP --> BUF["Buffer before it, space after it"]
    EXP --> QC["Check quality before it"]
    EXP --> COVER["Cover avoidable stops, keep breaks and safety"]

    BUF --> MORE{"Still short of demand?"}
    QC --> MORE
    COVER --> MORE
    MORE -->|"yes"| ELEV["Elevate: add capacity"]
    MORE -->|"no"| RECHECK["Recheck when demand, mix, rules or capacity change"]
    ELEV --> RECHECK
    RECHECK --> LOAD
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure if you mix them up |
| --- | --- | --- | --- |
| **A: Bottleneck** vs **B: Busiest-looking step** | The step has the highest load compared with its capacity, and it limits output | The step is active but may be overproducing or clearing old work | You add capacity where it produces nothing extra |
| **A: Constraint buffer** vs **B: Overproduction pile** | A small, deliberate stock protects the bottleneck from upstream stops | Work is released faster or sooner than it can be used | A protective stock gets removed, or a wasteful pile gets defended |
| **A: Starved** vs **B: Blocked** | The step has no work coming in | The step has nowhere to put finished work | You fix the feeding side when the problem is downstream, or the reverse |
| **A: Exploit** vs **B: Elevate** | Useful time is being lost at the constraint | Recoverable time is small or used up, and demand is still unmet | You spend money while free capacity sits unused |
| **A: Exploit** vs **B: Subordinate** | You change how the constraint's own time is used | You change how *other* steps behave to help the constraint | Other steps keep maximizing their own output and flood the line |
| **A: Capacity constraint** vs **B: Policy constraint** | Work waits because the step cannot process it fast enough | Work waits for permission, a schedule or a batch rule | You hire people to solve a timetable problem |
| **A: Utilization** vs **B: Throughput** | You ask how much of one station's capacity is used | You ask how much finished, usable work leaves the system | Everyone looks busy while output stays flat |

### Interleaved Practice Set

> [!question] Problem 1: The bakery's new boxing machine  
> A bakery line runs Prep (40 trays/hour), then Oven (24 trays/hour), then Boxing (30 trays/hour). Demand is 35 trays/hour. The owner wants a boxing machine that does 45 trays/hour and tells Prep to "never stop".
>
> 1. What will output be after the new machine arrives?
> 2. If Prep runs flat out for 3 hours, starting with no pile, what happens before the Oven?
> 3. What should Prep do instead?

> [!check]- Answer & Why
>
> 1. **24 trays/hour, unchanged.** The Oven has the smallest capacity, so faster boxing adds nothing.
> 2. The pile grows by 40 − 24 = 16 trays/hour, reaching **48 trays**. A tray joining the back of that pile waits about 48 ÷ 24 = **2 hours**, if trays are baked in order. A fault made at Prep could also go unnoticed for longer.
> 3. **Release about 24 trays/hour**, keeping a small buffer before the Oven. Prep then uses 24 ÷ 40 = 60% of its capacity. Its idle time is expected, because the capacities are unequal.

> [!question] Problem 2: The second cutter  
> A laser cutter is the bottleneck. It can cut 30 parts/hour over an 8-hour shift, and demand is higher than that. On a typical shift:
>
> - it stops for 30 minutes while its operator is at lunch
> - it waits 20 minutes because of an upstream jam
> - 12 of the parts it cuts were already faulty when they arrived
>
> Upstream steps have spare capacity. The manager wants to buy a second cutter. What would you try first, and how much could it gain?

> [!check]- Answer & Why  
> The ideal is 8 × 30 = 240 good parts. The losses are 15 (lunch) + 10 (jam) + 12 (faulty parts) = 37, leaving **203 good parts**.
>
> Try these first:
>
> - **Arrange relief cover** so the cutter runs while the operator still takes a full lunch.
> - **Hold a buffer of about 10 parts**, enough for a 20-minute jam, and rebuild it afterwards using upstream spare capacity.
> - **Inspect before the cutter**, and make replacements for rejected parts upstream.
>
> Together these could recover **up to 37 parts per shift**, about 18% more than now. If demand is still unmet, then consider the second cutter. Fixing the jam itself would also help.

> [!question] Problem 3: The tall stack on the manager's desk  
> A lender receives 40 applications a day. Data entry can handle 48 a day and credit checks 44 a day. A manager could approve 120 a day if working through them as they arrived, but signs them all in one batch at 4 p.m. The biggest pile is in front of the manager. A colleague says, "Hire a second approver."
>
> What is actually limiting the system, and how would you test your answer?

> [!check]- Answer & Why  
> Load ratios are: data entry 40 ÷ 48 = 0.83, credit check 40 ÷ 44 = 0.91, approval 40 ÷ 120 = 0.33.
>
> No step is overloaded, so **demand limits daily output**. The pile and much of the delay come from the **4 p.m. batch rule**: the work is waiting for a scheduled time, not for a person. A second approver on the same schedule would not remove that wait.
>
> **Test:** have the manager sign several times a day for a week. The diagnosis would be weakened if waiting time and the pile barely changed.
>
> Credit checks may still form short queues, since 0.91 leaves little room for uneven arrivals and work times.

> [!question] Problem 4: The team that "already found the bottleneck"  
> A workshop has two stations, Cut and Finish, each with 480 working minutes a day. Every item takes 6 minutes at Cut. Finish takes 4 minutes for a simple item and 12 for a custom one.
>
> Last month's daily orders were 60 simple and 10 custom. This month they are 30 simple and 40 custom. The team still paces work to Cut and releases all 70 orders each day.
>
> Where is the constraint now, and what should change?

> [!check]- Answer & Why
>
| Station | Last month | This month |
| --- | --- | --- |
| Cut | 420 ÷ 480 = 0.88 | 420 ÷ 480 = 0.88 |
| Finish | 360 ÷ 480 = 0.75 | 600 ÷ 480 = **1.25** |
>
> The total number of orders is the same, but the **mix moved the bottleneck to Finish**. At this month's mix, Finish can complete about **56 items a day** (24 simple and 32 custom). Releasing 70 adds about 14 unfinished items a day, or 70 after five days.
>
> Pace release to Finish, move the buffer in front of it and check quality before it. Then recover lost Finish time before adding capacity. Tell customers or adjust order intake too, because pacing alone does not meet the extra demand.

### Novel Transfer Challenge

> [!question] The blood donation drive  
> Donors at a community drive pass through four steps:
>
| Step | Capacity |
| --- | --- |
| Registration | 30 people/hour |
| Health screening | 15 people/hour (4 minutes each) |
| Donation beds | 18 people/hour (6 beds, 20 minutes each) |
| Rest and refreshments | 40 people/hour |
>
> About 22 people arrive each hour. One in five is turned away **at screening** for lacking ID or being under age, after using a full 4-minute slot. For this exercise, assume there are no other reasons for turning people away.
>
> The screener also spends 1 of the 4 minutes copying non-medical details onto a form. The organizer proposes adding a second registration desk and telling donors to rest for less time.
>
> 1. What limits output now, and how many people donate per hour?
> 2. What is wrong with the proposal?
> 3. What would you change, and what limits the system afterwards?

> [!check]- Answer & Why  
> **1. Screening is the bottleneck.** It sees 15 people an hour, and one in five is turned away, so only **12 donate per hour**. The screening queue grows by about 22 − 15 = 7 people an hour.
>
> **2. Neither change targets the constraint.** Registration already has spare capacity. The rest area is not limiting output either, and resting is a safety step that should not be shortened.
>
> **3. Protect the screener's time:**
>
> - **Check ID and age at registration.** About 22 × 4/5 = 17.6 eligible people an hour then head to screening. Output rises to 15 an hour, assuming registration can absorb the quick check.
> - **Have a volunteer do the non-medical copying.** Screening drops to 3 minutes, or 20 people an hour. All medical questions and checks stay.
>
> Output becomes about **17.6 donors an hour**, roughly 47% more than before. On average, **demand now limits output**. The beds are very close behind at 17.6 ÷ 18 = 0.98, so uneven arrivals will still cause queues there.
>
> If more eligible donors started arriving, the beds would become the bottleneck. Watch the bed queue, and check that screening really takes 3 minutes. If screening queues keep growing, revisit the diagnosis.


# Loops and Lags

## Loops That Amplify, Loops That Correct

## Loops That Amplify, Loops That Correct

### Advance Organizer

So far you have followed work as it arrives, waits, gets done, and piles up when a bottleneck (the step that limits the whole system) cannot keep up. Those explanations mostly ran one way: more demand, longer queue.

This unit adds what happens when **the queue changes the very things that feed or drain it**. A big pile can change how people work, which changes the pile.

**The problem this solves:** a defect report or a backlog keeps coming back although "the cause" was dealt with. Often the cause travels in a circle.

One refresher, because everything here rests on it. A **stock** is an amount that has piled up, and it changes only through what flows in and what flows out. On a time-series graph, the steepness shows how much that amount changes per step.

> [!question] Entry Prediction  
> A phone repair shop has a closing check: each repaired phone is tested, and any failure goes back into the waiting pile. On a normal day, as many phones pass as arrive, so the pile holds steady.
>
> One day a surprise delivery leaves **25 extra** phones waiting. Arrivals then return to normal. Technicians who see a big pile hurry, and hurried repairs fail the check more often.
>
> If nobody does anything, will the extra pile **shrink**, **stay at 25**, or **grow**? Commit to an answer and one reason.

> [!check]- Answer & Why  
> In this story it **grows**. The 25 extra phones cause hurrying, hurrying causes extra failures, and the failures go back into the pile. The bigger pile then causes still more hurrying.
>
> "It stays at 25, because arrivals are back to normal" looks only at outside arrivals. The pile now has a second inflow that it creates itself.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Name things that can go up or down

From the story, take three quantities:

- **Extra jobs waiting:** how far the pile is above normal.
- **Rush per job:** how hurried each repair is.
- **Failed checks:** how many phones go back into the pile.

"Careless technicians" is not on the list. It is a judgment, and you cannot trace it up and down.

#### Step 2: Mark each cause-and-effect arrow

**Causal link direction** says which way an effect moves when you change its cause and hold everything else fixed.

| Mark | Meaning | If the cause goes up | If the cause goes down |
| --- | --- | --- | --- |
| **+** (same direction) | Effect moves with the cause | Effect is higher than it would have been | Effect is lower than it would have been |
| **−** (opposite direction) | Effect moves against the cause | Effect is lower than it would have been | Effect is higher than it would have been |

The signs do **not** mean good and bad. "Than it would have been" matters too: fewer failed checks make the pile smaller than it otherwise would be, yet the pile can still be rising if other inflows are large.

#### Step 3: Worked example 1, follow the nudge all the way around

A **nudge** is an imagined small push on one quantity. A **loop** is a chain of causal links that returns to where it started.

```mermaid
flowchart LR
    W["Extra jobs waiting"] -->|"+"| R["Rush per job"]
    R -->|"+"| F["Failed checks"]
    F -->|"+"| W
```

| Trace | What happens | Why |
| --- | --- | --- |
| Nudge | Extra jobs waiting goes **up** | Pick any starting point and direction |
| Link 1 (+) | Rush goes **up** | A visible pile makes people hurry |
| Link 2 (+) | Failed checks go **up** | Hurried work misses things |
| Link 3 (+) | Extra jobs waiting goes **up** | Failed phones rejoin the pile |
| Compare | Started up, returned **up** | The loop adds to the original push |

This is a **reinforcing loop**: a change travels around and comes back pushing in the **same** direction.

Now with numbers. Suppose every extra job waiting causes 0.2 extra failed checks per day. The update rule is:

$$
\text{extra tomorrow} = \text{extra today} + 0.2 \times \text{extra today}
$$

| Day | Extra at start | Added by failures | Extra at end |
| --- | --- | --- | --- |
| 1 | 25 | +5 | 30 |
| 2 | 30 | +6 | 36 |
| 3 | 36 | +7.2 | 43.2 |

Decimals are fine here: read them as averages. Arrivals never changed after the surprise, yet the pile keeps climbing.

#### Step 4: Worked example 2, a loop that pushes back

The owner now allows overtime whenever the pile is above normal.

```mermaid
flowchart LR
    W["Extra jobs waiting"] -->|"+"| O["Overtime hours"]
    O -->|"+"| D["Jobs passed per day"]
    D -->|"−"| W
```

| Trace | What happens | Why |
| --- | --- | --- |
| Nudge | Extra jobs waiting goes **up** | Same starting nudge as before |
| Link 1 (+) | Overtime goes **up** | The owner responds to the pile |
| Link 2 (+) | Jobs passed goes **up** | More working hours at the bench |
| Link 3 (−) | Extra jobs waiting goes **down** | Passed jobs leave the pile |
| Compare | Started up, returned **down** | The loop opposes the original push |

This is a **balancing loop**: a change travels around and comes back pushing in the **opposite** direction.

Take overtime by itself (leave failures aside), clearing 0.4 extra jobs per day for each extra job waiting. The pile goes $25 \to 15 \to 9 \to 5.4$. It moves back toward normal.

#### Step 5: Your turn (faded example)

Hurrying also has a second effect: each repair takes less time, so more phones leave the bench per day.

> [!question] Complete the trace  
> Links: extra jobs waiting → rush per job → phones finished per day → extra jobs waiting.
>
> 1. Mark each link + or −.
> 2. Nudge "extra jobs waiting" up and follow it around.
> 3. Name the loop type.

> [!check]- Answer & Why
>
> 1. Waiting → rush is **+**. Rush → finished is **+**. Finished → waiting is **−**, because finished phones leave the pile.
> 2. Waiting up, rush up, finished up, waiting **down**.
> 3. **Balancing.** The nudge came back reversed.
>
> "Rush" now sits in two loops: hurrying drains the pile through speed and refills it through failures. To keep the numbers simple, treat the 0.2 figure above as the **net** extra work from rushing, after subtracting the speed gained.

#### The invariant rule

> **Pick a quantity. Nudge it. Follow every link until you return.**  
> Returns in the same direction: **reinforcing**.  
> Returns in the opposite direction: **balancing**.

### First-Principles Mechanism & Misconceptions

#### Why loops behave differently from straight chains

In a straight chain, a push ends at the last effect. In a loop, the last effect is also a new cause at the start, so the system responds to its own response.

**A shortcut:** count the − links around the loop. Each one flips the direction once, and two flips cancel.

- An even number of − links (including zero) means reinforcing.
- An odd number means balancing.

Use the shortcut only after checking each link's sign with a concrete "if this goes up, then what?"

#### Where the rule has limits

- **A link must be causal.** Two things that rise together need not affect each other.
- **A link can stop working.** Overtime cannot exceed the hours people can work. A pile cannot fall below zero.
- **Loop type is not loop strength.** The type tells you which way a loop pushes, not how hard.

#### Which loop is winning?

Put both the failure loop and the overtime loop to work, and suppose overtime can clear **at most 6** extra jobs per day. Failures add $0.2 \times \text{extra}$.

| Extra today | Failures add | Overtime removes | Extra tomorrow |
| --- | --- | --- | --- |
| 25 | +5 | −6 | 24 (shrinking) |
| 30 | +6 | −6 | 30 (holding) |
| 40 | +8 | −6 | 42 (growing) |

The dividing point is where the two flows match:

$$
0.2x = 6 \quad\Rightarrow\quad x = 30
$$

The diagram is the same in all three rows, but the behavior differs. Below 30 the overtime loop is stronger; above 30 the failure loop is.

**Highest-leverage fix in this story:** weaken the link from pile to rushing, for example by making testing a fixed step that is not shortened when the pile is large. If that halves the failure effect to 0.1, the dividing point becomes $0.1x = 6$, so $x = 60$. A pile of 40 now shrinks. It also saves bench time: if the bench is the bottleneck, every redone repair uses up system capacity.

#### Misconception 1: "Reinforcing is good, balancing is bad" (or the reverse)

> [!question] Predict  
> The shop has this rule: "When the pile gets smaller, move a technician to the sales counter." Is the resulting loop reinforcing or balancing? Does it help someone trying to shrink the pile?

> [!check]- Answer & Why  
> **Refute:** "Balancing" sounds healthy, but this loop works against improvement.
>
> Pile down → technicians at the bench down (**+** link) → jobs passed down (**+**) → pile up (**−**). One − link, so it is **balancing**. It pushes the pile back up after you shrink it. This is a policy constraint: a rule is holding performance in place.
>
> **Repair:** the loop type describes the *direction of the push*, never its value. A reinforcing loop can help too: a smaller pile means less rushing, fewer failures, and a still smaller pile.

#### Misconception 2: "Find the person who made the mistake and you have found the cause"

> [!question] Predict  
> A phone comes back because a technician left a screw out. The manager's report reads: "Phone failed ← screw missing ← technician error. Action: warn the technician." In this shop, will that stop the pile from growing?

> [!check]- Answer & Why  
> **Refute:** probably not. The chain stops too early. Why was the screw missed? Rush. Why the rush? A large pile. Why was the pile large? Partly because earlier rushed repairs came back. The trace has returned to its start.
>
> A replacement technician facing the same pile and the same pressure meets the same loop.
>
> **Repair:** treat "human error" as a point to keep asking from. Find what changes the chance of error, then check whether the error feeds back into that. Individual skill can still matter, but it is one link to examine, not an automatic endpoint.

This also warns against seeing a waiting pile as harmless protection. A small buffer can keep a bottleneck supplied. A large visible pile that makes people rush can create new work.

### Contrasting Cases

| Situation | Loop and link signs | Type | Desirable? |
| --- | --- | --- | --- |
| **Software defects** | Open bugs →(+) time on urgent fixes →(−) time testing new code →(−) new bugs →(+) open bugs | Reinforcing (two − links) | Harmful when bugs are rising |
| **Café line** | Line length →(+) people who give up and leave →(−) line length | Balancing (one − link) | Harmful for sales, though it limits the line |
| **Cross-training** | Trained workers →(+) people taught per month →(+) trained workers | Reinforcing (no − links) | Helpful |
| **Non-example** | Supplier ships late → screens run out → screen repairs stop | Not a loop: nothing returns to the supplier | A straight chain |

Compare the first two rows. The software loop contains − links yet is reinforcing, so "it has a minus sign" does not make a loop balancing. The café loop corrects the line's length by losing customers, which the owner does not want.

The non-example would become a loop only if stopped repairs actually changed the supplier's behavior. Do not draw a return arrow unless you can say how that cause works.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> What does a − mark on the link A → B mean? How do you classify a whole loop without counting signs?

> [!check]- Answer & Why  
> With everything else fixed, if A goes up, B is lower than it would have been; if A goes down, B is higher.
>
> To classify the loop, nudge one quantity and follow the effect back to it. Same direction is reinforcing; opposite direction is balancing. This works because it tests what the loop does to a change.

> [!question] 2. Discrimination  
> Classify each loop.
>
> - **A:** Stock on a shop shelf → trips to restock from the back room → stock on the shelf.
> - **B:** Unanswered messages → time spent hunting through the inbox → messages answered per hour → unanswered messages.

> [!check]- Answer & Why  
> **A is balancing.** Shelf stock down → restocking trips up (**−**) → shelf stock up (**+**). The original fall is opposed.
>
> **B is reinforcing.** Unanswered up → hunting up (**+**) → answered per hour down (**−**) → unanswered up (**−**). Two reversals cancel, so the nudge returns in its original direction.

> [!question] 3. Novel transfer  
> A circuit board line has a fast cutting step feeding a slow soldering step. The manager keeps cutting busy all day. Boards heap up at soldering, and the solderer spends more and more time sorting the heap to find urgent ones.
>
> Draw the loop, classify it, and propose a fix.

> [!check]- Answer & Why  
> Boards waiting →(+) sorting time →(−) boards soldered per hour →(−) boards waiting. Two − links: **reinforcing**.
>
> **Fix:** pace the release of work to soldering's rate, keeping only a small constraint buffer. This shrinks the heap and protects soldering time. Keeping cutting fully busy raises its local utilization but not system throughput, and here the extra heap actually lowers it.

> [!question] 4. Spiral link: stocks and flows  
> Each day 40 phones arrive from customers and 42 pass. Failed checks fall from 8 per day to 5. The link "failed checks → waiting pile" is +. Does the pile now shrink?

> [!check]- Answer & Why  
> **No.** Before: $40 + 8 - 42 = +6$ per day. After: $40 + 5 - 42 = +3$ per day.
>
> The pile is lower than it **would have been**, but it still rises because inflow exceeds outflow. On a graph, the line is less steep but still goes up. A link sign describes the effect of one cause, not the stock's overall direction.

### Retention Anchors

**Primitives**

- **+ link:** effect moves the same way as its cause.
- **− link:** effect moves the opposite way.
- **Reinforcing loop:** a nudge returns in the same direction.
- **Balancing loop:** a nudge returns in the opposite direction.

**Causal edges to remember**

- Bigger pile → more rushing → more failed checks → bigger pile.
- Bigger pile → more overtime → more jobs passed → smaller pile.
- When loops act together, their relative strength decides what the stock does.

**Refuted**

- "Reinforcing means good, balancing means bad." Either can help or harm.
- "One culprit causes one symptom." A symptom can feed its own causes.
- "Human error is the end of the investigation." Ask what shapes the error and where its effects go.

**One-line method:** draw it, sign it, nudge it, go all the way around.

## The Slow Shower: Delay Makes Correction Overshoot

## The Slow Shower: Delay Makes Correction Overshoot

### Advance Organizer

You have met two kinds of loop. A **reinforcing loop** amplifies a change, while a **balancing loop** pushes back toward a target. You have also traced an **update rule** step by step in a table, carrying each result into the next row.

This unit asks what happens when a balancing loop is *slow*. A correction meant to steady things can then push past the target, swing back, and keep swinging. The same pattern can appear in staffing, project recovery and work queues.

> [!question] Entry Prediction  
> Your shower is fed by a very long pipe. Water takes **6 seconds** to travel from the tap to you. You want 38 °C but feel 22 °C.
>
> Every **3 seconds** you check the water and turn the tap by the full gap. If you feel 16 degrees too cold, you turn it 16 degrees hotter. The boiler never changes.
>
> What happens?
>
> - **A.** You settle at 38 °C after a few checks.
> - **B.** You go too hot once, then settle.
> - **C.** You swing between too hot and too cold indefinitely.

> [!check]- Answer & Why  
> **C**, in this simple model (no heat loss, and you never change your habit). You turn the tap again before you can feel your last turn, so you correct the same coldness twice. Later you correct the same heat twice. The trace below shows it.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. The concrete picture

<!-- tapestry-visual:start id=ch03.it02.v1 -->
![A hand turns a shower tap hotter. A long clear pipe holds red hot water near the tap that has not reached the shivering person, who is still getting cool blue water.](Attachments/ch03_it02_v1.jpg)
*The heat you asked for is on its way, but your skin only reports what has already arrived.*
<!-- tapestry-visual:end id=ch03.it02.v1 -->

In the picture, the **tap** is the action, your **skin** is the information you act on, and the **water still travelling** is the effect of actions you have already taken but cannot yet feel.

The analogy has limits. Here you can see the water in the pipe, but at work the effects still on their way are often invisible. Real delays can also vary, while this model keeps the delay fixed.

This gap in time is called **feedback delay**: the time between making a change and seeing its effect in the information you act on.

#### 2. Worked example: trace it by hand

Setup:

- The tap has been at 22 °C for a long time, and the target is 38 °C.
- A "tap setting" means the temperature that water will have when it reaches you.
- The delay is **2 checks** (6 seconds ÷ 3 seconds per check).

Each row follows four moves:

1. **Feel** the water, which shows the tap setting from 2 checks ago.
2. **Find the gap:** 38 minus what you feel.
3. **Turn** the tap by that gap.
4. **Carry** the new setting forward, because the tap stays where you leave it.

| Check | Felt (°C) | Gap | Turn | New tap setting | What is going on |
| --- | --- | --- | --- | --- | --- |
| 1 | 22 | +16 | +16 | 38 | The tap is now correct, but you can't feel it yet |
| 2 | 22 | +16 | +16 | **54** | Same coldness corrected a second time |
| 3 | 38 | 0 | 0 | 54 | Feels perfect, but hotter water is coming |
| 4 | **54** | −16 | −16 | 38 | The extra turn arrives |
| 5 | **54** | −16 | −16 | 22 | Same heat corrected a second time |
| 6 | 38 | 0 | 0 | 22 | Feels perfect, but colder water is coming |
| 7 | 22 | +16 | +16 | 38 | Same state as check 1 |
| 8 | 22 | +16 | +16 | 54 | The cycle repeats |

You have just seen two new things:

- **Overshoot** is going past the target. Here the water reaches 54 °C, which is 16 degrees past 38.
- **Oscillation** is repeated swinging above and below the target.

#### 3. The causal loop

```mermaid
flowchart LR
    G["Gap: 38 °C minus felt temperature"] -->|"+"| A["Turn of the tap"]
    A -->|"+"| S["Tap setting"]
    S -->|"+ after DELAY in the pipe"| F["Felt temperature"]
    F -->|"−"| G
```

A "+" means the two move in the same direction, and a "−" means they move in opposite directions. This is still a **balancing loop**. Delay does not turn it into a reinforcing loop; it makes the balancing arrive late.

#### 4. The abstract rule

$$
F_t = S_{t-d}
$$

$$
S_t = S_{t-1} + k\,(T - F_t)
$$

| Symbol | Meaning | In the trace |
| --- | --- | --- |
| $t$ | check number | 1, 2, 3, … |
| $S_t$ | tap setting after check $t$ | state carried forward |
| $F_t$ | temperature felt at check $t$ | old information |
| $T$ | target | 38 |
| $d$ | delay, in checks | 2 |
| $k$ | **reaction strength**: degrees of turn per degree of gap | 1 |

The smallest delay here is $d = 1$, meaning you feel each turn at the very next check.

#### 5. Your turn: react more gently

> [!question] Faded Example  
> Keep $d = 2$, but set $k = 0.5$: turn the tap by **half** the gap. Fill in checks 4 to 7.
>
| Check | Felt | Gap | Turn | New setting |
| --- | --- | --- | --- | --- |
| 1 | 22 | +16 | +8 | 30 |
| 2 | 22 | +16 | +8 | 38 |
| 3 | 30 | +8 | +4 | 42 |
| 4 | ? | ? | ? | ? |
| 5 | ? | ? | ? | ? |
| 6 | ? | ? | ? | ? |
| 7 | ? | ? | ? | ? |

> [!check]- Answer & Why
>
| Check | Felt | Gap | Turn | New setting |
| --- | --- | --- | --- | --- |
| 4 | 38 | 0 | 0 | 42 |
| 5 | 42 | −4 | −2 | 40 |
| 6 | 42 | −4 | −2 | 38 |
| 7 | 40 | −2 | −1 | 37 |
>
> Each felt value is the **setting from two rows up**. You still overshoot, to 42 °C, because you still turn again before feeling the last turn. The extra turns are smaller, so each swing is smaller than the one before and the water settles near 38 °C.

---

### First-Principles Mechanism & Misconceptions

#### Why it happens

1. You act on **old information**.
2. While the effect is travelling, the gap *looks* unchanged, so you **correct it again**.
3. Those corrections **accumulate** in the tap setting.
4. When they arrive, together they are more than was needed, so you **overshoot**.
5. The same process then runs in the opposite direction, producing **oscillation**.

At work, feedback delay can hide in three places: **noticing** (a report arrives weekly), **deciding** (approval takes days) and **taking effect** (a new person needs training). When these happen one after another, their times add up.

#### Boundary conditions

- **Delay does not guarantee overshoot.** A gentle enough reaction approaches the target without passing it.
- **Delay is not the only cause.** If you turn by more than the whole gap ($k > 1$), you overshoot even when $d = 1$.
- **Waiting helps.** If you turn once and wait until you feel it before turning again, you avoid stacking corrections.
- **Real taps have stops.** A limit caps how far a swing can go, but does not remove its cause.

#### Misconception 1: "React harder and it settles sooner"

> [!question] Predict  
> Keep $d = 2$ and raise $k$ to **1.5**. The tap stops at 10 °C and 60 °C. Does this settle faster? What do you feel at checks 3 to 7?

> [!check]- Answer & Why  
> **Refute:** it gets worse. You feel **46, 60, 48, 15, 10 °C**: scalding, then freezing, with the tap hitting both stops.
>
| Check | Felt | Turn (1.5 × gap) | New setting |
| --- | --- | --- | --- |
| 1 | 22 | +24 | 46 |
| 2 | 22 | +24 | 70, stopped at **60** |
| 3 | 46 | −12 | 48 |
| 4 | 60 | −33 | 15 |
| 5 | 48 | −15 | 0, stopped at **10** |
| 6 | 15 | +34.5 | 44.5 |
| 7 | 10 | +42 | 86.5, stopped at **60** |
>
> **Repair:** reacting harder sends a *bigger* correction down the pipe before you can see any result. It may reach the target sooner the first time, but reaching it is different from staying there.

#### Misconception 2: "If results swing, outside demand must be swinging"

> [!question] Predict  
> In the first trace the felt temperature swung between 22 °C and 54 °C. Which outside condition was changing to cause that?

> [!check]- Answer & Why  
> **None.** The target stayed at 38 °C and the boiler never changed. **Refute:** the loop created the swing from its own delayed corrections, starting from one initial gap.
>
> **Repair:** test where the swing comes from. Stop adjusting for longer than the delay. In this model the temperature then holds steady, showing that the corrections were driving the swings. If swings continue while nobody adjusts, look for an outside cause. Both causes can be present at once.

---

### Contrasting Cases

#### Same shower, two different levers

**Reacting more gently** lowers $k$. **Shortening the delay** lowers $d$, for example with a shorter pipe.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" font-family="sans-serif" font-size="13">  
<title>Felt temperature under three shower settings (svg_diagram)</title>  
<rect width="640" height="360" fill="`#ffffff`" />  
<line x1="50" y1="310" x2="620" y2="310" stroke="`#444444`" />  
<line x1="50" y1="40" x2="50" y2="310" stroke="`#444444`" />  
<line x1="50" y1="175" x2="620" y2="175" stroke="`#999999`" stroke-dasharray="3 4" />  
<g fill="`#222222`" text-anchor="end"><text x="44" y="299">22</text><text x="44" y="179">38</text><text x="44" y="59">54</text></g>  
<g fill="`#222222`" text-anchor="middle"><text x="60" y="328">1</text><text x="110" y="328">2</text><text x="160" y="328">3</text><text x="210" y="328">4</text><text x="260" y="328">5</text><text x="310" y="328">6</text><text x="360" y="328">7</text><text x="410" y="328">8</text><text x="460" y="328">9</text><text x="510" y="328">10</text><text x="560" y="328">11</text><text x="610" y="328">12</text><text x="335" y="350">Check number; felt temperature in °C (svg_diagram)</text></g>  
<polyline fill="none" stroke="`#c62828`" stroke-width="3" points="60,295 110,295 160,175 210,55 260,55 310,175 360,295 410,295 460,175 510,55 560,55 610,175" />  
<polyline fill="none" stroke="`#1565c0`" stroke-width="3" stroke-dasharray="9 5" points="60,295 110,295 160,235 210,175 260,145 310,145 360,160 410,175 460,182.5 510,182.5 560,178.75 610,175" />  
<polyline fill="none" stroke="`#2e7d32`" stroke-width="4" stroke-dasharray="2 4" points="60,295 110,175 160,175 210,175 260,175 310,175 360,175 410,175 460,175 510,175 560,175 610,175" />  
<line x1="60" y1="18" x2="90" y2="18" stroke="`#c62828`" stroke-width="3" />  
<line x1="260" y1="18" x2="290" y2="18" stroke="`#1565c0`" stroke-width="3" stroke-dasharray="9 5" />  
<line x1="460" y1="18" x2="490" y2="18" stroke="`#2e7d32`" stroke-width="4" stroke-dasharray="2 4" />  
<g fill="`#222222`"><text x="96" y="22">delay 2, strength 1</text><text x="296" y="22">delay 2, strength 0.5</text><text x="496" y="22">delay 1, strength 1</text></g>  
</svg>

Gentleness has a price. At $d = 2$, using $k = 0.25$ never overshoots, but you stay chilly longer at the start. At $k = 0.1$, you still feel only about 30 °C at check 8.

A shorter delay lets you react firmly *and* safely. For this rule without tap stops:

| Delay $d$ | No overshoot if $k$ is at most | Swings die out if $k$ is below |
| --- | --- | --- |
| 1 | 1 | 2 |
| 2 | 0.25 | 1 |
| 3 | about 0.15 | about 0.62 |

The longer the delay, the gentler you must be. Shortening it often costs effort or money, while reacting gently may be available immediately. `[Inference]` A practical approach is to calm the reaction first, then work on the delay.

#### Example, example, non-example

|  | Heating a room | Adding reviewers to a slow review queue | Café lunch queue |
| --- | --- | --- | --- |
| **What happens** | Cold room, so the radiator goes up high; later it is stifling | Long queue, so trainees are added repeatedly; later reviewers sit idle | Queue rises at noon and falls by 2 p.m. every day |
| **Is someone correcting?** | Yes | Yes | No; staffing stays the same |
| **Delay** | Radiator and room warm slowly | Training takes weeks | No correction to delay |
| **Source of swing** | Delayed correction | Delayed correction | Outside demand (arrivals) |
| **First thing to try** | Smaller changes, then wait | Add fewer at a time; shorten training | Match capacity to the known rush |

The café is the **non-example**. Its queue rises and falls, but no balancing loop is producing that pattern.

---

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why a delayed correction can overshoot.

> [!check]- Answer & Why  
> Your information shows the situation before recent actions have taken effect. You therefore keep correcting a gap that is already being fixed. The extra corrections arrive later and carry the result past the target. A complete answer links **old information**, **repeated correction** and **later arrival**.

> [!question] 2. Discrimination  
> A help desk has two queues.
>
> - **Queue X** peaks every Monday. Its staffing never changes.
> - **Queue Y** swings over several weeks. Incoming requests are flat. Each week the manager changes staffing based on the queue, and staff changes take 3 weeks to take effect.
>
> Which queue shows delayed-correction oscillation, and how would you test it?

> [!check]- Answer & Why  
> **Queue Y.** It has a balancing correction, a delay, and swings without changing demand. Test it by holding further staff changes for more than 3 weeks, after letting changes already made take effect, and checking whether the repeating swing in staffing stops. The queue itself may still be draining or growing, depending on whether capacity matches arrivals.
>
> Queue X follows an outside weekly pattern, with no correction driving it.

> [!question] 3. Novel transfer  
> A team needs 10 trained agents and has 6. Each month the manager requests a change equal to the **full gap**. A positive number adds trainees; a negative number moves agents out. Either change takes effect **2 months later**. No changes were pending at the start.
>
> Trace the trained count for months 1 to 6. Then compare one gentler fix with one shorter-delay fix.

> [!check]- Answer & Why
>
| Month | Trained agents at check | Requested change |
| --- | --- | --- |
| 1 | 6 | +4 |
| 2 | 6 | +4 |
| 3 | 10 | 0 |
| 4 | 14 | −4 |
| 5 | 14 | −4 |
| 6 | 10 | 0 |
>
> The team overshoots to 14 and will swing back to 6. Month 2 repeats a request that was already on its way.
>
> - **Gentler:** request a quarter of the gap. In the rule's arithmetic it approaches 10 without passing it, but the team stays short longer. Real teams need whole people, so rounding would need checking.
> - **Shorter delay:** make changes take 1 month. The first request of 4 arrives by month 2, the gap is then zero, and the team stays at 10. This depends on training and handover actually being shortened without losing quality.

> [!question] 4. Spiral link: pictures of change over time  
> In the first trace, you feel exactly 38 °C at check 3. On a time-series graph, what is the **level**, what is the **steepness** around that point, and why is "we hit the target" misleading?

> [!check]- Answer & Why  
> The level is **38 °C**. The temperature rose 16 degrees from check 2 to check 3, and rises another 16 by check 4. Level tells you where you are; steepness tells you how fast you are moving. The gap is zero, but the tap is already at 54 °C, so the system is passing through the target rather than resting there.

---

### Retention Anchors

**Primitives**

- **Feedback delay:** time from a change until its effect shows up in the information you act on.
- **Overshoot:** going past the target.
- **Oscillation:** repeated swinging above and below the target.

**Causal edges**

- Longer delay → more chance to correct the same gap again.
- Stronger reaction + delay → bigger overshoot.
- Shorter delay → firmer reactions can be used safely.
- Gentler reaction → smaller swings, though too gentle means slow progress.

**Refuted**

- ~~Reacting harder always settles sooner.~~ It can widen the swings.
- ~~Swinging results always mean swinging demand.~~ A delayed correction can create swings on its own.

**One question to carry with you:** *"What have we already changed that has not shown up yet?"*

## Collapse Loops: Call-Backs and Retries

## Collapse Loops: Call-Backs and Retries

### Advance Organizer

So far this chapter has shown that loops can amplify a change or push against it, and that delay can make a sensible correction overshoot. This unit looks at a damaging case: **a system that creates its own extra work because it is slow**.

- **From ch01.it02:** recovery time is backlog divided by spare capacity (capacity minus arrival rate), so a nearly full system recovers very slowly.
- **From ch03.it02:** in the slow shower, the effect of an action arrived late, so things looked fine or unchanged for a while.

The problem solved here: *the surge is over, the staff are busy, and the pile keeps growing. Why, and what breaks the pattern?*

> [!question] Entry Prediction  
> A city permit office has one staff member who returns phone messages. She can handle **12 messages per hour**. Normally **10 people per hour** leave a message asking for a call-back.
>
> One hour, a deadline announcement brings **36 people**. After that it is back to 10 per hour. Anyone not called back within about 1 hour **leaves another message**, and the old one stays on the list.
>
> When will the list be empty again?  
> A) In about 2 hours B) In about 12 hours C) Not while these rules hold

> [!check]- Answer & Why  
> **C.** The surge leaves 24 messages. With 2 spare call-backs per hour, you might expect $24 / 2 = 12$ hours (answer B). That would be right if nobody resent. Repeat messages raise the arrival rate above 12 per hour, so there is no spare capacity left. The sections below trace this hour by hour.

### Intuition to Formalism (Concreteness Fading)

#### The concrete office

The rules of this model are deliberately simple:

- Messages are handled first come, first served.
- A person still waiting sends one more message each hour, **at most 2 extra** (3 messages in total).
- Every message takes 5 minutes, even if that person was already helped. She dials, explains who she is, and finds there is nothing left to do. `[Inference]` Real duplicates may cost more or less than a first call.

Two words name what the callers are doing:

- **Timeout and retry:** a *timeout* is how long someone waits before deciding the request has failed. A *retry* is sending the same request again. Here the timeout is 1 hour.
- **Retry amplification:** the number of attempts that arrive for each real piece of work. Here it grows from 1 to 3 once waits are long.

#### The hour-by-hour table

| Hour | New people | Repeat messages | Total messages in | Handled | Messages waiting at end | Handled messages that helped someone |
| --- | --- | --- | --- | --- | --- | --- |
| 1 (surge) | 36 | 0 | 36 | 12 | 24 | 12 |
| 2 | 10 | 24 | 34 | 12 | 46 | 12 |
| 3 | 10 | 22 | 32 | 12 | 66 | 12 |
| 4 | 10 | 20 | 30 | 12 | 84 | about 4 |
| 5 | 10 | 20 | 30 | 12 | 102 | about 4 |

The update rule for each hour is:

$$
\text{waiting at end} = \text{waiting at start} + \text{new} + \text{repeats} - 12
$$

Look at hours 2 and 3. The staff member is still helping 12 people an hour, because she is working through the *original* messages from the surge. The damage is already in the list, behind them. In hour 4 she reaches the duplicates, and help drops from 12 people an hour to about 4.

She is busy 100% of the time throughout. **Busy is not the same as useful.**

#### The loop

```mermaid
flowchart LR
    U["Messages waiting"] -->|"+"| W["Wait for a call-back"]
    W -->|"+ after about 1 hour"| R["Repeat messages sent"]
    R -->|"+"| U
    R -->|"+"| D["Staff time spent on duplicates"]
    D -->|"-"| H["People actually helped per hour"]
    S["Handling rate, 12 per hour"] -->|"-"| U
```

Follow `Messages waiting → Wait → Repeats → Messages waiting`. Every link moves in the same direction (+), so this is a **reinforcing loop**. Its delay is the timeout: the extra load appears about an hour after the slowness does.

**Congestion collapse** is the name for this state: the system stays fully busy, useful throughput falls, and the overload keeps feeding itself.

#### The abstract rule

Let $\lambda$ be the rate of new people, $C$ the service capacity, and $a$ the attempts per person once waits exceed the timeout. A collapse can lock in when:

$$
\lambda < C < \lambda \times a
$$

In the office, $10 < 12 < 30$. The same office with the same callers has two very different conditions:

| Condition | Attempts per person | Load-to-capacity ratio | What happens |
| --- | --- | --- | --- |
| Waits under 1 hour | 1 | $10/12 = 0.83$ | Pile drains, stays healthy |
| Waits well over 1 hour | 3 | $30/12 = 2.5$ | Pile grows by 18 per hour, stays collapsed |

**Where is the tipping point?** A new message waits about (messages ahead) ÷ (handling rate). This is the Little's Law relationship applied to a first-come, first-served list. The wait passes 1 hour when the pile passes:

$$
C \times \text{timeout} = 12 \times 1 = 12 \text{ messages}
$$

The surge left 24, well past the line.

**Useful throughput in collapse**, if every copy gets worked, is about $C / a = 12 / 3 = 4$ people per hour.

### First-Principles Mechanism & Misconceptions

#### Why it happens

Three ingredients must be present together:

1. **People give up waiting and resend.**
2. **The abandoned copy still uses capacity.** This is what turns extra messages into wasted work.
3. **The amplified arrival rate exceeds capacity.**

Remove any one and the trap cannot sustain itself. For example, suppose each repeat is instantly merged into the first message, which keeps its place in line. The list then holds only real people, and the 24 left by the surge drain at 2 per hour. Recovery takes 12 hours: slow, but it ends.

`[Confirmed]` This also happens in computer networks. In October 1986, useful data rate on one short early-Internet path fell from 32 kilobits per second to 40 bits per second, and unnecessary resending was one of the causes (Van Jacobson, *Congestion Avoidance and Control*, 1988).

#### Misconception 1: "A collapse ends by itself once the surge passes"

> [!question] Predict  
> It is hour 5. The surge ended four hours ago and new callers are at the normal 10 per hour. What is the arrival rate the staff member actually faces?

> [!check]- Answer & Why  
> **30 messages per hour:** 10 new and 20 repeats. The surge only *started* the collapse. The repeats now keep it going.

**Refute:** in the table, demand from new people returns to normal in hour 2, yet the pile grows from 24 to 102.

**Repair:** ask "what is arriving *now*, including repeats?", not only "what caused this?" Removing the trigger does not remove the loop.

In real life some people eventually stop trying, or the office closes overnight. That can end the episode, but those people were not served. It is a failure that shrinks the list, not a recovery.

#### Misconception 2: "Accepting every request is always best for customers"

An **admission limit** is a cap on how many items may wait. Anyone beyond it is turned away immediately. Here, a recording says: *"The call-back list is full. Please call after 2 p.m."*

> [!question] Predict  
> Cap the list at 12 waiting messages. During hours 1 to 5, will the office help more people or fewer than it does with no cap?

> [!check]- Answer & Why  
> **More: 60 compared with about 44.** Some people are turned away, but everyone accepted is called within about an hour, so nobody on the list resends. All 12 handled messages each hour are useful.

| Hour | New people | Turned away | Handled | Waiting at end (cap) | Waiting at end (no cap) |
| --- | --- | --- | --- | --- | --- |
| 1 | 36 | 12 | 12 | 12 | 24 |
| 2 | 10 | 0 | 12 | 10 | 46 |
| 3 | 10 | 0 | 12 | 8 | 66 |
| 4 | 10 | 0 | 12 | 6 | 84 |
| 5 | 10 | 0 | 12 | 4 | 102 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 320" width="100%" role="img" aria-label="Messages waiting over five hours, with and without an admission limit" font-family="sans-serif" font-size="12" fill="currentColor">  
 <title>Messages waiting with and without a cap (svg_diagram)</title>  
 <text x="60" y="18" font-size="13">Messages waiting (svg_diagram)</text>  
 <g stroke="currentColor" stroke-width="1" fill="none">  
 <path d="M60 35 V260 H525" />  
 </g>  
 <g text-anchor="end">  
 <text x="52" y="264">0</text>  
 <text x="52" y="209">30</text>  
 <text x="52" y="154">60</text>  
 <text x="52" y="99">90</text>  
 <text x="52" y="44">120</text>  
 </g>  
 <g text-anchor="middle">  
 <text x="60" y="278">0</text>  
 <text x="152" y="278">1</text>  
 <text x="244" y="278">2</text>  
 <text x="336" y="278">3</text>  
 <text x="428" y="278">4</text>  
 <text x="520" y="278">5</text>  
 <text x="290" y="298">End of hour</text>  
 </g>  
 <path d="M60 238 H525" stroke="`#888888`" stroke-width="1" stroke-dasharray="3 4" fill="none" />  
 <text x="515" y="232" text-anchor="end">tipping level: 12</text>  
 <polyline points="60,260 152,216 244,175.7 336,139 428,106 520,73" fill="none" stroke="`#d9534f`" stroke-width="3" />  
 <polyline points="60,260 152,238 244,241.7 336,245.3 428,249 520,252.7" fill="none" stroke="`#2e86de`" stroke-width="3" stroke-dasharray="8 4" />  
 <text x="420" y="80" text-anchor="end">No cap (solid)</text>  
 <text x="300" y="257" text-anchor="middle">Cap of 12 (dashed)</text>  
</svg>

**Refute:** accepting a request is not the same as serving it. With no cap, the office accepts everyone and then spends most of its time on duplicates. This also shows that a longer waiting list is not automatically safer.

**Repair:** accept only what can be served before people give up. A starting size is:

$$
\text{cap} \approx C \times \text{timeout}
$$

#### Boundary conditions for the cap

- **Rejection must be nearly free.** A recording costs the staff member no time. If she had to answer and refuse each call herself, rejections would use up the constraint.
- **Not too large.** A cap of 100 would let waits pass 8 hours before it ever acted.
- **Not too small.** A cap of 0 or 1 can leave her idle between calls, and idle capacity cannot be saved. Keep a small constraint buffer.
- **Allow for variability.** `[Inference]` Because call lengths and arrivals vary, a cap somewhat below $C \times \text{timeout}$ is often safer.
- **An existing collapse needs cleanup too.** Capping a list of 102 does not remove its duplicates. Merge them, and keep merging new repeats.

Other ways to weaken the loop are to allow fewer retries, lengthen the gap before retrying, or tell people when to expect the call. In Theory of Constraints terms, stop wasting the constraint (*exploit* it) before paying for another staff member (*elevate* it). A second person would give 24 per hour, which is still below 30.

### Contrasting Cases

**Case A: permit call-backs.** 10 new per hour, capacity 12, three attempts when slow, old copies still worked.

**Case B: online payment portal.** 80 new requests per second, capacity 100. The app times out after 2 seconds and retries twice. The server finishes abandoned requests anyway.

**Case C: quiet office (non-example).** Same rules as A, but only 3 new people per hour.

**Case D: walk-in queue (non-example).** People who tire of waiting walk out, taking their place in line with them. Some return later and join at the back.

|  | A | B | C | D |
| --- | --- | --- | --- | --- |
| Do people try again? | Yes | Yes | Yes | Some |
| Do abandoned attempts still cost work? | Yes | Yes | Yes | No |
| Rule $\lambda < C < \lambda \times a$ | $10 < 12 < 30$ | $80 < 100 < 240$ | $3 < 12$, but $9 < 12$ | No leftover copies |
| Can a surge lock it into collapse? | **Yes** | **Yes** | **No** | **No** |

Case C matters: **retries alone do not make a collapse.** Its amplified load of 9 per hour is still below capacity, so a surge drains. Case D can have a long, unpleasant line, but leaving *removes* work instead of adding it.

#### Worked example, then your turn: diagnosing a server

A server handles **50 requests per second**. New requests arrive at **30 per second**. The app waits **4 seconds**, then resends once. Abandoned requests are still processed. After a brief stall, the server is at 100% but users see mostly errors.

**Step 1 (worked).** Check whether a trap is possible. Attempts per request are $a = 2$. Then $30 < 50 < 60$, so yes. *Why this step first:* it separates a surge that will drain from one that can sustain itself.

> [!question] Faded steps 2 to 4  
> 2. At what queue length does it tip?  
> 3. What is the useful throughput once collapsed?  
> 4. What admission limit would you start with, and what must be true of a rejection?

> [!check]- Answer & Why  
> 2. **200 requests** ($50 \times 4$). Beyond this, a new request waits longer than the timeout.  
> 3. **About 25 per second** ($50 / 2$), because half the processing goes to abandoned copies.  
> 4. **At most 200, preferably somewhat lower** to allow for variability. Rejection must cost the server very little, and the app must not resend immediately on being rejected.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how staff can be 100% busy while the number of people helped falls.

> [!check]- Answer & Why  
> Waits exceed the timeout, so people resend. The old copies stay and still take capacity. A growing share of busy time goes to duplicates, so utilization stays at 100% while useful throughput falls. The extra messages lengthen waits, which causes more resending.

> [!question] 2. Discrimination  
> Which of these is a congestion collapse?  
> a) A bank has a long line at noon that clears by 2 p.m.  
> b) A records system is slow, so clerks press *Search* again. Each press starts a new search while the old one keeps running, and searches now rarely finish while anyone is still watching.  
> c) A printer is busy all afternoon and finishes every job once.

> [!check]- Answer & Why  
> **b.** Abandoned work still uses capacity, and slowness creates more of it. **a** is a temporary backlog that drains. **c** is high utilization doing useful work, which recovers slowly from surges but does not manufacture its own load.

> [!question] 3. Novel transfer  
> An office printer prints **6 jobs per minute**. Staff send **4 per minute**. If nothing appears within **3 minutes**, they send the job once more, and every copy prints. A jam stops the printer for 6 minutes. The incident report says: *"Root cause: impatient staff."*
>
> Predict what happens after the jam is cleared, give the highest-leverage fix, and respond to the report.

> [!check]- Answer & Why  
> **Prediction:** it does not recover. $4 < 6 < 8$, and the tipping level is $6 \times 3 = 18$ jobs. The jam leaves at least 24 jobs waiting, so resending continues and the pile grows by about 2 per minute, with only about 3 useful jobs per minute.
>
> **Fix:** make the queue reject or merge duplicate jobs *as a standing rule*, and cap or display the queue. With duplicates blocked, 24 jobs drain at $6 - 4 = 2$ per minute, in about 12 minutes. A one-time purge of duplicates is not enough: 24 jobs still means a 4-minute wait, so people would resend.
>
> **The report:** resending is a predictable response to a system that gives no status. The chain should continue: why did they resend? Nothing showed the job was queued. Why did that cause damage? The queue accepted copies without limit. Those are things the office can change.

> [!question] 4. Spiral link  
> Use the ch01.it02 recovery-time idea on the permit office, starting from: (i) 24 waiting with repeats merged, (ii) 12 waiting under the cap, (iii) 24 waiting with repeats not merged.

> [!check]- Answer & Why  
> (i) $24 / (12 - 10) = 12$ hours.  
> (ii) $12 / 2 = 6$ hours.  
> (iii) **No recovery time.** Spare capacity is negative once repeats arrive ($12 - 30 = -18$), so the pile grows. In the ch01.it01 coffee counter terms, arrivals exceed capacity, except that here the system is producing many of those arrivals itself.

### Retention Anchors

**Primitives**

- **Timeout and retry:** give up waiting, send again.
- **Retry amplification:** attempts per real piece of work ($a$).
- **Congestion collapse:** fully busy, little useful output, self-feeding.
- **Admission limit:** a cap on waiting work, with cheap and immediate rejection beyond it.

**Causal edges**

- More waiting → longer wait → (after the timeout) more repeats → more waiting.
- More repeats that still get worked → less useful throughput.
- Trap condition: $\lambda < C < \lambda \times a$.
- Tipping level and starting cap: about $C \times$ timeout.

**Refuted**

- "It will clear once the surge passes." The repeats can outlast the surge.
- "Accept everything for the customer's sake." Accepting more than you can serve in time can mean serving fewer.
- "Fully busy means productive." Check what the busy time is producing.

## Reading Loop Fingerprints on a Graph

## Reading Loop Fingerprints on a Graph

### Advance Organizer

**Goal.** You will take an unfamiliar graph of something changing over time and:

- propose which feedback loop is probably driving it,
- estimate the loop's lag (the delay between a change and the response to it), and
- name an observation that could show you are wrong.

**What you already have.**

- **Slow shower:** when feedback arrives late, you keep correcting for a situation that has already changed, so you overshoot.
- **Call-backs and retries:** slowness can create extra arrivals, which create more slowness.
- **Pictures of change over time:** the *height* of a line is the level, and its *steepness* is the change per step.

**When to use this.** Use it when you have several readings of the same quantity, evenly spaced in time, and someone is asking why it moves that way.

> [!question] Entry Prediction  
> Three queues are recorded once an hour. All three are rising.
>
| Hour | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Queue A | 20 | 26 | 32 | 38 | 44 |
| Queue B | 20 | 26 | 34 | 44 | 57 |
| Queue C | 20 | 50 | 65 | 72.5 | 76.25 |
>
> Which of them looks like it is feeding on itself? Decide before opening the answer.

> [!check]- Answer & Why  
> **Only B is a good candidate.** Look at the change each hour, not just the direction.
>
> - **A** adds 6, 6, 6, 6. A steady gap between arrivals and completions does this. If 50 items arrive and 44 are finished every hour, the queue grows by 6 with no loop at all.
> - **B** adds 6, 8, 10, 13. Each step is about 30% of the current level, so a bigger queue produces a bigger rise.
> - **C** adds 30, 15, 7.5, 3.75. It is rising, but it is settling toward 80, and each step closes half of the remaining gap.
>
> "It's going up, so it's a vicious circle" would be wrong for two of the three.

### Conceptual Why + Worked Example

#### Why loops leave shapes

A loop decides what the *next* change will be based on the *current* (or an earlier) level. That rule leaves a recognisable pattern in the step sizes. The **dominant loop** is the one whose push is setting the shape right now, even if other loops are also present.

- **Runaway-growth shape:** steps in one direction get bigger and bigger. A reinforcing loop is suspected, because each change adds to the thing that causes more change. It can also run downward, as a collapse.
- **Goal-seeking shape:** steps shrink as the line approaches some value. A balancing loop is suspected, because a smaller gap calls for a smaller correction. Its lag is short, or its correction gentle enough, that it doesn't noticeably overshoot.
- **Delayed-oscillation shape:** the line passes a goal, turns back, and passes it again. A balancing loop with a significant lag is suspected, because the correction is still responding to old news.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 260" role="img" style="max-width:100%;height:auto">  
<title>Three loop fingerprints (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="260" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#222222`" text-anchor="middle">  
<text x="120" y="24" font-weight="bold">Runaway growth</text>  
<text x="360" y="24" font-weight="bold">Goal-seeking</text>  
<text x="601" y="24" font-weight="bold">Delayed oscillation</text>  
<text x="120" y="228">steps get bigger</text>  
<text x="360" y="228">steps shrink near the goal</text>  
<text x="601" y="228">overshoots and swings back</text>  
<text x="360" y="251" font-size="12">Time runs left to right. Dashed line = goal.</text>  
</g>  
<g stroke="`#999999`" stroke-width="1" fill="none">  
<path d="M30 45 V200 H215" />  
<path d="M270 45 V200 H455" />  
<path d="M510 45 V200 H695" />  
</g>  
<g stroke="`#666666`" stroke-width="1.5" stroke-dasharray="6 4">  
<line x1="270" y1="144" x2="455" y2="144" />  
<line x1="510" y1="144" x2="695" y2="144" />  
</g>  
<g stroke="`#1f5fbf`" stroke-width="3" fill="none">  
<polyline points="30,170 60,161 90,149 120,134 150,114 180,89 210,56" />  
<polyline points="270,60 300,94 330,113 360,126 390,133 420,137 450,140" />  
<polyline points="510,60 523,94 536,127 549,161 562,180 575,187 588,180 601,166 614,149 627,134 640,125 653,123 666,127 679,135 692,143" />  
</g>  
</svg>

#### The five moves

1. **Identify** what the line measures: a level (such as items waiting) or a rate (such as items finished per day).
2. **Difference** it: write down the change at each step, then match the shape.
3. **Loop:** state the chain of cause and effect, with the direction of each link.
4. **Lag:** estimate the delay.
5. **Rival:** name another explanation, and an observation where the two predict different things.

```mermaid
flowchart TD
    A["Level or rate? Write the step changes"] --> B{"Crosses a goal and swings back?"}
    B -->|Yes| O["Delayed oscillation: suspect balancing loop with lag"]
    B -->|No| C{"What are the step sizes doing?"}
    C -->|Growing| R["Runaway: suspect reinforcing loop"]
    C -->|Shrinking toward a value| G["Goal-seeking: suspect balancing loop"]
    C -->|About equal| S["Straight: steady net flow can explain it"]
    O --> T["Test against a rival explanation"]
    R --> T
    G --> T
    S --> T
```

A shape gives you a **suspect**. The observation in move 5 is what tests it.

#### Worked example: the packing backlog

A packing area's backlog (parcels waiting) has been stuck at 100. On Day 0 the supervisor starts moving helpers in or out to bring it to a goal of 40. Incoming parcels are reported as steady.

| Day | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Backlog | 100 | 76 | 52 | 28 | 14 | 9 | 14 | 24 |

| Day | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Backlog | 37 | 47 | 54 | 55 | 52 | 47 | 41 |

The log says a new label printer was installed on Day 4. A manager says, "The backlog started climbing right after that. The printer is slowing us down."

**Move 1: Identify.** Backlog is a level. *Why it matters:* it changes only through parcels flowing in and out, so ask what changed either flow.

**Move 2: Difference.** The changes are −24, −24, −24, −14, −5, +5, +10, +13, +10, +7, +1, −3, −5, −6. The line drops through 40, reaches 9, climbs to 55, then falls again. This is a delayed oscillation. *Why not just "it rose after Day 5"?* Looking only at the rise hides the repeating pattern around the goal.

**Move 3: Loop.** *Why write it out:* each link is something you can go and check.

```mermaid
flowchart LR
    I["Incoming parcels"] -->|"same direction"| B["Actual backlog"]
    B -->|"same direction, DELAYED"| S["Count the supervisor sees"]
    S -->|"same direction"| H["Helpers assigned"]
    H -->|"opposite direction"| B
```

It is a balancing loop: more backlog leads to more helpers, which leads to less backlog.

**Move 4: Lag.** The supervisor stops draining the backlog only when the count *he sees* reaches the goal. So the line keeps moving for about one lag after it has really crossed.

$$
\text{lag} \approx t_{\text{turn}} - t_{\text{goal crossing}}
$$

- The line crosses 40 going down at about Day 2.5 and bottoms at Day 5, giving about 2.5 days.
- It crosses 40 going up at about Day 8.3 and peaks at Day 11, giving about 2.7 days.

The estimate is **about 2 to 3 days**. This is a rough rule that assumes late information is what turns the line. Note that the lag is *not* the length of a full swing, which here is about 12 days.

**Move 5: Rival.** The two explanations predict different records.

| Record to check | If the delayed loop is right | If the printer is the cause |
| --- | --- | --- |
| Helper roster | Helper changes follow the backlog of about 2 days earlier | No matching pattern is needed |
| Packing time per parcel | Unchanged after Day 4 | Longer after Day 4 |

Suppose the records show unchanged packing times, a 2-day-old report, and helpers pulled out because Day 3's count was 28. The climb then traces to a decision based on a reading taken **before the printer arrived**. Being the latest event before a turn does not make something the cause.

**The fix.** Do not stop at "the supervisor overreacted." He responded to what the report showed him, so shorten the report's delay. With a same-day count and the same staffing rule, the model gives 100, 76, 62, 53, 48, 45, 43: the goal-seeking shape.

### Faded Example

During a power cut, a utility offers "we'll call you back" requests. Some customers who wait too long phone again and create a second request. A supervisor says, "The cut must be spreading."

| Minute | 0 | 10 | 20 | 30 | 40 |
| --- | --- | --- | --- | --- | --- |
| Requests waiting | 8 | 12 | 18 | 27 | 40 |

> [!question] Complete the missing moves
>
> - **Move 1 (done):** requests waiting is a level.
> - **Move 2:** write the changes and name the shape.
> - **Move 3:** fill the gap: longer wait → ______ → more requests waiting → longer wait.
> - **Move 4:** what would you measure to get the lag?
> - **Move 5:** name an observation that separates your loop from "the cut is spreading."

> [!check]- Answer & Why
>
> - **Move 2:** the changes are 4, 6, 9, 13. Each is about half the current level, which is the runaway-growth shape.
> - **Move 3:** *more customers phone again and add duplicate requests*. This reinforces, because the duplicates lengthen the very wait that produced them.
> - **Move 4:** measure the time from a customer's first request to their second. This graph has no goal crossing, so it cannot reveal the lag reliably.
> - **Move 5:** count *different addresses or phone numbers* among new requests, and compare them with total requests. A rising share of repeats supports the loop. A rise driven by first-time callers, with more homes on the outage map, supports spreading.
>
> Both can be true at once. The counts tell you how much each contributes, which matters because merging duplicates will not help new households.

### Boundary Conditions & Failure Modes

| Situation | How it misleads | What to do |
| --- | --- | --- |
| Very few readings | The start of a runaway curve can look straight, and half a swing can look like steady growth | Collect more before naming a shape |
| Random variation | Jagged ups and downs look like swings | Look for repeated, sustained passes across a level, bigger than the usual jitter |
| Calendar patterns | Monday peaks look like a loop | Check whether demand from outside follows the same calendar |
| One sudden jump, then flat | A story about loops gets invented | Look first for a one-off event |
| Loops taking turns | Runaway growth levels off when a limit bites, such as callers giving up | Diagnose each stretch of the graph separately |
| Shrinking steps toward an unwanted value | It looks "stable," so nobody acts | Ask what the loop is actually aiming at |

Also remember that different causes can draw the same line. If outside demand itself grows faster each week, a queue can bend upward with no reinforcing loop in your process. If demand itself swings, your backlog may swing with it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: open defect reports  
> A support team wants 50 open defect reports and adjusts how many people work on fixes. A new testing tool went live in Week 8, and a manager says it caused the climb that followed.
>
| Week | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Open | 90 | 80 | 70 | 60 | 50 | 42 | 38 | 35 | 35 | 37 |
>
| Week | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Open | 40 | 44 | 48 | 51 | 53 | 55 | 55 | 55 | 54 |
>
> Name the shape, propose the loop, estimate the lag and give an observation that tests the manager's claim.

> [!check]- Answer & Why
>
> - **Shape:** delayed oscillation. The count falls through 50, bottoms near 35, rises through 50 and starts to turn down.
> - **Loop:** more open reports → (delay) → team sees a higher count → more people fixing → fewer open reports. It is a balancing loop with late information or a late response.
> - **Lag:** about **3 to 4 weeks** from the first crossing (Week 4) to the bottom (Weeks 7 to 8). About **3 weeks** from the second crossing (near Week 13) to the peak (near Week 16). "About 3 weeks" is a sound estimate.
> - **Test:** compare *new reports per week* and *fixing hours* around Week 8. If the tool is the cause, new reports jump while fixing hours hold steady. If the loop is the cause, new reports stay level and fixing hours were cut after the team saw counts below 50.
>
> The tool's timing makes it worth checking, but timing alone cannot settle it.

> [!question] Problem 2: transfer to a new setting  
> Average daily riders on a bus route, month by month: 400, 380, 350, 305, 238. The operator reviews the timetable regularly and trims trips on quiet routes. Diagnose it, including how you would get the lag and rule out a rival.

> [!check]- Answer & Why
>
> - **Shape:** the changes are −20, −30, −45, −67. The steps grow, so this is the runaway shape running **downward**. A falling line can come from a reinforcing loop.
> - **Loop:** fewer riders → trips trimmed → longer waits → fewer riders.
> - **Lag:** check the dates. Measure the time from a low rider count to the timetable cut, and from the cut to the next drop in riders. The graph alone cannot separate these.
> - **Rival:** something outside is pushing riders away faster each month, such as a large employer moving out in stages.
> - **Test:** under the loop, each further drop follows a trim, and a similar nearby route without trims holds up better. Under the rival, riders leave even before trims, and other routes serving that employer fall too.
>
> The decline also cannot continue forever, since riders cannot go below zero and riders with no other option may stay.

### Retention Anchors

**Decision triggers**

- "It keeps getting worse, faster": test for a reinforcing loop.
- "It is levelling off": find what value it is heading toward, and ask whether that is the one you want.
- "It keeps swinging": look for old information or slow responses before blaming the latest event or person.

**Invariants**

- Direction alone never identifies a loop. **Step sizes and turning points** carry the clues.
- For an overshooting line, the lag is roughly the time from the goal crossing to the turning point.
- A diagnosis is incomplete until you can say what observation would count against it.

**Error traps**

- Calling every rising line a reinforcing loop.
- Assuming every reinforcing loop goes up.
- Blaming whatever happened just before the turn.
- Mistaking the length of a full swing for the lag.

## Chapter 3 Synthesis: Loops and Lags

This chapter in one line: **a result can travel back to its own cause, and the time it takes changes what you should do about it.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    W["Waiting work (the pile)"]
    T["Waiting time"]
    R["Timeouts and repeats"]
    U["Rushing"]
    F["Failed checks"]
    H["Extra hours or capacity"]
    D["Feedback delay"]
    O["Overshoot and oscillation"]
    A["Admission limit"]
    G["Shape on a graph"]
    X["Test the loop: what would count against it?"]

    W -->|"same (+)"| T
    T -->|"same (+) after timeout"| R
    R -->|"same (+)"| W
    W -->|"same (+)"| U
    U -->|"same (+)"| F
    F -->|"same (+)"| W
    W -->|"same (+)"| H
    H -->|"opposite (−)"| W
    D -.->|"makes correction late"| H
    H -.->|"late and strong"| O
    A -.->|"caps the pile"| W
    W -.->|"track over time"| G
    O -.->|"appears as swings"| G
    G -.->|"suggests a hypothesis"| X
```

**How to read it**

- **Two reinforcing loops** start and end at the pile: one through repeats, one through rushing and failed checks.
- **One balancing loop** runs through extra hours or capacity.
- **Delay** can make that balancing loop overshoot.
- **What the pile does** depends on the relative strength of all the loops acting on it.

### Side-by-Side Discrimination Table

| Confusable pair | It is A when | It is B when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **A:** Reinforcing loop **B:** Balancing loop | A nudge comes back in the **same** direction | A nudge comes back in the **opposite** direction | You push a loop that grows your push, or wait for a runaway to settle |
| **A:** + link **B:** "Good" effect | The effect moves the same way as its cause | You are judging whether people want the result | You read "+" as helpful, even on "errors → rework" |
| **A:** Delayed balancing loop **B:** Swings in outside demand | Your own late corrections keep the swing going | The swing follows changes coming from outside | You blame customers for swings your rule creates, or the reverse |
| **A:** Lag **B:** Full swing length | Time from a change until you see its effect | Time from one peak to the next | You badly overestimate the delay |
| **A:** Reinforcing loop **B:** Steady outside growth | The level itself feeds further change | Something else adds to it, whatever its level | You hunt for a loop that is not there |
| **A:** Ordinary overload, $\lambda > C$ **B:** Retry trap, $\lambda < C < \lambda \times a$ | New work alone is more than you can handle | New work fits, but repeats push attempts over capacity | You add a little capacity when the repeats are the problem |
| **A:** Admission limit **B:** Longer queue | Excess work is refused quickly and cheaply | Excess work is accepted and waits | Accepted work goes stale, and people send it again |
| **A:** Gentler reaction **B:** Shorter delay | You cannot speed up the information or response | You can see or act on results sooner | Too gentle is slow; reacting hard with a long delay swings widely |

Here $\lambda$ is new real jobs per unit of time, $C$ is attempts you can handle in that time, and $a$ is attempts per real job.

### Interleaved Practice Set

Try each one before opening its answer. Draw it, sign it, nudge it, go all the way around.

> [!question] 1. The permit counter  
> A permit office counts unfinished applications at the end of each week: 40, 44, 52, 68, 100. New applications arrive at a steady rate. More of them now come back with mistakes. A supervisor says, "The staff are just careless."
>
> What loop would you test, what are its signs, and what observation would count against it?

> [!check]- Answer & Why  
> **[Confirmed by the numbers]** The weekly increases are 4, 8, 16 and 32, so the pile is growing faster each week.
>
> **[Inference]** A reinforcing loop to test: bigger pile →(+) more rushing →(+) more mistakes →(+) more rework →(+) bigger pile. All links are +, and a nudge to the pile comes back in the same direction.
>
> **Counts against it:** returned applications stay flat while the pile grows, or the extra pile is fully explained by something outside the loop, such as fewer staff on duty.
>
> "Careless" stops the investigation too early. Ask what is shaping the mistakes. A first move is to protect the time for checking and limit how much work is open at once.

> [!question] 2. The stockroom swing  
> A shop wants 100 units on the shelf, and customer demand is steady. Stock rises past 100 on day 9 and peaks on day 13. It falls past 100 on day 17 and bottoms out on day 21. The manager plans to order **more aggressively** to fix the swings.
>
> Estimate the lag, and judge the plan.

> [!check]- Answer & Why  
> **Lag:** about **4 days**, from crossing the target (day 9) to turning (day 13). The second half agrees: day 17 to day 21.
>
> The peak and the trough are 8 days apart, so a full swing is about 16 days. That is not the lag.
>
> **[Inference]** This is a balancing loop with delay. Orders react to the shelf now, while earlier orders are still on the way.
>
> **The plan is likely to backfire.** A stronger reaction plus the same delay gives bigger overshoot. Better: count what is ordered but not yet arrived, correct only part of the remaining gap, and shorten delivery time if possible.

> [!question] 3. The help line  
> A help line can handle $C = 100$ calls per minute. New problems arrive at $\lambda = 80$ per minute. After a short outage, callers give up after 30 seconds and redial, averaging $a = 3$ attempts per problem. About 600 calls are waiting. A manager proposes raising capacity by 20% and says the rest "will clear now that the outage is over."
>
> Will that work? What would you do?

> [!check]- Answer & Why  
> **Check the trap:** $80 < 100 < 80 \times 3 = 240$. New problems fit, but attempts do not.
>
> **A 20% increase** gives $C = 120$, still far below 240. At 100 calls per minute, 600 waiting calls mean about **6 minutes** of waiting, far beyond 30 seconds. If the line keeps working calls that were abandoned or duplicated, the repeats can keep the pile alive after the outage.
>
> **Starting cap:** $C \times \text{timeout} = 100 \times 0.5 = 50$ waiting calls. Beyond that, reject at once with a cheap message that says when to try again. Also remove abandoned and duplicate calls from the queue, and encourage spaced-out retries. Then adjust the cap by watching how many problems actually get solved.

> [!question] 4. Two charts, one meeting  
> Chart A shows weekly defects: 80, 56, 42, 34. Chart B shows active volunteers: 90, 87, 81, 69. A team member says, "Both are going down, so both have the same kind of loop."
>
> Are they right?

> [!check]- Answer & Why  
> **No.** Direction alone never identifies a loop. Look at the step sizes.
>
> - **Chart A** falls by 24, 14, then 8. The shrinking steps suggest **[Inference]** a balancing process that is levelling off. If the pattern holds, it settles somewhere in the low 20s **[Speculation]**. Ask whether that is acceptable, or whether the goal is much lower.
> - **Chart B** falls by 3, 6, then 12. The growing steps suggest **[Inference]** a reinforcing loop going **down**. One to test: fewer volunteers → more shifts each → more burnout → even fewer volunteers.
>
> Four points are thin evidence. For B, check whether shifts per person really rose **before** people left. If they did not, look for another cause.

### Novel Transfer Challenge

> [!question] The blood bank appeal  
> A blood bank wants 200 units on its shelf, and donated blood expires after a limited time.
>
> - When stock is below 200, the coordinator sends a mass appeal **every day**.
> - Donated blood becomes usable about **7 days** after an appeal.
> - The booking hotline handles 120 calls per hour. After an appeal, 90 people per hour want to book. Callers give up after 3 minutes and redial, averaging 2 attempts each.
> - Busy staff are making more errors on donor forms, which must then be redone.
>
> The coordinator says: "Send bigger appeals. A large buffer is always safer. And tell the staff to stop making mistakes."
>
> 1. Name the loops and their types.
> 2. Predict what happens to the shelf.
> 3. Is the hotline trapped? What cap would you start with?
> 4. Answer all three of the coordinator's claims, and say what would show your diagnosis is wrong.

> [!check]- Answer & Why  
> **1. Loops**
>
> - **Stock correction (balancing, delayed):** lower stock →(more) appeals → more donations → higher stock.
> - **Redialing (reinforcing):** more callers waiting → longer wait → more redials → more callers waiting.
> - **Rework (reinforcing, to test):** more waiting work → more rushing → more form errors → more waiting work.
>
> **2. The shelf.** **[Inference]** It is likely to overshoot. Around seven daily appeals can go out before the first one shows up as usable blood. The donations they trigger then arrive in a wave. Some blood may expire, appeals may stop, and a later shortage can follow.
>
> **3. The hotline.** $90 < 120 < 90 \times 2 = 180$, so it is in the trap condition. The rate is 2 calls per minute, so the starting cap is $2 \times 3 = 6$ waiting callers. Beyond that, reject quickly and offer a booking slot or a later time.
>
> **4. The claims**
>
> - **"Bigger appeals."** This reacts harder across the same delay, and it sends even more calls to a hotline that is already trapped. Instead, track donors who have booked or donated but whose blood is not yet usable. Appeal only for the gap that remains.
> - **"A large buffer is always safer."** Not here. Extra blood can expire, and a huge intake adds load on staff. Some reserve helps, but its size has a cost.
> - **"Stop making mistakes."** Human error is not the end of the investigation. Check what creates the rush, and follow where the errors send work next.
>
> **What would count against this diagnosis?**
>
> - The shelf swings track changes in hospital demand, and continue the same way after appeals account for blood already on the way.
> - Redials fall sharply, but the waiting work does not improve.
> - Form errors are just as common in quiet hours as in busy ones.
>
> **The question to carry forward:** *What have we already changed that has not shown up yet?*


# Inventory Whiplash

## Play the Ordering Game

## Play the Ordering Game

### Advance Organizer

**Goal.** A shop's customers start buying a little more. You will keep weekly records for a shop, a wholesaler, a bakery and a mill, and measure how big the change looks at each one.

**What you already have**

- **The Coffee Counter Collapse:** when more is asked of a step than it can serve, the unserved work piles up as a backlog.
- **The Slow Shower:** when results arrive late, a correction can overshoot.
- **Write the Rule, Run the Table:** an update rule turns this row's values into the next row's.
- **Stocks and flows:** a stock is what has piled up, and inflows and outflows change it.

**When to use this procedure:** use it when stages order from one another and goods take time to arrive.

```mermaid
flowchart LR
    G["Grain (never short)"] ==>|"milling: 2 weeks"| M["Mill"]
    M ==>|"flour: 2 weeks"| B["Bakery"]
    B ==>|"bread: 2 weeks"| W["Wholesaler"]
    W ==>|"bread: 2 weeks"| S["Shop"]
    S ==>|"sales: same week"| C["Customers"]
    C -.->|"demand"| S
    S -.->|"order"| W
    W -.->|"order"| B
    B -.->|"order"| M
```

Solid arrows are goods moving down the chain. Dashed arrows are orders moving up.

#### Three new terms

- **Order lead time:** the time from placing an order until the goods reach your shelf. Here it is 2 weeks, if your supplier has stock.
- **Stock on order** (also called the **pipeline**): everything you have ordered that has not yet arrived.
- **Backorder:** goods that were asked for, could not be sent yet, and are **still owed**. The order is not lost.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![A supplier holds an unfilled order slip, two trucks travel toward a shop, and the shop shelf holds crates. A bracket labeled stock on order covers the slip and trucks only.](Attachments/ch04_it01_v1.jpg)
*Stock on order is what is on the way plus what your supplier still owes you.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

#### The rules of the game

Goods are counted in **crates** of long-life bread. The mill's flour is counted as "enough for one crate." Each week, work through the shop, wholesaler, bakery and mill, in that order:

1. **Receive** what your supplier sent 2 weeks ago.
2. **Read** what is asked of you this week, $D$. This is the order from the stage below, and it reaches you the same week.
3. **Ship** as much as you can of your old backorder plus $D$. Whatever you cannot ship is your new backorder.
4. **Order** by the house rule: what was just asked of you, plus the change since last week, never below zero.

$$
\text{Order} = \max\big(0,\; D + (D - D_{\text{last week}})\big)
$$

5. **Update** stock on order: old amount + new order − arrivals.

The mill's "order" is a new milling run, ready 2 weeks later.

**Starting state (week 0), at every stage:** 20 crates on the shelf, no backorder, 40 on order (20 due in week 1 and 20 in week 2). Everyone has been asked for 20 a week.

> [!question] Entry Prediction  
> From week 1, customers buy **24** crates a week instead of 20, and then stay at 24. What is the largest milling run the mill starts in any one week?
>
> A) 24 B) 28 C) about 40 D) more than 80

> [!check]- Answer & Why  
> **D. The largest run is 84 crates.** Each stage sees only the order from the stage below. It cannot tell the extra "catch-up" crates in that order from real extra buying, so it adds its own extra on top. In week 1 the rise above 20 is 4 at the customers, then 8, 16, 32 and 64 up the chain.
>
> If you chose A or B, you assumed a small change stays small. The ledgers below show where that fails.

---

### Conceptual Why + Worked Example

#### Why a new demand level needs extra orders

In a steady chain, Little's Law tells you how much is on order:

$$
\text{on order} = \text{weekly arrivals} \times \text{lead time}
$$

At 20 crates a week, that is $20 \times 2 = 40$. At 24 a week, it must become $24 \times 2 = 48$.

Those **8 extra crates** have to come from somewhere. A stage can order more than it is asked for, or it can let its shelf shrink. If it orders more, its supplier sees a jump bigger than the one the stage saw.

#### A quick look at a backorder

Suppose you have 5 on the shelf, 3 arrive, you already owe 2, and you are asked for 10. You have $5+3=8$ available and owe $2+10=12$. You ship 8, leaving **0 on the shelf** and a **backorder of 4**.

#### Worked example: the shop, week 1

| Step | Calculation | Why |
| --- | --- | --- |
| Receive | 20 arrive; $20+20=40$ available | This was sent before anything changed. |
| Ship | $40-24=16$ left | The extra demand is felt at the shelf first. |
| Order | $24+(24-20)=28$ | The rule replaces 24 and adds the rise of 4. |
| On order | $40+28-20=48$ | Add what you ordered, remove what arrived. |

#### The shop's full ledger

| Week | Arrives | Asked | Shipped | Shelf | Backorder | Orders | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 20 | 20 | 20 | 20 | 0 | 20 | 40 |
| 1 | 20 | 24 | 24 | 16 | 0 | **28** | 48 |
| 2 | 20 | 24 | 24 | 12 | 0 | 24 | 52 |
| 3 | 28 | 24 | 24 | 16 | 0 | 24 | 48 |
| 4 | 24 | 24 | 24 | 16 | 0 | 24 | 48 |

- **Week 2:** demand did not change, so the rule adds nothing. The shelf keeps falling because the bigger order has not arrived yet.
- **Week 3:** the 28 ordered in week 1 arrives, exactly one lead time later.
- **End state:** on order is 48, as Little's Law requires. The rule ordered only 4 of the 8 extra crates, so the other 4 came off the shelf.

#### The wholesaler's ledger

The wholesaler's "Asked" column is the shop's "Orders" column.

| Week | Arrives | Asked | Shipped | Shelf | Backorder | Orders | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 20 | 20 | 20 | 20 | 0 | 20 | 40 |
| 1 | 20 | 28 | 28 | 12 | 0 | **36** | 56 |
| 2 | 20 | 24 | 24 | 8 | 0 | **20** | 56 |
| 3 | 36 | 24 | 24 | 20 | 0 | 24 | 44 |
| 4 | 20 | 24 | 24 | 16 | 0 | 24 | 48 |

- **Week 1:** it saw a rise of 8, so it ordered $28+8=36$.
- **Week 2:** the shop's order fell from 28 to 24, so the wholesaler ordered $24-4=20$. Customers never bought less, yet the wholesaler's supplier sees a sharp drop from 36 to 20.

---

### Faded Example

#### Part 1: the bakery

The bakery's "Asked" column is the wholesaler's "Orders" column. Arrivals are given.

> [!question] Fill the blanks
>
| Week | Arrives | Asked | Shipped | Shelf | Backorder | Orders | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 20 | 20 | 20 | 20 | 0 | 20 | 40 |
| 1 | 20 | 36 | 36 | 4 | 0 | ___ | ___ |
| 2 | 20 | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | 40 | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | 16 | ___ | ___ | ___ | ___ | ___ | ___ |

> [!check]- Answer & Why
>
| Week | Arrives | Asked | Shipped | Shelf | Backorder | Orders | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 20 | 36 | 36 | 4 | 0 | **52** | 72 |
| 2 | 20 | 20 | 20 | 4 | 0 | **4** | 56 |
| 3 | 40 | 24 | 24 | 20 | 0 | 28 | 44 |
| 4 | 16 | 24 | 24 | 12 | 0 | 24 | 52 |
>
> **Why:** in week 1 the rise is $36-20=16$, so the order is $36+16=52$. In week 2 the incoming order drops by 16, so the order is $20-16=4$.
>
> In week 3 only 40 of the 52 crates arrive. The mill ran short, as Part 2 shows.

#### Part 2: the mill

The mill's "Asked" column is the bakery's "Orders" column. Its arrivals are its own milling runs from 2 weeks earlier.

> [!question] Fill the blanks
>
| Week | Arrives | Asked | Shipped | Shelf | Backorder | Starts | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 20 | 20 | 20 | 20 | 0 | 20 | 40 |
| 1 | 20 | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | 20 | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

> [!check]- Answer & Why
>
| Week | Arrives | Asked | Shipped | Shelf | Backorder | Starts | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 20 | 52 | 40 | 0 | **12** | **84** | 104 |
| 2 | 20 | 4 | 16 | 4 | 0 | **0** | 84 |
| 3 | 84 | 28 | 28 | 60 | 0 | 52 | 52 |
| 4 | 0 | 24 | 24 | 36 | 0 | 20 | 72 |
>
> - **Week 1:** the mill has 40 and is asked for 52, so 12 go on backorder. The bakery waits 3 weeks, not 2, for those crates. Lead time stretches when a supplier runs short.
> - **Week 2:** it ships the 12 owed plus 4 new. The rule gives $4+(4-52)=-44$, but you cannot start a negative run, so it starts 0.
> - **Weeks 3 and 4:** the huge run arrives, followed by nothing. The shelf jumps to 60 and then starts to drain.
>
> **Swing from week 0 to week 5** (the range of weekly orders or runs):
>
| Stage | Highest | Lowest | Range |
| --- | --- | --- | --- |
| Customers | 24 | 20 | **4** |
| Shop | 28 | 20 | **8** |
| Wholesaler | 36 | 20 | **16** |
| Bakery | 52 | 4 | **48** |
| Mill | 84 | 0 | **84** |

#### What the mill experiences

**Mill runs compared with customer demand (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Customer demand steps from 20 to 24 and stays flat, while mill runs jump to 84, fall to 0, rise to 52, fall to 20 and settle at 24" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>Mill runs compared with customer demand (svg_diagram)</title>  
<g stroke="currentColor" stroke-opacity="0.2">  
<line x1="70" y1="300" x2="610" y2="300" />  
<line x1="70" y1="240" x2="610" y2="240" />  
<line x1="70" y1="180" x2="610" y2="180" />  
<line x1="70" y1="120" x2="610" y2="120" />  
<line x1="70" y1="60" x2="610" y2="60" />  
</g>  
<g fill="currentColor" text-anchor="end">  
<text x="58" y="304">0</text>  
<text x="58" y="244">20</text>  
<text x="58" y="184">40</text>  
<text x="58" y="124">60</text>  
<text x="58" y="64">80</text>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="70" y="320">0</text>  
<text x="160" y="320">1</text>  
<text x="250" y="320">2</text>  
<text x="340" y="320">3</text>  
<text x="430" y="320">4</text>  
<text x="520" y="320">5</text>  
<text x="610" y="320">6</text>  
<text x="340" y="345">Week</text>  
</g>  
<polyline points="70,240 160,228 250,228 340,228 430,228 520,228 610,228" fill="none" stroke="currentColor" stroke-width="2.5" stroke-dasharray="6 4" />  
<polyline points="70,240 160,48 250,300 340,144 430,240 520,228 610,228" fill="none" stroke="`#d9480f`" stroke-width="3" />  
<g fill="`#d9480f`" text-anchor="middle">  
<text x="160" y="38">Mill: 84</text>  
<text x="250" y="292">0</text>  
<text x="340" y="134">52</text>  
</g>  
<text x="560" y="214" fill="currentColor" text-anchor="middle">Customers: 24</text>  
</svg>

Customers changed once. The mill went up, down to zero, up again and down again before settling.

---

### Boundary Conditions & Failure Modes

#### When the swing changes

The growth you saw is not automatic. It depends on what each stage does with the orders it receives.

| Situation | What happens | The catch |
| --- | --- | --- |
| Every stage orders only what it is asked for | Orders go from 20 to 24 everywhere, with no extra swing. | All 8 extra pipeline crates come off each shelf, which falls from 20 to 12. |
| Demand never changes | The "change" part of the rule is zero, so orders stay flat. | This says nothing about how the chain handles a change. |
| Demand steps **down** from 20 to 16 | The swing still grows upstream. | The bakery's rule asks for −12 in week 1, so the zero limit cuts it to 0. |
| Lead time is longer | Under this house rule, orders stay the same. | Shelves and stock on order do change, and shortages can last longer. Rules that react to the shelf can also carry that delay into orders, as in the slow shower. |

The zero limit has a lasting effect. The mill could not "un-mill" 44 crates, so it ends with **60 on the shelf** instead of 20, while every other stage ends with 16.

#### Ledger errors to catch

| Error | Correction |
| --- | --- |
| Dropping a backorder next week | Add it to what you owe until it is shipped. |
| Counting an order as arriving at once | It arrives after shipping, at least 2 weeks later. |
| Using customer demand as the mill's demand | Each stage reads only the order from the stage directly below. |
| Leaving backorders out of stock on order | Stock on order = goods on trucks + your supplier's backorder to you. |

For example, the bakery's 72 on order in week 1 is 20 and 40 on the way, plus 12 the mill still owes.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Use the same four stages, lead time and house rule. Every stage starts with 30 on the shelf, 60 on order, no backorder, and 30 asked per week. From week 1, customers buy 35.
>
> 1. Record each stage's orders for weeks 1 to 3.
> 2. Keep the mill's full ledger for weeks 1 to 3.
> 3. Give the range of orders at each stage from week 0 to week 3.

> [!check]- Answer & Why  
> **Orders**
>
| Week | Customers | Shop | Wholesaler | Bakery | Mill |
| --- | --- | --- | --- | --- | --- |
| 1 | 35 | 40 | 50 | 70 | 110 |
| 2 | 35 | 35 | 30 | 10 | 0 |
| 3 | 35 | 35 | 35 | 40 | 70 |
>
> **Mill ledger**
>
| Week | Arrives | Asked | Shipped | Shelf | Backorder | Starts | On order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 30 | 70 | 60 | 0 | 10 | 110 | 140 |
| 2 | 30 | 10 | 20 | 10 | 0 | 0 | 110 |
| 3 | 110 | 40 | 40 | 80 | 0 | 70 | 70 |
>
> **Ranges:** customers 5, shop 10, wholesaler 20, bakery 60, mill 110.
>
> **Why:** each stage adds the change it sees to the order it passes up. In week 2 the mill's rule gives $10-60=-50$, which becomes 0.

> [!question] Transfer: a new setting  
> A hospital ward orders gloves from the hospital store, which orders from a distributor. All three follow the house rule. The ward had been using 50 boxes a week. From week 1 it uses **44**.
>
> In week 2 the distributor's manager sees her own order jump above 50 and says, "The hospital must be using more gloves." Work out the orders for weeks 1 and 2 and test her claim.

> [!check]- Answer & Why
>
| Week | Ward use | Ward orders | Store orders | Distributor orders |
| --- | --- | --- | --- | --- |
| 1 | 44 | 38 | 26 | 2 |
| 2 | 44 | 44 | 50 | **74** |
>
> **Her claim is wrong.** Ward use fell from 50 to 44 and stayed there. The ward's order rose from 38 back to 44 only because its one-time cut was over. The rule treated that recovery as growth, and the store's rise from 26 to 50 then made the distributor order $50+24=74$.
>
> A drop in final use can produce a later order **above the old normal** further up the chain.

---

### Retention Anchors

**Decision trigger:** when orders upstream swing far more than final sales, write a weekly ledger for each stage and compare the ranges.

**Invariants**

- A backorder stays owed until it is shipped.
- Stock on order = goods on the way + the supplier's backorder to you.
- In a steady chain, stock on order = weekly demand × lead time.
- Each stage responds to the orders it receives, which may differ greatly from what customers buy.

**Common traps**

- "A 4-crate change stays a 4-crate change." Here it became a mill run of 84.
- "A big upstream order proves big customer demand." Trace it back one stage at a time.
- "Once demand is steady, the chain is steady at once." The mill was still working through the change weeks later.

## How a Ripple Becomes a Wave

## How a Ripple Becomes a Wave

### Advance Organizer

**Where this fits:** this is Chapter 4, Inventory Whiplash. You have placed orders in the ordering game. Now you will trace *why* orders can swing wildly, so that the next unit can build a calmer ordering rule.

**The problem it solves:** a supplier sees a huge jump in orders. Did customers suddenly want much more, or did the ordering system create the jump?

**What we need first, and why:**

- *Play the Ordering Game* had you place orders while goods took time to arrive.
- *Reading Loop Fingerprints* showed that delayed correction can draw an up-and-down (oscillating) graph.
- **Order lead time** is the wait between ordering and receiving. **Stock on order** is what you have ordered but not yet received.

Three new words: the **end customer** is the person who finally buys the item. **Upstream** means toward the factory. **Downstream** means toward the end customer.

All shops, factories and numbers here are invented for teaching, so you can check every table by hand. Statements about real research carry citations.

> [!question] Ready check  
> A shop ordered 10 crates last week and 10 the week before. Neither order has arrived. How much stock is on order?

> [!check]- Answer & Why  
> **20 crates.** Both orders are still travelling. They are not on the shelf, but they are coming. Keep this idea ready, because the whole unit depends on it.

---

> [!question] Entry Prediction  
> A shop sells 10 crates of juice every week. In **one** week it sells 14, then goes back to 10 for good.
>
> Each week the shopkeeper orders: *crates sold this week, plus however many the shelf is short of 20*. If the shelf holds more than 20, she subtracts the extra. An order cannot go below zero. An order placed at the end of week 1 arrives at the start of week 4.
>
> Over the next few months, what is her largest weekly order? **A)** 14 **B)** 18 **C)** 28

> [!check]- Answer & Why  
> **C) 28 crates**, even though customers never bought more than 14. She keeps ordering to fix a gap without counting the fix that is already travelling. You will trace this below.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete chain

The shop buys from a **wholesaler** (a business that sells to shops). The wholesaler buys from a factory.

```mermaid
flowchart LR
    C["End customers"] -->|"buy from"| S["Shop"]
    S -->|"orders"| W["Wholesaler"]
    W -->|"orders"| F["Factory"]
    F -.->|"goods, after a delay"| W
    W -.->|"goods, after a delay"| S
```

The wholesaler never sees the people buying juice. It sees only the shop's orders.

#### Step 2: Worked example, the shelf-only rule

Before week 1 everything is steady: 20 crates on the shelf, orders of 10, and two orders of 10 on the way whenever she places a new one. Assume her supplier sends every order in full and on time.

Each week runs in this order: delivery arrives, customers buy, she counts the shelf, she orders.

| Week | Arrives | Sold | Shelf at end | Order | Why |
| --- | --- | --- | --- | --- | --- |
| 0 | 10 | 10 | 20 | 10 | Steady |
| 1 | 10 | **14** | 16 | 14 + 4 = **18** | Sold more, shelf is 4 short |
| 2 | 10 | 10 | 16 | 10 + 4 = **14** | Still 4 short, so she orders the 4 again |
| 3 | 10 | 10 | 16 | 10 + 4 = **14** | And again |
| 4 | 18 | 10 | 24 | 10 − 4 = **6** | Week 1's order lands, shelf is over |
| 5 | 14 | 10 | 28 | 10 − 8 = **2** | More extras land |
| 6 | 14 | 10 | 32 | **0** | Far too much stock |

Her cuts then cause a new shortage later:

| Week | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Shelf at end | 28 | 20 | 10 | 2 | 2 | 12 | 30 |
| Order | 2 | 10 | 20 | **28** | **28** | 18 | 0 |

One busy week produced a repeating swing. This is the delayed-oscillation shape.

> [!question] Checkpoint  
> In week 2, customers bought the normal 10. Why did she still order 14?

> [!check]- Answer & Why  
> The shelf was still 4 short, and her rule looks only at the shelf. It ignores the 18 crates ordered in week 1 that are still travelling, so the same shortage gets ordered a second time.

#### Step 3: Change one thing

Now add one term. Normally 20 crates are on the way when she orders. If more than 20 are coming, she subtracts the extra:

$$
\text{order} = \text{sold} + (20 - \text{shelf}) + (20 - \text{on the way})
$$

As before, a negative result means ordering zero.

| Week | Arrives | Shelf at end | On the way | Order |
| --- | --- | --- | --- | --- |
| 1 | 10 | 16 | 20 | 14 + 4 + 0 = **18** |
| 2 | 10 | 16 | 10 + 18 = 28 | 10 + 4 − 8 = **6** |
| 3 | 10 | 16 | 18 + 6 = 24 | 10 + 4 − 4 = **10** |
| 4 | 18 | 24 | 6 + 10 = 16 | 10 − 4 + 4 = **10** |
| 5 | 6 | 20 | 10 + 10 = 20 | **10** |

The swing dies out. Her first order is still bigger than the sales blip, so this is **not** a perfect rule. It does stop her from ordering the same shortage again and again. The next unit works on the rule further.

#### Step 4: Pass the orders upstream

Go back to the shelf-only shop. Suppose the wholesaler also uses the shelf-only rule, with a 20-crate shelf and the same delay. Its "sales" are the shop's orders.

| Week | Arrives | Ships to shop | Shelf at end | Wholesaler's order |
| --- | --- | --- | --- | --- |
| 1 | 10 | 18 | 12 | 18 + 8 = **26** |
| 2 | 10 | 14 | 8 | 14 + 12 = **26** |
| 3 | 10 | 14 | 4 | 14 + 16 = **30** |
| 4 | 26 | 6 | 24 | 6 − 4 = **2** |
| 5 | 26 | 2 | 48 | **0** |
| 6 | 30 | 0 | 78 | **0** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 370" role="img" aria-label="Line graph of weeks 0 to 6. Customer sales peak at 14, shop orders peak at 18, wholesaler orders peak at 30.">  
<title>Orders swing more at each step upstream (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="15" fill="currentColor">Orders swing more at each step upstream (svg_diagram)</text>  
<path d="M60 280H600 M60 200H600 M60 120H600 M60 40H600" stroke="currentColor" stroke-opacity="0.18" fill="none" />  
<g font-size="12" fill="currentColor" text-anchor="end"><text x="48" y="284">0</text><text x="48" y="204">10</text><text x="48" y="124">20</text><text x="48" y="44">30</text></g>  
<g font-size="12" fill="currentColor" text-anchor="middle"><text x="60" y="298">0</text><text x="150" y="298">1</text><text x="240" y="298">2</text><text x="330" y="298">3</text><text x="420" y="298">4</text><text x="510" y="298">5</text><text x="600" y="298">6</text><text x="320" y="316">Week (vertical: crates)</text></g>  
<polyline points="60,200 150,168 240,200 330,200 420,200 510,200 600,200" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<polyline points="60,200 150,136 240,168 330,168 420,232 510,264 600,280" fill="none" stroke="`#d97706`" stroke-width="3" stroke-dasharray="10 5" />  
<polyline points="60,200 150,72 240,72 330,40 420,264 510,280 600,280" fill="none" stroke="`#dc2626`" stroke-width="3" stroke-dasharray="3 4" />  
<g font-size="12" fill="currentColor"><text x="156" y="164">14</text><text x="156" y="132">18</text><text x="338" y="38">30</text></g>  
<path d="M70 345H110" stroke="`#2563eb`" stroke-width="3" />  
<path d="M255 345H295" stroke="`#d97706`" stroke-width="3" stroke-dasharray="10 5" />  
<path d="M430 345H470" stroke="`#dc2626`" stroke-width="3" stroke-dasharray="3 4" />  
<g font-size="12" fill="currentColor"><text x="117" y="349">Customer sales</text><text x="302" y="349">Shop orders</text><text x="477" y="349">Wholesaler orders</text></g>  
</svg>

#### Step 5: The abstract rule

The **bullwhip effect** is the growth of order swings as you move upstream. It is named for the way motion varies along a cracked whip. Researchers Lee, Padmanabhan and Whang describe orders varying more than sales, with a distortion that tends to increase as one moves upstream. [gsb.stanford.edu](https://www.gsb.stanford.edu/insights/whang-lee-eliminating-bullwhip-effect-supply-chains)[ie.bilkent.edu.tr](https://courses.ie.bilkent.edu.tr/ie102/wp-content/uploads/sites/12/2019/02/Lee-Padmanabhan-Whang-1997-MS.pdf)

To test for it, compare **ranges** (largest minus smallest) over the same weeks. In weeks 0 to 6:

$$
\underbrace{14-10=4}_{\text{customer sales}} \;<\; \underbrace{18-0=18}_{\text{shop orders}} \;<\; \underbrace{30-0=30}_{\text{wholesaler orders}}
$$

---

### First-Principles Mechanism & Misconceptions

#### Cause 1: Ignored pipeline stock, made possible by lag

**Ignored pipeline stock** means ordering as if the goods already on the way did not exist. The "pipeline" is your stock on order.

The causal chain is:

1. The shelf runs short, so you order.
2. Because of lead time, the shelf **stays** short for a while.
3. You read the unchanged shelf as "my order was not enough" and order again.
4. All the orders eventually arrive, so you have too much and cut hard.

In weeks 1 to 3 our shop ordered $8 + 4 + 4 = 16$ crates above normal, to cover a real extra need of 4.

This is the Slow Shower again. The order is the tap, the goods on the way are the water still in the pipe, and the shelf is the temperature on your skin.

The pattern has been studied with a supply-chain exercise called the Beer Game. John Sterman's 1989 work found that players tend to ignore some or all of their pipeline inventory. [link.springer.com](https://link.springer.com/article/10.1007/s10696-009-9054-3)

#### Cause 2: Order batching

**Order batching** means saving up needs and ordering them in one lump. Real firms may do it because it saves time and money. [gsb.stanford.edu](https://www.gsb.stanford.edu/index%2ephp/insights/whang-lee-eliminating-bullwhip-effect-supply-chains)

A shop sells 10 a week but orders once every 4 weeks:

| Week | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Sales | 10 | 10 | 10 | 10 |
| Order | 40 | 0 | 0 | 0 |

The average order is 10, the same as sales. But the median is 0, and the order range is 40 while the sales range is 0.

Timing matters too. If four such shops all order in week 1, the supplier sees 160, 0, 0, 0. If each picks a different week, it sees 40, 40, 40, 40.

#### Cause 3: Shortage gaming

**Shortage gaming** means ordering more than you need because you expect the supplier to ration (hand out only part of each order).

A supplier has 60 crates. Three shops each truly need 30. It shares the crates in proportion to what each shop orders.

| Orders (A, B, C) | Total ordered | A gets | B gets | C gets |
| --- | --- | --- | --- | --- |
| 30, 30, 30 | 90 | 20 | 20 | 20 |
| **60**, 30, 30 | 120 | **30** | 15 | 15 |
| 60, 60, 60 | 180 | 20 | 20 | 20 |

Inflating helps A if the others stay honest. Once everyone inflates, nobody gains, and the supplier sees demand for 180 when the real need is 90. When supply recovers, shops may cancel the padding.

One proposed remedy is to share scarce goods by past usage, not on present orders. Then a bigger order no longer buys a bigger share. [ischool.berkeley.edu](https://courses.ischool.berkeley.edu/i290-4/s03/readings/bullwhip.htm)

#### Where each cause applies

| Cause | Needs | Clue to look for |
| --- | --- | --- |
| Ignored pipeline stock | A delay long enough that you order again before goods arrive | Repeat orders while earlier ones are still travelling |
| Order batching | A reason to lump orders together | Regular lumps with quiet gaps |
| Shortage gaming | An expected shortage and a sharing rule that rewards big orders | Jump after shortage news, then cancellations |

Causes can combine. A range test shows that swings grew, but not why.

```mermaid
flowchart TD
    A["Upstream order spike"] --> B{"Did end-customer sales swing as much?"}
    B -->|"Yes"| R["Real demand change"]
    B -->|"No, much less"| D["Amplification: check all three"]
    D --> E["Repeat orders during lead time? Ignored pipeline"]
    D --> F["Calendar or load-size lumps? Batching"]
    D --> G["Fear of rationing? Shortage gaming"]
```

#### Misconception 1: "A warehouse spike proves customers wanted more"

> [!question] Predict  
> The wholesaler orders 30 crates in week 3. How many did end customers buy that week?

> [!check]- Answer & Why  
> **10, the normal amount.**
>
> **Refute:** an order is a decision made by the stage below, not a direct reading of customer demand.
>
> **Repair:** before explaining any spike, put end-customer sales and orders side by side for the same weeks. Allow for the delay between them.

#### Misconception 2: "If each stage is sensible, the chain is sensible"

> [!question] Predict  
> Each shop in the rationing table inflates its order to protect itself. Does that protect the group?

> [!check]- Answer & Why  
> **No.** All three still get 20, and the supplier now sees false demand.
>
> **Refute:** a choice that helps one stage can harm the whole chain. Lee and colleagues argue that the effect can follow from players' rational behavior within the way the chain is set up.  
> [mis.temple.edu](https://community.mis.temple.edu/mis3537beaver2016/files/2016/01/Bullwhip-Effect-on-SC.pdf)  
> **Repair:** judge the ordering rules together. This is the same trap as keeping every step busy: a good local score does not guarantee good system flow. Ordering extra "to be safe" can also add risk, because padded orders may lead to goods nobody needs.

#### Misconception 3: "The buyer was careless"

> [!question] Predict  
> You replace our shopkeeper with a very careful new one who follows the same shelf-only rule. What changes?

> [!check]- Answer & Why  
> **Nothing.** The same inputs and rule give the same table.
>
> **Repair:** do not stop at "human error." Ask why the order looked reasonable. Here the trigger showed shelf stock and left out stock on order. Fix that: show what is on the way and subtract the extra.

---

### Contrasting Cases

| Case | What end users do | What the supplier sees | Diagnosis |
| --- | --- | --- | --- |
| **A.** A clinic reorders gloves daily while the shelf looks low. Delivery takes 6 days. | Use is steady | Several large orders in a row, then none | Ignored pipeline stock, with lag |
| **B.** An office orders paper on the first of each month. | Use is steady | A monthly lump | Order batching |
| **C.** Stores hear that batteries will be rationed. | Buy as usual | Orders triple, later cancellations | Shortage gaming |
| **Non-example.** A bakery's sales rise from 10 to 30 sacks of rolls a week and stay there. Supplies arrive overnight, and its orders go from 10 to 30. | Buy much more | Orders rise by the same amount | Real demand, **not** bullwhip |

The non-example has large orders but no amplification: both changed by 20.

#### Now you finish the trace

A pharmacy wants 30 packs on its shelf. It normally sells and orders 10 a week, so 20 are on the way when it orders. In week 1 it sells 15, then 10 again. Delivery timing matches the juice shop.

**Worked week 1:** 10 arrive, 15 sell, the shelf ends at 25. Under the shelf-only rule, the order is $15 + 5 = 20$.

> [!question] Faded step 1  
> Find the shelf-only orders for weeks 2 and 3. How much did weeks 1 to 3 order above normal, and what was the real extra need?

> [!check]- Answer & Why  
> Each week 10 arrive and 10 sell, so the shelf stays at 25. Each order is $10 + 5 = 15$.
>
> Extra ordered is $10 + 5 + 5 = 20$, for a real need of **5**. The unchanged shelf triggered repeat orders for the same gap.

> [!question] Faded step 2  
> Redo weeks 2 and 3 with the extra term $(20 - \text{on the way})$.

> [!check]- Answer & Why  
> **Week 2:** on the way is $10 + 20 = 30$, so the order is $10 + 5 - 10 = 5$.
>
> **Week 3:** on the way is $20 + 5 = 25$, so the order is $10 + 5 - 5 = 10$.
>
> Total extra across weeks 1 to 3 is $10 - 5 + 0 = 5$, exactly the real need. Counting the pipeline cancels the repeat ordering.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how lead time plus ignored pipeline stock turns a small shortage into a large order swing.

> [!check]- Answer & Why  
> The shortage stays visible while the replacement travels. A buyer who ignores what is on the way orders for it again. The orders then arrive together, creating excess and a sharp cut.
>
> A strong answer includes the delay, the repeat order and the later reversal.

> [!question] 2. Discrimination  
> Name the most likely cause of each report, and one record you would check.
>
> - **P:** A factory gets heavy orders in the last week of each quarter and very few otherwise. Store sales are level.
> - **Q:** After news of a part shortage, dealers double their orders. Many cancel when supply returns.
> - **R:** A depot's orders and end-customer sales both rose by about 40 units a week and stayed up.

> [!check]- Answer & Why
>
> - **P: batching.** Check the buyers' ordering calendar, because lumps that follow dates point to a timing rule.
> - **Q: shortage gaming.** Check orders against past usage and cancellations, to see whether they were padded.
> - **R: likely real demand.** Check that both cover the same period. Equal-sized changes show no clear amplification.

> [!question] 3. Novel transfer  
> A manager needs to fill **one** empty job. Hiring takes three months. At the start of each month the job is still empty, she sends the recruiting team another hiring request. She does not count earlier requests. The recruiting team says, "Her department must be growing fast."
>
> Diagnose the cause, explain the error in that conclusion, and give the highest-leverage fix.

> [!check]- Answer & Why  
> By the start of month 3 there are three requests for one job. This is **ignored pipeline stock made worse by lag**. The open requests are the "stock on order."
>
> Requests are not the same as real need, so they do not show growth.
>
> The fix is to show open requests next to empty jobs and allow a new request only for a job not already covered. This changes the information and rule that create the duplicates. Telling her to "be careful" changes neither.

> [!question] 4. Spiral link: capacity and recovery  
> Suppose a factory can make 12 crates a week and had no backlog. It receives the wholesaler's orders for weeks 1 to 7: **26, 26, 30, 2, 0, 0, 0**. When does the backlog clear, and why is running flat out during the spike not proof of high end demand?

> [!check]- Answer & Why  
> Each week, new backlog is old backlog plus orders minus 12, never below zero.
>
| Week | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Backlog | 14 | 28 | 46 | 36 | 24 | 12 | 0 |
>
> It clears at the **end of week 7**. The factory is busy with amplified orders while customers bought only 4 extra crates in total. A busy factory may be making goods the chain does not need, which is overproduction.

---

### Retention Anchors

**Primitives**

- **Bullwhip effect:** order swings grow as you move upstream.
- **Ignored pipeline stock:** forgetting what is already on the way.
- **Order batching:** saving needs into lumps.
- **Shortage gaming:** padding orders to win a bigger share.

**Causal edges**

- Lead time + ignored pipeline → repeat orders → excess → sharp cuts.
- Batching + shared timing → bigger lumps upstream.
- Expected rationing + share-by-order rule → inflated orders → false demand.
- One stage's orders → the next stage's demand.

**Refuted ideas**

- An order spike does not prove a customer demand spike.
- Sensible local choices do not guarantee a sensible chain.
- "Careless staff" is not a finished diagnosis. Look at the delay, the information and the rule.

## Write an Ordering Rule That Doesn't Panic

## Write an Ordering Rule That Doesn't Panic

### Advance Organizer

**Goal.** You will set a stock target from first principles, write a one-line ordering rule, and test it against a sudden rise in demand.

**What you need.**

- From *How a Ripple Becomes a Wave*: small changes in customer demand can grow into large swings in orders, especially when buyers ignore goods already on the way.
- From rearranging equations: if $a = b - c$, you can solve for whichever of the three is unknown.

**When this procedure applies.** You refill a stock again and again, new supply arrives after a delay, and customers you can't serve today will wait (a backorder).

This is the *Write the Rule, Run the Table* method applied to a shop shelf. It also revisits *The Slow Shower*, where turning the knob again before the hot water arrives leads to scalding.

> [!question] Entry Prediction  
> A shop sells 100 cartons of oat milk a week. Its supplier takes 2 full weeks to deliver. Each Friday the owner orders **150 minus the cartons on the shelf**. With steady demand, this produces a calm order of 100 every week.
>
> Demand then rises to 120 a week and stays there. What happens to the orders?
>
> - **A.** They rise to 120 and stay there.
> - **B.** They jump once, then settle at 120.
> - **C.** They swing up and down, more widely each time.

> [!check]- Answer & Why  
> **C.** The rule looks only at the shelf. While an order is still on the truck, the shelf stays low, so the owner orders the same missing cartons again. Later, all those orders land together, the shelf floods, and orders collapse. The table below shows it week by week.

### Conceptual Why + Worked Example

#### First, watch the panic rule run

Each week follows the same sequence: the delivery arrives Monday, customers buy during the week, and you order on Friday. An order placed Friday of week 1 is absent for all of weeks 2 and 3, and arrives Monday of week 4.

A negative shelf number means cartons **owed** to waiting customers.

| Week | Arrives | Demand | Shelf on Friday | Already on order (ignored) | New order = 150 − shelf |
| --- | --- | --- | --- | --- | --- |
| 1 | 100 | 100 | 50 | 200 | 100 |
| 2 | 100 | 120 | 30 | 200 | 120 |
| 3 | 100 | 120 | 10 | 220 | 140 |
| 4 | 100 | 120 | −10 | 260 | 160 |
| 5 | 120 | 120 | −10 | 300 | 160 |
| 6 | 140 | 120 | 10 | 320 | 140 |
| 7 | 160 | 120 | 50 | 300 | 100 |
| 8 | 160 | 120 | 90 | 240 | 60 |
| 9 | 140 | 120 | 110 | 160 | 40 |
| 10 | 100 | 120 | 90 | 100 | 60 |
| 11 | 60 | 120 | 30 | 100 | 120 |
| 12 | 40 | 120 | −50 | 180 | 200 |
| 13 | 60 | 120 | −110 | 320 | 260 |
| 14 | 120 | 120 | −110 | **460** | **260** |

Demand moved once, by 20. Orders now range from 40 to 260, and the swing is still growing. In week 14, the owner has 460 cartons coming and orders 260 more.

It is tempting to conclude that "the buyer panicked." But every order here was calculated correctly. A perfectly calm person following this rule gets the same table. **The cause is the rule, so the fix is the rule.**

#### Step 1: Count everything you already have coming

**Inventory position** is your stock after counting all commitments:

$$
\text{Inventory position} = \text{shelf stock} + \text{on order} - \text{backorders}
$$

"Goods on order don't count yet" is half true. They can't be sold today, but they **do** count when deciding what to order, because they will arrive before anything you order now.

```mermaid
flowchart LR
    T["Target"] --> G{"Target minus position"}
    IP["Inventory position"] --> G
    G --> O["New order"]
    O --> P["Goods on order"]
    P -- "arrive after lead time" --> H["Shelf stock and backorders"]
    D["Customer demand"] --> H
    H --> IP
    P == "counted immediately" ==> IP
```

The thick link is the repair. A new order raises your position the moment you place it, so next Friday you don't order the same gap again. It is like a shower that shows you the hot water already in the pipe.

#### Step 2: Work out how long one order must protect you

The **order interval** is the time between your ordering chances (here, 1 week). Order A must carry you until the *next* order, B, can arrive.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 225" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Why the target covers lead time plus order interval (svg_diagram)</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="20" y="90" width="120" height="40" /><rect x="140" y="90" width="120" height="40" /><rect x="260" y="90" width="120" height="40" /><rect x="380" y="90" width="120" height="40" /><rect x="500" y="90" width="120" height="40" />  
<path d="M140 90 Q260 20 380 90" />  
<path d="M260 130 Q380 180 500 130" stroke-dasharray="5 4" />  
<path d="M140 185 L140 195 L500 195 L500 185" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<polygon points="380,90 369,89 374,81" />  
<polygon points="500,130 493,138 489,129" />  
<text x="80" y="115">Week 1</text><text x="200" y="115">Week 2</text><text x="320" y="115">Week 3</text><text x="440" y="115">Week 4</text><text x="560" y="115">Week 5</text>  
<text x="260" y="44">Order A: placed week 1, arrives week 4</text>  
<text x="380" y="173">Order B: arrives week 5</text>  
<text x="320" y="214">A must protect 3 weeks: lead time 2 + order interval 1</text>  
</g>  
</svg>

#### Step 3: Set the target

The **order-up-to target** $S$ is the inventory position you restore each time you order. It is the expected demand over the protection time, plus a cushion called **safety stock** ($SS$):

$$
S = d\,(L + R) + SS
$$

Here $d$ is expected weekly demand, $L$ is lead time and $R$ is the order interval.

The cushion covers demand running above average. Suppose past records show that busy 3-week stretches reach about 350 cartons, against an average of 300. A cushion of 50 covers that.

$$
S = 100 \times (2 + 1) + 50 = 350
$$

#### Step 4: Write the rule

$$
\text{Order} = \max(0,\; S - \text{inventory position})
$$

The "max with 0" means you never place a negative order.

#### Step 5: Stress-test with a demand step

First, keep $S = 350$ after demand rises to 120. The rule calmly orders 120 a week, but the shelf's low point settles at

$$
S - d\,(L+R) = 350 - 120 \times 3 = -10
$$

You would be 10 cartons short **permanently**. A calm rule still needs an up-to-date target.

So recompute: $S = 120 \times 3 + 50 = 410$. We assume, generously, that the owner recognizes the new demand level by the first Friday after it rises.

| Week | Arrives | Demand | Shelf on Friday | On order before ordering | Position | Order |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 100 | 100 | 50 | 200 | 250 | 350 − 250 = 100 |
| 2 | 100 | 120 | 30 | 200 | 230 | 410 − 230 = **180** |
| 3 | 100 | 120 | 10 | 280 | 290 | 120 |
| 4 | 100 | 120 | −10 | 300 | 290 | 120 |
| 5 | 180 | 120 | 50 | 240 | 290 | 120 |
| 6 | 120 | 120 | 50 | 240 | 290 | 120 |

- **One bump, no echo.** The order of 180 is 120 to replace sales plus 60 to raise the target (3 weeks × 20 extra).
- **The week 4 shortage was already locked in.** Nothing ordered after week 1 could arrive before week 5. Only a cushion of at least 60, set in advance, would have prevented it.

#### Step 6 (optional): Correct only part of the gap

**Partial correction** splits the order into routine replacement plus a fraction $f$ of the extra gap, with $f$ between 0 and 1:

$$
\text{Order} = \max\big(0,\; dR + f\,(S - \text{position} - dR)\big)
$$

With $f = 1$, this is the full rule from Step 4. With $f = 0.5$ and $S = 410$, week 2 gives $120 + 0.5 \times (410 - 230 - 120) = 150$. Continuing (halves rounded up), the orders run 150, 135, 128, 124, 122, 121, 120.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 285" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Orders under three rules after a demand step (svg_diagram)</title>  
<path d="M50 30 L50 240 L615 240" fill="none" stroke="currentColor" />  
<path d="M50 150 L615 150" fill="none" stroke="currentColor" stroke-opacity="0.3" />  
<g fill="currentColor"><text x="20" y="49">260</text><text x="20" y="154">120</text><text x="32" y="244">0</text><text x="56" y="256">Week 1</text><text x="580" y="256">Week 14</text></g>  
<polyline fill="none" stroke="`#d9534f`" stroke-width="3" points="60,165 102,150 144,135 186,120 228,120 270,135 312,165 354,195 396,210 438,195 480,150 522,90 564,45 606,45" />  
<polyline fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" points="60,165 102,105 144,150 606,150" />  
<polyline fill="none" stroke="`#3b82c4`" stroke-width="2.5" points="60,165 102,128 144,139 186,144 228,147 270,149 312,149 354,150 606,150" />  
<g fill="currentColor"><text x="85" y="276">Red: panic rule</text><text x="240" y="276">Dashed: full correction</text><text x="440" y="276">Blue: half correction</text></g>  
</svg>

| Rule | Largest order | Lowest shelf | Settles? |
| --- | --- | --- | --- |
| Panic rule | 260 by week 14, still growing | −110 by week 14 | No |
| Full correction | 180 | −10 | Yes, by week 5 |
| Half correction | 150 | −10 | Yes, by about week 10 |

Half correction is gentler on the supplier but refills the shelf more slowly. In week 5 the shelf holds 20 instead of 50. It is a trade-off, not a free improvement.

### Faded Example

A bike shop sells inner tubes. Lead time is 3 weeks, it orders weekly, and the cushion is 30. Demand was 40 a week, so $S = 190$. From week 2, demand is 50.

| Week | Arrives | Demand | Shelf on Friday | On order before ordering | Position | Order |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 40 | 40 | 30 | 120 | 150 | 40 |
| 2 | 40 | 50 | **(a)** | 120 | **(b)** | **(d)** |
| 3 | 40 | 50 | **(e)** | **(f)** | **(g)** | **(h)** |

> [!question] Fill in the steps
>
> 1. Find the new target **(c)**, then fill in (a) to (h) using full correction.
> 2. What would the week 2 order be with $f = 0.5$?
> 3. Under full correction, how far does the shelf fall before the larger order lands?

> [!check]- Answer & Why  
> **(c)** $S = 50 \times (3+1) + 30 = 230$. The protection time is 4 weeks, so each extra tube of weekly demand adds 4 to the target.
>
> **(a)** $30 + 40 - 50 = 20$. **(b)** $20 + 120 = 140$. **(d)** $230 - 140 = 90$, which is 50 of replacement plus 40 of target increase.
>
> **(e)** $20 + 40 - 50 = 10$. **(f)** Two old orders of 40 plus the new 90 gives 170. **(g)** $10 + 170 = 180$. **(h)** $230 - 180 = 50$. The 90 is already counted, so it isn't ordered again.
>
> **Half correction:** $50 + 0.5 \times (230 - 140 - 50) = 70$.
>
> **Low point:** the shelf goes 10 (week 3), 0 (week 4), −10 (week 5), then returns to 30 when the 90 arrives in week 6. A cushion of 40 would have avoided the shortage.

### Boundary Conditions & Failure Modes

**Chasing one noisy week.** Suppose demand is 130 for one week, then returns to 100. If you treat 130 as the new normal, the target jumps from 350 to 440 and then falls back. Your orders go 100, **220**, **10**, 100. Base $d$ on an average over several weeks, and change it when the *level* has really moved. A slower estimate avoids false alarms but reacts later to real changes.

**"A bigger cushion will calm it down."** Raise the panic rule's shelf target from 150 to 250, starting with 100 more cartons on the shelf. **Every order in the first table stays the same.** The shelf runs 100 higher, which postpones some shortages, but the growing wave is untouched. Extra stock does not repair a faulty rule.

**The lead time changes.** If delivery slips from 2 weeks to 4, the protection time becomes 5 weeks. A target built for 3 weeks is now far too low. Also check what your supplier means by "2 weeks": count the full selling weeks that pass before the goods are on the shelf.

**The supplier can't keep up.** If the supplier can make only 130 a week and you order 180, the extra waits in its queue. Keep counting it as on order, or you will order it twice. Running the supplier flat out cannot deliver more than its capacity, and a growing queue stretches your lead time. If suppliers are rationing, padding your orders is shortage gaming.

**"On order" is wrong.** A cancelled order still sitting in your records makes you order too little. An unrecorded one makes you order too much.

**Customers don't wait.** If an unserved customer simply leaves, there is no backorder to subtract. Sales records will also understate demand, because they miss the people who left.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the coffee roaster  
> A roaster uses 30 kg of green beans a week. Lead time is 3 weeks, it orders **every 2 weeks**, and it wants a 40 kg cushion. At today's review the shelf is empty, 110 kg is on order, and 20 kg is owed to customers.
>
> 1. Find the target.
> 2. Find the order under full correction, and with $f = 0.5$.
> 3. A colleague says, "Order the target minus what's on the shelf." What would that order be, and what is wrong with it?
> 4. Usage rises to 36 kg a week. If the target is not updated, what cushion is really left?

> [!check]- Answer & Why
>
> 1. $S = 30 \times (3 + 2) + 40 = 190$ kg.
> 2. Position $= 0 + 110 - 20 = 90$. Full order $= 190 - 90 = 100$ kg. Each order normally replaces 2 weeks of use (60 kg), so half correction gives $60 + 0.5 \times (100 - 60) = 80$ kg.
> 3. The shelf net of what is owed is −20, so the colleague orders $190 - (-20) = 210$ kg. That orders the 110 kg already coming a second time.
> 4. $190 - 36 \times 5 = 10$ kg instead of 40. The updated target is $36 \times 5 + 40 = 220$ kg.

> [!question] Transfer: the support team  
> A support team needs 40 agents working. About 2 leave each month. Hiring and training take 3 months, and openings are approved monthly. Today 34 are working and 12 are already being hired or trained.
>
> The manager requests 6 more, "because we're 6 short." The director blames past overstaffing on the manager overreacting. Diagnose the problem and write a better rule. The aim is to have 40 working after each month's leavers.

> [!check]- Answer & Why  
> **Diagnosis:** this is the panic rule with people as the stock. The request ignores the 12 already on the way, across a 3-month delay. Blaming the manager's temperament stops too early: anyone using "40 minus agents working" would repeat the pattern. Change the request process so it shows everyone already being hired.
>
> **Mapping:** departures play the role of demand ($d = 2$). The required 40 sits where the cushion sits, as the level that should remain.
>
> $$
> S = 2 \times (3 + 1) + 40 = 48
> $$
>
> Position $= 34 + 12 = 46$, so request $48 - 46 = 2$, not 6.
>
> **What the rule cannot do:** the team is still short today, and ordering extra won't make the first 3 months go faster. That gap needs a separate temporary plan. Also check whether everyone in training will actually finish. If some won't, count only the number you expect to arrive.

### Retention Anchors

**Decision triggers**

- Orders swing more than demand does: check whether the rule counts goods on order.
- Demand level or lead time has changed: recompute the target.
- Orders jitter with every noisy week: average the demand estimate or use partial correction.

**Invariants**

- Position = shelf + on order − backorders.
- Target = demand over (lead time + order interval) + safety stock.
- Under steady demand and reliable delivery, the shelf's low point is target − demand over the protection time.

**Error traps**

- Ordering the whole shelf gap while goods are already coming.
- Treating inventory position as stock you can sell today.
- Applying the fraction $f$ to the whole order, including routine replacement, which leaves you permanently below target.
- Using lead time alone and forgetting the order interval.
- Expecting a new order to prevent a shortage that falls before it can arrive.

## Buffers That Protect, Buffers That Bury

## Buffers That Protect, Buffers That Bury

### Advance Organizer

You have seen that variation makes lines longer even when the averages stay the same. You have also built an ordering rule that keeps some **safety stock**, which is extra items held for surprises.

This unit asks **how much extra is enough, and what the extra does besides protect you.**

A **buffer** is anything extra that you hold to absorb a surprise. Extra stock can keep work moving. It can also hide the news that something has gone wrong. By the end, you should be able to tell which effect you are getting.

> [!question] Entry Prediction  
> A cutting machine makes metal brackets. A worker assembles them. Both handle 40 brackets a day. Finished brackets wait in a bin, and the oldest is always used first.
>
> Shop A keeps 40 brackets in the bin. Shop B keeps 400.
>
> In both shops the cutter's blade slips, and every bracket cut from then on is bad. Nobody notices until the assembler picks up a bad one.
>
> Which shop finds out first, and how many bad brackets has each made by then?

> [!check]- Answer & Why  
> **Shop A finds out after 1 day, with 40 bad brackets made. Shop B finds out after 10 days, with 400.**
>
> The first bad bracket joins the back of the line. It cannot be seen until every good bracket ahead of it has been used. The cutter keeps cutting the whole time.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one bin, two kinds of surprise

All numbers here are made up to show the logic. Holding one bracket costs $0.02 a day for space, tied-up money and handling damage. This is called **carrying cost**.

| What happens | 40-bracket bin | 400-bracket bin |
| --- | --- | --- |
| Cutter breaks for 1 day | Assembler keeps working | Assembler keeps working |
| Cutter breaks for 2 days | Assembler stands idle for 1 day | Assembler keeps working |
| Blade slips: time until noticed | 1 day | 10 days |
| Bad brackets made by then | 40 | 400 |
| Good brackets left at that moment | 0 | 0 |
| Carrying cost per day | $0.80 | $8.00 |

The big bin wins against a long breakdown. It loses badly against the slipped blade.

Look at the second-to-last row. When the fault is finally noticed, **both bins contain only bad brackets**. The 400 good ones have all been used up, so the big bin offers no protection at the moment of discovery.

#### Representational: watch the big bin after the blade slips

| Days since slip | Good brackets left | Bad brackets in bin | Does anyone know? |
| --- | --- | --- | --- |
| 0 | 400 | 0 | No |
| 2 | 320 | 80 | No |
| 5 | 200 | 200 | No |
| 10 | 0 | 400 | **Yes** |

The bin stays at 400 throughout, so counting it tells you nothing is wrong.

#### Abstract: the rule

Let $B$ be the number of items in the buffer and $d$ the number used per day.

**Protection.** To keep working through a supply gap lasting $T$ days, you need

$$
B_{\text{need}} = d \times T
$$

**Delay.** Little's Law says $\text{WIP} = \text{throughput} \times \text{flow time}$. WIP (work-in-progress) is the items inside the system, here the bin. Rearranged:

$$
\text{flow time} = \frac{B}{d}
$$

**Exposure.** If the next user is the first who can notice a fault, the oldest item is used first, and the maker keeps running at rate $d$, then

$$
\text{bad items made before discovery} = d \times \frac{B}{d} = B
$$

So stock up to $B_{\text{need}}$ buys protection. Stock beyond it buys no extra protection against gaps of length $T$, while still adding delay, exposure and cost.

#### Worked example: sizing the bracket bin

Now suppose the cutter can make up to 60 brackets a day. The assembler can still handle only 40, and customers want at least that many. Records show that cutter breakdowns last at most 2 days.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find what needs protecting | Assembler, 40 a day | It is the bottleneck, so its lost time is lost output for the whole shop |
| 2. Size for the gap | $40 \times 2 = 80$ brackets | Enough to outlast the longest recorded breakdown |
| 3. Find the delay | $80 / 40 = 2$ days | This is how long bad news can sit hidden in the bin |
| 4. Check the refill | $80 / (60 - 40) = 4$ days | An empty bin refills only with the cutter's spare capacity |
| 5. Compare with 400 | 5 times the delay and carrying cost | No added protection against breakdowns of 2 days or less |

Step 4 matters. A second breakdown within those 4 days would find the bin only partly full. The small stock works **together with** the cutter's spare capacity, which refills it.

> [!question] Faded example: your turn  
> A filling machine (the bottleneck) uses 200 lids a day. A lid press can make 250 a day. Press stoppages last at most 1.5 days. There are 1,200 lids in stock.
>
> 1. How many lids are needed to cover a stoppage?
> 2. How long does a lid currently wait?
> 3. How long would refilling the needed stock take from empty?
> 4. If the press starts misprinting every lid now, how many bad lids are made before the filler meets one?

> [!check]- Answer & Why
>
> 1. $200 \times 1.5 = 300$ lids, because the stock only has to outlast the gap.
> 2. $1{,}200 / 200 = 6$ days, from Little's Law.
> 3. $300 / (250 - 200) = 6$ days. Only the spare 50 a day can rebuild stock.
> 4. 1,200 lids, because that many good lids are ahead of the first bad one. At 300 in stock it would be 300.

### First-Principles Mechanism & Misconceptions

#### Why you need a buffer at all

If supply and demand were perfectly steady and matched, nothing would need absorbing. Real work varies, and something has to take up the difference. There are three forms of buffer.

| Form | What is extra | What you pay | Where it fails |
| --- | --- | --- | --- |
| **Stock** | Items made or bought early | Carrying cost and obsolescence | Items that spoil, change design or are made to order |
| **Capacity** | Ability to work faster than usual demand | People or machines sometimes idle | Surges bigger than the spare; idle hours cannot be saved |
| **Time** | A later promise date than the usual flow time | Customers wait, and some may leave | Customers who need it now |

**Obsolescence** means an item loses its use or sale value before you get to it. If the bracket design changes today, 400 brackets at $20 each puts $8,000 at risk. A stock of 80 puts $1,600 at risk.

If you choose no buffer, variation still lands somewhere: as a stopped machine, a waiting customer or a lost sale.

#### Why a buffer hides problems

A stoppage is a signal. It makes someone ask why the cutter broke. Enough stock removes the stoppage, so the question may never be asked. In the diagram, **+** means two things move in the same direction, and **−** means opposite directions.

```mermaid
flowchart LR
    B["Stock in buffer"] -->|"+"| C["Cover for supply gaps"]
    C -->|"−"| S["Visible stoppages"]
    S -->|"+"| P["Pressure to fix causes"]
    P -->|"−"| R["Causes of disruption"]
    R -->|"+"| S
    B -->|"+"| F["Flow time"]
    F -->|"+"| D["Delay before bad news"]
    D -->|"+"| X["Bad items made"]
    B -->|"+"| K["Carrying and obsolescence cost"]
```

The loop through stoppages, pressure and causes is a balancing loop: trouble triggers repair, which reduces trouble. A large buffer weakens the signal that drives it.

Picture stock as water under a boat. The **water** is stock on hand and the **boat** is work flowing. The rocks are a **late supplier**, **defects** and **machine breakdowns**. Deep water hides them. Lower water exposes them so they can be removed. If the water gets **too low, the boat grounds**.

<!-- tapestry-visual:start id=ch04.it04.v1 -->
![A boat floats over three hidden rocks labeled late supplier, defects and machine breakdowns. A dashed lower water line shows that the boat would hit the tallest rock if stock were drained too far.](Attachments/ch04_it04_v1.jpg)
*Stock is like water: depth hides the rocks, and draining past a rock you have not removed grounds the boat.*
<!-- tapestry-visual:end id=ch04.it04.v1 -->

**Where the picture breaks:** deep water costs a real boat nothing, but deep stock costs money daily and delays news. Real troubles also come and go, unlike fixed rocks. And exposing a problem does not fix it; someone still has to act.

#### Why changing the buffer can whip your supplier

A shop sells a steady 100 units a week. It orders up to a target **inventory position** (stock on hand, plus stock on order, minus backorders). After a scare, the manager raises the target from 400 to 700, then later changes back.

| Week | Customers buy | Target | Shop orders |
| --- | --- | --- | --- |
| 1 | 100 | 400 | 100 |
| 2 | 100 | 400 | 100 |
| 3 | 100 | **700** | **400** |
| 4 | 100 | 700 | 100 |
| 5 | 100 | **400** | **0** |
| 6 | 100 | 400 | 0 |
| 7 | 100 | 400 | 0 |
| 8 | 100 | 400 | 100 |

Customer demand never moved, yet the supplier saw a spike followed by three empty weeks. A supplier who expands to meet week 3 may be left with a glut. This is the bullwhip effect, set off by a change of buffer size.

#### Misconceptions: predict, refute, repair

> [!question] "Adding more buffer always reduces risk." Is raising the bracket bin from 80 to 400 safer?

> [!check]- Answer & Why  
> **Refute:** It is safer only against supply gaps longer than 2 days, which the records have not shown. It is riskier for a slipped blade (400 bad instead of 80) and for a design change.
>
> **Repair:** Name the risk first. A buffer reduces some risks and increases others.

> [!question] "Inventory on the shelf is free insurance." The 400 brackets are already paid for. What does keeping them cost?

> [!check]- Answer & Why  
> **Refute:** At $0.02 each per day over 250 working days, 400 brackets cost $2,000 a year to hold, against $400 for 80. They also add delay and obsolescence risk, which that figure leaves out.
>
> **Repair:** Treat stock as insurance with a running premium. Buy only the cover you have a reason to need.

> [!question] "Keep every machine busy and the shop produces more." What happens if the cutter runs at 60 a day for 10 days, starting with 80 brackets in the bin?

> [!check]- Answer & Why  
> **Refute:** Finished output stays at 40 a day. The bin grows by 20 a day to 280, and flow time rises from 2 days to 7.
>
> **Repair:** Pace the cutter to the assembler. Use its spare capacity to refill the buffer after a disruption.

> [!question] "400 bad brackets? The root cause is that the operator missed the slipped blade." Is the investigation finished?

> [!check]- Answer & Why  
> **Refute:** Replacing or blaming the operator leaves the shop just as slow to notice the next slip.
>
> **Repair:** Ask why one slip could produce 400 bad parts. There was no check at the cutter, and 10 days of stock separated the maker from the user. Both can be changed.

#### Boundaries of the rule

- **Checking at the source changes the result.** If brackets are checked as they leave the cutter, a fault can be caught early even with a large bin. Early detection also tends to be cheaper, since no assembly work has been added to the bad part and no customer has received it.
- **Stock cannot cure a permanent shortfall.** If demand stays above capacity, any stock eventually runs out.
- **Some large stocks are deliberate.** Building ahead for a short holiday peak that capacity cannot meet can be sensible, if the goods will still sell.
- **Lower stock in steps.** A big buffer may have hidden how long breakdowns really last. Reduce it, record what stops work, fix that cause, then reduce again.

### Contrasting Cases

| Case | What goes on | Suitable buffer | Why |
| --- | --- | --- | --- |
| Hardware shop selling common nails | Deliveries are sometimes a week late | Stock | Nails are cheap to hold and slow to go out of date |
| Bakery with an uneven morning rush | Demand jumps for an hour | Spare oven and staff capacity, plus a little stock | Extra loaves soon go stale |
| Maker of custom tables | Orders arrive unevenly | Time, through a later promise date | A table cannot be finished before its design is known |
| **Non-example:** office receiving 50 files a day, able to process 45 | A steady shortfall | No buffer solves it | A bigger in-tray only stores the backlog |

In the last case, the backlog grows by 5 files a day. After 40 working days it reaches 200, and at 45 files a day a newly arrived file waits about 4.4 days. The office needs more capacity or less incoming work.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a larger buffer can increase the number of defective items.

> [!check]- Answer & Why  
> With oldest-first use, a bad item waits behind all the stock ahead of it. More stock means a longer wait before the user sees it, and the maker keeps producing bad items during that wait. The buffer does not cause the fault; it delays the feedback that would stop it.

> [!question] 2. Discrimination  
> Which proposal gives useful protection?
>
> - **A.** Six months of cases for a phone model that will be replaced next month.
> - **B.** Two days of parts before a bottleneck oven, whose supply sometimes stops for up to 1.5 days.
> - **C.** Two weeks of parts before a station that works twice as fast as the bottleneck and can easily catch up after a stoppage.

> [!check]- Answer & Why  
> **B.** It covers a real gap at the place where lost time cuts total output. A carries a high obsolescence risk. C mostly duplicates protection that the station's spare capacity already provides.

> [!question] 3. Novel transfer  
> Software developers finish 12 changes a day. Testers check 12 a day, oldest first, and 60 changes are waiting. Today a wrong setting starts making every new change faulty.
>
> Find the time until testers see the first faulty change and the number of faulty changes written by then. The longest the developers ever go without finishing anything is 1 day. What would you change?

> [!check]- Answer & Why  
> Testers see the first fault after $60 / 12 = 5$ days, when 60 faulty changes exist. To keep testers working through a 1-day gap, about $12 \times 1 = 12$ waiting changes are enough.
>
> Lower the queue in steps toward 12, and add a check that runs as soon as each change is written. The first shortens the delay; the second stops relying on the queue to deliver the news. Also ask how the wrong setting could get in unnoticed, instead of stopping at "a developer made a mistake".

> [!question] 4. Spiral link: counting item-time two ways  
> A bin averaged 300 parts over 20 working days, and 1,000 parts left it in that time. What was the average wait? Show both counts.

> [!check]- Answer & Why  
> Counting by days gives $300 \times 20 = 6{,}000$ part-days. Sharing that total among 1,000 parts gives $6{,}000 / 1{,}000 = 6$ days each.
>
> Little's Law agrees: throughput is $1{,}000 / 20 = 50$ a day, and $300 = 50 \times 6$. These are long-run averages, so a short window with unusual starting or ending stock would make the match only approximate.

> [!question] 5. Spiral link: the slow shower  
> After running out, a manager raises the stock target. Deliveries take 3 weeks. A week later the shelves still look thin, so she raises it again. What is likely to happen, and why?

> [!check]- Answer & Why  
> A glut is likely. The first correction has not arrived yet, and she is reacting to its delay as if it had failed, like turning a slow shower hotter again. She should judge the need using inventory position, which includes stock already on order, and change the target only for a reason that order does not address.

### Retention Anchors

**Lean primitives**

- Buffers come in three forms: **stock, capacity and time**.
- Stock needed to cover a gap: $d \times T$.
- Waiting time in a stock: $B / d$.
- Extra stock brings carrying cost and obsolescence risk.

**Causal edges**

- More stock → more cover for supply gaps → fewer visible stoppages → less pressure to fix causes.
- More stock → longer flow time → later bad news → more bad items.
- Sudden buffer change → swing in orders → possible glut upstream.

**Refuted misconceptions**

- "More buffer is always safer." It depends on which risk you face.
- "Shelf stock is free insurance." You pay to hold it, and you pay in delay.
- "Busier machines mean more output." Extra work ahead of a bottleneck becomes stock.
- "Human error is the root cause." Ask what let the error spread before anyone knew.

## Shorten the Loop

## Shorten the Loop

### Advance Organizer

**Where you are:** Chapter 4, Inventory Whiplash. You have seen how a small change in shopper demand can become a huge swing in orders further up a supply chain (the **bullwhip effect**).

**Refresher:** A buffer can absorb a swing, but it costs money to carry and can hide the problem that caused the swing.

**Problem to solve:** Several fixes are on the table. Which one goes first, and how can you test that choice before spending money?

This unit adds three fixes:

| Fix | Plain meaning |
| --- | --- |
| **Shared end-demand information** | Every stage sees what shoppers bought, as well as the orders from its own customer. |
| **Lead-time reduction** | Fewer weeks pass between placing an order and receiving it. |
| **Smaller, more frequent orders** | For example, 100 cases every week instead of 400 every four weeks. |

> [!question] Entry Prediction  
> A chain runs Store → Distributor → Bottler (the factory). Weekly shopper demand rises from 100 to 110 cases and stays there. You can afford **one** fix:
>
> - **A:** All three stages see shopper sales. Lead time stays at 3 weeks.
> - **B:** Lead time falls from 3 weeks to 1. Each stage still sees only its own customer's orders.
>
> Which gives the Bottler the smaller order spike? Write your choice and the cause before reading on.

> [!check]- Answer & Why  
> **A.** The Bottler sits two order hand-offs away from the shoppers. Under B, the distortion is smaller at each stage but is still passed on and enlarged again. Under A, the Bottler plans from the real 10-case change. You will test both on the ledger below.
>
> This answer is for the **Bottler**. The Store already sees shopper sales, so A does nothing for the Store's own order.

### Concrete-to-Abstract Model

#### The case and its ordering rule

Each week, each stage does this:

1. It reads the incoming order and assumes that amount is the new weekly demand.
2. It sets an **order-up-to target**: weekly demand × $K$.
3. It orders enough to raise its **inventory position** (stock on hand + stock on order − backorders) to the target.
4. It never orders less than zero.

Here $K$ is the number of weeks the target must cover:

$$
K = \text{lead time} + \text{weeks between orders}
$$

With a 3-week lead time and weekly ordering, $K=4$. Before demand changes, every stage orders 100 and has an inventory position of $100 \times 4 = 400$.

To keep the arithmetic visible, assume suppliers always ship in full, orders travel up the chain within the same week, and safety stock is zero. A fixed safety stock would not change these orders. The "last order is the new demand" rule is deliberately jumpy.

#### Baseline ledger: week 1

| Stage | Incoming order | Position after filling it | New target | Order placed |
| --- | --- | --- | --- | --- |
| Store | 110 | 400 − 110 = 290 | 110 × 4 = 440 | **150** |
| Distributor | 150 | 400 − 150 = 250 | 150 × 4 = 600 | **350** |
| Bottler | 350 | 400 − 350 = 50 | 350 × 4 = 1,400 | **1,350** |

Shoppers added 10 cases a week. The Bottler's order jumped by 1,250.

The collapse follows. The Distributor now sees the Store order only 110, finds itself overstocked, and orders **0** in week 2. The Bottler orders nothing in weeks 2 through 11 while it works off its excess.

No buyer "panicked". Each followed the rule exactly. If your explanation stops at "someone over-ordered", ask what signal and rule made that order look correct.

#### Where the fixes act

```mermaid
flowchart LR
    C[Shoppers] -->|"sales: 110"| S[Store]
    S -->|"order: 150"| D[Distributor]
    D -->|"order: 350"| B[Bottler]
    B -.->|"delivery after lead time"| D
    D -.->|"delivery after lead time"| S
    C ==>|"shared sales"| D
    C ==>|"shared sales"| B
```

Solid arrows are orders, dotted arrows are deliveries, and thick arrows are the proposed information sharing.

- **Shared information** changes what signal each stage's correction loop reads.
- **Shorter lead time** reduces the delay and the number of weeks the target must cover.
- **Weekly instead of monthly ordering** reduces the wait between orders and breaks up large lumps.

In the Slow Shower, delay invited overshoot because water already in the pipe was easy to ignore. These buyers **do count** stock on order. Delay still hurts because a longer pipeline must be enlarged when planned demand rises.

#### The invariant

For an order that is not cut off at zero, under this rule with a fixed $K$:

$$
\text{order} = \text{incoming order} + K \times \text{change in planned weekly demand}
$$

To rank a fix, ask which term or delay it changes. Then run the same ledger again with the same demand.

### Worked → Faded Practice + Misconception Repair

#### Worked example: share shopper demand

**Step 1: locate the distortion.** The Distributor treats the Store's one-time 150-case order as lasting demand.

**Step 2: change only the planning signal.** Every stage now plans for shopper demand of 110. Each must still fill the order it actually receives. Lead time remains 3 weeks.

**Step 3: rerun week 1.**

| Stage | Incoming order | Position after filling it | Target | Order placed |
| --- | --- | --- | --- | --- |
| Store | 110 | 290 | 440 | **150** |
| Distributor | 150 | 250 | 440 | **190** |
| Bottler | 190 | 210 | 440 | **230** |

**Step 4: explain the change.** Upstream stages no longer mistake pipeline refilling for extra shopper demand. In week 2, all three order 110.

The Bottler's peak falls from 1,350 to 230. It does not fall to 110, because each stage still has to enlarge a 3-week pipeline.

#### Faded practice: shorten the lead time

> [!question] Run the second fix  
> Remove information sharing. Cut lead time to **1 week** and keep weekly ordering. Start from a steady demand of 100.
>
> 1. Find $K$ and the starting inventory position.
> 2. Find all three week-1 orders.
> 3. Find the Distributor's week-2 order.
> 4. Rank these by the Bottler's week-1 peak: baseline, shared information, shorter lead time.

> [!check]- Answer & Why  
> $K=1+1=2$, so each stage starts at $100 \times 2=200$.
>
| Stage | Incoming order | Position after filling it | Target | Order placed |
| --- | --- | --- | --- | --- |
| Store | 110 | 90 | 220 | **130** |
| Distributor | 130 | 70 | 260 | **190** |
| Bottler | 190 | 10 | 380 | **370** |
>
> In week 2, the Distributor receives 110. Its position after filling that order is $260-110=150$, its target is 220, and it orders **70**.
>
| Rank at the Bottler | Fix | Peak order | What changed |
| --- | --- | --- | --- |
| 1 | Shared information | 230 | Planning signal |
| 2 | Shorter lead time | 370 | Delay and pipeline size |
| 3 | Baseline | 1,350 | Nothing |
>
> Shorter lead time helps every stage, including the Store. Shared information helps the Bottler more in this case. Using both gives orders of 130, 150 and 170.

A real lead-time cut must remove actual delay. For example, if orders wait in an approval queue, Little's Law says that reducing that backlog at the same throughput reduces their flow time.

#### Misconception 1: "A better forecast alone removes the bullwhip"

Give only the Bottler a perfect figure for shopper demand. It still receives the Distributor's order of 350:

$$
\text{Bottler order} = 440 - (400 - 350) = 390
$$

Give everyone the perfect figure and the peak is 230. Both are improvements, but neither equals the true demand of 110. Lead time and the ordering rule remain.

#### Misconception 2: "Bigger, less frequent orders calm the chain"

Now hold shopper demand perfectly steady at 100 cases per week. These are the orders the Distributor receives from one Store:

| Store orders | Week 1 | Week 2 | Week 3 | Week 4 | Range |
| --- | --- | --- | --- | --- | --- |
| Every 4 weeks | 400 | 0 | 0 | 0 | 400 |
| Every 2 weeks | 200 | 0 | 200 | 0 | 200 |
| Every week | 100 | 100 | 100 | 100 | 0 |

All three schedules average 100 per week. **Order batching** alone creates the swing, even with no forecast error. A longer wait between orders also raises $K$, which increases the reaction to a demand change.

Smaller orders can mean more truck trips and more fixed delivery charges. Combining several products on one truck is one way to order often without sending many nearly empty trucks.

### Exit Check (Production & Transfer)

> [!question] Diagnose the glove chain  
> Clinics order gloves from a district store, which orders from a central supplier. Patient demand is steady, but all clinics order monthly in the same week. The central supplier sees large bursts and quiet gaps.
>
> Total lead time is 6 weeks. This includes a 4-week approval queue: 80 forms are waiting, and 20 are approved each week.
>
> The proposals are:
>
> 1. Buy forecasting software for the central supplier.
> 2. Double central stock.
> 3. Have clinics order weekly.
> 4. Share clinic usage data up the chain.
> 5. Reduce the approval backlog.
>
> **A.** What would you do first, second and third? Name the signal, delay or loop each changes.
>
> **B.** If the backlog falls to 20 forms and approvals stay at 20 per week, what is the new total lead time?
>
> **C.** Separately, a chain using the jumpy rule has $K=4$, weekly ordering and private information. Clinic demand rises permanently from 100 to 120. Find the clinic and district week-1 orders. What would the district order with shared demand?
>
> **D.** How would you test your ranking?

> [!check]- Answer & Why  
> **A. A defensible ranking:**
>
> 1. **Weekly ordering (3).** It acts directly on the observed cause: orders bunched by the monthly schedule.
> 2. **Shared usage (4).** It lets upstream stages see that patient demand is steady and avoid treating bursts as demand changes. It does not by itself stop the lumpy orders from arriving.
> 3. **Reduce the backlog (5).** It shortens the delay and pipeline, which will limit amplification when demand changes. It does not remove the monthly schedule.
>
> Forecasting software alone may help interpret the bursts, but a forecast built only from distorted orders is still reading the wrong signal. More stock can absorb bursts without changing their cause. It also costs money, risks expiry, and may create another spike while being built up.
>
> **B.** The approval time was $80/20=4$ weeks. It becomes $20/20=1$ week, so total lead time falls from 6 to **3 weeks**. Clearing the backlog needs temporary spare approval capacity; afterward, approvals must keep up with arrivals.
>
> **C.** The clinic orders $120+4(20)=$ **200**. The district sees a jump of 100 and orders $200+4(100)=$ **600**. With shared demand, it orders $200+4(20)=$ **280**.
>
> **D.** Use the same patient demand and starting stocks for each option. Change one fix at a time, run several weeks, and compare peak order, order range, shortages, stock carried and delivery cost. Then test combinations. A smaller first spike is not enough if the option creates shortages later.

### Retention Anchors

**Core primitives**

- **Signal:** what demand does each stage think it sees?
- **Delay:** how long are the lead time and the wait between orders?
- **Lump:** does the ordering schedule turn steady use into bursts?

**Causal edges**

- Private order signals → pipeline refills mistaken for demand → amplification up the chain.
- Longer lead time → more weeks to cover → larger reaction to a change in planned demand.
- Larger, synchronized orders → bursts and gaps, even when shopper demand is steady.

**Boundary conditions**

- The ranking belongs to a particular chain, stage and outcome. Re-run it when those change.
- Forecasts that average several weeks react less sharply than this ledger's rule. Delay and batching can still produce amplification.
- If customers order monthly in **different** weeks, their lumps can partly or fully offset one another.
- A forecast received well in advance can help spread a stock increase over time, provided the ordering rule uses that notice.

**One question to carry forward:** Which signal, delay or loop does this fix change, and what does the ledger show?

## Chapter 4 Synthesis: Inventory Whiplash

### Cross-Unit Mental Model Map

Solid arrows show causes. Dotted arrows show where a fix or check acts.

```mermaid
flowchart TD
    A["Shopper demand changes"] --> B["Each stage sees only the orders it receives"]
    B --> C["Ordering rule reacts"]
    D["Long lead time"] --> E["More weeks of demand to cover"]
    E --> C
    D --> F["Ignored pipeline stock causes repeat orders"]
    C --> G["Order swings grow upstream: bullwhip"]
    F --> G
    H["Batched and synchronized orders"] --> G
    G --> I["Shortages"]
    G --> J["Excess stock"]
    I --> K["Rationing by order size invites padding"]
    K --> G
    J --> L["Sharp order cuts"]
    L --> G
    J --> M["Longer flow time and later bad news"]

    N["Share sales data"] -. improves signal .-> B
    O["Count goods on order"] -. prevents .-> F
    P["Shorten lead time"] -. reduces .-> D
    Q["Smaller or staggered orders"] -. smooths .-> H
    R["Allocate by past sales"] -. weakens .-> K
    S["Weekly ledger for each stage"] -. measures .-> G
```

### Side-by-Side Discrimination Table

| Confusable pair | When to use each | Failure if you mix them up |
| --- | --- | --- |
| **Shopper demand** vs **incoming orders** | Demand shows what is being bought. Orders show what your customer stage is asking for. | A pipeline refill looks like a sales boom. |
| **Shelf stock** vs **inventory position** | Shelf tells you what you can sell now. Position tells you how much to order. | You reorder goods already coming, or promise goods you don't have. |
| **Supplier owes you** vs **you owe customers** | Add the first to stock on order. Subtract the second from position. | The order is too big or too small. |
| **Lead time** vs **order interval** | Lead time is order to arrival. Interval is one order to the next. The target covers both. | A target based on lead time alone is too low. |
| **Average the demand estimate** vs **partial correction** | Averaging calms noisy demand readings. Partial correction closes a stock gap gradually. | Cutting routine replacement by $f$ keeps you below target. |
| **Stock** vs **capacity** vs **time buffer** | Stock holds goods ready. Capacity is spare ability to make or serve. Time is slack before something is due. | You pile up goods when spare capacity or time would protect better. |

| Cause of whiplash | Clue to look for | Targeted fix |
| --- | --- | --- |
| Ignored pipeline | Repeated orders for one gap, then a sharp cut | Order from inventory position |
| Order batching | Large orders separated by quiet weeks | Order smaller amounts more often, or stagger |
| Shortage gaming | Orders swell when supply is tight | Allocate by past sales |
| Private order signals | Upstream reads order changes as demand changes | Share sales data |

A clue suggests a cause. Check the ordering rule, schedule and supply conditions before deciding.

### Interleaved Practice Set

> [!question] 1. The empty shelf  
> A shop sells 10 cases a week. Lead time is 3 weeks, it orders weekly, and safety stock is 8 cases. Its shelf is empty. It owes customers 4 cases, 12 cases are on the way, and the wholesaler owes it 10 more.
>
> a) How much should it order?  
> b) Will this order fix next week's shortage?  
> c) What might the wholesaler wrongly conclude?

> [!check]- Answer & Why  
> **a)** Target $= 10 \times (3+1) + 8 = 48$.  
> Stock on order $= 12 + 10 = 22$.  
> Position $= 0 + 22 - 4 = 18$.  
> Order $= 48 - 18 = 30$ cases.
>
> **b)** No. A new order takes 3 weeks to arrive. Next week depends on goods already in the pipeline.
>
> **c)** It may think demand has tripled from 10 to 30. The order is catching up a gap, so sharing sales and stock data would help.

> [!question] 2. Who caused the collapse?
>
| Week | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Shoppers buy | 10 | 10 | 14 | 14 | 14 | 14 |
| Shop orders | 10 | 10 | 22 | 22 | 10 | 6 |
| Wholesaler orders | 10 | 10 | 40 | 34 | 0 | 0 |
>
> The factory manager says, "Demand boomed and then vanished." Test that claim. What would you check next?

> [!check]- Answer & Why  
> The claim is wrong. Shoppers still buy 14 in weeks 5 and 6.
>
> The ranges (highest minus lowest) are **4** for shoppers, **16** for shop orders and **40** for wholesaler orders. Swings grow upstream.
>
> Next, check whether each stage counts stock on order, how often it orders, and whether supply was rationed. The ledger shows amplification, but it does not prove one cause.

> [!question] 3. Four shops, one wholesaler  
> Four shops each sell 5 crates a week. Each orders 20 crates every 4 weeks, all in the same week. Lead time is 2 weeks.
>
> a) What orders does the wholesaler see over 4 weeks?  
> b) What changes if one shop orders each week, still every 4 weeks?  
> c) If every shop instead orders weekly, what happens to its target, ignoring safety stock? What could happen during the switch?

> [!check]- Answer & Why  
> **a)** $80, 0, 0, 0$. Shopper demand is a steady 20 per week in total.
>
> **b)** $20, 20, 20, 20$. Staggering removes the combined lump, although each shop still orders in batches.
>
> **c)** Each target falls from $5 \times (2+4) = 30$ to $5 \times (2+1) = 15$. While shops run down the extra stock, their orders will dip. Warn the wholesaler, or lower targets gradually, so it does not read the dip as lost demand.

> [!question] 4. The comfortable pile  
> A capping machine feeds a packer that uses 200 bottles an hour. There are 600 bottles between them, used oldest first. Capper stoppages usually last up to 1 hour. Bad caps are noticed only at the packer. A manager wants to double the pile "for safety." What do you advise?

> [!check]- Answer & Why  
> Do not double it on this evidence.
>
> - Covering a 1-hour stoppage takes $200 \times 1 = 200$ bottles, so 600 already covers 3 hours.
> - A bottle now waits $600 / 200 = 3$ hours. With 1,200 it would wait 6 hours.
> - A capping fault could affect about twice as many bottles before anyone noticed.
>
> Check caps right after capping, and consider lowering the pile gradually toward 200 plus a margin for variation. Watch stoppages as you go.

### Novel Transfer Challenge

> [!question] The hiring whiplash  
> A call centre has 40 trained agents and now needs 50. Hiring plus training takes 8 weeks. Every 2 weeks, starting today, a manager requests new hires equal to **50 minus the number of trained agents**. Assume all requests are filled, nobody leaves, and new agents arriving in a given week are counted before that week's request.
>
> a) How many people get hired?  
> b) Write a better rule.  
> c) How can the centre cope during the first 8 weeks?  
> d) Later, several team leads compete for limited recruits, and HR shares them in proportion to request size. What would you expect, and what would you change?

> [!check]- Answer & Why  
> **a)** Requests in weeks 0, 2, 4 and 6 are 10 each, because no trainees have finished. That is **40 hires**. At week 8 the first group arrives and requests stop, but 30 more people are still in training. The centre ends with **80 agents** instead of 50.
>
> **b)** Request $= 50 - (\text{trained agents} + \text{people in training or awaiting it})$, with a minimum of zero. The first request is 10, and later requests are 0 if nothing changes. With staff leaving, the rule would also need to allow for departures over the protection time.
>
> **c)** A new hire cannot help soon enough. Use a **capacity buffer** (overtime or cross-trained staff) or a **time buffer** (offering callbacks). A live conversation cannot be made in advance and stored as stock.
>
> **d)** Team leads are likely to pad requests. Allocate using past call workload or another shared measure of need, and make the workload and trainee pipeline visible to everyone.
>
> **Why it transfers:** trainees are stock on order, training is lead time, and padded requests are a distorted demand signal.


# Flow Without Waste

## Follow One Order

## Follow One Order

### Advance Organizer

**Goal.** Follow one order from request to delivery, separate the time it is worked on from the time it sits, and find where most of the delay is.

**Use this when** something takes days to arrive, although the work on it seems to take only hours.

**What you already have:**

- **Work on a Path (ch00.it02):** an order travels through process steps, with a handoff each time it passes from one to the next.
- **Three Gauges of Flow (ch01.it04):** *throughput* is how many orders finish per unit of time, *work-in-progress* (WIP) is how many are inside the system, and *flow time* is how long one order spends there.
- **Counting Item-Minutes Two Ways (ch01.it05):** you can total the time items spend in a system item by item, or by counting how many are present over time.
- **Speeding Up the Wrong Station (ch02.it01):** making a step faster when it is not the bottleneck does not increase what the whole system can finish.

> [!question] Entry Prediction  
> A shop takes **40 working hours** (five 8-hour days) to deliver a custom engraved sign. Engraving one sign takes 30 minutes, and the engraving machine runs only about 2 hours a day. The owner wants to buy a machine that engraves twice as fast.
>
> 1. Will delivery time fall to about 20 hours, about 30 hours, or stay near 40?
> 2. Of the 40 hours, for how many do you think someone or something is working on the sign?

> [!check]- Answer & Why
>
> 1. **It stays near 40.** The new machine turns a 0.5-hour step into a 0.25-hour step, so it directly saves at most 0.25 hours. The engraver is idle most of the day, so it has no capacity shortage to relieve.
> 2. **About 2 hours**, as the log below shows. The other 38 are waiting. A natural first guess is that a long delivery means slow work, but here the work is a small part of the delivery.

### Conceptual Why + Worked Example

#### Why follow the order instead of the workers?

If you watch the **workers**, you see people designing, checking and packing, mostly on other orders. If you watch **one order**, you see what the customer experiences: short bursts of work separated by long stretches in trays and inboxes.

Every hour of the order's journey is spent in some state. If you account for all of those hours, any time you save has to come out of one of them. This shows the most a proposed fix could directly remove.

#### Step 1: Fix the start, the finish and the clock

We follow order 118. It starts when the order is received (hour 0) and ends when the sign is ready for pickup. The clock counts **working hours only**.

*Why:* without fixed end points and one clock, two people can measure the same order and get different answers.

#### Step 2: Follow the order

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![An order folder waits in a review tray while a designer and a finisher work on other orders and the engraving machine is idle.](Attachments/ch05_it01_v1.jpg)
*Watch the order, not the people: nobody is touching order 118.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

Keep your eye on **Order 118: sitting** in the **Review tray**. The designer and finisher can be busy with other orders, and the engraver can be idle, while this order goes nowhere. So write down when work on *this order* starts and stops at each step, and why it sat in between.

#### Step 3: Sort every stretch of time

Now one new term. **Value-adding time** is time when the order is actually being changed toward the finished thing that was asked for. The test is: *"Is the order itself becoming more finished right now?"*

That gives three bins:

- **Value-adding:** drawing the design, engraving, finishing.
- **Other hands-on:** someone handles or checks the order but does not move it closer to finished. A check can be necessary and still belong here.
- **Waiting:** nobody and nothing is working on it.

| From → to (hour) | Hours | What is happening to order 118 | Bin |
| --- | --- | --- | --- |
| 0 → 7 | 7 | In the designer's inbox behind earlier orders (the designer also covers the front counter) | Waiting |
| 7 → 8 | 1 | Design is drawn | Value-adding |
| 8 → 16 | 8 | Owner reviews drawings only every other morning | Waiting |
| 16 → 16.25 | 0.25 | Owner checks and approves the drawing | Other hands-on |
| 16.25 → 30 | 13.75 | Shop rule: approved drawings are engraved in the last two hours of the *next* day | Waiting |
| 30 → 30.5 | 0.5 | Sign is engraved | Value-adding |
| 30.5 → 39.75 | 9.25 | In the finisher's tray behind other orders | Waiting |
| 39.75 → 40 | 0.25 | Finished and packed | Value-adding |

#### Step 4: Add up and check

- Value-adding: $1 + 0.5 + 0.25 = 1.75$ hours
- Other hands-on: $0.25$ hours
- Waiting: $7 + 8 + 13.75 + 9.25 = 38$ hours

$$
1.75 + 0.25 + 38 = 40 \text{ hours}
$$

*Why check:* if the bins do not add to the flow time, you have missed a stretch or counted one twice.

#### Step 5: Compute flow efficiency

**Flow efficiency** is the share of the flow time that is value-adding. Use the same time unit on top and bottom.

$$
\text{flow efficiency} = \frac{\text{value-adding time}}{\text{flow time}} \times 100\%
$$

For order 118:

$$
\frac{1.75}{40} \times 100\% \approx 4.4\%
$$

For roughly 96% of its journey, the sign was not getting any more finished.

#### Step 6: Draw the value-stream map

A **value-stream map** is a diagram of an order's whole path, from request to delivery, showing every step, the time spent in it, and the waiting between steps. ("Value stream" means that whole path.) Fuller versions also show how information travels; the core version is enough here.

```mermaid
flowchart LR
    A([Order received, hour 0]) --> W1[/"WAIT 7 h: designer inbox"/]
    W1 --> D["Design 1 h: value-adding"]
    D --> W2[/"WAIT 8 h: review every other morning"/]
    W2 --> C["Approval 0.25 h: other hands-on"]
    C --> W3[/"WAIT 13.75 h: next-day engraving rule"/]
    W3 --> E["Engrave 0.5 h: value-adding"]
    E --> W4[/"WAIT 9.25 h: finisher tray"/]
    W4 --> F["Finish and pack 0.25 h: value-adding"]
    F --> Z([Ready, hour 40])
    classDef wait stroke-dasharray: 6 4
    class W1,W2,W3,W4 wait
```

The map shows the sequence. Drawing the same hours to scale shows their size.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 170" width="100%" role="img" font-family="sans-serif" font-size="12">  
<title>Order 118: 40 working hours drawn to scale (svg_diagram)</title>  
<text x="20" y="16" fill="currentColor" font-size="13">Order 118 drawn to scale (svg_diagram)</text>  
<g fill="`#9ca3af`" fill-opacity="0.35" stroke="`#6b7280`">  
<rect x="20" y="70" width="112" height="40" />  
<rect x="148" y="70" width="128" height="40" />  
<rect x="280" y="70" width="220" height="40" />  
<rect x="508" y="70" width="148" height="40" />  
</g>  
<g fill="`#2563eb`">  
<rect x="132" y="70" width="16" height="40" />  
<rect x="500" y="70" width="8" height="40" />  
<rect x="656" y="70" width="4" height="40" />  
</g>  
<rect x="276" y="70" width="4" height="40" fill="`#d97706`" />  
<g stroke="currentColor" stroke-width="1">  
<line x1="140" y1="50" x2="140" y2="70" />  
<line x1="278" y1="50" x2="278" y2="70" />  
<line x1="504" y1="50" x2="504" y2="70" />  
<line x1="658" y1="36" x2="658" y2="70" />  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="76" y="94">wait 7 h</text>  
<text x="212" y="94">wait 8 h</text>  
<text x="390" y="94">wait 13.75 h</text>  
<text x="582" y="94">wait 9.25 h</text>  
<text x="140" y="46">Design 1 h</text>  
<text x="278" y="46">Check 0.25 h</text>  
<text x="504" y="46">Engrave 0.5 h</text>  
<text x="20" y="128">0</text>  
<text x="148" y="128">8</text>  
<text x="276" y="128">16</text>  
<text x="404" y="128">24</text>  
<text x="532" y="128">32</text>  
<text x="660" y="128">40</text>  
</g>  
<text x="674" y="32" fill="currentColor" text-anchor="end">Finish 0.25 h</text>  
<text x="20" y="156" fill="currentColor">Blue: value-adding. Orange: check. Grey: waiting. Scale: working hours.</text>  
</svg>

#### Step 7: Find the largest wait and ask why

The largest wait is before engraving: **13.75 of the 38 waiting hours**, or about 36%. The engraver has plenty of spare capacity, so the cause is not a slow machine. It is the next-day engraving rule, a **policy constraint**.

#### Step 8: Compare fixes on the same map

| Proposed fix | Estimated hours saved | New flow time | Flow efficiency |
| --- | --- | --- | --- |
| Engraver twice as fast | At most 0.25 | About 39.75 h | About 4.4% |
| Engrave soon after approval (wait falls from 13.75 h to about 0.75 h) | 13 | About 27 h | $1.75 / 27 \approx 6.5\%$ |

The rule change assumes the other waits stay the same. Treat that as a prediction, then follow more orders to test it.

#### Connect it to the three gauges

Suppose the shop steadily finishes 4 orders a day, which is 0.5 per working hour. By Little's Law:

$$
\text{WIP} = 0.5 \times 40 = 20 \text{ orders}
$$

The same law applied to hands-on time alone (2 hours per order) gives $0.5 \times 2 = 1$. On average, **one order is being handled and 19 are sitting**. If flow time falls to 27 hours at the same throughput, WIP falls to 13.5 orders.

### Faded Example

A bicycle repair shop uses a working-hour clock. A customer drops off a bike at hour 0 and it is ready at hour 24.

| Work | Start → end | Note |
| --- | --- | --- |
| Inspect and list faults | 3 → 3.25 | Nothing on the bike is changed |
| Phone customer for approval | 8 → 8.25 | Calls are made once a day |
| Repair | 20 → 21.5 | Parts are ordered once a day, at hours 8, 16 and so on, and arrive 4 hours later |
| Test ride | 23.75 → 24 | A check |

The first part is done for you. Inspection and the phone call are *other hands-on*. The first two waits are $3$ hours and $8 - 3.25 = 4.75$ hours.

> [!question] Complete the analysis
>
> 1. Sort the repair and the test ride into bins.
> 2. Find the last two waits.
> 3. Compute flow efficiency.
> 4. Name the largest wait and its cause.
> 5. Compare two fixes: (a) training that cuts repair time to 1 hour, with the mechanic already idle much of the day; (b) ordering parts as soon as the customer approves, with the repair starting when they arrive.

> [!check]- Answer & Why
>
> 1. Repair is **value-adding** because the bike becomes more finished. The test ride is **other hands-on** because it checks the bike without changing it.
> 2. Before repair: $20 - 8.25 = 11.75$ hours. Before the test ride: $23.75 - 21.5 = 2.25$ hours. Check: value-adding $1.5$, plus other hands-on $0.75$, plus waiting $21.75$, equals $24$.
> 3. $1.5 / 24 = 6.25\%$. Only the repair goes on top, not all the hands-on time.
> 4. The 11.75 hours before repair. Approval at 8.25 just misses the hour-8 parts order, so the order waits until hour 16, then 4 more hours for delivery.
> 5. Fix (a) directly saves at most **0.5 hours**. With fix (b), parts arrive at $8.25 + 4 = 12.25$ instead of 20, saving **7.75 hours**. If other waits stay the same, flow time becomes 16.25 hours and flow efficiency about $1.5 / 16.25 \approx 9.2\%$. Fix (b) wins because it shortens the long wait.

### Boundary Conditions & Failure Modes

#### When faster work *does* cut delay

"Speed up the work" is not always wrong. If work reaches a step faster than the step can finish it, a queue builds in front. Making that bottleneck faster raises its capacity and can remove far more waiting than the minutes saved on one order. Before judging a speed-up, ask: **is there a queue here because this step lacks capacity?**

#### When the measurement misleads

| Trap | What goes wrong | What to do |
| --- | --- | --- |
| Following only one order | Arrivals and work times vary, so that order may be unusual | Follow several and report the median and spread |
| Mixing clocks | Monday 9:00 to Friday 17:00 is 40 working hours but 104 calendar hours, giving 4.4% or about 1.7% for order 118 | Pick the clock that matches the promise to the customer, and state it |
| Equating value-adding with hands-on | Paint drying or software installing can change the order with nobody touching it | Apply the "becoming more finished?" test |
| Treating the percentage as a score | If design dragged on for 3 hours and delivery stayed at 40, the figure would rise to about 9.4% with no benefit | Judge fixes by flow time and quality too |
| Assuming every saved hour survives | The order may reach a later scheduled step early and simply wait there | Trace the change through to delivery |
| Adding overlapping work | If two pieces of work happen at once, simple addition counts the same hours twice | Use this method as taught only for steps in sequence |

#### When the fix adds delay

- **Keeping everyone busy.** If the designer produces drawings faster than the rest of the path takes them, finished orders per day do not rise. WIP and waiting do.
- **Adding stock between steps.** A pile of approved drawings before an engraver with spare capacity mostly adds waiting, and some drawings may become outdated if customers change their minds. A constraint buffer protects a bottleneck; a pile elsewhere may protect nothing.
- **Stopping at a person.** "The owner is slow" does not explain enough. Ask why the order can sit: Is review limited to certain mornings? Can anyone else approve? Does anything signal that a drawing has arrived?

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: a new laptop  
> A new employee's laptop is requested at hour 0 and handed over at hour 32 (working hours).
>
| Event | Start → end |
| --- | --- |
| IT records the request | 4 → 4.25 |
| Manager approves | 12 → 12.25 |
| Software installs, unattended | 26 → 28 |
| Technician sets up the user account | 29 → 29.5 |
| Employee signs for the laptop | 31.75 → 32 |
>
> Installs are started only twice a week. The technician has plenty of spare time.
>
> Compute flow efficiency and locate the largest wait. Which saves more: a tool that halves install time, or starting the install 1 hour after approval?

> [!check]- Answer & Why  
> **Value-adding:** install 2 hours plus account setup 0.5 hours, or 2.5 hours. The unattended install counts because the laptop is becoming ready. Recording, approving and signing do not change the laptop.
>
> **Flow efficiency:** $2.5 / 32 \approx 7.8\%$.
>
> **Largest wait:** from 12.25 to 26, or **13.75 hours**, caused by the twice-a-week rule.
>
> **Comparison:** halving the install saves at most 1 hour. Starting at 13.25 instead of 26 saves 12.75 hours. If other waits stay the same, flow time becomes 19.25 hours and flow efficiency about 13.0%. The rule change targets where the time is.

> [!question] Transfer: the paint booth  
> A furniture shop's longest wait is in front of its single paint booth. Each day 9 orders arrive at the booth, and it can paint 8, at 1 hour each in an 8-hour day. About 20 orders are now queued. A manager says, "Faster painting can't matter. Painting is a tiny part of delivery time." A process change would cut painting to 0.8 hours with the same quality.
>
> Is the manager right? What happens to the queue?

> [!check]- Answer & Why  
> **The manager is wrong in this case.** The booth is a bottleneck: demand of 9 a day exceeds capacity of 8, so the queue grows by about 1 order a day. The 20 queued orders represent about $20 / 8 = 2.5$ days, or 20 working hours, of waiting.
>
> At 0.8 hours each, capacity is $8 / 0.8 = 10$ orders a day. If arrivals stay at 9, the queue now **shrinks** by about 1 a day and takes about 20 working days to clear the extra 20. Recovery is gradual, but the eventual reduction in waiting can be far larger than the 0.2 hours saved directly.
>
> Utilization would still be $9 / 10 = 90\%$, so uneven arrivals could still create queues. Also check that the booth is not losing time to avoidable stops.
>
> The difference from the sign shop is the **cause of the wait**: there it was a scheduling rule at a mostly idle engraver; here it is too little capacity.

### Retention Anchors

**Decision triggers**

- Delivery takes days but the work takes hours: **follow one order**.
- Someone proposes faster work: **check the minutes saved directly, then ask whether the step has a capacity queue**.
- A long wait appears: **find the rule or capacity shortage that lets the order sit**.

**Invariants** (for steps in sequence, on one clock)

- Value-adding time + other hands-on time + waiting = flow time.
- Flow efficiency = value-adding time ÷ flow time.

**Error traps**

- Busy people do not mean your order is moving.
- A necessary check is not automatically value-adding, and "not value-adding" does not mean "delete it".
- The longest wait tells you where to investigate first. It does not by itself tell you the cause.

## Lean: Naming the Waste You Have Seen

## Lean: Naming the Waste You Have Seen

### Advance Organizer

**Where you are.** You can already follow one order through a process and measure how little of its time is useful work. This unit gives names to the rest of that time, so you can decide what to do about it.

**What you bring:**

- **Follow One Order:** a value-stream map traces one item through every step and wait, and *flow efficiency* is value-adding time divided by total flow time.
- **The Busy Trap:** keeping a non-bottleneck step busy builds piles without raising system output.
- **Buffers That Protect, Buffers That Bury:** spare stock, capacity or time can absorb surprises, but each has a cost and can hide problems.

**Problem solved.** "This process is wasteful" is a complaint. "This is rework, it uses bottleneck time, and here is why it cannot just be deleted" is a diagnosis.

> [!question] Entry Prediction  
> A phone repair shop does two things. A 5-minute final test changes nothing on the phone. A 5-minute polish of a hidden surface inside the frame does change the phone.
>
> Which is safer to delete? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **The polish is safer to delete.** The customer did not ask for it and cannot see it, and we assume it has no effect on how the phone works.
>
> The test changes nothing, but it stops broken phones from leaving the shop. "Does it change the product?" is therefore the wrong test. You need to ask what the customer wants *and* what happens if the activity stops.

### Concrete-to-Abstract Model

#### Follow one phone

A customer drops off a phone with a cracked screen and collects it three hours later.

| # | What happens to this phone | Minutes |
| --- | --- | --- |
| 1 | Clerk writes the problem on a paper slip | 5 |
| 2 | Phone sits in a tray | 80 |
| 3 | Technician walks to a back room for a screen | 6 |
| 4 | Technician retypes the slip into a computer | 4 |
| 5 | Technician replaces the screen | 30 |
| 6 | Phone sits until the tester is free | 30 |
| 7 | Test finds a loose cable, and the phone is reopened and fixed | 15 |
| 8 | Phone is tested again and passes | 5 |
| 9 | Technician polishes the hidden inside surface | 5 |
|  | **Total flow time** | **180** |

The customer came for a working screen. Only step 5 delivers that for the first time, so flow efficiency is $30/180 \approx 17\%$.

#### Lean and customer-defined value

**Lean** is an approach to improving work that grew out of Toyota's production system. It starts from what the customer values, then reduces the effort, material and time that do not serve it.

**Customer-defined value** means the customer's needs decide what counts as useful. How hard someone worked does not. **Waste** is anything that uses resources without adding that value.

Not every activity without value can be stopped today. So ask two separate questions: *is it value?* and *what happens if we stop it?*

```mermaid
flowchart TD
    A["Observed activity or pile"] --> B{"Does it give the customer<br/>something wanted, for the<br/>first time, no more than needed?"}
    B -- Yes --> V["VALUE<br/>Keep and do it well"]
    B -- No --> C{"If we stop it today and change<br/>nothing else, is there harm?"}
    C -- No --> W["REMOVABLE WASTE<br/>Stop it"]
    C -- Yes --> D{"Why is there harm?"}
    D -- "It patches a flaw<br/>in the process" --> F["TIED-IN WASTE<br/>Fix the cause, then remove"]
    D -- "It guards against<br/>surprises or risk" --> P["PROTECTION<br/>Keep and size it sensibly"]
```

**The invariant:** name value from the customer's side, and decide removal from the whole system's side.

Lean traditionally lists seven kinds of waste. This unit groups the ones you are most likely to see into three families.

#### Family 1: Overproduction and excess inventory

**Overproduction** is making more, or making it sooner, than demand calls for. **Excess inventory** is stock or unfinished work beyond what is needed to protect flow.

In the shop, a technician spends quiet hours preparing screen parts that no one has ordered. The back room holds 40 screens for a model that rarely comes in.

The first is an *action* and the second is the *pile* it can leave behind. The pile ties up money, takes space, can become obsolete and can hide bad parts until much later. Adding stock does not always reduce risk.

Neither appears on one phone's timeline, so look around the workplace as well as following the item.

#### Family 2: Waiting, motion and handoff

- **Waiting** is work or people held up: the phone in the tray (steps 2 and 6).
- **Motion** is avoidable movement by people: the walk to the back room (step 3). Avoidable moving of the item itself, called *transport*, belongs here too.
- **Handoff waste** is loss created when work passes between people or tools: the paper slip that must be retyped (step 4).

A tray of phones is one pile seen two ways. Counting the phones shows inventory, while timing one phone shows waiting. Little's Law links them: WIP = throughput × flow time.

#### Family 3: Rework and over-processing

**Rework** is doing something again because it was not right the first time (step 7). **Over-processing** is doing more than the customer needs (step 9).

The cost of a defect usually grows the further it travels. The loose cable took 15 minutes to fix in the shop. If it reaches the customer's home, and waits are as before, the return visit takes intake (5), waiting (80), repair (15) and test (5). That is 105 minutes, plus travel and lost trust.

Calling this rework does not mean blaming the technician. "Be more careful" leaves the process unchanged. Ask what allows a loose cable to look properly connected.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the uniform shop

A tailor supplies school shirts. Demand is 22 shirts a day. One person cuts 30 a day, and one person sews 20 a day.

**Step 1: Define value.** The school wants correctly sized, sturdy shirts on time.

**Step 2: Find the constraint.** Sewing is the bottleneck because 20 is below both demand (22) and cutting (30). This tells us where lost time hurts output.

**Step 3: Separate the protective stack from the pile.** Three cut shirts wait beside the sewing machine. About 50 more have built up over five days, since $(30-20)\times 5 = 50$.

<!-- tapestry-visual:start id=ch05.it02.v1 -->
![A cutter on the left, a large pile of cut fabric in the middle, and a sewer on the right with a small neat stack ready beside the machine.](Attachments/ch05_it02_v1.jpg)
*The small ready stack keeps the sewer supplied; the excess pile only waits.*
<!-- tapestry-visual:end id=ch05.it02.v1 -->

The *small ready stack* is a constraint buffer: it keeps the *sewing bottleneck* working if cutting is briefly delayed. It is **protection**.

The *excess pile* comes from the *cutting station* overproducing. It also delays feedback. A cutting mistake behind 50 pieces surfaces after $50/20 = 2.5$ days. Behind 3 pieces, it surfaces after about 1.2 hours of an 8-hour day.

**Step 4: Classify the other observations.**

| Observation | Family | Decision and reason |
| --- | --- | --- |
| Sewer walks for thread, 15 trips of 2 minutes | Motion | **Removable** once thread is kept at the machine |
| Collar pieces are checked before sewing | A check | **Protection:** bad pieces never use sewing time |
| Sewer re-stitches crooked buttons | Rework | **Tied-in:** find why buttons go crooked, since returning them unfixed harms the customer |
| Finisher adds unrequested decorative tissue | Over-processing | **Removable:** first confirm the school does not need it |

**Step 5: Choose where to act first.** Start with the thread. The walking costs 30 minutes of bottleneck time. The sewer now makes 20 shirts in 450 working minutes, or 22.5 minutes each. Recovering 30 minutes adds about $30/22.5 \approx 1.3$ shirts a day, at very little cost.

Also pace cutting to sewing, keeping the small stack. This stops the pile from growing. It does not raise output, because cutting was never the limit. The cutter's free time is acceptable.

#### Your turn: the school records office

The office issues certificates to students. The first two observations are done for you.

| Observation | Classification |
| --- | --- |
| Clerk retypes details the student already entered online | Handoff waste. Removable once the details carry over automatically. Until then, stopping the typing would stall the request. |
| Signed requests are ready, but sit 2 days before anyone tells the student | Waiting. Fix the cause by making notification part of signing. |
| 3. Registrar checks identity before releasing a record | ? |
| 4. Office preprints 200 certificates of a type whose wording changes each term, and uses about 30 per term | ? |
| 5. One certificate in ten is reprinted for a misspelled name | ? |

> [!question] Faded Step  
> Classify observations 3, 4 and 5. For each, say what happens if the office simply stops doing it.

> [!check]- Answer & Why  
> **3. Protection.** Stopping it risks giving a private record to the wrong person. The check may be made quicker, but speed must not defeat its purpose.
>
> **4. Overproduction, leaving excess inventory.** About $200 - 30 = 170$ become outdated at the term change. Print closer to need. A few ready copies may be reasonable if printing can be interrupted.
>
> **5. Rework (tied-in waste).** Stopping reprints sends out wrong certificates. Find where spelling goes wrong, such as retyping names, and remove that cause. Observation 1 may be producing observation 5 `[Inference]`, so verify it by tracing some misspelled cases.

#### Misconception repair 1: "Lean means cutting staff until no one is ever idle"

Suppose 9 jobs arrive per hour, and a surge has left 5 extra jobs waiting. Recovery time is backlog divided by spare capacity.

| Capacity per hour | Utilization | Spare per hour | Time to clear 5 extra jobs |
| --- | --- | --- | --- |
| 10 | 90% | 1 | 5 hours |
| 9.5 | about 95% | 0.5 | 10 hours |
| 9 | 100% | 0 | Never, on average |

This is why nearly full systems stop recovering. Removing waste can *free* capacity, but cutting all spare capacity is a different act. It removes the means of recovery. Idle time at a non-bottleneck is also not a reason to make extra output.

#### Misconception repair 2: "If it adds no value, delete it"

Deleting the phone test saves 5 minutes per test. The loose cable then reaches the customer and can become a 105-minute return visit.

A check placed before a bottleneck also protects scarce time from being spent on bad work. Reduce the *need* for a check by preventing defects, and shrink it only when evidence shows the risk has fallen. A check that rarely finds anything may still matter if a miss would be severe.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In the uniform shop, why does keeping the cutter busy all day create waste without delivering more shirts? Use a chain of at least three causal links.

> [!check]- Answer & Why  
> Cutting at 30 while sewing takes 20 → unfinished pieces grow by 10 a day → each piece waits longer before sewing → cutting mistakes are discovered later → more pieces may be cut wrongly before anyone notices.
>
> Shirts delivered remain 20 a day because sewing sets system capacity. Higher utilization at cutting is a local gain that does not reach the customer.

> [!question] Apply it somewhere new  
> A team of 5 technicians prepares laptops for new employees.
>
> - **A.** Each quarter they set up 40 laptops in advance. About 10 employees join each month. The software changes monthly, so stored laptops are set up again.
> - **B.** Requests go from HR to a coordinator, who only forwards them to IT. They sit 2 days in her inbox.
> - **C.** A final security check sometimes finds that protection for the stored data was not turned on.
> - **D.** Technicians are busy 80% of the week. A manager wants to remove one to "eliminate waste."
>
> Classify A to C, say what to do, and test proposal D with a calculation.

> [!check]- Answer & Why  
> **A. Overproduction and excess inventory, causing rework.** Demand is about 30 a quarter, but 40 are prepared. Waiting laptops fall out of date. Prepare them closer to start dates, keeping a small number ready for urgent hires as protection.
>
> **B. Handoff and waiting waste.** Send requests straight to IT, after confirming that the coordinator performs no hidden check or record.
>
> **C. The check is protection; turning the setting on afterward is rework.** Keep the check and fix why setup can finish with the setting off.
>
> **D. Reject it on this evidence.** The work equals $5 \times 0.8 = 4$ fully busy technicians. With 4 people, utilization becomes $4/4 = 100\%$, leaving no spare capacity to recover from a surge or an absence. Removing A to C may lower the workload, but measure the new workload and its swings before making any staffing decision.

### Retention Anchors

**Core primitives**

- **Value:** what the customer wants, delivered right.
- **Too much or too soon:** overproduction and excess inventory.
- **Held up or moved around:** waiting, motion and handoff waste.
- **Done again or overdone:** rework and over-processing.

**Causal edges**

- Output faster than the bottleneck can absorb → growing pile → longer waits and later feedback.
- Defect travels farther → more work to correct it, usually.
- Less spare capacity → slower recovery.

**Boundary conditions**

- No customer value does not automatically mean "delete now."
- A small constraint buffer, a useful check and spare capacity can be protection.
- A waste name is a starting clue. The fix depends on the cause and on whether the constraint is affected.

**One sentence to keep:** ask what the customer values, then ask what breaks if you stop.

## Small Batches and Pull

## Small Batches and Pull

### Advance Organizer

In the last unit you named wastes such as waiting, excess inventory and overproduction, and in *Shorten the Loop* you saw that a shorter feedback delay helps a system correct itself sooner.

This unit gives you two controls that act on both:

- **How many items travel or get made together**
- **What permits a step to start more work**

Use them when you see piles between steps, a long wait for the first finished item, or a mistake discovered long after it was made.

> [!question] Entry Prediction  
> Three stations make event booklets: **Print → Fold → Pack**. Each takes 1 minute per booklet, and you need 10 booklets.
>
> - **Plan A:** each station finishes all 10 before passing the pile on.
> - **Plan B:** each station passes every booklet on as soon as it is done.
>
> Nobody works faster in either plan. For each, when is the **first** booklet packed, and when are **all 10** packed?

> [!check]- Answer & Why  
> **Plan A:** first at minute 21, all at minute 30. **Plan B:** first at minute 3, all at minute 12.
>
> In Plan A, booklet 1 is printed by minute 1 but then waits for nine others at Print, and again at Fold. In Plan B the three stations work at the same time on different booklets. This assumes passing one booklet along takes no time and switching batches costs nothing.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the same booklets, two ways

Now add a mistake: Print has the **wrong event date**, and it is only noticed when a booklet reaches Pack.

| Minute | Plan A (pile of 10) | Plan B (one at a time) |
| --- | --- | --- |
| 3 | 3 printed, none packed | Booklet 1 packed, **mistake seen**, 3 printed |
| 10 | Pile of 10 moves to Fold | 8 booklets packed (if nobody had stopped) |
| 21 | Booklet 1 packed, **mistake seen**, 10 printed | Done long ago |

Plan A has 10 wrong booklets when anyone finds out. Plan B has 3.

The number of items processed together before moving on is the **batch size**. Plan A uses a batch of 10, and Plan B uses a batch of 1.

The picture below adds one more feature to the one-at-a-time line: a **marked empty slot** between stations, which holds at most one booklet. Compare the piles and buried mistake on the batch side with the slots on the other.

<!-- tapestry-visual:start id=ch05.it03.v1 -->
![Two rows of the same three workstations. The top row has tall booklet piles with a faulty booklet buried inside. The bottom row has one-booklet slots, one empty, and a worker at packing spotting the faulty booklet.](Attachments/ch05_it03_v1.jpg)
*Same stations, different rules: piles hide the mistake; small marked slots bring it into view.*
<!-- tapestry-visual:end id=ch05.it03.v1 -->

#### Representational: the empty slot is a message

In **push**, a station makes work because a schedule says so or because it is free, whether or not the next step can take it.

In **pull**, a station makes work only when it receives a **pull signal**: a visible message that downstream has used something and there is room for more. The signal can be an empty slot, an empty bin or a card. It is often called **kanban** (Japanese for a sign or signboard).

```mermaid
flowchart LR
    P["Print"] -->|booklet| S1["Slot 1: holds 1"]
    S1 -->|booklet| F["Fold"]
    F -->|booklet| S2["Slot 2: holds 1"]
    S2 -->|booklet| K["Pack"]
    S2 -. "empty: Fold may start" .-> F
    S1 -. "empty: Print may start" .-> P
```

Booklets move right, while permission to work moves left.

The signals create a **WIP limit**: a fixed maximum number of work items allowed in a stretch of the process at once. Here the maximum is 5 (three at stations and two in slots). When the limit is reached, nothing new starts until something leaves.

#### Abstract: three rules

Let $B$ be batch size, $t$ minutes per item, and $n$ the number of stations.

**1. First finished item.** With equal stations, no setup time and instant handoffs:

$$
\text{first item out} = (n-1)\,B\,t + t
$$

For Plan A this is $2 \times 10 \times 1 + 1 = 21$. For Plan B it is $3$.

**2. Changeover.** A **changeover** is time when a station produces nothing because it is being reset, for example to print a different design. If it takes $C$ minutes before each batch:

$$
\text{time per batch} = C + B\,t
$$

A bigger batch spreads $C$ over more items.

**3. Flow time under a limit.** From Little's Law, using long-run averages in a steady process:

$$
\text{flow time} = \frac{\text{WIP}}{\text{throughput}}
$$

If throughput holds steady, less WIP means proportionally less flow time.

#### Worked Example 1: setting a WIP limit

Change the booklet line so Print takes 1 minute, **Fold takes 2**, and Pack takes 1. Each booklet carries one card from Print to Pack, so the number of cards is the WIP limit. Times are exactly steady here.

**Step 1. Find the bottleneck.** Fold manages 30 per hour and the others 60. The line cannot exceed 30 per hour.

**Step 2. Find the smallest limit that keeps Fold busy.** A booklet needs 4 minutes of work in total. At 0.5 booklets per minute, $\text{WIP} = 0.5 \times 4 = 2$.

**Step 3. Compare limits.**

| WIP limit | Output per hour | Flow time |
| --- | --- | --- |
| 1 | **15** (Fold starves) | 4 min |
| 2 | 30 | 4 min |
| 4 | 30 | 8 min |
| 10 | 30 | 20 min |
| None, Print runs flat out | 30 | Keeps growing |

With no limit, Print makes 60 per hour while Fold takes 30. After 8 hours, 240 booklets are waiting, and the next one printed waits about 8 more hours for Fold.

**Step 4. Choose.** Real times vary, so a limit of 4 is a sensible start: it leaves a small constraint buffer before Fold. Then watch whether Fold ever runs out of work, and adjust.

#### Worked Example 2: choosing a batch size with changeovers

A press runs 1 minute per item and needs 10 minutes to change between designs A and B. Demand is 240 items per 480-minute day, split equally.

**Step 1. Run time** is $240 \times 1 = 240$ minutes, whatever the batch size.

**Step 2. Add changeovers** for each candidate batch.

| Batch | Changeovers per day | Total minutes needed | Load on 480 | One round of A then B |
| --- | --- | --- | --- | --- |
| 5 | 48 | 720 | 150% | cannot keep up |
| 10 | 24 | 480 | 100% | 40 min |
| 20 | 12 | 360 | 75% | 60 min |
| 60 | 4 | 280 | 58% | 140 min |

**Step 3. Balance.** A batch of 5 overloads the press. A batch of 10 leaves no spare capacity to recover from any hiccup. A batch of 60 makes each design wait much longer for its turn. A batch of 20 is a reasonable choice if 75% load gives enough spare capacity. That target is a judgment that depends on how much the work varies.

**Step 4. Look for the higher-leverage fix.** Cut changeover from 10 to 2 minutes. At the same 75% load, the batch can fall from 20 to **4**, because $240 + \frac{240}{4} \times 2 = 360$.

#### Faded Example: your turn

A sticker cutter takes 2 minutes per sheet and 8 minutes per changeover. Demand is 120 sheets per 480-minute day. You want load at or below 75%.

> [!question] Complete the steps
>
> 1. Run time is $120 \times 2 = 240$ minutes.
> 2. How many minutes are left for changeovers at 75% load?
> 3. How many changeovers fit?
> 4. What is the smallest batch size?

> [!check]- Answer & Why  
> 2. 75% of 480 is 360, so $360 - 240 = 120$ minutes.  
> 3. $120 / 8 = 15$ changeovers.  
> 4. $120 / 15 = 8$ sheets.
>
> Run time is fixed by demand, so batch size only controls how much changeover time you pay. Any batch below 8 pushes load above your target.

> [!question] Now set a limit  
> A separate line has steady times: Cut 2 min, Laminate 3 min, Trim 1 min. What is the smallest WIP limit that keeps full output? What is the flow time if the limit is 6?

> [!check]- Answer & Why  
> Laminate sets throughput at $1/3$ item per minute. Total work is 6 minutes, so the smallest limit is $\frac{1}{3} \times 6 = 2$.
>
> At a limit of 6, flow time is $6 \div \frac{1}{3} = 18$ minutes. The four extra items add waiting but no output. With varying times you would keep some margin above 2.

### First-Principles Mechanism & Misconceptions

#### Why it works

- **Small batches cut waiting.** An item in a batch waits for its batch-mates to be processed before it can move.
- **Pull caps accumulation.** A start requires a signal, and signals come from items leaving. Inflow cannot keep running ahead of outflow.
- **Output can survive the cap.** The bottleneck sets the maximum throughput. Extra WIP beyond what keeps it fed mostly sits.
- **Feedback arrives sooner.** Shorter waits mean the next step examines your work while the cause is still fresh.

#### Where it stops working

- **Too tight a limit starves the bottleneck**, and time lost there is lost to the whole system.
- **Changeovers put a floor under batch size**, especially at the bottleneck. A station with plenty of spare capacity can usually afford smaller batches.
- **The batch you make and the batch you move can differ.** A press may print 20 between changeovers but pass each sheet forward immediately.
- **Pull adds no capacity.** If demand exceeds capacity, a limit moves part of the queue outside the process. Time *inside* falls, but a customer's total wait from asking to receiving may not.

> [!question] Predict: is the biggest batch the most efficient?  
> In Worked Example 2, a batch of 60 spends only 40 minutes a day on changeovers, compared with 120 for a batch of 20. Does it deliver more items per day?

> [!check]- Answer & Why  
> **No.** Both meet the demand of 240. The batch of 60 saves 80 minutes of press time that becomes idle time (or overproduction, if you fill it). Meanwhile a round grows from 60 to 140 minutes.
>
> **Repair:** a bigger batch buys changeover time. That purchase is worth it when the station needs the time, and costs delay either way.

> [!question] Predict: does a cap always cost output?  
> The Fold line has a pile of 240 and you introduce a limit of 4. What happens to output per hour once the old pile has been worked off?

> [!check]- Answer & Why  
> **It stays at 30 per hour**, as long as Fold is never left without work. The pile was stored waiting, and Fold could only take one booklet every 2 minutes from it.
>
> **Repair:** a cap costs output only when it is low enough, or the variation large enough, to starve the bottleneck. While draining the old pile, Print should start nothing new until the count is under the limit.

#### Three more tempting beliefs

| Belief | What the lines show | Better rule |
| --- | --- | --- |
| Keeping every station busy maximizes output | Print running flat out only grew the pile | Pace release to the bottleneck |
| A bigger buffer always reduces risk | A limit of 10 added delay over a limit of 4, with no gain on the steady line | Size the buffer to the variation, since extra stock hides problems |
| The wrong date was human error, case closed | The batch rule let 10 copies pile up before anyone could see it | Also ask what let the mistake happen, repeat and stay hidden |

For the wrong date, a practical fix is to send the **first** booklet through all three stations and check it before printing the rest.

### Contrasting Cases

| Situation | What permits more work? | Verdict |
| --- | --- | --- |
| A shelf gap triggers restocking of that product | Empty shelf space | **Pull**, capped by the shelf |
| A software team allows at most 3 items awaiting review, and a new one enters only when one leaves | A free review slot | **Pull** with a WIP limit |
| A plant prints 500 labels every Monday from last month's plan | The calendar | **Push** |
| A wall of task cards where anyone can add and begin more | Nothing | **Non-example**: cards alone are not a pull system |

Batch size and pull are separate controls:

|  | Large batch | Small batch |
| --- | --- | --- |
| **Push** | Late first item, large piles | Earlier first item, but piles still grow before a slow station |
| **Pull** | WIP capped, but items wait for a whole bin | WIP capped and items move quickly |

Large batches also reach suppliers as occasional big orders, which is the order batching you met with the bullwhip effect.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can a WIP limit shorten flow time without lowering output? When does that stop being true?

> [!check]- Answer & Why  
> Output is set by the bottleneck, and flow time equals WIP divided by throughput. Removing excess WIP while throughput holds therefore shortens flow time.
>
> It fails when the limit is so low that the bottleneck runs out of work. Throughput then falls.

> [!question] 2. Discrimination  
> Which of these is pull?
>
> - (a) A warehouse ships 50 boxes to each shop every week, based on a forecast.
> - (b) A bakery bakes a tray only when a marked tray space on the counter is empty.
> - (c) A dashboard turns red above 20 open requests, but new ones are still started.

> [!check]- Answer & Why  
> **Only (b).** Use by customers creates the permission to make more, and the tray spaces cap the stock. (a) is driven by a forecast. (c) reports the WIP level but does not limit anything.

> [!question] 3. Batch prediction  
> Four stations each take 2 minutes per item, with no changeover and instant handoffs. When does the first item finish with a batch of 25? With a batch of 5?

> [!check]- Answer & Why  
> Batch 25: $3 \times 25 \times 2 + 2 = 152$ minutes. Batch 5: $3 \times 5 \times 2 + 2 = 32$ minutes.
>
> At each of the first three stations, the first item waits for its whole batch. A smaller batch shortens all three waits.

> [!question] 4. Novel diagnosis  
> A phone repair shop has intake (5 min), one technician repairing (20 min) and testing (5 min). Every customer's phone is accepted on arrival, and 30 are now inside. Missing passcodes are often discovered hours later at the repair bench.
>
> Find the constraint and the current flow time. Propose a fix, predict flow time with a limit of 6, and say what the limit will *not* improve.

> [!check]- Answer & Why
>
> - **Constraint:** repair, at 3 phones per hour.
> - **Current flow time:** $30 / 3 = 10$ hours, if the shop is in a steady state.
> - **Fix:** accept a new phone only when one leaves, up to 6 inside. Make the passcode a required check at intake, so the technician's time is not lost to it.
> - **Predicted flow time:** $6 / 3 = 2$ hours, if the technician stays supplied.
> - **Not improved by the limit alone:** capacity, and possibly the total wait from a customer's first request, since others now wait on a booking list. To shorten that wait, get more from the repair step or reduce demand on it.
>
> Blaming the intake worker would miss that the process accepts incomplete jobs and then delays the discovery.

> [!question] 5. Spiral link: counting item-minutes  
> Three stations take 1 minute each. Compare 4 items released together as one batch with 4 items released one at a time as Print becomes free. Find total item-minutes and average WIP from the start until the last item leaves.

> [!check]- Answer & Why  
> **Batch of 4:** items finish at minutes 9, 10, 11 and 12, giving 42 item-minutes. Average WIP is $42 / 12 = 3.5$. Check: throughput $4/12$ times average flow time $10.5$ equals 3.5.
>
> **One at a time:** each spends 3 minutes inside, giving 12 item-minutes. The last leaves at minute 6, so average WIP is $12 / 6 = 2$. Check: $4/6 \times 3 = 2$.
>
> Counting by items and counting by time agree. The batch adds item-minutes of waiting without adding any work.

> [!question] 6. Spiral link: the busy trap  
> In Worked Example 2, a batch of 10 gives exactly enough capacity. Why not choose it for its shorter rounds?

> [!check]- Answer & Why  
> It loads the press to 100%. With no spare capacity, any breakdown, slow changeover or demand surge creates a backlog that the press has no time to recover. Delays then grow far beyond the 40-minute round in the table.

### Retention Anchors

**Core ideas**

- **Batch size:** how many items are made or moved together.
- **Changeover:** non-producing time spent resetting a station.
- **Pull signal (kanban):** downstream use gives permission to make more.
- **WIP limit:** a fixed maximum on work inside a stretch of process.

**Causal links** (other things equal)

- Larger batch → more waiting for batch-mates → later first item and slower feedback
- Smaller batch → more changeovers → more load on the station
- Shorter changeover → smaller batches become affordable
- Lower excess WIP → shorter flow time, while the bottleneck stays fed
- Limit too low → starved bottleneck → less output

**Refuted**

- "Big batches are always more efficient."
- "Capping WIP must cut output."
- "Busy stations everywhere mean maximum output."
- "More buffer is always safer."
- "Human error ends the investigation."

## Taming Variability at the Source

## Taming Variability at the Source

### Advance Organizer

This is unit 4 of **Flow Without Waste**. It asks what you can do when a line keeps forming even though, *on average*, you have enough capacity.

- **From "Same Average, Longer Line":** uneven arrivals or uneven job times create waiting that quiet moments cannot pay back.
- **From "Small Batches and Pull":** releasing small amounts when the next step is ready stops large lumps of work from hitting that step all at once.

This unit adds three tools, each aimed at a different cause of unevenness:

| Where the unevenness comes from | Tool |
| --- | --- |
| **When** work arrives | Demand leveling |
| **How** the work is done | Standard work |
| **Which line** work waits in | Pooled queue |

*Variability* here simply means unevenness: gaps between arrivals or times per job that differ from one to the next.

> [!question] Entry Prediction  
> A clinic has one registration clerk who can handle 10 patients per hour. Over a four-hour morning, 36 patients come. At the end of the first hour, the lobby is jammed. Which would you try first?
>
> (a) Hire a second clerk  
> (b) Enlarge the lobby  
> (c) Change when patients are told to come  
> (d) Nothing, because patients are unpredictable

> [!check]- Answer & Why  
> **(c), provided appointment times are under the clinic's control.** The clerk can handle 40 patients in four hours and only 36 come, so total capacity is enough. The problem may be timing. A second clerk buys capacity that sits idle much of the morning, a bigger lobby only stores the line, and (d) assumes the unevenness cannot be changed before anyone has checked where it comes from.

### Intuition to Formalism

#### Scene 1: Everyone is told to come early

The clinic books most patients near opening time. Apply the update rule you already know, one hour at a time:

$$
\text{backlog}_{\text{next}} = \max(0,\ \text{backlog} + \text{arrivals} - \text{capacity})
$$

| Hour | Capacity | Bunched arrivals | Backlog at end | Evened-out arrivals | Backlog at end |
| --- | --- | --- | --- | --- | --- |
| 1 | 10 | 18 | 8 | 9 | 0 |
| 2 | 10 | 6 | 4 | 9 | 0 |
| 3 | 10 | 8 | 2 | 9 | 0 |
| 4 | 10 | 4 | 0 | 9 | 0 |
| **Total** | **40** | **36** |  | **36** |  |

**Step by step:**

1. Hour 1 brings 18 patients to a desk that can take 10, so 8 are left over.
2. Those 8 stand in front of everyone who arrives later, so the line takes until hour 4 to clear.
3. In hour 4 the clerk has only 6 patients to serve. The 4 unused places cannot be sent back to help hour 1.
4. With 9 arrivals each hour, no backlog carries over. People may still wait a few minutes within an hour, but the line does not pile up.

**Demand leveling** means spreading the same total work more evenly over time, so that no period's load far exceeds what can be handled. Here the tool is appointment slots. In a factory or warehouse, it can be releasing a steady amount each day, or ordering smaller amounts more often.

#### Scene 2: Same job, many methods

Now patients arrive exactly every 7 minutes, so arrival timing is perfectly even. Yet a line still forms. One patient takes 3 minutes to register and another takes 10, partly because the clerks ask for things in different orders. A patient asked late for an insurance card may have to go back to the car.

The clinic agrees on one sequence: ID and insurance card first, then details, then payment. In this illustration, the *average* time stays at 6 minutes and only the spread changes.

| Patient | Arrives (minute) | Old job time | Old wait | New job time | New wait |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 9 | 0 | 6 | 0 |
| 2 | 7 | 8 | 2 | 5 | 0 |
| 3 | 14 | 3 | 3 | 7 | 0 |
| 4 | 21 | 10 | 0 | 6 | 0 |
| 5 | 28 | 4 | 3 | 6 | 0 |
| 6 | 35 | 7 | 0 | 5 | 0 |
| 7 | 42 | 3 | 0 | 7 | 0 |
| 8 | 49 | 4 | 0 | 6 | 0 |
| **Total** |  | **48** | **8** | **48** | **0** |

The clerk had the same amount of work both times. Waiting fell from 8 patient-minutes to none because no job ran long enough to spill into the next arrival.

**Standard work** is the current best-known way to do a task: the steps, their order, and the expected time, written down, used by everyone, and revised when someone finds a better way. It narrows spread caused by *method*. It cannot make a truly complex case simple.

> [!question] Check: "Clerk B is just careless"  
> A supervisor sees that Clerk B's times swing the most and writes "human error" as the cause. What question should come next?

> [!check]- Answer & Why  
> Ask **what in the work lets the times swing that much**. Is there an agreed order of steps? Is the card request prompted? Were B's patients harder cases? Stopping at "careless" leaves the same gap for the next new clerk. A cause you can act on is usually in the method, training, tools or information around the person.

#### Scene 3: One stuck line

Now there are two clerks. Six patients are waiting when the doors open. The first needs 10 minutes and the other five need 2 minutes each.

> [!question] Predict  
> Is total waiting lower with a separate line for each clerk (patients alternate between them), or with one shared line?

> [!check]- Answer & Why  
> **One shared line.** It gives 20 patient-minutes of waiting, against 28 for separate lines. The table below shows why.

| Patient | Minutes needed | Separate lines: clerk, wait | Shared line: clerk, wait |
| --- | --- | --- | --- |
| 1 | 10 | A, 0 | A, 0 |
| 2 | 2 | B, 0 | B, 0 |
| 3 | 2 | A, 10 | B, 2 |
| 4 | 2 | B, 2 | B, 4 |
| 5 | 2 | A, 12 | B, 6 |
| 6 | 2 | B, 4 | B, 8 |
| **Total wait** |  | **28** | **20** |

With separate lines, Clerk B finishes at minute 6 and then sits idle while patients 3 and 5 are stuck behind the long job. With a shared line, they simply go to whoever is free.

```mermaid
flowchart LR
  subgraph Separate["Separate lines"]
    S[Arrivals] --> LA[Line A] --> CA[Clerk A]
    S --> LB[Line B] --> CB[Clerk B]
  end
  subgraph Shared["Pooled queue"]
    P[Arrivals] --> Q[One line]
    Q -->|when free| DA[Clerk A]
    Q -->|when free| DB[Clerk B]
  end
```

A **pooled queue** is one shared line feeding several servers who can each do the work. A *server* is whoever or whatever does the job: a clerk, a machine, a technician.

#### The invariant rule

> A line grows whenever work shows up faster than it can be absorbed at that moment, even if the averages look fine. Find where the mismatch comes from, then match the tool to it: **timing → level, method → standardize, routing → pool.**

### First-Principles Mechanism & Misconceptions

#### Why averages are not enough

The damage is one-sided. When work exceeds capacity, the extra **waits and carries forward**. When capacity exceeds work, the extra time is **lost**. Good and bad moments therefore do not cancel out.

The three tools act on this differently:

- **Leveling** shrinks the bursts in arrivals.
- **Standard work** shrinks the spread in job times.
- **A pooled queue** leaves both as they are, but stops one server idling while work waits for another. It contains the effect of unevenness more than it removes the source.

None of the three is a cure for too little capacity. If average demand is at or above what the system can do, you must return to the constraint: exploit it, elevate it, or limit demand. Keeping every server busy is also the wrong target. Spare capacity is what absorbs the next burst, and pushing in extra work to look busy only adds to the line.

#### Misconception 1: "Variability is fate"

> [!question] Predict  
> A manager says, "Patients are random and people differ. Our only choices are more staff or a bigger lobby." What would each purchase do in Scene 1?

> [!check]- Answer & Why  
> **Refute:** A second clerk raises capacity to 80 over the morning, so only 36 of 80 places (45%) get used. It protects against the burst, but you pay for the idle time. A bigger lobby adds no capacity at all. It holds more waiting people and makes the booking problem easier to ignore. More buffer does not automatically mean less risk.
>
> **Repair:** Sort the unevenness first. Some is **self-made** (booking habits, no agreed method, separate lines) and can be reduced or contained. Some is **genuine** (emergencies, unusual cases). Reduce the first, then size a buffer for what remains.

#### Misconception 2: "A line per server is faster"

> [!question] Predict  
> A shared line of 12 people looks far longer than two lines of 6. Does that mean each person will wait longer?

> [!check]- Answer & Why  
> **Refute:** No. The line of 12 is served by two people, so it moves about twice as fast as either short line. It also cannot leave one server idle while someone waits.
>
> **Repair:** Judge a queue by **waiting time**, not visible length. The benefit is in the average and in avoiding very long stalls. A particular person can still do worse: patient 6 waited 8 minutes in the shared line and 4 in the separate one.

#### When each tool fails

| Tool | Needs | Watch out for |
| --- | --- | --- |
| Leveling | Some control over timing | Cannot schedule emergencies. Postponed work still waits, just somewhere else |
| Standard work | Jobs that are alike enough to share a method | Forcing one script onto truly different cases |
| Pooled queue | Servers who can each take the next item | Missing skills, long walks to a free server, very different job types |

#### Diagnosing the driver

```mermaid
flowchart TD
  S["A queue keeps coming back"] --> L{"Average demand below capacity?"}
  L -->|No| C["Shortfall: work on the constraint or demand"]
  L -->|Yes| T["Run all three checks"]
  T --> A{"Arrivals bunched?"}
  T --> M{"Same job, very different times?"}
  T --> R{"Server idle while others wait?"}
  A -->|Yes| AF["Level demand"]
  M -->|Yes| MF["Standard work"]
  R -->|Yes| RF["Pooled queue"]
```

Run all three, because more than one driver can be present.

### Contrasting Cases

#### Worked example: IT help desk

**Facts:** Three technicians can each close 8 tickets a day. In one five-day week, daily arrivals are 19, 18, 17, 18 and 18. Each technician serves assigned departments. Ticket times are similar across technicians. On Friday, their waiting tickets number 14, 0 and 1.

1. **Check the load.** Arrivals are 90 and capacity is $3 \times 8 \times 5 = 120$, a load of 75%. This is not a simple shortage.
2. **Check arrivals.** Daily counts run from 17 to 19, which is fairly level. Leveling by day would do little.
3. **Check method.** Similar jobs take similar times. Method is not the main driver.
4. **Check routing.** One technician has 14 waiting while another has none. This is the driver.
5. **Choose.** Pool the tickets into one queue. First confirm that all three can handle them, and train where they cannot.
6. **Verify.** Track waiting time and how often someone is free while a ticket waits elsewhere. Both should fall.

#### Faded example: packing station

**Facts:** Two packers share one line. About 20 similar orders arrive every hour, steadily. Packer A takes 3 to 5 minutes per order (average 4). Packer B takes 2 to 11 minutes (average 5).

**Step 1, load (done for you):** A can pack 15 per hour and B can pack 12, so 27 in total. The load is $20 / 27$, about 74%.

**Step 2, arrivals (done for you):** Steady, so leveling is not the lever.

> [!question] Your turn  
> Complete step 3 (name the driver), step 4 (choose the fix) and step 5 (say how you would verify it).

> [!check]- Answer & Why  
> **Driver:** work method, as suggested by B's wide spread on similar orders. Confirm first that B is not receiving harder ones.
>
> **Fix:** standard work. Watch both packers, combine the best steps into one written sequence, and check what B lacks (supplies within reach, clear instructions).
>
> **Verify:** B's range should narrow and waiting time should fall. Pooling is already in place, and hiring would not explain why similar orders take 2 minutes one time and 11 the next.

#### Side by side, with a non-example

| Situation | Telltale sign | Driver | Response |
| --- | --- | --- | --- |
| A store orders a whole week's stock every Monday, swamping its supplier | Spikes on a schedule | Arrivals | Smaller, more frequent orders (level) |
| Day and night shifts set up one machine differently: 12 to 40 minutes | Same job, wide times | Method | Standard work |
| Airport counters with separate lines, some idle | Idle beside a queue | Routing | Pooled queue |
| **Non-example:** 130 calls per hour, capacity 100, steady and consistent, one shared line | Backlog rises by 30 every hour | Capacity shortfall | Add capacity at the constraint or limit demand |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without adding staff or speeding anyone up, how can one shared line reduce average waiting?

> [!check]- Answer & Why  
> It sends waiting work to **whichever server becomes free**. This prevents one server from idling while work is stuck behind a long job elsewhere. Since unused time cannot be saved, avoiding that idleness means less waiting. It does not raise maximum capacity.

> [!question] 2. Discrimination  
> Name the driver and the response for each.
>
> (a) Nearly all timesheets reach payroll on the last day of the month.  
> (b) Three repair workers keep their own job lists. One list has 12 jobs and another has none.  
> (c) The same report takes one analyst 20 minutes and another 90.  
> (d) One line, consistent job times, 55 requests arrive steadily each hour, and 50 can be done.

> [!check]- Answer & Why  
> (a) **Arrivals: level**, for example with weekly submission, because the burst is created by the deadline.  
> (b) **Routing: pool**, if the workers can do each other's jobs, because work waits while capacity is idle.  
> (c) **Method: standardize**, after confirming the reports really are alike.  
> (d) **None of the three.** Demand exceeds capacity, so the backlog grows by 5 per hour until capacity or demand changes.

> [!question] 3. Novel transfer  
> A lab has two analysts, each able to process 15 samples per hour, from 08:00 to 16:00. A courier delivers 90 samples at 09:00 and 90 at 13:00. Each analyst has a separate rack, and one rack is often empty while the other is still full. Preparation takes a consistent 4 minutes per sample. Diagnose the problem and propose a fix.

> [!check]- Answer & Why  
> **Load:** 180 samples against a capacity of $2 \times 15 \times 8 = 240$, or 75%.  
> **Arrivals:** two large bursts. Even with both analysts working, each takes 3 hours to clear at 30 per hour.  
> **Routing:** separate racks leave one analyst idle while samples wait.  
> **Method:** times are consistent, so standard work is not the priority.  
> **Fix:** use one shared rack, and level arrivals with more frequent courier rounds. Hourly deliveries averaging 22 to 23 samples would sit below the combined rate of 30. Weigh the added courier cost, and track each sample's time from delivery to finish.

> [!question] 4. Spiral link  
> A clinic completes 9 patients per hour. Suppose a timing fix cuts average time in the registration area from 40 to 20 minutes. (a) What happens to the average number of patients there? (b) Why is this better than building a bigger lobby?

> [!check]- Answer & Why  
> (a) By Little's Law, WIP = throughput × flow time. It falls from $9 \times \tfrac{40}{60} = 6$ patients to $9 \times \tfrac{20}{60} = 3$.  
> (b) The timing fix reduces what **causes** the line. A bigger lobby is a buffer that stores the line, costs space, and can hide the signal that something is wrong. It can still be sensible for genuine surges that remain.

### Retention Anchors

**Primitives**

- **Demand leveling:** same total work, spread more evenly over time.
- **Standard work:** current best-known method, shared and improved.
- **Pooled queue:** one line, several capable servers.

**Causal edges**

- Bunched arrivals → backlog carries forward → longer waits
- Inconsistent method → wider job times → longer waits
- Separate lines → idle server beside waiting work → longer waits
- Demand at or above capacity → a variability fix alone is not enough

**Refuted beliefs**

- "Variability is fate." Check what is self-made before buying buffers.
- "A line per server is faster." A shared line usually cuts average waiting when servers are interchangeable.
- "A bigger buffer always lowers risk." It can store and hide the problem.
- "The cause was human error." Ask what in the work allowed it.

**Next:** projects, where one task cannot start until another is finished.

## Chapter 5 Synthesis: Flow Without Waste

**The chapter in one line:** follow one order, find where it sits, learn why, fix that cause, then check that the order got faster without losing quality or output.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Follow one order"] --> B["Split flow time into value-adding, other hands-on and waiting"]
    B --> C["Find the rule or shortage behind the long wait"]

    D["Long changeover"] --> E["Large batches"]
    E --> F["Excess WIP and waiting"]
    O["Output faster than the bottleneck"] --> F
    F --> C
    F --> G["Late feedback"]
    G --> H["Defects travel farther"]
    H --> I["Rework adds load"]
    I --> J["Less spare capacity"]
    J --> K["Slower recovery, longer waits"]
    K --> C

    L["Bunched arrivals"] --> K
    M["Inconsistent method"] --> K
    N["Separate queues"] --> K

    P["Shorter changeover"] -. "makes affordable smaller" .-> E
    Q["Pull and WIP limit"] -. "caps" .-> F
    R["Demand leveling"] -. "reduces" .-> L
    S["Standard work"] -. "reduces" .-> M
    T["Pooled queue"] -. "replaces" .-> N
    Q -. "if set too low" .-> U["Starved bottleneck, less output"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Think A when... | Think B when... | Failure if confused |
| --- | --- | --- | --- |
| **A:** Value-adding **B:** Necessary but not value-adding | The step creates what the customer wants | The step protects or enables delivery, such as a safety check | You delete a useful check, or never try to make it lighter |
| **A:** Rework **B:** Over-processing | Work is redone because it was wrong | More is done than the customer needs | You simplify the task when the real problem is defects, or the reverse |
| **A:** Smaller batch **B:** Shorter changeover | Items wait for their batch-mates and the station can absorb more resets | Resets take too much capacity to run small batches | Smaller batches overload the station |
| **A:** WIP limit **B:** More capacity | Work is released faster than it can be absorbed | Real demand is at or above what the bottleneck can do | A cap is expected to create capacity it cannot create |
| **A:** Demand leveling **B:** Pooled queue | Work arrives in bunches | One server is idle while work waits for another | You fix the arrival pattern but keep the stranded capacity, or the reverse |
| **A:** Pooled queue **B:** Standard work | Waiting depends on which line you joined | Job time or quality depends on the method used | A shared line spreads the work but leaves the inconsistency |
| **A:** Protective buffer **B:** Excess inventory | A small stock keeps the constraint fed through normal disruption | Stock grows without protecting anything and delays feedback | You starve the bottleneck, or hide problems in a pile |

### Interleaved Practice Set

Try each one before opening the answer.

> [!question] Problem 1: The slow print order  
> One order goes through these steps on a clock that runs continuously:
>
| Step | Time |
| --- | --- |
| Order entry | 5 min |
| Wait | 4 h |
| Printing | 20 min |
| Wait | 18 h |
| Inspection | 10 min |
| Wait | 1 h |
| Trimming | 15 min |
>
> The 18-hour wait happens because the inspector starts only when 10 jobs have piled up. A manager wants a trimmer that is twice as fast. The trimmer has no queue.
>
> Calculate the flow efficiency, judge the proposal and say where you would look first.

> [!check]- Answer & Why
>
> - **Value-adding:** printing 20 + trimming 15 = 35 min.
> - **Other hands-on:** entry 5 + inspection 10 = 15 min.
> - **Waiting:** 4 h + 18 h + 1 h = 1,380 min.
> - **Flow time:** 35 + 15 + 1,380 = **1,430 min**.
> - **Flow efficiency:** 35 ÷ 1,430 = **about 2.4%**.
>
> The faster trimmer saves 7.5 minutes, about 0.5% of flow time. Flow efficiency would even *fall* to about 1.9% (27.5 ÷ 1,422.5), although the order finishes slightly sooner. Use the ratio to diagnose, and check flow time too.
>
> Look first at the 10-job inspection rule. Try inspecting smaller groups more often, after checking the inspector's workload and any setup cost. Keep the inspection unless you have another way to protect quality.

> [!question] Problem 2: Half the batch  
> A station has 480 minutes a day. Daily demand needs 300 minutes of processing. It does 4 changeovers of 30 minutes each.
>
> Someone proposes halving every batch to cut waiting. Can the station do it? What if each changeover took 15 minutes?

> [!check]- Answer & Why  
> Halving batches for the same demand doubles changeovers from 4 to 8.
>
| Case | Processing + changeovers | Fits in 480 min? |
| --- | --- | --- |
| Today | 300 + (4 × 30) = 420 | Yes |
| Half batches | 300 + (8 × 30) = 540 | **No** |
| Half batches, 15-min changeover | 300 + (8 × 15) = 420 | Yes |
>
> Shorten the changeover first, then shrink the batch. The last case gives smaller batches with the same load as today.

> [!question] Problem 3: Monday at the help desk  
> Three agents each have their own queue. Together they can close 60 tickets a day. On Monday 90 tickets arrive, then 40 a day from Tuesday to Friday. Some agents take 10 minutes on a password reset and others take 30. One agent is often free while another has a line.
>
> Is this a capacity shortage? How big is the backlog each evening, and what would you try?

> [!check]- Answer & Why  
> Weekly demand is 90 + (4 × 40) = 250. Weekly capacity is 5 × 60 = 300. There is **enough capacity over the week**, but not on Monday.
>
| Day | Work to do | Closed | Left over |
| --- | --- | --- | --- |
| Monday | 90 | 60 | 30 |
| Tuesday | 30 + 40 = 70 | 60 | 10 |
| Wednesday | 10 + 40 = 50 | 50 | 0 |
>
> Match each symptom to a lever:
>
> - **Monday spike:** find out why it happens. If your own process causes it, such as notices sent on Friday, spread them out.
> - **10 versus 30 minutes:** compare methods and write down the current best one. First check that the tickets really are alike.
> - **Free agent beside a line:** use one shared queue, if all three can handle the tickets.

> [!question] Problem 4: The drill and the pile  
> A drill makes 100 parts per hour. Assembly, the bottleneck, uses 60 per hour, first in, first out. The pile starts empty and both run for 8 hours. At that moment the drill starts making bad holes, which only assembly can detect. Both keep running until assembly reaches the first bad part.
>
> How long until the problem is found, and how many bad parts exist by then? What changes if the pile had been capped at 30 parts?

> [!check]- Answer & Why  
> **Without a cap**
>
> - Pile: (100 − 60) × 8 = **320 parts**.
> - Delay: 320 ÷ 60 = **5 h 20 min** of assembly time.
> - Bad parts made meanwhile: 100 × 5⅓ = **about 533**.
>
> **With the pile held at 30**
>
> - Delay: 30 ÷ 60 = **30 min**.
> - The drill is paced at 60 per hour, so it makes **about 30 bad parts**.
>
> The cap can leave output unchanged if assembly stays fed. The drill will be idle some of the time, and that is fine. Whether 30 is enough protection depends on how long and how often the drill stops. Also find out why the holes went bad, and add a check at the drill if practical.

### Novel Transfer Challenge

> [!question] The blood test that takes all morning  
> A patient's blood test goes like this:
>
| Clock time | What happens |
| --- | --- |
| 7:00–7:05 | Blood is drawn during the ward round |
| 9:00–9:15 | A porter, who collects every 2 hours, carries it to the lab |
| 9:45–10:00 | The analyser runs it |
| 14:00–14:02 | A doctor signs off results, once a day |
>
> Some tubes are mislabelled and must be drawn again. The hospital proposes a new analyser that takes 8 minutes instead of 15.
>
> 1. What is the flow efficiency, treating the draw and the analysis as value-adding?
> 2. How much sooner would this patient get the result with the new analyser?
> 3. What would you change, in what order?

> [!check]- Answer & Why  
> **1. Flow efficiency**  
> Flow time from 7:00 to 14:02 is 422 min. Value-adding time is 20 min, so efficiency is **about 4.7%**. Waiting is 385 min, transport and sign-off are the other 17.
>
> **2. The new analyser**  
> For this sample, the result arrives **no sooner at all**. Analysis would finish 7 minutes earlier, but the result would still sit until 14:00. A faster step can have its saving swallowed by a later scheduled wait.
>
> **3. A sensible order of changes**
>
> - **Sign-off rule:** review several times a day. If every result were signed within 15 minutes of analysis, release would be by 10:17, at least **225 minutes sooner**. Keep the check and change its timing.
> - **Transport batch:** then collect hourly. If the sample leaves at 8:00 and the other delays stay the same, release moves to 9:17, another **60 minutes sooner**.
> - **Labelling:** label at the bedside using a standard method with an identity check. Ask what in the work allows mix-ups, rather than stopping at "human error".
> - **Analyser queue:** find out whether the 30-minute wait comes from too little capacity or from samples arriving in bunches. Smaller, steadier deliveries may shrink it.
>
> **What to check:** the doctor's and porter's workload, time from draw to result across many samples (not just this one), and the number of redraws.


# Why Projects Run Late

## Tasks That Wait on Tasks

## Tasks That Wait on Tasks

### Advance Organizer

**Goal.** Given a set of tasks where some must wait for others, you will work out by hand when the whole job can finish, and which late tasks would push that date back.

**What you need.** You only need to add, subtract, and pick the largest or smallest of a few whole numbers.

**Link to Speeding Up the Wrong Station.** In a repeating flow, the bottleneck sets system output, so speeding up another step does not raise it. A one-off project has a similar idea: only some tasks control the finish date.

**When to use this.** Use it for a one-off job with several tasks, such as an opening, a move, a launch or an event, where some tasks cannot start until others are done.

### The Situation

You are opening a small coffee stall.

| Task | What it is | Days needed | Cannot start until |
| --- | --- | --- | --- |
| A | Sign the lease | 2 | (can start now) |
| B | Paint the stall | 3 | A is done |
| C | Order and receive the coffee machine | 8 | A is done |
| D | Build the counter | 4 | B is done |
| E | Wire the power | 3 | D is done |
| F | Install and test the machine | 1 | C **and** E are done |

A picture of tasks joined by "must finish before" arrows is called a **dependency network**. A *dependency* is one of those waiting rules.

```mermaid
flowchart LR
    A["A: Lease<br/>2 days"] --> B["B: Paint<br/>3 days"]
    A --> C["C: Get machine<br/>8 days"]
    B --> D["D: Counter<br/>4 days"]
    D --> E["E: Wiring<br/>3 days"]
    C --> F["F: Install and test<br/>1 day"]
    E --> F
```

> [!question] Entry Prediction  
> The coffee machine is the longest task in the project. Suppose it takes 10 days instead of 8, and everything else goes to plan. How many days later does the stall open: 0, 1 or 2? Write down your answer and your reason.

> [!check]- Answer & Why  
> **0 days.** While the machine is on its way, painting, counter and wiring are happening one after another. That chain takes longer than waiting for the machine, even a machine that is 2 days late.
>
> If you said 2, you may have assumed that any late task delays the project, or that the longest task controls the finish. The method below shows why neither is true.

### Conceptual Why + Worked Example

Assume for now that each duration is exact, and that there are enough people to work on any tasks that are ready at the same time. Day 0 is the moment the project begins.

#### Step 1: Go forward to find the earliest times

For each task, find two numbers:

- **Earliest start (ES):** the soonest it can begin.
- **Earliest finish (EF):** the soonest it can be done.

$$
ES = \text{largest EF among the tasks it waits for (0 if none)}
$$

$$
EF = ES + \text{duration}
$$

**Why the largest?** A task needs *all* of its incoming work. The last one to arrive decides when it can start.

| Task | ES | EF | Reasoning |
| --- | --- | --- | --- |
| A | 0 | 2 | Waits for nothing |
| B | 2 | 5 | Starts when A ends |
| C | 2 | 10 | Also starts when A ends, alongside B |
| D | 5 | 9 | Starts when B ends |
| E | 9 | 12 | Starts when D ends |
| F | **12** | **13** | C is ready at 10, E at 12, so take 12 |

The stall can open at the end of **day 13**.

#### Step 2: Go backward to find the latest times

Now ask how late each task may finish without moving day 13.

- **Latest finish (LF):** the latest a task can end without delaying the project.
- **Latest start (LS):** $LF - \text{duration}$.

$$
LF = \text{smallest LS among the tasks waiting for it (project end if none)}
$$

**Why the smallest?** If several tasks wait for you, you must be done in time for the one that needs you soonest.

| Task | LF | LS | Reasoning |
| --- | --- | --- | --- |
| F | 13 | 12 | Last task, so it uses the project end |
| E | 12 | 9 | Must be done when F has to start |
| D | 9 | 5 | Must be done when E has to start |
| C | 12 | 4 | Must be done when F has to start |
| B | 5 | 2 | Must be done when D has to start |
| A | **2** | 0 | B must start by 2, C by 4, so take 2 |

#### Step 3: Subtract to find slack

**Slack time** is how much a task can slip without moving the end date, if everything else goes to plan.

$$
\text{Slack} = LF - EF
$$

A, B, D, E and F all have slack **0**. C has slack $12 - 10 = 2$.

A **path** is a chain of tasks that follows the arrows from the beginning of the project to the end. The **critical path** is the path with the largest total duration. It sets the end date, and its tasks have zero slack.

| Path | Total days |
| --- | --- |
| A → B → D → E → F | $2+3+4+3+1 = 13$ (critical) |
| A → C → F | $2+8+1 = 11$ |

```mermaid
flowchart LR
    A["A: EF 2<br/>slack 0"] ==> B["B: EF 5<br/>slack 0"]
    A --> C["C: EF 10<br/>slack 2"]
    B ==> D["D: EF 9<br/>slack 0"]
    D ==> E["E: EF 12<br/>slack 0"]
    C --> F["F: EF 13<br/>slack 0"]
    E ==> F
```

*Thick arrows mark the critical path.*

#### Step 4: Test a slip

When **one** task is late and all others go to plan:

$$
\text{Project delay} = \text{slip} - \text{slack, but never below 0}
$$

| What slips | Slack | Project delay |
| --- | --- | --- |
| Machine (C) by 2 days | 2 | 0 |
| Machine (C) by 3 days | 2 | 1 day |
| Painting (B) by 1 day | 0 | 1 day |

This corrects two tempting beliefs:

- **"Any late task delays the project."** C can be 2 days late at no cost to the opening date.
- **"The longest task defines the critical path."** C is the longest at 8 days, yet it is not critical. Compare the totals of whole paths, not single tasks.

It also echoes Speeding Up the Wrong Station. Getting the machine 2 days sooner, on its own, would not bring opening day any closer.

### Faded Example

Your team is moving offices.

| Task | What it is | Days | Waits for |
| --- | --- | --- | --- |
| P | Pack files | 2 | nothing |
| Q | Lay network cables | 5 | nothing |
| R | Move furniture | 1 | P |
| S | Install computers | 2 | Q and R |
| T | Transfer phone lines | 6 | nothing |
| U | Staff move in | 1 | S and T |

```mermaid
flowchart LR
    P["P: 2 days"] --> R["R: 1 day"]
    R --> S["S: 2 days"]
    Q["Q: 5 days"] --> S
    S --> U["U: 1 day"]
    T["T: 6 days"] --> U
```

The first part of the forward pass is done for you.

| Task | ES | EF | LF | Slack |
| --- | --- | --- | --- | --- |
| P | 0 | 2 | ___ | ___ |
| Q | 0 | 5 | ___ | ___ |
| R | 2 | 3 | ___ | ___ |
| T | 0 | 6 | ___ | ___ |
| S | ___ | ___ | ___ | ___ |
| U | ___ | ___ | ___ | ___ |

> [!question] Fill the Gaps
>
> 1. Complete the table.
> 2. Name the critical path.
> 3. The phone transfer (T) takes 3 extra days. How late is the move?

> [!check]- Answer & Why  
> **Forward pass.** S waits for Q (done at 5) and R (done at 3), so ES = 5 and EF = 7. U waits for S (7) and T (6), so ES = 7 and EF = 8.
>
> **Backward pass and slack.** Start at day 8 and work back.
>
| Task | LF | Slack |
| --- | --- | --- |
| U | 8 | 0 |
| S | 7 | 0 |
| T | 7 | 1 |
| Q | 5 | 0 |
| R | 5 | 2 |
| P | 4 | 2 |
>
> **Critical path:** Q → S → U, a total of $5+2+1 = 8$ days. T is the longest single task but has 1 day of slack.
>
> **Slip:** $3 - 1 = 2$ days late, so the move finishes on day 10.

### Boundary Conditions & Failure Modes

**1. Slack can be shared along a chain.** In the office move, P and R each show 2 days of slack. That is *not* 4 days in total. If P slips 2 days, R has no slack left, and one more day lost on R delays the move. After a slip, recalculate.

**2. The critical path can change.** Suppose the stall's counter (D) could be built in 1 day instead of 4. You cut 3 days from a critical task, but the opening moves only from day 13 to day 11. The machine path, at 11 days, is now the critical one. This resembles a shifting bottleneck.

**3. There can be two critical paths.** If two paths tie for longest, shortening only one of them does not move the end date. A task shared by both is different: shortening it can help both.

**4. A missing arrow gives a wrong answer.** If the paint supplier cannot deliver until a permit arrives, and you left the permit out, the arithmetic can be perfect and the date still wrong. Ask of each task: "What must exist before this can start?"

**5. Shared people or machines break an assumption.** If one electrician is needed for two tasks planned at the same time, the arrows alone may give a date that is too early. This basic method does not handle that case.

**6. Durations are treated as known.** The result is the date *if* these numbers hold. It is not a promise that they will.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: Trade-Show Booth
>
| Task | What it is | Days | Waits for |
| --- | --- | --- | --- |
| A | Book the floor space | 3 | nothing |
| B | Build demo software | 7 | nothing |
| C | Print banners | 2 | A |
| D | Rent and receive screens | 6 | A |
| E | Load and test software on screens | 2 | B and D |
| F | Set up booth | 1 | C and E |
>
> Draw the network. Find the earliest finish of every task, the end date, the critical path and the slack of each task. Then give the delay caused by each of these, taken one at a time: (i) B is 2 days late, (ii) D is 1 day late, (iii) C is 8 days late.

> [!check]- Answer & Why
>
| Task | EF | LF | Slack |
| --- | --- | --- | --- |
| A | 3 | 3 | 0 |
| B | 7 | 9 | 2 |
| C | 5 | 11 | 6 |
| D | 9 | 9 | 0 |
| E | 11 | 11 | 0 |
| F | 12 | 12 | 0 |
>
> **End date:** day 12. **Critical path:** A → D → E → F.
>
> E starts at 9, the later of B (7) and D (9).
>
> - **(i)** 0 days, because the slip of 2 fits within B's slack of 2.
> - **(ii)** 1 day, because D has no slack.
> - **(iii)** 2 days, because $8 - 6 = 2$. Even a task with plenty of slack can delay the project if it slips far enough.

> [!question] Transfer: Hospital Discharge  
> To send one patient home:
>
| Task | Hours | Waits for |
| --- | --- | --- |
| X: Doctor's review | 4 | nothing |
| Y: Pharmacy prepares medicines | 5 | X |
| W: Arrange transport | 8 | nothing |
| Z: Final handover | 1 | Y and W |
>
> A manager proposes cutting pharmacy time from 5 hours to 2 and expects the patient to leave 3 hours sooner.
>
> 1. Is the manager right?
> 2. After the pharmacy change, what else could bring the discharge down to 7 hours?

> [!check]- Answer & Why  
> **1. No, the saving is 1 hour.** Before the change, X → Y → Z takes 10 hours and W → Z takes 9. After it, X → Y → Z takes 7 hours, but W → Z still takes 9. The discharge goes from 10 hours to 9, and transport is now on the critical path.
>
> **2.** Cut transport from 8 hours to 6. Both paths then take 7 hours, so both are critical. Another option is to remove the 1-hour handover and cut transport by 1 hour, but removing a needed safety step would not be a sensible fix. Shortening the handover safely would help both paths, because Z is on both.
>
> The manager looked at one task. The end date depends on every path, so recalculate after any proposed change.

### Retention Anchors

**Decision triggers**

| When you hear | Do this |
| --- | --- |
| "This task is late!" | Check its slack before raising the alarm about the end date |
| "Let's speed up the biggest task" | Check that it is on the critical path |
| "We saved days on a critical task" | Recalculate, since another path may now control the date |
| "Everything has some slack" | Check whether tasks in a chain are counting the same slack |

**Invariants**

- Going forward, take the **largest** incoming finish.
- Going backward, take the **smallest** outgoing start.
- The end date equals the total of the longest path.
- For a single slip, the delay is the slip minus the slack, never below zero.

**Common traps**

- Adding up every task in the project, including those that run side by side.
- Picking the longest single task and calling it critical.
- Adding together slack that tasks in a chain share.
- Trusting a result from a network with a missing arrow.

## Good Estimates, Late Finish

## Good Estimates, Late Finish

### Advance Organizer

In *Tasks That Wait on Tasks*, you drew a dependency network, found the critical path (the longest chain, which sets the finish date) and measured slack (how far a task can slip without moving that date). Each task had one fixed duration.

Real tasks do not. This unit asks what happens to the network when durations vary.

| You already know | One-line refresher | This unit adds |
| --- | --- | --- |
| Tasks That Wait on Tasks | A task starts only after the tasks it depends on finish. | What happens where paths join |
| Typical, Spread and How Often | An average alone hides the range and how often each result occurs. | Counting every combination of results |
| Same Average, Longer Line | Irregular work makes longer lines, even when the average is unchanged. | The same trap in project schedules |

**The problem it solves:** every team says its estimate is reasonable, most tasks do finish on time, and the project is still late.

> [!question] Entry Prediction  
> Three teams work side by side. Each has an 8 in 10 chance of finishing by Friday, and one team's luck does not affect another's. Final assembly needs all three.
>
> What is the chance assembly can start on Friday: **about 80%, about 65%, or about 50%?** Commit to an answer before reading on.

> [!check]- Answer & Why  
> **About 50%.** Out of 100 such projects, team 1 is on time in 80. Of those 80, team 2 is also on time in 64. Of those 64, team 3 is also on time in about 51.
>
> Each team is usually on time, but assembly needs all three to be on time *together*.

---

### Intuition to Formalism

#### Concrete: the dinner that waits

Five friends agree that dinner starts when everyone has arrived. Each travels by a separate route. Four arrive early and sit waiting. One is delayed, and that friend alone sets the start time.

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![Four friends wait at a dinner table with one empty chair while the fifth friend is delayed on a separate street.](Attachments/ch06_it02_v1.jpg)
*The table is a merge point: the latest arrival sets the start, however early the others were.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

Here each **friend's route** stands for a path of tasks, the **table** for the place where paths join, and **dinner starting** for the next task starting. The **early guests waiting** show a head start going to waste.

The analogy breaks in two places. Some projects can begin with partial inputs, as friends might start on appetizers. And one evening shows only one outcome, while the chance of starting on time comes from counting many evenings.

#### Concrete: count every outcome

**Task-duration variability** means the same kind of task takes different amounts of time on different occasions.

Suppose a task takes **4 days half the time and 6 days half the time**. Its average is 5 days, so the plan says 5.

A **merge point** is a step that must wait for two or more paths.

```mermaid
flowchart LR
    S([Start]) --> A["Path A: 4 or 6 days"]
    S --> B["Path B: 4 or 6 days"]
    A --> M{"Merge point: wait for the later path"}
    B --> M
    M --> N["Next task"]
```

#### Worked example: two paths merge

**Step 1. List every combination.** The paths are *independent*, meaning one path's result tells you nothing about the other's. With equal chances on each, all four combinations are equally likely.

**Step 2. Take the later finish in each row,** because the next task needs both.

| Path A | Path B | Next task can start after | Ready by day 5? |
| --- | --- | --- | --- |
| 4 | 4 | 4 days | Yes |
| 4 | 6 | 6 days | No |
| 6 | 4 | 6 days | No |
| 6 | 6 | 6 days | No |

**Step 3. Average the results.** $(4 + 6 + 6 + 6) / 4 = 5.5$ days.

**Step 4. Compare with the plan.** Each path averages 5 days, yet the merge averages 5.5. Each path meets day 5 half the time, yet the merge meets it only **1 time in 4**.

No one estimated badly. The delay comes from the shape of the network combined with variability. This is **merge-point delay**.

#### Faded example: your turn

> [!question] Two suppliers, one assembly  
> Each of two independent suppliers delivers in **3 days on 3 orders out of 4**, and in **7 days on 1 order out of 4**. Assembly needs both.
>
> 1. One supplier's average (done for you): $(3+3+3+7)/4 = 4$ days.
> 2. Picture a 4 × 4 grid of 16 equally likely combinations. In how many do **both** take 3 days? ___
> 3. What is the average day assembly can start? ___
> 4. How often can it start by day 3, compared with one supplier alone? ___

> [!check]- Answer & Why  
> 2. $3 \times 3 = 9$ of 16.  
> 3. The other 7 combinations contain at least one 7. So $(9 \times 3 + 7 \times 7)/16 = 76/16 = 4.75$ days, later than either supplier's 4.  
> 4. 9 in 16 (about 56%), compared with 75% for one supplier.
>
> **Why:** a single slow delivery is enough to delay the start, while a fast start needs both deliveries to be fast.

#### Abstract: the invariant rules

The start at a merge is the **latest** of the incoming finish times:

$$
\text{Start} = \max(\text{Finish}_A, \text{Finish}_B, \dots)
$$

For **independent** paths, the chance of being ready on time is the individual chances multiplied:

$$
P(\text{all on time}) = p_A \times p_B \times \dots
$$

| Paths that must all arrive (each 80%) | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Chance of on-time start | 80% | 64% | 51% | 41% | 33% |

---

### First-Principles Mechanism & Misconceptions

#### Why the effect runs one way

At a merge, one late path is enough to move the start. One early path moves nothing unless it was the last one everyone was waiting for. Averaging the paths first throws away this difference.

#### Misconception 1: "Each task is likely on time, so the project is likely on time."

- **Predict:** five paths at 80% each should give a project at about 80%.
- **Refute:** the tally above gives about 33%.
- **Repair:** ask how likely it is that *everything a step needs* is ready together.

#### Misconception 2: "Early finishes cancel out late ones."

They can, but only if the next task starts as soon as the previous one finishes. Now take two tasks **in a row**, each 4 or 6 days, planned at 5 + 5 = 10.

> [!question] Predict first  
> Task 2 is booked to start on day 5. If Task 1 finishes on day 4, the work sits for a day. If Task 1 finishes on day 6, Task 2 starts on day 6. Will the average finish still be 10 days?

> [!check]- Answer & Why  
> **No, it is 10.5 days.** The late result passes to Task 2, but the early result is discarded. See the tally below.

| Task 1 | Task 2 | Finish if passed on | Finish if held to day 5 |
| --- | --- | --- | --- |
| 4 | 4 | 8 | 9 |
| 4 | 6 | 10 | 11 |
| 6 | 4 | 10 | 10 |
| 6 | 6 | 12 | 12 |
| **Average** |  | **10** | **10.5** |
| **Done by day 10** |  | **3 in 4** | **2 in 4** |

This is an **early finish that is not passed on**. It can happen when the next team is booked for a fixed date, when nobody announces the finish, or when the finisher keeps polishing until the due date.

The booked date acts like one more friend at the table:

$$
\text{Next start} = \max(\text{previous finish}, \text{booked date})
$$

#### Does adding time to each task fix it?

Give each task 6 days and book Task 2 for day 6. The finish is now day 10 or day 12, averaging 11. You will always meet day 12, but passing work on immediately *also* always met day 12, and averaged 10. The extra time added a day of waiting and **no protection** for that date. A buffer does not automatically reduce risk; it matters where it sits and whether unused time can move forward.

#### Boundary conditions

| Situation | Effect on merge-point delay |
| --- | --- |
| Durations never vary | None: the latest of 5 and 5 is 5. |
| One path is always the latest (the others have ample slack) | The other paths do not add delay. |
| Several paths are nearly critical | Delay grows, because any of them may end up last. |
| All paths share the same luck (one storm delays everything equally) | They behave more like a single path, so multiplying the chances is wrong. |

The critical path found from average durations is therefore only a starting point. A path with little slack can become the critical one on a bad day.

---

### Contrasting Cases

|  | Case A: app release | Case B: home renovation | Non-example: document approval |
| --- | --- | --- | --- |
| **Situation** | Login, payment and design teams must all finish before testing. | The painter is booked for the 10th. Plastering is done on the 8th. | One reviewer after another, each starting as soon as the draft arrives. |
| **What happens** | Testing waits for the slowest team. | Two early days disappear. | A quick review offsets a slow one. |
| **Diagnosis** | Merge-point delay | Early finish not passed on | Variability alone, with neither effect |
| **Useful fix** | Make the least reliable path steadier. | Make the painter's start movable and give notice as plastering nears completion. | No merge or handoff fix is needed. |

The non-example can still finish late on a particular day. Its delays and savings simply have a fair chance to offset over many runs.

#### A diagnosis routine for a late-project report

| Ask | If yes | Highest-leverage move to test |
| --- | --- | --- |
| Does a late step need several inputs? | Suspect merge-point delay. | Cut variability on the least reliable near-critical path, or remove a dependency that is not really needed. |
| Does work finish early and then sit? | Early finishes are being lost. | Start the next task on completion, not on a calendar date. |
| Is one path short of slack and highly variable? | It can often set the finish. | Start it earlier if possible, and watch it closely. |
| Does a task overrun nearly every time? | The estimate or the work itself has a problem, even without a merge. | Correct the estimate or find what slows the task. |

---

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why can two paths that each average 5 days produce a merge that averages more than 5?

> [!check]- Answer & Why  
> The merge takes the **later** finish every time. A slow result on either path delays the start, while a fast result helps only if the other path is also fast. This needs variability, and it needs paths that can overtake each other.

> [!question] 2. Discrimination  
> Report X: "Packaging was ready early, but the truck was booked for Thursday." Report Y: "The launch waited on whichever of legal, marketing or engineering finished last." Which mechanism is each?

> [!check]- Answer & Why  
> **X is an early finish not passed on:** a fixed booking discards the time gained. **Y is merge-point delay:** several paths must all arrive. X can occur on a single chain, while Y needs paths that join.

> [!question] 3. Novel transfer  
> A hospital patient can leave by noon only when three independent things are ready: doctor sign-off (9 in 10), medicines (8 in 10) and transport (7 in 10). How often does the patient leave by noon? If each could be improved by 10 percentage points at equal cost, which would you choose?

> [!check]- Answer & Why  
> $0.9 \times 0.8 \times 0.7 = 0.504$, or about **50%**.
>
| Improve | New on-time chance |
| --- | --- |
| Doctor to 100% | 56.0% |
| Medicines to 90% | 56.7% |
| Transport to 80% | 57.6% |
>
> Choose **transport**. With independent paths and equal costs, 10 points added to the weakest path is the largest relative gain. Different costs or shared causes of delay could change the choice.

> [!question] 4. Spiral link  
> How is a discarded early finish like the problem in *Same Average, Longer Line*?

> [!check]- Answer & Why  
> In both, **a gain on a good occasion is not available to repay a loss on a bad one.** A server's idle minutes cannot be saved for a later rush. A day gained on a task is lost if the next task cannot use it. An average that lets good and bad results cancel misses this.

---

### Retention Anchors

**Primitives**

- **Task-duration variability:** the same kind of task takes different amounts of time.
- **Merge-point delay:** a joining step waits for the latest incoming path.
- **Early finish not passed on:** time is gained, but the next step does not start sooner.

**Causal edges**

- More independent, uncertain paths into one merge → lower chance of an on-time start.
- Variable paths that can overtake each other → average merge start later than either path's average finish.
- Fixed start dates → earliness is discarded while lateness can still travel downstream.
- Enough slack → some lateness is absorbed before it moves the finish.

**Refuted**

- "Likely tasks make a likely project." All required paths must succeed together.
- "Early cancels late." Not at a merge, and not across a handoff that waits for the calendar.
- "More time on every task means less risk." Unused time that cannot move forward may only add waiting.

## Too Many Things Started

## Too Many Things Started

### Advance Organizer

You are in **Why Projects Run Late**. In *Tasks That Wait on Tasks*, a task could not start until an earlier task finished. Here the wait is different: several projects wait for the **same person**.

The problem this solves is a familiar one: *everyone is busy, and everything is late.*

Two ideas you already have will do most of the work:

- **Counting item-minutes two ways:** you can total waiting time item by item, or by counting how many items are present in each stretch of time, and both totals match.
- **Small batches and pull:** finishing a small amount before taking on more gets results out sooner.

Three terms are new:

| Term | Plain meaning |
| --- | --- |
| **Multitasking** | Keeping several pieces of work open and alternating between them before any is finished |
| **Switching cost** | Time lost when you move to different work: finding files, remembering where you were, getting back into the problem |
| **Stop starting, start finishing** | A rule: finish an open project before opening another |

> [!question] Entry Prediction  
> Mara is a designer. Today she receives three projects, A, B and C. Each needs **12 working days** of her time. Assume switching costs nothing.
>
> - **Plan 1:** finish A, then B, then C.
> - **Plan 2:** start all three right away, rotating A, B, C in 4-day turns.
>
> When does A finish under each plan? Does Plan 2 get C finished any sooner?

> [!check]- Answer & Why  
> A finishes on **day 12** in Plan 1 and **day 28** in Plan 2. C finishes on **day 36** in both.
>
> Mara has 36 days of work either way, so starting C early cannot remove any of it. In Plan 2, days spent on B and C sit between A's turns and push A's finish later.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: follow Mara's calendar

**Worked example 1: switching is free**

1. **One at a time.** A takes days 1–12, B takes days 13–24, C takes days 25–36. Finish days are **12, 24, 36**.
2. **Juggled.** Turns run A, B, C, A, B, C, A, B, C, each 4 days long. Each project needs three turns.
3. **Find each third turn.** A's ends on day 28, B's on day 32, C's on day 36. Finish days are **28, 32, 36**.
4. **Compare.** A is 16 days later, B is 8 days later, and C is unchanged. No project gains.

**Worked example 2: each pick-up costs 1 day**

Now Mara loses 1 day every time she picks up a project different from the one before, including a first start. This figure is an assumption chosen for easy arithmetic.

1. **One at a time.** She picks up a project three times. Each takes $1 + 12 = 13$ days, so finish days are **13, 26, 39**.
2. **Juggled.** Each turn is now 5 days: 1 day reloading, then 4 days of real work.
3. **Count the turns.** Nine turns take $9 \times 5 = 45$ days. A, B and C finish at the ends of turns 7, 8 and 9: days **35, 40, 45**.
4. **Explain the gap.** Juggling loses 9 days to reloading instead of 3. Now even the last project is 6 days later.

#### Representational: the same calendars as pictures

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 345" role="img" aria-label="Four timelines comparing one-at-a-time and juggled schedules (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>One person, three projects, four schedules (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="345" fill="`#ffffff`" />  
<g fill="`#111111`" font-weight="bold">  
<text x="40" y="20">One at a time, free switching</text>  
<text x="40" y="90">Juggled, free switching</text>  
<text x="40" y="160">One at a time, 1-day reload</text>  
<text x="40" y="230">Juggled, 1-day reload</text>  
</g>  
<g stroke="`#333333`" stroke-width="1">  
<g fill="`#9ecae1`"><rect x="40" y="28" width="168" height="26" /><rect x="40" y="98" width="56" height="26" /><rect x="208" y="98" width="56" height="26" /><rect x="376" y="98" width="56" height="26" /><rect x="54" y="168" width="168" height="26" /><rect x="54" y="238" width="56" height="26" /><rect x="264" y="238" width="56" height="26" /><rect x="474" y="238" width="56" height="26" /></g>  
<g fill="`#fdd0a2`"><rect x="208" y="28" width="168" height="26" /><rect x="96" y="98" width="56" height="26" /><rect x="264" y="98" width="56" height="26" /><rect x="432" y="98" width="56" height="26" /><rect x="236" y="168" width="168" height="26" /><rect x="124" y="238" width="56" height="26" /><rect x="334" y="238" width="56" height="26" /><rect x="544" y="238" width="56" height="26" /></g>  
<g fill="`#a1d99b`"><rect x="376" y="28" width="168" height="26" /><rect x="152" y="98" width="56" height="26" /><rect x="320" y="98" width="56" height="26" /><rect x="488" y="98" width="56" height="26" /><rect x="418" y="168" width="168" height="26" /><rect x="194" y="238" width="56" height="26" /><rect x="404" y="238" width="56" height="26" /><rect x="614" y="238" width="56" height="26" /></g>  
<g fill="`#555555`"><rect x="40" y="168" width="14" height="26" /><rect x="222" y="168" width="14" height="26" /><rect x="404" y="168" width="14" height="26" /><rect x="40" y="238" width="14" height="26" /><rect x="110" y="238" width="14" height="26" /><rect x="180" y="238" width="14" height="26" /><rect x="250" y="238" width="14" height="26" /><rect x="320" y="238" width="14" height="26" /><rect x="390" y="238" width="14" height="26" /><rect x="460" y="238" width="14" height="26" /><rect x="530" y="238" width="14" height="26" /><rect x="600" y="238" width="14" height="26" /></g>  
</g>  
<g fill="`#111111`" text-anchor="middle">  
<text x="124" y="46">A</text><text x="292" y="46">B</text><text x="460" y="46">C</text>  
<text x="68" y="116">A</text><text x="124" y="116">B</text><text x="180" y="116">C</text><text x="236" y="116">A</text><text x="292" y="116">B</text><text x="348" y="116">C</text><text x="404" y="116">A</text><text x="460" y="116">B</text><text x="516" y="116">C</text>  
<text x="138" y="186">A</text><text x="320" y="186">B</text><text x="502" y="186">C</text>  
<text x="82" y="256">A</text><text x="152" y="256">B</text><text x="222" y="256">C</text><text x="292" y="256">A</text><text x="362" y="256">B</text><text x="432" y="256">C</text><text x="502" y="256">A</text><text x="572" y="256">B</text><text x="642" y="256">C</text>  
</g>  
<g fill="`#111111`" text-anchor="end">  
<text x="208" y="68">A done: 12</text><text x="376" y="68">B done: 24</text><text x="544" y="68">C done: 36</text>  
<text x="432" y="138">A: 28</text><text x="488" y="138">B: 32</text><text x="544" y="138">C: 36</text>  
<text x="222" y="208">A done: 13</text><text x="404" y="208">B done: 26</text><text x="586" y="208">C done: 39</text>  
<text x="530" y="278">A: 35</text><text x="600" y="278">B: 40</text><text x="670" y="278">C: 45</text>  
</g>  
<path d="M40 292H670M40 288V296M110 288V296M180 288V296M250 288V296M320 288V296M390 288V296M460 288V296M530 288V296M600 288V296M670 288V296" stroke="`#111111`" fill="none" />  
<g fill="`#111111`" text-anchor="middle"><text x="40" y="310">0</text><text x="110" y="310">5</text><text x="180" y="310">10</text><text x="250" y="310">15</text><text x="320" y="310">20</text><text x="390" y="310">25</text><text x="460" y="310">30</text><text x="530" y="310">35</text><text x="600" y="310">40</text><text x="670" y="310">45</text></g>  
<rect x="40" y="322" width="14" height="14" fill="`#555555`" />  
<text x="62" y="334" fill="`#111111`">Day lost reloading. Horizontal axis: working days.</text>  
</svg>

> [!question] Faded example: you finish it  
> Two projects, P and Q, each need **6 days** of work. Each pick-up costs **1 day**.
>
> - One at a time (done for you): P takes $1 + 6 = 7$ days. Q takes another 7. Finish days are 7 and 14.
> - Juggled: turns are 3 days long (1 reload + 2 work), alternating P, Q.
>
> How many turns does each project need? On which days do P and Q finish?

> [!check]- Answer & Why  
> Each needs $6 \div 2 = 3$ turns, so there are 6 turns in the order P, Q, P, Q, P, Q.
>
> P finishes after turn 5, on **day 15**. Q finishes after turn 6, on **day 18**.
>
> Six pick-ups lose 6 days instead of 2. The other source of delay is that Q's turns sit between P's turns.

#### Abstract: the rule that does not depend on Mara

Take one person whose work is the only thing these projects need. When the **$k$-th project** finishes, under *any* schedule, all the work for $k$ projects must already be done:

$$
\text{day of the } k\text{-th finish} \ge \text{total work of those } k \text{ projects} + \text{reload time spent so far}
$$

Working one at a time puts **no unfinished project's work** in front of that finish, and it keeps pick-ups to the minimum. Juggling adds partial work on other projects, plus extra reloads.

So, if you take projects one at a time in the order the juggled plan would have finished them, **none finishes later, and usually most finish sooner**.

### First-Principles Mechanism & Misconceptions

#### Two separate causes of delay

```mermaid
flowchart LR
    S["Open a new project before finishing one"] --> M["Alternate between open projects"]
    M --> I["Other projects' work lands inside each project's time span"]
    M --> P["More pick-ups"]
    P --> L["More days lost reloading"]
    I --> F["Later finish dates"]
    L --> F
```

1. **Splitting time** delays projects even when switching is free. A day spent on B is a day A sits still.
2. **Switching cost** adds work that moves no project forward. Shorter turns mean more pick-ups. With a 1-day reload, 5-day turns lose 20% of Mara's time, and 2-day turns would lose 50%.

Real switching costs vary with the person and the work, so measure or estimate your own. The first cause remains even if your estimate is zero.

#### The same result, counted two ways

Call a project **open** from the day it is requested until the day it is finished. Using the free-switching case:

| Count | One at a time | Juggled |
| --- | --- | --- |
| By project: add the finish days | $12+24+36 = 72$ | $28+32+36 = 96$ |
| By time: open projects × days | $3{\times}12 + 2{\times}12 + 1{\times}12 = 72$ | $3{\times}28 + 2{\times}4 + 1{\times}4 = 96$ |

Juggling keeps all three open for longer, which adds 24 project-days of waiting.

**Little's Law** (WIP = throughput × flow time) shows the same thing for *started* work. Both plans complete 3 projects in 36 days, or $\tfrac{1}{12}$ project per day. One at a time, each takes 12 days from start to finish, with 1 active. Juggled, each takes 28 days, with an average of $\tfrac{28}{12} \approx 2.33$ active.

This is also **The Busy Trap** again: Mara is 100% busy in both plans. Her busyness cannot tell you which one delivers sooner.

#### Misconception: "Start everything early and everything finishes sooner"

> [!question] Predict  
> A manager says, "Mara has five requests. Start all five this week so we get a head start on every one." What happens to the finish dates?

> [!check]- Refute and repair  
> **What is true:** every project *starts* sooner and shows early activity.
>
> **What fails:** starting adds no working time. Mara's days are now split five ways, so earlier projects wait while later ones are begun, and reloads add to the total.
>
> **Repair:** put the five in priority order, work within a limit on active projects, and start the next only when one finishes.

#### Choosing the cap

A **cap on active projects** is a WIP limit applied to projects. A cap of 1 gives the best dates in Mara's examples. A rule such as "every request starts the week it arrives" works against the cap and is a **policy constraint**.

Boundaries to check before applying a cap of 1:

- **Outside waits.** If a project is stalled awaiting a client's reply, working on another is useful. A cap of 2 is a reasonable starting point. Raise it only if she still runs out of workable tasks.
- **Cheap kick-offs.** Sending an order or request that starts a long wait can be worth doing early, because it uses little of her time.
- **Urgent work.** Interrupting for it may be right, but say which finish dates will move.
- **Delivered pieces.** If a small part of a project is useful on its own, finishing and delivering that part counts as finishing something.

### Contrasting Cases

| Case | What is happening | Harmful multitasking? | Better move |
| --- | --- | --- | --- |
| A developer has four features "in progress" and changes between them daily | All four need her attention | **Yes** | Finish one or two before pulling another |
| A home renovator does a few hours each in the kitchen, bathroom and bedroom every week | All rooms stay unusable while each advances slowly | **Yes** | Finish one room, then move on |
| A baker makes frosting while dough rises | The dough progresses without the baker | **No** (non-example) | Keep doing it, and return when the dough is ready |

The test is simple: **does the other work take attention away from something that could move forward right now?**

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can juggling delay projects even when switching is free?

> [!check]- Answer & Why  
> Work on other projects is placed before a given project's finish. That stretches its time span without reducing the work it needs. Switching cost is a second, additional cause.

> [!question] 2. Discrimination  
> Which person is paying for multitasking?
>
> - (a) A painter paints room 2 while room 1's paint dries.
> - (b) A writer alternates between two reports every hour, and both are ready to work on.

> [!check]- Answer & Why  
> **(b).** Each hour on one report holds back the other, and every change requires reloading. In (a), room 1 needs no attention while it dries, so the painter is using an outside wait.

> [!question] 3. Novel transfer  
> A lab analyst receives four reports, each needing 5 days of work. Her lead wants all started now, rotating one day each. Assume switching is free. Give the finish days for both plans and recommend a cap.

> [!check]- Answer & Why  
> **One at a time:** days 5, 10, 15, 20 (average 12.5).
>
> **Rotating:** each report needs five turns. After four full rounds (16 days), the fifth turns finish on days 17, 18, 19, 20 (average 18.5).
>
> **Recommendation:** cap active reports at 1, or 2 if reports often stall on outside information. Three reports arrive sooner with one at a time and the fourth is no later. Any switching cost would favor the cap even more.

> [!question] 4. Spiral link  
> In the P and Q example, someone says, "She was busy the whole time in both plans, so they are equal." Use project-days, counted two ways, to reply.

> [!check]- Answer & Why  
> **By project:** one at a time gives $7+14 = 21$ project-days. Juggled gives $15+18 = 33$.
>
> **By time:** one at a time gives $2{\times}7 + 1{\times}7 = 21$. Juggled gives $2{\times}15 + 1{\times}3 = 33$.
>
> Juggling creates 12 more project-days of open, unfinished work. Being busy measures the person, while finish dates measure what the requesters receive.

### Retention Anchors

**Primitives**

- **Multitasking:** alternating between open work before finishing it
- **Switching cost:** time spent reloading that moves no project forward
- **Stop starting, start finishing:** cap active projects, and finish one before pulling the next

**Causal edges**

- Alternating → other work lands inside each project's span → later finishes
- Alternating more often → more reloads → less working time → later finishes
- Cap on active projects → shorter time from start to finish

**Refuted misconceptions**

- "Starting earlier means finishing earlier." Starting adds no capacity.
- "A fully busy person has a good schedule." Equal busyness can give very different finish dates.

## Shared People and a Shared Buffer

## Shared People and a Shared Buffer

### Advance Organizer

**Where you are:** Chapter 6, *Why Projects Run Late*. You have seen how estimates and too much started work delay projects. Now one person is needed by two parts of the same project.

**What you need first:**

- **Squeeze before you spend:** get more out of the constraint (the thing limiting the whole system) before paying to add more of it.
- **Good estimates, late finish:** where paths merge, the later one sets the start, and time saved early is often not passed on.
- **Too many things started:** switching between jobs costs time and stretches every job.

**Problem solved:** finding what really sets a project's finish date, protecting that date, and knowing when to step in.

We need the **chain** first, then the **safety time**, then the **warning signal**, because you cannot protect or monitor a chain you have not found. All projects and numbers here are invented for teaching.

### The case

You are opening a small shop. Dana is the only electrician, and a **specialist** here means someone whose work nobody else on the team can do.

| Task | Who | Days | Needs first |
| --- | --- | --- | --- |
| A: Wire the counter | Dana | 4 | nothing |
| B: Fit counter equipment | Installer | 6 | A |
| C: Wire the shop sign | Dana | 5 | nothing |
| D: Mount the sign | Sign crew | 2 | C |
| E: Final check | Manager | 2 | B and D |

Each number is a **focused estimate**: a median, with about even odds that the task takes that long or less.

> [!question] Entry Prediction  
> On the task links alone, the critical path is A → B → E, at 12 days. Can the shop really finish in 12 days? Which would you watch more closely, B or D?

> [!check]- Answer & Why  
> No. The earliest finish is 13 days, and D deserves the closer watch. A and C have no task link, but both need Dana, so they cannot happen at the same time.

### Concrete-to-Abstract Model

#### Step 1: Follow Dana

Suppose Dana does A first:

| Task | Starts after day | Ends on day |
| --- | --- | --- |
| A (Dana) | 0 | 4 |
| B | 4 | 10 |
| C (Dana) | 4 | 9 |
| D | 9 | 11 |
| E | 11 | 13 |

If she does C first, A runs from day 5 to 9, B ends on day 15, and E ends on day 17. So A goes first.

```mermaid
flowchart LR
    S(["Start"]) --> A["A: 4 days, Dana"]
    S --> C["C: 5 days, Dana"]
    A --> B["B: 6 days, Installer"]
    C --> D["D: 2 days, Sign crew"]
    B --> E["E: 2 days, Manager"]
    D --> E
    A -. "waits for Dana" .-> C
    classDef chain stroke-width:4px
    class A,C,D,E chain
```

The thick-bordered tasks, **A → C → D → E**, add to $4+5+2+2=13$ days.

#### Step 2: Name the pattern

This is the **resource-constrained chain**, usually called the **critical chain**: the longest chain of waiting once you count both kinds of wait.

- A **task wait**: D needs C's output.
- A **resource wait**: C needs Dana, who is busy with A.

Eliyahu Goldratt's 1997 book *Critical Chain* applied the Theory of Constraints to projects in this way.

Notice the reversal. B was on the critical path, but now has 1 day of slack. D had slack on the task links, but is now on the chain.

> [!question] Checkpoint 1  
> You hire a second installer and B drops from 6 days to 3. What is the new finish day?

> [!check]- Answer & Why  
> Still day 13. B is not on the critical chain, so speeding it up only adds slack. Keeping more people busy or working faster off the chain does not move the finish.

#### Step 3: Where should safety time go?

**Padding** means extra days added to an estimate for safety. Suppose everyone pads:

| Chain task | Focused | Padded | Padding |
| --- | --- | --- | --- |
| A | 4 | 6 | 2 |
| C | 5 | 8 | 3 |
| D | 2 | 4 | 2 |
| E | 2 | 3 | 1 |
| **Total** | **13** | **21** | **8** |

A **pooled project buffer** removes the padding from the individual tasks and puts some of it in one visible block at the end of the chain. One starting rule of thumb in critical chain practice is to keep half of what you removed. Here that is $8 \div 2 = 4$ days, giving a planned finish of $13+4=17$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 150" role="img" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Hidden task padding compared with one pooled buffer</title>  
<text x="0" y="16" fill="currentColor" font-weight="bold">Padding versus pooled buffer (svg_diagram)</text>  
<text x="0" y="55" fill="currentColor">Padded</text>  
<text x="0" y="110" fill="currentColor">Pooled</text>  
<g fill="`#3566b0`" stroke="`#ffffff`">  
<rect x="90" y="35" width="112" height="30" /><rect x="258" y="35" width="140" height="30" /><rect x="482" y="35" width="56" height="30" /><rect x="594" y="35" width="56" height="30" />  
<rect x="90" y="90" width="112" height="30" /><rect x="202" y="90" width="140" height="30" /><rect x="342" y="90" width="56" height="30" /><rect x="398" y="90" width="56" height="30" />  
</g>  
<g fill="`#f0b648`" stroke="`#ffffff`">  
<rect x="202" y="35" width="56" height="30" /><rect x="398" y="35" width="84" height="30" /><rect x="538" y="35" width="56" height="30" /><rect x="650" y="35" width="28" height="30" />  
<rect x="454" y="90" width="112" height="30" />  
</g>  
<g fill="`#ffffff`" text-anchor="middle">  
<text x="146" y="55">A</text><text x="328" y="55">C</text><text x="510" y="55">D</text><text x="622" y="55">E</text>  
<text x="146" y="110">A</text><text x="272" y="110">C</text><text x="370" y="110">D</text><text x="426" y="110">E</text>  
</g>  
<g fill="`#000000`" text-anchor="middle">  
<text x="230" y="55">+2</text><text x="440" y="55">+3</text><text x="566" y="55">+2</text><text x="664" y="55">+1</text>  
<text x="510" y="110">Buffer 4</text>  
</g>  
<g fill="currentColor" text-anchor="middle">  
<text x="678" y="82">day 21</text><text x="454" y="140">day 13</text><text x="566" y="140">day 17</text>  
</g>  
</svg>

#### Why can a smaller shared block work?

Take four tasks. Each is either on its focused time or 2 days over, with equal chance, and one task's result does not affect another's.

| Tasks running over | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Total extra days | 0 | 2 | 4 | 6 | 8 |
| Chances out of 16 | 1 | 4 | 6 | 4 | 1 |

Padding each task by 2 costs 8 days. A shared 6-day buffer is enough in 15 of 16 cases, because all four rarely run over together. A 4-day buffer is enough in only 11 of 16.

So pooling saves time, but **half is a starting choice, not a guarantee**. It also protects less when one cause, such as a shared late delivery, slows several tasks together.

#### Step 4: Read the buffer as a warning

The **buffer consumption signal** compares how much safety you have used with how far along the chain you are.

$$
\text{buffer used}=\frac{\text{forecast finish}-\text{chain length}}{\text{buffer size}}
$$

$$
\text{chain done}=\frac{\text{chain length}-\text{chain work remaining}}{\text{chain length}}
$$

Teams choose their own action limits. This unit uses:

| Buffer used compared with chain done | Signal | Action |
| --- | --- | --- |
| Equal or lower | Green | Carry on |
| Higher by up to 25 percentage points | Yellow | Prepare a recovery plan |
| Higher by more than 25 points | Red | Act now |

Always recalculate the forecast from **every** path. If a side task such as B slips past its slack, it delays E and uses buffer too.

### Worked → Faded Practice + Misconception Repair

#### Worked example: day 6

A finished on day 4. Dana has worked 2 days on C and says it needs **5 more**. B is on track.

1. **Forecast the chain:** C ends on day $6+5=11$, D on day 13, E on day 15. *Why:* the signal looks ahead, so use the latest remaining estimates.
2. **Check the side path:** B ends on day 10, before E can start. *Why:* a side path could now be the later one.
3. **Buffer used:** $(15-13)/4=50\%$. *Why:* the forecast has moved 2 days into 4 days of safety.
4. **Chain done:** remaining work is $5+2+2=9$, so $(13-9)/13\approx31\%$. *Why:* time passed is not the same as work completed.
5. **Decide:** the gap is 19 points, so **yellow**. Prepare a plan, such as having someone else fetch materials and clear the work area for Dana.

> [!question] Faded step: day 9  
> Dana was pulled onto another customer's job. C still needs 4 more days. D and E are unchanged, and B finishes on day 10. Calculate buffer used and chain done, then choose an action.

> [!check]- Answer & Why  
> C ends on day 13, D on day 15, and E on day 17.
>
> Buffer used is $(17-13)/4=100\%$. Remaining work is $4+2+2=8$, so chain done is $(13-8)/13\approx38\%$. The gap is about 62 points: **red**.
>
> First, get Dana back onto C until it is finished and move any non-electrical work off her. This squeezes more from the constraint and stops the switching. If that cannot recover enough, consider paying a second electrician. One more day of slip would miss day 17.
>
> "Dana was slow" would be an incomplete diagnosis. Something else was also claiming her time.

#### Misconception 1: "Padding every task is safest"

Use the 21-day padded plan. Each crew is booked for a set date and does not start early.

| Task | Booked start (after day) | Actual start (after day) | Actual days | Ends on day |
| --- | --- | --- | --- | --- |
| A | 0 | 0 | 3 | 3 |
| C | 6 | 6 | 10 | 16 |
| D | 14 | 16 | 4 | 20 |
| E | 18 | 20 | 3 | 23 |

The work adds to only 20 days, yet the project finishes on day 23, which is **2 days late**. A's early finish was thrown away, while later overruns were passed on. With immediate handoffs, the same work would end on day 20.

A pooled buffer therefore needs early handoffs. People also must not be punished for exceeding a median estimate, which is expected about half the time.

#### Misconception 2: "The dependency diagram shows the constraint"

It shows which outputs are needed first. It may not show **who** must produce them. Here it pointed to B and 12 days; adding Dana revealed a 13-day chain through C and D.

#### Misconception 3: "A bigger buffer is always safer"

A 2-day slip uses 50% of a 4-day buffer, but only 10% of a 20-day buffer. The larger one gives more room, but it also lengthens the plan and can delay your response. This is the familiar risk that buffers hide problems.

The same link applies to protecting a bottleneck: have materials ready and checked before Dana starts, so her limited time is not lost.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can one shared buffer use fewer days than padding every task? Name two conditions that weaken it.

> [!check]- Answer & Why  
> Overruns on separate tasks often do not all happen together, and time saved on one task can offset time lost on another. One shared block covers whichever task needs it.
>
> It weakens when a common cause slows many tasks together, or when early finishes are not passed on. A smaller buffer can still be exceeded even when neither happens.

> [!question] 2. Transfer it  
> A clinic is replacing its booking system. Ravi is the only database specialist.
>
| Task | Who | Focused days | Padded days | Needs first |
| --- | --- | --- | --- | --- |
| P: Design database | Ravi | 3 | 5 | nothing |
| Q: Build screens | Developer | 8 | 10 | P |
| R: Move records | Ravi | 7 | 13 | nothing |
| S: Train staff | Trainer | 2 | 3 | R |
| T: Launch | Lead | 1 | 2 | Q and S |
>
> 1. Find the critical chain.
> 2. Size the buffer using the half rule and give the planned finish.
> 3. At day 8, P finished on day 3, R needs 4 more days, and Q is on track. What is the signal?
> 4. Would a second developer help now?

> [!check]- Answer & Why
>
> 1. Ravi does P first. The chain is **P → R → S → T**, at $3+7+2+1=13$ days. The task links alone suggest P → Q → T, at 12 days, but miss R waiting for Ravi. Doing R first would push the finish to day 19.
> 2. Chain padding is $2+6+1+1=10$. The buffer is 5 days and the planned finish is day 18.
> 3. R ends on day 12, S on day 14, T on day 15. Buffer used is $(15-13)/5=40\%$. Remaining work is $4+2+1=7$, so chain done is $6/13\approx46\%$. The signal is **green**. R is running over, but buffer use is still within this team's limit.
> 4. No. Q ends on day 11, while T waits for S until day 14. Faster screen work would not move the finish. Protect Ravi's time on R.

If you missed question 1 of the transfer, return to **Follow Dana**. If you missed the signal, redo the **day 6** example before continuing.

### Retention Anchors

**Core ideas**

- **Critical chain:** the longest chain of waits for task outputs and shared resources.
- **Pooled project buffer:** visible safety time shared by the chain.
- **Buffer consumption signal:** buffer used compared with chain done.

**Cause and effect**

- Shared specialist → work must queue → the longest chain can change.
- Early finishes not passed on + late finishes passed on → padded plans can still run late.
- Buffer use running ahead of progress → investigate or act at the agreed limit.

**Limits**

- Check all paths again when estimates or staff assignments change.
- A buffer is not a guarantee, especially when many delays share a cause.
- Improve use of the constraint before paying to expand it.

## When the Rescue Makes It Later

## When the Rescue Makes It Later

### Advance Organizer

In **Why Projects Run Late**, you have traced delay to chains of dependent tasks, merge points, multitasking and shared people. This unit covers what happens next: someone notices the project is late and tries to rescue it.

Three common rescues are **adding people**, **working overtime** (hours beyond the normal week) and **cutting corners** (skipping steps such as checks). Each can help. Each can also feed a loop that makes the project later.

**Two refreshers:**

- **Reading Loop Fingerprints on a Graph:** the shape of a graph over time hints at the loop behind it, such as runaway growth, goal-seeking or delayed oscillation.
- **Shared People and a Shared Buffer:** people needed by several tasks can set the longest chain, and use of the shared time buffer warns you that the finish date is in danger.

> [!question] Entry Prediction  
> Four experienced people finish 5 work items each per week. There are 60 items left, so 3 weeks of work. On Monday, the manager adds 4 capable newcomers who don't know this project.
>
> Will the project finish **sooner than, at, or later than** 3 weeks? Write down your answer and one reason.

> [!check]- Answer & Why  
> In the model below, it finishes in about **3.4 weeks, which is later**. The newcomers need teaching before they produce much, and the teachers are the people who were producing. If you said "sooner", check whether you counted what the newcomers *cost* as well as what they add.

---

### Intuition to Formalism (Concreteness Fading)

#### Rescue 1: add people

Two new costs appear when people join.

- **Onboarding** is getting a new person able to do useful work: explaining, showing, answering questions, checking early attempts. It takes time from the experienced people ("veterans").
- **Coordination** is the effort of keeping everyone's work fitting together: meetings, handoffs, "who is changing this part?"

Together, this lost time is called **onboarding and coordination drag**. "Drag" means something that slows you down.

**Worked example.** These numbers are invented to show the mechanism. Assume work flows evenly within each week, and ignore mistakes for now.

| Week | Veterans' output | Newcomers' output | Team total | Why |
| --- | --- | --- | --- | --- |
| 1 | 10 | 0 | **10** | Veterans spend half their time teaching |
| 2 | 12 | 4 | **16** | Newcomers start on easy items |
| 3 | 14 | 8 | **22** | Less teaching is needed |
| 4 | 16 | 12 | **28** | Newcomers are nearly up to speed |
| 5 onward | 16 | 16 | **32** | Teaching ends, coordination cost stays |

Eight people end up producing 32 per week, not 40. The onboarding cost fades. The coordination cost does not.

Now compare **running totals**: all items finished so far.

| End of week | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| No rescue (20 per week) | 20 | 40 | 60 | 80 | 100 | 120 |
| With rescue | 10 | 26 | 48 | 76 | 108 | 140 |
| Rescue ahead or behind | −10 | −14 | −12 | −4 | **+8** | **+20** |

**Read it step by step:**

1. **Weeks 1–2:** the rescue falls further behind, because teaching costs more than newcomers produce.
2. **Weeks 3–4:** the team now beats 20 per week, but it is still repaying the earlier loss.
3. **During week 5:** the rescue catches up, about $4\tfrac{1}{3}$ weeks after it began. This is the **break-even point**.
4. **Decision:** with 60 items left, you finish before break-even, so the rescue hurts (3.4 weeks instead of 3). With 240 items left, it helps (about 9.1 weeks instead of 12).

The same rescue gives opposite results. The difference is **how much work remains**.

#### The structure behind the table

In the diagram, "+" means the two things move in the same direction, and "−" means they move in opposite directions.

```mermaid
flowchart LR
    G["Schedule gap"] -->|"+"| H["People added"]
    H -->|"+ after delay"| N["Newcomer output"]
    N -->|"−"| G
    H -->|"+"| T["Teaching and coordinating"]
    T -->|"−"| V["Veteran output"]
    V -->|"−"| G
```

- **Gap → people → newcomer output → gap** has one "−" link. It is a **balancing loop** that shrinks the gap, but slowly.
- **Gap → people → teaching → veteran output → gap** has two "−" links. It is a **reinforcing loop** that widens the gap, and it starts at once.

The tendency for extra people to delay a late software project is known as **Brooks's law**, after Fred Brooks's book *The Mythical Man-Month* (1975). Treat it as a warning about this loop, not as something that always happens.

#### Your turn: a faded example

> [!question] Complete the calculation  
> Six veterans normally finish 30 items per week. Three newcomers join.
>
| Week | Veterans' total | Each newcomer |
| --- | --- | --- |
| 1 | 21 | 0 |
| 2 | 24 | 2 |
| 3 | 27 | 3 |
| 4 onward | 27 | 5 |
>
> Week 1 is done for you: $21 + (3 \times 0) = 21$.
>
> 1. Find the team totals for weeks 2, 3 and 4.
> 2. When do 90 items finish, with and without the rescue?
> 3. When do 210 items finish, with and without the rescue?

> [!check]- Answer & Why
>
> 1. Week 2: $24 + 6 = 30$. Week 3: $27 + 9 = 36$. Week 4 onward: $27 + 15 = 42$.
> 2. Running totals are 21, 51, 87, 129. For 90 items, 3 remain after week 3, so the finish is $3 + 3/42 \approx 3.1$ weeks. Without the rescue it is $90/30 = 3$ weeks. The rescue is **slightly worse**.
> 3. Totals continue to 171 after week 5. The 39 remaining take $39/42 \approx 0.9$ week, for about **5.9 weeks**. Without the rescue it is $210/30 = 7$ weeks. The rescue **helps**.
>
> **Why:** a higher final weekly rate matters only if enough work remains to repay the early loss.

---

#### Rescue 2: overtime and skipped checks

A **rework cycle** is the path by which work that looked finished returns to be done again.

```mermaid
flowchart LR
    A["To-do pile"] --> B["Being worked"]
    B --> C["Marked done"]
    C -->|"sound"| D["Truly finished"]
    C -->|"flaw found later"| A
```

The feedback delay matters. A flawed item counts as progress today and may return weeks later. A redone item can also be flawed and go around again.

**Worked example.** Return to the four veterans. Normally they work 40 hours each, mark 20 items done per week, and 2 of those are flawed. So 18 are sound.

The manager moves everyone to 50 hours. The expected result is $20 \times 50/40 = 25$ items marked done. Here is what happens in this invented case.

| Weeks on overtime | Marked done per week | Flawed | Sound per week | What changed |
| --- | --- | --- | --- | --- |
| 1–2 | 24 | 4 | **20** | Still fairly fresh, a few more slips |
| 3–4 | 22 | 6 | **16** | Tired: slower and less careful |
| 5–6 | 20 | 6 | **14** | 50 hours now mark done only what 40 did |

| End of week | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Normal: sound total | 18 | 36 | 54 | 72 | 90 | 108 |
| Overtime: sound total | 20 | 40 | 56 | 72 | 86 | **100** |
| Overtime: board shows done | 24 | 48 | 70 | 92 | 112 | **132** |

The "board" is whatever the team uses to count items marked done. To keep the arithmetic simple, the table removes flawed items from the sound total at once, although the team discovers them later.

**Read it step by step:**

1. **Weeks 1–3:** overtime is truly ahead, so the decision looks right.
2. **Week 4:** the lead is gone.
3. **Week 6:** the team has worked 240 extra hours and has 8 *fewer* sound items.
4. **What the manager sees:** the board still shows 132, apparently 12 ahead of the normal 120.

#### The schedule-pressure loop

**Schedule pressure** is the felt need to speed up because the work will not fit in the time left. It drives a fast fix and a slow side effect.

```mermaid
flowchart LR
    G["Schedule gap"] -->|"+"| P["Schedule pressure"]
    P -->|"+"| O["Overtime, skipped checks"]
    O -->|"+ fast"| M["Items marked done"]
    M -->|"−"| G
    O -->|"+ delayed"| F["Fatigue and mistakes"]
    F -->|"−"| M
    F -->|"+"| R["Rework returning"]
    R -->|"+ delayed"| G
```

The **schedule-pressure loop** is really a bundle of loops. The path through "marked done" balances the gap. The paths through fatigue and rework reinforce it.

#### The invariant rule

Once the concrete details are removed, one test remains:

> A rescue helps only if, **before the finish**, the sound work it adds is greater than the sound work it costs.

For overtime, do not look at hours alone:

$$
\text{sound items} = \text{hours} \times \text{items marked done per hour} \times \text{share that is sound}
$$

Overtime raises the first term. Over time it can lower the other two.

---

### First-Principles Mechanism & Misconceptions

**Why rescues mislead.** Their timing is lopsided.

- With new people, the **cost comes first** and the benefit later.
- With overtime or skipped checks, the **benefit comes first** and the cost later.

The first can make a manager give up too soon, or add still more people and restart the teaching cost. The second can make a manager keep going too long, because the early numbers look good.

Both also press on a **constraint**, the thing limiting the whole system. Teaching uses veterans' time. Long weeks use up people's rest and attention. Skipping a check saves minutes now but can send hours of work back through the same busy people.

#### Misconception 1: "Adding people to a late project always pulls it in"

- **Predict:** twice the people, so about half the time.
- **Refute:** the 60-item project went from 3 weeks to 3.4.
- **Repair:** ask whether the remaining work extends far enough past break-even to matter. Also ask what the newcomers will take from the constraint.

#### Misconception 2: "Overtime gives output in proportion to hours"

- **Predict:** 25% more hours gives 25% more finished work.
- **Refute:** over six weeks, 25% more hours produced 100 sound items instead of 108.
- **Repair:** count sound work, not hours or items merely marked done. Then track what happens to it over several weeks.

#### Boundary conditions

The opposite claim, that rescues always fail, is also wrong.

| Condition | Effect |
| --- | --- |
| Newcomers already know the work | Break-even comes sooner |
| Tasks can be done independently | Coordination drag is smaller |
| Much work remains | More time to repay the early loss |
| New people take work that needs little teaching | Veterans are better protected |
| Overtime is brief and followed by rest | Fatigue has less time to build |
| Delay comes from waiting on one outside event | Extra effort elsewhere may not move the date |

Real break-even points and fatigue effects vary greatly between jobs. Estimate them from your own team's results rather than copying the numbers here.

---

### Contrasting Cases

|  | A: Stuffing event packets | B: Repairing tangled software | C: One late night | Non-example: waiting for a permit |
| --- | --- | --- | --- | --- |
| Situation | 5,000 packets, simple steps | 2 weeks left, knowledge held by 3 people | A rested team must ship a finished order tonight | Building cannot start without approval |
| Rescue | Add people | Add people | 3 extra hours, checks kept | Add people or overtime |
| Cost | Minutes of teaching | Days of teaching | Some tiredness, short-lived | Extra cost with no earlier approval |
| Likely result | **Helps** | **Hurts** | **Helps** | **No change to start date** |
| Why | Payback is fast | Finish arrives before payback | Benefit arrives before fatigue builds | Capacity is not what limits the date |

The last column is not a failed rescue loop. It is a **misplaced fix**: the date depends on a task that extra team effort cannot speed up.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain why adding people can look worse before it looks better, while overtime can look better before it looks worse.

> [!check]- Answer & Why  
> New people create teaching costs immediately, while their output grows later. Overtime adds hours immediately, while fatigue and returning rework appear later. In both cases, an early reading can mislead because the loops act at different speeds.

> [!question] 2. Discrimination  
> A team has 2 weeks of work left. Which proposal is more likely to help?
>
> - **A:** add someone who worked on this same project last month, to do a separate set of tasks.
> - **B:** add five capable people from another field, all of whom need training from the current team.

> [!check]- Answer & Why  
> **A.** That person needs little teaching and takes separable work, so break-even is likely to come before the finish. **B** draws heavily on the current team and adds coordination. Capability in general is not the same as knowledge of *this* work.

> [!question] 3. Novel transfer  
> An office receives 95 new applications a week. Before the rescue, staff marked 100 done and 5 came back as flawed. Five weeks ago it began mandatory overtime and dropped a final check. Staff now mark 120 done, but 35 come back each week.
>
> Treat returned applications as rejoining the open pile. Diagnose the constraint, the delay, the driver of the problem and the best first fix.

> [!check]- Answer & Why  
> **The numbers:** net closing was $100 - 5 = 95$, matching arrivals, so the pile was steady. It is now $120 - 35 = 85$, so the pile grows by 10 a week.
>
> - **Constraint:** staff capacity to complete applications *soundly*.
> - **Delay:** flawed applications return after being counted as done.
> - **Driver:** schedule pressure feeding the rework cycle, probably through fatigue, the dropped check or both. These figures cannot separate the two.
> - **Best first fix:** restore the check and stop sustained overtime. Then track returns and net closings.
>
> **Why:** pushing for more "done" marks can feed more work back to the constraint. Older flawed applications may keep returning for a while, so improvement may not be immediate. Check that the restored step does not itself become a new bottleneck.

> [!question] 4. Spiral link: amplifying loops and the slow shower  
> A manager sees gains in week 1 of overtime. In week 5, progress slips, so she orders even longer hours. Explain this using a balancing loop, a reinforcing loop and feedback delay.

> [!check]- Answer & Why  
> She relies on the fast **balancing** loop: more hours, more items marked done, smaller gap. Meanwhile a **reinforcing** loop builds: pressure, fatigue, rework, a bigger gap and more pressure.
>
> As with the slow shower, she acts before the earlier action's full effect has arrived. Turning up the hours again adds to trouble that is already on its way.

---

### Retention Anchors

**Primitives**

- **Onboarding and coordination drag:** time lost to teaching newcomers and keeping people's work aligned.
- **Rework cycle:** work marked done returns to the to-do pile because it is flawed.
- **Schedule-pressure loop:** a schedule gap drives a rush that can both close and widen the gap.

**Causal edges**

- More newcomers → more teaching → less veteran output, at first.
- More newcomers → more coordination → drag that can persist.
- More pressure → more overtime or skipped checks → more items marked done, quickly.
- Sustained overtime or skipped checks → more flawed work → rework, later.

**Refuted misconceptions**

- More people do **not** guarantee an earlier finish.
- More hours do **not** guarantee proportionally more sound work.
- More items marked done do **not** guarantee a smaller remaining pile.

**Question to carry forward:** *Before this project finishes, will the rescue return more sound work than it takes away?*

## Chapter 6 Synthesis: Why Projects Run Late

A project's finish date depends on **which work waits on what**, including waits for people. Variation can push that chain later, and both the way work is run and the way it is rescued can add delay.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    DEP["Tasks wait on task outputs"] --> CP["Critical path and slack"]
    SHARE["Shared people make work queue"] --> CC["Critical chain"]
    CP -->|"add resource waits"| CC

    WIP["Too many things started"] --> MT["Multitasking and switching"]
    MT --> LATE["Later task finishes"]

    VAR["Task durations vary"] --> MERGE["Merge steps wait for the latest input"]
    FIXED["Fixed start dates"] --> LOST["Early finishes are not passed on"]
    MERGE --> LATE
    LOST --> LATE

    LATE -->|"on the chain, uses up"| BUF["Pooled project buffer"]
    CC -->|"is protected by"| BUF
    BUF --> SIG["Buffer used compared with chain done"]
    SIG -->|"ahead of progress"| ACT["Investigate and choose a response"]

    ACT --> CAP["Cap active work and protect the constraint"]
    CAP -->|"reduces"| MT

    ACT --> ADD["Add people"]
    ACT --> PUSH["Add pressure"]
    ADD --> DRAG["Onboarding and coordination drag"]
    PUSH --> FAST["More output in the short run"]
    PUSH --> SKIP["Sustained overtime or skipped checks"]
    SKIP --> REWORK["Rework"]
    DRAG --> LATE
    REWORK --> LATE
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if you mix them up |
| --- | --- | --- | --- |
| **Critical path** vs **critical chain** | Only task outputs create waits | Shared people or equipment also create waits | You trust slack that a queue has already taken away |
| **Slack** vs **project buffer** | Asking how far one task can slip without moving the end date | Protecting the promised date against delays along the chain | You treat spare time on a side path as safety for the whole project |
| **Merge-point delay** vs **early finish not passed on** | A step needs several inputs and waits for the last | A step could start early but waits for its calendar date | You fix the handoff rule and expect the merge risk to vanish |
| **Padding each task** vs **pooling a buffer** | A specific task has a known need for more time, so fix its estimate | General uncertainty is shared across the chain | Safety time gets hidden and used up locally |
| **Multitasking** vs **parallel work** | One person alternates between unfinished tasks | Different people progress independent tasks at once | You either ban useful parallel work or overload one person |
| **Switching cost** vs **onboarding and coordination drag** | Time is lost because one person changes tasks | Time is lost because people must teach and align with each other | You cap projects when the real load is training, or the reverse |
| **More output** vs **more sound work** | Counting items marked done | Counting items that will not come back as rework | A rush looks successful until the flaws return |

### Interleaved Practice Set

> [!question] Problem 1: The hidden queue  
> A project has two paths that both feed a 2-day **Integrate** step:
>
> - Path 1: **Design** (Dana, 3 days), then **Build** (Eli, 5 days)
> - Path 2: **Data setup** (Dana, 4 days), then **Scripts** (Fay, 2 days)
>
> Eli also does Integrate. Dana can do only one task at a time and does Design first.
>
> 1. When does the project finish?
> 2. Data setup now takes 5 days. A teammate says, "That path had 2 days of slack, so we're fine." Are they right?

> [!check]- Answer & Why  
> **1. Day 11.** Design runs from day 0 to 3 and Build from 3 to 8. Data setup waits for Dana, running from 3 to 7, and Scripts runs from 7 to 9. Integrate runs from 9 to 11.
>
> The critical chain is **Design → Data setup → Scripts → Integrate**. The link from Design to Data setup exists only because Dana is shared.
>
> **2. No. The finish moves to day 12.** Data setup now ends on day 8, Scripts on day 10, and Integrate on day 12. The 2 days of slack came from a plan that ignored Dana's queue (that plan showed a day 10 finish).

> [!question] Problem 2: Three good odds  
> Three independent paths must all finish before system testing can start. Each has an 80% chance of being ready on time.
>
> 1. What is the chance testing starts on time?
> 2. The manager adds padding to every task and gives each one a fixed start date. What is the weakness?
> 3. Later, 30% of the critical chain is done and 70% of the project buffer is used. What should happen?

> [!check]- Answer & Why  
> **1. About 51%.** All three must succeed: 0.8 × 0.8 × 0.8 = 0.512.
>
> **2.** Padding may absorb some lateness, but fixed start dates throw away early finishes. Late finishes can still travel downstream. A visible shared buffer, with early work handed on as soon as the next person can take it, uses safety time better.
>
> **3. Investigate now**, and act if the agreed limit has been reached. Buffer use is running far ahead of progress. Find out what is delaying the chain before choosing a remedy.

> [!question] Problem 3: Everyone gets a start  
> Sam has three projects, P, Q and R, each needing 6 days of focused work. A second team is waiting for P. Sam could finish them one at a time (P, Q, R), or rotate P, Q, R, one day each. Ignore switching cost.
>
> When does each project finish under each plan, and why does it matter to the second team?

> [!check]- Answer & Why
>
| Plan | P | Q | R |
| --- | --- | --- | --- |
| One at a time | Day 6 | Day 12 | Day 18 |
| Daily rotation | Day 16 | Day 17 | Day 18 |
>
> Rotation makes P and Q much later and does not finish R any sooner. The second team gets P on day 16 instead of day 6. If their work is waiting on it and has less than 10 days of slack, their finish can move too. Real switching cost would make rotation worse.

> [!question] Problem 4: Help for the specialist  
> Rosa is the only database specialist, and her tasks are on the critical chain. The project is behind. The manager wants to add two newcomers, whom Rosa would train, and require weekend work for everyone.
>
> What would you check, and what would you try first?

> [!check]- Answer & Why  
> **Check** whether the newcomers can return more sound work *before the finish* than they cost in Rosa's time and team coordination. Also check whether weekend work is likely to create rework.
>
> **Try first** to protect Rosa's time: cap her active work, remove interruptions, and give non-specialist tasks to people who can already do them. Rosa is the constraint, so training that takes her away from chain work can move the finish later.
>
> Adding people is not always wrong. It has a better case when the work is separable, training is light, and enough time remains.

### Novel Transfer Challenge

> [!question] The museum opening  
> A museum exhibit opens at the end of **day 20**. Two paths feed a 2-day **Installation**:
>
> - **Conserve objects** (Mara, 6 days), then **Mount objects** (technician, 4 days)
> - **Check loaned items** (Mara, 4 days), then **Build cases** (carpenter, 3 days)
>
> Mara is the only conservator and does conservation first. The team's plan finishes on day 15, leaving a 5-day project buffer.
>
> Conservation actually takes 8 days. The worried director proposes:
>
> - Mara should alternate between the loan checks and work for next year's exhibit.
> - Two new volunteers should join, trained by Mara.
> - Loan checks should be shortened by skipping some inspections.
>
> What is the new forecast, how serious is the buffer signal, and what would you advise?

> [!check]- Answer & Why  
> **Forecast: day 17.** Loan checks run from day 8 to 12, cases from 12 to 15, and Installation from 15 to 17. Mounting finishes on day 12, so it has 3 days of slack before Installation.
>
> **Buffer signal:** 2 of 5 days are used, or **40%**. Conservation was 6 of the 15 planned chain days, so **40%** of the chain is done. Buffer use is level with progress. Keep watching and prepare a response, but this alone does not justify a drastic rescue.
>
> **Advice on each proposal:**
>
> - **Alternating:** reject it for now. Next year's work would sit inside the loan-check span and delay the cases and Installation.
> - **Volunteers:** be cautious. Teaching them uses Mara's time, which is on the chain. They help only if they can take on useful work with little training or supervision.
> - **Skipping inspections:** reject it. It risks damage or missed problems, followed by rework.
>
> **Do this instead:** keep Mara on the loan checks, move any non-specialist paperwork to someone else, and have the carpenter ready to start as soon as the checks are done. Update the forecast after each handoff.
>
> **The connecting idea:** find the real chain, compare the delay with the buffer, then ask whether a proposed rescue helps the constraint or takes time from it.


# Defects: From Escape to Prevention

## One Wrong Label, Five Price Tags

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

## Yield Through Many Steps

## Yield Through Many Steps

### Advance Organizer

**Goal.** By the end, you can work out how many items get through a whole process without needing a fix, and how much bottleneck capacity the fixes use up.

**What you need first:**

- **Long-run fraction:** "90% pass" means that over many items, about 90 of every 100 pass.
- **Defect escape (previous unit):** A defect that gets past the step where it was made tends to cost more the further it travels.
- **Protecting the bottleneck (Chapter 2):** An hour lost at the slowest-capacity step is an hour lost for the whole system.

**One warm-up skill: a share of a share.** Start with 100 cookies. Baking goes well for 90% of them, leaving 90 good ones. Icing goes well for 90% *of those 90*, leaving 81. The second percentage applies only to what is left, not to the original 100.

**When to use this procedure:** work passes through several steps in a row, and any step can produce something that must be redone or thrown away.

All scenarios and numbers in this unit are invented for practice.

> [!question] Entry Prediction  
> A process has 10 steps. At each step, 98% of items come out right on the first try. You follow 1,000 items. About how many get through all 10 steps without a single problem: 980, 900, or 820?

> [!check]- Answer & Why  
> **About 817, so 820 is closest.**
>
> Each step loses 2% of the items that are still problem-free when they reach it:
>
| After step | Still problem-free |
| --- | --- |
| 1 | 980 |
| 2 | 960.4 |
| 3 | 941.2 |
| 5 | 903.9 |
| 10 | 817.1 |
>
> The answer 980 describes **one** step, not ten. Small losses stack up because every step gets a new chance to spoil an item. (Decimals are fine here, since these are long-run averages.)

### Conceptual Why + Worked Example

#### Stage 1: Follow 1,000 mugs

A shop makes custom mugs in three steps: **print** the design, **heat-press** it onto the mug, then **pack** it.

| Step | Problem-free mugs arriving | Share done right first time | Problem-free mugs leaving |
| --- | --- | --- | --- |
| Print | 1,000 | 90% | 900 |
| Press | 900 | 80% | 720 |
| Pack | 720 | 95% | 684 |

Now we can name what you just did.

- **First-pass yield** is the share of items that a single step gets right on the first try, with no redo. For the press, it is 80%.
- **Compounded yield** is the share of items that get through *every* step right on the first try. Here it is 684 out of 1,000, or 68.4%.

The table is repeated multiplication:

$$
0.90 \times 0.80 \times 0.95 = 0.684
$$

**Why multiply instead of average?** The average of the three yields is about 88%. That answers "how good is a typical step?" It does not answer "how many mugs made it through all of them?"

> [!question] Checkpoint  
> A process has two steps, with first-pass yields of 50% and 90%. Out of 200 items, how many get through both with no redo? Explain why you do not take 90% of 200 at the second step.

> [!check]- Answer & Why  
> **90 items.** The first step leaves $200 \times 0.50 = 100$ problem-free. The second leaves $100 \times 0.90 = 90$.
>
> We are counting items with a clean record. The 100 items that already needed a fix cannot become "right first time" again, so the second percentage applies only to the other 100.

#### Stage 2: Where did the other 316 mugs go?

Suppose every failed mug is redone at the same step, and the redo always works. (A redo may use a fresh blank mug; we are tracking the order.) The shop then ships **1,000 good mugs out of 1,000**. The shipping count looks perfect.

Yet only 684 were right the first time. The other 316 went through at least one fix.

A **hidden rework loop** is this path where a failed item is redone and sent onward, so a count of good finished items never shows it.

```mermaid
flowchart LR
    A["1,000 orders"] --> P["Print<br/>90 per hour"]
    P --> H["Press<br/>60 per hour<br/>BOTTLENECK"]
    H --> K["Pack<br/>100 per hour"]
    K --> G["1,000 good mugs"]
    P -. "100 redos" .-> P
    H -. "200 redos" .-> H
    K -. "50 redos" .-> K
```

There are 350 redos but only 316 affected mugs, because some mugs needed a fix at more than one step.

#### Stage 3: What the loop costs

The capacities in the diagram count **attempts** per hour. A redo is an extra attempt.

| Step | Attempts for 1,000 good mugs | Attempts per good mug | Good mugs per hour |
| --- | --- | --- | --- |
| Print | 1,100 | 1.10 | $90 \div 1.10 = 81.8$ |
| Press | 1,200 | 1.20 | $60 \div 1.20 = 50$ |
| Pack | 1,050 | 1.05 | $100 \div 1.05 = 95.2$ |

**Step by step, with reasons:**

1. **Count attempts at each step**, because redos take time even though they add no extra mug.
2. **Divide capacity by attempts per good mug**, to turn "attempts per hour" into "good mugs per hour."
3. **Take the smallest result**, because the bottleneck sets the system's pace. The system makes 50 good mugs per hour.

Without press redos, the press could finish 60 per hour. Rework removes 10 mugs per hour, or **80 mugs in an 8-hour day**.

The press can be busy 100% of the time while one sixth of its attempts are redos. "Busy" does not mean "producing extra good output."

**Which fix raises output?**

- Making printing perfect leaves output at **50 per hour**, since the press is still the limit. It can still save ink and labor.
- Raising press yield from 80% to 90% gives $60 \div 1.10 = 54.5$ per hour.

### Faded Example

An office processes applications in three steps. Every failure is redone at the same step, and the redo works.

| Step | Capacity (attempts per hour) | First-pass yield | Problem-free, from 1,000 | Attempts per good item | Good items per hour |
| --- | --- | --- | --- | --- | --- |
| Enter data | 40 | 90% | 900 | 1.10 | 36.4 |
| Review | 30 | 75% | ? | ? | ? |
| Mail | 50 | 96% | ? | ? | ? |

> [!question] Fill the gaps  
> Complete the table. Then state the compounded yield, the system's good output per hour, and the output lost to rework at the bottleneck.

> [!check]- Answer & Why
>
| Step | Problem-free | Attempts per good item | Good items per hour |
| --- | --- | --- | --- |
| Review | $900 \times 0.75 = 675$ | 1.25 | $30 \div 1.25 = 24$ |
| Mail | $675 \times 0.96 = 648$ | 1.04 | $50 \div 1.04 = 48.1$ |
>
> - **Compounded yield: 64.8%**, the share with no redo anywhere.
> - **System output: 24 per hour**, set by review, the smallest of the three rates.
> - **Lost: 6 per hour**, since review could finish 30 with no redos.
>
> Compounded yield describes the whole path. Output depends on capacity *and* redo load at each step, so you need both calculations.

### Boundary Conditions & Failure Modes

**1. A redo can fail too.** Suppose each press attempt, including a redo, works 80% of the time. For 1,000 mugs you get 200 redos, then 40 repeat redos, then 8, and so on. The total approaches 1,250 attempts:

$$
\text{attempts per good item} = \frac{1}{\text{yield}} = \frac{1}{0.80} = 1.25
$$

The press now finishes $60 \div 1.25 = 48$ good mugs per hour.

**2. Failures may pile up on the same items.** Take 100 items and two steps that each fail 10. If the *same* 10 fail both times, 90 are problem-free, not 81. Multiplying is right only if each step's percentage holds for the items that are still problem-free when they arrive.

**3. Late discovery can load the bottleneck.** Suppose the 100 print flaws are noticed only *after* pressing. Those mugs must be reprinted **and pressed again**. If the extra pressing works, press attempts rise from 1,200 to 1,300, and output falls to $60 \div 1.3 = 46.2$ per hour. Checking prints before the press protects its time.

**4. Scrap is not rework.** If failed mugs are thrown away, you must start more. Finishing 1,000 good mugs takes about $1{,}000 \div 0.684 = 1{,}462$ starts. The press must make $1{,}000 \div (0.80 \times 0.95) \approx 1{,}316$ attempts, including mugs later spoiled in packing.

**5. Extra starts are not a cure.** Starting spare mugs can cover a shortfall in the count, but it adds no press minutes. A pile of spares can also make the loss easier to ignore.

**6. Yield does not tell you the cause.** An 80% press yield shows where redos happen and how often. It does not show that the operator is at fault. The cause could lie in materials, settings, instructions or something else, and it needs investigating.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A bicycle line has four steps. Failures are redone at the same step, and redos work.
>
| Step | Capacity (attempts per hour) | First-pass yield |
| --- | --- | --- |
| Frame | 25 | 95% |
| Wheels | 20 | 85% |
| Brakes | 30 | 90% |
| Final adjust | 24 | 100% |
>
> 1. Out of 1,000 bikes, how many need no redo?
> 2. What is the good output per hour?
> 3. You can make one change: raise brake yield to 99%, **or** raise wheel yield to 90%. Which raises output?

> [!check]- Answer & Why
>
> 1. $1{,}000 \times 0.95 \times 0.85 \times 0.90 \times 1.00 \approx 727$ bikes.
> 2. The rates are: frame $25 \div 1.05 = 23.8$, wheels $20 \div 1.15 = 17.4$, brakes $30 \div 1.10 = 27.3$, final $24$. **Output is 17.4 per hour**, limited by wheels.
> 3. **Improve the wheels.** Output rises to $20 \div 1.10 = 18.2$ per hour. Improving brakes leaves it at 17.4.
>
> The brake change gives the *higher* compounded yield (about 80%, against 77% for the wheel change) but no extra output. A better overall yield and a faster system are different goals, so check where the redo time lands.

> [!question] Transfer: the claims office  
> A manager reports that 99% of finished insurance claims pass the final audit, yet the pile of waiting claims keeps growing.
>
> - 36 claims arrive per day.
> - One assessor can do 40 assessments per day.
> - 25% of claims arrive at the assessor with an intake error. The assessor spends a full assessment finding it, sends the claim back, and later assesses it again. The second assessment succeeds.
> - Intake staff have spare time and could catch all these errors before the assessor sees them.
>
> Why is the pile growing, and how fast? What would you change? If 60 claims are already waiting when the change takes effect, how long will clearing them take?

> [!check]- Answer & Why  
> **The hidden loop overloads the assessor.** Each claim needs 1.25 assessments, so 36 claims need 45 assessments per day against a capacity of 40.
>
> The assessor can finish only $40 \div 1.25 = 32$ claims per day. The backlog grows by $36 - 32 = 4$ claims per day.
>
> **The 99% figure** describes claims after all the fixing. The first-pass yield at intake is only 75%.
>
> **Change:** check claims at intake, before assessment. Each claim then needs one assessment, leaving spare capacity of $40 - 36 = 4$ per day.
>
> **Clearing time:** $60 \div 4 = 15$ working days.
>
> Telling the assessor to stay busier would not help if the assessor is already fully loaded. Removing the repeat assessments frees real capacity.

### Retention Anchors

**Decision triggers**

- "Each step is above 90%, so we're fine" → multiply along the whole path.
- "Everything ships correct, but we're behind" → look for redo loops.
- "Which defect should we fix first for more output?" → find the redos using bottleneck time.

**Invariants** (under the conditions above)

- Compounded yield can never be higher than the lowest first-pass yield.
- A redo uses capacity without adding another finished item.
- Good output is set by the smallest "good items per hour" across the steps.

**Common error traps**

| Trap | Correction |
| --- | --- |
| Averaging step yields | Multiply them, checking that the percentages apply to problem-free arrivals. |
| "Ten steps at 98% give about 98%" | They give about 82%. |
| "It was fixed, so it cost nothing" | Count the extra attempts and where they happen. |
| Reading final quality as first-pass yield | Ask how many items needed no redo. |

**One sentence to keep:** follow 1,000 items to see who gets through clean, then count the extra attempts to see what the fixes cost.

## Normal Wobble or Real Change?

## Normal Wobble or Real Change?

### Advance Organizer

**Position:** Chapter 7 of 9, *Defects: From Escape to Prevention*, Unit 37 of 44.

**Refreshers**

- **Yield through many steps:** small defect rates at each step multiply into a much lower chance that an item passes every step correctly the first time.
- **Pictures of change over time:** a time-series graph shows level by height and change per step by steepness.

**Problem solved:** defect numbers move every day. You need to know whether a movement calls for investigating **that event**, changing **the whole process**, or doing nothing.

> [!question] Entry Prediction  
> A machine fills bags with a target of 500 g. Its output wobbles by a few grams for no single identifiable reason. After **every** bag, an operator moves the dial to cancel that bag's miss (3 g heavy, so turn down 3 g).
>
> Compared with leaving the dial alone, will the bag weights be **less spread**, **equally spread**, or **more spread**? Write down your reason.

> [!check]- Answer & Why  
> **More spread.** The wobble that made the last bag heavy does not carry over to the next bag. The dial change does carry over. The next bag therefore gets its own new wobble **plus** a correction aimed at a wobble that has already gone.

---

### Concrete-to-Abstract Model

#### 1. Concrete: the same wobbles, two policies

Each bag gets a random **wobble**: the combined effect of many small things such as grain size, vibration and air movement. Both policies below receive identical wobbles.

| Bag | Wobble (g) | Hands off: weight | Adjust: dial offset before fill | Adjust: weight |
| --- | --- | --- | --- | --- |
| 1 | +3 | 503 | 0 | 503 |
| 2 | −2 | 498 | −3 | 495 |
| 3 | +1 | 501 | +2 | 503 |
| 4 | −3 | 497 | −1 | 496 |
| 5 | +2 | 502 | +3 | 505 |
| 6 | 0 | 500 | −2 | 498 |
| 7 | −1 | 499 | 0 | 499 |
| 8 | +3 | 503 | +1 | 504 |
| **Range** |  | **497 to 503 = 6 g** |  | **495 to 505 = 10 g** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" style="width:100%;height:auto">  
<title>Hands-off versus adjust-every-bag weights (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="14" fill="currentColor">Same wobbles, two policies (svg_diagram)</text>  
<line x1="60" y1="150" x2="610" y2="150" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" />  
<text x="50" y="62" text-anchor="end" font-size="12" fill="currentColor">505 g</text>  
<text x="50" y="154" text-anchor="end" font-size="12" fill="currentColor">500 g</text>  
<text x="50" y="246" text-anchor="end" font-size="12" fill="currentColor">495 g</text>  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="70,95 145,187 220,132 295,205 370,113 445,150 520,168 595,95" />  
<polyline fill="none" stroke="`#d9730d`" stroke-width="2.5" stroke-dasharray="7 4" points="70,95 145,242 220,95 295,223 370,58 445,187 520,168 595,77" />  
<text x="70" y="270" text-anchor="middle" font-size="12" fill="currentColor">Bag 1</text>  
<text x="595" y="270" text-anchor="middle" font-size="12" fill="currentColor">Bag 8</text>  
<line x1="180" y1="288" x2="215" y2="288" stroke="currentColor" stroke-width="2.5" />  
<text x="222" y="292" font-size="12" fill="currentColor">Hands off</text>  
<line x1="340" y1="288" x2="375" y2="288" stroke="`#d9730d`" stroke-width="2.5" stroke-dasharray="7 4" />  
<text x="382" y="292" font-size="12" fill="currentColor">Adjust every bag</text>  
</svg>

Some adjusted bags land close to target (bags 6 and 7), which can make the policy *feel* effective. Across all eight bags, the average miss rises from about 1.9 g to 3.4 g.

#### 2. Representational: why it happens

Let $w_t$ be the wobble on bag $t$, and $m_t$ its miss from 500 g. Full correction sets the next dial offset to exactly $-w_t$, so:

$$
m_{t+1} = w_{t+1} - w_t
$$

Every adjusted miss contains **two** wobbles. If each wobble lies between −3 and +3 g:

| Policy | Possible miss | Width |
| --- | --- | --- |
| Hands off | −3 to +3 g | 6 g |
| Full correction | −6 to +6 g | 12 g |

The possible range doubles. For independent wobbles, the usual statistical measure of spread (standard deviation, a kind of typical miss) grows by about 1.41 times.

**Two earlier ideas apply:**

- **Slow shower:** correcting from old information misses the present condition. Here the correction targets a wobble that no longer exists.
- **Same average, longer line:** an on-target average can hide harmful spread. More bags fall outside acceptable weight, and any rework arrives less evenly.

> [!check]- Faded step: bags 9 and 10  
> **Try first.** After bag 8 weighs 504 g, the adjusting operator corrects again. The next wobbles are −2 g and +3 g. Find both weights under both policies.
>
> **Answer & Why**
>
> - Hands off: 498 g and 503 g.
> - Adjusted: bag 9 is $500 + (-2 - 3) = 495$ g. Bag 10 is $500 + (3 - (-2)) = 505$ g.
>
> Wobbles that change direction turn the previous correction into an added error.

#### 3. Abstract: the invariant

| New term | Meaning | Response |
| --- | --- | --- |
| **Run chart** | A measure plotted in time order with its median drawn across it | Look for patterns |
| **Common-cause variation** | Wobble produced by the everyday mix of influences built into the process | To improve it, change the process |
| **Special-cause variation** | A change from something outside that everyday mix | Find what happened at that time |
| **Tampering** | Adjusting a steady process in response to individual common-cause readings | Stop |

A **signal** is a pattern that would be unlikely from everyday wobble alone. This unit uses three common run-chart rules:

| Signal | Rule |
| --- | --- |
| **Shift** | 6 or more consecutive points on one side of the median. Skip points exactly on it; they neither count nor break the sequence. |
| **Trend** | 5 or more consecutive points all rising, or all falling. Count equal neighbors once. |
| **Striking point** | One value blatantly unlike the rest. This is a judgment call. |

For a steady process with independent readings, a particular set of 6 non-median points has about a $2 \times (1/2)^6 = 1/32$ chance of all landing on one side. That is uncommon, but not impossible.

```mermaid
flowchart TD
    A["Plot in time order and draw the median"] --> B{"Shift, trend or striking point?"}
    B -- "Yes" --> C["Special cause: investigate that time"]
    C --> D["Remove a harmful cause or keep a helpful one"]
    D --> H["Keep plotting"]
    B -- "No" --> E{"Is the usual level good enough?"}
    E -- "No" --> F["Redesign the process for every item"]
    E -- "Yes" --> G["Do not adjust to single points"]
    F --> H
    G --> H
```

**Steady does not mean good.** A process can produce too many defects very consistently.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the day 7 spike

A packing desk labels about 200 parcels daily. The goal is no more than 2 mislabeled parcels per day (1%).

| Day | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mislabeled | 7 | 5 | 6 | 9 | 8 | 4 | **11** | 6 | 5 | 7 | 8 | 6 | 9 | 5 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 285" role="img" style="width:100%;height:auto">  
<title>Run chart of mislabeled parcels (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="14" fill="currentColor">Mislabeled parcels per day (svg_diagram)</text>  
<line x1="45" y1="250" x2="620" y2="250" stroke="currentColor" stroke-width="1" />  
<line x1="45" y1="40" x2="45" y2="250" stroke="currentColor" stroke-width="1" />  
<text x="38" y="254" text-anchor="end" font-size="12" fill="currentColor">0</text>  
<text x="38" y="179" text-anchor="end" font-size="12" fill="currentColor">5</text>  
<text x="38" y="104" text-anchor="end" font-size="12" fill="currentColor">10</text>  
<line x1="45" y1="152.5" x2="620" y2="152.5" stroke="`#d9730d`" stroke-width="2" stroke-dasharray="7 4" />  
<text x="618" y="145" text-anchor="end" font-size="12" fill="currentColor">median 6.5</text>  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="60,145 102,175 144,160 186,115 228,130 270,190 312,85 354,160 396,175 438,145 480,130 522,160 564,115 606,175" />  
<circle cx="312" cy="85" r="5" fill="currentColor" />  
<text x="312" y="74" text-anchor="middle" font-size="12" fill="currentColor">day 7: 11</text>  
<text x="60" y="270" text-anchor="middle" font-size="12" fill="currentColor">Day 1</text>  
<text x="606" y="270" text-anchor="middle" font-size="12" fill="currentColor">Day 14</text>  
</svg>

| Step | Result | Why this step |
| --- | --- | --- |
| 1. Check comparability | About 200 parcels daily | If volume varied much, plot the percentage so busy days do not look worse merely for being busy. |
| 2. Find the median | Middle two sorted values are 6 and 7, so 6.5 | One extreme day has little pull on a median. |
| 3. Check for a shift | Longest one-side sequence is 2 | No sustained change in level. |
| 4. Check for a trend | Longest rise or fall covers 3 points | No sustained movement. |
| 5. Check striking points | 11 is highest, but close enough to the other highs of 9 | Highest is not automatically unusual: every chart has a highest point. |
| 6. Judge the level | Median 6.5 is 3.25%, above the 1% goal | The process is steady but not good enough. |

**Decision:** redesign how labeling is done. For example, if labels are picked from a pre-printed stack, try printing each one at the bench when its parcel is scanned. Then keep plotting against the old median. A shift of 6 or more points below it would be evidence of a real change. Special causes can be helpful.

> [!check]- Faded step: a later two weeks  
> **Try first.** Daily counts are **6, 4, 7, 5, 8, 4, 6, 5, 9, 10, 8, 11, 9, 10**. Daily volume is unchanged and the median is 7.5. Identify any signal, when it starts and what to do.
>
> **Answer & Why**  
> Days 9 to 14 are six consecutive points above 7.5: a **shift**. The individual values go up and down, so this is not a trend.
>
> Investigate what became different around day 9, such as label stock, software, order mix or working method. One higher day could be wobble. A sustained group is evidence that the level changed. The chart shows **when to look**, not **what caused it**.

#### Misconception repair

**"Every spike has its own cause to chase."**  
Every reading has physical causes, but not necessarily a *special* one. Day 7 may simply be a day when several ordinary influences lined up. If you search that day, you will find something that happened, because something always does. Changing the process around that coincidence, or blaming whoever was on shift, leaves the everyday level untouched and may add new variation.

**"Correcting after each bad reading reduces variation."**  
When wobbles are independent and the process is steady, correcting the last miss widens the spread. Smaller, partial corrections widen it less, but still widen it. Adjustment can be appropriate when the error **persists**, such as a tool that steadily drifts or a setting that has actually moved. Establish that pattern first.

---

### Exit Check (Production & Transfer)

> [!question] A. Explain the mechanism  
> A supervisor says, "Fixing each miss immediately must be better than waiting. Delay is bad." Explain causally why this fails for a steady process with independent wobble.

> [!check]- Answer & Why  
> The last miss came from a wobble that will not carry into the next item. The correction, however, remains in the setting and affects the next item. That item receives a new wobble minus the old one, so two sources of variation combine.
>
> Acting quickly does not help when the thing being corrected has already disappeared.

> [!question] B. Apply it to a help desk  
> The percentage of support tickets reopened each week, with similar ticket volume, is:
>
> **4, 6, 5, 3, 5, 4, 31, 5, 6, 4, 3, 5**
>
> The goal is below 2%. The manager proposes adding an approval step after any week above 5%, and removing it after any week below 5%.
>
> What should be investigated, what should be redesigned, and what should happen to the proposal?

> [!check]- Answer & Why
>
> - **Median:** 5%. The average is 6.75%, pulled above 11 of the 12 weeks by one value.
> - **Investigate week 7:** 31% is a striking point. Find what was different then, such as a release, outage or change in how tickets were recorded.
> - **Redesign the usual process:** the other weeks range from 3% to 6% and show no shift or trend. Their level still misses the goal. Removing week 7's cause alone would not be expected to fix it.
> - **Reject the toggle rule:** it changes the process in response to single readings, including ordinary wobble. That is tampering, and it also makes later readings harder to interpret. The approval step could also become a waiting line.

---

### Retention Anchors

**Core primitives**

- **Run chart:** time order plus median.
- **Common cause:** the process's usual wobble.
- **Special cause:** a distinct change, harmful or helpful.
- **Tampering:** treating usual wobble as a special event.

**Causal edges**

- Signal → investigate that period.
- No signal + poor level → change the process.
- No signal + acceptable level → do not react to individual points.
- Full correction of independent wobble → old wobble enters the next result → wider spread.

**Boundary conditions**

- Use at least about 10 points; more gives a better picture.
- Rule thresholds are conventions and differ among references.
- A signal can be a false alarm, especially on long charts. No signal does not prove nothing changed.
- A signal does not identify its cause.
- When testing a change, extend the earlier median forward instead of immediately recalculating it.
- A serious defect still needs containment (protecting the customer from the bad item), even if its frequency is ordinary wobble. Fixing that item is different from adjusting the process.

## Past 'Someone Made a Mistake'

## Past 'Someone Made a Mistake'

### Advance Organizer

A customer orders a 2 m charging cable and receives a 1 m cable. The warehouse report says:

> **Cause:** Picker error (Sam). **Action:** Sam retrained.

The report is short, confident and probably not enough. A **picker** is the person who takes items off the shelves to fill an order.

**Goal:** given a report that blames a person, you will extend it into the conditions that made the mistake likely and let it reach the customer.

**What you already have:**

- **Normal wobble or real change:** some ups and downs are ordinary variation (common cause), and others signal that something has changed (special cause).
- **Loops:** a reinforcing loop amplifies a change, while a balancing loop pushes back against it.

**When this procedure applies:** an unwanted result has happened, a defect has **escaped** (passed the point where it should have been caught), and the explanation on offer is "somebody slipped".

> [!question] Entry Prediction  
> Sam is retrained and is now very careful. Next month brings another big sales promotion. What do you expect to happen to wrong-item shipments, and why?

> [!check]- Answer & Why  
> Expect them to rise again, possibly with a different picker's name on the report. Retraining changed one person's knowledge, and nothing in the story says Sam lacked knowledge. The shelves, the deadline and the checking steps are unchanged, so the next rush meets the same setup.

### Conceptual Why + Worked Example

#### First, what an escape costs

| Where the wrong cable is caught | What it takes to put right |
| --- | --- |
| At the shelf | 10 seconds to swap it |
| At the packing table | 3 minutes to reopen and fetch |
| By the customer | About $18 in shipping and handling, plus a new order in the queue |

These figures, like the others in this example, are illustrative. The last row matters twice: it costs money, and it adds work to the same people who were already rushed.

#### Why the mistake is a starting point

Sam's wrong pick is the **trigger**, the last action before things went wrong. Behind it are **latent system conditions**: weaknesses built into the setup that sit quietly, often for months, until a busy day or an ordinary slip exposes them. "Latent" means present but not yet showing.

To find them, use a **branching why-chain**. Ask "why?" repeatedly, and at each step also ask "what else had to be true?" The second question creates the branches.

#### Step 1: Check what kind of problem this is

A run chart (the weekly count plotted over time) shows 2 or 3 wrong items a week for months, then 12 in promotion week. That jump suggests a special cause, so ask what changed.

#### Step 2: State the event without a name

"A customer received a 1 m cable instead of a 2 m cable."

*Why:* starting with "Sam picked wrong" already points every later question at Sam.

#### Step 3: Branch

An escape needs two things: the error **happens**, and nothing **catches** it. Follow both.

```mermaid
flowchart TD
    E["Wrong cable reaches customer"] --> P["Wrong cable picked"]
    E --> C["Wrong pick not caught"]
    P --> P1["1 m and 2 m bins side by side, similar labels"]
    P --> P2["Picker hurrying through a backlog"]
    C --> S["Scan skipped"]
    C --> K["Packer did not notice"]
    S --> S1["Order can be closed without a scan"]
    S --> S2["Truck deadline, scan takes 12 seconds"]
    S --> S3["Pickers scored on orders per hour only"]
    K --> K1["Packing slip shows a code, not the length"]
```

Read downward: each lower box helps explain the box above it.

#### Step 4: See why the rush mattered

With scanning, Sam can pick 60 orders an hour (60 seconds each). From 14:00 to 16:00, orders arrive at 90 an hour, so a backlog of $30 \times 2 = 60$ builds up. From 16:00 to 17:00, another 40 arrive, and the truck leaves at 17:00.

| 16:00 to 17:00 | Pick capacity | Orders left when truck leaves |
| --- | --- | --- |
| Scanning | 60 per hour | $60 + 40 - 60 = 40$ |
| Skipping the 12-second scan | 75 per hour | $60 + 40 - 75 = 25$ |

Skipping the scan really does get 15 more orders onto the truck. You saw earlier that a system running at or above capacity has no room to recover. Here that pressure makes a shortcut look sensible to a reasonable person.

It also feeds a reinforcing loop:

```mermaid
flowchart LR
    A["Time pressure"] -->|"more"| B["Skipped scans"]
    B -->|"more"| C["Escaped errors"]
    C -->|"more"| D["Replacement orders"]
    D -->|"more"| F["Queue backlog"]
    F -->|"more"| A
```

This is also why scoring pickers on orders per hour misleads. It can raise one station's speed while lowering the number of **correct** orders the whole warehouse completes, because wrong ones come back as extra work.

#### Step 5: Look at the defenses as layers

**Layered defenses** are several separate chances to stop an error: here, the shelf layout, then the scan, then the packer's look. Each layer has gaps. James Reason's well-known "Swiss cheese" model pictures them as slices with holes.

<!-- tapestry-visual:start id=ch07.it04.v1 -->
![Three slices with holes in a row. One arrow passes through holes labeled look-alike bins, skipped check and rush to reach the customer, while other arrows are stopped by a later slice.](Attachments/ch07_it04_v1.webp)
*Shelf layout, scan and packing check: the error escapes only where all three gaps align.*
<!-- tapestry-visual:end id=ch07.it04.v1 -->

In the picture, a slice is a defense, a hole is a weakness, and the arrow is one error. The picture breaks down in one important way: real holes do not stay still or keep their size. One condition, such as rush, can widen holes in **every** slice at once.

Suppose a completed scan always catches a wrong item. Then the chance that an order goes out wrong is:

$$
\text{wrong pick} \times \text{scan skipped} \times \text{packer misses it}
$$

| Day | Wrong pick | Scan skipped | Packer misses | Escapes per 10,000 orders |
| --- | --- | --- | --- | --- |
| Calm | 0.01 | 0.05 | 0.50 | 2.5 |
| Rush | 0.03 | 0.40 | 0.80 | 96 |

Wrong picks tripled, but escapes rose about 38 times, because all three layers weakened together. With 10,000 orders in a week and one tenth of them in rush conditions, you would expect about 12 escapes, matching the jump on the run chart.

> [!question] Quick check  
> On rush days, suppose scan skipping returns to 0.05 and nothing else changes. How many escapes per 10,000 rush orders remain?

> [!check]- Answer & Why  
> $0.03 \times 0.05 \times 0.80 = 0.0012$, or **12 per 10,000**. That is far better than 96 but still almost five times the calm figure of 2.5. Repairing one layer helps a great deal, while the other two remain weakened by the rush.

#### Step 6: Check for missing branches

A **cause-category map**, often called a **fishbone** because of its shape, sorts possible causes into families. It was popularized by Kaoru Ishikawa. Four families serve well here: **design, workload, information and incentives**. An empty family is a prompt to look again.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 340" role="img" aria-label="Fishbone cause-category map of the wrong cable (svg_diagram)" style="width:100%;height:auto;font-family:sans-serif;font-size:13px">  
 <title>Fishbone cause-category map of the wrong cable (svg_diagram)</title>  
 <g stroke="currentColor" stroke-width="2" fill="none">  
 <line x1="60" y1="170" x2="520" y2="170" />  
 <line x1="180" y1="48" x2="250" y2="170" />  
 <line x1="380" y1="48" x2="450" y2="170" />  
 <line x1="180" y1="292" x2="250" y2="170" />  
 <line x1="380" y1="292" x2="450" y2="170" />  
 <rect x="520" y="140" width="190" height="60" rx="6" />  
 <rect x="130" y="20" width="100" height="28" rx="4" />  
 <rect x="330" y="20" width="100" height="28" rx="4" />  
 <rect x="130" y="292" width="100" height="28" rx="4" />  
 <rect x="330" y="292" width="100" height="28" rx="4" />  
 </g>  
 <g fill="currentColor" text-anchor="middle" font-weight="bold">  
 <text x="615" y="166">Wrong cable</text>  
 <text x="615" y="185">reaches customer</text>  
 <text x="180" y="39">Design</text>  
 <text x="380" y="39">Workload</text>  
 <text x="180" y="311">Information</text>  
 <text x="380" y="311">Incentives</text>  
 </g>  
 <g fill="currentColor" text-anchor="end">  
 <text x="192" y="89">Look-alike adjacent bins</text>  
 <text x="216" y="129">Order closes unscanned</text>  
 <text x="392" y="89">Order backlog</text>  
 <text x="416" y="129">Truck deadline</text>  
 <text x="216" y="219">Slip hides cable length</text>  
 <text x="192" y="259">Pickers never see returns</text>  
 <text x="416" y="219">Scored on orders/hour</text>  
 <text x="392" y="259">Errors not in score</text>  
 </g>  
</svg>

The map turned up one condition the tree missed: returns go to another team, so pickers never hear which errors escaped. That is a missing feedback path.

#### Step 7: Run the removal test

For each condition, ask: **"If only this were removed, would this escape still be likely?"**

| Change imagined | Would it still be likely? | Verdict |
| --- | --- | --- |
| Replace Sam with another picker | Yes, same shelves and rush | Sam is not the explanation |
| Separate the look-alike bins | Much less likely | Contributing cause |
| Order cannot close without a scan | No, the scan catches it | Contributing cause |
| Slip shows "2 m" in large type | Less likely | Contributing cause |
| Spread the promotion orders out | Much less likely | Contributing cause |

Several changes pass the test, so **this incident does not have exactly one root cause**. A better report reads:

> A wrong cable escaped during a promotion rush. Look-alike bins made a wrong pick likely. An optional scan, a speed-only score and a truck deadline encouraged skipping the check. The packing slip made the error hard to see.

### Faded Example

A print shop reprints 500 flyers. The report says: "Designer sent the old file."

**Facts gathered:**

1. The client changed the event date by chat message, and nobody added it to the job ticket (the order sheet).
2. The designer saved the change as `flyer_final2.pdf`, beside `flyer_final.pdf`.
3. The designer had four jobs open at once.
4. The proof step (client approves a sample) was skipped.
5. The team bonus counts jobs shipped the same day.
6. The press operator sees only the file and the job ticket.

The first branch is partly done. Fill in the blanks.

| Branch | Why? | Family |
| --- | --- | --- |
| Old file chosen | Two nearly identical file names | Design |
| Old file chosen | (a) ______ | (b) ______ |
| Not caught at proof | Proof skipped, because (c) ______ | (d) ______ |
| Not caught at press | (e) ______ | Information |

> [!question] Complete (a) to (e). Then apply the removal test to "replace the designer" and to "printing cannot start without client approval".

> [!check]- Answer & Why
>
> - **(a) and (b):** the designer was switching between four jobs, which is **workload**. Switching makes it easier to lose track of which version is current.
> - **(c) and (d):** skipping it helped ship the same day, which earns the bonus. That is an **incentive**.
> - **(e):** the job ticket did not record the new date, so the operator had nothing to compare the file against.
> - **Replace the designer:** another designer faces the same file names, load and bonus, so the error remains likely.
> - **Require approval before printing:** the client would probably see the old date and stop the job. This addresses the catching side.
>
> A complete answer keeps both sides. Requiring approval does nothing to stop the wrong file being chosen, and a client can also miss a date.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| One defect within ordinary wobble | You invent a special story and tamper | Study many cases together and improve the shared process |
| Two causes, each enough on its own | Removing either one alone seems useless | Also test removing them together |
| Endless "why?" | You arrive at "people are imperfect" or "the economy" | Stop at conditions someone can actually change |
| Looking back afterward | The right choice seems obvious | List what the person could see at the time |
| Filled-in fishbone | Possibilities are treated as proven causes | Mark which are supported by facts and which are unchecked |
| Deliberate or reckless acts | "The system did it" excuses everything | Handle personal responsibility separately, and still ask what let the act through |
| Layers that depend on each other | Multiplying calm-day chances understates risk | Look for a shared condition, such as rush |

**Adding protection is not automatically safer.** A second checker can lead each person to rely on the other. A large pile of picked but unpacked orders gives more slack, but errors are then discovered later and many may be made before anyone notices. An extra time-consuming check at an already overloaded step can lengthen the queue and encourage more shortcuts.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: unassisted  
> A support report says: "Agent clicked Refund twice. Customer paid twice. Agent warned."
>
> Facts: the screen can show nothing for 20 seconds after a click. The system accepts an identical second refund. The queue was three times normal after a billing fault. Agents are ranked by tickets closed per hour. Only supervisors can see pending refunds.
>
> Build at least three branches, give each a family, apply the removal test to two of them, and say what is wrong with "agent warned".

> [!check]- Answer & Why  
> **Branches:**
>
> - No response on screen for 20 seconds, so a second click seemed needed (design and information).
> - The system accepts duplicates, so nothing catches the second click (design).
> - Pending refunds are hidden from agents (information).
> - A tripled queue (workload) and a tickets-per-hour ranking (incentive) discourage waiting and checking.
>
> **Removal tests:** if identical refunds were rejected, this double payment would not have happened. If the screen showed "refund pending" at once, the second click would be much less likely. Both pass, so there are several contributing causes.
>
> **Why the warning falls short:** it leaves every condition in place. The next agent facing a silent screen and a long queue is likely to click again. You may recognize the retry pattern: no reply leads to a repeat request, which adds load.

> [!question] Problem 2: transfer  
> A report does not reach a client on Friday. The report blames the intern for mistyping the address. You find that the attachment was also over the email system's size limit, so it would have been rejected even with the right address. A manager says, "Fixing the size limit wouldn't have helped, so the address is the only root cause." Respond.

> [!check]- Answer & Why  
> The manager applied the removal test one cause at a time to two causes that were **each enough on their own** to block delivery. Fix only the address and the size limit still blocks it. Fix only the size and the address still blocks it. By the manager's logic, neither one would count, including the address.
>
> Remove both and the report arrives, so both are real causes. Then continue each branch. Why could a mistyped address go out unnoticed? Why was the size limit unknown until send time? Why was it being sent so close to the deadline? The intern's typing is only where the first branch begins.

### Retention Anchors

**Decision triggers**

- A report ends in a person's name, "careless" or "retrain": extend the chain.
- You have a single straight line of whys: ask "what else had to be true?"
- A defect reached the customer: ask both **why it happened** and **why it was not caught**.

**Invariants**

- Design, workload, information and incentives each get a look.
- Test a cause by imagining it removed, and test blame by imagining a different person in the same setup.
- A shared condition can weaken several defenses at once.

**Error traps**

| Trap | Correction |
| --- | --- |
| "The root cause is human error." | The error is where the questions start. |
| "Every incident has one root cause." | Several conditions often combine. |
| "Keeping everyone maximally busy gets the most done." | Rushed work that comes back consumes capacity. |
| "More checks or buffers always lower risk." | Ask what they add to delay, workload and reliance on others. |

## Fixes That Hold

## Fixes That Hold

### Advance Organizer

You can already trace a defect past "someone made a mistake" to the conditions in the system that allowed it. This unit answers the next question: **which change will keep it from coming back?**

Two quick refreshers:

- **Past "Someone Made a Mistake":** a why-chain should continue beyond the person to the conditions that made the slip easy.
- **Naming the waste:** rework and unnecessary processing use time without giving the customer anything extra.

You will meet three ideas: the **fix-strength ladder** (a ranking of fixes), **mistake-proofing** (designing the work so errors are blocked or caught at once) and **stop-and-signal** (raising a problem the moment it appears).

> [!question] Entry Prediction  
> A packer types each customer's address into a label printer. There are 400 parcels a day, and 2 in every 100 labels have a typing error. The manager can choose one of these:
>
> - **A.** A 30-minute retraining session
> - **B.** A large "CHECK THE ADDRESS" sign
> - **C.** A pop-up warning when postcode and city do not match, with a "Print anyway" button
> - **D.** Scanning a barcode on the order slip, so the label prints straight from the order record
>
> Which leaves the fewest typing errors after two months? Could a different choice still look very good in week one? Commit to an answer.

> [!check]- Answer & Why  
> **D** leaves the fewest, because nobody types the address, so a typing error has no place to happen.
>
> **A** can look excellent in week one, since everyone has just been reminded and is paying attention. The work itself has not changed, so the errors can creep back.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the packing desk

Today the desk sends out $400 \times 0.02 = 8$ wrong labels a day. The manager runs a retraining session. These illustrative figures show what can happen next:

| Time | Before | Week 1 | Week 2 | Week 4 | Week 6 | Week 8 |
| --- | --- | --- | --- | --- | --- | --- |
| Wrong labels per day | 8.0 | 2.0 | 3.2 | 5.2 | 6.4 | 7.2 |

A report written in week 1 would call this a success. The time series through week 8 shows the level climbing most of the way back.

#### Representational: where each fix acts

```mermaid
flowchart LR
    O["Address typed by hand"] --> S["Typing slip"]
    S --> L["Wrong label printed"]
    L --> X["Parcel escapes to wrong address"]
    E["Eliminate: scan to print"] -.->|removes the typing step| O
    R["Remind or retrain"] -.->|makes slips rarer for a while| S
    D["Detect: warning pop-up"] -.->|flags it, can be ignored| L
    F["Force: printing blocked"] -.->|cannot continue| L
```

Arranged from strongest to weakest, these form the **fix-strength ladder**:

| Rung | Type of fix | What it asks of the person | At the packing desk |
| --- | --- | --- | --- |
| 4 (strongest) | **Eliminate** the step or the chance of error | Nothing for this error, since the step is gone | Scan to print |
| 3 | **Force**: the wrong action cannot be completed (a *forcing function*) | Correct it before work can continue | Printer refuses a mismatched postcode |
| 2 | **Detect**: flag the error right away | Notice the flag and act on it | Pop-up with "Print anyway" |
| 1 (weakest) | **Remind or retrain** | Remember, every single time | Training, sign |

Rungs 2 to 4 are forms of **mistake-proofing**, also called *poka-yoke* (a Japanese term for avoiding slips, popularised by the engineer Shigeo Shingo). Other sources split the ladder into more or fewer rungs, but the direction is the same.

#### Abstract: the rule

> **Choose the highest rung that is feasible. A fix is stronger when it depends less on someone remembering, noticing and choosing correctly in the moment.**

*Feasible* means you can afford and build it, and it still lets legitimate work get done.

For counting, use:

$$
\text{errors getting through per day} = N \times p \times (1 - c)
$$

- $N$: chances for the error per day
- $p$: long-run fraction of chances where the slip happens
- $c$: fraction of slips stopped before they leave the step

Reminders try to lower $p$. Detection and forcing raise $c$. Elimination removes the chance itself, so that kind of error drops to zero.

#### Worked Example: choosing the address fix

**Step 1. Name the error and the condition behind it.** The error is a mistyped address. Asking "why" leads past "the packer was careless" to "an address already held in the order record is typed again by hand."  
*Why this matters:* the fix should act on that condition. The retyping is also unnecessary processing.

**Step 2. Estimate each option.** Suppose the postcode check can spot 60 in 100 typing errors, and packers click "Print anyway" on 1 in 4 flags. The pop-up then stops $0.60 \times 0.75 = 0.45$ of slips.

| Option | $p$ | $c$ | Typing errors getting through per day |
| --- | --- | --- | --- |
| Today | 0.02 | 0 | 8.0 |
| Retrain, week 1 | 0.005 | 0 | 2.0 |
| Retrain, week 8 | 0.018 | 0 | 7.2 |
| Warning pop-up | 0.02 | 0.45 | 4.4 |
| Printing blocked | 0.02 | 0.60 | 3.2 |
| Scan to print | no typing | not needed | 0 |

*Why this matters:* blocking beats warning only because it cannot be clicked past. Both miss the errors the postcode check cannot see.

**Step 3. Test feasibility.** The orders are already digital, so scanning needs a barcode on each slip and a scanner. If orders arrived as handwritten notes, elimination might be out of reach, and blocking would be the next candidate.

**Step 4. Choose, and state what remains.** Choose scan to print. It does not fix an address the customer entered wrongly, or a correct label stuck on the wrong parcel. Those have different causes and need their own fixes.

#### Faded Example: the missing washer

> [!question] Complete steps 3 to 5  
> Workers pack 200 hardware kits a day and forget the washer in 3 of every 100.
>
> - **Step 1 (done).** Today: $200 \times 0.03 = 6$ incomplete kits a day.
> - **Step 2 (done).** A scale beeps at a wrong weight. It spots 90 in 100 missing washers, but workers ignore 1 beep in 10. So $c = 0.9 \times 0.9 = 0.81$, and $6 \times 0.19 = 1.14$ get through.
> - **Step 3.** A gate holds the bag until the weight is right and cannot be overridden. How many get through?
> - **Step 4.** A supplier offers a bolt with the washer permanently attached. Which rung is this?
> - **Step 5.** Which do you choose, and what would change your choice?

> [!check]- Answer & Why  
> **Step 3:** $6 \times (1 - 0.9) = 0.6$ a day. The gate removes the option to ignore the signal.
>
> **Step 4:** Eliminate. There is no separate washer to forget.
>
> **Step 5:** Choose the attached washer if its price, supply and fit are acceptable. If not, choose the gate. The ladder asks for the strongest *feasible* fix.

---

### First-Principles Mechanism & Misconceptions

#### Why the lowest rung fades

A retraining session changes what is in people's heads. It leaves the task, the tools and the time pressure as they were. Attention drifts, busy periods arrive, new staff join, and a sign seen every day stops being noticed. A scanner keeps doing its job through all of these, as long as it works and is used.

> [!question] Predict  
> "We retrained everyone and put up a sign, so the error is fixed for good." Under what conditions would you expect it to return?

> [!check]- Refute & Repair  
> **Refute:** At the desk, errors fell from 8 to 2 and climbed back to 7.2. The condition that produced slips, hand typing, never left.
>
> **Repair:** Treat reminders as a temporary layer while you build a stronger one. Retraining is a sound fix when the cause really is that people *do not know how*, for example after a new procedure. Even then, ask what the next new hire will see.

#### Stop-and-signal (andon)

**Stop-and-signal**, or *andon* (from the Japanese word for a lantern), means that anyone, or a machine, who detects a problem raises a visible signal at once. Help comes to that spot. If the problem cannot be solved in time, the work stops.

In Toyota's well-known version, pulling a cord calls a team leader. The line stops only if the problem is not solved before the work reaches a set position.

```mermaid
flowchart TD
    P["Problem seen at a station"] --> S["Signal: cord, button or light"]
    S --> H["Helper arrives"]
    H --> Q{"Solved in time?"}
    Q -->|Yes| K["Line keeps moving"]
    Q -->|No| T["Line stops so bad units do not pile up"]
    K --> W["Ask why, then change the process"]
    T --> W
    W -.->|fewer problems later| P
```

The signal **contains** today's problem. The process change, chosen using the ladder, **prevents** the next one.

#### Does stopping lose output?

> [!question] Predict  
> A bottleneck station works on 1 unit per minute for a 480-minute shift. Bad units are scrapped.
>
> - **Keep running:** no stops, 40 bad units every day.
> - **Stop and fix:** for 5 days there are 6 stops of 10 minutes each, with 6 bad units a day. The stops are used to find and remove the cause. From day 6 there are no stops and no bad units.
>
> Which has more total good units after day 1? After day 20?

> [!check]- Refute & Repair  
> **Keep running** makes $480 - 40 = 440$ good units a day. **Stop and fix** makes $480 - 60 - 6 = 414$ on days 1 to 5, then 480.
>
| Total good units after | Keep running | Stop and fix |
| --- | --- | --- |
| Day 1 | 440 | 414 |
| Day 5 | 2,200 | 2,070 |
| Day 8 | 3,520 | 3,510 |
| Day 9 | 3,960 | 3,990 |
| Day 20 | 8,800 | 9,270 |
>
> **Refute:** Stopping costs output at first, then pulls ahead on day 9.
>
> **Repair:** A stop is an investment when it leads to removing the cause. A station kept busy making scrap has high utilization and lower good output.

#### Boundary conditions

- **Stops that teach nothing do cost output.** If the team restarts without removing the cause, this station stays at 414 a day, below 440. Stopping may still be justified when an escaped defect is dangerous or very costly.
- **Location matters.** At a non-bottleneck with spare capacity, a short stop may cost the system nothing, provided the bottleneck does not run out of work.
- **Piles delay the news.** If 90 units wait ahead of an inspector who checks 1 a minute, a new bad unit is found about $90 \div 1 = 90$ minutes later. More may be made meanwhile, so a bigger buffer can *add* risk.
- **Coverage matters too.** The ladder compares *how* fixes work. A forcing function that checks only a small share of errors can let through more than a good detector that covers most of them. Ask both "Which rung?" and "Which errors does it reach?"
- **Forced blocks need a controlled exception.** A real address may fail a postcode check. A supervisor's approval can handle it without giving everyone a "skip" button.

---

### Contrasting Cases

Use one test: **what happens if the person forgets, is rushed or is brand new?**

| Case | What happens | Classification |
| --- | --- | --- |
| Microwave oven with the door open | It will not heat | **Force** |
| Cash machine that returns the card before giving cash | The person must take the card to get to the cash | **Force**, through the order of steps |
| Car with a capless fuel filler | There is no cap to leave behind | **Eliminate** the cap step |
| Seat-belt chime | It sounds, but the car can still be driven | **Detect** |
| **Non-example:** "Remember your card" sticker | The card can still be left behind | **Remind**, not mistake-proofing |

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why the effect of retraining can fade while the effect of scan to print does not fade in the same way.

> [!check]- Answer & Why  
> Retraining relies on memory and attention while the error-prone step stays in place. Scan to print removes that step, so nothing has to be remembered to avoid a typing slip. The scanner still needs to work and be used.

> [!question] 2. Discrimination  
> Boxes are sometimes shipped with a part missing. Name the rung for each:
>
> - **(a)** A required tick box saying "I counted the parts"
> - **(b)** A scale that flashes red while the belt keeps moving
> - **(c)** A gate that will not release a box of the wrong weight
> - **(d)** A redesign that joins the loose parts into one moulded piece

> [!check]- Answer & Why
>
> - **(a) Remind.** It forces the tick, not the counting. A person can tick without counting.
> - **(b) Detect.** It flags the error but allows the box to continue.
> - **(c) Force.** The wrong-weight box cannot proceed.
> - **(d) Eliminate.** There are no loose parts to leave out.

> [!question] 3. Novel transfer  
> A software developer has three times deleted records from the live customer database while meaning to work on the practice copy. The team has already held training and added a red warning banner. One on-call engineer must sometimes delete live records. What is the strongest feasible fix?

> [!check]- Answer & Why  
> Make the live database **refuse delete commands from everyday developer accounts**. Give the on-call engineer a separate, controlled account for real deletions. This is a forcing function for everyday work.
>
> Removing all ability to delete would rank higher for this error, but it blocks legitimate work. An "Are you sure?" box is weaker because people can click through it.

> [!question] 4. Spiral link: protect the bottleneck  
> Station A feeds station B, the bottleneck, which handles 30 units an hour for 8 hours. A produces 5 bad units in every 100 and has spare capacity. Bad units are now found only after B and scrapped. How many good units can a reliable check before B recover per shift? What would be stronger still? Also connect this to *One Wrong Label, Five Price Tags*.

> [!check]- Answer & Why  
> B handles $30 \times 8 = 240$ units, and $240 \times 0.05 = 12$ are bad. A check before B lets those 12 slots go to good units, raising good output from 228 to **240**, assuming A can replace the rejects and B stays supplied.
>
> Stronger still is removing the cause at A, which also stops A's scrap. The link to the label case is that a defect generally costs more the farther it travels, so act at or near its source.

---

### Retention Anchors

**Lean primitives**

- **Fix-strength ladder:** remind < detect < force < eliminate.
- **Mistake-proofing:** design the work so an error is caught at once, blocked or impossible.
- **Stop-and-signal:** show the problem, bring help, stop if needed, then remove the cause.

**Causal edges**

- Fix relies on memory → attention drifts or staff change → errors can return.
- Forcing function → wrong action cannot continue → fewer escapes.
- Step eliminated → that chance of error disappears.
- Signal → help → cause removed → fewer later stops and defects.
- Bigger pile before a check → longer detection delay → more bad units possible.

**Refuted misconceptions**

- "Retraining or a sign fixes it for good." The condition behind the slip may still be there.
- "Stopping always lowers long-run output." It can raise it when stops lead to removing the cause.
- "Busy means productive." A busy station can be making scrap.

## FMEA: Fail It on Paper First

## FMEA: Fail It on Paper First

### Advance Organizer

**Goal.** Take a process you have never seen, list how it could go wrong before it does, decide which risks to act on first, and assign actions that prevent them.

**What you bring**

- From *Fixes That Hold*: changing a process so a mistake cannot happen (**mistake-proofing**) is stronger than reminding people to be careful.
- From *Typical, Spread and How Often*: how often something happens is a long-run fraction, the number of times it happened divided by the number of tries.

**When this applies.** Use it when a process is new or about to change, and there is still time to alter it before anyone is harmed.

> [!question] Entry Prediction  
> A meal-box kitchen opens on Monday. Nothing has gone wrong yet. The team lists four things that could, and gives each three marks from 1 to 10, where **higher is always worse**.
>
| What could go wrong | How bad | How often | How easily it slips past |
| --- | --- | --- | --- |
| Wrong allergy label, so a customer with a peanut allergy eats peanut | 10 | 2 | 7 |
| Lid not sealed, sauce leaks | 4 | 7 | 8 |
| Cutlery left out | 3 | 6 | 8 |
| Delivery address wrong | 5 | 3 | 4 |
>
> The team multiplies the three marks and works down from the biggest result. Where does the allergy label land? Would you accept that order?

> [!check]- Answer & Why  
> The results are leak 224, cutlery 144, **allergy label 140**, address 60. Multiplying puts a possibly fatal mistake below a forgotten fork.
>
> This happens because a low "how often" mark shrinks the product, however terrible the outcome is. You should not accept this order. Notice also that the team can see the problem *before the first box leaves*, while changing the process is still cheap and nobody has been hurt.

### Conceptual Why + Worked Example

#### Why work on paper first

In *One Wrong Label, Five Price Tags*, the same mistake cost more the farther it travelled from where it was made. The cheapest point of all is before it is ever made.

What the kitchen team is doing is called **Failure Mode and Effects Analysis (FMEA)**. It is a table you fill in while the design can still change. An FMEA completed only after a failure has lost its main purpose.

#### Three words for one chain

| Term | Plain meaning | Kitchen example |
| --- | --- | --- |
| **Failure mode** | The way a step fails to do its job | Box gets the wrong label |
| **Effect** | What that does to the customer or a later step | Allergic customer eats peanut |
| **Cause** | The condition that produces the failure mode | Loose labels for all dishes share one table |

A **current control** is any check or barrier that already exists, such as a packer glancing at the label.

```mermaid
flowchart LR
    C["Cause: loose labels for all dishes on one table"] -->|"Occurrence: how often?"| M["Failure mode: box gets wrong label"]
    M --> K{"Current control: packer glances"}
    K -->|"Caught"| R["Relabel before dispatch"]
    K -->|"Detection: how likely to slip past?"| E["Effect: allergic customer eats peanut"]
    E --> S["Severity: how bad?"]
```

#### Three ratings

Each link in the chain gets a rating from 1 to 10. This unit uses the scale below. Real teams write their own descriptions and agree on them before rating.

| Rating | **Severity (S)** of the effect | **Occurrence (O)** per attempt | **Detection (D)** by current controls |
| --- | --- | --- | --- |
| 1–2 | Barely noticed | Fewer than 1 in 1,000 | Automatically blocked every time |
| 3–4 | Annoyance, small fix | 1 in 1,000 up to 1 in 100 | Strong check catches nearly all |
| 5–6 | Customer loses what they paid for | 1 up to 3 in 100 | Check catches about half |
| 7–8 | Large loss, or injury needing care | 3 to 10 in 100 | Only a quick glance |
| 9–10 | Life-threatening, or breaks a safety law | More than 10 in 100 | No effective check |

Detection runs "backwards" from what the word suggests. A **high D means the failure is hard to catch**.

#### The score, and why it can mislead

The **risk priority score**, usually called the risk priority number (RPN), is the product:

$$
\text{RPN} = S \times O \times D
$$

It is a quick way to sort a long list, but it has a flaw. The ratings are **ranks, not measured amounts**. Severity 10 is not "twice as bad" as severity 5, yet multiplication treats it that way.

Very different risks can also tie. A rare deadly failure $(10 \times 2 \times 5)$ and a constant trivial one $(2 \times 10 \times 5)$ both score 100.

So this unit uses a two-part rule:

```mermaid
flowchart TD
    A["Rated rows"] --> B{"Severity 9 or 10?"}
    B -->|"Yes"| C["Act on it, whatever the score"]
    B -->|"No"| D["Sort by score, then check severity on close calls"]
    C --> F["Assign preventive action, owner and date"]
    D --> F
    F --> G["Rate again with the action in place"]
```

The cut-off of 9 is a team convention, not a law of nature. Some industry standards go further: the 2019 AIAG & VDA automotive handbook replaced the multiplied score with a lookup table that gives severity the most weight.

#### Worked example: the kitchen

**Step 1. Walk the process map and ask how each step could fail.**

Take order → cook → box → label → hand to courier.

*Why:* going step by step finds failures that memory alone would skip, including handoffs.

**Step 2. Write the effect and a cause you can change.**

*Why:* the effect sets how much the row matters, and the cause tells you where to act. As in *Past "Someone Made a Mistake"*, the why-chain does not stop at a person.

| Weak cause | Usable cause |
| --- | --- |
| Packer was careless | Loose labels for all dishes share one table, and boxes are labelled after closing |
| Cook forgot the seal | Nothing distinguishes a sealed lid from a resting one |

**Step 3. Rate using the scale and whatever counts you have.**

The team did a practice run before opening. It found 1 wrong label in 2,000 boxes (O = 2), and in a separate set of 200 boxes, 8 leaks (4 in 100, O = 7).

*Why:* counts keep O from being a mood. With few trials it is still an estimate.

**Step 4. Score, then apply the severity rule.**

| Failure mode | S | O | D | RPN | Order by score | Order by rule |
| --- | --- | --- | --- | --- | --- | --- |
| Wrong allergy label | 10 | 2 | 7 | 140 | 3rd | **1st** |
| Sauce leaks | 4 | 7 | 8 | 224 | 1st | 2nd |
| Cutlery left out | 3 | 6 | 8 | 144 | 2nd | 3rd |
| Wrong address | 5 | 3 | 4 | 60 | 4th | 4th |

*Why:* the rule stops a small O from hiding a large S.

**Step 5. Assign a preventive action to the top row.**

Print one label per order when the dish is portioned, put it on the box *before* filling, and have a scanner block any box whose label does not match the dish pot. The kitchen lead owns this, due before Monday.

*Why:* portioning one dish at a time attacks the cause (lowers O). The scanner block catches what remains (lowers D).

**Step 6. Rate again.** S = 10, O = 1, D = 3, so RPN = 30.

*Why S stays at 10:* if the wrong box still got through, the harm would be the same. **More checking never lowers severity.** Severity falls only if a design change makes the effect itself less harmful. This row stays on the watch list despite its low score.

A tempting alternative is to print a week of labels ahead so packers never wait. That stock is a buffer that *adds* risk: there are more loose labels to mix up, and old ones stay in use after a recipe changes.

### Faded Example

A shop rents out e-bikes. Returned bikes are wiped, recharged and rented again.

> [!question] Fill the gaps
>
| Failure mode | S | O | D | RPN |
| --- | --- | --- | --- | --- |
| Brake does not grip | 10 | 2 | 6 | ___ |
| Battery not charged | 5 | 6 | 5 | ___ |
| Seat left dirty | 3 | 8 | 7 | 168 |
>
> 1. Fill in the two missing scores.
> 2. Give the order of action using the two-part rule.
> 3. The draft cause for the brake row reads "attendant forgot to check". Rewrite it.
> 4. The team proposes a test stand that keeps the bike's lock shut until the wheel holds against the brake. Which rating changes?

> [!check]- Answer & Why
>
> 1. Brake: $10 \times 2 \times 6 = 120$. Battery: $5 \times 6 \times 5 = 150$.
> 2. **Brake, seat, battery.** The brake goes first because S = 10, even with the lowest score. The other two follow by score. Since 168 and 150 are close and the battery is more severe, putting battery second is also a defensible call. Ratings are too rough to treat a gap of 18 as meaningful.
> 3. Example: "No step requires a brake test before a bike is rented again, so the check depends on memory during busy periods." This points to something you can change.
> 4. **D falls** (to about 2), because the stand blocks a bad brake from reaching a rider. **O is unchanged**, since brakes wear and loosen as often as before. **S stays 10.** To lower O as well, act on the wear, for instance by replacing cables on a fixed schedule.

### Boundary Conditions & Failure Modes

| Where it breaks | What happens | What to do |
| --- | --- | --- |
| Nobody imagines the failure | It never gets a row | Include people who do each step, and walk the real process |
| Two or more things fail together | One-row-at-a-time thinking misses the combination | Trace how the layered defenses could all miss at once |
| Trouble comes from system behaviour | Retry amplification or a growing backlog is overlooked | List overload and delay as failure modes too |
| Data are thin | Zero failures in 50 tries looks like "never" | Treat O as provisional and rate again as counts grow |
| A new check sits at the bottleneck | System output falls | Place it before the constraint, or prevent the cause instead |
| The process changes | The table describes a process that no longer exists | Redo the affected rows before the change goes live |

After a real failure, use your why-chain to find its causes, then **update the FMEA**. The table is a living prediction, corrected by what actually happens.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: the dog boarding kennel  
> A kennel is about to start giving medication. Staff will copy each owner's instructions onto a whiteboard and take pills from one shared shelf.
>
> - A dog could get another dog's pills, which could kill it. A similar kennel recorded 2 such mix-ups in 5,000 doses. The only check is a glance at a handwritten name.
> - An evening dose could be skipped, causing a setback that needs a vet visit. Expect this in 2 of 100 doses. Nothing records whether a dose was given.
> - A blanket could go home with the wrong owner. This happens in 5 of 100 stays. Staff take a quick look at checkout.
>
> Build the table with causes, ratings and scores. Order the rows. Assign a preventive action to the first one and say which ratings move. Then judge the manager's idea: "Fill a week of unlabelled pill cups every Sunday so evening staff never wait."

> [!check]- Answer & Why  
> Your ratings may differ by a point within the scale bands.
>
| Failure mode | Possible cause | S | O | D | RPN |
| --- | --- | --- | --- | --- | --- |
| Wrong dog's pills | All pills share one shelf | 10 | 2 | 8 | 160 |
| Evening dose skipped | No record or signal shows a dose is still due | 7 | 5 | 9 | 315 |
| Blanket swapped | Blankets carry no owner tag | 3 | 7 | 8 | 168 |
>
> **Order: wrong pills, skipped dose, blanket.** By score alone the deadly row would come last.
>
> **Action:** replace the shared shelf with one locked, photo-labelled pill box per dog, with only one box open at a time, and name an owner and date. This lowers O by removing the chance to pick from a mixed shelf. Matching the photo to the dog also lowers D. S stays 10. "Tell staff to be careful" would be a weak action because the shared shelf remains.
>
> **Manager's idea:** reject it. Unlabelled cups multiply the items that can be swapped, hide which dog each belongs to, and go out of date when instructions change. Having stock ready is not the same as having less risk.

> [!question] Transfer: review this draft  
> A software team plans a nightly script that permanently deletes closed customer records. Their note says: "We will fill in the FMEA after the first month, using whatever goes wrong." Their early draft is:
>
| Failure mode | Cause | S | O | D | RPN |
| --- | --- | --- | --- | --- | --- |
| Deletes active records | Developer typed the wrong date | 5 (was 10; we added an email alert sent after each run) | 2 | 4 | 40 |
| Morning reports load slowly | Script runs past opening time | 4 | 6 | 5 | 120 |
>
> They plan to work on slow reports first. Find the errors, then propose a fix that could honestly lower severity.

> [!check]- Answer & Why
>
> - **Timing.** The FMEA must come before the first run. A month of waiting could mean records are already gone.
> - **Severity.** An alert does not make lost data less harmful, so S goes back to 10.
> - **Detection.** An email sent *after* permanent deletion reports the harm but does not stop it, so D is about 9.
> - **Cause.** "Developer typed wrong" stops at a person. A usable cause is: "The script accepts a hand-typed date and deletes live records with no preview and no limit."
> - **Priority.** Deleting active records comes first. The corrected score is $10 \times 2 \times 9 = 180$, and S = 10 requires action regardless.
>
> **Fix:** let the script remove only records already marked closed, and stop it if the count is unusually large. To lower severity, keep deleted records restorable for 30 days before erasing them. The effect then changes from permanent loss to a temporary disruption, so S could fall to about 6, provided restoring has been tried and works.

### Retention Anchors

**Decision triggers**

- A process is new or changing: build the table **before** it runs.
- A row has S of 9 or 10: act on it, whatever its score.

**Invariants**

- The chain runs cause → failure mode → effect.
- Higher D means **harder** to catch.
- Prevention lowers O, better checks lower D, and only a change to the effect lowers S.

**Common traps**

- Sorting by RPN and stopping there.
- Writing "human error" or "carelessness" as the cause.
- Lowering severity because a check was added.
- Calling extra stock "risk reduction" without asking what new chances for failure it creates.
- Treating the table as a form to file after something breaks.

## Chapter 7 Synthesis: Defects: From Escape to Prevention

The chapter follows one path: **see** how a defect travels, **measure** what it costs, **judge** whether something changed, **explain** why it happened, **fix** it, and **anticipate** the next one.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    COND["Conditions: design, workload,<br/>information, incentives"] -->|"allow"| DEF["Defect is created"]
    DEF -->|"caught and redone"| REDO["Extra attempts"]
    DEF -->|"missed by a check"| ESC["Defect escapes"]
    REDO -->|"at the bottleneck"| OUT["Less good output per hour"]
    OUT -->|"may add rush"| COND
    PILE["Large piles and slow feedback"] -->|"lengthen"| DELAY["Detection delay"]
    DELAY -->|"if cause persists"| MORE["More bad items"]
    ESC -->|"travels further"| COST["Higher cost and harm"]
    MORE --> COST
    DEF -->|"counted over time"| RUN["Run chart"]
    RUN -->|"signal"| INV["Investigate that period"]
    RUN -->|"no signal, poor level"| SYS["Change the process"]
    INV --> WHY["Why did it happen?<br/>Why was it not caught?"]
    SYS --> WHY
    COST -->|"serious case: contain now"| WHY
    WHY --> FIX["Stronger fix: detect,<br/>force or eliminate"]
    FIX -->|"changes"| COND
    FMEA["FMEA before a new<br/>or changed process"] -->|"targets risks early"| FIX
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you mix them up |
| --- | --- | --- | --- |
| **A:** Containment **B:** Prevention | A bad item may reach or harm someone now | You are changing what allowed it | The customer stays exposed, or the defect keeps returning |
| **A:** First-pass yield **B:** Final quality | You ask how many got through without redo | You ask how many left correct | Hidden redo work looks like success |
| **A:** Common cause **B:** Special cause | No signal: judge and change the whole process if needed | Signal: investigate what differed then | You tamper with wobble, or miss a real change |
| **A:** "Why did it happen?" **B:** "Why was it not caught?" | Tracing how the defect was created | Tracing how it got past checks | You fix only half of the problem |
| **A:** Detection **B:** Forcing | Finding an error is the best you can do for now | The wrong action can be blocked | A check that can be skipped or can miss is treated as a barrier |
| **A:** Root-cause analysis **B:** FMEA | Something has happened and you work backwards | A process is new or changing and you work forwards | You wait for harm before looking for risk |
| **A:** Lowering occurrence (O) **B:** Improving detection (lower D) | The change makes the failure less frequent | The change makes it easier to catch | Scores claim a benefit the change does not give |

### Interleaved Practice Set

> [!question] 1. Everything ships correct, but orders are late  
> An order goes through three steps. Each percentage is the first-pass yield for items that arrive problem-free. A failed item is redone once at the same step, takes the same time again, and then passes.
>
| Step | First-pass yield | Attempts possible per hour |
| --- | --- | --- |
| Pick | 95% | 120 |
| Pack | 90% | 80 |
| Label | 98% | 150 |
>
> (a) What share of orders gets through clean? (b) You can raise **either** Pick to 99% **or** Pack to 94%. Which gives more output?

> [!check]- Answer & Why  
> **(a)** 0.95 × 0.90 × 0.98 ≈ **84%**. About 838 of every 1,000 orders need no redo, even though all of them eventually ship correct.
>
> **(b)** Each item needs 1 attempt plus its share of redos:
>
> - Pick: 120 ÷ 1.05 ≈ 114 good per hour
> - Pack: 80 ÷ 1.10 ≈ **73 good per hour** (bottleneck)
> - Label: 150 ÷ 1.02 ≈ 147 good per hour
>
> Raising Pack to 94% gives 80 ÷ 1.06 ≈ **75.5 per hour**. Raising Pick to 99% leaves output at about 73, because Pick was not limiting it.
>
> Improving Pick may still save labor or material. It just does not add output here.

> [!question] 2. Six errors today  
> A pharmacy team has plotted daily label errors for 20 days. Counts move between 1 and 6, the median is 3, and no run-chart rule is triggered. Today there are 6, and one is a wrong-dose label on a bag not yet collected. The manager says, "Six! Rewrite today's procedure." The team agrees that 3 errors a day is too many. What should happen?

> [!check]- Answer & Why
>
> 1. **Contain:** hold that bag, correct it, and check for related items that could be wrong, including ones already collected.
> 2. **Read the chart:** 6 is within the usual pattern so far. Do not redesign around what made today's count high.
> 3. **Improve the process:** no signal plus a poor level means changing how labels are produced and checked across all days.
> 4. **Treat severity separately:** a wrong dose can cause serious harm, so look into how it was created and why it got as far as it did.
>
> **The trap:** "common cause" does not mean "acceptable" or "ignore it". It also does not prove that nothing changed.

> [!question] 3. "Careless picker, retrain"  
> A customer receives the wrong size. The report blames the picker. You learn that two sizes sit side by side in identical boxes, the shelf text is tiny, pickers are rushed near dispatch time, and pickers check their own work.
>
> Extend the analysis, then rank these fixes: (i) a warning sign, (ii) a scan that shows a warning the picker can dismiss, (iii) a scan that will not let the order close with the wrong item.

> [!check]- Answer & Why  
> **Why it happened:** look-alike boxes side by side, hard-to-read labels and time pressure together made the mix-up easier.
>
> **Why it was not caught:** the same person checked, under the same rush and with the same poor information.
>
> **Ranking:** (i) remind < (ii) detect < (iii) force.
>
> Fix (iii) still depends on correct barcodes and on no easy workaround. Separating the boxes and enlarging the labels would also reduce the chance of the wrong pick in the first place.
>
> **Blame test:** another picker in the same setup could plausibly make the same error.

> [!question] 4. Two rows and a slow check  
> A new filling process has this FMEA:
>
| Row | S | O | D |
| --- | --- | --- | --- |
| A: wrong ingredient | 10 | 2 | 5 |
| B: crooked label | 4 | 6 | 8 |
>
> (a) Which row gets action? (b) A new check improves A's detection to D = 2. A teammate also lowers S to 6. Is that right? (c) The step makes 60 units an hour. Labels are checked every 4 hours. What changes if they are checked every 15 minutes?

> [!check]- Answer & Why  
> **(a)** Both deserve attention. A has RPN 10 × 2 × 5 = **100**, and B has 4 × 6 × 8 = **192**. Sorting by RPN puts B first, but A has severity 10 and needs action whatever its score.
>
> **(b)** No. Only D changes, giving 10 × 2 × 2 = **40**. The effect of a wrong ingredient is just as severe, so S stays 10. The lower RPN does not remove the need to keep working on A, ideally by preventing the mix-up.
>
> **(c)** If a fault starts just after a check and persists, the number of units made before the next check falls from about **240 to 15**. This assumes results are reported and acted on at once. Faster checking limits the spread but does not stop crooked labels from starting.

### Novel Transfer Challenge

> [!question] The food bank parcels  
> A food bank packs about 60 parcels a day. Volunteers change every week. They select items, then attach a household label. This week's first-pass yields are 90% for selection and 95% for labeling (the labeling figure applies to correctly selected parcels). Faulty parcels are meant to be redone at an end-of-day check by the person who packed them.
>
> Daily parcels needing redo:
>
> - **Earlier 12 days:** 4, 6, 3, 5, 7, 4, 5, 3, 6, 4, 5, 4
> - **Latest 8 days:** 8, 9, 7, 10, 8, 9, 11, 9
>
> A donor recently began sending snack packs where the peanut and nut-free versions look alike. Today a peanut snack went out to a household with a nut allergy. The coordinator proposes: "Remind everyone to be careful."
>
> What do you do, in what order, and why?

> [!check]- Answer & Why  
> **1. Contain now.** Contact the household and tell them not to eat the snack. If anyone has eaten it and has symptoms of an allergic reaction, they need emergency care at once. Check all other parcels for allergic households, both in the building and already sent, and set the look-alike snacks aside.
>
> **2. Read the chart.** The earlier median is **4.5**. Extend it forward: all 8 recent points are above it, which is a signal. Investigate what changed. The new snack packs are a lead, **not a proven cause**, and they may explain only some of the redos.
>
> **3. See the hidden work.** 0.90 × 0.95 = **85.5%**, so about 51 of 60 parcels get through clean and about 9 need redo. If packing or checking is the bottleneck, this also reduces parcels completed.
>
> **4. Ask both whys.**
>
> - *Happened:* look-alike packs, possibly similar storage places, and unfamiliar volunteers.
> - *Not caught:* a late self-check relies on the same person and the same confusing information.
>
> **5. Choose stronger fixes.**
>
> - **Remove the chance:** keep peanut products out of allergy parcels' packing area altogether, or stop accepting the look-alike packs.
> - **Block or detect early:** if barcodes reliably tell the versions apart, require a scan before a parcel can close. Otherwise use a separate check before sealing.
> - **Stop and signal:** let any volunteer pause and get help when an item is unclear.
>
> A reminder is weak, especially when the volunteers change weekly.
>
> **6. Run FMEA on the new process before relying on it.** For example: similar packs stored together (cause) → peanut snack selected (failure mode) → allergic reaction (effect). Severity is very high, so act on it whatever the RPN.
>
> **7. Check that the fix holds.** Keep plotting against the earlier median. A lower redo count does not by itself show that allergen errors are gone, so track those separately, including near misses.


# Diagnose the Unseen System

## From Complaint to Hypotheses

## From Complaint to Hypotheses

### Advance Organizer

**Goal.** Turn a vague complaint such as "we're always late" into four things:

1. Specific symptoms you can count.
2. A map of how work flows.
3. Two or more rival explanations.
4. A short list of records that can tell those explanations apart.

**What you bring** (one-line refreshers):

- **Finding the constraint:** the constraint is the step that limits the whole system's output, so look for where work piles up in front, not for who looks busiest.
- **Reading loop fingerprints:** the shape of a graph over time hints at the structure that produces it.
- **Taming variability:** find where unevenness is *created*, not only where it is felt.
- **When the rescue makes it later:** adding people or pressure to a late project can add coordination work and rework.
- **Past "someone made a mistake":** an error is where the why-questions start, not where they stop.

**When to use this procedure.** Use it when the complaint is fuzzy, work items move through steps again and again, and you can count or time something. This unit ends with tested explanations. Choosing the fix comes next.

> [!question] Entry Prediction  
> A T-shirt print shop ships late. The manager says, "Packing is drowning every afternoon. Hire two more packers."  
> About 40 orders arrive per day. Packing can handle 80 per day, one truck leaves at 5 p.m., and every evening packing has nothing left waiting.  
> **What will two more packers do to late orders?**

> [!check]- Answer & Why  
> Very little. Packing already finishes everything it receives before the truck leaves, so the late orders must be spending their extra time somewhere earlier.  
> The afternoon rush is real, but a rush at one step does not show that the step limits output. You cannot yet say where the cause is, only that "packing is too slow" is a weak explanation.

### Conceptual Why + Worked Example

#### Three scenes where the noise and the cause are apart

The numbers in these scenes are invented for illustration.

| Scene | What people shout | What is happening underneath |
| --- | --- | --- |
| **Queue collapse.** A server handles 100 requests per second and receives 90. It slows to 80 for one minute, leaving 600 requests waiting, or 7.5 seconds of work. Users give up after 5 seconds and retry. | "The server keeps falling over!" | Retries add arrivals just when spare capacity is gone. The retry rule feeds the collapse. |
| **Bullwhip simulation.** Shop sales step from 100 to 110 a week and stay there. Factory orders climb to 180, then drop to 40. | "Demand is wild!" | End demand changed once. Delays and ordering rules upstream made the swings. |
| **Defect-cost escalation.** A wrong size is typed on an order form. Fixing it at entry costs $0.50, after printing $8, and after delivery $30. | "Printing keeps messing up!" | The error began at entry and travelled. The form accepted it, and nothing checked it early. |

In each scene, **the place where the pain shows is not where it starts**. The third scene also does not end at "the typist slipped." A form that accepts a wrong size and a process with no early check are conditions you can examine.

#### No single framework sees all of it

You already know several tools. Each answers a different question.

| Lens | Question it answers well | What it can miss |
| --- | --- | --- |
| Little's Law (work in progress = throughput × flow time) | Do the count, rate and time agree? | *Why* any of them is what it is |
| Theory of Constraints | Which step or rule limits output? | Swings created by delayed reactions |
| Stocks and feedback loops | Why does it surge, swing or run away? | Which single item failed, and how |
| Lean value-stream map | Where do items sit and wait? | Behaviour that changes over weeks |
| FMEA (a rated list of ways things can fail) | Which possible failures deserve worry? | What actually happened. A rating is a judgment, not a record. |

If you pick your favorite lens first, you tend to collect only the evidence it asks for. So start from the symptom.

#### The procedure

```mermaid
flowchart TD
    A["Vague complaint"] --> B["1. Triage into countable symptoms"]
    B --> C["2. Map the flow end to end"]
    C --> D["3. Write rival hypotheses"]
    D --> E["4. Request evidence that splits them"]
    E --> F{"5. What does the evidence contradict?"}
    F -->|"Some rivals"| G["Strike those, keep the rest"]
    F -->|"Nothing"| D
    F -->|"Everything"| C
```

Three new terms drive it:

- **Symptom triage** is the first sorting pass. You split a complaint into separate countable symptoms and note where, since when, and in what shape each one appears. (Emergency rooms use "triage" for sorting patients.)
- **Competing hypotheses** are two or more explanations that could each produce the symptom but predict *different* observations.
- An **evidence request** is a short list of counts and timestamps (records of when something happened), each chosen because it could prove a hypothesis wrong.

#### Worked example: the print shop

> "Orders are always late, packing is drowning, we need two more packers."

**Step 1: Triage.**

|  | Symptom A | Symptom B |
| --- | --- | --- |
| Countable form | Days from order to shipping (promise: 2) | Orders waiting at packing, hour by hour |
| Who sees it | Customers | Packers, in the afternoon |
| Shape | Getting worse over recent weeks | Repeats daily |

*Why:* "late" and "drowning" may have different causes, so each needs its own explanation. "Hire packers" is recorded as a claim to test, not a task to do.

**Step 2: Map the flow.** Follow one order from arrival to truck, including every place it can wait.

```mermaid
flowchart LR
    O["Orders arrive"] --> P["Proof check"]
    P --> R["Print"]
    R --> Q1["Waiting pile"]
    Q1 --> D["Dryer"]
    D --> Q2["Dried-shirt rack"]
    Q2 -->|"moved once, 1 p.m."| K["Pack"]
    K --> T["5 p.m. truck"]
```

*Why:* a map that shows only the departments that complain cannot reveal a cause in a quiet one.

**Step 3: Write rivals**, each with a prediction that could fail.

| Hypothesis | If true, we should see |
| --- | --- |
| H1. Packing is too slow | A pile at packing carried overnight |
| H2. An earlier step is the constraint | A growing pile before it, and that step never waiting for work |
| H3. Promised dates rely on old backlog figures, so sales overreact | Incoming orders rising and falling in waves |
| H4. Reprints are eating capacity | A jump in reprints around when lateness grew |
| H5. Lumpy transfer creates the rush | Work reaching packing in one large load |

*Why:* these cover different causes: a constraint (H1, H2), a feedback delay (H3) and sources of variation (H4, H5).

**Step 4: Request evidence.** Ask for this over 10 working days:

| Record | Splits |
| --- | --- |
| Orders received each day | H3 from the rest |
| Pile in front of every step at 9 a.m. | H1 from H2 |
| Orders each step finishes per day, and any time it waited for work | H1 from H2 |
| Reprints per day, with where each was found | H4 |
| Time each handoff happened, for 20 sample orders | H5, and where flow time goes |

*Why:* "send me all the data" buries you. Each line here has a job.

**Step 5: Read the results.**

- Orders received: 36 to 45 a day, averaging 40, with no wave pattern.
- Pile before the dryer: 20 on day 1, rising by about 4 a day to 56 on day 10.
- Dryer: finished 36 every day and never waited for work.
- Packing: no overnight pile. It can do 80 a day and receives 36, all at 1 p.m.
- Reprints: 0 or 1 a day, with no trend.
- Sample orders: 3.0 days on average, of which 1.1 days is waiting before the dryer and 0.5 is waiting on the dried-shirt rack.

The dryer's load-to-capacity ratio is $40/36 \approx 1.11$. Above 1, the pile must keep growing. Little's Law, rearranged, gives a cross-check on the average pile of 38:

$$
\text{waiting time} \approx \frac{\text{work waiting}}{\text{throughput}} = \frac{38}{36} \approx 1.1 \text{ days}
$$

This agrees with the timestamps.

| Hypothesis | Verdict |
| --- | --- |
| H1 Packing too slow | **Struck.** It has spare capacity. |
| H2 Earlier constraint | **Survives:** the dryer. It explains why lateness keeps worsening. |
| H3 Delayed overreaction | **Struck** for this window. No waves. |
| H4 Reprints | **Struck** as the main driver. Too few, and unchanged. |
| H5 Lumpy transfer | **Survives.** It explains the afternoon rush and adds about half a day of waiting. |

#### Two tempting moves the map rules out

- **"Keep every machine busy."** Printing is rated at 44 a day. Running it flat out would not push more than 36 through the dryer. If printing fed the dryer 44 a day, the pile would grow by 8 instead of 4. Higher local utilization would add work in progress, not output.
- **"Add a bigger waiting rack, to be safe."** A small pile protects the dryer from running out of work. A pile of 72 would mean about $72/36 = 2$ days of waiting at that point alone. More buffer is not automatically less risk.

### Faded Example

A garden supplier's buyer says: "Three weeks ago we were nearly out of potting soil. Now we're buried. Demand is impossible to predict."

**Triage (given):** the symptom is stock on the shelf swinging widely. A swinging shape suggests looking for correction with a delay, though the shape alone proves nothing.

**Map (given):** buyer orders → supplier → delivery 3 weeks later → shelf → sales.

**Rivals (partly given):**

| Hypothesis | If true, we should see |
| --- | --- |
| H1. Customer demand swings | Weekly sales rising and falling about as much as stock does |
| H2. The buyer ignores stock already on order | **Blank 1** |
| H3. The supplier delivers erratically | Deliveries that differ from what was ordered 3 weeks earlier |

> [!question] Fill Blank 1 and Blank 2  
> **Blank 1:** What should you see if H2 is true?  
> **Blank 2:** Write the evidence request. Which weekly records do you need?

> [!check]- Answer & Why  
> **Blank 1:** Large new orders when the shelf is low, *even though large deliveries are already on the way*, followed by a pile-up when they all land.  
> **Blank 2:** For each week: sales (including unmet requests), deliveries received, ending stock, the new order with its date, and the rule the buyer used. Add what was already on order at each decision, which you can work out from order and delivery dates.  
> *Why:* shelf stock alone shows the swing but cannot separate the three rivals.

The records arrive. Before week 1 the shelf held 200, and 100 units were due in each of weeks 1 to 3. The buyer says, "I order what we sold, plus whatever the shelf is short of 200."

| Week | Sales | Delivery | Shelf at week's end | New order |
| --- | --- | --- | --- | --- |
| 1 | 130 | 100 | 170 | 160 |
| 2 | 100 | 100 | 170 | 130 |
| 3 | 100 | 100 | 170 | 130 |
| 4 | 100 | 160 | 230 | 70 |
| 5 | 100 | 130 | 260 | 40 |
| 6 | 100 | 130 | 290 | 10 |
| 7 | 100 | 70 | 260 | 40 |
| 8 | 100 | 40 | 200 | 100 |
| 9 | 100 | 10 | 110 | 190 |
| 10 | 100 | 40 | 50 | 250 |
| 11 | 100 | 100 | 50 | 250 |
| 12 | 100 | 190 | 140 | 160 |
| 13 | 100 | 250 | 290 | 10 |
| 14 | 100 | 250 | 440 | 0 |

> [!question] Fill Blank 3 and Blank 4  
> **Blank 3:** Give a verdict on H1, H2 and H3. For H2, work out how much was already on order when the buyer ordered 250 at the end of week 10.  
> **Blank 4:** The buyer proposes raising the shelf target from 200 to 400. Would that stop the swings?

> [!check]- Answer & Why  
> **Blank 3:**
>
> - **H1 struck.** Sales were 100 every week after week 1. The week 1 bump *started* the disturbance, but demand did not keep driving it.
> - **H3 struck.** Every delivery from week 4 on equals the order placed 3 weeks earlier.
> - **H2 survives.** At the end of week 10, the week 8 and week 9 orders were still coming: $100 + 190 = 290$. With 50 on the shelf, the buyer already had 340.
>
> A rule that counts stock on order would target 500 in total (200 on the shelf plus three weeks of sales on the way) and order $500 - 340 = 160$, not 250.
>
> **Blank 4:** No. With the same rule, the same swings happen around a level 200 units higher, so the week 14 peak becomes 640. The extra stock reduces shortages but raises carrying cost and the risk of spoiled or unsold goods.

### Boundary Conditions & Failure Modes

| When the procedure strains | What to do |
| --- | --- |
| Harm is happening now, as in a retry collapse | Contain it first, for example with an admission limit, then collect evidence. Save the records from before the change. |
| It is a one-off event with no repeating flow | Trace a branching why-chain and ask which layers of defense failed. Daily counts may tell you little. |
| Records are missing or filled in from memory | Collect fresh timestamps for a short period and treat old ones as doubtful. |
| The suspected delay is long compared with your window | Cover several full delay cycles. Ten days could not reveal a slow seasonal wave. |
| A pile is still growing | Little's Law is a relation between long-run averages, so use it only as a rough check. |
| The wobble is ordinary, common-cause variation | Do not invent a story for each high point. Reacting to each one is tampering. |
| All your rivals are struck | Your map is probably missing a step, a rule or a loop. Go back and walk the flow. |

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem, Part A  
> "Customers keep getting the wrong size of our work gloves. The new packer is careless. Retrain him."  
> Orders are picked from shelf bins, packed and shipped. Do the triage, sketch the flow, write at least three rivals with predictions, and list your evidence request.

> [!check]- Answer & Why  
> **Triage:** count wrong-size returns per number of orders shipped, each week. Ask when it rose, which sizes are involved, and whether the shape is a step, a ramp or ordinary jitter.  
> **Flow:** glove supplier labels → shelf bins → picking → packing → shipping → customer → return.  
> **Rivals:**
>
> - The new packer errs more than others. Prediction: his error *rate* per order is clearly higher, and the rise began when he did.
> - Sizes are easy to confuse. Prediction: all packers make similar swaps, starting after a label or bin change.
> - Gloves are mislabeled or misfiled before picking. Prediction: wrong items are found sitting in bins or incoming cartons.
> - The order is recorded wrongly. Prediction: the pick slip already differs from what the customer asked for.
>
> **Evidence:** weekly returns and shipments; orders and errors by packer; sizes swapped; dates of staff, label, bin and order-form changes; a comparison of customer request, pick slip and returned item; a spot check of bins.  
> *Why:* a raw error count by person is misleading if people pack different volumes.

> [!question] Unassisted Problem, Part B  
> Returns ran at about 4 per 1,000 shipments for months, then about 20 per 1,000 for the last 4 weeks. The new packer started 9 weeks ago. In the last 4 weeks he had 11 errors in 500 orders and a veteran had 9 in 500. Nearly all are M/L swaps. The supplier's labels changed 4 weeks ago, with the size now in tiny print, and M and L bins sit side by side. Pick slips match customer requests. What survives, and how far should the why-chain go?

> [!check]- Answer & Why  
> **Survives:** easy-to-confuse sizes. The step to a new level suggests a special cause. It matches the label change, and both packers have similar rates (2.2% and 1.8%).  
> **Weakened or struck:** the new-packer explanation, since the rate stayed normal for his first 5 weeks and the veteran shows the same jump. Wrong order recording is struck by the matching pick slips.  
> **Still open:** mislabeled or misfiled gloves. Spot check the bins before closing it.  
> **Why-chain:** wrong size picked → the two look alike → tiny print and neighbouring bins → nobody reviewed the new label. A second branch: the error reached the customer → no size check before sealing. "The packer picked wrong" is a link in the chain, not its end.

> [!question] Transfer: a new case  
> "Our app releases are always late because testing is slow. Add testers."  
> Screen work and server work proceed separately and both must finish before testing. One database specialist is shared across three projects. Produce your rivals and evidence request, and say what result would clear testing.

> [!check]- Answer & Why  
> **Triage:** separate "testing *starts* late" from "testing *takes* too long."  
> **Map:** design → screen work and server work in parallel → merge → testing → release, with fixes looping back from testing.  
> **Rivals:**
>
> - Testing is the constraint: ready builds wait for testers, who never run out of work.
> - Merge-point delay: testing waits for whichever branch finishes last.
> - Shared specialist switching between projects: server tasks wait while he has several open.
> - Rework cycle: builds bounce back repeatedly, often for faults created earlier.
>
> **Evidence:** for each task, planned and actual dates for ready, start and finish; who did it; each person's open tasks; how often builds were returned and where each fault originated; time testers spent waiting.  
> **What clears testing:** builds start testing as soon as they are ready, take about the planned time, and testers often wait for them, with little repeat testing. Late arrival then points upstream. More testers would not help it arrive sooner, and newcomers would add coordination and training load.

### Retention Anchors

**Decision triggers**

- A complaint names a person or team: turn it into a count, a place and a start date.
- A fix arrives with the complaint: record it as a hypothesis.
- A graph swings: look for delayed correction, then test it.
- A pile grows steadily: compare arrivals with each step's capacity.

**Invariants**

- Every hypothesis states what you should see if it is true.
- Every evidence item could change your mind.
- A step's daily output shows its capacity only when it had enough work.

**Error traps**

- The loudest spot is not necessarily the cause.
- No favorite framework fits every symptom.
- Busier steps do not mean more system output.
- More buffer can mean longer waits and more cost.
- "Human error" is a place to keep asking why.

**One line to remember:** *count it, map it, rival it, then request what could prove you wrong.*

## Choosing the Highest-Leverage Fix

## Choosing the Highest-Leverage Fix

### Advance Organizer

You can already diagnose. This unit covers the next move: **choosing what to change, predicting what else will change, and deciding in advance how you would know you were wrong.**

```mermaid
flowchart LR
    A["Complaint"] --> B["Hypotheses and evidence"]
    B --> C["Diagnosed mechanism"]
    C --> D["Choose the fix<br/>(this unit)"]
    D --> E["Predict side effects"]
    E --> F["Check whether it failed"]
    F -->|"failed"| B
```

Four ideas you will lean on:

- **From Complaint to Hypotheses:** turn a complaint into competing explanations, then request the evidence that separates them.
- **Shorten the Loop:** shorter lead times and smaller, more frequent orders reduce the delay that makes stocks swing.
- **Shared People and a Shared Buffer:** protect shared specialists by starting less at once and pooling safety time at the end.
- **Fixes That Hold:** changes that make the wrong action hard or impossible outlast reminders and training.

> [!question] Entry Prediction  
> A ticket website's server can handle 100 requests per second, and 90 arrive. A 20-second rush pushes arrivals to 130. Users whose page takes more than 5 seconds press refresh, which sends a new request. The site stays jammed **after the rush ends**.
>
> Which fix gives the most improvement for its cost?  
> A. Buy a second server  
> B. Let the waiting line hold more requests  
> C. Cap the waiting line and turn extra requests away at once  
> D. Post a notice asking users not to refresh
>
> Commit to one, and name one thing that could go wrong with it.

> [!check]- Answer & Why  
> **C** is the strongest first choice. The jam sustains itself: long waits cause refreshes, and refreshes cause longer waits. A cap keeps the wait below the 5 seconds that triggers refreshing, so the cycle cannot start.
>
> Its cost: some users are refused, and a cap set too low refuses people you could have served. A adds room but leaves the cycle in place for a larger rush. B makes waits longer. D relies on frustrated people changing their behavior.

---

### Intuition to Formalism (Concreteness Fading)

#### Case 1: The queue that would not drain

Assume each slow request is resent once, immediately, and the server still works on the abandoned original.

| Moment | Arrivals per second | Requests waiting | Wait for the newest request |
| --- | --- | --- | --- |
| Before the rush | 90 | very few | short |
| End of 20-second rush | 130 | $30 \times 20 = 600$ | $600 / 100 = 6$ s |
| 10 seconds later, with refreshes | $90 + 90 = 180$ | $600 + 80 \times 10 = 1{,}400$ | $14$ s |

The rush is over, yet the line grows by 80 per second. The server stays busy, much of it on pages nobody is waiting for. This is **congestion collapse**: plenty of activity, very little useful output.

```mermaid
flowchart LR
    W["Longer wait"] -->|"passes 5 s"| R["More refreshes"]
    R --> Q["Longer line"]
    Q --> W
    S["Second server:<br/>more capacity"] -.->|"drains faster"| Q
    C["Queue cap:<br/>new rule"] -.->|"holds wait under 5 s"| W
```

Now cap the line at 300 requests. The longest wait is $300/100 = 3$ seconds. In the same rush, the line fills after 10 seconds, 300 requests are refused over the next 10, and the line drains in $300/10 = 30$ seconds. (Also tell refused users' software to wait before trying again, and to try only a limited number of times.)

The arithmetic linking line length, completion rate and wait is the same as in **Little's Law** (work-in-progress = throughput × flow time). Strictly, the law describes long-run averages in a steady system; during a rush, use the plain line-divided-by-rate estimate.

#### Case 2: The orders that would not settle

A shop sells 100 bottles a week, keeps 100 on the shelf, and waits 2 weeks for each order. Sales then rise to a steady 120. Each week the delivery arrives, bottles sell, and the shop orders.

- **Old rule:** order = this week's sales + (100 − shelf stock). It ignores bottles already on the way.
- **New rule:** order = this week's sales + (goal − shelf stock − stock on order). The goal is 100 spare plus one week of sales in transit, so 220 after the rise.

| Week | Old: stock | Old: order | New: stock | New: order |
| --- | --- | --- | --- | --- |
| 1 | 80 | 140 | 80 | 160 |
| 2 | 60 | 160 | 60 | 120 |
| 3 | 80 | 140 | 100 | 120 |
| 4 | 120 | 100 | 100 | 120 |
| 5 | 140 | 80 | 100 | 120 |
| 6 | 120 | 100 | 100 | 120 |

Sales changed once, by 20. Under the old rule, orders swing between 80 and 160, and this simple model repeats that cycle indefinitely. A supplier seeing those orders would think demand was wild. That amplification is the **bullwhip effect**.

The new rule needs no extra space, stock or money for equipment. It uses information the shop already has: what it ordered and has not received.

#### Case 3: The hole in the wrong place

A furniture maker drills cabinet panels. Per 1,000 panels, 20 are drilled wrong. Illustrative repair costs rise with distance from the source: $2 at the drill, $15 at final assembly, $120 at the customer's home.

Today assembly catches 16 and 4 reach customers: $16 \times 15 + 4 \times 120 = 720$, or $720 per 1,000 panels.

| Option | What happens per 1,000 panels | Cost |
| --- | --- | --- |
| Second final inspector | 19 caught, 1 escapes: $405 in repairs | $405 + $300 wages = $705 |
| Locating pin so the panel fits only one way | 1 wrong hole instead of 20; with 80% caught, average repair cost $36 | $36, plus $600 once |

The pin saves about $684 per 1,000 panels, so it repays its $600 within the first 1,000. The inspector improves finding errors; the pin reduces making them.

Teams often rank such failures using **failure mode and effects analysis (FMEA)**, which rates severity (how bad), occurrence (how often) and detection (how likely to slip past). The inspector improves only detection. The pin improves occurrence. The ratings help you sort problems, but they do not prove a fix worked.

#### From cases to a model: the leverage ladder

**Leverage** means how much a change improves the result for the cost and effort spent. The **leverage ladder** sorts fixes by what they change.

```mermaid
flowchart BT
    A["1. More capacity or stock<br/>changes an amount"] --> B["2. Shorter delay<br/>changes how soon things arrive or are known"]
    B --> C["3. Better information<br/>changes what a decision-maker sees"]
    C --> D["4. New rule<br/>changes what a decision-maker does"]
    D --> E["5. New design<br/>changes what can happen at all"]
```

| Rung | Typical fixes | Question to ask |
| --- | --- | --- |
| 1. Capacity or stock | Extra machine, more staff, more inventory | Is there truly too little? |
| 2. Delay | Shorter lead time, earlier defect check | What are we learning too late? |
| 3. Information | Share customer sales, show stock on order | What can the decider not see? |
| 4. Rule | Queue cap, limit on unfinished work, new order rule | What behavior does the current rule produce? |
| 5. Design | Mistake-proofing, shared single line, removed handoff | Can the failure path be removed? |

Higher rungs *usually* offer more leverage. The order is a rule of thumb, inspired by Donella Meadows' "leverage points" and the fix-strength ladder. It is not a law.

#### The other two tools

A **second-order side effect** is what happens because the system, including its people, responds to your fix. Ask:

1. Where will the pile or the constraint move?
2. How will people adapt or work around it?
3. What new cost, delay or blind spot appears?

A **verification measure** is a number chosen *before* the change that could show the fix failed. It has a baseline, a failure line and a review date. Add a **guardrail**: a second number that warns of a side effect.

> **Rule:** Act on the diagnosed mechanism. Compare fixes across rungs. Name the side effects. State what result would mean you were wrong.

#### Worked example: late eyeglasses

**Facts.** Demand is 136 pairs per 8-hour day. Hourly capacities are grinding 30, coating 18 and fitting 25. Coating stops for a 1-hour lunch. Dust spoils 10% of coated lenses, which must be redone. The manager wants a faster grinder.

**Step 1: Find the mechanism.** Coating makes $7 \times 18 = 126$ attempts and about 113 good pairs. Demand is 136, so the backlog grows by about 23 a day. *Why this matters:* coating limits output, so a faster grinder only feeds a longer line.

**Step 2: Compare fixes.**

- Stagger lunches so coating runs 8 hours: 144 attempts a day. This is a rule change.
- Have the grinding operator, who has spare time, clean and check lenses *before* coating. Suppose a trial shows spoilage falling to 2%. This changes the process design.
- Together: $144 \times 0.98 \approx 141$ good pairs a day, above demand of 136.

*Why before buying a second coater:* this is the **Theory of Constraints** order of work: use the constraint fully before paying to enlarge it.

**Step 3: Predict side effects.** Lunch cover needs a second trained person. Load-to-capacity becomes $136/141 \approx 96\%$, leaving only 5 spare pairs a day. A backlog of 100 pairs would take about 20 working days to clear, and any extra rush lengthens that.

**Step 4: Set the check.** After 2 weeks the fix has failed if good output averages below 138 a day while work is waiting, or the backlog is not falling. The guardrail is lenses scratched during cleaning. If demand rises toward 141, plan more coating capacity.

#### Faded example: the shared electrician

A firm starts 5 kitchen jobs together. Each needs 4 days from its one electrician, who rotates daily between them. Jobs finish on days 16 to 20, an average of day 18. The owner wants to hire a second electrician.

**Step 1 (done for you): mechanism.** All five jobs stay unfinished together because work is spread across them. This is multitasking.

> [!question] Step 2: Propose a fix above rung 1  
> What rule would you change, and what finish days result? Ignore switching time.

> [!check]- Answer & Why  
> Finish one job before starting the next. Jobs complete on days 4, 8, 12, 16 and 20, averaging day 12.
>
> The last job still finishes on day 20 because total work and capacity are unchanged. The others finish earlier because the electrician's days are no longer scattered. Real switching time would make daily rotation even worse.

> [!question] Step 3: Predict two side effects

> [!check]- Answer & Why  
> The last customer sees no electrician until day 17 and may complain. If the current job is stuck waiting for parts, a rigid rule would leave the electrician idle, so allow switching when blocked. Other trades may also need rescheduling, because each job now needs its wiring at a particular time.

> [!question] Step 4: Write the verification measure

> [!check]- Answer & Why  
> One good version: across the next 5-job group, the fix fails if the average finish is later than day 14 or the last finish is later than day 20. Guardrail: days the electrician waits while another job is ready.
>
> "The new schedule was posted" is not a check. It shows the change was made, not that it helped.

---

### First-Principles Mechanism & Misconceptions

#### Why changing behavior often beats adding amount

A system's pattern over time comes from how its parts respond to each other: what they see, when they see it, and what they then do. Adding amount often leaves those responses unchanged. The second server still has refreshing users. Extra bottles still feed an order rule that forgets deliveries in transit.

The boundary matters. If demand truly exceeds what the constraint can do, even with no wasted time or rework, no dashboard will create the missing hours. Add capacity or reduce the demand. And during an active collapse, contain the damage first (refuse or clear requests), then make the lasting change.

#### Misconception 1: The best fix is the biggest investment

> [!question] Predict  
> In Case 3, suppose an automated camera inspection system costs $40,000 and catches every wrong hole at final assembly. Does it beat the $600 pin?

> [!check]- Answer & Why  
> **Refute:** With perfect detection, 20 wrong panels still need repair: $20 \times 15 = 300$, or $300 per 1,000. The pin design averages $36 and costs far less.
>
> **Repair:** Price tells you what a fix costs, not where it acts. Ask what part of the mechanism it changes.

#### Misconception 2: When unsure, a buffer is safe

> [!question] Predict  
> In Case 2, the manager keeps the old order rule but raises the shelf goal from 100 to 200 when sales rise. What happens to the swings?

> [!check]- Answer & Why  
> **Refute:** They grow.
>
| Week | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Stock | 80 | 60 | 180 | 320 | 340 | 220 |
| Order | 240 | 260 | 140 | 0 | 0 | 100 |
>
> Raising the goal gives an unstable rule a fresh shove, and ordering still ignores stock in transit. (Orders cannot go below zero.) In Case 1, a longer line likewise means longer waits and more refreshes.
>
> **Repair:** Buffers do protect against variation when sized and placed for a known risk, such as a small stock of work before a constraint. But they carry costs, can age or become obsolete, and can hide problems. "Unsure" is a reason to get evidence.

#### Misconception 3: Keeping everyone busy maximizes output

> [!question] Predict  
> Cutting can do 20 parts an hour, painting 12 and packing 18. Cutting runs flat out for 8 hours. What happens to finished output and waiting parts?

> [!check]- Answer & Why  
> **Refute:** Output remains 12 an hour. Parts waiting for paint rise by 8 an hour, reaching 64. The last of them faces more than 5 hours of waiting.
>
> **Repair:** Release work at the pace of painting. Cutting will then show 60% utilization, and that spare time is not by itself a problem. **Lean** practice calls making work ahead of need *overproduction*.

#### Misconception 4: The cause chain ends at human error

> [!question] Predict  
> The team finds that a worker loaded the panel backwards. Is "retrain the worker" a complete answer?

> [!check]- Answer & Why  
> **Refute:** Ask why a backwards panel was able to fit, and why nothing stopped the drill.
>
> 
>
```mermaid
flowchart TD
    A["Wrong hole"] --> B["Panel loaded backwards"]
    B --> H["Stopping here: blame the worker"]
    B --> C["Table accepts either direction"]
    B --> D["Panel ends look alike"]
    C --> F["Design fix: add locating pin"]
    D --> F
```
>
> **Repair:** Treat a human error as a clue about conditions. Training can help with a real knowledge gap, but it is weak protection against a slip that the design still allows.

---

### Contrasting Cases

|  | Warehouse order swings | Ferry dock backlog | **Non-example** |
| --- | --- | --- | --- |
| Situation | Suppliers see only bulky warehouse orders, not store sales | 50 cars arrive per busy hour; loading handles 40 with no avoidable stops | Labels keep getting swapped |
| Fix | Share store sales and stock on order; agree how to use them | Add loading capacity or limit bookings | "Everyone be more careful" |
| Rung | Information and rule | Capacity, or a demand-limiting rule | No lasting change to the process |
| Side effect | Bad data can spread bad orders | The road or unloading may become the constraint; limits turn travelers away | Errors may go unreported for fear of blame |
| Failure check | Order spread relative to sales spread does not fall over 12 weeks | Waiting cars still build up during comparable busy hours | None stated |

The ferry case is important: **a bottom-rung fix can be the right one** when the evidence shows a true capacity shortfall. The ladder prompts comparison; it does not ban spending.

---

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why can a longer waiting line make an overload worse? Then name the parts of a useful verification measure.

> [!check]- Answer & Why  
> A longer line at the same service rate means a longer wait. Once waits pass the timeout, people or software resend, adding arrivals and lengthening the line again.
>
> A useful check has a measure, baseline, failure line and review date, plus a guardrail for side effects.

> [!question] 2. Discrimination  
> Final inspection finds a crooked bracket hours after it was fitted, after many more have been built. Classify each fix by rung and choose one to try first: (a) hire another final inspector, (b) check each bracket immediately after fitting, (c) use a bracket and frame that can only join straight.

> [!check]- Answer & Why  
> (a) Capacity. (b) Delay and information: the error is learned sooner. (c) Design.
>
> Try (c) if it is affordable and reliable, because it removes the failure path. If redesign will take months, use (b) now. It limits how many bad units are built but does not by itself prevent the first one.

> [!question] 3. Novel transfer: recurring defect  
> A hospital lab keeps receiving blood tubes with the wrong patient's label. Staff print several patients' labels at a desk, then carry them to the ward. Propose a fix, two side effects and a failure check.

> [!check]- Answer & Why  
> **Fix:** At the bedside, scan the patient's wristband and print only that patient's label. This changes the design so that other patients' labels are not in hand.
>
> **Side effects:** Draws may take longer; printer or scanner faults may push staff back to desk printing.
>
> **Check:** Record the current mislabel rate per 10,000 tubes. Set a target reduction with the lab, for example at least half, and review after enough samples to see beyond ordinary variation. The fix fails if that reduction does not appear. Guardrails: draw time and number of desk-printed labels.
>
> Confirm the mechanism first by checking whether errors come from desk-printed batches.

> [!question] 4. Novel transfer: project delay  
> A repair shop has 30 jobs inside and finishes 4 a day. It caps jobs inside at 12; the rest wait at intake. Output stays at 4 a day. What improves, what may not, and what would you measure?

> [!check]- Answer & Why  
> Average time inside falls from $30/4 = 7.5$ days to $12/4 = 3$ days, once the shop settles.
>
> The customer's total wait may not improve: 18 jobs have moved to a line outside. With the same demand and output, the total stays about 7.5 days. It falls if less juggling raises output, or if demand is managed or capacity added.
>
> Measure **request-to-finish** time, not only time inside. Guardrails: jobs waiting at intake and urgent jobs delayed.

> [!question] 5. Spiral link  
> Connect "squeeze before you spend," protective buffers, and fixes that hold. Give the question each one asks about a proposed fix.

> [!check]- Answer & Why
>
> - **Squeeze before you spend:** Is the constraint losing time or capacity that we can recover?
> - **Protective buffers:** Which specific variation does this buffer absorb, and what cost or problem might it hide?
> - **Fixes that hold:** Will the change still work when people are tired, rushed or new?
>
> Together they test need, protection and durability. A verification measure then tests whether the result actually improved.

---

### Retention Anchors

**Primitives**

- **Leverage ladder:** capacity or stock → delay → information → rule → design. Usually increasing leverage, not guaranteed.
- **Second-order side effect:** the system's response to your fix.
- **Verification measure:** baseline, failure line, review date and guardrail.

**Causal edges**

- Long wait → retries → more arrivals → longer wait.
- Forgotten stock on order → repeated ordering → stock and order swings.
- Design permits a slip → defect → higher cost the farther it travels.
- Release faster than the constraint → more unfinished work → longer flow time.

**Refuted misconceptions**

- "Bigger investment means bigger leverage." Look at where the fix acts.
- "A buffer is always safer." It must match a known risk, and it has costs.
- "Busier stations mean more output." The constraint sets the limit.
- "Human error is the root cause." Ask what allowed the error and let it pass.

**Before you choose:** *What mechanism does this change? What happens next? What result would prove it failed?*

## Mixed Cases: Same Symptom, Different Structure

## Mixed Cases: Same Symptom, Different Structure

### Advance Organizer

**Where you are:** Chapter 8, *Diagnose the Unseen System*, unit 43 of 44. So far each problem usually came with a chapter title that hinted at the method. Here the hints are gone.

**What you bring:**

- **Choosing the Highest-Leverage Fix (ch08.it02):** prefer the change that alters what drives the problem, then check its side effects and measure the result.
- **Fail It on Paper First (ch07.it06):** list how a step could fail, what that would cause, and how you would notice, before it happens.

**The problem this unit solves:** "work is piling up," "we are late," "the stockroom is overflowing," and "the same defect is back" are **symptoms**. A symptom is what you see. A **structure** is the arrangement that produces it: what flows, what limits the flow, what information arrives late, and what makes things swing.

You will learn two skills:

- **Cross-domain structural matching:** spotting the same structure in settings that look unrelated.
- **Look-alike symptom discrimination:** telling apart different structures that produce similar symptoms.

All numbers below are invented for practice.

> [!question] Entry Prediction  
> Which **two** cases most likely need the same kind of fix?
>
> - **A. Clinic lab:** samples arrive at 50 per hour. The analyzer handles 45 per hour. The pile grows all day.
> - **B. Clinic pharmacy:** prescriptions average 40 per hour. The counter can fill 50 per hour, but they arrive in bursts after doctors' rounds. The pile jumps, then drains.
> - **C. Print shop:** 22 jobs arrive per day. The cutting machine handles 20 per day. The pile grows week after week.
>
> Commit to an answer and a one-sentence reason.

> [!check]- Answer & Why  
> **A and C.** In both, work arrives faster than one step can finish it (the load-to-capacity ratio is above 1), so the pile cannot drain without less arriving work or more capacity.
>
> B shares a building with A but not a structure. Its average load is $40/50 = 80\%$ of capacity, so it can recover. Its problem is **arrival variability** (uneven arrivals). Smoothing the bursts or adding temporary help after rounds could work there.

### Concrete-to-Abstract Model

#### Scene 1: The queue that stops recovering

A help desk can close 20 tickets per hour. A bad morning leaves 30 extra tickets waiting. How long until they are gone?

| Arrivals per hour | Load compared with capacity | Spare capacity | Time to clear 30 extra |
| --- | --- | --- | --- |
| 16 | 80% | 4 per hour | $30/4 = 7.5$ hours |
| 19 | 95% | 1 per hour | $30/1 = 30$ hours |
| 21 | 105% | none | never; it grows 1 per hour |

This revisits *Why Nearly-Full Systems Stop Recovering* (ch01.it02). The desk at 95% looks efficient, but it has almost nothing left over for catching up.

#### Scene 2: The small ripple that becomes a wave

A shop sells 100 cases a week, then demand steps up to 110 and stays there. An order placed at the end of week 1 arrives at the start of week 4. The manager wants 100 cases on the shelf at each week's end and orders:

> this week's sales + the gap between 100 and the shelf count

The manager **ignores cases already ordered but not yet delivered**.

| Week | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Shelf at week's end | 90 | 80 | 70 | 80 | 100 | 130 | 150 | 150 | 120 | 70 |
| Order placed | 120 | 130 | 140 | 130 | 110 | 80 | 60 | 60 | 90 | 140 |

Demand changed once, by 10. Orders swung from 60 to 140, and by week 12 the shelf is empty.

Now count the cases on the way too. The target becomes 100 on the shelf plus two earlier orders in transit at 110 each, or 320 in total. The week 1 order is 140, every later order is 110, and the shelf returns to 100 in week 4 without swinging.

This is *How a Ripple Becomes a Wave* (ch04.it02). Would a bigger shelf target have fixed the first rule? No. A target of 200 lifts the whole shelf line, but the swing stays the same size. You pay to store more and still have the swing.

#### Scene 3: The defect that gets expensive by travelling

A furniture maker drills 1,000 panels a month, and 40 have a misplaced hole.

| Where the bad hole is found | Cost each | Cost for 40 |
| --- | --- | --- |
| At the drill | $2 | $80 |
| At assembly | $20 | $800 |
| At the customer's home | $200 | $8,000 |

The number of errors is the same in all three rows. The **distance travelled before detection** changes the bill.

#### Now name the lenses

A **lens** is a method that makes one kind of structure visible.

| Lens | What it asks | Reach for it when |
| --- | --- | --- |
| Stock and flow | What goes in, what comes out, what accumulates? | Anything piles up or runs out |
| Theory of Constraints | Which one limit sets the output of the whole system? | Work waits before a step or rule |
| Little's Law: WIP = throughput × flow time | How long does work stay inside, given how much is in progress? | Averages are roughly steady |
| Delay and feedback loops | What action is taken before the last action's effect is visible? | Levels overshoot or swing |
| Dependency network | Which tasks must all finish before the next starts? | A project is late |
| Lean | Which effort or stock adds nothing the customer values? | Waiting, rework, overproduction |
| Run chart | Is this ordinary wobble or a real change? | Results vary over time |
| FMEA (failure mode and effects analysis) | How can this fail, how badly, how often, and would we notice? | A failure must be prevented |

#### The invariant: match the structure, not the setting

An **invariant** is something that stays true when the surface details change. Here it is a routine.

```mermaid
flowchart TD
    A["1. What piles up, runs out, or recurs?"] --> B["2. What shape does it make over time?"]
    B --> C["3. Write at least two rival explanations"]
    C --> D["4. Request evidence that separates them"]
    D --> E["5. Name the constraint, delay, and variance driver"]
    E --> F["6. Choose fix, side effect check, and measure"]
    F --> G{"Did the measure improve?"}
    G -- "No" --> C
    G -- "Yes" --> H["Look for the next limit"]
```

The **variance driver** is whatever makes timings or results swing. In step 5, "none found" is an acceptable entry. Do not invent a delay to fill a blank.

#### Telling look-alikes apart

| Symptom | Rival structures | Evidence that separates them |
| --- | --- | --- |
| Growing queue | Steady overload, or bursts near full capacity | Backlog over time: steady climb, or spikes that partly drain |
| Stock spike | Demand fell, orders ignore the pipeline, or orders come in big batches | Customer sales beside orders and stock, week by week |
| Late project | Paths merging, or one person switching among tasks | Where work waits, and how many open tasks each person has |
| Recurring defect | Ordinary variation, or a specific change | Run chart, plus what changed when the pattern shifted |

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the panel shop

**Report:** "Orders are late. Cut panels are everywhere. The drill operator needs to hurry up."

```mermaid
flowchart LR
    A["Saw: 30 per day"] --> B[("Panel pile")]
    B --> C["Drill: 18 per day"]
    C --> D["Assembly: 25 per day, finds scratches"]
    D --> E["Customers need 22 good per day"]
```

Scratches happen around the saw. Of every 18 drilled panels, 2 are rejected at assembly.

**Step 1: What piles up?** Cut panels, before the drill. The pile grows by $30 - 18 = 12$ per day.  
*Why this step:* the location of a growing pile points to the limit just after it.

**Step 2: Find the constraint.** The drill is the **bottleneck** (the step that limits the whole flow). It runs 9 hours of a 10-hour shift at 2 panels per hour. Only $18 - 2 = 16$ good panels come out each day.  
*Why:* 22 are needed, so the gap is 6 per day.

**Step 3: Find the delay and variance driver.** Scratches are found two steps after they happen, so the saw area learns late. Daily scratch counts wobble with no jump or trend, and they trace to how panels are stacked.  
*Why:* a steady wobble points to the usual process, not one bad day.

**Step 4: Fix in order.**

1. **Inspect before the drill.** Scratched panels no longer use drill time: 18 good per day.
2. **Exploit the constraint** (get more from what you have). Cover lunch so the drill runs all 10 hours: 20 per day.
3. **Pace the saw to the drill.** Stop cutting until the pile shrinks to a small protective buffer.
4. **Elevate the constraint** (add capacity). Two overtime hours give 24 per day, above demand, leaving room to recover.
5. **Prevent scratches** with a separating rack. This is mistake-proofing: the design makes the error hard to commit.

**Step 5: Check.** Track good panels per day, pile size, and overtime cost. Once flow is steady, with 44 panels in progress and 22 finished per day, Little's Law gives $44/22 = 2$ days inside the shop.

#### Two beliefs this case breaks

**"Keeping every machine busy maximizes output."** The saw at 100% makes 30 panels a day, but the shop still finishes only 16 good ones. The extra cutting is **overproduction**: more storage, more handling, longer waits. A non-constraint should sometimes be idle.

**"One case, one mechanism."** This shop has a bottleneck *and* a late quality check. Buying a second drill without moving the check would still spend drill time on bad panels.

#### Faded practice 1: the late exhibit

A museum can install an exhibit only when **three** things are ready: display cases, wall text, and lighting. The target is day 10.

- Cases and wall text each have a 50% chance of being ready by day 10, independently of each other.
- Lighting needs 5 days of one technician's work. She also has two other 5-day jobs and rotates among the three daily.

**Done for you:** the thing waiting is the installation, at the point where three paths join.

> [!question] Complete the diagnosis
>
> 1. When does this lighting job finish with daily rotation, ignoring time lost switching? When would it finish if done first without interruption?
> 2. With lighting fixed, what is the chance that both other items are ready by day 10?
> 3. Name the constraint, delay, variance driver, and fix.

> [!check]- Answer & Why
>
> 1. Rotating gives her work days 1, 4, 7, 10, and 13 to the first job in the cycle, so it finishes between **day 13 and day 15**, depending on its turn. Done first, it finishes on **day 5**. The other jobs would then finish on days 10 and 15, so no job finishes later than it might have before.
> 2. $0.5 \times 0.5 = 0.25$. Fixing multitasking still leaves a 75% chance of missing day 10.
> 3. **Constraint:** the technician for lighting; installation is also exposed to a merge-point delay (it waits for the slowest path). **Delay:** trouble may stay hidden until installation day unless progress is reported earlier. **Variance driver:** uncertain task durations, worsened for lighting by rotation. **Fix:** stop starting and start finishing; put a **pooled buffer** (shared spare time) before the opening, place installation early enough to leave it, and watch how fast it is used.
>
> Adding secret padding to every task is weaker, because early finishes are often not passed on. This is *Good Estimates, Late Finish* (ch06.it02). The shop fix of inspecting before a drill has nothing to act on here.

#### Faded practice 2: "picker error"

A warehouse has shipped the wrong shirt size again. The report says: "Cause: human error. Action: retrain the picker."

Evidence: errors come from four pickers on both shifts. Medium and large shirts sit in neighbouring, identical bins. No one checks the size at packing. Weekly errors have bounced between 2 and 6 for months.

> [!question] Repair the report  
> Give two "why" branches: why the wrong shirt was picked, and why it reached the customer. Then choose fixes, and say which FMEA rating each one improves.

> [!check]- Answer & Why
>
> 
>
```mermaid
flowchart TD
    A["Customer receives wrong size"] --> B["Wrong shirt picked"]
    A --> C["Error not caught"]
    B --> D["Neighbouring bins look identical"]
    D --> E["Layout rule ignores mix-up risk"]
    C --> F["No size check at packing"]
    F --> G["Process relies on memory and sight"]
```
>
> The layout-rule and reliance-on-memory links are **hypotheses** to confirm with the people who set up the process.
>
> - **Separate and clearly mark the bins:** lowers **occurrence** (how often it happens).
> - **Scan the item against the order, and block packing on a mismatch:** improves **detection** (the chance of catching it). On the usual FMEA scale, better detection gets a *lower* number.
> - **Severity** (how bad it is for the customer) stays the same if a wrong shirt still arrives.
>
> **Human error is where the questions start, not where they end.** Several people making the same slip points to conditions they share. The run of 2 to 6 looks like common-cause variation (*Normal Wobble or Real Change?*, ch07.it03), so reacting to each error by blaming its picker would not change the system. Measure wrong-size shipments per 1,000 orders, and watch packing time for side effects.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says, "A hospital problem needs a hospital method, and adding safety stock always lowers risk." Explain what is wrong with both claims, using evidence from this unit.

> [!check]- Answer & Why  
> **Setting does not choose the method.** The clinic lab and print shop share a steady-overload structure, while the clinic lab and clinic pharmacy do not. The arrangement of flows and limits chooses the lens.
>
> **More stock does not always lower risk.** It can cover ordinary uncertainty, but it also costs money to carry, can become obsolete, can hide problems, and can slow feedback. In Scene 2, a higher shelf target left the swing intact. Counting stock on the way changed the structure that produced it.

> [!question] 2. An unseen operations case  
> A solar installer sells 5 jobs a week. Designers can prepare 6 packages a week. One engineer can review 4 a week, spending one of her five workdays on customer calls. One review in four fails because roof photos are missing. Crews can install 7 a week. There are 48 packages awaiting review.
>
> The manager proposes keeping designers fully busy and buying more solar panels as a buffer. Give your diagnosis and fix, including how you would check it.

> [!check]- Answer & Why
>
> - **Constraint:** engineer review. Only $4 \times 3/4 = 3$ packages pass each week, against 5 sold. At 3 approvals a week, 48 packages represent about 16 weeks of work.
> - **Delay:** missing photos are discovered only when the package reaches review.
> - **Variance driver:** incomplete packages cause returns. A run chart of the return share would show whether something has changed.
> - **Fix:** require a photo check before review, giving 4 approvals. Move customer calls away from the engineer, giving 5 days of review and 5 approvals. Because 5 only matches sales, add some review capacity to drain the backlog. Release design work at the review pace.
> - **Side effects and measures:** track approvals per week, packages waiting, return share, and whether customer calls are still answered.
>
> Busier designers enlarge the queue. More panels sit after the limit and cannot create approvals. This matches the panel shop: a bad input consumes the bottleneck's time.

> [!question] 3. A look-alike  
> A distributor's heater stock shoots up every 13 weeks, then falls steadily. Customers buy 100 a week all year. The distributor orders 1,300 once a quarter. Is this the same structure as Scene 2? What would you change?

> [!check]- Answer & Why  
> **No.** The repeating jump and steady fall with flat demand point to **order batching**. Scene 2 was a swing caused by reacting to a shelf gap while ignoring deliveries already coming.
>
> Order smaller amounts more often. Weekly lots of 100 instead of 1,300 would cut the average stock created by the lot itself from about 650 to about 50, not counting safety stock. Check delivery and ordering costs, which may rise, along with stock levels and shortages. Adding warehouse space would hold the spike without reducing it.

### Retention Anchors

**Core primitives**

- **Symptom:** what you see. **Structure:** what produces it.
- **Four things to name:** constraint, delay, variance driver, highest-leverage fix.
- **Matching test:** could you swap the industry labels and keep the same diagram and fix logic?

**Causal edges**

- Arrivals above capacity → backlog grows.
- Load near capacity → little spare capacity → slow recovery.
- Acting on a gap while ignoring what is already on the way → over-ordering → swings.
- Releasing faster than the bottleneck → more work in progress, not more output.
- Several required paths → the next step waits for the slowest.
- Late detection → more work built on a defect → higher cost.

**Boundary conditions**

- A matching structure is a **hypothesis** until evidence separates it from its rivals.
- A case may contain several mechanisms. Check what remains after your first fix.
- Little's Law relates long-run averages; use care while a queue is rapidly growing.
- Multiplying path chances assumes the paths are independent.
- A buffer helps only if it is the right form, in the right place, and worth its cost.
- A "why" chain that ends at a person has not yet asked what made the error likely or let it through.

## Capstone: Unaided Diagnosis

## Capstone: Unaided Diagnosis

### Advance Organizer

**Goal.** You will take raw notes, counts and graphs from an operation you have never seen and write up what limits it, what feeds the problem, and what to do first.

**What you bring.** The last unit, *Mixed Cases*, showed that one symptom, such as a growing pile, can come from different structures, so you test rival explanations before choosing a fix.

**When to use this procedure.** Use it when something keeps going wrong (long waits, late projects, swelling stock, repeat defects) and the cause is not obvious. All cases here use invented practice numbers.

<!-- tapestry-visual:start id=ch08.it04.v1 -->
> [!info]- Visual Pending (`ch08.it04.v1` — failed)
> *Walk-in clinic, late morning. Where does work pile up, and where does capacity sit idle?*
> Run `loom weave visuals ops_01_systems_flow_bottlenecks_quality` to retry rendering. (Visual render timed out after 240.0s)
<!-- tapestry-visual:end id=ch08.it04.v1 -->

> [!question] Entry Prediction  
> Look at the packed waiting area, the empty exam rooms, the chart stack and the patient redoing a form. The manager offers three fixes:
>
> - (A) Hire another clinician.
> - (B) Add ten waiting chairs.
> - (C) Tell the nurse to work faster.
>
> Predict what each one does to the number of patients finished per hour.

> [!check]- Answer & Why  
> **None is likely to help much.**
>
> - (A) The exam rooms are already empty. More capacity *after* the pile just creates more idle time.
> - (B) Chairs hold more waiting people but finish none of them. If waiting people interrupt the nurse, a bigger crowd could even slow things down.
> - (C) "Work faster" leaves the bad forms and the interruptions in place.
>
> The naive move is to fix what looks most upsetting (the crowd) or most expensive (the doctors). The useful move is to find which step holds everything else back, and why.

---

### Conceptual Why + Worked Example

#### Patterns you have already watched

| What happens on the ground | What it teaches | Name you know it by |
| --- | --- | --- |
| A website slows, people click again, and it slows even more | A queue can create its own extra work | Retry amplification, congestion collapse |
| A small rise in shop sales becomes a huge swing in orders upstream | Slow feedback causes overshoot | Bullwhip effect |
| A wrong measurement takes minutes to fix on paper and half a day after installation | The later you find it, the more it costs | Cost escalation |
| Patients pile up at one desk while rooms downstream sit empty | One step sets the pace of the whole | Theory of Constraints |

The other tools fit on the same ground:

- **Little's Law** ties the pile to the wait: work-in-progress = throughput × flow time.
- **Lean** asks which activity the customer actually values. Redoing a form is not one.
- **FMEA** (failure mode and effects analysis) lists how a step can fail, what follows, and why, so you can rank which failures to prevent.

#### Two new ideas

**1. A coupled constraint-and-loop problem** is one where the constraint and a feedback loop make each other worse. To test for it, ask whether the pile at the constraint does any of these:

- takes away the constraint's time,
- sends it extra work, or
- stretches a delay that someone's decision depends on.

If yes, adding up step capacities once is not enough, because the numbers change as the pile changes.

**2. A defensible diagnosis brief** is a short write-up that a skeptic could check. Each line has a job:

| Line | What you write | Why it is there |
| --- | --- | --- |
| 1. Symptom | What, where, how much, since when | Stops the problem drifting |
| 2. Constraint | The limiting step and its evidence | Tells you where effort counts |
| 3. Loop and delay | What feeds back, and how late | Explains why it grows or swings |
| 4. Variance driver | The main source of unevenness | Explains why queues form or spike |
| 5. Rivals | Other explanations and what rules them out | Guards against your first guess |
| 6. Fix | The highest-leverage change and its side effects | Turns diagnosis into action |
| 7. Prediction | A number, a date, and the likely next constraint | Makes the claim testable |
| 8. Falsification check | The result that would prove you wrong | Decided *before* you look |

#### Worked example: the walk-in clinic

**Raw notes.** Each patient signs in and fills out a form at the front desk (about 3 minutes of clerk time). One nurse does *intake*, meaning checking the form and preparing the chart. Two clinicians then see patients, about 10 minutes each.

A complete form takes the nurse 4 minutes. A form with gaps takes 10 minutes, including the redo. Each "how long?" question costs her about 1.5 minutes.

| Hour | Arrivals | Forms with gaps | Intakes finished | Waiting for nurse at hour's end | "How long?" questions |
| --- | --- | --- | --- | --- | --- |
| 8–9 | 10 | 3 | 9 | 1 | 2 |
| 9–10 | 10 | 3 | 9 | 2 | 5 |
| 10–11 | 10 | 3 | 8 | 4 | 8 |
| 11–12 | 10 | 3 | 7 | 7 | 12 |

**Step 1: Frame the symptom.** The line for the nurse grows from 1 to 7 over one morning.  
*Why:* "The clinic is slow" cannot be tested. "This line grows by this much" can.

**Step 2: Compare capacities.** Average intake time is

$$
0.7 \times 4 + 0.3 \times 10 = 5.8 \text{ minutes}
$$

Even with no questions, the nurse can do $60 / 5.8 \approx 10.3$ per hour. The clinicians can do $2 \times 6 = 12$, and the front desk 20.  
*Why:* Capacity comes from time per item. Looking busy tells you nothing about it.

**Step 3: Name the constraint and test rivals.** As in *Hunting the Constraint in Messy Evidence*, look for a pile in front and idle time behind.

| Rival explanation | It would predict | Observed | Verdict |
| --- | --- | --- | --- |
| Clinicians are too few | Full rooms, pile outside them | Empty rooms | Ruled out |
| A rush of patients | Arrivals climbing | Flat at 10 | Ruled out |
| Nurse intake limits flow | Pile at her desk, idle rooms | Both | Kept |

Notice the trap in local utilization. Keeping both clinicians "fully booked" by accepting more walk-ins would lengthen the nurse's line without finishing one extra patient.

#### The clue that does not fit

**Step 4: Do not explain it away.** A tempting first diagnosis is "bad forms overload the nurse." But gaps are steady at 3 per hour, while finished intakes *fall* from 9 to 7. Forms explain why she has little spare capacity. They do not explain why things get worse.

It is easy to say "she was probably tired." Instead, check the last column. Questions rise with the line:

$$
\text{intakes per hour} \approx \frac{60 - 1.5 \times \text{questions}}{5.8}
$$

With 12 questions, that is $42 / 5.8 \approx 7.2$, which matches the 7 observed.

```mermaid
flowchart LR
    A["Walk-ins<br/>10 per hour"] --> D["Front desk<br/>20 per hour"]
    D --> Q["Line for nurse"]
    Q --> N["Nurse intake<br/>CONSTRAINT"]
    N --> E["Exam rooms<br/>12 per hour, often idle"]
    Q -->|"more people ask how long"| I["Interruptions"]
    I -->|"less time for intake"| N
    F["Confusing form"] -->|"30 percent need a redo"| N
```

This is a **reinforcing loop**: longer line, more questions, less intake time, longer line.

**Step 5: Find the delay and the variance driver.** A note says a patient at 11:30 was sent back to fix a form she filled in at 10:40. That is a **50-minute detection delay**, and it grows as the line grows.

The variance driver is incomplete forms, which make intake swing between 4 and 10 minutes.

Do not stop at "patients are careless" (recall *Past "Someone Made a Mistake"*). Of the 12 bad forms, 10 lacked the insurance number. Ask why, along more than one branch:

- The number's box is on the back of the page.
- The clerk does not check the form at sign-in.
- Nobody tells the form's owner what gets rejected.

The last two are **latent conditions**: weaknesses built into the system that wait for someone to trip on them.

#### Choosing the fix

**Step 6: Compare fixes with numbers.** Two candidates:

- **Form fix:** move the box to the front and have the clerk check it at sign-in. Assume gaps fall to 5%, so average intake is 4.3 minutes.
- **Wait board:** post expected waits and send questions to the clerk. Assume the nurse gets only 2 per hour.

| Situation | Nurse minutes free per hour | Minutes per intake | Intakes per hour (10 arrive) |
| --- | --- | --- | --- |
| Now, late morning | 42 | 5.8 | 7.2 |
| Wait board only | 57 | 5.8 | 9.8 |
| Form fix only, 8 questions | 48 | 4.3 | 11.2 |
| Both | 57 | 4.3 | 13.3 |

The **form fix has the most leverage**. It removes work at its source and protects the constraint's time. The wait board is cheap and can start today, but alone it leaves no spare capacity.

*Side effect to check:* an extra clerk minute per patient makes sign-in 4 minutes, or 15 per hour. That is still enough.

**Step 7: Predict, and say what would prove you wrong.**

- **Wait board first:** 9 to 10 intakes every hour, with no late-morning slide. *If questions drop to 2 and intakes still slide, the loop explanation is wrong.*
- **Then the form:** gaps near 5%, and the nurse's line mostly at 0 to 2. *If gaps stay near 30%, the box position was not the cause.*
- **Next constraint:** with both fixes, the nurse can do 13.3 and the clinicians 12. **The constraint moves to the clinicians.**

Introducing the changes one at a time lets you tell which one did what.

---

### Faded Example

A shop sells a popular water bottle. Customer sales rose once, from 100 to 140 per week, and then stayed there.

**Raw notes**

- The buyer's weekly rule: order = last week's sales + (150 − bottles on the shelf).
- The supplier packs at most 150 per week, oldest orders first.
- Normally an order is packed the next week and arrives 2 weeks after packing, 3 weeks in all.
- At the end of week 6, 300 packed bottles are on the road.

| Week | Sales | Shelf at week's end | Buyer ordered | Supplier packed | Not yet packed |
| --- | --- | --- | --- | --- | --- |
| 0 | 100 | 150 | 100 | 100 | 0 |
| 1 | 140 | 110 | 180 | 100 | 0 |
| 2 | 140 | 70 | 220 | 150 | 30 |
| 3 | 140 | 30 | 260 | 150 | 100 |
| 4 | 140 | 40 | 250 | 150 | 210 |
| 6 | 140 | 60 | 230 | 150 | 400 |
| 10 | 140 | 100 | 190 | 150 | 660 |
| 15 | 140 | 150 | 140 | 150 | 760 |

**Filled in for you**

- **Symptom:** the shelf stays low for weeks while orders far exceed sales.
- **Constraint:** supplier packing. It ships a flat 150 while unpacked orders pile up.
- **Little's Law check:** near week 15 the pile is roughly steady, so the wait to be packed is about $760 / 150 \approx 5$ weeks. This is the item-time tally from *Counting Item-Minutes Two Ways*, now in bottle-weeks.

> [!question] Your turn: complete the brief
>
> 1. **Loop and delay:** What does the buyer's rule ignore, and what happens to the delay as orders pile up?
> 2. **Variance driver:** Is it the change in customer sales or something else?
> 3. **Fix:** Using shelf + everything on order, with a target of $150 + 3 \times 140 = 570$, what should the buyer order at the end of week 6?
> 4. **Prediction and falsification:** What should the shelf do next, and what would show you are wrong?

> [!check]- Answer & Why
>
> 1. **The rule ignores stock on order.** Each week it reorders bottles already on the way. Those orders lengthen the unpacked pile, which stretches the delay from 3 weeks to about 7 (5 waiting plus 2 on the road). This is a coupled problem: the ordering loop loads the constraint, and the constraint slows the loop's feedback.
> 2. **The ordering rule amplifies the change.** Sales moved once, by 40. Orders swung up by as much as 160. The sales step was the trigger.
> 3. **Order zero.** The inventory position (shelf + on order) is $60 + 400 + 300 = 760$, already above 570. The old rule ordered 230.
> 4. **Prediction:** with the new rule applied from week 6, orders pause and then settle near 140. The unpacked pile clears around week 13, and the shelf climbs about 10 per week, leveling near 150 around week 15. Under the old rule it would keep climbing to about 280. **Falsification:** if the supplier packs well under 150 while orders are still waiting, the assumed capacity is wrong and something else is going on at the supplier.
>
> Raising the shelf target to "be safe" during the shortage would add orders to an overloaded supplier. A bigger buffer here adds risk.

---

### Boundary Conditions & Failure Modes

| Situation | How the procedure can fail | What to do |
| --- | --- | --- |
| Pile still growing fast | Little's Law applied to averages from unfinished items misleads | Track arrivals, finishes and the pile over time |
| Demand is below every step's capacity | You hunt for an internal bottleneck that is not there | Consider a demand constraint |
| A rule keeps people or machines idle | You buy capacity you already have | Look for a policy constraint |
| One odd day | You react to ordinary variation (tampering) | Use a run chart over more days |
| Evidence contradicts your diagnosis | You invent an excuse for it | Write it down, then revise or name a test that settles it |
| Fix succeeds | You keep managing the old constraint | Measure again and find the new one |
| Safety is involved | Speed gains remove a needed check | Keep safety checks and urgent-case screening, and move them earlier if possible |

Three shortcuts deserve a firm "no":

- **"Keep everyone busy."** Extra output from a non-constraint becomes more pile.
- **"Add a buffer to reduce risk."** Stock, chairs and padding can cost money, hide problems, slow feedback or feed a loop.
- **"Root cause: human error."** Ask what made the error easy and why it was caught late.

---

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] Exit Problem: the cabinet shop  
> A shop builds custom kitchens. Weekly capacities are: design 32, saw 24, assembly 30, installation 28.
>
> **Notes**
>
> - Designs are released to the saw the week they are ordered.
> - A second measurement check catches most mistakes. Checked jobs go wrong about 1 time in 10, unchecked jobs about 1 time in 2.
> - Mistakes surface at installation 3 weeks after release. Each remake uses one saw slot.
> - Week 2 included a trade show. Since week 3, designers have skipped checks to rush late jobs out.
>
| Week | New orders | Remakes found | Saw jobs done | Waiting at saw | Designs checked |
| --- | --- | --- | --- | --- | --- |
| 1 | 20 | 2 | 22 | 0 | 100% |
| 2 | 30 | 2 | 24 | 8 | 100% |
| 3 | 20 | 2 | 24 | 6 | 60% |
| 4 | 20 | 2 | 24 | 4 | 50% |
| 5 | 20 | 3 | 24 | 3 | 50% |
| 6 | 20 | 5 | 24 | 4 | 40% |
| 7 | 20 | 6 | 24 | 6 | 40% |
| 8 | 20 | 6 | 24 | 8 | 40% |
>
> The owner says, "The trade show is over. It will clear, or we buy a second saw."
>
> **Write all eight lines of the brief.** Include what happens in weeks 9 to 12 if full checking resumes at the start of week 9.

> [!check]- Answer & Why
>
> 1. **Symptom:** the saw's line fell from 8 to 3, then climbed back to 8, although orders are at normal levels.
> 2. **Constraint:** the saw, at 24 per week. It now faces 20 new jobs plus 6 remakes.
> 3. **Loop and delay:** late jobs → rushing → skipped checks → remakes → more saw load → later jobs. The delay is 3 weeks.
> 4. **Variance driver:** skipped checks, which raise remakes. The trade show was a one-time (special-cause) trigger.
> 5. **Rivals:** "The surge is still clearing" fits weeks 2 to 5 but not weeks 6 to 8. "Installers are being picky" does not explain why remakes follow the checking rate 3 weeks later.
> 6. **Fix:** require a recorded second measurement before the saw will accept any job, and stop releasing unchecked rush work. Design has spare capacity for this, though you should confirm the time it takes. Temporary saw overtime can help drain the line. A second saw would absorb remakes while leaving their cause running.
> 7. **Prediction:**
>
| Week | Remakes | Waiting at saw |
| --- | --- | --- |
| 9 | 7 | 11 |
| 10 | 7 | 14 |
| 11 | 7 | 17 |
| 12 | 2 | 15 |
>
> Things get **worse for three weeks** because unchecked jobs are already on their way to installation. Then the line drains by 2 per week without overtime. The saw remains the constraint while the line drains. Afterward its load is 22 of 24, so watch it.
>
> 8. **Falsification:** if week 12 still shows 5 or more remakes with every design checked, skipped checks are not the main driver. Examine measuring tools, templates and order details.
>
> Abandoning the fix in week 10 because "it isn't working" would mistake the delay for failure.

> [!question] Transfer: the museum exhibit  
> An exhibit opens in 6 weeks. A curator has 2 hours a day to approve wall labels, at 15 minutes each. Designers submit 7 per day. The curator also gets about 20 "Is mine done?" messages a day, at 3 minutes each. In 4 days the approval line grew from 0 to 12.
>
> The project is 40% through its critical chain and has used 70% of its shared buffer.
>
> The lead proposes adding 2 days of padding to every task and having designers start the next gallery while they wait.
>
> Diagnose it. Which earlier case has the same structure? What do you do, what do you predict, and what would change your mind?

> [!check]- Answer & Why  
> **Structure:** the clinic. The line at the constraint produces interruptions that shrink the constraint's capacity. Reviews now run at $(120 - 60) / 15 = 4$ per day against 7 submitted.
>
> **Reject the proposals.** Padding each task hides delay without adding a single review. Starting more work adds to the line and probably to the messages. Using 70% of the buffer at 40% progress calls for action now.
>
> **Fix:** a shared status board and a protected review block cut messages. With 2 messages a day, capacity is $(120 - 6) / 15 = 7.6$, barely above 7, so the 12 waiting labels would take about 20 working days to clear. Also make each submission complete the first time. *If* that cuts reviews to 12 minutes, capacity is 9.5 per day and the line clears in about 5 working days. Extra curator time is another option.
>
> **Prediction:** the line shrinks by about 2.5 per day. Once approvals flow, check whether printing or installation becomes the constraint.
>
> **Change your mind if:** messages fall to 2 but completed reviews stay near 4 per day. Something else is then consuming the curator's time, such as other duties or slow back-and-forth on each label.

---

### Retention Anchors

**Decision triggers**

- A pile in front and idle time behind → suspect that step is the constraint.
- The pile makes the constraint slower or busier → look for a coupled loop.
- Orders or output swing far more than demand → look for delay and ignored stock on order.
- Demand returned to normal but the problem did not → look for a loop keeping it alive.

**Invariants**

- Time lost at the constraint is lost to the whole system.
- A fix upstream of a delay cannot recall work already on its way.
- Every diagnosis needs a result that could prove it wrong.
- Every successful fix calls for a fresh look at where the constraint is now.

**Common traps**

- Fixing the loudest symptom.
- Explaining away the one clue that does not fit.
- Treating a bigger buffer as automatically safer.
- Stopping at "someone made a mistake."

**One line to carry with you:** *Find the limit, trace what feeds back into it, predict a number, and decide in advance what would prove you wrong.*

## Chapter 8 Synthesis: Diagnose the Unseen System

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Complaint"] --> B["Count it: what, where, since when"]
    B --> C["Map steps, queues, delays and loops"]
    C --> D["Write rival hypotheses with predictions"]
    D --> E["Request evidence that could disprove them"]
    E --> F{"Which structure best fits all clues?"}

    F --> G["Constraint: arrivals exceed capacity"]
    F --> H["Delay: work on the way is ignored"]
    F --> I["Variance: load or timing is uneven"]
    F --> J["Design or rule: errors arise and pass through"]

    G --> K["Backlog and longer waits"]
    K -->|"retries, chasing, rework"| G
    H --> L["Over-correction and swings"]
    I --> M["Queues and slow recovery near full load"]
    J --> N["Defects travel and cost more"]
    N -->|"rework uses capacity"| G

    K --> O["Choose a fix that changes the mechanism"]
    L --> O
    M --> O
    N --> O

    O --> P["Predict side effects"]
    P --> Q["Set baseline, failure line, review date, guardrail"]
    Q -->|"fails"| D
    Q -->|"works"| R["Look again for the new constraint"]
    R --> C
```

### Side-by-Side Discrimination Table

| Confusable pair | Think A when... | Think B when... | If you mix them up |
| --- | --- | --- | --- |
| **A: Constraint** **B: Loudest or busiest spot** | Work piles up in front of a step and later steps sit waiting. | People complain or rush there, but it keeps up with its incoming work. | You improve a step that does not limit output. |
| **A: Simple capacity shortfall** **B: Self-feeding loop** | New arrivals alone exceed what the step can handle. | The queue creates extra work (retries, chasing, rechecks). | You add capacity and leave the extra work running. |
| **A: Delayed correction** **B: Real demand swings** | Orders swing much more than demand, and stock on the way is ignored. | Orders rise and fall roughly in step with demand. | You blame customers or suppliers for swings your rule creates. |
| **A: Variance problem** **B: Average capacity shortage** | Capacity exceeds average demand, but bursts create waits. | Demand stays above capacity, so the backlog keeps growing. | You smooth timing when you need capacity, or buy capacity when smoothing would help. |
| **A: Add a buffer** **B: Shorten a delay or share information** | A known, unavoidable variation needs cover. | People act late or on an incomplete picture. | Waits and costs grow while the cause stays. |
| **A: Prevent at source** **B: Inspect later** | The design permits a slip that can be blocked or caught at once. | Some risk remains after prevention. | Defects travel farther and use up rework time. |
| **A: Evidence that fits** **B: Evidence that discriminates** | A clue matches your idea and its rivals too. | Your idea and a rival predict different results. | You feel sure without having tested anything. |

### Interleaved Practice Set

> [!question] 1. The "slow" approval desk  
> Claims flow through Intake → Review → Approval. For 20 working days, 50 claims arrived daily. Daily output was Intake 50, Review 45, Approval 45. A pile formed only before Review. A manager says, "Approval is as slow as Review, so staff both."
>
> a) Is the manager right?  
> b) How big is the pile?  
> c) If Review rises to 55 per day and arrivals stay at 50, what must you check?

> [!check]- Answer & Why  
> **a)** Not on this evidence. Approval received only 45 claims a day, so its output does not reveal its capacity. Review had waiting work and still produced 45, so that does show its current capacity.
>
> **b)** (50 − 45) × 20 = **100 claims**.
>
> **c)** Check that Approval can handle 55 per day. If it can, the pile shrinks by 5 per day and clears in **20 working days**. If it cannot, the constraint may move to Approval.

> [!question] 2. The unreliable supplier  
> A shop's stock and orders swing wildly, and staff blame the supplier. The goal is 200 units in total, **on the shelf plus on the way**. Today there are 140 on the shelf and 50 on the way. The manager orders 200 minus shelf stock.
>
> What is wrong, what would you change, and what rival explanation must you test?

> [!check]- Answer & Why  
> The current rule orders 200 − 140 = **60**. Counting stock on the way, the gap is 200 − 190 = **10**. The rule orders 50 units that are already coming.
>
> **Fix:** make stock on order visible and include it in the ordering rule. This changes information and a rule, which is likely to have more leverage than a bigger stockroom.
>
> **Rival:** delivery times really are erratic. Compare promised and actual delivery dates. Both causes can be present.
>
> **Verify:** order swings should shrink relative to sales swings. Use stockouts as a guardrail. Allow at least several delivery cycles, because orders already placed cannot be recalled by the new rule.

> [!question] 3. The outage is over, the queue is not  
> A help desk can close 100 tickets a day. After an outage, new problems are back to 80 a day, but 40 daily "Any update?" tickets also arrive. The backlog is 200. A manager proposes asking staff to work faster.
>
> What keeps the problem alive, and what would you try?

> [!check]- Answer & Why  
> Total arrivals are 80 + 40 = 120, so the backlog grows by **20 a day**. Waiting causes follow-ups, and follow-ups cause more waiting.
>
> **Try:** send status updates before people ask, and merge follow-ups into the original ticket if merging takes little staff time.
>
> **Prediction:** follow-ups must fall below 20 a day before the backlog can shrink. If they fall to 10 and stay there, the queue shrinks by 10 a day and clears in about **20 days**.
>
> **Failure line:** follow-ups are still 20 or more after the agreed review date. **Guardrail:** reopened tickets should not rise. Pushing for speed could raise them and create more work.

> [!question] 4. The team that always starts late  
> A packing team cannot start until three deliveries arrive. Each is on time 90% of days, independently. The complaint is "Packing is disorganized."
>
> How often can packing expect all three on time? What would you check before adding buffer stock?

> [!check]- Answer & Why  
> 0.9 × 0.9 × 0.9 = 0.729, or about **73%** of days. So at least one delivery is late on about 27% of days, even if each supplier looks fairly reliable.
>
> **Check:**
>
> - Do late starts match late deliveries? If packing starts late when everything is on time, something else is also happening.
> - Are the deliveries really independent? A shared truck would break the multiplication.
> - Which part is late most costly or longest, and can it be stored cheaply?
>
> A targeted buffer may help. A buffer of everything may add cost without protecting the right path.

### Novel Transfer Challenge

> [!question] The volunteer subtitle group  
> A group translates videos. Each file goes Translate → Time → Review → Publish. The complaint: "Our reviewer lead is too picky. Recruit more translators!"
>
> - Recruiting already raised new files from 20 to 30 a week.
> - Timing keeps up.
> - Review can perform 24 checks a week.
> - The review pile is now 60 files.
> - The shared list of approved names and terms changes often. Files that wait a long time become outdated and need another check.
> - These rechecks currently use 6 of the 24 weekly review slots.
>
> Diagnose the system. Propose a fix, predict a number, and state what would prove you wrong.

> [!check]- Answer & Why  
> **Structure.** Review is the constraint, and its pile feeds back into it: longer waits → outdated files → rechecks → less capacity for new files → longer waits.
>
> Only 24 − 6 = **18** new files get through Review each week. With 30 arriving, the pile grows by **12 a week**. More translators would make this worse.
>
> **Rival: the lead really is too picky.** Give similar files to different reviewers and compare return rates and review time. Pickiness could be a contributing cause, even with the loop present.
>
> **Fix.**
>
> 1. Temporarily release only 12 new files a week into the workflow.
> 2. Check names and terms automatically, or with a short checklist, just before Review.
> 3. Invite spare translators to train as reviewers, counting the training time as a cost.
>
> **Prediction.** At the start, 18 new files finish while 12 enter, so the pile falls by 6 a week. It should fall faster as rechecks decline. By week 6, expect a pile **under 30** and rechecks **under 2 a week**.
>
> **What would prove it wrong.** If waits shorten substantially but rechecks stay near 6, waiting is not the main cause of rechecks. Examine the term list, the handoff and the review rules.
>
> **Guardrails.** Watch viewer-reported errors and volunteers leaving.
>
> **Afterward.** Raise releases carefully, leaving some spare review capacity, and look again for the constraint. The automatic check helps with terms, but it cannot recall files already published with mistakes.

