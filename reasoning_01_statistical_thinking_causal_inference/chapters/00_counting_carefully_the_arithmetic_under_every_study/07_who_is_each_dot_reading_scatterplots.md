## Who Is Each Dot? Reading Scatterplots

### Advance Organizer

**Where you are:** You are in Chapter 0, "Counting Carefully." You can already work with rates, tables and averages. This unit adds a way to *see* two measurements at once.

**Quick refresher:** An average is a total divided by a count. It hides the spread (how far individual values sit from it) and the group size.

**Problem solved:** A headline says "Towns with more of X have more of Y." Before you believe anything about *yourself*, you need to know what was actually measured, and on whom.

> [!question] Entry Prediction  
> A newsletter studies three towns. Towns where people drink more coffee also have people who sleep longer, on average.
>
> Inside those towns, do the people who drink more coffee sleep longer?
>
> **A.** Yes, they must. **B.** No, they must sleep less. **C.** The town results alone cannot tell us.
>
> Pick one and say why before opening the answer.

> [!check]- Answer & Why  
> **C.** A town average blends many people into one number. It no longer records which person drank how much or slept how long. Many different sets of people can produce the same three town averages. Below, you will see a set where people *inside* each town show the opposite pattern.

### Concrete-to-Abstract Model

#### Concrete: six students

These data are invented to keep the arithmetic small.

| Student | Hours studied | Quiz score (out of 10) |
| --- | --- | --- |
| Ana | 1 | 3 |
| Ben | 2 | 5 |
| Cora | 3 | 4 |
| Dev | 4 | 7 |
| Eli | 5 | 6 |
| Fay | 6 | 9 |

#### Picture: one row becomes one dot

A **scatterplot** is a picture with one dot for each row. An **axis** is a numbered line along an edge. A dot's position *across* shows one measurement, and its position *up* shows the other.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 260" width="100%" style="max-width:480px" role="img">  
<title>Six students: hours studied against quiz score (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none"><path d="M50 15 V220 H340" /></g>  
<g fill="currentColor" font-size="11" font-family="sans-serif">  
<text x="87" y="234">1</text><text x="127" y="234">2</text><text x="167" y="234">3</text><text x="207" y="234">4</text><text x="247" y="234">5</text><text x="287" y="234">6</text>  
<text x="36" y="184">2</text><text x="36" y="144">4</text><text x="36" y="104">6</text><text x="36" y="64">8</text><text x="30" y="24">10</text>  
<text x="140" y="254">Hours studied (across)</text>  
<text x="14" y="170" transform="rotate(-90 14 170)">Quiz score (up)</text>  
<circle cx="90" cy="160" r="5" /><text x="96" y="173">Ana</text>  
<circle cx="130" cy="120" r="5" /><text x="118" y="108">Ben</text>  
<circle cx="170" cy="140" r="5" /><text x="176" y="153">Cora</text>  
<circle cx="210" cy="80" r="5" /><text x="198" y="68">Dev</text>  
<circle cx="250" cy="100" r="5" /><text x="256" y="113">Eli</text>  
<circle cx="290" cy="40" r="5" /><text x="296" y="44">Fay</text>  
</g>  
</svg>

The dots drift upward from left to right: students who studied more **tended** to score higher. But Cora studied more than Ben and scored lower.

#### Abstract: three names for what you just did

- **Unit of observation:** the thing that one row, or one dot, stands for. Here it is *one student*.
- **Variable:** something recorded for every unit that can differ between units. Here there are two: *hours studied* and *quiz score*.
- **Association** (also called **correlation**): certain values of one variable tend to go along with certain values of the other.
  - **Positive:** the dots tend upward.
  - **Negative:** the dots tend downward.
  - **No clear tilt:** neither direction stands out.

The dots can hug a trend tightly or be spread loosely around it. A tendency is not a rule for every pair of dots.

**The invariant (the routine that never changes):**

1. Name the dot: "Each dot is one ___."
2. Name across and up, including whether each number is one measurement, an average or a rate.
3. Describe the trend using the *same kind of unit* as the dot.
4. Stop. A description of which values go together does not say that either one causes the other.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: coffee and sleep in three towns

Again, the data are invented. Each town has three people.

| Town | Cups of coffee per day | Hours of sleep, same order |
| --- | --- | --- |
| Alder | 0, 1, 2 | 7, 6, 5 |
| Birch | 2, 3, 4 | 8, 7, 6 |
| Cedar | 4, 5, 6 | 9, 8, 7 |

**Step 1: Look inside one town.** *Why:* this compares person with person. In Alder, coffee goes 0, 1, 2 while sleep goes 7, 6, 5. That is a **negative** association. Birch and Cedar show it too.

**Step 2: Make one dot per town.** *Why:* this is what the newsletter did. For Alder:

$$
\text{coffee} = \frac{0+1+2}{3} = 1 \qquad \text{sleep} = \frac{7+6+5}{3} = 6
$$

The same method gives Birch (3 cups, 7 hours) and Cedar (5 cups, 8 hours).

**Step 3: Look across towns.** *Why:* the unit of observation has changed from a person to a town. Coffee goes 1, 3, 5 while sleep goes 6, 7, 8. That is a **positive** association.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 290" width="100%" style="max-width:480px" role="img">  
<title>Downward inside each town, upward across town averages (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<path d="M50 20 V220 H340" />  
<path d="M65 124 L149 188 M149 92 L233 156 M233 60 L317 124" />  
<path d="M107 156 L275 92" stroke-dasharray="6 4" stroke-width="2.5" />  
<circle cx="107" cy="156" r="11" /><circle cx="191" cy="124" r="11" /><circle cx="275" cy="92" r="11" />  
</g>  
<g fill="currentColor" font-size="11" font-family="sans-serif">  
<circle cx="65" cy="124" r="5" /><circle cx="107" cy="156" r="5" /><circle cx="149" cy="188" r="5" />  
<rect x="144" y="87" width="10" height="10" /><rect x="186" y="119" width="10" height="10" /><rect x="228" y="151" width="10" height="10" />  
<path d="M233 54 L239 65 L227 65 Z M275 86 L281 97 L269 97 Z M317 118 L323 129 L311 129 Z" />  
<text x="56" y="110">Alder</text><text x="134" y="78">Birch</text><text x="218" y="44">Cedar</text>  
<text x="62" y="234">0</text><text x="104" y="234">1</text><text x="146" y="234">2</text><text x="188" y="234">3</text><text x="230" y="234">4</text><text x="272" y="234">5</text><text x="314" y="234">6</text>  
<text x="36" y="192">5</text><text x="36" y="160">6</text><text x="36" y="128">7</text><text x="36" y="96">8</text><text x="36" y="64">9</text><text x="30" y="32">10</text>  
<text x="140" y="252">Cups of coffee per day</text>  
<text x="14" y="170" transform="rotate(-90 14 170)">Hours of sleep (starts at 4)</text>  
<text x="50" y="272">Solid line: people inside one town</text>  
<text x="50" y="286">Dashed line and rings: town averages</text>  
</g>  
</svg>

**Step 4: Write sentences that match the dots.**

- ✅ "Across these three *towns*, higher average coffee went with higher average sleep."
- ✅ "Inside each town, *people* who drank more coffee slept less."
- ❌ "People who drink more coffee sleep longer."
- ❌ "Coffee helps you sleep."

#### Why you cannot work backward from town dots

```mermaid
flowchart TD
    A["9 person dots<br/>each keeps one person's coffee and sleep"]
    B["3 town dots<br/>each keeps one town's two averages"]
    A -->|"average within each town"| B
    B -.->|"cannot rebuild: who had what is lost"| A
```

A town dot also hides how many people it stands for. A town of 200 and a town of 200,000 can look identical on the plot.

#### Faded practice

> [!question] Your turn: three sports clubs  
> Each player has weekly practice hours and points scored in a test game.
>
| Club | Practice hours | Points, same order |
| --- | --- | --- |
| North | 1, 2, 3 | 10, 12, 14 |
| East | 4, 5, 6 | 7, 9, 11 |
| West | 7, 8, 9 | 4, 6, 8 |
>
> **Done for you:** Inside North, more practice went with more points. North's club dot is (2 hours, 12 points).
>
> **You finish:**
>
> 1. Find the club dots for East and West.
> 2. Describe the trend inside East and West.
> 3. Describe the trend across the three club dots.
> 4. Write one honest sentence about clubs and one about players.

> [!check]- Answer & Why
>
> 1. East: hours $(4+5+6) \div 3 = 5$, points $(7+9+11) \div 3 = 9$. West: hours 8, points 6.
> 2. Both are positive, because players with more hours scored more.
> 3. Negative: hours rise 2, 5, 8 while points fall 12, 9, 6.
> 4. Clubs: "Clubs with more average practice had lower average points." Players: "Within each club, players who practiced more scored more."
>
> **Why:** The two sentences compare different things. Neither shows that practicing less would raise anyone's score.

#### Repair two tempting mistakes

**Mistake 1: "A trend in a group applies to every individual in it."**  
It does not. In the student plot, the trend went up, yet Cora studied more than Ben and scored 4 to his 5. A trend summarizes many dots, and single dots or pairs can run against it.

**Mistake 2: "A trend across towns or countries must hold for people."**  
It need not. The coffee trend was upward across towns and downward inside every town. It can also match for people, but you need person-level data to find out.

Notice one more thing. If you pool all nine people and ignore their towns, the dots drift slightly **upward**. So also say *which* people are being compared.

Adding more towns could make the town pattern clearer, but it would still be a pattern about towns.

### Exit Check (Production & Transfer)

> [!question] A new headline  
> A report on 40 countries (invented) plots **TV sets per 1,000 people** across and **average age at death** up. The dots tend upward. The headline reads: **"Own a TV, Live Longer!"**
>
> Without looking back:
>
> 1. What is the unit of observation, and what are the two variables?
> 2. Write one honest sentence describing the association.
> 3. Explain why the headline does not follow. Give two separate reasons.
> 4. What would each dot need to be to check the pattern among people inside one country?

> [!check]- Answer & Why
>
> 1. The unit is **one country**. The variables are TV sets per 1,000 people and average age at death.
> 2. "Among these 40 countries, those with more TV sets per 1,000 people tended to have a higher average age at death."
> 3. **Wrong unit:** the dots are countries, so they do not show whether TV owners live longer than non-owners. **Description is not cause:** even a person-level upward trend would only show that the two go together, not that getting a TV lengthens anyone's life.
> 4. **One person in that country**, recording how many TV sets the person had and the person's age at death.
>
> **Why this works:** naming the dot first stops you from quietly swapping "countries" for "you."

### Retention Anchors

**Core ideas**

- **Unit of observation:** who or what one dot is.
- **Variable:** a recorded feature that can differ between units.
- **Association (correlation):** a tendency for values of two variables to go together.

**Links to remember**

- One row → one dot → one unit.
- Averaging people → group dots → individual pairings are lost.
- Association → a description, **not** by itself evidence that one thing causes the other.

**Boundary conditions**

- A group trend may match, vanish or reverse among individuals.
- An individual-level trend still allows exceptions.
- A curve, such as a U shape, can show an association with no overall up or down tilt. "Correlation" often refers only to the straight-line kind, so look at the picture.

**Coming next:** With "Reminder Users Study More!", you will examine what different kinds of headline sentences promise.
