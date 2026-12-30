## The Studies You Never See

### Advance Organizer

So far you have judged **one study at a time**: its comparison groups, its numbers, its honesty about chance. This unit asks a question that no single study can answer: **why did *this* study reach you, and what happened to the others?**

| Earlier units | This unit | Next |
| --- | --- | --- |
| Is this study's result fair? | Is the set of results I can see fair? | How do I weigh several studies together? |

**Refresher (Painting the Bullseye After Throwing):** if you test many things and choose the winner afterwards, chance alone can hand you an impressive result. Here the same trick happens *across whole studies*.

> [!question] Entry Prediction  
> A sleep tonic does **nothing at all**. Twenty small, honestly run trials test it against a dummy pill. By luck, some show extra sleep and some show less. Journals print only the trials where the tonic added 15 minutes or more.
>
> A careful reader averages every printed trial. What will they find?  
> **A.** About zero, because each trial was honest  
> **B.** A benefit of roughly 20 minutes  
> **C.** Nothing useful, because chance results cancel out

> [!check]- Answer & Why  
> **B.** Each printed trial can be perfectly accurate and the picture still false. Chance produced results on both sides of zero, but a filter kept only one side. The cancelling-out that makes averages trustworthy never gets to happen.

### Intuition to Formalism

#### Step 1: Concrete

Here are all twenty results, in extra minutes of sleep (tonic minus dummy pill):

`−24, −21, −18, −15, −12, −9, −8, −6, −3, −1, +1, +3, +6, +8, +9, +12, +15, +18, +21, +24`

- **All 20 trials:** the pluses and minuses cancel, so the average is **0**.
- **The 4 printed trials:** $(15+18+21+24)/4 = 19.5$ **minutes**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 215" width="100%" role="img" aria-label="(svg_diagram) Twenty trial results; only the four highest are published">  
<title>(svg_diagram) Twenty trials of a tonic with no real effect</title>  
<g font-family="sans-serif" font-size="12" fill="currentColor" text-anchor="middle">  
<text x="340" y="16" font-size="13">(svg_diagram) One dot per trial: filled = printed, hollow = unseen</text>  
<line x1="80" y1="120" x2="600" y2="120" stroke="currentColor" />  
<text x="140" y="138">−20</text>  
<text x="240" y="138">−10</text>  
<text x="340" y="138">0</text>  
<text x="440" y="138">+10</text>  
<text x="540" y="138">+20</text>  
<line x1="475" y1="68" x2="475" y2="125" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="560" y="62">printed if +15 or more</text>  
<line x1="340" y1="45" x2="340" y2="120" stroke="currentColor" stroke-width="2" />  
<line x1="340" y1="144" x2="340" y2="170" stroke="currentColor" stroke-width="2" />  
<line x1="535" y1="80" x2="535" y2="120" stroke="`#d97706`" stroke-width="2" />  
<line x1="535" y1="144" x2="535" y2="170" stroke="`#d97706`" stroke-width="2" />  
<g fill="none" stroke="currentColor">  
<circle cx="100" cy="105" r="4.5" /><circle cx="130" cy="105" r="4.5" /><circle cx="160" cy="105" r="4.5" /><circle cx="190" cy="105" r="4.5" />  
<circle cx="220" cy="105" r="4.5" /><circle cx="250" cy="105" r="4.5" /><circle cx="260" cy="105" r="4.5" /><circle cx="280" cy="105" r="4.5" />  
<circle cx="310" cy="105" r="4.5" /><circle cx="330" cy="105" r="4.5" /><circle cx="350" cy="105" r="4.5" /><circle cx="370" cy="105" r="4.5" />  
<circle cx="400" cy="105" r="4.5" /><circle cx="420" cy="105" r="4.5" /><circle cx="430" cy="105" r="4.5" /><circle cx="460" cy="105" r="4.5" />  
</g>  
<g fill="`#d97706`">  
<circle cx="490" cy="105" r="5" /><circle cx="520" cy="105" r="5" /><circle cx="550" cy="105" r="5" /><circle cx="580" cy="105" r="5" />  
</g>  
<text x="340" y="185">all 20 average: 0</text>  
<text x="535" y="185">printed 4 average: +19.5</text>  
<text x="340" y="208">extra minutes of sleep, tonic minus dummy pill</text>  
</g>  
</svg>

Nobody faked a number. The distortion lives entirely in **which numbers you were allowed to see**.

This is **publication bias**: whether a study gets published depends on what it found.

#### Step 2: A real case, worked through

Researchers compared what drug makers had filed with the US Food and Drug Administration (FDA, the medicines regulator) against what appeared in journals, for 12 antidepressants. Of 74 registered studies, nearly a third never appeared in print. [nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov/18199864/)

| FDA's own reading | Trials | Printed, matching the FDA | Printed, made to sound positive | Never printed |
| --- | --- | --- | --- | --- |
| Positive | 38 | 37 | 0 | 1 |
| Negative or doubtful | 36 | 3 | 11 | 22 |
| **Total** | **74** | **40** | **11** | **23** |

**Step A: what did the FDA see?** 38 of 74 were positive, about **51%**.  
*Why this first:* it is the fuller set, so it is our yardstick.

**Step B: what did a journal reader see?** Only $40 + 11 = 51$ trials were printed. Of these, $37 + 11 = 48$ looked positive, about **94%**.  
*Why the denominator changed:* the reader cannot divide by trials they do not know exist.

**Step C: did the drugs also look stronger?** The researchers scored each drug's advantage over the dummy pill, where 0 means no advantage. Journals gave 0.41. The full FDA files gave 0.31. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC2265347)

$$
\frac{0.41 - 0.31}{0.31} \approx 32\% \text{ overstated}
$$

**Step D: read it carefully.** The full-data score is still above zero. The drugs were **oversold**, which differs from being useless.

Look at the "11" column too. Those studies did appear, but were presented so that a disappointing result read as a success. That is a second filter.

#### Step 3: The second filter, inside a study

A trial usually measures many things. Its **primary outcome** is the one measurement named beforehand as the main test. **Selective outcome reporting** means choosing which measurements to show, or to put up front, after seeing the results.

| Planned before the trial | What the article says |
| --- | --- |
| Main test: pain score (no difference) | Mentioned briefly, or missing |
| Side measure: sleep quality (better) | Headline: "Treatment improves sleep" |

Publication bias hides **whole studies**. Selective outcome reporting hides **parts of a study**.

#### Step 4: The abstract rule

> **If the chance that a result reaches you depends on what the result says, then what reaches you does not represent what was found.**

When exciting results are the ones that surface, visible benefits are **overstated**. When unwelcome harms stay buried, visible harms are **understated**.

### First-Principles Mechanism & Misconceptions

#### Why it happens

```mermaid
flowchart TD
    A["All studies done"] --> B{"Written up and sent in?"}
    B -- "often not if dull" --> D["Unseen"]
    B -- "yes" --> C{"Journal accepts?"}
    C -- "no" --> D
    C -- "yes" --> E{"Which outcomes get the spotlight?"}
    E --> F["Headline you read"]
    F --> G["Attention, sales, careers, funding"]
    G -- "rewards the next exciting result" --> B
```

The bottom arrow is a **reinforcing loop**: exciting results earn rewards, and rewards encourage people to produce and promote more of them. No villain is required. A tired researcher who never writes up a "nothing happened" trial feeds the same filter.

#### The tool: pre-registration

**Pre-registration** means recording a study's plan in a public list, called a **registry**, *before the first participant joins*. The entry states what will be tested, in how many people, and which outcome is primary. Major medical journals have required this for clinical trials since 2005.

It works like a sealed guest list: you can see who was invited, so you notice who never showed up.

Places to look:

- **ClinicalTrials.gov**, a very large US-run registry
- The **World Health Organization's trial search portal**, covering registries from many countries
- The **Philippine Health Research Registry**, a public database of health studies and trials in the Philippines [pchrd.dost.gov.ph](https://www.pchrd.dost.gov.ph/news_and_updates/philippine-health-research-registry-launched-for-transparency-in-health-research-and-clinical-trials/)

**Its limit:** registering a trial does not force anyone to report it. US law requires many trials to post results within a year, yet a 2020 study of 4,209 trials that were due found that only 40.9% met that deadline. Registration also cannot rescue a weak design, such as one with no comparison group. [ora.ox.ac.uk](https://ora.ox.ac.uk/objects/uuid:9800f9a2-1c7c-47e4-8482-a8c67f14615e/files/r3n203z44x)

#### Who gains? Conflict of interest

A **conflict of interest** exists when someone who shapes a study stands to gain from one particular answer: the maker paying for it, authors holding shares or receiving fees, a researcher defending their own invention.

It matters because that person makes choices: which comparison to use, which outcome to feature, whether to publish.

#### Misconception 1: "It was peer reviewed, so it is reliable"

**Peer review** means a few outside experts read a submitted write-up and suggest changes before a journal prints it.

> [!question] Predict  
> Researchers checked 67 trials in five top medical journals against each trial's own earlier plan. In how many would you expect mismatches in outcomes serious enough to need a correction: about 5, about 20, or about 60?

> [!check]- Answer & Why  
> **Refute:** 58 of the 67 needed a correction letter. These were peer-reviewed articles in leading journals.  
> [link.springer.com](https://link.springer.com/article/10.1186/s13063-019-3173-2)  
> **Repair:** reviewers judge what is **put in front of them**. They cannot review a study that was never sent in, and they may not compare the article with the registry. Peer review is a useful filter for some errors. It is not an audit of what is missing.

#### Misconception 2: "Industry paid for it, so it is false"

> [!question] Predict  
> A company funds a trial of its own drug and reports a benefit. What can you conclude from the funding alone?  
> **A.** The result is false **B.** The result deserves a closer look **C.** Funding is irrelevant

> [!check]- Answer & Why  
> **B.** **Refute A:** in the antidepressant files, 38 company trials were positive even by the regulator's own reading. **Refute C:** a large 2017 comparison found favourable effectiveness results in about 638 per 1,000 industry-sponsored studies, against 502 per 1,000 of the others.  
> [cochranelibrary](https://cochranelibrary.com/cdsr/doi/10.1002/14651858.MR000033.pub3/full/zh-hans)  
> **Repair:** funding is a **smoke alarm**, not proof of fire. It tells you where to check the registry, the comparison and the outcomes. And public or university funding is no guarantee: in the 2020 reporting study, non-industry sponsors broke the reporting rules far more often. [medicalxpress](https://medicalxpress.com/news/2020-01-clinical-trials-complied-law-results.pdf)

#### Why this is not ordinary shopping

With a phone, you can try it, read complaints and walk away. With a medicine, feeling better may be natural recovery or expectation, so your own experience is a poor test. You depend on studies, often paid for by the seller, and you cannot see the ones left in the drawer. The "informed buyer" is missing information by design of the incentives.

### Worked Example, Then Your Turn

**Claim (invented):** "Flexorin cuts knee flare-ups by 40%!"

| Audit step | What you find | Why it matters |
| --- | --- | --- |
| 1. Size the effect | Flare-ups: 6 per 100 vs 10 per 100 | 40% relative, but 4 per 100 absolute; 25 people treated to prevent one flare-up |
| 2. Count the trials | 4 registered, all finished years ago; 1 published | Three results are unaccounted for |
| 3. Compare outcomes | Registry's primary outcome was pain score; article leads with flare-ups | The headline was promoted from the side bench |
| 4. Follow the money | Maker funded it; two authors are its employees | Shows which way choices might lean |
| 5. Judge | 40% is likely too rosy | The true benefit could be smaller or zero |

**Why stop there?** You cannot calculate the true effect from results you do not have. "Probably overstated, size unknown" is the honest answer.

> [!question] Faded Example  
> **Claim (invented):** "New nasal spray ends migraine within 2 hours."
>
> - *Step 1 (done):* pain-free at 2 hours in 30 per 100 with the spray vs 20 per 100 with dummy spray. So 10 extra per 100.
> - *Step 2 (done):* 5 trials registered and finished; 2 published, both favourable.
> - *Step 3 (yours):* the registry's primary outcome was "pain-free at 2 hours". One article reports it. The other leads with "satisfaction with treatment". What is this?
> - *Step 4 (yours):* the maker funded all five. What does that add?
> - *Step 5 (yours):* state your judgment.

> [!check]- Answer & Why  
> **Step 3:** selective outcome reporting. The planned main test in the second article was pushed aside for a friendlier one. Go and find its 2-hour result.
>
> **Step 4:** a conflict of interest. It raises suspicion about the three missing trials but does not show that any number is false.
>
> **Step 5:** "10 extra per 100" is probably a best case. Three of five trials are missing and one published article changed its spotlight. Ask for all five results on the registered outcome. Note also that "ends migraine" overstates it: 70 of 100 users were not pain-free at 2 hours.

### Contrasting Cases

All examples are invented.

| Case | What happened | Name it | Verdict |
| --- | --- | --- | --- |
| **A. Missing trials** | 6 trials of a diet pill registered; only the 2 successes printed | Publication bias | Visible benefit likely overstated |
| **B. Swapped scoreboard** | A screening trial registered "deaths from the cancer" as primary. The article headlines better 5-year survival and more cancers found; deaths, unchanged, sit in a late table | Selective outcome reporting | The headline does not show that screening saves lives |
| **C. Warning sign only** | A maker funds 3 trials, registers all before starting, reports all 3 on the planned outcomes | Conflict of interest, with no sign of filtering | Check the design; do not dismiss on funding |
| **D. Non-example** | A public study finds coffee drinkers have less disease, but drinkers were also richer | Confounding, **not** publication bias | The flaw is inside the comparison, not in what surfaced |

Case B carries an old trap. Finding disease earlier lengthens survival *measured from diagnosis* even if nobody dies later (lead-time bias), and it can find harmless cases (overdiagnosis). A swapped outcome can make screening look lifesaving when the registered test says otherwise.

### Exit Check (Unassisted Production)

Answer before opening each box.

> [!question] 1. Mechanism recall  
> Explain how a set of studies with no false numbers can still mislead. Then say how pre-registration helps and one thing it cannot do.

> [!check]- Answer & Why  
> If surfacing depends on the result, one side of the chance scatter is removed, so the average of what remains is shifted. Pre-registration shows which studies and outcomes *should* exist, so gaps and swaps become visible. It cannot force reporting or fix a poor design.

> [!question] 2. Discrimination  
> Name the main problem in each:  
> (a) A trial reports all its planned outcomes, but the lead author owns shares in the maker.  
> (b) A trial measured 12 things and printed only the 3 that improved.  
> (c) A trial with a disappointing result was never written up.  
> (d) Half the patients quit a study, mostly those who felt worse.

> [!check]- Answer & Why  
> (a) Conflict of interest: a motive is present, but no distortion is shown.  
> (b) Selective outcome reporting: parts of a study are hidden.  
> (c) Publication bias: a whole study is hidden.  
> (d) Loss to follow-up: people vanished from *within* a study, which is a different filter from studies or outcomes vanishing.

> [!question] 3. Transfer: a health-financing proposal  
> A local health insurance fund is asked to pay a company a monthly fee per enrolled member for a blood-pressure phone app. The company cites 3 published studies showing an average drop of 8 points. A registry search finds 7 completed trials of the app. The registered primary outcome was "strokes and heart attacks at 2 years". The articles report blood pressure at 3 months. What should the fund conclude and request?

> [!check]- Answer & Why
>
> - **Missing studies:** 4 of 7 are unaccounted for, so 8 points may be too high.
> - **Swapped outcome:** blood pressure at 3 months is a surrogate endpoint. Strokes and heart attacks are what matter to patients. Check whether the trials ran long enough to measure them.
> - **Incentive:** the company earns per member enrolled, whether or not anyone's health improves.
> - **Request:** results from all 7 trials on the registered outcome, plus independent testing. The fund *can* be a buyer who walks away: it can decline, or tie payment to demonstrated patient-important results.
>
> The wrong conclusion would be "the app is useless". You have shown the case is unproven, not disproven.

> [!question] 4. Spiral link: Who Got Counted, and How?  
> How is publication bias like survivorship bias, and what is the key difference?

> [!check]- Answer & Why  
> Both arise when entry into the pile you examine depends on the outcome. In survivorship bias, **people** drop out before being counted. In publication bias, **whole studies** do. The habit carries over: before reading the average, ask who or what failed to arrive.

### Retention Anchors

**Primitives**

- **Publication bias:** whether a study appears depends on its result.
- **Selective outcome reporting:** which outcomes appear depends on their results.
- **Pre-registration:** the plan is made public before participants join.
- **Conflict of interest:** someone shaping the study gains from a particular answer.

**Causal edges**

- Result-dependent filter → one-sided visible results → overstated benefit or understated harm
- Rewards for excitement → more filtering → more rewards
- Registry → expected studies and outcomes are known → gaps become detectable

**Refuted**

- ✗ "Peer reviewed means reliable." It cannot check what it was never shown.
- ✗ "Industry funded means false." It is a reason to look harder.
- ✗ "Accurate studies add up to an accurate picture." Only if their appearance did not depend on their results.

**Five-second audit:** *Registered first? All trials reported? Same primary outcome? Who gains?*

**Next:** Weighing a Body of Evidence, where you judge several studies together with the missing ones in mind.
