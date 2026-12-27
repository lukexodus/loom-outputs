## Hits by Accident: Visible Popularity

### Advance Organizer

**Where this fits.** You are in *Groups, Crowds, and Viral Spread*. The last unit followed people choosing one after another until copying locked in. This unit zooms out to a whole market with many options and many choosers.

**The problem it solves.** One song, snack, or video becomes a runaway hit while a similar one sinks. Was the winner much better, or could things easily have gone the other way?

**What you need from earlier units:**

- **Fair comparisons:** to learn what one thing does, change that thing and hold the rest alike.
- **Social proof:** a sign such as "Thousands sold" can lead people to treat others' choices as evidence about what is good.
- **Copying that locks in:** when the visible choices of earlier people outweigh a person's own private clue, later people copy, and an early run can carry the whole line.

> [!question] Entry Prediction  
> A website offers 48 songs by unknown bands. Visitors can listen to songs and download the ones they like. They are split by chance into groups:
>
> - One group sees only song and band names.
> - Eight other groups, kept separate from each other, also see how many times each song has been downloaded **by earlier visitors in their own group**. All counts start at zero.
>
> Compared with the names-only group, predict what happens in the eight groups:
>
> 1. Is the gap between popular and unpopular songs smaller, the same, or larger?
> 2. Is it easier or harder to say in advance which song will win?

> [!check]- Answer & Why  
> The gap is **larger**, and the winner is **harder** to predict.
>
> You might expect that seeing counts would help everyone find the good songs, so all eight groups would agree. Instead, whichever song got ahead early was shown as ahead, drew more listeners, and often got further ahead. Different songs got that early push in different groups.

### Intuition to Formalism

#### Concrete: the same start, run many times

This was a real study, known as MusicLab (Salganik, Dodds, and Watts, 2006), with 14,341 participants. Each of the eight groups is called a **world**: a separate copy of the market with the same songs and rules, and its own download counts.

```mermaid
flowchart TD
    P["Visitors to the music site"] --> R{"Random assignment"}
    R --> I["Independent market<br/>names only"]
    R --> S["Markets with visible counts"]
    S --> W1["World 1<br/>counts start at 0"]
    S --> W2["World 2<br/>counts start at 0"]
    S --> W8["Worlds 3 to 8<br/>counts start at 0"]
```

We can't rerun real history to see whether a hit would be a hit again. Parallel worlds let researchers do something close to that.

The study was run in two versions:

| Version | What visitors with counts saw | Result compared with the independent market |
| --- | --- | --- |
| 1 | Counts beside songs placed in shuffled order | More lopsided and less predictable |
| 2 | Counts, with songs listed from most to least downloaded | Both effects stronger still |

Version 1 is the cleaner test of counts alone, because song position was left to chance. Version 2 changes what people see in a bigger way: a number *and* a top spot.

#### Representational: worked example

The numbers below are **invented** to make the arithmetic easy. They are not the study's data. Three songs, 100 downloads in every market:

| Market | Song A | Song B | Song C |
| --- | --- | --- | --- |
| Independent 1 | **45** | 35 | 20 |
| Independent 2 | **43** | 36 | 21 |
| Independent 3 | **44** | 34 | 22 |
| Visible World 1 | **70** | 20 | 10 |
| Visible World 2 | 25 | **65** | 10 |
| Visible World 3 | **60** | 25 | 15 |

**Step 1: How lopsided is each kind of market?** Take the winner's share in each market and average them.

- Independent: $(45 + 43 + 44) / 3 = 44\%$
- Visible: $(70 + 65 + 60) / 3 = 65\%$

*Why this step:* the winner's share shows how much of all choosing one option captured. It rose by 21 percentage points, which is about a 48 percent increase ($21/44$).

**Step 2: How much do markets that started alike disagree?** For one song, subtract its lowest share from its highest.

| Song | Gap across independent markets | Gap across visible worlds |
| --- | --- | --- |
| A | $45 - 43 = 2$ points | $70 - 25 = 45$ points |
| B | $36 - 34 = 2$ points | $65 - 20 = 45$ points |
| C | $22 - 20 = 2$ points | $15 - 10 = 5$ points |

*Why this step:* even without counts, two groups never match exactly, because of chance variation. The independent markets show how big that ordinary wobble is. We compare three markets with three markets so that neither side has more chances to produce an extreme.

**Step 3: Draw the conclusion.** Visible counts went with a bigger winner **and** much more disagreement about how big each song became. Song C stayed low everywhere, so what people liked still mattered.

#### Abstract: the two ideas and the rule

- **Cumulative advantage:** being ahead *raises the chance* of being chosen next, so a lead tends to feed itself.
- **Outcome unpredictability:** markets that start the same end up with different results, beyond the ordinary wobble seen without influence.

> **Rule:** When each choice is shaped by the popularity built up so far, small early differences (partly chance) can be magnified. Expect winners that are **more lopsided** and that **vary more from world to world**.

This is a tendency across many runs. It does not guarantee that every single market will be extreme.

### First-Principles Mechanism & Misconceptions

#### Why a small lead can grow

```mermaid
flowchart LR
    C["Early lead<br/>(partly chance)"] --> V["Next visitor sees it<br/>(high count or top spot)"]
    V --> T["More likely to try it"]
    A["Song's appeal"] --> D["Download"]
    T --> D
    D --> L["Lead grows"]
    L --> V
```

1. **Nobody wants to try everything.** Listening to 48 songs takes effort, so people need a way to pick where to start.
2. **Counts act as social proof.** "Others downloaded this" looks like a useful hint. A later reanalysis of the study data found that the counts mainly steered which songs people *tried*, more than whether they downloaded a song after hearing it.
3. **The first counts rest on tiny samples.** A 5-to-3 lead may only reflect who happened to arrive first.
4. **The hint gets reused.** Later counts include choices that were themselves steered by earlier counts. So 500 downloads are not 500 fresh, separate judgments.

**Link to copying that locks in.** An information cascade is one way cumulative advantage can happen. Here people could still listen and judge for themselves, so the lead tilted choices without forcing everyone to copy.

**A trap to watch.** A growing gap in *counts* is not enough. If 45 percent of people pick A and 20 percent pick C regardless of what others do, A's lead grows from 25 downloads per 100 visitors to 250 per 1,000. That is ordinary adding up. Cumulative advantage requires the lead itself to change the next person's chance.

#### Misconception: "What goes viral is simply what is best"

> [!question] Predict  
> Suppose this belief is true. What should the eight visible worlds show about their winners?

> [!check]- Answer & Why  
> The same best song should win in all eight, since every world has the same songs and visitors were assigned by chance. Seeing counts should, if anything, help people find it faster.

**Refute.** The researchers used a song's success in the independent market as a yardstick of its appeal to these listeners. One song, "Lockdown" by 52metro, ranked 26th of 48 on that yardstick. In one visible world it finished 1st, and in another 40th.

**Repair.** Appeal tilts the odds but does not settle the result. In the study, the most appealing songs rarely did very badly and the least appealing rarely did very well. For the rest, a wide range of outcomes was possible.

**Don't swing to "it's all luck."** In a follow-up study, researchers flipped the displayed counts so that unpopular songs looked popular. The false leads lifted many of those songs for real. The very best songs, however, tended to climb back over time, and total downloads fell.

#### Where to be careful

- The effect needs a route from past popularity to the next chooser: a visible count, a ranked list, or a site that shows popular items more often.
- `[Inference]` It is likely to be weaker when quality is easy to check before choosing, or when people already know what they want.
- This study used free downloads of unknown bands. Its sizes should not be carried over to elections, groceries, or films with large advertising budgets.
- Knowing about cumulative advantage does not remove the counts from your screen. To change the effect across many choosers, change what they are shown, for example by hiding counts or shuffling the order.

### Contrasting Cases

The three situations below are invented.

|  | Library shelf | Recipe site | Heatwave drinks |
| --- | --- | --- | --- |
| What happens | A "Most borrowed" shelf displays last week's leaders | Recipes are sorted by number of saves | Iced tea outsells hot tea in every branch |
| Does being ahead raise the next chance? | Yes, leaders get the visible spot | Yes, leaders appear first | No sign of it; the weather explains the demand |
| Expected across separate copies | Different books could pull ahead | Different recipes could pull ahead | The same winner |
| Verdict | Candidate for cumulative advantage | Candidate for cumulative advantage | **Non-example:** lopsided but predictable |

"Lopsided" and "unpredictable" are separate questions. A market can have a huge winner that is the same every time, as with the iced tea.

#### Faded example: a snack launch

A delivery app tests three new flavors (invented numbers, 200 orders per group). Customers in one city are randomly assigned to four separate groups. Two groups see no sales badges. Two see running "sold" counts for their own group.

| Group | Mango | Lime | Ginger |
| --- | --- | --- | --- |
| No badge 1 | 90 | 70 | 40 |
| No badge 2 | 86 | 74 | 40 |
| Badge 1 | 140 | 40 | 20 |
| Badge 2 | 50 | 124 | 26 |

**Step 1 (done for you).** Winner's share without badges: $90/200 = 45\%$ and $86/200 = 43\%$, averaging $44\%$.

> [!question] Step 2  
> Find the average winner's share with badges, and the change in percentage points.

> [!check]- Answer & Why  
> $140/200 = 70\%$ and $124/200 = 62\%$, averaging $66\%$. That is **22 points** higher. Note that the two winners are different flavors. You take each group's own winner because the question is how concentrated that market became.

> [!question] Step 3  
> Compare Mango's gap between the two no-badge groups with its gap between the two badge groups. What does this tell you?

> [!check]- Answer & Why  
> Without badges: $45\% - 43\% = 2$ points. With badges: $70\% - 25\% = 45$ points. Mango's success depended far more on which world it was in. That fits greater outcome unpredictability. With only two groups of each kind, you would want replication before trusting the exact sizes.

> [!question] Step 4  
> Suppose instead that the two badge groups were in one city and the two no-badge groups in another. What goes wrong?

> [!check]- Answer & Why  
> City is now a confound. Tastes, prices, or delivery times could differ between cities and produce the difference. Random assignment within the same pool of customers makes such differences unlikely to line up with the badge.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain, as a chain of causes, why visible popularity can make hits both bigger and harder to predict.

> [!check]- Answer & Why  
> Early choices involve chance → one item gets a small lead → the lead is shown to later choosers → they are more likely to try it → it collects more choices → the lead grows. It is **bigger** because the advantage keeps feeding itself. It is **less predictable** because a different item can get the early lead in another world.

> [!question] 2. Discrimination  
> A video app shows **no view counts**, but it automatically places the most-watched clips at the top of everyone's screen. Can cumulative advantage occur?

> [!check]- Answer & Why  
> Yes. Past popularity still reaches the next viewer, through position instead of a number. A top spot makes a clip more likely to be watched, which helps it keep the spot. The viewer does not need to know the clip is popular.

> [!question] 3. Transfer  
> A crowdfunding site shows each project's number of backers and lists the most-backed first. A founder says: "Our project was fully funded and a similar one failed, so ours is clearly better." Give a rival explanation and a test.

> [!check]- Answer & Why  
> **Rival:** an early lead, perhaps from friends who backed on the first day, raised the project's position and count, which drew more backers. The projects could be about equally appealing. Other rivals, such as outside advertising, also need checking.
>
> **Test:** randomly assign visitors to several separate copies of the page with counts starting at zero, plus comparison copies with no counts and shuffled order. If your project wins in nearly every copy, including those without counts, the claim of stronger appeal gains support. If winners change across the copies with counts, one real-world success was weak evidence.

> [!question] 4. Spiral link  
> How is cumulative advantage related to an information cascade? Are they the same thing?

> [!check]- Answer & Why  
> They are related but not identical. In a cascade, people follow the visible history even when their own private clue points elsewhere. Cumulative advantage is the broader pattern in which being ahead raises the chance of being picked next. A cascade can cause it, but so can placement at the top of a list, which changes what people try while leaving them free to reject it.

### Retention Anchors

**Primitives**

- **Cumulative advantage:** being ahead raises the chance of getting further ahead.
- **Outcome unpredictability:** same starting setup, different results from world to world.

**Causal edges**

- Chance early lead → more visibility → more tries → bigger lead.
- Stronger popularity signal → in MusicLab, more lopsided and less predictable results.
- Appeal → better odds of success, with no guarantee.

**Diagnostic questions**

- Does past popularity reach the next chooser?
- Would the same item win if the market started again?
- What happens in a comparison market where nobody sees what others chose?

**Refuted**

- "The viral thing is simply the best thing."
- "So popularity is pure luck."
- "A growing gap in counts proves cumulative advantage."
