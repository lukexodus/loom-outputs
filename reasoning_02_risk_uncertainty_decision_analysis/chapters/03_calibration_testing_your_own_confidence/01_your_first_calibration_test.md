## Your First Calibration Test

### Advance Organizer

**Where you are:** This is the start of Chapter 3. So far you have built decision trees, found break-even probabilities and flip points, and seen how an all-in bet can end in ruin. Each of those used probabilities as inputs. Now you test the inputs that come from your own head.

**What you bring:**

- A probability is a share of futures: "70%" means that in 70 of 100 possible futures, the thing happens.
- A list, a loop and a tally counter let a computer keep score across many cases.

**The problem this solves:** A memo says, "We are 90% confident the client will renew." The decision depends on that 90%. How would anyone find out whether this author's "90%" means what it says?

> [!question] Entry Prediction  
> Priya writes **95%** beside every forecast she makes. Marco writes **70%** beside every one of his. Each has made ten forecasts, and all ten results are now known.
>
> Who was right more often: Priya, Marco, or is it impossible to tell? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **It is impossible to tell from what you were given.** The 95% and 70% were written before the results. They describe how sure each person was, and contain no information about what then happened. To know who was right more often, you have to count the results.

---

### Concrete-to-Abstract Model

#### Step 1: Turn a hunch into something that can be marked

Start with a sentence you might hear at work: *"The new supplier should come through soon."*

No one can ever show this to be wrong. A late, small or faulty delivery could still be argued to count. Compare it with this version:

| Part | What to write |
| --- | --- |
| **Claim** (something observable) | The new supplier delivers at least 500 units that pass inspection |
| **Deadline** | By 31 March 2027 |
| **Judge** (who or what settles it) | The warehouse receiving log |
| **Confidence level** | 80% |

The first three parts make it a **resolvable forecast**: after the deadline, a stranger could mark it true or false without asking what you meant.

The **confidence level** is the probability you give your own claim, written *before* the result is known. It is a degree of belief stated as a number. In this unit, always back the side you think is more probable, so confidence runs from 50% (a coin flip) to 100% (certain). If you think a shipment has only a 30% chance of arriving, write "It will **not** arrive: 70%."

#### Step 2: Open the record

Here is what happened to Priya and Marco.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![Two panels. Priya's confidence dial is near maximum, but her ten result tiles include four crosses. Marco's dial is set lower, and his seven ticks out of ten match it.](Attachments/ch03_it01_v1.jpg)
*Compare each dial with the wall beneath it. Exact counts are in the table below.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

The **hit rate** is the share of resolved forecasts that came true:

$$
\text{hit rate} = \frac{\text{hits}}{\text{resolved forecasts}}
$$

| Forecaster | Confidence on each | Hits promised out of 10 | Actual hits | Hit rate |
| --- | --- | --- | --- | --- |
| Priya | 95% | 9.5 | 6 | 60% |
| Marco | 70% | 7 | 7 | 70% |

"Hits promised" is an expected value. Count 1 for a hit and 0 for a miss. A forecast at 95% is then worth $0.95 \times 1 + 0.05 \times 0 = 0.95$ hits, and ten of them are worth 9.5.

Marco was right more often, and his number described his record. Priya sounded surer and was right less often.

#### Step 3: The structure

```mermaid
flowchart TD
    A["Vague hunch"] --> B["Add claim, deadline, judge"]
    B --> C["Write confidence before the result"]
    C --> D["Deadline passes"]
    D --> E["Judge marks hit or miss"]
    E --> F["Collect many resolved forecasts"]
    F --> G["Hit rate"]
    F --> H["Average stated confidence"]
    G --> I{"Compare"}
    H --> I
    I --> J["Adjust how you state the next forecast"]
    J --> C
```

**The invariant:** *confidence is written before; accuracy is counted after.* **Calibration** is how well the two match.

This extends "share of futures." You cannot replay one quarter 100 times to check one "80%". You can collect many different forecasts and see what share of them came true.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: scoring a team's log

All deadlines below have passed.

| # | Forecast (shortened) | Confidence | Result |
| --- | --- | --- | --- |
| 1 | Vendor contract signed by the 15th | 90% | Hit |
| 2 | At least 200 beta sign-ups by month end | 80% | Miss |
| 3 | App approved by the store by 1 March | 70% | Hit |
| 4 | Two engineers hired by 1 April | 60% | Miss |
| 5 | Under 50 support tickets in launch week | 90% | Hit |
| 6 | Customers will love the new design | 90% | "Seems so" |

1. **Remove what cannot be marked.** Forecast 6 has no observable claim, deadline or judge. *Why:* if you decide afterwards what "love" meant, you can tilt the mark in your own favour.
2. **Add up the confidence levels.** $0.9 + 0.8 + 0.7 + 0.6 + 0.9 = 3.9$ promised hits. The average confidence is $3.9 / 5 = 78\%$. *Why:* this is what the team claimed about itself.
3. **Count the hits.** There are 3, so the hit rate is $3/5 = 60\%$. *Why:* this is what happened.
4. **Compare.** The team claimed 78% and delivered 60%. In this log it was surer than its results supported. Five forecasts is a very short record, so treat this as a first clue, not a verdict.

Notice what step 4 does *not* say. It does not say forecast 2 was a bad forecast. An 80% claim leaves room for 20 futures in 100 where it fails. As with decision quality and outcome quality, one result cannot settle it.

The same scoring in code:

```python
def score(log):                      # log: list of (confidence, hit) pairs
    hits = 0
    promised = 0
    for confidence, hit in log:
        hits = hits + hit            # 1 means true, 0 means false
        promised = promised + confidence
    print("hit rate:", round(hits / len(log), 2))
    print("average confidence:", round(promised / len(log), 2))

score([(0.9, 1), (0.8, 0), (0.7, 1), (0.6, 0), (0.9, 1)])
# hit rate: 0.6
# average confidence: 0.78
```

#### Faded example: you finish it

> [!question] Complete steps 2 to 4
>
| Forecast | Confidence | Result |
| --- | --- | --- |
| A: Audit closed by 1 May | 80% | Hit |
| B: Server move done by 10 May | 80% | Hit |
| C: Permit granted by 1 June | 90% | Miss |
| D: Sales above last June's figure | 60% | Hit |
| E: Part arrives by 15 June | 100% | Miss |
| F: Training finished by 30 June | 70% | Hit |
| G: Morale will improve soon | 80% | Unclear |
>
> **Step 1 (done):** G is removed because it cannot be marked.  
> **Step 2:** Promised hits and average confidence?  
> **Step 3:** Hit rate?  
> **Step 4:** What can you conclude, and what is special about E?

> [!check]- Answer & Why  
> **Step 2:** $0.8+0.8+0.9+0.6+1.0+0.7 = 4.8$ promised hits, an average of $4.8/6 = 80\%$.
>
> **Step 3:** $4/6 \approx 67\%$.
>
> **Step 4:** The record fell short of the stated confidence, though six forecasts is only a first clue. E is special because 100% leaves **no** futures in which the part is late. A single miss shows that this "certain" was wrong. A miss at 80% or 90% does not show that on its own.

#### Now take your own test

These are facts that are already settled, so you get feedback at once. In a text file, write **True** or **False** for each, plus a confidence of 50, 60, 70, 80, 90 or 100%. Do not look anything up.

> [!question] Ten statements
>
> 1. The Pacific Ocean covers more area than all of Earth's land combined.
> 2. The summit of Mount Everest is more than 9,000 metres above sea level.
> 3. Sunlight reaches Earth in under 10 minutes.
> 4. Old window panes are thicker at the bottom because glass flows at room temperature.
> 5. Australia is wider, east to west, than the Moon is across.
> 6. Sound travels faster in water than in air.
> 7. The Great Wall of China is easily seen with the naked eye from the Moon.
> 8. The surface of Venus is hotter on average than the surface of Mercury.
> 9. Africa has more countries than Asia.
> 10. The deepest point of the Atlantic is deeper than the deepest point of the Pacific.

> [!check]- Answer & Why
>
| # | Answer | Why |
| --- | --- | --- |
| 1 | True | About 165 million km² of ocean against about 149 million km² of land |
| 2 | False | It is about 8,849 m |
| 3 | True | It takes about 8 minutes 20 seconds |
| 4 | False | Glass does not noticeably flow at room temperature; old manufacturing made uneven panes |
| 5 | True | About 4,000 km against about 3,470 km |
| 6 | True | Roughly four times faster |
| 7 | False | The wall is far too narrow to pick out at that distance |
| 8 | True | Venus's thick atmosphere traps heat |
| 9 | True | Africa has 54 UN member states; Asia has fewer than 50 |
| 10 | False | The Pacific reaches about 11 km, the Atlantic about 8.4 km |
>
> **Score it:** hit rate = your hits ÷ 10. Average confidence = the sum of your ten confidence levels ÷ 10.
>
> - Hit rate **below** average confidence: you claimed more sureness than you delivered.
> - Hit rate **above** it: you claimed less than you delivered.
> - The two **close**: your numbers described this set of answers well.
>
> This is a short general-knowledge test. It does not show how well you forecast at work.

#### Misconception repair

**"Higher confidence means higher accuracy."** It can, but nothing guarantees it, as Priya shows. In a 1965 study by Stuart Oskamp, psychologists and students answered questions about a real case as they were given more and more of its history. Their average confidence rose from about 33% to about 53%, while their accuracy stayed below 30%. More material made them surer without making them much more correct.

**"Feeling certain is evidence of being right."** The feeling exists before the result does, so it cannot contain the result. A detailed, tidy story can make you feel sure whether or not it is true. Your certainty may carry useful information, but you learn how much only by checking it against a record.

The repair is **not** to write low numbers on everything. A person who says 60% and is right 95% of the time has also described themselves badly.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says: "I don't need to write my forecasts down. I remember how sure I was, and I was sure about the ones that mattered." Explain why this cannot test their confidence.

> [!check]- Answer & Why  
> A test needs a number fixed **before** the result and a mark made by a rule fixed before the result. Memory supplies neither. After learning what happened, people tend to recall having expected it more than they did. Picking only "the ones that mattered" also lets them choose which forecasts count, so the hit rate can be made to look like almost anything.

> [!question] 2. Apply it to a memo  
> A memo reads: *"We are 90% confident the client will renew. Hire four people now."*
>
| Choice | Client renews | Client does not renew |
| --- | --- | --- |
| Hire now | +$300,000 | −$900,000 |
| Do not hire | $0 | $0 |
>
> The author has 20 earlier resolved forecasts, each stated at 90%. Of these, 13 came true.
>
> (a) Rewrite the claim so it is resolvable.  
> (b) Compare the author's confidence with the record.  
> (c) Find the break-even probability, and say what the record means for the decision.

> [!check]- Answer & Why  
> **(a)** One good version: "By 30 June 2027, the client signs a renewal of at least 12 months, as shown in the legal team's contract file." The deadline and terms are chosen for illustration; a real memo must state the ones the hiring decision depends on.
>
> **(b)** 90% on 20 forecasts promises 18 hits. There were 13, a hit rate of 65%.
>
> **(c)** Let $p$ be the chance of renewal. Break-even is where
>
> $$
> 300{,}000p - 900{,}000(1-p) = 0 \quad\Rightarrow\quad p = 0.75
> $$
>
> At $p = 0.90$, the expected value of hiring is +$180,000. At $p = 0.65$, it is −$120,000. The flip point lies between the stated confidence and the past hit rate, so **the decision depends on whether you can trust the 90%**.
>
> The record does not prove that this renewal has a 65% chance. It does give a solid reason not to hire on the author's "90%" alone. Sensible next steps are to seek firmer evidence from the client, or to hire in stages. If a $900,000 loss would ruin the firm, a positive expected value would not be enough even at 90%.

---

### Retention Anchors

**Core primitives**

- **Resolvable forecast:** observable claim + deadline + judge.
- **Confidence level:** your probability for the claim, written before the result.
- **Hit rate:** hits ÷ resolved forecasts.

**Causal edges**

- Vague wording → no agreed mark → no test of your confidence.
- Number written before the result → hindsight cannot rewrite it → an honest comparison.
- Stated confidence well above hit rate → decisions that lean on that number need a sensitivity check.

**Boundary conditions**

- One miss below 100% does not show that a confidence level was wrong.
- A short record is a clue, not a verdict.
- A record on one kind of question may not carry over to another.
- A well-matched record does not make an all-in bet safe. One miss can still mean ruin.

Keep your ten-statement sheet. The next unit, **Calibration Tables**, shows how to get more out of records like it.
