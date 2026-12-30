## Survival Went Up. Did Anyone Live Longer?

### Advance Organizer

**Domain map:** testing accuracy → treatment effects → risk over time → **does screening save lives?**

**Screening** means testing people who have no symptoms. Screening programs are often promoted with the claim that patients found this way survive longer. This unit shows why that figure can rise even when nobody lives an extra day.

**Refresher (ch02.it04):** a survival curve shows the share of a group still alive at each time after a chosen starting point, and a hazard ratio compares how fast deaths occur in two groups over that time. This unit asks what happens when the starting point moves.

> [!question] Entry Prediction  
> A town begins screening for a disease. Among people diagnosed with it, the share alive five years after diagnosis rises from 30% to 70%. What follows?
>
> A. People with the disease now live longer.  
> B. Screening more than doubled each patient's chance of being saved.  
> C. Neither can be concluded from these figures.
>
> Commit to one answer and a reason.

> [!check]- Answer & Why  
> **C.** "Five years after diagnosis" depends on when diagnosis happens. Screening changes that date. The percentage can rise because people die later, because they are diagnosed earlier, or both. A and B assume the first explanation without ruling out the second.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one person, two possible histories

Maria has a disease that will end her life at age 70.

- **Without screening,** symptoms appear and she is diagnosed at 67. She lives 3 years after diagnosis.
- **With screening,** a test finds the disease at 63. Treatment starts earlier but, in this example, changes nothing. She still dies at 70, now 7 years after diagnosis.

#### Representational: the two timelines

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 262" width="100%" role="img" aria-label="Two timelines (svg_diagram): screening moves diagnosis from age 67 to 63 while death stays at 70">  
<title>Same death date, earlier diagnosis (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="580" y="30" text-anchor="middle">same death date</text>  
<line x1="580" y1="40" x2="580" y2="232" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="80" y="52" font-weight="bold">Without screening</text>  
<line x1="80" y1="80" x2="430" y2="80" stroke="currentColor" stroke-width="2" />  
<line x1="430" y1="80" x2="580" y2="80" stroke="`#d9822b`" stroke-width="8" />  
<circle cx="430" cy="80" r="7" fill="`#d9822b`" />  
<text x="505" y="68" text-anchor="middle">3 years</text>  
<text x="430" y="104" text-anchor="middle">diagnosed at 67</text>  
<text x="590" y="85">dies at 70</text>  
<text x="80" y="132" font-weight="bold">With screening</text>  
<line x1="80" y1="160" x2="230" y2="160" stroke="currentColor" stroke-width="2" />  
<line x1="230" y1="160" x2="580" y2="160" stroke="`#3b82c4`" stroke-width="8" />  
<circle cx="230" cy="160" r="7" fill="`#3b82c4`" />  
<text x="405" y="148" text-anchor="middle">7 years</text>  
<text x="222" y="183" text-anchor="end">diagnosed at 63</text>  
<text x="590" y="165">dies at 70</text>  
<path d="M230 182 L230 192 L430 192 L430 182" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="330" y="212" text-anchor="middle">lead time: 4 years</text>  
<line x1="80" y1="232" x2="680" y2="232" stroke="currentColor" />  
<text x="80" y="252" text-anchor="middle">age 60</text>  
<text x="230" y="252" text-anchor="middle">63</text>  
<text x="430" y="252" text-anchor="middle">67</text>  
<text x="580" y="252" text-anchor="middle">70</text>  
<text x="680" y="252" text-anchor="middle">72</text>  
</g>  
</svg>

| Quantity | Without screening | With screening |
| --- | --- | --- |
| Age at diagnosis | 67 | 63 |
| Age at death | 70 | 70 |
| Years from diagnosis to death | 3 | 7 |
| Counts as a five-year survivor? | No | **Yes** |

#### Three terms

- **Survival measured from diagnosis:** time counted from the day a person is diagnosed. "Five-year survival" is the percentage of diagnosed people still alive five years after that day.
- **Lead time:** how much earlier screening makes the diagnosis than symptoms would have. For Maria, $67 - 63 = 4$ years.
- **Lead-time bias:** the error of counting lead time as if it were extra life.

#### Abstract: the invariant rule

Let $L$ be lead time and $E$ be extra life (how much later death occurs because of screening).

$$
\text{gain in survival from diagnosis} = L + E
$$

For Maria, $7 - 3 = 4 + 0$. The survival figure reports the sum. It does not say how much is $L$ and how much is $E$.

### First-Principles Mechanism & Misconceptions

#### Why it happens

A length of time has two ends. Survival from diagnosis can grow by moving the **end** later (more life) or the **start** earlier (more time knowing). Screening is built to move the start. Whether it also moves the end is a separate question.

```mermaid
flowchart TD
    A["Screening finds disease before symptoms"] --> B["Diagnosis date moves earlier"]
    B --> C["Time from diagnosis to death gets longer"]
    B --> D{"Does acting earlier delay death?"}
    D -->|"No"| E["No extra life"]
    D -->|"Yes"| F["Extra life"]
    F --> C
    C --> G["Five-year survival can rise"]
```

Both branches can raise five-year survival, so a rise cannot tell you which branch you are on.

#### Worked example: the same 1,000 people, two histories

All 1,000 have the disease. Screening diagnoses each one 3 years earlier and changes **no** death date.

| People | Years lived after diagnosis, found by symptoms | Years lived after diagnosis, found by screening |
| --- | --- | --- |
| 300 | 1 | 4 |
| 400 | 3 | 6 |
| 200 | 8 | 11 |
| 100 | 12 | 15 |

1. **Count five-year survivors without screening.** Only the last two rows pass 5 years: $(200 + 100)/1000 = 30\%$.
2. **Add lead time to every row.** Death is fixed, so an earlier start lengthens each stretch by exactly 3 years.
3. **Recount.** The 400-person row now passes the 5-year mark: $(400 + 200 + 100)/1000 = 70\%$.
4. **Check the end point.** Every person dies on the same date as before. Extra life is zero.
5. **Interpret.** The ratio $70/30 \approx 2.3$ looks like a large benefit. It is produced entirely by moving the clock.

Average survival from diagnosis also rises, from 4.3 to 7.3 years. The 3-year difference is the lead time.

#### Faded example: complete the steps

> [!question] Your turn  
> Another 1,000 people: 500 live 2 years after symptom diagnosis, 300 live 4 years, and 200 live 9 years. Screening diagnoses everyone 2 years earlier and delays no deaths.
>
> 1. What is five-year survival without screening?
> 2. What is it with screening?
> 3. How much extra life did screening provide?

> [!check]- Answer & Why
>
> 1. Only the 9-year group passes 5 years: $200/1000 = 20\%$.
> 2. The stretches become 4, 6, and 11 years. Two groups now pass: $(300 + 200)/1000 = 50\%$.
> 3. **None.** The 300 people in the middle row crossed the five-year line because their clock started sooner. Their death dates did not move.

#### Misconception 1: "Higher five-year survival proves screened patients live longer"

> [!question] Predict  
> Screened patients have 70% five-year survival and unscreened patients have 30%. Must the screened patients die at older ages?

> [!check]- Answer & Why  
> **Refute:** No. The worked example produces exactly these figures with identical death dates.
>
> **Repair:** Ask when each group's clock started. If testing can change that moment, compare whole groups from a starting point the test cannot move.

#### Misconception 2: "Screening always saves lives because it catches disease early"

> [!question] Predict  
> A test finds a disease 6 years before symptoms. Treatment works exactly as well after symptoms as before. How many years of life does early detection add?

> [!check]- Answer & Why  
> **Refute:** Zero. The person spends 6 more years as a known patient, not 6 more years alive.
>
> **Repair:** Early detection creates an *opportunity*. It adds life only if acting earlier changes what happens later.

#### Boundary conditions

- **Screening can save lives.** Cervical and bowel screening are established examples. This unit is not a reason to skip a recommended test. It shows that survival from diagnosis is the wrong proof of benefit.
- **The bias is wider than screening.** Awareness campaigns, more sensitive tests, or comparisons between eras or countries with different diagnosis habits can all move the starting point.
- **A real benefit can coexist with the bias.** When $E > 0$ and $L > 0$, the survival gain overstates the benefit.
- **One life shows only one history.** You cannot observe the same person both screened and unscreened. To judge a program, take two comparable groups (for example, split by lottery into "invited to screen" and "not invited") and count deaths by the same date, starting from lottery day.

### Contrasting Cases

In each case the comparison is diagnosis by symptoms at 67 and death at 70.

| Case | New history | What moved | Survival gain | Lead time $L$ | Extra life $E$ |
| --- | --- | --- | --- | --- | --- |
| A: pure lead time | Screened at 63, dies at 70 | Start only | 4 years | 4 | 0 |
| B: mixed | Screened at 63, dies at 75 | Start and end | 9 years | 4 | 5 |
| C: **non-example** | Diagnosed at 67, better treatment, dies at 73 | End only | 3 years | 0 | 3 |

- **A versus B:** both report better survival from diagnosis. Only B delivers more life.
- **C:** survival rises with no lead-time bias, because the starting point stayed fixed.
- **Test to apply:** *Could the thing being evaluated change when the clock starts?*

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how screening can raise five-year survival while adding no life.

> [!check]- Answer & Why  
> Five-year survival is counted from diagnosis. Screening moves diagnosis earlier, so more people pass the five-year mark before the same death date. The added interval is lead time. Treating it as extra life is lead-time bias.

> [!question] 2. Discrimination  
> Which claim is open to lead-time bias?
>
> A. Two comparable groups, all diagnosed by symptoms, receive old or new treatment at diagnosis. The new group has higher five-year survival.  
> B. After an awareness campaign, people report symptoms sooner and five-year survival rises.  
> C. Comparable groups are invited or not invited to screen. Deaths are counted for 10 years from the day of assignment.

> [!check]- Answer & Why  
> **B.** The campaign can move diagnosis earlier even though it involves no screening test. In A, treatment is chosen at diagnosis and does not change when diagnosis happened. In C, both clocks start on the assignment day, which the test cannot move.

> [!question] 3. Separate the two parts  
> With screening, a person is diagnosed at 58 and dies at 72. Without it, the same person would have been diagnosed at 64 and died at 70. Find the survival gain, lead time, and extra life.

> [!check]- Answer & Why  
> Survival is $72 - 58 = 14$ years with screening and $70 - 64 = 6$ without, a gain of 8. Lead time is $64 - 58 = 6$ years. Extra life is $72 - 70 = 2$ years. So $8 = 6 + 2$: the benefit is real but far smaller than the survival gain.

> [!question] 4. Novel transfer: a financing proposal  
> A vendor asks an employer to pay for yearly scans for all staff: "Five-year survival is 80% for cancers our scan finds, against 50% for cancers found by symptoms." What is missing, and what would you request?

> [!check]- Answer & Why  
> The two clocks start at different disease moments, so some or all of the 30-point gap may be lead time. Request deaths by the same date in comparable groups offered and not offered the scan, counted from the day of the offer. The vendor also has an incentive to quote the figure that earlier diagnosis raises automatically.

> [!question] 5. Spiral link: survival curves and hazard ratios  
> Survival curves drawn from diagnosis show the screened group above the unscreened group, with a hazard ratio of 0.6. Does this establish that screening delays death?

> [!check]- Answer & Why  
> No. The curves and the hazard ratio both use time since diagnosis. An earlier start pushes deaths further along that axis, which can lift the curve and pull the ratio below 1 without changing any death date. The groups need a shared starting point that screening cannot move.

### Retention Anchors

**Primitives**

- Survival from diagnosis runs from diagnosis to death.
- Lead time is how much earlier diagnosis happens.
- Lead-time bias counts that earlier knowledge as extra life.

**Causal edges**

- Earlier diagnosis → longer measured survival, even with a fixed death date.
- Earlier action that delays death → real extra life.
- Survival gain $= L + E$.

**Refuted**

- "Higher five-year survival proves longer life."
- "Finding it early always saves lives."

**One check to carry forward:** before believing a survival figure, ask **when the clock started** and **whether the death date moved**.
