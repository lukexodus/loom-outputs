## Finding Disease That Would Never Hurt

### Advance Organizer

**Where this fits:** Chapter 3 asks whether screening (testing people who feel well) saves lives. In the last unit, you saw that screening tends to catch slow disease, because slow disease stays silent but findable for longer.

**The problem this unit solves:** Some findings are so slow, or so harmless, that they would *never* have caused trouble. You need a way to spot this in the numbers.

**Words used below**

- **Abnormality:** something in the body that looks different from healthy tissue.
- **Advanced case:** disease found after it has grown or spread to a dangerous stage.
- **Thyroid:** a small gland in the neck that helps set how fast the body uses energy.
- **Ultrasound:** a picture of the inside of the body made with sound waves.

> [!question] Entry Prediction  
> In an imaginary region, neck scans become popular. Thyroid cancer diagnoses rise from 10 to 100 per 100,000 people per year. Before the scans, 1 person per 100,000 died of it each year.
>
> Ten years later, is the yearly death figure most likely near **0.1**, near **0.5**, or still near **1**? Write down your choice and one reason.

> [!check]- Answer & Why  
> Diagnosis counts alone cannot tell you. If the 90 extra cases were dangerous cancers caught in time, deaths should eventually fall. If they were cancers that would never have hurt anyone, deaths stay near 1, because those people were never going to die of it.
>
> "More found" and "fewer die" are two separate measurements. You have to check both.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one woman, two possible lives

Lorna is a made-up patient, 62 years old, who feels fine. A scan finds a tiny thyroid cancer. It is real: a lab confirms it. Suppose we could watch both of her futures.

|  | Life with the scan | Life without the scan |
| --- | --- | --- |
| Age 62 | Told she has cancer | Knows nothing |
| Treatment | Thyroid removed | None |
| Afterward | Takes hormone pills daily | Cancer stays tiny and silent |
| Age 85 | Dies of heart disease | Dies of heart disease |

The scan did not lengthen her life. It gave her a diagnosis, an operation and lifelong pills. In real life she sees only the left column, so she may well believe the scan saved her.

- **Overdiagnosis** is correctly diagnosing a condition that would never have caused symptoms or death in that person's lifetime.
- **Overtreatment harm** is the damage from treatment that could not have helped, such as treatment of an overdiagnosed condition.

#### Representational: count two groups (Worked Example)

These are invented numbers. Two similar groups of 10,000 people are followed for 15 years. One group is offered screening during the first 5 years. The other is not.

| Over 15 years | No screening | Screening |
| --- | --- | --- |
| All diagnoses | 100 | 150 |
| Advanced cases | 30 | 29 |
| Deaths from this cancer | 20 | 20 |

**Step 1: find the extra diagnoses.** $150 - 100 = 50$.  
*Why:* the unscreened group shows how much disease comes to light without screening.

**Step 2: ask whether this is only earlier finding.** Lead time moves a diagnosis to an earlier date. It does not create a new one. After screening stops, the unscreened group should catch up as its hidden cases cause symptoms.  
*Why:* 10 further years have passed and, in this example, the gap is still 50.

**Step 3: size the problem.** $50 / 150 = 1/3$.  
*Why:* about 1 in 3 diagnoses in the screened group appear to be overdiagnoses.

**Step 4: check for benefit.** Advanced cases moved from 30 to 29, and deaths stayed at 20.  
*Why:* if the 50 extra cases had been future dangers caught early, advanced cases and deaths should have dropped noticeably.

> [!question] Faded Example  
> Same design, new invented numbers per 10,000 people. No screening: 40 diagnoses, 12 advanced cases, 5 deaths. Screening: 64 diagnoses, 11 advanced cases, 5 deaths.
>
> Step 1 is done: extra diagnoses $= 64 - 40 = 24$.
>
> Complete Step 3 (what share of screened-group diagnoses?) and Step 4 (what happened to harm?).

> [!check]- Answer & Why  
> **Share:** $24 / 64 = 37.5\%$. You divide by 64 because the question is about the diagnoses made in the screened group.
>
> **Harm:** advanced cases fell by only 1 and deaths did not fall. Many more people were labeled sick, with little or no sign that fewer became seriously ill.

#### Abstract: the warning signature

(svg_diagram) Two schematic patterns over time:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 312" width="100%" role="img" aria-label="Helpful screening shows a temporary rise in diagnoses followed by fewer advanced cases and deaths. The overdiagnosis warning shows diagnoses jumping and staying high while advanced cases and deaths stay flat."><title>Screening patterns (svg_diagram)</title><g font-family="sans-serif" font-size="13" fill="currentColor" text-anchor="middle"><text x="165" y="22">Screening that helps (idealized)</text><text x="485" y="22">Overdiagnosis warning</text><text x="100" y="44" font-size="11">screening starts</text><text x="420" y="44" font-size="11">screening starts</text><text x="165" y="278" font-size="11">years →</text><text x="485" y="278" font-size="11">years →</text></g><g stroke="currentColor" fill="none"><path d="M40,50 V262 H290 M360,50 V262 H610" stroke-width="1" /><path d="M100,50 V262 M420,50 V262" stroke-width="1" stroke-dasharray="2 4" opacity="0.5" /><path d="M40,150 H100 C115,70 135,70 155,110 C170,150 180,166 205,164 C235,162 250,150 290,150" stroke-width="3" /><path d="M40,200 H140 C170,200 190,220 230,220 H290" stroke-width="2" stroke-dasharray="9 5" /><path d="M40,232 H180 C210,232 225,250 265,250 H290" stroke-width="3" stroke-dasharray="2 5" /><path d="M360,150 H420 C432,80 440,72 460,72 H610" stroke-width="3" /><path d="M360,200 H610" stroke-width="2" stroke-dasharray="9 5" /><path d="M360,232 H610" stroke-width="3" stroke-dasharray="2 5" /><path d="M110,298 H145" stroke-width="3" /><path d="M270,298 H305" stroke-width="2" stroke-dasharray="9 5" /><path d="M450,298 H485" stroke-width="3" stroke-dasharray="2 5" /></g><g font-family="sans-serif" font-size="12" fill="currentColor"><text x="152" y="302">all diagnoses</text><text x="312" y="302">advanced cases</text><text x="492" y="302">deaths</text></g></svg>

**The rule:** be suspicious of overdiagnosis when, after screening starts,

1. diagnoses **jump and stay high**, while
2. advanced cases **barely move**, and
3. deaths from the disease **barely move**, even after enough time has passed.

**More diagnoses without fewer deaths** is the headline clue. Advanced cases help confirm it.

### First-Principles Mechanism & Misconceptions

#### Why it happens

A screening process can show that something is *there*. It often cannot show what that thing *will do*. A finding may never hurt because it:

- grows too slowly to matter,
- stops growing or even shrinks, or
- belongs to someone who will die of something else first.

This is the far end of **length-time bias**. Screening favors disease that stays silent for a long time, and here the silence lasts the rest of the person's life.

```mermaid
flowchart TD
    A["Screening finds a real abnormality"] --> B{"If left alone, would it ever cause harm?"}
    B -->|"Yes"| C["Early finding may or may not help"]
    B -->|"No"| D["Overdiagnosis"]
    C --> E["At diagnosis, the two often look alike"]
    D --> E
    E --> F["Treatment offered to both"]
    F --> G["Overdiagnosed person: possible harm, no possible benefit"]
```

#### A real case: thyroid scanning in South Korea

In South Korea, the thyroid cancer diagnosis rate in 2011 was 15 times the 1993 rate, while deaths from it held stable. Researchers linked this to widespread screening. [synapsesocial](https://synapsesocial.com/papers/W2312782750)

The treatment was not trivial. About two-thirds of patients had their whole thyroid or most of it removed and needed lifelong replacement hormone. In insurance records of operated patients, 11% had damage to the glands that control blood calcium, and 2% had a paralyzed vocal cord. [ascopost](https://ascopost.com/issues/december-1-2014/south-korean-study-sparks-warnings-about-the-hazards-of-overscreening)

As natural frequencies, that is about 110 and 20 out of every 1,000 people operated on. These rates cover everyone in those records, not only the overdiagnosed. For an overdiagnosed person, though, there was no health gain to set against the risk.

#### Misconception 1: "Every abnormality would eventually cause harm"

> [!question] Predict  
> If this belief were true, what would happen to the 100 versus 150 diagnosis gap in the worked example, long after screening stopped?

> [!check]- Answer & Why  
> **Predict:** the gap should close, because all 50 extra abnormalities would eventually cause symptoms and be diagnosed in the unscreened group too.
>
> **Refute:** in a lasting-excess pattern, it does not close. There is also direct evidence that hidden disease can stay hidden: autopsy studies support the idea that thyroid cancers are overdiagnosed, since examinations after death turn up cancers that were not known in life.  
> [cigna](https://cigna.com/knowledge-center/hw/medical-topics/thyroid-cancer-screening-ncicdr0000790145)  
> **Repair:** "This is abnormal" and "this will hurt you" are different claims.

#### Misconception 2: "Treated and alive means screening saved you"

> [!question] Predict  
> In the worked example, 150 screened-group people were diagnosed and 20 died of the cancer, so 130 did not. How many did screening save?

> [!check]- Answer & Why  
> **The tempting answer:** 130.
>
> **Refute:** without screening, 100 were diagnosed and 20 died, so 80 did not. Screening added 50 "survivors" and prevented no deaths that these counts can show. The share who did not die looks better, $130/150 \approx 87\%$ versus $80/100 = 80\%$, only because 50 people who were never in danger joined the count.
>
> **Repair:** surviving after treatment does not show that treatment, or early finding, was the reason. Compare **deaths** between similar groups.

This also explains why screening can look better than it is. A person who was overdiagnosed and a person who was truly saved tell the same story. More scanning can create more grateful survivors, which creates more demand for scanning: a **reinforcing loop**. Unlike most shoppers, the patient cannot tell afterward whether the purchase helped.

#### Where the rule stops

- **It is a warning, not automatic proof.** Ask whether the disease itself became more common. Better treatment could also hide a true rise by holding deaths down.
- **Time matters.** A temporary bump is expected from lead time alone. A fall in deaths may take years to appear.
- **Groups, not individuals.** We can estimate *how many* were overdiagnosed, but usually cannot say *which* people.
- **Both can be true.** One screening program can save some people and overdiagnose others.
- **Not all small findings are harmless.** The claim is that *some* would never hurt.

### Contrasting Cases

The first row is the South Korean case. The others are simplified patterns.

| Case | Diagnoses | Advanced cases or deaths | Reading |
| --- | --- | --- | --- |
| Thyroid scanning, South Korea | Jumped 15-fold | Deaths stable | Strong overdiagnosis warning |
| Screening that helps | Rise, then settle | Both fall later | Consistent with real benefit |
| Earlier finding only | Temporary rise, later paid back | Unchanged | Lead time without lasting excess |
| Disease truly spreading (**non-example**) | Rise and stay high | Both rise too | More real illness is a likely explanation |
| Finding and removing changes *before* they become cancer | Cancer diagnoses fall | Deaths fall | Prevention, the opposite pattern |

**Do not confuse these three**

| Term | Is the finding correct? | What goes wrong |
| --- | --- | --- |
| False positive | No | Test says disease, but there is none |
| Overdiagnosis | Yes | Disease is there, but would never have hurt |
| Overtreatment harm | Either way | Treatment causes damage without possible benefit |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> From memory, explain how a correct diagnosis can fail to help a person at all. Give two routes.

> [!check]- Answer & Why  
> The condition might never cause harm because it grows too slowly, stops or shrinks. Or the person might die of something else before it causes trouble. The diagnosis is accurate, but there was no future harm to prevent.

> [!question] 2. Discrimination  
> Label each person.
>
> - **A:** A scan suggests cancer, but a lab test shows healthy tissue.
> - **B:** A real, tiny cancer is found. It would never have caused trouble. The person chooses to watch it and has no treatment.
> - **C:** That same kind of cancer is removed, and the operation damages a vocal cord.

> [!check]- Answer & Why
>
> - **A is a false positive:** the disease was not there.
> - **B is overdiagnosis:** the disease was there but would not have hurt. Watching avoids treatment harm, though the label may still cause worry.
> - **C is overdiagnosis plus overtreatment harm:** the person could not benefit and was injured.
>
> In real life, doctors usually cannot know for certain that a particular cancer is the harmless kind.

> [!question] 3. Novel transfer  
> An invented headline says: "Kidney screening is a triumph. Five-year survival rose from 70% to 90%."
>
| Per 100,000 per year | Before | Eight years after |
| --- | --- | --- |
| Diagnoses | 10 | 30 |
| Advanced cases | 4 | 4 |
| Deaths | 3 | 3 |
>
> Judge the claim.

> [!check]- Answer & Why  
> The numbers do not show a triumph. Diagnoses tripled and stayed high, while advanced cases and deaths did not move. That is the overdiagnosis warning.
>
> Survival can rise with the same number of deaths: 3 deaths among 10 people diagnosed leaves 70% alive, while 3 among 30 leaves 90%. Adding people who were never in danger raises the percentage.
>
> Before a final verdict, check for longer follow-up, a true change in how common the disease is, and changes in treatment.

> [!question] 4. Spiral link  
> How does overdiagnosis differ from lead time? How is it connected to length-time bias?

> [!check]- Answer & Why  
> **Lead time** finds a case earlier that would have surfaced anyway. **Overdiagnosis** adds a case that would never have surfaced as harm.
>
> **Length-time bias** means screening preferentially catches slow disease. Overdiagnosis is its extreme end: disease so slow or stalled that it never matters in that lifetime.

### Retention Anchors

**Primitives**

- **Overdiagnosis:** correct finding, never would have hurt.
- **Overtreatment harm:** real damage, no possible benefit.
- **Warning signature:** diagnoses up and staying up, with advanced cases and deaths barely moving.

**Causal edges**

- More looking → more hidden abnormalities found.
- Harmless and dangerous findings look alike → both may be treated.
- Harmless cases added → survival percentage rises even if deaths do not fall.
- More apparent survivors → more enthusiasm for looking.

**Refuted**

- "Every abnormality would eventually cause harm." Some never would.
- "Treated and alive means saved." Compare deaths between similar groups.
- "Screening always saves lives." It has to be shown for each disease and method.

**Next Steps:** ch03.it04, *Count Deaths, Not Survival*.
