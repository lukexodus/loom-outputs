## Plant now, sell months later

### Advance Organizer

**Goal:** write a short season-by-season script in which the last price drives planting, and use it to explain why a delay can make prices swing up and down.

**You already have the parts:**

- **Loops and delays:** an effect can circle back to its cause, and a wait inside that circle can make it overshoot.
- **Stepping through time in code:** a loop applies an update rule once per time step and carries the result forward.
- **Diminishing returns:** each extra sack of fertilizer adds less harvest than the one before.
- **Small shortfall, big jump:** when buyers cannot cut back much, a slightly smaller harvest can raise the price a lot.

**Use this procedure when** producers must decide how much to make well before they know the price they will get.

> [!question] Entry Prediction  
> An onion district normally harvests 100 tonnes a season and sells at $500 per tonne. A storm cuts one harvest to 90 tonnes, and the price jumps to $580.
>
> 1. Can farmers add more onions to the market this week?
> 2. At the next harvest, will the price most likely stay high, return to exactly $500, or fall **below** $500?
>
> Commit to an answer before opening the box.

> [!check]- Answer & Why
>
> 1. **No new production.** This week's onions were planted months ago. A high price cannot create a crop that was never sown.
> 2. In the simple model below, it falls **below** $500. Many farmers see $580, each plants more, and all the extra onions arrive together.
>
> If you picked "return to exactly $500", you probably pictured supply correcting by just the right amount. Nothing in this system tells farmers what the right amount is.

### Conceptual Why + Worked Example

#### Three ideas

1. **Planting decision under expected price.** A farmer chooses how many hectares to plant using a *guess* about the price at harvest time. Our simplest guess is "the same as the last price". This is a modelling assumption, and real farmers may guess differently.
2. **Production lag.** This is the wait between deciding to produce and having something to sell. Here it is one growing season.
3. **Boom-and-bust swing.** A high price leads to heavy planting, then a large harvest and a low price. The low price leads to light planting, then a small harvest and a high price.

```mermaid
flowchart LR
    P["Last price"] -->|"higher price, more area"| A["Area planted"]
    A -->|"DELAY: one growing season"| H["Harvest arrives"]
    H -->|"bigger harvest, lower price"| P
```

This loop pushes back against change: a high price eventually causes a lower one. The delay is why it can push **too far**. While the crop is growing, the old price is still the signal everyone acted on.

#### The district's two rules

These numbers are invented to keep the arithmetic clear.

| Rule | Equation | Why it has this shape |
| --- | --- | --- |
| Farmers plant | area (ha) = 5 + 0.01 × last price | A higher last price draws in more hectares. |
| Buyers pay | price ($/t) = 1300 − 8 × harvest | Each extra tonne lowers the price by $8. |

Yield is 10 tonnes per hectare, so harvest = area × 10. We also assume the whole harvest is sold in its own season, with nothing stored.

#### Find the resting price first

The **resting price** is the price that, once reached, repeats itself. At that point the last price and the new price are the same number, $p$:

$$
p = 1300 - 8 \times 10 \times (5 + 0.01p)
$$

$$
p = 900 - 0.8p \quad\Rightarrow\quad 1.8p = 900 \quad\Rightarrow\quad p = 500
$$

At $500, farmers plant 10 ha, harvest 100 t and receive $500 again. This gives us a baseline for judging every swing.

#### Step two seasons by hand

Start just after the storm, with a last price of $580.

| Step | Season 1 | Season 2 | Why this step |
| --- | --- | --- | --- |
| Read the **last** price | $580 | $436 | It is all farmers know at planting. |
| Choose area | 5 + 5.80 = 10.80 ha | 5 + 4.36 = 9.36 ha | The decision is now locked in. |
| Wait, then harvest | 108 t | 93.6 t | The lag separates decision from result. |
| Set the new price | 1300 − 864 = $436 | 1300 − 748.8 = $551.20 | Buyers respond to what actually arrived. |
| Carry it forward | $436 | $551.20 | It drives the next planting. |

#### Turn it into a script

```python
last_price = 580                  # dollars per tonne, just after the storm
weather = [1, 1, 1, 1, 1, 1]      # 1 means normal yield; one entry per season
season = 0

for w in weather:
    season = season + 1
    area = 5 + 0.01 * last_price  # decide using the LAST price
    harvest = area * 10 * w       # arrives after the wait
    price = 1300 - 8 * harvest    # set by what arrived
    print(season, round(area, 2), round(harvest, 1), round(price))
    last_price = price            # carry forward to the next planting
```

`round` only tidies the printed numbers. The script keeps the unrounded values for its calculations.

| Season | Area (ha) | Harvest (t) | Price ($/t) | Gap from $500 |
| --- | --- | --- | --- | --- |
| 1 | 10.8 | 108.0 | 436 | −64 |
| 2 | 9.36 | 93.6 | 551 | +51 |
| 3 | 10.51 | 105.1 | 459 | −41 |
| 4 | 9.59 | 95.9 | 533 | +33 |
| 5 | 10.33 | 103.3 | 474 | −26 |
| 6 | 9.74 | 97.4 | 521 | +21 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 270" width="100%" role="img" aria-label="Price by season, zigzagging above and below 500 dollars with each swing smaller than the last">  
<title>Damped price swing (svg_diagram)</title>  
<text x="20" y="18" fill="currentColor" font-size="13">Price in dollars per tonne (svg_diagram)</text>  
<line x1="60" y1="130" x2="525" y2="130" stroke="#888" stroke-width="1.5" stroke-dasharray="6 4" />  
<text x="532" y="134" fill="currentColor" font-size="12">rest: 500</text>  
<polyline points="70,50 145,194 220,79 295,171 370,97 445,156 520,109" fill="none" stroke="`#d9771e`" stroke-width="2.5" />  
<g fill="`#d9771e`"><circle cx="70" cy="50" r="4" /><circle cx="145" cy="194" r="4" /><circle cx="220" cy="79" r="4" /><circle cx="295" cy="171" r="4" /><circle cx="370" cy="97" r="4" /><circle cx="445" cy="156" r="4" /><circle cx="520" cy="109" r="4" /></g>  
<g fill="currentColor" font-size="12" text-anchor="middle">  
<text x="70" y="40">580</text><text x="145" y="213">436</text><text x="220" y="69">551</text><text x="295" y="190">459</text><text x="370" y="87">533</text><text x="445" y="175">474</text><text x="520" y="99">521</text>  
<text x="70" y="240">storm</text><text x="145" y="240">1</text><text x="220" y="240">2</text><text x="295" y="240">3</text><text x="370" y="240">4</text><text x="445" y="240">5</text><text x="520" y="240">6</text>  
<text x="295" y="262">Season</text>  
</g>  
</svg>

#### Why each swing is smaller

Follow one gap around the loop. A price $1 above resting adds 0.01 ha, which is 0.1 t of harvest. Each tonne lowers the price by $8. So the next price is $0.1 \times 8 = 0.8$ dollars **below** resting.

Call this 0.8 the **swing factor**:

$$
\text{swing factor} = (\text{extra tonnes per \$1 of price}) \times (\text{price drop per extra tonne})
$$

The gap flips sides each season and shrinks to 0.8 of its size: +80, −64, +51, −41. One storm keeps echoing for many seasons, even though the weather was normal afterwards.

### Faded Example

A cabbage district has these rules:

- area = 2 + 0.01 × last price
- yield = 20 t per hectare
- price = 700 − 2.5 × harvest
- last price = $500

> [!question] Fill the gaps  
> Season 1 is done for you: area = 7 ha, harvest = 140 t, price = $350.
>
> Complete the missing script lines, then work out season 2.
>
> 
>
```python
last_price = 500
for season in [1, 2, 3]:
    area = ______________________
    harvest = area * 20
    price = _____________________
    print(season, area, harvest, price)
    last_price = ________________
```
>
> Then find the swing factor and say whether the swing grows, repeats or fades.

> [!check]- Answer & Why
>
> - `area = 2 + 0.01 * last_price`, because planting uses the price already known.
> - `price = 700 - 2.5 * harvest`, because the price depends on what arrived.
> - `last_price = price`. Without this line, every season would reuse $500 and the loop would be broken.
>
> **Season 2:** area = 2 + 3.50 = 5.5 ha, harvest = 110 t, price = 700 − 275 = **$425**.
>
> **Swing factor:** $1 adds 0.01 ha × 20 t/ha = 0.2 t, and 0.2 × 2.5 = **0.5**. It is below 1, so the swing **fades**.
>
> **Check:** the resting price is $400. The gaps run +100, −50, +25, halving and changing sides each time.

### Boundary Conditions & Failure Modes

#### The swing does not always fade

These cases assume the straight-line rules above and no new shocks.

| Swing factor | What happens |
| --- | --- |
| Below 1 | Swings shrink toward the resting price. |
| Exactly 1 | The same high and low repeat. |
| Above 1 | Swings grow. |

For a growing swing, change the buyers' rule to price = 1700 − 12 × harvest. The resting price is still $500, but the factor is 1.2, and the gaps run +80, −96, +115. Real swings cannot grow forever, because land, water and money run out and area cannot go below zero. The straight-line rules stop being believable before that.

#### "Surely farmers can respond right away?"

A higher price can change some things during a season. A farmer might tend the standing crop more carefully, or find it worth applying somewhat more fertilizer. But the planted area is usually set, and each extra sack adds less. Selling from storage gets *existing* food to buyers sooner or later, but grows nothing new.

The lag also differs widely: weeks for some leafy greens, months for onions, and several years for new coffee trees.

#### When the swing will be weaker

- **Farmers use more than the last price.** If they guess halfway between $580 and the usual $500, they plant for $540. The next price is then $468 instead of $436.
- **There is carryover stock.** Releasing stored food when prices are high, and holding it back when they are low, softens both ends. This works poorly for food that spoils quickly.

#### When the model is the wrong explanation

A zigzag in prices does not prove this loop caused it. Weather may be changing every season. Food may also have been grown but failed to reach buyers, for example because it spoiled in storage or there were too few trucks. Check harvest and planting records before blaming planting decisions.

A boom can also leave lasting effects. If farmers clear habitat to add hectares while prices are high, a later price fall does not automatically restore it.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> A district has: area = 5 + 0.02 × last price; yield = 5 t/ha; price = 1050 − 10 × harvest. The last price was $480.
>
> - Write the script for four seasons.
> - Work out seasons 1 and 2 by hand.
> - Find the swing factor and describe the long-run pattern.
> - Midway through season 1, the price at a nearby market rises to $600. What happens to the area planted for season 1?

> [!check]- Answer & Why
>
> 
>
```python
last_price = 480
for season in [1, 2, 3, 4]:
    area = 5 + 0.02 * last_price
    harvest = area * 5
    price = 1050 - 10 * harvest
    print(season, area, harvest, price)
    last_price = price
```
>
> - **Season 1:** area 14.6 ha, harvest 73 t, price $320.
> - **Season 2:** area 11.4 ha, harvest 57 t, price $480.
> - **Swing factor:** 0.02 × 5 = 0.1 t per $1, and 0.1 × 10 = **1**. The price alternates between $320 and $480 for as long as the rules hold. The resting price is $400, and each gap of 80 returns at full size on the other side.
> - **Mid-season rise:** the area does not change, because it was chosen at planting. In this script the nearby price has no effect at all. In real life it might change crop care or where the harvest is sold.

> [!question] 2. Transfer to a new case  
> Coffee prices are high. Many growers plant new trees, which take about four years to give a good crop. A commentator says, "Farmers are responding, so the high price will be gone by next year." A year later the price is still high, and still more growers plant.
>
> Evaluate the claim. What could happen later, and what information would you want?

> [!check]- Answer & Why  
> **The claim is poorly supported.** Trees planted now will add little by next year. Other things, such as unusually good weather, could lower the price sooner, but the new planting would not be the reason.
>
> **What could follow:** while the price stays high, each year adds more young trees that are not yet producing. Several rounds of planting may then start bearing within a few years of one another, pushing supply up and the price down. Trees produce for many years, so the low-price period could last.
>
> **Information to seek:** how many hectares were newly planted in each recent year, when they will bear, how many old trees are being removed, and how much stock is stored.
>
> **Graded verdict:** "Supply is likely to rise later" is reasonable. "The high price will be gone next year because of this planting" is not. The size and date of any later fall remain uncertain.

### Retention Anchors

**Decision trigger:** when you see "prices are high, so producers will fix it", ask:

1. When was the current supply decided?
2. How long until a new decision produces something to sell?
3. What price are producers likely to act on?
4. How many are responding at once, and how strongly?

**Invariant for this model:** planting uses the **old** price, the harvest sets the **new** price, and only then does the new price become the old one.

**Script order:** decide → harvest → price → carry forward.

**Error traps:**

- Letting this season's price change this season's planted area.
- Forgetting `last_price = price`.
- Assuming every swing fades.
- Treating a price zigzag as proof of a planting cycle.
