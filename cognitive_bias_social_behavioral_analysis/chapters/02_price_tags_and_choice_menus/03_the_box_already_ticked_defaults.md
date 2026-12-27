## The Box Already Ticked: Defaults

### Advance Organizer

You have seen wording change a choice (framing), a starting number pull an estimate (anchoring) and an extra option reshape a menu (decoys). This unit looks at what happens to someone who **does nothing**.

| Tool on the menu | What it changes | Question to ask |
| --- | --- | --- |
| Frame | How an outcome is described | Are the outcomes the same? |
| Anchor | The number you start judging from | Where did that number come from? |
| Decoy | Which options sit side by side | Which option is dominated? |
| **Starting setting (this unit)** | **The result of not acting** | **What happens if I do nothing?** |

Pre-ticked boxes, auto-renewals and automatic enrolment all use this tool. By the end, you should be able to say why a starting setting might move people, and whether the movement reached anything that matters.

> [!question] Entry Prediction  
> People imagine they have moved to a new state and must record whether they will be organ donors. Each person sees one of three forms. Changing an answer takes one click.
>
> - **Form A:** You are not a donor. Click to become one.
> - **Form B:** You are a donor. Click to stop being one.
> - **Form C:** Nothing is filled in. You must pick yes or no.
>
> Out of 100 people, how many end up as donors on each form? Write three numbers and one reason before opening the answer.

> [!check]- Answer & Why  
> In this online experiment, about 42 chose to donate on Form A, 82 on Form B and 79 on Form C.  
> [nlm.nih.gov](https://pmc.ncbi.nlm.nih.gov/articles/PMC12478545)  
> B beats A by $82 - 42 = 40$ percentage points. As a percent change, that is $40 / 42 \approx 95\%$ higher.
>
> The medical facts and the freedom to choose were the same. The starting setting was different. Notice also that Form C landed near B, so many people left as non-donors on Form A were not firmly opposed.
>
> These were stated choices in an imagined situation, not real registrations. That limit matters later.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: three ways to build one checkout

An airline offers travel insurance. It can build the page three ways.

| Page design | Name | If you do nothing | To change it |
| --- | --- | --- | --- |
| Empty box: "Add insurance" | **Opt-in** | No insurance | Tick the box |
| Ticked box: "Insurance included" | **Opt-out** | You buy insurance | Untick the box |
| "Yes" or "No" required to continue | **Must-choose** | You cannot continue | Pick either one |

A **default option** is the result you get if you take no action to change it. The first two pages have defaults. The third does not.

#### Representational: three routes from a ticked box to a choice

**Effort and inertia.** *Effort* is the work of changing: finding the link, reading terms, deciding what you want. *Inertia* is the tendency to leave things as they are, often by planning to sort it out later.

**Implied recommendation.** The person reads the setting as advice: "The company ticked this, so it is probably the sensible choice."

**Shifted reference point.** You know that a reference point is what you compare against. A ticked item can start to feel like something you already have, so removing it feels like a loss.

```mermaid
flowchart TD
    A["Default: what happens if you do nothing"]
    A --> B["Effort and inertia: changing takes work and gets put off"]
    A --> C["Implied recommendation: they seem to advise this"]
    A --> D["Shifted reference point: removing it feels like a loss"]
    B --> E["Recorded sign-ups"]
    C --> E
    D --> E
    E --> F{"Do people follow through?"}
    F -->|"Yes"| G["Real-world outcome"]
    F -->|"No"| H["Gap: unused, cancelled, withdrawn, blocked"]
```

#### Abstract: the invariant rule

A default changes what inaction produces. It can move the recorded choice through one or more of the three routes. It does not, by itself, secure what comes afterward.

The **sign-up versus outcome gap** is the difference between how much a default moves the recorded choice and how much it moves the thing you care about, such as money saved or a service used.

When only people who sign up can produce the outcome:

$$
\text{outcome rate} = \text{sign-up rate} \times \text{share of sign-ups who follow through}
$$

A default can raise the first number while lowering the second.

### First-Principles Mechanism & Misconceptions

#### Which route is at work?

To test a route, change one thing at a time and randomly assign people to the versions.

| Suspected route | Change this | The route gains support if |
| --- | --- | --- |
| Effort and inertia | Make switching take more steps, or fewer | The gap grows with more steps and shrinks with fewer |
| Implied recommendation | Say the box was ticked at random (and make that true) | The gap shrinks |
| Shifted reference point | Keep the clicks the same, but word it as "remove your cover" or "leave cover off" | Wording that stresses removal keeps more people in |

These are clues, not proofs. Two or three routes can act at once, and one change can touch more than one route.

#### Worked example: the vegetable box

**Campaign.** A grocery app tests a weekly vegetable box. It randomly gives 1,000 customers an empty sign-up box and 1,000 a ticked one. These numbers are invented for practice.

|  | Opt-in | Opt-out |
| --- | --- | --- |
| Customers | 1,000 | 1,000 |
| Signed up | 120 | 700 |
| Still collecting boxes in week 8 | 96 | 175 |

**Step 1: Find the result of doing nothing.** No box on the first form, a box every week on the second. This confirms that a default differs between them.

**Step 2: Check the comparison.** Assignment was random and only the tick changed. So the difference can reasonably be credited to the tick, allowing for chance variation.

**Step 3: Compare sign-ups.** $70\% - 12\% = 58$ percentage points.

**Step 4: Compare outcomes using all 1,000 customers.** $17.5\% - 9.6\% = 7.9$ points. Using everyone assigned keeps the two denominators equal.

**Step 5: Examine follow-through.** It is $96/120 = 80\%$ under opt-in and $175/700 = 25\%$ under opt-out. Opt-in sign-ups had all taken an action to get the box. Many opt-out sign-ups had not.

**Step 6: State the conclusion.** The default added 580 sign-ups but only 79 more week-8 collectors. It helped the outcome, by far less than the sign-up figure suggests. The counts alone do not tell us which of the three routes caused it.

> [!question] Faded example: phone insurance  
> A phone shop randomly assigns 500 buyers to each checkout. On one, "Recommended protection" is already ticked, and removing it requires opening a small "edit extras" link. On the other, buyers may add it with a visible tick.
>
|  | Opt-in | Opt-out |
| --- | --- | --- |
| Signed up | 60 | 360 |
| Still paying in month 3 | 55 | 200 |
>
> 1. What is the sign-up gap in percentage points?
> 2. What is the month-3 gap?
> 3. Which routes are plausible, and why?
> 4. What one extra version would test one of them?

> [!check]- Answer & Why
>
> 1. $360/500 - 60/500 = 72\% - 12\% = 60$ points.
> 2. $200/500 - 55/500 = 40\% - 11\% = 29$ points. About half the sign-up gap remains.
> 3. Effort and inertia are plausible because removal is hidden behind a link. Implied recommendation is plausible because of the word "Recommended". A shifted reference point is possible if buyers come to see the cover as part of the phone.
> 4. Keep the box ticked but replace the link with a visible untick control. This changes effort while leaving the label alone. If fewer people keep the cover, effort is contributing.
>
> "Still paying" also does not show that buyers wanted the cover or benefited from it. Some may not know they have it.

#### Misconception 1: "Defaults work only because people are lazy"

**Predict.** If laziness explained everything, a one-click change should erase the gap.

**Refute.** In the donor experiment, every group needed only one click to change, yet the gap remained. A review of 58 default studies also found that defaults worked better when they signaled advice or felt like the existing state of affairs. [kirupa](https://www.kirupa.com/human_behavior/ai/defaults_and_anchoring.md)[business.columbia.edu](https://business.columbia.edu/faculty/research/when-and-why-defaults-influence-decisions-meta-analysis-default-effects)

**Repair.** A busy, careful person may keep a default because deciding is work, because the setter seems informed, or because removal feels like giving something up. One click removes little of the work of *deciding*, so the experiment does not rule out effort altogether.

#### Misconception 2: "Now that I know the trick, I am immune"

**Predict.** Warning people about a default should cancel it.

**Refute.** In a study of imagined end-of-life care choices, telling people about the default, before or after they chose with a chance to revise, did not significantly weaken it. [cmu](https://www.cmu.edu/news/stories/archives/2015/december/behavioral-nudges.html)

**Repair.** Naming a bias is not the same as acting against it. A more useful habit is to ask, "What would I pick if nothing were filled in?" and then check the setting yourself. That habit is a sensible suggestion, not something this study tested. **[Inference]**

The same study shows a boundary: a general preference for comfort care was firm enough that the default did not move it. [cmu](https://www.cmu.edu/news/stories/archives/2015/december/behavioral-nudges.html)

#### Misconception 3: "A result from one experiment holds everywhere"

The 58-study review found a sizeable average effect, but results varied widely and several studies found no significant effect. Two even found effects in the opposite direction. [business.columbia.edu](https://business.columbia.edu/faculty/research/when-and-why-defaults-influence-decisions-meta-analysis-default-effects)[ideas.repec.org](https://ideas.repec.org/a/cup/bpubpo/v3y2019i02p159-186_00.html)

Wording results can fail to travel too. In the imagined donor choice, the must-choose form far outperformed opt-in. In real US state registration data, a later analysis found that a yes-or-no question did no better than an opt-in question. That concerns the must-choose form, not opt-out, but it warns against carrying a hypothetical result straight into the field. [users.nber.org](https://users.nber.org/~kesslerj/papers/KesslerRoth_2025.pdf)

#### Misconception 4: "Add a reward and effort will follow"

A default is not the only lever people overrate. In a study of effort, people offered a small payment performed worse than people offered none. A company that adds a tiny reward for keeping a box ticked cannot assume customers will then use the service more. Test it, and count use. [research.tilburguniversity.edu](https://research.tilburguniversity.edu/en/publications/pay-enough-or-dont-pay-at-all-2/)

### Contrasting Cases

#### Case 1: Retirement saving (sign-ups jump, savings move less)

At one large US company, automatic enrolment raised participation from 37% to 86%. But defaults covered more than joining. In the company studied, the preset contribution was 3 percent, placed in a money market account (a cautious, low-return fund), and most people who were defaulted in stayed there. [crr.bc.edu](https://crr.bc.edu/wp-content/uploads/2025/01/How-Helpful-Is-Auto-Enrollment-in-401k-Plans_-%E2%80%93-Center-for-Retirement-Research.pdf)[jec.senate.gov](https://www.jec.senate.gov/archive/Documents/Hearings/thalertestimony10march2004.pdf)

A later 2023 working paper followed savings after job changes and withdrawals. Across three automatic-enrolment firms, the net gain averaged only 0.5% of income per year. The effect was positive but modest. [nber](https://www.nber.org/sites/default/files/2024-05/NB23-20%20Choi%20et%20al.pdf)

#### Case 2: Organ donation (legal status changes, donations may not)

Under opt-out law, people who do not object are treated as consenting. A study of five countries that switched (Argentina, Chile, Sweden, Uruguay and Wales) found no rise in donation rates from deceased donors. [mpg](https://www.mpg.de/23726833/organ-donation-opt-out-defaults-do-not-increase-donation-rates)

A second analysis found that some countries gained donors, but the average increase was not statistically reliable. The question is still debated, and these are not randomly assigned experiments. [academic.oup.com](https://academic.oup.com/pnasnexus/article/4/10/pgaf311/8303887)

One possible break in the chain is the family. A comparison cited by one of the researchers reported that in many opt-out countries, medical staff set aside the person's recorded wish if relatives object. Hospital capacity to identify donors and arrange transplants matters too. [mpib-berlin.mpg.de](https://www.mpib-berlin.mpg.de/other-highlights/organ-donation)

#### Side by side, with non-examples

| Situation | Default? | Why |
| --- | --- | --- |
| Streaming trial renews unless cancelled | Yes | Doing nothing means paying |
| New staff are enrolled in savings unless they decline | Yes | Doing nothing means saving |
| "Most popular" badge, nothing selected | **No** | It may recommend, but doing nothing selects nothing |
| Form requires a yes or no | **No** | There is no result from leaving it blank |
| A worse, dominated plan is added to a menu | **No** | That is a possible decoy, which changes the comparison |

The badge is the useful near miss. It shows that a recommendation can exist without a default, while a default can *also* imply a recommendation.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Name the three routes by which a default can move a choice. Give one test for each.

> [!check]- Answer & Why
>
> - **Effort and inertia:** change how many steps switching takes.
> - **Implied recommendation:** truthfully present the setting as random and see whether the gap shrinks.
> - **Shifted reference point:** hold the clicks constant and vary whether the choice reads as removing something or leaving it off.
>
> Each test changes one feature, which helps separate that route from its rivals.

> [!question] 2. Discrimination  
> Which is a default, and why?  
> (a) A café menu marks one drink "Barista's pick".  
> (b) An app adds a tip to your bill unless you remove it.  
> (c) A website will not continue until you accept or refuse emails.

> [!check]- Answer & Why  
> **(b).** Doing nothing produces the tip. In (a), doing nothing orders no drink, so the label is only a recommendation. In (c), you must act either way.

> [!question] 3. Novel transfer  
> A viral post says: "Our city put every home on the green power plan by default. 90% stayed. Household pollution is down 90%!" Diagnose the claim. What would you measure?

> [!check]- Answer & Why  
> The 90% counts homes that stayed on the plan, with homes as the denominator. It does not measure pollution. This is a sign-up versus outcome gap.
>
> Staying could reflect effort and inertia, the city's implied recommendation, or treating the green plan as what one already has. The post cannot separate these.
>
> Measure the change in pollution linked to these homes: how much power they use, whether the plan added clean generation or only relabeled existing supply, and what happened in a fair comparison group. Also check the figures again after bills arrive, since some homes may leave.

> [!question] 4. Spiral link: Owning It Raises the Price  
> A music app switches premium features on for a free month. Afterward, payment starts unless the user taps "Downgrade". How could ownership and the default each keep people paying? How would you separate them?

> [!check]- Answer & Why  
> After a month of use, premium may be part of the user's reference point, so downgrading feels like losing something. This is related to the endowment effect. Separately, doing nothing starts payment, so effort and inertia can keep people subscribed.
>
> Randomly assign four groups: trial or no trial, crossed with payment starting automatically or requiring a tap to subscribe. Comparing trial with no trial, under the same payment rule, tests the effect of prior use. Comparing payment rules, with the same trial history, tests the default.
>
> Prior use also teaches people what the features are like, which is a rival explanation. A trial effect alone would not prove a feeling of ownership.

### Retention Anchors

**Primitives**

- **Default option:** what you get by not acting.
- **Effort and inertia:** changing takes work, and work gets put off.
- **Implied recommendation:** the setting reads as advice.
- **Shifted reference point:** the preset feels like what you already have.
- **Sign-up versus outcome gap:** recorded choices and real results can move by different amounts.

**Causal edges**

- Default → one or more routes → recorded choice.
- Recorded choice → follow-through → real outcome.
- Fair test: randomly assign, change one thing, and count outcomes over everyone assigned.

**Refuted misconceptions**

- "Only lazy people stick." Advice, felt loss and the work of deciding can also matter.
- "More sign-ups means equally more results." Check use, money, cancellations and completion.
- "Knowing about it protects me." A disclosed default can still move choices.
- "It worked in one study, so it works here." Effects vary by setting and preference.
- "Any reward increases effort." A small payment can reduce it.

**The one question to carry:** *What happens if I do nothing, and did the thing that matters actually change?*
