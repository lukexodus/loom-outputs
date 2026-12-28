## Cheap Talk versus Costly Signals

### Advance Organizer

In *Deriving How Believable a Threat Must Be*, you found that a challenger holds back only if its estimate $p$ of resistance is above the **credibility threshold**:

$$
p^* = \frac{G - W}{G - F}
$$

Here $G$ is the challenger's payoff if nobody resists, $W$ its payoff for waiting, and $F$ its payoff if it acts and is resisted.

That leaves a problem: **where does $p$ come from?** A defender who will fight wants to be believed. A defender who will *not* fight also wants to be believed. This unit shows how to tell which words and actions should move $p$, and by how much.

> [!question] Entry Prediction  
> Varda is thinking about seizing a small island held by Kesh. You advise Varda. In one week, you see three things:
>
> 1. Kesh's leader says on television that any invader "will be turned to ash."
> 2. Kesh's parliament unanimously votes that the island belongs to Kesh.
> 3. Without any announcement, Kesh calls up 40,000 **reservists** (part-time soldiers brought back to duty), pulling them from their jobs at great daily expense.
>
> Rank these by how much each should raise your estimate that Kesh will resist. Write down your reason before opening the answer.

> [!check]- Answer & Why  
> The call-up (3) ranks first. The speech (1) and the vote (2) should move you very little.
>
> The reason is not that actions always beat words. A Kesh that secretly plans to give up the island could easily make the speech and hold the vote. It would be much less willing to pay for the call-up.

### Intuition to Formalism

#### Concrete: two kinds of Kesh

You cannot read Kesh's mind. There are two possibilities:

- **Resolved Kesh** will actually fight for the island.
- **Bluffing Kesh** wants you to think it will fight, but does not intend to.

A **bluff** is a claim or show of willingness that the sender does not intend to back up.

#### Representational: count the crises

Use **likelihood as counts**. Imagine 100 crises like this one. In 40, Kesh is resolved, and in 60 it is bluffing. This 40% is your **base rate**, your estimate before seeing anything new. All these numbers are invented for teaching.

| What you see | Resolved Kesh does it | Bluffing Kesh does it | Share of senders who are resolved |
| --- | --- | --- | --- |
| Fiery speech | 36 of 40 (90%) | 54 of 60 (90%) | 36 of 90 = **40%** |
| Reserve call-up | 30 of 40 (75%) | 6 of 60 (10%) | 30 of 36 = **83%** |

The speech leaves you exactly where you started. Both kinds of Kesh make it equally often, so hearing it cannot help you tell them apart.

```mermaid
flowchart TD
    A["100 crises like this one"] --> R["40 resolved"]
    A --> B["60 bluffing"]
    R --> RM["30 call up reserves"]
    R --> RN["10 do not"]
    B --> BM["6 call up reserves"]
    B --> BN["54 do not"]
    RM --> S["36 call-ups seen: 30 resolved, 83%"]
    BM --> S
```

#### Worked example: does Varda act?

Suppose Varda gets $G = 30$ from an unopposed seizure, $W = 0$ from waiting, and $F = -20$ if Kesh fights.

1. **Find the credibility threshold**, because it tells you how sure Varda must be of resistance before holding back: $p^* = \frac{30 - 0}{30 - (-20)} = 0.60$.
2. **Check the starting estimate.** $0.40 < 0.60$, so Varda acts.
3. **Update on the speech.** The estimate stays at $0.40$, so Varda still acts.
4. **Update on the call-up.** The estimate becomes $0.83 > 0.60$, so Varda waits.

This is **deterrence as changing the calculation**. The call-up deterred by changing what Varda expects to happen. A real call-up can also make the seizure harder (**deterrence by denial**), which would change Varda's payoffs too.

#### Abstract: the rule

- **Cheap talk** is a message that costs the sender little or nothing extra to send, whether or not they mean it.
- **Costly signal** is an action or message with a price that makes a bluffer noticeably less likely to send it than a resolved sender.

"Cheap" describes the price of sending. It says nothing about how loud or frightening the message sounds.

To measure how much something should move you, compare:

$$
\text{send ratio} = \frac{\text{share of resolved senders who do it}}{\text{share of bluffers who do it}}
$$

A ratio of 1 means no change. A ratio above 1 raises your estimate, and a ratio below 1 lowers it. The speech scores $90/90 = 1$. The call-up scores $75/10 = 7.5$.

**The invariant question: would a bluffer also send this, and how often?**

#### Worked judgment, then your turn

Intelligence analysts write judgments so that others can attack the weak point. Here is one for the call-up:

- **Observation:** Kesh has called up 40,000 reservists.
- **Inference:** Resistance is now more likely than it was last week.
- **Assumption:** A bluffing Kesh would rarely pay for this.
- **What would break it:** Learning that Kesh calls up these reservists every spring. Then both kinds of Kesh would do it, and the send ratio would be about 1.

> [!question] Faded Example  
> Kesh now moves field hospitals to the coast facing Varda. Of 40 resolved cases, 24 do this. Of 60 bluffing cases, 9 do.
>
> Starting again from 40% (ignore the call-up), find the send ratio and the new estimate. Does Varda, with $p^* = 0.60$, wait? Then name the key assumption.

> [!check]- Answer & Why
>
> - **Send ratio:** $(24/40) \div (9/60) = 0.60 \div 0.15 = 4$.
> - **New estimate:** $24 / (24 + 9) = 24/33 \approx 73\%$.
> - **Decision:** $73\% > 60\%$, so Varda waits.
> - **Key assumption:** bluffers seldom move hospitals, for instance because it is expensive and disruptive. If the move were part of a routine exercise, the judgment would fail.
>
> Do not simply add this to the call-up result. The two moves may be parts of one plan, so the second may tell you little that is new.

### First-Principles Mechanism & Misconceptions

#### Why talk is often cheap in a crisis

1. Resolved and bluffing defenders both want you to believe they will resist.
2. Saying so costs almost nothing.
3. No higher enforcer punishes a false threat (**anarchy**).
4. So both say it, and the words cannot separate them.

A cost helps only if it **separates** the two. A resolved sender expects to need those troops. A bluffer pays the bill only for the chance of fooling you, so more bluffers decide it is not worth it. Cost is also relative: a flight that strains a small air force may be trivial for a large one.

> [!question] Predict  
> Kesh's leader now gives a far more extreme speech, promising to destroy Varda entirely, and repeats it daily for a month. Should your estimate of resistance rise sharply?

> [!check]- Answer & Why  
> **No.** Extra volume and repetition cost almost nothing, so a bluffer can match them.
>
> **Refute:** "Louder or more extreme means more credible" confuses how *alarming* a message is with how *informative* it is. A threat that would be ruinous for Kesh to carry out may even be harder to believe.
>
> **Repair:** Ask what this sender is doing that a bluffer probably would not.

#### Where the rule has limits

- **Cheap does not mean false.** A sincere state can use cheap talk. The words alone just may not prove sincerity.
- **Some cheap talk informs.** "We will not fight over that reef" is free to say, but a resolved defender would be unlikely to say it. Messages also inform when both sides want the same thing, such as avoiding an accidental ship collision.
- **Words can carry costs.** If backing down visibly or being caught lying hurts later, the talk is no longer entirely cheap. Some research also finds that even costless statements can convey information when making a threat carries its own strategic risks. [typeset](https://typeset.io/pdf/diplomatic-calculus-in-anarchy-how-communication-matters-4f0esrzev2.pdf)
- **Costly does not mean certain.** In the table, 6 bluffers still paid for a call-up.
- **No signal does not prove weakness.** A state may deliberately look weak, for example to gain surprise if war comes. [pages.ucsd.edu](https://pages.ucsd.edu/~bslantchev/published/pdf/FeignWeak-W046.pdf)

The next unit looks at the different ways a state can create these costs.

### Contrasting Cases

#### A. A treaty promise: the Kellogg-Briand Pact

This 1928 agreement renounced war. Its first fifteen signers included Japan, and it did not say what would happen to a state that waged war, or who would punish it. When Japan invaded the Chinese region of Manchuria in 1931, neither the League of Nations nor the United States acted to enforce the pact. [history.state.gov](https://history.state.gov/milestones/1921-1936/kellogg)[worldhistory](https://www.worldhistory.org/Kellogg-Briand_Pact/)

A signature cost little, so it revealed little about who would keep the promise. International law can state obligations, but it has no world government behind it to enforce them. This does not show that every treaty is empty.

#### B. Words against preparations: Russia and Ukraine, 2021–22

Here the question is whether a state will *attack*, but the same test applies. Russian leaders repeatedly denied plans to invade. Meanwhile Russia massed more than 100,000 troops and added blood and other medical supplies for treating casualties. [Facebook Twitter Tumblr Close Skip to main content +2](https://www.factcheck.org/2022/02/russian-rhetoric-ahead-of-attack-against-ukraine/)

A state planning to attack and a state not planning to could both issue a denial. The second would be less likely to make such preparations. In early February, US officials said their intelligence had not determined whether Putin had decided to invade. That keeps **capability** separate from **intention**. Russia invaded on 24 February. [themoscowtimes](https://www.themoscowtimes.com/2022/02/06/us-officials-say-russia-preparing-full-scale-invasion-of-ukraine-a76274)

#### C. A cheap message that was not empty: Korea, 1950

China's foreign minister told India's ambassador that China would send troops if UN forces crossed the 38th parallel, the line dividing North and South Korea. US-led forces crossed anyway, and China intervened that month. A private warning passed through a third country was easy to doubt, but doubting it was not the same as disproving it. Historians still disagree about what the warning was meant to do. [history.state.gov](https://history.state.gov/historicaldocuments/frus1950v07/d589)[blogs.shu.edu](https://blogs.shu.edu/journalofdiplomacy/files/2018/04/Sino-American-Preventive-Diplomacy.pdf)

#### Non-example: expensive but uninformative

Kesh holds a huge, costly military exercise that was scheduled a year ago. Resolved and bluffing Kesh would both hold it, so it says little about this crisis. **Expense alone does not make a signal.**

| Case | What was sent | Would the other type send it too? | Lesson |
| --- | --- | --- | --- |
| Pact | Signature | Very plausibly | A promise is not enforcement |
| Russia | Denial, then heavy preparations | Denial: yes. Preparations: less likely | Weigh the conflict between them |
| Korea | Private warning | A bluffer could | Cheap can still be sincere |
| Exercise | Costly routine | Yes | Cost must separate the types |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a frightening threat can leave a sensible estimate unchanged.

> [!check]- Answer & Why  
> Resolved and bluffing senders both want to be believed, and the threat costs both almost nothing. If they send it equally often, the send ratio is 1, so the mix of resolved and bluffing senders among those who threaten equals the base rate.

> [!question] 2. Discrimination  
> Which of these should raise your estimate of a defender's resolve the most, and why do the others rank lower?
>
> - (a) The defence minister says "our will is unbreakable."
> - (b) The defender halts its own profitable exports to the challenger and begins rationing fuel at home.
> - (c) The army holds its usual annual parade.
> - (d) A regional organization voices "grave concern," and no member commits money or forces.
> - (e) The defender says the two countries trade so much that war is unthinkable.

> [!check]- Answer & Why  
> **(b)** ranks first. It imposes a real loss that a defender expecting to give way would be less eager to accept. This still depends on the assumption that the measures are new and tied to the crisis.
>
> (a) is cheap talk. (c) would happen anyway. (d) shows a position, but an organization's words do not supply force that its members have not offered. (e) is also cheap talk, and heavy trade does not guarantee peace: Britain and Germany traded heavily before fighting in 1914.

> [!question] 3. Novel transfer  
> Upstream state U may seize a disputed dam site. It gets $40$ if unopposed, $0$ if it waits, and $-40$ if downstream state D fights.
>
> In 100 similar cases, D is resolved in 30. D moves strike aircraft to nearby bases in 21 of those 30, and in 14 of the other 70.
>
> (i) Does U act before seeing anything? (ii) Does it act after seeing the aircraft move? (iii) What if the aircraft do not move? (iv) Write a one-sentence judgment that includes an assumption.

> [!check]- Answer & Why  
> The credibility threshold is $p^* = 40 / (40 - (-40)) = 50\%$.
>
> - **(i)** The estimate is $30\% < 50\%$, so U acts.
> - **(ii)** The estimate is $21 / (21 + 14) = 60\% > 50\%$, so U waits.
> - **(iii)** Without the move, the counts are 9 resolved and 56 bluffing: $9/65 \approx 14\%$. U acts, according to this model. Silence lowers the estimate here because resolved states usually move. A state seeking surprise could break that pattern.
> - **(iv)** Sample: "D is now more likely than not to resist (about 60%), assuming these deployments are not routine."

> [!question] 4. Connect back: likelihood as counts  
> Kesh's call-up is sent by 75% of resolved defenders and 10% of bluffers. But now only 10% of defenders are resolved. Use 200 cases. Is Varda, with $p^* = 60\%$, deterred by the call-up?

> [!check]- Answer & Why  
> There are 20 resolved cases, of which 15 call up. There are 180 bluffing cases, of which 18 call up. The estimate is $15/33 \approx 45\%$, below 60%, so Varda is **not** deterred.
>
> The same strong signal gives a different final estimate when the base rate differs. "Costly" tells you the direction and strength of the update, not where you end up.

### Retention Anchors

**Primitives**

- **Cheap talk:** little or no extra price to send, meant or not.
- **Costly signal:** a price that a bluffer is less willing to pay.
- **Bluff:** a show of willingness without intent to back it up.

**Causal edges**

- Both types send equally often → estimate unchanged.
- Resolved senders do it much more often → estimate rises.
- Higher estimate crosses the credibility threshold → challenger waits.
- Low base rate → even a strong signal may not be enough.

**Refuted misconceptions**

- Louder or more extreme is *not* automatically more credible.
- Cheap is *not* the same as false.
- Expensive is *not* the same as informative.
- A treaty signature is *not* enforcement.

**One line to keep:** Before updating, ask whether a bluffer would have sent it too.
