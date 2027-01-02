## Fair Tests: What Actually Caused the Difference?

### Advance Organizer

**Where you are:** This is Unit 5 of the Starter Kit. So far you have seen that behaviour emerges from interacting parts, and that neurons signal through synapses whose strength can change.

**The problem:** Headlines say things like "Sleep boosts memory" or "This app sharpens focus." Knowing that synapses *can* change does not tell you that *this* activity changed anything.

**What you will be able to do:** When you read "X improves Y," you will offer another explanation for the result, then design a comparison that could rule it out.

Two plain words to start:

- The **outcome** is what gets measured, such as words remembered.
- An **intervention** is something done on purpose to change an outcome, such as a nap or an app.

> [!question] Entry Prediction  
> A survey finds that students who sleep longer remember more words on a quiz. Does this show that sleeping longer *caused* the better memory?
>
> Choose **yes**, **no**, or **can't tell**, and say why before opening the answer.

> [!check]- Answer & Why  
> **Can't tell.** Sleep might help memory, but the survey only shows that the two go together. Other arrangements of causes could produce the same result. If you answered "yes" because sleep seems helpful, notice that the belief came from somewhere other than this survey.

### Concrete-to-Abstract Model

#### The case: one result, three stories

Imagine a survey of 200 students (the numbers are invented for teaching). Everyone learns 20 words and is tested the next day.

| Group | Students | Average words recalled | Percentage |
| --- | --- | --- | --- |
| Slept 8 hours or more | 100 | 16 of 20 | 80% |
| Slept less than 8 hours | 100 | 12 of 20 | 60% |

The gap is 4 words. At least three stories could produce it:

```mermaid
flowchart TB
  subgraph A["Story 1: sleep helps recall"]
    direction LR
    S1["Longer sleep"] --> R1["Better recall"]
  end
  subgraph B["Story 2: the arrow points the other way"]
    direction LR
    R2["Words stick easily"] --> D2["Studying ends early"] --> S2["Longer sleep"]
  end
  subgraph C["Story 3: something else drives both"]
    direction LR
    Z["Low stress"] --> S3["Longer sleep"]
    Z --> R3["Better recall"]
  end
```

The survey numbers cannot tell these stories apart. More than one story can also be true at once.

#### Naming what you saw

- **Correlation versus causation.** A *correlation* means two things go together: knowing one helps you guess the other. *Causation* means that changing one, with everything else left alike, changes the other.
- **Confound.** A *confound* is some other factor that differs between the groups and could affect the outcome. Stress in Story 3 is a possible confound.

Story 2 is also a rival explanation, but it is not a confound. It is the cause running backwards.

#### Building a fair test

To find out what sleep does, you have to *change* sleep yourself and see what follows. Two tools make the comparison fair.

- **Control condition:** the comparison version of the experience, matching the intervention as closely as possible except for the ingredient being tested.
- **Random assignment:** chance, such as a shuffle or coin flip, decides which condition each person gets. Neither the volunteers nor the researcher picks.

Chance pays no attention to stress, study habits or memory skill. These therefore tend to spread across both groups, especially when the groups are large. The balance is not guaranteed to be perfect.

```mermaid
flowchart TD
  V["60 volunteers learn the same 20 words"] --> F{"Chance decides"}
  F -->|"30 people"| A["Night 1: sleep"]
  F -->|"30 people"| B["Night 1: stay awake"]
  A --> A2["Night 2: sleep"]
  B --> B2["Night 2: sleep"]
  A2 --> T["Same test at the same time"]
  B2 --> T
  T --> C["Compare the two groups"]
```

Why include a second night? If you tested the next morning, the awake group would be exhausted *during the test*. Their low score might come from tiredness at that moment, not from what happened to the memory overnight. The second night lets both groups rest first.

Suppose the sleep group recalls 15 words on average and the awake group 12. The 3-word gap is now much better evidence that sleep on the first night mattered. One rival remains: staying up may have been stressful, and stress may have had its own effect. A further study could check that.

> **The invariant:** A difference in outcomes points to X only as far as X is the only thing that consistently differs between the groups.

Random assignment deals with **who** is in each group. The control condition deals with **what happens** to each group. A strong test needs both.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the focus app

> "Focus app works! Users scored 25% higher on an attention test after 4 weeks."

Fifty users averaged 40 points before and 50 points after.

| Step | What to do | Why |
| --- | --- | --- |
| 1. Name X and Y | X is using the app. Y is the attention test score. | You need to know which cause is being claimed. |
| 2. Check the arithmetic | The gain is 10 points, and 10 ÷ 40 = 25%. | The number can be correct while the explanation is wrong. |
| 3. Find rivals | People got better at the test by taking it twice. They expected to improve and tried harder. Their lives became calmer during those weeks. | Each could raise scores without the app training focus. |
| 4. Design the control | Another group plays an ordinary phone game for the same time, is told it may help focus, and takes both tests on the same days. | Test practice, expectations and passing time now apply to both groups. |
| 5. Assign by chance | Shuffle the volunteers into the two groups. | Keen or naturally focused people cannot gather in the app group by choice. |

Now suppose the results look like this:

| Group | Before | After | Gain |
| --- | --- | --- | --- |
| Focus app | 40 | 50 | 10 points |
| Ordinary game | 40 | 48 | 8 points |

The app's **extra** gain is 10 − 8 = **2 points**, which is 5% of the starting score, not 25%. Most of the improvement also happened without the app. A gap this small would need more evidence before you trusted it.

#### Faded practice: your turn

> "Morning exercise sharpens attention! Members of a school's optional exercise club get distracted less in class."

Already done for you:

- **X:** morning exercise. **Y:** how often a student gets distracted in class.
- **One rival:** students who sleep well find it easier to get up for the club *and* get distracted less.

> [!question] Complete the test
>
> 1. What should the control group do?
> 2. How should students be put into groups?
> 3. What result would support the headline?

> [!check]- Answer & Why
>
> 1. **Control:** attend a club at the same hour, with similar adult attention and company, but without exercise (for example, board games). This keeps early rising and belonging to a club alike in both groups.
> 2. **Assignment:** take students willing to join either club and let chance choose. Good sleepers then tend to be spread across both groups.
> 3. **Support:** the exercise group gets distracted noticeably less than the board-game group, counted the same way for both.
>
> A control where students simply sleep in would change several things at once: exercise, wake-up time and social contact. You would not know which one mattered.

#### Misconception repair

**"If two things go together, one must cause the other."**  
Ice cream sales and sunburns can rise together. Banning ice cream would not protect your skin, because sunny weather can drive both. A correlation is a reason to investigate. It does not rule causation out, and it does not settle it.

**"It improved from before to after, so the intervention worked."**  
"Before and after" tells you that something changed, not why. Ask what would have happened over the same period *without* the intervention. The control group is your estimate of that.

#### A brain picture does not change the rule

Suppose a headline says: "Scans prove meditation builds focus: meditators show more activity in attention-related areas."

An *fMRI* scan tracks blood-oxygen changes linked to nerve-cell activity. It does **not** record spikes directly, and its coloured patches are calculated from those blood signals.

If the study only compared people who already meditate with people who do not, it is still a correlation. People who found it easier to focus may have been more likely to keep meditating. Also, a highlighted area is not a self-contained "focus box," since functions emerge from many connected parts working together.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why does random assignment help show that an intervention caused a difference? Name one problem it does **not** fix.

> [!check]- Answer & Why  
> Chance decides the groups, so people's existing traits cannot steer them into one condition. Those traits tend to balance out, which makes them a less likely explanation for the difference.
>
> It does not fix differences that arise from how the groups are **treated afterwards**. If only one group gets extra attention, expects to improve or is tested while tired, that can still explain the result. Matching conditions handles these.

> [!question] 2. New claim  
> "Rain sounds improve memory! Students who chose to study with rain sounds recalled 18 of 20 words. Students who chose silence recalled 15."
>
> Give one rival explanation, then design a test that addresses it.

> [!check]- Answer & Why  
> **Possible rivals:** students who chose rain sounds may have had quieter rooms to start with, liked studying more or spent longer on the words. The students picked their own groups, so such differences could produce the 3-word gap.
>
> **A fair test:** shuffle volunteers into rain-sound and silence groups. Give both the same words, room, headphones, study time and test. Tell both groups their setting might help, or tell neither. A higher average in the rain group would then be better evidence for the sound itself.
>
> **Limit:** silence tests whether rain beats no sound. To ask whether *rain in particular* matters, compare it with another steady sound at the same volume.

### Retention Anchors

| Core idea | Question to ask |
| --- | --- |
| Correlation versus causation | Did they only observe, or did they change X? |
| Confound | What else differs between the groups and could affect Y? |
| Control condition | Compared with what? |
| Random assignment | Who decided which group each person joined? |

**Causal chain to remember:** chance assignment + matched conditions → fewer rival explanations → stronger case that X changed Y.

**Boundaries:**

- Some things cannot ethically be assigned, such as years of poor sleep. Observational evidence still counts, but rivals need more careful checking.
- A fair test can show **whether** something changed an outcome. It does not by itself show **how** neurons or synapses produced the change.
- One study applies most directly to the kind of people, intervention and outcome it tested.

**Your one-line habit:** *"What else could explain this, and what comparison would tell the difference?"*
