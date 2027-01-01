## Three ways to print smaller

### Advance Organizer

In **Why fine lines blur**, you saw that a fine repeating pattern spreads light into wide angles (diffraction), and if the lens cannot catch enough of that spread, the lines smear together. The limit is:

$$
R = k_1 \times \frac{\lambda}{NA}
$$

- $R$ is the smallest **half-pitch**: half the repeat distance of "line plus gap."
- $\lambda$ is the light's wavelength.
- $NA$ (numerical aperture) measures how wide a cone of light the optics gather.
- $k_1$ scores how cleverly the process is run. For one exposure of evenly repeating lines, it cannot go below 0.25.

That gives three routes: **raise NA**, **shorten λ**, or **stop asking one exposure to do the whole job**.

> [!question] Entry Prediction  
> A factory's tool uses 193 nm light with air between lens and wafer, $NA = 0.93$ and $k_1 = 0.28$. You need a 20 nm half-pitch.
>
> 1. What can the tool print?
> 2. If you print the layer in two passes instead, will it cost about the same as one?

> [!check]- Answer & Why
>
> 1. $0.28 \times 193 / 0.93 \approx 58$ nm, nearly three times too coarse. Even a perfect $k_1 = 0.25$ gives only about 52 nm, so process skill alone cannot close the gap.
> 2. No. A second pass repeats costly steps, needs alignment to the first, and gives defects another chance to appear. The numbers are worked below.

### Chunked Structure & Dual Coding

```mermaid
flowchart TD
    F["Need finer lines than one tool can print"]
    F --> A["Raise NA<br/>water under the lens"]
    F --> B["Shorten wavelength<br/>extreme ultraviolet"]
    F --> C["Split the layer<br/>multiple patterning"]
    A --> AP["Price: water handling,<br/>new defect sources"]
    B --> BP["Price: vacuum, mirrors,<br/>very costly tool"]
    C --> CP["Price: more steps and masks,<br/>alignment risk"]
```

#### Route 1: Put water under the lens

**Water-immersion deep ultraviolet** keeps the 193 nm light (invisible "deep ultraviolet") and fills the thin space between the last lens and the wafer with very pure water.

Why it works: $NA = n \times \sin\theta$. Here $\theta$ is the half-angle of the light cone, and $n$ (**refractive index**) says how strongly a material slows and bends light.

| Between lens and wafer | $n \times \sin\theta$ | $NA$ | $R$ at $k_1 = 0.28$ |
| --- | --- | --- | --- |
| Air | $1.00 \times 0.93$ | 0.93 | 58 nm |
| Water | $1.44 \times 0.94$ | 1.35 | 40 nm |

Production tools of this kind reach NA 1.35, with resolution down to about 38 nm. [asml](https://asml.com/en/products/duv-lithography-systems/twinscan-nxt2000i)

**Price:** water must flow under a fast-moving lens without leaving droplets or bubbles. Either can spoil the pattern, which raises defect density $D$.

#### Route 2: Use much shorter light

**Extreme ultraviolet (EUV)** uses 13.5 nm light. Glass, water and even air absorb it, so:

- the light path is in **vacuum** (the air is pumped out);
- lenses are replaced by **mirrors** built from many thin layers;
- the mask reflects light instead of letting it through.

A standard EUV tool has $NA = 0.33$ and prints about 13 nm in a single exposure. [tomshardware](https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na?type=News)

The wavelength is 14 times shorter, but NA is also about 4 times smaller. At equal $k_1$, compare $\lambda / NA$:

$$
\frac{193/1.35}{13.5/0.33} = \frac{143}{40.9} \approx 3.5
$$

So the gain over water immersion is about **3.5 times**, not 14.

**Price:** each mirror reflects only about 70% of the light. Over an illustrative 10 mirrors, $0.7^{10} \approx 0.03$, so about 3% arrives. That calls for a very powerful light source and a complex machine, at roughly $180 million per tool. [tomshardware](https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na?type=News)

A newer version, **High-NA EUV**, pulls the NA lever too. It raises NA to 0.55 for about 8 nm resolution, at roughly $380 million. [electronics-insider](https://electronics-insider.com/blog/asml-high-na-euv-maskless-lithography-2026)

#### Route 3: Print one layer in pieces

**Multiple patterning** builds one dense layer from two or more easier patterning rounds. The light and lens stay the same.

The simplest form prints every other line, **etches** it (cuts it permanently into the material underneath), then prints and etches the lines in between.

**Figure: two masks make one fine pattern (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 225" width="100%" role="img" aria-label="Two interleaved exposures halve the pitch; a shifted second exposure makes uneven gaps">  
<title>Pitch splitting and overlay error (svg_diagram)</title>  
<g font-size="13" fill="currentColor">  
<text x="4" y="30">A alone</text><text x="4" y="75">B alone</text><text x="4" y="120">A + B aligned</text><text x="4" y="165">B shifted 3 nm</text>  
<text x="203" y="205" text-anchor="middle">23 nm</text><text x="283" y="205" text-anchor="middle">17 nm</text>  
</g>  
<g fill="`#3b7dd8`">  
<rect x="140" y="12" width="40" height="28" /><rect x="300" y="12" width="40" height="28" /><rect x="460" y="12" width="40" height="28" />  
<rect x="140" y="102" width="40" height="28" /><rect x="300" y="102" width="40" height="28" /><rect x="460" y="102" width="40" height="28" />  
<rect x="140" y="147" width="40" height="28" /><rect x="300" y="147" width="40" height="28" /><rect x="460" y="147" width="40" height="28" />  
</g>  
<g fill="`#e0862b`">  
<rect x="220" y="57" width="40" height="28" /><rect x="380" y="57" width="40" height="28" /><rect x="540" y="57" width="40" height="28" />  
<rect x="220" y="102" width="40" height="28" /><rect x="380" y="102" width="40" height="28" /><rect x="540" y="102" width="40" height="28" />  
<rect x="226" y="147" width="40" height="28" /><rect x="386" y="147" width="40" height="28" /><rect x="546" y="147" width="40" height="28" />  
</g>  
<g stroke="currentColor" stroke-width="1.5">  
<line x1="180" y1="186" x2="226" y2="186" /><line x1="266" y1="186" x2="300" y2="186" />  
</g>  
</svg>

Each exposure repeats every 80 nm, but together they repeat every 40 nm (a 20 nm half-pitch). The bottom row shows the catch: an **overlay** error of 3 nm turns equal 20 nm gaps into 23 nm and 17 nm.

In formula terms, each exposure still obeys $R = k_1 \lambda / NA$. The **finished layer** ideally has half-pitch $R/2$ with two rounds, or $R/4$ with four.

#### Worked example: what the second pass costs

All figures here are made up to show the logic. A wafer holds 500 dies, and 10 layers are very fine. Compare printing them once with a tool that can manage it, or twice.

| Step | One pass | Two passes | Why |
| --- | --- | --- | --- |
| Patterning, 10 layers | $700 | $1,500 | Extra exposure, etch and cleaning |
| All other wafer cost | $8,000 | $8,000 | Held equal |
| Wafer cost | $8,700 | $9,500 | Add the two |
| Yield from these layers | $0.99^{10} = 0.904$ | $0.99^{20} = 0.818$ | Each round is another chance of a killer defect |
| Good dies | 452 | 409 | $500 \times$ yield |
| Cost per good die | $19.25 | $23.23 | Wafer cost ÷ good dies |

The two-pass die costs about **21% more**, and the patterning bill itself more than doubles. Two passes also need two masks per layer, which raises the one-time cost.

This assumes each round independently spares a die 99% of the time and ignores other yield losses. Real defects cluster, so treat it as a model.

#### Faded example: your turn

> [!question] Fill in the steps  
> A layer needs a **10 nm** half-pitch. Water immersion gives $R = 40$ nm per exposure. Standard EUV gives $0.32 \times 13.5 / 0.33 \approx 13$ nm.
>
> 1. How many immersion patterning rounds are ideally needed?
> 2. How many standard EUV rounds?
> 3. Would one High-NA exposure ($NA = 0.55$, $k_1 = 0.32$) be enough?
> 4. Name the price of each option.

> [!check]- Answer & Why
>
> 1. $40 / 10 = 4$ rounds. Each split shares the job but leaves the optics unchanged.
> 2. Two rounds, since $13 / 2 = 6.5$ nm meets the target. One round at 13 nm does not.
> 3. Yes: $0.32 \times 13.5 / 0.55 \approx 7.9$ nm.
> 4. Immersion pays in many steps, masks and alignment risk. Standard EUV pays for a costly tool **and** a second round. High-NA pays for a far costlier tool to get back to one round. Resolution alone does not pick the cheapest.

### Discriminative Contrast

**EUV did not remove process tricks.** It moved the point where they are needed. TSMC, a major contract chipmaker, chose to extend its standard EUV tools with multiple patterning for its 2 nm and A16 generations. Intel, by contrast, has put High-NA into high-volume production on selected layers of its 18A generation. [semiconductor.sbnmediastudio.com](https://semiconductor.sbnmediastudio.com/articles/imec-asml-exe5200-high-na-euv-sub2nm)[insidedeeptech](https://www.insidedeeptech.com/euv-lithography-asml-machines-full-guide/)

**EUV did not replace immersion.** Even on a TSMC "3 nm" chip, only a handful of critical layers use EUV, and most patterning still uses immersion. [tomshardware](https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na?type=News)

| Confusable pair | First | Second |
| --- | --- | --- |
| Two masks vs. **spacer** method | Second exposure must be aligned to the first | Coat the sides of printed ridges, then remove the ridges. The two thin side strips double the line count without a second alignment, but add deposit and etch steps, often plus a trimming mask |
| Multiple patterning vs. multiple layers | **One** layer made in several rounds | Different layers stacked to build the circuit |
| Water's $NA$ gain vs. shorter wavelength | Count water once, inside $NA = n\sin\theta$ | Keep $\lambda = 193$ nm in the formula |
| Finer printing vs. better chip | Smaller $R$ | Speed and cost also depend on wires, leakage, yield and price. A "3 nm" label is a product name, not a half-pitch |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Roadmap claim  
> "We bought standard EUV tools, so our 9 nm half-pitch layer needs only one pass." Judge it, using $R \approx 13$ nm.

> [!check]- Answer & Why  
> It fails. One exposure reaches about 13 nm, which is coarser than 9 nm. Two rounds could ideally reach 6.5 nm, so the plan must include the extra steps, masks and alignment. Another route is High-NA at about 8 nm, with its higher tool price.

> [!question] 2. Investment pitch  
> "We already own immersion tools, so double patterning costs about the same as single patterning." Name what is missing.

> [!check]- Answer & Why  
> Owning the tool removes a new purchase, not the cost of using it again. The layer still needs more exposure or deposit and etch work. It may need another mask, must control alignment or spacer thickness, and can lose yield. Compare **cost per good die**, not tools owned.

> [!question] 3. Calculate and qualify  
> Six layers each survive a patterning round with chance 0.995. Compare the yield from one round per layer with four rounds per layer. What assumption would you question before choosing?

> [!check]- Answer & Why  
> One round: $0.995^{6} \approx 0.970$. Four rounds: $0.995^{24} \approx 0.887$. Every round compounds. Question whether both routes really have the same 0.995: different tools and steps can have different defect rates. Yield also does not settle cost, because tool and mask prices differ.

> [!question] 4. Find the error  
> "Water shrinks 193 nm light to 134 nm and raises NA to 1.35, so $R = 0.28 \times 134 / 1.35$."

> [!check]- Answer & Why  
> Water's benefit is counted twice. $NA = 1.35$ already includes $n = 1.44$. Use $0.28 \times 193 / 1.35 \approx 40$ nm.

### Retention Anchors

- **Water:** raises $NA$. Price: wet-process complexity and defect risk.
- **EUV:** shortens $\lambda$. Price: vacuum, mirrors, strong source, costly tool.
- **Multiple patterning:** splits the layer. Price: steps, masks or films, alignment or thickness control, yield.
- **High-NA:** EUV plus a larger $NA$, at a higher tool price.
- **14 times shorter light ≠ 14 times finer print**, because NA changed too.
- **Two rounds ≠ one round's cost.** Judge by cost per good die.
