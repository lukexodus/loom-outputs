## The Planes That Came Back

### Advance Organizer

In the confounding lessons, every case was in your table, but the groups you compared differed in some other way. This chapter asks an earlier question: **who got into the table at all?**

*Refresher:* in *Breakfast and Grades*, one rival story behind a link was filtered data, and this unit opens up that rival.

You will learn to spot a study where the visible numbers are correct but the conclusion is wrong, because the cases that would change it are not there.

---

**The scene.** It is the Second World War. Bombers fly out, and some return full of holes. Armor is heavy, so you can protect only one area. In the schematic below, the **wings** and **fuselage** (the plane's main body) carry many holes, while the **engines** carry few.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
> [!info]- Visual Pending (`ch03.it01.v1` — failed)
> *Schematic, not real data: we can count holes only on planes that made it home.*
> Run `loom weave visuals reasoning_01_statistical_thinking_causal_inference` to retry rendering. (Visual render timed out after 240.0s)
<!-- tapestry-visual:end id=ch03.it01.v1 -->

> [!question] Entry Prediction  
> Where would you put the armor: wings, fuselage, or engines? Write down your choice and one sentence of reasoning before reading on.

> [!check]- Answer & Why  
> The **engines** are the best candidate. A hole you can see is a hit that a plane *survived*. If engines get hit about as often as their size suggests but rarely show holes among returners, the engine-hit planes are probably the ones that did not come home. The word "if" matters, and the sections below show why.

*History note:* the statistician Abraham Wald did write wartime memos on estimating aircraft vulnerability from damage on surviving planes. The dramatic argument with military officers, as often retold, is much less well documented. The numbers below are invented for teaching.

---

### Intuition to Formalism (Concreteness Fading)

#### 1. Concrete: count the planes

Suppose 200 planes are each hit exactly once. The mechanics on the ground can inspect only the 160 that return.

| Where hit | Holes seen on returners | Share of the 160 returners |
| --- | --- | --- |
| Engine | 16 | 10% |
| Fuselage | 72 | 45% |
| Wings | 72 | 45% |

Now pretend we could also see the 40 lost planes:

| Where hit | Returned | Lost | All hit |
| --- | --- | --- | --- |
| Engine | 16 | 24 | 40 |
| Fuselage | 72 | 8 | 80 |
| Wings | 72 | 8 | 80 |
| **All** | **160** | **40** | **200** |

Read the engine row two ways:

- **Of those that returned**, how many were hit in the engine? $16$ of $160$, which is **10%** (a column proportion).
- **Of those hit in the engine**, how many were lost? $24$ of $40$, which is **60%** (a row proportion).

For fuselage and wings, only $8$ of $80$ were lost, which is **10%**. An engine hit is 6 times as likely to bring a plane down, a gap of 50 percentage points. The most dangerous hit is the one you see least.

#### 2. Representational: the same evidence, two different worlds

Here is a second invented world. It also sends out 200 hit planes and gets back exactly the same 16, 72 and 72.

| Where hit (World B) | Returned | Lost | All hit | Share lost |
| --- | --- | --- | --- | --- |
| Engine | 16 | 4 | 20 | 20% |
| Fuselage | 72 | 18 | 90 | 20% |
| Wings | 72 | 18 | 90 | 20% |

In World B, engines are simply **hit less often**, and every hit is equally dangerous. Extra engine armor has no special value there.

So the returners alone **cannot tell World A from World B**. You need information from outside them: records of the lost planes, or a sound reason to know how often each area gets hit. If engines make up about a fifth of what enemy fire can strike, you expect about 40 engine hits in 200, which points to World A.

#### 3. Abstract: the rule

Here is the sorting that happened in World A. This picture follows cases; it is not a causal diagram.

```mermaid
flowchart LR
    A["All cases<br/>200 hit planes<br/>Engine hits: 40 (20%)"] --> F{"Selection filter<br/>Did it get home?"}
    F -->|"Yes: 160"| S["In the data<br/>Engine hits: 16 (10%)"]
    F -->|"No: 40"| M["Missing from the data<br/>Engine hits: 24 (60%)"]
```

Three names for what you just saw:

- A **selection filter** is whatever decides which cases end up in your data. Here it is "got home."
- **Survivorship bias** is the error from studying only the cases that lasted, as if they were all the cases.
- **Missing but crucial cases** are absent cases that could change your conclusion if you saw them. Here they are the lost planes.

For each kind of case:

$$
\text{number seen} = \text{number that existed} \times \text{share that passes the filter}
$$

For engine hits in World A, $16 = 40 \times 0.40$. You can rearrange this to recover what existed, $16 \div 0.40 = 40$, but **only if you know the passing share**.

> **Invariant:** the mix you see matches the mix that existed when every kind of case passes the filter at the same share. When the shares differ, the visible mix is tilted toward the kinds that pass more easily.

**Your three-question check:**

1. **Filter:** what did a case have to do to show up here?
2. **Missing:** which cases failed to do that?
3. **Tilt:** are those cases different on the thing being claimed? Would adding them shrink, hide, or flip the pattern?

---

### Worked Example, then Your Turn

#### Worked example: the fund advertisement

An invented company started 100 investment funds ten years ago. It advertises: "Our funds gain 8% a year on average." The 60 funds still open did average 8%. The other 40 were closed, and had averaged 1%. Each fund counts equally.

| Step | What we do | Why |
| --- | --- | --- |
| 1. Filter | "Still open today" | Only open funds appear in the advertisement |
| 2. Missing | The 40 closed funds | They were started too, and a buyer could have picked one |
| 3. Link | Weak funds are more likely to be closed | So passing the filter is tied to the gain being measured |
| 4. Restore | $(60 \times 8 + 40 \times 1) \div 100 = 5.2$ | A weighted average puts every fund back |
| 5. Verdict | 8% overstates it by 2.8 percentage points | The filter **inflated** the result |

The 8% is a true description of the funds *still open*. It is a poor guide to what happened to a fund *someone started with*.

#### Faded example: the bold café

A blog studies cafés still open after three years and finds that bold, unusual menus go with higher profit. It concludes: "Go bold to earn more." Invented records for all cafés that opened:

| Menu | Still open | Their average monthly profit | Closed | Their average monthly loss |
| --- | --- | --- | --- | --- |
| Bold | 30 | 6 thousand | 70 | 2 thousand |
| Plain | 80 | 3 thousand | 20 | 2 thousand |

**Done for you:** the filter is "still open after three years." Among those cafés, bold earns 6 and plain earns 3.

> [!question] Your turn  
> Find the average monthly result for **all** bold cafés and **all** plain cafés. What did the filter do to the comparison?

> [!check]- Answer & Why  
> **Bold:** $30 \times 6 = 180$ gained and $70 \times 2 = 140$ lost, so $(180 - 140) \div 100 = 0.4$ thousand.
>
> **Plain:** $80 \times 3 = 240$ gained and $20 \times 2 = 40$ lost, so $(240 - 40) \div 100 = 2$ thousand.
>
> The filter **flipped** the comparison. Bold cafés that lasted did very well, but far more bold cafés failed. Even the full table does not prove the menu *caused* the gap, because owners who choose bold menus may differ in other ways (confounding).

---

### First-Principles Mechanism & Misconceptions

**Why it happens.** A filter removes cases before you count. If removal is connected to what you are studying, it takes more of one kind than another. Every calculation afterward can be flawless and still describe the wrong mix.

**Why the tools from Simpson's paradox are not enough.** There, all the cases were present, so you could slice them or use a common case mix. Here, some rows are absent. Slicing the returners by crew, route, or weather does not bring back a lost plane.

**When a filter does *not* mislead:**

- **Loss unrelated to the question.** If a spill ruins every tenth sheet in a well-shuffled stack, you have less data but no reason to expect a tilt.
- **A claim only about the survivors.** "Funds open today averaged 8%" is a sound descriptive claim. Trouble starts when it is stretched to "starting a fund with us earns 8%."

#### Misconception 1: "The cases I can see fairly represent all cases"

> [!question] Predict  
> You interview 50 people who are over 90. Many say they ate whatever they liked. Does this show that diet does not affect reaching 90?

> [!check]- Answer & Why  
> **Refute:** no. Everyone interviewed passed the filter "lived past 90." You have not seen how many people ate the same way and died earlier.
>
> **Repair:** follow people from a younger age, including those who die, and compare the *share reaching 90* across eating habits. That comparison would still need checking for confounders.

#### Misconception 2: "Enough data will wash the bias out"

> [!question] Predict  
> You collect ten times as many returning planes, with the same filter. What happens to the 10% engine share?

> [!check]- Answer & Why  
> **Refute:** you would expect counts near 160, 720 and 720. The engine share is still $160 \div 1{,}600 = 10\%$.
>
> **Repair:** more data makes chance wobbles smaller, so you become steadier about the returners' mix. It does nothing to add the lost planes. You must change **who gets counted**, not just how many.

---

### Contrasting Cases

|  | Old houses | "Habits of famous authors" | Spilled coffee (non-example) |
| --- | --- | --- | --- |
| **Claim** | Builders used to do better work | Rising at 5 a.m. makes you successful | Average order size from the slips |
| **Filter** | Still standing | Became famous | Slip was not soaked in a shuffled stack |
| **Missing** | Houses that fell or were torn down | Early risers who never became famous | A random set of slips |
| **Linked to the claim?** | Yes: sturdy houses last longer | Cannot tell without them | No |
| **Verdict** | Old quality is likely overstated | No comparison, so no support | No tilt expected |

The first two do not prove the claims false. Old builders might have been better, and rising early might help. The filtered evidence just cannot show it.

---

### Exit Check (Unassisted Production)

Answer each without looking back.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain why an area with few holes on returning planes might be the most dangerous place to be hit. State the condition needed for that conclusion.

> [!check]- Answer & Why  
> Holes on returners record only survived hits. A deadly hit removes the plane from the data, so that area looks rarely hit among survivors. The conclusion requires a reason to believe the area is in fact hit often enough, because an area that is rarely hit would also show few holes.

> [!question] 2. Discrimination  
> Which reports are likely to be tilted by a filter, and which of them is survivorship bias?
>
> **A.** "Most restaurants open for 20 years never advertised, so advertising is unnecessary."  
> **B.** "Of all building requests filed last year, approved and refused, 70% were approved."  
> **C.** "The receipt printer failed during the lunch rush. From the remaining receipts, here is the day's average purchase."

> [!check]- Answer & Why  
> **A** is survivorship bias: only restaurants that lasted are counted, and the ones that closed without advertising are crucial.
>
> **B** shows no filter problem for this claim, because both outcomes are counted and the claim is about last year's requests.
>
> **C** has a filter that is likely to tilt the average if lunch purchases differ from others. It is not about which cases lasted, so "selection filter" is the better name. Missing data matters because of *how* it went missing.

> [!question] 3. Novel transfer  
> After a new bike helmet law, a hospital ward admits 50 cyclists with head injuries, up from 30 the year before. A headline says: "Helmet law causes more head injuries." Name the filter, the missing cases, the possible tilt, and the records you would want.

> [!check]- Answer & Why  
> **Filter:** the cyclist reached the ward alive. **Missing:** those who died at the scene. **Possible tilt:** if helmets turn some deaths into treatable injuries, ward numbers rise *because* the law helps.
>
> One invented possibility: before the law, 30 admitted plus 40 deaths makes 70 serious cases; after it, 50 admitted plus 10 deaths makes 60. The ward count rose while total serious cases fell.
>
> **Records wanted:** deaths at the scene, and the number of riders in each year (the denominator). The ward figures alone neither prove harm nor prove benefit.

> [!question] 4. Spiral link: breakfast and grades  
> "Most students on the honor roll eat breakfast, so breakfast raises grades." What is wrong with the evidence, and what other rival stories remain even after you fix it?

> [!check]- Answer & Why  
> The filter is "made the honor roll." The missing students are everyone else. If they eat breakfast just as often, there is no link at all. "Most honor-roll students eat breakfast" also answers a different question from "what share of breakfast eaters make the honor roll?"
>
> After collecting all students, a link could still come from a common cause (for example, a settled home life), reverse causation, or coincidence. Restoring missing cases removes one rival, not all of them. A link is not yet a cause.

---

### Retention Anchors

**Primitives**

- **Selection filter:** what a case had to do to get into the data.
- **Survivorship bias:** treating those that lasted as if they were all that started.
- **Missing but crucial cases:** absent cases that could change the conclusion.

**Causal edges**

- Passing shares differ between kinds of cases → the visible mix is tilted.
- Outcome affects whether a case is recorded → a pattern can shrink, hide, flip, or appear from nowhere.
- Same visible data can fit different full worlds → you need outside information to choose.

**Refuted misconceptions**

- ✗ "What I can see is representative." ✓ First ask how it got there.
- ✗ "More data fixes it." ✓ The same filter gives the same tilt.
- ✗ "The survivors share a trait, so the trait caused success." ✓ Check how many non-survivors shared it.

**One line to carry:** *Before explaining what is there, ask who is not.*
