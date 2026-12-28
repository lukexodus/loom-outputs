## Indicators, Warning, and Deception

### Advance Organizer

**Position:** Chapter 4, Structured Intelligence Judgment · Unit 31 of 57.

You already have two tools that this unit builds on:

- **Gray-zone pressure and salami slicing:** a challenger can gain ground through small or ambiguous moves, each one kept too minor to trigger a strong response.
- **Analysis of Competing Hypotheses:** you list the rival explanations, test each piece of evidence against all of them, and watch for evidence that counts *against* an explanation.

**The problem this unit solves:** evidence arrives gradually, and the other side may be managing what you see. So you decide *before it arrives* what would separate one explanation from another, how each sign could be hidden or faked, and when you will sound an alarm.

> [!question] Entry Prediction  
> Satellite pictures show about 100,000 troops near a neighbor's border. Which new report would most help you tell **preparing to invade** apart from **threatening in order to win concessions**?  
> (a) 10,000 more troops arrive.  
> (b) Fresh blood supplies move to units near the border.  
> (c) The government publicly denies any plan to attack.
>
> Commit to one and say why.

> [!check]- Answer & Why  
> **(b).** More troops make the threat bigger, which serves both an invader and a bluffer. A denial is cheap talk: both can say it at almost no cost. Blood spoils and matters when casualties are expected, so it is less likely to be sent for a pure threat. It raises the probability of invasion but does not prove it.

### Concrete-to-Abstract Model

#### Concrete: reading one overhead frame

Imagine a reconnaissance picture of a border area. It shows a **field hospital** (a temporary military hospital), a **fuel depot**, **worn vehicle tracks**, and a row of tanks that may be **inflatable decoys** (fake vehicles filled with air). This is an invented teaching scene.

<!-- tapestry-visual:start id=ch04.it06.v1 -->
![Overhead illustration of a border area. On the left, a tented field hospital and a walled fuel depot are linked by worn vehicle tracks. On the right, a neat row of tank shapes sits on undisturbed grass. A river marks the border.](Attachments/ch04_it06_v1.webp)
*Invented scene: supporting facilities with signs of use, beside tank shapes that nothing appears to have driven to.*
<!-- tapestry-visual:end id=ch04.it06.v1 -->

Read it as three questions:

1. **What does it cost to have the real thing?** A working field hospital and stocked fuel depot take staff, supplies and transport.
2. **What would it cost to fake the look of it?** Empty tents are cheap. Constant believable traffic is harder.
3. **What should accompany it if real?** Real tanks leave tracks and need fuel and crews. **No tracks** is a clue to a decoy, not proof: weather can erase tracks, and a careful deceiver can make them.

#### Grounded case: Ukraine, 2021–22

- Large Russian movements near Ukraine and in occupied Crimea were reported from mid-October 2021, after an earlier buildup that March and April. [everycrsreport](https://www.everycrsreport.com/reports/IN11806.html)
- In late January 2022, U.S. officials told Reuters that blood and other medical support had been moved toward the border. [everycrsreport](https://www.everycrsreport.com/reports/IN11806.html)
- On 15 February Russia said some troops were pulling back after drills; Ukraine and NATO doubted it. NATO then said the troop numbers had risen instead. [Yahoo News](https://news.yahoo.com/russia-says-pulling-back-troops-084846743.html)[CNBC](https://www.cnbc.com/2022/02/16/nato-says-russia-is-increasing-troop-count-at-ukrainian-border.html)
- On 20 February, the day the joint drills in Belarus were due to end, Belarus announced they would continue. [themoscowtimes](https://www.themoscowtimes.com/2022/02/20/russian-forces-to-stay-in-belarus-as-ukraine-braced-for-war-a76476/pdf)
- Russia invaded on 24 February.

#### Representational: from hypotheses to warning

```mermaid
flowchart TD
    H["Competing hypotheses"] --> I["Indicators written in advance"]
    I --> O["What we actually observe"]
    N["Denial: hides real signs"] -.-> O
    F["Deception: plants false signs"] -.-> O
    O --> V["Check by independent routes"]
    V --> T{"Warning threshold met?"}
    T -->|Yes| W["Warn, with probability and confidence"]
    T -->|No| M["Keep watching until review date"]
    M --> O
```

#### Abstract: three new terms

- **Indicator:** an observable sign, named in advance, that you expect to see more often under one hypothesis than under another. "Tension rises" is too vague. "Forces are still in place seven days after the announced exercise end date" can be checked.
- **Warning threshold:** a rule, set in advance, for which combination of indicators makes you alert decision-makers.
- **Denial and deception:** *denial* hides something true (camouflage, moving at night, secrecy). *Deception* leads the observer to believe something false (decoys, fake radio messages, misleading statements).

**Invariant:** an indicator is useful to the extent that (1) the hypotheses predict it *differently* and (2) it is *hard to hide or fake* through the channel you are watching.

### Worked → Faded Practice + Misconception Repair

#### Worked example: build the Ukraine indicator table

This is a teaching reconstruction, not a record of what any intelligence service wrote.

**Step 1. State rival hypotheses.** H1: large-scale invasion. H2: pressure only, to compel concessions. H3: routine exercise.  
*Why:* a sign can only separate explanations that you have named. Three is a simplification; a limited attack is another possibility.

**Step 2. Predict before you look.** For each sign, ask how expected it is under each hypothesis.  
*Why:* writing predictions first makes it harder to reshape them around whatever arrives, which limits confirmation bias.

| Indicator | H1 Invade | H2 Pressure | H3 Exercise | Separates |
| --- | --- | --- | --- | --- |
| Combat forces massed | Likely | Likely | Possible | Little |
| Blood and expanded medical units forward | Likely | Less likely | Unlikely | H1 from others |
| Forces stay past announced end | Likely | Possible | Unlikely | H3 from others |
| Official stories that could justify attack | Likely | Possible | Unlikely | H3 mostly |
| Verified return home with supplies | Very unlikely | Possible after a deal | Likely | Counts against H1 |

**Step 3. Predict the hiding and faking.**  
*Why:* if the other side knows what you watch, that channel becomes a target.

| Indicator | How it could be hidden | How it could be faked | Check |
| --- | --- | --- | --- |
| Massed forces | Move at night, camouflage | Decoys, false radio traffic | Imagery plus signs of movement and supply |
| Medical preparation | Keep blood indoors | Empty hospital tents | A second, non-overhead source for staff and supplies |
| Staying past end date | Disperse into cover | Announce a new "drill" | Compare unit locations before and after |
| Justifying stories | Delay release until the last moment | Publish stories only to frighten | Look for matching military preparation |
| Return home | Return only a few units publicly | Film departing trains | Confirm which units arrive at home bases |

**Step 4. Grade and de-duplicate reports.** Rate the source and the information separately. Ten news stories repeating one official are one report, not ten (circular reporting).

**Step 5. Set the threshold.** Example: *warn when combat forces are forward **and** at least two of medical preparation, staying past the end date, or justifying stories are confirmed.*  
*Why:* the first condition shows capability; the others help with intention.

**Step 6. Report the judgment.** "A large attack is likely; moderate confidence, because intent is inferred from preparations." This illustrates the wording and is not a historical quotation.

The exercise explanation weakened as the dates passed without a return. Separating H1 from H2 stayed harder, because a government bent on coercion may pay for realistic preparations. This links to **costly signals**: expense makes bluffing less attractive, but not impossible. It also differs in one way: some preparations are not meant to be seen at all.

> [!check]- Faded step 1: complete an indicator  
> **Indicator:** "Temporary bridging equipment is moved to a river on the border." (Bridging equipment lets vehicles cross water.) Before opening, write what H1, H2 and H3 predict, one way to hide or fake it, and one check.
>
> **Answer & Why:** H1: likely, if the attack route crosses that river. H2: possible, to make the threat vivid. H3: possible if the exercise practices crossings, so note whether it sits at a training area. Hide: store the sections away from the bank until needed. Fake: dummy sections. Check: look for transport, crews and access roads. It separates H1 from H2 only weakly on its own.

#### Choosing the threshold: a number check

All numbers here are invented. Of 100 similar buildups, 20 end in attack and 80 do not, so the base rate is 20%.

| Alarm rule | Fires before attacks | Fires without attack | Share of alarms that are real |
| --- | --- | --- | --- |
| A: troops massed | 20 of 20 | 60 of 80 | 20/80 = 25% |
| B: troops plus support signs | 16 of 20 | 8 of 80 | 16/24 ≈ 67% |

Rule A misses nothing but barely moves you from the base rate. Rule B is far more informative but misses 4 attacks.

> [!question] Faded step 2  
> Rule C fires before 12 of 20 attacks and in 2 of 80 cases without attack. What share of its alarms are real, and how many attacks does it miss? Would you prefer it to Rule B if a missed attack were far more costly than a false alarm?

> [!check]- Answer & Why  
> Real share: $12/(12+2) = 12/14 \approx 86\%$. Misses: $20 - 12 = 8$. When misses are very costly, **B is preferable to C**: C's alarms are cleaner, but it stays silent before twice as many attacks. A threshold depends on the costs of each error and the time needed to act, not only on accuracy of alarms.

#### Deception case: Operation Fortitude South, 1944

Before the Normandy landings, the Allies wanted Germany to expect the main attack at the Pas-de-Calais. They invented a First US Army Group based in south-east England and supported it with false radio traffic, decoy equipment and double agents (agents the enemy believes are its own, but who work for you). [iwm](https://www.iwm.org.uk/history/the-fake-paratrooper-dummies-of-d-day)

Inflatable tanks are the famous part, but they played a small role because German aircraft could not then carry out much reconnaissance; the work was done largely by double agents and false radio messages. [en.wikipedia.com](https://en.wikipedia.com/wiki/Dummy_tank)

The story also pointed to the shortest, most obvious crossing, so it fed an existing expectation. As late as July 1944, the Germans still believed a larger landing would come near Calais. [english-heritage](https://www.english-heritage.org.uk/visit/places/dover-castle/history-and-stories/d-day-deception/)[iwm](https://www.iwm.org.uk/history/the-fake-paratrooper-dummies-of-d-day)

Three lessons follow. A fake must reach a channel the target actually watches. Several channels controlled by one author are not independent confirmation. Evidence that fits what you already expect deserves a harder test.

#### Misconception repair: "Troop movements alone reveal intent"

**Why it tempts:** troops are visible, countable and alarming.

**Why it fails:** troops show **capability**. Invasion, coercion and large exercises can all produce them. In the invented numbers above, massed troops moved the probability only from 20% to 25%.

**The opposite error:** "Blood supplies arrived, so attack is certain." One strong indicator can still be faked, misreported or part of a threat. Use several signs that fail in different ways.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why should indicators, and the ways they could be faked, be written **before** new reports arrive?

> [!check]- Answer & Why  
> Writing first fixes what each hypothesis predicts, so you cannot quietly treat every new report as support for your favorite. Planning for denial and deception tells you in advance which signs need a second route of confirmation, and stops you reading "I saw nothing" as "nothing is there" when the sign is easy to hide.

> [!question] 2. Apply it to a new case  
> In an invented dispute over port fees, State Varro gathers warships near State Lesk's main harbor and announces "patrol drills ending on the 10th." Write two hypotheses, two indicators that could separate them, one way each could be hidden or faked, and a warning threshold.

> [!check]- Answer & Why  
> **One strong answer (others work):**
>
> - **Hypotheses:** H1, Varro is preparing a blockade (using force to stop shipping). H2, Varro is applying pressure to win concessions without blockading.
> - **Indicator A:** ships that refuel and resupply warships arrive and set up a rotation. This is more expected under H1, which needs weeks at sea. *Fake or hide:* a supply ship appears briefly, or waits far away. *Check:* track repeat visits over time.
> - **Indicator B:** Varro prepares orders and crews for stopping and inspecting merchant ships. This is more expected under H1. *Fake or hide:* leak false orders, or keep real ones secret. *Check:* an independent source, plus matching activity by boarding teams.
> - **Threshold:** warn if warships remain after the 10th **and** either A or B is confirmed by two independent routes. Review sooner if ships move closer in small steps.
>
> **Why:** the number of warships fits both hypotheses. Sustaining and enforcing a blockade is where their predictions differ. Staying past the 10th undermines the drill story but does not by itself show a blockade.

### Retention Anchors

**Core primitives**

- **Indicator:** a checkable sign, named in advance, that hypotheses predict differently.
- **Warning threshold:** the preset rule for raising an alarm.
- **Denial** hides the true; **deception** promotes the false.

**Causal edges**

- Bigger difference in predictions → stronger indicator.
- Easier to fake or hide → more need for independent checks.
- Lower threshold → usually fewer misses and more false alarms.

**Boundary conditions**

- Capability is not intention.
- A missing sign counts against a hypothesis only if you would probably have seen it.
- Against salami slicing, track the **running total**, since each small step may stay below the threshold.
- Intentions can change, so indicators need dates and repeat review.

**Next:** the 2002 Iraq weapons estimate, where you can test how evidence, assumptions and possible concealment were weighed.
