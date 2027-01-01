## Can You Wrong Someone Who Would Otherwise Never Exist?

### Advance Organizer

In *A Warning That Must Outlast Our Language*, you considered what we owe to people who do not exist yet and cannot speak for themselves. The natural answer is that we must not harm them.

This unit tests that answer. Some large decisions change more than how well future people live. They change **which** people are born at all, and then the ordinary idea of harm stops working the way you expect.

| You already have | This unit adds | You will be able to |
| --- | --- | --- |
| Future stakeholders; benefits now, risks later | A puzzle about who those stakeholders are | Spot when "nobody is harmed" is technically arguable |
| Change one detail | One detail that matters a great deal: whether the same people are born | Test which explanation of a wrong still works |
| Taking it away vs. never giving it | A case where neither description fits well | Name what a policy argument is quietly assuming |

> [!question] Entry Prediction  
> A town council must choose how to use its underground water.
>
> - **Draw Down:** pump heavily. Water is cheap now. In 200 years it is scarce, and life is harder.
> - **Conserve:** limit pumping. Water costs more now. In 200 years it is plentiful.
>
> The council picks Draw Down. Two hundred years later, Mara lives in the town. Her life is hard because water is scarce, but it is still well worth living. Had the council chosen Conserve, Mara would never have been born.
>
> **Did the council make Mara worse off?** Commit to yes, no, or unsure, and write one sentence of reasons.

> [!check]- Answer & Why  
> On the most common meaning of "worse off", the answer is **no**. To be worse off, Mara would need to have been better off under the other choice. Under the other choice there is no Mara.
>
> If you answered yes, you probably pictured *the same Mara* drinking plentiful water. The case rules that person out. This does not show that the council did nothing wrong. It shows that "it made Mara worse off" cannot be the reason.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: The concrete chain

Why would a water policy change who is born? This argument relies on one premise: **you could only have come from the particular egg and sperm that you did come from.** A child conceived by the same parents a few months later would be a different person, much like a brother or sister.

Now follow the policy. Cheap or costly water changes which farms and factories open. That changes where people work and move, whom they meet, and when they have children. The differences pile up with each generation. After 200 years, it is reasonable to suppose that no one born in one town would have been born in the other.

```mermaid
flowchart TD
    V["Council vote"] --> D["Draw Down"]
    V --> C["Conserve"]
    D --> D1["One pattern of jobs, moves and meetings"]
    C --> C1["A different pattern of jobs, moves and meetings"]
    D1 --> D2["Population A is born<br/>includes Mara"]
    C1 --> C2["Population B is born<br/>no Mara"]
    D2 --> D3["Good lives, made harder by scarcity"]
    C2 --> C3["Good lives, with plentiful water"]
```

#### Stage 2: The same case in numbers

We will **stipulate** (fix as true for the sake of the test) that each population has 1,000 people. Score how well a life goes on a made-up scale. A score of 0 means life is neither good nor bad for the person living it, and anything above 0 is worth living.

|  | Draw Down | Conserve |
| --- | --- | --- |
| Who is born | Population A | Population B |
| Score per person | 60 | 80 |
| Total | 1,000 × 60 = 60,000 | 1,000 × 80 = 80,000 |
| People who also exist under the other policy | 0 | 0 |
| People made worse off than under the other policy | **0** | **0** |

The total is 20,000 lower under Draw Down. Yet you cannot point to one future person who lost any of it.

#### Worked example: diagnosing the case step by step

**Step 1. Fix the facts.** The populations are completely different, every life is worth living, and the council knows the water will run short. *Why:* if we leave these open, people can argue about predictions and never reach the moral question.

**Step 2. List the options and who is affected.** The council can cap pumping or let it rise. If it does nothing, pumping rises, so Draw Down is the default. Those affected include residents now, Population A, and Population B, who will exist only if the cap passes. *Why:* "we took no action" is still a choice with results.

**Step 3. State what harm means here.** **Harm as being made worse off** says that a choice harms a person only if it leaves that person worse off than *that same person* would otherwise have been.

**Step 4. Apply it to Mara.** Under Draw Down she scores 60. Under Conserve she has no score, because she does not exist. No higher score exists for 60 to fall short of. *Why this matters:* if you count never existing as 0, Mara is still not worse off, since 60 is above 0.

**Step 5. Change one detail.** Suppose Mara would be born under either policy, scoring 60 under one and 80 under the other. Now Draw Down harms her by 20 points. *Why:* we changed only whether she exists either way, and the verdict about harm changed. That detail is doing the work.

**Step 6. Look for another explanation.** You can say that a world where lives go at 80 is better than one where they go at 60, even though it is not better *for* Mara. This is **impersonal value**: goodness or badness in how things turn out that is not goodness or badness for any particular person.

The puzzle you have just worked through is the **non-identity problem**: a choice seems wrong, but the people who live with its results are not worse off, because without that choice they would not be the ones living. Derek Parfit's book *Reasons and Persons* (1984) gave it its best-known form.

#### Stage 3: The general rule

For a person $p$, a chosen option $X$ and an alternative $Y$:

$$
p \text{ is harmed by } X \text{ (compared with } Y) \text{ only if } p \text{ fares worse under } X \text{ than } p \text{ would under } Y
$$

If $p$ would not exist under $Y$, there is nothing to put on the right-hand side of the comparison.

```mermaid
flowchart TD
    Q1{"Would this same person exist<br/>under the alternative?"}
    Q1 -->|Yes| H["Compare the two levels.<br/>Ordinary harm reasoning works."]
    Q1 -->|No| Q2{"Is their life worth living?"}
    Q2 -->|No| S["A separate, harder case.<br/>Many argue existence is bad for them."]
    Q2 -->|Yes| N["Non-identity problem:<br/>'made worse off' gives no verdict<br/>against the choice."]
    N --> O["If it is still wrong,<br/>the reason must lie elsewhere."]
```

#### Faded example: you finish it

The two populations now overlap. Under each policy 1,000 people are born. Of those born under Draw Down, 150 would also have been born under Conserve. Scores are still 60 under Draw Down and 80 under Conserve.

> [!question] Complete the diagnosis
>
> 1. How many Draw Down people are made worse off by the choice of Draw Down?
> 2. How many points do those people lose altogether?
> 3. The totals still differ by 20,000. How much of that gap is *not* a loss to any particular person?

> [!check]- Answer & Why
>
> 1. **150.** Only they exist under both policies, so only they have two levels to compare.
> 2. **150 × 20 = 3,000.** Each scores 60 when the same person could have scored 80.
> 3. **20,000 − 3,000 = 17,000.** This part comes from comparing 850 people in one world with 850 *different* people in the other.
>
> Real policies are often mixed like this. "Someone is harmed" can be true and still account for only part of what seems wrong.

### First-Principles Mechanism & Misconceptions

#### Why the puzzle arises

Three things must hold together:

1. The choice affects **which** individuals come to exist.
2. Their lives are still **worth living**.
3. Wronging them is assumed to require **making them worse off**.

Remove any one and the puzzle changes or disappears. Each is therefore a place where a thoughtful person might push back.

#### Which explanations survive?

| Explanation of the wrong | With entirely different people | Cost of relying on it |
| --- | --- | --- |
| "It made them worse off." | **Collapses** | None available: there is no comparison to make |
| "It took something from them, or failed to give it." | **Collapses** in its ordinary sense | Mara never had plentiful water, and could not have been given it |
| "They did not consent." | **Weakened** | Nobody could ask them, and Mara may not wish the choice undone, since she owes her life to it |
| "They can be wronged without being worse off, for example if a claim to safe water goes unmet." | **Survives, if you accept that premise** | You must explain the force of a claim that could be met only by a different person existing instead |
| "The world goes worse" (impersonal value). | **Survives** | It names no victim. If you simply add up scores, a huge crowd with barely good lives can outscore a smaller, flourishing one |
| "The council failed in its role." | **Survives in part** | A role can require care for whoever lives here later, but you must still say why one future is worse to hand on |

No row is free. This is a real value trade-off: you can keep "every wrong has a victim", or you can keep a simple verdict against Draw Down, but in this case it is hard to keep both without adding a further premise.

#### Misconception: "A reckless policy obviously makes later people worse off."

> [!question] Predict  
> A council member says, "Of course Draw Down hurts our descendants. Just compare their lives with the lives they would have had." What is wrong with this sentence?

> [!check]- Answer & Why  
> **Refute:** "The lives they would have had" assumes the same descendants exist under both policies. In the two-population case they do not. The lives under Conserve belong to other people.
>
> **Repair:** "Draw Down leads to a future in which people live less well than the people in the other future would have." This is a defensible factual claim in the case. Calling that future *worse in a way that makes the choice wrong* is a further value claim, and it needs its own premise, such as impersonal value.

#### Three tempting shortcuts

- **"Someone must have the facts wrong."** Two people can agree on every birth, score and forecast and still disagree. One holds that a wrong needs a victim and the other denies it. That disagreement is about values and about what harm means.
- **"We have a rule: harm no one. That settles it."** If harm means being made worse off, Draw Down passes the rule. This is a rule gap: the rule gives no objection where many people think one is needed.
- **"We meant well."** A council may sincerely want to help struggling families with cheap water. That tells you about its motives. It does not change what future town it creates, or remove its role obligation to consider that town.

#### The institutional tension

Present residents vote, pay bills and complain. Population A cannot yet do any of these, and may never have a clear complaint of harm. An agency rewarded for low prices therefore has a ready argument: "No future person will be worse off because of us." Watch for motivated reasoning here. The argument is strongest exactly where it is most convenient.

Note also that this is not a discounting problem. Even if you give future scores full weight, with no pure time preference, you still cannot find a person who is worse off.

### Contrasting Cases

**Case A: Wait two months (bioethics).** A patient is told that a child conceived now will very likely have a lasting health condition. Life would be harder but well worth living. After two months of treatment, a child conceived then would very likely not have it.

**Case B: The unmarked hazard (engineering).** A firm buries dangerous material and leaves off a cheap warning sign. Centuries later someone digs there and is injured. *Stipulate* that the sign would not have changed who is born.

**Non-example: The school well (business).** A factory saves money by releasing waste into water that children at a nearby school already drink.

| Question | A: Wait two months | B: Unmarked hazard | School well |
| --- | --- | --- | --- |
| Does the choice change who exists? | Yes | No (stipulated) | No |
| Is the affected person far in the future? | No | Yes | No |
| Does "made worse off" work for the person born or injured? | No | Yes | Yes |
| Non-identity problem? | **Yes** | **No** | **No** |

Cases A and B show that **distance in time is not the trigger**. The puzzle can arise within a year and can be absent after centuries. What matters is whether the choice affects who exists.

Case A does not suggest that people living with a health condition matter less. A child born with it has the same claim to care and respect as anyone. The question is only what reason, if any, the patient has to wait *before either child exists*.

In Case B, the stipulation does real work. An actual long-range choice might also change who is born, and then you would need to check again.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> In your own words, explain why a large long-term policy can leave no future person worse off, even if their lives are harder than lives in the alternative future. Name all the conditions needed.

> [!check]- Answer & Why  
> The policy changes meetings and the timing of conception, so different individuals are born. A person who would not exist under the alternative has no level there to compare with. If their life is worth living, and harm means being made worse off, the policy does not harm them.
>
> All three conditions matter: different people, lives worth living, and that meaning of harm. Leaving out the second or third makes the conclusion much stronger than the argument supports.

> [!question] 2. Discrimination  
> Which case raises the non-identity problem?
>
> - (i) A company cuts safety checks, and a current worker loses a hand.
> - (ii) A government starts a ten-year programme that relocates industry across the country. People born 150 years later live with polluted soil, and would not have been born without the programme.

> [!check]- Answer & Why  
> **Only (ii).** The worker exists whether or not the checks are cut, so you can compare that worker's life with and without the injury. In (ii) the programme affects who is born. The problem applies to those later people, provided their lives are worth living. People already alive when the programme starts can still be harmed in the ordinary way.

> [!question] 3. Novel transfer  
> A company plans a vast group of AI data centres that will reshape a region's jobs and migration. They will also use so much water that in 30 years local farmers, many of them adults today, will face shortages. In 200 years the region will be much drier, with an almost entirely different population. The company states: "No future generation will be worse off, so we have no ethical problem." Diagnose the statement.

> [!check]- Answer & Why  
> A strong diagnosis does four things.
>
> - **Separates the groups.** Farmers alive today would exist either way, so they can be made worse off. The company's statement does nothing to answer them.
> - **Grants the limited point.** For entirely different people 200 years on, with lives worth living, "you made us worse off" may indeed fail.
> - **Exposes the unstated premise.** "No ethical problem" assumes that only making someone worse off can make a choice wrong. Impersonal value, unmet claims and role obligations challenge that premise.
> - **Names the incentive tension.** The company gains now, and the people 200 years on cannot hold it accountable. It therefore has a reason to prefer the narrowest meaning of harm.
>
> The case does not by itself prove the centres should not be built. Their benefits and the available alternatives, including using less water, still need to be weighed.

> [!question] 4. Spiral link  
> Use *Change One Detail* and *Taking It Away vs. Never Giving It* together. In the water case, what happens if Mara would exist under both policies, and the town already has plentiful water that the council's choice will later remove for her?

> [!check]- Answer & Why  
> The changed detail restores a person who has two possible lives to compare, so Draw Down can make her worse off. You can now also ask whether **removing** an existing supply is morally different from **never creating** one.
>
> In the original case that second question gets little grip: there is no version of Mara under Conserve from whom water is withheld or to whom it is given. To test taking versus withholding fairly, hold her existence and final water level the same, then vary only whether she had the water first.

### Retention Anchors

**Primitives**

- **Non-identity problem:** the choice seems wrong, yet those affected by it would not otherwise exist.
- **Harm as being made worse off:** compare the same person across the options.
- **Impersonal value:** one outcome can be judged better without being better for any particular person.

**Causal edges**

- Large policy → different meetings and conception times → different people.
- Different people → no same-person comparison → "made worse off" gives no objection, if lives are worth living.
- Keeping the verdict "wrong" → requires another premise, each with a cost.
- Silent future people + present rewards → pressure to adopt whichever account of harm permits the policy.

**Refuted**

- "Reckless policies obviously make later people worse off." Check first whether they are the same people.
- "Nobody is worse off, so nothing is wrong." That needs a further premise.
- "Agreeing on facts, following a harm rule, or meaning well will settle it." None of these closes the question alone.

**One test to carry forward:** *Would this very person exist if we had chosen otherwise?*
