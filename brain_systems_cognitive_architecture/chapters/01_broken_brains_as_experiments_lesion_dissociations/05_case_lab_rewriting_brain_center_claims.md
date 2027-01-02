## Case Lab: Rewriting 'Brain Center' Claims

### Advance Organizer

**Goal.** Take a claim of the form "Area A is the brain's center for X," rewrite it as the strongest statement a lesion study supports, and name the evidence that would support more.

**Refreshers.**

- A lesion (damaged brain tissue) can show that a site is needed without showing that the ability "lives" there, because the damage may cut wiring or disturb connected areas.
- Repeating a measurement averages out noise, and running many tests raises the chance of a lucky hit (a result that looks real but is a fluke).

**When to use this procedure.** Use it when a claim rests on what someone could or could not do after brain damage.

> [!question] Entry Prediction  
> *Invented case:* "A man with damage to Area Q can no longer recognize faces. Scientists have found the brain's face center!"
>
> Which statement does this support?
>
> 1. Area Q can recognize faces by itself.
> 2. Everyone needs Area Q to recognize faces.
> 3. In this man, damage including Area Q went along with trouble recognizing faces.

> [!check]- Answer & Why  
> **Statement 3.** Statement 1 fails because damage shows what is lost when a part is gone, not what the part can do alone. Statement 2 fails because only one brain was studied. The headline slipped in both extra claims with the single word "center."

### Conceptual Why + Worked Example

#### Dial 1: How strong is the claim?

The **claim-strength ladder** has three rungs, ordered from the most modest claim to the boldest.

| Rung | Plain meaning | What earns it |
| --- | --- | --- |
| **Involved** | A takes some part in X | Damage to A goes with worse X than in a fair comparison, but other explanations remain |
| **Necessary** | Without A, normal X fails | The loss exceeds the comparison, and look-alike explanations (such as "this task was just harder") are ruled out |
| **Sufficient** | A alone can produce X | X still happens when A is the only part doing the work |

Losing X after damage **cannot earn "sufficient."** A car with no fuel pump will not run, but a fuel pump alone is not a car. Brain abilities likewise emerge from parts interacting.

The ladder ranks boldness, but "necessary" and "sufficient" are separate tests. With redundancy (backup parts), each of two areas might be enough for a job while neither is required.

#### Dial 2: How many brains does it cover?

This is the difference between **single-case and group evidence**.

|  | Single case (one patient) | Group (many patients plus a comparison group) |
| --- | --- | --- |
| Can show | What *can* happen, such as two abilities coming apart | How *often* damage at a site goes with a loss |
| Can challenge | "Every brain always needs A" | "That first patient was typical" |
| Main weakness | One brain may be unusual | Damage differs in size and place between patients |

**"One dramatic patient settles how every brain works" is false.** You can test one patient 100 times and average away much of the day-to-day noise. You then know *that patient* better, but you have still studied only one brain. A dramatic story does not add brains.

Lucky hits matter too. If each test has a 1-in-20 chance of a false alarm, then giving a patient 20 tests produces about 1 false alarm on average.

#### The procedure

The diagram below shows the order of decisions.

```mermaid
flowchart TD
    A["Claim: Area A is the center for X"] --> B["1. Narrow X to what was tested and lost"]
    B --> C{"2. What does the comparison show?"}
    C -->|"No fair comparison"| G["No claim yet"]
    C -->|"Link, but other explanations open"| I["Rung: involved"]
    C -->|"Loss, other explanations ruled out"| N["Rung: necessary"]
    I --> R{"3. How many brains?"}
    N --> R
    R -->|"One"| S["Reach: this patient"]
    R -->|"Group"| P["Reach: so many out of so many"]
    S --> W["4. Name the site as tissue or wiring at A"]
    P --> W
    W --> U["5. State what evidence would support more"]
```

Your finished sentence should fit this frame: **"In [who or how many], tissue or wiring at [site] is [involved in / necessary for] [narrow ability]."**

#### Worked example: a real case

**Claim:** "A surgery patient proves the hippocampus is the brain's memory center."

**The evidence.** In 1953, Henry Molaison (long known as "H.M.") had surgery to treat severe seizures. Tissue was removed deep on the inner side of both temporal lobes (the parts of the brain near the temples and ears). The removal included much of the hippocampus *and* neighboring tissue. Afterward he could hardly form lasting memories of new events. He could still briefly hold information in mind, and he improved with practice at tracing a shape seen in a mirror, without remembering the practice.

| Step | Decision | Why |
| --- | --- | --- |
| 1. Narrow X | "Forming new lasting memories of events," not "memory" | Brief holding and skill learning survived, as did much of what he knew from before |
| 2. Pick the rung | **Necessary** | The change after surgery was severe, and preserved abilities argue against a general collapse |
| 3. Set the reach (from him alone) | "In this patient" | One brain, with a history of seizures |
| 4. Name the site | "Deep inner temporal lobe tissue on both sides, including hippocampus" | More than the hippocampus was removed |
| 5. Seek more | Other patients | Only more brains can widen the reach |

**What more patients added.** A 1957 report by the surgeon William Scoville and the psychologist Brenda Milner described other operated patients. Lasting memory loss appeared when removals on both sides reached back into the hippocampus region, and more extensive removals went with worse loss. A patient described in 1986, whose damage was largely confined to part of the hippocampus, also had a lasting but milder problem.

**Rewritten claim:** "In the patients studied, tissue in the hippocampus region on both sides of the brain is necessary for normal formation of new lasting event memories."

**Still not shown:** that the hippocampus does this *alone*. It works with the cortex, so "memory center" overstates both the ability and the independence of the part.

### Faded Example

**Claim (invented study):** "Scientists locate the brain's tool-naming center in Area T!"

- 20 patients have damage that includes Area T. Of these, 15 can no longer name tools normally.
- 20 patients have damage elsewhere. Of these, 3 cannot.
- Damage is similar in size in both groups.
- Both groups name animals about equally well, and healthy people find the two naming tasks equally hard.

Steps 1 and 2 are started for you.

1. **Narrow X:** naming tools, not naming in general.
2. **Rule out look-alikes:** animal naming is spared, so general speech trouble or task difficulty is an unlikely explanation.

> [!question] Fill in steps 3 to 5  
> 3. Which rung, and with what reach (use counts and percentages)?  
> 4. Write the full rewritten claim.  
> 5. What would be needed to climb one rung higher?

> [!check]- Answer & Why  
> **3. Necessary, in most but not all cases.** With Area T damage, $15/20 = 75\%$ lost normal tool naming, compared with $3/20 = 15\%$ with damage elsewhere. The comparison matters because brain damage anywhere can sometimes hurt performance.
>
> **4.** "In most adults like those studied (15 of 20), damage to tissue or wiring at Area T led to loss of normal tool naming."
>
> Do not write "everyone needs Area T." Five patients kept the ability. Their damage may have missed a key portion, they may have had backup routes, or their brains may have reorganized.
>
> **5.** The next rung is **sufficient**. You would need evidence that Area T can name tools when it is the only part doing the work. Lesion loss cannot provide this, and naming also requires seeing the object and producing words. The claim stops here.
>
> Also, 3 patients lost tool naming with damage elsewhere, so T is probably not the only site that matters.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | Safer wording |
| --- | --- | --- |
| **Ability survives damage** | Backup parts or reorganization can hide a role | "Not necessary for this person now," not "never involved" |
| **Damage cuts passing wiring** | The tissue at A may get blamed for a broken connection | "Tissue or wiring at A" |
| **Connected areas are disturbed** | A distant, undamaged area may be working poorly | "Damage at A leads to loss," without saying where the work happens |
| **Only one task tested** | You cannot tell a specific loss from a general one | "Involved in performing this task" |
| **Groups differ in other ways** | Nobody randomly assigns brain damage, so size of damage or age can be a confound | Check that the groups match |
| **One area, several abilities** | "Center for X" suggests it does only X | "Necessary for X," with no claim that X is its only job |

A **double dissociation** (two patients with opposite losses) is strong evidence that two abilities can come apart, and it counters the "one task is just harder" explanation. It still does not show that either area is sufficient, or that every brain is arranged like those two.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem (invented case)  
> "Humor center discovered!" A man had a stroke (damage from a blocked or burst blood vessel) two months ago, affecting Area J. He rated cartoons as less funny than 10 healthy people did. He was tested once, on nothing else.
>
> Write the strongest supported claim. Then name the evidence needed to climb one rung.

> [!check]- Answer & Why  
> **Claim:** "In this one man, damage that includes Area J went along with rating cartoons as less funny."
>
> **Rung: involved, at most, and tentatively.** Poor eyesight, trouble reading captions, low mood after a stroke, or general slowness could each explain the result. Healthy people also do not control for the effects of having a stroke.
>
> **To reach necessary:** compare him with stroke patients whose damage is elsewhere, and show that equally demanding tasks without humor (such as describing what a cartoon shows) are spared while humor ratings are not. Repeat the testing to reduce noise.
>
> **To widen the reach,** which is a separate dial: study a group with Area J damage and report how many show the loss.

> [!question] Transfer (invented case)  
> A woman had Area S destroyed at age 3. As an adult she speaks normally. A headline says, "Proof that Area S has nothing to do with speech." Rewrite it, and say what evidence you would want next.

> [!check]- Answer & Why  
> **Claim:** "This woman, as an adult, can speak normally without Area S."
>
> This single case does challenge "every person always needs Area S for speech." It does not show that Area S has *nothing* to do with speech. Her brain may have reorganized while young, or another part may serve as a backup.
>
> **Evidence next:** a group of people with recent damage to Area S in adulthood, compared with people with damage elsewhere. If many of them lose normal speech, Area S is usually necessary in adults, even though she manages without it.

### Retention Anchors

**Decision triggers**

- When you read "center for," "seat of," or "the X area," ask **how strong** and **how many brains**.
- When you read about one amazing patient, write "in this patient" first.

**Invariants**

- Loss after damage can support "involved" or "necessary," never "sufficient" by itself.
- More tests on one person reduce noise about that person. They do not add people.
- Rung and reach are separate: a strong claim about one brain is still about one brain.

**Error traps**

- "He lost it, so it lives there." The damage may have cut a route.
- "She kept it, so the area is useless." Backups or reorganization may be covering.
- "Necessary, so it does the job alone." A required part is usually one of several.
