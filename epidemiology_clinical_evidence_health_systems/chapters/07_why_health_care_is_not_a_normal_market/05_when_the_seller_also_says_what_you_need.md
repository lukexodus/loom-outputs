## When the Seller Also Says What You Need

### Advance Organizer

**Where this fits.** Chapter 7 asks why health care does not behave like an ordinary market. In ch07.it02, The Free-Visit Case, the buyer's *price* changed: when someone else pays, people tend to use more care. This unit looks at something different, the buyer's *knowledge*.

**Refresher (ch00.it06).** An ordinary market works well when buyers can judge what they need and what they are getting, compare offers, and walk away.

**The problem this solves.** Suppose the person selling you a service is also the person telling you whether you need it. You need a way to predict when that advice might drift, without assuming every seller is dishonest.

> [!question] Entry Prediction  
> A phone shop and a car repair shop both have a very slow week. The mechanic is paid for each job done. The car owners cannot tell what is wrong inside their engines.
>
> In which shop can the seller more easily raise what customers think they *need*? Write down your choice and one reason.

> [!check]- Answer & Why  
> The repair shop, in most cases. A phone seller can push and persuade, but you can check the screen, battery and price, then compare. The car owner depends on the mechanic to say what is wrong. A slow week gives the mechanic a reason to find more work, and the owner has little means to check it. This shows that advice *can* drift. It does not show that this mechanic's advice *will*.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two buyers

Maya compares three phones on a shelf. She can read each label, hold each phone and keep her old one if none suits her.

Dan's car is making a grinding noise. He looks under the hood and learns nothing. The mechanic says, "That part has to be replaced." Dan must decide whether to believe the same person who will be paid to replace it.

<!-- tapestry-visual:start id=ch07.it05.v1 -->
![On the left, a shopper compares clearly labeled phones. On the right, a car owner stares into an unfamiliar engine while a mechanic holding a repair order says which part to replace.](Attachments/ch07_it05_v1.jpg)
*Maya can check the offer herself; Dan must rely on the seller to learn what he needs.*
<!-- tapestry-visual:end id=ch07.it05.v1 -->

The mechanic stands in for a clinician: in both cases the adviser can also be the seller. The comparison breaks in important places. Clinicians have professional duties to patients, a body cannot be traded in like a car, and unneeded treatment can cause physical harm.

#### Worked example: 100 noisy cars

These numbers are invented. Of 100 cars with the same noise:

- 20 truly need a new part, which costs the owner $400.
- 80 need only an adjustment, which costs $50.
- Either job stops the noise, and so would replacing the part on any of the 80.

**Shop A** earns the same from its advice whichever job it names. **Shop B** earns more from replacements, and it also recommends replacement for 30% of the cars that only need adjusting.

**Step 1. Count replacements.** Shop B adds $0.30 \times 80 = 24$ cars, giving $20 + 24 = 44$ replacements. *Why:* the engines are the same, so the extra 24 come from the advice.

**Step 2. Ask how often "replace it" is right.**

$$
\frac{20}{44} \approx 45\%
$$

*Why:* this works like positive predictive value. Of all the "positive" calls, we ask what share are true. In Shop A it is $20/20$, because we assumed its advice is perfect.

**Step 3. Find the extra cost to owners.**

$$
24 \times (\$400 - \$50) = \$8{,}400
$$

*Why:* each of the 24 paid for the larger job when the smaller one would have done.

**Step 4. Ask what the owners notice.** All 100 drive away with a quiet car. *Why it matters:* a good-looking result does not show that the purchase was needed.

> [!question] Faded example: the air conditioner  
> A technician sees 50 weak air conditioners. Only 10 need a new compressor ($300); the other 40 need cleaning ($40). The technician is paid more for compressors and recommends one for all 10 who need it, plus 1 in 4 of the others.
>
> 1. How many compressors are recommended?
> 2. What share of those recommendations are needed?
> 3. What is the extra cost to customers?

> [!check]- Answer & Why
>
> 1. $10 + (40 \div 4) = 20$. The 10 extra come from the advice, not from more broken machines.
> 2. $10/20 = 50\%$. The denominator is everyone *told* to replace.
> 3. $10 \times (\$300 - \$40) = \$2{,}600$. Only the difference is extra, since those customers needed some service anyway.

#### Representational: what can the buyer check?

| Buyer's question | Phone | Car noise | Sore knee |
| --- | --- | --- | --- |
| What is the price? | On the tag | From a quote | From a quote, if offered |
| Do I need it? | Mostly I can judge | Mechanic advises | Clinician advises |
| Did I get good work? | Much shows in use | Partly hidden | Partly hidden |
| Was it necessary? | I set my own wants | Quiet car cannot tell me | Feeling better cannot tell me |

The knee may have improved through natural recovery or an expectation response. One person's recovery has no concurrent control group.

```mermaid
flowchart TD
    A["Seller knows much more about the need"] --> B["Buyer relies on seller's advice"]
    B --> C{"Does seller gain more from one answer?"}
    C -->|Yes| D["Advice can drift toward that answer"]
    C -->|No| E["This money push is absent; errors can remain"]
    D --> F["Buyer's idea of 'need' shifts"]
    F --> G["More or different care is bought"]
    H["Buyer can check the advice"] -.->|limits drift| D
```

#### Abstract: three ideas

**Information asymmetry** means one side of a deal knows much more than the other about something that affects the choice.

An **agency relationship** exists when one person relies on another to advise or decide for them. The one relied on is the **agent**. A patient relies on a clinician in this way.

**Supplier-induced demand** happens when the supplier (the seller) uses that knowledge advantage to shift the buyer toward care or services that a fully informed buyer would not have chosen.

The invariant to remember:

$$
\text{knowledge gap} + \text{adviser also sells} + \text{gain from one answer} \Rightarrow \text{advice can drift}
$$

The important word is **can**. These conditions create the opening; they do not prove that anyone used it.

### First-Principles Mechanism & Misconceptions

#### Why the advice can move demand

In an ordinary purchase, you bring your want to the seller. Here, the seller helps *create your belief about what you want*. You may want a healthy knee, but not know whether that calls for rest, exercises or a scan.

The drift need not be a deliberate lie. In a borderline case, a clinician may sincerely lean toward the option that also pays more. A seller who gains by doing *less* could drift the other way.

Several things can limit drift: professional ethics, concern for reputation, clear treatment guidance, an informed patient and a second opinion from someone who gains nothing from the treatment. None is a guarantee.

#### Misconception: "Patients can shop for care the way they shop for phones"

**Predict.** A patient gets prices from three clinics. Is that enough to choose well?

**Refute.** A price answers "What does this cost?" It does not answer "Do I need it?" Three clinics may recommend three different things, so their prices are not for the same purchase. Checking the advice can itself cost money and time.

**Repair.** Patients *can* compare some things, such as posted prices, travel time, opening hours and how well questions are answered. Shopping works better when the need is clear and the service is easy to compare, such as refilling a familiar, already-appropriate prescription at different pharmacies. It works less well when the seller's advice defines the need.

#### What the evidence shows

**Dentists.** In a Swiss field experiment, a test patient who needed no treatment visited 180 dentists for recommendations. Overtreatment was recommended 28% of the time, and dentists with shorter waits were more likely to propose unnecessary work. The waiting-time pattern fits the idea that spare capacity encourages inducement, but it is an association. One test patient in one country also limits how far the result travels. [RePEc:oup:econjl:v:130:y:2020:i:629:p:1346 1383 +2](https://econpapers.repec.org/RePEc:oup:econjl:v:130:y:2020:i:629:p:1346-1383.)

**Childbirth.** A California study found that mothers who were physicians were almost 10 percent less likely to have a C-section, a surgical birth, than comparable mothers. Financial incentives strongly affected C-sections for non-physicians but had relatively little effect on physician patients. This suggests that patient knowledge can counter inducement. [nber](https://www.nber.org/papers/w19242.pdf)[nber](https://www.nber.org/papers/W19242)

**Limit.** The response is not the same everywhere. A Taiwan study found that falling birth numbers did not lead obstetricians to perform more C-sections on less informed women. [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC3403178/)

### Contrasting Cases

| Case | Knowledge gap? | Who shifts the choice? | Best reading |
| --- | --- | --- | --- |
| Maya compares phones and rejects an upgrade | Small for the features she cares about | Maya decides | Ordinary shopping works reasonably well |
| A clinician paid per scan advises an unneeded scan to a patient who cannot judge | Large | The seller's advice, if the pay influenced it | Supplier-induced demand |
| A clinician who gains nothing from a scan advises a needed one | Large | An agent's advice | Agency without inducement |
| **Non-example:** visits rise after they become free, with no change in advice | May exist | Buyer responds to a lower price | Moral hazard |
| **Non-example:** a person who knows their high health risk buys more insurance | Buyer knows more than insurer | Buyer chooses using private knowledge | Adverse selection |

Moral hazard and supplier-induced demand can occur together. A patient may not resist because insurance pays, while a seller recommends more because each service brings income. Ask two separate questions: **Did the buyer's price change? Did the seller's advice change what seemed necessary?**

More care alone proves neither. There may be more illness, better detection of real need or honest disagreement among clinicians.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how payment per job can change what a buyer "needs." Name the condition that lets the change go unnoticed.

> [!check]- Answer & Why  
> The buyer relies on the seller to judge the need. The seller earns more from one answer, so borderline or even unneeded cases can drift toward it. The buyer's inability to check lets this pass. The underlying problem has not changed; the belief about what it requires has.

> [!question] 2. Discrimination  
> Classify each:
>
> A. A patient asks for more visits after the fee drops to zero. The clinician's advice is unchanged.
>
> B. A clinic starts receiving a payment for each injection and begins telling similar patients they need one more often.
>
> C. A buyer hides a known roof leak from a home insurer.

> [!check]- Answer & Why
>
> - **A: Moral hazard.** The price faced by the buyer changed.
> - **B: Possible supplier-induced demand.** Advice changed along with the seller's gain. To support the claim, compare similar patients and ask whether medical evidence or illness also changed.
> - **C: Hidden risk information.** The knowledge gap favors the buyer. It is not induced by a seller. This is the information problem behind adverse selection.

> [!question] 3. Novel transfer  
> A clinic sells a yearly screening test and is paid for each test and follow-up. Its advertisement says, "Cuts your risk of dying from this disease by 50%. You need it."
>
> For people like you, assume that over 10 years, deaths from the disease are 2 per 1,000 without screening and 1 per 1,000 with it.
>
> 1. What is the absolute benefit and number needed to screen?
> 2. Why might "you need it" be open to inducement?
> 3. What two further facts would you ask for before deciding?

> [!check]- Answer & Why
>
> 1. The absolute risk reduction is $2/1{,}000 - 1/1{,}000 = 1$ per 1,000. The number needed to screen is 1,000 over 10 years. "50%" does not mean your own risk falls by 50 percentage points.
> 2. The clinic advises, sells and earns from follow-ups, while you may be unable to judge the need. That creates an opening, not proof of misconduct.
> 3. Good choices include false positives per 1,000, harms from follow-up, overdiagnosis, all-cause mortality, the quality of the evidence and whether it applies to your age and risk. Screening does not automatically save lives, and a reduction in disease-specific deaths needs to be weighed against harms.

> [!question] 4. Spiral link to ch00.it06  
> Which feature of a well-working ordinary market is weakened when Dan cannot judge the mechanic's advice? Would showing him the price restore it?

> [!check]- Answer & Why  
> Dan's ability to judge what he needs and what he is getting is weakened, so his power to walk away is less useful: he may not know when he should. A price helps him compare cost but does not show whether replacement is necessary. A clear explanation, visible evidence of the fault or an independent second opinion addresses that gap more directly.

### Retention Anchors

**Primitives**

- **Information asymmetry:** one side knows much more.
- **Agency relationship:** one person relies on another to advise or decide.
- **Supplier-induced demand:** the seller's advice shifts purchases beyond what an informed buyer would choose.

**Causal edges**

- Cannot judge the need → must rely on advice.
- Adviser gains from one answer → advice can drift.
- Outcome looks fine either way → unneeded work may go unnoticed.
- Better information or an independent check → less room for drift.

**Refuted misconceptions**

- A visible price does not make the need visible.
- A large relative benefit can be a small personal, absolute benefit.
- More screening does not automatically mean fewer deaths.
- A seller's incentive is a reason to check, not proof of bad advice.

**Next Steps**

Before your next clinic, pharmacy or repair visit, separate two questions: "What does it cost?" and "How do we know I need it?" Next comes **ch07.it06, Which Market Assumptions Survive?**
