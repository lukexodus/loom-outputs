## Normal Wobble or Real Change?

### Advance Organizer

**Position:** Chapter 7 of 9, *Defects: From Escape to Prevention*, Unit 37 of 44.

**Refreshers**

- **Yield through many steps:** small defect rates at each step multiply into a much lower chance that an item passes every step correctly the first time.
- **Pictures of change over time:** a time-series graph shows level by height and change per step by steepness.

**Problem solved:** defect numbers move every day. You need to know whether a movement calls for investigating **that event**, changing **the whole process**, or doing nothing.

> [!question] Entry Prediction  
> A machine fills bags with a target of 500 g. Its output wobbles by a few grams for no single identifiable reason. After **every** bag, an operator moves the dial to cancel that bag's miss (3 g heavy, so turn down 3 g).
>
> Compared with leaving the dial alone, will the bag weights be **less spread**, **equally spread**, or **more spread**? Write down your reason.

> [!check]- Answer & Why  
> **More spread.** The wobble that made the last bag heavy does not carry over to the next bag. The dial change does carry over. The next bag therefore gets its own new wobble **plus** a correction aimed at a wobble that has already gone.

---

### Concrete-to-Abstract Model

#### 1. Concrete: the same wobbles, two policies

Each bag gets a random **wobble**: the combined effect of many small things such as grain size, vibration and air movement. Both policies below receive identical wobbles.

| Bag | Wobble (g) | Hands off: weight | Adjust: dial offset before fill | Adjust: weight |
| --- | --- | --- | --- | --- |
| 1 | +3 | 503 | 0 | 503 |
| 2 | −2 | 498 | −3 | 495 |
| 3 | +1 | 501 | +2 | 503 |
| 4 | −3 | 497 | −1 | 496 |
| 5 | +2 | 502 | +3 | 505 |
| 6 | 0 | 500 | −2 | 498 |
| 7 | −1 | 499 | 0 | 499 |
| 8 | +3 | 503 | +1 | 504 |
| **Range** |  | **497 to 503 = 6 g** |  | **495 to 505 = 10 g** |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" style="width:100%;height:auto">  
<title>Hands-off versus adjust-every-bag weights (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="14" fill="currentColor">Same wobbles, two policies (svg_diagram)</text>  
<line x1="60" y1="150" x2="610" y2="150" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" />  
<text x="50" y="62" text-anchor="end" font-size="12" fill="currentColor">505 g</text>  
<text x="50" y="154" text-anchor="end" font-size="12" fill="currentColor">500 g</text>  
<text x="50" y="246" text-anchor="end" font-size="12" fill="currentColor">495 g</text>  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="70,95 145,187 220,132 295,205 370,113 445,150 520,168 595,95" />  
<polyline fill="none" stroke="`#d9730d`" stroke-width="2.5" stroke-dasharray="7 4" points="70,95 145,242 220,95 295,223 370,58 445,187 520,168 595,77" />  
<text x="70" y="270" text-anchor="middle" font-size="12" fill="currentColor">Bag 1</text>  
<text x="595" y="270" text-anchor="middle" font-size="12" fill="currentColor">Bag 8</text>  
<line x1="180" y1="288" x2="215" y2="288" stroke="currentColor" stroke-width="2.5" />  
<text x="222" y="292" font-size="12" fill="currentColor">Hands off</text>  
<line x1="340" y1="288" x2="375" y2="288" stroke="`#d9730d`" stroke-width="2.5" stroke-dasharray="7 4" />  
<text x="382" y="292" font-size="12" fill="currentColor">Adjust every bag</text>  
</svg>

Some adjusted bags land close to target (bags 6 and 7), which can make the policy *feel* effective. Across all eight bags, the average miss rises from about 1.9 g to 3.4 g.

#### 2. Representational: why it happens

Let $w_t$ be the wobble on bag $t$, and $m_t$ its miss from 500 g. Full correction sets the next dial offset to exactly $-w_t$, so:

$$
m_{t+1} = w_{t+1} - w_t
$$

Every adjusted miss contains **two** wobbles. If each wobble lies between −3 and +3 g:

| Policy | Possible miss | Width |
| --- | --- | --- |
| Hands off | −3 to +3 g | 6 g |
| Full correction | −6 to +6 g | 12 g |

The possible range doubles. For independent wobbles, the usual statistical measure of spread (standard deviation, a kind of typical miss) grows by about 1.41 times.

**Two earlier ideas apply:**

- **Slow shower:** correcting from old information misses the present condition. Here the correction targets a wobble that no longer exists.
- **Same average, longer line:** an on-target average can hide harmful spread. More bags fall outside acceptable weight, and any rework arrives less evenly.

> [!check]- Faded step: bags 9 and 10  
> **Try first.** After bag 8 weighs 504 g, the adjusting operator corrects again. The next wobbles are −2 g and +3 g. Find both weights under both policies.
>
> **Answer & Why**
>
> - Hands off: 498 g and 503 g.
> - Adjusted: bag 9 is $500 + (-2 - 3) = 495$ g. Bag 10 is $500 + (3 - (-2)) = 505$ g.
>
> Wobbles that change direction turn the previous correction into an added error.

#### 3. Abstract: the invariant

| New term | Meaning | Response |
| --- | --- | --- |
| **Run chart** | A measure plotted in time order with its median drawn across it | Look for patterns |
| **Common-cause variation** | Wobble produced by the everyday mix of influences built into the process | To improve it, change the process |
| **Special-cause variation** | A change from something outside that everyday mix | Find what happened at that time |
| **Tampering** | Adjusting a steady process in response to individual common-cause readings | Stop |

A **signal** is a pattern that would be unlikely from everyday wobble alone. This unit uses three common run-chart rules:

| Signal | Rule |
| --- | --- |
| **Shift** | 6 or more consecutive points on one side of the median. Skip points exactly on it; they neither count nor break the sequence. |
| **Trend** | 5 or more consecutive points all rising, or all falling. Count equal neighbors once. |
| **Striking point** | One value blatantly unlike the rest. This is a judgment call. |

For a steady process with independent readings, a particular set of 6 non-median points has about a $2 \times (1/2)^6 = 1/32$ chance of all landing on one side. That is uncommon, but not impossible.

```mermaid
flowchart TD
    A["Plot in time order and draw the median"] --> B{"Shift, trend or striking point?"}
    B -- "Yes" --> C["Special cause: investigate that time"]
    C --> D["Remove a harmful cause or keep a helpful one"]
    D --> H["Keep plotting"]
    B -- "No" --> E{"Is the usual level good enough?"}
    E -- "No" --> F["Redesign the process for every item"]
    E -- "Yes" --> G["Do not adjust to single points"]
    F --> H
    G --> H
```

**Steady does not mean good.** A process can produce too many defects very consistently.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the day 7 spike

A packing desk labels about 200 parcels daily. The goal is no more than 2 mislabeled parcels per day (1%).

| Day | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Mislabeled | 7 | 5 | 6 | 9 | 8 | 4 | **11** | 6 | 5 | 7 | 8 | 6 | 9 | 5 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 285" role="img" style="width:100%;height:auto">  
<title>Run chart of mislabeled parcels (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="14" fill="currentColor">Mislabeled parcels per day (svg_diagram)</text>  
<line x1="45" y1="250" x2="620" y2="250" stroke="currentColor" stroke-width="1" />  
<line x1="45" y1="40" x2="45" y2="250" stroke="currentColor" stroke-width="1" />  
<text x="38" y="254" text-anchor="end" font-size="12" fill="currentColor">0</text>  
<text x="38" y="179" text-anchor="end" font-size="12" fill="currentColor">5</text>  
<text x="38" y="104" text-anchor="end" font-size="12" fill="currentColor">10</text>  
<line x1="45" y1="152.5" x2="620" y2="152.5" stroke="`#d9730d`" stroke-width="2" stroke-dasharray="7 4" />  
<text x="618" y="145" text-anchor="end" font-size="12" fill="currentColor">median 6.5</text>  
<polyline fill="none" stroke="currentColor" stroke-width="2.5" points="60,145 102,175 144,160 186,115 228,130 270,190 312,85 354,160 396,175 438,145 480,130 522,160 564,115 606,175" />  
<circle cx="312" cy="85" r="5" fill="currentColor" />  
<text x="312" y="74" text-anchor="middle" font-size="12" fill="currentColor">day 7: 11</text>  
<text x="60" y="270" text-anchor="middle" font-size="12" fill="currentColor">Day 1</text>  
<text x="606" y="270" text-anchor="middle" font-size="12" fill="currentColor">Day 14</text>  
</svg>

| Step | Result | Why this step |
| --- | --- | --- |
| 1. Check comparability | About 200 parcels daily | If volume varied much, plot the percentage so busy days do not look worse merely for being busy. |
| 2. Find the median | Middle two sorted values are 6 and 7, so 6.5 | One extreme day has little pull on a median. |
| 3. Check for a shift | Longest one-side sequence is 2 | No sustained change in level. |
| 4. Check for a trend | Longest rise or fall covers 3 points | No sustained movement. |
| 5. Check striking points | 11 is highest, but close enough to the other highs of 9 | Highest is not automatically unusual: every chart has a highest point. |
| 6. Judge the level | Median 6.5 is 3.25%, above the 1% goal | The process is steady but not good enough. |

**Decision:** redesign how labeling is done. For example, if labels are picked from a pre-printed stack, try printing each one at the bench when its parcel is scanned. Then keep plotting against the old median. A shift of 6 or more points below it would be evidence of a real change. Special causes can be helpful.

> [!check]- Faded step: a later two weeks  
> **Try first.** Daily counts are **6, 4, 7, 5, 8, 4, 6, 5, 9, 10, 8, 11, 9, 10**. Daily volume is unchanged and the median is 7.5. Identify any signal, when it starts and what to do.
>
> **Answer & Why**  
> Days 9 to 14 are six consecutive points above 7.5: a **shift**. The individual values go up and down, so this is not a trend.
>
> Investigate what became different around day 9, such as label stock, software, order mix or working method. One higher day could be wobble. A sustained group is evidence that the level changed. The chart shows **when to look**, not **what caused it**.

#### Misconception repair

**"Every spike has its own cause to chase."**  
Every reading has physical causes, but not necessarily a *special* one. Day 7 may simply be a day when several ordinary influences lined up. If you search that day, you will find something that happened, because something always does. Changing the process around that coincidence, or blaming whoever was on shift, leaves the everyday level untouched and may add new variation.

**"Correcting after each bad reading reduces variation."**  
When wobbles are independent and the process is steady, correcting the last miss widens the spread. Smaller, partial corrections widen it less, but still widen it. Adjustment can be appropriate when the error **persists**, such as a tool that steadily drifts or a setting that has actually moved. Establish that pattern first.

---

### Exit Check (Production & Transfer)

> [!question] A. Explain the mechanism  
> A supervisor says, "Fixing each miss immediately must be better than waiting. Delay is bad." Explain causally why this fails for a steady process with independent wobble.

> [!check]- Answer & Why  
> The last miss came from a wobble that will not carry into the next item. The correction, however, remains in the setting and affects the next item. That item receives a new wobble minus the old one, so two sources of variation combine.
>
> Acting quickly does not help when the thing being corrected has already disappeared.

> [!question] B. Apply it to a help desk  
> The percentage of support tickets reopened each week, with similar ticket volume, is:
>
> **4, 6, 5, 3, 5, 4, 31, 5, 6, 4, 3, 5**
>
> The goal is below 2%. The manager proposes adding an approval step after any week above 5%, and removing it after any week below 5%.
>
> What should be investigated, what should be redesigned, and what should happen to the proposal?

> [!check]- Answer & Why
>
> - **Median:** 5%. The average is 6.75%, pulled above 11 of the 12 weeks by one value.
> - **Investigate week 7:** 31% is a striking point. Find what was different then, such as a release, outage or change in how tickets were recorded.
> - **Redesign the usual process:** the other weeks range from 3% to 6% and show no shift or trend. Their level still misses the goal. Removing week 7's cause alone would not be expected to fix it.
> - **Reject the toggle rule:** it changes the process in response to single readings, including ordinary wobble. That is tampering, and it also makes later readings harder to interpret. The approval step could also become a waiting line.

---

### Retention Anchors

**Core primitives**

- **Run chart:** time order plus median.
- **Common cause:** the process's usual wobble.
- **Special cause:** a distinct change, harmful or helpful.
- **Tampering:** treating usual wobble as a special event.

**Causal edges**

- Signal → investigate that period.
- No signal + poor level → change the process.
- No signal + acceptable level → do not react to individual points.
- Full correction of independent wobble → old wobble enters the next result → wider spread.

**Boundary conditions**

- Use at least about 10 points; more gives a better picture.
- Rule thresholds are conventions and differ among references.
- A signal can be a false alarm, especially on long charts. No signal does not prove nothing changed.
- A signal does not identify its cause.
- When testing a change, extend the earlier median forward instead of immediately recalculating it.
- A serious defect still needs containment (protecting the customer from the bad item), even if its frequency is ordinary wobble. Fixing that item is different from adjusting the process.
