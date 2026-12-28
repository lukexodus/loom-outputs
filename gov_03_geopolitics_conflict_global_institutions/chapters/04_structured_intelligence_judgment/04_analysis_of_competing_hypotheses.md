## Analysis of Competing Hypotheses

### Advance Organizer

**Goal.** Given an unclear crisis, you will lay several explanations side by side, test every piece of evidence against all of them, and rank them by **what counts against each**.

**You already have**

- **Likelihood as Counts:** ask how many cases out of 10 would show this clue if an explanation were true.
- **Key Assumptions Check:** write down what your judgment takes for granted, then use the linchpin test to ask what happens if one of those things is false.

**Use this procedure when** there are at least two serious explanations, the evidence is mixed, and being wrong is costly.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Competing hypotheses** | Rival explanations for the same situation, set up so that they can be tested against each other |
| **Diagnostic evidence** | A clue that fits some of those explanations better than others |
| **Disconfirmation** | Testing an explanation by looking for what counts against it |

The full method is called **Analysis of Competing Hypotheses**, or ACH. A *matrix* is simply a grid: evidence down the side, hypotheses across the top.

> [!question] Entry Prediction  
> It is the morning of 31 July 1990. Iraq has troops on Kuwait's border. An analyst sorts the clues into two piles.
>
| Supports "Iraq is only applying pressure" | Supports "Iraq will invade" |
| --- | --- |
| Iraq's complaints are about oil and debt | Large troop buildup |
| Saddam Hussein told Egypt's president he would not attack during mediation | Supply units moving south |
| Egypt's leader passed on reassurance |  |
| Jordan's king passed on reassurance |  |
| Iraq agreed to talks |  |
| Artillery for an assault not yet seen forward |  |
>
> The analyst says, "Six beats two, so it is pressure." Name at least two things wrong with this.

> [!check]- Answer & Why
>
> 1. **Copies were counted as separate clues.** The Egyptian and Jordanian reassurances plausibly trace back to Saddam's own word. This is circular reporting.
> 2. **Several clues fit both explanations.** An attacker can also complain about oil, promise restraint, and attend talks. These promises are cheap talk.
> 3. **Each clue was tested against only one explanation.** A large buildup was filed under "invade", yet a pressure campaign needs one too.
>
> The number of items in a pile mostly shows what the analyst chose to put there.

### Conceptual Why + Worked Example

#### Why counting support fails

The following counts are **invented for illustration**. Picture 10 crises where a state only meant to apply pressure, and 10 where it meant to attack.

| Clue | Seen in pressure cases | Seen in attack cases | What it tells you |
| --- | --- | --- | --- |
| Troops massed at the border | 10 of 10 | 10 of 10 | Nothing about which is which |
| Fuel and ammunition supplies moved forward | 3 of 10 | 9 of 10 | Appears 3 times as often before attacks |

The first clue is dramatic but **not diagnostic**. You could collect fifty clues like it and still be unable to separate the explanations. This extends the idea of motive-diagnostic evidence from *Greedy or Insecure?*: a useful clue is one that the rival explanations expect to different degrees.

Disconfirmation follows from this. "This fits my explanation" is weak, because it may fit the others too. "This would be surprising if my explanation were true" does real work.

#### The procedure

```mermaid
flowchart TD
    H["1. List competing hypotheses"] --> E["2. List evidence and merge copies"]
    E --> M["3. Test each item against every hypothesis"]
    M --> D["4. Set aside items with the same mark in every column"]
    D --> C["5. Count the marks against each hypothesis"]
    C --> S{"6. Would one doubtful item change the ranking?"}
    S -- Yes --> V["Check that item and report the ranking as fragile"]
    S -- No --> R["Report the full ranking and what would change it"]
```

Richards Heuer, who developed ACH at the CIA, set out a fuller eight-step version. These six keep its core. [isc.sans.edu](https://isc.sans.edu/diary/22460)

Use three marks:

| Mark | Question it answers | Score against |
| --- | --- | --- |
| **C** (consistent) | Could easily happen if the hypothesis were true | 0 |
| **I** (inconsistent) | Would be surprising if it were true | 1 |
| **II** (strongly inconsistent) | Would be very hard to explain if it were true | 2 |

#### Worked example: the Kuwait border, 31 July 1990

This matrix is a teaching reconstruction. It is not a document written at the time.

**Step 1: List the hypotheses.** *Why:* an explanation that has no column never gets tested.

- **H1, pressure only:** Iraq wants concessions and will not use force (compellence, possibly a bluff).
- **H2, limited grab:** Iraq will seize a disputed oilfield (Rumaila) and two islands (Warbah and Bubiyan).
- **H3, full invasion:** Iraq will take all of Kuwait.

**Step 2: List the evidence.** *Why:* writing it all down before judging stops the most memorable item from taking over.

- On 17 July Saddam gave a sharp speech attacking the oil policies of Kuwait and the United Arab Emirates. [irp.fas.org](https://irp.fas.org/dia/product/gulfwar/GW_part1.html)
- He assured Egypt's President Mubarak that nothing military would happen while mediation continued. Egyptian and Jordanian leaders reportedly told Saudi Arabia that the troop movements were just an exercise. Treat this as **one** item with one likely origin. [globalsecurity](https://www.globalsecurity.org/wmd/library/news/iraq/1990/900828-152454.htm)[thefridaytimes](https://www.thefridaytimes.com/26-May-2022/gulf-war-log-the-making-of-operation-desert-storm-part-i)
- By 31 July, reports put nearly 100,000 Iraqi troops at the border, around five times Kuwait's army. [globalsecurity](https://www.globalsecurity.org/wmd/library/news/iraq/1990/900828-152454.htm)
- On 21 July the arriving divisions had no supply support units. By 27 July, reports showed the supply train of the Republican Guard (Iraq's elite force) heading toward the border. [irp.fas.org](https://irp.fas.org/dia/product/gulfwar/GW_part1.html)
- US intelligence noticed missing artillery in the late July buildup, which raised some doubt about Iraq's intentions. [issuu](https://issuu.com/dellvzla/docs/liberating_kuwait/s/16527921)
- Talks were set in Jeddah, Saudi Arabia, for 31 July.

**Step 3: Fill the matrix one row at a time.** *Why:* moving across a row forces the comparison. Working down your favorite column invites confirmation bias.

| Evidence | H1 pressure | H2 limited grab | H3 invasion | Reason for the marks |
| --- | --- | --- | --- | --- |
| E1. Public oil and debt complaints | C | C | C | Any of the three could start this way |
| E2. Pledge of no attack during mediation | C | C | C | Cheap talk costs an attacker little |
| E3. Iraq attends talks | C | C | C | Talks can pressure, or buy time |
| E4. About 100,000 troops | C | **I** | C | Far more than a small grab needs |
| E5. Supply train moving south | **I** | C | C | Costly and unnecessary for a mere show |
| E6. Assault artillery not seen forward | C | **I** | **I** | An attack would be expected to need it |

**Step 4: Set aside E1, E2, and E3.** *Why:* they cannot change the order. Keep them on a side list, because adding a new hypothesis could make them diagnostic.

**Step 5: Count against each column.**

|  | H1 | H2 | H3 |
| --- | --- | --- | --- |
| Score against | 1 (E5) | 2 (E4, E6) | 1 (E6) |

H2 ranks last. **H1 and H3 are tied.** *Why this is a useful result:* it shows that pressure and invasion hinge on two items, supplies and artillery. The pile of reassurances settles nothing.

**Step 6: Stress-test and update.** *Why:* a ranking that rests on one item is only as sound as that item. E6 is an *absence*, which could change quickly or could reflect something not yet seen.

On 1 August, analysts confirmed that artillery needed for an offensive had moved into forward assembly areas. Replace E6: [irp.fas.org](https://irp.fas.org/dia/product/gulfwar/GW_part1.html)

| Evidence | H1 | H2 | H3 |
| --- | --- | --- | --- |
| E6 revised: assault artillery moves forward | **I** | C | C |
| New score against (all rows) | **2** | **1** | **0** |

H3 now ranks first. Iraq invaded on 2 August.

Judgments at the time differed. A 25 July US military intelligence assessment read the posture mainly as pressure on Kuwait, while noting the forces were enough to invade. Some officers in the same system warned that invasion was coming. [irp.fas.org](https://irp.fas.org/dia/product/gulfwar/GW_part1.html)

### Faded Example

*Fictional case.* An undersea power cable serving the state of Lorvia is cut. A cargo ship dragged its anchor across it. The ship had recently left a port in Dask, Lorvia's rival.

- **H1:** pure accident.
- **H2:** the Dask government directed it (a gray-zone action).
- **H3:** a careless crew noticed a problem and sailed on anyway.

| Evidence | H1 | H2 | H3 |
| --- | --- | --- | --- |
| E1. Anchor dragged for 90 km, which a crew would normally notice | I | C | C |
| E2. Ship had called at a Dask port | C | C | C |
| E3. Dask denies involvement | C | C | C |
| E4. Inspectors find a broken part in the anchor brake | ? | ? | ? |
| E5. Ship's position transmitter (a radio that broadcasts its location) was off only near the cable | ? | ? | ? |

> [!question] Complete the analysis
>
> 1. Mark E4 and E5.
> 2. Which rows do you set aside?
> 3. Score and rank the hypotheses.
> 4. Remove E5. What happens, and what should you do next?

> [!check]- Answer & Why
>
| Evidence | H1 | H2 | H3 |
| --- | --- | --- | --- |
| E4 | C | I | C |
| E5 | II | C | II |
>
> - **E4:** a broken brake is what accident or carelessness would expect. A planned operation could use a faulty ship, but that is more surprising.
> - **E5:** neither a mechanical accident nor mere carelessness explains switching off a transmitter at just that place. This assumes it was switched off on purpose.
> - **Set aside:** E2 and E3.
> - **Scores against:** H1 = 3, H2 = 1, H3 = 2. Ranking: H2, H3, H1.
> - **Without E5:** H1 = 1, H2 = 1, H3 = 0. H3 moves to first.
>
> E5 is the linchpin. Check whether the signal gap was deliberate or a reception failure before reporting H2. Until then, call the ranking fragile.

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | Response |
| --- | --- | --- |
| Missing hypothesis | ACH can only rank what you listed | If every column collects heavy marks against it, add a hypothesis |
| Ignored base rate | The grid does not show how common each explanation was to begin with | Record base rates beside the matrix |
| Staged evidence | An adversary may control what you see | Give little weight to anything cheap for the adversary to fake |
| Double counting | Several rows come from one source or one cause | Merge them |
| One weak "I" | A bad report pushes a true hypothesis down | Check source reliability and information credibility, then stress-test |
| False precision | A score looks like a measured chance | Read scores as a rough ordering only |

**A base-rate example.** Suppose pressure campaigns outnumber attacks 30 to 10, and supplies move forward in 3 of 10 pressure cases and 9 of 10 attack cases. That gives $30 \times \frac{3}{10} = 9$ pressure cases and $10 \times \frac{9}{10} = 9$ attack cases with supplies forward. A clue that strongly favors attack still leaves the two **even**.

**How well does ACH work?** It is not a proven cure for bias. A 2019 study of intelligence analysts found mixed results on confirmation bias, and signs that ACH may add inconsistency and error. A test of the version taught to UK intelligence found no statistically significant reduction in confirmation bias. A sensible reading [Inference] is that ACH makes reasoning visible so that others can challenge it, but the quality of the judgment still depends on the hypotheses, evidence, and marks. [strathprints.strath.ac.uk](https://strathprints.strath.ac.uk/69049/)[informahealthcare](https://informahealthcare.com/doi/epub/10.1080/02684527.2018.1534640)

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem (fictional)  
> Marek has moved warships into a strait that carries Teval's exports. Marek's aim could be **H1**, an exercise only; **H2**, forcing Teval to drop a port deal with another state; or **H3**, preparing to close the strait to all traffic.
>
> - a. Twelve Marek warships are in the strait.
> - b. Marek state television calls it a routine exercise.
> - c. Three former officials repeat this, each citing that broadcast.
> - d. Teval's diplomats, with a reliable record, report a private message: the ships stay until the port deal is dropped.
> - e. Marek's minelaying ships remain in port.
> - f. Marek's own tankers are still booked to use the strait next month.
> - g. The exercise notice appeared after the ships arrived, although Marek usually gives weeks of notice.
>
> Build the matrix, set aside what you should, rank the hypotheses, and stress-test the result.

> [!check]- Answer & Why
>
| Evidence | H1 | H2 | H3 |
| --- | --- | --- | --- |
| a. Warships present | C | C | C |
| b and c. Exercise claim (one item) | C | C | C |
| d. Private demand | II | C | C |
| e. Minelayers in port | C | C | I |
| f. Own tankers booked | C | C | I |
| g. Late notice | I | C | C |
| **Score against** | **3** | **0** | **2** |
>
> - **Merge b and c**, then set aside that item and a. They fit all three.
> - **Ranking:** H2, H3, H1.
> - **Without d:** H1 = 1, H2 = 0, H3 = 2. H2 still ranks first, although H1 moves ahead of H3.
> - **What separates H2 from H3:** items e and f. Movement of minelayers or cancellation of Marek's tanker bookings would require a new ranking.
>
> Trade through the strait counts against closing it, because closure would hurt Marek too. It does **not** make closure impossible. A state may accept economic loss for a goal it values more.

> [!question] Transfer: a trade crisis (fictional)  
> Quor stops mineral shipments to Ilan a week after Ilan criticizes it. The hypotheses are deliberate pressure, production failure, or Quor saving supply for its own factories.
>
> A commentator says it is production failure: the mine is old, a storm just passed, officials cite maintenance, and Quor needs export income so would not stop sales by choice. You also learn that shipments to every other buyer continue at normal volume.
>
> Which evidence matters most, and what new finding would make you reconsider pressure?

> [!check]- Answer & Why  
> **Normal shipments to other buyers matter most.** A general production failure would be expected to affect several buyers, so mark it II against production failure. It is also surprising if Quor is saving supply for itself (I), and consistent with targeted pressure (C).
>
> The commentator's four points do little to separate the explanations. An old mine, a storm, and a maintenance statement can exist while Quor is applying pressure. A state using compellence may also accept lost income. A list of compatible facts cannot outweigh one strongly diagnostic fact against the favored explanation.
>
> **What would reopen the case:** evidence that Ilan buys a special grade from a separate production line, and that this line broke. Other shipments would then be expected to continue. This is a more precise production-failure hypothesis, so add it as a column and mark every row again, including those you set aside.

### Retention Anchors

**Decision triggers**

- "Everything points to X." Ask whether the same items also point to Y.
- "We have many reports." Ask how many independent origins they have.
- "The situation just changed." Re-mark the affected rows.

**Invariants**

- Rival hypotheses come before the matrix.
- Mark **across** each row.
- An item with the same mark everywhere does not change the ranking.
- Rank by evidence **against**, then test the items that decide the order.
- Report every hypothesis, including ties and what could change them.

**Error traps**

| Trap | Correction |
| --- | --- |
| Most supporting items wins | Fewest and weakest marks against ranks first |
| Dramatic means diagnostic | Compare how often each hypothesis would produce it |
| Consistent means proven | Consistent only means "not surprising" |
| Set aside means false | The item may be true but unable to separate these hypotheses |
| Ranked first means certain | The truth may be missing from your list, or the evidence may change |
