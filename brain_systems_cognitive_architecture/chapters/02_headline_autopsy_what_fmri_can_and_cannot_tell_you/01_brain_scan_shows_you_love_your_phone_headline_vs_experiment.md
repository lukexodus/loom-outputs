## 'Brain Scan Shows You Love Your Phone': Headline vs. Experiment

### Advance Organizer

**Where you are.** Chapter 1 used brain damage to ask what happens when a part is *lost*. This chapter turns to scans of brains that are working, and to the headlines written about them.

**Two refreshers:**

- **Fair tests:** if two situations differ in only one way, a difference in the result can be traced to that one thing.
- **"Brain center" claims:** evidence may show that a region is *involved*, *necessary* or *sufficient*, and these are claims of very different strength.

**The problem this unit solves.** A headline shows a brain with a bright orange spot and says *"You love your phone!"* You will learn to work out what was actually done to produce that spot.

> [!question] Entry Prediction  
> A brain picture shows one orange spot, and everything else is gray. What were the gray areas doing during the scan? Commit to one answer.
>
> - (a) Nothing; they were resting.
> - (b) Less than the orange spot.
> - (c) You cannot tell from the color. Some may have been working very hard.

> [!check]- Answer & Why  
> **(c).** The color usually marks a *difference between two situations*. An area that worked hard in both situations has little or no difference, so it stays gray. The rest of this unit shows how that happens.

### Concrete-to-Abstract Model

#### The concrete case

The study below is invented for teaching, with simplified numbers.

A volunteer lies in an **fMRI** (functional magnetic resonance imaging) scanner. This machine takes repeated pictures of the brain and picks up an **indirect signal linked to brain activity**. It does not count spikes.

The volunteer sees two kinds of picture, many times each, in shuffled order:

- **Task:** pictures of their own phone.
- **Control:** pictures of other everyday objects, such as a stapler or a mug.

For each small spot in the brain, the researchers then:

1. **Average** the signal over all the phone trials, which reduces measurement noise.
2. **Average** the signal over all the control trials.
3. **Subtract** the control average from the phone average.
4. **Color** the spot only if the difference passes a chosen **cutoff**, a minimum needed to count.

Step 3 is the **task-minus-control contrast**: the signal in one condition minus the signal in the other, worked out spot by spot. The finished picture, with color painted by a computer onto the passing spots, is an **activation map**.

#### The structure

```mermaid
flowchart TD
    T["Task: see own phone"] --> A1["Average the task trials, spot by spot"]
    C["Control: see other objects"] --> A2["Average the control trials, spot by spot"]
    A1 --> S["Subtract: task minus control"]
    A2 --> S
    S --> Q{"Difference passes the cutoff?"}
    Q -- Yes --> P["Paint the spot"]
    Q -- No --> G["Leave it uncolored"]
    P --> M["Activation map"]
    G --> M
    M -. "claim-measurement gap" .-> H["Headline: You love your phone"]
```

The dotted arrow marks the **claim-measurement gap**: the distance between what a claim *says* and what the study actually *measured*. Here, the study measured a signal difference between two sets of pictures. The word "love" appears nowhere in the procedure.

#### The invariant

This rule holds for every activation map you meet in this unit:

> **Color answers "Where did the signal differ between these two conditions by enough to count?"**

So you cannot read a map until you know **both** conditions. This is your fair test again. Whatever differs between task and control is a possible reason for the color. Your own phone differs from a stapler in familiarity, in personal meaning, and perhaps in screen brightness and color. Any of these could be a **confound**.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: building the map

Follow four spots, A to D. For teaching, pretend a bigger number means more activity. The cutoff is a rise of **5 units or more** during the task.

**Step 1: average the trials.** Here is spot B over five trials of each kind.

- Phone: $(57+60+56+59+58) \div 5 = 58$
- Control: $(51+48+52+49+50) \div 5 = 50$

*Why:* single trials jump around. Averaging gives a steadier estimate of each condition.

**Step 2: subtract, then apply the cutoff.**

| Spot | Phone | Control | Phone − control | Colored? |
| --- | --- | --- | --- | --- |
| A | 180 | 179 | +1 | No |
| B | 58 | 50 | +8 | **Yes** |
| C | 140 | 132 | +8 | **Yes** |
| D | 40 | 46 | −6 | No |

*Why subtract:* both conditions involve looking at a picture. Subtracting cancels much of what they share and leaves what differs.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 290" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Task minus control produces the activation map (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="290" fill="`#ffffff`" />  
<g font-size="15" font-weight="bold" text-anchor="middle" fill="`#111111`">  
<text x="115" y="30">Phone pictures</text><text x="340" y="30">Control pictures</text><text x="565" y="30">Activation map</text>  
<text x="227" y="157" font-size="28">−</text><text x="452" y="157" font-size="28">=</text>  
</g>  
<g fill="`#f5f5f5`" stroke="`#555555`" stroke-width="2">  
<ellipse cx="115" cy="148" rx="95" ry="95" /><ellipse cx="340" cy="148" rx="95" ry="95" /><ellipse cx="565" cy="148" rx="95" ry="95" />  
</g>  
<g>  
<circle cx="75" cy="115" r="30" fill="`#333333`" /><circle cx="155" cy="115" r="30" fill="`#cccccc`" /><circle cx="75" cy="185" r="30" fill="`#666666`" /><circle cx="155" cy="185" r="30" fill="`#e0e0e0`" />  
<circle cx="300" cy="115" r="30" fill="`#333333`" /><circle cx="380" cy="115" r="30" fill="`#d4d4d4`" /><circle cx="300" cy="185" r="30" fill="`#6e6e6e`" /><circle cx="380" cy="185" r="30" fill="`#dadada`" />  
<circle cx="525" cy="115" r="30" fill="`#dddddd`" /><circle cx="605" cy="115" r="30" fill="`#b84300`" /><circle cx="525" cy="185" r="30" fill="`#b84300`" /><circle cx="605" cy="185" r="30" fill="`#dddddd`" />  
</g>  
<g font-size="13" text-anchor="middle" fill="`#111111`">  
<text x="155" y="120">B 58</text><text x="155" y="190">D 40</text><text x="380" y="120">B 50</text><text x="380" y="190">D 46</text><text x="525" y="120">A +1</text><text x="605" y="190">D −6</text>  
</g>  
<g font-size="13" text-anchor="middle" fill="`#ffffff`">  
<text x="75" y="120">A 180</text><text x="75" y="190">C 140</text><text x="300" y="120">A 179</text><text x="300" y="190">C 132</text><text x="605" y="120">B +8</text><text x="525" y="190">C +8</text>  
</g>  
<g font-size="12" text-anchor="middle" fill="`#333333`">  
<text x="115" y="268">darker = higher signal</text><text x="340" y="268">darker = higher signal</text><text x="565" y="268">color = rose by 5 or more</text>  
</g>  
</svg>

*Spot A has the highest signal yet stays gray. Spots B and C get the same color despite very different levels.*

**Step 3: translate the headline.**

> "In this volunteer, spots B and C gave a higher signal while viewing their own phone than while viewing other objects, by enough to pass the cutoff."

*Why stop there:* that sentence contains only what was done. It is one person, and no feeling of love was tested. On the claim ladder, a map like this can at most suggest that a spot is **involved**. To ask whether it is *necessary*, you would need evidence about what is lost when it is damaged or cut off.

#### Faded practice: you finish the map

> [!question] Your turn  
> Headline: *"Scientists find where your brain does math."*  
> **Task:** solve multiplication problems. **Control:** stare at a plus sign. Cutoff: a rise of 5 or more. Color gets brighter as the difference gets bigger.
>
| Spot | Math | Plus sign |
| --- | --- | --- |
| P | 62 | 51 |
| Q | 130 | 129 |
| R | 75 | 69 |
| S | 44 | 52 |
>
> 1. Which spots are colored, and which is brightest?
> 2. Name two things, besides multiplying, that differ between the conditions.

> [!check]- Answer & Why  
> **1.** The differences are P = +11, Q = +1, R = +6 and S = −8. **P and R** are colored, and **P is brightest**. R has a higher signal during math than P does (75 against 62), but P *changed* more. Q may be busy in both conditions. S was higher during the plus sign, so it is left out of this "higher during math" map.
>
> **2.** Possible answers: reading digits and symbols, moving the eyes across a problem, holding numbers in mind, concentrating harder. The color could reflect any of these, so "where math happens" is much broader than the contrast can support.

#### Misconception repair

**Misconception 1: "The colored spot is the only part of the brain that is working."**  
In the worked example, A had the biggest signal and stayed gray because it changed very little. Vision, attention and other processes needed in *both* conditions largely cancel out. A colored spot is also not a self-contained "phone module": it works through its connections with other areas, including some that never get colored.

**Misconception 2: "The color shows how hard that area is working."**  
Color reports something about the **difference**. Depending on the map, it shows either how big the difference is or how clearly it stands out from the noise. Check the map's color key. Neither is a reading of total effort. Change the control and the colors can change, even if the brain does exactly the same thing during the task.

**Two further cautions:**

- **Color is not a count of spikes.** The scanner's signal is an indirect stand-in for brain activity.
- **Color is not a guarantee.** A scan checks a very large number of spots, so some may pass a cutoff by chance alone. These are false alarms.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain how a brain area can be working hard during a task and still be gray on the activation map.

> [!check]- Answer & Why  
> The map shows task **minus** control. If the area works about equally hard in both conditions, the subtraction leaves a difference near zero, which does not pass the cutoff. Gray therefore means "no difference large enough to count was shown here," not "switched off."

> [!question] 2. New headline  
> *"Brain scans prove sleep recharges your memory hub."*
>
> The study: a volunteer learns word pairs, sleeps a full night, and is then scanned.  
> **Task:** recall the learned pairs. **Control:** read new word pairs.  
> The hippocampus is colored (task higher than control).
>
> (a) Translate the color into plain words. (b) Identify the biggest claim-measurement gap. (c) Propose a comparison that would actually test the role of sleep.

> [!check]- Answer & Why  
> **(a)** In this volunteer, the signal in the hippocampus was higher while recalling learned pairs than while reading new ones, by enough to pass the cutoff.
>
> **(b)** **Sleep was never compared with anything.** Both conditions came after the same night's sleep, so the subtraction cannot show what sleep changed. "Recharges" was not measured either.
>
> **(c)** Run the same learning and scanning after a night of sleep *and* after a night awake, then compare the recall-minus-reading difference between the two. Use different word lists, repeat over several nights, and assign the sleep and awake nights at random. Also record how many pairs are recalled. Tiredness could lower attention or make the task harder, so that confound still needs checking.

### Retention Anchors

**Core ideas**

- **Task-minus-control contrast:** one condition's signal minus the other's, spot by spot.
- **Activation map:** color painted where that difference passes a cutoff.
- **Claim-measurement gap:** what the headline says compared with what was measured.

**Cause-and-effect chain**  
Choice of conditions → averaged signals → subtraction → cutoff → color → (a writer's interpretation) → headline

**Limits to remember**

- Gray does not mean idle.
- Bright does not mean "working hardest."
- Change the control, and the map can change.
- A colored spot alone does not show that the area is necessary or sufficient.
- Anything never compared cannot be explained by the contrast.

**Your translation sentence**

> "Here, the signal was higher during **[task]** than during **[control]** in **[these spots]**, by enough to pass the cutoff."

If you cannot fill in the control, you do not yet know what the color means.
