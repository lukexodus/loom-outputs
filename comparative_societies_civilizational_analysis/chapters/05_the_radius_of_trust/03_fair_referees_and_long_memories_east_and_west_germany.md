## Fair Referees and Long Memories: East and West Germany

### Advance Organizer

In *Stranger or Cousin?* you asked how wide a person's **radius of trust** is: family only, or strangers too. This unit adds two questions. Do people trust the **referees** (courts, police, government offices)? And when the rules change, how fast does that trust change?

This helps you diagnose a country after a revolution, reunion or big reform. The new laws are visible at once, but the attitudes toward them may move at very different speeds.

Three new terms come first:

| Term | Plain meaning | Everyday version |
| --- | --- | --- |
| **Institutional trust** | Expecting an institution to do its job by its rules, without cheating you | "The school will mark my exam honestly." |
| **Experienced fairness** | What happens when you, or people close to you, meet the rules: were you treated by the same standard as others? | "I appealed my mark and someone really checked it." |
| **Norm persistence** | A habit or attitude continuing after the conditions around it have changed | Still hiding cash at home years after banks became safe |

Two refreshers will help. From *Reasoning from Pairs*: before saying X caused a difference, check what else differed. From *Old Choices That Keep Steering*: **path dependence** means an earlier choice changes which later moves are easy.

### Entry Prediction

> [!question] Commit before reading on  
> Germany was split into East and West, two states with very different systems, and reunited in 1990. The East took on the West's constitution, courts and currency. For each gap below, predict **nearly gone**, **shrinking** or **stuck** a few decades later, and give one reason.
>
> 1. Confidence in the courts
> 2. Trust in other people
> 3. Views on how much the state should provide for people

> [!check]- Answer & Why
>
> 1. **Nearly gone**, in one major poll series comparing 2008–2010 with 2022–2024.
> 2. **Largely stuck** in studies running into the late 2000s.
> 3. **Shrinking slowly.**
>
> The formal rules changed at about the same time for all three. The speeds differ, so "new institutions" cannot be the whole explanation. You need to ask what each attitude is fed by.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Concrete

*The following family is invented to make the mechanism visible.*

Karl grew up in the East and his cousin Dieter in the West. In 1990 they come under the same rulebook.

- Karl sues a landlord and **wins**. The judge applies the written rule. His view of courts improves a little.
- His factory closes and he stays jobless for two years. He feels the new rules worked for others and not for him.
- He remembers that a friend secretly reported on him to the state police. He still shares little with people he does not know well.

Dieter has had none of these three shocks. One man, Karl, now holds three attitudes that are moving in three different ways.

#### Stage 2: Representational

Start one step earlier than 1990, or even 1949. Were the two halves alike **before the split**? They were not.

| Before the Second World War | Later West | Later East |
| --- | --- | --- |
| Manual wage workers, per 100 workers (1925) | about 36 | about 47 |
| Women in paid work, per 100 females (1925) | about 33 | about 39 |
| Church communions per 100 Protestants (1900–1910) | about 55 | about 39 |

Sascha Becker and colleagues showed that the later border was already visible in many social and economic measures before the war. They also report that about a fifth of the East's population left for the West between 1945 and the building of the Berlin Wall in 1961. Those who left were not a random slice: the evidence suggests the people who stayed were less likely to be office workers or self-employed, and less educated. [docs.iza.org](https://docs.iza.org/dp13032.pdf)

So a gap today can have four sources:

```mermaid
flowchart LR
  A["1. Differences already there before the split"] --> G["East-West gap observed today"]
  B["2. Who left and who stayed"] --> G
  C["3. Life under two systems, 1949-1990"] --> G
  D["4. New experiences after 1990"] --> G
```

#### Stage 3: The abstract rule

> **Invariant:** New formal rules can start on a set date. Trust changes as experience gives people reasons to change it. A gap lasts when an old norm is carried forward, when present conditions keep feeding it, or both.

As a working model **[Inference]**, an attitude should move faster when:

- people **meet** the institution or situation often;
- each meeting gives a **clear** signal of fair or unfair treatment;
- the attitude is **less deeply set**, for example among people who were young when the rules changed;
- present conditions **stop feeding** the old attitude.

#### Worked example: confidence in the courts

Gallup polling found that the share expressing confidence in the judicial system was 60 per 100 in the West and 46 in the East in 2008–2010, and 70 and 68 in 2022–2024. [news.gallup.com](https://news.gallup.com/poll/652976/germany-wall-head-coming-down.aspx)

**Step 1: Name the attitude and its target.** This is institutional trust, aimed at courts. It is not trust in strangers.

**Step 2: Measure the gap at both times.**

$$
\text{Gap} = \text{West rate} - \text{East rate}
$$

The rounded figures give $60 - 46 = 14$, then $70 - 68 = 2$. (Gallup lists the first gap as 13 because it subtracts before rounding.) *Why this step:* "the East trusts less" says nothing about change over time.

**Step 3: See who moved.** The West rose 10 and the East rose 22. *Why:* a gap can close because either side moves.

**Step 4: Run the four-source check.** East German courts served a one-party state (source 3), then were replaced (source 4). *Why:* this shows what the old attitude was about and what new evidence people could receive.

**Step 5: State a mechanism and its limit.** Repeated fair dealings under new courts could raise confidence **[Inference]**. These polls show *that* it rose, not *why*. Also, this comparison counts Berlin with the East, and the East samples are fairly small.

#### Your turn (faded)

> [!question] Confidence in the military  
> Gallup reports 69 per 100 in the West and 57 in the East for 2008–2010, then 61 and 57 for 2022–2024. Compute both gaps (Step 2), say who moved (Step 3), and judge this claim: "Easterners came to trust the military more." [news.gallup.com](https://news.gallup.com/poll/652976/germany-wall-head-coming-down.aspx)

> [!check]- Answer & Why  
> The gap went from $69 - 57 = 12$ to $61 - 57 = 4$. The West fell by 8 and the East did not move.
>
> The claim is **false**. The halves became more alike because Western confidence dropped. "Converged" (moved closer) never tells you which side changed, or whether trust went up.

### First-Principles Mechanism & Misconceptions

#### Why can distrust outlive its cause?

A court can prove itself to you only if you use it. Trust in strangers works the same way. Distrust can therefore protect itself:

```mermaid
flowchart TD
  A["Past experience teaches caution"] --> B["Person avoids relying on strangers or offices"]
  B --> C["Few chances to see fair treatment"]
  C --> D["Caution stays"]
  D --> B
  D --> E["Children hear it at home"]
  F["Repeated fair treatment that is hard to avoid"] -.->|can break the loop| C
  H["Job loss or unequal treatment now"] -.->|feeds the loop| D
```

This is **self-reinforcement** applied to an informal norm.

#### A sharper pair: East compared with East

East and West differed before 1945, so comparing them mixes causes. Another study compared counties **within** East Germany that had more or fewer secret informers working for the state police (the Stasi). It found that heavier spying led to lastingly lower trust, both in other people and in institutions, after reunification. This pair is tighter, though informers were not placed at random, so the authors had to adjust for that. [ftp.zew.de](https://ftp.zew.de/pub/zew-docs/dp/dp19049.pdf)

#### Misconception 1: "It is an ancient, unchanging cultural divide"

> [!question] Predict  
> If this were true, what should the East–West gaps have done since 1990?

> [!check]- Answer & Why  
> **Predict:** they should stay about the same size, on every measure.
>
> **Refute:** the court gap nearly closed. The share saying religion is important also moved closer, with a gap of 16 points in 2008–2010 and 5 in 2022–2024.  
> [news.gallup.com](https://news.gallup.com/poll/652976/germany-wall-head-coming-down.aspx)  
> **Repair:** some differences really are older than the split. **Old is not the same as unchanging.** Culture supplies a starting point, not a fixed destiny.

#### Misconception 2: "Reform the institutions and trust comes back"

> [!question] Predict  
> The East received working Western institutions in 1990. If reform were enough, what would trust in the mid-1990s and after look like?

> [!check]- Answer & Why  
> **Predict:** East and West should match within a few years.
>
> **Refute:** Helmut Rainer and Thomas Siedler found that trust in other people had not risen significantly after more than a decade of democracy. They linked that persistence to bad economic experiences many East Germans had after reunification. In the same study, institutional trust in the East did move significantly toward Western levels.  
> [diw](https://www.diw.de/de/diw_01.c.452939.de/publikationen/externe_referierte_aufsaetze/2009_0002/does_democracy_foster_trust.html)  
> **Repair:** reform changes the rulebook first. Each kind of trust then follows its own experiences. Surveys also disagree on timing: Gallup still found a sizeable court gap in 2008–2010, so avoid naming one "year trust recovered."

#### Two related traps

**"A good Western template installs itself."** East Germany was an unusually favorable case for an **institutional transplant**: shared language, shared earlier history and large transfers of money from the West. Even here, attitudes did not all follow on schedule. A country with fewer **supporting conditions** should not be assumed to do better.

**"A higher GDP per head will settle it."** GDP per head is an average. Karl's region could grow richer while Karl loses his job. Ask who experienced what.

**Boundary conditions.** These are group averages, so they cannot tell you what one Easterner thinks. The East also varies from county to county. And confidence in a court, confidence in a government and trust in a neighbor are different measures.

### Contrasting Cases

| Case | What happened | Diagnosis | What might move it |
| --- | --- | --- | --- |
| Confidence in courts | Gap nearly closed | Institutional trust updated | Continued even treatment keeps it; visible unfairness could reverse it |
| Trust in other people | Little or no catching up in studies into the late 2000s | Old norms, plus surveillance, plus hardship after 1990 | Secure work and repeated safe dealings with strangers **[Inference]** |
| Views on the state's role | East favored more state support; gap narrowed slowly | Learned under one system, stronger in older people | New experience, and younger cohorts replacing older ones |
| **Non-example:** lower wages in the East today | Gap continues | A present economic condition, **not** a norm | Changes in jobs and productivity |

On the third row, research using German household surveys found stronger Eastern support for state provision, especially among older people, with slow convergence. [docs.iza.org](https://docs.iza.org/dp13032.pdf)

The non-example matters. A gap that **lasts** is not automatically **norm persistence**. You need an attitude or habit that continues after its original conditions changed.

**Fast behavior, slower attitudes.** East German total fertility fell from about 1.5 children per woman in 1990 to below 0.8 by 1994, as jobs and family rules changed abruptly and many births were put off. Meanwhile, studies found that East Germans kept more equal views of men's and women's roles, with no sign of the two sides converging. Part of that difference predates 1945. [docs.iza.org](https://docs.iza.org/dp13032.pdf)

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why new courts in 1990 could not instantly produce trust in courts. Use **experienced fairness** and **norm persistence**.

> [!check]- Answer & Why  
> A new law changes what a court is *supposed* to do. **Experienced fairness** is what people see it actually do, to them and to those close to them, and that evidence builds up over time. Meanwhile **norm persistence** keeps older caution going, especially if people avoid courts and so never test it.

> [!question] 2. Discrimination  
> In Gallup's polls, confidence that elections are honest went from 52 per 100 in both halves (2008–2010) to 71 in the West and 64 in the East (2022–2024). Is this "the East losing trust"?

> [!check]- Answer & Why  
> No. The East **rose** by 12. The West rose by 19, so a gap of about 7 opened. A wider gap does not mean the lower side fell. These figures also do not show that 1949–1990 caused the new gap: it was not visible in 2008–2010, so look for later experiences too. [Source](https://news.gallup.com/poll/652976/germany-wall-head-coming-down.aspx)

> [!question] 3. Novel transfer  
> *Invented country.* Orlend was split for 35 years and reunited 5 years ago.
>
> - **Geography:** the North has the coast and a navigable river; the South is mountainous.
> - **Before the split:** the South already had fewer schools and weaker trade links.
> - **During the split:** the South had a large informer network. Many young adults left.
> - **Now:** the South uses the North's courts. Its median age is 47, against 38 in the North, and its factories are closing.
>
> What do you check first? Which attitude might move first, which might linger, and what would move each?

> [!check]- Answer & Why  
> **Check first:** what already differed. Terrain, schooling and trade links predate the split, so do not blame every gap on the split system. Also check who left.
>
> **May move first:** confidence in particular services or courts, *if* people use them often and see clear, even treatment. This is a conditional prediction, not a promise.
>
> **Likely to linger:** caution toward strangers, fed by memories of informers and by current job losses. An older population may also carry more people whose views formed during the split.
>
> **What could move them:** courts that reach mountain districts and rule evenly (lower the **cost of reach**); secure work; repeated safe cooperation across North and South. Institutional reform alone, or a rise in average GDP per head, would not be enough evidence of recovery.

> [!question] 4. Spiral link  
> In *Iran and Egypt*, birth numbers followed two different paths. What does that pair share with the East German case, and what should you **not** carry over?

> [!check]- Answer & Why  
> **Shared:** behavior and norms can change, sometimes quickly, and the pace depends on conditions. Iran's fast fertility fall and Egypt's slower, interrupted path both argue against "culture is destiny."
>
> **Do not carry over:** the direction or cause. East Germany's sharp drop followed a sudden change of system and job security. It is not a model of Iran's decline, and birth rates are not a measure of trust.

### Retention Anchors

**Primitives**

- **Institutional trust:** expecting the referee to follow the rules.
- **Experienced fairness:** the treatment people actually meet.
- **Norm persistence:** an attitude or habit continuing after conditions change.

**Causal edges**

- Repeated, clear, fair treatment → can raise institutional trust.
- Distrust → avoidance → few chances to be proved wrong → distrust lasts.
- Hardship now → can keep an old attitude fed.

**Diagnosis routine**

1. What differed before?
2. Who left?
3. What did each side live through?
4. What has happened since?
5. Which side moved?

**Refuted**

- A lasting gap is **not** proof of an ancient, unchanging culture.
- New institutions do **not** restore trust on contact.
- A closing gap does **not** mean the lower side gained.
- Average income does **not** tell you who was treated fairly.
