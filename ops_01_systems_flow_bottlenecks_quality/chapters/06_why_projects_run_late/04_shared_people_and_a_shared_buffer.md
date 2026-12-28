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
