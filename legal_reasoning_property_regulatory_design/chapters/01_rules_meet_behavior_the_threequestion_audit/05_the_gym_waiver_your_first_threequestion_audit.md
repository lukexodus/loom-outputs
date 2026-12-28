## The Gym Waiver: Your First Three-Question Audit

### Advance Organizer

**Goal.** You will take a short rule you have never seen, ask it three questions, and **commit to a prediction of what people will do** before you learn what happened.

**What you bring:**

- **Law in action** (ch01.it01): what a sign says and what people do on that street can differ.
- **Who bears the loss** (ch01.it02): when the borrowed camera falls in the river, someone ends up paying.
- **Purpose and loopholes** (ch01.it03): conduct can meet a rule's words and still defeat its purpose.
- **Rules and standards** (ch01.it04): a fixed line is easier to predict, while "reasonable" can fit unusual cases better.

**When to use this.** Use it for any short rule that moves a cost, grants a right or orders a behavior: a contract clause (one part of a written agreement), a house rule, a city regulation or a land arrangement.

**The three new questions:**

| Question | What it asks | What it stops you from skipping |
| --- | --- | --- |
| **Risk:** who pays? | If something goes wrong, whose money or body takes the hit? | The person who loses |
| **Loophole:** how is it sidestepped? | How can someone meet the words and defeat the purpose? | The clever move |
| **Enforcement:** what happens in practice? | Who must act, how often do they succeed, and what will people therefore choose? | The distance between paper and behavior |

> [!question] Entry Prediction  
> Mara signs a gym **waiver** (a sentence giving up, in advance, a right to ask for payment). It says the gym is not responsible for any injury from its equipment, "whatever the cause." Later the owner notices a fraying cable on one machine.
>
> A friend says: "That waiver is totally unfair. So it won't count, so the owner will replace the cable."
>
> Will the owner replace it? Which step in the friend's reasoning is weakest?

> [!check]- Answer & Why  
> You can't tell yet, and that is the point. The friend jumps from **"sounds unfair"** to **"has no effect"** to **"behavior changes."** Neither jump follows.
>
> A sentence that feels unfair may still stop injured people from asking for money. A sentence a court would refuse to apply does nothing to the owner unless someone brings the matter up. You need to know who pays, how the words can be used, and who will actually act.

### Conceptual Why + Worked Example

**Why three questions?** A rule changes behavior through a chain. It places a cost on someone, people look for the cheapest way around that cost, and the cost only arrives if somebody makes it arrive.

```mermaid
flowchart TD
    A["Read the rule: trigger, duty or permission, consequence, exceptions"] --> B["Risk: who pays?"]
    B --> C["Loophole: how is it sidestepped?"]
    C --> D["Enforcement: what happens in practice?"]
    D --> E["Commit: who will do what?"]
    E --> F["Name the fact that would change your mind"]
    F --> G["Only then look at the outcome"]
```

#### The rule and the facts

*The gym, the people and the numbers are invented for practice.*

> **Iron Yard Gym, Member Waiver**  
> Purpose: "Members accept the ordinary risks of exercise."  
> "I train at my own risk. Iron Yard is not responsible for any injury from the use of its equipment, whatever the cause."

- The owner sees a fraying cable. A new one costs ₱2,000.
- Picture 100 gyms that leave such a cable in place for a year. In 10 of them it snaps and injures someone.
- Each such injury costs ₱60,000 in treatment and lost pay.
- Assume a new cable removes this risk for the year.

#### Step 0: Take the rule apart

| Part | In this waiver | Why check it |
| --- | --- | --- |
| Trigger | There is an injury **and** it came from using equipment | Both must be true (all-of) |
| Effect | The gym need not pay | This is what the gym gains |
| Exception | None; "whatever the cause" pushes against any | Shows how far the words reach |

#### Step 1: Risk. Who pays?

First separate the risks. One sentence often covers several that behave differently.

| Risk | Who pays on paper? | Who can avoid it most cheaply? |
| --- | --- | --- |
| Mara strains her back lifting too much | Mara | Mara, who chooses the weight and feels the strain |
| The frayed cable snaps | Mara | The gym, which sees the machine daily and can replace it |

For the cable, **expected loss** (chance × size) is:

$$
\frac{10}{100}\times 60{,}000 = 6{,}000
$$

So ₱2,000 of prevention removes ₱6,000 of expected harm. The gym is the **cheapest risk avoider**. It is also well placed to spread repair costs across all members through fees.

*Why this step matters:* it shows that the waiver gives a sensible answer for the back strain and a poor one for the cable.

#### Step 2: Loophole. How is it sidestepped?

The stated purpose is that members accept **ordinary** exercise risks. The owner can leave a known bad cable in place and point to the sentence.

- **Words met:** the injury came from using equipment.
- **Purpose defeated:** Mara accepted the risks of exercising, and a known broken machine is a different thing.

The wording is **over-inclusive** (it reaches the cable, beyond its purpose). It is also **under-inclusive**: slipping on a wet shower floor is an ordinary gym risk, but it is not "use of equipment."

*Why this step matters:* comparing words with purpose shows what the owner can get away with on paper.

#### Step 3: Enforcement. What happens in practice?

The gym pays only if Mara, the **claimant** (the person asking), acts. Suppose that out of 100 injured members:

```mermaid
flowchart LR
    A["100 injured"] -->|"70 read the sheet and give up"| B["30 think they can still ask"]
    B -->|"15 find it too costly"| C["15 take it to court"]
    C -->|"7 lose"| D["8 get paid"]
```

The gym's expected payment for leaving the cable for one year is:

$$
\frac{10}{100}\times\frac{8}{100}\times 60{,}000 = 480
$$

Replacing costs ₱2,000. Ignoring the cable costs the gym ₱480 on average.

**How much enforcement would change the choice?** Let $p$ be the share of injuries where the gym ends up paying. The break-even point, where both choices cost the gym the same, is:

$$
2{,}000 = 0.10 \times p \times 60{,}000 \quad\Rightarrow\quad p = \frac{2{,}000}{6{,}000} = \frac{1}{3}
$$

The gym has a money reason to replace the cable only if more than about **33 in 100** injuries end in payment. Here it is 8.

*Why this step matters:* the sheet does much of its work before any court sees it, by persuading 70 people not to ask.

**Is the sentence even valid?** The sheet is only one source of rules. In the Philippines, for example, the Civil Code permits giving up rights, but not where that runs against law or public policy, among other limits. It also keeps carelessness in performing an obligation open to claims, subject to court judgment. [Inference] A court could well refuse to let this sentence protect a gym that ignored a cable it knew was bad. The result depends on the place and the facts. [conventuslaw](https://conventuslaw.com/report/philippines-invalid-waivers/)

#### Step 4: Commit

> **Prediction:** If money is the owner's main concern, he leaves the cable. Most injured members pay their own costs.  
> **What would change my mind:** more than 1 in 3 injuries leading to payment, or an owner who cares about member safety or fears losing members.

**Constructed outcome:** the cable stayed and later snapped. Mara reread the waiver, paid her own clinic bill and never asked the gym. One story does not prove the numbers. It shows how the mechanism can play out.

Notice what "Is it fair?" would have given you: a feeling about the sentence. The audit gave you a **person who loses, a move the owner can make, and a number that would change his choice**. Fairness still matters when you decide what the rule *should* be, but it does not tell you what the rule will *do*.

### Faded Example

Now a government agency's regulation. Complete the blanks.

> **City Health Office rule (invented):** "Every gym shall inspect each cable machine monthly and record the date in a logbook. A gym with any missing monthly entry shall be fined ₱5,000."

**Facts for one year:**

- Real monthly inspections cost the gym ₱7,200 in staff time.
- Writing a date costs almost nothing.
- Of 100 gyms, 20 get an inspector's visit.
- The inspector reads the logbook and does not touch the machines.
- Assume the gym cares only about money.

**Step 0 (done):** Trigger: a missing entry. Duty: inspect and record. Consequence: a ₱5,000 fine.

> [!question] Fill in the blanks
>
> 1. **Risk:** If a cable snaps, this rule makes ______ pay the member's injury costs.
> 2. **Loophole:** The gym can meet what gets checked by ______, which defeats the purpose of ______.
> 3. **Enforcement:** The expected fine for a blank logbook is ______. For a filled but false logbook it is about ______.
> 4. **Prediction:** The gym will ______.
> 5. The city doubles the fine to ₱10,000. Real inspections will ______.

> [!check]- Answer & Why
>
> 1. **Nobody new.** The fine goes to the city. The rule says nothing about paying the member, so other rules must answer that.
> 2. **Writing dates without looking**, which defeats the purpose of **finding bad cables**. This breaks the duty to inspect, but it satisfies the only thing anyone checks.
> 3. $\frac{20}{100}\times 5{,}000 = 1{,}000$ for a blank book. About **0** for a false one, because the inspector cannot tell.
> 4. **Fill the logbook and skip the inspections.** Faking costs almost nothing, against ₱7,200 for real checks.
> 5. **Stay about the same.** The expected fine for a blank book rises to ₱2,000, but a false entry still costs about nothing. A stricter rule raises compliance only if it changes the comparison people actually face. Here, checking the machines would change more than raising the fine.

### Boundary Conditions & Failure Modes

| When the audit can fail | What goes wrong | What to do |
| --- | --- | --- |
| One rule covers several risks | A single "who pays" answer hides differences | Audit each risk separately |
| People are not driven only by money | Pride, care, habit or reputation changes the choice | State your assumption and name what would overturn it |
| Chances are unknown | A precise-looking number misleads | Find the break-even point, then ask which side is plausible |
| Purpose is unstated or disputed | "Loophole" depends on which purpose you pick | Give a prediction for each purpose |
| Other rules apply | The sheet's words may not be the final law | Look for statutes, regulations and court decisions |
| You judge from one outcome | A 10-in-100 event may simply not occur | Judge the reasoning on what was known beforehand |

The audit supports a reasoned prediction. It does not guarantee one, and it does not replace legal advice in a real dispute.

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back. Write your prediction before opening either answer.

> [!question] Unassisted Problem: The Boarding-House Pipe  
> **Clause:** "The boarder pays the full cost of any plumbing repair in the boarder's room, whatever the cause." Stated purpose: "So boarders take care of the fixtures."
>
> **Facts:**
>
> - An old pipe inside the wall is corroded, and only the landlord knows.
> - Replacing it now costs ₱4,000.
> - Of 100 such pipes, 50 burst within the year. Each repair costs ₱12,000.
> - The landlord holds an ₱8,000 deposit and keeps it after a burst.
> - Of 100 boarders who lose a deposit this way, 5 get it back.
> - Assume the landlord never collects the other ₱4,000, pays no other dispute costs and cares only about money.
>
> Run all three questions. Will he replace the pipe?

> [!check]- Answer & Why  
> **Risk:** On paper the boarder pays. The landlord is the cheapest avoider, since he knows about the pipe and controls the wall. Expected harm is $0.50 \times 12{,}000 = 6{,}000$, more than the ₱4,000 to prevent it.
>
> **Loophole:** He leaves the pipe and bills the burst. The words are met, but the purpose is defeated, because no amount of care by the boarder protects a hidden corroded pipe.
>
> **Enforcement:** He already holds the money, so the **boarder** must act to get it back. On average the landlord keeps $0.95 \times 8{,}000 = 7{,}600$. His net cost per burst is $12{,}000 - 7{,}600 = 4{,}400$. His expected cost of waiting is $0.50 \times 4{,}400 = 2{,}200$.
>
> **Prediction:** He does **not** replace it, because ₱2,200 is less than ₱4,000.
>
> **What would change it:** If he had to bear the full repair, waiting would cost ₱6,000 and he would replace the pipe. The key detail is who holds the money and therefore who has to make the effort.

> [!question] Transfer: The Garden Path  
> Ana owns Lot A. A written agreement gives her neighbor Ben the right to cross a narrow strip of her land **on foot** to reach the road. (Lawyers call a limited right to use another's land an **easement**.) Stated purpose: "Access for Ben's household without vehicles damaging Ana's garden."
>
> Ben starts pushing a heavily loaded handcart along the strip while walking. It crushes about ₱200 of plants a month. Taking Ben to court would cost Ana ₱15,000 in fees and time.
>
> Who pays, how is the rule sidestepped, and what happens? Does owning Lot A mean Ana alone decides every use of it?

> [!check]- Answer & Why  
> **Risk:** Ana bears the plant damage unless she gets Ben to pay or stop. The stated rule does not say who pays for damage.
>
> **Loophole:** Ben is "on foot," yet the loaded cart causes the harm the agreement aimed to prevent. The wording names how Ben moves and misses what he pushes, so it is under-inclusive.
>
> **Enforcement:** Ana must act. A year of damage is $200 \times 12 = 2{,}400$, far below ₱15,000. Court looks unattractive even if she might win an order to stop.
>
> **Prediction:** She is unlikely to sue soon. Expect a conversation, a side bargain or continued tolerance. A cheap local way to settle disputes, or much larger damage, could change this.
>
> **Ownership:** No, she does not decide every use alone. Ana still owns the strip, while Ben holds one specific right to use it. Property can be divided into **separate rights held by different people**. Ana cannot treat Ben's passage as nonexistent, and Ben's passage does not make him the owner.

### Retention Anchors

**Decision trigger:** when you catch yourself saying "that's fair" or "that's unfair," pause and ask:

1. **Who pays?** Split the risks, then find who can avoid each most cheaply.
2. **How is it sidestepped?** Put the words beside the purpose.
3. **What happens in practice?** Find who must act, who holds the money, and the chance of success.
4. **What do I predict?** Say who does what, and what fact would change your answer.

**Invariants (keep these separate):**

- Who pays **on paper** is different from who ends up paying.
- Who **should** prevent harm is different from who has a reason to.
- Meeting what is **checked** is different from achieving the **purpose**.

**Error traps:**

| Trap | Correction |
| --- | --- |
| "It's unfair, so it has no effect." | It may still discourage people from asking. |
| "It's written, so that's what happens." | Someone has to act on it, or choose to obey. |
| "A bigger fine means better behavior." | Check whether the fine reaches the behavior that matters. |
| "The owner of land holds one all-or-nothing right." | Particular uses can belong to different people. |

**One-line memory:** *Who pays, how do they dodge, and what really happens?*
