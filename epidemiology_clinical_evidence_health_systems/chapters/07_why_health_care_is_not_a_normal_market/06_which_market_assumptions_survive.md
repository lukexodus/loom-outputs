## Which Market Assumptions Survive?

### Advance Organizer

In an ordinary market, a price is a signal, and an informed buyer who can walk away forces sellers to keep that price reasonable and quality up. Earlier units showed health care breaking this picture one piece at a time. This unit turns those pieces into one test you can run on any health service.

Four ideas you already have:

- **Skipped care:** when patients pay more, they cut useful care as well as low-value care.
- **Premium death spiral:** if buyers know their health risk better than insurers do, healthier people can leave, premiums rise, and more people leave.
- **Seller as advisor:** the person telling you what you need may also earn from selling it.
- **Herd immunity:** enough immune people can stop an outbreak growing, which protects people who are not immune.

The problem this solves is that "Should health care be a market?" is too broad to answer. "Which parts of *this service* can price competition improve?" can be answered. The next unit looks at how the way a provider is paid changes what the provider does.

> [!question] Entry Prediction  
> A town orders every clinic and hospital to post its prices. For which of these will posted prices alone do much good?
>
> - A. A blood test you can schedule any day, sold by five labs
> - B. Treatment after a serious road crash
> - C. A vaccine against a contagious disease
>
> Write down yes or no for each, with one reason.

> [!check]- Answer & Why  
> **A: possibly.** You have time, there are rivals, and the product is fairly comparable. It still depends on whether you pay the difference and whether you know you need the test.
>
> **B: very little.** You cannot read a price list and compare while badly injured.
>
> **C: not enough.** You can see the price, but you are likely to weigh your own protection and leave out the protection you give others. Posting the price does not change that.

---

### Intuition to Formalism

#### Scene 1: Can you walk away?

These are made-up numbers. Two sellers each raise a price from $100 to $120, a 20% rise.

| Service | Buyers before → after | Money taken in before → after |
| --- | --- | --- |
| Teeth whitening | 100 → 70 (30% fewer) | $10,000 → $8,400 |
| Emergency surgery | 100 → 99 (1% fewer) | $10,000 → $11,880 |

The whitening seller loses money by raising the price, so buyers restrain the seller. The emergency seller gains, so buyers provide almost no restraint.

This is an **urgent, price-insensitive need**. It combines two features:

- **Urgent:** delay causes harm, so there is no time to compare.
- **Price-insensitive:** the amount bought barely changes when the price changes.

The two often come together, but not always. Someone who needs insulin to live may have time to compare pharmacies, yet cannot decide to go without.

#### Scene 2: Is there anyone else to go to?

A town has one hospital, and the next is four hours away. The hospital can charge more, or let service slip, and still keep most of its patients. This is **provider market power**: a seller's ability to do that because patients have few real alternatives.

A large study of people insured through US employers found that hospitals with no local rival charged 12 percent more than those in areas with four or more rivals. That comparison is an association, so other differences between areas could contribute. The same study also tracked mergers (two owners becoming one) and found prices rose by more than 6 percent when the merging hospitals were close together, but not when they were far apart. That pattern strengthens the case that losing a nearby rival matters. [nber](https://www.nber.org/papers/w21815?sy=815)

#### Scene 3: Who else is affected?

A vaccine dose costs $20. Suppose you judge the protection to *you* as worth $15. Your dose also spares *other people* illness worth $30.

| Whose view | Benefit | Cost | Buy? |
| --- | --- | --- | --- |
| You alone | $15 | $20 | No |
| Everyone affected | $15 + $30 = $45 | $20 | Yes |

This is an **externality**: an effect on people who are neither buyer nor seller, which the price does not include.

- A **helpful** spillover (vaccination) means people tend to buy **too little**.
- A **harmful** spillover means they tend to buy **too much**. An unneeded antibiotic can help resistant germs spread to others.

In this example, a subsidy of more than $5 would bring your price below $15 and change your choice.

#### The representation: five questions

| Question | The ordinary market assumes | In health care it may fail because of |
| --- | --- | --- |
| 1. **Judge** | The buyer can tell what is needed and how good it is | Information asymmetry (the seller knows far more), supplier-induced demand |
| 2. **Wait** | The buyer can delay, compare, or refuse | Urgent, price-insensitive need |
| 3. **Switch** | There is another real seller | Provider market power |
| 4. **Pay** | The chooser feels the price | Third-party payment, moral hazard |
| 5. **Spill** | Effects stay with the buyer | Externality |

```mermaid
flowchart TD
    A["Price is posted"] --> B["1 Judge: buyer knows what is worth buying"]
    B --> C["2 Wait: buyer has time and can refuse"]
    C --> D["3 Switch: another real seller exists"]
    D --> E["4 Pay: buyer feels the price difference"]
    E --> F["Seller must lower price or improve to keep buyers"]
    F --> G{"5 Spill: do effects stay with the buyer?"}
    G -->|"Yes"| H["Amount bought can be about right"]
    G -->|"Helps others"| I["Too little is bought"]
    G -->|"Harms others"| J["Too much is bought"]
```

Read the first four as links in one chain: a weak link weakens the pressure on the seller. The fifth asks something different, which is whether even a well-run price leads to the right *amount*.

#### The abstract rule

This is the **assumption-by-assumption market test**:

> Take one specific service in one specific place. Mark each of the five assumptions as **holds**, **partly**, or **fails**. Expect price competition to help where the chain holds. Where a link fails, look for a remedy aimed at that link.

---

### Worked Example: a planned knee replacement

An insured patient lives in a city with four hospitals that do this operation.

| Step | Verdict | Causal reason |
| --- | --- | --- |
| Judge | Partly | The patient can compare prices more easily than need or surgical quality. A surgeon who earns from operating also advises. |
| Wait | Holds | There are weeks to plan, and postponing or declining is possible. |
| Switch | Holds | Four hospitals can compete for the patient. |
| Pay | Fails, if insurance covers any price | Choosing the expensive hospital costs the patient nothing extra. |
| Spill | Largely holds | The main effects fall on the patient. The knee is not contagious. |

**Prediction:** price competition can help with the *hospital's price* if the patient has a reason to care about it. It will not, by itself, stop an unneeded operation.

**Targeted remedies:** let the patient pay the extra for a pricier hospital (Pay), and offer an independent second opinion with clear quality information (Judge).

### Faded Example: dialysis in a remote town

Dialysis is a regular treatment that does the work of failed kidneys. One center serves the town, and the next is 150 km away. Two steps are done for you:

- **Judge: partly.** Patients learn the routine but cannot easily judge all aspects of quality.
- **Wait: fails.** Patients may have time to think, but they cannot go without treatment.

> [!question] Complete the test  
> Mark **Switch**, **Pay**, and **Spill**. Then predict what posting the center's price will do, and name one remedy aimed at a failed link.

> [!check]- Answer & Why  
> **Switch: fails.** Travelling 150 km for repeated treatment is not a realistic alternative, so the center has market power.
>
> **Pay: depends on coverage.** An insured patient may barely feel the price. An uninsured patient feels it sharply but still cannot respond by going elsewhere or going without. Feeling a price is not the same as being able to act on it.
>
> **Spill: largely holds** for price and quantity in this case, since kidney failure does not spread.
>
> **Prediction:** posting the price changes little. Making patients pay more adds hardship without creating a rival.
>
> **Remedy:** make a second provider practical where there are enough patients to support it, or set price limits and quality standards in advance.

---

### First-Principles Mechanism & Misconceptions

#### Why the chain matters

A posted price does not lower itself. Sellers respond when buyers *can and do* move their purchases. If buyers cannot judge, wait, switch, or benefit from switching, a high-priced seller loses little by staying high-priced.

#### Misconception 1: "Publish prices and health care becomes a normal market"

> [!question] Predict  
> Two large US employers gave workers an online tool showing what care would cost them. Over the next year, did outpatient spending (care without an overnight stay) fall, compared with workers not offered it?

> [!check]- Answer & Why  
> **Refute:** it did not. In this 2016 study, being offered the tool was not linked to lower spending, and only 10% of those offered it used it in the first year. Adjusted outpatient spending was in fact $59 higher in the offered group.  
> [hms.harvard.edu](https://hcp.hms.harvard.edu/publication/association-between-availability-price-transparency-tool-and-outpatient-spending)[eurekalert](https://www.eurekalert.org/news-releases/575745)  
> **Repair:** information helps only if people use it and can act on it. This study was not a randomized trial and covered two employers, so it does not show that price information never works. It found no evidence that offering it was enough to produce savings.

A price tag also says nothing about whether the thing is worth buying. Suppose a clinic posts a price for a screening test, and 1,000 people buy it:

1. **Base rate:** 1% have the disease, so 10 are ill and 990 are not.
2. **Sensitivity 90%:** the test catches 9 of the 10.
3. **Specificity 95%:** it wrongly flags 5% of the 990, about 50 people.
4. **Positive predictive value:** $9 / (9 + 50) \approx 15\%$.

About 50 of every 59 positive results are false alarms, which can lead to more tests and worry. Even the true cases do not show that screening prevents deaths: lead time and overdiagnosis can make it look helpful when it is not. The posted price reveals none of this.

#### Misconception 2: "Markets have no useful role anywhere in health care"

> [!question] Predict  
> A California health plan found widely varying prices for planned knee and hip replacements. It set a maximum it would pay, and patients choosing a costlier hospital paid more themselves. What happened to prices?

> [!check]- Answer & Why  
> **Refute:** they fell. The average price for plan members went from $34,742 in 2010 to $25,611 in 2011, a 26.3% drop. The share of members using low-priced facilities rose from 48% to 63%.  
> [calpers.ca.gov](https://www.calpers.ca.gov/docs/board-agendas/201306/pension/item-7.pdf)[bcht.berkeley.edu](https://bcht.berkeley.edu/reference-pricing-joint-replacement)  
> **Repair:** price competition can work when a service is planned and comparable, rivals exist, and the chooser feels the difference. This is evidence from one program without random assignment. It does not show that the same design would work for emergencies.

[Inference] The price-tool and joint-replacement results differ in a way the test would predict: the second design gave patients a strong reason to act on price. The two studies differ in other ways too, so comparing them does not prove that this was the cause.

#### Boundary conditions

- **Assumptions fail by degree.** "Partly" is often the honest mark.
- **One illness contains several services.** A planned operation may be open to comparison, while a sudden complication that night is not.
- **Restoring "Pay" has a cost.** Charging patients more can cut useful care and weakens the protection insurance gives against large bills.
- **A failed assumption does not choose the remedy.** Each remedy needs its own evidence.
- **Insurance needs its own test.** There, a key problem is that the insurer cannot see each buyer's risk. Mandates, subsidies, and risk adjustment (moving money toward insurers with sicker members) target the resulting spiral.

---

### Contrasting Cases

| Case | Judge | Wait | Switch | Pay | Spill | What price competition can do |
| --- | --- | --- | --- | --- | --- | --- |
| Ready-made reading glasses, many shops (**non-example of failure**) | Holds | Holds | Holds | Holds | Holds | Much: it behaves like ordinary shopping |
| Ambulance for a suspected heart attack | Fails | Fails | Fails in the moment | Varies | Largely holds | Little at the moment of need |
| Childhood vaccine, several clinics | Partly | Partly | Holds | Varies | **Fails: helps others** | Can lower clinic prices, but may still leave too few vaccinated |
| Insulin, several pharmacies | Partly | Fails: cannot refuse | Holds | Varies | Largely holds | Can help between pharmacies, if the chooser pays and supply is competitive |

Compare the last three rows. Each has a failed link, but the failures differ, so the remedies differ. Note too that reading glasses count as a health product and still pass. The test judges the service, not its label.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Name the five questions. For any one, explain how its failure lets a price stay too high or leads to the wrong amount being bought.

> [!check]- Answer & Why  
> **Judge, Wait, Switch, Pay, Spill.**
>
> Example: if **Switch** fails, a provider can raise its price without losing many patients, because they have nowhere else to go. If **Spill** fails through a helpful effect, buyers leave out the benefit to others and buy too little, even when the price is competitive.

> [!question] 2. Discrimination  
> Which assumption mainly fails in each?
>
> - A. A man pays out of pocket for antibiotics he does not need, adding to resistance in his community.
> - B. A woman accepts an extra scan of little value because her insurer pays all of it.

> [!check]- Answer & Why  
> **A: Spill.** Other people bear a health harm that the price leaves out. He pays the full bill, so this is not moral hazard. Judge may also fail if he wrongly believes the drug will help.
>
> **B: Pay.** Insurance changes her decision because the cost falls on the insurance pool. This is moral hazard. A scan of little value may also signal a Judge failure.

> [!question] 3. Novel transfer  
> A province claims that posting prices will fix three things:
>
> - (i) planned hernia repair, offered by six clinics
> - (ii) stroke care at the only hospital in a wide region
> - (iii) a screening package advertised as "cuts deaths from this cancer by 20%", where 10-year risk of such death without screening is 5 per 1,000
>
> Judge each. For (iii), find the absolute benefit, assuming the 20% figure is sound and applies to these buyers.

> [!check]- Answer & Why  
> **(i) Most promising.** Wait and Switch hold. It still needs patients who feel the price difference and can judge need and quality.
>
> **(ii) Little help.** Wait and Switch both fail. Price rules and quality standards need to be in place before the emergency.
>
> **(iii) Price alone is not enough, mainly because of Judge.** A 20% cut from 5 per 1,000 is 1 per 1,000, so risk goes from 5 to 4. About 1,000 people must be screened over 10 years to prevent one death from this cancer. A buyer also needs the harms: false alarms, overdiagnosis, and overtreatment. "20%" is not a 20-point gain in your own chances, and screening does not automatically save lives.

> [!question] 4. Spiral link: outbreaks and markets  
> A disease has a basic reproduction number of 5. Assume a vaccine that fully prevents infection and spread, and even mixing of people. When each person decides based only on personal benefit, 70% get vaccinated. Does the outbreak shrink? Which assumption has failed?

> [!check]- Answer & Why  
> The effective reproduction number is $5 \times (1 - 0.70) = 1.5$. It is above 1, so cases grow: about 100 cases lead to 150, then 225.
>
> The herd immunity threshold is $1 - 1/5 = 80\%$. Coverage must exceed it for cases to shrink.
>
> **Spill** has failed. Each person leaves out the protection given to others. Subsidies, easy access, or requirements can target that gap, though each needs evidence that it raises coverage.

---

### Retention Anchors

**Primitives**

- **Externality:** an effect on outsiders that the price leaves out.
- **Urgent, price-insensitive need:** no time to compare, and little change in buying when price changes. The two features can occur separately.
- **Provider market power:** room to raise price or let quality slip because alternatives are few.
- **Market test:** Judge, Wait, Switch, Pay, Spill, applied to one service in one place.

**Causal edges**

- Buyers cannot judge → seller advice can steer what is bought.
- Buyers cannot wait or refuse → price rises lose few buyers.
- Few rivals → more provider market power.
- Someone else pays → less reason to compare prices.
- Helpful spillover → too little bought. Harmful spillover → too much.

**Refuted**

- "Posted prices make health care a normal market." A price tag cannot create time, rivals, knowledge of need, or concern for spillovers.
- "Markets have no role in health care." They can help with planned, comparable services where rivals exist and choosers feel the price.
