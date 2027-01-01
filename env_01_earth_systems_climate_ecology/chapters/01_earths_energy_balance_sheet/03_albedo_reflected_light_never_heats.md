## Albedo: Reflected Light Never Heats

### Advance Organizer

**Goal.** You will compute how much sunlight an icy, an open-ocean and a cloudy patch each absorb, then predict which gains energy fastest.

**What you bring**

- **Why divide by four:** sunlight caught on a disk is spread over a sphere with four times that area, so the planet-wide average input is about 340 W/m².
- **Big numbers and percent:** percent change is (new − old) ÷ old × 100, and powers of ten keep large areas manageable.

**When this procedure applies.** Use it whenever sunlight falls on a patch and you know two things: how much arrives, and what fraction is sent back.

In [The Planet's Bank Statement] you tracked sunlight in and heat out. This unit sharpens the "in" line, because not all arriving sunlight is deposited.

> [!question] Entry Prediction  
> Three patches receive the same sunlight:
>
> - **A:** bare sea ice
> - **B:** open ocean under a clear sky
> - **C:** open ocean under a thick cloud
>
> Which absorbs the most? Do B and C absorb the same amount, since the water is the same?

> [!check]- Answer & Why  
> **B absorbs the most. B and C are not the same.**
>
> Dark water sends back very little light. A cloud sends a large share of sunlight back up **before it reaches the water**, so the water's darkness matters much less in C. The tempting shortcut, "only the ground reflects," misses whatever the light meets first.

### Conceptual Why + Worked Example

#### Two new words

**Absorbed** light is taken in, and its energy stays in whatever took it in. **Reflected** light is bounced away, and it leaves its energy with nothing at the point of bounce.

**Albedo** (written $\alpha$, "alpha") is the fraction of arriving sunlight that is reflected. It has no units and runs from 0 to 1:

- $\alpha = 0$ means everything is absorbed.
- $\alpha = 1$ means everything is reflected.

#### Deriving the rule

Call the incoming sunlight $S$, in W/m². Seen from above a patch, sunlight is either sent back up or taken in somewhere inside it:

$$
S = \text{reflected} + \text{absorbed}
$$

By the definition of albedo, reflected $= \alpha S$. Rearrange to isolate what stays:

$$
\text{absorbed} = S - \alpha S = S\,(1-\alpha)
$$

Think of reflected light as a deposit that bounced: it shows up at the counter but never enters the account. **Where the analogy breaks:** reflected light can travel on and be absorbed by something else. It is gone from the planet's account only if it escapes to space.

#### Typical contrasts

These are rounded, approximate ranges. Real values vary with conditions.

| What sunlight meets | Typical albedo | Appearance |
| --- | --- | --- |
| Fresh snow | 0.8 to 0.9 | Very bright |
| Bare sea ice | 0.5 to 0.7 | Bright |
| Clouds (thin to thick) | about 0.2 to 0.8 | Grey to brilliant white from above |
| Desert sand | 0.3 to 0.4 | Fairly bright |
| Grassland and crops | 0.15 to 0.25 | Medium |
| Forest | 0.08 to 0.2 | Dark |
| Open ocean, high sun | about 0.06 | Very dark |

#### Worked example: three patches

**Setup.** Give every patch $S = 340$ W/m², so that only albedo differs. This is the planet-wide average, not the sunlight at any particular place. Use $\alpha = 0.60$ for ice, $0.06$ for clear ocean and $0.50$ for cloud over ocean.

| Step | Ice | Clear ocean | Cloudy ocean | Why this step |
| --- | --- | --- | --- | --- |
| 1. Incoming $S$ | 340 | 340 | 340 | Fix the inflow so the comparison is fair |
| 2. Albedo $\alpha$ | 0.60 | 0.06 | 0.50 | Describe the whole patch as seen from above |
| 3. Reflected $\alpha S$ | 204 | 20 | 170 | This share does not heat the patch |
| 4. Absorbed $S(1-\alpha)$ | **136** | **320** | **170** | This is the energy that goes in |
| 5. Check: sum of 3 and 4 | 340 | 340 | 340 | No sunlight created or lost |

All flows are in W/m².

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 330" width="100%" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>(svg_diagram) Incoming, reflected and absorbed sunlight for ice, clear ocean and cloudy ocean</title>  
<text x="330" y="18" text-anchor="middle" font-weight="bold">Where 340 W/m² goes (svg_diagram)</text>  
<text x="110" y="42" text-anchor="middle">Sea ice</text>  
<text x="330" y="42" text-anchor="middle">Clear ocean</text>  
<text x="550" y="42" text-anchor="middle">Cloud over ocean</text>  
<rect x="30" y="200" width="160" height="24" fill="`#bfdbfe`" />  
<rect x="250" y="200" width="160" height="24" fill="`#1e40af`" />  
<rect x="470" y="200" width="160" height="24" fill="`#1e40af`" />  
<ellipse cx="550" cy="135" rx="80" ry="20" fill="`#9ca3af`" />  
<line x1="70" y1="60" x2="70" y2="188" stroke="`#d97706`" stroke-width="17" />  
<polygon points="56,186 84,186 70,200" fill="`#d97706`" />  
<line x1="290" y1="60" x2="290" y2="188" stroke="`#d97706`" stroke-width="17" />  
<polygon points="276,186 304,186 290,200" fill="`#d97706`" />  
<line x1="510" y1="60" x2="510" y2="108" stroke="`#d97706`" stroke-width="17" />  
<polygon points="496,106 524,106 510,120" fill="`#d97706`" />  
<line x1="150" y1="200" x2="150" y2="70" stroke="`#6b7280`" stroke-width="10" />  
<polygon points="141,72 159,72 150,58" fill="`#6b7280`" />  
<line x1="370" y1="200" x2="370" y2="70" stroke="`#6b7280`" stroke-width="2" />  
<polygon points="365,72 375,72 370,58" fill="`#6b7280`" />  
<line x1="590" y1="118" x2="590" y2="70" stroke="`#6b7280`" stroke-width="8.5" />  
<polygon points="582,72 598,72 590,58" fill="`#6b7280`" />  
<line x1="550" y1="156" x2="550" y2="196" stroke="`#d97706`" stroke-width="3" stroke-dasharray="5 4" />  
<line x1="110" y1="224" x2="110" y2="275" stroke="`#dc2626`" stroke-width="7" />  
<polygon points="102,273 118,273 110,287" fill="`#dc2626`" />  
<line x1="330" y1="224" x2="330" y2="275" stroke="`#dc2626`" stroke-width="16" />  
<polygon points="317,273 343,273 330,287" fill="`#dc2626`" />  
<line x1="550" y1="224" x2="550" y2="275" stroke="`#dc2626`" stroke-width="8.5" />  
<polygon points="541,273 559,273 550,287" fill="`#dc2626`" />  
<text x="163" y="100">204 back</text>  
<text x="378" y="100">20 back</text>  
<text x="600" y="100">170</text>  
<text x="600" y="116">back</text>  
<text x="110" y="307" text-anchor="middle">136 absorbed</text>  
<text x="330" y="307" text-anchor="middle">320 absorbed</text>  
<text x="550" y="307" text-anchor="middle">170 absorbed (cloud + water)</text>  
</svg>

#### Reading the result

**Ranking:** clear ocean (320) > cloudy ocean (170) > ice (136).

- The clear ocean absorbs $319.6 \div 136 \approx 2.35$ times as much as the ice.
- Adding the cloud changes ocean absorption by $(170 - 319.6) \div 319.6 \approx -47\%$, even though the water itself is unchanged.

**Scale it up.** Over 1 km² ($10^6$ m²), the ocean absorbs this much more than the ice:

$$
(319.6 - 136)\ \text{W/m}^2 \times 10^6\ \text{m}^2 \approx 1.8 \times 10^8\ \text{W}
$$

**Prediction.** If outgoing heat and the way each patch stores energy were the same, the clear ocean would warm most. Those are real "ifs," examined below.

**A planet-wide check.** Earth's average albedo is about 0.29, so it absorbs $340 \times (1 - 0.29) \approx 240$ W/m². That is the deposit line on the planet's bank statement.

#### The procedure

```mermaid
flowchart TD
    A["Find incoming sunlight S for this patch and period"] --> B["Find albedo of the whole patch as seen from above"]
    B --> C["Reflected = albedo × S"]
    B --> D["Absorbed = S × (1 − albedo)"]
    C --> E{"Does reflected + absorbed equal S?"}
    D --> E
    E -->|Yes| F["Multiply by area for watts"]
    F --> G["Multiply by seconds for joules"]
    E -->|No| H["Recheck the arithmetic"]
```

### Faded Example

**Scenario.** Soot settles on a 3 km² snowfield, and its albedo falls from 0.80 to 0.50. Take $S = 200$ W/m² as the average over a full day.

**Done for you (clean snow):** absorbed $= 200 \times (1 - 0.80) = 40$ W/m².

> [!question] Your steps
>
> 1. Sooty snow: absorbed = ____ × (1 − ____) = ____ W/m²
> 2. Extra absorption per square metre = ____ W/m²
> 3. Percent change in **albedo** = ____ %. Percent change in **absorbed sunlight** = ____ %
> 4. Extra power over 3 km² = ____ W
> 5. Extra energy in one day (86,400 s) = ____ J

> [!check]- Answer & Why
>
> 1. $200 \times (1 - 0.50) = 100$ W/m². The same sunlight arrives, but a larger share stays.
> 2. $100 - 40 = 60$ W/m².
> 3. Albedo changes by $(0.50 - 0.80) \div 0.80 = -37.5\%$. Absorption changes by $(100 - 40) \div 40 = +150\%$. The two differ because absorption depends on $1 - \alpha$, which went from 0.20 to 0.50. On bright surfaces, a modest darkening is a large relative gain.
> 4. 3 km² is $3 \times 10^6$ m², so $60 \times 3 \times 10^6 = 1.8 \times 10^8$ W.
> 5. $1.8 \times 10^8 \times 86{,}400 \approx 1.6 \times 10^{13}$ J. A watt is a joule per second, so multiplying by seconds leaves joules.

### Boundary Conditions & Failure Modes

The formula gives **absorbed sunlight**. It does not by itself give a temperature.

| Failure mode | What goes wrong | What to do |
| --- | --- | --- |
| "Absorbs most, so warms most" | Deep, stirred water spreads energy through a large mass and warms slowly. Some energy melts ice or evaporates water instead of raising temperature. | Treat absorption as one inflow. Check outflows and where the energy goes. |
| Using equal sunlight everywhere | High latitudes receive less on yearly average, and night receives none. | Use the $S$ for that place and period. |
| Adding albedos of cloud and water | Light bounces between layers, so the fractions do not simply add. | Use the measured albedo of the combined patch from above. |
| Judging a cloud by sunlight alone | Clouds also change the outgoing heat side of the ledger. | Say "less sunlight absorbed," not "net cooling." |
| Treating reflected light as destroyed | A bright wall can bounce light onto dark pavement, which absorbs it. | Ask where the reflected light goes next. |
| Treating albedo as fixed | Snow ages, soot darkens it, and water reflects much more when the sun is low. | Match the albedo to the conditions. |
| Trusting your eyes | Sunlight includes invisible wavelengths, so visible brightness can mislead. | Use measured albedo for all sunlight. |

**Weather is not climate.** *Weather* is what happens on a particular day. *Climate* is the long-run pattern of weather over many years. One cloudy afternoon lowers absorption that afternoon; it does not show that a region's average albedo has changed. For that claim you need long records and a trend.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem
>
| Patch | Incoming $S$ (W/m²) | Albedo |
| --- | --- | --- |
| Subtropical desert | 380 | 0.40 |
| Northern forest | 200 | 0.12 |
| Thick cloud over ocean | 380 | 0.70 |
>
> Rank them by absorbed sunlight. Does the darkest patch come first? Explain.

> [!check]- Answer & Why
>
| Patch | Calculation | Absorbed (W/m²) |
| --- | --- | --- |
| Desert | $380 \times 0.60$ | 228 |
| Forest | $200 \times 0.88$ | 176 |
| Cloudy ocean | $380 \times 0.30$ | 114 |
>
> **Desert > forest > cloudy ocean.** The forest is darkest but comes second. Absorption depends on both the fraction kept, $1 - \alpha$, and the amount arriving, $S$. Comparing albedos alone works only when $S$ is equal.

> [!question] Transfer: audit an impact assessment  
> A carbon-offset proposal (a payment scheme that claims to make up for CO₂ released elsewhere) would plant dark conifers across 5 km² of open, snowy land. Its assessment says:
>
> *"The soil is unchanged, so reflection is unchanged. The trees store carbon, so the project can only help the climate."*
>
> For the snowy months, take $S = 100$ W/m², open snow $\alpha = 0.60$, and mature forest over snow $\alpha = 0.20$. Find the change in absorbed power. Then judge both sentences.

> [!check]- Answer & Why  
> **Sunlight line**
>
> - Before: $100 \times 0.40 = 40$ W/m²
> - After: $100 \times 0.80 = 80$ W/m²
> - Change: $+40$ W/m², or $+100\%$
> - Over $5 \times 10^6$ m²: $2 \times 10^8$ W more absorbed, averaged over the snowy months
>
> **"Reflection is unchanged" is wrong.** Sunlight now meets tree crowns before it can reach bright snow. This is the cloud case again: what lies on top changes the albedo of the whole patch. The change also arrives gradually as the trees grow.
>
> **"Can only help" is unsupported.** Stored carbon is a *stock*. Growth is an inflow, while fire, disease, decay and logging are outflows. Planting does not guarantee net removal. The assessment also omits the added sunlight absorption.
>
> **What you cannot conclude yet:** that the project is harmful overall. This unit gives no way to weigh the extra sunlight against the stored carbon, and snow-free months need their own calculation. The sound verdict is that the assessment's ledger is incomplete.

### Retention Anchors

**Decision triggers**

- A claim about bright or dark surfaces: compute $S(1-\alpha)$.
- A change in land cover, ice or cloud: compute **before** and **after**.
- A comparison across places: check that $S$ is the same.

**Invariants**

- Reflected + absorbed = incoming.
- Albedo lies between 0 and 1.
- Lower albedo means more absorption **when incoming sunlight is equal**.

**Error traps**

- Multiplying by $\alpha$ when you want absorbed light. That gives the **reflected** part.
- Forgetting clouds. Whatever sunlight meets first counts.
- Reading percent change in albedo as percent change in absorption.
- Jumping from absorbed sunlight straight to a temperature.

**Next:** [Warmer Things Glow Harder] takes up the other side of the ledger and asks how a planet settles on a temperature.
