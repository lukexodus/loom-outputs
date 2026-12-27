## Sugar Pills and Hopeful Scorers

### Advance Organizer

**Refresher:** letting a coin choose who gets a treatment cuts every arrow *into* treatment, so hidden traits balance out on average.

That protects the **start** of a study. This unit is about what happens **next**. After the coin lands, people may find out which group they are in. Patients may feel hopeful, staff may act differently, and whoever records the results may lean one way.

**Where this sits:** coin flip (last unit) → **who knows the result of the flip (this unit)** → quitters and rule-breakers (next unit).

**Problem it solves:** deciding whether a randomized study tested *the thing itself*, or the thing plus everyone's feelings about it.

> [!question] Entry Prediction  
> A coin assigns 2,000 people with sore knees to "new pill" or "no pill." Everyone knows their group. After a month, clearly more pill-takers *say* their knees feel better. Luck is a very unlikely explanation.
>
> Which conclusion is justified?
>
> - **A.** The pill's ingredient reduces knee pain.
> - **B.** Being given this pill, and knowing it, raised reports of feeling better.
> - **C.** Nothing, because the groups probably differed at the start.

> [!check]- Answer & Why  
> **B.** The coin makes C unlikely, since the groups should be alike at the start. But two things differ afterward: one group swallows the ingredient, and that same group *knows* it is being treated. The study cannot separate these, so A goes too far.

---

### Intuition to Formalism (Concreteness Fading)

#### Scene 1: Three groups of sore knees

A **placebo** is a fake treatment made to look and feel like the real one, such as a sugar pill shaped like the real pill.

A coin-style random draw splits 1,200 patients into three groups of 400. The numbers are invented to keep the arithmetic clean.

| Group | What patients know | Felt "much better" | Share |
| --- | --- | --- | --- |
| No pill | "I got nothing" | 120 of 400 | 30% |
| Sugar pill | "I might have the real one" | 180 of 400 | 45% |
| Real pill | "I might have the real one" | 240 of 400 | 60% |

**Worked example, step by step**

1. **No pill: 30%.** These people improved with no pill at all. Knees can heal, and people often join a study on a bad week, so regression to the mean pulls them back.
2. **Sugar pill minus no pill: 45 − 30 = 15 points.** The sugar has no active ingredient, so the extra comes from believing you may be treated. This is the **placebo effect**.
3. **Real pill minus sugar pill: 60 − 45 = 15 points.** Both groups had the same belief, so it cancels. What is left is the ingredient.
4. **The trap:** real pill versus no pill gives 30 points, **twice** the ingredient's share.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 260" role="img" aria-label="Stacked bars splitting improvement into three parts (svg_diagram)" style="max-width:420px;width:100%">  
<title>Where the improvement comes from (svg_diagram)</title>  
<line x1="30" y1="220" x2="400" y2="220" stroke="currentColor" stroke-width="1.5" />  
<rect x="55" y="130" width="90" height="90" fill="`#4b5563`" />  
<rect x="170" y="130" width="90" height="90" fill="`#4b5563`" />  
<rect x="170" y="85" width="90" height="45" fill="`#b45309`" />  
<rect x="285" y="130" width="90" height="90" fill="`#4b5563`" />  
<rect x="285" y="85" width="90" height="45" fill="`#b45309`" />  
<rect x="285" y="40" width="90" height="45" fill="`#1d4ed8`" />  
<g font-family="sans-serif" font-size="13" text-anchor="middle" fill="`#ffffff`">  
<text x="100" y="180">anyway 30</text>  
<text x="215" y="180">anyway 30</text>  
<text x="215" y="112">placebo 15</text>  
<text x="330" y="180">anyway 30</text>  
<text x="330" y="112">placebo 15</text>  
<text x="330" y="67">ingredient 15</text>  
</g>  
<g font-family="sans-serif" font-size="13" text-anchor="middle" fill="currentColor">  
<text x="100" y="122">30%</text>  
<text x="215" y="77">45%</text>  
<text x="330" y="32">60%</text>  
<text x="100" y="240">No pill</text>  
<text x="215" y="240">Sugar pill</text>  
<text x="330" y="240">Real pill</text>  
</g>  
</svg>

Note that the sugar-pill group's full 45% is **not** the placebo effect. Most of it would have happened anyway. (The neat stacking assumes the parts simply add, which real bodies need not do.)

#### Scene 2: The hopeful scorer

A coin splits 200 students into essay coaching or no coaching, 100 each. The teacher who *designed* the coaching grades every essay as pass or fail, with names and groups visible.

Then other graders, who cannot see the groups, grade the **same essays** again.

| Grader | Coached pass | Uncoached pass | Gap |
| --- | --- | --- | --- |
| Designer, sees groups | 70 of 100 | 50 of 100 | 20 points |
| Others, groups hidden | 58 of 100 | 52 of 100 | 6 points |

**Worked example, step by step**

1. **The essays did not change** between gradings, so a shift in the gap comes from the graders.
2. **The gap shrank by 20 − 6 = 14 points.** A likely reason: on borderline essays, the designer gave coached students the benefit of the doubt. She need not be cheating, since hope can steer judgment without anyone noticing.
3. **Check the luck margin.** With 100 per group, it is about $1/\sqrt{100}$, or 10 points. The remaining 6-point gap is too small to tell apart from noise.

This is **biased outcome measurement**: the recorded result drifts from the true result, and drifts *differently* in the two groups.

Keeping people from knowing who is in which group is called **blinding**. The second grading was blinded.

#### Your turn (faded example)

> [!question] Fill in the missing steps  
> A random draw splits 1,200 poor sleepers into three groups of 400. "Slept better" is reported by 120 with no gummy, 200 with a look-alike fake gummy, and 232 with the real gummy.
>
> 1. The three shares are ___, ___, ___.
> 2. The placebo effect is ___ points.
> 3. The ingredient's effect is ___ points.
> 4. An advert compares real gummy with no gummy. It overstates the ingredient by ___ points.

> [!check]- Answer & Why
>
> 1. **30%, 50%, 58%.**
> 2. **50 − 30 = 20 points.** Fake versus nothing isolates the effect of believing you are treated.
> 3. **58 − 50 = 8 points.** Real versus fake holds belief equal.
> 4. **28 − 8 = 20 points.** The advert's gap (58 − 30) bundles the placebo effect with the ingredient.

#### The picture: two leaks after the coin

```mermaid
flowchart LR
    Coin[Coin flip] --> Group[Assigned group]
    Group --> Ing[Active ingredient]
    Ing --> True[How the patient really is]
    True --> Rec[What gets written down]
    Group -.->|blinding blocks| PK[Patient knows group]
    Group -.->|blinding blocks| SK[Scorer knows group]
    PK --> Feel[Hope and behavior]
    Feel --> True
    SK --> Judge[Lenient or harsh judgment]
    Judge --> Rec
```

The two leaks differ:

- **Patient leak:** how people really feel or act can change. The effect may be genuine, but it does not come from the ingredient.
- **Scorer leak:** only the *record* changes. The spreadsheet moves while the patient does not.

When patients score themselves ("rate your pain"), both leaks run through the same person.

#### The invariant rule

> A coin flip makes groups alike **before** treatment. To credit the ingredient, they must also be handled and scored alike **after** it, apart from the ingredient.

As rough bookkeeping:

$$
\text{observed gap} = \text{ingredient} + \text{knowing} + \text{scoring} + \text{luck}
$$

Each part can be positive or negative. A scorer who *doubts* a new treatment can grade it harshly and hide a real effect.

---

### First-Principles Mechanism & Misconceptions

#### Why the coin cannot help here

A coin can only balance what exists **when it is flipped**. Knowledge of the result appears **afterward**, and it is caused by the flip. It sits on a chain: group → knowing → outcome.

Could you fix it later by comparing within slices? No. If everyone who got the pill knows it, and everyone without it knows that too, there is no slice holding "what you know" fixed while the pill varies. The fix has to be **built into the design**.

Blinding with a placebo does not *remove* the placebo effect. It gives it to **both** groups equally, so it cancels when you subtract.

#### Misconception: "It was randomized, so it is free of bias"

> [!question] Predict  
> Rerun the essay study with 1,000,000 students per group. The designer still grades with groups visible and has the same lean. What happens to the 14 extra points?

> [!check]- Answer & Why  
> **Refute:** they stay at about 14 points. More students shrink random wobble, but every coached essay still meets the same hopeful grader. You get a very *precise* wrong answer, as in "Tight but Wrong."
>
> **Repair:** randomizing deals with differences at the start. Large samples deal with noise. Unequal scoring needs a third tool: blinding, or a measure that leaves no room for judgment.

#### Three shortcuts to reject

| Tempting claim | Why it fails |
| --- | --- |
| "The two move together, so the ingredient caused it." | Without a coin, confounders may explain the link. With a coin but no blinding, the cause may be *knowing*. |
| "p < 0.05, so the claim is true." | A small p-value says shuffle luck rarely makes such a gap. It cannot say **what** made the gap. |
| "The study is huge, so bias washes out." | Size shrinks noise. A lean that differs by group remains. |

#### Boundary conditions

- **Judgment matters.** Pain ratings and essay grades leave room to lean. Death or a machine-logged purchase leaves far less. Hope could still change behavior, but it has less room to distort the record.
- **Participants cannot always be blinded.** Nobody can hide from you that you are doing daily exercise. You can often still hide groups from the **scorer**.
- **Blinding can fail.** A side effect, such as a dry mouth, may tell patients they got the real drug.
- **Sometimes knowing is the point.** If a shop is testing a visible new checkout button, seeing it *is* the treatment.
- **Placebo effects have limits.** Reviews by Hróbjartsson and Gøtzsche comparing placebo with no treatment found little effect on objective outcomes. The clearer effects were modest and mostly on self-reported ones such as pain, where biased reporting is hard to rule out.

---

### Contrasting Cases

| Case | Who could lean? | Verdict |
| --- | --- | --- |
| **Pretend knee surgery** (Moseley and colleagues, 2002): 180 patients randomly given real keyhole surgery or only skin cuts; patients and assessors not told which | Both leaks largely blocked | Real surgery did no better on pain or function |
| **Exercise class versus waiting list**, self-rated energy | Patients, who are also the scorers | Gap may be partly or wholly from knowing |
| **Blood pressure pill**, nurse knows groups and may re-take high readings only for pill-takers | Scorer, even though the number comes from a device | Biased measurement is possible |
| **Non-example:** new checkout button, purchases logged by the server | Visible button is what is tested; no human scorer | No placebo needed to judge the button |
| **Non-example:** vitamin users report better health in a survey, no coin | Healthier people may choose vitamins | The first problem is confounding, which blinding a scorer cannot fix |

The surgery case also shows a limit. It had no untreated group, so it cannot tell how much of the patients' change was placebo effect, natural course, or regression to the mean.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back: why can a perfectly randomized trial still give a biased answer?

> [!check]- Answer & Why  
> Randomizing balances the groups at the start. If people then learn their group, that knowledge can change behavior or how results are scored. These paths begin **after** the coin and differ by group, so the coin cannot balance them.

> [!question] 2. Discrimination  
> Two randomized weight-loss studies each use a faulty scale.
>
> - **Study A:** one scale, reading 2 kg heavy, weighs everyone.
> - **Study B:** that heavy scale weighs only the comparison group. The treated group gets an accurate one.
>
> Which study's *gap between groups* is biased, and in which direction?

> [!check]- Answer & Why  
> **Study B.** The comparison group looks 2 kg heavier than it is, so the treatment looks 2 kg better than it is. In A, the same error hits both groups and cancels when you subtract, although each recorded weight is still wrong.

> [!question] 3. Novel transfer  
> A company randomly gives half its support agents a new AI helper. Agents know which group they are in, and each marks their own tickets "solved" or "not solved." The helper group marks 8 points more as solved, p < 0.01, over 50,000 tickets. Does "the helper solves more problems" hold? What would you change?

> [!check]- Answer & Why  
> **Not established.** Agents are the scorers and know their group. Those with the helper may be quicker to mark "solved." They may also work harder because they were picked, or feel they should show results. The small p-value and many tickets make luck a weak explanation but say nothing about these paths.
>
> **Change:** have reviewers who cannot see the group judge the tickets, after removing signs of the helper. Or record something with less judgment, such as whether the customer reopens the problem within a week. That addresses scoring. Changes in agent effort may remain, so the honest claim is about *giving agents the helper, knowingly*.

> [!question] 4. Spiral link: noise versus bias  
> Blind graders each grade somewhat erratically but favor neither group. A sighted grader is very consistent but favors the coached group. Which problem does a much larger study fix?

> [!check]- Answer & Why  
> **The erratic blind graders.** Their errors are noise, which tends to average out over many essays. The sighted grader's lean is systematic error. More essays only pin down the tilted answer more tightly.

---

### Retention Anchors

**Primitives**

- **Placebo effect:** change caused by believing you are treated. Estimate it as fake treatment minus no treatment.
- **Blinding:** keeping group membership hidden. Always ask *hidden from whom?*
- **Biased outcome measurement:** recorded results lean differently by group.

**Causal edges**

- Coin → group: cuts arrows **into** treatment.
- Group → knowing → behavior → real outcome.
- Group → knowing → scoring → recorded outcome.
- Real versus placebo, scored blind: isolates the ingredient, apart from luck and failures of blinding.

**Refuted**

- "Randomized means unbiased."
- "A huge sample or a tiny p-value rules out a hopeful scorer."

**One question to carry:** *After the coin landed, who knew, and could that change what happened or what got written down?*
