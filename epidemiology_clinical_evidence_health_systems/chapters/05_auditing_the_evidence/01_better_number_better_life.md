## Better Number, Better Life?

### Advance Organizer

In Chapter 4 you learned to build a fair comparison: **random allocation** lets chance pick who gets the treatment, so the groups start out alike apart from luck. In Chapter 2 you turned a fair difference into a **number needed to treat**: how many people must be treated for one of them to benefit.

This chapter audits the evidence, starting with a problem that a fair comparison cannot fix by itself. **A trial can be perfectly randomized and still count the wrong thing.**

| Question | The tool you have or need |
| --- | --- |
| Are the groups comparable? | Randomization (Chapter 4) |
| How big is the difference? | Absolute difference, number needed to treat (Chapter 2) |
| **A difference in *what*?** | **This unit** |

The thing a study counts to decide whether a treatment worked is called its **endpoint**. It might be a blood test, a scan, a heart tracing, a stroke or a death. These are not equally useful to a patient.

> [!question] Entry Prediction  
> After a heart attack, some people have many **extra, early heartbeats**. People with more of them are more likely to die suddenly. A drug gets rid of most of these beats.
>
> In a randomized comparison of about 1,500 such people, will deaths on the drug be **(A)** fewer, **(B)** about the same, or **(C)** more than on a dummy pill (placebo)? Pick one and say how sure you are, from 0 to 100%.

> [!check]- Answer & Why  
> **(C), more.** The drug fixed the heart tracing and more people died. A is tempting because it chains two ideas: "these beats go with death" and "the drug removes the beats." Neither one shows that removing the beats *with this drug* prevents death.

---

### Intuition to Formalism

#### Concrete: the heartbeat drug

This was the Cardiac Arrhythmia Suppression Trial (CAST), which tested the drugs encainide and flecainide. The design is striking: only patients whose extra beats could be suppressed by the drugs were randomly assigned to drug or placebo. Everyone in the comparison had already shown the "good number." [sigmaaldrich](https://www.sigmaaldrich.com/CH/it/tech-docs/paper/377183)

After an average of 10 months, 63 of 755 patients on the drugs had died, against 26 of 743 on placebo. [clinician.nejm.org](https://clinician.nejm.org/final-report-cast-study-JW199103220000001)

**Worked Example 1: turn the counts into an effect**

| Step | Arithmetic | Why this step |
| --- | --- | --- |
| Risk on drug | $63/755 \approx 83$ per 1,000 | Puts both groups on the same base |
| Risk on placebo | $26/743 \approx 35$ per 1,000 | Shows what happens without the drug |
| Absolute difference | $83 - 35 = 48$ extra deaths per 1,000 | The harm people actually experience |
| Risk ratio | $83/35 \approx 2.4$ | How many times as likely death was |
| Number needed to harm | $1000/48 \approx 21$ | One extra death for about every 21 treated |

Because allocation was random, the extra deaths can't be explained by sicker people choosing the drug. Chance is the other rival explanation, and a gap this large is very surprising in a no-effect world.

#### Representational: two roads from drug to patient

```mermaid
flowchart LR
    D["Drug"] -->|"seen: works"| M["Extra heartbeats fall<br/>SURROGATE"]
    M -.->|"assumed: fewer deaths"| O["Death<br/>PATIENT-IMPORTANT OUTCOME"]
    D -->|"other effects on the heart: more deaths"| O
```

The dotted arrow was the hope. The bottom arrow is why you must count the outcome itself: it captures **every road** from the drug to the patient, including roads nobody has thought of.

#### Abstract: name the parts

| Term | Plain meaning | Examples |
| --- | --- | --- |
| **Patient-important outcome** | Something a person would care about even if no one measured it | Death, stroke, broken hip, pain, being able to walk, needing dialysis |
| **Surrogate endpoint** | A measurement that *stands in* for such an outcome | Cholesterol level, blood pressure reading, bone scan score, tumour size |

A body measurement used this way is often called a **biomarker**.

**The invariant rule:** "Treatment changes the marker" and "treatment changes the patient's life" are two separate claims. Evidence for the first is not automatically evidence for the second.

---

#### Concrete again: the bundled headline

A leaflet says: **"New heart pill cuts major cardiac events by 25%!"** In this invented trial, a "major cardiac event" means death, heart attack, **or** hospital admission for chest pain. Counting several outcomes as one is called a **composite endpoint**.

**Worked Example 2: unpack the bundle** (per 1,000 people over 3 years; each person has at most one event)

| Component | Placebo | Pill | Events prevented |
| --- | --- | --- | --- |
| Death | 30 | 30 | **0** |
| Heart attack, survived | 40 | 39 | **1** |
| Admitted for chest pain | 90 | 51 | **39** |
| **Any of the three** | **160** | **120** | **40** |

1. **Relative reduction:** $40/160 = 25\%$. The headline's arithmetic is correct.
2. **Absolute reduction:** 40 per 1,000, so the number needed to treat is $1000/40 = 25$. This is for *any* of the three.
3. **Unpack it:** 39 of the 40 prevented events are chest pain admissions.
4. **Restate it honestly:** "For every 1,000 people treated for 3 years, about 39 avoid a chest pain admission. No difference in deaths was seen, and there was 1 fewer heart attack."

Why unpack? A bundle's total is driven by its **most frequent, most changeable** part, which may be the part the patient cares least about. Avoiding an admission is worth something, but it is not a 25% lower chance of dying. A relative figure for a bundle is not your personal benefit.

---

### First-Principles Mechanism & Misconceptions

#### Why a surrogate can mislead

| Failure route | What happens | Link to what you know |
| --- | --- | --- |
| **Sign, not cause** | The marker signals a damaged body but does not itself do the damage. Polishing the sign leaves the damage. | Association versus causation, confounder |
| **Side roads** | The treatment also affects the body in ways the marker never shows. | Benefit-harm ledger |
| **Too little change on the real path** | The marker moves, but not enough, or not for long enough, to change the outcome. | Time horizon |

#### Why researchers use these shortcuts anyway

Deaths and strokes may be uncommon and take years. Markers change in weeks and can be measured in everyone, so studies can be smaller, faster and cheaper. Composites help in a similar way: more events give a more precise estimate from the same sample.

These are real advantages. **A surrogate is not worthless.** It earns trust when randomized trials counting patient-important outcomes have repeatedly shown that moving that marker, *with that kind of treatment*, helps. Blood pressure lowering with established medicines and fewer strokes is a well-supported case.

#### Misconception: "A better biomarker guarantees better health"

> [!question] Predict  
> HDL is often called "good cholesterol" and LDL "bad cholesterol." A new drug, torcetrapib, **raised HDL and lowered LDL**. It was added to a standard cholesterol medicine and compared with that medicine alone. What would you expect for deaths?

> [!check]- Answer & Why  
> Both numbers moved the "right" way, so expecting fewer deaths feels natural. In fact deaths rose. The cholesterol results described only the road researchers were watching.

**Refute.** In a randomized trial of 15,067 high-risk patients, HDL rose by 72.1% and LDL fell by 24.9% at 12 months. Yet the trial was stopped early for harm. There were 93 deaths with torcetrapib against 59 without it. The drug also raised blood pressure, but the investigators could not settle what caused the harm. [pubmed.ncbi.nlm.nih.gov +2](https://pubmed.ncbi.nlm.nih.gov/17984165/)

**Repair.** Replace "the number improved, so the patient improved" with this chain of questions:

1. Which patient-important outcome is this number standing in for?
2. Did a randomized comparison count that outcome?
3. If not, has *this kind of treatment* been shown to help through this marker?
4. If neither, say: **"The marker changed. The benefit to patients is not yet shown."**

#### A boundary on the market idea

A shopper can often try a product and walk away if it fails. A patient can judge some things this way, such as whether a headache stopped. No one can feel whether a pill changed their chance of dying years from now. An improved lab result can look like proof that the purchase worked, even when it isn't.

---

### Contrasting Cases

| Case | What was counted | Type | Verdict |
| --- | --- | --- | --- |
| Heartbeat drug | Extra beats on a tracing | Surrogate | Marker improved, deaths rose |
| Established blood pressure medicine | Blood pressure reading | Surrogate with outcome trials behind it | Reasonable stand-in for stroke prevention |
| Trial counting deaths from any cause | Deaths | **Non-example:** not a surrogate | Answers the survival question directly, though not pain or daily function |

Composites differ too. Compare these two invented bundles, per 1,000 people:

| Component (placebo → drug) | Bundle X | Bundle Y |
| --- | --- | --- |
| Death | 40 → 30 | 40 → 44 |
| Heart attack | 40 → 31 | 40 → 40 |
| Stroke or admission (X: stroke; Y: admission) | 40 → 29 | 80 → 46 |
| **Total** | **120 → 90** | **160 → 130** |

**X is coherent:** the parts matter greatly to patients, occur at similar rates and move the same way. **Y is lopsided:** the milder part supplies the gain while deaths move the wrong way. Ask three things of any bundle: **Do the parts matter equally? Which part supplies most of the events? Do they all move in the same direction?**

#### Faded Example: your turn

The ACCORD trial randomized people with type 2 diabetes at high risk of heart disease. It compared an aggressive blood sugar target with a standard one. The marker was **HbA1c**, a blood test reflecting average sugar over the past few months. Higher HbA1c had been associated with more heart and blood vessel disease. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC4551392)

The aggressive group reached a lower typical HbA1c (6.4% against 7.5%). The counts were: [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC4551392)

| Outcome | Aggressive (5,128) | Standard (5,123) |
| --- | --- | --- |
| Composite: heart attack, stroke, or heart and vessel death | 352 | 371 |
| Heart attack, survived | 186 | 235 |
| Stroke, survived | 67 | 61 |
| Heart and vessel death | 135 | 94 |
| Death from any cause | 257 | 203 |

> [!question] Fill the gaps
>
> 1. The composite changed by ____ events.
> 2. Inside it, heart attacks went ____ while heart and vessel deaths went ____.
> 3. The number needed to harm for death from any cause is about ____.
> 4. One honest sentence about the trial is ____.

> [!check]- Answer & Why
>
> 1. **19 fewer.** The groups are almost the same size, so counts can be compared directly. The trial's confidence interval for this comparison was compatible with no effect.
> 2. **Down** by 49, while deaths went **up** by 41. The bundle mixes opposite movements and nearly hides both. (The parts don't add to the total because the composite counts only each person's first event.)
> 3. $257 - 203 = 54$ extra deaths, and $5128/54 \approx$ **95**. The trial reported one extra death per 95 patients over 3.5 years.
> 4. "The aggressive strategy lowered HbA1c and nonfatal heart attacks, but increased deaths."  
>    [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC4551392)  
>    **Limit:** this concerns one aggressive strategy in high-risk patients. It does not show that treating high blood sugar is bad, and it is no reason for anyone to stop their medicine. The cause of the extra deaths was not clearly identified.

---

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> How can a drug improve a marker and still harm patients? Give two routes.

> [!check]- Answer & Why  
> Any two: the marker is only a **sign** of damage, not its cause; the drug has **side roads** to the outcome that bypass the marker; or the change on the true path is **too small or short** to help. Each breaks the link between "number moved" and "life improved."

> [!question] 2. Discrimination  
> Label each as surrogate or patient-important: (a) tumour shrinkage on a scan, (b) being able to climb stairs, (c) bone density score, (d) broken hip.

> [!check]- Answer & Why  
> (a) Surrogate. (b) Patient-important. (c) Surrogate. (d) Patient-important. The test is whether the person would care if no one measured it. A shrinking tumour *may* lead to longer or better life, but that has to be shown.

> [!question] 3. New study  
> "Kidney drug cuts kidney events by 30%." Per 1,000 people over 3 years, placebo → drug: blood test worsens past a set line, 140 → 84; starts dialysis, 40 → 36; dies, 20 → 20. Each person has at most one event. What is the real effect?

> [!check]- Answer & Why  
> The total falls from 200 to 140: a 30% relative and 60 per 1,000 absolute reduction. But **56 of the 60** are blood test events. Dialysis falls by only 4 per 1,000 (number needed to treat 250), and deaths are unchanged. The test may be a useful warning sign, but the 30% is not a 30% cut in dialysis or death. Three years may also be too short to see later dialysis.

> [!question] 4. Financing proposal  
> A city health office will pay clinics a bonus for **every diabetic patient whose HbA1c is below 6%**. Judge the incentive.

> [!check]- Answer & Why  
> It pays for a surrogate, not for health. The incentive pushes clinics to drive HbA1c down aggressively, even in high-risk people, where ACCORD found more deaths with that kind of target. It may also reward taking on easier patients and avoiding harder ones. A better design would use targets suited to each patient and track harms such as dangerously low blood sugar, along with outcomes patients care about.

> [!question] 5. Spiral link: Count Deaths, Not Survival  
> A screening programme reports that five-year survival from diagnosis rose from 55% to 80%. Does screening save lives? What does this share with the heartbeat drug?

> [!check]- Answer & Why  
> **Not shown.** Lead time starts the survival clock earlier, length-time bias favours slow disease, and overdiagnosis adds people who were never going to die of it. Like the heartbeat tracing, the figure can look better without fewer deaths. Ask for a randomized comparison of disease-specific and all-cause deaths, plus the harms. Screening does not automatically save lives.

---

### Retention Anchors

**Primitives**

- **Patient-important outcome:** what the person lives through.
- **Surrogate endpoint:** a stand-in measurement.
- **Composite endpoint:** several outcomes counted as one.

**Causal edges**

- Treatment → marker does **not** establish treatment → patient.
- Treatment can reach the patient by roads the marker never shows.
- The commonest component can dominate a composite.
- Paying for a marker rewards moving the marker.

**Refuted**

- ~~A better biomarker guarantees better health.~~ Check what happened to patients.
- ~~A 25% drop in a bundle means a 25% drop in each part.~~ Unpack it.
- ~~A lower relative risk tells me my benefit.~~ Ask for the absolute change, in which outcome, over how long.

**One line to carry:** *Which outcome moved, by how much, and would the patient care?*
