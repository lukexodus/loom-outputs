## Diagnose a Squeeze: Answers Without Clicks

### Advance Organizer

**Where you are:** this unit closes in on a live collapse risk. You have seen money leave a newspaper (classifieds) and visitors leave a website (a feed change). Now the material stays in use while the visit disappears.

**Two refreshers:**

- **LittleThings (ch01.it04):** a site that depended on Facebook for visitors lost them when Facebook changed what its feed showed.
- **Who pays (ch01.it05):** each funding source rewards making certain kinds of work.

**Problem solved:** when someone says "AI summaries are killing publishers", you can say what changed, which money is hit, and who is most at risk.

**Words you need first:**

| Term | Plain meaning |
| --- | --- |
| Publisher | An outlet that puts out articles or pages |
| AI summary | A machine-written answer placed above the search links (Google calls its version an AI Overview) |
| Organic link | An unpaid search result, not an ad |
| Affiliate commission | A cut the outlet earns when a reader buys through its link |

> [!question] Entry Prediction  
> A recipe site is the top result for "how long to boil an egg". Its page does not change. Google adds an AI summary above it that answers the question.
>
> 1. What happens to the site's visits?
> 2. Which money is hit first: advertising or subscriptions?
> 3. Did the page get worse?
>
> Write down one answer for each before opening the block.

> [!check]- Answer & Why
>
> 1. **Visits are likely to fall**, because some people now have what they came for before clicking.
> 2. **Advertising first.** Ad money is counted per visit. A subscriber who has already paid keeps paying for now.
> 3. **No.** The page is identical. What changed is whether a visit is needed to get the answer.

### Concrete-to-Abstract Model

#### Concrete: one egg, two routes

Before, you search, pick a link, and land on the recipe page. The page shows ads, so the outlet earns money.

After, you search and read "about 9 to 12 minutes for hard-boiled" at the top. You close the tab. The information may have come partly from that recipe page, but the page got no visit.

That is a **zero-click answer**: the search page satisfies the question, so no outside link is clicked.

#### What the evidence shows

**[Confirmed] Comparison study.** Pew tracked the browsing of US adults in March 2025. With an AI summary, users clicked a regular result in 8% of visits, against 15% without one. Links inside the summary were clicked in about 1% of visits. [adasthra](https://www.adasthra.com/blog-google-ai-summaries-clicks.html)

The gap is 7 percentage points. Relative to 15%, it is close to half.

Pew did not use random assignment. Searches that trigger summaries may differ from other searches, for example by being more question-like. That is a possible **confounder**.

**[Confirmed, working paper] Experiment.** Researchers Agarwal and Sen randomly assigned 1,065 participants to see or not see AI Overviews. Organic clicks to outside sites fell 39.8% when an Overview appeared. Random assignment gives a fair **counterfactual**: what would have happened without the summary. [seomadman](https://seomadman.com/research/ai-overview-ctr-field-experiment)

An earlier draft of the same study found that searches with no click rose from 54% to 72% when Overviews were shown. Notice the 54%. Many searches ended without a click **even without a summary**. AI made an existing pattern bigger. [searchenginejournal](https://www.searchenginejournal.com/ai-overviews-cut-organic-clicks-38-field-study-finds/573145/)

#### Representational: what changed in the route

```mermaid
flowchart TB
    subgraph BEFORE["Before: the visit carries the money"]
        R1["Reader searches"] --> S1["Results page: links"]
        S1 -->|click| P1["Publisher page"]
        P1 --> M1["Ads, affiliate sales, sign-ups"]
    end
    subgraph AFTER["After: the material travels, the visit may not"]
        P2["Publisher page"] -->|supplies material| A2["AI summary on results page"]
        R2["Reader searches"] --> A2
        A2 -->|most stop or search again| Z2["Zero-click answer"]
        A2 -.->|fewer click| P3["Publisher visit"]
        P3 --> M2["Less per-visit money"]
    end
```

This is **disintermediation**: a link in the chain gets bypassed. The word usually means cutting out a middleman. Here the thing bypassed is the publisher's own page, which is where the publisher gets paid.

It is often partial. Some readers still click through.

#### Compare the three squeezes

| Case | What moved | What was hit first | What stayed |
| --- | --- | --- | --- |
| Classifieds (unbundling) | Ad buyers went elsewhere | Classified ad money | News still had to be paid for |
| LittleThings (feed change) | The platform sent fewer people | Per-visit ad money | The site's pages |
| AI summaries | The answer moved onto the search page | Ad and affiliate money | The publisher's material, still in use |

#### Abstract: the invariant

$$
\text{search visits} = \text{searches that show you} \times \text{share that click you}
$$

> **Money tied to a visit shrinks when the visit is no longer needed, even if the work is still used.**

This formula also explains a public dispute. In February 2026 Google told the UK competition regulator that total organic click volume from Search to publishers had not materially changed. That is a claim about a **count**. The studies above measure a **rate**. [ppc](https://ppc.land/google-pulls-cloud-post-saying-far-fewer-people-click-through-to-sources/)

Invented numbers show how the two can differ:

|  | Searches | Click rate | Clicks |
| --- | --- | --- | --- |
| Before | 1,000 | 15 in 100 | 150 |
| After | 2,000 | 8 in 100 | 160 |

The total rose while the rate nearly halved. A total across all publishers also cannot tell you what happened to **one** of them. **[Unverified]** Google's total cannot be checked from the sources used here.

### Worked → Faded Practice + Misconception Repair

A **business-model stress test** means deliberately damaging one input and recalculating whether the outlet still covers its costs. It asks "what if?" and is not a forecast.

The steps:

1. List each revenue line and what it is paid for.
2. Find which visits come from search.
3. Cut those visits by a chosen amount.
4. Recalculate revenue and profit.
5. Check for delayed damage.

#### Worked example: a how-to site

*All outlet figures below are invented for practice.*

Each month the site gets 1,000,000 page views: 700,000 from search and 300,000 from its newsletter and direct visits. Each 1,000 views earns $10 in ads and $4 in affiliate commissions. Monthly costs are fixed at $11,200.

We test a 40% loss of search visits. That is close to a real figure: Chartbeat, a traffic-measurement firm, found Google search referrals to publishers fell 40.2% between July 2025 and July 2026. That drop covers all causes, so treat it as a test size and **not** as the effect of AI alone. [technology](https://www.technology.org/2026/10/20/ai-search-publisher-traffic-google-chartbeat-data/)

| Step | Calculation | Why |
| --- | --- | --- |
| Revenue before | 1,000 thousands × $14 = $14,000 | Both lines are paid per view |
| Profit before | $14,000 − $11,200 = $2,800 | The starting cushion |
| Views lost | 700,000 × 40 ÷ 100 = 280,000 | Only search visits take the hit |
| Views after | 1,000,000 − 280,000 = 720,000 | Owned visits stay in this test |
| Revenue after | 720 × $14 = $10,080 | Fewer views, less money |
| Profit after | $10,080 − $11,200 = **−$1,120** | Costs did not fall |
| Break-even views | $11,200 ÷ $14 × 1,000 = 800,000 | The site is now 80,000 short |

**Diagnosis:** revenue fell 28%, but a profit became a loss. As in your break-even unit, fixed costs stay put when revenue drops.

#### Faded step: a local news site

The site gets 500,000 views a month, 100,000 of them from search. Ads earn $10 per 1,000 views. It has 1,000 subscribers paying $8 each. Fixed costs are $11,000.

> [!question] Your turn
>
> 1. Find profit now.
> 2. Find profit after a 40% loss of search visits, holding subscribers unchanged.
> 3. Each month 50 subscribers cancel and 50 join. Of those who join, 20 first found the site through search. If that 20 also falls by 40%, what happens over 12 months?

> [!check]- Answer & Why
>
> 1. Ads: 500 × $10 = $5,000. Subscriptions: 1,000 × $8 = $8,000. Profit: $13,000 − $11,000 = **$2,000**.
> 2. Views lost: 40,000. Ads: 460 × $10 = $4,600. Profit: $12,600 − $11,000 = **$1,600**. The hit is small because search supplies few visits and subscriptions do not depend on each view.
> 3. Search sign-ups fall from 20 to 12, so 42 join while 50 cancel. That is a net loss of 8 a month, or **96 subscribers in a year**. Monthly revenue drops by a further 96 × $8 = $768, leaving profit of **$832**.
>
> **Why:** subscribers are a **stock**, with joiners flowing in and cancellations flowing out. Cutting the inflow does its damage after a **delay**. A one-month test would miss most of it.

#### Repair: "Falling traffic means the journalism got worse"

This is tempting because readers do leave bad outlets. But a fall in traffic alone cannot tell you why it fell.

- In the experiment, the difference between groups was whether the Overview was shown, not the quality of the websites. Clicks still fell.
- The page that gives a short, correct answer may be the **easiest** to summarize. Accuracy does not protect the visit.
- Size matters too. Chartbeat data showed that over two years search referrals fell 60% for small publishers and 22% for large ones. This covers all search losses and does not isolate AI or quality. [searchenginejournal](https://www.searchenginejournal.com/search-referral-traffic-down-60-for-small-publishers-data-shows/569959/)
- Search is changing for several reasons. The Reuters Institute, a journalism research center, says it is not clear how much of the decline is down to AI Overviews. [wpengine](https://wpengine.com/blog/ai-overviews-impacting-publishers/)

The better question is: **can a few lines on the results page replace the visit?** Google's head of Search made a related point in December 2026, saying the pages under most pressure were "the millionth page on how to tie a tie". That is her view, not a measurement. [ppc](https://ppc.land/google-pulls-cloud-post-saying-far-fewer-people-click-through-to-sources/)

#### Who is most at risk

**[Inference]** Risk is highest when these stack up:

| Question | Higher risk | Lower risk |
| --- | --- | --- |
| Where do visits come from? | Mostly search | Direct, newsletter, app |
| Can a summary replace the page? | Quick facts, simple how-tos | Original reporting, testing, a distinct voice |
| What pays? | Per-visit ads and affiliate | Subscriptions, grants, flat fees |
| How thin is the cushion? | Costs close to revenue | Reserves or several revenue lines |

A flat fee here includes **licensing**: a tech company paying to use a publisher's material. It does not shrink with each lost click, but an outlet has to be able to get such a deal.

The incentive may drift as well. **[Inference]** Outlets may move effort toward work that a summary cannot replace, and quick public-service answers may get less attention.

#### Where things stand on 1 January 2027

- **Opting out:** after an order from the UK regulator, Google says that since August 31, 2026 every site can use a setting that removes it from AI Overviews and AI Mode while keeping it in regular results. It gives up any clicks from those AI features. **[Inference]** It also does not stop a summary built from other sites from answering the reader. [bisibility](https://bisibility.com/blog/people-inc-traffic-and-session-revenue)
- **US court:** a judge dismissed Penske Media's antitrust suit, finding it had not pleaded any actual agreement that Google would supply a set amount of traffic. The ruling did not establish that publishers were unharmed. [ppc](https://ppc.land/google-pulls-cloud-post-saying-far-fewer-people-click-through-to-sources/)
- **European Union:** the European Commission opened an antitrust probe into AI Overviews in December 2025. No outcome is reported in the sources used here. [tapestry](https://tapestry.news/culture/google-ai-overviews-suits-dismissed/)

> [!info]- Sources
>
> - [Pew Research Center, July 2025](https://www.pewresearch.org/short-reads/2025/07/22/google-users-are-less-likely-to-click-on-links-when-an-ai-summary-appears-in-the-results/)
> - [Agarwal and Sen experiment, summary of the paper](https://seomadman.com/research/ai-overview-ctr-field-experiment) and [earlier draft coverage](https://www.searchenginejournal.com/ai-overviews-cut-organic-clicks-38-field-study-finds/573145/)
> - [Chartbeat 2025–26 figures](https://www.technology.org/2026/10/20/ai-search-publisher-traffic-google-chartbeat-data/) and [by publisher size](https://www.searchenginejournal.com/search-referral-traffic-down-60-for-small-publishers-data-shows/569959/)
> - [Reuters Institute caveat, as summarized](https://wpengine.com/blog/ai-overviews-impacting-publishers/)
> - [Google's statements and the Penske ruling](https://ppc.land/google-pulls-cloud-post-saying-far-fewer-people-click-through-to-sources/)
> - [Opt-out setting](https://bisibility.com/blog/people-inc-traffic-and-session-revenue) and [EU probe](https://tapestry.news/culture/google-ai-overviews-suits-dismissed/)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the dispute  
> A publisher says, "My search visits fell 30%." A search company says, "Total clicks to publishers are stable." In three or four sentences, explain how both could be true, and say what evidence would show whether AI summaries caused the publisher's loss.

> [!check]- Answer & Why  
> Both can be true because one is about a single site and the other about the total. Clicks can move between sites, or more searches can offset a lower click rate.
>
> To test the cause, you want a **comparison group**: similar searches with and without summaries, ideally by random assignment. The publisher could also check whether losses are concentrated on searches that now show summaries. That second check is weaker, because those searches may differ in other ways.

> [!question] 2. New cases  
> Rank these from most to least at risk. Name the revenue line hit in each.
>
> - **X:** a unit-conversion and word-definition site. 80 in 100 visits come from search. Paid by ads.
> - **Y:** an investigative newsroom. 15 in 100 visits come from search. Paid by members and grants.
> - **Z:** a site that tests phones by hand. 60 in 100 visits come from search. Paid by affiliate commissions.

> [!check]- Answer & Why  
> **X > Z > Y.**
>
> - **X:** ad money is hit. It depends heavily on search, a short answer can replace its pages, and it is paid per visit.
> - **Z:** affiliate money is hit. It depends on search and on visits, but original testing is harder to replace. A reader who only wants "which phone won" may still stop at the summary.
> - **Y:** the delayed hit is to new members, if search is how some first find it. Few visits come from search, and grants are not paid per click.
>
> **What could change the ranking:** costs and reserves are not given. A Z with no spare cash could fail before an X with very low costs. "Most at risk of losing visits" and "most at risk of closing" are different questions.

### Retention Anchors

**Core primitives**

- **Zero-click answer:** the search page satisfies the question, so no outside link is clicked.
- **Disintermediation:** the route bypasses a link, here the publisher's page.
- **Business-model stress test:** damage one input, then recheck each revenue line against costs.

**Causal edges**

- Summary answers the question → fewer clicks → fewer visits → less ad and affiliate money.
- Fewer search visits → fewer new subscribers → smaller subscriber stock later.
- Fixed costs + falling revenue → profit falls faster than revenue, in percentage terms.

**Boundary conditions**

- Zero-click searches existed before AI summaries.
- A fall in total search traffic is not all caused by AI.
- A stable total click count can hide a falling click rate and losses at individual sites.
- Falling traffic alone says nothing about quality.

**Diagnostic line to reuse:** *What changed in the route? What was paid per visit? How much came through that route? What arrives late?*
