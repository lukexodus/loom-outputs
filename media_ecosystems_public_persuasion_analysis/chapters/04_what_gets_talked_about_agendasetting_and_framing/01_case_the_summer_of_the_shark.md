## Case: The Summer of the Shark

In July 2001, a bull shark attacked an 8-year-old boy, Jessie Arbogast, in shallow water near Pensacola, Florida. Shark attacks, normally a quiet topic, then took over national news. *Time* magazine gave the season a name that stuck: "The Summer of the Shark." [Fox News](https://www.foxnews.com/story/shark-attacks-were-down-in-2001-believe-it-or-not)[eurekalert](https://www.eurekalert.org/pub_releases/2003-02/uof-wsa020503.php)

Imagine watching that summer. One week brings a new bite, the next an aerial shot of sharks offshore, then a debate about what should be done. Would you let your children swim?

### Advance Organizer

**Where you are:** Chapter 4 of 9, "What Gets Talked About," unit 26 of 55. Earlier chapters followed money and spread. This one starts asking how the *amount* of attention to a topic relates to the world.

**Two quick refreshers:**

- A **count** says how many. A **base rate** compares that count with how many chances there were for the thing to happen.
- An ad-funded outlet has **two customers**: the audience, who give attention, and advertisers, who pay to reach it.

**Problem this unit solves:** when a topic is suddenly everywhere, how do you check whether the thing itself is happening more often?

> [!question] Entry Prediction  
> Compared with 2000, what do you think happened to the worldwide number of unprovoked shark attacks in 2001?
>
> (a) It rose sharply. (b) It rose a little. (c) It stayed flat or fell.
>
> Pick one, and write down what your guess is based on.

> [!check]- Answer & Why  
> **(c).** The International Shark Attack File, a long-running research record of attacks, reported 76 unprovoked attacks in 2001, down from 85 in 2000, with deaths falling from 12 to 5. "Unprovoked" means the person had not provoked the shark.  
> [news.ufl.edu](https://archive.news.ufl.edu/articles/2002/02/summer-of-the-shark-in-2001-more-hype-than-fact-new-numbers-show.html)  
> If you chose (a) or (b), check your basis. If it was "there was so much news about it," that is the exact shortcut this unit takes apart.

### Concrete-to-Abstract Model

#### Concrete: what was on the evening news

Here are minutes of coverage on the ABC, CBS and NBC evening newscasts from August 13 to September 10, 2001, as measured by the Tyndall Report, a TV news monitor: [universityofleeds.github.io](https://universityofleeds.github.io/philtaylorpapers/pmt/exhibits/1760/Eisman2.pdf)

| Topic | Minutes |
| --- | --- |
| Western wildfires | 40 |
| A missing Washington intern | 35 |
| **Sharks** | **20** |
| Israeli-Palestinian conflict | 18 |

Sharks received more network time than a major armed conflict in that window.

George Burgess, who directed the attack file, noted that incidents arrived about every two weeks, and that calls came even from radio shows in inland states with no sharks. [unisci](https://unisci.com/stories/20021/0220024.htm)

#### Three new terms

- **Coverage volume:** how much news is produced about a topic in a set period, counted as stories, minutes or a share of all news.
- **Underlying event trend:** whether the actual events are rising, flat or falling, counted by a method that does not depend on the news, over matching periods.
- **Coverage-reality gap:** the mismatch between how coverage changed and how events changed.

#### Structure: two paths out of the same ocean

```mermaid
flowchart TD
    E["Events in the water"] --> R["Research file counts every known case"]
    R --> T["Underlying event trend"]
    E --> S["A few striking cases"]
    S --> C["Coverage volume"]
    S --> F["Follow-ups, sightings, debates"]
    F --> C
    C --> A["Audience attention"]
    A --> M["Ad impressions to sell"]
    M -. "incentive to run more (inferred)" .-> F
    T --> G["Compare: coverage-reality gap"]
    C --> G
```

The left-hand logic of research is "count every case once." News does not work that way. One attack can produce dozens of stories, another attack may produce none, and a sighting with no attack can still become a story.

#### Why the loop can run

A network sells audience attention to advertisers. A story that holds viewers creates ad impressions, which gives a reason to run a follow-up. That is a **reinforcing loop**.

`[Inference]` This incentive helps explain how coverage can grow without more attacks. The evidence here does not show that any newsroom chose shark stories for revenue reasons.

> **Invariant:** Coverage volume tells you what news producers made. It does not, by itself, tell you how often the event happened.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: measuring the gap

We want coverage and events compared across the **same two years**. The best matched figures I found compare summer 2001 with 2002.

**Step 1: Choose a coverage measure.** Burgess reported 600 inquiries to the attack file in the three months of that summer, about the total for the following year. [sciencedaily](https://www.sciencedaily.com/releases/2003/02/030206075725.htm)

*Why this needs care:* inquiries are not news stories. They are a **proxy**, a stand-in that we hope moves with media attention.

**Step 2: Match the time units.**

- Summer 2001: $600 \div 3 = 200$ per month.
- 2002: $600 \div 12 = 50$ per month.
- Coverage ratio (2001 compared with 2002): $200 \div 50 = 4$.

*Why:* 600 in three months and 600 in twelve months are very different intensities.

**Step 3: Count events from the independent record.** The same release gives 72 attacks for 2001 and 60 for 2002. [sciencedaily](https://www.sciencedaily.com/releases/2003/02/030206075725.htm)

- Event ratio: $72 \div 60 = 1.2$.

*Why 72 and not 76?* The file revises totals as cases are reviewed. Compare figures published at the same time.

**Step 4: Compare the ratios.**

- Gap: $4 \div 1.2 \approx 3.3$.

Attention ran about four times higher, while attacks were only 1.2 times higher. A gap of 1 would mean they moved together. This "ratio of ratios" is a simple working tool for this unit, not an official statistic.

**Step 5: State the limits.** The proxy is rough, and it sets a summer rate against a full-year average, so seasons are mixed in. Treat 3.3 as an indication of direction and rough size.

#### Check the baseline

The answer to "did attacks rise?" depends on what you compare with.

| 2001 compared with | What the record showed |
| --- | --- |
| 2000 (85 attacks) | 76 attacks, about 11% fewer |
| 1990s yearly average (54) | 76 attacks, about 41% more |

The year 2000 had been a record high at the time it was announced, and the 1990s average was 54 (these were early figures, later open to revision). So "2001 was not a surge over 2000" is accurate. "Shark attacks had never risen" would be wrong. [news.ufl.edu](https://archive.news.ufl.edu/articles/2001/02/uf-study-shows-all-time-high-number-of-shark-attacks-last-year.html)[CBS News](https://www.cbsnews.com/news/where-sharks-attack)

#### Count is not risk

Personal risk is closer to *attacks ÷ swims*. I have no swimmer counts for these years. `[Inference]` Since attacks fell about 11% from 2000 to 2001, risk per swim could have risen only if swimming had fallen by more than that.

#### Faded practice (invented numbers)

A city's news carries 5 dog-bite stories in spring and 30 in summer. Both periods are three months. Hospital records show 40 bites in spring and 38 in summer.

> [!question] Fill the blanks
>
> 1. Coverage ratio = ____
> 2. Event ratio = ____
> 3. Gap = ____
> 4. One more thing you would check before saying "the city got no more dangerous for dogs' neighbors": ____

> [!check]- Answer & Why
>
> 1. $30 \div 5 = 6$.
> 2. $38 \div 40 = 0.95$.
> 3. $6 \div 0.95 \approx 6.3$.
> 4. Any one of: a longer baseline (was spring unusually high?), the same season last year, how many people and dogs were around (base rate), or whether bites became more severe.
>
> **Why:** the ratios show that coverage and recorded bites parted ways. They do not settle individual risk, which also needs a denominator.

#### Misconception repair

**"The amount of news about a danger tracks how often it happens."**

The shark case breaks this. Coverage depends on **events** and also on **how many stories each event gets**. The second part can swing widely while the first barely moves.

Three traps to avoid when you correct it:

- **"So the stories were fake."** Individual attacks were real. True stories can still add up to a misleading sense of frequency.
- **"So news always exaggerates."** Gaps can run the other way too: a harm can grow while coverage stays thin.
- **"This is a social media algorithm problem."** Ranked social feeds were not part of the 2001 news system. Ranking can affect what spreads, but a coverage-reality gap does not require it.

A further limit: heavy coverage shows that people had many chances to be **exposed**. It does not show what they came to **believe**, or whether they stopped swimming. Burgess judged that the public saw 2001 as a big attack year, but that is an expert's reading. Measuring belief or behavior needs its own evidence.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In three or four sentences, explain to a friend how shark coverage could surge while attacks fell compared with the year before. Use the idea of two customers.

> [!check]- Answer & Why  
> A strong answer has this chain: a striking case draws attention; attention can be sold to advertisers; that rewards follow-ups, sightings and debates; so stories per event rise even if events do not.
>
> **Why it matters:** "the media hyped it" only names the result. The chain shows a mechanism you can look for elsewhere. A complete answer also says the revenue motive is an inference unless there is evidence about newsroom decisions.

> [!question] 2. New case (invented)  
> Videos of phones catching fire flood a video app. News stories about phone fires go from 12 in March to 180 in April. Fire department records show 9 phone fires in March and 8 in April. A commentator says: "Phones are suddenly dangerous, and everyone is now afraid to charge them overnight."
>
> (a) Compute the gap. (b) Judge each half of the claim. (c) Name one further piece of evidence for each half.

> [!check]- Answer & Why  
> **(a)** Coverage ratio $180 \div 12 = 15$. Event ratio $8 \div 9 \approx 0.89$. Gap $15 \div \frac{8}{9} \approx 17$.
>
> **(b)** "Suddenly dangerous" is not supported by these records. "Everyone is afraid" is not tested at all, because story counts measure neither belief nor behavior.
>
> **(c)** For danger: a longer run of fire records and the number of phones in use. With counts this small, a change of one fire tells you very little about trend. For fear and behavior: a survey with a before or comparison group, or data on how people actually charge their phones.
>
> **Why:** you separated three things that the commentator blended: what was published, what happened, and what people did about it. Also watch the videos themselves, since many views of one fire are still one fire.

### Retention Anchors

**Core primitives**

- **Coverage volume:** how much news was made.
- **Underlying event trend:** what independently counted events did.
- **Coverage-reality gap:** how far the two moved apart.

**Causal edges**

- Striking case -> more stories per event -> coverage rises.
- Audience attention -> ad impressions -> incentive to follow up (a possible reinforcing loop).

**Four-step check**

1. Count the coverage.
2. Count the events from a source that does not depend on the news.
3. Match periods, definitions and publication dates, then compare ratios.
4. Ask what the baseline and the denominator are.

**Boundary conditions**

- A gap does not mean the stories were false.
- A flat count does not prove flat risk.
- Coverage does not prove belief or behavior.
- With small counts or a single comparison year, hold conclusions loosely.

**One line to keep:** *A louder topic is not necessarily a more frequent event.*
