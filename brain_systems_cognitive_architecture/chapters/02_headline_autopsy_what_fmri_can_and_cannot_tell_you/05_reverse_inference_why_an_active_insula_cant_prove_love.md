## Reverse Inference: Why an Active Insula Can't Prove Love

### Advance Organizer

**Goal:** When someone says "region R was active, so the person felt F," you will be able to work out how much that activity should change your belief.

**What you already have:**

- From *Fires and Alarms*: fires set off alarms reliably, yet many alarms aren't fires.
- From *Headline vs. Experiment*: "Brain Scan Shows You Love Your Phone" claimed more than the experiment tested.
- From *Rewriting "Brain Center" Claims*: "region R is involved in F" is much weaker than "R is the center for F."

**When to use this procedure:** use it whenever a claim starts from brain activity and ends at a thought or feeling.

> [!question] Entry Prediction  
> The **insula** is a patch of cortex folded deep inside each side of the brain. Suppose it becomes active in 60% of moments when people feel love. You see someone's insula become active. Is the chance they are feeling love 60%, higher, lower, or impossible to say?

> [!check]- Answer & Why  
> **Impossible to say yet.** The 60% starts from love and asks about the insula. Your question starts from the insula and asks about love. To turn the "if" around, you also need to know how common love is (the base rate) and how often the insula is active *without* love.

### Conceptual Why + Worked Example

#### One beep, many causes

===TAPESTRY_VISUAL_PLACEHOLDER===

<!-- tapestry-visual:start id=ch02.it05.v1 -->
![A kitchen smoke alarm beeps while burnt toast, a smoking pan, shower steam and a small real fire each send vapour toward it.](Attachments/ch02_it05_v1.jpg)
*Four causes, one beep: the sound alone cannot tell you which happened.*
<!-- tapestry-visual:end id=ch02.it05.v1 -->

In the illustration, the **beep** stands for brain activity, **real fire** stands for the feeling in the headline, and **burnt toast, smoking pan and shower steam** stand for other mental events that activate the same region.

The analogy breaks in two places. A brain region was not built to detect one particular feeling, and its activity comes in degrees rather than as a simple beep or silence.

#### Two directions, three terms

| Term | Direction | Plain meaning |
| --- | --- | --- |
| **Forward inference** | feeling → region | We set up F (with a task and a control), then see whether R responds. |
| **Reverse inference** | region → feeling | We see R respond, then guess that F happened. |
| **Region selectivity** | how exclusive R is | How much more often R is active with F than without it. |

Forward inference is what the experiment is built to do. Reverse inference is a guess running the other way. It can be a useful guess, but its strength depends on selectivity and base rate.

#### The real case

In 2011, Martin Lindstrom argued in a New York Times op-ed that insula activity showed people love their iPhones. Russell Poldrack and 44 other neuroscientists objected. **[Verified]** They noted that the insula is active in as many as one third of all brain imaging studies, and that in studies of decision making it is more often associated with negative than positive emotions. [poldrack.github.io](https://poldrack.github.io/blog/posts/nyt-letter-to-editor-uncut-version/index.html)

So the insula has low selectivity for love. It is not a single-function "love module."

#### Worked count

**[Unverified: the numbers below are invented for counting practice.]** Picture 1,000 moments.

| Step | Count | Why this step |
| --- | --- | --- |
| 1. Apply the base rate | 100 involve love, 900 don't | This is your belief *before* seeing the scan. |
| 2. Count hits | 60% of 100 = **60** | Love moments with an active insula. |
| 3. Count false alarms | One third of 900 = **300** | Non-love moments with an active insula. |
| 4. Keep only active cases | 60 + 300 = **360** | You saw activity, so quiet moments drop out. |
| 5. Find love's share | 60 of 360 ≈ **17%** | This is your belief *after* seeing the scan. |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 340" role="img" font-family="sans-serif" font-size="14">  
<title>Counting tree for the insula example (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="340" fill="#ffffff" />  
<g stroke="#666666" stroke-width="1.5">  
<line x1="340" y1="56" x2="180" y2="100" />  
<line x1="340" y1="56" x2="500" y2="100" />  
<line x1="180" y1="140" x2="100" y2="186" />  
<line x1="180" y1="140" x2="255" y2="186" />  
<line x1="500" y1="140" x2="425" y2="186" />  
<line x1="500" y1="140" x2="580" y2="186" />  
<line x1="100" y1="230" x2="250" y2="278" />  
<line x1="425" y1="230" x2="400" y2="278" />  
</g>  
<g fill="#ffffff" stroke="#444444" stroke-width="1.5">  
<rect x="260" y="16" width="160" height="40" rx="6" />  
<rect x="100" y="100" width="160" height="40" rx="6" />  
<rect x="420" y="100" width="160" height="40" rx="6" />  
<rect x="185" y="186" width="140" height="44" rx="6" />  
<rect x="510" y="186" width="140" height="44" rx="6" />  
</g>  
<g fill="#ffe9b3" stroke="#a86b00" stroke-width="2">  
<rect x="30" y="186" width="140" height="44" rx="6" />  
<rect x="355" y="186" width="140" height="44" rx="6" />  
<rect x="110" y="278" width="460" height="46" rx="6" />  
</g>  
<g fill="#111111" text-anchor="middle">  
<text x="340" y="41">1,000 moments</text>  
<text x="180" y="125">100 love</text>  
<text x="500" y="125">900 not love</text>  
<text x="100" y="213">60 active</text>  
<text x="255" y="213">40 quiet</text>  
<text x="425" y="213">300 active</text>  
<text x="580" y="213">600 quiet</text>  
<text x="340" y="306">360 active moments, only 60 are love: about 17%</text>  
</g>  
</svg>

In symbols:

$$
\text{belief after} = \frac{\text{hits}}{\text{hits} + \text{false alarms}} = \frac{60}{60+300} \approx 17\%
$$

Belief rose from 10% to 17%. The activity is a weak clue, and about 83% of active moments are not love.

#### What selectivity changes

Keep 100 love moments and 60 hits, and vary only the false alarms among the other 900.

| Active without love | False alarms | Belief after | Verdict |
| --- | --- | --- | --- |
| 60% (same as with love) | 540 | 60 of 600 = 10% | No shift at all |
| About 33% | 300 | 60 of 360 ≈ 17% | Small shift |
| 1% (highly selective) | 9 | 60 of 69 ≈ 87% | Large shift |

The region is "linked to love" in every row, with the same 60% hit rate. Only the false alarms differ.

### Faded Example

> [!question] Fill the gaps  
> **Headline:** "Shoppers' amygdalas lit up at price tags, so prices terrify us."
>
> The **amygdala** is a small cluster of neurons deep in each side of the brain. It responds during fear, and also to other things such as surprising or emotionally intense events, including pleasant ones.
>
> **[Unverified: invented practice numbers.]** Out of 1,000 moments, 50 involve fear. The amygdala is active in 80% of fear moments and 20% of other moments.
>
> 1. Direction of the headline's inference: ______
> 2. Hits: 80% of 50 = 40
> 3. Non-fear moments: ______
> 4. False alarms: ______
> 5. All active moments: ______
> 6. Belief in fear before and after: ______ → ______

> [!check]- Answer & Why
>
> 1. **Reverse inference** (region → feeling).
> 2. Hits are given: 40.
> 3. 1,000 − 50 = **950**.
> 4. 20% of 950 = **190**. These are the "burnt toast" cases.
> 5. 40 + 190 = **230**.
> 6. **5% → 40 of 230 ≈ 17%**.
>
> Fear is now more likely than before, but about 83% of active moments still aren't fear. "Fear can activate the amygdala" is a forward statement, so it does not mean "amygdala activity is fear."

### Boundary Conditions & Failure Modes

**The base rate depends on the situation.** If an experiment is designed so that half of all moments involve love, the same insula gives 300 hits and about 167 false alarms. Belief after is about 64%. That is a rise from 50%, and it still falls well short of proof.

**"One third of studies" is only a rough warning.** It counts studies, not moments in one person's life, and it includes studies that may involve love. It shows that the insula is busy across many tasks, but it is not the exact false-alarm rate to plug into a particular case.

**Missing false-alarm rate.** If nobody knows how often R is active without F, you cannot compute the shift. A study linking R to F supplies only part of the picture: the hits. It does not make later activity in R proof of F.

**Lesions answer a different question.** Damage that disrupts a feeling can suggest a region is *necessary* for it. The region could still take part in many other functions, so necessity does not give you selectivity.

**The measurement comes first.** fMRI does not record neurons firing directly. It records the delayed BOLD blood signal, which mainly reflects input and local processing. A shaky activation map, for example one built with circular voxel selection, weakens the claim before you start counting.

**Chemicals are not on the map.** Ordinary fMRI does not measure dopamine. Dopamine is also not a simple pleasure chemical: it is closely tied to wanting things and to learning what predicts reward.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> **[Unverified: invented practice numbers.]** Out of 1,000 moments, 200 involve disgust.
>
> - Region A is active in 75% of disgust moments and 25% of other moments.
> - Region B is active in 50% of disgust moments and 5% of other moments.
>
> If you see each region active, what is the chance of disgust? Which region is the better clue, and why?

> [!check]- Answer & Why  
> **Region A:** 150 hits and 200 false alarms, so 150 of 350 ≈ **43%**.
>
> **Region B:** 100 hits and 40 false alarms, so 100 of 140 ≈ **71%**.
>
> **B is the better clue**, even though it responds during fewer disgust moments. It is far more selective: it is active 10 times as often with disgust as without, compared with 3 times for A.

> [!question] Transfer: a new headline  
> "Social media likes light up the brain's reward center, proving each like is a burst of dopamine pleasure." The study used fMRI and compared viewing posts with many likes against posts with few. What can you accept, what can't you, and what number would you ask for?

> [!check]- Answer & Why  
> **Can accept (if the analysis is sound):** showing many likes, compared with few, changed the BOLD signal in that region. This is the forward direction, tested by the comparison.
>
> **Can't accept:**
>
> - **"So it was pleasure."** This is reverse inference. A "reward" region can also respond when people anticipate or learn about something that matters to them, so its activity does not single out pleasure.
> - **"A burst of dopamine."** fMRI of this kind did not measure dopamine, and dopamine does not equal pleasure.
>
> **Ask for:** how often this region is active when people feel *no* pleasure, together with how often pleasure occurs in this kind of situation.

### Retention Anchors

**Decision trigger:** when you see "lit up, so they felt...", say *reverse inference* and start counting.

**Procedure:**

1. Set the base rate.
2. Count hits.
3. Count false alarms.
4. Divide hits by all active cases.
5. Compare belief before and after.

**Invariant:** if a region is active equally often with and without F, seeing it active changes nothing.

**Error traps:**

| Trap | Correction |
| --- | --- |
| "F activates R, so R means F." | You flipped the "if." |
| "A study linked R to F." | Ask what else activates R. |
| "This region is the F center." | Regions usually take part in many functions. |
| "Reverse inference is always worthless." | It can shift belief, sometimes a lot, when the region is selective. |
