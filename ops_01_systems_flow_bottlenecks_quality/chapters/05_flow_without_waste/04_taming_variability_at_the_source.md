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
