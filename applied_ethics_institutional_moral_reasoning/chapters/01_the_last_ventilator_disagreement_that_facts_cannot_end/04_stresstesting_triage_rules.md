## Stress-Testing Triage Rules

### Advance Organizer

**Where you are:** Chapter 1 of 9, *The Last Ventilator*, unit 9 of 44. You will take rules that sound sensible and find where each one strains.

**What you bring:**

- **Expected totals** (from *Counting Chances*): a chance of 60 in 100 of adding 12 years is worth $0.6 \times 12 = 7.2$ years on average.
- **Change one detail** (from the previous unit): alter a single feature of a case and see whether your verdict moves.
- **Same facts, different verdicts:** people can agree on every fact and still disagree because they value different things.

**The problem:** **Triage** means deciding who gets help first when there is not enough for everyone. A hospital wants to write a rule in advance. How can you test a rule before real people depend on it?

> [!question] Entry Prediction  
> A hospital has one free **ventilator** (a machine that breathes for a patient). Three patients need it. These numbers are invented for teaching, and every doctor agrees on them.
>
| Patient | Age | Survives **with** it | Survives **without** it | Years of life if they survive |
| --- | --- | --- | --- | --- |
| Rosa | 68 | 80 in 100 | 20 in 100 | 12 |
| Dan | 30 | 70 in 100 | 30 in 100 | 40 |
| Eli | 50 | 35 in 100 | 5 in 100 | 20 |
>
> Will "save the most lives," "save the most years of life," and "help whoever is worst off" choose the same patient? Commit to an answer and give one reason.

> [!check]- Answer & Why  
> They choose **three different patients**: Rosa, Dan and Eli, in that order. Each rule looks at a different column or combination of columns. Agreeing on the numbers does not tell you which numbers should matter.

### Concrete-to-Abstract Model

#### Rule 1: The maximizing rule

A **maximizing rule** gives the resource to whoever produces the biggest total of some good thing. You must first say *which* good thing.

The ventilator's **gain** is the chance of survival with it minus the chance without it.

| Patient | Gain (lives added per 100 such patients) | Expected life-years added |
| --- | --- | --- |
| Rosa | $80 - 20 = 60$ | $0.6 \times 12 = 7.2$ |
| Dan | $70 - 30 = 40$ | $0.4 \times 40 = 16$ |
| Eli | $35 - 5 = 30$ | $0.3 \times 20 = 6$ |

- **Most lives** selects **Rosa**, who has the largest gain.
- **Most life-years** (one life-year is one person living one more year) selects **Dan**.

#### Rule 2: Priority to the worst off

**Priority to the worst off** helps first whoever is in the worst position, even if someone else would gain more.

"Worst off" still needs a meaning:

- If it means **most likely to die now**, it selects **Eli** (only 5 in 100 without help).
- If it means **has had the fewest years of life**, it selects **Dan** (age 30).

#### Rule 3: Equal chance

**Equal chance** gives each patient the same opportunity, usually by **lottery**. Here each gets 1 chance in 3.

A **queue** (first come, first served) is sometimes offered as a version of this. It is equal only if arriving first is a matter of luck. If people who live near the hospital or own a car arrive sooner, the queue favors them.

#### The structure

```mermaid
flowchart LR
    F["Same patients, same agreed numbers"]
    F --> A["Count lives added"]
    F --> B["Count life-years added"]
    F --> C["Find who is most likely to die now"]
    F --> D["Count each person once"]
    A --> R["Rosa"]
    B --> N["Dan"]
    C --> E["Eli"]
    D --> L["Lottery: 1 in 3 each"]
```

**The invariant (what stays true across cases):** a rule is a decision about **what to count**. Whatever it leaves uncounted can be used to test it.

#### The testing tool: a counterexample

A **counterexample** is a case where a rule, followed exactly, gives a result that seems wrong, ideally one that makes even its own supporters hesitate.

To build one, use this recipe:

> **Make what the rule counts nearly equal, and make something it ignores very unequal.**

This is your "change one detail" method, aimed at a rule's blind spot.

```mermaid
flowchart TD
    S["1. State exactly what the rule counts"] --> W["2. Work out whom it selects"]
    W --> V["3. Vary the case to expose what it ignores"]
    V --> H{"Would a supporter hesitate?"}
    H -- "No" --> V
    H -- "Yes" --> K["Accept the cost and say what is lost"]
    H -- "Yes" --> M["Amend the rule, then test it again"]
    H -- "Yes" --> J["Argue that the hesitation is mistaken"]
```

A counterexample does not automatically defeat a rule. Your hesitation is **evidence**, which can itself be examined. The supporter now owes an answer.

### Worked → Faded Practice + Misconception Repair

#### Worked example: testing "most life-years"

**Step 1. State what it counts.** Gain in survival chance, multiplied by years of life. *Why:* you cannot find a blind spot until you know exactly what the rule looks at.

**Step 2. Find the blind spot.** It looks only at the product. It does not care whether that product comes from a likely rescue or a long shot. *Why:* two very different situations can multiply out to similar totals.

**Step 3. Build the case.**

| Patient | Gain | Years if saved | Expected life-years |
| --- | --- | --- | --- |
| X, young | 10 in 100 | 60 | $0.10 \times 60 = 6.0$ |
| Y, older | 90 in 100 | 6 | $0.90 \times 6 = 5.4$ |

The rule selects **X**. *Why this bites:* across 100 such choices, it adds about 10 lives where 90 were possible, in exchange for 600 life-years instead of 540.

**Step 4. Respond.** [Inference] Many supporters would hesitate here. They could:

- **accept** the result, and admit that about 80 fewer people survive per 100 choices;
- **amend** the rule, for example by counting life-years only when survival chances are similar (which then requires deciding what "similar" means);
- **defend** the verdict by arguing that 60 extra life-years are what matter, however few people receive them.

Whichever they choose, someone goes without. That loss is the **moral remainder**.

#### Faded practice 1: testing "worst off"

> [!question] Complete the case  
> Use "worst off" to mean **most likely to die now**.
>
| Patient | Survives without | Survives with |
| --- | --- | --- |
| A | 5 in 100 | 6 in 100 |
| B | 6 in 100 | ______ |
>
> Fill the blank to create a strong counterexample. Whom does the rule select, and what is lost?

> [!check]- Answer & Why  
> A strong choice is **66 in 100**. The rule selects **A**, because 5 is lower than 6. A gains 1 in 100, while B would have gained 60 in 100.
>
> *Why it works:* what the rule counts (chance without help) is nearly equal, and what it ignores (how much help the machine gives) is very unequal. Across 100 such choices, about 1 life is added instead of about 60.

#### Faded practice 2: testing "most lives"

> [!question] Build both patients yourself  
> Invent two patients that make a supporter of "save the most lives" hesitate. Say whom the rule selects and why that is uncomfortable.

> [!check]- Answer & Why  
> One solution: A has a gain of 61 in 100 and would live **1** more year. B has a gain of 60 in 100 and would live **50** more years.
>
> The rule selects **A**. Expected life-years are $0.61 \times 1 = 0.61$ for A and $0.60 \times 50 = 30$ for B.
>
> *Why it works:* a difference of 1 in 100 in the counted thing outweighs a difference of 49 years in the ignored thing. A supporter may still accept this, on the view that each life counts once however long it lasts. That is a value claim they need to defend.

#### Misconception repair

**"Once the rule is written clearly, no judgment is needed."**

A clear rule can settle *what to do next*. It does not settle whether that was the right thing to count. Someone had to choose the rule, decide what "worst off" means, and decide what to do when a counterexample appears. Those are judgments, made earlier and by fewer people, who remain **accountable** for them.

**"Counting life-years is just medicine."**

| Part of the calculation | Kind of claim |
| --- | --- |
| Dan's chance of survival is 70 in 100 | Factual (an estimate that can be wrong) |
| Dan would then live about 40 years | Factual (also an estimate) |
| Every added year counts the same | **Value** |
| More total years matters more than saving more people | **Value** |
| Having had fewer years already earns no extra weight | **Value** |

Doctors can help estimate the first two. Medical knowledge alone cannot settle the other three. The rule also tends to rank people lower if they are old, or have a long-term condition that shortens their expected life.

**"If people disagree, someone has a fact wrong."**

Apply the **stipulation test**: assume every number above is exactly correct. Rosa, Dan and Eli are still chosen by different rules. The remaining disagreement is about values.

**"The committee means well, so the rule will not do harm."**

Good intentions do not change whom a rule selects. A kind committee and an indifferent one applying "most life-years" to the same patients pick the same people. If the rule disadvantages a group, it does so every time it is used. Those future patients are stakeholders who are absent when it is written.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Two administrators agree on every medical number but choose different patients. In two or three sentences, explain how this happens and why more testing of the patients would not end it.

> [!check]- Answer & Why  
> Their rules count different things, such as lives, life-years, how badly off someone is, or each person once. More testing can sharpen the **factual** estimates, but it cannot say which of those things *should* count. That is a **value disagreement**.

> [!question] Apply it to a new case  
> A school has **one** place in a reading program. The principal wants to "help the student we can help most."
>
| Student | Reads at grade level **with** the program | **Without** it | School years left |
| --- | --- | --- | --- |
| Kim | 90 in 100 | 40 in 100 | 6 |
| Leo | 60 in 100 | 20 in 100 | 10 |
| Jo | 25 in 100 | 5 in 100 | 8 |
>
> 1. Whom do these select: most students reaching grade level; most expected years of reading at grade level (gain × years left); worst off (least likely to succeed without help)?
> 2. Build a counterexample against a **lottery**.
> 3. The school is praised each year for how many students reach grade level. What could happen to students like Jo, even with a well-meaning principal?

> [!check]- Answer & Why  
> **1.** Most students: **Kim** (gain 50, against 40 and 20). Most years: **Leo** ($0.4 \times 10 = 4.0$, against Kim's $0.5 \times 6 = 3.0$ and Jo's $0.2 \times 8 = 1.6$). Worst off: **Jo** (5 in 100). "Help most" was therefore not yet a complete rule.
>
> **2.** One student's gain is 80 in 100 and another's is 1 in 100. A lottery gives each a half chance. The expected number reaching grade level is $0.5 \times 0.80 + 0.5 \times 0.01 = 0.405$, compared with 0.80 if the first student is chosen. *Why it works:* the lottery ignores how much each student would benefit. A supporter could accept this cost to give both a real chance.
>
> **3.** The praise creates an **incentive** to choose whoever adds most to the count. Students like Jo, with smaller gains, could be passed over year after year. The principal's good intention for each decision does not remove that repeated pattern, so someone should be accountable for checking who never gets the place.

### Retention Anchors

**Core primitives**

- **Maximizing rule:** choose the biggest total of a named good (lives or life-years).
- **Priority to the worst off:** help the worst-positioned first, after saying what "worst" means.
- **Equal chance:** give each person the same opportunity, as in a lottery.
- **Counterexample:** a case where faithfully following a rule gives a result that makes you hesitate.

**Causal edges**

- What a rule counts → whom it selects.
- What a rule ignores → where to build the counterexample.
- A counterexample → accept the cost, amend the rule, or argue against the hesitation.
- Repeated use of one rule → the same kinds of people lose each time.

**Boundary conditions**

- When rules select the same person, this case cannot tell them apart. Change a detail.
- If the numbers are uncertain, settle what you can about the facts, then face the value question separately.
- A rule that survives one counterexample has passed one test, not all of them.
