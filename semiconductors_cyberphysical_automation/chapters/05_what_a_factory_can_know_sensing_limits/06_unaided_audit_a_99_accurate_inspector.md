## Unaided: audit a '99% accurate' inspector

### Advance Organizer

A camera looks at each finished chip package and either passes it or **flags** it (raises an alarm that says "bad"). The seller says it is "99% accurate." By the end of this unit you can take a claim like that and work out, unaided:

- how many flagged parts are really bad,
- what each kind of mistake costs, and
- which setting or process is cheapest.

**What you already have**

- **Chances and averages:** independent chances multiply, and averaging many readings steadies random scatter.
- **The heater that chased static:** a sensor reading can move because of noise while the real thing stays put.
- **Fab measurement:** parts are measured between process steps, often only as a sample, and some values are inferred from other signals.

**When this procedure applies:** any yes-or-no alarm on something that is uncertain, such as a defect camera, a chip tester or a pump-failure warning.

All prices and rates below are invented teaching values.

> [!question] Entry Prediction  
> On your line, 1 part in 100 is bad.
>
> - **Inspector A** flags 99 of every 100 bad parts and passes 99 of every 100 good parts.
> - **Inspector B** is a rubber stamp that passes everything.
>
> 1. If A flags a part, what is the chance it is really bad?
> 2. What percentage of parts does B judge correctly?

> [!check]- Answer & Why
>
> 1. **50%**, not 99%. Good parts vastly outnumber bad ones, so 1% of the good pile is as large as 99% of the bad pile.
> 2. **99%**. B is right about every good part, and 99 in 100 parts are good. It catches nothing.
>
> A tempting step is to read "99% accurate" as "a flag is 99% trustworthy." Those are answers to two different questions.

### Conceptual Why + Worked Example

#### Two ways to be wrong

|  | Inspector flags it | Inspector passes it |
| --- | --- | --- |
| **Part is bad** | Caught | **Missed defect** |
| **Part is good** | **False alarm** | Correctly passed |

- A **false alarm** is a good part called bad. You may throw away (scrap) something you could have sold.
- A **missed defect** is a bad part called good. It travels on and can spoil something more expensive.
- The **base rate** is the share of parts that are bad *before* anyone inspects them. It describes your line, not the inspector.
- **Accuracy** usually means the share of all parts judged correctly. It adds the two kinds of mistake together and hides which one you are making.

#### Worked example: count 10,000 parts

**Claim:** "Our inspector is 99% accurate."

**Step 1. Pin down the metric.** Ask for two numbers separately. The seller answers that it catches 99% of bad parts and falsely flags 1% of good parts.  
*Why:* each number acts on a different pile. One combined percentage cannot be split back into the two.

**Step 2. Get the base rate from your own line.** Here it is 1%.  
*Why:* the seller's test batch may have had a very different mix of good and bad.

**Step 3. Split 10,000 parts.** 100 are bad and 9,900 are good.  
*Why:* whole counts show the size of each pile, which percentages hide.

**Step 4. Apply each rate to its own pile.**

```mermaid
flowchart TD
    A["10,000 parts"] --> B["100 bad<br/>(base rate 1%)"]
    A --> G["9,900 good"]
    B -->|"99% caught"| C["99 caught"]
    B -->|"1% missed"| M["1 missed defect"]
    G -->|"1% flagged"| F["99 false alarms"]
    G -->|"99% passed"| P["9,801 correctly passed"]
    C --> FL["198 flags in total"]
    F --> FL
```

**Step 5. Read the flagged pile.**

$$
\text{share of flags that are real}=\frac{99}{99+99}=50\%
$$

*Why:* when a flag goes off, you do not know which branch the part came from. You only know it is one of the 198.

**Step 6. Price both mistakes, then compare with a baseline.** A scrapped good part loses $40. A missed defect costs $500.

| Option | False alarms | Missed defects | Mistake cost per 10,000 parts |
| --- | --- | --- | --- |
| Inspector | $99 \times \$40 = \$3{,}960$ | $1 \times \$500 = \$500$ | **$4,460** |
| No inspection | $0 | $100 \times \$500 = \$50{,}000$ | **$50,000** |

*Why:* half the flags are wrong, yet the inspector still saves $45,540 before its own running cost. "Many false alarms" and "worth buying" can both be true. Scrapping a truly bad part adds nothing here, because that part was already lost.

#### Now change only the base rate

The inspector stays exactly the same. Counts are rounded.

| Base rate | Real defects caught | False alarms | Share of flags that are real |
| --- | --- | --- | --- |
| 10% | 990 | 90 | about 92% |
| 1% | 99 | 99 | 50% |
| 0.1% | about 10 | about 100 | **about 9%** |

As defects get rarer, the pile of real catches shrinks, but the good pile that produces false alarms stays huge. At 0.1%, about 10 flags in every 11 are false.

In symbols, with base rate $b$, catch rate $c$ and false-alarm rate $f$:

$$
\text{share of flags that are real}=\frac{b\,c}{b\,c+(1-b)\,f}
$$

A quick warning sign: **if the false-alarm rate is larger than the base rate, expect around half or more of the flags to be false** (for a high catch rate).

#### The alarm threshold

Inside many inspectors, each part gets a **suspicion score**. The **alarm threshold** is the cut-off: score above it and the part is flagged. Good and bad parts often have overlapping scores, so no cut-off separates them cleanly.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" role="img" aria-label="Overlapping suspicion scores of good and bad parts with a threshold line">  
<title>Alarm threshold on overlapping scores (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<path d="M330,240 L330,218 C349,231 372,240 400,240 Z" fill="`#f2a33a`" />  
<path d="M270,240 C295,240 314,229 330,214 L330,240 Z" fill="`#d64545`" />  
<path d="M60,240 C130,240 140,60 200,60 C260,60 270,240 400,240" fill="none" stroke="`#2b6cb0`" stroke-width="3" />  
<path d="M270,240 C340,240 360,150 420,150 C480,150 500,240 570,240" fill="none" stroke="`#a83232`" stroke-width="3" />  
<line x1="40" y1="240" x2="600" y2="240" stroke="`#333333`" stroke-width="1.5" />  
<line x1="330" y1="40" x2="330" y2="240" stroke="`#111111`" stroke-width="2" stroke-dasharray="6 4" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`">  
<text x="330" y="25" text-anchor="middle" font-weight="bold">Threshold (svg_diagram)</text>  
<text x="315" y="55" text-anchor="end">PASS ←</text>  
<text x="345" y="55">→ FLAG</text>  
<text x="200" y="48" text-anchor="middle" fill="`#2b6cb0`">Good parts</text>  
<text x="440" y="138" text-anchor="middle" fill="`#a83232`">Bad parts</text>  
<text x="600" y="258" text-anchor="end">Suspicion score →</text>  
<text x="210" y="285" text-anchor="middle">Missed defects</text>  
<text x="435" y="285" text-anchor="middle">False alarms</text>  
</g>  
<line x1="230" y1="270" x2="312" y2="234" stroke="`#333333`" />  
<line x1="415" y1="270" x2="350" y2="234" stroke="`#333333`" />  
</svg>

*Schematic only: on a real line with rare defects, the good pile is far taller than drawn.*

Slide the line **left** and you miss fewer defects but raise more false alarms. Slide it **right** and the reverse happens. Moving the line only changes which mistake you make.

| Setting (100 bad, 9,900 good) | Missed | False alarms | Accuracy | Cost ($500 per miss, $40 per false alarm) |
| --- | --- | --- | --- | --- |
| Low threshold | 0 | 500 | 95.0% | $20,000 |
| Middle threshold (worked example) | 1 | 99 | 99.0% | **$4,460** |
| High threshold | 10 | 20 | 99.7% | $5,800 |
| Flag nothing | 100 | 0 | 99.0% | $50,000 |

The most "accurate" setting is **not** the cheapest. The middle setting and "flag nothing" have identical accuracy and a more than tenfold cost difference.

The best setting depends on the price $M$ of a miss. Find a **flip point** by setting two costs equal. Middle versus high:

$$
3{,}960 + 1M = 800 + 10M \;\Rightarrow\; M \approx \$351
$$

Below about $351 per miss, the high threshold wins. Middle versus low flips at $M = \$16{,}040$, above which the low threshold wins.

### Faded Example

A tester checks chiplets before they are assembled into a package, to find **known good dies**.

- **Given:** base rate 5%, catch rate 96%, false-alarm rate 2%.
- **Prices:** a falsely scrapped chiplet costs $30. A bad chiplet that gets assembled costs $400.
- **Stricter setting on offer:** 5 missed defects and 760 false alarms per 10,000.
- **Done for you:** 10,000 chiplets split into 500 bad and 9,500 good.

> [!question] Fill the missing steps
>
> 1. Find the four counts: caught, missed, false alarms, correctly passed.
> 2. What share of flags are real?
> 3. Compare the cost of the current and stricter settings.
> 4. At what cost per miss does the stricter setting start to win?

> [!check]- Answer & Why
>
> 1. Caught $500 \times 0.96 = 480$. Missed $20$. False alarms $9{,}500 \times 0.02 = 190$. Correctly passed $9{,}310$. Each rate applies only to its own pile.
> 2. $480 / (480+190) = 480/670 \approx 72\%$. A higher base rate than in the worked example makes flags more believable.
> 3. Current: $190 \times 30 + 20 \times 400 = \$13{,}700$. Stricter: $760 \times 30 + 5 \times 400 = \$24{,}800$. Keep the current setting: saving 15 misses is not worth 570 extra good chiplets.
> 4. $5{,}700 + 20M = 22{,}800 + 5M$, so $M = \$1{,}140$. If one bad chiplet can ruin a package with costly memory stacks in it, a miss may well cost more than this, and the choice reverses.

### Boundary Conditions & Failure Modes

The count is only as good as its inputs. Check these before trusting it.

| What breaks | Why it matters | What to do |
| --- | --- | --- |
| Base rate changes | A new process has more defects than a mature one, so the share of real flags shifts | Recount as yield improves or a problem appears |
| Scores drift or gain a bias | A fixed threshold now cuts the piles in a different place | Recheck with parts whose true condition is known |
| Too few bad parts in the seller's test | "99% caught" from a handful of defects is shaky | Ask how many bad parts were tested, and which kinds |
| Some defect types are harder to see | One overall catch rate can hide a type that is usually missed | Ask for counts by defect type |
| Only a sample is inspected | Bad parts never looked at are also misses | Add them to the missed count |
| Costs differ between parts | A miss in a cheap product and in a large package are not equal | Price each case separately |

**Can you ever cut both mistakes?** Yes, with a better signal, but not for free. Averaging 4 readings with independent random noise halves the scatter, which narrows the humps. It also takes more time and may make inspection the bottleneck. Averaging does not remove bias.

**Adding a second inspector** helps one side and usually hurts the other. These figures assume two inspectors whose mistakes are fully independent, each with 1% misses and 1% false alarms.

| Rule | Missed (of 100 bad) | False alarms (of 9,900 good) |
| --- | --- | --- |
| One inspector | 1 | 99 |
| Flag if **either** flags | 0.01 | about 197 |
| Flag only if **both** flag | about 2 | about 1 |

If both share a camera or lighting, they can fail together (common-cause failure), and you cannot simply multiply their chances.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: the "remove the humans" pitch  
> A seller says: "98% accurate. Scrap every flag automatically and close the human review station." You learn that the machine catches 98% of bad parts and passes 98% of good parts. Your base rate is 0.5%.
>
> - A scrapped good part costs $60. A missed defect costs $500.
> - Human review costs $4 per flagged part.
> - The reviewer releases 90% of the good parts sent to them and scraps the other 10%.
> - The reviewer scraps 98% of the bad parts and wrongly releases 2%.
>
> Audit the pitch per 10,000 parts.

> [!check]- Answer & Why  
> **Counts:** 50 bad and 9,950 good. Caught 49, missed 1, false alarms 199, correctly passed 9,751.
>
> **Flags that are real:** $49/248 \approx 20\%$. About 4 in 5 flags are good parts.
>
> **Auto-scrap:** $199 \times 60 + 1 \times 500 = \$12{,}440$.
>
> **With review:**
>
> - review labor: $248 \times 4 = \$992$
> - good parts still scrapped: $19.9 \times 60 = \$1{,}194$
> - bad parts released by the reviewer: $0.98 \times 500 = \$490$
> - machine's own miss: $\$500$
> - total: **$3,176**
>
> **Verdict:** keep the review station. It saves about $9,264 per 10,000 parts, because most flags are false and checking one is far cheaper than scrapping a good part.
>
> Also note that "flag nothing" would be 99.5% accurate here, higher than the seller's 98%, while costing $25,000.
>
> **Conditions to check:** the reviewer must keep pace with the line, must see evidence the camera does not simply repeat, and must stay this reliable when most flags are false. [Inference] Attention may slip in that situation, so measure it. With different prices or a weaker reviewer, automatic scrapping could win.

> [!question] Problem 2 (transfer): the "free upgrade"  
> A warning system watches vacuum pumps in a fab. In 10,000 pump-days, 20 come just before a failure. Today it catches 95% of those and falsely warns on 3% of healthy days.
>
> A software update is advertised as "70% fewer false alarms, higher accuracy, no extra charge." After the update it catches 75% and falsely warns on 0.9% of healthy days.
>
> A false warning costs $100 for a technician's check. A missed failure costs $20,000. Install the update?

> [!check]- Answer & Why
>
|  | Today | Updated |
| --- | --- | --- |
| Caught / missed | 19 / 1 | 15 / 5 |
| False alarms | about 299 | about 90 |
| Share of warnings that are real | about 6% | about 14% |
| Accuracy | 97.0% | 99.05% |
| Cost | $29{,}900 + 20{,}000 = \$49{,}900$ | $9{,}000 + 100{,}000 = \$109{,}000$ |
>
> **Do not install it.** Every advertised statement is true, and the cost more than doubles. The update behaves like a raised threshold: fewer false alarms, paid for with more misses.
>
> **Flip point:** $29{,}900 + M = 9{,}000 + 5M$, so $M = \$5{,}225$. The update would pay only if a missed failure cost less than that.
>
> **Still worth asking:** do technicians ignore warnings when only 6 in 100 are real? If they do, today's true catch rate is lower than 95%, and the comparison must be redone.

### Retention Anchors

**Decision triggers**

- Hear "X% accurate": ask for the catch rate, the false-alarm rate and the base rate.
- Hear "fewer false alarms": ask what happened to missed defects.
- Hear "remove human review": price a reviewed flag against an automatically scrapped one.

**The audit in six moves**

1. Pin down the metric.
2. Find the base rate.
3. Split 10,000.
4. Apply each rate to its own pile.
5. Read the flagged pile.
6. Price both mistakes, compare options and find the flip point.

**Invariants**

- False alarms come from the good pile. Missed defects come from the bad pile.
- With the same signal, moving the threshold trades one mistake for the other.
- The rarer the defect, the less a single flag proves, all else equal.

**Error traps**

- "99% accurate, so a flagged part is 99% likely bad."
- "Highest accuracy means lowest cost."
- "Mostly false flags means a useless inspector."
- "Two inspectors means independent chances."
