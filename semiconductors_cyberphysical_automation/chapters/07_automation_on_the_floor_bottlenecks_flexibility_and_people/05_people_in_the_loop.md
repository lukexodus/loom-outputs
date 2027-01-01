## People in the loop

### Advance Organizer

You have seen robots struggle with variable work, and stations in a chain lose output when any one stops. This unit asks what the **people** around an automated line can really do when it goes wrong.

- **Refresher, the factory that took robots out:** automation can be reversed when tasks vary and exceptions pile up faster than machines can handle them.
- **Refresher, chains that break:** stations in series multiply their uptimes, and overall equipment effectiveness is uptime × speed × quality.

You will add three ideas:

1. **Human-in-the-loop roles:** the specific job a person holds in or above an automated control loop.
2. **Out-of-the-loop decay:** attention and skill fade when a person stops doing the work.
3. **Graceful fallback:** dropping to a safe, slower, practised way of working when automation fails.

> [!question] Entry Prediction  
> An oven melts tiny solder balls to join chiplets to a package substrate. A controller holds the temperature using one sensor. The sensor slowly drifts, and a supervisor watches the controller's screen for the whole 8-hour shift. Will the supervisor catch the drift?
>
> A. Yes, if they keep paying attention  
> B. Yes, if they are experienced  
> C. Not from that screen

> [!check]- Answer & Why  
> **C.** The controller adds or removes heat until the *sensor reading* matches the target. If the sensor is wrong, the screen still shows the target. Attention and experience cannot reveal a clue that never reaches the screen.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the screen that stays calm

The target is 245 °C, and packages are damaged above 255 °C. The sensor starts reading **low**, by 2 °C more each hour (exaggerated to keep the arithmetic easy). The oven processes 100 packages per hour.

| Hour | Screen shows | True temperature | Gap to a separate thermometer |
| --- | --- | --- | --- |
| 0 | 245 °C | 245 °C | 0 °C |
| 1 | 245 °C | 247 °C | 2 °C |
| 3 | 245 °C | 251 °C | 6 °C |
| 5 | 245 °C | 255 °C | 10 °C |
| 8 | 245 °C | 261 °C | 16 °C |

Watching only the screen, the supervisor sees a perfect line while hours 5 to 8 put about 300 packages above the limit.

Now add a separate thermometer, not wired to the controller, with a rule: *check hourly, and act if the gap is more than 4 °C.* The gap is 2 °C at hour 1, 4 °C at hour 2 and 6 °C at hour 3. The supervisor acts at hour 3, at 251 °C, before any package passes the limit. This assumes the second thermometer is accurate and has little noise.

<!-- tapestry-visual:start id=ch07.it05.v1 -->
![An oven with two independent temperature signal paths, one feeding the controller screen and one feeding a separate display, both visible to a supervisor.](Attachments/ch07_it05_v1.jpg)
*Two signal paths: only the separate one can expose a drifting control sensor.*
<!-- tapestry-visual:end id=ch07.it05.v1 -->

#### Representational: the four links of a catch

A person catches a fault only if it gets through every link.

```mermaid
flowchart LR
    F["Fault happens"] --> V{"Visible?"}
    V -- yes --> N{"Noticed?"}
    N -- yes --> R{"Recognised as wrong?"}
    R -- yes --> A{"Acted on in time?"}
    A -- yes --> C["Caught"]
    V -- no --> M["Missed"]
    N -- no --> M
    R -- no --> M
    A -- no --> M
```

#### The roles a person can hold

"There is a human in the loop" says very little until you name the job.

| Role | What the machine does | What the person does | Typical weak spot |
| --- | --- | --- | --- |
| **Operator** | Assists | Makes each move or decision | Slow, and tires with repetition |
| **Approver** | Proposes an action | Says yes or no before it happens | Clicks "yes" by habit |
| **Monitor** (often called "on the loop") | Acts by itself | Watches and may step in | Attention fades |
| **Exception handler** | Acts, then calls for help on odd cases | Solves what the machine could not | Arrives without knowing what led up to it |

#### Abstract: the rule

Write each link as a fraction: $V$ is the share of faults that leave a visible clue, $N$ the share of *those* that get noticed, $R$ the share of *those* recognised as wrong, and $A$ the share of *those* acted on in time.

$$
\text{share caught} = V \times N \times R \times A
$$

The last link also has a clock:

$$
t_{\text{notice}} + t_{\text{understand}} + t_{\text{act}} < t_{\text{harm}}
$$

Here $t_{\text{harm}}$ is the time from the fault starting until damage is done. **If any link is near zero, the supervisor is near useless, however good the other links are.** The oven screen had $V = 0$.

#### Worked example: two ways to supervise an etch tool

The numbers are illustrative estimates, not measurements.

| Link | Design A: stare at a screen all shift | Design B: alarm, short watch turns, monthly practice | Why B differs |
| --- | --- | --- | --- |
| Visible | 0.9 | 0.9 | Same sensors in both |
| Noticed | 0.5 | 0.9 | An alarm calls the person instead of waiting to be seen |
| Recognised | 0.6 | 0.9 | Practice keeps fault patterns fresh |
| In time | 0.8 | 0.9 | Less time is lost working out what is happening |

**Step 1.** Design A: $0.9 \times 0.5 = 0.45$, then $\times 0.6 = 0.27$, then $\times 0.8 \approx 0.22$.

**Step 2.** Design B: $0.9 \times 0.9 \times 0.9 \times 0.9 \approx 0.66$.

**Step 3.** Interpret. Both designs "have a human supervisor", yet one catches about 22 faults in 100 and the other about 66. Even B misses a third, although every link looks good on its own.

#### Faded example: your turn

> [!question] Which link would you fix?  
> A monitor has $V = 0.8$, $N = 0.5$, $R = 0.9$, $A = 0.5$. Find the share caught. Then decide: does fixing only $N$ (to 0.9) or only $A$ (to 0.9) help more?

> [!check]- Answer & Why  
> $0.8 \times 0.5 \times 0.9 \times 0.5 = 0.18$.
>
> Either single fix gives $0.324$, so they tie, because each multiplies the result by $0.9 / 0.5 = 1.8$. Fixing both gives $0.8 \times 0.9 \times 0.9 \times 0.9 \approx 0.58$. In a multiplied chain, what matters is the *ratio* by which a link improves.

### First-Principles Mechanism & Misconceptions

#### Why people drop out of the loop

| What fades | Why it happens | Link it hurts | What helps |
| --- | --- | --- | --- |
| Attention | Watching for rare events gives the mind little to do | Noticed | Alarms, rotation, active checks |
| Expectation of trouble | Rare targets are missed more often than common ones | Noticed, recognised | Safe, planted test faults |
| Healthy doubt | A long good run leads to less checking (**complacency**) | Visible, noticed | Scheduled independent checks |
| Picture of the present | The person has not followed what the machine changed | Recognised, in time | Clear display of mode and recent changes |
| Hands-on and reasoning skill | Unused skills weaken | Recognised, in time | Regular manual practice and drills |

Sustained-watching experiments going back to Norman Mackworth's clock test in the 1940s found that detection of rare signals drops, much of it within the first half hour.

Lisanne Bainbridge's 1983 paper *Ironies of Automation* described the trap: the machine takes the routine work and leaves the person the hardest cases, while removing the practice needed to handle them.

Skills do not all fade equally. A 2014 study of airline pilots by Casner and colleagues found that hand-control skills held up fairly well, while thinking skills, such as keeping track of position and diagnosing instrument failures, slipped more. [Inference] In a fab, expect diagnosis to need practice at least as much as button-pressing does.

#### Misconception 1: "Add a supervisor and errors get caught"

> [!question] Predict  
> A vendor adds a **digital twin** (a computer model updated with live data) beside the oven. The twin takes its temperature from the same drifting sensor. The supervisor now watches both. Does the catch chance rise?

> [!check]- Answer & Why  
> **Refute:** No. The twin receives the same wrong reading, so it agrees with the screen. This is a common-cause failure: two views fail together. Agreement can even reduce doubt.
>
> A twin whose physical model leaves out an important effect has a second problem. Live data does not add the missing mechanism.
>
> **Repair:** A supervisor adds protection only when all four links work. Give them a clue that does not depend on the thing being checked, a signal that reaches them, the skill to read it and time to act.

#### Misconception 2: "Automate the task and you no longer need skilled people"

> [!question] Predict  
> A line automates its wafer handling, and the manual handlers move elsewhere. What skilled work remains on the day the system stops?

> [!check]- Answer & Why  
> **Refute:** Someone must notice the stop, find the cause, locate every wafer, decide which are still usable, move urgent work by hand and restart safely.
>
> **Repair:** Automation *moves* skill from routine action to exceptions, diagnosis, repair and fallback. These jobs happen less often and are often harder, so they need deliberate practice.

#### Boundaries: when a person is the wrong safeguard

- **Harm arrives faster than a person can respond.** Use an automatic stop, then bring people in.
- **The fault is invisible to human senses and current displays.** Add an independent measurement first.
- **The step cannot be done by hand,** such as work inside a sealed vacuum machine. The fallback is a safe stop and repair.

Full automation is not always better than human flexibility, and the reverse is also false. Machines can check a reading every second without boredom. People can often handle a case nobody planned for, provided they are still prepared.

#### Graceful fallback to manual work

A fallback is **graceful** when the system loses speed without losing safety or control.

```mermaid
stateDiagram-v2
    Automatic --> SafeHold: trigger fires
    SafeHold --> Manual: named lead takes over
    SafeHold --> Stopped: no safe manual method
    Manual --> Verify: fault repaired
    Stopped --> Verify: fault repaired
    Verify --> Automatic: records match reality
    Verify --> SafeHold: mismatch found
```

A usable plan answers six questions: What **triggers** it? What is the **safe hold**? **Who** takes over? What can they **see**? What do they **do**, and in what order? Who allows the **return**? It also has to be **practised**.

#### Worked example: the wafer carrier system fails

An automatic system makes 40 moves per hour with carriers (closed boxes of wafers). Fifteen of those feed the bottleneck tool. One trained person can make 10 manual moves per hour, and two are available. The outage lasts 3 hours.

**Step 1: find the manual rate.** $2 \times 10 = 20$ moves per hour. The fallback runs at half speed.

**Step 2: protect the bottleneck.** Make its 15 moves first, because output lost there limits the whole line. This leaves 5 moves per hour for everything else.

**Step 3: find the backlog.** $(40 - 20) \times 3 = 60$ waiting moves.

**Step 4: plan recovery.** Suppose the repaired system can make 50 moves per hour while 40 new ones keep arriving. It clears 10 extra per hour, so $60 / 10 = 6$ hours. A 3-hour fault causes disruption for about 9 hours in total.

**Step 5: assign the jobs.**

| Who | Does what | Why this person |
| --- | --- | --- |
| Shift lead | Declares manual mode, sets priorities, approves restart | One clear decision-maker prevents conflicting moves |
| Two trained movers | Move carriers in priority order and record each move | The system's location records go stale without this |
| Equipment technician | Diagnoses and repairs | Keeps repair from competing with moving |
| Process engineer | Checks wafers that exceeded a waiting-time limit between steps | Some process results degrade while wafers wait |

### Contrasting Cases

| Case | Set-up | Prediction | Deciding feature |
| --- | --- | --- | --- |
| **A: likely catch** | Independent thermometer, gap alarm, trained person, hours before harm | Good chance of catching | All four links are supported |
| **B: rubber stamp** | Approver sees 200 proposed changes per hour, nearly all correct | Likely to approve a bad one | 18 seconds each, and habit says "yes" |
| **C: matching screens** | Digital twin and dashboard share one sensor | Misses sensor drift | No independent clue |
| **Non-example of fallback** | A red stop button and an unread binder | Can stop, but cannot keep working in a controlled way | No named people, no practised method, no return check |

A stop button can be a sensible **safe hold**. It is only the first part of a fallback.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Name the four links of a catch. Explain how a long run without faults can weaken two of them.

> [!check]- Answer & Why  
> Visible, noticed, recognised, acted on in time. A long quiet run weakens **noticed**, because attention fades and nobody expects trouble. It weakens **recognised** and **in time**, because fault patterns and manual skills go unpractised.

> [!question] 2. Discrimination  
> Which is safer against a slowly drifting sensor?  
> (i) Three experienced people watching the controller screen.  
> (ii) One trained person comparing it hourly with a separate, checked instrument.

> [!check]- Answer & Why  
> **(ii).** Three people reading one wrong number still share $V = 0$ for this drift. More watchers can help with noticing, but cannot create a missing clue. The hourly check is safe only if the drift is slow compared with the checking gap.

> [!question] 3. Novel transfer  
> Software adjusts exposure dose on 12 lithography tools. One night engineer monitors all of them. Each tool raises 5 false alarms per hour. After a real alarm, the engineer needs 10 minutes to reach the tool and understand it, and each tool exposes one wafer per minute. The pitch says, "A human oversees everything." Predict the outcome and say who does what on a fault.

> [!check]- Answer & Why  
> **Prediction: late or missed catches.** There are $12 \times 5 = 60$ false alarms per hour, one per minute on average, which buries the real one. Even after noticing it, 10 minutes means about 10 more wafers exposed on the faulty tool.
>
> **One sound assignment:**
>
> - **Software:** automatically hold the affected tool when an independent measurement disagrees.
> - **Night engineer:** confirm the alarm, keep the tool held and check which wafers ran since the last good measurement.
> - **Process engineer on call:** decide what happens to suspect wafers and approve a restart.
> - **Equipment technician:** repair the cause.
> - **Before launch:** cut false alarms, set how often wafers are independently measured, and drill the handover.
>
> Manual dose adjustment should not be the default fallback unless it has been shown safe. A held tool may be the better choice.

> [!question] 4. Spiral link: the "99% accurate" inspector  
> An automatic inspector checks 1,000 wafers, of which 10 are bad. It catches 99% of bad wafers and wrongly flags 2% of good ones. A person reviews every flag. What share of flags are false, and which link is at risk?

> [!check]- Answer & Why  
> True flags: $10 \times 0.99 = 9.9$. False flags: $990 \times 0.02 = 19.8$. False share: $19.8 / (9.9 + 19.8) \approx 0.67$.
>
> About two of every three flags are false. The reviewer may learn to dismiss them, which weakens **recognised**. Also, the 0.1 bad wafer per 1,000 that is missed on average never reaches this reviewer at all, because it raises no flag.

> [!question] 5. Spiral link: cross-examine the smart-control pitch  
> "Our self-tuning controller has a digital twin, and your operator can take over at any time." Write three questions that test the last claim.

> [!check]- Answer & Why  
> Strong questions target separate weak points:
>
> 1. **What can the operator see that does not come from the controller's own sensors and model?** This tests visibility.
> 2. **How long does a takeover take, compared with the time until harm, including loop delay?** This tests whether action can arrive in time.
> 3. **When did an operator last run this manually, under conditions like a real fault?** This tests skill and the fallback itself.
>
> Also worth asking: what happens outside the validated operating range? "Can take over" describes permission. It does not show ability.

### Retention Anchors

**Primitives**

- **Role:** operator, approver, monitor or exception handler
- **Catch chain:** visible → noticed → recognised → acted on in time
- **Graceful fallback:** trigger, safe hold, named people, independent view, ordered actions, checked return, practice

**Causal edges**

- Rare faults and passive watching → weaker noticing
- Less practice → slower, weaker diagnosis
- Shared sensor or model → views fail together
- Manual rate below arrival rate → backlog grows
- Small recovery margin → long recovery after a short outage

**Refuted misconceptions**

- "A supervisor guarantees a catch." A person is a chain of links, and any one can break.
- "Automation removes the need for skill." It changes which skills are needed and makes them harder to keep.
- "A digital twin is a second opinion." Not if it shares the same bad input or faulty model.
