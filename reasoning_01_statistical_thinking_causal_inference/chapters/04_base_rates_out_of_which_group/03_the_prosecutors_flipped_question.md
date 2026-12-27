## The Prosecutor's Flipped Question

### Advance Organizer

In this chapter you keep asking **"out of which group?"** Last unit, you built frequency trees to find what share of positive results are real. This unit uses the same counting on a courtroom argument where two sentences sound alike but count inside different groups.

You need three things first:

- **Denominator:** the group a count comes out of.
- **Row versus column proportion:** one two-way table can be read across or down.
- **Frequency tree (refresher):** start with a whole number of people, split them into branches, and count who lands where.

All people, cases and numbers in this unit are invented for practice.

> [!question] Entry Prediction  
> A trace left at a crime scene matches a man named Ravi. A lab expert says that a person who did **not** leave the trace has only a 1 in 1,000,000 chance of matching.
>
> The prosecutor concludes: "So there is only a 1 in 1,000,000 chance that Ravi did not leave it."
>
> The city has 10,000,000 residents, any of whom could have left it, and nothing else is known. What is the chance Ravi did **not** leave it?
>
> A. 1 in 1,000,000 · B. About 10% · C. About 50% · D. About 90%

> [!check]- Answer & Why  
> **D, about 90%.** Around 10 residents who did not leave the trace would match anyway, plus the 1 who did. Ravi could be any of those 11. The count is built step by step below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A flip you can already see

> [!question] Warm-up  
> Are these the same claim? "Most professional basketball players are tall." "Most tall people are professional basketball players."

> [!check]- Answer & Why  
> **No.** The first looks inside the small group of players. The second looks inside the huge group of tall people, nearly all of whom do something else. Swapping the group changes the answer.

The courtroom version is harder to spot because "match" and "innocent" don't come with an obvious picture of group sizes. So we draw one.

#### Step 2: Count the city

Assume the person who left the trace lives in the city, the lab always matches that person, and nothing else points to anyone.

- **Did not leave it:** 9,999,999 people. One in a million of them match, which is about **10 people** on average.
- **Left it:** 1 person, who matches.
- **Total who match:** about **11 people**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 260" width="100%" role="img" aria-label="Inside a city of ten million, eleven people match: one left the trace and ten did not">  
 <title>Who matches in the city (svg_diagram)</title>  
 <rect x="10" y="10" width="620" height="240" rx="10" fill="none" stroke="currentColor" stroke-width="1.5" />  
 <text x="320" y="36" text-anchor="middle" font-size="15" fill="currentColor">All 10,000,000 residents (almost all do not match)</text>  
 <rect x="100" y="55" width="440" height="155" rx="10" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="6 5" />  
 <text x="320" y="78" text-anchor="middle" font-size="14" fill="currentColor">The 11 who match</text>  
 <circle cx="175" cy="125" r="13" fill="`#d9822b`" />  
 <text x="175" y="185" text-anchor="middle" font-size="13" fill="currentColor">1 left the trace</text>  
 <g fill="`#5b8dbf`">  
 <circle cx="300" cy="112" r="13" /><circle cx="345" cy="112" r="13" /><circle cx="390" cy="112" r="13" /><circle cx="435" cy="112" r="13" /><circle cx="480" cy="112" r="13" />  
 <circle cx="300" cy="150" r="13" /><circle cx="345" cy="150" r="13" /><circle cx="390" cy="150" r="13" /><circle cx="435" cy="150" r="13" /><circle cx="480" cy="150" r="13" />  
 </g>  
 <text x="390" y="185" text-anchor="middle" font-size="13" fill="currentColor">10 did not</text>  
 <text x="320" y="236" text-anchor="middle" font-size="14" fill="currentColor">Inside the dashed box, 10 of 11 did not leave it (not to scale)</text>  
</svg>

The same count as a frequency tree:

```mermaid
flowchart TD
    A["10,000,000 residents"] --> B["1 left the trace"]
    A --> C["9,999,999 did not"]
    B --> D["1 match"]
    B --> E["0 non-matches"]
    C --> F["About 10 matches"]
    C --> G["About 9,999,989 non-matches"]
    D --> H["About 11 matches in all"]
    F --> H
```

#### Step 3: One table, two questions

|  | Match | No match | Total |
| --- | --- | --- | --- |
| Left the trace | 1 | 0 | 1 |
| Did not leave it | **10** | 9,999,989 | 9,999,999 |
| Total | 11 | 9,999,989 | 10,000,000 |

- **Read across the "did not" row:** of those who did not leave it, what share match? $10 / 9{,}999{,}999$, about 1 in 1,000,000.
- **Read down the "match" column:** of those who match, what share did not leave it? $10 / 11$, about 91%.

The top number is the same **10**. The bottom number is completely different.

#### Step 4: Name the pattern

A **conditional chance** is a chance worked out inside one named group. The word "given" names that group. In symbols, the bar $\mid$ means "given." Here "innocent" is shorthand for "did not leave the trace."

$$
P(\text{match}\mid\text{innocent}) \approx \frac{1}{1{,}000{,}000} \qquad P(\text{innocent}\mid\text{match}) \approx \frac{10}{11}
$$

A **flipped conditional** swaps the group you count inside with the thing you count.

The **prosecutor's fallacy** (a fallacy is a reasoning mistake) treats the chance of the evidence *given innocence* as if it were the chance of innocence *given the evidence*.

**The rule that carries over to any case:**

$$
\text{chance innocent, given a match}=\frac{\text{innocent matches}}{\text{innocent matches}+\text{true matches}}
$$

#### Worked Example: a locked storeroom

The same kind of trace is found in a storeroom. Other evidence shows that it was left by one of 1,000 staff who hold keys. The match chance is still 1 in 1,000,000.

| Step | Count | Why this step |
| --- | --- | --- |
| 1. Fix the group | 1,000 key holders | The other evidence rules out everyone else |
| 2. Innocent people | 999 | One of the 1,000 left the trace |
| 3. Innocent matches | $999 / 1{,}000{,}000 \approx 0.001$ | Apply the match chance only to innocent people |
| 4. True matches | 1 | The lab always matches the true source |
| 5. Innocent share of matches | $0.001 / 1.001 \approx 0.1\%$ | Now count inside the matches |

An average of 0.001 means that across 1,000 storerooms like this, you would expect about 1 innocent match in total.

The evidence against the matching person is now very strong. The prosecutor's figure is still wrong: the answer is about 1 in 1,000, not 1 in 1,000,000.

#### Faded Example: your turn

> [!question] Fill the blanks  
> A region has 4,000,000 residents. The match chance for an innocent person is 1 in 100,000. The true source lives there, the lab always matches that person, and nothing else is known.
>
> 1. Innocent people: 3,999,999
> 2. Expected innocent matches: ____
> 3. Total matches: ____
> 4. Chance a matching person is innocent: ____

> [!check]- Answer & Why  
> 2. **About 40**, because $3{,}999{,}999 / 100{,}000 \approx 40$.  
> 3. **About 41**, the 40 innocent matches plus the 1 true source.  
> 4. **40/41, about 98%.** You count inside the matches, so 41 is the denominator, not 4,000,000.

### First-Principles Mechanism & Misconceptions

#### Why the flip fails

Both questions count the same overlap: people who are innocent **and** match. They divide it by different groups. "All innocent people" is enormous, while "all matching people" is tiny. There is no reason the two shares should be equal.

This connects to last unit's terms. A match is a **positive result**, 1 in 1,000,000 is the **false-alarm rate**, and the **base rate** before any evidence is 1 true source in 10,000,000 residents.

#### Misconception: "One in a million match means one in a million chance of innocence"

> [!question] Predict  
> Suppose all 10,000,000 residents were tested. Could the prosecutor's sentence be true of every person who matched?

> [!check]- Answer & Why  
> **Refute:** about 11 people would match. The prosecutor could say of each one, "there is only a one in a million chance this person is innocent." But only one of them left the trace, so about 10 of the people described that way are innocent. The sentence cannot be right.
>
> **Repair:** say, "**If** Ravi did not leave the trace, the chance he would match anyway is 1 in 1,000,000." Then ask how many others could also match.

#### The opposite mistake: "So the match is worthless"

It is not. Before the match, Ravi's chance of being the source was 1 in 10,000,000. Afterwards it is about 1 in 11. That is strong evidence, but it is not enough by itself.

#### A bigger group does not rescue the argument

| People who could have left it | Expected innocent matches | Chance a matching person is innocent |
| --- | --- | --- |
| 1,000 | 0.001 | About 0.1% |
| 1,000,000 | 1 | About 50% |
| 10,000,000 | 10 | About 91% |
| 100,000,000 | 100 | About 99% |

Searching more people turns up more coincidental matches.

#### Boundary conditions: check these before using the numbers

- **Other evidence changes the group.** It has to be real evidence that narrows who could have done it. If police found Ravi only by searching a large list for a match, the match is the filter that picked him.
- **Lab mistakes count too.** A mix-up is another route to a false match, so the overall false-alarm rate can be higher than the quoted figure.
- **Relatives may differ.** For inherited features such as DNA, close relatives have a higher chance of matching than unrelated people.
- **Source is not the same as guilty.** Someone may have left a trace for an innocent reason. A match links a person to a trace and does not show that the person caused the harm.
- **"About 10" is an average.** One particular city could have somewhat more or fewer.

### Contrasting Cases

A subscription app reports: "80% of people who cancelled had opened the help page."

|  | Cancelled | Stayed | Total |
| --- | --- | --- | --- |
| Opened help | 400 | 3,600 | 4,000 |
| Did not open help | 100 | 5,900 | 6,000 |
| Total | 500 | 9,500 | 10,000 |

Of cancellers, $400/500 = 80\%$ opened help. Of help openers, only $400/4{,}000 = 10\%$ cancelled.

| Case | Claim | Verdict | What decides it |
| --- | --- | --- | --- |
| City trace | "Match, so 1 in a million innocent" | Flipped | 10 of about 11 matches are innocent |
| App report | "80% of help openers cancel" | Flipped | The data show 80% of cancellers opened help |
| Expert (non-example) | "1 in a million innocent people would match" | Not flipped | The stated group, innocent people, fits the number |

The app table does show an association: 10% of help openers cancelled, compared with about 1.7% of others. It does not show that the help page **causes** cancelling. A billing problem could send people to the help page and also make them cancel, which is a common cause.

### Exit Check (Unassisted Production)

Answer each one before opening it. If Question 1 is hard to explain, go back to the table in Step 3.

> [!question] 1. Mechanism recall  
> Why can "chance of a match if innocent" be tiny while "chance of innocence if matched" is large?

> [!check]- Answer & Why  
> They share a top number (innocent people who match) but have different denominators. One divides by all innocent people, a huge group. The other divides by all matching people, a small group that can consist mostly of innocent ones.

> [!question] 2. Discrimination  
> For each statement, say which group you are counting inside.
>
> a. "1 in 500 healthy people test positive."  
> b. "1 in 500 positive tests come from healthy people."  
> c. "A matching person is very unlikely to be innocent."

> [!check]- Answer & Why  
> a. **Healthy people.** This is the chance of a positive, given healthy.  
> b. **Positive tests.** This is the chance of healthy, given positive, the flip of (a).  
> c. **Matching people.** This is a claim about innocence given a match, and a match chance alone cannot support it.

> [!question] 3. Novel transfer  
> A school checks 50,000 essays, of which 100 were copied. Its software flags every copied essay and also flags 1 in 1,000 honest ones. A teacher says, "This essay was flagged, so there is a 99.9% chance it was copied." Judge the claim.

> [!check]- Answer & Why  
> **The claim is flipped.** Honest essays number 49,900, giving about 50 false flags. Add 100 true flags for about 150 in all. A flagged essay is honest with chance $50/150$, about 33%, so the chance it was copied is about **67%**, not 99.9%. The flag justifies a closer look, not a verdict.

> [!question] 4. Spiral link: "Of those who…"
>
|  | Late | On time | Total |
| --- | --- | --- | --- |
| Cycled | 6 | 54 | 60 |
| Did not cycle | 24 | 116 | 140 |
| Total | 30 | 170 | 200 |
>
> Find (a) of those who were late, the share who cycled, and (b) of those who cycled, the share who were late.

> [!check]- Answer & Why  
> a. $6/30 = 20\%$. "Those who were late" names the Late column.  
> b. $6/60 = 10\%$. "Those who cycled" names the Cycled row.
>
> The cell is the same and the denominator changes. That is the same move as separating the two courtroom questions.

### Retention Anchors

- **First question:** out of which group?
- **Flipped conditional:** same overlap, different denominator.
- **Prosecutor's fallacy:** reading $P(\text{match}\mid\text{innocent})$ as $P(\text{innocent}\mid\text{match})$.
- **Counting route:** fix the group → count innocent matches → add true matches → find the innocent share.
- **Causal edges:** larger group of innocent people searched → more coincidental matches. Better independent evidence → smaller group to consider.
- **Refuted:** "one in a million match" does not mean "one in a million chance of innocence."
- **Also refuted:** a match that is not proof can still be strong evidence.
