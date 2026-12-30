## Rules, Skills, and State Capacity

### Advance Organizer

Earlier units asked what a policy does *if it happens*: who bears a tax, what a subsidy buys, whether a debt path holds. This unit asks whether it happens at all.

Two refreshers:

- **Tractors, skills, diminishing returns:** each extra machine adds less when the skills and know-how around it stay the same.
- **Deficit bias and fiscal rules:** governments lean toward borrowing, and rules meant to limit this can be dodged through escape clauses or off-budget accounting.

Here a reform **bites** when it changes what people actually do, not only what the law says. Three new ideas help you predict that: **institutions and secure property**, **human capital**, and **state capacity**.

> [!question] Entry Prediction  
> A country copies a rich country's property tax law word for word. Owners must pay 1% of their property's market value each year. Many buildings are missing from government records, officials can record low values, and many bills go unpaid.
>
> What will the treasury most likely collect, as a share of all property value?  
> **A)** About 1%, because that is the law.  
> **B)** Slightly under 1%.  
> **C)** A small fraction of 1%, with some payments going to officials instead.

> [!check]- Answer & Why  
> **C.** The law sets a rate, but a building must be listed, valued correctly and billed, and the bill must be paid. Each weak step shrinks what arrives. An official who can lower your value can also ask for a payment in return. The legal payer ("owners") tells you neither who bears the burden nor whether there is much tax to bear.

---

### Intuition to Formalism (Concreteness Fading)

#### Scene 1: A tree that takes five years

A farmer can spend $100 today planting fruit trees that pay $300 in five years. At a 10% interest rate, that $300 is worth about $186 today.

But an official, a powerful neighbour or the government might take the land first. Multiply the value by the chance she keeps it:

| Chance she keeps the harvest | Average value today | Cost | Plants? |
| --- | --- | --- | --- |
| 90% | about $168 | $100 | Yes |
| 40% | about $75 | $100 | No |

The soil, the trees and the farmer are identical. Only her confidence changed.

- **Institutions** are the rules people actually expect to be followed, written or unwritten, together with whatever makes them stick.
- **Secure property** is well-founded confidence that you will keep what you own and earn. That includes protection from the government itself.

#### Scene 2: Two classrooms

**Human capital** is the skills, knowledge and health that make a person more productive. Years in school are only one input to it. These numbers are invented to show the logic:

|  | Years in school | Learning per year | Total learning |
| --- | --- | --- | --- |
| Country A | 6 | 1.0 grade level | **6** |
| Country B | 10 | 0.4 grade level | **4** |

Country B wins on schooling and loses on human capital.

#### Scene 3: A tax bill that has to find a house

**State capacity** is a government's practical ability to carry out what it decides: keep records, collect money, deliver services and apply rules to people who resist. It is not the same as government size.

Return to the property tax. The rate people effectively pay to the treasury is:

$$
\text{effective rate} = \text{legal rate} \times \text{share listed} \times \frac{\text{recorded value}}{\text{true value}} \times \text{share of bills paid}
$$

With 60% of property listed, values recorded at half, and 70% of bills paid:

$$
1\% \times 0.6 \times 0.5 \times 0.7 = 0.21\%
$$

The law says 1%. The treasury gets about a fifth of that.

A real case shows the same moving parts. In Punjab, Pakistan, researchers used a lottery to change how some property tax teams were paid, giving them bonuses for performance. After two years, revenue in those areas was 9.3 log points higher than in comparison areas, which is roughly 10%. The catch: most properties in the bonus areas paid no extra tax but reported higher bribes. A stronger reason to collect also gave collectors more to bargain with. [gov.uk](https://www.gov.uk/research-for-development-outputs/tax-farming-redux-experimental-evidence-on-performance-pay-for-tax-collectors-igc-working-paper)[dspace.mit.edu](https://dspace.mit.edu/entities/publication/5d380486-1b1c-49c0-a4b0-8972e348d876)

#### The picture

```mermaid
flowchart TD
    A["Reform written into law"] --> B{"Can officials carry it out?<br/>records, skills, staff"}
    B -- "No" --> X["Stays on paper"]
    B -- "Yes" --> C{"Who enforces it,<br/>and do they want to?"}
    C -- "Nobody, or for a price" --> Y["Selective application or bribes"]
    C -- "Yes" --> D{"Who can override it,<br/>and at what cost?"}
    D -- "Easily, by those it restrains" --> Z["Suspended when it hurts"]
    D -- "Hard, or only for stated reasons" --> E["People expect it to last"]
    E --> F["Behaviour changes: the reform bites"]
```

#### The invariant rule

> **A reform bites to the extent that officials can carry it out, someone enforces it, and those who could override it are restrained, so that people expect it to last.**

The links work like the multiplication above: one link near zero drags the whole result toward zero, however good the others are.

---

### Worked Example: A new health insurance charge

**Proposal:** "Employers will pay a new charge of 4% of wages to fund health insurance. Workers pay nothing."

| Step | Question | Finding in this case | Why it matters |
| --- | --- | --- | --- |
| 1 | Can officials carry it out? | Large firms keep payrolls; many small firms pay cash | Without a record of wages, there is nothing to calculate 4% of |
| 2 | Who enforces? | The tax office can inspect large firms, rarely small ones | A rule applies where detection is likely |
| 3 | Who can override? | The finance minister can grant exemptions by decree | Influential firms may get out, and others will expect that |
| 4 | Who bears what is collected? | Assume workers have few alternatives to working and employers can adjust hiring more easily | Over time, much of the charge shows up as lower wage growth |

**Verdict:** the charge bites mainly on large, visible firms, and largely on *their workers*, despite "workers pay nothing". Some activity may shift into cash firms. Revenue will fall short of 4% of all wages.

> [!question] Faded Example: finish the audit  
> **Proposal:** "Raise compulsory schooling from 9 to 12 years. Growth will rise."
>
> Step 1 (done): Can officials carry it out? The ministry can announce it, but rural areas lack classrooms and trained teachers.
>
> Now complete:  
> Step 2: Who enforces attendance **and teaching**?  
> Step 3: Who can override or quietly weaken it?  
> Step 4: What must be true for extra years to become human capital and then growth?

> [!check]- Answer & Why  
> **Step 2:** Someone must check that pupils attend *and* that teachers show up and teach. Counting enrolment alone rewards filling seats.
>
> **Step 3:** A later budget can underfund it, local officials can stop checking, and families who need children's earnings can withdraw them.
>
> **Step 4:** Pupils must actually learn, and there must be productive work that uses those skills. More years with little learning is Country B.
>
> **Verdict:** enrolment may rise. A growth gain is not established by the proposal.

---

### First-Principles Mechanism & Misconceptions

#### Why this works

People act on the rules they **expect**, not the rules that are printed. Planting, building, studying and reporting income all cost something now and pay off (or are punished) later. Change the expected payoff and you change behaviour. That behaviour then shapes capital, skills and productivity.

#### Where the rule needs care

- **Some reforms largely enforce themselves.** If the people affected gain by following a rule and can see who breaks it, less state capacity is needed.
- **Override is not always bad.** A debt rule with no escape clause can force cuts in a deep recession. If the fiscal multiplier is large enough, those cuts can *raise* debt-to-GDP. Ask who can override, for what stated reason, and who checks.
- **Causation is debated.** Economists widely treat institutions as important for long-run income. Some argue that human capital comes first and helps produce better institutions. Richer countries can also afford better courts and schools, so the arrow can run both ways.

#### Misconception 1: "Copy a rich country's laws and you copy its institutions"

> [!question] Predict  
> Two countries adopt the same foreign commercial code. One adapts it, and its lawyers and traders already know the basic ideas. The other receives it unchanged and unfamiliar. Will courts work about equally well?

> [!check]- Answer & Why  
> **Refute:** Probably not. A study of 49 countries by Berkowitz, Pistor and Richard found that how law was originally transplanted and received mattered more than which legal family supplied it. Its measure of how well law works was roughly one third lower where foreign law arrived without familiarity or adaptation. This is cross-country evidence, so treat the size as an estimate.  
> [law.columbia.edu](https://scholarship.law.columbia.edu/faculty_scholarship/2449)  
> **Repair:** A law is text. An institution is text **plus** judges who can apply it, people who use it and expect it to hold, and limits on those who might ignore it.

#### Misconception 2: "Schooling alone produces growth"

> [!question] Predict  
> Across many countries, did bigger increases in workers' years of schooling go with faster growth in output per worker?

> [!check]- Answer & Why  
> **Refute:** Lant Pritchett's study found no association between the two in cross-country data. This does not mean education is worthless: individuals with more schooling commonly earn more.  
> [openknowledge.worldbank.org](https://openknowledge.worldbank.org/signposting/describedby/af05a49e-a261-5a8f-a999-51ba6d3abc56)  
> Three possible reasons for the gap: years produced little learning; demand for skilled work did not grow with supply; or skills went into work that mostly moves income around instead of creating it.
>
> **Repair:** Follow the whole chain: **seats → attendance → learning → productive use**.

Money does not automatically repair the chain either. Indonesia permanently doubled base pay for eligible teachers, and a lottery-based experiment sped up the raise in some schools. Teachers were more satisfied, but after two and three years there was no improvement in measures of teacher effort and no effect on student learning. This tested raises for teachers already employed, not whether higher pay later attracts stronger recruits. [nber](https://www.nber.org/papers/W21806)

---

### Contrasting Cases

#### Case 1: Two Koreas, two industrial histories

North and South Korea share a language and a long history. At division, the North held much of the heavy industry. Today the South is many times richer per person.

The South developed widespread private ownership, broad education and an administration able to carry out decisions. The North abolished most private property and concentrated control in the state.

**Limit:** this is not a clean experiment. War, foreign aid, alliances and access to world trade also differed. Secure property is also not identical to democracy: South Korea grew fast for decades under authoritarian rule.

#### Case 2: A secure claim without a copied legal code

From the late 1970s, Chinese farm households gained the right to keep what they produced beyond set obligations, while land stayed collectively owned. The arrangement was first worked out among farmers, without central approval, and was later endorsed. Justin Lin estimated that this shift away from collective farming accounted for about half of the output growth during 1978-84. [ageconsearch.umn.edu](https://ageconsearch.umn.edu/record/183138/files/IAAE-CONF-276.pdf)[ideas.repec.org](https://ideas.repec.org/a/aea/aecrev/v82y1992i1p34-51.html)

The key was a claim that households could rely on enough to work harder.

#### Case 3: Two fiscal rules

**New York City, 1975 (a city debt crisis).** The city had been funding everyday costs with money meant for long-lived projects, hiding deficits. A state law then required balance under standard accounting rules, where the city charter had only required adopting a balanced budget. A state-created board gained power to approve or reject financial plans, contracts and borrowing. [comptroller.nyc.gov](https://comptroller.nyc.gov/reports/measuring-new-york-citys-budgetary-cushion-how-much-is-needed-to-weather-the-next-fiscal-storm)[a860-gpp.nyc.gov](https://a860-gpp.nyc.gov/downloads/wh246t12g?locale=en)

**European Union, 2003 (national deficits).** France and Germany were over the agreed deficit limits. The council of finance ministers declined to take the next enforcement step and paused the procedures. The EU's top court later struck down the council's conclusions, while confirming that the council still had discretion. [oenb](https://www.oenb.at/dam/jcr:cc820c95-6cb7-40bb-a69d-8ae8f4a7aa63/mop_2006_q1_analyses04_tcm16-42105.pdf)[ecb.europa.eu](https://www.ecb.europa.eu/pub/pdf/other/pp59_73_mb200508en.pdf)

|  | New York after 1975 | EU in 2003 |
| --- | --- | --- |
| Can the deficit be measured? | Better, under standard accounting | Yes, broadly |
| Who enforces? | A state board above the city | Ministers from member governments |
| Who can override? | The city could not on its own | Peers of the governments being judged |
| Result | Rule constrained choices | Enforcement paused |

[Inference] The contrast suggests that a rule holds better when the party it restrains cannot easily decide whether it applies.

#### Non-example: a big government is not automatically a capable one

A government that hires thousands of inspectors but cannot say which firms exist, or whether inspectors visit them, has grown in **size**. It has not necessarily gained **capacity**.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Why can two countries with identical laws get very different results?

> [!check]- Answer & Why  
> People respond to what they expect to happen. Expectations depend on whether officials can carry the law out, whether someone enforces it, and who can override it. The same text with a different chain behind it produces different payoffs, so different behaviour.

> [!question] 2. Discrimination  
> Which idea is the main weak point in each?  
> **a)** A shop owner will not expand because local officials often seize successful businesses.  
> **b)** Graduates hold certificates but cannot read a technical manual.  
> **c)** A government wants to send payments to poor households but has no reliable list of them.

> [!check]- Answer & Why  
> **a) Secure property.** Expanding costs money now, and the owner doubts she will keep the return.
>
> **b) Human capital.** The credential exists, but the productive skill does not.
>
> **c) State capacity.** The decision is made, but the government lacks the means to carry it out.

> [!question] 3. Novel transfer  
> A government plans a 2% yearly tax on commercial property, legally paid by owners. Total true property value is $500 billion, and the budget counts on $10 billion. Only 40% of property is listed, recorded values are half of true values, and 80% of bills are paid. A simple vote can grant exemptions.
>
> Estimate revenue. Then judge the budget, and say who might bear the tax.

> [!check]- Answer & Why  
> **Revenue:**
>
> $$
> 500 \times 2\% \times 0.4 \times 0.5 \times 0.8 = 1.6 \text{ billion}
> $$
>
> **Budget:** the gap is $8.4 billion before any behavioural response or new exemptions. Unless other measures fill it, borrowing will exceed the plan. Better records could raise revenue, but that takes time and capacity.
>
> **Incidence:** where the tax is applied and expected to last, owners of land are likely to bear much of the land portion, often through a lower sale price. Part of the tax on buildings may pass to tenants over time as less gets built, depending on how each side can respond. Unlisted owners avoid it, so two similar firms can face very different burdens.

> [!question] 4. Spiral link: fiscal rules  
> A new law caps the deficit at 3% of GDP. A simple parliamentary majority can suspend it "when necessary". State-owned companies' borrowing is not counted. Will it bite?

> [!check]- Answer & Why  
> **Weakly, at best.** The government usually controls a parliamentary majority, so the party being restrained can switch the rule off. Borrowing can also move off the budget, keeping the official deficit under 3% while risk builds up.
>
> **Stronger design:** define the events that allow suspension, require a path back, count state-company borrowing, and give an independent watchdog the data and skilled staff to report breaches. A watchdog informs and raises the political cost, but it cannot guarantee obedience.

---

### Retention Anchors

**Primitives**

- **Institutions:** rules people actually expect to hold, with what makes them stick.
- **Secure property:** confidence you will keep what you own and earn, including against the state.
- **Human capital:** productive skills, knowledge and health, not years seated.
- **State capacity:** ability to carry out decisions, not size of government.

**Causal edges**

- Secure claim → higher expected return → more investment and effort.
- Weak records or enforcement → gap between legal rate and effective rate → revenue shortfall.
- Easy override by the restrained party → people expect suspension → weak response.

**Refuted**

- "Copy the law, copy the institution." The text travels more easily than the enforcement and expectations behind it.
- "Schooling alone produces growth." Seats must become learning, and learning must find productive use.

**Three-question audit:** *Can officials carry it out? Who enforces it? Who can override it?*
