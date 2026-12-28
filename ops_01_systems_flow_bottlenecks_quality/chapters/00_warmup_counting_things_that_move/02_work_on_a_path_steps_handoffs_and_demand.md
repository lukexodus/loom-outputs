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
