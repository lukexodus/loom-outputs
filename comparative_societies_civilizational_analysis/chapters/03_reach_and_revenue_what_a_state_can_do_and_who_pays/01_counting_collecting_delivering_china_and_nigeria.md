## Counting, Collecting, Delivering: China and Nigeria

### Advance Organizer

You already know that a **state** is the organisation that claims to rule a territory, and that a rule on paper may not be the rule people live by. This unit asks: **when a state decides something, how much of it actually happens, and where?**

Start with four jobs a government might announce on Monday:

1. Record every birth.
2. Make every trader pay tax.
3. Give every baby three doses of a vaccine.
4. Stop armed gangs on the roads.

A state can be good at one job and bad at the next. The first job, counting, is the **legibility** you met earlier: the state's ability to see who exists and where. The other three jobs give you three new ideas.

| Term | Plain meaning | Question to ask |
| --- | --- | --- |
| **State capacity** | How well a state can carry out what it decides, across its whole territory and people | Does the decision happen? |
| **Tax capacity** | Finding who owes, working out how much, and getting it paid as a routine | Does the money come in? |
| **Delivery capacity** | Getting a service to the person it is meant for, again and again | Does the clinic reach the child? |
| **Coercive capacity** | Controlling organised violence and making rules stick, with force if needed | Are rule-breakers and armed rivals found and stopped? |

State capacity is the umbrella. The other three are parts of it, and you rate them **one at a time**.

> [!question] Entry Prediction  
> China's taxes in 2025 and Nigeria's taxes in 2026 were each roughly 13 out of every 100 units of GDP (the two are measured somewhat differently).
>
> Write down your prediction: do the two states have about the same capacity to tax and to vaccinate children? Give one reason.

> [!check]- Answer & Why  
> **No.** In 2025, China's estimated three-dose vaccine coverage was 97 per 100 infants and Nigeria's was 62.
>
> The similar tax share is misleading because it shows **how much was taken**, not **how much the state could take**. A government can have wide reach and still choose low tax rates. If you predicted "about the same," keep that reasoning in view; this unit takes it apart.

---

### Intuition to Formalism

#### Step 1: Concrete (a fully worked case)

Kelo is an **invented** district. Its government reports these figures for one year:

- Of 1,000 births, 420 were registered.
- Of 500 shops that owe tax, 60 paid.
- Of 1,000 babies, 910 got all three vaccine doses.
- Of 40 reported kidnappings, 3 ended with a suspect caught.
- Police may hold anyone for 60 days without a judge. Thieves are flogged.

**Move 1: turn each clue into a rate per 100.** Raw counts cannot be compared, but rates can.

$$
\text{reach per 100} = \frac{\text{times the state got it done}}{\text{times it meant to}} \times 100
$$

**Move 2: give each rate a label.** This unit uses **strong** for 80 or more, **middling** for 50 to 79, and **weak** below 50. These cut-offs are a teaching convention, not an official standard.

| Job | Working | Rating | Why this clue counts |
| --- | --- | --- | --- |
| Counting | $420/1000 \to 42$ | Weak | Unrecorded people are hard to plan for |
| Tax | $60/500 \to 12$ | Weak | Most who owe are never made to pay |
| Delivery | $910/1000 \to 91$ | Strong | The system found the same babies three times |
| Coercion | $3/40 \to 7.5$ | Weak | Kidnappers can expect to get away |

**Move 3: put harshness in its own box.** Flogging and 60-day detention tell you what happens to people the police **get hold of**. They do not tell you whether police get hold of the **right people**.

**Verdict:** Kelo is harsh, strong at vaccinating, and weak at taxing and protecting. No single word such as "strong state" or "weak state" describes it.

#### Step 2: Your turn (faded case)

> [!question] Rate the district of Marrow (also invented)
>
> - Counting (done for you): 970 of 1,000 births registered, so 97 per 100, **strong**.
> - Tax: 340 of 400 shops that owe tax paid.
> - Delivery: 520 of 800 babies got all three doses.
> - Coercion: 45 of 50 reported road robberies ended with a suspect caught.
> - Punishments are mild, and every suspect sees a judge within two days.
>
> Calculate the three missing rates, rate each, and say what the punishment clue changes.

> [!check]- Answer & Why
>
> - **Tax:** $340/400 \times 100 = 85$, strong.
> - **Delivery:** $520/800 \times 100 = 65$, middling.
> - **Coercion:** $45/50 \times 100 = 90$, strong.
> - **Punishment clue:** it changes none of the ratings. Marrow is mild and has far greater coercive reach than harsh Kelo.
>
> One audit question remains: were the people caught actually guilty? A force can raise its arrest count by seizing the wrong people.

#### Step 3: Representational (how the parts connect)

```mermaid
flowchart TD
    G["Cost of reach: distance, terrain, spread of people"]
    L["COUNTING (legibility): who is where, doing what?"]
    T["TAX capacity: find, assess, collect"]
    D["DELIVERY capacity: reach the right person, repeatedly"]
    C["COERCIVE capacity: find and stop violators and armed rivals"]
    G -. raises the price of .-> L
    L --> T
    L --> D
    L --> C
    T -- pays for --> D
    T -- pays for --> C
    C -- lets collectors and nurses work safely --> T
    C --> D
```

The arrows mean "helps," not "guarantees." That gap is why the ratings can differ.

#### Step 4: Abstract rule

> **Rate each capacity by reach: of the cases the state meant to handle, how many did it handle, and in which places does that fall apart?** Judge severity, good intentions and how rulers are chosen separately.

---

### First-Principles Mechanism & Misconceptions

#### Why the three can come apart

Each job fails for its own reason.

- **Tax** has to see money, and the payer usually wants to hide it. It is easier when sales pass through firms that keep records, and harder with many small cash traders.
- **Delivery** has to bring staff, supplies and the person together. Families often cooperate, but one missing link (no vaccine stock, no road, no nurse) breaks the chain.
- **Coercion** has to act against people who resist, sometimes with weapons. It needs information from locals, officers within reach, and forces that obey.

All three pay a **cost of reach**. As with Egypt's river ribbon and Indonesia's island chain, concentrated people are cheaper to serve and watch than scattered ones. That is a constraint, not destiny: money, organisation and cost-lowering responses can change the result.

#### Misconception 1: "A harsh, heavily policed state is a high-capacity state"

> [!question] Predict  
> Town A gives kidnappers the death penalty and catches 2 in 100. Town B gives them ten years in prison and catches 80 in 100. Which has more coercive capacity?

> [!check]- Answer & Why  
> **Town B.** A kidnapper there faces an 80 in 100 chance of being caught. In Town A the penalty is terrible but the chance of meeting it is tiny.

**Refute.** Nigeria shows harshness and gaps side by side. In 2020, mass protests known as #EndSARS targeted abuses by a police unit, the Special Anti-Robbery Squad. Abusive policing did not give the state control of the roads, where kidnapping remains a major problem.

**Repair.** Ask two questions separately: **How far can force reach?** and **How is it used and limited?** Brutality can even reflect low capacity, as when police who cannot investigate rely on beatings. It can also cost the police the local tips they need. [Inference]

#### Misconception 2: "State capacity is the same thing as democracy, or as authoritarianism"

One question is **how rulers are chosen and limited**. A different one is **what the state can carry out**. Cross them and all four boxes can be filled:

|  | Higher capacity | Lower capacity |
| --- | --- | --- |
| **Competitive elections** | Norway: large tax take, near-complete population register | Nigeria: contested multiparty elections (with documented flaws), large gaps in reach |
| **Authoritarian rule** | China: wide reach on most measures | Zaire under Mobutu: abusive security forces, decaying tax and public services |

**Repair:** never read capacity off the label for the government. Read it off the clues.

#### Boundary conditions

- **Capacity is not virtue.** The same reach that delivers vaccines can enforce a lockdown. China's block-by-block COVID controls ended in late 2022 after public protests. Strong reach with weak limits creates its own tension between state and society.
- **A law is not capacity.** Copying another country's tax code does not copy its records, trained staff or habits of compliance.
- **Capacity is not a fixed cultural trait.** It can be built, lost, or built for one task only.

---

### Contrasting Cases

#### China: the evidence

- **Counting.** China records people through *hukou*, a household registration that ties each person to a place and works as an access rule for services. It has had holes: about 13 million people, around 1 per cent, lacked it. An official commission attributed 60 per cent of those cases to births that broke the one-child rule. In 2016 the government ordered that they be allowed to register. [escholarship.org +2](https://escholarship.org/content/qt46x820ng/qt46x820ng.pdf?t=pudgd4)
- **Tax.** Taxes were 12.6 percent of GDP in 2025, and personal income tax only about 1.2 percent. This excludes compulsory social insurance payments; with those included, the figure was 20.4 percent in 2023. Deliberate tax and fee cuts since 2018 helped push the take down. [piie](https://www.piie.com/blogs/realtime-economics/2026/why-china-needs-more-income-taxation)
- **Delivery.** Three-dose coverage against diphtheria, tetanus and whooping cough was 97 per 100 in 2025. That estimate rests on government records, and WHO and UNICEF recommend an independent check. Officially, basic health insurance covers around 95 percent of people. Being covered does not mean everyone gets equal benefits. [data.unicef.org](https://data.unicef.org/wp-content/uploads/cp/immunisation/wuenic_chn.pdf)[english.henan.gov.cn](https://english.henan.gov.cn/2026/05-14/3354183.html)
- **Coercion.** No armed group holds territory or runs its own checkpoints, and the 2022 lockdowns showed reach down to individual housing blocks.

#### Nigeria: the evidence

Nigeria calls its 36 regions "states." Here, "the state" still means the whole governing organisation.

- **Counting.** Surveys disagree. One found 57 per cent of under-fives registered in 2021, while preliminary results from a 2023/24 survey give 40 per cent. In the 2021 survey, Lagos reached 94 per cent but Jigawa, in the north, only 23.6. That is a centre–periphery gap. [Situation Analysis of Children and Adolescents in Nigeria, 2024 Federal +2](https://www.unicef.org/nigeria/media/14381/file/Nigeria%20SitAn%202024%20Report_pdf.pdf.pdf)
- **Tax.** The government reports that taxes rose from 10.3 per cent of GDP to 13 per cent in 2026, after new tax laws and electronic invoicing for large taxpayers (the tax office can see each sale record). Treat one half-year of official figures as early evidence. [brandiconimage](https://www.brandiconimage.com/2026/07/nigerias-revenue-service-records-n216tn.html)[nationalaccordnewspaper](https://www.nationalaccordnewspaper.com/nrs-generates-n21-6tn-in-h1-2026-as-tax-reforms-digitalisation-boost-revenue/)
- **Delivery.** Three-dose coverage was 62 per 100 in 2025, and Nigeria had the largest number of children with no dose at all of any country. Its large number of births is part of why that count is so high. [data.unicef.org](https://data.unicef.org/wp-content/uploads/cp-local/wuenic-2026/wuenic_nga.pdf)[data.unicef.org](https://data.unicef.org/wp-content/uploads/2026/07/WUENIC-progress-and-challenges.pdf)
- **Coercion.** Armed Islamist groups fight in the north, and kidnapping gangs operate widely. One news report counts fewer than 400,000 police for more than 200 million people, under 2 per 1,000. A research group recorded 16,310 kidnapping victims between 2022 and September 2026. In December 2026, a constitutional change allowed the 36 states to set up their own police forces. Whether this raises capacity is not yet known. [Nigeria's Plan for State Police Raises Hopes for Security and Fears of Abuse - allAfrica.com +2](https://allafrica.com/stories/202611090003.html)

#### Side by side

| Capacity | China | Nigeria |
| --- | --- | --- |
| Counting | Strong, with a policy-made hole | Weak to middling, very uneven |
| Tax | Wide reach through firms; moderate take; thin on personal income | Weak, with recent reported gains |
| Delivery | Strong on coverage; access varies by registration | Middling nationally; far weaker in some places |
| Coercion | Strong territorial control | Weak across large areas |

These are judgements from the clues above. The tax and coercion ratings are not single measured rates.

**Why might people respond differently?** Where police rarely arrive, people may turn to private guards or local armed volunteers, and trust a neighbour's protection over an officer's. Where the state reaches almost everyone, the tension is more often about **how** it uses that reach. [Inference]

#### A twist and a non-example

**Twist: strong for one task.** Nigeria was part of the African region certified free of wild polio in 2020, after years of focused campaigns, though other forms of polio still needed work. A state can mount a powerful **campaign** while its **routine** service stays patchy.

**Non-example: a promise.** "Parliament passes free health care for every child." This is a formal rule. It tells you what the state **says**. Capacity evidence would be how many children were actually treated, and where.

---

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> Why can a tax-to-GDP figure alone not measure tax capacity? Then explain why counting sits underneath all three capacities.

> [!check]- Answer & Why  
> The figure shows what was collected. That depends on reach **and** on choices such as tax rates and cuts, and on what gets counted as a tax. China's low figure sits beside wide reach through firms.
>
> Counting sits underneath because a state struggles to tax income it cannot see, vaccinate a child it does not know about, or find a suspect it cannot identify or locate.

> [!question] 2. Discrimination  
> Which capacity is each clue **direct** evidence for: tax, delivery, coercion, or none?
>
> - (a) Nurses reach 9 in 10 mountain villages every month.
> - (b) Protesting carries a 15-year sentence.
> - (c) Most employers send income tax from each pay packet on time.
> - (d) A new law bans private armed groups.
> - (e) Gangs collect "road fees" on the main highway for months.

> [!check]- Answer & Why
>
> - (a) **Delivery**: repeated service in hard terrain.
> - (b) **None by itself**: it shows severity, not how many protesters are caught.
> - (c) **Tax**: routine collection.
> - (d) **None yet**: a rule on paper, with no evidence of enforcement.
> - (e) **Coercion (weak)**: an armed rival is doing something close to the state's own job, unstopped.

> [!question] 3. Novel transfer: the Republic of Varn (invented)
>
> - Median age is 17. Most people live on a coastal plain; the interior is steep forest.
> - Births registered: 88 per 100 on the coast, 25 per 100 inland.
> - Import taxes are reliably collected at the one large port. Inland, 6 in 100 shops pay tax.
> - Twice-yearly vaccine campaigns with foreign help reach 90 per 100 babies. Routine clinics complete the three-dose series for 48 per 100.
> - Soldiers clear protests in the capital within hours and jail people without trial. Armed men run checkpoints inland.
> - Elections have twice changed the ruling party.
>
> Rate counting and the three capacities, each with its clue. Then name one structural constraint, one likely trust pattern or tension, and one new fact that would change a rating.

> [!check]- Answer & Why
>
> - **Counting:** strong on the coast, weak inland. A single national average would hide this.
> - **Tax:** weak in reach across society, although strong at one gate. Watching one port is far easier than finding thousands of traders.
> - **Delivery:** routine delivery is weak (48). Campaign delivery is strong (90) but leans on outside help and short bursts.
> - **Coercion:** weak across the territory, since armed men control inland roads. Fast, harsh action in the capital shows reach **there**, not everywhere.
> - **Constraint:** steep forest raises the cost of reach and can offer refuge terrain. A median age of 17 also points to many children, so clinics and registrars carry a heavy load.
> - **Trust or tension [Inference]:** inland people may rely on local protectors, while capital residents may meet the state mainly as a force to fear.
> - **What would change a rating:** for example, routine coverage rising to 85 and staying there without foreign help would make delivery strong.
>
> The elections are a trap if you used them to raise any rating. They describe how rulers are chosen.

> [!question] 4. Spiral link: Egypt and Indonesia  
> Suppose Egypt and Indonesia had equal money and equally good nurses. Where would reaching every baby three times probably cost more, and why does that not settle which country does better?

> [!check]- Answer & Why  
> **Indonesia**, probably. People spread across many islands mean more boat or air links, more supply points and more places to staff. Egypt's population is packed along the Nile and its delta.
>
> It does not settle the outcome because geography sets a **price**, not a result. A state can pay that price or lower it. "All else equal" also removes real differences in money, organisation and priorities.

---

### Retention Anchors

**Primitives**

- **State capacity:** decisions that actually happen, across territory and people.
- **Tax capacity:** find, assess, collect.
- **Delivery capacity:** reach the right person, repeatedly.
- **Coercive capacity:** find and stop violators and armed rivals.

**Causal edges**

- Better counting helps all three.
- Tax money helps pay for delivery and coercion.
- Safety helps collectors and nurses do their work.
- Higher cost of reach makes each harder, without fixing the result.

**Refuted**

- Harsh does not mean capable. Check the chance of being reached.
- Elections or authoritarian rule do not tell you capacity. Check the clues.
- Tax share is not tax capacity. Check what was chosen and what was counted.
- A passed law is not a done job.

**Cold-diagnosis routine:** Count → Collect → Deliver → Coerce → ask **where** each one fails.
