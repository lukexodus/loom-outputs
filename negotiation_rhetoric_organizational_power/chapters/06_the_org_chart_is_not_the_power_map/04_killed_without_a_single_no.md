## Killed Without a Single No

### Advance Organizer

In January, the operations chief at a software company announces that two customer support teams will merge into one by summer. Heads nod and nobody objects. In September there are still two teams.

This unit explains how that happens. So far in this chapter you have asked who is involved and how they are connected:

| You already ask | What it tells you |
| --- | --- |
| Who has sign-off authority? | Who may formally say yes |
| Who is depended on and hard to replace? | Who has leverage |
| Who are the brokers and gatekeepers? | Who carries or filters what moves between people |
| **New here: who can stop this by doing nothing?** | **Why an unopposed plan can still die** |

**Refresher:** a broker links people who otherwise have little contact, and a gatekeeper controls what or who gets through to others.

> [!question] Entry Prediction  
> The operations chief, Dana, has final sign-off on the merger. Nine months on, nothing has changed and no one has objected. Write down your best explanation, and name one fact you would check.

> [!check]- Answer & Why  
> A strong first hypothesis is that something the merger needed **never happened**, so the old setup simply carried on. That requires no enemy and no argument.
>
> It is still only a hypothesis. Rival explanations include Dana dropping the idea, or the work being under way but slow. A useful check is to list every step that had to happen before Dana could sign, and find the first one that did not.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete case

All cases in this unit are invented. At Harbor Software, the merger needed four things:

1. **A budget line.** Marco, a finance controller two levels below Dana on the org chart, writes the agenda for the quarterly budget meeting. In March and again in June, the merger was "moved to next quarter."
2. **New job descriptions.** Priya, the HR director, must approve them. They are sitting in her queue.
3. **A plan to combine two ticketing systems.** Lena, the IT head, must write and approve it. She said, "Happy to, after the security audit."
4. **Dana's signature.** Nothing has reached Dana to sign.

Meanwhile payroll ran, both team leads kept their jobs, and both ticketing systems kept working. Keeping two teams required nothing from anyone.

#### Step 2: The picture

```mermaid
flowchart LR
    P["Merger announced"] --> M{"Marco: on the budget agenda?"}
    M -->|yes| H{"Priya: jobs approved?"}
    H -->|yes| L{"Lena: system plan ready?"}
    L -->|yes| D{"Dana: signs?"}
    D -->|yes| C["One team"]
    M -->|not listed| S["Two teams continue"]
    H -->|not yet| S
    L -->|not yet| S
    D -->|no action| S
```

There is one path to change and four ways to stay put. None of the four requires the word "no."

#### Step 3: Name the parts

- **Default:** what happens if no one makes a new decision or takes a new step. Here, two teams. You have met this idea as the *no-deal consequence*; the default is that consequence for a proposal.
- **Veto player:** a person or group whose yes or action is required, with no usable way around them. If they withhold it, the change does not happen. (The term is associated with the political scientist George Tsebelis.) Silence from a veto player works like a no for as long as it lasts.
- **Agenda control:** the power to decide what gets considered, when, and in what form. Marco did not have to reject the merger. He only had to leave it off the list.

**The invariant rule:** a change happens only if every required step happens. Otherwise the default holds.

#### Step 4: The stop test, fully worked on Lena

| Question | Answer for Lena | Why ask it |
| --- | --- | --- |
| 1. What is the default? | Two teams, two systems | It shows what inaction produces |
| 2. What step is required? | A system combination plan | Without a required step, there is nothing to withhold |
| 3. Who controls it? | Lena | Influence must attach to a specific step |
| 4. If she does nothing, is there another usable way? | No one else is authorized to write or approve it | This separates a veto from a mere opinion |
| 5. How does she fare under default versus change? | The change adds risk during her audit | This suggests why she might wait |

**Conclusion:** Lena is a veto player, at least for now. Row 4 establishes that. Row 5 is an *inference* about her motive, which still needs checking.

**What follows for action:** ask for a start date tied to the audit's end. You might also offer a package trade, where Operations lends IT two analysts for audit preparation and IT commits to that date. If Dana can and will order the work done now, Lena's veto is weaker than it looks, although forcing it may carry costs.

#### Step 5: Your turn, with part of the work done

A clinic director wants new nursing shifts. The change needs the staff committee to discuss it, payroll to create new shift codes, and the director to sign. Only the committee chair can add items to the committee's agenda. The default is the current schedule. The chair says, "Interesting idea," and three monthly agendas go out without it.

> [!question] Faded Example  
> Questions 1 to 3 are done: the default is the current schedule, the required step is committee discussion, and the chair controls it. **Complete questions 4 and 5.** Then say what you would ask the chair.

> [!check]- Answer & Why  
> **4.** Check for another route, such as members adding items by petition or the director being able to skip the committee. If none exists, the chair is a veto player *through agenda control*.
>
> **5.** You do not yet know. Possibilities include a heavy agenda, a chair who benefits from current shifts, or worry about being blamed by nurses. These are rival explanations, not findings.
>
> **Ask:** "Which meeting can this go on, and what would you need from us to list it?" A date, or a condition you can meet, supports ordinary caution or workload. A fresh obstacle each time you remove one makes deliberate stalling more likely, though it does not prove it.

### First-Principles Mechanism & Misconceptions

#### Why doing nothing is so powerful

1. **The default runs itself.** Contracts renew and systems stay on. Change needs someone to spend time and attention.
2. **Waiting leaves little trace.** A busy person and a deliberate staller can send identical emails.
3. **For someone who prefers the default, delay is success.** They need not win the argument.
4. **Required steps pile up.** Suppose each of four steps has a 9 in 10 chance of happening this quarter, and the chances are independent (one does not affect another). Of 100 such plans, 90 clear the first step, 81 the second, about 73 the third, and about **66** the fourth. At 7 in 10 each, the counts are 70, 49, about 34, and about **24**.

So even mildly willing people can add up to a stalled plan.

#### Agenda control shapes *which* change, too

A director scores three options: keep the current vendor (5), Vendor B (6), Vendor C (9). Sam, who prepares the agenda, prefers B and writes: "Switch to B, or stay?" The director picks B, because 6 beats 5. C was never on the table.

This works only if the director does not know about C, cannot add it, or does not think to ask.

#### Misconception 1: "No one opposed it, so it has support"

> [!question] Predict  
> A manager asks twelve people, "Any objections?" There is silence. What has the manager learned?

> [!check]- Answer & Why  
> **Refute:** only that no one objected aloud at that moment. Silence fits support, indifference, not having read the proposal, reluctance to disagree with a boss, and a plan to wait it out.
>
> **Repair:** ask each person who controls a required step for a specific action by a specific date. "Priya, can you return the job descriptions by the 14th?" tests far more than "Are we all good?"

#### Misconception 2: "Only the final decision maker matters"

> [!question] Predict  
> Dana is enthusiastic and has sign-off authority. Is that enough?

> [!check]- Answer & Why  
> **Refute:** no. Dana never received anything to sign, and in the vendor case the decider chose only among what was put forward.
>
> **Repair:** start at the final signature and trace **backward**: what must land on that desk, and who can keep it from arriving? The org chart alone will miss people like Marco, who sits low on it but controls a necessary opening.

#### Two more traps

**"A good enough argument will get it through."** An argument cannot work on someone who never hears it because it is not listed. It may also fail with someone who understands it perfectly and is better off under the default.

**"If the plan creates enough value, no one will block it."** Say the merger is worth $120,000 to Operations and costs IT $20,000. The total gain is $100,000, but IT still does better under the default. Even after you fix that loss, people can stall while arguing over who gets how much of the gain.

#### Moving the default with a memo

In *The Memo as a Move*, wording was an action. Compare:

| Memo line | If the reader stays silent |
| --- | --- |
| "Please confirm approval by Friday so we can start Monday." | Nothing starts |
| "We start Monday unless you raise a specific problem by Friday." | The change proceeds |

The second line works only if the sender truly has authority to proceed without the reader's yes. Sent to a real veto player, it cannot complete their step, and it may be resented as a fait accompli (acting first and presenting it as settled).

### Contrasting Cases

#### Case A: The deal that renews itself

A buyer pays a supplier $200,000 a year. The contract renews at 4\% more ($208,000) unless both sides sign a change, or either side gives notice to end it by a set date. The buyer asks for a price freeze. The supplier's salesperson says, "Love it, our lawyers are looking."

- **Default:** renewal at $208,000, which favors the supplier.
- **Veto player:** whoever must approve the change on the supplier's side. This is the *table behind the table*: the person you talk to still needs ratification (approval from those they answer to).
- **Leverage move:** suppose another supplier would cost $205,000 including switching costs. Sending notice before the date changes the default from "renew" to "end." Now waiting threatens the supplier's account.

The supplier can still refuse a new deal. The change is in **who pays for delay**. Without a workable alternative, sending notice could hurt the buyer badly.

#### Case B: The statement nobody blocked

At 9 a.m. a delivery app learns it double-charged some customers. A notice is drafted. Legal says, "Reviewing." Finance says, "Let's get an exact count." By 6 p.m. customers are posting screenshots, and the company has said nothing.

- **Default:** silence.
- **Veto players:** Legal and Finance, if both approvals are required.
- **Repair, agreed before any crisis by people with authority to set it:** a short notice (what we know, what we don't, when we will update) goes out within two hours unless an approver identifies a specific false or legally harmful sentence.

The approvers can still stop a bad sentence, but general hesitation no longer stops the whole notice.

#### Non-example: The loud critic

A senior designer attacks a new expense tool in every meeting. Her approval is not required. Finance buys it and switches off the old form on schedule.

|  | Supplier's approver | Legal, in the app case | Loud designer |
| --- | --- | --- | --- |
| Says no openly? | No | No | Yes, often |
| Required step? | Yes | Yes | No |
| Can stop by doing nothing? | Yes | Yes | No |
| Veto player? | **Yes** | **Yes** | **No** |

The designer may still matter if she can sway someone who *does* control a step. That is informal influence, which is different from holding a veto.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> In three sentences or fewer, explain how a proposal with no opponents can fail. Use *default*, *veto player*, and *agenda control*.

> [!check]- Answer & Why  
> The **default** continues unless required steps are taken. A **veto player** controls one of those steps with no usable way around, so their inaction stops the change. Someone with **agenda control** can keep it from being considered at all, or decide which version is considered.
>
> The key causal point is that change needs action, while staying put often does not.

> [!question] 2. Discrimination  
> Who can stop the proposal alone?  
> (a) A vice president who dislikes it, whose approval is not needed.  
> (b) An assistant who alone decides what reaches the board, where board approval is required and there is no other route.  
> (c) A manager whose signature is needed, but whose deputy can sign equally well and independently.

> [!check]- Answer & Why  
> **(b).** Rank is irrelevant: agenda control plus no other route creates a veto.
>
> (a) has an opinion but no required step. (c) has a substitute, so the manager's inaction alone does not stop it. If neither manager nor deputy will sign, the step is blocked.

> [!question] 3. Novel transfer  
> In an apartment building, 80% of residents surveyed favor solar panels and none oppose. Installation needs a board vote, then a utility application filed by the property management company. The board president sets the agenda. The management company earns a fee for handling the current electricity billing, which solar would shrink. A year passes with no panels.
>
> Identify the default, the possible veto players, the agenda controller, and a possible hidden incentive. Then name one check and one move.

> [!check]- Answer & Why
>
> - **Default:** current electricity arrangement and billing.
> - **Possible veto players:** the board (its vote is required), the management company (if no one else can file), and the president (if no one else can list the item).
> - **Agenda controller:** the president.
> - **Possible incentive:** the company loses fee income under solar. This is an inference. The fee does not show that the company stalled, especially if the item never reached the board and the company was never asked to file.
> - **Check:** find the first step that did not happen. Was it ever listed? Do the building rules let residents force an item onto the agenda, or let another party file?
> - **Move:** if the rules allow it, petition to list the vote, and include a filing deadline and a named backup filer in the motion.
>
> The 80% survey shows stated preference. It moves no required step by itself.

> [!question] 4. Spiral link: the table behind the table  
> Your counterpart says, "Looks great. I just need to run it by our board." Six weeks pass. Give two rival explanations, then draft a short message that tests them.

> [!check]- Answer & Why  
> **Rivals:** the item is waiting for a crowded agenda, or your counterpart expects resistance and has not submitted it. Other reasonable rivals include the board preferring its current arrangement.
>
> **Message:** "So we can plan, which board meeting will this be on, and who adds it to the agenda? Is there anything the board would need from us to approve it? Could you let us know by Friday?"
>
> It asks about the actual step and its owner, and offers a face-saving way to report a problem. A firm date and a request for materials point toward process. Continued vagueness raises your concern but proves nothing. Mention an expiring offer only if it really will expire and you are prepared to let it.

### Retention Anchors

**Primitives**

- **Default:** what happens if nothing new is decided or done.
- **Veto player:** a required yes or action with no usable way around.
- **Agenda control:** power over what is considered, when, and in what form.

**Causal edges**

- Required step + no substitute or override → inaction blocks change.
- Control of the agenda → control over whether, and which version, gets decided.
- Change the default → change who pays for delay.
- More required steps → more places to stall.

**Refuted misconceptions**

- Silence is not support.
- The final signer is not the only person who matters.
- The org chart does not show every point where a plan can stop.
- A sound argument or a larger total gain does not remove an incentive to wait.

**One question to carry:** *If this person does nothing, what happens, and is there another way?*
