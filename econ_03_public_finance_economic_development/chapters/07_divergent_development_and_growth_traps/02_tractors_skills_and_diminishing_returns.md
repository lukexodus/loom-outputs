## Tractors, Skills, and Diminishing Returns

### Advance Organizer

In **Similar Start, Different Finish**, you saw that places with similar income per person can end up far apart, and that several rival explanations compete to say why.

This unit tests the simplest one: **"The winners just bought more machines."**

Two plain terms come first:

- **Capital** means things people have made that help produce other things, such as tractors, ovens, roads and factory buildings.
- **Investment** means using some of today's income to add capital instead of consuming it now.

Capital is a *stock* (how many tractors you have). Investment is a *flow* (how many you add this year).

This matters for judging public budgets. A plan that says "borrow, build, and growth will repay it" depends on how much extra output the next round of building really delivers.

> [!question] Entry Prediction  
> A farm has 4 workers and a fixed piece of land. With no tractor, it harvests 40 tonnes of rice a year. With 1 tractor, it harvests 70 tonnes.
>
> What will it harvest with 5 tractors? Write down a number and your reason.

> [!check]- Answer & Why  
> A tempting answer is $40 + (5 \times 30) = 190$ tonnes. That assumes every tractor does as much as the first.
>
> On the farm below, the harvest is only **110 tonnes**. The land and workers did not increase, so later tractors have less useful work to do.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete farm

The **first tractor** takes over the slowest, most exhausting job: ploughing. The **second** helps with hauling and with fields that were planted late. By the **fifth**, there are more tractors than workers to drive them. It mostly serves as a spare.

#### Step 2: The table and the picture

The last two columns show the same farm using a **better method**: a planting and machine-sharing schedule that cuts idle time and crop losses. These are illustrative numbers.

| Tractors | Harvest, old method (t) | Gain from this tractor | Harvest, better method (t) | Gain from this tractor |
| --- | --- | --- | --- | --- |
| 0 | 40 | n/a | 60 | n/a |
| 1 | 70 | +30 | 105 | +45 |
| 2 | 90 | +20 | 135 | +30 |
| 3 | 102 | +12 | 153 | +18 |
| 4 | 108 | +6 | 162 | +9 |
| 5 | 110 | +2 | 165 | +3 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 340" role="img" aria-label="Tractors and harvest (svg_diagram)" style="max-width:100%;height:auto">  
<title>Tractors and harvest (svg_diagram)</title>  
<line x1="60" y1="290" x2="430" y2="290" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="290" x2="60" y2="25" stroke="currentColor" stroke-width="1.5" />  
<polyline points="60,232 132,189 204,160 276,143 348,134 420,131" fill="none" stroke="`#3b82f6`" stroke-width="3" />  
<polyline points="60,203 132,138 204,95 276,69 348,56 420,52" fill="none" stroke="`#f59e0b`" stroke-width="3" stroke-dasharray="8 4" />  
<line x1="276" y1="139" x2="276" y2="78" stroke="currentColor" stroke-width="1.5" />  
<polygon points="276,72 271,83 281,83" fill="currentColor" />  
<text x="283" y="108" font-size="12" fill="currentColor">better method:</text>  
<text x="283" y="123" font-size="12" fill="currentColor">same tractors, more rice</text>  
<text x="430" y="50" font-size="13" fill="currentColor">Better method</text>  
<text x="430" y="135" font-size="13" fill="currentColor">Old method</text>  
<text x="56" y="307" font-size="12" fill="currentColor">0</text>  
<text x="128" y="307" font-size="12" fill="currentColor">1</text>  
<text x="200" y="307" font-size="12" fill="currentColor">2</text>  
<text x="272" y="307" font-size="12" fill="currentColor">3</text>  
<text x="344" y="307" font-size="12" fill="currentColor">4</text>  
<text x="416" y="307" font-size="12" fill="currentColor">5</text>  
<text x="210" y="330" font-size="13" fill="currentColor">Tractors</text>  
<text x="8" y="18" font-size="13" fill="currentColor">Harvest (tonnes)</text>  
<text x="30" y="236" font-size="12" fill="currentColor">40</text>  
<text x="30" y="207" font-size="12" fill="currentColor">60</text>  
</svg>

*Each curve flattens as tractors are added. A better method lifts the whole curve.*

#### Step 3: The abstract rule

Let $Y$ be output, $K$ the amount of capital, and $f(K)$ the harvest that $K$ tractors give under the old method, with workers and land fixed. Let $A$ measure how good the method is.

$$
Y = A \times f(K)
$$

Check it by plugging in. With 3 tractors, $f(3)=102$. The old method has $A = 1$, so $Y = 102$. The better method has $A = 1.5$, so $Y = 153$.

The three new ideas are:

1. **Capital accumulation:** the capital stock grows over time because new investment exceeds wear and tear.
2. **Diminishing returns:** when you keep adding *one* input while the others and the method stay fixed, each extra unit eventually adds less output than the one before.
3. **Productivity:** how much output you get from a given set of workers, land and tools. Here, that is $A$.

#### Worked example: how many tractors should the farm use?

Suppose each tractor costs the equivalent of **8 tonnes of rice a year**. This covers fuel, repairs, wear, and what the money could have earned elsewhere. The farm uses the old method.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Judge one more tractor at a time | Gains: 30, 20, 12, 6, 2 | The decision is about the *next* tractor, not the average one |
| 2. Compare each gain with its cost | 30, 20 and 12 exceed 8 | These tractors add more than they use up |
| 3. Stop when the gain falls short | The 4th adds 6, which is below 8 | It raises the harvest but leaves the farm 2 tonnes worse off |
| 4. State the result against doing nothing | 3 tractors: $102 - 24 = 78$ tonnes net, compared with 40 | The baseline is the same farm without tractors |

Notice that **more output is not the same as a worthwhile investment**.

> [!question] Your turn (faded example)  
> Now the farm uses the better method. A tractor still costs 8 tonnes a year. How many tractors should it use, and what is its harvest net of tractor costs?

> [!check]- Answer & Why  
> **4 tractors.** The 4th now adds 9 tonnes, which exceeds 8. The 5th adds only 3.
>
> Net harvest is $162 - (4 \times 8) = 130$ tonnes.
>
> Better methods do two things here. They raise output from the tractors already owned, and they make one more tractor worth buying. So productivity and investment can reinforce each other.

### First-Principles Mechanism & Misconceptions

#### Why do the gains fade?

A tractor does not produce rice by itself. It needs a driver, land and time. When those partners are fixed, the most valuable jobs get done first. Each new tractor is left with a less valuable job, and finally with almost none.

#### Why does buying machines alone run out of steam?

Machines wear out. Suppose the farm buys 1 tractor every year, and each year one fifth of its fleet wears out. Read fractions of a tractor as shares of working capacity.

$$
K_{\text{next}} = K_{\text{now}} + 1 - 0.2 \times K_{\text{now}}
$$

| Years passed | 0 | 1 | 2 | 3 | 5 | 10 | Very many |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Fleet (tractors) | 0 | 1.0 | 1.8 | 2.4 | 3.4 | 4.5 | Approaches 5 |

At 5 tractors, wear is $0.2 \times 5 = 1$ per year. The whole yearly purchase just replaces what broke. Accumulation has stopped, even though investment continues.

(This farm buys by habit so you can see the mechanics. The worked example showed that stopping at 3 would pay better.)

```mermaid
flowchart LR
    I["Investment this year"] -->|adds to| K["Capital stock"]
    K -->|bigger stock, more wear| W["Wear and tear"]
    W -->|subtracts from| K
    K -->|extra gains shrink| Y["Output"]
    Y -->|part set aside| I
    A["Better methods and skills"] -->|more from the same inputs| Y
    A -->|raises payoff of next machine| I
```

#### Misconception 1: "More investment buys proportionally more growth forever"

> [!question] Predict  
> The farm doubles its purchases to 2 tractors a year. Wear is still one fifth of the fleet. Does the long-run harvest double?

> [!check]- Answer & Why  
> **Refute:** The fleet does settle at twice the size, 10 tractors, because $0.2 \times 10 = 2$. But 4 workers can hardly use tractors 6 to 10. If extra tractors add almost nothing, the harvest stays near 110 tonnes. Twice the investment buys nowhere near twice the output.
>
> **Repair:** Investment can raise the *level* of output, and growth can be fast while a capital-poor economy builds up. With methods and other inputs fixed, those gains fade. Growth that lasts needs productivity to keep improving, again and again.

One better method shifts the curve up once. The new curve still flattens.

#### Misconception 2: "Productivity just means working harder"

> [!question] Predict  
> With 3 tractors, the 4 workers supply 2,000 hours a season and harvest 102 tonnes. They then work 2,500 hours and harvest 120 tonnes. Did output per hour rise?

> [!check]- Answer & Why  
> **Refute:** No. It fell from $102{,}000 \div 2{,}000 = 51$ kg per hour to $120{,}000 \div 2{,}500 = 48$ kg. The harvest grew because more work went in.
>
> Compare the better method: the same 2,000 hours yield 153 tonnes, or 76.5 kg per hour.
>
> **Repair:** Productivity is about getting more from what you put in. Better scheduling, better techniques and new skills can do this. Longer or more exhausting days do not by themselves.

**A warning about the word.** News reports often use "productivity" to mean output per worker. That can rise simply because each worker has more machines. On our farm it rises from 10 to 25.5 tonnes per worker when 3 tractors arrive, with no change in method. In this unit, productivity means more output from the *same* workers, land and tools. Economists call this **total factor productivity**.

It is usually estimated as the growth left over after counting the added inputs. Measurement errors therefore end up in it too. Some studies also count skills as a separate input rather than as part of productivity.

### Contrasting Cases

| Case | What changes | What stays fixed | Verdict |
| --- | --- | --- | --- |
| Farm adds tractors | Tractors | Land, workers, method | **Diminishing returns** as gains shrink |
| City keeps adding buses to the same streets | Buses | Road space, method | **Diminishing returns** if each added bus carries fewer extra riders as streets clog |
| City redesigns routes using the same buses and drivers, carrying more riders | Method | Buses, drivers, streets | **Productivity gain** |
| Firm builds an identical second factory with its own land, workers and machines | All inputs | Method | **Not a test of diminishing returns**, since no input was held fixed |
| Drought cuts the harvest | Weather | Tractors and workers | **Not diminishing returns**, which is not caused by an outside shock |

#### Two industrialization histories

- **The Soviet Union** put a very large share of its output into investment. It industrialized quickly, but growth slowed markedly in later decades. A widely cited explanation is that it kept adding capital without enough improvement in how inputs were used. Economists also debate other causes and the quality of the data.
- **South Korea** also invested heavily, while repeatedly adopting better technology and production methods. It sustained rapid growth for decades, then slowed as it became richer. How much came from added inputs and how much from productivity is still debated.

The lesson is not that investment is useless. A high investment rate alone does not tell you whether growth will last. Ask what each new round of capital adds, and whether methods are improving.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain (a) why the fifth tractor adds less than the first, and (b) why a farm that buys the same number every year eventually stops expanding its fleet.

> [!check]- Answer & Why  
> (a) Workers, land and method are fixed. The first tractor gets the most valuable work, and later ones have less left to do.
>
> (b) Wear grows with the size of the fleet. Eventually yearly wear equals yearly purchases, so purchases only replace old machines.
>
> These are two separate forces: one limits what a machine **adds**, and the other limits how many machines a given investment can **maintain**.

> [!question] 2. Discrimination  
> Which shows diminishing returns, and which shows a productivity gain?
>
> A. Two bakers in one kitchen get 100, 180, 230 and 250 loaves from 1, 2, 3 and 4 ovens.  
> B. The bakery opens an identical second shop with its own staff, and output doubles.  
> C. The same bakers and ovens produce 20% more after reordering their tasks, using the same hours and ingredients per loaf.  
> D. A flour shortage cuts output.

> [!check]- Answer & Why  
> **A is diminishing returns.** The gains are 80, 50 and 20, with bakers and kitchen fixed.
>
> **C is a productivity gain.** Better organization produces more from the same workers, ovens and time.
>
> B scales up the whole operation. D is a shortage of an input, not a pattern of shrinking gains from adding one.

> [!question] 3. Novel transfer  
> A finance minister says: "Our last $10 billion of roads and ports raised yearly output by $2 billion. So borrowing $50 billion at 8\% interest will raise yearly output by $10 billion, and will easily pay for itself." The government collects 20% of output as tax. What is wrong with this?

> [!check]- Answer & Why  
> **First, the plan assumes constant returns.** The best routes and port sites are likely to be built first. Later projects may add much less.
>
> **Second, output is not government revenue.** Even if output rose by the full $10 billion, tax revenue would rise by about $2 billion a year. Interest is $0.08 \times 50 = 4$ billion dollars a year. That leaves a $2 billion gap before repaying anything or maintaining the roads.
>
> **Verdict:** The claim that it pays for itself is not supported. Some projects could still be worthwhile. Check each one's extra benefit and cost. The case would improve with evidence of severe transport bottlenecks, high-return projects, or wider productivity gains.

> [!question] 4. Spiral link: Compared to What?  
> Last year a farm had 1 tractor and the old method, and harvested 70 tonnes. This year a public program gives it a second tractor, and the better method also spreads. It harvests 135 tonnes. Officials credit the program with all 65 extra tonnes. Use the table to judge.

> [!check]- Answer & Why  
> The right baseline is **this year without the program**: 1 tractor with the better method, giving 105 tonnes. This assumes the method would have spread anyway.
>
> The second tractor therefore adds $135 - 105 = 30$ tonnes, not 65. The other 35 come from the method.
>
> Also ask whether the farm would have bought the tractor without help. If so, the program's *additional* effect on output could be zero.

### Retention Anchors

**Primitives**

- **Capital accumulation:** investment minus wear changes the capital stock.
- **Diminishing returns:** with other things fixed, extra units of one input eventually add less.
- **Productivity:** more output from the same inputs.

**Causal edges**

- Fixed partners → each added machine finds less useful work.
- Bigger capital stock → more wear to replace.
- Better methods → higher output and a higher payoff from the next machine.
- Ongoing productivity improvement → growth can continue.

**Refuted**

- ✗ "Double the investment, double the growth, forever." ✓ Gains from capital alone fade.
- ✗ "Productivity means working harder." ✓ It means using inputs more effectively.

**One question to carry into any budget:** *What will the next unit of spending add, compared with not spending it, and what keeps that gain from shrinking?*
