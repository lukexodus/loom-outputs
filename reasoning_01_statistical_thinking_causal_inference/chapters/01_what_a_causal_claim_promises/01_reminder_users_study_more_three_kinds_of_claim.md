## 'Reminder Users Study More!' Three Kinds of Claim

### Advance Organizer

This course builds one skill: deciding whether a study or headline has earned what it says. The first step is to work out **what it is saying**. A **claim** is a sentence that states something that could turn out right or wrong, and different kinds of claim need different kinds of support.

**Where this sits:** Chapter 1, *What a Causal Claim Promises*. Here you learn to tell three kinds of claim apart. Later units ask what evidence the strongest kind needs.

**Two refreshers:**

- A difference can be reported as a **gap** (percentage points) or as a **multiple** (such as "twice as likely").
- On a scatterplot, **each dot is one unit of observation**, such as one student or one town.

---

> [!question] Entry Prediction  
> StudyPing is an invented study app. It surveys 1,000 students about last week.
>
|  | Studied 5+ hours | Studied under 5 hours | Total |
| --- | --- | --- | --- |
| Reminders **on** | 240 | 160 | 400 |
| Reminders **off** | 180 | 420 | 600 |
| **Total** | 420 | 580 | 1,000 |
>
> The headline reads **"Reminder Users Study More!"** The company now plans to switch reminders on for all 600 students who had them off. How many of those 600 will study 5+ hours?
>
> **(a)** about 180 **(b)** about 360 **(c)** this table cannot tell us
>
> Pick one and write down your reason before opening the answer.

> [!check]- Answer & Why  
> **(c).** It is tempting to say: "60% of users study 5+ hours, and 60% of 600 is 360." That assumes the reminder itself produces the difference. The table only shows who studied how much among students who **already had** reminders on or off. As you will see below, 180 and 360 are both compatible with these exact counts.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. One table, three sentences

First read the table by rows:

- Reminders on: $240 \div 400 = 60\%$ studied 5+ hours.
- Reminders off: $180 \div 600 = 30\%$ studied 5+ hours.
- The gap is **30 percentage points**, and the multiple is **2 times**.

The direction matters. "Of reminder users, 60% studied 5+ hours" is a row share. "Of those who studied 5+ hours, 57% had reminders on" ($240 \div 420$) is a column share and answers a different question.

Now three people look at the same table.

| Who speaks | What they say |
| --- | --- |
| A reporter | "Last week, 60% of reminder users studied 5+ hours, against 30% of the others." |
| A tutor | "This new student has reminders on, so I expect she is more likely to put in 5+ hours." |
| An app designer | "Switch reminders on and students will study more." |

The sentences sound alike, but each promises something different.

#### Step 2: Representational. What each sentence promises

| Kind of claim | The promise | What it is about | What would count against it |
| --- | --- | --- | --- |
| **Descriptive** | **What is** (or was) | Cases already looked at | A recount gives different numbers |
| **Predictive** | **What to expect** | A case whose answer you have not checked | Guesses for new, similar cases keep missing |
| **Causal** | **What would change if we acted** | The result of changing something | We change it and the outcome does not shift because of our change |

Checking that last box fairly is harder than it sounds, and much of this course is about how to do it.

#### Step 3: Abstract. The sorting rule

> **Sort a claim by what it asks you to believe, starting with the biggest promise: change, then expectation, then report.**

```mermaid
flowchart TD
    S["A factual claim from a headline or report"] --> Q1{"Does it say that changing one thing<br/>would change another?"}
    Q1 -->|Yes| C["CAUSAL<br/>What would change if we acted"]
    Q1 -->|No| Q2{"Does it say what to expect for<br/>a case not yet checked?"}
    Q2 -->|Yes| P["PREDICTIVE<br/>What to expect"]
    Q2 -->|No| D["DESCRIPTIVE<br/>What is"]
```

Words give clues:

- **Descriptive:** "was", "had", "of those surveyed".
- **Predictive:** "expect", "is likely to", "is a sign of".
- **Causal:** "boosts", "cuts", "leads to", "helps", "prevents", and advice such as "so you should try it".

These are only clues. "Reminder Users Study More!" could be a plain report, but many readers hear "reminders will make me study more." Ask what the writer wants you to **do** with the sentence.

#### Worked Example

**Headline:** *"Members who log meals lose more weight. Start logging today!"*

**Data (invented):** Of 200 members who logged meals, 90 lost at least 2 kg. Of 300 who did not log, 60 did.

| Step | What to do | Why |
| --- | --- | --- |
| 1 | Split it: "Members who log meals lose more weight" and "Start logging today!" | One headline can carry two different promises. |
| 2 | Compute the shares: $90 \div 200 = 45\%$ and $60 \div 300 = 20\%$. The gap is 25 points. | Compare shares, since the groups differ in size. |
| 3 | Label the first sentence **descriptive**. | It can be read as a report about these 500 members. The counts support it. |
| 4 | Label the advice as resting on a **causal** claim. | "Start logging" only makes sense if starting would change your weight loss. |
| 5 | Judge the advice: **not shown by these counts.** | These members chose whether to log. The counts do not show what happens when someone is moved from not logging to logging. |

A **predictive** use is also available: "a similar member who logs is more likely to have lost 2 kg than one who does not." The counts can support that, as long as new members resemble these ones and decide about logging in the same way.

#### Your Turn (Faded Example)

> [!question] Fill in the steps  
> *"Dog owners walk more. Want to get moving? Get a dog."*  
> Of 500 dog owners, 300 walk 30+ minutes a day. Of 1,000 non-owners, 350 do.
>
> 1. The two shares are ___ and ___, a gap of ___ points.
> 2. "Dog owners walk more" can be read as a ___ claim.
> 3. "Get a dog" rests on a ___ claim.
> 4. Do the counts show that claim? Why or why not?

> [!check]- Answer & Why
>
> 1. $300 \div 500 = 60\%$ and $350 \div 1{,}000 = 35\%$, a gap of **25 points**.
> 2. **Descriptive**: it reports what was seen in these 1,500 people.
> 3. **Causal**: it says that getting a dog would change how much you walk.
> 4. **No.** People who already enjoy walking might be the ones who choose to get dogs. The counts could look like this even if a new dog changed nothing. They also could look like this if dogs really do get people walking. The counts alone do not settle which.

---

### First-Principles Mechanism & Misconceptions

#### Why the same table can predict but not promise change

Here are two possible stories behind StudyPing's numbers. Both are imagined.

**Story 1: the reminder does the work.** The two groups of students are alike, and the reminder lifts the share from 30% to 60%. Switching it on for the other 600 gives about **360** who study 5+ hours.

**Story 2: keenness does the work.** Keen students like switching reminders on, and they also study more. The reminder itself does nothing. The app never asked who was keen.

| Reminders | Keen students (studied 5+ / all) | Other students (studied 5+ / all) | Everyone (studied 5+ / all) |
| --- | --- | --- | --- |
| On | 224 / 320 = 70% | 16 / 80 = 20% | **240 / 400 = 60%** |
| Off | 84 / 120 = 70% | 96 / 480 = 20% | **180 / 600 = 30%** |

Look inside each type of student: reminders on or off makes no difference. The overall 60% and 30% differ because the **mix** differs. The "on" group is 80% keen ($320 \div 400$), while the "off" group is only 20% keen ($120 \div 600$). Each overall share is a weighted average of 70% and 20%.

Switching reminders on for the other 600 leaves about **180** who study 5+ hours.

The app sees only the last column, which is identical in both stories.

| Sentence | Story 1 | Story 2 |
| --- | --- | --- |
| "60% of users studied 5+ hours" (descriptive) | True | True |
| "A student who chose reminders is more likely to study 5+ hours" (predictive) | True | True |
| "Switching reminders on raises studying" (causal) | True | **False** |

That is the core mechanism: **a pattern can be a reliable clue without being a working lever.**

#### Predict → Refute → Repair

> [!question] Predict  
> Seeing many people carry umbrellas in the morning is a decent sign that it will rain. A mayor wants rain, so she hands everyone an umbrella. What happens?

> [!check]- Answer & Why  
> Nothing happens to the rain. Umbrellas help you **expect** rain, but handing them out does not **produce** it.

**The misconception:** "If two things move together, changing one will change the other."

**Refutation:** Umbrellas and rain move together, and handing out umbrellas does not bring rain. In Story 2, reminders and study time move together, and switching reminders on does nothing.

**Repair:** Two things moving together (an association) can support a description and often a prediction. A claim about change needs its own evidence. An association also does **not** prove that there is no effect: Story 1 remains possible.

#### Would more data fix it?

> [!question] Predict  
> StudyPing surveys 100,000 students and finds exactly the same percentages. Is the causal claim now shown?

> [!check]- Answer & Why  
> **No.** Multiply every count in the Story 2 table by 100. The percentages stay the same, and reminders still do nothing. More students can make you surer that the pattern is not a fluke of a small group. They cannot tell you which story produced it. An official-sounding stamp such as "statistically verified" does not turn a pattern into a lever either.

#### Boundary conditions

- **A predictive claim need not be about the future.** "The street is wet, so it probably rained" is about the past, which you did not see.
- **A predictive claim can break when people act.** In Story 2, if everyone gets reminders, the "on" group is now all 1,000 students. Only $420 \div 1{,}000 = 42\%$ study 5+ hours, so the old 60% guess fails.
- **A descriptive claim has a limited reach.** The table describes 1,000 surveyed students in one week. It does not by itself describe all students.
- **The kind of claim is separate from its truth.** A description can be miscounted, and a causal claim can be correct. Sorting tells you what support to look for.

---

### Contrasting Cases

| Setting | Descriptive: what is | Predictive: what to expect | Causal: what would change |
| --- | --- | --- | --- |
| Home fires | "Last year the east side had 12 fires per 10,000 homes and the west side had 6." | "An east side home is more likely than a west side home to have a fire next year." | "Moving your family west will lower your fire risk." |
| Online shop | "Last month, shoppers with a wish list bought more often than others." | "This shopper has a wish list, so she is a likely buyer." | "Getting more shoppers to make wish lists will raise sales." |

**Non-example:** "Every student deserves a quiet place to study." This says what **ought** to be. Counting cannot settle it on its own, so it is none of the three kinds.

**Near miss:** "Turn on reminders!" A command is not true or false. Still, as study advice it leans on a hidden causal claim, and that claim is what you should examine.

---

### Exit Check (Unassisted Production)

Answer each one from memory before opening it.

> [!question] 1. Explain the mechanism  
> Why can one table support a prediction but fail to show that acting will change anything? Answer in two or three sentences.

> [!check]- Answer & Why  
> A prediction only needs the pattern to keep holding for similar cases arising in the same way. A causal claim says that the outcome will shift when we change something. Different stories, one where the thing does the work and one where it does nothing, can produce the same counts.

> [!question] 2. Tell them apart  
> Label each sentence.
>
> - **A.** "It rained on 18 of the 30 days last June."
> - **B.** "The lawn is soaked, so it probably rained overnight."
> - **C.** "Cut your screen time and you will sleep better."
> - **D.** "People who use screens late tend to report poor sleep, so expect this late-night user to report it too."

> [!check]- Answer & Why
>
> - **A: descriptive.** It counts days already observed.
> - **B: predictive.** It guesses something unchecked from a visible clue, even though the event is in the past.
> - **C: causal.** It promises that your action will change your sleep.
> - **D: predictive.** It is about what to expect from a person, with no promise that changing screen use would change sleep.

> [!question] 3. New case  
> In one city, brightly lit areas had 4 break-ins per 1,000 homes last year, and dimly lit areas had 10.
>
> - An insurer says: "Expect more claims from homes in dim areas."
> - The mayor says: "Add lamps and break-ins will fall. We counted 2 million homes, so this is proven."
>
> Give the gap and the multiple, label both statements, and judge the mayor's reasoning.

> [!check]- Answer & Why
>
> - **Gap and multiple:** dim areas had 6 more break-ins per 1,000 homes, which is 2.5 times the rate.
> - **Insurer: predictive.** The pattern can guide expectations while areas stay as they are.
> - **Mayor: causal.** The counts do not show it. For instance, richer areas might have both more lamps and more locks and alarms. Lamps might also help. These numbers cannot separate the two.
> - **The 2 million homes** make the recorded pattern better established. They do not show what new lamps would do.

> [!question] 4. Spiral link: read the dots  
> Each dot below is from an invented survey of students.
>
> What is one dot? Then write one descriptive, one predictive, and one causal sentence about the plot, and say which the plot cannot show by itself.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 370 270" width="100%" style="max-width:460px" role="img" aria-label="Scatterplot in which students with more reminder days tend to report more study hours">  
<title>Reminder days and study hours (svg_diagram)</title>  
<g fill="currentColor" font-family="sans-serif" font-size="11">  
<text x="190" y="12" text-anchor="middle">Reminder days and study hours (svg_diagram)</text>  
<path d="M40 20 V220 H355" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="33" y="224" text-anchor="end">0</text><text x="33" y="124" text-anchor="end">5</text><text x="33" y="28" text-anchor="end">10</text>  
<g text-anchor="middle"><text x="55" y="235">0</text><text x="95" y="235">1</text><text x="135" y="235">2</text><text x="175" y="235">3</text><text x="215" y="235">4</text><text x="255" y="235">5</text><text x="295" y="235">6</text><text x="335" y="235">7</text></g>  
<text x="195" y="257" text-anchor="middle">Days per week with reminders on</text>  
<text x="12" y="120" text-anchor="middle" transform="rotate(-90 12 120)">Hours studied per week</text>  
<circle cx="55" cy="180" r="4" /><circle cx="55" cy="160" r="4" /><circle cx="95" cy="190" r="4" /><circle cx="95" cy="140" r="4" /><circle cx="135" cy="160" r="4" /><circle cx="135" cy="120" r="4" /><circle cx="175" cy="150" r="4" /><circle cx="175" cy="100" r="4" /><circle cx="215" cy="140" r="4" /><circle cx="215" cy="80" r="4" /><circle cx="255" cy="110" r="4" /><circle cx="255" cy="60" r="4" /><circle cx="295" cy="120" r="4" /><circle cx="295" cy="70" r="4" /><circle cx="335" cy="90" r="4" /><circle cx="335" cy="40" r="4" />  
</g>  
</svg>

> [!check]- Answer & Why
>
> - **One dot** is one student, showing that student's reminder days and study hours.
> - **Descriptive:** "In this group, students with more reminder days tended to report more study hours."
> - **Predictive:** "A similar student with 6 reminder days will probably report more hours than one with 1 day." This is a tendency, not a guarantee for every pair.
> - **Causal:** "Giving a student more reminder days will raise their study hours."
>
> The plot **cannot show the causal sentence by itself**. A rising cloud shows that the two go together, not what happens when someone changes one of them.

---

### Retention Anchors

**Three primitives**

- **Descriptive claim:** what is.
- **Predictive claim:** what to expect for a case not yet checked.
- **Causal claim:** what would change if we acted.

**Key links**

- The same pattern can come from a story where acting works and a story where it does nothing.
- Advice to act leans on a causal claim.
- More cases sharpen a pattern but do not say what produced it.

**Refuted:** "They move together, so changing one will change the other."

**One question to carry:** *Is this sentence reporting, expecting, or promising change?*

**Next:** *'I Took It and Got Better'* takes the causal claim and looks closely at what it promises.
