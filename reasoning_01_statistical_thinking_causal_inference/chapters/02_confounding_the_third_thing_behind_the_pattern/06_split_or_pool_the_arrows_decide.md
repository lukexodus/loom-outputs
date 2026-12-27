## Split or Pool? The Arrows Decide

**Two things to bring with you**

- **The Kidney Stone Table That Flips (ch02.it04):** a treatment can win inside every slice yet lose when the slices are pooled (added together), because the two treatments got different mixes of easy and hard cases.
- **Arrow Sketches (ch01.it04):** an arrow from X to Y claims that wiggling X would shift Y.

### Advance Organizer

You have seen splitting rescue a comparison. A tempting habit follows: *"Always split. The more things you hold fixed, the better."* That habit can erase a real effect.

| You can already | This unit adds |
| --- | --- |
| Spot a **confounder** (a shared cause of treatment and outcome) | Spot a third thing that the treatment itself changes |
| Compare within slices | Decide **whether** to slice at all |

Throughout, the **treatment** is the thing whose effect we want to know, and the **outcome** is the result we care about.

> [!question] Entry Prediction  
> *This study is invented.* 700 people with sprained ankles are randomly assigned, 350 to Drug A and 350 to Drug B. After one week, a nurse records whether the swelling has gone. After one month, she records who has recovered.
>
| Recovered at one month | Drug A | Drug B |
| --- | --- | --- |
| Swelling gone at week 1 | 81 of 87 (93%) | 234 of 270 (87%) |
| Still swollen at week 1 | 192 of 263 (73%) | 55 of 80 (69%) |
| **Everyone** | **273 of 350 (78%)** | **289 of 350 (83%)** |
>
> A friend sprains an ankle. Which drug do you pick, and which rows did you use?

> [!check]- Answer & Why  
> **Drug B, using the "Everyone" row.** A wins in both slices, but B gets far more people to "swelling gone": 270 of 350, against 87 of 350. That is a result of taking B. If you compare only people with the same swelling, you throw that benefit away.
>
> If you picked A, you made a sensible move from the kidney stone unit. The next section shows why it fails here.

### Intuition to Formalism

#### Concrete: one table, two studies

Those numbers are the kidney stone numbers with new labels.

| Success or recovery | A | B |
| --- | --- | --- |
| Slice 1: **small stone** / **swelling gone** | 93% | 87% |
| Slice 2: **large stone** / **still swollen** | 73% | 69% |
| Everyone | 78% | 83% |

In the real kidney study (Charig and colleagues, 1986), A was open surgery and B removed stones through a small puncture. Doctors did not flip coins. Stone size helped decide which treatment a patient got.

In the ankle study, a random draw decided the drug. Swelling was measured *afterwards*.

#### Representational: draw the arrows

```mermaid
flowchart TB
    subgraph K["Kidney study: size comes before treatment"]
        S["Stone size"] --> T["Treatment chosen"]
        S --> O["Success"]
        T --> O
    end
    subgraph N["Ankle study: swelling comes after treatment"]
        R["Random draw"] --> D["Drug taken"]
        D --> W["Swelling at week 1"]
        W --> V["Recovery at month 1"]
        D --> V
    end
```

The top picture is the **fork** you know: stone size points into both treatment and success.

The bottom picture contains something new. A **chain** is three things in a row, where the first shifts the second and the second shifts the third: drug → swelling → recovery. The middle link is called a **mediator**. It is one of the routes by which the treatment does its work.

(The extra arrow from drug straight to recovery allows for other routes.)

#### What each analysis does

**Kidney study: split.** A got more of the large, difficult stones. To be fair, give both treatments the same mix. All 700 patients include 357 small stones and 343 large ones.

$$
\text{A: }\frac{357 \times 0.931 + 343 \times 0.730}{700} \approx 0.83 \qquad \text{B: }\frac{357 \times 0.867 + 343 \times 0.688}{700} \approx 0.78
$$

The adjusted rates favour **A by about 5 percentage points**. This assumes stone size is the only shared cause.

**Ankle study: pool.** The random draw already made the two drug groups alike at the start, apart from luck. The pooled rates favour **B by about 5 percentage points**.

Running the same adjustment here would ask, "How would A and B compare if the same share of each group lost their swelling?" But changing that share is much of what B does.

Holding fixed a mediator, and so removing part of the effect you wanted to measure, is called **over-adjustment**.

#### Abstract: the invariant rule

Here X is the treatment, Y is the outcome, and Z is the third thing.

| Shape | Arrows | Z is a | To get the whole effect of X on Y |
| --- | --- | --- | --- |
| Fork | $X \leftarrow Z \rightarrow Y$ | confounder | **Hold Z fixed** |
| Chain | $X \rightarrow Z \rightarrow Y$ | mediator | **Do not hold Z fixed** |

**Choosing what to hold fixed from the diagram** takes four steps:

1. State the question: "If we changed X, how much would Y change, by all routes together?"
2. Draw the arrows using knowledge of how the study happened. Do this before looking for the answer you like.
3. For each third thing, ask: does it help cause the treatment, or does the treatment help cause it?
4. Ask which shared causes were never recorded.

#### Worked example: does tutoring raise maths scores?

A school offers after-school tutoring and records last year's score, homework completed this year, and this year's final score. Teachers mostly send struggling students.

| Step | Decision | Why |
| --- | --- | --- |
| 1. Question | Would tutoring a student change their final score? | This fixes X (tutoring) and Y (final score). |
| 2. Last year's score | Last year's score → tutoring, and → final score. **Hold it fixed.** | It existed before tutoring and helped decide who got it. Otherwise tutored students start behind. |
| 3. Homework this year | Tutoring → homework → final score. **Leave it alone.** | If tutoring gets students doing homework, that gain is part of what tutoring achieved. |
| 4. What is missing? | Support at home was not recorded. | It could affect both joining and scores, so some confounding may be left over. |

**Conclusion:** compare tutored and untutored students who had similar scores last year. Do not also match them on homework. Report the result with the home-support caveat.

#### Your turn: a partly finished example

An exercise class aims to prevent falls in older adults. Doctors mostly refer people who are already frail. The study records frailty before the class, leg strength after three months, and falls over the next year.

- **Question:** would taking the class change a person's chance of falling?
- **Frailty:** frailty → joining the class, and frailty → falls. Hold it fixed.
- **Leg strength:** *yours to do.*

> [!question] Faded Example  
> (a) Draw the arrows for leg strength and decide whether to hold it fixed. (b) Without any split, would the class tend to look better or worse than it is?

> [!check]- Answer & Why  
> (a) Class → leg strength → falls. It is a mediator, so **leave it alone**. Building strength is a likely way the class prevents falls.
>
> (b) **Worse.** The class group starts out frailer, so it would tend to fall more even with no class. This bias could hide a benefit or even make the class look harmful. It is confounding by indication: the people who need help more are the ones who get it.

### First-Principles Mechanism & Misconceptions

#### Why the direction of one arrow matters

Holding Z fixed means comparing only people who are alike on Z.

- In a **fork**, a difference in Z is a head start or handicap that the treatment did not create. Removing it makes the comparison fairer.
- In a **chain**, a difference in Z is something the treatment produced. Removing it removes part of the result.

The table cannot tell you which case you are in. That information comes from outside the numbers: what happened first, how treatment was decided, and what is known about how things work.

#### Misconception 1: "Controlling for more variables always gets closer to the truth"

> [!question] Predict  
> Two drugs are randomly assigned, 400 people each. On either drug, 90% of people whose swelling goes recover, and 70% of those still swollen recover. Swelling goes in 100 people on A and 300 on B. What do the slices say, and what does the pooled comparison say?

> [!check]- Answer & Why  
> **Refute.** The slices show no difference at all: 90% against 90%, and 70% against 70%.
>
> Pooled, A has $90 + 210 = 300$ recoveries out of 400, which is **75%**. B has $270 + 70 = 340$ out of 400, which is **85%**. Splitting hid a 10 percentage-point benefit.
>
> **Repair.** Add a variable to the split only when the diagram gives a reason. "We controlled for 20 things" is a reason to ask *which* 20.

#### Misconception 2: "When results reverse, the split answer is the right one"

A reversal (Simpson's paradox) only tells you that the two analyses disagree. It does not pick a winner. The split answer suits the kidney diagram, and the pooled answer suits the ankle diagram.

Do not read the ankle slices as "A's effect by other routes" either. The random draw made the *whole drug groups* alike. It did not make "swelling gone on A" and "swelling gone on B" alike. The 87 who improved on A might be unusually fast healers.

#### Misconception 3: "A clear pattern from lots of data settles it"

> [!question] Predict  
> The kidney study is repeated with 70,000 patients, chosen for treatment in the same way, with the same percentages. Is the pooled answer now trustworthy?

> [!check]- Answer & Why  
> **No.** More patients reduce the wobble due to luck. They leave the arrow from stone size to treatment exactly where it was. You get the same misleading answer, more steadily.
>
> The same goes for "correlation shows causation": the pooled gap is a real association, and it still points the wrong way as a guide to treatment. You may also see the stamp "p < 0.05" in study summaries. It concerns how surprising a result would be if only luck were at work. It cannot tell you which way the arrows point, and it does not make a causal claim true.

#### Boundary conditions

| Study design or tool | What it can do | Where it stops |
| --- | --- | --- |
| **Randomised controlled trial (RCT):** chance assigns the treatment | Removes the arrows from patients' traits into treatment | Small trials can be unbalanced by luck. Splitting on anything measured *after* assignment can spoil the fair comparison. |
| **Natural experiment:** an outside event decides treatment, such as a pharmacy running out of Drug A for a month | Can act somewhat like a random draw | Fails if the groups differ anyway, or if the event affects recovery by another route |
| **Regression:** a formula often used to hold several variables fixed at once | Handles many variables together | It does not know a confounder from a mediator. The person choosing the variables must. |

Three more limits:

- **Timing:** swelling *before* the drug and swelling *after* it are separate points on a time-unrolled diagram. The earlier one may be a confounder. The later one may be a mediator.
- **Missing causes:** if an unrecorded shared cause remains, both the pooled and split answers can be wrong.
- **Luck:** this unit tells you which comparison to look at, not how sure to be of its size.

### Contrasting Cases

| Case | Third thing | Arrows | What to do |
| --- | --- | --- | --- |
| Daily vitamin users catch fewer colds | Health habits before starting vitamins | Habits → vitamins; habits → colds | **Split.** This is a confounder, here a case of healthy-user bias. |
| Randomised trial of a walking app and blood pressure | Daily steps during the trial | App → steps → pressure | **Do not split.** This is a mediator. |
| Same app trial | Daily steps *before* the trial | Steps before → pressure; no arrow into the random assignment | Not a confounder. Splitting is not needed to remove bias, though it can help when luck left the groups uneven. |
| **Non-example:** randomised ankle trial | Patient's age | Age → recovery only | Neither fork nor chain. Age matters to recovery but did not decide the drug, and the drug cannot change it. |

"It affects the outcome" is therefore not enough to make something a confounder.

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> In two sentences, explain why you split on a confounder but not on a mediator.

> [!check]- Answer & Why  
> A confounder creates differences between treatment groups that the treatment did not cause, so splitting removes an unfair advantage or handicap. A mediator carries part of the treatment's effect, so splitting removes some of what you are trying to measure.

> [!question] 2. Same table, two stories
>
| Passed the exam | Reading app | No app |
| --- | --- | --- |
| Reads daily | 120 of 150 (80%) | 40 of 50 (80%) |
| Does not read daily | 30 of 50 (60%) | 90 of 150 (60%) |
| Everyone | 150 of 200 (75%) | 130 of 200 (65%) |
>
> **Story P:** the app was randomly assigned, and daily reading was recorded mid-term. **Story Q:** daily reading was recorded before term, and teachers mostly gave the app to daily readers. What did the app do in each? Assume no other shared causes and ignore luck.

> [!check]- Answer & Why  
> **P:** the app raised the pass rate by **10 percentage points**. Reading is a mediator (app → reading → passing), so pool. More app users became daily readers.
>
> **Q:** the app did **nothing** detectable. Reading is a confounder (reading → getting the app, and reading → passing), so split. The whole 10-point gap came from the unequal mix.

> [!question] 3. New headline  
> A report compares people who cycle to work with people who do not:
>
> - Raw comparison: cyclists take 3 fewer sick days a year.
> - Holding fixed health before they started cycling: 1 fewer.
> - Also holding fixed current fitness: 0 fewer.
>
> Headline: *"Once you account for everything, cycling does nothing."* Do you accept it?

> [!check]- Answer & Why  
> **No.** Earlier health can affect both who takes up cycling and how often they are sick, so hold it fixed. Current fitness is plausibly a route: cycling → fitness → fewer sick days. Holding it fixed is likely over-adjustment.
>
> Of the three figures, **1 fewer day** best fits the question. It is still not proof. Unrecorded shared causes, such as the type of job, could make it too large or too small.

> [!question] 4. Link back to arrow sketches  
> A pill is mostly prescribed to people with high blood pressure. A study records pressure before the prescription, pressure three months later, and heart attacks over five years. Sketch the arrows. Which pressure reading do you hold fixed? How would the raw comparison mislead?

> [!check]- Answer & Why  
> Pressure before → pill, and pressure before → heart attack. Pill → pressure later → heart attack. Pressure before also affects pressure later.
>
> **Hold the earlier reading fixed, not the later one.** The raw comparison would tend to make the pill look worse than it is, because pill takers started at higher risk (confounding by indication).

### Retention Anchors

**Primitives**

- **Chain:** X → Z → Y. The middle thing Z is a **mediator**.
- **Over-adjustment:** holding fixed something that carries the effect you want.
- **Choosing what to hold fixed:** state the question, draw the arrows, then choose.

**Causal edges**

- $Z \rightarrow X$ and $Z \rightarrow Y$: split on Z.
- $X \rightarrow Z \rightarrow Y$: do not split on Z when you want the whole effect.
- Same quantity before and after treatment: treat them as two separate points in time.

**Refuted**

- "More controls are always better." A badly chosen control can erase a real effect.
- "The split answer always wins a reversal." The diagram decides.
- "A bigger study or p < 0.05 settles causation." Neither one fixes wrong arrows.

**One line to keep:** *If the third thing helped choose the treatment and affects the outcome, split. If the treatment changed it on the way to the outcome, don't.*
