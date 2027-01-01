## Judging by Results

### Advance Organizer

In the last unit, *Four Cases, a Few Families of Reasons*, you saw that the reasons people give across very different dilemmas fall into a few recurring families. A moral framework is one such family worked into an organised way of deciding, and it has its own blind spot.

This unit builds the first framework: **judge an option by what comes of it**. You will run it on four anchor cases: triage, whistleblowing, surveillance and long-term risk. The figures are invented and restated here, so you can work from this page alone.

The problem it solves is comparing options that help some people and hurt others, in different amounts, with different chances, at different times.

> [!question] Entry Prediction  
> A hospital has one ventilator and two patients. Without it, either patient will die.
>
> - **Patient R:** 80 in 100 chance of surviving with it, then about 10 more years of life.
> - **Patient S:** 50 in 100 chance of surviving with it, then about 40 more years of life.
>
> A committee member says, "I judge only by results." Has she told you enough to know who gets the ventilator? Write yes or no, and why.

> [!check]- Answer & Why  
> **No.** If the result that matters is *a life saved*, R wins (0.8 expected lives against 0.5). If it is *years of life gained*, S wins (0.5 × 40 = 20 expected years against 0.8 × 10 = 8). "Results" is an empty slot until you say what counts as good.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the ventilator, worked in full

**Step 1. List the options.** Give it to R, give it to S, or give it to neither.  
*Why:* doing nothing is always in the option set. Here it saves no one.

**Step 2. Say what counts as good.** Try years of life first.  
*Why:* without a measure, "better result" has no meaning.

**Step 3. Weigh each result by its chance.** R: $0.8 \times 10 = 8$ expected years. S: $0.5 \times 40 = 20$.  
*Why:* nobody knows who will survive, so we use the expected total: each result counted in proportion to its chance.

**Step 4. Ask who else is affected.** Suppose R is the region's only transplant surgeon, and her survival would add 30 expected years of life among her future patients. R's total becomes $8 + 30 = 38$, which beats 20.  
*Why:* results do not stop at the person on the bed.

**Step 5. State the verdict with its conditions.** Counting patients' own years, choose S. Counting everyone's years, including the surgeon's patients, choose R.

Step 4 may make you uneasy, since it lets a person's job affect who lives. Keep that reaction. An intuition is evidence to test, and this reasoner owes it an answer. One possible answer is that a hospital which ranks patients by job might lose public trust, and that bad result also goes into the total.

#### Representational: the results ledger

| Question to ask | Ventilator case |
| --- | --- |
| What are the options? | R, S, neither |
| **What** counts as good? | Lives? Years? How well those years go? |
| **For whom?** | The two patients, or everyone affected |
| **Over what time?** | Tonight, or all the years that follow |
| With what chances? | 80 in 100, 50 in 100 |
| Which total is highest? | Depends on the three bold rows |

```mermaid
flowchart TD
    A[List every option, including doing nothing] --> B[Trace results for everyone affected, now and later]
    B --> C[Weigh each result by its chance]
    D[Decide what counts as good] --> E[Score each result, gains plus and losses minus]
    C --> E
    E --> F[Add up each option]
    F --> G[Choose the highest total]
```

#### Abstract: the rule behind the ledger

**Consequentialism** is the view that whether a choice is right depends only on how good its results are, compared with the results of the other options.

In symbols, where $\sum$ means "add all of these up":

$$
\text{score of an option} = \sum_{\text{possible results}} \text{chance} \times \text{amount of good in that result}
$$

The right choice is the one with the highest score. This unit uses *expected* results, meaning what could reasonably be foreseen. Some consequentialists instead judge by what actually happens.

Consequentialism does not itself say what is good. **Utilitarianism** is the best-known version that does:

1. The only thing good for its own sake is **well-being**, meaning how well life goes for a being. Suffering counts as a minus.
2. **Everyone's** well-being counts, and an equal amount counts equally, whoever has it. This includes future people, and animals that can suffer.
3. You **add it all up** and choose the highest total.

Jeremy Bentham and John Stuart Mill, its classic early defenders, understood well-being as pleasure and the absence of pain. Others define it as getting what you prefer, or as having things such as health and friendship.

So every utilitarian is a consequentialist, but not the reverse. A consequentialist may hold that equality or knowledge is good in itself, over and above its effect on anyone's well-being.

### Worked Example 2: The Falsified Safety Checks

A nurse finds that her ward is signing off equipment checks that were never done. If nothing changes, there is a 10 in 100 chance that a patient is injured this year. We score that injury at −400 **well-being points**. These points are a teaching device; measuring and comparing real well-being is hard and disputed.

| Option | Chance checks get fixed | Cost to working relationships and trust |
| --- | --- | --- |
| Stay silent | 0 in 100 | 0 |
| Raise it with her manager | 60 in 100 | −5 |
| Report straight to the regulator | 90 in 100 | −30 |

The expected harm if nothing is fixed is $0.10 \times 400 = 40$ points.

- **Silent:** $-40$.
- **Manager:** harm remains 40 in 100 of the time, so $0.4 \times (-40) = -16$. Add $-5$ for a total of $-21$.
- **Regulator:** $0.1 \times (-40) = -4$. Add $-30$ for a total of $-34$.

**Verdict:** go to the manager, since −21 is the least bad.

- **What counts:** well-being lost to injury and to damaged relationships.
- **For whom:** patients and colleagues.
- **Time span:** this year. A longer span would add more years of risk and favour a surer fix.

Loyalty is not ignored. It enters as a cost to people, and it can be outweighed. Silence also gets no discount for being "only" allowing harm: a result counts whether you caused it or let it happen.

> [!question] Faded step: change one fact  
> The manager has ignored such reports before, so the chance of a fix through her drops to 10 in 100. Recalculate. What should the nurse do now?

> [!check]- Answer & Why  
> Manager: $0.9 \times (-40) - 5 = -41$. That is now *worse* than silence (−40), and the regulator (−34) is best. The nurse's values did not change; a fact about the institution did. This is an escalation ladder justified by results: climb when the lower rung is unlikely to work.

The option set matters too. "Manager first, then the regulator if nothing changes" is a fourth option. With the original 60 in 100 figure, and assuming the delay adds no risk, it scores $-5 + 0.4 \times (-30) + 0.4 \times 0.1 \times (-40) = -18.6$, which beats all three.

### Faded Example 1: The School Camera

A school may install AI cameras that flag fights. It has 1,000 students. Per year:

- 4 serious fights are stopped early, at **+50** points each.
- 60 students are wrongly flagged and searched (false alarms), at **−5** each.
- All 1,000 students feel watched (a chilling effect), at **−0.2** each.

> [!question] Step A  
> Score "install" against "do nothing" (0). Then name what counts, for whom, and over what time.

> [!check]- Answer & Why  
> $200 - 300 - 200 = -300$. **Do not install.** What counts is well-being: injury prevented, against distress and unease. It counts for the students (staff effects were left out, which you should flag). The span is one year. The fights are vivid, but many small harms add up to more.

> [!question] Step B  
> A redesign cuts false alarms to 10 and stores no footage, so the watched cost falls to −0.05 per student. Score it again.

> [!check]- Answer & Why  
> $200 - 50 - 50 = +100$. **Install.** The same reasoner reverses her verdict because the results changed. She has no fixed stance "for" or "against" surveillance.

> [!question] Step C  
> Now suppose the redesign does keep a little footage, at no change to the scores above, and there is a 20 in 100 chance it is later used to police minor rule-breaking (function creep), costing 1,000 points. What is the verdict?

> [!check]- Answer & Why  
> $100 - 0.20 \times 1000 = -100$. **Do not install.** A results-based reasoner must count later, uncertain effects. Stopping at the intended use is an error *by her own standard*.

### Faded Example 2: Waste Storage

A government can use cheap storage for hazardous waste, saving 100 points of well-being today. It carries a 2 in 100 chance of a leak 200 years from now that would cost future people 20,000 points. Safe storage scores 0.

> [!question] Step A  
> Score cheap storage, counting future well-being in full. Then say what counts, for whom, and over what span.

> [!check]- Answer & Why  
> $100 - 0.02 \times 20{,}000 = 100 - 400 = -300$. **Choose safe storage.** Well-being counts, for present and future people, over at least 200 years. Future people's lack of a voice today does not shrink their share of the total.

> [!question] Step B (spiral: discounting)  
> An official applies pure time preference of 1% a year, shrinking well-being simply because it comes later. Use $1.01^{200} \approx 7.3$. What happens?

> [!check]- Answer & Why  
> Present value of the harm: $400 / 7.3 \approx 55$. Score: $100 - 55 = +45$, so cheap storage now wins. No fact about the leak changed. Classical utilitarianism, as Henry Sidgwick argued, rejects this kind of discounting: *when* someone suffers does not change how bad it is. Discounting for other reasons, such as real doubt that the harm will occur, is a separate argument.

### Act Versus Rule Forms

A technician is sure that one scanner is fine. Signing its safety check without doing it would let a patient be scanned today instead of tomorrow. Should he?

- **Act consequentialism** judges *this particular act* by its results. If signing really does produce more good, counting the risk of being wrong, being found out and forming a habit, he should sign.
- **Rule consequentialism** first asks which *rules* would have the best results if generally accepted, then judges the act by those rules. "Sign only for checks you did" surely does better than "sign whenever you feel sure," since people who feel sure are sometimes wrong. So he should not sign, even if he happens to be right today.

Utilitarianism comes in both forms. An act utilitarian may still follow rules of thumb, but as shortcuts to drop when breaking one clearly does more good. For a rule utilitarian, the well-chosen rule *is* the test.

```mermaid
flowchart LR
    R[Good results] -->|act form judges directly| A1[This act]
    R -->|rule form judges first| U[Rules people generally accept]
    U -->|which then judge| A2[This act]
```

### First-Principles Mechanism & Misconceptions

**Why the framework gives answers.** It turns different concerns (injury, unease, loyalty, future risk) into one scale, so they can be traded against each other. That is its power. It is also where to probe for its blind spot: a loss is recorded as a minus, but once outweighed, the ledger does not by itself say you still owe anything to the person who bore it (the moral remainder). Whether adding up always gives acceptable answers is the next unit's question.

**Boundary conditions.** A verdict needs (1) an account of what is good, (2) forecasts, and (3) a complete enough option set. Under deep uncertainty, where the odds are unknown, the expected total cannot be calculated, and the reasoner needs a further rule, such as precaution.

#### Misconception 1: "Utilitarianism means pleasing the majority, or saving the most money."

> [!question] Predict  
> A town considers nightly fireworks. 60 residents would each enjoy them mildly (+1). 40 would each lose sleep badly (−5). A majority votes yes. What does a utilitarian say?

> [!check]- Answer & Why  
> **No fireworks.** $60 \times 1 - 40 \times 5 = -140$.
>
> **Refute:** a utilitarian counts *how much* each person gains or loses, not just how many people are on each side.
>
> **Repair:** majority size matters only as one input to the total. Money works the same way. It is not good for its own sake; it counts through what it does for lives. A cheaper plan that causes more suffering than the savings relieve elsewhere is the *wrong* plan by utilitarian standards.

#### Misconception 2: "If people disagree, someone simply has the facts wrong."

> [!question] Predict  
> The official and her critic in the waste case agree on every cost, chance and date. Can they still disagree?

> [!check]- Answer & Why  
> **Yes.** Stipulate all the facts and they still split over whether later well-being counts for less. That is a value disagreement. Other disagreements, such as whether the manager will act, really are factual. Diagnose which you have.

#### Misconception 3: "Good rules settle it, or good intentions protect us."

> [!question] Predict  
> To help patients, a hospital pays bonuses for short waiting times. Staff start delaying patients' official registration, so recorded waits fall while real care gets worse. How does a results-based reasoner judge the policy? Would the rule "always meet the target" rescue it?

> [!check]- Answer & Why  
> **The policy is bad if this gaming was foreseeable**, or once it is known and the policy continues. Kind intentions may affect how much we blame its designers, but they add nothing to patients' well-being. The target is a proxy measure, and the incentive rewards moving the proxy.
>
> The rule does not rescue it. Rule consequentialism does not say "rules are rules." A rule earns its place by the results of people generally accepting it, and rules can still conflict or leave gaps.

### Contrasting Cases

| Reasoning | Classification | Why |
| --- | --- | --- |
| "Break this promise; today it does more good." | Act consequentialism | Judges the single act by its results |
| "Keep it; a practice of keeping promises does the most good." | Rule consequentialism | Judges the act by a rule chosen for its results |
| "This option is better because it leaves people more equal, even with a slightly lower total of well-being." | Can be consequentialist, not utilitarian | Counts equality as good in itself |
| "Cameras are banned by our rule. No need to ask what the rule achieves." | **Non-example** | The rule is not justified by results |
| "Choose the cheapest option; it protects the budget." | **Non-example** as it stands | Has not traced money to anyone's good |

Compare this with the triage rules you stress-tested earlier. Priority to the worst off and an equal-chance lottery are not valuable *in themselves* to a utilitarian. She uses them only if doing so produces more well-being.

### Exit Check (Unassisted Production)

Close the page above, or scroll so you cannot see it.

> [!question] 1. Mechanism recall  
> What must a results-based reasoner settle before reaching a verdict? What is the utilitarian answer to "what is good, and for whom?"

> [!check]- Answer & Why  
> Settle the options, what counts as good, for whom, over what span, and with what chances; then add and compare. A utilitarian says well-being, for everyone affected, with equal amounts counting equally. Leaving any slot blank lets a verdict be smuggled in.

> [!question] 2. Discrimination  
> A doctor says: "Lying to this patient would comfort him, and no one would ever know. But doctors who lie whenever it seems kind would, as a general practice, destroy trust. So I won't." Which form is this? What would the act form ask instead?

> [!check]- Answer & Why  
> **Rule form:** the act is judged by the results of a general practice. The act form asks whether *this* lie, with its actual chances of discovery and effects on the doctor's habits, produces the most good.

> [!question] 3. Novel transfer  
> A delivery company considers three settings for one month. Scores are in well-being points against today (0).
>
| Option | 3,000 customers | 1,000 drivers | Extra crashes | Owners and staff |
| --- | --- | --- | --- | --- |
| Auto-assign the next order by default | +6,000 | −4,000 | −3,000 | +500 |
| Keep today's system | 0 | 0 | 0 | 0 |
| Drivers opt in, with a daily cap | +4,000 | −1,500 | −1,000 | +300 |
>
> What would an act utilitarian choose? Why could "please the majority" differ? Name one thing the table leaves open.

> [!check]- Answer & Why  
> Totals: auto-assign $= -500$; today $= 0$; opt-in $= +1{,}800$. **Choose opt-in with a cap.**
>
> Customers outnumber drivers three to one, so a majority-pleasing rule could pick auto-assign, despite its negative total. Open points include effects beyond one month, the reliability of the crash forecast, how the points were measured, and whether the company's incentive to earn more would erode the cap.

> [!question] 4. Spiral: the non-identity problem  
> Policy X leads to 1,000 future people, each with well-being 70. Policy Y leads to 1,000 *different* people, each with 50. All these lives are worth living. No one under Y is worse off than they would otherwise have been. Can a utilitarian still prefer X?

> [!check]- Answer & Why  
> **Yes.** X totals 70,000 and Y totals 50,000. Utilitarianism compares how much good the outcomes contain, so it can count an impersonal value: Y is worse without being worse *for* anyone. (Policies that change *how many* people exist raise further difficulties.)

### Retention Anchors

**Primitives**

- **Consequentialism:** rightness depends only on the goodness of results.
- **Utilitarianism:** good = well-being; everyone counts; add it up.
- **Act form:** judge this act. **Rule form:** judge rules by results, then acts by rules.

**Causal edges**

- Change what counts as good → the verdict can change.
- Widen *who* or *how long* → new gains and losses enter.
- Change a fact or chance → the same reasoner can reverse.
- Discount the future → distant harms shrink and may be outweighed.

**Refuted**

- Majority or money is not the measure; total well-being is.
- Not every moral disagreement is factual.
- A rule or a good intention does not by itself make results good.

**Four-question check:** *What is good? For whom? Over how long? With what chance?*
