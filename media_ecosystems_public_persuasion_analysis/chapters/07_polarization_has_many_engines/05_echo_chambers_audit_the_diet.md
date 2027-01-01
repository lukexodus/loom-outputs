## Echo Chambers: Audit the Diet

### Advance Organizer

**Goal.** Given a table of people's news visits, you will measure how mixed each person's news is and find who produces most of the partisan traffic.

**What you already have**

- **Counts, shares and base rates (ch00.it03):** a share is a part divided by its whole, so always ask what the whole is.
- **Rising Before the Feeds (ch07.it03):** polarization that was already rising before social feeds cannot have been started by them.

**Use this procedure when** someone claims that "people only see their own side", "the algorithm has trapped users", or "this audience is sealed off".

**Two new terms**

- **Echo chamber:** a news diet drawn almost entirely from one's own political side, with very little from the other side getting in.
- **Cross-cutting exposure:** the news a person meets from sources that lean toward the *other* side.

> [!question] Entry Prediction  
> Five people made 340 news visits in a month. **54%** of all those visits went to outlets leaning toward one camp, called Green. A headline says: "This group lives in a Green echo chamber."
>
> How many of the five do you think are in one? What might the 54% be hiding?

> [!check]- Answer & Why  
> The 54% alone cannot tell you. All five people might each get 54% from Green outlets, or one very heavy reader might supply most of the Green visits. A total for the group counts **visits**, while an echo chamber describes **a person**. You need one row per person, which the worked example provides.

### Conceptual Why + Worked Example

#### The raw table

A town has two political camps, Blue and Green. Outlets lean Blue, lean Green, or are **mixed** (they draw on both sides and lean clearly toward neither). All numbers here are invented for practice.

| Person (own camp) | Blue outlets | Mixed outlets | Green outlets | Total visits |
| --- | --- | --- | --- | --- |
| Ana (Blue) | 6 | 12 | 2 | 20 |
| Ben (Green) | 6 | 18 | 6 | 30 |
| Carla (Blue) | 18 | 18 | 4 | 40 |
| Dina (Green) | 2 | 36 | 12 | 50 |
| Elmer (Green) | 4 | 36 | 160 | 200 |
| **All** | **36** | **120** | **184** | **340** |

#### Step 1: Relabel each row from that person's point of view

- **Like-minded:** outlets leaning toward the person's own camp.
- **Mixed:** outlets leaning clearly toward neither.
- **Cross-cutting:** outlets leaning toward the other camp.

*Why:* the same Green outlet is like-minded for Ben but cross-cutting for Ana. An outlet's lean alone does not tell you what it is to the reader.

#### Step 2: Turn counts into shares, one person at a time

$$
\text{share} = \frac{\text{visits in that bucket}}{\text{that person's total visits}}
$$

| Person | Like-minded | Mixed | Cross-cutting |
| --- | --- | --- | --- |
| Ana | 6/20 = 30% | 60% | 2/20 = 10% |
| Ben | 6/30 = 20% | 60% | 6/30 = 20% |
| Carla | 18/40 = 45% | 45% | 4/40 = 10% |
| Dina | 12/50 = 24% | 72% | 2/50 = 4% |
| Elmer | 160/200 = 80% | 18% | 4/200 = 2% |

*Why:* shares let you compare a person with 20 visits to a person with 200. The three shares must add to 100%, which catches arithmetic slips.

#### Step 3: Apply a stated cutoff

This unit's working rule flags an echo chamber only when **both** are true:

1. The like-minded share is **more than 75%**.
2. The cross-cutting share is **less than 10%**.

The cutoffs are a choice, not a law of nature, so always report them with your result.

```mermaid
flowchart TD
    A["One person's news visits"] --> B["Sort by this person's camp:<br/>like-minded, mixed, cross-cutting"]
    B --> C{"Like-minded over 75%?"}
    C -- No --> N["Not flagged"]
    C -- Yes --> D{"Cross-cutting under 10%?"}
    D -- No --> N
    D -- Yes --> E["Flag as echo chamber"]
```

*Why two conditions:* Dina sees little from the other side (4%), but 72% of her visits go to mixed outlets. Low cross-cutting exposure is **not** the same as a diet full of one's own side.

**Result:** only Elmer is flagged, which is 1 of 5 people (20%).

#### Step 4: Find who drives the partisan traffic

Here **partisan visits** means visits to Blue or Green outlets, leaving out mixed ones.

| Person | Partisan visits | Share of all partisan visits | Share of people |
| --- | --- | --- | --- |
| Ana | 8 | 4% | 20% |
| Ben | 12 | 5% | 20% |
| Carla | 22 | 10% | 20% |
| Dina | 14 | 6% | 20% |
| Elmer | 164 | 75% | 20% |
| **All** | **220** | **100%** | **100%** |

*Why:* traffic counts visits, so a heavy reader weighs far more than a light one. Comparing the last two columns exposes **concentrated exposure**: a few people accounting for much of the total.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 190" role="img" aria-label="Elmer is one fifth of people but about three quarters of partisan visits">  
<title>People versus partisan visits (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="190" fill="`#ffffff`" />  
<text x="10" y="22" font-size="14" font-weight="bold" fill="`#111111`">One person, most of the partisan traffic (svg_diagram)</text>  
<text x="10" y="67" font-size="13" fill="`#111111`">People (5)</text>  
<g stroke="`#ffffff`" stroke-width="2">  
<rect x="130" y="45" width="400" height="34" fill="`#b8b8b8`" />  
<rect x="530" y="45" width="100" height="34" fill="`#c2410c`" />  
<line x1="230" y1="45" x2="230" y2="79" />  
<line x1="330" y1="45" x2="330" y2="79" />  
<line x1="430" y1="45" x2="430" y2="79" />  
</g>  
<g font-size="12" text-anchor="middle" fill="`#111111`">  
<text x="180" y="67">Ana</text>  
<text x="280" y="67">Ben</text>  
<text x="380" y="67">Carla</text>  
<text x="480" y="67">Dina</text>  
<text x="580" y="67" fill="`#ffffff`">Elmer 20%</text>  
</g>  
<text x="10" y="132" font-size="13" fill="`#111111`">Partisan visits</text>  
<rect x="130" y="110" width="127" height="34" fill="`#b8b8b8`" />  
<rect x="257" y="110" width="373" height="34" fill="`#c2410c`" />  
<g font-size="12" text-anchor="middle">  
<text x="193" y="132" fill="`#111111`">Other four 25%</text>  
<text x="443" y="132" fill="`#ffffff`">Elmer 75%</text>  
</g>  
<text x="130" y="172" font-size="12" fill="`#111111`">Same five people, two different wholes: heads and visits.</text>  
</svg>

#### Step 5: Write the finding

> "Using cutoffs of over 75% like-minded and under 10% cross-cutting, 1 of 5 people is in an echo chamber. That person makes 75% of the partisan visits. The table shows what people visited, not what they came to believe."

Now the headline's 54% makes sense. Green outlets got 184 of 340 visits. Remove Elmer and they get 24 of 140, or about **17%**.

#### Check the myth against tracked data

**Misconception: "Most people live inside sealed echo chambers."** The studies below do not support it.

- **News audiences:** a 2022 Reuters Institute review reported that UK studies put roughly 6 to 8 percent of the public in partisan online news echo chambers. [electionlawblog](https://electionlawblog.org/2022/echo-chambers-filter-bubbles-and-polarisation-a-literature-review/)
- **Web tracking:** Andrew Guess's study of Americans in 2015 and 2016 found that most people's diets were fairly moderate, while a small group of partisans produced an outsized share of visits to slanted sites. [krishi.icar.gov.in](https://krishi.icar.gov.in/ohs-2.3.1/index.php/record/view/917718)
- **Facebook, 2020:** the middle user got 50.4% of content from like-minded sources and 14.7% from cross-cutting ones, and only 20.6% of users got more than three quarters from like-minded sources. [nature](https://www.nature.com/articles/s41586-023-06297-w)

So the accurate picture is not "everyone is balanced". Leaning toward one's own side is common, but the extreme version belongs to a minority.

**Link back to the Internet Research Agency case (ch05.it05).** The same lopsided shape appeared there: on Twitter in 2016, 1% of users in the study received 70% of exposures to the agency's accounts, mostly strong Republicans. A large total did not mean evenly spread reach. [mediawell.ssrc.org](https://mediawell.ssrc.org/?p=74557)

### Faded Example

Same camps, same cutoffs, new people.

| Person (own camp) | Blue | Mixed | Green | Total |
| --- | --- | --- | --- | --- |
| Fe (Blue) | 10 | 28 | 2 | 40 |
| Gio (Green) | 5 | 20 | 25 | 50 |
| Hana (Blue) | 85 | 10 | 5 | 100 |
| Ivo (Green) | 1 | 8 | 1 | 10 |

**Done for you:** Fe is 25% like-minded, 70% mixed and 5% cross-cutting, so she is not flagged. Ivo is 10%, 80% and 10%, so he is not flagged.

> [!question] Fill the missing steps
>
> 1. Gio's three shares are ___, ___, ___. Flagged?
> 2. Hana's three shares are ___, ___, ___. Flagged?
> 3. Total partisan visits for all four: ___
> 4. The top driver is ___, with ___% of partisan visits, while being ___% of the people.

> [!check]- Answer & Why
>
> 1. **Gio:** 50% like-minded, 40% mixed, 10% cross-cutting. Not flagged, because 50% is not above 75%. As a Green reader, his 25 Green visits are the like-minded ones.
> 2. **Hana:** 85%, 10%, 5%. Flagged, because both conditions hold. As a Blue reader, her Blue visits are like-minded.
> 3. **134:** Fe 12 + Gio 30 + Hana 90 + Ivo 2. Mixed visits are left out.
> 4. **Hana, about 67%** (90/134), while being **25%** of the people. The whole for traffic is partisan visits, and the whole for people is 4.

### Boundary Conditions & Failure Modes

| Where it breaks | Why | What to do |
| --- | --- | --- |
| Lean is judged per outlet | One outlet can publish items that lean in different ways | Say that you measured sources, not individual stories |
| People report their own habits | Memory of news use is unreliable | Prefer recorded visits when available |
| Only one app or website is tracked | TV, radio, family and other apps are missing | Name the slice you measured |
| A cutoff is close | A small change can flip a person's label | Report results at nearby cutoffs |
| A camp cannot be assigned | "Like-minded" has no meaning without the reader's side | Report outlet lean only |
| The minority looks tiny | A small rate of a huge audience is still many people | Give both the rate and the count |

#### Exposure is not persuasion

A visit shows that something was reachable on screen. It does not show belief, attitude change or action.

In a 2020 experiment, researchers cut Facebook users' like-minded content by about a third for three months and found no measurable change in eight attitude measures, including affective polarization (dislike of the other side). [nature](https://www.nature.com/articles/s41586-023-06297-w)

This does not prove that feeds never matter. It tested one platform, one period and a reduction rather than an increase. It does warn against the idea that content pours straight into minds, or that ranking alone explains polarization.

#### Do not compare unlike measures

The UK news figure and the Facebook figure use different wholes and different rules. Facebook's measure covered friends, Pages and groups across all kinds of content, not only news outlets. Never subtract one percentage from the other as if they measured the same thing.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Use this unit's cutoffs.
>
| Person (own camp) | Blue | Mixed | Green |
| --- | --- | --- | --- |
| Jo (Blue) | 2 | 15 | 3 |
| Kit (Green) | 3 | 12 | 45 |
| Lia (Blue) | 64 | 14 | 2 |
| Max (Green) | 16 | 20 | 4 |
>
> 1. Give each person's like-minded and cross-cutting shares.
> 2. Who is flagged?
> 3. What share of partisan visits do the top two drivers produce?
> 4. Is any label fragile?

> [!check]- Answer & Why
>
| Person | Total | Like-minded | Cross-cutting | Partisan visits |
| --- | --- | --- | --- | --- |
| Jo | 20 | 10% | 15% | 5 |
| Kit | 60 | 75% | 5% | 48 |
| Lia | 80 | 80% | 2.5% | 66 |
| Max | 40 | 10% | 40% | 20 |
>
> **Flagged:** Lia only, or 1 of 4 (25%).
>
> **Top two:** Lia and Kit produce 114 of 139 partisan visits, about **82%**, while being 50% of the people.
>
> **Fragile label:** Kit sits exactly at 75%, and the rule says *more than* 75%. With "75% or more", the result becomes 2 of 4 (50%). One person doubles the headline figure, so report the cutoff.
>
> **Also notice:** Max reads more from the other camp than from his own. Belonging to a camp does not fix a person's diet.

> [!question] New case  
> A video app faces criticism. A report says: "68% of 10,000 political video views went to Orange-camp channels. Our algorithm has trapped the country in Orange echo chambers."
>
> Further data:
>
| Group | Users | Political views | Views of Orange channels |
| --- | --- | --- | --- |
| Heavy users | 50 | 6,000 | 5,700 |
| Everyone else | 800 | 4,000 | 1,100 |
>
> What can you conclude, and what is still missing?

> [!check]- Answer & Why  
> **Concentration:** heavy users are 50 of 850 (about 6%) but supply 60% of all political views and 5,700 of 6,800 Orange views (about **84%**).
>
> **The rest:** 1,100 of 4,000 views is 27.5% Orange. This is far from the 68% headline, which the heavy users pull upward.
>
> **Echo chambers:** you still cannot count them. You need each user's own camp and three shares. A group figure of 95% Orange (5,700/6,000) does not show that every heavy user is at 95%, or that they are Orange supporters.
>
> **The algorithm claim:** the table has no comparison group. Heavy users might seek out Orange channels themselves, the ranking might push them, or both. Randomly assigning users to different feeds would help separate these.
>
> **Persuasion:** views show exposure only. Nothing here measures a change in belief, attitude or behavior.

### Retention Anchors

**Decision triggers**

- You see "X% of all views or visits": ask for the per-person spread.
- You see "people only see their own side": ask for the cross-cutting share and the mixed share.
- You see "echo chamber": ask for the cutoff.

**Invariants**

- Like-minded + mixed + cross-cutting = 100% for each person.
- Like-minded and cross-cutting depend on the reader's camp.
- Share of traffic and share of people are different wholes.

**Common error traps**

- Treating a pooled total as a description of a typical person.
- Reading low cross-cutting exposure as proof of an echo chamber.
- Counting mixed outlets as like-minded.
- Jumping from what people saw to what they now believe.
- Replacing "everyone is sealed in" with "nobody is". A concentrated minority can be real and large in number.

**One line to keep:** sort by the reader, measure each diet, then see who produces the traffic.
