## Gigatonnes Without Fear: Big Numbers, Ratios, and Percent

### Advance Organizer

**Goal.** Given a large environmental number, you will be able to say how big it is compared with something else, what share of a whole it is, and how much it has changed.

**Refresher (Rates and Units That Cancel).** A rate is an amount per time, and units cancel like numbers in a fraction, so amount = rate × time leaves only the amount.

**When to use this.** Reach for these tools whenever a claim says "millions of tonnes", "three times more", "cut by 40%" or "we offset most of it".

**Words you will need:**

- A **tonne** (t) is 1,000 kilograms.
- **CO₂** is short for carbon dioxide, the gas at the centre of climate accounting.
- **Fossil emissions** are CO₂ released by using coal, oil and gas, and by making cement.
- **Land-use change emissions** are CO₂ released by changing how land is used, such as clearing forest.

> [!question] Entry Prediction  
> Commit to an answer for both before opening the box.
>
> 1. A million seconds is about 12 days. About how long is a billion seconds?
> 2. A lake's fish count falls by 50%, then rises by 50%. Is it back where it started?

> [!check]- Answer & Why
>
> 1. **About 32 years.** A billion is a thousand millions, so you need a thousand batches of 12 days.
> 2. **No. It is at 75% of the start.** Starting from 200 fish, a 50% fall removes 100. The 50% rise is taken from the remaining 100, so it adds only 50, giving 150.
>
> Both traps come from the same habit: reading a number without asking "compared with what?"

### Conceptual Why + Worked Example

#### Tool 1: Powers of ten and metric prefixes

A **power of ten** counts how many tens are multiplied together: $10^3 = 10 \times 10 \times 10 = 1{,}000$. A **metric prefix** is a letter in front of a unit that stands for one of these powers.

| Unit | Read as | Tonnes | Power of ten |
| --- | --- | --- | --- |
| t | tonne | 1 | $10^0$ |
| kt | kilotonne (thousand) | 1,000 | $10^3$ |
| Mt | megatonne (million) | 1,000,000 | $10^6$ |
| Gt | gigatonne (billion) | 1,000,000,000 | $10^9$ |

Each step down the table **multiplies** by 1,000. That is why a billion is not "a bit more" than a million.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" role="img" aria-label="A bar for one billion spans the whole width, while the bar for one million is a barely visible sliver">  
<title>Million and billion in true proportion (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="170" fill="`#ffffff`" />  
<text x="20" y="24" font-family="sans-serif" font-size="15" fill="`#111111`">Million and billion in true proportion (svg_diagram)</text>  
<text x="20" y="52" font-family="sans-serif" font-size="13" fill="`#111111`">1 billion</text>  
<rect x="20" y="60" width="600" height="26" fill="`#2b6cb0`" />  
<text x="20" y="112" font-family="sans-serif" font-size="13" fill="`#111111`">1 million</text>  
<rect x="20" y="120" width="0.6" height="26" fill="`#c05621`" />  
<line x1="70" y1="133" x2="26" y2="133" stroke="`#111111`" stroke-width="1.5" />  
<path d="M24 133 L32 129 L32 137 Z" fill="`#111111`" />  
<text x="76" y="138" font-family="sans-serif" font-size="13" fill="`#111111`">this sliver is one thousandth of the blue bar</text>  
</svg>

To divide powers of ten, subtract the small raised numbers: $10^9 / 10^6 = 10^{3}$. So 1 Gt = 1,000 Mt, and converting is ordinary unit cancellation:

$$
38.2\ \cancel{\text{Gt}} \times \frac{1{,}000\ \text{Mt}}{1\ \cancel{\text{Gt}}} = 38{,}200\ \text{Mt}
$$

#### Tool 2: Ratio

A **ratio** is one quantity divided by another. When both have the same unit, the units cancel and you are left with a pure "times as big" number. A billion to a million is $10^9 / 10^6 = 1{,}000$.

A **share** is a special ratio, part ÷ whole. **Percent** means "per hundred", so multiply a share by 100 to read it as a percent.

#### Tool 3: Percent change

**Percent change** compares a change with where you started:

$$
\text{percent change} = \frac{\text{new} - \text{old}}{\text{old}} \times 100\%
$$

A positive result is a rise and a negative one is a fall. The **old** value goes on the bottom because the question is "how big is the change next to what we had?"

A shortcut is the **multiplier**: a 50% fall means × 0.5, and a 50% rise means × 1.5. Changes that follow one another multiply.

```mermaid
flowchart LR
    A["Start: 200 fish"] -->|"50% fall: times 0.5"| B["100 fish"]
    B -->|"50% rise: times 1.5"| C["150 fish = 75% of start"]
    B -->|"100% rise: times 2"| D["200 fish = back to start"]
```

Since $0.5 \times 1.5 = 0.75$, the loss is not undone. To undo × 0.5 you need × 2, which is a **100%** rise. The fall was measured from a big base, and the recovery is measured from a small one.

#### Worked example: this year's carbon balance sheet

The 2026 Global Carbon Budget, an annual scientific accounting, projects 38.2 billion tonnes of fossil CO₂ this year. It also projects 5.1 billion tonnes from land-use change, for a total of 43.3, up from 42.8 last year. [news.exeter.ac.uk](https://news.exeter.ac.uk/faculty-of-environment-science-and-economy/fossil-co2-emissions-decrease-in-2026/)

Think of the air as a **stock**, emissions as its **inflow**, and uptake by land and ocean as its **outflow**.

**Step 1. Turn the yearly rate into something graspable.**

$$
\frac{43.3 \times 10^9\ \text{t}}{\text{year}} \times \frac{1\ \text{year}}{365\ \text{days}} \approx 119 \times 10^6\ \frac{\text{t}}{\text{day}} = 119\ \text{Mt per day}
$$

*Why:* changing the time unit leaves the rate the same but makes its size easier to picture.

**Step 2. Compare the two inflows (ratio).**

$$
38.2\ \text{Gt} / 5.1\ \text{Gt} \approx 7.5
$$

*Why:* this answers "how many times as big?" Fossil emissions are about 7.5 times land-use emissions.

**Step 3. Find the land-use share (part ÷ whole).**

$$
5.1 / 43.3 \approx 0.118 = 11.8\%
$$

*Why:* the whole is the total inflow. The fossil share is the other 88.2%.

**Step 4. Find the change in the total (percent change).**

$$
\frac{43.3 - 42.8}{42.8} \times 100\% \approx +1.2\%
$$

*Why:* last year is the starting point, so 42.8 goes on the bottom.

**Step 5. Balance the sheet.** Over the past decade, land and ocean took up 49% of human-caused emissions. Applying that share to this one year is a rough estimate of my own, not a measurement [Inference]. [cger.nies.go.jp](https://cger.nies.go.jp/gcp/pdf/20261110/Key%20Messages%20Global%20Carbon%20Budget%202026.pdf)

| Balance sheet line | Gt CO₂ in 2026 |
| --- | --- |
| Inflow: fossil | 38.2 |
| Inflow: land-use change | 5.1 |
| **Total inflow** | **43.3** |
| Outflow: land and ocean (43.3 × 0.49) | about 21.2 |
| **Added to the stock in the air** | **about 22.1** |

The same report projects that fossil emissions will decrease 0.4% while the total rises. Always ask which line of the sheet a headline is about. [cger.nies.go.jp](https://cger.nies.go.jp/gcp/pdf/20261110/Key%20Messages%20Global%20Carbon%20Budget%202026.pdf)

> [!question] Quick Check  
> The report estimates that 150 Gt CO₂ can still be emitted for an even chance of keeping warming below 1.5 °C. At 43.3 Gt per year, how long would that last? [cger.nies.go.jp](https://cger.nies.go.jp/gcp/pdf/20261110/Key%20Messages%20Global%20Carbon%20Budget%202026.pdf)

> [!check]- Answer & Why  
> $150\ \text{Gt} / (43.3\ \text{Gt per year}) \approx 3.5$ years. This is amount = rate × time, rearranged to time = amount ÷ rate. It assumes the rate stays the same, and the 150 Gt is itself an estimate.

### Faded Example

A **trophic cascade** is a chain reaction through who eats whom. Here, sea otters eat sea urchins, and urchins eat kelp (a large seaweed). The counts below are invented for practice.

A survey line holds **800 kelp plants**. Otters disappear, urchins multiply, and kelp falls by **75%**. Otters then return, and kelp rises by **75%**. A report announces: "The rebound has reversed the loss."

1. **After the fall (done for you):** the multiplier is $1 - 0.75 = 0.25$, so $800 \times 0.25 = 200$ plants.
2. **After the rise:** $200 \times \underline{\hspace{2em}} = \underline{\hspace{2em}}$ plants.
3. **Share of the original:** $\underline{\hspace{2em}} / 800 \times 100\% = \underline{\hspace{2em}}$
4. **Rise needed from 200 to get back to 800:** $\underline{\hspace{2em}}\%$
5. **Rewrite the report's sentence honestly.**

> [!check]- Answer & Why  
> 2. $200 \times 1.75 = 350$ plants. A 75% rise keeps the whole 200 and adds 0.75 of it.  
> 3. $350 / 800 \times 100\% \approx 44\%$. The share is measured against the original 800.  
> 4. $(800 - 200) / 200 \times 100\% = 300\%$. The missing 600 plants are three times what is left.  
> 5. "Kelp has recovered from 200 to 350 plants, which is still less than half of the original 800."
>
> The arithmetic tells you what rise is **needed**, not whether nature will **deliver** it. Ecosystems need not retrace their path: bare, urchin-dominated rock can persist even after pressure on the system is eased.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Old value is 0 | You cannot divide by zero | Report the actual amounts |
| Tiny base | 2 nests to 6 nests is "+200%" but only 4 more nests | Give the counts beside the percent |
| Value can cross zero, such as land switching from releasing CO₂ to absorbing it | Percent change becomes misleading | Report the difference with its sign |
| Rounded inputs | Small changes get distorted | Use unrounded figures |
| Different wholes | 10% of one country's emissions and 10% of another's are different amounts | Convert to tonnes before adding or comparing |
| Different units | Tonnes of **carbon** and tonnes of **CO₂** differ by a factor of about 3.7 | Match them before dividing |

The rounding trap shows up in real data. Fossil emissions were about 38.4 Gt in 2025 and 38.2 Gt in 2026. Those rounded figures give a fall of 0.5%, while the report's unrounded result is 0.4%. [cger.nies.go.jp](https://cger.nies.go.jp/gcp/pdf/20261110/Key%20Messages%20Global%20Carbon%20Budget%202026.pdf)

**Percent versus percentage points.** If a share moves from 10% to 12%, it rose by 2 **percentage points** (12 − 10), which is a 20% rise (2 ÷ 10). Check which one a claim means.

**A falling flow is not a falling stock.** If emissions drop 0.4%, the inflow is slightly smaller, but the stock in the air keeps growing for as long as inflow exceeds outflow.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem: how big is new carbon removal?  
> **Carbon dioxide removal** means taking CO₂ out of the air and storing it. In 2025, newer methods (not counting familiar ones such as planting forests) removed about 0.002 Gt CO₂. Fossil emissions that year were about 38.4 Gt.
>
> 1. Write the removal in Mt.
> 2. How many times as big were emissions as removal?
> 3. What percent of emissions did the removal equal?
> 4. How many minutes of the year's emissions did it cover? (A year has 525,600 minutes.) [cger.nies.go.jp](https://cger.nies.go.jp/gcp/pdf/20261110/Key%20Messages%20Global%20Carbon%20Budget%202026.pdf)

> [!check]- Answer & Why
>
> 1. $0.002 \times 1{,}000 = 2$ Mt, because 1 Gt = 1,000 Mt.
> 2. $38.4 / 0.002 = 19{,}200$ times. The units match, so they cancel.
> 3. $0.002 / 38.4 \times 100\% \approx 0.0052\%$. The part is removal and the whole is emissions.
> 4. $525{,}600 \times (0.002 / 38.4) \approx 27$ minutes. The same share is applied to the year's time, treating emissions as a steady rate.
>
> "2 million tonnes removed" sounds huge until you put it beside the matching whole.

> [!question] Transfer: audit an offset claim  
> A **carbon offset** is a credit a buyer pays for, standing for CO₂ claimed to be avoided or removed somewhere else.
>
> An invented company emitted 2.0 Mt CO₂ last year and 2.4 Mt this year. It bought offsets for 1,800 kt: 1,500 kt for **avoided** emissions (paying to prevent a release elsewhere) and 300 kt for **removal**. Its advertisement says, "We cancelled 75% of our emissions."
>
> 1. By what percent did its own emissions change?
> 2. Where does "75%" come from?
> 3. What share is matched by removal?
> 4. Using inflow and outflow, judge the word "cancelled".

> [!check]- Answer & Why
>
> 1. $(2.4 - 2.0) / 2.0 \times 100\% = +20\%$. Its own inflow to the air grew.
> 2. $1{,}800$ kt $= 1.8$ Mt, and $1.8 / 2.4 = 75\%$. The division is correct, but it counts both kinds of credit as equal.
> 3. $0.3 / 2.4 = 12.5\%$.
> 4. The company's 2.4 Mt still entered the air. Only removal adds an outflow, so at best $2.4 - 0.3 = 2.1$ Mt was added on net. Avoided-emission credits claim that **someone else's** inflow is smaller than it would have been. That can be worthwhile, but it takes nothing out of the air, and it depends on what would have happened otherwise.
>
> Even the 300 kt is not guaranteed. It counts only if the removal really happens, would not have happened anyway, and stays stored. A planted forest that later burns can return its carbon to the air.

### Retention Anchors

**Decision triggers**

| The claim says | Ask | Calculate |
| --- | --- | --- |
| "Millions" or "billions" | Which prefix? | Convert to one unit |
| "X times more" | Same units? | A ÷ B |
| "X% of" | Of what whole? | part ÷ whole × 100% |
| "Up or down X%" | From what starting value? | (new − old) ÷ old × 100% |

**Invariants**

- Kilo to mega to giga: each step is × 1,000.
- Changes that follow one another multiply their multipliers.
- A ratio or percent means little until you know what is on the bottom.

**Common error traps**

- Treating a billion as slightly more than a million.
- Believing that a 50% cut and a 50% rise cancel.
- Reading a smaller emissions rate as a shrinking stock in the air.
- Treating an offset credit as proof of net removal.

**Next:** *Joules, Watts, and Watts per Square Metre* applies these prefixes and unit cancellations to new units.
