## Likelihood as Counts

### Advance Organizer

**Goal.** By the end, you can take a warning sign, count how often it is followed by an attack, and explain why a vivid clue does not erase a rare starting point.

**What you already have**

- From "Observed, Inferred, or Assumed": what you *see* is different from what you *conclude* and from what you *take for granted*.
- From arithmetic: "4 out of 23" is the fraction $\frac{4}{23}$, or about 17%.

**When to use this procedure.** Use it when someone says, "Look at this! They must be about to act." Typical clues are troops moving, monitors being expelled, or an angry broadcast.

**Three new ideas**

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Natural frequency** | A "how often" stated as a count of cases | "5 out of 100 standoffs" |
| **Base rate** | How often the event happens in similar cases, *before* you look at today's clue | "Attacks follow 5 in 100" |
| **Updating on a warning sign** | Revising that count by keeping only the past cases that showed the same sign | "Among cases with massed troops, how many saw attack?" |

All case numbers in this unit are **invented for practice** unless a real event is named.

> [!question] Entry Prediction  
> Satellite images show a neighbor massing tanks at the border. An officer says, "In 4 of the last 5 attacks in standoffs like this, tanks massed first."
>
> What is the chance of an attack within 30 days?
>
> - A) About 80 in 100
> - B) Below 50 in 100
> - C) You cannot tell yet

> [!check]- Answer & Why  
> **C.** The officer started with *attacks* and counted how many showed tanks. You need to start with *tanks* and count how many led to attacks.
>
> Two counts are missing: how common attacks are in such standoffs, and how often tanks mass when **no** attack follows. A tempts you because "4 of 5" is the only number offered. B may turn out to be right, but the information given cannot show it.

### Conceptual Why + Worked Example

#### Why count cases?

A clue can appear for more than one reason. Tanks may move because an attack is coming, because of a yearly drill, or because a government wants to look tough.

The tanks show **capability** (what the neighbor could do). They do not by themselves show **intention** (what it plans to do).

So the useful question is: **of all the times we saw this sign, how many times did an attack follow?** Answering it means counting both the attacks and the false alarms (sign seen, no attack).

#### The case file

You are an analyst with records of 100 earlier standoffs similar to today's.

- An attack followed within 30 days in **5** of them.
- Of those 5 attack cases, tanks had massed in **4**.
- Of the other 95, tanks had also massed in **19**.

Today, tanks are massing. How often did that lead to attack?

#### Worked steps

**Step 1. Fix the question.** The event is "attack within 30 days." The sign is "tanks massed at the border."  
*Why:* Without a set event and time window, two people can count different things and both sound right.

**Step 2. Split the 100 by the base rate.** 5 attack, and $100-5=95$ stay quiet.  
*Why:* This records how rare attacks were before today's image arrived.

**Step 3. Count the sign in each group.** It appears in 4 attack cases and 19 quiet cases.  
*Why:* A sign helps you only to the extent that it shows up differently in the two groups.

**Step 4. Keep only the cases with the sign.** $4+19=23$.  
*Why:* You have now seen tanks, so the past cases without massed tanks no longer match today.

**Step 5. Count attacks inside that group.**

$$
\frac{4}{4+19}=\frac{4}{23}\approx 17\%
$$

*Why:* This answers the question in the right direction, from sign to attack.

**Judgment:** "Attack followed in about **17 of 100** comparable cases with this sign, up from a base rate of 5 in 100."

#### See the 100 cases

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 290" role="img" aria-label="Grid of 100 cases. Inside an outline are 23 cases with massed tanks: 4 attacks and 19 quiet. Outside are 1 attack and 76 quiet cases." font-family="sans-serif" font-size="13" fill="currentColor"><text x="10" y="22" font-weight="bold">100 comparable standoffs (svg_diagram)</text><rect x="10" y="40" width="240" height="240" fill="url(#lcG)" /><rect x="10" y="40" width="96" height="24" fill="url(#lcB)" /><rect x="106" y="40" width="144" height="24" fill="url(#lcO)" /><rect x="10" y="64" width="240" height="24" fill="url(#lcO)" /><rect x="10" y="88" width="72" height="24" fill="url(#lcO)" /><rect x="82" y="88" width="24" height="24" fill="url(#lcB)" /><path d="M8 38 H248 V86 H80 V110 H8 Z" fill="none" stroke="currentColor" stroke-width="2.5" /><rect x="270" y="45" width="14" height="14" fill="`#2563eb`" /><text x="292" y="57">Attack followed (5)</text><rect x="270" y="72" width="14" height="14" fill="`#f59e0b`" /><text x="292" y="84">Tanks, no attack (19)</text><rect x="270" y="99" width="14" height="14" fill="`#9ca3af`" /><text x="292" y="111">No tanks, no attack (76)</text><text x="270" y="150" font-weight="bold">Black outline: tanks seen</text><text x="270" y="170">23 cases, 4 are attacks</text></svg>

Read only inside the black outline. Most of it is orange: **19 of the 23 alarms were not followed by attack**.

The same counts as a branching path:

```mermaid
flowchart TD
    A["100 comparable standoffs"] --> B["5 attack"]
    A --> C["95 no attack"]
    B --> D["4 showed tanks"]
    B --> E["1 showed no tanks"]
    C --> F["19 showed tanks"]
    C --> G["76 showed no tanks"]
    D --> H["23 cases with tanks: 4 attacks"]
    F --> H
```

#### Misconception 1: "The two directions are the same"

| Question | Start with | Count | Result |
| --- | --- | --- | --- |
| How often did attacks show the sign? | 5 attacks | 4 had tanks | $\frac{4}{5}=80\%$ |
| How often was the sign followed by attack? | 23 sightings of tanks | 4 had attacks | $\frac{4}{23}\approx 17\%$ |

Both use the number 4, but they divide it by different groups. **"Most attacks show this sign" does not mean "most of these signs lead to attack."**

#### Misconception 2: "A dramatic clue makes a rare event likely"

Suppose the neighbor's leader also gives a furious televised speech. In the records, such speeches appeared in 4 of the 5 attack cases, but also in 76 of the 95 quiet cases.

$$
\frac{4}{4+76}=\frac{4}{80}=5\%
$$

The speech is vivid, yet the answer stays at the base rate of 5 in 100. It was equally common (80%) before attacks and before quiet. A clue moves the count through **how differently it appears in the two groups**, not through how alarming it feels.

#### Keep your labels straight

| Statement | Label |
| --- | --- |
| Images show tanks near the border today | Observation |
| Attack is now more likely than before the images | Inference |
| The 100 past standoffs are a fair guide to this one | Assumption |

### Faded Example

A ceasefire agreement is in force, and one side has just expelled the ceasefire monitors. The agreement does not guarantee peace: under anarchy, no higher enforcer can be counted on to make either side comply.

**Records:** In 100 comparable ceasefires, a large attack followed within three months in 10. Monitors had been expelled in 6 of those 10. They had also been expelled in 1 out of every 5 cases where no attack followed.

> [!question] Fill the missing steps
>
> 1. Attack cases: **10**. Quiet cases: **____**
> 2. Expulsion in attack cases: **6**. Expulsion in quiet cases: **____**
> 3. All cases with an expulsion: **____**
> 4. Share of those followed by attack: **____**
> 5. Write one sentence comparing this with the base rate.

> [!check]- Answer & Why
>
> 1. $100-10=$ **90**. The base rate splits the file first.
> 2. $\frac{1}{5}\times 90=$ **18**. The "1 in 5" applies only to quiet cases, not to all 100.
> 3. $6+18=$ **24**. Both real warnings and false alarms produce an expulsion.
> 4. $\frac{6}{24}=$ **25 in 100**. Attacks are divided by all sightings of the sign.
> 5. "The expulsion raises the figure from 10 to 25 in 100, but 18 of the 24 comparable expulsions were not followed by a large attack."
>
> The sign deserves attention. It does not justify saying an attack is more likely than not.

### Boundary Conditions & Failure Modes

#### The wrong group of past cases

The answer depends on which cases you call "similar." Keep the tank sign the same (80% of attack cases, 20% of quiet cases), but change the base rate:

| Group of past cases | Base rate | Sightings with attack | Sightings without | Attack after sign |
| --- | --- | --- | --- | --- |
| Ordinary standoffs | 5 in 100 | 4 | 19 | about 17% |
| Standoffs after recent border fighting | 20 in 100 | 16 | 16 | 50% |

State which group you chose and why. If reasonable groups give different answers, report the range.

#### The other side can change the sign

Before the October 1973 Arab-Israeli war, Israeli intelligence largely read Egyptian troop movements as another exercise. Earlier alarms, including one that spring, had not been followed by war. On 6 October, Egypt and Syria attacked.

The lesson for counting is that an actor can repeat drills so that a warning sign looks routine, or use a drill as cover. Past counts may then stop being a fair guide.

#### Other ways the procedure breaks

- **Echoed clues:** Three news stories based on one satellite image are one observation. Do not update three times.
- **A second clue:** Count it within cases that already showed the first. Two signs that usually occur together add less than they appear to.
- **Few or no past cases:** "1 of 2" is very weak evidence. If you have to guess a count, label it an assumption.
- **No sign seen:** In the tank example, 1 of the 77 cases without massed tanks still ended in attack. A missing sign lowers concern here but does not remove it.
- **Likelihood is not a decision:** "17 in 100" does not say what a government should do. A rare event can still be serious enough to prepare for.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> In 100 comparable island disputes, a landing by armed forces followed in 4. Before 3 of those 4 landings, one side had closed nearby waters for "exercises." Such closures also occurred in 24 of the disputes with no landing.
>
> Today the waters are closed. A briefing says, "There is a 75% chance of a landing." Give the correct figure and explain the error.

> [!check]- Answer & Why
>
> - Attack cases with a closure: 3
> - Quiet cases with a closure: 24
> - All closures: $3+24=27$
> - Landing after closure: $\frac{3}{27}\approx 11\%$
>
> The briefing reversed the direction. $\frac{3}{4}=75\%$ is how often **landings** showed a closure. The question is how often **closures** led to a landing. The closure raises the figure from 4 to about 11 in 100, and 24 of the 27 closures had no landing.

> [!question] Problem 2: Transfer to a treaty crisis  
> A government's leader tears up a copy of an arms-limit treaty on live television. An aide says, "They are about to quit. This is 90% certain."
>
> Records show that in comparable periods, a government quit such a treaty within a year in 1% of cases. A dramatic public attack on the treaty came before 90% of exits and also occurred in 10% of periods with no exit.
>
> 1. Use 1,000 cases to find the figure.
> 2. Name one observation, one inference, and one assumption.

> [!check]- Answer & Why  
> **1. Counts**
>
> - Exits: 1% of 1,000 = 10. The dramatic attack appears in 9.
> - No exit: 990. The dramatic attack appears in 10% of these, which is 99.
> - Exit after the sign: $\frac{9}{9+99}=\frac{9}{108}\approx 8\%$
>
> The sign raises the figure from 1 to about 8 in 100, a large rise from a very low start. The 90% describes how often exits showed the sign. The vivid scene does not remove the 990 periods in which no exit occurred, and even a small share of them produces many false alarms.
>
> **2. Labels**
>
> - **Observation:** The leader tore up a copy of the treaty on television.
> - **Inference:** Exit is now more likely than before.
> - **Assumption:** The past periods are comparable to this one.
>
> If this exact act were far rarer in quiet periods than other "dramatic attacks," a count specific to it could give a much higher answer. You would need that evidence, not just the force of the image.

### Retention Anchors

**Decision trigger:** When you hear "this sign means they will act," ask: **"Out of all the times we saw it, how many times did they?"**

**The routine**

1. Name the event, the time window, and the sign.
2. Split 100 (or 1,000) comparable cases by the base rate.
3. Count the sign among both event cases and quiet cases.
4. Add the two sign counts.
5. Divide event cases with the sign by all cases with the sign.
6. Report the figure, the base rate, and your main assumption.

**Invariant**

$$
\text{share followed by event}=\frac{\text{sign and event}}{\text{sign and event}+\text{sign and no event}}
$$

**Error traps**

- **Flipped direction:** "80% of attacks had the sign" is not "80% of signs bring attack."
- **Vividness:** A frightening clue can be a weak clue.
- **Missing false alarms:** Without the quiet cases, you cannot finish the count.
- **False precision:** "About 17 in 100, if these past cases are comparable" is more honest than a bare "17.4%."
