## Final transfer: unlabeled pitches, your method

### Advance Organizer

**Where you are.** This is the last unit. Earlier you audited a next-node claim, a lights-out factory (one run with no people on the floor) and a fab investment thesis. You knew which topic each was testing. A real pitch doesn't tell you.

**Quick refreshers:**

- **Inspector audit:** "99% accurate" means little until you know how common defects are, and how often the inspector raises false alarms or misses.
- **Smart-control audit:** a controller is limited by what it can sense and how late its correction arrives.
- **Lights-out audit:** the rare cases a machine can't handle often decide the economics.
- **Fab thesis capstone:** find the assumption that kills the thesis, then say invest, stage (fund in steps, each unlocked by evidence) or decline.

**The new problem:** deciding *which* of your tools to pick up first. All companies and numbers below are invented for practice.

> [!question] Entry Prediction  
> A vendor says: "Our brighter light source doubles your exposure tool's speed, so your fab's output doubles." The exposure tool (which prints the circuit pattern) handles 100 wafers per hour. Etching handles 120 and inspection 110. Every wafer passes through all three.
>
> Predict the new output, and name what limits it.

> [!check]- Answer & Why  
> **110 wafers per hour, a 10% gain.** The exposure tool can now do 200, but a line runs at the pace of its slowest step, which is now inspection. The optics claim could be completely true while the business claim is false. The limit that matters moved somewhere the pitch never mentioned.

---

### Concrete-to-Abstract Model

#### Four cases, four different weak points

**Case 1: the yield curve breaks a big chip.** Yield is the fraction of dies that work. With $D = 0.2$ killer defects per cm², the model $Y = e^{-AD}$ (with $A$ the die area) gives:

| Die area | 1 cm² | 3 cm² | 6 cm² | 8 cm² |
| --- | --- | --- | --- | --- |
| Yield | 82% | 55% | 30% | 20% |

**Case 2: splitting the chip moves the problem.** Cutting a 6 cm² design into four chiplets (small dies joined in one package) raises the yield of each die to about 72%. Now all four must be attached successfully, and you need a supplier with room to assemble them.

**Case 3: cleaning up a noisy sensor destabilizes a heater.** Engineers averaged many temperature readings to smooth out jitter. The average described the *past*, so corrections arrived late and the temperature began to swing.

**Case 4: the faster factory ships less.** A day has 16 working hours and three product changeovers (stops to switch products).

| Line | Speed while running | Hours lost per changeover | Daily output |
| --- | --- | --- | --- |
| Fully automated | 120 units/h | 2 h | 120 × 10 = **1,200** |
| Robots plus people | 90 units/h | 0.25 h | 90 × 15.25 = **about 1,373** |

One routine that always starts with yield would find nothing to calculate in Cases 3 and 4.

#### Concept 1: Claim triage

**Claim triage** means sorting a pitch to find which limits can touch the promise that earns the money, then examining the tightest one first. (The word comes from emergency rooms: treat what is most urgent, not who arrived first.)

```mermaid
flowchart TD
    A["1. Money claim: what must be true for this to pay?"] --> B["2. Tag only the limits that can touch that claim"]
    B --> C["3. Rough screen: how much headroom does each have?"]
    C --> D["4. Work through the tightest one in detail"]
    D --> E{"Does fixing it expose another limit?"}
    E -- "yes" --> C
    E -- "no" --> F["5. Verdict, confidence, what would change it"]
```

**Headroom** is what you have divided by what you need. Below 1, the claim is already broken. Above 1, there is spare room.

Use this table as an **index** to jump into, not a list to march through:

| If the pitch leans on... | Suspect limit | First tool |
| --- | --- | --- |
| "Smaller node," "denser" | Label versus real density and wafer price | Cost per good die |
| "Finer features," "faster printing" | Resolution, depth of focus, random defects, bottleneck | $k_1\lambda/NA$; dose; line rate |
| "Big chip," "chiplets," "stacked" | Yield, assembly, heat, memory traffic, supply | Yield curve; compounding; heat path |
| "Smart control," "AI inspection" | Noise, bias, delay, base rate | Delay budget; false alarms versus misses |
| "Digital twin" | Missing mechanism, untested conditions | Validation on unseen cases |
| "Lights-out," "labor savings" | Exceptions, changeovers, uptime | Line rate; net present value (NPV) |

In the second row, $\lambda$ is the light's wavelength, $NA$ (numerical aperture) measures how wide a cone of light the optics use, and $k_1$ is a process difficulty factor. NPV is today's value of future cash minus the up-front cost.

#### Concept 2: Verdict with stated confidence

A verdict has four parts:

> **[Invest / Stage / Decline]**, with **[high / medium / low]** confidence, because **[binding limit and number]**. I would change the call if **[flip point, shown by named evidence]**.

The **binding limit** is the one that bites first. The **flip point** is the input value that reverses your choice. For this unit, use these confidence levels (a working convention, not an industry standard):

| Confidence | When to use it |
| --- | --- |
| High | The call holds across the believable range of inputs, and they rest on solid production evidence or plain arithmetic |
| Medium | The call holds across that range, but the range rests on assumptions or early tests |
| Low | A believable value of an unchecked input would reverse the call |

Confidence describes **how firm your call is**, not how likely the company is to succeed. You can decline with high confidence.

**The invariant:** *The pitch's promise decides which limits matter; the tightest of those decides the call; the flip point says what could change it.*

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

> **Pitch:** "We build a 3 nm-class processor. Splitting our 600 mm² die into four chiplets halves unit cost. We will ship 500,000 units next year."

**Supplied data:** wafer price $17,000; $D = 0.2$/cm². A single large die gives 90 candidate dies per wafer. Each chiplet is 165 mm² (including 10\% extra for chip-to-chip links) and gives 376 candidates. Packaging costs $50 for one die or $150 for four on an interposer (a silicon wiring layer under the chiplets). Each attachment succeeds 99% of the time. Committed supply: 1,000 wafers and 20,000 four-chiplet assemblies per month. Heat: 400 W through 0.12 °C/W, with a 60 °C rise allowed.

**Step 1: Name the money claim.** Sell 500,000 units at the lower cost. *Why:* this tells you which limits are relevant. "3 nm-class" is a product label and enters none of the calculations here.

**Step 2: Tag.** Die yield, assembly yield, wafer supply, packaging supply, heat. *Why:* each can block either "cheap" or "500,000." A 600 mm² die is printable in one exposure field (limit roughly 800 mm² on standard tools), so printability isn't the problem.

**Step 3: Screen.** Each month needs about 43,400 assemblies and 642 wafers (derived in Step 4).

| Limit | Have | Need | Headroom |
| --- | --- | --- | --- |
| Wafers per month | 1,000 | 642 | 1.56 |
| Assemblies per month | 20,000 | 43,400 | **0.46** |
| Temperature rise | 60 °C allowed | 48 °C | 1.25 |

*Why:* rough ratios show where to spend your effort. Packaging is the only one below 1.

**Step 4: Work the binding limit.** Assembly success compounds: $0.99^4 = 0.961$.

$$
\text{Assemblies needed} = \frac{500{,}000}{0.961} \approx 520{,}500 \text{ per year} \approx 43{,}400 \text{ per month}
$$

Committed capacity yields $240{,}000 \times 0.961 \approx 230{,}500$ good units, **under half the promise**. Extra wafers can't help, because output is capped by the scarcest input. For the wafer row: $520{,}500 \times 4$ chiplets $\div (376 \times 0.72) \approx 7{,}700$ wafers per year.

**Step 5: Check the other half of the claim, cost.**

| Per good unit | One large die | Four chiplets |
| --- | --- | --- |
| Yield per die | $e^{-1.2} = 30\%$ | $e^{-0.33} = 72\%$ |
| Silicon cost | $627 | 4 × $63 = $252 |
| Plus packaging | $677 | $402 |
| Divide by assembly success | ÷ 0.99 = **$684** | ÷ 0.961 = **$418** |

The saving is **39%, not 50%**. The chiplet advantage disappears only if each attachment succeeds less than about 87.5% of the time.

**Step 6: Verdict.** **Stage, medium confidence.** The shipping claim fails on the company's own supply figures. The chiplet cost advantage looks real but rests on unproven defect and attachment rates. **Invest** becomes reasonable with signed capacity of at least 43,400 assemblies per month, trial-production data supporting those rates, and a payback that survives the corrected cost.

#### Faded practice: you finish it

> [!question] Complete Steps 3 to 5  
> **Pitch:** "Our controller averages 16 readings, cutting sensor noise by four times. That holds a wafer-heating plate within ±0.5 °C of target and pays back through less scrap."
>
> **Data:** one reading scatters by about 2 °C. A reading arrives every 0.5 s. The heater already has 2 s of dead time (delay before a correction shows any effect). At the planned gain (strength of correction), tests were stable only up to 4 s of total delay. The sensor also reads a constant 1.5 °C off a trusted reference.
>
> **Step 1 (done):** the money claim is "plate stays within ±0.5 °C."  
> **Step 2 (done):** tags are sensing and control. By the square-root rule, scatter becomes $2/\sqrt{16} = 0.5$ °C.
>
> **Your turn:**  
> 3. Find the total loop delay. A moving average lags by $(N-1)/2$ reading intervals, where $N$ is the number of readings.  
> 4. Name the error averaging cannot remove.  
> 5. Give a four-part verdict.

> [!check]- Answer & Why  
> **3.** Added lag is $(16-1)/2 \times 0.5 = 3.75$ s, so total delay is **5.75 s**, beyond the 4 s tested as stable. Late corrections keep pushing after the plate has already moved, risking overshoot and growing swings.
>
> **4.** The **1.5 °C bias**. Averaging shrinks random scatter, but every reading shares the same offset. A controller that "holds target" on this sensor holds the plate about 1.5 °C away from it.
>
> **5.** **Decline the claim as designed, high confidence.** The bias alone is three times the allowed error. I would reconsider if the sensor is calibrated, total delay is brought inside 4 s with margin, and a trial shows the *true* plate temperature stays within ±0.5 °C.
>
> Shortening the average to 9 readings gives exactly 4 s of delay and about 0.67 °C of reading scatter. That leaves no delay margin and still doesn't prove the plate stays in the band. A quieter or faster sensor, or gentler gain, may be needed, and each must be tested.

#### Misconception repair

**"One checklist in one fixed order can judge every pitch."** Run "printing → yield → packaging → payback" on the heater. The first three find nothing, then payback uses the claimed scrap savings and looks attractive. Bias and delay are never examined. The *routine* of triage repeats; the technical checks and their order depend on the claim.

**"A smaller nanometer label means proportionally faster and cheaper."** Suppose a die is 50% logic, 30% memory and 20% analog. A new node packs them 1.6×, 1.2× and 1.0× as densely, at 1.5× the wafer price.

$$
\text{New area} = \frac{0.5}{1.6} + \frac{0.3}{1.2} + \frac{0.2}{1.0} \approx 0.76
$$

Cost per die is about $1.5 \times 0.76 = 1.14$ times the old cost: **14% more expensive**, before yield and wafer-edge effects. Speed doesn't follow the label either, since wire delay and power limits don't shrink in step.

**"Full automation always beats keeping people in the loop."** In Case 4, automation wins at two changeovers a day (1,440 versus 1,395 units) and loses at three. The flip point is about 2.2. Product mix decides it. People also need practice on the manual task, or their ability to step in fades.

**"A digital twin will fix a weak physical model."** A digital twin is a model updated with live data. Suppose it treats two stacked dies, each using 100 W, as one layer. The top die sits against the cooler (0.2 °C/W), and heat from the bottom die must also cross the joint between them (0.15 °C/W).

| Temperature rise | Calculation | Result |
| --- | --- | --- |
| Top die, where the sensor is | 200 × 0.2 | 40 °C |
| Bottom die, unmeasured | 40 + 100 × 0.15 | **55 °C** |

The twin can match its sensor perfectly and still miss the hottest spot by 15 °C. Live updates tune numbers inside a model; they don't reliably supply a missing mechanism.

---

### Exit Check (Production & Transfer)

Work each one on paper before opening the answer. No hints about which tools to use.

> [!question] Pitch A  
> "Our light-sensitive coating needs half the exposure dose, so our 2 nm-class fab's output doubles with no loss of quality."
>
> Today each wafer takes 36 s on the exposure tool: 24 s exposing and 12 s loading and moving. It is the slowest step; the next slowest handles 150 wafers per hour. Dies are 1 cm², with $D = 0.10$/cm². The only evidence is a lab demo. An engineer warns that using fewer photons could raise $D$ to 0.30.
>
> Give your triage, binding limit and four-part verdict.

> [!check]- Answer & Why  
> **Money claim:** twice as many *good* chips. **Relevant limits:** tool time, line bottleneck and random defects. The node label changes none of the arithmetic.
>
> **Speed:** exposure time halves, but loading doesn't: $12 + 12 = 24$ s, or **150 wafers per hour**. That is 1.5×, so "doubles" fails even with perfect quality.
>
> **Quality:** at $D = 0.30$, good output compares as follows:
>
> $$
> \frac{150 \times e^{-0.3}}{100 \times e^{-0.1}} \approx \frac{111}{90} \approx 1.23
> $$
>
> The gain vanishes near $D = 0.50$/cm².
>
> **Verdict:** **Stage, medium confidence.** Reject "doubles" with high confidence. A smaller gain may exist, but it rests on a lab demo. Move toward **Invest** if trial production shows $D$ near 0.10 and the full speed gain, and the coating's cost still allows payback. Move to **Decline** if $D$ approaches 0.50, or a smaller gain can't repay the cost.

> [!question] Pitch B  
> "Our lights-out assembly cell costs $4.0M and saves $1.6M a year in labor, for a 2.5-year payback. Its digital twin, tuned on today's product, guarantees quality."
>
> Upkeep and engineering support would cost $0.5M a year. A redesign, considered likely, would require $1.0M of retooling in year 4. A robots-plus-people cell costs $1.5M, nets $0.6M a year and needs no retooling.
>
> Compare over 5 years at a 10% discount rate. Five yearly $1 payments are worth $3.79 today; $1 paid in year 4 is worth $0.68 today. Give your verdict.

> [!check]- Answer & Why  
> **Money claim:** net savings large and durable enough to repay $4.0M. **Binding limit:** the economics, with a likely product change that also takes the twin outside its tested range.
>
> Net savings are $1.6 - 0.5 = 1.1$ million a year, so payback is about **3.6 years**, not 2.5.
>
| Option | NPV |
| --- | --- |
| Lights-out, no redesign | $1.1 \times 3.79 - 4.0 \approx +0.17$ million |
| Lights-out, with redesign | $0.17 - 0.68 \approx -0.51$ million |
| Robots plus people | $0.6 \times 3.79 - 1.5 \approx +0.77$ million |
>
> **Verdict:** **Decline lights-out and stage the mixed cell, medium confidence.** The mixed cell wins with or without the redesign, but the cost and savings figures are unverified. Lights-out would need net savings of about **$1.26M a year without a redesign, or $1.44M with one**, to match it.
>
> "Guarantees quality" is unsupported: ask for tests on products and fault conditions the twin was not tuned on. Fund the mixed cell's first step on measured exception rates and uptime.

> [!question] Explain your method  
> Why should your first detailed calculation differ between Pitch A and Pitch B? What goes wrong if you begin both with a payback calculation using the pitch's numbers?

> [!check]- Answer & Why  
> Each promise depends on a different causal chain. A depends on **dose → tool time → line rate → good chips**. B depends on **net savings → cash over time → NPV**, with redesign risk attached.
>
> So money *is* the right first calculation for B, where the inputs can be corrected directly. In A, a payback built on "double output" carries a physical error into every later number. You must find the achievable good output before pricing it.
>
> A strong answer explains the order from the claim itself, not from habit.

---

### Retention Anchors

**Core primitives**

- **Claim triage:** money claim → relevant limits → rough headroom → tightest limit → recheck.
- **Verdict with stated confidence:** call, confidence, binding reason, what would change it.

**Causal edges**

- Larger die → more chance of a killer defect → lower yield → higher cost per good die.
- Chiplets → better die yield, but more assembly steps and dependence on packaging supply.
- More averaging → less random noise, but more lag; bias stays.
- Speeding one step → line gains only until another step binds.
- More automation → possible labor savings, but changeovers, exceptions and retooling may outweigh them.
- Live data → better-tuned model, not proof that its physics is complete.

**Boundary conditions**

- $Y = e^{-AD}$ assumes a simple pattern of random defects. Clustered or design-related defects can make it wrong.
- Headroom screens are rough. Recheck after every fix, because the binding limit can move.
- A flip point holds only while your other assumptions hold. Test linked inputs together.
- A limit you cannot estimate is not a limit that passes. Ask for the evidence, and lower your confidence if it could reverse the call.

**Take this with you:** when the next pitch arrives, ask what has to be true for the money to appear, what would stop it first, and what evidence would change your mind.
