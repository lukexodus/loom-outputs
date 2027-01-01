## Races Nobody Wants

### Advance Organizer

In **The Hospital That Hit Every Target**, one institution's incentives (the rewards and penalties it faced) pulled its behaviour away from its purpose. In **A Warning That Must Outlast Our Language**, people who could be badly harmed by a choice had no voice when it was made.

This unit joins the two. What happens when *several* institutions, each with understandable reasons, respond to each other? You will learn to predict where they end up and to find who pays.

> [!question] Entry Prediction  
> Two clinics serve one town. Patients with ordinary colds often ask for antibiotics. Antibiotics do nothing against colds, which are caused by viruses, and overuse helps bacteria become **resistant** (harder to kill, for everyone, later).
>
> Both clinic directors know this and care about it. Both clinics also need patient fees to stay open, and patients who are refused may walk to the other clinic.
>
> Predict: after a year, what is each clinic most likely doing? Who bears the cost? Write one sentence for each.

> [!check]- Answer & Why  
> The likely drift is that **both hand out antibiotics more freely**, even though both would prefer that neither did. Each fears losing patients by refusing alone. Much of the harm falls on people who had no part in either decision, including future patients.
>
> If you predicted "good doctors will refuse," that can happen. The model below shows what refusing alone costs and why caring is often not enough.

---

### Intuition to Formalism

#### Step 1: The concrete dilemma

Dr. Amara runs Northside Clinic, where many patients have little money. Dr. Ben runs Riverside Clinic. Each chooses one policy:

- **Strict:** antibiotics only when medically indicated.
- **Easy:** antibiotics when the patient insists.

The numbers below are invented for illustration. They are "points" gained or lost per month, compared with both clinics being Strict.

1. Going Easy while the other stays Strict draws **30 points** of business from the other clinic.
2. Each Easy clinic also creates **40 points** of resistance harm:
   - 5 fall on itself (its own patients return with stubborn infections).
   - 5 fall on the other clinic.
   - 30 fall on people outside both clinics.

#### Step 2: The picture

A table of who gains and loses under each combination is called a **payoff table**.

|  | **Riverside: Strict** | **Riverside: Easy** |
| --- | --- | --- |
| **Northside: Strict** | North 0, River 0, Outside 0 | North −35, River +25, Outside −30 |
| **Northside: Easy** | North +25, River −35, Outside −30 | North −10, River −10, Outside −60 |

**Worked example: reason as Dr. Amara would.**

1. **Suppose Ben stays Strict.** Strict gives Amara $0$. Easy gives $30 - 5 = 25$. *Why it matters:* Easy is better for her clinic.
2. **Suppose Ben goes Easy.** Strict gives $-30 - 5 = -35$. Easy gives $30 - 30 - 5 - 5 = -10$. *Why it matters:* Easy is still better, now as self-defence.
3. **Notice the pattern.** She does not need to guess what Ben will do. Easy wins for her either way, and Ben faces the same sums.
4. **Read where they land.** Both get $-10$, although both could have had $0$. Outsiders get $-60$.

Each step made sense from where the chooser stood. The destination is one that neither clinic would pick.

#### Step 3: Who is inside the decision?

Picture a boundary around the people making the choice. Both clinics stand inside it. Future patients stand outside, yet most of the harm travels out to them.

<!-- tapestry-visual:start id=ch07.it03.v1 -->
![Two clinics sit inside a dashed boundary while arrows carry harm across it to people outside, including future patients.](Attachments/ch07_it03_v1.jpg)
*The people choosing are inside the line; many of the people paying are outside it.*
<!-- tapestry-visual:end id=ch07.it03.v1 -->

#### Step 4: Name the pieces

- **Externality:** an effect of a decision that lands on people who did not take part in it, and that the decider does not have to pay for or answer for. Here, 35 of every 40 harm points from one clinic's choice land on others. Externalities can also be good: your vaccination may protect your neighbour.
- **Collective action problem:** each party's best move for itself leads, when all make it, to a result worse for them than one they could have reached together. No one can reach the better result alone.
- **Race to the bottom:** a collective action problem in which rivals keep lowering a standard to gain an edge or avoid falling behind, and each cut becomes the new starting line.

The race part is the repetition. Once both clinics are Easy, neither has an edge, so one may try the next shortcut, such as prescribing without an examination.

```mermaid
flowchart TD
    A["Both clinics strict"] --> B["One lowers the standard and gains patients"]
    B --> C["The other loses patients"]
    C --> D["The other lowers its standard too"]
    D --> E["Patients split evenly again"]
    E --> F["Lower standard is the new starting line"]
    F -->|"next shortcut"| B
    B --> X["Harm piles up on outsiders"]
    D --> X
```

#### Step 5: The general rule

Expect downward pressure when all four of these hold:

1. Several decision-makers choose **separately**.
2. Lowering the standard **helps the one who lowers it**, or protects it from rivals who do.
3. Part of the cost **falls on others**.
4. No one can **reliably bind** the others to hold the line.

This predicts pressure, not certainty. Change any condition and the prediction may change.

---

### First-Principles Mechanism & Misconceptions

**Why does it happen?** Each organization compares its own options while treating the others' choices as outside its control. The gain from cutting is concentrated on the cutter. The harm is spread thinly across many people, some not yet born. So the gain shows up clearly in the cutter's accounts and most of the harm does not. No one has to want the result.

**When does it weaken?**

- Customers can see quality and reward it, which can start a race *upward*.
- A few organizations deal with each other repeatedly and can see who breaks a promise.
- A rule with real accountability applies to all of them.
- The chooser is made to bear the cost it creates.

Whether real governments competing for businesses usually lower their standards is **disputed**. In some cases, strict rules in a large market have pulled other places upward. Treat the race as a mechanism to check for, not a law of nature.

#### Misconception 1: "Reasonable parts make a reasonable whole"

> [!question] Predict  
> If Dr. Amara's choice is reasonable and Dr. Ben's choice is reasonable, must the combined result be reasonable?

> [!check]- Answer & Why  
> **Refute:** No. In the table, Easy is each clinic's better reply in both situations, yet the pair ends at $-10$ each and $-60$ outside.
>
> **Repair:** Judge the **choice** and the **pattern of choices** separately. "Was this sensible for you?" and "Is this a sensible way for all of you to be choosing?" are different questions.

#### Misconception 2: "A well-meaning organization can always hold its standards for free"

> [!question] Predict  
> Dr. Amara decides to stay Strict while Riverside goes Easy. Compared with joining Riverside, what does her principle cost per month?

> [!check]- Answer & Why  
> **Refute:** $-10 - (-35) = 25$ points. If losses like this close her clinic, her low-income patients lose their care.
>
> **Repair:** Holding the line may still be right, and sometimes a good reputation makes it cheap. It is not *automatically* free. An honest defence of the standard says who pays for keeping it.

#### Misconception 3: "Good intentions keep an institution from doing harm"

Dr. Amara's intention is admirable: keep care available to people who cannot go elsewhere. In this case, that very aim gives her a reason to go Easy. Bacteria respond to the antibiotics used, whatever the prescriber meant. Intentions matter when we judge her character, but they do not remove the externality.

#### Misconception 4: "If they disagree, someone has a fact wrong"

Stipulate that Amara and Ben accept every number above. Amara still says, "My first duty is to the patients who depend on this clinic." Ben says, "I may not keep my doors open by putting risk on strangers." The disagreement survives agreement on the facts, so it is at least partly a **value disagreement**.

Notice also that adding clinic income and public health into one "points" total is itself a value judgment. The race does not need that total. It only needs each clinic to rank its own outcomes.

#### Misconception 5: "Write a rule and the moral problem is solved"

Suppose both clinics must follow "no antibiotics without a positive test." This could stop the race. It leaves other questions open:

- A test may miss some real infections. Who should bear the risk of a **missed case**?
- A clinic may record visits so that the rule seems not to apply (**metric gaming**).
- A patient far from any testing site may be badly served (a **rule gap**).

A rule can change incentives. It cannot by itself settle how much present risk is worth accepting to protect future people.

---

### Contrasting Cases

**Case A: Surveillance.** A shop installs cameras, and thieves move next door. The neighbour installs sharper cameras that also cover the pavement. Then the first shop adds face matching. Each shop is protecting its staff. Passers-by, who agreed to nothing, lose privacy.

**Case B: Intergenerational risk.** Farms share underground water that refills slowly. When neighbours pump harder, each farm drills deeper to keep its harvest. The water level falls for everyone, including farmers not yet born.

**Non-example C: One polluter.** The only dye factory in a valley dumps waste into the river because disposal is expensive. People downstream pay.

**Non-example D: Healthy competition.** Two bakeries try to outdo each other with fresher bread. One may lose customers, but that loss comes from a fair contest over quality. It is not the kind of spillover harm we are tracking.

| Case | Externality? | Collective action problem? | Race to the bottom? | Where to look for a remedy |
| --- | --- | --- | --- | --- |
| A: Cameras | Yes, passers-by | Plausibly, if shops all end up worse off | Yes, privacy keeps falling | Shared limits on what cameras capture |
| B: Wells | Yes, neighbours and future farmers | Yes | Yes, in the sense of ever deeper pumping | Shared pumping limits |
| C: Dye factory | Yes, downstream residents | No, one chooser | No | That factory's rules, costs and accountability |
| D: Bakeries | Not in the relevant sense | No | No, standards rise | Possibly none needed |

The key contrast is between B and C. Both push costs outward. Only in B would a well-meaning party that stopped alone lose out to others who carried on.

#### What the moral frameworks notice

Now that the structure is visible, compare how different traditions examine it.

| Framework | Question it asks here | Possible blind spot |
| --- | --- | --- |
| **Consequentialism** (judge by results) | Which pattern does the most good across everyone, outsiders included? | May accept a heavy loss for Amara's patients if the total is better |
| **Deontology** (duties and limits) | Could everyone act on "I will ease standards to keep customers"? May we put this risk on others? | May say little about how to survive while rivals break the limit |
| **Care ethics** (relationships and dependency) | What happens to the patient in front of me who has nowhere else to go? | Distant and future patients can fade from view |
| **Contractualism** (rules no one could reasonably reject) | What common rule could clinics, current patients and future patients all accept? | Future people cannot actually speak, so someone must represent them |

The "what if everyone did this?" question is especially useful because it forces you to look past one choice to the pattern.

---

### Faded Example: Who Gets the Risky Surgery?

Two hospitals are ranked publicly by their surgery death rates. Each can **Accept** high-risk patients or **Avoid** them. This affects triage, meaning who gets limited care and in what order.

- Avoiding while the other accepts: the avoider gains 25 ranking points and the other loses 25.
- Each avoiding hospital loses 5 points (its surgeons lose skill with hard cases).
- Each avoiding hospital puts 40 points of harm on high-risk patients.

|  | **B: Accept** | **B: Avoid** |
| --- | --- | --- |
| **A: Accept** | A 0, B 0, Patients 0 | A −25, B +20, Patients −40 |
| **A: Avoid** | A +20, B −25, Patients −40 | **?** |

> [!question] Complete the diagnosis
>
> 1. Fill in the missing cell.
> 2. What is Hospital A's better reply in each situation?
> 3. Who absorbs the externality?
> 4. Propose one remedy and name something it leaves unsolved.

> [!check]- Answer & Why
>
> 1. **A −5, B −5, Patients −80.** The ranking gain and loss cancel ($25 - 25 = 0$), each hospital keeps its own loss of 5, and patient harm is $40 + 40 = 80$.
> 2. If B accepts, avoiding wins ($20 > 0$). If B avoids, avoiding still wins ($-5 > -25$).
> 3. High-risk patients, who may find no one willing to operate. They take no part in either hospital's policy.
> 4. One option is to adjust rankings for how sick patients were on arrival. This reduces the reward for avoiding them. Hospitals might still overstate how sick patients are, and the adjustment may miss some risks.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain in three sentences why two organizations can both prefer a high standard and still both abandon it.

> [!check]- Answer & Why  
> A strong answer has three links. Cutting helps each one whether or not the other cuts. Each cannot control the other's choice. When both cut, the edges cancel while the costs remain, often landing on outsiders.
>
> "They are greedy" is not enough. The pattern can arise among people with decent aims.

> [!question] 2. Discrimination  
> Classify each case:  
> (a) A town's only mill pollutes a stream.  
> (b) Two schools keep raising grades so their students can compete for university places.  
> (c) Two tutoring centres compete by training their teachers better.

> [!check]- Answer & Why  
> (a) **Externality only.** There is one chooser, so there is no mutual trap.
>
> (b) **All three.** A school grading honestly alone may disadvantage its students. Grades lose meaning for universities, employers and students, and each rise becomes the new normal. Some who pay are inside the schools but had no say in the policy.
>
> (c) **Ordinary competition**, on these facts. The rivalry raises quality.

> [!question] 3. Novel transfer: loyalty and speaking up  
> Priya works at a company building a health-advice chatbot. A rival will launch soon, so her team cuts safety testing from eight weeks to two. She has seen it give some dangerous advice. Colleagues who trust her will suffer if the launch slips.
>
> Diagnose the race, the externality and the value conflict. What should she weigh before going outside the company?

> [!check]- Answer & Why  
> **Race:** each firm has a reason to launch sooner, and faster launches may become the norm. This assumes the rival faces the same pressure, which Priya should check.
>
> **Externality:** users, and people who rely on them, may bear harm that the launch decision does not fully count.
>
> **Value conflict:** loyalty to colleagues against loyalty to the product's purpose of helping people with their health. Proving the advice dangerous would not by itself say how much risk to her colleagues is justified.
>
> **Before going outside:** how strong is her evidence, how severe and reversible is the harm, has she tried internal steps on the escalation ladder, is outside reporting proportionate, and what retaliation could follow?
>
> **The race insight:** stopping only her firm may send users to an equally risky rival. That does not excuse silence about her own firm. It suggests also seeking a testing standard that binds both. If the flaw could cause serious injury soon, urgent action on this product matters more than waiting for an industry-wide rule.

> [!question] 4. Spiral link  
> To end the camera race, the shops agree to send all footage to one shared system, which could be kept for decades. What new risks should you examine, and who cannot speak for themselves?

> [!check]- Answer & Why  
> Recall **Today's Safeguard, Tomorrow's Tool**: footage collected to stop theft could later be used to track workers, protesters or former partners (**function creep**). Pooling it may widen **power asymmetry**, and copied data may be hard to take back (low **reversibility**).
>
> Recall **A Warning That Must Outlast Our Language**: future people may live under a system they never agreed to. Ending a race does not guarantee that the common rule is a good one.

---

### Retention Anchors

**Primitives**

- **Externality:** an effect on those outside the decision that the decider does not bear.
- **Collective action problem:** individually best moves produce a jointly worse result.
- **Race to the bottom:** repeated cuts in a standard, each becoming the next baseline.

**Causal edges**

- Private gain from cutting → pressure to cut.
- Rivals cut → holding alone gets costlier.
- All cut → edges cancel, harm remains.
- Harm falls outside → it carries little weight in the choice.
- Shared binding rule or borne cost → incentives may change.

**Refuted misconceptions**

- Reasonable choices do not guarantee a reasonable combined result.
- Good intentions do not erase spillover harm.
- Holding a standard alone may carry a real price.
- Agreement on facts need not end a value disagreement.
- A rule can slow a race without settling who should bear the risk.

**One line to carry:** ask what each chooser gains, what happens when they all do it, and who pays without having chosen.
