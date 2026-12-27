## Tiny Schools at the Top and the Bottom

### Advance Organizer

**Domain map:** Chapter 5, *Noise: What Luck Alone Can Do*.

**What you already have:** In *Coin Steps*, the drift in a **count** grew like $\sqrt{n}$, so the wiggle in a **percentage** shrank like about $1/\sqrt{n}$, where $n$ is the number of cases.

**Problem solved here:** Rankings of schools, hospitals, towns, stores and products invite you to copy whoever is on top. This unit shows what a ranking looks like when groups differ only in size and luck.

> [!question] Entry Prediction  
> A district has 160 small schools (4 exam takers each) and 160 large schools (16 exam takers each). Teaching and pupils are identical everywhere: every pupil passes with chance 1/2, like a coin flip.
>
> Schools are ranked by pass rate. Which size will mostly fill the **top**? Which will mostly fill the **bottom**?

> [!check]- Answer & Why  
> **Small schools will mostly fill both.** With only 4 pupils, one or two lucky or unlucky results move the rate a long way. A rate far from 50% with 16 pupils needs many results to lean the same way, which happens much less often.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a broken study

> **"Small schools get the best results."** A reporter lists the district's top scorers, finds mostly small schools, and recommends splitting up the large ones.

The reporter looked at only one end of the ranking. That is a **selection filter**: the middle and bottom never reached the story.

A small school has 16 equally likely pass/fail patterns (2 × 2 × 2 × 2):

| Pupils passing | Pass rate | Patterns out of 16 | Expected schools out of 160 |
| --- | --- | --- | --- |
| 0 | 0% | 1 | 10 |
| 1 | 25% | 4 | 40 |
| 2 | 50% | 6 | 60 |
| 3 | 75% | 4 | 40 |
| 4 | 100% | 1 | 10 |

About 10 small schools will score a perfect 100%. For a large school, the chance of 16 passes out of 16 is 1 in 65,536, so you should expect none.

#### Representational: the whole ranking

The large-school figures below come from the same kind of pattern counting, applied to 16 pupils.

| Pass rate | Small (4 pupils) | Large (16 pupils) |
| --- | --- | --- |
| 75% or higher | 50 | about 6 |
| Between 25% and 75% | 60 | about 148 |
| 25% or lower | 50 | about 6 |
| **Total** | **160** | **160** |

Read it in both directions:

- **Of the small schools**, 50 of 160 (about 31%) land in the top band. Of the large schools, about 6 of 160 (about 4%) do.
- **Of the top-band schools**, 50 of 56 (about 89%) are small, although small schools are only 50% of all schools.
- **The bottom band looks the same:** about 89% small.
- **The expected average is 50% for both sizes.** Size changed the spread, not the level.

#### Abstract: three ideas

1. **Small-sample volatility:** a rate built from few cases can swing far from the underlying chance through luck alone.
2. **Extremes cluster in small groups:** when groups of different sizes are ranked by rate, luck alone puts a disproportionate number of small groups at **both** ends.
3. **Funnel-shaped scatter:** plot each group's rate against its size, and the dots spread widely on the small side and narrow toward the average on the large side.

For rates near 50%, most luck-only results (roughly 19 in 20) fall within the shared rate plus or minus about $1/\sqrt{n}$:

| Group size $n$ | Luck margin | Funnel edges around 50% |
| --- | --- | --- |
| 16 | 25 points | 25% to 75% |
| 100 | 10 points | 40% to 60% |
| 400 | 5 points | 45% to 55% |
| 1,600 | 2.5 points | 47.5% to 52.5% |

Making the group **4 times** larger only **halves** the margin.

The plot below uses illustrative data. Schools **S** and **L** both score 70%, but only L is far outside the funnel.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 350" width="100%" role="img" aria-label="Funnel-shaped scatter of school pass rate against pupils tested">  
<title>Funnel-shaped scatter of pass rate by school size (svg_diagram)</title>  
<g stroke="currentColor" fill="none" stroke-width="1">  
<path d="M60 30 V300 H610" />  
<path d="M60 165 H600" stroke-dasharray="5 5" opacity="0.6" />  
<path d="M195 300 v5 M330 300 v5 M465 300 v5 M600 300 v5 M55 30 h5 M55 165 h5 M55 300 h5" />  
</g>  
<polyline fill="none" stroke="currentColor" stroke-width="2" opacity="0.7" points="65.4,30 72.2,75 81.6,97.5 93.8,111 108.6,120 146.4,131.3 195,138 324.6,145.7 405.6,148.1 600,151.5" />  
<polyline fill="none" stroke="currentColor" stroke-width="2" opacity="0.7" points="65.4,300 72.2,255 81.6,232.5 93.8,219 108.6,210 146.4,198.8 195,192 324.6,184.3 405.6,181.9 600,178.5" />  
<g fill="currentColor" opacity="0.65">  
<circle cx="70.8" cy="97.5" r="3.5" /><circle cx="70.8" cy="232.5" r="3.5" /><circle cx="73.5" cy="84" r="3.5" /><circle cx="76.2" cy="232.5" r="3.5" /><circle cx="81.6" cy="197.4" r="3.5" /><circle cx="84.3" cy="127.2" r="3.5" /><circle cx="92.4" cy="210.9" r="3.5" /><circle cx="100.5" cy="138" r="3.5" /><circle cx="114" cy="197.4" r="3.5" /><circle cx="124.8" cy="132.6" r="3.5" /><circle cx="141" cy="186.6" r="3.5" /><circle cx="168" cy="146.1" r="3.5" /><circle cx="208.5" cy="181.2" r="3.5" /><circle cx="249" cy="151.5" r="3.5" /><circle cx="303" cy="175.8" r="3.5" /><circle cx="357" cy="156.9" r="3.5" /><circle cx="411" cy="170.4" r="3.5" /><circle cx="492" cy="159.6" r="3.5" /><circle cx="546" cy="173.1" r="3.5" /><circle cx="586.5" cy="162.3" r="3.5" />  
</g>  
<circle cx="87" cy="111" r="6" fill="`#2b7bba`" />  
<circle cx="465" cy="111" r="6" fill="`#d9534f`" />  
<path d="M92 107 L130 75" stroke="currentColor" fill="none" />  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="134" y="73">S: 14 of 20 passed (inside)</text>  
<text x="465" y="95" text-anchor="middle">L: 210 of 300 passed (outside)</text>  
<text x="260" y="133">luck-only funnel edge</text>  
<text x="600" y="203" text-anchor="end">dashed line: shared rate</text>  
<text x="50" y="34" text-anchor="end">100%</text>  
<text x="50" y="169" text-anchor="end">50%</text>  
<text x="50" y="304" text-anchor="end">0%</text>  
<text x="195" y="320" text-anchor="middle">100</text>  
<text x="330" y="320" text-anchor="middle">200</text>  
<text x="465" y="320" text-anchor="middle">300</text>  
<text x="600" y="320" text-anchor="middle">400</text>  
<text x="330" y="342" text-anchor="middle">pupils tested in the school</text>  
<text transform="translate(14 165) rotate(-90)" text-anchor="middle">pass rate</text>  
</g>  
</svg>

### First-Principles Mechanism & Misconceptions

#### Why it happens

In a group of 4, each pupil is worth 25 percentage points. In a group of 400, each pupil is worth a quarter of a point. A large group contains many lucky and unlucky results that partly cancel. The count can still drift further in a large group, but the drift grows more slowly than the group does.

The headline and the luck account are two different causal stories:

```mermaid
flowchart LR
  subgraph H["Headline story: size changes the level"]
    S1["Small school"] --> Q["Pupils learn more"]
    Q --> T1["Crowds the top"]
    Q --> B1["Scarce at the bottom"]
  end
  subgraph L["Luck story: size changes the spread"]
    S2["Small school"] --> W["Rate swings widely"]
    W --> T2["Crowds the top"]
    W --> B2["Crowds the bottom"]
  end
```

**Discriminating test:** look at the bottom. Both stories predict small schools at the top, but they disagree about the other end.

#### Misconception: "An extreme rate reveals something special"

> [!question] Predict  
> Hillview School had 5 exam takers and all 5 passed. It ranks first among 320 schools of the same size. The district-wide chance of passing is 1/2. Should the district copy Hillview's methods?

> [!check]- Answer & Why  
> **Refute:** this result is not good enough grounds. The chance of 5 passes out of 5 is $1/2 \times 1/2 \times 1/2 \times 1/2 \times 1/2 = 1/32$. Among 320 such schools, you expect about 10 perfect scores with nothing special going on.
>
> **Repair:** ask how many cases produced the rate, whether it lies outside the funnel, and whether small groups also fill the bottom. Hillview *may* have excellent teaching. This number alone cannot show it.

#### Repairing the school-size comparison

Compare **all** pupils in small schools with **all** pupils in large schools, using totals. In the district above, that means 640 pupils against 2,560. The luck margins are about 4 points and 2 points, far tighter than any single school's.

#### Boundary conditions

| Situation | What still holds, and what changes |
| --- | --- |
| Small schools really are better | Both things can be true. Size can raise the level **and** widen the swings, so check the pooled totals as well as the ends. |
| "We have a huge sample" | More cases shrink luck. They do **not** remove confounding or a selection filter. If small schools are mostly in richer areas, millions of pupils will not separate size from income. |
| A dot lies outside the funnel | Investigate it. It is not proof of quality: unequal case mix, selective admission or cheating could explain it. Among many dots, some also fall outside by luck. |
| Outcomes move together | A flu outbreak can affect a whole class at once. Swings can then be wider than the coin-flip funnel shows. |
| Rates far from 50%, especially rare events | The pattern remains, but $1/\sqrt{n}$ is a poor guide and is much too wide for very rare events. Compare expected and observed counts. |
| Experiments, where a coin flip decides who gets what | Random assignment does not stop small groups from swinging. With 10 people per group, large gaps can arise by luck. |

A published real-data account is Howard Wainer's 2007 article *The Most Dangerous Equation*, which describes this pattern in school test scores and in county kidney-cancer rates.

### Contrasting Cases

#### Worked example: rank order is not surprise order

Two clinics are compared with a shared recovery rate of 50%. Aster has 11 recoveries among 16 patients. Birch has 248 among 400. A headline praises Aster as the better clinic.

| Step | Aster | Birch | Why this step |
| --- | --- | --- | --- |
| 1. Compute the rate | about 69% | 62% | Puts different sizes on one scale |
| 2. Find the margin, $1/\sqrt{n}$ | 1/4 = 25 points | 1/20 = 5 points | Size sets how far luck can reach |
| 3. Find the funnel edges | 25% to 75% | 45% to 55% | Shows the usual luck-only range |
| 4. Compare | inside | outside | Separates "high" from "hard to get by luck" |

**Verdict:** Aster ranks higher, but Birch is the result that needs an explanation. Even for Birch, check which patients it treats before crediting its care.

> [!question] Faded Example  
> The shared rate is 50%. Cedar has 38 recoveries among 64 patients (about 59%). Dahlia has 912 among 1,600 (57%). Find each margin and funnel range, then say which result needs an explanation.

> [!check]- Answer & Why
>
> - **Cedar:** margin $1/8$ = 12.5 points, range 37.5% to 62.5%. About 59% is **inside**.
> - **Dahlia:** margin $1/40$ = 2.5 points, range 47.5% to 52.5%. 57% is **outside**.
>
> Dahlia needs the explanation despite ranking below Cedar, because a gap of 7 points is hard for luck to produce with 1,600 patients. It does not yet tell you the cause.

#### Two examples and a non-example

|  | Example: disease rates | Example: product ratings | Non-example: large outlier |
| --- | --- | --- | --- |
| Observation | Towns of 1,000 top and bottom a disease ranking | "100% positive" from 3 reviews tops a list | A hospital has 12% complications over 4,000 operations; the average is 5% |
| Luck check | At a true rate of 1 per 1,000, about 37 in 100 such towns expect zero cases, and about 8 in 100 expect 3 or more | If each review is positive with chance 0.8, three in a row occurs about half the time (0.8 × 0.8 × 0.8 = 0.512) | The gap is far larger than the usual swing for this many cases |
| Reading | Zero and triple rates need no special cause | A perfect score is weak evidence of a special product | Small-group luck is not a credible explanation; investigate case mix and care |

For comparison, a city of 1,000,000 at the same disease rate expects 1,000 cases, with a typical drift of only a few dozen. Its rate stays close to 1 per 1,000.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A school of 2,500 pupils can drift by more **pupils** than a school of 25. Why does its pass **rate** still swing less? Use numbers, with a shared rate of 50%.

> [!check]- Answer & Why  
> For 25 pupils, the margin is $1/5$ = 20 points, or 5 pupils. For 2,500 pupils, it is $1/50$ = 2 points, or 50 pupils. The count margin grew 10 times while the school grew 100 times, so the share margin became 10 times smaller.

> [!question] 2. Discrimination  
> The shared rate is 50%. School A scores 64% with 36 pupils. School B scores 64% with 900 pupils. Do they provide the same evidence that something beyond luck is involved?

> [!check]- Answer & Why  
> **No.** A's margin is $1/6$, about 17 points, giving roughly 33% to 67%, so 64% is inside. B's margin is $1/30$, about 3 points, giving roughly 47% to 53%, so 64% is far outside. The rates match but the sizes do not. B still needs a check for case mix or other causes.

> [!question] 3. Novel transfer  
> A retail report says: "9 of our 10 branches with the lowest complaint rates are among the smallest. We should shrink every branch." What should you check before accepting this?

> [!check]- Answer & Why
>
> - **Check the 10 highest complaint rates.** If small branches crowd that end too, wider luck swings explain the clustering.
> - **Pool totals by size:** total complaints divided by total customers, for all small and all large branches.
> - **If a gap remains, look for confounders** such as location or the kind of products sold. A gap between pooled rates is still only an association. It does not show that shrinking a branch would reduce complaints.

> [!question] 4. Spiral link  
> Ice cream sales and drownings rise together. Small schools and high scores appear together in a top-10 list. Why does neither pattern show direct causation, and how do the explanations differ?

> [!check]- Answer & Why  
> **Ice cream and drownings:** hot weather is a common cause that raises both.
>
> **Top-10 schools:** no common cause is required. Small size widens the swing in rates, and looking only at the top filters out the small schools at the bottom. Size need not change the average score at all.

### Retention Anchors

**Primitives**

- Always ask: **"This rate is out of how many?"**
- Rough luck margin near 50%: $1/\sqrt{n}$.
- Four times the cases gives half the margin.
- A funnel is wide for small groups and narrow for large ones.

**Causal edges**

- Fewer cases → wider swings in rates → more small groups at **both** ends.
- Looking at only one end → a misleading link between size and performance.

**Refuted misconceptions**

- "The top rate marks the most special group." Rank is not the same as surprise.
- "Small groups appear at the top, so smallness helps." Check the bottom and the pooled totals.
- "Outside the funnel proves quality." It only justifies looking for a cause.
- "A large sample fixes everything." It shrinks luck, not confounding or selection.
