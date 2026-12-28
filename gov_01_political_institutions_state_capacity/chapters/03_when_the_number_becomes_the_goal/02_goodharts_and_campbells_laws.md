## Goodhart's and Campbell's Laws

### Advance Organizer

**Where this fits:** *The Rat-Tail Bounty* gave you one case where a number went wrong. This unit gives the general rule behind it. The next unit sorts the specific ways it happens.

**The problem it solves:** a report says a target number went up. Should you believe that the thing you care about also got better?

| You already have | This unit adds |
| --- | --- |
| **Proxy measure:** a number standing in for a goal | Why a proxy can work well and then stop working |
| **Gaming:** moving the number without moving the goal | What pushes people toward it |
| **Perverse incentive:** a reward that works against its own purpose | Two named laws that generalize it |

> [!question] Entry Prediction  
> A city has weighed its collected garbage for a year, only to plan truck schedules. Weeks with more tonnes were also weeks with cleaner streets.
>
> Now the council says the hauling contract is renewed **only if tonnage rises**. The truck scale is accurate to the kilogram, and nobody fakes a reading.
>
> Tonnage then rises 20%. Are the streets (a) about 20% cleaner, (b) unchanged, or (c) impossible to judge from tonnage, and possibly dirtier? Write your choice and one reason.

> [!check]- Answer & Why  
> **(c).** The old match between tonnes and cleanliness came from how crews behaved when nothing depended on tonnes. The contract rule changes that behavior. Streets might be cleaner, the same, or dirtier, and tonnage alone no longer tells you which.

---

### Intuition to Formalism

#### Concrete: the weighed garbage (invented numbers)

| Weekly reading | Before the rule | After the rule |
| --- | --- | --- |
| Tonnes weighed | 100 | 120 |
| Clean streets, out of 100 checked | 90 | 65 |

**Worked example, step by step**

1. **Name the goal.** Residents want clean streets.
2. **Name the number.** Tonnes weighed is the proxy.
3. **Ask why it tracked before.** Crews drove their usual routes. No one chose stops by weight, so more litter picked up meant more tonnes.
4. **Ask what changed.** Jobs and a contract now depend on the number.
5. **Find the cheaper route.** Wet market waste and rubble are heavy. Plastic wrappers in narrow alleys are light and slow to collect. A supervisor who wants to keep the crew employed sends trucks to the market and building sites more often.
6. **Read the result.** Tonnes rose from 100 to 120 (up 20%). Clean streets fell from 90% to 65% (down 25 percentage points). Every tonne was real.

**Check the story before believing it.** The *counterfactual question* is: what would the streets look like without the rule? A *rival explanation* is that a fiesta or storm left more waste everywhere. Route logs help separate the two. Trucks shifting toward heavy loads supports the incentive story.

#### Representational: two routes into one number

```mermaid
flowchart TD
    H["High stakes: contract depends on tonnes"]
    W["Real work: clear litter everywhere"]
    S["Shortcut: chase heavy loads"]
    N["Number: tonnes weighed"]
    G["Goal: clean streets"]
    H -->|rewards any route to| N
    H -->|favors the cheaper route| S
    W -->|raises| N
    W -->|improves| G
    S -->|raises| N
    S -.->|does little for| G
```

The number cannot tell you which route fed it. A tonne from the shortcut looks the same on the scale as a tonne from real work.

#### Abstract: the rule and its names

**High-stakes pressure** means that consequences people care about hang on a number: a job, a budget, a contract, a promotion, or a public ranking.

**Goodhart's Law** began in economics. Charles Goodhart stated it at a 1975 conference on money policy. He observed that a statistical pattern would "tend to collapse once pressure is placed upon it" for control purposes. The popular wording is Marilyn Strathern's later version: "When a measure becomes a target, it ceases to be a good measure." [lelibellio.polytechnique.fr](https://lelibellio.polytechnique.fr/uploads/volume9_num4/articles/goodharts_law.pdf)[Wikipedia](https://www.wikipedia.org/wiki/Goodhart%27s_law)

**Campbell's Law** comes from the social scientist Donald Campbell, in a paper first circulated in 1976. In plain words, the more a number is used to make social decisions, the more pressure there is to distort it. That pressure can also "corrupt the social processes it is intended to monitor." [journals.sagepub.com](https://journals.sagepub.com/doi/10.1177/1098214010371972)

|  | Goodhart | Campbell |
| --- | --- | --- |
| Original setting | Economic policy | Evaluating social programs |
| What breaks | The **link** between the number and what it predicted | The number **and the work itself** |
| In the garbage case | Tonnes stop indicating cleanliness | Crews also reorganize their routes around weight |

Here "corrupt" means *spoil or bend out of shape*. It does not have to involve bribes or lies.

**Working rule** [Inference: a teaching synthesis, not the wording of either law]. Expect drift when all three are present:

$$
\text{gap between number and goal} + \text{high stakes} + \text{someone able to use the gap} \Rightarrow \text{risk of drift}
$$

#### Faded example: your turn on the last steps (invented numbers)

A city hotline wants residents' problems **solved** (step 1). It tracks **calls closed per day** (step 2). When clerks were not judged on it, a closed call usually meant a solved problem (step 3).

> [!question] Complete steps 4 to 6  
> Management now renews clerks' contracts based on calls closed. Closed calls go from 40 to 60 per day. The share actually solved goes from 90% to 50%.
>
> (4) What changed? (5) What is a cheaper route to the number? (6) Work out how many problems were solved before and after.

> [!check]- Answer & Why  
> **(4)** High-stakes pressure: clerks' jobs now depend on the count.
>
> **(5)** Keep calls short, give a quick general answer, and close. An unsolved resident may call again, which adds another call to close.
>
> **(6)** Before: 90% of 40 is **36** solved. After: 50% of 60 is **30** solved. Closed calls rose 50% while solved problems fell by 6. The count now includes activity that does not serve the goal.

---

### First-Principles Mechanism & Misconceptions

#### Why the link breaks

1. A proxy is **not the goal itself**. Other things can move it too.
2. While people only observe it, they have little reason to seek out those other things. The proxy follows reality reasonably well.
3. Stakes give people a reason to **search** for whatever moves the number at least cost.
4. Some of what they find moves the number but not the goal.
5. A route that works can be copied. It may become an *informal norm* ("this is how we hit target here").
6. The old pattern was measured *before* this behavior existed, so it need not hold *after*.

This is the **causal mechanism**: the stakes change behavior, and the changed behavior changes what the number means.

#### Boundary conditions

- **"Tends to" is not "must".** Drift is smaller when the only practical way to move the number is to do the real work, or when little depends on it.
- **A rising target number can still contain real progress.** The question is how much.
- **A moving number is not automatically a gamed one.** Reality itself may have changed.

#### A real case with a mixed answer: Texas school tests

Texas attached high stakes to its state test, called TAAS. Students had to pass it to graduate, and scores affected staff evaluations and sometimes pay. Scores rose dramatically. [rand](https://www.rand.org/pubs/issue_papers/IP202/index.html)

RAND researchers compared those gains with a national test, NAEP, which was not under the same pressure to raise scores. Texas did improve on fourth-grade NAEP math more than the country as a whole, but by less than on TAAS, and the edge did not appear in eighth-grade math. Many schools were also spending much class time on preparation specific to TAAS. [rand](https://www.rand.org/pubs/issue_papers/IP202.html)[doaj](https://doaj.org/article/f48647bd01d143ed9cf2c566b1f2a65c)

The size of the problem was disputed. Another RAND study, led by David Grissmer, found Texas among the strongest gainers on NAEP from 1990 to 1996. A careful reading is that some learning may well be real, while the state test likely overstated it. [edweek](https://www.edweek.org/ew/articles/2000/11/01/09rand.h20.html)

#### Misconception 1: "A precise enough metric cannot be gamed"

> [!question] Predict  
> The city buys a scale accurate to one gram. Does the drift stop?

> [!check]- Answer & Why  
> **Refute:** No. The old scale was never the problem. A gram-accurate scale measures the weight of rubble very precisely, and rubble still does not clean an alley.
>
> **Repair:** Ask two separate questions. *Is the number measured accurately?* *Can it move without the goal moving?* Precision answers only the first.

#### Misconception 2: "Only dishonest people game numbers"

> [!question] Predict  
> A school system judges school heads and teachers partly on how many students pass and how few drop out. Would honest teachers be unaffected?

> [!check]- Answer & Why  
> **Refute:** No. In its January 2026 final report, the Philippines' Second Congressional Commission on Education (EDCOM 2) found that teachers were under heavy pressure to pass unready students, because promotion and dropout rates were tied to performance evaluations. One lawmaker on the commission recounted a teacher who did not want to pass them but felt pressured to.  
> [rappler](https://www.rappler.com/philippines/mass-promotion-students-edcom-2-report-january-2026/)[philstarlife](https://philstarlife.com/news-and-views/483260-edcom-2-seeks-end-mass-promotion)  
> **Repair:** Look at what the rule rewards, not only at people's character. Cheating does happen, but drift does not require it.

**Keep the causes in proportion.** Stakes were not the only factor. The commission also pointed to grade transmutation, a table that converts raw scores upward; for example, a raw 60 becomes a passing 75. Coverage of the report also noted wider social and household pressures. [EDCOM II releases "Turning Point" report: Unveils 10-Year national roadmap to reverse education crisis - EDCOM 2 +2](https://edcom2.gov.ph/edcom-ii-releases-turning-point-report-unveils-10-year-national-roadmap-to-reverse-education-crisis/)

The Education Secretary said there was no formal mass-promotion policy. He later agreed that the rules taken together effectively amounted to one, and said such policies would be phased out. [Unverified] I have not checked how far that phase-out has gone since February 2026. [manilastandard](https://manilastandard.net/news/314700144/no-more-mass-promotionsangara.html)

---

### Contrasting Cases

| Case | Goal | Number | High stakes? | Verdict |
| --- | --- | --- | --- | --- |
| **A.** UK money targets, 1970s | Steer incomes and prices | A count of money in the economy | Yes, government policy aimed at it | **Goodhart drift** |
| **B.** School promotion rate | Students learn | Share moved up a grade | Yes, evaluations | **Goodhart and Campbell** |
| **C.** Scale used only for truck planning | Plan capacity | Tonnes | No | **Non-example:** nothing pushes on it |
| **D.** Attendance falls after a typhoon; school head is rated on it | Students in class | Attendance | Yes | **Non-example:** the number fell because reality fell |

**What A adds.** Goodhart reported that governments picked the money measure that had seemed most stably related to total income and therefore inflation, and that such relationships then broke down. Do not picture a villain here. Ordinary economic behavior can change once policy starts pushing on a number. [lelibellio.polytechnique.fr](https://lelibellio.polytechnique.fr/uploads/volume9_num4/articles/goodharts_law.pdf)

**What D adds.** High stakes alone do not prove drift. You need evidence that the number and the goal have **come apart**.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain in three or four sentences why a number that tracked reality while merely observed can drift once budgets depend on it.

> [!check]- Answer & Why  
> A good answer has four links: (i) the number is only a proxy, so things other than the goal can move it; (ii) while it is merely observed, few people seek out those things; (iii) stakes make people search for the cheapest way to move it; (iv) some of those ways do not serve the goal, so the old pattern weakens. If your answer says only "people cheat," it misses (i) and fails for the honest garbage supervisor.

> [!question] 2. Discrimination  
> Which of these shows Goodhart drift?
>
> (a) A health office tallies dengue cases to plan supplies, and the tally rises in the rainy season.
>
> (b) Barangay funding depends on the number of safety seminars held. Seminars triple, mostly as ten-minute talks, and residents' safety knowledge is unchanged.
>
> (c) A collector's bonus depends on taxes collected. Collections drop after a large local employer closes.

> [!check]- Answer & Why  
> **Only (b).** Stakes are attached, there is a cheap route (very short talks), and the number has separated from the goal.
>
> **(a)** has no stated high stakes, and the rise plausibly reflects real illness.
>
> **(c)** has high stakes, but a real change in the economy explains the drop. Stakes create risk; they are not proof.

> [!question] 3. Novel transfer  
> A reform ties a public hospital's budget to **shortening the average patient stay**. The aim is to free beds by treating people efficiently. Within a year, stays are much shorter.
>
> Give: the goal and the proxy; one way honest doctors could move the number without serving the goal; one piece of evidence that would show drift; one rival explanation. Then apply the information test: would a memo saying "some patients are leaving too early" fix it?

> [!check]- Answer & Why  
> **Goal and proxy:** patients recover while beds are used well; average stay stands in for efficient care.
>
> **Route:** send borderline patients home a day early. A doctor might judge this "probably safe", especially if the ward will lose staff otherwise.
>
> **Evidence of drift:** more patients returning soon after discharge, compared with before.
>
> **Rival explanation:** a new treatment, or a shift toward milder illnesses, could shorten stays with no harm. That is why you check returns and the mix of cases.
>
> **Information test:** if doctors already see the early returns, a memo adds little because the budget rule still pushes the same way. That points to an *incentive explanation*. If nobody knew patients were returning, information could help, so *ignorance* would be part of the story.

> [!question] 4. Spiral link  
> Retell the Hanoi rat-tail bounty using Goodhart's Law. What was the goal, what was the proxy, and why did a tail mean less after the bounty than before?

> [!check]- Answer & Why  
> **Goal:** fewer rats. **Proxy:** a severed tail, standing for a dead rat.
>
> With no money on tails, a loose tail would usually be a fair sign that a rat had died. Once tails paid, people had reason to produce tails without reducing rats. The historian Michael Vann describes officials finding tailless rats on the loose and farms raising rats for their tails. The bounty created a reason to *separate* the tail from the death it was supposed to show. [press.uillinois.edu](https://worldhistoryconnected.press.uillinois.edu/15.2/vann_interview.html)

---

### Retention Anchors

**Primitives**

- **High-stakes pressure:** something people care about depends on the number.
- **Goodhart's Law:** pressure on a number can break its link to what it indicated.
- **Campbell's Law:** heavier use in decisions brings more pressure to distort both the number and the work.

**Causal edges**

- Proxy differs from goal → there is room to move one without the other.
- Stakes → search for cheaper routes → possible drift.
- Number rises → check the goal and rival explanations before claiming success.

**Refuted**

- ~~A precise metric cannot be gamed.~~ Accuracy does not close the gap between number and goal.
- ~~Only dishonest people game numbers.~~ Honest people also respond to what a rule rewards.

**One line to keep:** a number's track record from *before* it mattered does not guarantee its meaning *after*.

**Sources**

- [Goodhart's own retrospective (2013)](https://lelibellio.polytechnique.fr/uploads/volume9_num4/articles/goodharts_law.pdf)
- [Campbell, *Assessing the Impact of Planned Social Change*, publication record](https://econpapers.repec.org/RePEc:eee:epplan:v:2:y:1979:i:1:p:67-90)
- [Klein et al., RAND, on Texas test scores](https://www.rand.org/pubs/issue_papers/IP202.html)
- [EDCOM 2 release on its *Turning Point* report](https://edcom2.gov.ph/edcom-ii-releases-turning-point-report-unveils-10-year-national-roadmap-to-reverse-education-crisis/)
- [Vann interview on the Hanoi rat hunt](https://worldhistoryconnected.press.uillinois.edu/15.2/vann_interview.html)

**Source limits:** I relied on search excerpts, secondary quotations and press coverage, not a full reading of the Campbell paper or the EDCOM 2 report.
