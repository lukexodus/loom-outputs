## The VP Who Could Not Get a Server

### Advance Organizer

**Where this fits.** Earlier units mostly asked what the other side wants and what they will do without a deal. This chapter moves inside an organization, where "getting a yes" may require action from several people who never sit at one table.

**Problem it solves.** A request is approved, a senior person wants it, and nothing happens. This unit teaches you to predict that before it happens.

**Refreshers.**

- From *Who Reports, Who Signs, Who Gets Hit*: a reporting line shows who answers to whom, sign-off authority shows who may approve, and stakeholders include those who bear the effects.
- From *Said, Done, or Guessed?*: keep what someone said, what someone did, and what you infer in separate piles.

> [!question] Entry Prediction  
> Dana is VP of Product and reports to the CEO. She needs a new **server** (a computer that runs a service other people connect to) within 10 working days. On Day 1 she signs the purchase, which is within her spending limit.
>
> The person who leads the team that sets up servers is Marco. He sits two levels below Dana on the org chart, in a different branch.
>
> Will the server be running by Day 10? Choose **yes**, **no**, or **cannot tell**, and name the one fact you most want.

> [!check]- Answer & Why  
> **Cannot tell.** The signature shows that Dana may spend the money. It does not show who has to do work after the money is approved, how busy they are, or what they need before starting. Marco's lower position says nothing about whether he will act this week. The most useful fact is **the list of people and steps the request must pass through**.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: what happened

The org chart shows these reporting lines:

| Person | Role | Reports to |
| --- | --- | --- |
| Dana | VP of Product | CEO |
| Victor | IT Director | Chief Technology Officer, who reports to the CEO |
| Marco | Infrastructure lead (runs the servers) | Victor |
| Priya | Security engineer | Victor |
| Lee | Systems engineer | Marco |

- **Day 2.** Dana's team files a **ticket** (a logged work request). It joins Marco's queue behind 14 others. His team finishes about 7 a week.
- **Day 3.** Dana sends Victor a well-argued memo showing the revenue at stake.
- **Day 4.** Victor replies, "Agreed. This is a priority."
- **Day 6.** The ticket has not moved.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![Left: a framed org chart with VP Dana near the top and Marco lower down. Right: colleagues queue at Marco's desk while Dana's request sits in his in-tray.](Attachments/ch06_it01_v1.webp)
*The chart ranks Dana above Marco. Her request still waits its turn at his desk.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

In the picture, the **official org chart** places **VP Dana** high up. The **queue at Marco's desk** shows where **Dana's request waits**. A real queue is usually a list on a screen, not people standing in line, but the order works the same way.

#### Representational: trace the route

```mermaid
flowchart LR
    A["Dana signs purchase"] --> B["Ticket filed"]
    B --> C["Marco's queue: 14 ahead"]
    C --> D["Priya: security review, needs a completed form"]
    D --> E["Lee: sets up server"]
    E --> F["Server running"]
    V["Victor says it is a priority"] -. "queue order unchanged" .-> C
```

Assume the queue is handled in order. At 7 tickets a week, clearing 14 takes 2 weeks, or 10 working days. Review takes 2 days and setup takes 1:

$$
10 + 2 + 1 = 13 \text{ working days}
$$

That misses Day 10 even if Priya's form is ready. It is not ready.

#### Worked example: finding what moves it

| Step | What you do | What it shows here | Why this step matters |
| --- | --- | --- | --- |
| 1 | Name the finished result | "Server running", not "purchase approved" | An approval can be complete while the result has not started |
| 2 | List every **stop** (a person or step it must pass through) | Queue, review, setup | The people above a stop are not always on the route |
| 3 | Ask what each stop needs | Priya needs a form; Marco needs a named owner for the server | A missing item halts work whatever the requester's rank |
| 4 | Ask what each person is judged on | Marco says his team is judged on outages | A rushed server with no owner adds risk to *his* results |
| 5 | Ask who can change the order, and check what they have done | Victor may, on paper. So far he has only said "priority" | A statement is not a reordered queue |

On Day 6, Sam, a product manager on Dana's team, asks Marco what would make this safe to start. Sam brings back the completed form and names an owner. Marco checks that a Finance request can wait three days, then moves Dana's ahead of it. Review runs on Days 7 and 8, and setup on Day 9.

Note the cost: helping Dana and protecting Marco's outage record created a workable deal, but Finance still waits longer. Finding value did not remove the contest over this week's hours.

**Observed:** the order changed after Sam supplied the items and Marco acted. **Inferred:** Marco's concern about outages was his main reason. He said so, but other reasons are possible.

#### Abstract: the invariant

Two terms name what you just traced.

- **Formal authority** is a right, attached to a position or written rule, to decide, instruct, approve, or refuse. Dana's spending signature and Victor's right to set IT priorities are examples.
- **Informal influence** is a person's practical ability to change whether, when, or how something happens, beyond what their written rights provide. Here, Victor in practice does not reorder the queue without first hearing from Marco.

One person can have both. Marco has limited formal authority over his team's work, plus informal influence over what his director does.

> **Rule:** A request moves when every required stop on its actual route acts. To predict movement, trace those stops and ask what will make each one act. Rank alone does not answer this.

### First-Principles Mechanism & Misconceptions

#### Why rank and movement separate

1. **A decision is not the work.** A signature permits spending. Someone still has to spend time and apply skill.
2. **Time is limited.** Moving one request earlier moves something else later.
3. **People answer to different measures.** Dana is pressed by a launch date. Marco reports being judged on outages.
4. **Knowledge sits unevenly.** Marco knows the risks of an unowned server better than Dana does. Senior people may therefore ask him before acting.
5. **Habit fills gaps in the rules.** If a director always checks with one lead first, that practice affects outcomes even though no chart shows it.

#### Boundary conditions

- The chart predicts well when the route is short, routine, and the same as the reporting line.
- Formal authority still matters. Marco's goodwill cannot create a spending approval that he has no right to give.
- A delay alone does not show informal influence or opposition. The rival explanation may be a full queue.
- A junior person is not automatically influential. Test whether their action or advice changes *this* request.

#### Misconception 1: "The org chart shows who has power"

> [!question] Predict  
> A company redraws its chart so that the data team reports to a new Chief Data Officer. For years, sales managers have asked Grace, an IT manager, for urgent reports. Grace stays in IT. What is likely to happen to urgent requests next week?

> [!check]- Answer & Why  
> **Refute:** Do not assume they will follow the new lines. Redrawing the chart changes formal authority, but it does not by itself move Grace's know-how or people's habit of asking her.
>
> **Repair:** Watch where requests go and whose advice the data team follows. Treat "they will still ask Grace" as a prediction until you observe it.

#### Misconception 2: "A senior title guarantees compliance"

> [!question] Predict  
> Dana asks the CEO to email Marco: "Do this now." The security form is still blank, and the written rule forbids setup without review. Will the server be running today?

> [!check]- Answer & Why  
> **Refute:** No, not while the rule is followed. The CEO may change Marco's priorities, but the email does not fill in the form or perform the review.
>
> **Repair:** Separate what seniority can change (priority, perhaps the rule itself) from what still has to be done (information, review, setup). Pressure from above can also cost goodwill on the next request.

#### A related trap: "A better argument will move it"

Dana's revenue memo may have been accurate and well reasoned. It went to Victor, and it did not supply the form, name an owner, or address the outage risk. Good logic (**logos**) helps when it reaches someone who can act and answers what holds them back. It does not cancel that person's incentives.

### Contrasting Cases

| Case | What the chart suggests | What the route shows | Diagnosis |
| --- | --- | --- | --- |
| **Failed reorganization:** a new regional head announces one shared sales process; teams keep using the old one after Ken, a long-serving sales operations analyst, tells them it loses orders | The regional head's instruction settles it | Teams act on Ken's advice | Formal authority issued the change; **informal influence** shaped its use |
| **Crisis-comms blunder:** a communications director approves "No other batches are affected" without asking Rosa, a quality technician; Rosa's records later show a second batch | The director's sign-off is enough | Sign-off was enough to publish, but not to make the claim true | **Formal authority** moved the wrong result; "accurate statement" required Rosa's check |
| **Stalled deal:** two VPs shake hands; a junior finance analyst will not register the supplier until tax documents arrive, as written policy requires | The VPs have closed it | Payment cannot start without registration | Mainly **formal authority** held by a junior role, not informal influence |
| **Non-example:** everyone likes Jo, but Jo's work and advice have no effect on the server request | Jo has no sign-off | Nothing changes if Jo supports or opposes it | Popularity alone is not informal influence *over this request* |
| **Chart works:** a manager approves a direct report's leave within policy, and the system records it | One approval is enough | The route matches the reporting line | Formal authority predicts the outcome well |

Ken may be right or wrong about lost orders. His influence concerns what people do, not whether his claim is true.

#### Faded example

> [!question] Complete the trace  
> At 2 p.m., a marketing VP approves a correction to a false price on the company website and wants it live by 5 p.m.
>
> - The legal reviewer must clear the wording. She is free at 4 p.m. and needs 30 minutes.
> - Only the web developer on duty can publish it. Publishing takes 15 minutes. He is repairing a payment failure, and his lead, Ana, has told him to finish that first. He expects to finish at 5:30.
>
| Item | Your answer |
| --- | --- |
| Finished result | Correct price visible on the website |
| Stop 1 | VP approval: complete |
| Stop 2 | ______ |
| Stop 3 | ______ |
| Earliest finish if nothing changes | ______ |
| What could change it | ______ |

> [!check]- Answer & Why
>
> - **Stop 2:** legal clearance, finished at 4:30.
> - **Stop 3:** developer publishes, after the payment repair.
> - **Earliest finish:** 5:30 plus 15 minutes is **5:45**. Legal review can happen while the repair continues, so the two waits are not added together.
> - **What could change it:** whoever has the right to reorder the developer's work, probably Ana, could choose to interrupt the repair, or another qualified person could be authorized to publish. Ask what delaying the payment repair would cost. The VP's title does not answer that.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why an approved request from a senior person can still fail to move. Define formal authority and informal influence in your answer.

> [!check]- Answer & Why  
> Approval settles only one stop. The result may still require other people's time, information, and action. **Formal authority** is a position-based or written right to decide, instruct, approve, or refuse. **Informal influence** is a practical ability to affect the outcome beyond those written rights. A complete answer traces the route and does not say that titles are irrelevant.

> [!question] 2. Discrimination  
> Classify each:
>
> - (a) A clerk rejects a claim because written policy requires a receipt.
> - (b) Department heads routinely revise plans after an assistant with no approval rights advises them to.
> - (c) A director is slow because 30 files are ahead of yours.

> [!check]- Answer & Why
>
> - (a) **Formal authority.** Low rank does not make a written power informal.
> - (b) **Informal influence.** The assistant's advice changes what formal decision-makers do.
> - (c) **Not enough information to show either.** A queue explains the delay. Evidence about who sets or changes its order would be needed.

> [!question] 3. Novel transfer  
> A hospital's chief nurse signs a new discharge form, to be used from Monday. A records clerk must add it to the computer system. Ward nurses usually follow the advice of Bea, a charge nurse, who says the form takes too long during shift change. Predict what could happen Monday, and say what you would do first.

> [!check]- Answer & Why  
> The route includes **signature → system entry → nurses filling it in**. The form cannot be used on screen until the clerk adds it. Once added, use may still be patchy, especially at shift change, if nurses follow Bea's advice.
>
> First, confirm whether the system entry is done and observe the form being completed. Then ask Bea what makes it slow. Her claim could be correct, so look for a shorter version or a better time to complete it. Another memo about why the form matters would not remove the time cost. "Nurses will not use it" is an inference until observed, and the hospital's written rules may require use.

> [!question] 4. Spiral link: Who Reports, Who Signs, Who Gets Hit  
> For the Day 1 to Day 9 server case, name a reporting line, a sign-off, and a stakeholder who bears a cost. Then state what route tracing adds.

> [!check]- Answer & Why
>
> - **Reporting line:** Marco reports to Victor.
> - **Sign-off:** Dana approves the purchase.
> - **Who bears a cost:** Finance waits three more days.
> - **What tracing adds:** the actual queue, review, and setup steps, including what each needs before it happens. Reporting and signing are inputs to the prediction, not the whole of it.

### Retention Anchors

**Primitives**

- **Formal authority:** a right attached to a position or written rule.
- **Informal influence:** practical effect on an outcome beyond written rights.
- **Trace:** finished result → required stops → what each needs → who can change the order → prediction.

**Causal edges**

- Signature → permission, not necessarily action.
- Full queue + unchanged order → delay, whatever the requester's rank.
- Missing information or review → halted step.
- Trusted advice → changed action, even without approval rights.

**Refuted misconceptions**

- ~~The org chart shows who has power.~~ It shows the official arrangement; check what actually happens to this request.
- ~~A senior title guarantees compliance.~~ Seniority may change priorities, but required work still has to happen.
- ~~A better argument is enough.~~ It must reach someone who can act and address what holds them back.
