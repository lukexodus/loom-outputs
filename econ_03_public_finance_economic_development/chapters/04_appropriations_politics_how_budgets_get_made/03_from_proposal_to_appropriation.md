## From Proposal to Appropriation

### Advance Organizer

**Where you are.** *The Bridge to Nowhere and the Shared Bill* showed why a project with local benefits and a nationally shared cost is tempting. *Reading a Sovereign Budget* showed how to tell mandatory spending, discretionary spending, tax expenditures and interest apart. This unit asks how a spending line gets through, and what happens if it doesn't.

**The problem it solves.** A headline says "Lawmakers approve $50 million for coastal warnings." You should be able to ask:

1. Is this permission to run a programme, or actual money?
2. Who can still block it?
3. If nobody agrees by the deadline, what happens?

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| Legislature | The elected body that passes laws (Congress, Parliament) |
| Chamber | One "house" of that body, such as a Senate |
| Bill | A proposed law |
| Veto | A power to reject a bill |
| Fiscal year | The government's budget year (US: October to September; Philippines: January to December) |

> [!question] Entry Prediction  
> A new law creates a Coastal Warning Programme and says up to $50 million a year may be provided for it.
>
> 1. Nothing else passes. How much can the agency spend?
> 2. Now suppose it received $50 million last year, and the new year starts with no new budget signed. Does the money keep flowing?
>
> Write down both guesses before reading on.

> [!check]- Answer & Why
>
> 1. **Zero**, if this is an ordinary law that only permits funding. A separate step has to provide the money.
> 2. **It depends on the country's fallback rule.** In the US, yearly funding stops unless a temporary law extends it. In the Philippines, last year's budget law carries on. Some spending, in both, is set up to continue without a yearly vote.

---

### Intuition to Formalism

#### Concrete: two laws, two different permissions

Follow the warning programme.

- **Law A** says: "There shall be a Coastal Warning Programme. Up to $50 million a year may be provided." The agency now has a mission and rules, but no money.
- **Law B** says: "$30 million is provided for the Programme for this fiscal year." The agency may now spend $30 million, not $50 million.

Law A is an **authorisation**: it creates or permits a programme, sets its rules and often suggests a ceiling. Law B is an **appropriation**: it gives legal power to spend a stated amount, for a stated purpose, in a stated period.

The two can come apart in both directions:

|  | Money appropriated | No money appropriated |
| --- | --- | --- |
| **Current authorisation** | The textbook case | A programme on paper only |
| **Expired or missing authorisation** | Happens often in the US | Nothing happens |

The lower-left box is large. The US Congressional Budget Office (CBO) counted 512 expired authorisations that still drew money in fiscal 2026, worth $494 billion. [cbo](https://cbo.gov/publication/62551)

**Boundary condition.** Some laws do both jobs at once. US Social Security has a standing appropriation, which is why it is *mandatory* spending. The 2005 US highway law that included the Alaska bridge money was also an exception of this kind.

#### Representational: the hurdles

A **veto point** is any stage where some person or group can stop the line. Here is a simplified route for a US yearly spending line.

```mermaid
flowchart TD
    REQ["President's budget request<br/>a proposal, not law"] --> HC{"House<br/>Appropriations Committee"}
    AUTH["Authorisation law<br/>separate track"] -. "permits and guides" .-> HC
    HC -->|yes| HF{"House vote:<br/>majority"}
    HF -->|yes| SC{"Senate<br/>Appropriations Committee"}
    SC -->|yes| SF{"Senate vote: usually<br/>60 of 100 to end debate"}
    SF -->|yes| SAME{"Both chambers approve<br/>identical text"}
    SAME -->|yes| PRES{"President signs,<br/>or two-thirds override a veto"}
    PRES -->|yes| MONEY["Appropriation:<br/>agency may spend"]
    HC -->|no| DEF["No new law:<br/>the fallback applies"]
    HF -->|no| DEF
    SC -->|no| DEF
    SF -->|no| DEF
    SAME -->|no| DEF
    PRES -->|no| DEF
```

The real order is messier. Chambers often work in parallel and bundle several spending bills into one.

#### Abstract: the invariant rule

> **A line changes only if every veto point agrees to the change. Otherwise the fallback happens.**

So you need two facts to predict an outcome: **who can block**, and **what the fallback is**.

---

### First-Principles Mechanism & Misconceptions

#### Why hurdles produce trades: logrolling

If you need other people's votes, you offer something for them. **Logrolling** means trading support: "I'll vote for your item if you vote for mine."

**Worked example.** A legislature has three members, for districts A, B and C. A and B each want a local project costing $90 million. Taxes split every cost equally, so each district pays $30 million per project. Each project is worth $75 million to its host district and nothing to the others. A majority of two passes a bill.

**Step 1. Vote on A's project alone.** Each member compares local benefit with local cost.

|  | A | B | C | Result |
| --- | --- | --- | --- | --- |
| Net gain ($m) | 75 − 30 = **+45** | **−30** | **−30** | Fails 1 to 2 |

**Step 2. Check its value to the whole country.** Benefit 75 is below cost 90, so the project destroys $15 million of value.

**Step 3. A and B put both projects in one bill.** A still gains from its own project but now also pays a share of B's.

|  | A | B | C | Result |
| --- | --- | --- | --- | --- |
| Net gain ($m) | 75 − 60 = **+15** | 75 − 60 = **+15** | **−60** | Passes 2 to 1 |

**Step 4. Total it.** Benefits are 150 and costs are 180, a loss of $30 million. It passes anyway, because the winning group only has to make **its own members** better off. C's loss has no power to stop it.

> [!question] Faded example: your turn  
> Keep everything the same, but each project is now worth only $55 million to its host. Will A and B still trade? What is the smallest benefit that makes a trade attractive?

> [!check]- Answer & Why  
> No. Each gets 55 − 60 = **−5**, so both prefer no bill at all. A host's benefit must exceed **$60 million**, its two cost shares. Below that, what you pay for your partner's project wipes out what you gain from yours.

**Logrolling is not automatically waste.** Raise each benefit to $120 million. Alone, each project still loses the vote 1 to 2, although it is worth more than its $90 million cost. The trade passes both: A and B gain 60 each, C loses 60, and the total gain is **+60**. Trading can rescue good projects as well as bad ones, so judge the items by cost and benefit, not by the fact of a deal.

#### A real echo: the bridge vote

In 2005 Senator Tom Coburn tried to move part of the Alaska bridge money to a Louisiana bridge damaged by Hurricane Katrina. The Senate rejected his amendment 82 to 15. Senator Patty Murray argued against "cherry-picking individual projects" from other states. [washingtontimes](https://www.washingtontimes.com/news/2005/oct/20/20051020-114125-8756r/)[politifact](https://politifact.com/factchecks/2010/oct/20/dino-rossi/earmark-attack-patty-murray-rings-true/)

[Inference] This looks like logrolling without a written contract: I leave your project alone, and expect you to leave mine alone. The vote by itself cannot prove each senator's motive.

#### Misconception 1: "Authorising a programme funds it"

- **Predict:** "The law says up to $50 million, so the agency has $50 million."
- **Refute:** Law A put nothing in the account. A ceiling is not a deposit.
- **Repair:** Ask two separate questions. *Is it permitted?* *Is it funded, for this period, and how much?*

#### When the deadline arrives: stopgaps and shutdowns

In the US, an agency generally may not spend without a current appropriation. Two tools and outcomes follow.

- A **continuing resolution** (CR, or "stopgap") is a temporary appropriation that usually keeps the old funding rate. It typically bars new activities that had no funding the year before. It must clear the veto points too. [core](https://core.ac.uk/download/71246384.pdf)
- A **shutdown** happens when neither a yearly bill nor a CR covers an agency. Much of its work stops and many staff are sent home. Work protecting life and property continues, as does spending funded under other laws, such as Social Security. A 2019 law guarantees federal workers their back pay.

This is routine politics, not a rare accident. The last year that needed no stopgap at all was fiscal 1997. A government-wide shutdown in late 2025 ran 43 days, a record, and the Department of Homeland Security alone went unfunded from February 14 to April 30, 2026. [everycrsreport +2](https://www.everycrsreport.com/files/2025-03-27_R46595_a87c245d29ebbdcae251ab0d5a9708d2748f28fd.html)

#### The fallback decides who has leverage

A **status-quo default** is what happens automatically if there is no new agreement. ("Default" here means the fallback setting, like a phone's default ringtone.)

Suppose a programme got 100 last year. The House would ideally give it 90 and the Senate 110. Each side accepts a new number only if it is at least as close to its favourite as the fallback is. If the fallback is 100:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 190" role="img" aria-label="Acceptance ranges around the fallback (svg_diagram)" width="100%">  
<title>Acceptance ranges around the fallback (svg_diagram)</title>  
<rect x="80" y="40" width="240" height="22" fill="`#3b82f6`" fill-opacity="0.45" />  
<rect x="320" y="78" width="240" height="22" fill="`#f59e0b`" fill-opacity="0.55" />  
<circle cx="200" cy="51" r="6" fill="`#3b82f6`" />  
<circle cx="440" cy="89" r="6" fill="`#d97706`" />  
<text x="80" y="32" font-size="14" fill="currentColor">House accepts 80 to 100 (favourite 90)</text>  
<text x="560" y="118" font-size="14" text-anchor="end" fill="currentColor">Senate accepts 100 to 120 (favourite 110)</text>  
<line x1="320" y1="20" x2="320" y2="140" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<line x1="60" y1="140" x2="580" y2="140" stroke="currentColor" stroke-width="1.5" />  
<g font-size="13" text-anchor="middle" fill="currentColor">  
<text x="80" y="158">80</text>  
<text x="200" y="158">90</text>  
<text x="320" y="158">100</text>  
<text x="440" y="158">110</text>  
<text x="560" y="158">120</text>  
<text x="320" y="178">Fallback = 100, the only point both accept</text>  
</g>  
</svg>

The ranges meet only at 100, so nothing moves. **Gridlock is stable when veto holders sit on opposite sides of the fallback.** If the fallback were zero, both would prefer many numbers to it. A deal would then be possible, but each side might threaten the painful fallback to get a better one.

A frozen number is not a frozen budget. With 3% inflation, a flat 100 buys $100 / 1.03 \approx 97.1$ in last year's prices. That is a real cut of about 2.9% that nobody voted for by name.

#### Misconception 2: "Budgets are rebuilt from zero each year"

- **Predict:** "Every year lawmakers start with a blank page and justify every item."
- **Refute:** For US fiscal 2026, CBO projected $4.5 trillion of mandatory spending, $1.9 trillion discretionary and $1.0 trillion of net interest. Only the discretionary part, about a quarter of the $7.4 trillion total, depends on yearly appropriations. Even that part is usually argued as changes from last year. [budget.house.gov](https://budget.house.gov/imo/media/doc/cbo_baseline_february_2026.pdf)
- **Repair:** Picture a **large base that carries over, plus contested changes to it**. Ending something often takes as much agreement as starting it.

---

### Contrasting Cases

#### Case 1: US, December 2026 (stopgap)

Funding was due to expire on December 11. A second CR, signed the next day, carries funding to March 19, 2027 for most of government. The same law settled the full year for only two of the 12 yearly spending bills. The next cliff is already dated. [iedconline](https://www.iedconline.org/news/2026/12/22/federal-policy-updates/congress-passes-fy2027-continuing-resolution-extends-government-funding-through-march-19/)

#### Case 2: Philippines (reenacted budget)

The Constitution supplies the fallback: if Congress has not passed the new budget bill by year-end, the previous year's budget law is treated as reenacted until it does. [lawphil](https://www.lawphil.net/judjuris/juri2025/dec2025/pdf/gr_274778_leonen.pdf)

- **2019.** A dispute between the two chambers left the government running on the 2018 budget for all of the first quarter. New programmes had no appropriations under the old law. The economic managers blamed the delay for dragging quarterly growth down to 5.6%. [dof](https://dof.gov.ph/?p=23549)[dbm](https://www.dbm.gov.ph/index.php/management-2/559-govt-spending-recovers-in-may-2019-reflects-catch-up-spending-efforts)
- **Now (30 December 2026).** Congress has ratified the ₱7.2 trillion budget for 2027, and the President is due to sign it on January 4. News reports say a reenacted budget may apply for a few January days. [tribune](https://tribune.net.ph/2026/12/28/palace-marcos-reviewing-gaa-2027)[manilastandard](https://manilastandard.net/news/314833936/congress-ratifies-p7-2-trillion-budget.html)

The Philippines has a president and two chambers, like the US. Its different fallback means a late budget delays new items without switching off the old ones.

#### Case 3: Parliamentary systems (confidence)

In a **parliamentary system**, the government stays in office only while the elected chamber supports it. Passing the budget (in British usage, granting **supply**) is a test of that support. A government that loses it is normally expected to resign or face an election.

In the UK, members of Parliament may propose cutting a spending estimate but not raising it. To cover the months before the main vote, Parliament approves an advance called a vote on account, normally 45% of what was already voted for the current year. With a government majority, the budget usually passes and shutdowns are not the expected risk. [hansardsociety](https://www.hansardsociety.org.uk/publications/guides/how-does-parliament-approve-government-spending-plans)[publishing.service.gov.uk](https://assets.publishing.service.gov.uk/media/6989d6f7d3f57710b50a9bd1/E03533081_CG_Vote_on_Account_2026-27_PRINT.pdf)

Deadlock is still possible without that majority. France, which mixes a directly elected president with a government answerable to parliament, began 2026 on a stopgap "special law" that let the state keep taxing and borrowing. The budget passed in February after the government used a power to adopt it without a vote and survived two no-confidence motions. In Australia in 1975, an upper chamber blocked supply, and the crisis ended with the government's dismissal. [news.bgov.com](https://news.bgov.com/daily-tax-report-international/france-adopts-stopgap-budget-bill-into-2026-to-avert-shutdown)[PBS](https://www.pbs.org/newshour/world/french-parliament-clears-way-for-macrons-military-spending-boost-in-2026-budget)

#### Side by side, with a non-example

| Case | If no new agreement | What to predict |
| --- | --- | --- |
| US yearly spending | Authority lapses | Stopgap deals, or shutdown |
| Philippine budget | Old budget continues | Old items run, new ones wait |
| UK with a majority government | Confidence crisis if supply is refused | Budget usually passes |
| **Non-example:** US Social Security | Standing law keeps paying | No yearly appropriation fight to stop it |

A **tax expenditure** is another non-example: a tax break written into tax law never needs a yearly appropriation.

---

### Exit Check

Answer from memory before opening each box.

> [!question] 1. Mechanism recall  
> Why can a programme be authorised and still spend nothing?

> [!check]- Answer & Why  
> Authorisation creates or permits the programme. Only an appropriation gives legal power to spend an amount in a period. They are separate decisions with separate chances to fail.

> [!question] 2. Discrimination  
> Name what each shows.  
> (a) A member backs a dam in return for another member's support for a port.  
> (b) No budget passes, and last year's amounts continue.  
> (c) A Senate minority prevents a vote on a spending bill.  
> (d) A law sets up a new institute "with such sums as may later be provided."

> [!check]- Answer & Why  
> (a) **Logrolling:** support is exchanged. (b) **Status-quo default:** this happens without agreement. (c) **Veto point:** an actor can block. (d) **Authorisation without appropriation:** the institute exists in law but has no money yet.

> [!question] 3. Novel transfer  
> In the invented country of Isla, both chambers must agree on a subsidy. Last year it was 200, and the old budget continues if they don't. The lower house favours 150 and the upper house 240.  
> (a) What happens?  
> (b) With 4% inflation, what is the result worth in last year's prices?  
> (c) How does your answer change if the fallback is zero?

> [!check]- Answer & Why  
> (a) It **stays at 200**. The lower house accepts 100 to 200 and the upper house 200 to 280. These meet only at 200.  
> (b) $200 / 1.04 \approx 192.3$. The cash is unchanged but buys less.  
> (c) The lower house prefers anything from 0 to 300 over zero, and the upper house anything from 0 to 480. A range of deals now exists. The exact result depends on bargaining, and a standoff would cut off the subsidy.

> [!question] 4. Change the system  
> A prime minister's party holds a solid, united majority in a single chamber. Would you predict a US-style shutdown? What would change your answer?

> [!check]- Answer & Why  
> Generally no. The government that proposes the budget also commands the votes, and refusing supply would put its survival at stake. A split majority, a minority government or a powerful upper chamber adds veto points. Then you must check the country's fallback rule, not assume one from the label "parliamentary".

> [!question] 5. Spiral link: the shared bill  
> Why might a senator whose voters get nothing from the Alaska bridge still vote to protect it?

> [!check]- Answer & Why  
> Her voters' share of one bridge is small because the bill is spread nationally. The benefit of keeping her own projects safe is concentrated on her state. [Inference] Mutual restraint can therefore be worth more to her than the saving from cutting the bridge. This is the shared-bill problem held together by logrolling.

---

### Retention Anchors

**Primitives**

- **Authorisation:** permission for a programme.
- **Appropriation:** legal power to spend money.
- **Logrolling:** trading support.
- **Veto point:** a place where a change can be stopped.
- **Status-quo default:** what happens without agreement.

**Causal edges**

- Shared costs + need for a majority → trades that can benefit the coalition while harming the whole.
- More veto points → more ways for a change to fail.
- Fallback → who can afford to wait → bargaining outcome.
- Lapse fallback → shutdown risk. Carry-over fallback → delayed new items.

**Refuted**

- "Authorised means funded." Check for the appropriation.
- "Budgets start from zero." Much of the base carries over.
- "A flat budget means nothing changed." Inflation can cut its real value.

**Carry this sentence:** *Find who can block, then find what happens if they do.*
