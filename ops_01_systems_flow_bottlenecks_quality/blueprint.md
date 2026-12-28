# Course Blueprint: Ops 01 - Systems Flow, Bottlenecks & Quality

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen operational bottleneck, project delay, inventory spike, or recurring defect report, diagnose the system constraint, feedback delay, variance driver, and highest-leverage fix unaided.
- **Assumed Prerequisites:** Whole-number and decimal arithmetic, Rearranging a single equation for one unknown, Everyday experience of waiting in a line, Reading a simple table of rows and columns
- **Detected Pre-Training Gaps:** Rates and unit conversion, Process vocabulary: work item, step, handoff, demand, Accumulation: stocks, inflows and outflows, Writing an update rule and tracing it step by step in a table, Reading and sketching quantity-over-time graphs, Typical value, spread and long-run fractions without statistics formalism

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Distributed Systems | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)
Domain [Systems Thinking | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Rates: How Fast Work Arrives and Leaves"]
    ch00_it02["ch00.it02: Work on a Path: Steps, Handoffs and Demand"]
    ch00_it03["ch00.it03: What Piles Up: Stocks and Flows"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Write the Rule, Run the Table"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Pictures of Change Over Time"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Typical, Spread and How Often"]
    ch00_it01 --> ch00_it06
    ch01_it01["ch01.it01: The Coffee Counter Collapse"]
    ch00_it01 --> ch01_it01
    ch00_it02 --> ch01_it01
    ch00_it04 --> ch01_it01
    ch00_it05 --> ch01_it01
    ch01_it02["ch01.it02: Why Nearly-Full Systems Stop Recovering"]
    ch01_it01 --> ch01_it02
    ch00_it06 --> ch01_it02
    ch01_it03["ch01.it03: Same Average, Longer Line"]
    ch01_it02 --> ch01_it03
    ch00_it06 --> ch01_it03
    ch01_it04["ch01.it04: Three Gauges of Flow"]
    ch01_it01 --> ch01_it04
    ch00_it06 --> ch01_it04
    ch01_it05["ch01.it05: Counting Item-Minutes Two Ways"]
    ch01_it04 --> ch01_it05
    ch02_it01["ch02.it01: Speeding Up the Wrong Station"]
    ch00_it02 --> ch02_it01
    ch01_it01 --> ch02_it01
    ch01_it04 --> ch02_it01
    ch02_it02["ch02.it02: The Busy Trap"]
    ch02_it01 --> ch02_it02
    ch01_it02 --> ch02_it02
    ch01_it05 --> ch02_it02
    ch02_it03["ch02.it03: Hunting the Constraint in Messy Evidence"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Theory of Constraints: Squeeze Before You Spend"]
    ch02_it03 --> ch02_it04
    ch02_it05["ch02.it05: Protecting the Bottleneck"]
    ch02_it04 --> ch02_it05
    ch01_it03 --> ch02_it05
    ch03_it01["ch03.it01: Loops That Amplify, Loops That Correct"]
    ch00_it03 --> ch03_it01
    ch00_it05 --> ch03_it01
    ch03_it02["ch03.it02: The Slow Shower: Delay Makes Correction Overshoot"]
    ch03_it01 --> ch03_it02
    ch00_it04 --> ch03_it02
    ch03_it03["ch03.it03: Collapse Loops: Call-Backs and Retries"]
    ch01_it02 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Reading Loop Fingerprints on a Graph"]
    ch03_it02 --> ch03_it04
    ch03_it03 --> ch03_it04
    ch04_it01["ch04.it01: Play the Ordering Game"]
    ch01_it01 --> ch04_it01
    ch03_it02 --> ch04_it01
    ch00_it04 --> ch04_it01
    ch04_it02["ch04.it02: How a Ripple Becomes a Wave"]
    ch04_it01 --> ch04_it02
    ch03_it04 --> ch04_it02
    ch04_it03["ch04.it03: Write an Ordering Rule That Doesn't Panic"]
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Buffers That Protect, Buffers That Bury"]
    ch04_it03 --> ch04_it04
    ch01_it03 --> ch04_it04
    ch01_it05 --> ch04_it04
    ch04_it05["ch04.it05: Shorten the Loop"]
    ch04_it04 --> ch04_it05
    ch05_it01["ch05.it01: Follow One Order"]
    ch01_it05 --> ch05_it01
    ch02_it01 --> ch05_it01
    ch05_it02["ch05.it02: Lean: Naming the Waste You Have Seen"]
    ch05_it01 --> ch05_it02
    ch02_it02 --> ch05_it02
    ch04_it04 --> ch05_it02
    ch05_it03["ch05.it03: Small Batches and Pull"]
    ch05_it02 --> ch05_it03
    ch04_it05 --> ch05_it03
    ch05_it04["ch05.it04: Taming Variability at the Source"]
    ch05_it03 --> ch05_it04
    ch01_it03 --> ch05_it04
    ch06_it01["ch06.it01: Tasks That Wait on Tasks"]
    ch02_it01 --> ch06_it01
    ch06_it02["ch06.it02: Good Estimates, Late Finish"]
    ch06_it01 --> ch06_it02
    ch00_it06 --> ch06_it02
    ch01_it03 --> ch06_it02
    ch06_it03["ch06.it03: Too Many Things Started"]
    ch01_it05 --> ch06_it03
    ch05_it03 --> ch06_it03
    ch06_it01 --> ch06_it03
    ch06_it04["ch06.it04: Shared People and a Shared Buffer"]
    ch02_it04 --> ch06_it04
    ch06_it02 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: When the Rescue Makes It Later"]
    ch03_it04 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch07_it01["ch07.it01: One Wrong Label, Five Price Tags"]
    ch02_it05 --> ch07_it01
    ch03_it02 --> ch07_it01
    ch05_it03 --> ch07_it01
    ch07_it02["ch07.it02: Yield Through Many Steps"]
    ch07_it01 --> ch07_it02
    ch00_it06 --> ch07_it02
    ch07_it03["ch07.it03: Normal Wobble or Real Change?"]
    ch07_it02 --> ch07_it03
    ch00_it05 --> ch07_it03
    ch07_it04["ch07.it04: Past 'Someone Made a Mistake'"]
    ch07_it03 --> ch07_it04
    ch03_it01 --> ch07_it04
    ch07_it05["ch07.it05: Fixes That Hold"]
    ch07_it04 --> ch07_it05
    ch05_it02 --> ch07_it05
    ch07_it06["ch07.it06: FMEA: Fail It on Paper First"]
    ch07_it05 --> ch07_it06
    ch00_it06 --> ch07_it06
    ch08_it01["ch08.it01: From Complaint to Hypotheses"]
    ch02_it03 --> ch08_it01
    ch03_it04 --> ch08_it01
    ch05_it04 --> ch08_it01
    ch06_it05 --> ch08_it01
    ch07_it04 --> ch08_it01
    ch08_it02["ch08.it02: Choosing the Highest-Leverage Fix"]
    ch08_it01 --> ch08_it02
    ch04_it05 --> ch08_it02
    ch06_it04 --> ch08_it02
    ch07_it05 --> ch08_it02
    ch08_it03["ch08.it03: Mixed Cases: Same Symptom, Different Structure"]
    ch08_it02 --> ch08_it03
    ch07_it06 --> ch08_it03
    ch08_it04["ch08.it04: Capstone: Unaided Diagnosis"]
    ch08_it03 --> ch08_it04
```

## Chapter 0: Warm-Up: Counting Things That Move *(Pre-Training)*

Build the rate, accumulation, table-tracing and graph tools every later diagnosis depends on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Rates: How Fast Work Arrives and Leaves | `procedural` | Rate (quantity per unit time), Time per item versus items per time, Unit conversion | Whole-number and decimal arithmetic, Rearranging a single equation for one unknown | Minutes per item and items per minute are interchangeable numbers; Rates in different time units can be compared directly | - |
| `ch00.it02` | Work on a Path: Steps, Handoffs and Demand | `factual` | Work item, Process step and handoff, Demand | Everyday experience of waiting in a line | A process is the people or the org chart, not the path the work takes | - |
| `ch00.it03` | What Piles Up: Stocks and Flows | `conceptual` | Stock (accumulation), Inflow and outflow, Net flow | ch00.it01 | If inflow is falling, the stock must be falling; A stock holds steady only when nothing is flowing | - |
| `ch00.it04` | Write the Rule, Run the Table | `procedural` | State carried between time steps, Update rule, Limits such as never below zero | ch00.it03, Reading a simple table of rows and columns | Each row can be computed from the starting value instead of the previous row; You can serve more items than are actually present | - |
| `ch00.it05` | Pictures of Change Over Time | `procedural` | Time-series graph, Steepness as change per step, Level versus rate of change | ch00.it04 | A stock peaks at the moment its inflow peaks | - |
| `ch00.it06` | Typical, Spread and How Often | `mixed` | Average and median, Spread (range), Long-run fraction and percentage | Whole-number and decimal arithmetic, ch00.it01 | If the average looks fine, every day is fine; A 1-in-10 event happens exactly once in every ten tries | - |

## Chapter 1: When Lines Explode

Collapse a small queue by hand and discover how capacity, slack and variability govern waiting before naming any law.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | The Coffee Counter Collapse | `procedural` | Arrival rate, Service capacity, Queue backlog | ch00.it01, ch00.it02, ch00.it04, ch00.it05 | A long line proves the staff are working slowly; The line vanishes as soon as the rush ends | - |
| `ch01.it02` | Why Nearly-Full Systems Stop Recovering | `conceptual` | Utilization, Spare capacity, Recovery time | ch01.it01, ch00.it06, Rearranging a single equation for one unknown | 100% busy is the ideal operating point; Going from 90% to 95% busy adds only a little delay | `metaphor_illustration`: Two roads after the same brief brake tap: one with gaps absorbs it and keeps moving, one packed bumper-to-bumper hardens into a standing jam. A fuller road carries less flow. |
| `ch01.it03` | Same Average, Longer Line | `conceptual` | Arrival variability, Service-time variability, Idle capacity cannot be saved for later | ch01.it02, ch00.it06 | If average demand is below capacity, no queue can form; A quiet spell banks capacity for the next rush | - |
| `ch01.it04` | Three Gauges of Flow | `mixed` | Throughput, Work-in-progress (WIP), Flow time | ch01.it01, ch00.it06 | Starting more work raises the rate of finishing; Throughput and flow time are two names for speed | - |
| `ch01.it05` | Counting Item-Minutes Two Ways | `procedural` | Item-time tally, Little's Law (WIP = throughput × flow time) | ch01.it04, Rearranging a single equation for one unknown | It works over any short window, even while the queue is still ballooning; You must know the arrival pattern before you can use it | - |

## Chapter 2: The Step That Sets the Pace

Use a multi-step line to see why one constraint governs total output and why keeping everyone busy backfires.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Speeding Up the Wrong Station | `conceptual` | Process flow map, Bottleneck, System capacity | ch00.it02, ch01.it01, ch01.it04 | Improving any step improves the whole line; Line capacity is the average of the step capacities | `annotated_object`: A three-station sandwich line seen from above: a tall pile waiting before the slow toaster, an idle wrapper after it, and each station's hourly capacity labeled. |
| `ch02.it02` | The Busy Trap | `conceptual` | Local utilization, Overproduction, Pacing release to the bottleneck | ch02.it01, ch01.it02, ch01.it05 | Maximizing every station's utilization maximizes system throughput; Idle time at any station is waste to be eliminated | - |
| `ch02.it03` | Hunting the Constraint in Messy Evidence | `procedural` | Load-to-capacity ratio, Policy constraint, Demand constraint, Shifting bottleneck | ch02.it02 | A constraint is always a person or a machine; Once found, the bottleneck stays in the same place | - |
| `ch02.it04` | Theory of Constraints: Squeeze Before You Spend | `mixed` | Theory of Constraints focusing cycle, Exploit the constraint, Elevate the constraint | ch02.it03 | The first fix for a bottleneck is to buy or hire more capacity | - |
| `ch02.it05` | Protecting the Bottleneck | `conceptual` | Bottleneck time lost is system time lost, Constraint buffer, Quality check before the constraint | ch02.it04, ch01.it03 | A buffer reduces risk equally wherever it sits; A bad item costs the same before and after the bottleneck | - |

## Chapter 3: Loops and Lags

Trace how circular cause and delayed information make systems amplify, correct, overshoot or collapse.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Loops That Amplify, Loops That Correct | `conceptual` | Causal link direction, Reinforcing loop, Balancing loop | ch00.it03, ch00.it05 | Reinforcing means beneficial and balancing means harmful; Cause runs in a straight line from one culprit to one symptom | - |
| `ch03.it02` | The Slow Shower: Delay Makes Correction Overshoot | `conceptual` | Feedback delay, Overshoot, Oscillation | ch03.it01, ch00.it04 | Reacting harder always settles a system sooner; Oscillating results must come from oscillating outside demand | `metaphor_illustration`: A shower fed by a very long see-through pipe: a hand keeps turning the tap hotter while scalding water already in the pipe has not yet arrived. |
| `ch03.it03` | Collapse Loops: Call-Backs and Retries | `conceptual` | Timeout and retry, Retry amplification, Congestion collapse, Admission limit | ch01.it02, ch03.it02 | A collapse ends by itself once the original surge passes; Accepting every request is always best for customers | - |
| `ch03.it04` | Reading Loop Fingerprints on a Graph | `procedural` | Runaway-growth shape, Goal-seeking shape, Delayed-oscillation shape | ch03.it02, ch03.it03 | Every rising line is a reinforcing loop; Whatever happened just before a change caused it | - |

## Chapter 4: Inventory Whiplash

Play a short ordering chain, watch a tiny demand change become a glut, then redesign its loop and buffers.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Play the Ordering Game | `procedural` | Order lead time, Stock on order (pipeline), Backorder | ch01.it01, ch03.it02, ch00.it04 | A small change in customer demand stays small all the way up the chain | - |
| `ch04.it02` | How a Ripple Becomes a Wave | `conceptual` | Bullwhip effect, Ignored pipeline stock, Order batching, Shortage gaming | ch04.it01, ch03.it04 | A warehouse spike proves end-customer demand spiked; If each stage orders sensibly from its own view, the whole chain behaves sensibly | - |
| `ch04.it03` | Write an Ordering Rule That Doesn't Panic | `procedural` | Inventory position, Order-up-to target with safety stock, Partial correction | ch04.it02, Rearranging a single equation for one unknown | Each week, order the whole gap between shelf stock and target; Goods already on order do not count yet | - |
| `ch04.it04` | Buffers That Protect, Buffers That Bury | `conceptual` | Buffer forms: stock, capacity, time, Carrying and obsolescence cost, Buffers mask problems and slow feedback | ch04.it03, ch01.it03, ch01.it05 | Adding more buffer always reduces risk; Inventory on the shelf is free insurance | `metaphor_illustration`: A boat over hidden rocks labeled late supplier, defects and long setups: the water is inventory. Lowering it reveals rocks to remove, while draining it too fast grounds the boat. |
| `ch04.it05` | Shorten the Loop | `mixed` | Shared end-demand information, Lead-time reduction, Smaller, more frequent orders | ch04.it04 | A better forecast alone removes the bullwhip; Ordering less often in bigger lots calms the chain | - |

## Chapter 5: Flow Without Waste

Follow one order to expose waiting, then use pull, small batches and reduced variability to make work flow.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Follow One Order | `procedural` | Value-adding time, Flow efficiency, Value-stream map | ch01.it05, ch02.it01 | Faster hands-on work is the main way to cut delivery time | - |
| `ch05.it02` | Lean: Naming the Waste You Have Seen | `mixed` | Lean and customer-defined value, Overproduction and excess inventory waste, Waiting, motion and handoff waste, Rework and over-processing waste | ch05.it01, ch02.it02, ch04.it04 | Lean means cutting staff and running with zero slack; Anything that adds no value can simply be deleted | - |
| `ch05.it03` | Small Batches and Pull | `conceptual` | Batch size and changeover, Pull signal (kanban), WIP limit | ch05.it02, ch04.it05 | Big batches are always more efficient; Capping work-in-progress must cut output | `comparison`: The same three stations side by side: batch-of-ten push with piles between them and an early mistake buried inside, versus one-item pull with marked slots where the mistake surfaces at once. |
| `ch05.it04` | Taming Variability at the Source | `conceptual` | Demand leveling, Standard work, Pooled queue | ch05.it03, ch01.it03 | Variability is fate, and only more stock or staff can absorb it; A separate line for each server is faster than one shared line | - |

## Chapter 6: Why Projects Run Late

Treat a project as flow through dependencies, where paths, shared people, variability and rescue loops set the finish date.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Tasks That Wait on Tasks | `procedural` | Dependency network, Critical path, Slack time | ch02.it01, Whole-number and decimal arithmetic | Any late task delays the whole project; The longest single task defines the critical path | - |
| `ch06.it02` | Good Estimates, Late Finish | `conceptual` | Merge-point delay, Early finishes that are not passed on, Task-duration variability | ch06.it01, ch00.it06, ch01.it03 | If each task is likely on time, the project is likely on time; Early finishes cancel out late ones | `metaphor_illustration`: A group dinner that cannot start until everyone arrives: early guests sit waiting while one friend delayed on a separate route sets the start time. |
| `ch06.it03` | Too Many Things Started | `conceptual` | Multitasking, Switching cost, Stop starting, start finishing | ch01.it05, ch05.it03, ch06.it01 | Starting every project early gets all of them finished sooner | - |
| `ch06.it04` | Shared People and a Shared Buffer | `mixed` | Resource-constrained chain (critical chain), Pooled project buffer, Buffer consumption signal | ch02.it04, ch06.it02, ch06.it03 | Padding every task estimate is the safest protection; The dependency diagram alone reveals the constraint, whoever does the work | - |
| `ch06.it05` | When the Rescue Makes It Later | `conceptual` | Onboarding and coordination drag, Rework cycle, Schedule-pressure loop | ch03.it04, ch06.it04 | Adding people to a late project always pulls it in; Overtime yields output in proportion to hours | - |

## Chapter 7: Defects: From Escape to Prevention

Watch one defect grow costlier downstream, separate noise from change, dig past blame and design prevention.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | One Wrong Label, Five Price Tags | `conceptual` | Defect escape, Cost escalation with distance from source, Detection delay | ch02.it05, ch03.it02, ch05.it03 | A defect costs about the same wherever it is found; A final inspection is enough to guarantee quality | `scene`: A meal box with a wrong allergen label followed from packing bench to dispatch, doorstep and dinner table, with affected boxes and people pulled in multiplying at each stop. |
| `ch07.it02` | Yield Through Many Steps | `procedural` | First-pass yield, Compounded yield, Hidden rework loop | ch07.it01, ch00.it06 | Ten steps that are each 98% good give about 98% good output; Rework is free because the item ends up fine | - |
| `ch07.it03` | Normal Wobble or Real Change? | `mixed` | Run chart, Common-cause variation, Special-cause variation, Tampering | ch07.it02, ch00.it05 | Every spike has its own specific cause to chase; Correcting after each bad reading reduces variation | - |
| `ch07.it04` | Past 'Someone Made a Mistake' | `procedural` | Branching why-chain, Latent system conditions, Layered defenses, Cause-category map (fishbone) | ch07.it03, ch03.it01 | Root-cause chains end at human error; Each incident has exactly one root cause | `concept_diagram`: Successive defense slices with holes labeled rush, look-alike bins and skipped check; an error reaches the customer only where the holes line up. |
| `ch07.it05` | Fixes That Hold | `conceptual` | Mistake-proofing (poka-yoke), Stop-and-signal (andon), Fix-strength ladder | ch07.it04, ch05.it02 | Retraining or a warning sign permanently fixes a recurring error; Stopping to fix a problem always lowers long-run output | - |
| `ch07.it06` | FMEA: Fail It on Paper First | `procedural` | Failure mode, effect and cause, Severity, occurrence and detection ratings, Risk priority score and its limits | ch07.it05, ch00.it06 | The highest multiplied score is always the most urgent risk; FMEA is paperwork filled in after a failure | - |

## Chapter 8: Diagnose the Unseen System

Interleave all four problem families and require a complete, defensible diagnosis with scaffolding removed.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | From Complaint to Hypotheses | `procedural` | Symptom triage, Evidence request, Competing hypotheses | ch02.it03, ch03.it04, ch05.it04, ch06.it05, ch07.it04 | Where the symptom is loudest is where the cause lives; One favorite framework fits every problem | - |
| `ch08.it02` | Choosing the Highest-Leverage Fix | `conceptual` | Leverage ladder, Second-order side effects, Verification measure | ch08.it01, ch04.it05, ch06.it04, ch07.it05 | The highest-leverage fix is the biggest investment; When unsure, adding a buffer is the safe default | - |
| `ch08.it03` | Mixed Cases: Same Symptom, Different Structure | `mixed` | Cross-domain structural matching, Look-alike symptom discrimination | ch08.it02, ch07.it06 | The industry or setting determines which method applies; Each case involves only one mechanism | - |
| `ch08.it04` | Capstone: Unaided Diagnosis | `procedural` | Coupled constraint-and-loop problems, Defensible diagnosis brief | ch08.it03 | Evidence against the first diagnosis can be explained away; Once fixed, the constraint stays fixed | `scene`: A busy walk-in clinic with evidence to read: a packed waiting area, empty exam rooms, a chart stack at one desk and a patient redoing a form. |
