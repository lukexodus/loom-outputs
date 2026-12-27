## Potential Output and the Output Gap

### Advance Organizer

You already have two pieces of the business cycle:

- **2008–09:** when lending stalls, spending falls.
- **Spending is income:** one purchase is someone else's income, and gross domestic product (GDP) adds up spending on newly produced goods and services.

The missing piece is a **yardstick**. Is real GDP of $475 billion weak, normal or too hot? The number alone cannot say. You need to compare it with what the economy could keep producing.

That comparison matters when you judge a central bank's decision. A policy interest rate that makes sense for an economy with idle workers can be a mistake for one that is already stretched.

> [!question] Entry Prediction  
> Before the 2008–09 recession, US unemployment was about 5%. It peaked at 10% in late 2009. Real GDP had already stopped falling and started rising in mid-2009.
>
> By mid-2011, after two years of rising GDP, was unemployment (a) back near 5%, (b) about 7%, or (c) still about 9%? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **(c), about 9%.** Rising GDP is not enough to bring unemployment down quickly. The economy's capacity to produce also keeps growing, so GDP has to grow *faster than that capacity* to close the hole. After 2009 it did so only slowly.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one bakery

A bakery with 10 bakers comfortably makes **1,000 loaves a week**. Ovens get maintained, people take days off, and the pace can continue all year.

- In a quiet week it sells 900 loaves. An oven sits cold and bakers have their hours cut.
- In a rush it bakes 1,100 loaves using night shifts and skipped maintenance. It struggles to find extra staff and is tempted to raise prices.
- With everyone working flat out, it might manage 1,400 loaves for a few days.

The useful benchmark is **1,000, not 1,400**. It is the level that can be *sustained*.

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![Three views of one bakery: underused, running at a sustainable pace, and overstretched.](Attachments/ch02_it04_v1.jpg)
*Potential is the pace that can last, not the most that can be squeezed out.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

In the picture, the cold oven stands for unused workers and machines, the normal shift for potential output, and the unsustainable overtime for overheating. The analogy breaks in two places. One bakery can hire from other businesses, while a whole economy has a shared pool of workers. And an economy's sustainable level usually grows every year.

#### Representational: the whole economy over time

Now replace loaves with real GDP, meaning output measured with price changes removed.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 360" width="100%" role="img" aria-label="Actual real GDP moving above and below potential output over time (svg_diagram)">  
<title>Actual and potential output (svg_diagram)</title>  
<text x="60" y="24" font-size="15" font-weight="bold" fill="currentColor">Actual vs. potential output (svg_diagram)</text>  
<path d="M60,40 L60,310 L630,310" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="345" y="340" font-size="13" text-anchor="middle" fill="currentColor">Time</text>  
<text x="22" y="180" font-size="13" text-anchor="middle" transform="rotate(-90 22 180)" fill="currentColor">Real GDP</text>  
<path d="M60,270 L600,80" fill="none" stroke="`#d97706`" stroke-width="3" stroke-dasharray="8 6" />  
<path d="M60,270 C90,250 110,215 150,214 C185,213 205,208 230,211 C260,215 290,235 330,232 C380,228 420,175 520,108 C550,94 575,88 600,80" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<text x="80" y="185" font-size="13" fill="currentColor">Above: overheating</text>  
<text x="300" y="260" font-size="13" fill="currentColor">Below: slack</text>  
<circle cx="318" cy="232" r="5" fill="`#2563eb`" />  
<path d="M318,237 L318,282" stroke="currentColor" stroke-width="1" />  
<text x="318" y="298" font-size="12" text-anchor="middle" fill="currentColor">GDP starts rising here, still slack</text>  
<path d="M390,50 L425,50" stroke="`#d97706`" stroke-width="3" stroke-dasharray="8 6" />  
<text x="433" y="54" font-size="12" fill="currentColor">Potential output</text>  
<path d="M390,70 L425,70" stroke="`#2563eb`" stroke-width="3" />  
<text x="433" y="74" font-size="12" fill="currentColor">Actual real GDP</text>  
</svg>

The vertical distance between the two lines is what you care about. The dot shows that the economy can be **growing and still far below** where it could sustainably be.

#### Abstract: the invariant rules

**Potential output** is the real GDP an economy can sustain when workers and machines are used at a normal intensity, without steadily building pressure for prices to rise faster.

The **output gap** is how far actual output is from potential, as a share of potential:

$$
\text{Output gap} = \frac{\text{Actual real GDP} - \text{Potential output}}{\text{Potential output}} \times 100\%
$$

| Gap | Name | Unemployment | Price pressure |
| --- | --- | --- | --- |
| Negative | **Slack** (spare capacity) | Above its normal rate | Price rises tend to slow |
| About zero | At potential | Near its normal rate | No extra push from the gap |
| Positive | **Overheating** (stretched capacity) | Below its normal rate | Price rises tend to speed up |

The **normal unemployment rate** is the rate that goes with potential output (economists often call it the *natural rate*). It is above zero.

The **output–unemployment link** says that lower output relative to potential usually comes with higher unemployment. A common rough rule, known as **Okun's law**, is:

$$
u \approx u_n - 0.5 \times \text{gap}
$$

Here $u$ is the unemployment rate and $u_n$ is the normal rate. A gap of $-4\%$ suggests unemployment about 2 percentage points above normal. The 0.5 is an illustrative value that differs across countries and periods.

#### Worked example: growing but getting worse

Meridia is an invented economy. Its potential output is $500 billion, actual real GDP is $475 billion, and its normal unemployment rate is 5%.

**Step 1: Find the gap.** Divide by potential, because potential is the yardstick.

$$
\frac{475-500}{500}\times 100\% = -5\%
$$

**Step 2: Classify.** The gap is negative, so there is slack.

**Step 3: Estimate unemployment.** Weak sales mean firms need fewer workers.

$$
u \approx 5 - 0.5(-5) = 7.5\%
$$

**Step 4: Judge price pressure.** Firms have spare capacity and many people want jobs, so there is less reason to raise prices or pay quickly. Price rises tend to slow.

**Step 5: Move forward one year.** Potential grows 2% to $510 billion. Actual GDP grows only 1\% to $479.75 billion. Both lines moved, so recompute both.

$$
\frac{479.75-510}{510}\times 100\% \approx -5.9\%
$$

$$
u \approx 5 - 0.5(-5.9) \approx 8.0\%
$$

**Conclusion:** GDP rose, yet slack widened and unemployment increased. The **level** of the gap tells you whether unemployment is above or below normal. The **change** in the gap tells you which way unemployment is likely to move.

#### Faded example: your turn

> [!question] Complete steps 2–4  
> Corvia has potential output of $800 billion, actual real GDP of $816 billion and a normal unemployment rate of 6%. Use the 0.5 rule.
>
> 1. **Gap (done for you):** $(816-800)/800 = +2\%$, so the economy is overheating.
> 2. Estimate unemployment.
> 3. Next year potential grows 2%, while actual real GDP stays flat. Find the new gap.
> 4. Say what happens to unemployment and price pressure.

> [!check]- Answer & Why  
> 2. $u \approx 6 - 0.5(2) = 5\%$. Stretched firms hire more, pushing unemployment below normal.  
> 3. Potential becomes $800 \times 1.02 = 816$. Actual is still 816, so the **gap is 0%**.  
> 4. Unemployment rises toward 6%, and the extra upward pressure on prices fades.
>
> Output never fell, but unemployment still rose. Capacity grew and production did not keep up with it.

### First-Principles Mechanism & Misconceptions

#### Why the gap moves jobs and prices

```mermaid
flowchart TD
    A["Total spending relative to potential"] --> B{"Output gap"}
    B -->|"Negative: slack"| C["Sales below sustainable capacity"]
    C --> D["Firms need fewer workers"]
    D --> E["Unemployment above normal"]
    E --> F["Pay and price rises tend to slow"]
    B -->|"Positive: overheating"| G["Production stretched past normal"]
    G --> H["Firms compete for scarce workers"]
    H --> I["Unemployment below normal"]
    I --> J["Pay and price rises tend to speed up"]
```

Output can exceed potential for a while through overtime, delayed maintenance and hiring people who would normally still be searching. These measures become costly: people tire, machines break, and employers bid against each other for staff.

Note the wording about prices. Slack usually means prices rise **more slowly**. It does not have to mean that prices fall.

#### Misconception 1: "Potential output is the most the economy can physically produce"

> [!question] Predict  
> If potential were a physical ceiling, could the output gap ever be positive?

> [!check]- Answer & Why  
> **Refute:** No, it could not, yet economies do run above potential. During the Second World War, US unemployment fell to about 1% in 1944 as production was pushed to an extraordinary pace. Price controls held down many of the price rises that would otherwise have shown.
>
> **Repair:** Potential is a **sustainable** level. It is like a pace you can hold for a long run, not your fastest sprint.

#### Misconception 2: "A healthy economy has zero unemployment"

> [!question] Predict  
> Suppose every firm is selling exactly what it can sustainably produce. Is anyone still looking for work?

> [!check]- Answer & Why  
> **Refute:** Yes. New graduates search for first jobs, people quit to find better ones, some firms close while others open, and some workers' skills or locations do not match the vacancies.
>
> **Repair:** At potential, unemployment is at its **normal rate**, above zero. That rate can change with training, job-matching and labor-market rules. "Normal" does not mean painless or unchangeable.

#### Boundary conditions

- **Potential is estimated, never directly observed.** Estimates get revised. Athanasios Orphanides' research argues that US policymakers in the 1970s overestimated potential, so they saw more slack than there really was.
- **Potential can grow, stall or fall.** It depends on the number of workers, the stock of equipment and productivity (output from each hour of work). A destructive earthquake can lower it.
- **The gap is one source of price pressure.** A jump in imported oil costs can push prices up even when there is slack. Read the gap's effect as *other things equal*.
- **The unemployment link is approximate.** In 2009 German GDP fell by more than 5%, but unemployment rose only slightly, helped by programs that cut hours instead of jobs. The link also tends to be weaker where informal work and self-employment are common.

### Contrasting Cases

| Case | What happened | Correct reading | Deciding feature |
| --- | --- | --- | --- |
| **US, late 2009** | Credit was tight, spending had fallen and unemployment reached 10% | Large slack | Output well below sustainable capacity |
| **US, late 1960s** | Tax cuts and Vietnam War spending lifted total spending; unemployment stayed below 4% during 1966–69 and price rises sped up | Overheating | Spending pressed against capacity |
| **Non-example: "GDP grew 5%!"** | No information about potential or the starting gap | Cannot classify | A growth rate is not a gap |
| **Non-example: a low-income country** | GDP per person is low, but workers and equipment are used at a sustainable rate | Not necessarily slack | Potential can itself be low |
| **Edge case: factories destroyed** | Actual output drops sharply, and so does capacity | The gap may change little, or even turn positive | Both lines can move |

The last row is why "GDP fell" does not automatically mean "there is more slack."

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain why output above potential builds price pressure and cannot easily last.

> [!check]- Answer & Why  
> Production relies on unusual effort: overtime, postponed maintenance and very intensive hiring. Firms compete for scarce workers and equipment, which raises costs and encourages faster price rises. The strain on people and machines is why the pace is hard to maintain.

> [!question] 2. Discrimination  
> Classify each as slack, overheating or not enough information.
>
> - A. Actual output is 291 and potential is 300.
> - B. Real GDP fell 2% last year.
> - C. Actual output is 412 and potential is 400.

> [!check]- Answer & Why
>
> - **A: Slack.** The gap is $-9/300 = -3\%$.
> - **B: Not enough information.** You do not know the starting gap or what happened to potential. A fall often signals growing slack, but it does not prove it.
> - **C: Overheating.** The gap is $+12/400 = +3\%$.

> [!question] 3. Novel transfer  
> A central bank believes output is 2% **above** potential and is considering a higher policy interest rate. New evidence shows potential is actually 3% higher than it thought. Actual output is unchanged. What is the revised diagnosis, and how does it affect the case for raising the rate?

> [!check]- Answer & Why  
> Set the old potential to 100. Actual output is 102 and revised potential is 103:
>
> $$
> \text{gap} = \frac{102-103}{103}\times 100\% \approx -1\%
> $$
>
> The diagnosis flips from overheating to **mild slack**. The gap now suggests unemployment slightly above normal and weaker price pressure, so the case for raising the rate is **weaker**. This does not settle the decision, because other sources of price pressure may remain.

> [!question] 4. Spiral link: reading a graph  
> An economy starts at potential. A chart titled "Economy roars back" shows real GDP growth of $-4\%$ in Year 1 and $+1.5\%$ in Year 2. Potential grows 2% in both years. Did slack shrink in Year 2?

> [!check]- Answer & Why  
> **No, it widened.** The line jumps upward because it plots a **rate of change**, not the level of output. Start both levels at 100:
>
| Year | Actual | Potential | Gap |
| --- | --- | --- | --- |
| 1 | 96.00 | 102.00 | about $-5.9\%$ |
| 2 | 97.44 | 104.04 | about $-6.3\%$ |
>
> Actual output grew more slowly than potential, so unemployment would tend to rise further.

### Retention Anchors

**Primitives**

- **Potential output:** the sustainable level of real GDP.
- **Output gap:** (actual − potential) ÷ potential.
- **Normal unemployment:** the above-zero rate that goes with potential.

**Causal edges**

- Negative gap → unemployment above normal → price rises tend to slow.
- Positive gap → unemployment below normal → price rises tend to speed up.
- Actual growing faster than potential → gap moves upward → unemployment tends to fall.
- Actual growing more slowly than potential → gap moves downward → unemployment tends to rise.

**Refuted misconceptions**

- Potential is **not** a physical maximum.
- A healthy economy does **not** have zero unemployment.
- Positive GDP growth does **not** by itself mean slack is shrinking.

**One-line test:** Where is actual relative to potential, and which way is that gap moving?
