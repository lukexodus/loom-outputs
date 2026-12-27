## 'I Took It and Got Better': The Road Not Taken

### Advance Organizer

**Where you are:** Chapter 1, *What a Causal Claim Promises*. You have sorted claims into three kinds. Now you look inside the third kind.

- **Refresher on claims:** a descriptive claim says what is, a predictive claim says what to expect, and a causal claim says what would change if something were done differently.
- **Refresher on averages:** an average turns many numbers into one, hides the spread around it, and tends to be steadier for larger groups.

**The problem this solves:** ads, friends and headlines say "I did X, then Y got better, so X works." To judge that, you need to know exactly what "X works" promises.

**Three new ideas:** the counterfactual, the individual effect and the average causal effect.

> [!question] Entry Prediction  
> Mia has a sore throat on Monday. She takes a new syrup. By Thursday she feels fine. She says, "That syrup works."
>
> Which is best supported: **(a)** the syrup helped her, **(b)** it did nothing, or **(c)** her story cannot settle it? Say what fact you would need.

> [!check]- Answer & Why  
> **(c).** You would need to know how Mia's Thursday would have gone if she had *not* taken the syrup, with everything else at the start the same. Her story doesn't contain that. Note that (b) also goes too far: "not shown to work" differs from "shown not to work."

### Intuition to Formalism

#### Concrete: one Monday, two roads

On Monday, Mia could take the syrup or leave it. She takes it. That road now happens, and you can record every step of it. The other road never happens.

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![A forked path. The walked branch, taking syrup, ends with a well person on Thursday. The faint untaken branch ends in fog with a question mark. A dashed bracket marks the gap between the two endings.](Attachments/ch01_it02_v1.jpg)
*The effect for Mia is the gap between two endpoints, and only one endpoint is ever seen.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

**How the picture maps:** the fork is the choice, the solid branch is what happened, the faint branch is what would have happened otherwise, and the bracket is what the syrup did.

**Where the picture breaks:** on a real path you can walk back and try the other branch. Mia cannot get Monday back. Also, the bracket does not promise a gap: both roads might end the same way.

#### Representational: three hidden truths, one story

Suppose an all-knowing observer could see both roads. Here are three possible versions of Mia.

| Hidden version | Days to recover **with** syrup | Days to recover **without** | What the syrup did | What Mia says |
| --- | --- | --- | --- | --- |
| A | 3 | 6 | Saved 3 days | "I took it and was fine in 3 days." |
| B | 3 | 3 | Nothing | "I took it and was fine in 3 days." |
| C | 3 | 2 | **Cost** 1 day | "I took it and was fine in 3 days." |

The last column never changes. Her honest story fits a syrup that helps, does nothing, or slows recovery.

#### Abstract: the rule

A **counterfactual** is what would have happened otherwise: the outcome (the result you care about) for the *same* person at the *same* time, had one thing been done differently.

The **individual effect** is the gap between the two roads for one person:

$$
\text{effect} = \text{days with syrup} - \text{days without syrup}
$$

A negative result means fewer days sick. For Mia you have:

$$
\text{effect} = 3 - \text{(unknown)}
$$

That is one equation with two unknowns, the effect and the missing number. Rearranging cannot solve it. **The individual effect is never directly seen.**

#### From one person to the average

Now give the all-knowing observer five people.

| Person | With syrup (days) | Without (days) | Individual effect |
| --- | --- | --- | --- |
| Mia | 3 | 6 | −3 |
| Ben | 4 | 4 | 0 |
| Carla | 5 | 4 | +1 |
| Dino | 2 | 6 | −4 |
| Ella | 6 | 10 | −4 |
| **Average** | **4** | **6** | **−2** |

The **average causal effect** is the average of all the individual effects: here, $-10 \div 5 = -2$ days. You get the same number from the column averages, $4 - 6 = -2$.

It compares **the same five people** in two worlds: all of them take it, or none of them do. It does *not* say everyone saves 2 days. Ben gains nothing, and Carla does worse.

In real life, if all five take the syrup, the "without" column is five question marks. Averages can sometimes be *estimated* with a suitable study design, but testimonials alone don't do it.

### First-Principles Mechanism & Misconceptions

#### Why one person reveals only one road

Taking the syrup and not taking it, at the same moment, exclude each other. Choosing one means the other outcome is never produced, so there is nothing to record. Better instruments don't help.

- **Trying again next month** gives a different cold at a different time.
- **Asking Mia's twin** gives a different person's road.
- **Using how Mia felt on Monday** gives her starting point, not where the no-syrup road would have ended on Thursday.

That last one matters most. **A before-and-after change is not automatically the effect.** Colds often clear up with nothing done at all.

#### Boundary: when is a guess about the other road convincing?

You flip a switch in a dark room and the light comes on. You can be very confident the room would have stayed dark otherwise, because dark rooms with untouched switches tend to stay dark. "Before" is then a good guess for the unwalked road.

A sore throat, a pain level or a test score can change on its own. There, "before" is a weak guess. Either way, it is a guess backed by reasons, not an observation.

#### Worked example

**Claim:** "Jay turned on study reminders and his quiz score rose from 60 to 75. Reminders added 15 points."

| Step | Answer | Why this step |
| --- | --- | --- |
| 1. Who? | Jay, this month | An effect belongs to someone at some time. |
| 2. Which two worlds? | Reminders on vs. reminders off | "Added" says something would differ without them. |
| 3. Which outcome? | This month's quiz score | Both roads must be measured the same way. |
| 4. What is seen? | 75 | Jay walked the "on" road. |
| 5. What is missing? | His score this month with reminders off | That road never happened. |
| 6. What follows? | Effect = 75 − unknown | 60 is last month's score, not the missing one. |

**Verdict:** the 15-point rise may be real, but the story does not show that reminders caused 15 points of it. If Jay would have scored 72 anyway, the effect is 3 points.

#### Faded example: your turn

> [!question] Fill in the missing steps  
> Lito rates his knee pain 8 out of 10. He uses a cream for two weeks and then rates it 3. An ad says, "The cream removed 5 points of pain."
>
> 1. Who? *Lito, over these two weeks.*
> 2. Which outcome? *Pain rating at the end of two weeks.*
> 3. Which two worlds? ______
> 4. What is seen, and what is missing? ______
> 5. If an all-knowing observer said his rating without the cream would have been 4, what is the effect? ______

> [!check]- Answer & Why  
> 3. Lito uses the cream vs. the same Lito, same two weeks, does not.  
> 4. Seen: 3, with the cream. Missing: the rating after two weeks without it.  
> 5. $3 - 4 = -1$. The cream lowered his pain by 1 point, not 5. The other 4 points of the drop would have happened anyway. The starting 8 never enters the subtraction.

#### Misconception: "Getting better after taking something shows it worked"

> [!question] Predict  
> A website displays 2,000 honest reviews: "I took QuickWell and felt better within a week." Does the large number show that QuickWell works?

> [!check]- Answer & Why  
> **Refute:** no. You now have 2,000 walked roads and still none of the matching unwalked ones. If all 2,000 would have felt better within a week anyway, you would see exactly these reviews with an effect of zero.
>
> **Repair:** ask, "How would these same people have done without it?" More reviews can make it clearer that people who take it *often feel better*. That is a description. It does not fill in the missing road, however large the pile grows.

Here is the same point with all-knowing numbers for 1,000 people:

| World | Better within a week |
| --- | --- |
| All 1,000 take QuickWell | 700 |
| The same 1,000 take nothing | 650 |

The average causal effect is $70\% - 65\% = 5$ **percentage points**. So 700 people could truthfully say "I took it and got better," while the net gain is only 50 recoveries. The 50 is a *net* figure: more than 50 might be helped if some others are harmed.

#### A related trap: "They go together, so one causes the other"

Suppose people who take a vitamin report fewer colds than people who don't. That is an **association**, and it looks at *different people*, each on the road they walked. The causal claim asks about the *same people* on both roads. The association alone does not tell you that answer.

### Contrasting Cases

| Statement | Kind | What it compares or reports |
| --- | --- | --- |
| "The syrup shortened Mia's cold." | Causal, one person | Mia with syrup vs. the same Mia without |
| "Reminders raise these students' average study time." | Causal, average | All these students with reminders vs. the same students without |
| "The new checkout button increased this week's sales." | Causal, different setting | This week's visitors seeing the new button vs. the same visitors, same week, seeing the old one |
| **Non-example:** "30 of 40 syrup users recovered within a week." | Descriptive | Reports what happened; needs no unwalked road |

The first and last rows can both mention syrup and recovery. The difference is the promise. "Shortened" promises that something would have gone differently otherwise. "30 of 40 recovered" promises only a count.

### Exit Check

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why can't Mia's individual effect be measured, even with perfect record-keeping?

> [!check]- Answer & Why  
> The effect needs her outcome with the syrup *and* without it, for the same time. Doing one rules out doing the other, so one outcome is never produced. The limit is not poor measurement.

> [!question] 2. Discrimination  
> Which of these is a causal claim? Name its two worlds.  
> (i) "Most people who drink ginger tea for a cold recover within 10 days."  
> (ii) "Ginger tea makes colds end sooner."

> [!check]- Answer & Why  
> **(ii).** The worlds are the same people with colds drinking ginger tea vs. not drinking it. "Makes" promises a difference between them. (i) only reports what happens to tea drinkers, and could be true even if the tea does nothing.

> [!question] 3. Average causal effect  
> An all-knowing observer lists days to recover (with, without): Ana (5, 9), Bo (3, 3), Cy (8, 7), Di (4, 13). Find the average causal effect. Does it describe everyone?

> [!check]- Answer & Why  
> Effects (with − without): −4, 0, +1, −9. The sum is −12, so the average is $-12 \div 4 = -3$ days. It does not describe everyone: Bo is unaffected and Cy is slowed. An average causal effect can hide very different individual effects.

> [!question] 4. Novel transfer  
> A farmer uses a new fertilizer. Her harvest goes from 40 sacks last season to 52 this season. A seller says, "Our fertilizer added 12 sacks." Could the true effect be smaller than 12? Could it be larger?

> [!check]- Answer & Why  
> Both are possible. The missing number is *this season's* harvest without the fertilizer. If it would have been 50, the effect is $52 - 50 = 2$ sacks. If it would have been 38 (say the weather turned bad), the effect is $52 - 38 = 14$ sacks. Last season's 40 is not that number.

> [!question] 5. Spiral link: three kinds of claim  
> Start from "Reminder users study more." Write it as a predictive claim and as a causal claim. Which one needs a counterfactual?

> [!check]- Answer & Why  
> **Predictive:** "If a student uses reminders, expect that student to study more than a non-user." **Causal:** "Turning reminders on would make a student study more than that same student would with them off." Only the causal claim needs the counterfactual. A prediction can be useful even if reminders change nothing, for example if keen students are the ones who tend to switch them on.

### Retention Anchors

**Core ideas**

- **Counterfactual:** what would have happened otherwise, to the same person at the same time.
- **Individual effect:** outcome with minus outcome without. It is never directly seen.
- **Average causal effect:** the average of those gaps, or equally, everyone-does minus no-one-does for the same group.

**Links to keep**

- Choose one road → the other road's outcome is never produced.
- One road missing → one person's story cannot reveal the effect.
- An average effect → says nothing certain about any one person.

**Beliefs to drop**

- "I got better after it, so it worked." You still need the other road.
- "Before-and-after shows the effect." *Before* is not *otherwise*.
- "Thousands of success stories settle it." They add walked roads only.
- "Things that go together must cause each other." Association alone does not compare the same people in two worlds.

**Next:** "90% Recovered!" sounds impressive. Compared to what?
