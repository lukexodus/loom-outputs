## The Free-Visit Case: When Someone Else Pays

### Advance Organizer

**Where you are.** In *One Huge Bill Among a Thousand People*, you saw that if 1,000 people each pay a small, predictable **premium** (a regular payment into a shared pot), the pot can cover the few who get huge bills.

**The new problem.** Once the pot pays, the person deciding whether to get care is no longer paying the full bill at that moment. This unit asks what that changes.

**Two refreshers.**

- In an *ordinary market*, you see the price, pay it yourself, weigh it against what the thing is worth to you, and can walk away.
- An *incentive* changes what people are likely to choose, and a *balancing loop* is a chain of effects that pushes back against a change.

> [!question] Entry Prediction  
> 1,000 people pay $40 out of their own pockets for each clinic visit, and together make 400 visits a year. A plan now pays the whole $40, so patients pay nothing when they arrive.
>
> 1. Will visits rise, fall, or stay the same?
> 2. If they change, what kind of visits do you think make up the change? Commit to an answer before reading on.

> [!check]- Answer & Why  
> Visits will usually **rise**, because something that used to stop people (the $40) is gone. The extra visits are usually a **mixture**: some are care people needed but had skipped, and some add very little. The price change alone cannot tell you the split. You need evidence about what the visits were and what they achieved.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete, three diners

Ana pays for each plate. After two plates she asks, "Is a third worth the money?" and stops.

Ben paid in advance for a buffet. His next plate costs him nothing at the table, so he takes a third and a fourth and leaves the last one half eaten.

Carla could not afford enough plates and had been going hungry. With the meal prepaid, she finally eats properly.

<!-- tapestry-visual:start id=ch07.it02.v1 -->
![Three diners: one paying per plate stops after two, one at a prepaid buffet leaves an extra plate mostly uneaten, and a previously hungry one finally eats a full meal.](Attachments/ch07_it02_v1.webp)
*A zero price for the next plate adds both food that is barely wanted and food that was badly needed.*
<!-- tapestry-visual:end id=ch07.it02.v1 -->

**How the picture maps:** a plate is a clinic visit, the prepaid buffet is health insurance, Ben's half-eaten plate is a visit that adds little, and Carla's meal is needed care that had been skipped.

**Where it breaks:** hunger is easy to feel, but whether a clinic visit is needed is often unclear until after it happens. Care is also rarely enjoyable for its own sake. And at a real buffet you do not usually see your price rise because of what 999 other diners ate, while insurance members can.

#### Step 2: Representational, a worked example

First, two terms.

- **Third-party payment:** someone other than the patient (the first party) and the clinic (the second) pays the bill. The third party may be an insurer, an employer, or a government.
- **Price at the door:** what the patient must pay at the moment of choosing care.

These numbers are **invented for teaching**. They cover 1,000 people for one year, and each visit costs $40 to provide.

| Visits | Patient pays $40 | Plan pays, door price $0 | Change |
| --- | --- | --- | --- |
| Needed, and made | 340 | 420 | +80 |
| Adds little, and made | 60 | 210 | +150 |
| **All visits made** | **400** | **630** | **+230** |
| Needed, but skipped | 100 | 20 | −80 |

1. **Find the extra use:** $630 - 400 = 230$ visits. *Why:* only the change was caused by the new price. The other 400 visits would have happened anyway.
2. **Split it:** $80/230 \approx 35\%$ is needed care and $150/230 \approx 65\%$ adds little. *Why:* the two parts call for opposite judgments.
3. **Count the money:** visit spending goes from $400 \times 40 = 16{,}000$ to $630 \times 40 = 25{,}200$ dollars. *Why:* the clinic's time and supplies are still used, even when the patient pays nothing at the door.
4. **Share it out:** the premium needed to break even on visits is $25.20 per person, compared with average spending of $16 before. Of the $9.20 increase, $3.20 pays for needed care and $6.00 for visits that add little.

#### Step 3: Abstract, the rule

A person tends to go when:

$$
\text{worth to me} > \text{price at the door} + \text{other burdens (time, travel, fear)}
$$

They also need to be able to come up with the money. When a third party pays, the price at the door falls below what the visit costs to provide, so more visits pass this test.

**Moral hazard** is the change in behavior that happens because someone else bears some or all of the cost. Here it means the **extra** care used because insurance lowered the price at the door. The term describes the change. It does not say whether the change is good or bad.

> [!question] Faded Example: the dental plan  
> Invented numbers for 1,000 people. A check-up costs $30. When patients pay, there are 200 visits (170 needed, 30 adding little), and 90 needed visits are skipped. When a plan pays everything, there are 350 visits (230 needed, 120 adding little).
>
> Step 1 is done for you: extra use is $350 - 200 = 150$ visits.
>
> 2. What share of the extra is needed care?
> 3. How much does the break-even premium for check-ups exceed the old average spending per person?
> 4. How many needed visits are still skipped?

> [!check]- Answer & Why  
> 2. Needed care rose by $230 - 170 = 60$, so $60/150 = 40\%$. The other 60% adds little. Divide by the **extra** visits, not by all 350.  
> 3. Old average: $200 \times 30 / 1{,}000 = 6$ dollars. New premium: $350 \times 30 / 1{,}000 = 10.50$ dollars. The difference is **$4.50**.  
> 4. $90 - 60 = 30$. A zero price does not remove travel, time off work, or fear of the dentist.

### First-Principles Mechanism & Misconceptions

#### Why the brake is weak

Suppose you are one of the 1,000 members and premiums are shared equally. You make one extra $40 visit. The pot pays $40, and when premiums are reset, your share of that visit is:

$$
\$40 / 1{,}000 = \$0.04
$$

At the moment of choosing, you save yourself nothing noticeable by staying home. But when many members each add visits, everyone's premium rises.

```mermaid
flowchart TD
    A["Third party pays the bill"] --> B["Price at the door falls"]
    B --> C["More people choose to visit"]
    C --> D["Needed care once skipped"]
    C --> E["Extra care that adds little"]
    D --> F["Total paid from the shared pot rises"]
    E --> F
    F --> G["Premium rises for all members"]
    G -. "weak brake: each member's own visit barely moves their premium" .-> C
```

This balancing loop exists, but it is faint for any one person's decision.

#### Misconception 1: "Moral hazard means insured people behave immorally"

> [!question] Predict  
> Dan has had a mild cough for three days. At $40 he waits. At $0 he gets it checked. Has Dan done something wrong?

> [!check]- Answer & Why  
> **Refute:** No. He told no lies and broke no rule. He did what any shopper does when the price of something drops.
>
> **Repair:** "Moral hazard" is an old insurance term, and the word "moral" misleads today's reader. It names a predictable response to the price a person faces. Claiming money for a visit that never happened is **fraud**, which is a different thing.

#### Misconception 2: "All extra use under insurance is waste"

> [!question] Predict  
> In the clinic table, how many of the 230 extra visits are waste? What would go wrong if a plan's critic said "all 230"?

> [!check]- Answer & Why  
> **Refute:** In this example, 150 add little and **80 were needed**. Calling all 230 waste counts Carla's meal as Ben's half-eaten plate.
>
> **Repair:** Ask two separate questions. *Did use change because of the price?* That identifies moral hazard. *Did the extra care do enough good to justify what it used up?* That judges its worth. Skipping a visit at $40 does not show it was worth less than $40 to someone's health. The person may simply not have had $40.

#### What a real experiment found

Comparing insured with uninsured people can mislead, because the groups may differ in income and health (confounding). In 2008, Oregon used a lottery to allocate places in Medicaid, a public insurance program, among low-income uninsured adults. This gave researchers a random comparison. The coverage left very little to pay at the door. Over roughly the first one to two years: [nber](https://www.nber.org/programs-projects/projects-and-centers/oregon-health-insurance-experiment?page=1&perPage=50)

- **More care:** people reported about 2.7 more office visits a year, roughly 50% above the comparison group's 5.5. [nber](https://www.nber.org/index%2ephp/programs-projects/projects-and-centers/oregon-health-insurance-experiment/oregon-health-insurance-experiment-results)
- **Signs of needed care:** diabetes diagnosis and diabetes medication use both rose, and depression fell by about 9 percentage points from a 30% baseline. [nber](https://www.nber.org/index%2Ephp/programs-projects/projects-and-centers/oregon-health-insurance-experiment/oregon-health-insurance-experiment-results)
- **Money protection:** catastrophic out-of-pocket medical spending was virtually eliminated. [nber](https://www.nber.org/programs-projects/projects-and-centers/oregon-health-insurance-experiment/oregon-health-insurance-experiment-results)
- **Limits:** researchers detected no significant change in blood pressure, cholesterol, or a long-term blood sugar measure. [nber](https://www.nber.org/index%2ephp/programs-projects/projects-and-centers/oregon-health-insurance-experiment/oregon-health-insurance-experiment-results)

The last result does not prove that coverage had zero effect on physical health, or that the extra visits were useless. It also does not sort each visit into "needed" or "not needed". These findings are about one group, in one place, over a short period.

#### Boundary conditions

- **No change, no moral hazard.** If a person would have made the same visit anyway, insurance changes who pays, not what is done.
- **Zero money price is not zero burden.** Travel, waiting, lost wages, and fear still hold people back.
- **Supply can bind.** If the clinic is already full, extra demand may show up as longer waits instead of more visits.
- **"Needed" can be fuzzy.** A visit that finds nothing may still have been a sensible one to make, given what the patient knew.
- **Wider meaning.** Moral hazard can also mean taking less care to avoid a loss because you are covered. In health this may be limited, since illness still hurts when the bill is paid. [Inference]

### Contrasting Cases

| Situation | Did use change because the door price fell? | Moral hazard? | Was the extra needed? |
| --- | --- | --- | --- |
| Medicine becomes free; a man stops skipping blood pressure pills his clinician advised | Yes | **Yes** | Likely |
| Visits become free; people start coming in for one-day sniffles | Yes | **Yes** | Usually adds little |
| *Non-example:* a flu wave doubles visits while prices stay the same | No, illness changed | No | Separate question |
| *Non-example:* a plan now pays for an operation the patient had already booked and would have paid for | No, same operation | No | Not extra use |

The first two rows share a mechanism but differ in worth. The last row has third-party payment **without** moral hazard.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain why honest people can use more care when a plan pays, and why the rising premium does little to stop any one of them.

> [!check]- Answer & Why  
> The price at the door falls below the cost of providing the visit, so visits that were not worth it (or not affordable) at the old price now happen. The cost is spread across all members, so one person's extra visit barely changes that person's premium. The incentive at the moment of choice is set by the door price, not the full cost.

> [!question] 2. Discrimination  
> Classify each as moral hazard or not.
>
> - (a) Once inhalers are free, a woman stops stretching hers and takes every prescribed dose.
> - (b) A clinic is busier because a dengue outbreak has begun.
> - (c) A man files a claim for a visit that never happened.
> - (d) A patient asks for a third check of a mole already cleared twice, which she would not have paid for herself.

> [!check]- Answer & Why
>
> - (a) **Yes.** Use rose because the price fell, and it is likely needed.
> - (b) **No.** Need changed, not the price.
> - (c) **No.** This is fraud: no care was used, and a false statement was made.
> - (d) **Yes.** It is extra use caused by the lower price. It likely adds little, though a mole that had changed since the last check would alter that judgment.

> [!question] 3. Novel transfer: judge a financing proposal  
> A city will make medicines free at the counter. Among 1,000 residents, 5,000 prescriptions a year are now filled at $10 each, paid by patients.
>
> - Official A says: "The city will just pay the same $50,000 patients pay now."
> - Official B says: "Any increase in prescriptions is pure waste."
>
> Suppose fills would rise to 6,500. Judge both claims.

> [!check]- Answer & Why  
> **A is wrong:** the bill would be $6{,}500 \times 10 = 65{,}000$ dollars, which is $15,000 or 30% more. A kept the old quantity while changing the price people face.
>
> **B is unsupported:** some of the 1,500 extra fills may be medicines people had been skipping, and some may add little or cause side effects. You would need to know which medicines rose, for whom, and what happened to outcomes that matter to patients.

> [!question] 4. Spiral link: the ordinary market  
> Which link in the ordinary-market picture does third-party payment weaken? Does that mean price signals no longer matter in health care?

> [!check]- Answer & Why  
> It weakens the link between **choosing** and **paying the cost**. In an ordinary purchase, the price makes you weigh what you get against what you give up. Here the chooser may see $0 while staff time and supplies are still used up. Price signals still matter, and that is exactly why behavior changes when the door price changes. Health care therefore cannot be assumed to work like an ordinary shop.

### Retention Anchors

**Primitives**

- **Third-party payment:** someone other than the patient or provider pays the bill.
- **Moral hazard:** behavior changes because someone else bears the cost.
- **Price at the door** is not the same as the **cost of the care**.

**Causal edges**

- Third party pays → door price falls → use tends to rise.
- Extra use = needed care once skipped + care that adds little.
- Cost spread across many → weak brake on each choice → higher premiums if many use more.

**Refuted**

- "Moral hazard means bad character." It is a response to a price.
- "All extra use is waste." Some of it is Carla finally eating.
- "Free at the door means free." The shared pot, filled by members or taxpayers, still pays.

**Carry this question:** *What changed because the chooser stopped paying, and how much good did that change do?*
