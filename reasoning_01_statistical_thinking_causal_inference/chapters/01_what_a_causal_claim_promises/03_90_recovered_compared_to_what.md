## '90% Recovered!' Compared to What?

### Advance Organizer

**Where this fits:** You are learning what a causal claim promises. It says that something would have gone differently without the action in question.

- **From "'I Took It and Got Better': The Road Not Taken":** you never see what would have happened to the same person without the treatment.
- **From "Slicing a Two-Way Table: 'Of Those Who…'":** the words after "of those who" tell you which group to divide by.

**The problem this unit solves:** if the untreated road is invisible, what can you use in its place, and when should you trust it?

Two everyday words first. A **treatment** is any action whose effect is in question, such as a pill, a class or a new website button. An **outcome** is the result you measure.

> [!question] Entry Prediction  
> An advert says: **"SootheDrops: 90% of users got over their cold within 10 days!"** The count is real: 180 of 200 users recovered.
>
> Do the drops work: **yes**, **no**, or **can't tell**? Write down the one extra number you would most want.

> [!check]- Answer & Why  
> **Can't tell.** You want the share of similar people who recovered within 10 days **without** the drops. Many colds clear up on their own, so 90% might be no better than doing nothing. It might even be worse.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete. One advert, three possible worlds

Each world has the same 200 users. Only the 200 non-users change.

| World | Users who recovered | Non-users who recovered | Gap (users minus non-users) | What it suggests |
| --- | --- | --- | --- | --- |
| A | 180 of 200 = 90% | 80 of 200 = 40% | +50 points | Drops may help |
| B | 180 of 200 = 90% | 180 of 200 = 90% | 0 points | No sign of help |
| C | 180 of 200 = 90% | 190 of 200 = 95% | −5 points | Drops may hinder |

The advert reads the same in all three worlds, so the advert alone cannot tell them apart.

The non-users are a **comparison group** (also called a **control group**). This is a group that did not get the treatment, or got the usual alternative, and whose outcome you set beside the treated group's outcome.

Notice the words "may help." The table is only as good as the non-users are as a substitute.

#### Step 2: Representational. What the comparison group is for

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 285" role="img" aria-label="A comparison group stands in for the unseen untreated outcome of the users" width="100%" font-family="sans-serif" font-size="14" fill="currentColor">  
<title>Comparison group as a stand-in (svg_diagram)</title>  
<text x="320" y="22" text-anchor="middle" font-weight="bold">The stand-in, World A (svg_diagram)</text>  
<line x1="40" y1="230" x2="600" y2="230" stroke="currentColor" />  
<rect x="60" y="77" width="110" height="153" fill="`#3b82f6`" />  
<text x="115" y="68" text-anchor="middle">90%</text>  
<rect x="265" y="60" width="110" height="170" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="7 5" />  
<text x="320" y="155" text-anchor="middle" font-size="38">?</text>  
<rect x="470" y="162" width="110" height="68" fill="`#d97706`" />  
<text x="525" y="154" text-anchor="middle">40%</text>  
<path d="M505 137 Q465 82 380 100" fill="none" stroke="currentColor" stroke-width="2" marker-end="url(#standin-head)" />  
<text x="462" y="80" text-anchor="middle">stands in for</text>  
<text x="115" y="250" text-anchor="middle">Users, with drops</text>  
<text x="115" y="269" text-anchor="middle">(seen)</text>  
<text x="320" y="250" text-anchor="middle">Same users, no drops</text>  
<text x="320" y="269" text-anchor="middle">(never seen)</text>  
<text x="525" y="250" text-anchor="middle">Other people, no drops</text>  
<text x="525" y="269" text-anchor="middle">(comparison group)</text>  
</svg>

What you want is the blue bar minus the dashed bar. What you can get is the blue bar minus the orange bar. The swap is fair only if the orange bar is about as tall as the dashed bar would have been.

That gives the key question, the **stand-in test**:

> **If the treatment had done nothing at all, would these two groups have ended up about the same anyway?**

#### Step 3: Abstract. The invariant rule

The **visible gap** is what the study shows you. It is made of two pieces:

$$
\text{visible gap} = \text{average effect on the treated} + \text{gap there would have been anyway}
$$

The visible gap tells you the effect only when the second piece is zero, or close enough not to matter. The stand-in test asks about that second piece.

---

### Worked Example: the revision app

**Headline:** "Students who use our revision app pass more often!"

A school offers the app to 200 students, and each one chooses whether to use it.

|  | Passed | Did not pass | Total |
| --- | --- | --- | --- |
| Used the app | 60 | 20 | 80 |
| Did not use it | 60 | 60 | 120 |

**Step 1. Find the treated group's rate.** Of those who used the app, $60 \div 80 = 75\%$ passed. You divide by users because the claim is about what happens to users.

**Step 2. Find the comparison group's rate.** Of those who did not use it, $60 \div 120 = 50\%$ passed. Without this number, 75% has nothing to be high or low against.

**Step 3. Take the gap.** $75 - 50 = 25$ percentage points. Using the app is **associated** with passing: the two go together.

**Step 4. Ask who decided the groups.** The students did. The researchers only watched and recorded. This is **observing**.

**Step 5. Run the stand-in test.** Students who choose a revision app might already study more. That would matter because studying affects passing, with or without any app.

The school checks last term's exam, taken **before the app existed**:

| Group (sorted by later app choice) | Passed last term |
| --- | --- |
| Later users | 56 of 80 = 70% |
| Later non-users | 54 of 120 = 45% |

**Step 6. Give a verdict.** The groups were already 25 points apart. If that head start simply carried over, it accounts for the whole visible gap, leaving an effect of zero. Last term is only a clue to what would have happened this term, so this does not prove the app is useless. It shows that **the 25-point gap cannot be read as the app's effect**.

One limit on this check: groups that *do* match beforehand are reassuring, but they could still differ in something that matters, such as how hard they plan to work this term.

---

### Observing Versus Intervening

- **Observing:** people or circumstances settle who gets the treatment, and you record what happens.
- **Intervening:** someone running a test deliberately sets who gets the treatment.

In the app study, the school could intervene by flipping a coin for each student: heads gets the app, tails does not (yet). The coin knows nothing about study habits, motivation or past marks. With many students, both sides of the coin should collect a similar mix, including things nobody thought to measure.

Intervening is not automatically fair. If a teacher hands the app to the students who "seem keen," someone has intervened, but keenness has still shaped the groups. **What matters is whether the deciding rule is unrelated to how people would have done anyway.**

```mermaid
flowchart TD
    A["A result for a treated group"] --> B{"Is there a comparison group?"}
    B -- "No" --> C["Cannot judge the claim yet"]
    B -- "Yes" --> D{"What settled who got treated?"}
    D -- "Own choice, circumstances or judgment" --> E["Look for reasons the groups would differ anyway"]
    D -- "A rule blind to the people, such as a coin" --> F["Check for bad luck, dropouts and switching"]
    E --> G{"Would they have matched anyway?"}
    F --> G
    G -- "Believably yes" --> H["Gap is a reasonable estimate of the effect"]
    G -- "No or unknown" --> I["Gap cannot yet be read as the effect"]
```

> [!question] Faded Example: your turn  
> A company offers a free morning stretch class. Workers choose whether to join. After six weeks, 40 of 50 joiners report less back stiffness. Among non-joiners, 90 of 150 report less.
>
> **Step 1 (done):** joiners' rate is $40 \div 50 = 80\%$.  
> **Your turn:** (2) non-joiners' rate, (3) the gap, (4) observing or intervening, (5) stand-in test, (6) verdict.

> [!check]- Answer & Why  
> 2. $90 \div 150 = 60\%$.  
> 3. $80 - 60 = 20$ percentage points.  
> 4. **Observing.** Offering the class was an action, but workers decided who actually got it.  
> 5. **Doubtful.** People who sign up for stretching may already exercise more or be more determined to fix their backs. Either could reduce stiffness without the class. Joiners may also report improvement because they expect it.  
> 6. **The 20-point gap cannot yet be read as the effect.** A better test: take everyone who signs up, then draw names to decide who joins now and who waits. Both groups wanted the class, so wanting it no longer separates them.

---

### First-Principles Mechanism & Misconceptions

**Why the method works:** you cannot rewind one person and try the other road. A group can fill in for that missing road *on average*. The substitute fails when whatever sorted people into groups is also tied to how they would have done anyway.

The groups do **not** need to be identical in every way. A difference in favourite colour is harmless if it has nothing to do with the outcome. They need to match in **what would have happened without the treatment**.

#### Misconception 1: "A high success rate shows it works"

> [!question] Predict  
> Treatment X has a 95% success rate. Treatment Y has a 30% success rate. Can you say which one helps more?

> [!check]- Answer & Why  
> **No.** Suppose 96% recover from X's illness untreated, while 5% recover from Y's illness untreated. Then X shows a gap of −1 point and Y a gap of +25 points.

**Refute:** a success rate mixes what the treatment did with what would have happened regardless.  
**Repair:** ask "compared with what?" and then judge that comparison.

#### Misconception 2: "Any untreated group is a fair comparison"

> [!question] Predict  
> SootheDrops users are compared with people in hospital with chest infections who took no drops. Users recover far more often. Fair?

> [!check]- Answer & Why  
> **No.** The hospital patients would probably have recovered less often even if both groups had taken nothing. The "anyway" gap is large.

**Refute:** "untreated" describes only what a group did not get. It says nothing about whether the group resembles yours.  
**Repair:** apply the stand-in test. This is also why "the two go together" does not by itself mean "one causes the other."

#### Misconception 3: "A big enough study fixes an unfair comparison"

Multiply the app study by 100: 6,000 of 8,000 users pass (75%), and 6,000 of 12,000 non-users pass (50%). The gap is still 25 points, with the same doubt about it.

**Refute:** more people chosen the same way repeats the same tilt.  
**Repair:** change **how the groups are formed**. More people do help reduce chance wobbles, which is a different problem.

Reports may also say a gap is "statistically significant" or show "p < 0.05". A later chapter explains these. For now: they are calculations about whether luck could plausibly produce such a result. They **do not check whether your groups would have matched**, and they do not certify that a claim is true.

#### Boundary conditions: even a coin flip can fail

| What goes wrong | Why the comparison weakens |
| --- | --- |
| Very small groups | Luck can put most of the keen students on one side |
| Many quit one group | Those left may no longer match those left in the other |
| People switch sides | Choice starts shaping who actually gets the treatment |
| People know their group and rate their own outcome | Expectations can change what they report or do |
| Result applied to very different people | A fair test on adults may not tell you about children |

Observing is not automatically worthless either. If a public lottery hands out places in a programme, you can simply watch winners and losers, and the comparison may be quite believable.

---

### Contrasting Cases

| Study | What settled the groups? | Stand-in verdict |
| --- | --- | --- |
| **A. Website test** (often called an "A/B test"): a coin flip shows each visitor the old or new button | A blind rule (intervening) | **Believable.** Visitor types should be similar on both sides |
| **B. Tutoring lottery:** 200 applicants, 100 places drawn by lot | A blind rule | **Believable** for applicants, if few drop out or switch |
| **C. Non-example:** people who installed a fitness app versus people who did not | Own choice (observing) | **Doubtful.** Installers may already be keener on exercise |
| **D. Non-example:** cold sufferers before the drops versus the same people a week later | The passage of time | **Fails.** Colds tend to improve with time anyway |

A believable comparison does not settle everything. Suppose in Case A that 60 of 1,000 visitors buy with the new button and 50 of 1,000 with the old. That is 6% versus 5%: a gap of 1 percentage point, or 20% more in relative terms. The groups were formed fairly, but a gap this small with these numbers could easily be luck.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why is a comparison group needed, and what must be true for it to do its job?

> [!check]- Answer & Why  
> The treated group's untreated outcome can never be seen, so another group fills in for it. It does the job only if, had the treatment done nothing, the two groups would have ended up about the same. Otherwise the visible gap includes a difference that was there anyway.

> [!question] 2. Discrimination  
> A clinic tests a new exercise plan for knee pain. Which comparison is most believable?  
> (a) Patients who turned the plan down.  
> (b) The clinic's patients from five years ago.  
> (c) Willing patients who, by drawing names, were not given the plan yet.

> [!check]- Answer & Why  
> **(c).** All were willing, and a blind draw split them. In (a), people who refuse may differ in pain level or motivation. In (b), patients, care and record-keeping may all have changed.

> [!question] 3. Novel transfer  
> A shop invites users to try a new design. Of 100,000 who opt in, 40,000 buy something that month. Of 400,000 who do not, 100,000 buy. The headline says: **"New design lifts buying by 60%, proven on half a million users!"** Judge it.

> [!check]- Answer & Why  
> The rates are 40% and 25%: a 15-point gap, and 40 is 60% more than 25. The arithmetic is right, but **the causal claim does not hold up on this evidence**. Users chose their group (observing). Eager shoppers may be more likely to try new features and would buy more under either design. The huge size does not remove that difference. A better test shows the design to a coin-flip half of users. If the coin is flipped only among volunteers, the result speaks to people like those volunteers.

> [!question] 4. Spiral link: "of those who…"
>
|  | Recovered | Did not | Total |
| --- | --- | --- | --- |
| Took drops | 90 | 10 | 100 |
| No drops | 270 | 30 | 300 |
>
> A critic says: "Of those who recovered, only 25% took the drops, so the drops are useless." Check the number, then the reasoning.

> [!check]- Answer & Why  
> The number is right: $90 \div (90 + 270) = 25\%$. The reasoning is not. That share is low partly because only a quarter of all 400 people took drops. To compare outcomes, divide **along the treatment groups**: of those who took drops, 90% recovered; of those who did not, 90% recovered. The visible gap is zero. Whether that reflects no effect still depends on the stand-in test.

---

### Retention Anchors

**Primitives**

- **Comparison (control) group:** the substitute for the treated group's unseen untreated outcome.
- **Stand-in test:** would the groups have matched anyway?
- **Observing:** you record who got what. **Intervening:** a test sets who gets what.

**Cause-and-effect links**

- People sorted by something tied to the outcome → the visible gap mixes the effect with an "anyway" difference.
- A rule blind to the people, applied to large groups → the groups tend to match.
- More participants → smaller chance wobbles, but the same built-in tilt.

**Refuted misconceptions**

- "90% recovered, so it works." Compared with what?
- "They were untreated, so it's fair." Would they have matched?
- "They go together, so one causes the other." Not without a believable stand-in.
- "It's huge, so it's right." Size cannot repair how groups were formed.

**Next:** Arrow Sketches, a way to draw what nudges what.
