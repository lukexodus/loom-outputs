## Speed Versus Reach

### Advance Organizer

**Goal.** Take two outbreaks, build their case series by hand, and say which one is growing faster in real days.

**What you already have.** From the last unit, R is the average number of people each case infects, and an outbreak grows when R is above 1 and shrinks when it is below 1. You also know doubling time, repeated multiplication, and the incubation period (the days from catching an infection to first feeling ill).

**When to use this.** Use it whenever someone compares outbreaks, strains or variants and says one is "spreading faster", or quotes R as if it were a speed.

R tells you **how many**. It does not tell you **how soon**.

> [!question] Entry Prediction  
> Outbreaks A and B both have R = 2, and both start with 10 new infections on day 0. In A, people pass the infection on 4 days after catching it. In B, they pass it on 12 days after catching it.  
> How many new infections does each have on day 24? Commit to two numbers before opening.

> [!check]- Answer & Why  
> **A has 640. B has 40.**  
> A has time for six rounds of doubling in 24 days, while B has time for only two. "Same R, so same outbreak" fails because R counts people per round and says nothing about how long a round lasts.

### Conceptual Why + Worked Example

#### How long is one round?

Start with one pair of people. Ana catches an infection on day 0. On day 4 she passes it to Ben. She first feels ill on day 5, and Ben first feels ill on day 7.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 260" role="img" aria-label="(svg_diagram) Timeline comparing generation interval and serial interval" width="100%" font-family="sans-serif" font-size="13" fill="currentColor" stroke="none">  
<title>(svg_diagram) Generation interval versus serial interval</title>  
<text x="80" y="20">● = infected ■ = symptoms start (svg_diagram)</text>  
<text x="20" y="75">Ana</text>  
<text x="20" y="185">Ben</text>  
<line x1="80" y1="70" x2="430" y2="70" stroke="currentColor" stroke-width="2" />  
<line x1="360" y1="180" x2="570" y2="180" stroke="currentColor" stroke-width="2" />  
<circle cx="80" cy="70" r="7" />  
<circle cx="360" cy="180" r="7" />  
<rect x="423" y="63" width="14" height="14" />  
<rect x="563" y="173" width="14" height="14" />  
<line x1="360" y1="70" x2="360" y2="168" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<polygon points="354,162 366,162 360,173" />  
<text x="360" y="52" text-anchor="middle">Ana infects Ben</text>  
<line x1="80" y1="78" x2="80" y2="130" stroke="currentColor" stroke-dasharray="2 3" />  
<line x1="80" y1="125" x2="360" y2="125" stroke="currentColor" stroke-width="3" />  
<text x="220" y="117" text-anchor="middle">Generation interval: 4 days</text>  
<line x1="430" y1="78" x2="430" y2="130" stroke="currentColor" stroke-dasharray="2 3" />  
<line x1="570" y1="120" x2="570" y2="172" stroke="currentColor" stroke-dasharray="2 3" />  
<line x1="430" y1="125" x2="570" y2="125" stroke="currentColor" stroke-width="3" />  
<text x="500" y="117" text-anchor="middle">Serial interval: 2 days</text>  
<line x1="80" y1="220" x2="570" y2="220" stroke="currentColor" />  
<path d="M80 215v10 M150 215v10 M220 215v10 M290 215v10 M360 215v10 M430 215v10 M500 215v10 M570 215v10" stroke="currentColor" />  
<g text-anchor="middle"><text x="80" y="242">day 0</text><text x="150" y="242">1</text><text x="220" y="242">2</text><text x="290" y="242">3</text><text x="360" y="242">4</text><text x="430" y="242">5</text><text x="500" y="242">6</text><text x="570" y="242">7</text></g>  
</svg>

- The **generation interval** runs from infection to infection: from when the infector (Ana) catches it to when the infectee (Ben, the person she infects) catches it. Here it is 4 days. This is the true length of one round.
- The **serial interval** runs from symptoms to symptoms: from Ana's first symptoms to Ben's. Here it is $7 - 5 = 2$ days.

#### Why there are two measures

Nobody usually sees the moment of infection, but people can often say when they felt ill. So the serial interval is commonly used as a stand-in for the generation interval.

The two are linked:

$$
\text{serial} = \text{generation} + \text{infectee's incubation} - \text{infector's incubation}
$$

For Ana and Ben this is $4 + 3 - 5 = 2$.

Now take Carla, who catches it on day 0 and feels ill on day 8. She infects Dan on day 4, and Dan feels ill on day 6. The generation interval is 4 days, but the serial interval is $6 - 8 = -2$ days. Dan felt ill **before** the person who infected him.

A generation interval cannot be negative, because nobody can pass on an infection before catching it. A serial interval can be, when people transmit before they have symptoms. In one early COVID-19 sample, 12.6% of serial intervals were negative. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC7812760)[wwwnc.cdc.gov](https://wwwnc.cdc.gov/eid/article/26/6/20-0357)

In many settings the two are expected to share the same average, with serial intervals varying more widely from pair to pair. [medrxiv](https://medrxiv.org/content/10.1101/2020.06.04.20122713v2.full.pdf)

#### The procedure

A **case series** is a list of new infections, round by round, with the day written beside each.

1. **Separate the two inputs.** R is people per case per round. The interval is days per round.
2. **Choose one end day** that every interval divides into evenly.
3. **Count rounds:** end day ÷ interval.
4. **Build each series**, multiplying by R once per round.
5. **Compare on the same day**, not after the same number of rounds.
6. **Report two things:** reach (R) and speed (growth per day, or doubling time).

#### Worked example

Compare A, B and a third outbreak, D, which has a **higher R** of 4 and a 12-day interval.

- **Step 1.** A: R = 2, 4 days. B: R = 2, 12 days. D: R = 4, 12 days. *Why: mixing "how many" with "how soon" is the error being prevented.*
- **Step 2.** Use day 24. *Why: both 4 and 12 divide into it, so every series lands exactly on that day.*
- **Step 3.** A gets $24 \div 4 = 6$ rounds. B and D get $24 \div 12 = 2$. *Why: the interval decides how many times you may multiply.*
- **Step 4.** Start each with 10. A dash means the next round has not happened yet in this simplified model.

| Day | A: R = 2, every 4 days | B: R = 2, every 12 days | D: R = 4, every 12 days |
| --- | --- | --- | --- |
| 0 | 10 | 10 | 10 |
| 4 | 20 | – | – |
| 8 | 40 | – | – |
| 12 | 80 | 20 | 40 |
| 16 | 160 | – | – |
| 20 | 320 | – | – |
| 24 | **640** | **40** | **160** |

- **Step 5.** On day 24, A has 16 times as many new infections as B, and 4 times as many as D. *Why the same day: hospitals fill by the calendar, not by round number. A and B both reach 40 after two rounds, but A gets there on day 8 and B on day 24.*
- **Step 6.** A doubles every 4 days. B doubles every 12 days. D multiplies by 4 every 12 days, which is two doublings, so it doubles every 6 days.

#### What this overturns

**"A higher R always means a faster-growing outbreak" is false.** D has twice A's R, yet A grows faster. D reaches further **per case**, while A takes more steps **per month**.

This is the earlier adding-versus-multiplying lesson with one addition: when something multiplies over time, you need both the multiplier and how often it is applied. On a ratio (log) axis each series trends as a straight line, and its steepness reflects R and the interval **together**.

The point matters for real variants: two with identical R above 1 can grow at different speeds if their intervals differ. [par.nsf.gov](https://par.nsf.gov/servlets/purl/10461024)

### Faded Example

> [!question] Complete the second series  
> Outbreak G: R = 2, interval 4 days. Outbreak H: R = 5, interval 8 days. Each starts with 4 new infections. Compare them on day 24.
>
> **G (done for you):** $24 \div 4 = 6$ rounds, giving 4 → 8 → 16 → 32 → 64 → 128 → **256**.
>
> **H (your turn):**
>
> 1. Rounds: $24 \div 8 =$ ___
> 2. Series: 4 → ___
> 3. Which is growing faster, and what does that show?

> [!check]- Answer & Why
>
> 1. **3 rounds.**
> 2. 4 → 20 → 100 → **500** (days 0, 8, 16, 24).
> 3. **H is growing faster**, although its rounds are twice as long. Multiplying by 5 every 8 days beats multiplying by 2 twice in those same 8 days, which is only 4.
>
> "Shorter interval always wins" is just as wrong as "higher R always wins". You have to put both on one calendar.

### Boundary Conditions & Failure Modes

#### R at or below 1

At R = 1, new infections stay level whatever the interval. Below 1, a shorter interval makes the outbreak **shrink** faster. Starting from 640 with R = 0.5, a 4-day interval gives 10 on day 24, while a 12-day interval gives 160. A short interval speeds up whichever direction R points.

#### Running the procedure backwards

An epidemic curve shows speed. To get R from it, you must assume an interval. Suppose new infections double every 6 days:

| Assumed interval | What one round must do | Implied R |
| --- | --- | --- |
| 3 days | two rounds make ×2 | about 1.4 |
| 6 days | one round makes ×2 | 2 |
| 12 days | one round makes ×4 | 4 |

The data are the same, but the three values of R differ widely. A wrong interval gives a wrong R. Swapping in serial intervals for generation intervals can also bias the estimate. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC7201952)

#### Where the hand series is too simple

- **Intervals vary.** Real pairs do not all take exactly 4 days, and rounds soon overlap. The stepped series is an approximation. Even outbreaks with the same average interval can grow somewhat differently if the spread around that average differs.
- **Small numbers jump.** R is an average, so random variation can push a short real chain far from the neat series.
- **Conditions change.** Isolating ill people sooner cuts off later transmissions. That can shorten the observed serial interval while also lowering R. A shorter interval speeds growth only **if R stays the same**. [wwwnc.cdc.gov](https://wwwnc.cdc.gov/eid/article/26/6/20-0357)
- **Wrong dates.** Use symptom-onset dates to measure serial intervals. Report dates mix in reporting delay.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Build and compare  
> Outbreak J: R = 3, interval 6 days. Outbreak K: R = 2, interval 3 days. Each starts with 5 new infections. Which has more new infections on day 12? What is K's doubling time?

> [!check]- Answer & Why  
> J gets 2 rounds: 5 → 15 → **45**. K gets 4 rounds: 5 → 10 → 20 → 40 → **80**.  
> **K is growing faster despite its lower R**, because it multiplies twice for each of J's rounds: $2 \times 2 = 4$ every 6 days, against J's 3. K doubles every **3 days**.

> [!question] 2. Find both intervals  
> An infector catches an illness on day 4 and feels ill on day 10. She infects a coworker on day 8, who feels ill on day 9. Give the generation and serial intervals.

> [!check]- Answer & Why  
> Generation interval: $8 - 4 =$ **4 days** (infection to infection).  
> Serial interval: $9 - 10 =$ **−1 day** (symptoms to symptoms).  
> The negative value is possible because she transmitted before feeling ill, and the coworker's incubation (1 day) was much shorter than hers (6 days).

> [!question] 3. Transfer: judge a headline  
> "The new variant doubles every 3 days and the old one every 6. Each person with the new variant is therefore infecting twice as many people." Does the conclusion follow?

> [!check]- Answer & Why  
> **No.** Doubling time measures speed, not reach. At least two stories fit:
>
> - Old: R = 2 with a 6-day interval. New: R = 2 with a 3-day interval. Both infect the **same** number, and the new one does it sooner.
> - Both have a 6-day interval. Old: R = 2. New: R = 4. Here the headline is right.
>
> To choose, you need evidence about each variant's interval, measured under comparable conditions.

### Retention Anchors

**Decision triggers**

- "Spreading faster" → ask for the doubling time.
- "R is higher" → ask how long each round takes.
- "R was estimated from the curve" → ask which interval was assumed.

**Invariants**

- R = people per case. Interval = days per round. Growth speed needs both.
- Generation interval: infection to infection, never negative.
- Serial interval: symptoms to symptoms, sometimes negative.

**Error traps**

- Comparing after equal rounds instead of on equal dates.
- Ranking outbreaks by R alone, or by interval alone.
- Treating a serial interval as an exact generation interval.
- Treating either R or the interval as a fixed property of a germ.
