## Choosing Without Knowing Who You Will Be

### Advance Organizer

You already have two ways to judge a hard choice. **Consequentialism** asks which option produces the best overall results. **Deontology** asks which duties and rights limit what we may do, whatever the results (in brief, from earlier: persons are owed respect and may not be used merely as tools). Virtue ethics and care ethics then asked what a wise character would do, and who depends on whom.

This unit adds a question about **fair terms**:

> Could this rule be justified to *each* person who has to live under it?

That question helps when a rule helps some people by burdening others, such as a hospital deciding who gets a scarce machine, a city deciding where to put cameras, or one generation deciding what risk to leave the next.

| New term | Plain meaning |
| --- | --- |
| **Contractualism** | A family of views: moral rules are fair when they could be justified to each person affected |
| **Veil of ignorance** | A thought exercise: choose the rule without knowing which affected person you will be |
| **Reasonable rejection** | A test: does anyone have a strong enough reason to refuse this rule, given the other options? |
| **Procedural fairness** | Fairness in *how* a decision gets made and applied |

Here a "contract" is not a signed paper. It is an imagined agreement used to test a rule.

> [!question] Entry Prediction  
> A hospital has 6 ventilators (breathing machines) and 10 patients who need one. Five people must write the rule. **None of them will know which of the 10 patients they will be.** They all get the same medical facts.
>
> Will they necessarily agree on one rule? Write down yes or no, and one reason.

> [!check]- Answer & Why  
> **No, not necessarily.** Hiding each chooser's position removes the temptation to write a rule that favours themselves. It does not tell them how much risk to accept. One chooser may want the best odds *on average*. Another may want the best odds for *whoever ends up worst placed*. The veil removes one source of disagreement (self-interest) and leaves another (what matters most).

---

### Intuition to Formalism (Concreteness Fading)

#### Start with a cake

One child cuts a cake and the other picks first. The cutter does not know which piece will be left for them, so the safest move is to cut evenly. Nobody had to make the cutter generous. **Not knowing your own place makes you care about every place.**

Now replace slices with patients on a ward, or people on a street under cameras.

<!-- tapestry-visual:start id=ch06.it03.v1 -->
![A person writes rules at a desk behind a frosted curtain, with blurred figures in a hospital ward and on a camera-watched street on the other side.](Attachments/ch06_it03_v1.jpg)
*Behind the veil: you know the positions exist, but not which is yours.*
<!-- tapestry-visual:end id=ch06.it03.v1 -->

**How the picture maps:** the *chooser writing rules* is you. The curtain means your *own place is hidden*. The *hospital ward* and *watched street* hold every position you might end up in.

**Where the picture breaks:** a real curtain hides the other people from you. The veil does not. You may know everything about each position and how many people are in it. The only thing hidden is which one is yours. Also, no real person can forget who they are, and the silhouettes are never actually consulted. It is a test you run in your head.

#### Worked example: the ventilator rule

**Stipulations** (facts we fix so we can isolate the value question):

- 10 patients need a ventilator and there are 6.
- Without one, a patient dies.
- 5 are **higher-chance** patients: with a ventilator, 80 in 100 survive.
- 5 are **lower-chance** patients: with a ventilator, 30 in 100 survive.

**Step 1: List the options.** *Why:* a complaint only has force compared with something else that could have been done.

- **Donors first:** hospital donors and their families get priority.
- **Lottery:** all 10 have an equal chance at the 6 machines.
- **Most likely to survive:** all 5 higher-chance patients get one. The 5 lower-chance patients draw for the last machine.

**Step 2: Go behind the veil.** *Why:* this stops anyone choosing a rule because it suits them.

"Donors first" falls quickly. You do not know whether you are a donor. If you are not, you are pushed back for a reason unrelated to your need or your chance of benefit.

**Step 3: Work out each position's chances.** *Why:* you must see what you are accepting for whoever you turn out to be.

| Rule | Higher-chance patient survives | Lower-chance patient survives | Expected total survivors |
| --- | --- | --- | --- |
| Lottery | 48 in 100 | 18 in 100 | 3.3 |
| Most likely to survive | 80 in 100 | 6 in 100 | 4.3 |

For the lottery, each person gets a machine 6 times in 10, so a higher-chance patient has $0.6 \times 80 = 48$ in 100. Under the second rule, a lower-chance patient gets a machine 1 time in 5, so $0.2 \times 30 = 6$ in 100.

**Step 4: Lift the veil and hear each complaint.** *Why:* now you stand in one position at a time and ask what that person could say.

- Lower-chance patient, against "most likely to survive": "You left me 6 in 100 when I could have had 18."
- Higher-chance patient, against the lottery: "You left me 48 in 100 when I could have had 80."

**Step 5: Compare the complaints.** The higher-chance patient loses *more* (32 points against 12). The lower-chance patient ends up *far worse off* (6 in 100). Priority to the worst off gives the second complaint extra weight. So the test has narrowed the question without fully settling it.

This is also a stress test of the kind you ran on triage rules before. "Save the most" wins on the total, and the veil makes you look at who pays for that total.

#### Your turn (faded)

> [!question] Faded Example  
> A fourth rule, **reserved places**: 4 ventilators go by lottery among the 5 higher-chance patients, and 2 by lottery among the 5 lower-chance patients.
>
> 1. What is each group's chance of survival?
> 2. What is the expected total?
> 3. Why might this be harder to reject than "most likely to survive"?

> [!check]- Answer & Why
>
> 1. Higher-chance: $\frac{4}{5} \times 80 = 64$ in 100. Lower-chance: $\frac{2}{5} \times 30 = 12$ in 100.
> 2. $(5 \times 0.64) + (5 \times 0.12) = 3.2 + 0.6 = 3.8$ survivors.
> 3. It doubles the worst-placed patient's chance (6 to 12) while the higher-chance patient gives up less than under the plain lottery (down to 64, not 48). Neither side has as large a grievance. The price is real: on average 0.5 fewer survivors than "most likely to survive". That loss is a moral remainder, something of value given up even if the choice is defensible.

#### From the case to the rule

```mermaid
flowchart TD
    A["List positions and options,<br/>including doing nothing"] --> B["Veil: draft a rule without<br/>knowing your position"]
    B --> C["Lift veil: stand in<br/>each position in turn"]
    C --> D{"Does someone have a much stronger<br/>complaint than anyone would<br/>under another rule?"}
    D -- "Yes" --> E["Reject or redesign"]
    E --> B
    D -- "No" --> F["Rule survives the test"]
    F --> G["Apply it by a fair procedure:<br/>public, consistent, open to appeal"]
    G --> H["Watch results and reopen<br/>if the facts change"]
    H -.-> A
```

**The invariant rule:** *choose without knowing your place, then justify the choice to the person in every place.*

This two-step routine is a course tool that joins ideas from different thinkers. **John Rawls** (*A Theory of Justice*, 1971) used the veil of ignorance, mainly to choose principles for society's major institutions. **T. M. Scanlon** (*What We Owe to Each Other*, 1998) built the reasonable rejection test and uses no veil: people know who they are and must offer each other reasons.

---

### First-Principles Mechanism & Misconceptions

#### Why each part works

**The veil blocks tailoring.** A donor who knows she is a donor can dress up self-interest as principle. Without that knowledge, "give donors priority" is a bet she may lose. Self-concern is still there, but it now has to cover every position.

**Reasonable rejection protects the individual.** An expected total adds everyone together, so a crushing burden on one person can be outweighed by many tiny gains. Scanlon's test compares one person's complaint with another's and does not pile small complaints into a big one. This takes the separateness of persons seriously.

"Reasonable" matters. "I dislike it" or "I would rather win" is not enough. The objector needs a reason, such as a heavy burden or being singled out arbitrarily, that is weighty *compared with the complaints against the alternatives*.

**Procedural fairness answers the loser.** Someone will still lose. A fair procedure lets them see they were counted as an equal. Look for:

- a rule announced in advance,
- the same treatment for like cases,
- public reasons,
- a way to check and appeal,
- a voice for those affected or their representatives.

A good rule and a fair procedure are **two separate checks**:

|  | Procedure fair | Procedure unfair |
| --- | --- | --- |
| **Rule justifiable** | What you want | Good triage rule, but a director quietly moves a friend up |
| **Rule rejectable** | "Donors first", published and applied perfectly consistently | Secret favouritism |

The bottom-left box shows why **rules alone do not resolve value conflicts**. Following a rule faithfully does not show the rule was right.

#### Misconception 1: "Fair agreement is whatever a majority would vote for"

> [!question] Predict  
> A market street is used by 1,000 people: 900 shoppers and 100 vendors. A camera system that matches faces would stop some thefts, but its false alarms would fall mostly on vendors, who are there all day. All 900 shoppers vote yes and all 100 vendors vote no. Is the result fair terms?

> [!check]- Answer & Why  
> **The vote does not show that.** It counts how many prefer the system. It does not examine what the 100 are being asked to bear.

**Refute:** 90 in 100 can approve a rule whose whole burden lands on the other 10. Winning the count does not answer a vendor who says, "I am stopped again and again so that others can shop more safely, and a less harmful option existed."

**Repair:** ask whether anyone can reasonably reject the rule, then compare alternatives. Voting can still be a fair way to choose *among rules that pass*. And behind the veil there is no majority to join, because you do not yet know whether you are a shopper or a vendor.

#### Misconception 2: "Behind the veil, people bargain for their own actual interests"

> [!question] Predict  
> A nurse steps behind the veil. Can she argue, "Nurses should get ventilators first, because I am a nurse"?

> [!check]- Answer & Why  
> **No.** Behind the veil she does not know she is a nurse.

**Refute:** bargaining needs different people who know what they want and what they can offer or withhold. Behind the veil nobody has a known stake or extra leverage, so power asymmetry drops out. It is closer to one careful person choosing for an unknown self.

**Repair:** she *may* argue, "Priority for nurses could return them to work, where they would save other patients." Anyone in any position can weigh that reason. It would still need evidence that they recover in time, which is a factual claim.

#### Three related traps

| Trap | Why it fails here |
| --- | --- |
| "If we agreed on the facts, we would agree" | Everyone accepted the same ventilator numbers and could still differ. That is a value disagreement. |
| "Our policy is fair because we follow it" | Consistency checks the procedure, not the rule. |
| "We mean well, so the system is acceptable" | A vendor wrongly stopped is burdened whatever the city intended. Harm built into how a system works needs to be found and fixed. |

---

### Contrasting Cases

#### A surveillance redesign

Stipulate, per year on that market street:

| Option | Thefts prevented | Who bears what |
| --- | --- | --- |
| Do nothing | 0 | Theft victims bear the losses |
| Face-matching cameras | 20 | All are recorded and identified; 5 people are wrongly stopped, mostly vendors |
| Plain cameras, footage deleted after 14 days, viewed only after a reported crime | 12 | All are recorded; no face-match stops |

The strongest complaint against face-matching comes from a repeatedly stopped vendor. The strongest against plain cameras comes from a victim of one of the 8 thefts that face-matching would have prevented. If those are minor thefts and the stops are frightening and public, the second complaint is weaker. If the crimes are violent, the answer could change. **Changing one feature and rerunning the test** shows what the verdict depends on.

#### Side by side

| Case | Positions you might occupy | What the test shows |
| --- | --- | --- |
| **Whistleblowing rule** for an unsafe machine guard | Reporter, accused supervisor, coworker at risk, loyal teammate | A defensible rule protects the reporter from retaliation, lets the accused respond, and allows outside reporting if ignored. Loyalty to people cannot require a coworker to risk a hand. |
| **Transmitter room** (adapted from Scanlon): a technician is receiving painful shocks, and rescue means cutting a match watched by millions | The technician, one viewer | Rescue now. Each viewer's lost minutes are a small complaint beside the technician's pain, and contractualism does not add them up to outweigh it. |
| **Non-example:** staff vote on the break room paint colour | Staff who prefer blue or green | No one carries a weighty burden. An ordinary vote is fine. |
| **Non-example:** a union and managers negotiating pay, each knowing their own side | Known positions with unequal power | This is bargaining. The result may reflect who can hold out longer, so agreement alone does not show fairness. |

#### The long range

Recall the warning that must outlast our language. Suppose a town can store hazardous waste cheaply in a shallow site, or pay much more for a deep one. Behind the veil you do not know **which generation** you are born into. Living today, you pay the cost. Living centuries later, you may meet the leak with no warning you can read.

Future people cannot reject anything now, so someone must voice their complaint for them. The test also strains here:

- **Deep uncertainty:** if the odds of a leak are unknown, you cannot work out expected totals.
- **Non-identity:** if the policy changes *who* gets born, a later person may not be worse off than they would otherwise have been, since otherwise they would not exist.
- **Those who cannot reason or object,** such as infants and animals, need trustees or another moral basis.
- **Numbers:** whether saving many should beat saving one when each has an equal complaint is a long-running dispute for contractualists.

To diagnose a dilemma, set the questions side by side:

| Framework | Its question | What it may miss |
| --- | --- | --- |
| Consequentialism | Which option gives the best total? | Who pays for that total |
| Deontology | What may we not do to anyone? | What to do when duties clash |
| Contractualism | Who could reasonably reject this? | Large numbers of small stakes; beings who cannot object |

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why can not knowing your position change the rule you choose? What does the reasonable rejection step add?

> [!check]- Answer & Why  
> Without knowing your position, you cannot tailor the rule to yourself, so you have reason to care how each position fares. But a chooser might still gamble on unlikely bad positions. Reasonable rejection makes you stand in each position and answer its complaint, so a large burden on a few cannot simply disappear into a good total.

> [!question] 2. Discrimination  
> A school holds a public, witnessed lottery for 30 scholarship places. Every applicant has an equal chance, but only children whose parents can attend a weekday interview may enter. Which is the weak point: the draw, or the rule about who enters?

> [!check]- Answer & Why  
> **The entry rule.** The draw treats entrants equally. A child whose parent cannot leave work can reasonably reject being shut out for a reason unrelated to the purpose of the scholarship, when evening or remote interviews were possible. Entry rules are part of the procedure too, so a fair-looking final step does not make the whole process fair.

> [!question] 3. Novel transfer  
> A delivery company wants an app that records riders' location and sudden braking all day and night, to reduce crashes. You do not know whether you will be a rider, a customer, a pedestrian or the dispatcher. Propose a rule, name the strongest complaint against the original plan, and add one procedural safeguard.

> [!check]- Answer & Why  
> **One defensible answer:** record only during shifts, use the data for safety and not for unrelated discipline, delete it after a stated period, and let riders see and challenge their records.
>
> The strongest complaint is likely the rider's: the company watches their private life off shift, which does little for road safety, and they may be unable to refuse if they need the job. That weak consent and function creep are why the limits should be written down. A safeguard could be rider representatives reviewing the rule and any new use of the data.
>
> A pedestrian's injury complaint is weighty, which is why "no monitoring at all" may also be rejectable *if* there is evidence that on-shift monitoring prevents crashes. Other rules can pass if they answer each position.

> [!question] 4. Spiral link  
> Recall the flagging system and who pays for its errors. A system flags 100 people and 90 of them have done nothing wrong. An official says, "It catches real offenders, and most citizens support it." Give the contractualist reply, and say what you would change and test again.

> [!check]- Answer & Why  
> Public support is a headcount and does not answer the 90 who carry the false alarms, especially if the same groups are flagged repeatedly. Ask what each wrongly flagged person suffers, what each person protected gains, and whether another design lowers the heaviest burden. You might raise the decision threshold, require human review before any action, or add quick correction. Then test again: a higher threshold usually means more missed cases, and the people harmed by those have complaints too.

---

### Retention Anchors

**Primitives**

- **Contractualism:** justify rules to each affected person.
- **Veil of ignorance:** your own place is hidden; the positions are not.
- **Reasonable rejection:** compare one person's complaint with another's.
- **Procedural fairness:** public, consistent, open to challenge.

**Causal edges**

- Hidden position → no tailoring the rule to yourself → concern for every position.
- Heavy complaint + a better alternative → reject or redesign.
- Fair rule + unfair application → unfair outcome for someone.
- Fair application + rejectable rule → still unjustified.

**Refuted**

- ✗ A majority vote makes terms fair.
- ✗ People behind the veil bargain for their real interests.
- ✗ The veil delivers one answer automatically.

**One line to carry:** *Before you sign the rule, picture explaining it to the person it treats worst.*
