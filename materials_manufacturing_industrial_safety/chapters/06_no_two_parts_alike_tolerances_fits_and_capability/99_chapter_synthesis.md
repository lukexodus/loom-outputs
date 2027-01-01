## Chapter 6 Synthesis: No Two Parts Alike: Tolerances, Fits and Capability

The chapter in one line: **parts vary, so decide what the job needs, set limits, check that the process can hold them, and then count the cost.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Process events never repeat exactly"] --> B["Parts vary: each process has a middle and a spread"]
    F["Job the assembly must do"] --> C["Allowed clearance, overlap or gap"]
    T["Temperature change and material"] -->|"growth changes the fit"| C
    C --> S["Check worst pairing or stack-up"]
    S --> L["Limits on each part (tolerance)"]
    B --> P["Capability and centering"]
    L --> P
    P --> R["Reject share: rework or scrap"]
    L --> M["Judge each reading as R ± u"]
    U["Measurement uncertainty u"] --> M
    M --> V1["Pass, fail or cannot judge"]
    L -->|"narrower band"| K["Slower work, better gauges, extra operations"]
    R --> Q["Cost at a stated quantity"]
    K --> Q
    N["Must-meet screen"] -->|"only survivors are priced"| Q
    Q --> D["Verdict: choice, reasons, flip conditions"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask… | Use B when you ask… | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **A:** Tolerance **B:** Uncertainty $\pm u$ | "How much may the part vary?" | "How well do I know this part's size?" | You pass a part whose range crosses a limit. |
| **A:** Tolerance **B:** Clearance | "How wide is one part's allowed band?" | "What is the gap between two mating parts?" | You tighten a band when you needed to move a nominal size. |
| **A:** Tolerance width **B:** Process spread | "What does the design allow?" | "What does the process actually produce?" | You write limits the process cannot hold. |
| **A:** Capability **B:** Centering | "Can the spread fit inside the limits at all?" | "Is the spread placed so that it does fit?" | You re-aim a process that is too wide, or replace one that only needed re-aiming. |
| **A:** Worst-case stack **B:** Likelihood of that extreme | "Can a bad combination happen?" | "How often should I expect trouble?" | You read "rare" as "impossible". |
| **A:** Same temperature change **B:** Temperature difference | Both parts are the same material and warm equally: the fit barely changes. | One part runs hotter: the fit can change a lot. | You assume "both steel" always means "no problem". |
| **A:** Must-meet screen **B:** Cost ranking | "Is this route acceptable at all?" | "Which acceptable route is cheapest at quantity $q$?" | Savings are used to excuse a failed requirement. |
| **A:** In tolerance **B:** Sound | "Is the measured size within limits?" | "Is it free of cracks and tough enough?" | A correctly sized but cracked part goes into service. |

### Interleaved Practice Set

Try each one on paper before opening the answer.

> [!question] 1. The bearing that seizes after warm-up  
> A steel shaft runs in a steel housing bore.
>
> - Bore limits: 20.00 to 20.04 mm
> - Shaft limits: 19.95 to 19.98 mm
>
> One shaft reads 19.979 mm with $u = 0.003$ mm. In service, the shaft runs 100 °C hotter than the housing. Take $\alpha = 12 \times 10^{-6}$ per °C, and assume free expansion.
>
> (a) Can you pass this shaft?  
> (b) What is the tightest clearance cold, and then hot?

> [!check]- Answer & Why  
> **(a) It cannot be judged.** The range is 19.976 to 19.982 mm, which crosses the upper limit of 19.98 mm. Measure it with a better method, or follow the agreed rule for doubtful parts.
>
> **(b)** Cold: $20.00 - 19.98 = 0.02$ mm clearance.
>
> Shaft growth: $12 \times 10^{-6} \times 20 \times 100 = 0.024$ mm.
>
> Hot: $0.02 - 0.024 = -0.004$ mm. The tightest pairing now **overlaps**.
>
> **Why:** the two parts are the same material but not at the same temperature. Every shaft can be within limits and the design can still fail when hot.

> [!question] 2. Every part passed, but it will not go in  
> A slot holds two spacers and one plate. All sizes are in mm.
>
| Part | Size |
| --- | --- |
| Slot | 30.00 ± 0.10 |
| Spacer (×2) | 10.00 ± 0.05 |
| Plate | 9.80 ± 0.05 |
>
> The job works with any leftover gap from 0 to 0.60 mm.
>
> (a) Find the worst-case gap range.  
> (b) A colleague suggests tightening the slot to ±0.04. The slot process currently spreads over 0.12 mm. Is that a good fix?  
> (c) Find a cheaper fix.

> [!check]- Answer & Why  
> **(a)** Nominal gap: $30.00 - 10.00 - 10.00 - 9.80 = 0.20$ mm.
>
> All the tolerances add: $0.10 + 0.05 + 0.05 + 0.05 = 0.25$ mm either side. The gap runs from **−0.05 to 0.45 mm**, so some sets will not assemble.
>
> **(b)** On paper it works, giving 0.01 to 0.39 mm. In the workshop, capability is $0.08 \div 0.12 \approx 0.67$. The spread is wider than the band, so re-aiming cannot remove the rejects. You would need a better process or an added operation.
>
> **(c)** Change the plate's nominal size to **9.70 ± 0.05**. The gap becomes 0.05 to 0.55 mm, inside the allowed 0 to 0.60 mm, with no tighter tolerance anywhere.
>
> **Why:** the problem was where the gap was centred. The job had room for a larger gap, so precision was not the only answer. This assumes the thinner plate still does its own job.

> [!question] 3. A good process making bad pins  
> Pins must measure 9.95 to 10.05 mm. A lathe produces them from about 10.00 to 10.06 mm, centred on 10.03 mm. Tool wear slowly makes the pins **larger**.
>
> (a) Is the problem capability or centering?  
> (b) What happens to the rejected pins?  
> (c) Where would you aim the lathe?

> [!check]- Answer & Why  
> **(a) Centering.** Capability is $0.10 \div 0.06 \approx 1.67$, so the spread can fit. The room to the upper limit is only 0.02 mm, less than half the spread (0.03 mm).
>
> **(b)** They are outside sizes that are too big, so they can usually be **reworked** by removing more metal.
>
> **(c)** Aim **slightly below the middle**, for example at 9.99 mm. The pins then run from 9.96 to 10.02 mm, leaving more room for the upward drift. Keep checking, and reset before the upper edge reaches 10.05 mm.
>
> **Why:** a one-sided drift uses up margin on one side, so give that side more of it.

> [!question] 4. The cheap casting  
> A part has one bore that needs ±0.02 mm. Both routes below pass the strength and drop tests as delivered. The forecast is 900 parts.
>
| Route | Fixed cost | Cost per part | Bore as made |
| --- | --- | --- | --- |
| Cast | $6,000 | $2.00 | ±0.20 mm |
| Machine from bar | $500 | $9.00 | holds ±0.02 mm |
>
> Boring a casting to size costs $1.50 per part, with no extra fixed cost. Which route do you choose?

> [!check]- Answer & Why  
> **Screen first.** The casting as made fails the bore requirement. "Cast, then bore" passes, at $3.50 per part.
>
> **Cost at 900 parts:**
>
> - Cast and bore: $6000 + 3.50 \times 900 = \$9{,}150$
> - Machine: $500 + 9 \times 900 = \$8{,}600$
>
> **Verdict: machine from bar.**
>
> **Flip condition:** $500 + 9q = 6000 + 3.5q$ gives $q = 1000$. Above 1,000 parts, casting plus boring is cheaper. The forecast is only 100 short, so check how reliable it is.
>
> **Why:** leaving out the boring would price casting at $7,800 and pick the wrong route.

### Novel Transfer Challenge

> [!question] The drawer that jams only in the afternoon  
> A workshop fits moulded plastic drawers into steel cabinets. Both are made and checked at 25 °C.
>
> - Cabinet opening: 301.5 ± 0.3 mm
> - Drawer width: 300.0 ± 0.4 mm
>
> The cabinets are used in a shed that reaches 55 °C. Take $\alpha$ as $80 \times 10^{-6}$ per °C for this plastic and $12 \times 10^{-6}$ per °C for the steel. Assume free expansion.
>
> Customers report jamming. A sample of drawers measures from 300.0 to 300.8 mm, centred on 300.4 mm. The maker proposes buying a more expensive steel cabinet with a tighter opening tolerance.
>
> (a) Would drawers made within limits jam?  
> (b) What is causing the jamming?  
> (c) Judge the proposal and suggest a plan.

> [!check]- Answer & Why  
> **(a) No.** The tightest cold clearance is $301.2 - 300.4 = 0.8$ mm.
>
> - Drawer growth: $80 \times 10^{-6} \times 300 \times 30 = 0.72$ mm
> - Opening growth: $12 \times 10^{-6} \times 301.5 \times 30 \approx 0.11$ mm
> - Clearance lost: about 0.61 mm
>
> The tightest hot clearance is about **+0.19 mm**, so the design still has a gap.
>
> **(b) The drawers are off centre.** Their middle sits on the upper limit, so about half are too wide if the spread is roughly even. The widest drawer in the smallest opening has $301.2 - 300.8 = 0.4$ mm cold. Hot, this becomes about **−0.21 mm**, so it jams. Heat reveals the fault, and the oversize drawers make it harmful.
>
> **(c) The proposal targets the wrong part.** No evidence shows that the cabinets are out of limits. It also adds cost without moving the drawers back inside their limits.
>
> A better plan:
>
> 1. Measure some openings to confirm they are within limits.
> 2. Re-centre the drawer process on 300.0 mm.
> 3. Treat this as only a first step. Capability is $0.8 \div 0.8 = 1.0$, so there is **no margin** for drift or for larger batches. Reduce the spread too.
> 4. Sort the existing oversize drawers, and trim them if their design allows rework.
> 5. Test a tight pairing at 55 °C with a loaded drawer.
>
> **Flip conditions:** revisit the design if the shed gets hotter, the openings measure undersize, loading bends the drawer sides, or the spread cannot be reduced. In those cases, a smaller drawer nominal size may be the next option to check.
