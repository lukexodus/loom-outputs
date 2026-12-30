## Deficit Bias, Fiscal Rules, and Hidden Spending

### Advance Organizer

In *The Bridge to Nowhere and the Shared Bill* (ch04.it01), each district grabbed projects because everyone else paid most of the cost. In *From Proposal to Appropriation* (ch04.it03), you saw that permitting a programme (authorisation) differs from providing its money (appropriation), and that several people can block a budget along the way.

This unit asks two questions about the **total**. Why does it tend to come out in deficit? And when a country builds a limit to stop that, what do politicians do next?

| Piece | Problem it addresses |
| --- | --- |
| Deficit bias | Why borrowing creeps up |
| Fiscal rules and escape clauses | How to limit it without being rigid |
| Off-budget and creative accounting | How limits get dodged |
| Independent fiscal watchdogs | Who notices the dodge |

> [!question] Entry Prediction  
> A country passes a law: "The budget must balance every year, no exceptions." A deep recession then cuts tax revenue sharply. Name two or three things you expect politicians to do.

> [!check]- Answer & Why  
> Likely responses are: cut spending or raise taxes while jobs are scarce; move spending somewhere the law does not count it; relabel items; or suspend or rewrite the law. The law changed what is *legal to report*. It did not remove the pressure to spend or the fall in revenue. That pressure goes to whichever exit costs politicians least.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two years in one town

A town's revenue is 90 in a bad year and 110 in a good year, so it averages 100. Its usual services cost 100.

|  | Bad year | Good year | Two-year total |
| --- | --- | --- | --- |
| Revenue | 90 | 110 | 200 |
| **Steady plan:** spending | 100 | 100 | 200 |
| Steady plan: balance | −10 | +10 | **0** |
| **Political path:** spending | 100 | 110 | 210 |
| Political path: balance | −10 | 0 | **−10** |

The bad-year deficit is the same on both paths. The difference is the good year. The extra 10 looks like spare money, so it gets spent or handed back as tax cuts. Repeat this over five cycles and the town has added 50 to its debt, and must pay interest on it out of later budgets.

**Deficit bias** is this tendency to run deficits more often, or larger, than a plan that counted everyone's costs would choose. The yardstick is a counterfactual baseline, as in *Compared to What?* (ch00.it07): here, the steady plan.

#### Concrete: two real crises

**Greece.** As a euro member, it was subject to a European limit on deficits of 3% of GDP. In October 2009 a new government raised the estimate of that year's deficit from 3.7% of GDP to 12.5%. After further revisions, the figure ended at 15.4%. A European Commission report found deliberate misreporting in 2009. A rule existed, but the number being checked was wrong. [euobserver](https://euobserver.com/economic/29258)[eu.vlex.com](https://eu.vlex.com/vid/the-greek-data-crises-871036842)

**New York City, 1975.** A city keeps an *operating budget* for daily costs such as salaries, and a *capital budget* for long-lasting things such as bridges. Borrowing is normal for the second. A 1975 federal briefing estimated that $715 million of operating costs sat inside the capital budget. Daily bills were being paid with long-term borrowing under a construction label. [fordlibrarymuseum](https://www.fordlibrarymuseum.gov/library/document/0039/1534535.pdf)

#### Representation: where the pressure goes

```mermaid
flowchart TD
    A["Pressure to spend now and tax later"] --> B["Fiscal rule limits the official number"]
    B --> C{"Which route costs the politician least?"}
    C --> D["Comply: cut spending or raise revenue"]
    C --> E["Use the escape clause"]
    C --> F["Hide it: move, relabel, retime, misreport"]
    C --> G["Rewrite, suspend or ignore the rule"]
    H["Independent watchdog and public attention"] -. "raises the cost of hiding or ignoring" .-> C
```

#### Abstract rule

> **A fiscal rule does not remove the pressure to spend. It changes the price of each way of responding. Predict behaviour by finding the cheapest route left open.**

---

### First-Principles Mechanism & Misconceptions

#### Why the bias exists

- **A shared bill, stretched across time.** This is the fiscal common-pool problem again, with an extra group at the table: future taxpayers, many of whom cannot vote yet.
- **Visible now, spread out later.** A new benefit has grateful recipients today. Its repayment is scattered across many people and years.
- **Good years create claimants.** A surplus invites every group to ask for a share.
- **Hopeful forecasts are cheap.** Predicting high revenue lets a budget look balanced when it is passed. The gap appears later.

**Boundary:** not every deficit shows bias. Borrowing in a recession, or for a long-lasting asset that passes a cost–benefit test, can be sensible. The warning sign is borrowing that is never offset in good years and buys nothing lasting.

#### Fiscal rules and escape clauses

A **fiscal rule** is a lasting numerical limit on a budget total: the deficit, the debt, spending, or revenue. An **escape clause** is a condition, written in advance, that lets the government exceed the limit temporarily.

| A sturdy escape clause states | A loose one says |
| --- | --- |
| What triggers it (deep recession, pandemic, disaster) | "Exceptional circumstances," undefined |
| Who must approve it | The minister who wants to spend |
| When it ends | Nothing |
| How the extra borrowing is offset | Nothing |

Rules are widespread but often missed. A 2025 IMF review found that deficits and debt remain well above the limits in countries' own rules. [imf](https://www.imf.org/-/media/files/publications/sdn/2025/english/sdnea2025004.pdf)

#### Misconception 1: "Balancing every single year is always prudent"

> [!question] Predict  
> Normal-year output (GDP) is 100 and revenue is 100. A recession pushes GDP to 95 and revenue to 95. Under strict yearly balance, what happens to spending, and when?

> [!check]- Answer & Why  
> Spending must fall to 95, or taxes must rise by 5, **during the recession**. That removes income from people just as sales and jobs are weak. In a boom with revenue of 105, the same rule permits spending of 105, adding fuel when the economy is already busy.

**Refute:** yearly balance makes the budget follow the economy up and down.

**Repair:** balance **over the ups and downs**, with deficits in weak years and surpluses in strong ones. Switzerland's "debt brake" for its federal budget does this with one formula. **Trend GDP** means the estimated output of a normal year.

$$
\text{spending ceiling} = \text{revenue} \times \frac{\text{trend GDP}}{\text{actual GDP}}
$$

The fraction on the right exceeds 1 when the economy is below trend, allowing a deficit, and drops below 1 in a boom, forcing a surplus. [link.springer.com](https://link.springer.com/content/pdf/10.1007/BF03399384.pdf)

**Worked example.** Trend GDP is 100.

| Step | Recession | Boom | Why |
| --- | --- | --- | --- |
| Actual GDP | 95 | 105 | Where the economy is |
| Revenue | 95 | 105 | Assume it moves with GDP |
| Trend ÷ actual | 100/95 ≈ 1.053 | 100/105 ≈ 0.952 | Corrects for the cycle |
| Ceiling | 95 × 100/95 = **100** | 105 × 100/105 = **100** | Spending stays steady |
| Balance at ceiling | **−5** | **+5** | They cancel |

Real revenue does not move exactly in step with GDP, and trend GDP is an estimate, so actual results are less tidy.

#### What if the plan turns out wrong?

The ceiling is set using forecasts. Switzerland then checks the final accounts and keeps a running tally, called the **compensation account**. A shortfall in that tally has to be made good by spending below the ceiling later. [newsd.admin.ch](https://www.newsd.admin.ch/newsd/message/attachments/82378.pdf)

> [!question] Faded example  
> Trend GDP is 100 and actual GDP is 96. The government expected revenue of 96 and spent 100. Final revenue was only 94. (a) What was the planned ceiling? (b) What is the corrected ceiling? (c) What goes into the tally?

> [!check]- Answer & Why  
> (a) 96 × 100/96 = **100**. (b) 94 × 100/96 ≈ **97.9**. (c) 97.9 − 100 = **−2.1**, to be made up later. The tally matters because without it, a government could forecast high revenue every year, spend up to the inflated ceiling, and never pay for the error.

#### The Swiss escape clause

In events beyond the government's control, such as a pandemic, extraordinary spending above the ceiling is permitted. It is not free. A second tally records it, and a shortfall must normally be repaid from ordinary-budget surpluses within six years, though Parliament may lengthen that deadline. [newsd.admin.ch +2](https://www.newsd.admin.ch/newsd/message/attachments/82378.pdf)

The record:

- Voters backed the rule by 85% in 2001. [files.avenir-suisse.ch](https://files.avenir-suisse.ch/production/uploads/2024/11/2024-11_essentials_18_debt_brake_en_neu.pdf)
- Federal debt fell by about CHF 27 billion from 2003 to 2019 (CHF means Swiss francs). [newsd.admin.ch](https://www.newsd.admin.ch/newsd/message/attachments/82378.pdf)
- Pandemic and refugee costs went through the escape route, and CHF 26 billion was still to be offset at the end of 2025. [elibrary.imf.org](https://www.elibrary.imf.org/view/journals/002/2026/233/article-A001-en.xml)
- The rule still shapes choices: parliament approved a savings package worth about CHF 1.4 billion in 2027, and the 2027 budget meets the rule. [efd.admin.ch](https://www.efd.admin.ch/en/federal-finances)

People disagree on whether this is good. Supporters credit the rule with keeping debt low. Critics argue that Swiss debt is so low that the cuts are unnecessary. A rule can work as designed and still be argued to be too tight. [alliancesud](https://www.alliancesud.ch/en/the-debts-of-others-do-not-make-our-debt-brake-more-necessary)

#### Off-budget and creative accounting

**Off-budget** spending is public spending or borrowing kept outside the total that is checked. **Creative accounting** arranges or labels transactions so that the official number improves while the real position does not. It can be legal. Publishing false numbers is **misreporting**, a more serious step.

| Trick | What it looks like |
| --- | --- |
| Move it | A special fund or state company borrows instead of the budget |
| Relabel it | Salaries become "capital"; routine costs become "emergency" |
| Retime it | Push bills into next year; sell future revenue for cash today |
| Disguise it | A loan is dressed as a financial trade |
| Change its form | A cash subsidy becomes a tax expenditure (a special tax break) |

Greece gives an example of disguise. A *currency swap* is a contract to exchange payments in one currency for payments in another. Swaps arranged with Goldman Sachs in 2000–2001 lowered Greece's reported debt by €2.3 billion, with costs pushed into later years. The bank maintains that they complied with the European accounting rules of that time. These swaps are a separate matter from the 2009 deficit misreporting. [ibtimes](https://www.ibtimes.com/goldman-sachs-details-2001-greek-derivative-trades-375705)[goldmansachs](https://www.goldmansachs.com/media-relations/in-the-news/archive/greece.html)

**The detection test:** *Did what the government owns, owes, or must pay actually improve, or did only the label or location change?*

> [!question] Predict the response  
> A law caps government **spending**. A minister wants to give firms 5 billion for new equipment, but the cap is full. What is the likely move, and why?

> [!check]- Answer & Why  
> Offer a 5 billion **tax credit** instead. It lowers revenue rather than raising spending, so a spending cap misses it. The effect on the budget balance is about the same as a grant if take-up is the same. A sturdier design limits tax expenditures too, or checks the balance alongside spending.

#### Misconception 2: "A balanced-budget rule guarantees balanced budgets"

> [!question] Predict  
> Country A has a strict balance law. Country B has none. Can you conclude that A has the smaller true deficit?

> [!check]- Answer & Why  
> No. You need to know what A counts, who checks the numbers, what the exceptions are and what happens after a breach. Greece had a numerical limit and misreported. New York ran up operating costs inside its capital budget. B might also be balanced for other political reasons.

**Refute:** a rule is a statement about a measured number. It cannot enforce itself, and the measurement can be moved.

**Repair:** treat a rule as a fence with possible gates. Ask four questions.

1. **What is counted?** Anything outside it is where spending may move.
2. **When is it checked?** A forecast-only test rewards hopeful forecasts.
3. **What opens the escape clause?** Look for a trigger, an approver, an end date and a payback plan.
4. **Who can see a breach, and what follows?** No observer and no consequence means a weak rule.

#### Independent fiscal watchdogs

An **independent fiscal watchdog** (often called a fiscal council) is a public body, shielded from the governing party's control, that checks forecasts, estimates the cost of policies, or reports whether rules are being met. It normally cannot tax, spend or veto. Its power is to make a dodge **visible**, which raises the political price.

The IMF review reports that institutions such as these strengthen compliance. [Inference] Part of that link may arise because governments already inclined to obey rules are also more willing to create watchdogs. [imf](https://www.imf.org/-/media/files/publications/sdn/2025/english/sdnea2025004.pdf)

A watchdog is only as strong as its protection:

- **Hungary, 2010:** after the council's head criticised government budget plans, its funding was cut from 835 million forints to 10 million. [Wikipedia](https://en.wikipedia.org/wiki/Fiscal_Council_of_Hungary)
- **United Kingdom, 2022:** the government declined the watchdog's offer to assess a large package of tax and spending plans, and financial markets reacted sharply. Other weaknesses in the package also contributed. A later law lets the watchdog publish its own assessment when ministers do not ask for one. [wikipedia](https://wikipedia.com/wiki/Truss%27s_mini-budget)[finance.yahoo.com](https://sg.finance.yahoo.com/news/law-introduced-strengthen-obr-prevent-230100006.html)

Look for secure funding, protected leaders, full access to data and the right to publish.

---

### Contrasting Cases

**Germany, 2025–26: a legal route outside the limit.** In March 2025 Germany amended its debt brake and, among other changes, set up a €500 billion fund outside the ordinary budget for extra infrastructure. The key question is additionality: how much more gets built than would have been built anyway? [bruegel](https://www.bruegel.org/newsletter/what-does-german-debt-brake-reform-mean-europe)

The ifo research institute estimated that 95% of the fund's 2025 borrowing produced no additional investment; the IW institute put its figure at 86%. For the first half of 2026, ifo's estimate fell to 53%. These are economic estimates that depend on the chosen baseline, not findings that the law was broken. [cleanenergywire +2](https://www.cleanenergywire.org/news/economists-business-leaders-warn-misuse-one-year-after-germany-adopted-eu500bn-special-fund)

| Case | What happened | Open or hidden? | Lesson |
| --- | --- | --- | --- |
| Switzerland, pandemic | Borrowed under escape clause | Open, with payback | Flexibility and limits can coexist |
| Germany, special fund | Borrowing authorised outside the limit | Open, but additionality disputed | Legal and visible can still displace ordinary spending |
| New York, 1975 | Daily costs labelled capital | Obscured | Labels can defeat balance requirements |
| Greece, 2009 | Deficit badly understated | Misreported | A rule needs trustworthy numbers |
| **Non-example:** honestly recorded borrowing for a worthwhile bridge | Counted, published, inside the rule | Open | A deficit alone is not bias or trickery |

**Why a fund can fail to add anything** (made-up numbers): the budget originally planned 30 of rail investment. The government moves all 30 to a new borrowing fund, then spends the freed 30 on routine items. The fund reports 30 of "investment," total borrowing is up by 30, and rail investment is unchanged.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A Swiss-style rule has trend GDP of 100. (a) Actual GDP and revenue are both 92. Find the ceiling and balance. (b) In a normal year, with actual GDP and revenue both 100, officials claim trend GDP is 104. What happens?

> [!check]- Answer & Why  
> (a) Ceiling = 92 × 100/92 = **100**, so the balance is **−8**. The deficit is allowed because output is below normal, and matching surpluses are expected when it is above normal. (b) Ceiling = 100 × 104/100 = **104**, permitting a deficit of 4 in a normal year. An inflated estimate of "normal" loosens the rule without changing its wording, which is why independent estimates matter.

> [!question] 2. Discrimination  
> Classify each as use of an escape clause, creative accounting, or misreporting.  
> (a) After a major earthquake, the legislature approves extra borrowing with a five-year payback, as the law provides.  
> (b) A city sells 30 years of parking revenue to cover this year's salaries.  
> (c) A finance ministry leaves known unpaid hospital bills out of figures that are supposed to include them.

> [!check]- Answer & Why  
> (a) **Escape clause:** the trigger, approval and payback follow a rule set in advance. (b) **Creative accounting:** cash arrives now, but future revenue is gone, so the underlying shortfall is not solved. (c) **Misreporting:** the published number is false by the standard it claims to follow.

> [!question] 3. Novel transfer  
> A new rule says: "The central government's planned deficit may not exceed 3% of GDP, except in times of economic difficulty as declared by the finance minister." Only the budget forecast is checked. An election is next year. Predict the behaviour and propose two repairs.

> [!check]- Answer & Why  
> Expect hopeful revenue forecasts (only the plan is checked), spending shifted to funds or public bodies outside the central government (they are not counted), or a loosely justified declaration (the minister controls the exit, with no end date or payback). The election raises the cost of cutting spending, making these routes more attractive. These are likely pressures, not certainties. Repairs include: check final results and require offsets; widen what is counted; require legislative approval with a defined trigger, end date and payback; have an independent watchdog assess forecasts.

> [!question] 4. Spiral link  
> How is deficit bias like the shared bill behind the Bridge to Nowhere? Would a perfectly enforced limit on the total stop such a bridge?

> [!check]- Answer & Why  
> Both arise when those deciding receive the benefit but do not bear the full cost. The bridge spreads cost **across places**; deficit finance also spreads it **across time**. A limit on the total would not necessarily stop the bridge. It could be funded by cutting something more valuable. A total limit controls *how much*, while project scrutiny is needed to judge *what* is bought.

---

### Retention Anchors

**Primitives**

- **Deficit bias:** a tendency to borrow beyond what a full-cost plan would choose.
- **Fiscal rule:** a lasting numerical limit on a budget total.
- **Escape clause:** a pre-set, temporary exception.
- **Off-budget and creative accounting:** improving the checked number by moving or relabelling.
- **Fiscal watchdog:** an independent observer that makes dodges visible.

**Causal edges**

- Benefits now plus costs later → pressure to run deficits.
- Good-year windfalls spent → deficits do not cancel across the cycle.
- Tighter rule with cheap exits → more use of the exits.
- Visibility plus consequences → dodging costs more.

**Refuted misconceptions**

- "A balance rule guarantees balance." It limits a measured number, which can be dodged or falsified.
- "Balance every year is always prudent." It can force cuts or tax rises in a recession.

**One-line model:** ask what is counted, when it is checked, how one escapes and who is watching. Then follow the cheapest route.
