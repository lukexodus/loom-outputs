## Capture and the Exit Problem

### Advance Organizer

**Where this fits.** You have already tested the case for helping an industry. There may be a real **market failure** (a gain that markets miss on their own, such as skills that spill over to other firms). Support can then pay off if the later gain beats the cost, and pushing firms to export keeps them honest. From the bridge-to-nowhere unit you also know the shared bill: when a few gain and everyone pays, poor projects survive.

**The problem this unit solves.** A policy that looks sound on paper must be run by real people, and someday it has to stop. You will learn to predict two things:

1. Who will fight to keep the support?
2. Can the government actually withdraw it?

Next, you will audit a whole industrial policy unaided.

> [!question] Entry Prediction  
> A government blocks cheap imported cars to help a new national carmaker "until it can compete." A deadline is written down. When it arrives, the firm still cannot compete. Its plants and parts suppliers employ many voters.
>
> Which is most likely?  
> (a) Protection ends on schedule.  
> (b) The deadline moves, or the help returns in another form.  
> (c) Car buyers organise and force an end.
>
> Commit to one, and say why.

> [!check]- Answer & Why  
> **(b) is the best bet.** On deadline day, ending support causes a loss that is large, visible and lands on organised people. Keeping it causes a loss that is small per buyer and hidden in the price. (a) can happen, but something must make keeping the support costlier than ending it. (c) is unlikely because each buyer gains little from campaigning and can free-ride on others.

---

### Intuition to Formalism

#### Concrete case 1: Malaysia's national car

Malaysia founded Proton, its national carmaker, in 1983 and shielded it from imports.

- Under a regional free-trade agreement, Malaysia had to cut car tariffs (taxes on imports). The cut was due in 2003, but Malaysia obtained two more years, to January 2005, to shield Proton. [just-auto](https://www.just-auto.com/?p=12629)
- At the end of 2003, Malaysia did cut import duties, a year before the new date. But it added excise duties (taxes on particular goods) of 60–100 percent, and Proton was getting a half-price discount on that excise. [wardsauto](https://www.wardsauto.com/update-1-malaysia-lowers-car-import-duty-imposes-excise-duty)
- A 2012 review found that excise rules still gave domestic carmakers a decisive cost advantage, while Proton was running well below capacity and had lost money over five years. [carnegieendowment](https://carnegieendowment.org/research/2012/03/modern-industrial-policy-lessons-from-malaysias-auto-industry?lang=en)
- In 2016 came a RM1.5 billion government soft loan (a loan on easier terms than a bank would offer). [miti](https://www.miti.gov.my/miti/resources/Media%20Release/Media_Release_-_Response_to_Tun_Mahathirs_Accusations_on_Proton-Geely_Partnership.pdf)
- In 2017 China's Geely bought 49.9 percent of Proton, and the firm's sales later revived. The prime minister of the day said finding such a partner had been a condition for further government money. [iseas](https://www.iseas.edu.sg/articles-commentaries/trends-in-southeast-asia/shifting-to-a-higher-gear-the-saga-of-malaysias-national-carmaker-proton-by-pritish-bhattacharya-and-francis-e-hutchinson/)[scmp](https://www.scmp.com/week-asia/business/article/2132772/will-proton-be-political-football-mahathir-uses-against-najib)

#### Concrete case 2: Indonesia's aircraft programme

Indonesia's state aircraft maker, IPTN, set out to design its own passenger plane, the N-250.

- Its champion, B.J. Habibie, was both IPTN's chairman and the minister for research and technology. [globalsecurity](https://www.globalsecurity.org/military/world/indonesia/n250.htm)
- From 1994, money for the plane was diverted from the national reforestation budget. This was **off-budget** funding: money that bypasses the main budget, where it would be debated. [globalsecurity](https://www.globalsecurity.org/military/world/indonesia/n250.htm)
- In January 1998, during a financial crisis, Indonesia needed an emergency loan from the International Monetary Fund (IMF). It agreed to stop all budget and off-budget support, and credit privileges, for the aircraft maker's projects. [crawford-prod.anu.edu.au](https://crawford-prod.anu.edu.au/sites/default/files/2025-02/2003-05.pdf)
- Habibie became president that May. The government still depended on IMF lending, and the N-250 was cancelled, with only two built. The company itself survived under a new name. [Wikipedia](https://www.wikipedia.org/wiki/RAI_R-80)

---

#### Representational: the loop

Four new terms name the parts of what you just read.

| Term | Plain meaning | Small example |
| --- | --- | --- |
| **Rent-seeking** | Spending effort to win or keep a gain that a government rule creates, instead of making something better | Lobbying to keep an import tax |
| **Policy capture** | The people running a policy come to serve those it benefits, not its public goal | The minister overseeing a firm also chairs it |
| **Soft budget constraint** | A spender expects someone else to cover its losses, so its spending limit bends | "If we lose money, the treasury will lend again" |
| **Credible exit** | A way of ending support that will really be carried out, and that people believe | Help lapses automatically, and no substitute is allowed |

Here "**rent**" does not mean payment for an apartment. It means **extra income above what you would earn in open competition**.

```mermaid
flowchart TD
    A["Support: tariff, tax break, cheap loan"] --> B["Rent for a few"]
    B --> C["Holders organise: rent-seeking"]
    C --> D["Officials lean their way: capture"]
    D --> A
    D --> E["Rescue expected: soft budget"]
    E --> F["Weak pressure to cut costs"]
    F --> G["Firm needs support even more"]
    G --> C
    H["Scattered payers: buyers, taxpayers"] -. "weak pushback" .-> D
    X["Outside lock: lender, treaty, automatic lapse"] -. "can break the loop" .-> A
```

The loop feeds itself. A firm that stays costly needs protection more, so it has more reason to fight for it.

#### Abstract: the exit rule

At the moment of decision, the official compares two costs **as that official feels them**:

$$
\text{Support ends only if } C_{\text{keep}} > C_{\text{end}}
$$

- $C_{\text{end}}$ is the pain of stopping: lost jobs, angry suppliers, unpaid loans the government promised to cover, wounded national pride.
- $C_{\text{keep}}$ is the pain of continuing: budget strain, pressure from a lender or trading partner, loud complaints from payers.

This is a thinking tool, not a measured law. A **credible exit** is one designed so that, on the day, $C_{\text{keep}}$ will be larger than $C_{\text{end}}$, or so that support stops without anyone having to choose.

---

### Worked Example: who fights, and how hard?

*Karsa Motors is invented. Assume it sells 100,000 cars a year with or without protection, to keep the arithmetic simple.*

| Per car | Amount |
| --- | --- |
| Price under protection | $12,000 |
| Price of a similar import without protection | $10,000 |
| Karsa's cost, including a normal return to owners | $11,000 |

**Step 1: Find who really pays.** Buyers pay $2,000 extra per car:

$$
2{,}000 \times 100{,}000 = \$200\text{ million a year}
$$

*Why:* economic incidence falls on buyers even though no budget line shows it.

**Step 2: Split where the money goes.**

- Owners' rent: $(12{,}000 - 11{,}000) \times 100{,}000 = \$100$ million.
- Extra cost of making cars at home: $(11{,}000 - 10{,}000) \times 100{,}000 = \$100$ million.

*Why:* the first part is a transfer. The second pays for costlier production. Some of it may be rent too, such as above-market wages. Suppose 20,000 workers each earn $2,000 more than in their next-best job: that is $40 million of the second $100 million.

**Step 3: Rank the stakes per head.**

| Group | Stake | Organised? |
| --- | --- | --- |
| A few owners | $100 million a year, shared by few | Easily |
| 20,000 workers | $2,000 a year each, plus job risk | Often, through unions and local politicians |
| Car buyers | $2,000 only when buying, hidden in the price | Rarely |

*Why:* large stakes in few hands make organising worthwhile. **Prediction:** owners, workers, suppliers, host-region politicians and the sponsoring ministry will push to keep support.

**Step 4: Price the fight.** A five-year renewal gives owners $100 million a year. At 10 percent interest, its present value is about $379 million. Suppose a campaign raises the chance of renewal from 40 to 70 percent:

$$
0.30 \times 379 \approx \$114\text{ million}
$$

*Why:* that is the most the campaign is worth to the owners. The talent and time it uses up build no cars.

**Step 5: Check the budget limit.** Karsa could cut costs by $1,000 per car, which is hard, or seek renewal, which may be easier. If it believes rescue will come, cost-cutting slides down the list. *Why:* that is the soft budget constraint at work.

---

### Faded Example

*PanelCo is also invented.* It sells 5 million solar panels a year. The protected price is $130, the import price $100 and PanelCo's cost $120 (including a normal return). The main buyers are 40 large installation firms. The government has guaranteed PanelCo's bank loans. The tariff **lapses automatically** in three years unless parliament votes to renew it, and an independent auditor publishes the price gap yearly.

> [!question] Step 1: Money  
> Find the buyers' extra payment, PanelCo's rent, and the extra production cost.

> [!check]- Answer & Why
>
> - Buyers: $(130 - 100) \times 5\text{m} = \$150$ million.
> - Rent: $(130 - 120) \times 5\text{m} = \$50$ million.
> - Extra cost: $(120 - 100) \times 5\text{m} = \$100$ million.
>
> The last two add to the first. That check shows every extra dollar is accounted for.

> [!question] Step 2: Who lobbies, on which side?

> [!check]- Answer & Why  
> PanelCo, its workers and probably its lending banks will push to renew. Unlike Karsa's car buyers, the 40 installers are few and each pays a lot, so they are likely to **organise against** renewal. "Consumers are always too scattered" is not the rule. The rule is about stake per member and ease of organising.

> [!question] Step 3: Is the exit credible?

> [!check]- Answer & Why  
> **Partly.** Automatic lapse helps, because doing nothing ends support. Organised installers and a published price gap raise $C_{\text{keep}}$. The loan guarantee raises $C_{\text{end}}$: if PanelCo fails, the debt lands on the budget. Help could also return as cheap credit or a tax discount. A stronger design would limit the guarantee, ban substitute support and plan for displaced workers.

---

### First-Principles Mechanism and Misconceptions

#### Why exit is harder than entry

At the start, the firm and its workers may barely exist. Support itself **creates** the group that will defend it: investment sunk in plants, workers with special skills, towns built around suppliers. So $C_{\text{end}}$ tends to grow with time.

Capture does not require bribes. An official may rely on the firm for information, hope to work there later, or have staked a reputation on its success.

#### Misconception 1: "A real market failure guarantees a well-run policy"

> [!question] Predict  
> Suppose building aircraft really would teach engineering skills that spread across the economy. Does that tell you the programme will be run well?

> [!check]- Answer & Why  
> **Refute:** No. The spillover says a gain is *possible*. It says nothing about who picks the project, who checks results or who can stop it. Even granting IPTN's learning benefits, its champion sat on both sides of the desk and some money came from outside the normal budget.
>
> **Repair:** Ask two separate questions. *Is there a problem worth fixing? Will this government, facing these players, fix it and then stop?* Protection creates rent whether or not the firm ever becomes competitive.

#### Misconception 2: "A written sunset clause ensures support ends"

A **sunset clause** is text saying a measure expires on a set date.

> [!question] Predict  
> A tariff has a written end date. Name two ways the support can outlive it.

> [!check]- Answer & Why  
> **Refute:** (1) Move the date. (2) End that tool and replace it with another. Malaysia showed both with its treaty deadline: a two-year delay, then lower import duties paired with excise that favoured Proton. (This was a treaty schedule rather than a domestic sunset law, but the logic is the same.)
>
> **Repair:** A date is a promise. Its credibility depends on the incentives of whoever holds the pen on that date. Track **total support**, not one instrument.

**Boundary conditions.**

- A sunset still helps, especially when lapse is the default and substitutes are blocked.
- Lobbying is not always rent-seeking. Firms can supply useful facts or fight a harmful rule.
- Selling a state firm does not by itself remove rents. If protection stays, the rents can simply move from public to private owners. [carnegieendowment](https://carnegieendowment.org/research/2012/03/modern-industrial-policy-lessons-from-malaysias-auto-industry?lang=en)

---

### Contrasting Cases

| Case | Who holds the stake | What disciplines it | Exit lesson |
| --- | --- | --- | --- |
| Proton | Firm, workers, suppliers, national-pride backers | Trade treaty, budget strain, need for a partner | Support can **change form** and fade slowly |
| IPTN | State firm and a powerful champion | IMF loan conditions in a crisis | Exit can be **sharp** when an outsider holds the money |
| South Korea's export drive (1960s–70s) | Large business groups | Credit widely tied to export results | A test the official can observe makes withdrawal easier, though it does not prevent later rescues |
| **Non-example:** a private noodle shop with no public backing | Its owner | Customers and lenders | It loses money and closes. The budget limit is **hard** |

The lobbying groups listed for Proton and IPTN are what the model predicts from their stakes. The cases above document policy outcomes, not every lobbying effort.

**Also not rent-seeking:** a battery firm spending on a lab to cut its costs. It seeks profit by making something better.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how expecting a rescue can keep a firm uncompetitive, and why this makes exit harder later.

> [!check]- Answer & Why  
> If losses will be covered, the painful work of cutting costs is less urgent and lobbying looks attractive. Costs stay high, so the firm depends more on support. Ending it now means bigger losses and more jobs at risk, so $C_{\text{end}}$ rises. The key link is the *expectation*: the softness acts before any rescue money is paid.

> [!question] 2. Discrimination  
> Label each as rent-seeking, soft budget constraint, or policy capture.  
> (a) A steel firm hires former trade officials to keep an import ban.  
> (b) A state railway overspends, expecting the treasury to cover it.  
> (c) A regulator copies the industry's own draft rules because it shares the industry's aims.

> [!check]- Answer & Why  
> (a) **Rent-seeking:** effort spent keeping a rule-made gain. (b) **Soft budget constraint:** the spending limit bends because rescue is expected. (c) **Policy capture:** the decider now serves the group affected. One asks what the firm *does*, one what it *expects*, and one whom the official *serves*.

> [!question] 3. Novel transfer  
> A city bus company has had its losses covered by the national government for ten years. A new law says "no rescues after 2028." The city has borrowed heavily, the mayor belongs to the national ruling party, and there is an election in 2028. Who will lobby, will the rule hold, and what one change would help most?

> [!check]- Answer & Why  
> **Lobbyists:** city leaders, transport unions, lenders and riders in affected areas. National taxpayers are scattered.
>
> **Prediction:** the rule is likely to bend. Stopping buses in an election year makes $C_{\text{end}}$ high and visible, and past rescues have taught everyone to expect another.
>
> **One strong change:** agree an orderly, pre-set procedure in which lenders take losses and essential routes keep running. That lowers $C_{\text{end}}$, so refusing a bailout becomes believable. A sterner sentence in the law would not. Other changes are fine if you show which cost they shift.

> [!question] 4. Spiral link  
> How is a protected carmaker like the bridge to nowhere? And why can an excise discount or an off-budget fund weaken a spending rule?

> [!check]- Answer & Why  
> Both give **concentrated gains** paid from a **widely shared bill**, so defenders try harder than payers. The bridge spreads its cost across taxpayers, and protection spreads it across buyers. A tax discount or off-budget fund is support that does not appear as ordinary spending. A rule that watches only the visible line can be met on paper while the help continues.

---

### Retention Anchors

**Primitives**

- **Rent:** income above the open-competition level.
- **Rent-seeking:** effort to win or keep that rent.
- **Policy capture:** the decider serves the beneficiary.
- **Soft budget constraint:** rescue is expected, so limits bend.
- **Credible exit:** support really will stop, and people believe it.

**Causal edges**

- Big stake per head and easy organising → stronger lobbying.
- Expected rescue → weaker cost-cutting → deeper dependence.
- Guarantees and dependent jobs → higher $C_{\text{end}}$.
- Automatic lapse, blocked substitutes, outside pressure and survivable failure → more credible exit.

**Refuted**

- ✗ "A real market failure means the policy will be run well." → It only shows a gain is possible.
- ✗ "A sunset date ends support." → Dates can move and tools can be swapped.

**Four questions to carry:** Who holds the rent? Who decides on exit day? What happens if nobody acts? Where else could the support reappear?
