## Choosing Lenses and Ranking Causes

### Advance Organizer

**Goal.** Take a failure you have never seen and name which constraint actually held the outcome in place, without help.

**What you bring** (one-line refreshers):

- **Four Questions for Any Failure:** ask who could block, whose political survival was at stake, who was trusted to act, and whether it could be delivered.
- **Why Some Systems Freeze:** more veto players, or wider distance between them, makes change harder.
- **Tracing a Delegation Chain:** follow a task from hand to hand and find the gaps.
- **Auditing a Rollout:** check each delivery step and the weakest link.
- **Will the Leader Back the Reform?:** ask what keeps the leader's winning coalition loyal.
- **Why Coalitions Crack:** check which partner is pivotal and what else it has on offer.

**When to use this procedure:** when a reform stalls, a coalition splits or an agency fails, and several explanations sound plausible.

**Three new terms.** A **lens** here means one of the four questions, used as a way of looking at a case: veto, survival, delegation or delivery.

| Term | Plain meaning |
| --- | --- |
| **Lens triage** | Quickly sorting which lenses have something to work on. Emergency rooms use "triage" for sorting patients by need. |
| **Binding constraint** | The limit that, if loosened while everything else stayed the same, would change the outcome. |
| **Rival-lens test** | Pitting your best explanation against the best one from a different lens. |

> [!question] Entry Prediction  
> A government's new health insurance website crashes at launch. The law behind it passed on party lines, and opponents have fought it ever since.
>
> One friend says, "Obviously the opposition caused this." Another says, "Be balanced: all four lenses contributed equally." What is wrong with each approach?

> [!check]- Answer & Why  
> The first friend picks the **loudest** fact and treats it as the cause. No link has been shown between the political fight and a crashing web page.
>
> The second treats "I can say something under this lens" as "this lens mattered just as much." You can almost always say *something* under every lens. The job is to find which one, if changed, would have changed the result.

---

### Conceptual Why + Worked Example

#### Clues are not causes

The scene below shows one troubled reform. Look at the four lettered spots before reading on.

<!-- tapestry-visual:start id=ch08.it01.v1 -->
![A busy government building: a divided chamber with papers stuck between the sides (A), a leader glancing at three backers (B), an official polishing a scoreboard that hides piled files (C), and a lone clerk facing a long queue (D).](Attachments/ch08_it01_v1.webp)
*One reform, four clues. Noticing a clue is the start of a diagnosis, not the end.*
<!-- tapestry-visual:end id=ch08.it01.v1 -->

> [!question] Mark Up the Scene  
> Which lens does each letter invite? Pick one letter and say what you would still need to know before calling it a cause.

> [!check]- Answer & Why  
> **A** invites the veto lens, **B** survival, **C** delegation (a measure being made to look good), and **D** delivery.
>
> Each is only a clue. For A, you would need to know whether the thing that failed still needed the chamber's approval. A divided chamber cannot block a decision it has already passed, although it may still affect money or oversight.

#### The procedure

```mermaid
flowchart TD
    A["0. Pin the outcome: adoption failure, delivery failure or backfire?"] --> B["1. Lens triage: is there a concrete clue for this lens?"]
    B -->|No| P["Park it and write down why"]
    B -->|Yes| C["2. Draft one explanation: actor, incentive or constraint, action, result"]
    C --> D["3. Counterfactual: change only this. Does the result change?"]
    D --> E["4. Rival-lens test: top explanation against best rival"]
    E --> F["5. Verdict: what binds, what only shapes, how sure you are"]
    P -.->|New fact appears| B
```

**Why each step is there:**

- **Pin the outcome**, because different outcomes have different causes. "Why was the law passed?" and "Why did the website crash?" are separate questions.
- **Triage**, so you spend effort only where there is evidence.
- **Draft full mechanisms**, because a label such as "politics" cannot be tested.
- **Use counterfactuals** (what if this one thing had been different?), because a fact can be true and present yet make no difference.
- **Test a rival**, because your first explanation will tend to feel right simply because you built it first.

Rate each explanation as **binds** (changing it changes the result), **shapes** (it makes things better or worse, but the result likely stands) or **slack** (present but not holding anything back).

#### Worked example: the HealthCare.gov launch

HealthCare.gov was the US federal website for buying health insurance under the 2010 Affordable Care Act. It was run by the Centers for Medicare & Medicaid Services (CMS), a public agency, using private contractors.

**Step 0: Pin the outcome.** At launch on October 1, 2013, and for some time afterwards, users hit outages and technical faults. The law had already passed, so this is a **delivery failure**. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)

**Step 1: Triage.** The facts below come from the 2016 review by the Inspector General (an internal watchdog) of the health department.

- **Veto: keep.** Twenty-six states sued within a year of passage, the House of Representatives later voted more than 60 times to change or repeal the law, and uncertainty over future funding delayed contracts and the technical build. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)
- **Delegation: keep.** A private firm built the core system, and it failed to add enough staff and expertise as progress worsened. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)
- **Delivery: keep.** Early on, no single official below the head of CMS was responsible for the marketplace. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)
- **Survival: park.** *Why:* nothing suggests any leader's hold on power benefited from a broken site. The government badly wanted it to work.

#### Steps 2 and 3: Explain, then change one thing

| Explanation | Change only this | Likely effect | Rating |
| --- | --- | --- | --- |
| **Veto:** opponents' pressure and funding doubts slowed the build | Remove the opposition | Some delay disappears, but the build still lacks an owner | Shapes |
| **Delegation:** the main contractor performed poorly | Hire a stronger firm | Better code, but shifting instructions and weak oversight remain | Shapes |
| **Delivery:** no empowered person could see and direct the whole build | Add one from the start | Conflicts get settled and defects surface earlier | Binds |

The ratings are `[Inference]`: nobody can rerun 2013. They do have support. The review judged that the lack of clear leadership was the most critical misstep. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)

Note how precise the counterfactual must be. CMS did name a lead in early 2013, but the role lacked clear responsibilities and went to someone with an already large job. The change that matters is a **single accountable integrator** with real authority, not a new title. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)

**Check the "they didn't know" story.** It is tempting to say officials were simply unaware. Yet CMS received 18 documented warnings between July 2011 and July 2013. Some were not shared widely, and many staff and contractors were reluctant to alert leadership. So information really was missing in places, but the way the work was organised helped keep it missing. Sending one more memo would probably not have been enough. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)

#### Step 4: Rival-lens test

Put **delivery** (no integrator) against the most politically vivid rival, **veto** (the opposition). Do two things.

**Swap test.** Fix one problem and keep the other.

- Keep the political fight but add an empowered integrator: the launch is probably much better, though still difficult.
- Remove the fight but keep scattered leadership: the launch probably still breaks. `[Inference]`

**Split fact.** Find something the two explanations expect differently. If the fight were binding, the site should have stayed broken while the fight stayed fierce. Instead, CMS recovered the site for heavy consumer use within two months, during a period of intense conflict over the law. The repair included pulling all functions into one project structure. [oversight](https://www.oversight.gov/sites/default/files/documents/reports/2017-09/oei-06-14-00350.pdf)

This favours delivery. It does not isolate leadership perfectly, because outside experts and intense attention arrived at the same time.

**Step 5: Verdict.** The binding constraint was the lack of an empowered owner of the whole build. Opposition and contractor weakness shaped how bad things got. Survival stays parked. Confidence: fairly high on delivery, lower on the exact size of each contribution.

This explains the failure without calling anyone lazy or foolish. People split across divisions, under a fixed deadline, had reasons to hope and keep quiet. That explanation does not excuse the result.

> **The misconception to drop:** "Every lens matters equally." Here the veto lens had the most dramatic facts and still was not what bound. In another case, such as a bill dying in a hostile chamber, it could be the whole story.

---

### Faded Example

This case is **invented**. You finish Steps 3 to 5.

A parliament has 101 seats, so a majority is 51. The government is the Civic Party (44 seats) plus the Rural Party (9). The opposition holds 48. The cabinet proposes a diesel tax, and the coalition then collapses when the Rural Party walks out.

1. Rural Party voters are mostly farmers who run diesel machines.
2. Two years ago a small fuel charge passed. No rival offer existed, and the Rural Party complained but stayed.
3. Last year, with no fuel tax on the table, the opposition offered Rural the farm ministry. Rural refused.
4. This month the opposition offered the farm ministry **and** no diesel tax. Rural left.
5. The two party leaders have openly disliked each other for years.
6. The tax office is slow at paying refunds.

**Step 0 (done):** a coalition breakdown, at the stage of adopting a tax.

**Step 1 (done):** keep veto and survival. Park delivery and delegation, because no tax is being carried out yet.

**Step 2 (done):**

- (i) The diesel tax falls outside Rural's acceptance range, because it hurts Rural's voters.
- (ii) The opposition's offer gives Rural an outside option, so its exit threat is credible.
- (iii) Personal dislike between the leaders broke the partnership.

> [!question] Your Turn
>
> 1. Rate (i), (ii) and (iii) using counterfactuals and the facts.
> 2. Run the rival-lens test between your strongest explanation and "they just dislike each other."
> 3. State the verdict.

> [!check]- Answer & Why  
> **Ratings.** (i) and (ii) **both bind**. Without the diesel tax, the ministry offer alone would likely fail, as it did last year (fact 3). Without a rival offer, Rural would more likely grumble and stay. Fact 2 supports this, though more weakly, because that charge was smaller.
>
> (iii) is **slack**. The leaders governed together despite the dislike, so removing it would probably change nothing.
>
> **Rival-lens test.** Dislike alone predicts a split at almost any time. The incentive account predicts a split when a painful policy and a better alternative arrive **together**. The record fits the second: Rural stayed when only one was present.
>
> **Also worth checking:** 9 seats make Rural pivotal. Without it the government has 44, and 48 + 9 = 57 gives the opposition side a majority.
>
> **Verdict.** A *pair* of conditions binds: the diesel clause plus the outside option. "Binding constraint" does not always mean a single item. The tax office stays parked.

---

### Boundary Conditions & Failure Modes

| Where it breaks | What it looks like | What to do |
| --- | --- | --- |
| **Two blockers, each enough alone** | A regional government and an upper chamber must both consent, and both refuse. Winning over either one changes nothing. | Remove them **as a pair**. Do not conclude that neither matters. |
| **Two conditions needed together** | Removing either one changes the result, as with the diesel tax and the offer. | Report both as binding. |
| **Counterfactual too large** | "If politicians simply cared more." | Change one specific rule, actor, resource or payoff. |
| **Vague outcome** | "Why did the health reform go badly?" | Split it into separate outcomes and rank each. |
| **Missing facts** | Two rivals predict the same things. | Say they cannot yet be ranked, and name the fact you need. |
| **Constraint moves** | Once one limit is loosened, another starts to bite. | Run the procedure again on the new situation. |
| **Binding read as "fixable" or "guilty"** | The real limit is something no one can quickly change. | Keep diagnosis separate from blame and from what is easy. |

The constitution or organisation chart can also mislead triage. A chamber with a written power to block is not an effective veto player if a disciplined ruling party makes it approve whatever the leader sends.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: the ambulance target (invented case)  
> A city council unanimously approves and funds an ambulance reform. It sets a target: reach 90% of calls labelled "urgent" within 8 minutes. Station chiefs' bonuses depend on it, like sales bonuses at a firm.
>
> Within six months the official figure rises from 60% to 92%, and the mayor campaigns on it. Dispatchers now label many chest-pain calls "non-urgent." The number of crews and vehicles has not changed, and at busy hours every vehicle is already out. Vehicle tracking shows that real waits for chest-pain calls have not improved.
>
> Run the full procedure. Treat "the official figure jumped" and "real waits did not improve" as **two separate outcomes**.

> [!check]- Answer & Why  
> **Outcomes.** The jumping figure is a **backfire** through gaming. The unchanged waits are a **delivery failure**.
>
> **Triage.** Keep delegation and delivery. Park veto, since the reform was approved and funded. Survival is worth noting: the mayor benefits from a good figure and so has weak reason to question it.
>
> **For the jumping figure, delegation binds.** High stakes on a proxy measure, plus dispatchers' control over labels, produce reclassification (Goodhart's Law: a measure used as a target stops measuring well). With random audits of call labels, the figure would likely not have jumped this way.
>
> **For the unchanged waits, delivery binds** `[Inference]`. Every vehicle is busy at peak times, and a target creates no crews.
>
> **Rival-lens test.** Audit the labels but add no crews: the figures become more honest, but peak waits stay. Add crews but keep the gaming: peak waits should fall, while the figure remains untrustworthy. One fix cannot do both jobs.
>
> **How sure?** To firm up the delivery verdict, check waits at quiet hours. If they are also long when vehicles are free, something else is binding, such as dispatch routines or station locations.
>
> **The private-firm trap.** A sales bonus sits close to what a firm wants: revenue. This service has no profit signal, cannot simply drop hard cases, and has several goals. One rewarded number can crowd out the rest.

> [!question] Transfer: the fuel monopoly (invented case)  
> A president keeps a fuel import monopoly that raises prices for everyone. His own economists have explained the damage clearly, twice. The constitution says parliament makes the laws, but his party holds most seats and always votes as he wishes. The monopoly's profits go to a few generals and business families whose loyalty keeps him in office. The customs agency is also badly understaffed.
>
> What binds his failure to end the monopoly? Name the strongest rival and test it.

> [!check]- Answer & Why  
> **Outcome:** an adoption failure, since no reform is chosen.
>
> **Survival binds.** Ending the monopoly would remove private goods from the small winning coalition that keeps him in power, inviting elite defection. The cost to everyone else is spread widely.
>
> **Strongest rival: ignorance.** It fails the information test, because clear briefings changed nothing. A third briefing is unlikely to help. If his survival no longer depended on those backers, or they gained more from open imports, the decision could well change. `[Inference]`
>
> **Veto lens: slack.** Parliament has formal power but, on these facts, little effective power against him. The constitutional text alone would mislead you.
>
> **Delivery: parked.** Customs weakness could matter if a reform were adopted, but it does not explain why none is chosen.

---

### Retention Anchors

**When to reach for this**

- Several explanations all sound reasonable.
- One dramatic fact is pulling all your attention.
- Someone says "it's everything" or "they just didn't know."

**The routine:** Pin, Triage, Explain, Change one thing, Pit a rival, Verdict.

**Things that stay true**

- A clue is not a cause.
- A constraint binds *for a particular outcome*.
- A parked lens needs a written reason and can come back.
- The binding constraint may be one item, a pair, or not yet knowable.

**Common traps**

| Trap | Repair |
| --- | --- |
| Giving all four lenses equal weight | Rate each as binds, shapes or slack, or park it |
| Choosing the loudest fact | Ask what changes if it is removed |
| Stopping at "ignorance" | Ask whether being told would change behaviour |
| Reading power off the constitution | Check how people actually vote and obey |
| Testing only your favourite | Build the best rival from another lens |

**One sentence to keep:** the cause to rank first is the one whose change would have changed the result, not the one that is easiest to see.
