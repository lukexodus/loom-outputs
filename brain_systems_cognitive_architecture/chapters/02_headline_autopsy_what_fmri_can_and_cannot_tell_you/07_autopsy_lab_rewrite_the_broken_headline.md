## Autopsy Lab: Rewrite the Broken Headline

### Advance Organizer

**Goal:** take an fMRI headline you have never seen, rewrite it so it says only what the study could support, and name the limit that blocks the stronger version.

**Two refreshers:**

- **Many tests, small groups:** testing thousands of spots can produce false alarms unless corrected, and results from small groups can swing widely.
- **Converging evidence:** fMRI, timing tools such as EEG, and temporary disruption with TMS (brief magnetic pulses) answer different questions, so agreement between them is stronger than any one alone.

**When to use this procedure:** whenever a sentence goes from "scientists scanned some brains" to a claim about causes, feelings, abilities, or *you*.

You will learn two new ideas:

1. **Group average versus individual reading.** A difference between two groups' averages is a different result from being able to tell which group one person belongs to.
2. **Downgrading a claim to match its design.** You replace each too-strong word with the strongest word the study's setup has earned. The *design* is who was studied, what was compared, and what was measured.

All studies below are invented for practice.

> [!question] Entry Prediction  
> In a scan study, heavy phone users had an average activity score of 5.5 in one brain area. Light users averaged 4.0. Assume the difference is real.
>
> A new person is scanned and scores 5. Are they a heavy user, a light user, or can you not tell? Say why before opening the answer.

> [!check]- Answer & Why  
> **You cannot tell from the averages.** An average is one number that summarizes many different people. Some light users may score above 5, and some heavy users may score below it. You need to see how much the individual scores overlap.
>
> The tempting wrong step is "5 is closer to 5.5 than to 4.0, so heavy." That ignores the spread around each average.

### Conceptual Why + Worked Example

**Headline:** *"Brain Scans Can Now Tell If You're Addicted to Your Phone"*

**Study:** researchers used a questionnaire to find 10 heavy and 10 light phone users. Each person viewed pictures of phone notifications (task) and pictures of ordinary objects (control) during fMRI. The researchers looked at one area, "Region R," chosen before the study began.

The **activity score** is how much stronger the signal in Region R was for notifications than for objects, in made-up units.

#### Start with the people, not the average

| Group | Ten individual scores | Average |
| --- | --- | --- |
| Heavy users | 2, 3, 4, 5, 5, 6, 6, 7, 8, 9 | 55 ÷ 10 = **5.5** |
| Light users | 1, 2, 2, 3, 4, 4, 5, 6, 6, 7 | 40 ÷ 10 = **4.0** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" role="img" aria-label="Dot plot showing that heavy and light users have different averages but widely overlapping individual scores" width="100%">  
<title>Group averages differ, individuals overlap (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="320" y="18" text-anchor="middle" font-weight="bold">Averages differ, people overlap (svg_diagram)</text>  
<text x="15" y="93">Heavy users</text>  
<text x="15" y="173">Light users</text>  
<text x="332" y="42" text-anchor="middle">cut-off: 5 or more = "heavy"</text>  
<text x="398" y="118">average 5.5</text>  
<text x="316" y="198">average 4.0</text>  
<text x="140" y="228" text-anchor="middle">1</text>  
<text x="195" y="228" text-anchor="middle">2</text>  
<text x="250" y="228" text-anchor="middle">3</text>  
<text x="305" y="228" text-anchor="middle">4</text>  
<text x="360" y="228" text-anchor="middle">5</text>  
<text x="415" y="228" text-anchor="middle">6</text>  
<text x="470" y="228" text-anchor="middle">7</text>  
<text x="525" y="228" text-anchor="middle">8</text>  
<text x="580" y="228" text-anchor="middle">9</text>  
<text x="360" y="250" text-anchor="middle">activity score (task minus control)</text>  
</g>  
<line x1="125" y1="210" x2="595" y2="210" stroke="currentColor" stroke-width="1" />  
<line x1="332.5" y1="50" x2="332.5" y2="210" stroke="currentColor" stroke-width="2" stroke-dasharray="6 5" />  
<g fill="`#3b82f6`">  
<circle cx="195" cy="95" r="8" /><circle cx="250" cy="95" r="8" /><circle cx="305" cy="95" r="8" /><circle cx="360" cy="95" r="8" /><circle cx="360" cy="77" r="8" /><circle cx="415" cy="95" r="8" /><circle cx="415" cy="77" r="8" /><circle cx="470" cy="95" r="8" /><circle cx="525" cy="95" r="8" /><circle cx="580" cy="95" r="8" />  
<path d="M387.5 106 L381 117 L394 117 Z" />  
</g>  
<g fill="`#f59e0b`">  
<circle cx="140" cy="175" r="8" /><circle cx="195" cy="175" r="8" /><circle cx="195" cy="157" r="8" /><circle cx="250" cy="175" r="8" /><circle cx="305" cy="175" r="8" /><circle cx="305" cy="157" r="8" /><circle cx="360" cy="175" r="8" /><circle cx="415" cy="175" r="8" /><circle cx="415" cy="157" r="8" /><circle cx="470" cy="175" r="8" />  
<path d="M305 186 L298.5 197 L311.5 197 Z" />  
</g>  
</svg>

Now try to "read" individuals using the best cut-off for these scores: call anyone scoring 5 or more a heavy user.

- Heavy users correctly flagged: **7 of 10**.
- Light users wrongly flagged (false alarms): **4 of 10**.
- Total correct: 7 + 6 = **13 of 20**, or 65%. Coin-flipping would average 50%.

Even 65% is generous, because the cut-off was picked *after* seeing these scores. This is the same trap as choosing voxels (the scan's small 3D blocks) and then testing them on the same data.

#### Then add the base rate

Suppose only 100 of every 1,000 people are heavy users, and the rule keeps the same hit and false-alarm rates.

| Among 1,000 people | Flagged "heavy" |
| --- | --- |
| 100 heavy users | 70 |
| 900 light users | 360 |
| **Total** | **430** |

Of those flagged, only 70 ÷ 430, about **16%**, are heavy users. "Most heavy users score 5 or more" does not mean "most people scoring 5 or more are heavy users." The direction of the "if" matters.

#### The five-step autopsy

```mermaid
flowchart TD
    A["Step 1: Circle the verb and the target"] --> B["Step 2: Write what the study actually did"]
    B --> C["Step 3a: Signal limit. What was measured?"]
    C --> D["Step 3b: Design limit. What was assigned or changed?"]
    D --> E["Step 3c: Person limit. Group or individual?"]
    E --> F["Step 3d: Trust check. Could the result be shaky?"]
    F --> G["Step 4: Use the strongest wording the design earns"]
    G --> H["Step 5: Name the blocker and the study needed"]
```

| Step | Applied to the phone headline | Why this step matters |
| --- | --- | --- |
| 1. Claim | "Tell" + "you" + "addicted" | It promises a verdict about one person. |
| 2. Study | Two self-sorted groups, one area, averages compared | This sets the ceiling on the claim. |
| 3a. Signal | BOLD: delayed changes in blood oxygen, tied to neural activity | It does not count spikes (more closely reflecting a region's input and local processing), and it does not measure craving. |
| 3b. Design | Nobody was assigned to heavy use | Phone use might change the response, the response might encourage use, or something else might drive both. |
| 3c. Person | Wide overlap; 4 false alarms in 10 | An average gap does not give a reliable individual reading. |
| 3d. Trust | Only 10 per group | The size of the gap could change a lot in a new sample. |

A stronger response in Region R also does not prove "craving." That would be **reverse inference**: guessing a mental state from activity that many states could produce. Region R is not a single-purpose addiction module. Brain areas work with connected areas, and one area can take part in many tasks.

**Step 4, the rewrite:**

> In one small study, people reporting heavy phone use showed, on average, a stronger blood-oxygen response in Region R to notification pictures than light users did.

**Step 5, the blocker:** the group average versus individual gap. To earn "can tell about you," researchers would need to fix the rule in advance, test it on many new people, report hits and false alarms at a realistic base rate, and show that one person's score stays stable on a repeat scan. That last test is a real hurdle: a 2020 analysis by Elliott and colleagues found that many common task-fMRI measures repeat poorly within individuals.

Notice what survived. **The rewrite is still a finding.** You rejected what the headline added, not the measured difference.

### Faded Example

**Headline:** *"Meditation Grows Your Focus Center, Scans Show"*

**Study:** 40 adults were randomly assigned to four weeks of either a meditation app or audiobooks, for equal daily time. Afterward, all were scanned during an attention task and a simpler control task. In an area chosen in advance, the meditation group had a stronger average task-minus-control response. No attention test scores were reported.

**Filled in for you:**

- **Step 1, claim:** "grows" + "your" + "focus center."
- **Step 2, study:** randomly assigned groups, scanned after four weeks.
- **Step 3a, signal:** a blood-oxygen response during a task. Brain size was not what got compared.

> [!question] Your turn
>
> 1. **Design limit:** may you use a cause word such as "raised"? About what exactly?
> 2. **Person limit:** what can you say about one meditator?
> 3. **Steps 4 and 5:** write the downgraded headline and list what blocks the original.

> [!check]- Answer & Why
>
> 1. **Yes, for the measured response.** Random assignment makes other differences between the groups unlikely to be systematic. So being assigned the app *instead of audiobooks* can be said to have raised the average response, subject to how trustworthy one study of this size is.
> 2. **Very little.** Only group averages were compared. We don't know that every meditator's response rose, and nobody was scanned beforehand.
> 3. **Rewrite:** "Four weeks of a meditation app, compared with audiobooks, led to a stronger average blood-oxygen response in one area during an attention task."
>
> **Blockers:**
>
> - "Grows": activity was measured, not growth.
> - "Focus": no improvement in performance was shown. A stronger response is not automatically better; it could, for example, reflect more effort.
> - "Your": a group result does not establish an individual one.
> - "Center": one responding area is not shown to be the sole source of focus.
>
> **Why keep the cause word?** Downgrading means lowering a claim *as far as the design requires*, and no further.

### Boundary Conditions & Failure Modes

#### Failure 1: treating "overclaimed" as "fake"

These are separate judgments:

| Judgment | What it means | What would lead you there |
| --- | --- | --- |
| Wording too strong | The headline says more than the study tested | "Tells if you're addicted" from group averages |
| Result shaky | The measured difference may not repeat | Small groups, uncorrected tests, circular voxel picking |
| Result contradicted | Better evidence points the other way | A larger, well-designed repeat does not find it |

A headline can be badly worded while the study behind it is solid.

#### Failure 2: concluding that fMRI can never say anything about one person

Some individual uses exist. Surgeons may use fMRI, alongside other checks, to help locate language-related areas in a particular patient before an operation. Some research systems can also guess what a person is viewing after extensive training on that same person's scans. These uses rest on designs built and tested for individuals. A group average alone does not provide that.

#### Failure 3: missing a hidden measurement claim

"Scans show a dopamine surge of pure pleasure" has two problems. Ordinary fMRI does not measure dopamine, a neurotransmitter. And dopamine is not simply a "pleasure chemical": it also plays roles in wanting, learning from rewards, and movement.

#### Failure 4: having only the headline

If you can't find out who was compared or what was measured, don't invent a design. Write "A brain study reportedly found a link" and say the details needed to judge it are missing.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **Headline:** *"Brain Scans Pinpoint Why Your Child Can't Do Math"*
>
> **Study:** 20 children who struggle with math and 20 who don't, grouped by school tests, did arithmetic (task) and number reading (control) during fMRI. The struggling group had a weaker average response in Region P. A cut-off chosen from these scans flagged 15 of the 20 struggling children and 6 of the 20 others.
>
> 1. Rewrite the headline and name the limits that block the original.
> 2. Imagine 1,000 children, 100 of whom struggle. If the flag rates stayed the same, what share of flagged children would struggle?
> 3. Does your rewrite mean the study's finding is false?

> [!check]- Answer & Why  
> **1. Rewrite:** "In one study, children who struggle with math showed, on average, a weaker blood-oxygen response in Region P during arithmetic than other children."
>
> - **"Why":** children were not assigned to groups. The weaker response could contribute to the difficulty, result from less practice, or share another cause with it.
> - **"Your child":** the groups overlap, so an average difference is not a diagnosis.
> - **"Pinpoint":** one area's response does not show it is the only area involved.
> - **"Can't":** struggling on a school test does not show an inability to learn math.
>
> **2.** Struggling children flagged: 75% of 100 = 75. Others flagged: 30% of 900 = 270. Share: 75 ÷ (75 + 270) = 75 ÷ 345, about **22%**. Most flagged children would not be struggling. Performance in new children could be even worse, since the cut-off was chosen from the study's own scans.
>
> **3. No.** The group difference may well be real. The headline's cause and individual claims go beyond it. Whether the difference repeats is a separate question.

> [!question] Transfer: a different tool  
> **Headline:** *"Magnets Prove This Spot Is the Brain's Attention Center and Could Cure Distraction"*
>
> **Study:** 24 volunteers received TMS over spot F on one day and over a comparison spot on another, in random order. After each, they searched for a target among distracting shapes. They were slower, on average, after TMS to spot F.
>
> Rewrite it. Which strong word can you keep, and what still blocks the rest?

> [!check]- Answer & Why  
> **Rewrite:** "Briefly disrupting spot F slowed people's target search, on average, compared with disrupting another spot."
>
> **Keep the cause word "slowed."** The researchers changed brain activity and randomized the order. This supports spot F's pathway contributing to full speed on this task, which is more than an fMRI activation map alone can show.
>
> **Still blocked:**
>
> - **"The attention center":** one disrupted spot does not show it is sufficient or the only part needed. The pulses can also affect connected areas.
> - **"Cure":** disruption causing slowing does not show that boosting the spot would help. No treatment or people with attention difficulties were tested.
> - **Individuals:** an average slowing does not mean everyone slowed equally, or at all.
>
> If your rewrite said only "spot F is linked to attention," you downgraded too far.

### Retention Anchors

**Decision triggers**

| When the headline says... | Ask... |
| --- | --- |
| "You," "detects," "diagnoses" | Was individual reading tested on new people? What were the false alarms? |
| "Causes," "makes," "why" | Was anything randomly assigned or directly disrupted? |
| "Feels," "craves," "loves" | Is this reverse inference? |
| "Center," "the area for" | What shows this area is necessary or sufficient? What about connected areas? |
| "Neurons fire," "chemical surge" | Did the tool measure that at all? |

**Invariants**

- fMRI's BOLD signal tracks blood-oxygen changes related to neural activity. It is not a direct count of spikes.
- A difference in group averages does not by itself identify any individual.
- The design sets the ceiling on the claim.
- A good rewrite says what *was* found, then names what blocks the stronger claim.

**Common error traps**

- "The headline overreaches, so the study is junk."
- "The difference is real, so the scan can read me."
- "All brain studies are only correlations." Random assignment and TMS can support cause claims.
- "Just add *may* to the headline." A vague hedge does not say what was measured or which limit applies.

**One-line routine:** circle the promise, state what was done, then shrink the promise until it fits.
