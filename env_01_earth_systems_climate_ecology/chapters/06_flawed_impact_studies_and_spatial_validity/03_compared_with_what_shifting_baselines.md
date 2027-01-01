## Compared With What? Shifting Baselines

### Advance Organizer

You have been testing whether a study can support its claim. This unit tests something hidden inside almost every such claim: **the starting point**.

- **From ch06.it01:** a "no impact" claim fails if the comparison cannot separate the project's effect from change that would have happened anyway.
- **From ch02.it07:** how much more often an extreme happens depends on the reference period you count from.

The new problem is that a study can have correct arithmetic, honest measurements, and a matched control site, and still mislead you about **how damaged a place already is**, because its record begins after much of the damage.

> [!question] Entry Prediction  
> A *mangrove* is a tree that grows in salty water along tropical coasts. A *hectare* is a square 100 m on each side.
>
> A report says: "Since monitoring began in 2010, mangrove cover on this coast rose from 300 to 330 hectares. The mangroves are healthy."
>
> Choose one: (a) healthy, (b) damaged, (c) cannot tell. Then name **one thing** you would ask the authors for.

> [!check]- Answer & Why  
> **(c), cannot tell.** The numbers support "cover rose 10% since 2010". They do not support "healthy", which compares today with how the coast *should* or *used to* be. Ask for evidence of what was there before the main damage began.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two people on one shore

A grandmother and her 20-year-old grandson look at the same coast. He says, "The mangroves are coming back. I've watched new ones grow." She says, "They are nearly gone. You could not see the open sea from here when I was small."

Both can be telling the truth. He is comparing with his childhood, and she is comparing with hers.

#### Worked Example: one "now", four stories

All numbers for this coast are **invented for teaching**. Suppose we have:

- Surveys: 1920 (1,000 ha), 1950 (900), 1970 (600), 1995 (200), 2010 (300), 2025 (330).
- Older evidence showing that before large-scale clearing (before 1850), cover moved between 1,300 and 1,500 ha. It comes from old maps and *sediment cores*, which are tubes of layered mud where deeper layers are older and buried plant remains show what grew there.

**Step 1: Fix the "now" value: 330 ha.**  
*Why:* if only the starting point changes, any change in the story must come from the starting point.

**Step 2: Compute percent change from each start.**

$$
\text{percent change} = \frac{\text{now} - \text{start}}{\text{start}} \times 100\%
$$

*Why:* percent change always means "relative to something". The start is that something.

| Start chosen | Cover then (ha) | Change to 330 ha | Story it tells |
| --- | --- | --- | --- |
| 2010 | 300 | $+10\%$ | "Recovering" |
| 1995 | 200 | $+65\%$ | "Booming" |
| 1920 | 1,000 | $-67\%$ | "Two-thirds gone" |
| Before 1850 | 1,300 to 1,500 | $-75\%$ to $-78\%$ | "About three-quarters gone" |

**Step 3: Check which pressure was already acting at each start.**  
*Why:* a start taken after heavy clearing has the loss built into it. Here even the 1920 figure lies below the older range, so clearing was already well advanced.

**Step 4: State the conclusion with its starting point attached.**  
"Cover has risen slightly since 2010 but remains about three-quarters below its pre-1850 range."  
*Why:* both facts are true, and each answers a different question.

#### Representational: the same coast as a graph

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 360" width="100%" role="img" aria-label="Mangrove cover falls far below its older natural range; a 2010 to 2025 window shows only a small rise.">  
<title>Shifting baseline on one coast, invented data (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="360" fill="`#ffffff`" />  
<text x="70" y="20" font-size="14" fill="`#111111`" font-weight="bold">One coast, invented data (svg_diagram)</text>  
<rect x="595" y="30" width="64" height="290" fill="`#f6c56f`" opacity="0.4" />  
<rect x="75" y="48" width="95" height="36" fill="`#7bc47f`" opacity="0.45" />  
<line x1="170" y1="48" x2="690" y2="48" stroke="`#2e7d32`" stroke-dasharray="6 4" />  
<line x1="170" y1="84" x2="690" y2="84" stroke="`#2e7d32`" stroke-dasharray="6 4" />  
<text x="220" y="70" font-size="13" fill="`#1b5e20`">Natural range: 1,300 to 1,500 ha (reconstructed)</text>  
<line x1="70" y1="320" x2="690" y2="320" stroke="`#333333`" />  
<line x1="70" y1="30" x2="70" y2="320" stroke="`#333333`" />  
<line x1="180" y1="327" x2="188" y2="313" stroke="`#333333`" />  
<line x1="188" y1="327" x2="196" y2="313" stroke="`#333333`" />  
<polyline points="75,70 90,55 105,76 120,60 135,80 150,56 168,68" fill="none" stroke="`#2e7d32`" stroke-width="2" />  
<polyline points="210,139 338,157 424,211 531,284 595,266 659,260" fill="none" stroke="`#1565c0`" stroke-width="3" />  
<g fill="`#1565c0`"><circle cx="210" cy="139" r="4" /><circle cx="338" cy="157" r="4" /><circle cx="424" cy="211" r="4" /><circle cx="531" cy="284" r="4" /><circle cx="595" cy="266" r="4" /><circle cx="659" cy="260" r="4" /></g>  
<g font-size="12" fill="`#111111`" text-anchor="middle"><text x="215" y="128">1,000</text><text x="338" y="146">900</text><text x="442" y="208">600</text><text x="531" y="303">200</text><text x="592" y="252">300</text><text x="668" y="248">330</text><text x="627" y="108">report's</text><text x="627" y="123">window</text><text x="627" y="140">+10%</text><text x="120" y="338">before 1850</text><text x="210" y="338">1920</text><text x="338" y="338">1950</text><text x="424" y="338">1970</text><text x="531" y="338">1995</text><text x="595" y="338">2010</text><text x="659" y="338">2025</text></g>  
<g font-size="12" fill="`#111111`" text-anchor="end"><text x="64" y="324">0</text><text x="64" y="233">500</text><text x="64" y="143">1,000</text><text x="64" y="52">1,500</text></g>  
<text x="16" y="175" font-size="12" fill="`#111111`" transform="rotate(-90 16 175)" text-anchor="middle">mangrove cover (ha)</text>  
</svg>

The orange strip is all the report showed you. Inside it, the line goes up.

#### Naming the three ideas

**Historical reference condition:** the state of a system at a *stated* past time, supported by evidence, that you choose to compare against.

**Natural range of variation:** the span over which a system moved up and down during a stated past period, when human influence was small compared with today. Ecologists Landres and colleagues frame it as conditions and their variation that are relatively unaffected by people, within a period and area suited to the goal. They also caution that no time period or area size should be assumed in advance. You have to justify the window. [uvm](https://www.uvm.edu/~jfarley/UFSC/grupos%20de%20trabalho/indices/indices%20lit/Management_of_novel_ecosystems%5B1%5D.pdf)[digitalcommons.usu.edu](https://digitalcommons.usu.edu/aspen_bib/1039)

A range matters because nature moves on its own. A storm year can knock cover down without any human cause, just as one cool week does not describe a climate.

**Shifting baseline:** the comparison point slides to a later, already degraded state, which then gets treated as normal. The fisheries scientist Daniel Pauly named the pattern in 1995: researchers tended to use the state of the fishery when their careers began as the starting point. [academic.oup.com](https://academic.oup.com/envhis/article-abstract/17/2/436/381292)

#### Abstract rule

> **A change claim is only as meaningful as its reference.** Always read it as: *"X changed by ___ relative to ___ (when, measured how), and at that time ___ pressures were already acting."*

#### Faded Example: a real coast

One compilation reports that Philippine mangroves fell from about half a million hectares in 1918 to 120,000 hectares in 1994, with 247,362 hectares estimated for 2003. [kulib.kyoto-u.ac.jp](https://repository.kulib.kyoto-u.ac.jp/dspace/bitstream/2433/175520/1/Appendix_3_Program_4.pdf)

> [!question] Your turn
>
> 1. A report starts in 1994 and ends in 2003. What percent change does it find?
> 2. Another starts in 1918 and ends in 2003. What does it find?
> 3. Is 1918 the natural state?

> [!check]- Answer & Why
>
> 1. $(247{,}362 - 120{,}000)/120{,}000 \approx +106\%$, or "more than doubled".
> 2. $(247{,}362 - 500{,}000)/500{,}000 \approx -51\%$, or "about half gone".
> 3. **Not shown.** 1918 is when a figure was recorded. That date alone says nothing about how much had been cleared earlier. `[Inference]` People had used these coasts long before then.
>
> **Caution on the numbers:** published early figures differ (roughly 400,000 to 500,000 ha), and surveys from different decades used different methods. `[Uncertain]` Part of the apparent 1994 to 2003 rise could come from how mangroves were measured. Treat the percentages as rough.

---

### First-Principles Mechanism & Misconceptions

#### Why baselines slide

Each person, survey programme, or report has a first day. Anything lost before that day is invisible from inside their own data. If loss is slow, each year's drop can also hide within ordinary ups and downs.

```mermaid
flowchart LR
    A["Gradual loss"] --> B["New observers start<br/>from a poorer state"]
    B --> C["That state is<br/>treated as normal"]
    C --> D["Targets are set lower<br/>and concern is weaker"]
    D -->|"less action"| A
```

This is a proposed **reinforcing feedback**: the loss changes what people expect, and lowered expectations can permit more loss.

There is field evidence for the perception step. In interviews with 108 fishers in Mexico's Gulf of California, Sáenz-Arroyo and colleagues (2005) found that old fishers named five times as many species as depleted than young fishers did. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC1559885)

#### The staircase: why each step looks smaller than the whole

Take three generations on our invented coast, each starting where the last one ended.

| Generation | Sees cover go (ha) | Its own percent change |
| --- | --- | --- |
| First | 1,400 to 1,000 | $-29\%$ |
| Second | 1,000 to 600 | $-40\%$ |
| Third | 600 to 330 | $-45\%$ |

No generation saw even half disappear. The total is $(330 - 1400)/1400 \approx -76\%$. Each percentage used a new, smaller start, so you cannot read the total from any one of them.

#### Misconception: "The oldest data in a report show the natural state"

> [!question] Predict  
> The oldest fishers in the Gulf of California study remembered far richer seas than the young ones. Did the old fishers' memories therefore show the untouched sea?

> [!check]- Refute and Repair  
> **Refute:** No. The authors found that even the old fishers' picture had shifted from what early European visitors described. For example, few of them mentioned the loss of pearl oyster beds that written records show had once been abundant.  
> [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC1559885)  
> **Why:** "oldest available" is decided by when someone started looking or remembering. "Natural" is a claim about which pressures were absent. One does not imply the other.
>
> **Repair:** Call it the *earliest record*. Promote it to a *reference condition* only after checking what pressures were already acting at that date.

#### Choosing a defensible reference

```mermaid
flowchart TD
    Q{"What question does<br/>the claim answer?"}
    Q -->|"What did this project change?"| B["Before and after,<br/>with matched control"]
    Q -->|"What did the offset add?"| C["Counterfactual:<br/>the world without it"]
    Q -->|"How depleted is this place?"| H{"Is the earliest record older<br/>than the main pressure?"}
    H -->|"Yes, with evidence"| R["Use a reference period<br/>and report its range"]
    H -->|"No or unknown"| S{"Can older evidence<br/>be found?"}
    S -->|"Yes"| R
    S -->|"No"| U["Report change since that year only.<br/>Depletion is unverifiable"]
```

A defensible historical reference is:

- **Stated:** the year or period is named, with the reason for choosing it.
- **Placed against the pressures:** you know what was already happening then.
- **Evidenced:** maps, logbooks, photographs, cores, or interviews, with their weaknesses admitted.
- **Comparable:** the same quantity, for the same stretch of coast, with methods that can fairly be compared.
- **Honest about spread:** a range where possible, never one convenient good or bad year.

When the evidence is shaky, show the result against two or three defensible references and see whether the verdict survives.

#### Where the rule stops

- **A reference is not a promise.** Knowing that 1,400 ha once existed does not show that stopping the clearing will bring it back, or how fast. Responses can be delayed, and the route back need not retrace the route down.
- **A reference is not automatically the target.** Seas, temperatures, or land use may have changed. You can use an old state to measure loss and still argue separately about what is achievable.
- **Older does not make every new loss look bigger.** Clearing 30 ha is $9\%$ of today's 330 ha but only $2\%$ of 1,400 ha. Report both the share of what remains being lost *and* how little remains compared with the reference.

---

### Contrasting Cases

#### Case A: a climate projection

The same temperature can carry two different numbers. Europe's Copernicus climate service uses 1850 to 1900 as a stand-in for conditions before large-scale industry, because it is the earliest feasible global reference period from instruments. It also reports against 1991 to 2020. For 2025, it gave 0.59°C above the 1991–2020 average and 1.47°C above the 1850–1900 estimate. [climate.copernicus.eu](https://climate.copernicus.eu/about-data-and-methods)[climate.copernicus.eu](https://climate.copernicus.eu/surface-air-temperature-december-2025)

The gap is a standard 0.88°C, itself an estimate. So a projection of "$+1.5\ ^\circ\text{C}$ relative to 1991 to 2020" means about $+2.4\ ^\circ\text{C}$ relative to 1850 to 1900. Never compare two warming numbers until their references match. [climate.copernicus.eu](https://climate.copernicus.eu/GCH2025-about-data-and-methods)

#### Case B: a trophic cascade (invented)

*Sea otters* eat *sea urchins* (spiny grazers), and urchins eat *kelp* (tall seaweed). Otters vanished from a bay long ago. Surveys begin afterwards and find many urchins and little kelp. A programme removes some urchins, kelp rises slightly, and the report announces a "restored" bay.

The rise may be real. "Restored" is unsupported, because the reference already lacks the top predator. Bringing otters back would not by itself guarantee a smooth return to the earlier kelp cover.

#### Case C: a forest carbon claim (invented)

An old forest held 250 tonnes of carbon per hectare. Logging cut it to 90. A project begins, and the stock reaches 120.

| Question | Compare with | Result (t C/ha) |
| --- | --- | --- |
| Did stock rise during the project? | Project start: 90 | $+30$ |
| Is the forest back to its old state? | Old forest: 250 | No, $130$ short |
| What did the project *add*? | Without project it would have reached 115 | $+5$ |

Only the last row bears on an offset credit: $5 \times 44/12 \approx 18$ tonnes of CO₂ per hectare, before discounting for leakage or reversal risk. A credit for 30 t C would be **overstated**. A historical reference (what used to be there) and a counterfactual (what would have happened otherwise) are different things.

#### Non-example: a recent start that is fine

A study measures a site and a matched control for two years before a wharf is built and two years after. It claims only: "relative to the control, the wharf caused this much seagrass loss."

This recent "before" is **not** a shifting baseline error, because the claim is about one wharf's effect. It becomes one if the authors add, "so the seagrass was healthy before construction."

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain, to someone who has not studied this, how starting a record late can make serious loss look minor.

> [!check]- Answer & Why  
> The first data point is treated as "normal". Losses before it are not in the data, so change is measured only from an already reduced state. A further drop, or even a small rise, then looks unimportant while the total distance from the earlier state is large. A strong answer mentions both the **missing earlier loss** and the **reuse of the degraded state as the new normal**.

> [!question] 2. Discrimination  
> Label each comparison point:  
> (i) "River fish moved between 40 and 60 tonnes a year over three decades before the dam and large-scale fishing."  
> (ii) "Without our tree planting, this field would have stayed grass."  
> (iii) "In 1960 the reef had 45% coral cover, according to dated photographs."  
> (iv) "Our staff have never seen more than a few turtles, so a few is normal."

> [!check]- Answer & Why  
> (i) **Natural range of variation:** a span over a stated period before the main pressures, assuming other human influences were small.  
> (ii) **Counterfactual baseline:** a world that did not happen, not a past state.  
> (iii) **Historical reference condition:** a dated, evidenced past state. It is not yet shown to be natural.  
> (iv) **Shifting baseline:** personal experience of unknown starting condition is being turned into "normal".

> [!question] 3. Novel transfer (invented data)  
> A lake study says: "Catch per boat per day has been stable at about 10 kg since 2015, so the fishery is healthy. A new intake pipe would lower it by only 1 kg." Old logbooks show 40 kg in 1965.  
> Give your verdict on "healthy", quantify what is hidden, comment on the 1 kg, and say what evidence you would request.

> [!check]- Answer & Why
>
> - **Verdict:** "stable since 2015" may be supported; "healthy" is not.
> - **Hidden change:** $(10 - 40)/40 = -75\%$ since 1965.
> - **The pipe:** 1 kg is $10\%$ of the present catch but $2.5\%$ of the 1965 figure. The smaller percentage does not make it safe. It takes a tenth of what is left of a catch already down three-quarters.
> - **Request:** what fishing pressure existed in 1965; records before then; whether boats, nets, and fishing time are comparable (better gear could hide an even larger fall in fish); several years of values to give a range; and, for the pipe's own effect, a matched control.

> [!question] 4. Spiral link to ch02.it07 (invented data)  
> A projection gives 18 very hot days a year in 2050. A town averaged 4 such days a year in 1951 to 1980 and 12 in 1991 to 2020. Compute both changes. Which is "correct"?

> [!check]- Answer & Why  
> From 1991 to 2020: $(18 - 12)/12 = +50\%$. From 1951 to 1980: $(18 - 4)/4 = +350\%$.
>
> Both are correct arithmetic. The first answers "how much more than people are used to now?" and the second "how much more than the earlier climate?" The threshold must be the same in all three periods, and each figure must name its reference. Using a multi-decade period keeps one unusual year of weather from standing in for climate.

---

### Retention Anchors

**Primitives**

- **Historical reference condition:** a dated, evidenced past state chosen for comparison.
- **Natural range of variation:** the ups and downs of a system over a justified period of low human influence.
- **Shifting baseline:** a degraded state quietly becomes "normal".

**Causal edges**

- Record starts late → earlier loss is missing → remaining loss looks small.
- Each generation resets the start → modest-looking steps hide a large total.
- Lower expectations → weaker targets → more room for loss (proposed feedback).

**Refuted**

- "The oldest data are the natural state." They are only the earliest record.
- "An increase means recovery." It depends on the increase from what, to what.
- "One year shows what is normal." One year cannot show a range.
- "A gain since project start is what an offset removed." Removal is judged against the counterfactual.
- "Stop the pressure and it returns the way it left." A reference does not show the path back.

**One question to carry:** *Compared with what, and what had already happened by then?*
