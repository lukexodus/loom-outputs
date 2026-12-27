## True in the Trial, True for Us?

### Advance Organizer

You know why a fair coin is powerful. When chance decides who gets a treatment, it cuts every arrow *into* the treatment, so hidden traits balance on average. You also know how to ask how big an effect is and how sure we can be of it.

This unit adds a third question: **what, exactly, is that answer about?** A trial tests certain people, in certain conditions, with a certain amount of treatment, and counts a certain result. Headlines often change one of those four without saying so.

> [!question] Entry Prediction  
> After a heart attack, people who have many irregular extra heartbeats are more likely to die suddenly. A new drug reliably reduces those extra beats.
>
> Will people taking the drug die less often, more often, or about the same? Commit to an answer and one reason.

> [!check]- Answer & Why  
> In the large randomized test of this idea, people on the drugs died **more** often. "Extra beats predict death" is a fact about what we *observe*. It does not tell us what happens when we *intervene* to remove the beats. The first scene below shows the numbers.

### Intuition to Formalism (Concreteness Fading)

#### Scene 1: The heartbeats improved and the patients did not

The Cardiac Arrhythmia Suppression Trial (CAST, early report 1989) enrolled heart-attack survivors with extra beats. Two of the drugs it tested were encainide and flecainide. Patients whose extra beats the drug successfully reduced were then randomly assigned to the drug or to a placebo (a dummy pill). Over about 10 months:

| Group | Deaths | Patients | Share who died |
| --- | --- | --- | --- |
| Encainide or flecainide | 56 | 730 | 7.7% |
| Placebo | 22 | 725 | 3.0% |

That is 4.7 percentage points more deaths, or about one extra death for every 21 or 22 people treated.

The extra beats were a **stand-in** for what patients cared about, which was staying alive. The drugs improved the stand-in and worsened the real thing.

```mermaid
flowchart LR
  H["Damaged heart"] --> B["Extra beats (stand-in)"]
  H --> D["Death (what matters)"]
  X["Drug"] -->|"reduces"| B
  X -->|"raises by another route"| D
```

In this sketch, a damaged heart is a common cause of both extra beats and death. So the beats can *warn* of death even if removing them does nothing to prevent it. The drug also has its own route to death. The leading explanation is that these drugs can trigger fatal heart rhythms [Inference: the trial measured the deaths, while the exact route inside the body is an interpretation].

#### Scene 2: The drug that left the trial

A different trial, RALES (1999), tested a drug called spironolactone in people with severe heart failure (a badly weakened heart pump). It counted deaths, so no stand-in was involved. Over about two years, 46% died on placebo and 35% on the drug. That is a large benefit.

The drug has a known danger: it can push potassium in the blood to harmful levels, especially when the kidneys are weak. Researchers then looked at older heart-failure patients in Ontario, Canada, as prescribing spread after publication.

|  | Inside the trial | Everyday use afterward |
| --- | --- | --- |
| Who | Severe heart failure; clearly weak kidneys excluded | A broader, older group |
| Monitoring | Potassium checked on a set schedule | Often less closely checked [Inference] |
| Amount | Low dose, adjusted under trial rules | Not held to trial rules |
| Hospital stays for high potassium, per 1,000 patients | Serious cases were uncommon | Rose from 2.4 (1994) to 11.0 (2001) |

The Ontario figures compare before with after. No coin was flipped, so they are strong warning evidence rather than proof on their own. They also do not show that RALES was wrong. They suggest that its favorable balance of benefit and harm **depended on who took the drug and how they were looked after**.

#### Scene 3: How the average can change (worked example)

These numbers are invented to show the arithmetic. A trial splits its patients into two slices (strata) by kidney health.

| Slice | Deaths per 1,000 without drug | Deaths per 1,000 with drug | Change |
| --- | --- | --- | --- |
| Healthy kidneys | 200 | 150 | 50 fewer |
| Weak kidneys | 300 | 340 | 40 more |

The average effect is a weighted average of the two changes, weighted by how many people fall in each slice. Write "fewer deaths" as a negative number.

**Step 1. Trial mix: 90% healthy, 10% weak.** We use these weights because they describe who was enrolled.

$$
0.9\times(-50) + 0.1\times(+40) = -41 \text{ per } 1{,}000
$$

**Step 2. Your clinic: 40% healthy, 60% weak.** The slice effects stay, and only the weights change.

$$
0.4\times(-50) + 0.6\times(+40) = +4 \text{ per } 1{,}000
$$

**Step 3. Interpret.** The same drug saves lives on average in the trial mix and slightly costs lives on average in your clinic.

This calculation assumes each slice behaves in your clinic as it did in the trial. It also needs the trial to have *included* weak-kidney patients. If it excluded them, the second row would be blank, and no arithmetic could fill it.

> [!question] Faded step: your turn  
> A third clinic has 70% healthy kidneys and 30% weak. What is the average change per 1,000? Then find the share of weak-kidney patients at which the average benefit becomes zero.

> [!check]- Answer & Why  
> Average: $0.7\times(-50) + 0.3\times(+40) = -35 + 12 = -23$, so 23 fewer deaths per 1,000.
>
> For the zero point, let $w$ be the weak-kidney share: $-50(1-w) + 40w = 0$, so $90w = 50$ and $w \approx 0.56$. Above about 56% weak kidneys, the drug does net harm in this invented example. The drug did not change between clinics. The **mix of people** did.
>
> Even where the average is a benefit, the weak-kidney patients are still harmed as a group. An average can hide that.

#### The rule, without the story

- **External validity** is whether a result found in one study also holds for the people, place, and treatment you want to apply it to.
- A **surrogate outcome** (or proxy) is a measure that stands in for the outcome people care about, usually because it shows up sooner or is easier to count.

Before accepting a headline, fill in four boxes.

| Box | Ask of the trial | Ask of the headline |
| --- | --- | --- |
| **Population** (which people) | Who got in, and who was kept out? | Does it name people who were never tested? |
| **Setting** (surrounding conditions) | Where, when, and with how much support? | Would those conditions exist here? |
| **Dose** (how much, how often, how long) | What exactly was given? | Does it assume more, less, or longer? |
| **Outcome** (what was counted) | What was actually measured? | Did a stand-in turn into the real thing? |

**The invariant:** a trial directly supports a claim about *its* population, setting, dose, and outcome. Every step beyond that needs its own reason.

### First-Principles Mechanism & Misconceptions

#### Why the coin does not carry the result everywhere

The coin makes the two groups *inside the trial* alike on average. It does not make the trial's participants alike to *your* people.

```mermaid
flowchart LR
  C["Coin flip"] --> T["Treatment"]
  T --> Y["Outcome"]
  K["Kidney health, age, care received"] -->|"also affect"| Y
  K -.->|"can change how strongly T acts"| Y
```

No arrow runs from those traits into treatment, so the comparison is fair. The traits can still change how strongly the treatment acts. (The dashed arrow is a teaching note about that, not a separate cause.) Balance between groups cannot remove this, because both groups came from the same enrolled pool.

#### Misconception 1: "A randomized result applies to everyone everywhere"

> [!question] Predict  
> A trial with 100,000 healthy adults aged 20 to 40 finds a clear benefit, with p well below 0.05. How much does this tell you about 85-year-olds?

> [!check]- Answer & Why  
> **Refute:** Very little directly. The large size shrinks the luck margin around the effect *for people like those enrolled*. A small p-value says the result would be surprising if the treatment did nothing in this trial. Neither one observes a single 85-year-old. A small p-value also does not make even the original claim certain.
>
> **Repair:** Say "shown in adults aged 20 to 40." Applying it to older people requires a further argument, such as knowledge of how the treatment works or, better, a trial that includes them.

The opposite error is also possible. A difference between populations does not prove the effect vanishes. It means you must ask whether the difference plausibly **changes how the treatment works**. Eye color probably would not matter for this kidney drug, while kidney health clearly would.

Individuals differ too. Even within the tested group, an average benefit does not show that every person benefited.

#### Misconception 2: "Improving the proxy means improving what it stands for"

> [!question] Predict  
> Across many patients, those with better scores on marker M live longer. A pill improves M. Must the pill lengthen life?

> [!check]- Answer & Why  
> **Refute:** No. The link between M and survival is an association. M could be a side signal of some deeper illness, like a warning light. The pill could also harm through a route that bypasses M, as in CAST.
>
> **Repair:** Say "the pill improved M." To claim longer life, you need evidence that counts survival, or strong repeated evidence that changing M *with this kind of treatment* changes survival.

Stand-ins are not useless. Many randomized trials show that lowering high blood pressure with several kinds of medicine also reduces strokes, so that stand-in has earned considerable trust. The trust comes from trials that counted strokes, not from the association alone, and it does not pass automatically to every new treatment.

#### When you cannot, or should not, run the experiment

Experiments have **ethical and practical limits**.

| Limit | Example | What it means |
| --- | --- | --- |
| Harm | Assigning teenagers to smoke | Unethical, however informative |
| Withholding known help | Denying a proven treatment to form a control group | Usually unethical |
| Rare events | A harm striking 1 in 10,000, with 1,000 people treated | About 0.1 cases expected, so usually none appear |
| Long delays | Childhood diet and illness at age 70 | Costly, with much dropout |
| No way to assign | A person's birth year | No coin can set it |

So "there is no randomized trial" does **not** mean "there is no causal effect." The case that smoking causes lung cancer was built without randomly assigning people to smoke. It also does not license believing any association. It means the claim must survive the rivals you know: confounding, reverse causation, selection, and chance.

### Contrasting Cases

| Study | What it supports | Headline | Verdict |
| --- | --- | --- | --- |
| **A.** A/B test: a new button raises clicks among phone users during one week | More clicks, phone users, that week | "New button will raise yearly revenue" | **Stretches** outcome (clicks to money), population, and time |
| **B.** Trial: 8 weeks of a sleep program in university students improves self-rated sleep | Better self-ratings, students, 8 weeks | "Program cures insomnia in retirees" | **Stretches** population, duration, and outcome (rating to cure) |
| **C.** Trial in adults with high blood pressure counts strokes over 5 years on a set dose | Fewer strokes, such adults, that dose and period | "In adults like those tested, this dose reduced strokes over 5 years" | **Non-example:** stays inside the four boxes |
| **D.** The same trial as C | Same as C | "Doubling the dose will prevent twice as many strokes" | **Stretches** dose: an untested amount, and benefit and harm need not grow in step |

Notice that A can be a perfectly run experiment. Its flaw is in the sentence written afterward.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain why random assignment can give a fair comparison and still fail to tell you what will happen in your town.

> [!check]- Answer & Why  
> Chance balances traits, on average, **between the groups inside the study**. It does not choose which people, setting, or dose are in the study. If traits that change the effect are distributed differently in your town, the average effect there can differ, or even reverse.

> [!question] 2. Discrimination  
> Which box is stretched most clearly in each?  
> (a) A drug lowers cholesterol; the headline says it prevents heart attacks.  
> (b) A tutoring trial with daily one-to-one sessions works; a district plans weekly sessions for groups of 30.

> [!check]- Answer & Why  
> (a) **Outcome.** Cholesterol is a stand-in and heart attacks are the target. Some cholesterol treatments have been shown to prevent heart attacks, but this study, as described, did not count them.
>
> (b) **Dose**, and also **setting**. Both the frequency and the form of teaching changed, so the district is planning something that was never tested.

> [!question] 3. Novel transfer  
> A report says: "In a randomized test on desktop visitors during a holiday sale, the new page raised 'add to cart' clicks from 100 to 120 per 1,000. It will boost sales 20% for all customers." Judge it. State the supported claim and name the gaps.

> [!check]- Answer & Why  
> **Supported:** for desktop visitors during that sale, the new page raised add-to-cart clicks by 20 per 1,000, a 2 percentage-point or 20% relative increase (assuming the test was run properly and the gap exceeds the luck margin).
>
> **Gaps:** clicks are a stand-in for completed sales; phone users were not tested; holiday shoppers may behave differently; a new page may draw clicks partly because it is new.
>
> **Next step:** test across device types in ordinary weeks and count completed purchases, with refunds watched as a guardrail.

> [!question] 4. Spiral link: Two Million Replies, Wrong Winner  
> In 1936, the *Literary Digest* gathered over two million replies and still picked the wrong presidential winner. What warning does this carry for a huge trial of volunteers, and where does the comparison break?

> [!check]- Answer & Why  
> **Warning:** more people shrink random error but do not turn the wrong group into the right one. A huge volunteer trial can give a very precise answer about volunteers.
>
> **Where it breaks:** the poll tried to estimate a *share in a population* from a lopsided set of replies. A randomized trial still has a fair *comparison* among its volunteers. The open question is whether that effect carries to non-volunteers, which depends on whether they differ in ways that change the effect.

> [!question] 5. Limits of experiments  
> Someone says, "Nobody has randomized people to breathe heavily polluted air for 20 years, so we know nothing about whether it harms them." Respond.

> [!check]- Answer & Why  
> Such a trial would be unethical and impractical, but its absence is not evidence of safety. We can still study observed exposure, compare within slices, check timing, and look for rival explanations. Shorter or indirect studies can add pieces, though each has its own limits of dose, duration, or outcome. The conclusion should match the strength of that combined evidence.

### Retention Anchors

**Primitives**

- Four boxes: **population, setting, dose, outcome**.
- **External validity:** does the result carry to the case you care about?
- **Surrogate outcome:** a stand-in for what people actually care about.
- **Experimental limits:** some questions are unethical or impractical to randomize.

**Causal edges**

- Coin → treatment assignment → fair comparison *within* the study.
- Traits that change the effect + a different mix of people → a different average effect.
- Treatment → proxy does not establish treatment → real outcome.

**Refuted**

- "Randomized means universal." The trial tested particular people under particular conditions.
- "Better proxy means better outcome." Count the outcome, or show that the link holds under this kind of treatment.
- "Bigger sample or smaller p fixes it." Neither adds people, doses, or outcomes that were never studied.

**One sentence to carry:** *"This shows that [dose] changed [outcome] in [population] under [setting]; anything beyond that needs another reason."*
