## The scanner as a factory bottleneck

Picture a bakery with one special oven, where every cake must go into that oven 12 separate times. To know how many cakes leave the shop each month, count **oven visits**.

A chip factory (a "fab") works like this. The oven is the **scanner**, the machine that shines a mask's pattern onto a wafer's light-sensitive resist. A wafer comes back to the scanners again and again as its layers are built.

### Advance Organizer

**Goal:** work out how many wafers per month a set of scanners can support, and predict the drop when passes, dose or downtime rise.

**Use this when** someone states a monthly output, a tool count or a gain from new equipment.

**Quick refreshers**

- **Percentages compound:** keeping 80% and then 90% of that leaves 72%, so the total loss is 28%, not 30%.
- **Three ways to print smaller:** use a shorter wavelength, a larger numerical aperture or a lower $k_1$, and very fine layers may also be split across several exposures (multiple patterning).
- **Sharper has a price:** focus gets shallower as numerical aperture rises, and too little light dose causes more random printing defects.

**Three new terms**

| Term | Plain meaning |
| --- | --- |
| **Wafer passes per hour** | How many times per hour a scanner can take a wafer and expose one pattern on it |
| **Uptime** | The share of hours in which the machine is able to run |
| **Bottleneck step** | The step in the line that can process the fewest wafers per month |

> [!question] Entry Prediction  
> A sales pitch says: "Each scanner does 200 wafers an hour. You will have 4. Each wafer needs 12 passes. A month has 720 hours, so you can make 48,000 wafers a month."
>
> 1. Will the real figure be higher or lower? Name two reasons.
> 2. If you also buy more etching machines, will monthly output rise?

> [!check]- Answer & Why
>
> 1. **Lower.** The "200" was measured at a particular light dose, and your process may need more light, which takes longer. The pitch also assumes every machine can run all 720 hours. In the example below, the real figure is 28,800.
> 2. **Only if etching was the slowest step.** Otherwise the new machines spend more time waiting.

### Conceptual Why + Worked Example

**Fab Alpha** (all fab numbers in this unit are invented for practice):

- 4 identical scanners
- Brochure: 200 passes per hour at a dose of 30 mJ/cm² (millijoules of light energy on each square centimetre)
- Your process needs a dose of 45 mJ/cm²
- Uptime: 80%
- 12 scanner passes per wafer
- One month = 30 days × 24 hours = 720 hours

A real brochure figure also comes with conditions. **[Verified]** ASML's NXE:3800E, an extreme ultraviolet scanner, is specified at 220 or more wafers per hour at 30 mJ/cm², measured with 96 full fields per wafer. A *field* is one exposed rectangle, and the scanner covers a wafer with a grid of them. Change the dose or the number of fields and the rate can change. [asml](https://asml.com/en/products/euv-lithography-systems/twinscan-nxe-3800e)[euvlitho](https://euvlitho.com/2023/P62.pdf)

#### Step 1: Find the rate at *your* dose

Turn the rate into seconds per pass: $3600 \div 200 = 18$ seconds.

Those seconds have two parts:

- **Handling** (loading, moving, lining up): 6 s here. More dose does not change it.
- **Exposing:** 12 s here. With the same lamp brightness, 1.5 times the dose takes 1.5 times as long.

So exposing becomes $12 \times 45/30 = 18$ s, one pass takes $6 + 18 = 24$ s, and the rate is $3600 \div 24 = 150$ passes per hour.

**Figure 1: Where the seconds in one pass go** (svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 170" width="100%" role="img">  
<title>Time per pass at two doses (svg_diagram)</title>  
<g font-family="sans-serif" font-size="14">  
<text x="140" y="45" text-anchor="end" fill="currentColor">Dose 30 (brochure)</text>  
<rect x="150" y="25" width="108" height="32" fill="`#a9b0ba`" />  
<rect x="258" y="25" width="216" height="32" fill="`#f0b443`" />  
<text x="204" y="46" text-anchor="middle" fill="#111">handle 6 s</text>  
<text x="366" y="46" text-anchor="middle" fill="#111">expose 12 s</text>  
<text x="484" y="46" fill="currentColor">18 s → 200 per hour</text>  
<text x="140" y="105" text-anchor="end" fill="currentColor">Dose 45 (yours)</text>  
<rect x="150" y="85" width="108" height="32" fill="`#a9b0ba`" />  
<rect x="258" y="85" width="324" height="32" fill="`#f0b443`" />  
<text x="204" y="106" text-anchor="middle" fill="#111">handle 6 s</text>  
<text x="420" y="106" text-anchor="middle" fill="#111">expose 18 s</text>  
<text x="590" y="106" fill="currentColor">24 s → 150/h</text>  
<line x1="258" y1="15" x2="258" y2="130" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="258" y="150" text-anchor="middle" fill="currentColor">only the part right of this line stretches with dose</text>  
</g>  
</svg>

**Why not just compute 200 ÷ 1.5 = 133?** That stretches the handling time too, which is too pessimistic. Using 200 is too optimistic. **[Inference]** This two-part split is a simplified model, and a vendor may not publish the split, so ask for the rate at your dose.

#### Step 2: Remove the hours the tool cannot run

$$
150 \times 720 \times 0.80 = 86{,}400 \text{ passes per tool per month}
$$

**Why multiply:** a machine that is down exposes nothing, so only 80% of the hours produce passes.

#### Step 3: Add up the scanners

$$
4 \times 86{,}400 = 345{,}600 \text{ passes per month}
$$

#### Step 4: Turn passes into wafers

$$
345{,}600 \div 12 = 28{,}800 \text{ wafers per month}
$$

**Why divide:** each finished wafer uses up 12 of those passes.

The pitch said 48,000. You get 60% of that, because $0.75 \text{ (dose)} \times 0.80 \text{ (uptime)} = 0.60$.

The general rule:

$$
\text{wafers per month} = \frac{\text{tools} \times \text{passes per hour at your dose} \times 720 \times \text{uptime}}{\text{passes per wafer}}
$$

#### Step 5: Predict what a change will do

Start from 28,800 and change one thing at a time.

| Change | New wafers per month | Drop | Why |
| --- | --- | --- | --- |
| Passes 12 → 15 | 23,040 | 20% | 25% more passes means multiplying output by 12/15 |
| Dose 45 → 60 | 23,040 | 20% | A pass now takes 6 + 24 = 30 s, so 120 per hour |
| Uptime 80% → 72% | 25,920 | 10% | 8 percentage points less, out of 80 |

With all three at once, $28{,}800 \times 0.8 \times 0.8 \times 0.9 \approx 16{,}589$. That is a drop of about 42%, not the 50% you get by adding 20 + 20 + 10.

This is why a smaller nanometre label does not promise faster or cheaper production. If the new process needs more passes or more dose, the same scanners deliver fewer wafers.

#### Step 6: Connect it to chip cost

Say each scanner costs $3 million a month to own and run, so four cost $12 million. Each wafer gives 500 good dies.

|  | Pitch (48,000) | Real (28,800) |
| --- | --- | --- |
| Scanner cost per wafer | $250 | about $417 |
| Scanner cost per good die | $0.50 | about $0.83 |

This is only the scanners' share of cost per good die.

#### Step 7: Check the rest of the line

Each figure below is the number of wafers that step could process in a month, counting all of each wafer's visits.

**Figure 2: The shortest bar sets the line's output** (svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 215" width="100%" role="img">  
<title>Monthly capacity of each step; scanners are the bottleneck (svg_diagram)</title>  
<g font-family="sans-serif" font-size="14" fill="currentColor">  
<text x="120" y="35" text-anchor="end">Deposit</text>  
<rect x="130" y="18" width="400" height="26" fill="`#a9b0ba`" />  
<text x="540" y="36">40,000</text>  
<text x="120" y="75" text-anchor="end">Scanners (4)</text>  
<rect x="130" y="58" width="288" height="26" fill="`#f0b443`" />  
<rect x="418" y="58" width="72" height="26" fill="none" stroke="`#f0b443`" stroke-width="2" stroke-dasharray="5 3" />  
<text x="500" y="76">28,800 (36,000 with a 5th)</text>  
<text x="120" y="115" text-anchor="end">Etch</text>  
<rect x="130" y="98" width="350" height="26" fill="`#a9b0ba`" />  
<text x="490" y="116">35,000</text>  
<text x="120" y="155" text-anchor="end">Inspect</text>  
<rect x="130" y="138" width="330" height="26" fill="`#a9b0ba`" />  
<text x="470" y="156">33,000</text>  
<line x1="418" y1="10" x2="418" y2="180" stroke="currentColor" stroke-width="2" stroke-dasharray="4 4" />  
<text x="418" y="200" text-anchor="middle">line output today: 28,800</text>  
</g>  
</svg>

- **Add an etching machine:** output stays at 28,800.
- **Add a fifth scanner:** scanners can now handle 36,000, but the line makes only **33,000**. Inspection has become the bottleneck step.
- So the fifth scanner adds 4,200 wafers, not the 7,200 it could support alone.

#### A car-factory reversal

**[Verified]** In April 2018, Tesla's chief executive called excessive automation in Model 3 production a mistake. He said a complex network of conveyor belts was not working, so it was removed. He had also earlier named battery module production as what was limiting Model 3 output. [tesla elon musk robot human model 3 +3](https://www.fortune.com/2018/04/13/tesla-elon-musk-robot-human-model-3/)

**[Inference]** The lesson is not that robots are bad. Automation raises output only if it works reliably *and* helps the step that is holding the line back.

### Faded Example

> [!question] Fill in the missing steps: Fab Beta
>
> - 6 scanners; brochure 150 passes per hour at 40 mJ/cm²
> - Handling takes 8 s per pass; your process needs 70 mJ/cm²
> - Uptime 75%; 18 passes per wafer
> - Other steps, in wafers per month: deposit 25,000; etch 22,000; inspect 19,000
>
> **Step 1 (done for you):** brochure time is $3600 \div 150 = 24$ s, so exposing at dose 40 takes $24 - 8 = 16$ s.
>
> **Step 2:** rate at dose 70 = ______
>
> **Step 3:** passes per month for all six = ______
>
> **Step 4:** wafers per month from the scanners = ______
>
> **Step 5:** bottleneck step = ______
>
> **Step 6:** line output with a seventh scanner = ______

> [!check]- Answer & Why  
> **Step 2:** exposing is $16 \times 70/40 = 28$ s. Add 8 s of handling to get 36 s, which is **100 passes per hour**.
>
> **Step 3:** $100 \times 720 \times 0.75 = 54{,}000$ per tool, so **324,000** for six.
>
> **Step 4:** $324{,}000 \div 18 =$ **18,000 wafers**. The brochure rate with full uptime would have claimed 36,000, twice as much.
>
> **Step 5:** **the scanners**, since 18,000 is the lowest figure.
>
> **Step 6:** seven scanners support 21,000, but inspection stops at 19,000, so the line makes **19,000**. The extra scanner adds only 1,000.

### Boundary Conditions & Failure Modes

#### When the simple calculation misleads

- **Uptime is not busy time.** A working scanner may be waiting for wafers or running test wafers. Treat your result as an upper limit.
- **Conditions differ.** A different field layout changes the rate. A brighter light source can shorten exposing time at the same dose.
- **There is more than one scanner type.** Extreme ultraviolet and deep ultraviolet passes use different machines. Count passes and capacity separately for each type, then take the lower result.
- **A monthly average hides bad weeks.** If several machines fail together, a line with no spare capacity may not catch up.

#### When the conclusion misleads

- **Wafers are not good chips.** Lowering dose speeds the scanner but can cause more random printing defects. Compare **good dies per month**.
- **More automation is not automatically better.** A new robot that often stops the bottleneck step lowers its uptime. People who can handle unusual cases may keep more wafers moving.
- **A detailed computer model cannot rescue bad inputs.** A "digital twin" (a computer copy of the factory) fed 200 passes per hour and 100% uptime will predict 48,000 with great precision, and still be wrong. Check its rates and uptime against measurements from the real machines.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Fab Gamma  
> Five scanners. The brochure says 240 passes per hour at 30 mJ/cm². Handling takes 5 s per pass. Your process needs 60 mJ/cm². Uptime is 80% and each wafer needs 16 passes.
>
> **a.** How many wafers per month can the scanners support?
>
> **b.** A newer process needs 20 passes, and uptime falls to 72%. Find the new output and the percentage drop.

> [!check]- Answer & Why  
> **a.** The brochure time is 15 s: 5 s handling and 10 s exposing. Doubling the dose makes exposing 20 s, for 25 s in total, or **144 passes per hour**.
>
> $5 \times 144 \times 720 \times 0.80 \div 16 =$ **25,920 wafers per month**.
>
> **b.** $5 \times 144 \times 720 \times 0.72 \div 20 \approx$ **18,662 wafers per month**.
>
> The passes change keeps $16/20 = 0.8$ of output, and the uptime change keeps $72/80 = 0.9$. Together they keep 0.72, a **28% drop**.

> [!question] Problem 2: Judge a pitch  
> Return to Fab Gamma as in part **a**. A consultant says: "Cut the dose from 60 to 45 and you will get 25% more chips."
>
> Testing shows good dies per wafer would fall from 500 to 380. The next-slowest step can process 30,000 wafers per month. Do you accept the pitch?

> [!check]- Answer & Why  
> **Reject it.**
>
> - **Scanner rate:** exposing falls to 15 s, so a pass takes 20 s, or 180 per hour. That really is 25% more passes.
> - **Scanner capacity:** $25{,}920 \times 1.25 = 32{,}400$ wafers.
> - **Line output:** the other step stops at **30,000**, which now makes it the bottleneck.
> - **Good dies before:** $25{,}920 \times 500 = 12.96$ million.
> - **Good dies after:** $30{,}000 \times 380 = 11.40$ million.
>
> Output of good dies **falls about 12%**. The pitch turned a true scanner figure into a false chip figure by skipping the rest of the line and the lost dies.

### Retention Anchors

**Decision triggers**

- "X wafers per hour": ask at what dose, with how many fields, and at what uptime.
- "We are adding machines": ask whether they are for the bottleneck step.
- "New, smaller node": ask how many passes and how much dose it needs.

**Invariants**

- Wafers per month = passes available ÷ passes per wafer.
- Line output is set by the lowest step capacity.
- Dose stretches exposing time, not handling time.

**Error traps**

- Treating brochure speed as real output.
- Scaling the whole pass time with dose.
- Adding percentage drops instead of multiplying what remains.
- Counting wafers and forgetting good dies.
