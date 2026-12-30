## Moving Workers: Structural Transformation

### Advance Organizer

**Domain map:** income per person → capital accumulation → diminishing returns → productivity → **where people work** → why economies diverge.

The previous unit showed that piling more tractors and machines onto the same work yields shrinking gains. This unit adds a second source of growth: **the same people doing different work**.

| Term | Plain meaning |
| --- | --- |
| **Sector** | A broad type of work: farming, industry, or services (selling, transport, banking, teaching) |
| **Manufacturing** | Factory work. It is only one part of *industry*, which also includes construction, mining and utilities |
| **Output per worker** (productivity) | Value a group produces ÷ number of people producing it |

**Problem solved:** a government says "our economy became more productive." You need to know whether sectors got better, workers moved, or both, and whether the movement went the right way.

**Refresher (percentages and points):** a farm job share falling from 60% to 40% is a drop of 20 percentage points, but a 33% drop in the share itself.

> [!question] Entry Prediction  
> An island has 100 workers. 60 farm, each producing 2 units a year. 40 work in factories, each producing 8. Next year 20 farmers take factory jobs. **No farm and no factory gets any better.** Does average output per worker rise, fall, or stay the same? By how much?

> [!check]- Answer & Why  
> It rises from 4.4 to 5.6, about 27%. Each mover goes from producing 2 to producing 8. The average depends on what each sector produces per worker **and** on how many people are in each one.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete case

|  | Farm workers | Factory workers | Total output | Average per worker |
| --- | --- | --- | --- | --- |
| Before | 60 × 2 = 120 | 40 × 8 = 320 | 440 | **4.4** |
| After | 40 × 2 = 80 | 60 × 8 = 480 | 560 | **5.6** |

The difference in output per worker between sectors (8 against 2) is a **sector productivity gap**. A lasting movement of workers and output between sectors as an economy develops is **structural transformation**.

#### Step 2: Picture the direction of each move

```mermaid
flowchart LR
    F["Farming<br/>output per worker: 2"]
    M["Factory<br/>output per worker: 8"]
    V["Street selling<br/>output per worker: 1.5"]
    F -->|"each mover: +6"| M
    F -->|"each mover: -0.5"| V
    M -->|"each mover: -6.5"| V
```

The sign of a move is **destination productivity minus origin productivity**. The label "left the farm" does not tell you the sign.

#### Step 3: Abstract rule

Let $s_i$ be sector $i$'s share of all workers and $y_i$ its output per worker. The economy's average $y$ adds up share × productivity across sectors:

$$
y = \sum_i s_i \, y_i
$$

The symbol $\sum_i$ means "do this for every sector, then add." Label the start year 0 and the end year 1. The change in the average splits exactly into two parts:

$$
y_1 - y_0 = \underbrace{\sum_i s_{i0}\,(y_{i1} - y_{i0})}_{\text{within: sectors improve}} + \underbrace{\sum_i y_{i1}\,(s_{i1} - s_{i0})}_{\text{shift: workers move}}
$$

- **Within effect:** holds job shares at their starting values and asks how much each sector improved.
- **Shift effect:** takes end-year productivity and asks what the change in job shares added or removed.

Other ways of choosing the years divide the total slightly differently between the two parts. The total is the same.

#### Worked example: sectors improve and workers move

Ten years on, the island's farmers have better tools and its factories better machines.

| Sector | $s_0$ | $y_0$ | $s_1$ | $y_1$ |
| --- | --- | --- | --- | --- |
| Farming | 0.6 | 2 | 0.4 | 3 |
| Factory | 0.4 | 8 | 0.6 | 9 |

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Start average | $0.6(2) + 0.4(8) = 4.4$ | Sets the baseline |
| 2. End average | $0.4(3) + 0.6(9) = 6.6$ | Gives the total change to explain: 2.2 |
| 3. Within | $0.6(3-2) + 0.4(9-8) = 1.0$ | Freezes job shares, so only improvement counts |
| 4. Shift | $3(0.4-0.6) + 9(0.6-0.4) = 1.2$ | Credits the destination and subtracts the origin |
| 5. Check | $1.0 + 1.2 = 2.2$ | Confirms nothing is missing |

**Reading:** movement supplied $1.2 / 2.2 \approx 55\%$ of the growth.

#### Reading a gap from real data

A shortcut needs only two published percentages:

$$
\frac{\text{sector output per worker}}{\text{economy average}} = \frac{\text{sector share of GDP}}{\text{sector share of jobs}}
$$

For the Philippines, GDP shares in 2025 were about 7.9% agriculture, 28.3% industry and 63.8% services. Job shares in early 2025 were about 20% agriculture, 18% industry and 62% services. [Wikipedia](https://en.wikipedia.org/wiki/Economy_of_the_Philippines)[wto](https://www.wto.org/english/tratop_e/ts4d_e/case_studies_e/philippines.pdf)

| Sector | GDP share ÷ job share | Compared with the average worker |
| --- | --- | --- |
| Agriculture | 7.9 ÷ 20 ≈ 0.40 | Less than half |
| Industry | 28.3 ÷ 18 ≈ 1.57 | About one and a half times |
| Services | 63.8 ÷ 62 ≈ 1.03 | About average |

Industry output per worker is roughly four times agriculture's. This is a rounded snapshot that pairs annual output with early-year jobs, and it describes **industry**, not factories alone.

### First-Principles Mechanism & Misconceptions

#### Why gaps create growth, and why they persist

A worker is the same single unit of labour wherever she works, but the tools, methods and scale around her differ. Moving her to where an hour produces more raises total output without any new invention.

In a smoothly working economy, people would move until gaps mostly closed. Large gaps persist when moving is costly or blocked: city housing is expensive, hiring is limited, family land is lost by leaving, or the worker lacks the schooling the job needs.

#### Boundary conditions

- **A mover may not reach the destination's average.** What counts is what the *extra* worker adds (one-more-unit reasoning). The twentieth new hire in a crowded factory may add much less than 8.
- **The origin can change too.** If farms are crowded, those who stay may each produce more after others leave.
- **Measured gaps can overstate real ones.** Farmers may work fewer hours, and food eaten at home is easily undercounted. Research by Gollin, Lagakos and Waugh (2014) found that adjusting for such factors shrinks the farm gap substantially but does not remove it.
- **The source runs down.** As the farm share gets small and gaps narrow, there is less left to gain from moving.

#### Misconception 1: "Growth comes only from each sector improving"

**Predict:** if every sector's productivity is frozen, growth should be zero.

**Refute:** the island grew from 4.4 to 5.6 with both sectors frozen.

**Repair:** the average has two levers, productivity inside sectors ($y_i$) and the mix of workers across them ($s_i$). Check both.

#### Misconception 2: "Every move out of farming raises productivity"

> [!question] Faded example: predict, then finish the calculation  
> Another country has three sectors. Farming and factories **both improve** over the decade.
>
| Sector | $s_0$ | $y_0$ | $s_1$ | $y_1$ |
| --- | --- | --- | --- | --- |
| Farming | 0.4 | 3 | 0.3 | 3.6 |
| Factory | 0.3 | 10 | 0.2 | 12 |
| Street services | 0.3 | 4 | 0.5 | 3.5 |
>
> Given: start average $= 5.4$ and within effect $= 0.69$. Find the end average and the shift effect. Did the economy become more productive?

> [!check]- Answer & Why  
> End average: $0.3(3.6) + 0.2(12) + 0.5(3.5) = 5.23$.
>
> Shift: $3.6(-0.1) + 12(-0.1) + 3.5(+0.2) = -0.86$.
>
> Check: $0.69 - 0.86 = -0.17 = 5.23 - 5.4$.
>
> The average **fell** about 3%. Workers left farms and factories for work that produced less than the factory jobs lost and grew more crowded as they arrived. Improvement inside two sectors was more than cancelled by movement.

**Repair:** ask "moved **to what**?" This has happened in real economies. McMillan and Rodrik found that after 1990, workers moved from low- to high-productivity sectors in Asia, but the opposite way in Latin America and Africa. A later update found that in Africa this shift began adding to productivity after 2000, so the pattern is not fixed. [nber](https://www.nber.org/papers/w17143.ack)[hks.harvard.edu](https://www.hks.harvard.edu/publications/globalization-structural-change-and-productivity-growth-update-africa)

#### Premature deindustrialisation

As countries grew richer, the factory share of jobs usually rose, peaked, then fell as services expanded. **Premature deindustrialisation** means the peak arrives at a much lower job share and a much lower income than it did for earlier industrialisers.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 320" role="img" aria-label="Schematic: an early industrialiser has a high factory job share peak at high income, a late one has a low peak at low income" style="width:100%;height:auto;font-family:sans-serif">  
<title>Factory job share humps, schematic (svg_diagram)</title>  
<text x="320" y="22" text-anchor="middle" font-size="15" fill="currentColor">Factory job share: schematic, not to scale (svg_diagram)</text>  
<line x1="60" y1="270" x2="610" y2="270" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="270" x2="60" y2="45" stroke="currentColor" stroke-width="1.5" />  
<path d="M 70 260 C 200 250, 270 70, 390 70 C 480 70, 530 150, 600 185" fill="none" stroke="`#2f7fd1`" stroke-width="3" />  
<path d="M 70 262 C 120 250, 150 190, 205 190 C 265 190, 320 225, 420 245" fill="none" stroke="`#d9772b`" stroke-width="3" stroke-dasharray="8 5" />  
<circle cx="390" cy="70" r="5" fill="`#2f7fd1`" />  
<circle cx="205" cy="190" r="5" fill="`#d9772b`" />  
<text x="405" y="62" font-size="13" fill="currentColor">Early: high, late peak</text>  
<text x="130" y="175" font-size="13" fill="currentColor">Premature: low, early peak</text>  
<text x="335" y="300" text-anchor="middle" font-size="13" fill="currentColor">Income per person →</text>  
<text x="25" y="160" text-anchor="middle" font-size="13" fill="currentColor" transform="rotate(-90 25 160)">Share of jobs in factories →</text>  
</svg>

| Country | Factory job share pattern | Real income per person when decline began |
| --- | --- | --- |
| Britain | Peaked near 45% before World War I | Early industrialisers: about $9,000–11,000 (1990 prices) |
| Brazil | Rose only from 12% to 15% over 1950–1980 | About $5,000 |
| India | Peaked at just 13% in 2002 | About $2,000 [newtimes](https://www.newtimes.co.rw/article/98933/the-perils-of-premature-de-industrialization/amp) |

These figures come from a Rodrik article of about 2013, so they show the historical pattern, not today's levels.

The Philippines shows a related form, a low plateau more than a sharp hump: the factory job share stayed around 10% for over five decades. [econ.upd.edu.ph](https://pre.econ.upd.edu.ph/index.php/pre/article/download/909/809)

**Causal account.** Rodrik points to technology and international trade: [archive.ourworldindata.org](https://archive.ourworldindata.org/20261123-231153/growth-and-structural-transformation-are-emerging-economies-industrializing-too-quickly.html)

1. Machines let factories produce more with fewer people. If sales do not grow as fast as output per worker, factory jobs shrink.
2. Cheaper imports from very productive producers can take over sales that local factories would have made.

The pattern is uneven: Asian countries and manufacturing exporters were largely spared, while Latin America was hit hard. [nber](https://www.nber.org/papers/w20935.ack)

**Why it matters:** factories have historically absorbed many workers without advanced schooling into comparatively productive jobs. If that door narrows early, workers leaving farms may land in low-output services, and the shift effect weakens or turns negative.

#### Peak test

| Check | Trap it prevents |
| --- | --- |
| Is it **manufacturing**, not all industry? | A construction boom disguising a factory decline |
| Is it **jobs**, not output? | Factory output can hold up while factory jobs fall |
| Is the fall **sustained** over years? | One bad month read as a peak. A Philippine monthly survey recorded 424,000 fewer manufacturing workers in December 2025 than in November, which alone cannot establish a trend |
| How **high** was the peak, and at what **income**? | Calling every decline "premature" [psa](https://psa.gov.ph/system/files/iesd/Press-Release-for-December-2025-LFS.pdf) |

### Contrasting Cases

| Case | What happened | Verdict | Deciding feature |
| --- | --- | --- | --- |
| South Korea, 1960s–1980s | Large flow from farms to factories; factory job share reached roughly 28% | Growth-raising structural transformation | Destination far more productive and able to hire at scale |
| Latin America after 1990 | Workers moved toward less productive activities | Growth-reducing structural change | Wrong direction of movement |
| Britain after its peak | Factory share fell from a very high level at comparatively high income | Deindustrialisation, **not** premature | High, late peak |
| India after 2002 | Factory share fell from 13% at low income | Premature deindustrialisation | Low, early peak |
| **Non-example:** farmers get tractors, nobody changes sector | Farm output per worker rises | Within-sector growth, **not** structural transformation | Job shares unchanged |

The labels describe patterns. They do not by themselves show what caused them, or that a different policy would have done better. That needs a counterfactual baseline.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain, without formulas, how average output per worker can rise when no sector improves. State the condition that must hold.

> [!check]- Answer & Why  
> Workers move from a lower-output sector to a higher-output one, so more people are counted at the higher level. The condition: what each mover adds at the destination must exceed what is lost at the origin. A higher destination *average* suggests this but does not guarantee it.

> [!question] 2. Discrimination  
> Which country shows premature deindustrialisation?
>
> - **P:** factory job share peaked at 30% at income $10,000, now 18%.
> - **Q:** peaked at 12% at income $2,500, then fell steadily for 15 years to 9%.
> - **R:** fell from 16% to 14% in one month.
>
> All incomes are in the same constant prices.

> [!check]- Answer & Why  
> **Q.** Its peak was low, came at low income, and the fall lasted. P deindustrialised from a high peak at a high income. R gives no basis for any verdict: one month may be seasonal or survey noise, and there is no information on a peak or on income.

> [!question] 3. Novel transfer  
> A national plan reports: "Output per worker rose, so our workers are better placed." In an economy of 100 workers, 10 factory workers (output 8 each) lost their jobs. 2 were hired by a new mine (output 40 each) and 8 took up street selling (output 2 each). All other workers were unchanged. Compute the change in the average and judge the claim.

> [!check]- Answer & Why  
> Output gained at the mine: $2 \times 40 = 80$. From selling: $8 \times 2 = 16$. Lost from factories: $10 \times 8 = 80$. Net: $+16$, or $+0.16$ per worker.
>
> The first half is true: the average rose. The conclusion does not follow: 8 of the 10 movers now produce a quarter of what they did. A very productive sector that hires few people can lift the average while most movers land somewhere worse. Ask who moved where, and how many the growing sector can absorb. Output per worker is also not the same as pay, which needs separate evidence.

> [!question] 4. Spiral link: tractors and diminishing returns  
> A crowded farm sector can get more tractors, or some of its workers can move to factory jobs. Why might each additional round of tractors add less, and can moving workers escape diminishing returns forever?

> [!check]- Answer & Why  
> With the same land and workers, each extra tractor has less useful work left to do, so it adds less output. Moving workers is a different source of gain because it changes the mix of work, not just the equipment. It is also limited: factories that take more workers without more equipment face diminishing returns themselves, gaps narrow, and fewer farmers remain to move. Sustained growth still needs productivity to rise inside sectors.

### Retention Anchors

**Primitives**

- Average output per worker = sum of (job share × output per worker).
- **Sector productivity gap:** output per worker differs across types of work.
- **Structural transformation:** workers and output shift lastingly between sectors.
- **Premature deindustrialisation:** factory job share peaks low and at low income.

**Causal edges**

- Move to higher added output → average rises.
- Move to lower added output → average falls, possibly despite sector improvements.
- Labour-saving machines and import competition → can cap factory hiring early.
- Gaps close and farm share shrinks → less growth left from moving.

**Refuted misconceptions**

- ~~Growth comes only from each sector improving.~~ The worker mix also counts.
- ~~Every move out of farming raises productivity.~~ The destination decides.
- ~~Any fall in factory jobs is premature.~~ Check the peak's height, its timing by income, and whether the fall lasts.

**Audit question:** *Who moved, from what to what, and how many can the destination absorb?*
