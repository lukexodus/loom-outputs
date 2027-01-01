## Chapter 3 Synthesis: Printing with Light: Where Lithography Binds

The chapter comes down to one question: **can you print the right shape, in the right place, often enough, fast enough and cheaply enough?** A fix for one of these often makes another worse.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Chip built from many patterned layers"] --> B["Right shape?"]
    A --> C["Right place?"]

    B --> D["Diffraction and lens NA set finest half-pitch"]
    D --> E["Water immersion: raise NA"]
    D --> F["EUV: shorten wavelength"]
    D --> G["High-NA EUV: short wavelength and larger NA"]
    D --> H["Multiple patterning: split the layer"]

    C --> I["Overlay error"]
    I --> J["Shared offset: correctable"]
    I --> K["Scatter and noise: remain"]

    E --> L["Higher NA narrows focus window"]
    G --> L
    F --> M["Fewer photons per spot at a given dose"]
    M --> N["Random defects"]
    N --> O["Raise dose"]

    H --> P["More passes per wafer"]
    H --> I
    O --> Q["Longer exposing time"]
    P --> R["Scanner capacity and bottleneck"]
    Q --> R

    N --> S["Good dies"]
    K --> S
    L --> S
    R --> S
    S --> T["Cost per good die"]
    T --> U["Roadmap verdict: pass, fail or unknown"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Think A when... | Think B when... | Failure if confused |
| --- | --- | --- | --- |
| **A: Resolution** vs **B: Overlay** | Lines in one layer blur together | Sharp shapes land in the wrong spot relative to another layer | Buying finer optics to fix a placement problem |
| **A: Shared offset** vs **B: Scatter** | The error has a repeatable, measurable pattern | The error varies unpredictably | Expecting correction to remove noise |
| **A: Shorter λ (EUV)** vs **B: Wider NA (water, High-NA)** | You change the light, and with it mirrors, vacuum and source | You widen the cone the optics catch | Assuming 14 times shorter light gives 14 times finer print |
| **A: Single finer exposure** vs **B: Multiple patterning** | The new tool is ready and affordable | Existing tools have spare passes and alignment margin | Counting two rounds as one round's cost |
| **A: Resolution** vs **B: Depth of focus** | Asking how fine the pattern can be | Asking how much surface height variation is tolerated | Treating higher NA as free |
| **A: Random defect** vs **B: Overlay failure** | Failures appear by chance at tiny spots | Failures follow a placement error | Raising dose to fix misalignment |
| **A: Higher dose** vs **B: Lower dose** | Random failures limit good dies | Scanner output limits the line | Judging by yield alone or speed alone |
| **A: Brochure speed** vs **B: Real output** | Comparing ideal tool capability | Planning wafers using dose, fields and uptime | Promising capacity that never appears |
| **A: "Not ruled out"** vs **B: "Ready"** | The optics equation or a lab demo passes | All checks pass at volume | Funding a physics result as a factory |

### Interleaved Practice Set

> [!question] 1. The tighter layer  
> A layer must move to dense lines at a **60 nm pitch**. The fab has water-immersion scanners (λ = 193 nm, NA = 1.35). The line currently uses 6 immersion passes per wafer, has 240,000 passes per month and must ship 38,000 wafers per month. Other steps can handle 50,000.
>
> An engineer proposes splitting this layer from one pass into two. Does the plan work?

> [!check]- Answer & Why  
> **Not as planned: the split passes the optics test but fails output.**
>
> - One exposure needs a 30 nm half-pitch. The floor is $0.25 \times 193 / 1.35 \approx 35.7$ nm, so one pass **fails**.
> - Two interleaved patterns each have a 120 nm pitch. Each has $k_1 = 60 \times 1.35 / 193 \approx 0.42$, which is not ruled out.
> - Before: $240{,}000 / 6 = 40{,}000$ wafers per month.
> - After: $240{,}000 / 7 \approx 34{,}300$, below the 38,000 target.
>
> Alignment between the two patterns, randomness and cost are still **unknown**. More passes or an EUV step could be options, but each needs all five checks again.

> [!question] 2. The dose argument  
> On a scanner, each wafer takes 12 s of handling and 18 s of exposing. A 50% higher dose is proposed, at the same light power.
>
> Each die has $2 \times 10^9$ vulnerable spots. Measured failure chance per spot is $10^{-10}$ now and $10^{-11}$ at the higher dose. There are 500 die sites per wafer. Ignore other losses and assume independent failures.
>
> Which recipe gives more good dies per hour? Is that enough to choose it?

> [!check]- Answer & Why
>
|  | Current dose | Higher dose |
| --- | --- | --- |
| Time per wafer | 30 s | 12 + 27 = 39 s |
| Wafers per hour | 120 | about 92.3 |
| Yield, $e^{-pM}$ | $e^{-0.2} \approx 0.819$ | $e^{-0.02} \approx 0.980$ |
| Good dies per wafer | about 409 | about 490 |
| Good dies per hour | **about 49,100** | **about 45,200** |
>
> The current dose gives more good dies per scanner hour. That alone does not settle it, because it also consumes more wafers, each carrying material and processing cost.
>
> - If the scanner is the bottleneck, the current dose may win.
> - If the scanner has spare time, the higher dose is attractive.
> - In both cases, compare **cost per good die** and check whether the delivery target is met.

> [!question] 3. The spreading error  
> Overlay between two layers is 0 nm at the wafer centre, 4 nm outward at 75 mm and 8 nm outward at 150 mm. There is also about 1 nm of random scatter. A manager says, "We need High-NA."
>
> What do you suspect, and what would you check? (Silicon expands about $2.6 \times 10^{-6}$ per kelvin.)

> [!check]- Answer & Why  
> **Suspect a scale error, possibly from wafer temperature. High-NA does not address it.**
>
> The shift grows in proportion to distance from the centre. At 150 mm ($1.5 \times 10^8$ nm), one kelvin causes about 390 nm of movement. An 8 nm shift therefore needs only about **0.02 K**.
>
> Check whether the shift follows the temperature difference between the two exposures. Other scale errors can look the same, so the pattern alone does not prove the cause.
>
> A measured scale error can be corrected. The random scatter remains. If temperature differs from wafer to wafer, one fixed correction will not be enough.

> [!question] 4. The sharper machine  
> A layer needs a **9 nm half-pitch** with EUV (λ = 13.5 nm). The current tool has NA 0.33 and a focus window of 100 nm. The proposed tool has NA 0.55. Surface height varies by 50 nm.
>
> Does moving to High-NA solve the problem? Use the simple $1/\text{NA}^2$ focus scaling.

> [!check]- Answer & Why  
> **It fixes resolution but creates a focus problem.**
>
> - At NA 0.33: $k_1 = 9 \times 0.33 / 13.5 \approx 0.22$. This is below 0.25, so one exposure fails.
> - At NA 0.55: $k_1 \approx 0.37$, so it is not ruled out.
> - Focus window: $100 \times (0.33/0.55)^2 = 36$ nm. This is less than the 50 nm height variation, so it **fails**.
>
> You could flatten the surface to within the window, or split the layer on the 0.33 tool. Splitting gives $k_1 \approx 0.44$ per exposure, but adds passes and alignment burden. Recheck all five limits for either choice, treating focus as part of whether the pattern really prints.

### Novel Transfer Challenge

> [!question] The stamping pitch  
> A supplier offers a tool that **presses a patterned template into soft resist** and hardens it, with no projection lens. The pitch says: "No diffraction limit, so our roadmap is safe."
>
> You need:
>
> - 14 nm half-pitch lines
> - overlay of 3 nm or better
> - 10,000 wafers per month, one stamping pass each
>
> The supplier shows:
>
> - 14 nm half-pitch on a small laboratory patch
> - 5 nm overlay in trial runs
> - a rated 25 wafers per hour, with 80% uptime expected, over a 720-hour month
> - no data on template defects, template life or cost
>
> Judge the roadmap. Why might your usual random-defect calculation mislead you here?

> [!check]- Answer & Why  
> **Verdict: not as planned.**
>
| Check | Verdict | Evidence and gap |
| --- | --- | --- |
| Resolution | **Unknown at volume** | Demonstrated only on a lab patch |
| Alignment | **Fail** | 5 nm in trials against a 3 nm requirement |
| Randomness and defects | **Unknown** | No data |
| Output | **Unknown, adequate on paper** | $25 \times 0.8 \times 720 = 14{,}400$ passes, above 10,000 |
| Cost | **Unknown** | No template life, replacement or tool cost |
>
> Removing the lens removes the projection limit $k_1\lambda/\text{NA}$, not every limit. The template must still be made accurately, placed accurately and kept clean.
>
> **The defect trap:** $e^{-pM}$ assumes independent failures. A damaged template can stamp the **same flaw** into every field until someone detects it. If one flaw kills one of four dies in each field, you could lose 25% of dies repeatedly. You need to know how often templates are inspected and how much product is exposed between inspections.
>
> **What would change the verdict:** trial or volume data showing 3 nm overlay or better, full-wafer printing at 14 nm, measured random and repeating defect rates, sustained output including template cleaning and changes, and a competitive cost per good die. A lab-patch success is a reason to keep testing, not to commit the production plan.
