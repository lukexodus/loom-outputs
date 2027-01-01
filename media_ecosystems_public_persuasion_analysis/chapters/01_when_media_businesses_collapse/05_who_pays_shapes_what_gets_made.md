## Who Pays Shapes What Gets Made

### Advance Organizer

You can already work out a newsroom's break-even, the point where revenue just covers cost (ch01.it03). This unit asks what happens next. When one money source collapses and another replaces it, **does the newsroom keep making the same things?**

Take a real collapse. BuzzFeed News published free, supported by advertising and brand partnerships. In April 2023 the company announced it would close the unit because it could not turn a profit. Its chief executive wrote that big platforms would not supply the distribution or money that this kind of free journalism needed. News work moved to HuffPost, which he described as having a loyal audience that relied less on social platforms. [BuzzFeed shutting down news division, laying off 15% of all staff +3](https://www.cbc.ca/lite/story/1.6816698)

Three ideas carry this unit:

| Term | Plain meaning |
| --- | --- |
| **Subscription funding** | Readers pay again and again, for example monthly, to keep getting the work |
| **Patron and state funding** | A few large backers pay. A patron is a wealthy person or a foundation (an organisation that gives money away). State funding is public money, including government advertising purchases |
| **Incentive drift** (this course's label) | The mix of topics and headlines slowly moves toward what pays, even if nobody orders it |

Refresher (ch00.it07): the *state* is the lasting set of public institutions, the *government* is whoever runs it now, and neither is the same as a party.

This unit predicts **what gets made**. It does not predict whether anyone is persuaded by it.

> [!question] Entry Prediction  
> A city newsroom, the invented *Harbor Courier*, can run either a clip of a car stuck in floodwater or a careful explainer of the city's drainage budget. It has the same staff either way.
>
> Which story does it favour if money comes from (a) ads, and (b) subscriptions? Would subscription money ever make it hesitate over a true and important story? Commit to an answer before reading on.

> [!check]- Answer & Why  
> Ads tend to favour the clip, because ad money grows with views. Subscriptions can favour the explainer, because it may give people a reason to keep paying. And yes, subscriptions can cause hesitation: a true story that upsets many paying readers can lose money. The numbers below show how.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the same stories under two money sources

All figures here are invented to show the mechanism.

- **Ads:** each view shows 2 ad impressions at a $3 CPM (price per thousand impressions), so 1,000 views earn $6.
- **Subscriptions:** $5 a month, and a subscriber stays 10 months on average, so one new subscriber is worth $50 and one cancellation loses about $50.

**Worked example, flood clip under ads**

1. Count what the payer buys: 40,000 views × 2 = 80,000 impressions.
2. Turn that into money: 80 thousands × $3 = $240.
3. Subtract the cost of making it: $240 − $60 = **+$180**.
4. Draw the consequence: this story pays, so an editor under pressure has a reason to make more like it.

**Same clip under subscriptions:** it wins 2 new subscribers, so 2 × $50 − $60 = **+$40**. The story and audience are the same, but the payment rule differs, so its value differs.

Now run four stories through both rules. The last two are the *same audit* of a badly handled city contract. Only the side it embarrasses changes.

| Story | Cost | Views | Subscribers gained / lost | Result with ads | Result with subscriptions |
| --- | --- | --- | --- | --- | --- |
| Flood clip | $60 | 40,000 | 2 / 0 | **+$180** | +$40 |
| Budget explainer | $300 | 5,000 | 15 / 0 | −$270 | **+$450** |
| Audit hurting the side most subscribers **oppose** | $500 | 20,000 | 20 / 0 | −$380 | **+$500** |
| Same audit hurting the side most subscribers **back** | $500 | 20,000 | 3 / 19 | −$380 | **−$1,300** |

Compare the last two rows. In this model ads do not care which side is embarrassed, because the views are equal. Subscriptions care a great deal: (3 − 19) × $50 − $500 = −$1,300.

Two simplifications matter. Real newsrooms cannot trace each subscriber to one story exactly. A losing story can still run, paid for by winners in a cross-subsidy bundle, but it has to be defended.

#### Concrete: when a few backers pay

**Patron.** A foundation gives the *Courier* $52,000 a year for health reporting. A health story now arrives already paid for. A drainage story must find its own money. No one banned drainage stories, but they became relatively expensive.

**State.** The city government buys $100,000 of ads a year. The editor guesses that a story on the mayor's office raises the chance of losing those ads by 5 percentage points. Averaged over many such gambles, that risk costs 0.05 × $100,000 = **$5,000**. A story that costs $500 to report now *feels* like it costs $5,500. No phone call was needed.

> [!question] Faded Example: your turn  
> The city buys $60,000 of ads a year. The chance it drops them is normally 10\%, but 18\% if a certain story runs. Reporting the story costs $500.
>
> 1. What is the change in percentage points?
> 2. What is the story's effective cost?
> 3. Redo it if the city buys only $6,000. What changes?

> [!check]- Answer & Why
>
> 1. 18 − 10 = **8 percentage points**.
> 2. 0.08 × $60,000 = $4,800 of risk, plus $500 = **$5,300**.
> 3. 0.08 × $6,000 = $480, plus $500 = **$980**.
>
> *Why:* the political content is identical. The pull shrank because less money rides on one backer. Concentration matters, not just the backer's identity.

#### Representational: four funders, one event

Event: the council approves $2 million for drainage. **[Inference]** These are predicted tendencies from the mechanism, not laws, and the headlines are invented.

| Money source | Who can stop paying | Topics likely to grow | Likely headline | Work at risk |
| --- | --- | --- | --- | --- |
| Ads | Advertisers, especially if views fall | Cheap, fast, broad appeal | "Will Your Street Flood Again? The $2M Question" | Slow, costly reporting |
| Subscriptions | Readers | What loyal payers care about | "What the Drainage Vote Means for Your Neighbourhood" | News that payers dislike; concerns of non-payers |
| Foundation | A few grant makers | Funded themes | "Is the Drainage Plan Ready for Heavier Rain?" | Topics outside the grant |
| City money | Officials who control spending | Official programmes and announcements | "Council Approves $2 Million to Fight Flooding" | Scrutiny of the officials |

None of these headlines has to be false. Drift can work entirely through selection and emphasis.

```mermaid
flowchart LR
    P["Payer renews or stops"] --> L["Newsroom learns what protects the money"]
    L --> A["Assigning: what gets a reporter"]
    L --> R["Repeating: which angles return"]
    L --> V["Avoiding: what feels too risky"]
    A --> M["Mix of topics and headlines"]
    R --> M
    V --> M
    M -->|"reinforcing loop, with delay"| P
    M -->|"drifts too far"| T["Readers or staff lose trust"]
    T -.->|"balancing loop"| L
```

#### Abstract: the rule

> **Money rewards what makes the payer pay again. Over time the mix drifts that way through assigning, repeating and avoiding.**

To diagnose any outlet, ask four questions:

1. Who can stop paying?
2. What would make them stop, or pay more?
3. Which topics and headlines move that decision?
4. What pushes back?

### First-Principles Mechanism & Misconceptions

#### Why no order is needed

A newsroom has limited money and reporter time, so every story chosen is another not made. Stories that bring money are easier to repeat. Staff can also anticipate what would anger a backer and quietly pick something else. Each decision can look reasonable on its own while the total mix moves.

Money changes can show up in content. Angelucci and Cagé (2019) studied French newspapers after television began carrying ads, which hit national papers harder than local ones. Comparing the two groups, they found a decrease in journalism-heavy content and in subscription prices. [aeaweb](https://www.aeaweb.org/doi/10.1257/mic.20170306)

#### Misconception 1: "Subscriptions exert no pull on content"

> [!question] Predict  
> Across many newspapers, which do you expect to track political slant (which side's wording the paper resembles) more closely: the owner's identity or the readers' politics?

> [!check]- Answer & Why  
> **Refute:** Gentzkow and Shapiro (2010) studied U.S. daily newspapers. Reader preferences accounted for roughly 20 percent of the variation in slant, while the owner's identity explained far less. Readers showed a preference for like-minded news.  
> [econometricsociety](https://www.econometricsociety.org/publications/econometrica/2010/01/01/what-drives-media-slant-evidence-us-daily-newspapers)  
> **Limit:** these were not subscription-only businesses. **[Inference]** The study shows audience demand pulling on content; it does not isolate the effect of subscription fees.
>
> **Repair:** subscriptions reduce the need to please advertisers, but they do not remove the need to please a payer. The reader becomes that payer.

#### Misconception 2: "A funder matters only if it dictates stories"

> [!question] Predict  
> If a government buys more ads in a newspaper but gives no visible instruction, would you expect corruption coverage to stay the same?

> [!check]- Answer & Why  
> **Refute, state money:** Di Tella and Franceschelli (2011) studied four main Argentine newspapers from 1998 to 2007. A typical-sized rise in monthly government advertising (one standard deviation) went with 0.23 fewer front pages per month on government corruption scandals. This is an association with statistical controls, not random assignment, and it does not show what was said in private.  
> [numeroteca](https://numeroteca.org/doc/government-advertising-and-media-coverate-of-corruption-scandals/)[econpapers.repec.org](https://econpapers.repec.org/RePEc:aea:aejapp:v:3:y:2011:i:4:p:119-51)  
> **Refute, foundation money:** Scott, Bunce and Wright (2019) interviewed foundations and the journalists they fund in international non-profit news. They concluded that funding encouraged longer, off-agenda coverage of topics broadly matching major foundations' priorities. "Off-agenda" means away from the day's main news.  
> [tandfonline](https://www.tandfonline.com/doi/full/10.1080/1461670X.2018.1556321)  
> **Repair:** a funder can matter by changing which work is affordable, repeated or avoided.

#### Boundaries of the model

- **It predicts direction, not size.** Reuter and Zitzewitz (2006) found fund recommendations tracked past advertising in three personal finance publications but not in two national newspapers. The pull is not equally strong everywhere. [econpapers.repec.org](https://econpapers.repec.org/RePEc:oup:qjecon:v:121:y:2006:i:1:p:197-227.)
- **Brakes exist.** Reputation, staff rules separating sales from reporting, legal protection and several unrelated payers can all slow drift.
- **State funding is not one thing.** **[Inference]** Money fixed for several years with legal protection should pull less than purchases officials can cancel at will.
- **Production is not persuasion.** A funder can pay for a thousand stories without changing what any reader concludes.

### Contrasting Cases

|  | Ad money shrinks | Government buys ads | Hidden foreign state money (alleged) | **Non-example** |
| --- | --- | --- | --- | --- |
| Case | French national papers after TV ads | Argentina study | Tenet Media, 2024 | Flood stories triple during a flood |
| What changed | Less money for costly work | More money at officials' discretion | A concealed backer | The event, not the money |
| Diagnostic clue | Content mix shifts against a comparison group | Less scrutiny as purchases rise | Stated and real funder differ | Coverage falls back as the event passes |

**The hidden-funder case.** In September 2024 U.S. prosecutors alleged that two employees of RT, a Russian state broadcaster, sent nearly $10 million to a U.S. media company without disclosing its foreign origin. News reports identified the company as Tenet Media. The indictment (a formal charge, not a conviction) also alleged that many videos were edited, posted and directed by one of the employees, so this is not pure drift. At least one commentator said publicly that he and others were victims of the scheme. **[Unverified]** I have not checked the case's current status. [An unsealed indictment accused Russian RT employees of working to promote Russian-government narratives via a U.S. company Tenet Media. Here's what we know about Tenet Media's six content creators. +2](https://politifact.com/article/2024/sep/16/the-doj-says-a-us-media-company-promoted-russian-i/)

The lesson: question 1, "who can stop paying?", fails if you accept the visible answer without evidence.

The non-example guards against a confounder. A change in coverage is not proof of drift. An owner deleting one story is also different: that is a direct command, even though it is still influence.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Name three routes by which content drifts without an order. Then explain why the two audits had equal value under ads but unequal value under subscriptions.

> [!check]- Answer & Why  
> The routes are **assigning, repeating and avoiding**. Ads paid per impression, and both audits drew equal views. Subscriptions depended on who joined and who cancelled, which changed with the side embarrassed. *The payment rule decides which differences between stories turn into money.*

> [!question] 2. Discrimination  
> Which is the best candidate for incentive drift?
>
> - (a) A donor tells an editor to remove a paragraph.
> - (b) During a year on an education grant, education rises from 10% to 30% of stories without instructions.
> - (c) Political stories double in election week.

> [!check]- Answer & Why  
> **(b).** The rise is 20 percentage points, and it follows the money. (a) is a direct command. (c) has an obvious event behind it. To strengthen (b), compare with a similar newsroom without the grant, to check whether education news grew everywhere.

> [!question] 3. Novel transfer  
> Another country's tourism ministry gives a food-and-travel video channel a large yearly sponsorship, renewed each December. It never reviews scripts. Predict the drift, state one limit of your prediction, and name a test.

> [!check]- Answer & Why  
> **Drift:** likely more videos about that country, warmer headlines, and fewer topics that would embarrass the ministry. Renewal is the pressure point, so script review is unnecessary.
>
> **Limit:** this does not show that any video is false, that the creator intends to mislead, or that viewers are persuaded.
>
> **Test:** compare the topic mix before and after sponsorship against similar unsponsored channels. A larger shift in the sponsored channel supports drift, though channels that attract sponsors may already differ.

> [!question] 4. Spiral link (ch00.it02, Follow the Incentive)  
> A newsroom moves from ads to subscriptions and reaches break-even. Has it escaped incentives?

> [!check]- Answer & Why  
> **No.** Break-even shows that revenue covers cost, not that content is free from pressure. Follow the incentive to the new decision: readers renewing. The rewarded mix has changed, and it can reinforce itself if new stories attract more readers who want the same thing.

### Retention Anchors

**Primitives**

- Subscription funding: readers pay repeatedly.
- Patron and state funding: a few backers or public bodies pay.
- Incentive drift: the mix moves toward what pays.

**Causal edges**

- Payment rule → which stories count as winners.
- Winners → assigning, repeating and avoiding → content mix.
- More money riding on one payer → more pressure, other things equal.
- Brakes → slower or weaker drift.

**Refuted**

- ✗ "Subscriptions exert no pull." ✓ Readers are payers too.
- ✗ "No order means no influence." ✓ The mix can move without one.
- ✗ "Knowing the funder shows the audience was persuaded." ✓ It helps predict what gets made.
