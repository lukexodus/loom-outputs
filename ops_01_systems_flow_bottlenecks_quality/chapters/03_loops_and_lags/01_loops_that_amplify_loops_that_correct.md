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
