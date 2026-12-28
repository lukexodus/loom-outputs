## Observed, Inferred, or Assumed

### Advance Organizer

**Goal.** Take any crisis report, tag each claim as **observed**, **inferred**, or **assumed**, and rewrite every inference so a reader can see what it stands on.

**What you bring.** In the last tools unit on actors, interests and capabilities (ch00.it02), you placed events on a timeline and separated what an actor *can* do (capability) from what it *means* to do (intention).

**When to use this.** Use it whenever someone's account of events might drive a decision, such as a border incident, a claimed treaty violation, an intelligence summary or a leader's speech.

> [!question] Entry Prediction  
> A defence ministry spokesperson says on live television: "We have conclusive proof that our neighbor has moved missiles to the border."
>
> You watched the broadcast. What have **you** observed?
>
> - (a) Missiles have been moved to the border.
> - (b) The ministry has conclusive proof.
> - (c) A spokesperson said these things.

> [!check]- Answer & Why  
> **Only (c).** You saw and heard a person speak. You have not seen the missiles, and you have not seen the proof.
>
> (a) may well be true, but the sentence shows you nothing that lets you check it. (b) is tempting because "conclusive proof" *sounds* like evidence. It is only a description of evidence that has not been shown to you.

### Conceptual Why + Worked Example

#### Three tags

| Tag | Meaning | Example |
| --- | --- | --- |
| **Observation** | What someone directly saw, heard, measured or received | "A satellite photo shows 30 trucks at the base." |
| **Inference** | A conclusion that goes beyond the observations but points back to them | "The base is being reinforced." |
| **Assumption** | Something taken as true with no observation offered for it | "The neighbor wants a war." |

Why bother? The three can be written in the same confident grammar. "There are trucks," "they are reinforcing" and "they want war" all read like facts, yet each can fail in a different way.

This also matters because of two ideas you already have. States have **interests** in what others believe. Under **anarchy**, no higher enforcer stands over them to compel honesty. An official statement can therefore be a report, a move meant to influence you, or both.

Intelligence analysts, whose job is to judge what is going on from incomplete information, treat this sorting as a formal duty. A US rulebook for them requires analysis to distinguish underlying information from analysts' own assumptions and judgments. ("Judgment" is their usual word for a conclusion, or inference.) [dni](https://www.dni.gov/index.php/ncsc-how-we-work/ncsc-know-the-risk-raise-your-shield/ncsc-awareness-materials/cyber-training-series/123-about/1726-objectivity)

#### The procedure

1. **Split** each sentence into single claims.
2. **Attribute** each claim: who says it, and how would they know?
3. **Test** each claim with the two questions below.
4. **Rewrite** each inference in four slots: *Judgment / Seen / Assumes / Also fits.*

```mermaid
flowchart TD
    A["Take one single claim"] --> B{"Does it say only what someone saw, heard, measured or received?"}
    B -- "Yes" --> O["OBSERVED: note who and how"]
    B -- "No" --> C{"Can you name observations in the report that point to it?"}
    C -- "Yes" --> I["INFERRED: rewrite in four slots"]
    C -- "No" --> S["ASSUMED: flag it and ask what changes if it is false"]
```

Each step has a reason:

- **Splitting** matters because one sentence can carry a solid fact and a guess together, and the fact makes the guess look solid too.
- **Attributing** matters because "X said Y" is an observation about X speaking. Y needs its own test.
- **"Assumes"** exposes the bridge between what was seen and what was concluded.
- **"Also fits"** asks for another explanation of the same observations. The US rulebook likewise calls for analysis of alternatives. [dni](https://www.dni.gov/index.php/ncsc-how-we-work/ncsc-know-the-risk-raise-your-shield/ncsc-awareness-materials/cyber-training-series/123-about/1726-objectivity)

#### Worked example: the aluminum tubes

In 2001 and 2002, US agencies studied Iraq's attempt to buy aluminum tubes. The question was whether they were for **centrifuges**, machines that spin uranium gas very fast to concentrate the part usable in a bomb, or for ordinary artillery rockets.

The five sentences below are a **teaching reconstruction** of the argument for centrifuges. They are not quoted from any document.

> 1. Iraq tried to buy thousands of high-strength aluminum tubes for uranium centrifuges.
> 2. Measurements show the tubes were made to very fine size limits.
> 3. They are too precise to be ordinary rocket parts.
> 4. Iraq has restarted its effort to build a nuclear weapon.
> 5. Its leaders will build a bomb as soon as they can.

| Claim | Tag | Why this tag |
| --- | --- | --- |
| 1a. Iraq tried to buy the tubes | Observed | Purchase attempts and a seized shipment are direct records |
| 1b. They were for centrifuges | Inferred | A purchase record for tubes does not show their use |
| 2. Very fine size limits | Observed | Size can be measured |
| 3. Too precise for rockets | Inferred | It compares the measurement with what rockets need |
| 4. Weapon effort restarted | Inferred | It is built on top of 1b |
| 5. Bomb as soon as they can | Assumed | Nothing in these five sentences shows what leaders intend |

Now rewrite the inferences so the evidence shows.

**Claim 3**

- **Judgment:** The tubes are probably not rocket parts.
- **Seen:** Their size limits are very fine. Secretary of State Colin Powell argued that they were far stricter than US requirements for similar rockets. [CBS News](https://www.cbsnews.com/news/report-us-ignored-wmd-doubts)
- **Assumes:** Iraq would order rocket parts to roughly American standards.
- **Also fits:** Iraq had its own rocket design. The tubes' dimensions and alloy matched tubes Iraq had acquired for rockets in the 1980s. [ucs](https://www.ucs.org/resources/attacks-on-science/evidence-iraqs-aluminum-tubes-misrepresented)

The "Assumes" line is where the argument is weakest, and writing it down is what makes you check it.

**Claim 4**

- **Judgment:** Iraq has restarted its weapons effort.
- **Seen:** The purchase attempt and the tube measurements.
- **Assumes:** Claim 1b is correct.
- **Also fits:** Iraq was replacing rocket parts, and the purchase says nothing about nuclear weapons.

```mermaid
flowchart LR
    O1["Observed: tubes sought"] --> I1["Inferred: for centrifuges"]
    O2["Observed: fine size limits"] --> I1
    I1 --> I2["Inferred: weapon effort restarted"]
    I2 -.-> A1["Assumed: bomb as soon as possible"]
    ALT["Other explanation: rockets"] -.-> O1
    ALT -.-> O2
```

The diagram shows a **chain**: an inference resting on another inference. If "for centrifuges" fails, everything to its right loses this support.

#### What happened

The disagreement was known at the time: most intelligence specialists favored centrifuges, but some judged the tubes were probably rocket casings, including experts at the US Energy Department. On 5 February 2003, Powell told the UN Security Council (the UN's main body for peace and security) that he was presenting facts and conclusions based on solid intelligence. [Wikipedia](https://en.wikipedia.org/wiki/Iraqi_aluminum_tubes)[sipri](https://sipri.org/commentary/essay/2023/twenty-years-ago-iraq-ignoring-expert-weapons-inspectors-proved-be-fatal-mistake)

After the US-led invasion, the Iraq Survey Group, the team sent to find the weapons, concluded that 81-mm rockets best explained the tubes and found no evidence of a matching centrifuge design. In April 2004, Powell acknowledged that the evidence now appeared less solid than he had presented it. [Wikipedia](https://www.wikipedia.org/wiki/Iraqi_aluminum_tubes)[Al Jazeera](https://www.aljazeera.com/amp/news/2004/7/12/powell-report-full-of-cia-inaccuracies)

So a **confident official statement does not prove the fact it asserts**. Confidence tells you how something was said. It may also tell you what the speaker believes or wants you to believe. The support has to come from observations. The reverse also holds: a confident statement is not proof of a falsehood.

### Faded Example

The countries here are invented. Norvia and Sudmar share a border.

> [!question] Complete the blanks
>
| Claim in the report | Tag | Reason or rewrite |
| --- | --- | --- |
| 1. Monday's satellite images show 60 armored vehicles 10 km from the border. | Observed | An image records what was there |
| 2. Images from Wednesday show a field hospital beside them. | **___** | **___** |
| 3. Sudmar is preparing to cross the border. | Inferred | Seen: **___** / Assumes: **___** / Also fits: **___** |
| 4. Sudmar's foreign minister said this is a routine exercise. | **___** | **___** |
| 5. Sudmar's leaders want to seize the river valley. | **___** | **___** |

> [!check]- Answer & Why  
> **2. Observed.** The image records a field hospital. Calling it a "combat" hospital would add a claim about its purpose.
>
> **3.** *Seen:* 60 vehicles near the border, then a field hospital. *Assumes:* Sudmar would not usually bring this setup for practice alone. *Also fits:* a large, realistic exercise. The vehicles show **capability**. Crossing is a claim about **intention**, which a photo cannot show directly.
>
> **4. Observed**, but only the fact that he said it. "It is a routine exercise" remains an untested claim. Apply the same rule to friendly and unfriendly officials.
>
> **5. Assumed.** Nothing listed shows what the leaders want, or anything about the river valley. Vehicles near a border do not identify a target. To move this claim to "inferred," you would need something like captured plans or statements about the valley.

### Boundary Conditions & Failure Modes

**"Observed" does not mean "true."** A sensor can be misread and a document can be forged. In the same Iraq debate, documents describing a supposed uranium deal with Niger reached officials, and the head of the UN's nuclear inspection agency told the Security Council in March 2003 that they were forged. Receiving a document is observed. What it says still has to be tested. [armscontrol](https://www.armscontrol.org/act/2004_09/Senate_Report)

**Secondhand accounts.** "A source says he saw missiles" means you have a record of the source *saying* so. Ask who saw what, and how many people passed it on.

**Silence.** "No troop movement has been reported" shows only that no report arrived. It becomes evidence of no movement only if someone was in a position to see one.

**Loaded words.** "Massing," "provocative" and "secret" can slip a conclusion into a description. Replace them with what was counted or recorded.

**Tags depend on what is shown.** Claim 5 about the bomb was assumed *in that short report*. A fuller report might offer observations that make it an inference.

**Do not tag everything.** In a long report, start with the claims the main conclusion depends on. Ask of each assumption: if this is false, does the conclusion still stand? US analytic guidance asks analysts to name critical assumptions and explain what follows if they are wrong. [e-education.psu.edu](https://www.e-education.psu.edu/geointmooc/print/book/export/html/2027)

**The limit of the tool.** Tagging shows *what* an inference rests on. It does not measure *how strong* the inference is. The next unit begins that work.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: A treaty dispute  
> Keller and Vasse (both invented) have a treaty allowing each no more than **four armed patrol boats** on a shared lake.
>
> 1. A photo dated 3 May shows seven Vasse boats on the lake, with guns visible on four.
> 2. Vasse has broken the treaty.
> 3. Keller's president declared the violation "beyond any doubt."
> 4. Vasse plans to take control of the lake.
> 5. Vasse's navy chief said the other three boats are unarmed training boats.
>
> Tag each claim, rewrite every inference in four slots, and name the one observation you would most want next.

> [!check]- Answer & Why
>
> 1. **Observed.** Seven boats, four with visible guns.
> 2. **Inferred.** *Judgment:* Vasse has exceeded the limit. *Seen:* seven boats, four visibly armed. *Assumes:* at least one of the other three is armed (and the photo's date and ownership details are right). *Also fits:* Vasse has exactly four armed boats, which the treaty allows.
> 3. **Observed** as a statement. It adds no information about the three boats.
> 4. **Assumed.** No observation here concerns Vasse's plans. Even a broken limit would not by itself show a plan to control the lake.
> 5. **Observed** as a statement. "They are unarmed" is untested, and the speaker has an interest in your believing it.
>
> **Most useful next observation:** a close inspection of the other three boats for weapons. It tests the assumption that claim 2 depends on. Four visible guns reach the limit, and a breach needs at least $4 + 1 = 5$ armed boats.

> [!question] Problem 2 (transfer): A broken cable  
> All places are invented.
>
> "At 02:10 the undersea data cable to our island stopped carrying signals. Tracking records put a cargo ship registered in Ruvia over the cable at 02:05. The ship cut the cable. Our communications minister announced, 'We are certain Ruvia ordered this attack.'"
>
> Separate what is shown from what is not. Rewrite any inference.

> [!check]- Answer & Why
>
> - **Signals stopped at 02:10:** observed (equipment record).
> - **Ship over the cable at 02:05:** observed (tracking record). It is only as good as the tracking system.
> - **The ship cut the cable:** inferred. *Judgment:* the ship probably damaged it. *Seen:* its position and the timing. *Assumes:* the signal loss was a physical break at that spot. *Also fits:* an equipment failure, or damage from another cause.
> - **The minister's announcement:** observed as a statement.
> - **Ruvia ordered it:** assumed. A ship's registration shows where it is listed on paper, not who gave it instructions.
> - **"Attack":** a loaded word. It assumes the damage was deliberate, and a dragged anchor could be an accident.
>
> Useful next observations would be an inspection of the break, the state of the ship's anchor and any instructions sent to the crew. The first two bear on *what happened*. The third bears on *intention* and *who ordered it*.

### Retention Anchors

**Decision triggers**

- "Officials are certain": ask what they have **shown**.
- "In order to," "plans to," "wants": you are looking at intention, so look for the evidence.
- "Therefore," "clearly," "means that": an inference is here. Write its four slots.

**Invariants**

- A statement shows that it was said, not that its content is true.
- Every inference has a bridging assumption.
- A conclusion built on an earlier inference depends on that inference holding.

**Four-slot rewrite:** *Judgment / Seen / Assumes / Also fits*

**Error traps**

- Letting one solid fact carry a guess in the same sentence.
- Questioning the other side's officials while accepting your own side's.
- Calling a claim false just because it is unsupported. "Assumed" means *not yet shown here*.
