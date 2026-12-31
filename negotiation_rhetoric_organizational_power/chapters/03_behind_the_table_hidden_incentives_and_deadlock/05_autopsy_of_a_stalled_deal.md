## Autopsy of a Stalled Deal

### Advance Organizer

**Goal.** Given talks that have stopped moving, you will name what is holding them, show what rules out the other causes, and pick a remedy that fits.

**What you already know (one line each):**

- **Corners ("Final Offer"):** a loud public "never" can trap its speaker, and a *face-saving exit* lets them move without visibly backing down.
- **Negotiator's dilemma:** sharing what you care about can uncover better deals, but it can also be used against you.
- **The table behind the table:** the person across from you may need *ratification*, meaning approval from people who aren't in the room.
- **When the number becomes the job:** people protect the score they are judged on, even when that hurts their organization.

**When to use this.** Use it when offers repeat, meetings recur with no change, or an agreed plan never starts. All cases below are invented for teaching.

> [!question] Entry Prediction  
> Lena, head of operations, wants to merge two customer support teams, which would save the company $15,000 a month. Marco manages one team. The merge would move 8 of his 12 people elsewhere, and his pay grade depends on team size. He has no sign-off authority over the merge.
>
> Lena has offered a training budget, then new software. Each time, Marco raised a fresh objection. She now plans to offer a bigger software budget.
>
> **What do you predict will happen, and why?**

> [!check]- Answer & Why  
> **Most likely the stall continues.** None of the offers touches what Marco stands to lose: the team size behind his pay grade. This looks like a gap between the firm's interest and his own.
>
> It is still an inference. His objections could be real problems that nobody has solved. To tell the two apart, check whether solving an objection changes his position, or only produces the next one.
>
> Notice also that the org chart gives Marco no veto, yet the merge is not moving. The chart shows reporting lines and formal authority. It does not show everyone who can slow a change.

### Conceptual Why + Worked Example

#### Why diagnose before acting

A stall is a symptom, like a fever. Different causes look alike from outside ("they keep saying no") but need different treatments. A concession helps only if the thing you give up is what is actually missing.

Two terms carry this unit:

- **Deadlock type:** the kind of cause holding a stall in place, which tells you what would have to change for talks to move.
- **Discriminating evidence:** an observation that you would expect if one cause were true, but not if its rivals were. "They rejected our offer" fits every cause, so it discriminates nothing.

#### The five types

| Type | Plain meaning | Evidence that points to it | Matched remedy |
| --- | --- | --- | --- |
| **No overlap** | No deal beats both sides' fallbacks | Checked fallbacks still leave a gap after every tradable issue is counted | Walk away, or change a fallback |
| **Missing information** | A workable deal exists but nobody has found it | Wrong or untested guesses; new options appear once someone explains *why* | Ask, share in turns, offer several packages |
| **Commitment trap** | A side would accept the substance but has ruled it out publicly | Private "yes," public "no"; the same terms pass under another description | Face-saving exit |
| **Incentive conflict** | The organization gains, but the person deciding or advising loses | A personal loss tied to the deal; resistance that survives each fix | Take the decision to the principal (the person they act for) |
| **Approval block** | Someone else's yes is missing | Agreement at the table, then delay or new demands that match an absent group's worries | Learn the approver's limit and design within it |

Run **all five** checks. Finding one cause does not clear the others.

```mermaid
flowchart TD
    S["Talks have stalled"] --> O["Separate observations from inferences"]
    O --> A{"Does every package fail<br/>someone's fallback?"}
    O --> B{"Is a workable deal hidden<br/>by untested guesses?"}
    O --> C{"Privately acceptable but<br/>publicly ruled out?"}
    O --> D{"Does the decider or adviser<br/>lose while the firm gains?"}
    O --> E{"Is another person's<br/>yes missing?"}
    A -- yes --> RA["Walk away or change a fallback"]
    B -- yes --> RB["Ask and test packages"]
    C -- yes --> RC["Build a face-saving exit"]
    D -- yes --> RD["Go to the principal"]
    E -- yes --> RE["Design an approvable deal"]
    RA --> Z["List every surviving cause, then order the remedies"]
    RB --> Z
    RC --> Z
    RD --> Z
    RE --> Z
```

#### Worked example: the laundry contract

**Case file.** Bayside Clinic and Northwind Linen are renewing a contract for 10,000 kg of laundry a month.

- Northwind offers 24-hour return and says it needs at least $2.20 per kg.
- Bayside holds a written quote from a rival at $2.00 per kg with 48-hour return.
- Slower return would force Bayside to hold extra linen, costing $1,500 a month.
- Northwind's owner recently emailed all clients: "We never go below $2.20."
- Bayside's director and Northwind's owner can each sign alone. Neither is paid or rated on the price per kg.

Both have repeated their numbers for three weeks.

**Step 1: Find each side's real limit on the current package.**

Bayside's fallback costs $10{,}000 \times 2.00 + 1{,}500 = 21{,}500$ dollars a month. So its *reservation point* (the worst deal it should still accept) for 24-hour service is $2.15 per kg. Northwind needs $2.20.

*Why this step:* you compare a deal with the fallback, not with the opening demand. On this package there is a $0.05 gap. Neither side should concede across it: Bayside would do worse than its rival quote, and Northwind (if its number is true) worse than its own limit.

**Step 2: Test that number before declaring "no overlap."**

Bayside asks *why* $2.20. The owner explains that 24-hour return requires a night shift. With 48-hour return, the true minimum is $1.90.

*Why this step:* "No overlap on this package" is not "no overlap." You have to check other packages.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 235" role="img" style="width:100%;max-width:640px;height:auto" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>Price ranges for two service packages (svg_diagram)</title>  
<desc>With 24-hour service the clinic pays up to 2.15 and the supplier needs 2.20, leaving a gap. With 48-hour service the clinic pays up to 2.00 and the supplier needs 1.90, creating an overlap.</desc>  
<text x="60" y="22" font-weight="bold">24-hour service</text>  
<rect x="60" y="34" width="390" height="16" fill="`#3b82f6`" fill-opacity="0.35" />  
<text x="68" y="46">clinic pays up to 2.15</text>  
<rect x="515" y="54" width="65" height="16" fill="`#f59e0b`" fill-opacity="0.45" />  
<text x="444" y="66" text-anchor="end">supplier needs at least 2.20</text>  
<rect x="450" y="30" width="65" height="44" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="482" y="88" text-anchor="middle">gap 0.05</text>  
<text x="60" y="110" font-weight="bold">48-hour service</text>  
<rect x="60" y="122" width="195" height="16" fill="`#3b82f6`" fill-opacity="0.35" />  
<text x="68" y="134">clinic: up to 2.00</text>  
<rect x="125" y="142" width="455" height="16" fill="`#f59e0b`" fill-opacity="0.45" />  
<text x="572" y="154" text-anchor="end">supplier needs at least 1.90</text>  
<rect x="125" y="118" width="130" height="44" fill="none" stroke="currentColor" stroke-dasharray="4 3" />  
<text x="190" y="176" text-anchor="middle">overlap 0.10</text>  
<path d="M60 192H580 M125 188V196 M255 188V196 M450 188V196 M515 188V196" stroke="currentColor" fill="none" />  
<text x="125" y="210" text-anchor="middle">1.90</text>  
<text x="255" y="210" text-anchor="middle">2.00</text>  
<text x="450" y="210" text-anchor="middle">2.15</text>  
<text x="515" y="210" text-anchor="middle">2.20</text>  
<text x="580" y="228" text-anchor="end">dollars per kg</text>  
</svg>

**Step 3: Clear or keep each suspect.**

| Suspect | Verdict | Discriminating evidence |
| --- | --- | --- |
| No overlap | **Cleared** | The 48-hour package has a $1.90 to $2.00 *zone of possible agreement* (the range both prefer to their fallbacks) |
| Missing information | **Present** | The night-shift reason was unknown, and it opened a new option |
| Commitment trap | **Present** | The owner can deliver at $1.90 but has publicly ruled out anything below $2.20 |
| Incentive conflict | **Cleared** | Neither decider is paid or rated on price |
| Approval block | **Cleared** | Both can sign alone |

**Step 4: Match remedies, one per surviving cause.**

- *Missing information:* put the 48-hour option on the table.
- *Commitment trap:* sell it as a separately named "scheduled 48-hour service." The public $2.20 line can stand for 24-hour work. This is honest because the service really is different.

*Why both:* finding the package without an exit leaves the owner cornered. An exit without the package gives him nowhere to go.

**Step 5: Expect the fight that remains.**

The new package creates a $(2.00 - 1.90) \times 10{,}000 = 1{,}000$ dollar monthly *surplus* (total gain over both fallbacks). Who gets it is still open. At $1.95 each side gains $500, but nothing forces that split. Creating value does **not** remove the contest over dividing it.

### Faded Example

**Case file.** Ana, operations director, has formal sign-off for merging the East and West dispatch desks. Ben manages East and would lead the merged desk at the same pay.

- Ben has agreed twice in meetings. Both times he said, "Let me run it past the team," then returned with new conditions about weekends.
- Under the plan, East dispatchers would work one weekend in two instead of one in four.
- Cora, a senior dispatcher with no direct reports, builds the schedules and trains every new hire. The last change she opposed quietly fell apart.
- Ben has made no public statement. Ana has never spoken with Cora or the team.

**Done for you:**

- **No overlap: not shown.** Ben accepted the outline, and nobody has yet tested other weekend arrangements.
- **Commitment trap: cleared.** There is no public position that anyone must reverse.

> [!question] Your turn: finish the autopsy
>
> 1. Is there an incentive conflict? Cite evidence.
> 2. Is there an approval block? Who is the approver?
> 3. Is any other cause present?
> 4. What remedy would you use, and what should Ana avoid?

> [!check]- Answer & Why
>
> 1. **Little sign of it.** Ben keeps his pay and would lead the merged desk. This does not prove he has no personal stake, but nothing observed points to one.
> 2. **Yes.** He agrees, consults the team, then returns with demands that track the team's weekend burden. The team's acceptance is needed in practice, and Cora is likely central to it. *[Inference]* Her past influence does not prove she opposes this plan.
> 3. **Missing information.** Ana does not know what weekend arrangement the team could accept, or what they would trade for it.
> 4. Ask Ben to bring Cora and the team in. Learn their limit and priorities, then build a schedule inside the set of deals they would approve, perhaps with fewer weekends or something they value in exchange.
>
> **Avoid** ordering it through on sign-off alone, or giving Ben more on unrelated items. Formal authority can announce a change without securing the cooperation that makes it run.

### Boundary Conditions & Failure Modes

**The evidence may fit several causes.** Shifting objections can mean an incentive conflict, an approval block, or a real unsolved problem. Run a small test: solve one objection, ask who else must agree, and see what each answer changes. If you still cannot tell, say "undetermined."

**A claimed limit is not a checked limit.** "That is our final price" may be a bluff. Ask what can be verified about their fallback before you declare no overlap.

**Delay can be someone's best option.** If keeping things as they are beats every offer for one side, there is currently no overlap. More meetings will not help. Something must change that fallback, such as a real deadline.

**Your test can worsen the stall.** Challenging a public "never" in front of others may harden it, so raise it privately. When asking about priorities, share in small, matched steps instead of revealing your reservation point.

**A better argument is not a universal remedy.** A sharper slide deck can fill an information gap. It does not restore Marco's pay grade or give a cornered owner a way out.

**This is a working checklist, not a complete theory.** Some stalls involve causes outside these five. When several causes apply, a useful rule of thumb is to establish who must say yes before designing the package.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the gym closure  
> A gym posted, "No refunds for the closure. Full stop." A members' group demands a "refund" of one month's fee. The general manager, who can approve compensation and whose pay is unaffected, says privately that a free month is affordable and better than losing members. The group's leader says privately that members would be happy with a free month, but the group has demanded that the gym call it a refund. The leader can settle without a vote. Both already know these private views.
>
> Classify the stall, rule out the other four, and propose a remedy.

> [!check]- Answer & Why  
> **Commitment trap, on both sides.** The substance is privately acceptable, but the gym has publicly ruled out "refunds" and the group has publicly demanded one.
>
> - **No overlap** is ruled out: both would take a free month.
> - **Missing information** is ruled out: each knows the other's private view.
> - **Incentive conflict:** no sign, since the manager's pay is unaffected.
> - **Approval block** is ruled out: both can settle.
>
> **Remedy:** a joint announcement of a "complimentary month for affected members." The gym avoids visibly reversing, and the group can report a month's value won. Do not claim the closure cost members nothing or hide the terms. A larger concession is unnecessary because the value on offer is already enough.

> [!question] Problem 2: the café lease (transfer)  
> A café offers to renew at $4,000 a month for 24 months. The owner's leasing agent advises demanding $4,400, saying "the market is hot." The owner, who signs, has not run any numbers.
>
> - A new tenant would likely pay $4,300, after 3 empty months.
> - The agent earns $4,300 for a new lease and nothing for a renewal. The owner pays this fee.
> - The café can rent elsewhere at an equivalent of $4,150 a month, moving costs included.
> - Nobody has made a public statement.
>
> Treat the new-tenant estimate as sound. Diagnose the stall, cite your evidence, and choose a remedy.

> [!check]- Answer & Why  
> **The arithmetic.** The new tenant pays for $24 - 3 = 21$ months: $21 \times 4{,}300 = 90{,}300$. After the fee, the owner keeps $86,000. Renewal at $4,000 brings $96,000, which is **$10,000 more**.
>
> The owner's reservation rent is $86{,}000 / 24 \approx 3{,}583$ dollars. The café's is $4,150. The overlap is about $3,583 to $4,150.
>
> - **Incentive conflict: present.** The agent gains only if the renewal fails, and advises a price above the café's limit. This shows a motive, not proof of dishonesty.
> - **Missing information: present.** The owner does not know how her fallback compares.
> - **No overlap: ruled out** by the range above, even though $4,400 makes it look otherwise.
> - **Commitment trap: ruled out,** with no public position.
> - **Approval block: no sign,** since the owner signs.
>
> **Remedy:** put the comparison directly in front of the owner, ask the agent for recent comparable leases to test the "hot market" claim, and let the owner decide. The café should not concede to $4,400. The split inside the overlap can still be bargained.

### Retention Anchors

**Decision triggers**

| When you notice... | Check first |
| --- | --- |
| A gap between stated numbers | Checked fallbacks and other packages |
| Nobody has explained *why* | Missing information |
| A public "never" or "final" | Commitment trap |
| Objections that reappear after each fix | Incentive conflict, with approval block as rival |
| "Yes," followed by silence or new demands | Approval block |

**Invariants**

- A diagnosis needs evidence for the cause **and** against its rivals.
- A stall can have several causes.
- No side should accept less than its fallback just to end a deadlock.
- A bigger total still has to be divided.

**Error traps**

- **"Concede more."** First ask whether the concession touches the cause.
- **"Found the cause."** Finish all five checks.
- **"The boss signed, so it's done."** Ask whose cooperation is still needed.
- **"They said no, so there's no deal."** A rejected offer is one package, not all of them.

**One sentence to keep:** *Before you move on price, ask what would have to be true for each kind of stall, then go and look.*
